# Ansible — pigułka wiedzy

Najważniejsze rzeczy o Ansible ułożone tematami: od pierwszego polecenia, przez playbooki i role, do wdrożeń
z AWX i CI. Do powtórki, do szukania wzoru w pracy i na start bez szkolenia. Ćwiczenia z rozwiązaniami są
w `dzien1/` … `dzien5/`; który lab ćwiczy który temat, pokazuje mapa na końcu.

> **Prawdą jest repozytorium, nie serwer.** Stan infrastruktury opisuje kod w gicie. Ręczna zmiana na serwerze
> zniknie przy następnym uruchomieniu playbooka.

---

## 1. Ansible w jednym obrazku

```mermaid
flowchart LR
    A["<b>control node</b><br/>Ansible, inventory, playbooki"] -- "SSH: moduł i parametry" --> B["<b>host</b><br/>moduł (mały program w Pythonie)<br/>uruchomiony, potem usunięty"]
    B -- "wynik JSON: ok, changed, failed" --> A
```

- Ansible instalujesz **tylko na control node**. Na hostach wystarczy SSH i Python (bez Pythona: moduł `raw`).
- Moduł opisuje **stan** („ma być katalog”), a nie czynność („utwórz katalog”). Stąd **idempotencja**: drugie
  uruchomienie tego samego niczego nie zmienia.
- Wynik zadania: `ok` (nic nie zmienił), `changed` (zmienił), `failed` (moduł zadziałał i zgłosił błąd),
  `unreachable` (nie ma połączenia z hostem), `skipping` (warunek niespełniony).
- **Ansible a Terraform:** Terraform tworzy infrastrukturę (maszyny, sieci) i trzyma jej stan. Ansible konfiguruje
  to, co już istnieje (pakiety, pliki, usługi, wdrożenia). Często pracują razem.

| Pojęcie | Co to jest |
|---|---|
| inventory | lista hostów i grup, z danymi połączenia i zmiennymi |
| moduł | jedna operacja: `apt`, `file`, `template`, `service`… |
| zadanie (task) | wywołanie modułu z parametrami |
| play | zadania dla wybranej grupy hostów |
| playbook | plik YAML z listą playów |
| rola | zadania, szablony, pliki i zmienne w standardowych katalogach, do wielokrotnego użycia |
| kolekcja | paczka modułów, ról i wtyczek (np. `community.mysql`) |
| fakty | dane o hoście zebrane przez moduł `setup` (system, IP, RAM) |

---

## 2. Instalacja i konfiguracja

```bash
python3 -m venv ~/venv-ansible && source ~/venv-ansible/bin/activate
pip install ansible            # ansible = ansible-core + zestaw kolekcji
ansible --version
```

venv nie zaśmieca systemu i pozwala mieć różne wersje Ansible dla różnych projektów. Po otwarciu nowego terminala
trzeba znowu wykonać `source …/activate`. Na Pythonie 3.12 (Ubuntu 24.04) dostaniesz ansible-core 2.21, na 3.13 — 2.22.

**Skąd Ansible bierze ustawienia** (od najsłabszego):

```
ansible.cfg  <  ANSIBLE_*  <  opcja polecenia (-i, -u, -f)  <  słowo w playbooku (remote_user:)
             <  zmienna (ansible_user w inventory)  <  -e
```

- Ansible czyta **jeden** `ansible.cfg`: z `ANSIBLE_CONFIG`, z bieżącego katalogu, `~/.ansible.cfg` albo
  `/etc/ansible/ansible.cfg` — pierwszy znaleziony. W katalogu zapisywalnym dla wszystkich (np. `/mnt/c` w WSL)
  pomija go bez błędu.
- `ansible-config dump --only-changed` — co jest ustawione i skąd (źródło w nawiasie);
  `ansible-config init --disabled -t all > pelny.cfg` — wszystkie opcje z opisami.
- Pułapka: „dałem `-u admin`, a łączy się jako `ubuntu`” — `ansible_user` z inventory wygrywa z `-u`.
- `ansible.cfg` trzymaj **w projekcie**. Z czasem trafia tam: `inventory`, `roles_path`, `collections_path`,
  `vault_identity_list`, `callbacks_enabled`, `pipelining` (rozdziały 7, 9, 13).

---

## 3. Inventory i polecenia ad-hoc

```yaml
all:
  vars:
    ansible_user: ubuntu
    ansible_ssh_private_key_file: ~/.ssh/akademia_lab_key
  children:
    webservers:
      children:
        dev:  { hosts: { web01: { ansible_host: 127.0.0.1, ansible_port: 2221 } } }
        prod: { hosts: { web02: { ansible_host: 127.0.0.1, ansible_port: 2222 } } }
```

```bash
ansible-inventory --graph              # grupy i hosty
ansible-inventory --host web01         # wszystkie zmienne hosta, bez łączenia z nim
ansible all -m ping                    # ping = logowanie SSH + uruchomienie Pythona, nie ICMP
```

- `hosts: all:!appservers` — wszystkie oprócz grupy; `--limit web02` — tylko część hostów z playa.
- **Inventory dynamiczne:** skrypt (wykonywalny, zwraca JSON na `--list`) albo wtyczka (np. `amazon.aws.aws_ec2`:
  filtry po tagach, grupy z tagów). **Hybrydowe:** katalog z dynamicznym źródłem i plikiem statycznym, który dokłada
  grupy.

**Ad-hoc** — jedno zadanie bez playbooka, do sprawdzenia czegoś albo jednorazowej zmiany:

```bash
ansible <hosty|grupa> -m <moduł> -a "<parametry>" [--become] [--check --diff]
ansible webservers -m file -a "path=/tmp/akademia state=directory mode=0755"
ansible webservers -m apt -a "name=tree update_cache=true cache_valid_time=3600" --become
```

- `command` uruchamia **jeden program** bez powłoki (nie rozumie `;`, `|`, `>`); `shell` oddaje polecenie powłoce.
  Domyślnie `command`.
- `--become` = przez `sudo`. `--check` niczego nie zmienia, `--diff` pokazuje różnice.
- `'$USER'` w apostrofach rozwija powłoka na hoście; w `"..."` — Twoja powłoka, zanim ruszy Ansible.
- Dokumentacja modułu: `ansible-doc ansible.builtin.file` (na końcu `EXAMPLES`), krótko: `ansible-doc -s …`.

---

## 4. YAML i Jinja2

```yaml
pakiety: [nginx, postgresql]          # lista, liczona od 0
aplikacja: { nazwa: sklep, wersja: 1.2 }   # słownik
uzytkownicy:                          # lista słowników
  - { name: anna, uid: 1001, aktywny: true }
```

```jinja
{{ aplikacja.nazwa }}   {{ pakiety[0] }}   {{ uzytkownicy[0].uid }}   {{ srodowiska['prod']['db_host'] }}
{{ opis | default('brak opisu') }}   {{ pakiety | join(', ') }}   {{ pakiety | length }}
{{ uzytkownicy | selectattr('aktywny') | map(attribute='name') | list }}
```

- Wartość zaczynająca się od `{{` musi być w cudzysłowie: `path: "{{ katalog }}"`.
- Uprawnienia zawsze jako napis: `mode: '0755'` (bez apostrofów YAML zrobi z tego liczbę).
- Po `map` i `selectattr` dopisz `| list`, inaczej dostaniesz `<generator object …>`.
- Szablony (`.j2`) to ten sam Jinja2: `{% for %}`, `{% if %}`, `{# komentarz #}`.

---

## 5. Playbook i moduły

```yaml
---
- name: Pierwszy playbook
  hosts: webservers
  vars:
    katalog_lab: /tmp/akademia
  tasks:
    - name: Katalog laboratoryjny
      ansible.builtin.file:
        path: "{{ katalog_lab }}"
        state: directory
        mode: '0755'

    - name: Narzędzia
      ansible.builtin.apt:
        name: [tree, jq]
        update_cache: true
        cache_valid_time: 3600
      become: true                     # tylko dla tego zadania
```

```bash
ansible-playbook site.yml --syntax-check     # sam plik
ansible-playbook site.yml --check --diff     # co by się zmieniło
ansible-playbook site.yml                    # dwa razy: drugi raz changed=0
```

- Moduły zawsze pełną nazwą (**FQCN**): `ansible.builtin.apt`, nie `apt`.
- **Shell kontra moduł:** `shell`/`command` zgłasza `changed` przy każdym uruchomieniu i jest pomijany w `--check`.
  Moduł sprawdza stan. Gdy modułu nie ma: `command` z `creates:` / `removes:` (pomiń, gdy plik jest / go nie ma),
  a dla odczytów `changed_when: false`.

| Potrzeba | Moduł | Ważne parametry |
|---|---|---|
| pakiety | `ansible.builtin.apt` | `name` (lista), `state: present/absent/latest`, `update_cache`, `cache_valid_time`, `purge` |
| usługa | `ansible.builtin.service` | `state: started/restarted`, `enabled: true` (wstanie po restarcie serwera) |
| cały plik z szablonu | `ansible.builtin.template` | `src`, `dest`, `mode`, `owner`, `backup` |
| jedna linia | `ansible.builtin.lineinfile` | `regexp` (którą linię), `line` (nowa treść) |
| kilka linii | `ansible.builtin.blockinfile` | `block: |`, `marker` (znaczniki BEGIN/END) |
| plik bez zmian | `ansible.builtin.copy` | `src`/`content`, `force: false` (tylko gdy pliku nie ma) |
| plik z hosta do siebie | `ansible.builtin.fetch` | `src`, `dest` (zapisuje w `dest/<host>/…`) |
| katalog, link, uprawnienia | `ansible.builtin.file` | `state: directory/link/absent`, `mode` |

- `state: present` daje ten sam wynik za tydzień; `latest` — nie.
- Ręczna zmiana na serwerze? Następne uruchomienie ją cofa; `--check --diff` pokaże, co przywróci.

**Wdrożenie aplikacji z instrukcji dewelopera** — każdy krok instrukcji to zadanie: pakiety (`apt`) → katalogi
(`file`) → kod (`copy` z `src: katalog/`; ukośnik na końcu = zawartość katalogu) → virtualenv i zależności (`pip`
z `requirements` i `virtualenv`) → konfiguracja z szablonów (`template`) → włączenie strony (`command` z `creates`)
→ usługa.

- Przykładowe pliki od dewelopera (`*.example`) zamieniasz w szablony `.j2`: ścieżki, porty i nazwy → zmienne.
- Moduł może potrzebować bibliotek na hoście (`pip` — pakietu `python3-packaging`): sekcja „Requirements”
  w `ansible-doc`.

---

## 6. Zmienne

Od najsłabszej do najsilniejszej (uproszczone; pełna lista ma 22 poziomy, „Understanding variable precedence”):

```
defaults/ roli
group_vars/all          → group_vars/<grupa> → group_vars/<grupa podrzędna>
host_vars/<host>
fakty hosta
vars w playu
vars/ roli
register, set_fact
-e (extra vars)          wygrywa ze wszystkim
```

- Wartość, która na jednym serwerze jest inna: `host_vars/<host>.yml`. Wspólna dla grupy: `group_vars/<grupa>.yml`.
- Zmienne specjalne: `inventory_hostname`, `group_names`, `groups`, `hostvars`, `ansible_facts`.
- Struktura faktu przed użyciem: `ansible web01 -m setup -a "filter=ansible_default_ipv4"`.
- `register` zapisuje wynik zadania, `set_fact` wylicza nową zmienną; obie żyją do końca uruchomienia, per host.
- `-e 'zmienna="dwa słowa"'` — zewnętrzne apostrofy, inaczej powłoka zje cudzysłowy i wartością będzie `dwa`.
- `-e` to zawsze napis: `-e app_debug=false` w `when` wymaga `| bool`.

---

## 7. Sterowanie zadaniami

### Warunki, pętle, wynik zadania

```yaml
    - name: Katalogi aplikacji
      ansible.builtin.file:
        path: "{{ app_katalog }}/{{ item }}"
        state: directory
        mode: '0755'
      loop: "{{ katalogi_aplikacji }}"        # słowo zadania: to samo wcięcie co nazwa modułu

    - name: Znacznik produkcji
      ansible.builtin.copy:
        content: "PRODUKCJA\n"
        dest: /opt/sklep/PRODUKCJA
        mode: '0644'
      when: "'prod' in group_names"          # w when bez {{ }}

    - name: Policz błędy w logu
      ansible.builtin.command: grep -c ERROR /var/log/app/error.log
      register: bledy
      changed_when: false                      # odczyt to nie zmiana
      failed_when: bledy.rc > 1                # rc=1 (brak trafień) to nie błąd

    - name: Czekaj, aż aplikacja odpowie
      ansible.builtin.uri: { url: http://localhost/health }
      register: zdrowie
      until: zdrowie.status == 200
      retries: 10
      delay: 2
```

- `when` z wartości tekstowej zawsze z `| bool`. Od ansible-core 2.19 bez tego jest błąd
  „Conditionals must have a boolean result”. Lista warunków w `when:` = wszystkie muszą być spełnione.
- Wynik pętli z `register`: `wynik.results[*]`, w każdym elemencie `.item` i wynik modułu.
- `loop_control: { label: "{{ item.name }}" }` — czytelny log przy pętli po słownikach.
- `assert` z `that:` i `fail_msg:` zamienia „coś nie działa” w czytelny komunikat z nazwą hosta.
- `block` / `rescue` (tylko po błędzie w `block`: wycofanie zmiany) / `always` (zawsze: wpis w logu).
  W `rescue` podawaj `owner`, `group`, `mode` jawnie.
- `ignore_errors: true` — błąd zostaje, play idzie dalej; `failed_when: false` — to nie jest błąd; `rescue` — obsługa.

### Handlery

```yaml
  tasks:
    - name: Konfiguracja aplikacji
      ansible.builtin.template: { src: config.cfg.j2, dest: /var/www/app/config.cfg, mode: '0644' }
      notify: Restartuj Apache
    - name: Apache działa i startuje z systemem
      ansible.builtin.service: { name: apache2, state: started, enabled: true }
  handlers:
    - name: Restartuj Apache
      ansible.builtin.service: { name: apache2, state: restarted }
      notify: Czekaj na aplikację
    - name: Czekaj na aplikację
      ansible.builtin.wait_for: { port: 80, timeout: 30 }
```

- Handler wykonuje się **raz**, na końcu sekcji, i tylko gdy powiadamiające zadanie dało `changed`.
- Kolejność: `pre_tasks` → handlery → `roles` + `tasks` → handlery → `post_tasks` → handlery.
  Test w `post_tasks` (`uri` na `/health`) widzi aplikację już po restarcie. Wcześniej: `meta: flush_handlers`.
- Pułapka: błąd po zmianie konfiguracji → handler się nie wykona, a przy następnym uruchomieniu nic go już nie
  powiadomi. Ratunek: `--force-handlers` albo `force_handlers: true` w playu.
- Nazwa w `notify` musi być identyczna z `name` handlera (wielkość liter też).

### Tagi

```bash
ansible-playbook wgraj_aplikacje.yml --list-tags
ansible-playbook wgraj_aplikacje.yml --tags konfiguracja      # + zadania z tagiem always + powiadomione handlery
ansible-playbook wgraj_aplikacje.yml --skip-tags pakiety
ansible-playbook wgraj_aplikacje.yml --tags diagnostyka       # zadania z [never, diagnostyka] tylko tak
```

Tagi to skrót przy pracy nad częścią playbooka. Nie służą do ustalania kolejności wdrożenia (od tego są role
i osobne playbooki). Wystarczą 2–4 tagi i `never` do diagnostyki.

### Gdzie wykonuje się zadanie

- `lookup()` / `query()` wykonują się **na control node** (w AWX — w kontenerze zadania), nie na hoście.
  `lookup` zwraca napis, `query` — listę.
- `delegate_to: localhost` + `run_once: true` — jedno zadanie dla całej grupy (wpis w logu, wywołanie API).
- `async: 60` + `poll: 0` — długie zadanie w tle; `async_status` sprawdza je później.

---

## 8. Role i kolekcje

```bash
ansible-galaxy role init roles/aplikacja
```

| Katalog | Co trafia |
|---|---|
| `tasks/main.yml` | zadania (bez `hosts:` i `tasks:`, od pierwszej kolumny) |
| `handlers/main.yml` | handlery |
| `templates/`, `files/` | szablony i pliki; w zadaniu `src: config.cfg.j2` bez ścieżki |
| `defaults/main.yml` | **parametry** — łatwo nadpisać z inventory |
| `vars/main.yml` | **stałe** — wygrywają z inventory |
| `meta/main.yml` | opis, platformy, zależności |

- Zmienne roli z przedrostkiem nazwy roli (`aplikacja_port`), żeby nie zderzyły się z innymi rolami.
  Handlery też: dwa handlery o tej samej nazwie w różnych rolach — wykona się tylko jeden.
- **Dowód refaktoryzacji** (playbook → rola): rola uruchomiona na hoście postawionym starym playbookiem daje `changed=0`.
- Cudzej roli nie zmieniasz: podajesz parametry w `group_vars`. Parametry, które ktoś ma zmieniać — `defaults/`;
  `vars/` tylko na to, czego nie wolno nadpisać.

| | `import_role` / `roles:` | `include_role` |
|---|---|---|
| wczytanie | przed uruchomieniem | gdy dojdzie do zadania |
| `--list-tasks`, `--list-tags` | widać zadania roli | widać tylko `include_role` |
| `when` | dopisany do każdego zadania roli | sprawdzany raz |
| `loop` | nie | tak — rola kilka razy z różnymi parametrami |

**Galaxy i kolekcje:**

```yaml
# requirements.yml — wersje przypięte, żeby za miesiąc zainstalować to samo
roles:
  - name: geerlingguy.mysql
    version: 6.5.0
collections:
  - name: community.mysql
    version: ">=5.0.0,<6.0.0"
```

```ini
# ansible.cfg — zależności w katalogu projektu (galaxy/ w .gitignore)
roles_path = galaxy/roles
collections_path = galaxy/collections
```

```bash
ansible-galaxy install -r requirements.yml      # po każdym git clone, przed pierwszym playbookiem
ansible-galaxy role list
```

- `community.mysql.mysql_db` = przestrzeń nazw `community` · kolekcja `mysql` · moduł `mysql_db`.
- Historia: Ansible 1.x → 2.9 (wszystko w jednym pakiecie) → 2.10 (podział na `ansible-core` i kolekcje)
  → ansible-core 2.22. Moduły zmieniają kolekcje (`community.mysql` → `ansible.mysql`), stąd górna granica wersji.
- Zanim użyjesz roli z Galaxy: kto ją utrzymuje (data ostatniego wydania, zgłoszenia), jakie ma parametry
  (`defaults/main.yml`, README), co robi (`tasks/main.yml`).

---

## 9. Projekt: warstwy i środowiska

```
klient ──> loadbalancers (nginx) ──> appservers (Apache + aplikacja) ──> databases (MySQL)
```

```yaml
# site.yml — kolejność playów = kolejność warstw
- name: Warstwa bazy danych
  hosts: databases
  become: true
  roles: [geerlingguy.mysql]
- name: Warstwa aplikacji
  hosts: appservers
  become: true
  roles: [aplikacja]
- name: Warstwa load balancera            # ostatnia: potrzebuje faktów serwerów aplikacji
  hosts: loadbalancers
  become: true
  roles: [loadbalancer]
```

- Dane potrzebne dwóm warstwom (nazwa bazy, użytkownik, hasło) — `group_vars/all`; parametry roli MySQL —
  `group_vars/databases`.
- **Spięcie przez inventory**, nie przez wpisane adresy:

  ```yaml
  # group_vars/appservers.yml
  aplikacja_baza_host: "{{ hostvars[groups['databases'][0]].ansible_facts.default_ipv4.address }}"
  ```

  ```jinja
  {# szablon nginx: lista backendów buduje się sama #}
  {% for host in groups['appservers'] %}
      server {{ hostvars[host].ansible_facts.default_ipv4.address }}:80;
  {% endfor %}
  ```

- Rola jest ogólna (dostaje `aplikacja_baza_host`), spięcie z konkretnym inventory robi `group_vars`.
- **Skalowanie = jedna linia w inventory** (nowy host w `appservers`) + `ansible-playbook site.yml`. Nowy host
  dostaje wszystko od zera, load balancer — nową linię `server`.
- Pułapka `--limit appservers`: play bazy się nie wykonuje, brak faktów bazy → `has no attribute 'default_ipv4'`.
  Rozwiązanie w `pre_tasks` (albo pamięć faktów, rozdział 13):

  ```yaml
      - name: Zbierz fakty hostów bazy danych
        ansible.builtin.setup:
        delegate_to: "{{ item }}"
        delegate_facts: true         # zapisz jako fakty hosta bazy, nie bieżącego
        loop: "{{ groups['databases'] }}"
        run_once: true
        tags: [always]
  ```

**Wiele środowisk:**

```
projekt/
├── ansible.cfg              inventory = inventories/dev   ← domyślnie dev; prod tylko jawnie
├── site.yml
├── requirements.yml
├── group_vars/              wspólne dla wszystkich środowisk (spięcie warstw, parametry ról)
├── inventories/
│   ├── dev/  hosts.yml, group_vars/all/{main.yml,vault.yml}     wartości dev
│   └── prod/ hosts.yml, group_vars/all/{main.yml,vault.yml}     wartości prod
└── roles/
```

- Ten sam `site.yml` i te same role; różnice tylko w zmiennych. Dev może mieć wszystkie grupy na jednym hoście.
- Nowe środowisko = nowy katalog w `inventories/`.
- `group_vars/` obok playbooka **wygrywa** z `group_vars/` w inventory. Obok playbooka tylko to, czego środowiska
  nie zmieniają.
- Kilka `-i` naraz Ansible łączy w jedno inventory: `-i inventories/dev -i inventories/prod` zmieni oba.

---

## 10. Sekrety: ansible-vault

```yaml
# inventories/prod/group_vars/all/main.yml — jawny odnośnik (grep znajdzie, skąd hasło)
db_haslo: "{{ vault_db_haslo }}"
# inventories/prod/group_vars/all/vault.yml — zaszyfrowany
vault_db_haslo: "…"
```

```bash
ansible-vault encrypt --vault-id prod@~/.vault_prod inventories/prod/group_vars/all/vault.yml
ansible-vault view | edit  inventories/prod/group_vars/all/vault.yml
ansible-vault encrypt_string --encrypt-vault-id dev 'tajny-klucz' --name vault_klucz_api   # jedna wartość
ansible-playbook -i inventories/prod site.yml --vault-id prod@~/.vault_prod    # albo prod@prompt
```

```ini
# ansible.cfg (dev); prod zna tylko CI/AWX
vault_identity_list = dev@~/.vault_dev
```

- Osobne hasło dla każdego środowiska; etykieta (`$ANSIBLE_VAULT;1.2;AES256;prod`) mówi, którym hasłem otworzyć.
- Pliki z hasłami poza repozytorium, `chmod 600`, **nie wykonywalne** (wykonywalny Ansible uruchomi jak skrypt).
- Sekrety wyciekają poza vaultem: `--diff` (→ `diff: false` w zadaniu), pętle wypisujące elementy
  (→ `no_log: true`), `-v`, uprawnienia pliku na serwerze (→ `mode: '0640'`, `group: www-data`).
  ansible-core 2.22 część ukrywa sam (`$REDACTED$`), ale nie polegaj na tym.
- `no_log: true` ukrywa też komunikat błędu — włączaj go zmienną, żeby dało się diagnozować.
- `git diff` na plikach vault: `.gitattributes` z `diff=ansible-vault` i `git config diff.ansible-vault.textconv "ansible-vault view"`.
- Wiele systemów i rotacja haseł: HashiCorp Vault, AWS Secrets Manager, CyberArk (lookupy z kolekcji).

---

## 11. Zmiany na produkcji bez przerwy w działaniu

| | Działa na | Kiedy |
|---|---|---|
| `serial: 1` (albo `2`, `"25%"`) | cały play, partia hostów naraz | aktualizacja za load balancerem; błąd w partii zatrzymuje resztę; próg: `max_fail_percentage` |
| `throttle: 1` | jedno zadanie | ograniczenie obciążenia (np. API); w `block` dotyczy każdego zadania osobno — nie zastąpi `serial` |
| pętla z `delegate_to` w handlerze z `run_once` | wybrany fragment | restart klastra (Kafka, Elasticsearch) po jednym węźle, ze sprawdzeniem i `any_errors_fatal` |

- Przed restartem kolejnego węzła sprawdź, czy poprzedni **wrócił do puli** (load balancer, klaster), a nie tylko,
  czy wstał.
- Przed wdrożeniem: `--check --diff` na prod. `--check` to symulacja, nie gwarancja: zadania zależne od
  wcześniejszych zmian mogą w nim paść (`pip` z `requirements` zawsze zgłasza zmianę).
- Po wdrożeniu: test w `post_tasks` (`uri` na `/health`, `assert`).

---

## 12. Diagnostyka

Pętla: uruchom → przeczytaj komunikat → popraw **jeden** błąd → uruchom.

- Komunikat: `[ERROR]` (co) · `Origin: plik:linia:kolumna` (gdzie) · `<<< caused by >>>` (przyczyna głębiej).
- `-v` wynik zadań · `-vvv` połączenie i przesyłane pliki · `--start-at-task "…"` · `--step`.

| Komunikat | Typowa przyczyna |
|---|---|
| `missing quotes around a template block` / `mapping values are not allowed` | `{{` bez cudzysłowu, wcięcia, brak `:` |
| `non-zero return code` | `grep` bez trafień zwraca 1 — `failed_when` |
| `'x' is undefined` | literówka w nazwie zmiennej, zmienna z niewczytanego pliku |
| `has no attribute 'y'` | zła struktura (słownik / lista), brak faktów (`--limit`) |
| `Conditionals must have a boolean result` | napis w `when` — `| bool` |
| `Unsupported parameters … : when` | słowo zadania wcięte pod parametrami modułu |
| `conflicting action statements` | dwa moduły w jednym zadaniu |

- Moduł od środka: `ANSIBLE_KEEP_REMOTE_FILES=1 ANSIBLE_PIPELINING=0 … -vvv`, potem na hoście
  `python3 AnsiballZ_*.py explode` i `execute`.
- **Awaria usługi — warstwami**, od tego, co widzi użytkownik, w dół: load balancer → każdy serwer aplikacji osobno
  → baza → kto słucha na portach (`ss -ltnp`), logi, `nginx -t`. Awaria jednego serwera za load balancerem jest
  niewidoczna z zewnątrz — monitoring sprawdza każdy serwer. Naprawa: `site.yml --check --diff` (co odbiega
  od kodu), potem `site.yml`.

---

## 13. Szybkość

| Co | Jak | Zysk |
|---|---|---|
| gdzie ucieka czas | `callbacks_enabled = ansible.posix.profile_tasks` | najpierw zmierz |
| pipelining | `[ssh_connection] pipelining = True` | moduł przez otwarte połączenie zamiast kopiowania pliku |
| forks | `forks = 20` (domyślnie 5) | więcej hostów równolegle; ma sens przy dziesiątkach hostów |
| pamięć faktów | `gathering = smart`, `fact_caching = jsonfile` (w zespole: Redis) | bez zbierania faktów co raz; `--limit` zna fakty innych hostów |
| mitogen | strategia `mitogen_linear` | w naszym teście `site.yml` z ok. 38 do 22 s; sprawdzaj zgodność z wersją ansible-core |

`pipelining` nie jest domyślny, bo psuje się przy `requiretty` w sudoers na starszych systemach.

---

## 14. Jakość: ansible-lint, Molecule, kod od AI

```bash
ansible-lint --offline                         # profil 'production' = najostrzejszy
ansible-lint --offline --fix stary.yml         # FQCN, YAML zamiast klucz=wartość, yes → true; przejrzyj diff
ansible-lint -L                                # opis reguł
```

`--fix` nie podejmie decyzji za Ciebie: `package-latest`, `command-instead-of-module`, `no-changed-when`,
`risky-shell-pipe` (`set -o pipefail`), nazwy playów i zadań. Wyjątek z uzasadnieniem: `# noqa: nazwa-reguły`.

```bash
cd roles/aplikacja
molecule test       # destroy → create → converge → idempotence → verify → destroy
molecule converge && molecule login && molecule verify       # przy pisaniu testów
```

- `idempotence` — drugie uruchomienie roli musi dać `changed=0`.
- `verify.yml` — zwykłe zadania (`uri`, `stat`, `assert`) sprawdzające wynik; test pilnuje, żeby nikt nie cofnął
  zabezpieczeń (np. `0640` na pliku z hasłem).
- W CI przy każdej zmianie: `ansible-lint` + `molecule test`; dopiero potem wdrożenie.

**Playbook od asystenta AI** — zanim uruchomisz: pełne nazwy modułów, moduł zamiast `shell` tam, gdzie istnieje,
`--syntax-check`, `--check --diff`, drugie uruchomienie z `changed=0` i bez błędów, właściwa kolejność (najpierw
zatrzymaj usługę, potem usuń pakiet). Do zewnętrznych narzędzi nie wklejasz haseł, kluczy ani adresów firmowych
serwerów.

---

## 15. Uruchamianie w zespole: AWX i pipeline

| Twój projekt | AWX |
|---|---|
| repozytorium z `site.yml` | **Project** (synchronizacja z gita, zależności z `roles/requirements.yml` i `collections/requirements.yml`) |
| `inventories/prod/hosts.yml` | **Inventory** ze źródłem „Sourced from a Project” |
| klucz SSH, hasło vault | **Credentials** (Machine, Vault z Vault Identifier) — po zapisaniu nikt ich nie zobaczy |
| `ansible-playbook -i … site.yml` | **Job Template** → Launch |
| `-e aplikacja_wersja=1.1` | **Survey** (trafia do zadania jako `-e`) |
| kto może wdrożyć na prod | **RBAC**: Execute (uruchamia) kontra Admin (zmienia) |
| cron | **Schedule** (np. codziennie Job Type: Check — raport dryfu) |

- AWX importuje inventory **bez hasła vault**, więc w inventory dla AWX sekrety szyfruje się pojedynczo
  (`encrypt_string`), nie całym plikiem.
- **AWX jako kod:** kolekcja `awx.awx` (`organization`, `credential`, `project`, `inventory_source`,
  `job_template` z `survey_spec`, `job_launch`). Konfiguracja AWX w gicie: przegląd zmian, historia, odtworzenie
  od zera.
- **Execution environment:** kontener z ansible-core, kolekcjami i bibliotekami, w którym AWX uruchamia zadania.
  Budowa: `ansible-builder`; lokalnie w tym samym EE: `ansible-navigator run site.yml --eei <obraz>`.
- **Stan projektu:** ostatnie wydanie AWX to 24.6.1 z lipca 2024 i według Red Hata nowych nie będzie. Wybór:
  AAP (Red Hat, z pomocą techniczną), Ascender (fork AWX, ta sama kolekcja `awx.awx`) albo CI, które już macie.
  Pojęcia (projekt, inventory, poświadczenia, szablony, RBAC) są wszędzie te same.

| | AWX / Ascender | Jenkins | GitHub Actions |
|---|---|---|---|
| sekrety | Credentials | `withCredentials` | Secrets środowiska |
| parametry | Survey | `parameters` | `workflow_dispatch: inputs` |
| zgoda na prod | RBAC Execute | `input` z `submitter` | Environment z Required reviewers |
| harmonogram | Schedule | `cron` | `on: schedule` |

Rdzeń wszędzie ten sam:

```bash
ansible-playbook -i inventories/prod site.yml \
  -e ansible_ssh_private_key_file=<klucz z poświadczeń> --vault-id prod@<plik z hasłem> -e aplikacja_wersja=1.1
```

Klucz przez `-e`, nie `--private-key`: zmienna z inventory wygrywa z opcją, wygrywa z nią tylko `-e`.

---

## 16. Utrzymanie latami i rozszerzanie

```bash
pip freeze | grep -iE '^ansible(-core)?==' > requirements.txt   # przypięta wersja Ansible
pip install -r requirements.txt                                 # u każdego i w CI to samo
```

- `source_me.sh` w projekcie: tworzy venv, instaluje `requirements.txt`, ustawia zmienne `ANSIBLE_*` projektu.
- Aktualizacja Ansible: nowy numer w `requirements.txt` → nowy venv → porting guide → lint i testy → przełączenie.
- **Własny moduł** — gdy żaden moduł nie pasuje, a `command` z parsowaniem robi się nieczytelny: plik Pythona
  w `library/` obok playbooka (dla innych zespołów: w kolekcji, `plugins/modules/`). W module: `DOCUMENTATION`
  i `EXAMPLES` (z nich jest `ansible-doc`), `argument_spec`, `supports_check_mode=True`, `fail_json` z czytelnym
  komunikatem, `exit_json(changed=…)`. Ansible z Pythona: `ansible-runner` (z niego korzysta AWX).
- **Windows:** `ansible_connection: winrm` albo `ssh` (Windows Server 2019+, z `ansible_shell_type: powershell`).
  Na hoście nie ma Pythona: moduły są w PowerShellu, `become` to `runas`. Kolekcje `ansible.windows`,
  `community.windows`, `microsoft.ad` (`win_feature`, `win_copy`, `win_service`, `win_powershell`). Inventory,
  playbooki i role te same.

---

## Ściąga: polecenia

```bash
ansible-inventory --graph | --host web01 | --list            # inventory bez łączenia z hostami
ansible all -m ping                                          # połączenie
ansible web01 -m setup -a "filter=ansible_default_ipv4"      # fakty
ansible-doc -s ansible.builtin.template                      # parametry modułu
ansible-config dump --only-changed                           # skąd ustawienia
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff                     # co by się zmieniło
ansible-playbook site.yml --list-tasks | --list-tags
ansible-playbook site.yml --limit web02 | --tags konfiguracja | --start-at-task "…"
ansible-playbook -i inventories/prod site.yml                # prod tylko jawnie
ansible-playbook site.yml -e aplikacja_wersja=1.1 -v         # extra vars, więcej szczegółów
ansible-galaxy install -r requirements.yml                   # zależności po git clone
ansible-vault encrypt | view | edit | encrypt_string
ansible-lint --offline ; molecule test
```

## Dziesięć częstych pułapek

1. Brak `| bool` w `when` przy wartości z `-e` albo z napisu.
2. `notify`, `when`, `loop`, `tags` wcięte pod parametrami modułu zamiast na poziomie zadania.
3. `{{` na początku wartości bez cudzysłowu; `mode: 0644` bez apostrofów.
4. `shell` tam, gdzie jest moduł — `changed` przy każdym uruchomieniu i pominięcie w `--check`.
5. Błąd po zmianie konfiguracji, handler się nie wykonał, a następne uruchomienie go już nie powiadamia.
6. `--limit` bez faktów hostów z innej warstwy (`delegate_facts` albo pamięć faktów).
7. `vars/` w roli (albo `group_vars` obok playbooka) cicho wygrywa z inventory.
8. Dwa `-i` naraz — jedno inventory z dev i prod.
9. Hasło w `--diff`, w pętli roli z Galaxy albo w pliku czytelnym dla wszystkich.
10. `throttle` zamiast `serial` przy restarcie za load balancerem — wszystkie serwery i tak stoją naraz.

## Nowy projekt — lista startowa

- [ ] venv i `requirements.txt` z przypiętą wersją `ansible-core` / `ansible`
- [ ] `ansible.cfg` w projekcie: domyślne inventory dev, `roles_path` i `collections_path` w projekcie, pipelining
- [ ] `requirements.yml` z przypiętymi wersjami ról i kolekcji; `galaxy/` w `.gitignore`
- [ ] `inventories/<środowisko>/` z `group_vars`, wspólne rzeczy w `group_vars/` obok `site.yml`
- [ ] sekrety w `vault.yml` z osobnym hasłem na środowisko; pliki z hasłami poza repozytorium
- [ ] role z parametrami w `defaults/`, zmienne z przedrostkiem nazwy roli
- [ ] `site.yml` jako opis stanu: drugie uruchomienie daje `changed=0`
- [ ] `ansible-lint` (profil production) i Molecule w CI przed wdrożeniem
- [ ] prod tylko jawnie: z AWX/CI, z zatwierdzeniem, `serial` przy usługach za load balancerem

## Gdzie to przećwiczyć

| Temat | Laby |
|---|---|
| 2. Instalacja i konfiguracja | `dzien1/lab/L1`, `dzien2/lab/L6_0`; utrzymanie wersji: `dzien1/lab/L1` część B |
| 3. Inventory i ad-hoc | `dzien1/lab/L1`, `L2`, `L5`; inventory dynamiczne: `dzien4/lab/L15` |
| 4. YAML i Jinja2 | `dzien1/lab/L3` |
| 5. Playbook i moduły | `dzien1/lab/L4`, `dzien2/lab/L6`, wdrożenie: `dzien2/lab/L8` |
| 6. Zmienne | `dzien1/lab/L5` |
| 7. Sterowanie zadaniami | `dzien2/lab/L7`, `L9`, `L10`, `dzien4/lab/L18`, `dzien5/lab/L21` część A |
| 8. Role i kolekcje | `dzien3/lab/L11`, `L12` |
| 9. Warstwy i środowiska | `dzien3/lab/L13`, `L14`, `dzien4/lab/L15` |
| 10. Sekrety | `dzien4/lab/L16` |
| 11. Zmiany na produkcji | `dzien4/lab/L18` |
| 12. Diagnostyka | `dzien4/lab/L17`, `dzien3/lab/L14` część B |
| 13. Szybkość | `dzien5/lab/L21` część B |
| 14. Jakość | `dzien5/lab/L20`, kod od AI: `dzien2/lab/L10` D2 |
| 15. AWX i pipeline | `dzien5/lab/L19`, `dzien5/lab/pipeline/` |
| 16. Własny moduł | `dzien5/lab/L22` |

**Od czego zacząć jutro:** od jednej powtarzalnej czynności, którą robisz ręcznie co tydzień.
Dokumentacja: docs.ansible.com; przed każdą aktualizacją ansible-core — porting guide.
