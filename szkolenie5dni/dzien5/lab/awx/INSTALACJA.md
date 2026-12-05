# Instalacja AWX na k3s — pokaz (dzień 5, blok 3)

AWX 24.6.1 (ostatnie wydanie) przez **AWX Operator** 2.19.1 na jednowęzłowym Kubernetesie **k3s**. Dwa pliki
i trzy komendy `kubectl`; resztę robi operator. Ok. 10 minut, prawie cały czas to pobieranie obrazów.

Na szkoleniu prowadzący pokazuje to na osobnej maszynie (`awx-pokaz`, Ubuntu 24.04, 2 vCPU, 8 GB RAM), na której
jest już k3s (rola `xanmanning.k3s` z Ansible Galaxy). AWX, z którego korzystasz w L19, powstał tak samo, tylko playbookiem.

## 0. k3s (już jest)

```bash
kubectl get nodes                     # jeden węzeł, STATUS Ready
cat /etc/rancher/k3s/config.yaml      # ustawienia k3s
```

Ręcznie k3s to jedna linia (jeden plik binarny, usługa systemd, `kubectl` w zestawie):

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.33.13+k3s2 sh -
```

Ustawienia z `config.yaml` muszą być na miejscu **przed** tą komendą:

```yaml
write-kubeconfig-mode: "0644"     # kubectl bez sudo
cluster-cidr: 10.244.0.0/16       # sieć podów
service-cidr: 10.96.0.0/16        # sieć usług
disable:
  - traefik                       # AWX wystawimy bez ingressu
```

> Domyślne sieci k3s to 10.42.0.0/16 i 10.43.0.0/16. Sieć maszyn szkolenia to też 10.42.0.0/16: AWX wysyłałby
> pakiety do Twojej maszyny (np. 10.42.1.23) w sieć podów i nigdy by jej nie znalazł. Sieci zmienia się tylko przy
> instalacji, potem trzeba stawiać k3s od nowa.

## 1. Operator

Operator to program w klastrze, który zna AWX. Mówisz mu, *co* chcesz (zasób `AWX`), a on wie, *jak* to postawić,
zaktualizować i naprawić.

```bash
mkdir -p ~/awx/operator && cd ~/awx

cat > operator/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - github.com/ansible/awx-operator/config/default?ref=2.19.1
images:
  - name: quay.io/ansible/awx-operator
    newTag: "2.19.1"
  # obraz z gcr.io/kubebuilder zniknął w 2025 r.; ten sam program u autora, w quay.io
  - name: gcr.io/kubebuilder/kube-rbac-proxy
    newName: quay.io/brancz/kube-rbac-proxy
    newTag: v0.15.0
namespace: awx
EOF

kubectl apply -k operator
kubectl -n awx rollout status deployment/awx-operator-controller-manager      # ok. 1 minuta
```

`kubectl apply -k` pobiera manifesty operatora z GitHuba (definicja zasobu `AWX`, uprawnienia, sam operator).
Bez podmiany obrazu `kube-rbac-proxy` pod operatora wisi w `ImagePullBackOff`: tak wygląda instalacja wydania
sprzed dwóch lat, którego nikt już nie poprawia (stan projektu AWX: blok 1).

## 2. AWX

```bash
cat > awx.yml <<'EOF'
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: awx
  namespace: awx
spec:
  service_type: LoadBalancer      # k3s wystawia usługę na porcie 80 maszyny
  loadbalancer_port: 80
  loadbalancer_protocol: http
EOF

kubectl apply -f awx.yml
kubectl -n awx get pods -w        # Ctrl+C, gdy awx-web i awx-task są Running (5–10 minut)
```

Co robi operator (w drugim terminalu):

```bash
kubectl -n awx logs -f deployment/awx-operator-controller-manager -c awx-manager
```

To zwykły playbook Ansible (operator jest napisany w Ansible): `TASK [installer : …]`, na końcu `PLAY RECAP`.
Kolejno: baza PostgreSQL, sekrety, `awx-task`, `awx-web`, migracje bazy, konto admina.

## 3. Logowanie

```bash
kubectl -n awx get secret awx-admin-password -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n awx get svc awx-service        # EXTERNAL-IP = adres prywatny maszyny (10.42.1.x), port 80
```

W przeglądarce `http://<publiczny adres maszyny>/`, użytkownik `admin`, hasło z pierwszej komendy. k3s zna tylko adres
prywatny: publiczny to adres, który AWS tłumaczy na prywatny (NAT), więc maszyna o nim nie wie. Z sieci szkolenia
działa też `http://<adres prywatny>/`.

```bash
kubectl -n awx get all,pvc,secret          # wszystko, co postawił operator z 10 linii awx.yml
```

## Co dalej

- **Aktualizacja**: nowa wersja operatora w `kustomization.yaml` (`ref` i `newTag`), `kubectl apply -k operator`.
  Operator zaktualizuje AWX sam. Przy 24.6.1 nie ma już nowszej wersji.
- **Kopia zapasowa**: zasób `AWXBackup` (ten sam operator) zapisuje bazę i sekrety; `AWXRestore` odtwarza.
- **HTTPS**: tu jest zwykłe HTTP: hasła idą otwartym tekstem, w porządku tylko w sieci szkolenia. Produkcja:
  `ingress_type: ingress` z certyfikatem albo load balancer z TLS przed AWX.
- **Klucz szyfrujący**: sekret `awx-secret-key` szyfruje poświadczenia w bazie. Bez niego kopia bazy jest
  bezużyteczna, więc zabezpiecz go razem z kopią.

Sprzątanie:

```bash
kubectl delete -f awx.yml                   # AWX (baza na dysku zostaje: PVC postgres-15-awx-postgres-15-0)
kubectl delete -k operator                  # operator i namespace awx
/usr/local/bin/k3s-uninstall.sh             # cały k3s
```

## Sprawdzenie

- Czego operator potrzebuje od Ciebie, a co robi sam?
- Dlaczego sieć podów nie może się pokrywać z siecią maszyn, którymi AWX zarządza?
- Gdzie jest hasło admina i kto może je odczytać?
