# Drugi przykład ansible.cfg (L1 część B, krok 8)

Pierwszy `ansible.cfg` z L1 (`../ansible.cfg.odpowiedz`) ma trzy linie. Ten jest rozbudowany, w stylu projektów
prowadzącego: każde ustawienie z komentarzem, inventory z `group_vars/` i `host_vars/`, cache faktów.
Hosty są te same co w labie (web01 i web02 z `lab-env`) plus `localhost`.

```
przyklad_cfg/
├── ansible.cfg                 ustawienia projektu (opisane w pliku)
├── pokaz_cfg.yml               playbook do pokazu: grupy, zmienne, fakty z cache
└── inventory/
    ├── hosts.yml               hosty i grupy (to samo w hosts.ini)
    ├── hosts.ini
    ├── group_vars/all.yml      dane połączenia — dlatego hosts.yml jest krótki
    ├── group_vars/webservers.yml
    ├── group_vars/prod.yml     wygrywa z all: web02 ma srodowisko "produkcja"
    └── host_vars/web01.yml     wygrywa z group_vars: web01 ma http_port 8080
```

## Co jest nowe względem pierwszego ansible.cfg

| Ustawienie | Po co |
|---|---|
| `interpreter_python = /usr/bin/python3` | Python na hostach wprost, bez ostrzeżeń (zamiast `ansible_python_interpreter` w inventory) |
| `forks = 10` | 10 hostów naraz zamiast 5 |
| `gathering = smart` + `fact_caching = jsonfile` | fakty zbierane raz na godzinę, potem z plików w `~/.ansible/fakty` |
| `roles_path` | gdzie szukać ról (dzień 3) |
| `callback_result_format = yaml` | wyniki zadań czytelniej niż JSON |
| `host_key_checking = False` | bez pytania o klucz hosta — **tylko w labie** |
| `[inventory] enable_plugins` | które formaty inventory wolno czytać (np. `auto` dla `aws_ec2.yml`) |
| `[diff] context` | ile linii wokół zmiany pokazuje `--diff` |

## Wypróbuj

```bash
cd ~/dzien1/przyklad_cfg
ansible-config dump --only-changed                  # ustawienia ogólne z tego pliku
ansible-config dump --only-changed -t callback      # ustawienia wtyczek: result_format = yaml
ansible-config dump --only-changed -t connection    # pipelining = True
ansible-inventory --graph                           # web01 i web02 są też w grupie monitoring
ansible-inventory --host web02                      # zmienne po połączeniu plików: srodowisko = produkcja
ansible all -m ping                                 # localhost, web01, web02
ansible-playbook pokaz_cfg.yml                      # 1. raz: zadanie "Gathering Facts"
ansible-playbook pokaz_cfg.yml                      # 2. raz: bez "Gathering Facts" — fakty z cache
ls ~/.ansible/fakty                                 # jeden plik JSON na host
ansible-playbook pokaz_cfg.yml --flush-cache        # wymuś ponowne zebranie faktów
```

Inventory w INI zamiast YAML: zmień w `ansible.cfg` linię `inventory = inventory/hosts.ini`
(albo jednorazowo `-i inventory/hosts.ini`). Wynik `ansible-inventory --list` jest ten sam.

## Wygeneruj pełny wzorzec: wszystkie opcje z opisami

Nie musisz pamiętać nazw ustawień. Ansible sam wypisze plik ze wszystkimi opcjami, zakomentowanymi (`;` na
początku linii) i z opisem po angielsku nad każdą z nich:

```bash
cd ~/dzien1/przyklad_cfg
ansible-config init --disabled > pelny.cfg           # na 2.21 tylko ustawienia ogólne: [defaults], [diff], ...
ansible-config init --disabled -t all > pelny.cfg    # wszystko, razem z wtyczkami: [ssh_connection], [callback_...]
grep '^\[' pelny.cfg                                 # jakie sekcje są w pliku
grep -n -B3 '^;forks' pelny.cfg                      # opis i wartość domyślna: ;forks=5
grep -n -B3 '^;ssh_args' pelny.cfg                   # sekcja [ssh_connection]: na 2.21 tylko w wersji z -t all
```

Na ansible-core 2.21 wersja bez `-t all` ma około 700 linii i **nie ma** sekcji `[ssh_connection]` ani ustawień
callbacków (np. `result_format`), bo SSH i wynik na ekranie to wtyczki. Od ansible-core 2.22 obie komendy dają
ten sam plik (około 1000 linii, z wtyczkami), więc `-t all` niczego już nie zmienia, ale nie szkodzi.
`pipelining` jest w `[connection]` (dla każdego połączenia) i w `[ssh_connection]`, tak jak w naszym `ansible.cfg`.

Jak z tego zrobić własny plik: skopiuj do swojego `ansible.cfg` tylko potrzebne linie (z nagłówkiem sekcji),
usuń `;` i zmień wartość, np. `;forks=5` → `forks = 10`. Cały wzorzec jako `ansible.cfg` to zły pomysł: nikt nie
zobaczy, co w nim naprawdę zmieniono. Sprawdzenie, czy Ansible widzi Twoje zmiany:

```bash
ansible-config dump --only-changed      # tylko to, co różni się od domyślnych, z nazwą pliku źródłowego
ansible-config list | less              # to samo co we wzorcu, w YAML: opis, domyślna wartość, zmienna ANSIBLE_...
rm pelny.cfg                            # wzorzec nie należy do projektu: zależy od wersji Ansible
```

> Starsze materiały w internecie pokazują `ansible-config init` bez `--disabled`. Wtedy opcje NIE są
> zakomentowane: taki plik ustawia wszystko na wartości domyślne Twojej wersji i po aktualizacji Ansible
> blokuje nowe wartości domyślne.

> Cache faktów przyspiesza, ale fakty mogą być nieaktualne (np. po zmianie RAM-u albo dodaniu dysku na hoście).
> Po zmianach na hostach uruchom z `--flush-cache` albo skróć `fact_caching_timeout`.
