# L14 — Load balancer, skalowanie, diagnoza warstwami

Część A robisz w bloku 6 (35 min), część B w bloku 7 (15 min).
Obowiązkowe: kroki 1–6 w części A i kroki 7–9 w części B (jedna awaria). Potem dodatkowe D1–D3.

## Część A — load balancer i skalowanie (blok 6, obowiązkowe)

### Krok 1 — Rola loadbalancer

Rola `roles/loadbalancer` jest prawie gotowa: instaluje nginx, wgrywa konfigurację i przeładowuje nginx
handlerem. Przeczytaj `defaults/main.yml` (parametry) i `tasks/main.yml`.

### Krok 2 — Lista backendów z inventory

W `roles/loadbalancer/templates/naszaaplikacja.conf.j2` zamień linię `server TODO:TODO;` na pętlę:

```jinja
{% for host in groups[loadbalancer_grupa_backendow] %}
    server {{ hostvars[host].ansible_facts.default_ipv4.address }}:{{ loadbalancer_port_backendow }};
{% endfor %}
```

- `groups[loadbalancer_grupa_backendow]` — lista hostów z grupy `appservers` (nazwa grupy to parametr roli);
- `hostvars[host].ansible_facts.default_ipv4.address` — adres IP hosta z jego faktów, jak adres bazy w L13;
- `loadbalancer_port_backendow` — port aplikacji (80).

Efekt na serwerze:

```nginx
upstream naszaaplikacja {
    server 172.18.0.3:80;
}
```

Nie wpisujesz adresów — szablon bierze je z faktów hostów z grupy.

### Krok 3 — Play warstwy load balancera

Na końcu `site.yml`, **po** playu aplikacji, dopisz:

```yaml
- name: Warstwa load balancera
  hosts: loadbalancers
  become: true
  roles:
    - loadbalancer
```

Load balancer jest ostatni: potrzebuje faktów serwerów aplikacji, a te zbiera play aplikacji.

### Krok 4 — Uruchom

```bash
ansible-playbook site.yml
curl http://localhost:8081/                 # przez load balancer: Serwer: web02
ansible loadbalancers -b -m command -a "cat /etc/nginx/sites-available/naszaaplikacja"
ansible-playbook site.yml                   # changed=0
```

### Krok 5 — Skalowanie: trzeci host

Ruch rośnie, potrzebny drugi serwer aplikacji. W `inventory/hosts.yml`, w grupie `appservers`, odkomentuj linię
z `web03`:

```bash
ansible-inventory --graph appservers        # web02 i web03
```

### Krok 6 — Jedno polecenie

```bash
time ansible-playbook site.yml
```

Obserwuj: web03 dostaje wszystko od zera (Apache, kod, virtualenv, konfigurację z adresem bazy), a load balancer —
nową linię `server` i przeładowanie nginx. Nikt nie edytował konfiguracji nginx ani aplikacji.

```bash
curl http://localhost:8083/                                              # web03 bezpośrednio
for i in 1 2 3 4 5 6; do curl -s http://localhost:8081/ | grep -o 'Serwer: web0.'; done   # na zmianę web02 i web03
```

Ile trwało dołożenie serwera? Ile trwałoby ręcznie według instrukcji dewelopera z dnia 2?

**Gotowe, gdy:** kilka `curl` do `http://localhost:8081/` pokazuje na zmianę web02 i web03.

## Część B — diagnoza warstwami (blok 7, 15 min, obowiązkowe)

### Krok 7 — Awaria

`awaria.yml` psuje jedną losową warstwę. Uruchom go tak, żeby nie widzieć, co zrobił:

```bash
ansible-playbook awaria.yml > /dev/null
```

### Krok 8 — Znajdź przyczynę, warstwa po warstwie

Zacznij od tego, co widzi użytkownik, i schodź w dół:

```bash
curl -s http://localhost:8081/                                  # 1. load balancer: odpowiada? co pokazuje?
curl -s http://localhost:8082/ ; curl -s http://localhost:8083/ # 2. każdy serwer aplikacji osobno
ansible databases -b -m command -a "systemctl is-active mysql"  # 3. baza
ansible all -b -m command -a "ss -ltnp"                         # kto słucha na jakich portach
```

Przydatne też: `ansible appservers -b -m command -a "tail -5 /var/log/naszaaplikacja/error.log"`,
`ansible loadbalancers -b -m command -a "nginx -t"`.

> Gdy padnie jeden serwer aplikacji, strona przez load balancer działa dalej — nginx przekazuje ruch do drugiego.
> Awarię widać dopiero, gdy sprawdzisz każdy serwer osobno. Dlatego monitoring sprawdza każdy serwer, nie tylko adres
> load balancera.

### Krok 9 — Naprawa

```bash
ansible-playbook site.yml --check --diff     # co odbiega od opisu? (przy awarii bazy --check też nie przejdzie)
ansible-playbook site.yml                    # przywraca stan opisany w kodzie
```

**Gotowe, gdy:** wiesz, która warstwa była zepsuta, a po `site.yml` wszystkie trzy adresy znowu odpowiadają.

---

## Dodatkowe

### D1 — Kolejne awarie

Powtórz kroki 7–9 jeszcze raz albo dwa — warstwa jest losowana. Konkretną warstwę zepsujesz tak:
`ansible-playbook awaria.yml -e awaria=baza` (albo `aplikacja`, `balanser`).

### D2 — Skalowanie w dół

Zakomentuj web03 w `appservers` i uruchom `site.yml`. Load balancer przestaje kierować ruch na web03,
ale aplikacja na web03 nadal działa — jak byś ją wyłączył? (Podpowiedź: `porzadki_web01.yml` z L13.)
Na koniec przywróć web03 do grupy — dzień 4 zaczyna od trzech hostów.

### D3 — Kilka instancji na jednym hoście

Z oryginalnego LAB 10: trzy instancje aplikacji na jednym hoście na różnych portach — `include_role` w pętli (L11, D2).
Co trzeba sparametryzować w roli, żeby instancje się nie nadpisywały?

## Sprawdzenie
- Dlaczego kolejność playów to baza → aplikacja → load balancer?
- Jak lista backendów w nginx buduje się sama? Co się stanie, gdy grupa `appservers` będzie pusta?
- Co zmieniłeś, żeby dołożyć serwer? Gdzie w tym projekcie jest „stan docelowy” infrastruktury?
- Dlaczego awarię jednego serwera aplikacji trudno zauważyć przez load balancer?
- Którym poleceniem przywracasz stan po awarii i dlaczego to działa?

Rozwiązanie: `odpowiedz/roles/loadbalancer/templates/naszaaplikacja.conf.j2`, `odpowiedz/site.yml`,
`odpowiedz/inventory/hosts.yml`.
