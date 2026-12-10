# L15 — Wiele środowisk

Część A robisz w bloku 1 (25 min), część B w bloku 2 (35 min).
Obowiązkowe: kroki 1–6 w części A i kroki 7–8 w części B. Potem dodatkowe D1–D4.

**Cel:** ten sam `site.yml` i te same role stawiają dwa różne środowiska. Prod to trzy hosty z dnia 3,
dev to cała aplikacja na jednym hoście web04. Różnice opisują tylko zmienne.

## Część A — inventory per środowisko (blok 1, obowiązkowe)

### Na start — zależności z Galaxy

`~/dzien4` to nowy katalog: nie ma w nim `galaxy/` z dnia 3 (jest w `.gitignore`, do repozytorium trafia tylko
`requirements.yml`). Bez tego krok 6 kończy się błędem `the role 'geerlingguy.mysql' was not found`.

```bash
source ~/venv-ansible/bin/activate
cd ~/dzien4
ansible-galaxy install -r requirements.yml
ansible-galaxy role list               # geerlingguy.mysql, 6.5.0
```

Tak samo po każdym `git clone` projektu: najpierw `ansible-galaxy install -r requirements.yml`, potem playbook.

### Krok 1 — Prod to dotychczasowe inventory

```bash
mkdir -p inventories
mv inventory inventories/prod
ansible-inventory -i inventories/prod --graph
```

### Krok 2 — Domyślnie dev

W `ansible.cfg` zmień linię `inventory`:

```ini
inventory = inventories/dev
```

Bez `-i` pracujesz na dev. Prod tylko jawnie: `-i inventories/prod`. Pomyłka kosztuje wtedy co najwyżej dev.

### Krok 3 — Hosty dev

Utwórz `inventories/dev/hosts.yml`: jeden host web04 we wszystkich trzech grupach. Dane połączenia są takie
jak w `inventories/prod/hosts.yml`, inny jest tylko port:

```yaml
---
all:
  vars:
    ansible_user: ubuntu
    ansible_ssh_private_key_file: ~/.ssh/akademia_lab_key
    ansible_ssh_common_args: "-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null"
    ansible_python_interpreter: /usr/bin/python3

  hosts:
    web04:
      ansible_host: 127.0.0.1
      ansible_port: 2224

  children:
    loadbalancers:
      hosts:
        web04:
    databases:
      hosts:
        web04:
    appservers:
      hosts:
        web04:
```

```bash
ansible-inventory --graph          # bez -i: dev
```

### Krok 4 — Zmienne dev

```bash
mkdir -p inventories/dev/group_vars
cp inventories/prod/group_vars/*.yml inventories/dev/group_vars/
```

Zmień w kopiach:

| Plik | Zmienna | Dev |
|---|---|---|
| `all.yml` | `srodowisko` | `dev` |
| `all.yml` | `db_haslo` | `Dev-Baza-2026` (inne niż w prod) |
| `all.yml` (dopisz) | `aplikacja_port` | `8080` — port 80 zajmie nginx na tym samym hoście |
| `all.yml` (dopisz) | `loadbalancer_port_backendow` | `"{{ aplikacja_port }}"` |
| `appservers.yml` | `aplikacja_nazwa` | `Nasza aplikacja — DEV` |
| `databases.yml` | `mysql_root_password` | `Dev-Root-2026` (inne niż w prod) |

### Krok 5 — Połączenie

```bash
ansible all -m ping                # web04 | SUCCESS
```

### Krok 6 — Dev od zera

```bash
ansible-playbook site.yml
curl http://localhost:8084/        # Nasza aplikacja — DEV, Środowisko: dev, Serwer: web04, baza połączona
ansible-playbook site.yml          # changed=0
```

Ten sam kod, który w prod rozkłada aplikację na trzy hosty, tu stawia wszystko na jednym — z innym portem aplikacji.

**Gotowe, gdy:** `http://localhost:8084/` pokazuje „Nasza aplikacja — DEV”, a drugie uruchomienie daje `changed=0`.

## Część B — gdzie trzymać zmienne; inventory dynamiczne (blok 2)

### Krok 7 — Wspólne zmienne obok playbooka (obowiązkowe)

Spięcie aplikacji z bazą i parametry roli MySQL są w obu środowiskach identyczne. Zamiast trzymać je dwa razy,
przenieś je do katalogu `group_vars/` **obok `site.yml`** — Ansible wczytuje go dla każdego inventory.

1. Utwórz katalog i plik wspólnych zmiennych aplikacji:
   ```bash
   mkdir group_vars
   ```
   `group_vars/appservers.yml`:
   ```yaml
   ---
   aplikacja_baza_host: "{{ hostvars[groups['databases'][0]].ansible_facts.default_ipv4.address }}"
   aplikacja_baza_nazwa: "{{ db_nazwa }}"
   aplikacja_baza_uzytkownik: "{{ db_uzytkownik }}"
   aplikacja_baza_haslo: "{{ db_haslo }}"
   ```
2. Z `inventories/prod/group_vars/appservers.yml` i `inventories/dev/group_vars/appservers.yml` usuń te cztery zmienne.
   W inventory zostaje tylko `aplikacja_nazwa`.
3. Hasło roota MySQL jest różne w dev i prod, więc zostaje w inventory. Dopisz na końcu
   `inventories/prod/group_vars/all.yml`:
   ```yaml
   db_haslo_root: "Szkolenie-Root-2026"
   ```
   a na końcu `inventories/dev/group_vars/all.yml`: `db_haslo_root: "Dev-Root-2026"`.
4. Parametry roli MySQL są wspólne — przenieś plik obok playbooka i usuń kopię dev:
   ```bash
   mv inventories/prod/group_vars/databases.yml group_vars/databases.yml
   rm inventories/dev/group_vars/databases.yml
   ```
   W `group_vars/databases.yml` zmień linię hasła na `mysql_root_password: "{{ db_haslo_root }}"`.

```bash
ansible-playbook site.yml                                   # dev: changed=0
```

**Gotowe, gdy:** dev daje `changed=0`, a `grep -rn aplikacja_baza inventories` nic nie znajduje.

### Krok 8 — Inventory dynamiczne: skrypt (obowiązkowe)

`dynamiczne/kontenery.py` pyta Dockera, które hosty labowe działają, i zwraca je w formacie JSON.
W firmie w tym miejscu jest zapytanie do API chmury albo CMDB.

```bash
ansible-inventory -i dynamiczne/kontenery.py --list    # ostrzeżenie: Unable to parse — skrypt nie jest wykonywalny
chmod +x dynamiczne/kontenery.py
dynamiczne/kontenery.py --list                         # sam skrypt: JSON z hostami i ich zmiennymi
ansible -i dynamiczne/kontenery.py all -m ping         # 4 × SUCCESS
```

Skrypt inventory musi być wykonywalny — inaczej Ansible próbuje czytać go jak plik INI.

---

## Dodatkowe

### D1 — Prod bez zmian

```bash
ansible-playbook -i inventories/prod site.yml --check
```

Zmiana tylko w zadaniu „Utwórz virtualenv i zainstaluj zależności” i w powiadomionym restarcie. To ograniczenie modułu
`pip`: z plikiem `requirements` w trybie `--check` zawsze zgłasza zmianę, bo nie umie tego sprawdzić bez instalacji
(L17: `--check` to symulacja, nie gwarancja). Pozostałe zadania: `ok` — przeniesienie plików niczego nie zmieniło.

### D2 — Pułapka: kto wygrywa

Dopisz na końcu `group_vars/appservers.yml` (tego obok playbooka): `aplikacja_nazwa: "Nazwa z group_vars obok playbooka"`.

```bash
ansible-playbook site.yml && curl -s http://localhost:8084/ | grep -o '<h1>.*</h1>'
```

Strona dev pokazuje nazwę z `group_vars` obok playbooka, nie z `inventories/dev`: **group_vars obok playbooka wygrywa
z group_vars w inventory**. Usuń tę linię i uruchom ponownie.

Zasada: obok playbooka tylko to, czego środowiska nie zmieniają; wartości środowisk — w `inventories/<środowisko>/`.

### D3 — Inventory hybrydowe

`dynamiczne/grupy.yml` dokłada grupy do hostów ze skryptu. Uzupełnij `TODO`: grupa `monitorowane` z web02 i web04.

```bash
ansible-inventory -i dynamiczne/ --graph               # cały katalog: skrypt + plik statyczny
ansible -i dynamiczne/ monitorowane -m ping
```

Przeczytaj też `przyklady/aws_ec2.yml`: wtyczka inventory, która pobiera maszyny kursantów tego szkolenia z AWS
(filtry po tagach, grupy z tagów). Nie uruchamiamy — wymaga konta AWS.

### D4 — Pułapka: dwa inventory naraz

```bash
ansible-inventory -i inventories/dev -i inventories/prod --graph appservers
```

Kilka `-i` Ansible łączy w jedno inventory: `site.yml` uruchomiony tak zmieniłby dev i prod naraz.

## Sprawdzenie
- Co musisz zmienić, żeby dodać środowisko `test`?
- Dlaczego domyślnym inventory jest dev, a nie prod?
- Kiedy zmienna trafia do `group_vars` obok playbooka, a kiedy do `inventories/<środowisko>/group_vars`?
- Czym inventory dynamiczne różni się od pliku `hosts.yml`?
- (dodatkowe) Które `group_vars` wygrywa: obok playbooka czy w inventory?
- (dodatkowe) Co łączy, a co różni inventory statyczne, dynamiczne i hybrydowe?

Rozwiązanie: `odpowiedz/inventories/`, `odpowiedz/group_vars/`, `odpowiedz/dynamiczne/grupy.yml`
(w rozwiązaniu jest już stan po L16: `group_vars/all/` jako katalog z plikiem vault).
