# L8 — Wdrożenie aplikacji jednym playbookiem

Część 1 robisz w bloku 4 (35 min): kroki 1–6, wszystkie obowiązkowe.
Część 2 w bloku 5 (35 min): obowiązkowe kroki 7–9 (ok. 20 minut), potem dodatkowe D1–D3.

**Scenariusz:** deweloperzy dostarczają aplikację `naszaaplikacja` (katalog `naszaaplikacja/`: kod,
`requirements.txt`, przykładowe pliki konfiguracyjne i instrukcja `README.md`). Aplikacja ma działać na obu hostach
pod Apache z modułem WSGI. Nowe wersje będą przychodzić często, więc instalację opisujemy playbookiem,
a nie robimy ręcznie.

Prowadzący pokazał aplikację uruchomioną u dewelopera i kroki instalacji z `README.md`. Twój playbook robi te kroki
na obu hostach.

---

## Część 1 — pakiety, kod, virtualenv (blok 4)

### Krok 1 — Przeczytaj instrukcję dewelopera

```bash
cat naszaaplikacja/README.md
ls naszaaplikacja/
```

Otwórz `wgraj_aplikacje.yml`. Zadania są w tej samej kolejności co kroki instrukcji; parametry wdrożenia
(katalogi, port, nazwa, wersja) są w sekcji `vars`.

Po każdym kroku uruchamiaj playbook. Zadania, do których jeszcze nie doszedłeś, tylko wypisują
`TODO — krok N` (moduł `debug`): w każdym kroku zamieniasz `debug` na moduł podany w komentarzu `TODO` nad nim.
Parametry są w tym samym komentarzu.

```bash
ansible-playbook wgraj_aplikacje.yml       # na start: same komunikaty TODO, changed=0
```

> **Gdzie szukać:** w każdym kroku `ansible-doc -s <moduł>` (parametry) i `ansible-doc <moduł>` → `/EXAMPLES`.
> Typowe błędy (`conflicting action statements`, `Unsupported parameters`) i co z nimi zrobić — ramka na początku L6.

### Krok 2 — Pakiety

Tak samo jak w L6, krok 1: `ansible.builtin.apt` z **listą** pakietów w `name`: `apache2`, `libapache2-mod-wsgi-py3`,
`python3-venv` i `python3-packaging`.

> `python3-packaging` nie jest potrzebny aplikacji. Potrzebuje go moduł `ansible.builtin.pip` (krok 5), który działa
> na hoście w systemowym Pythonie — zobacz sekcję „Requirements” w `ansible-doc ansible.builtin.pip`. Bez tego
> pakietu krok 5 kończy się błędem `Failed to import the required Python library (packaging)`.

```bash
ansible-playbook wgraj_aplikacje.yml
ansible webservers -m command -a "dpkg -l apache2"      # ii  apache2 … — zainstalowany
```

### Krok 3 — Katalogi

Dwa zadania `ansible.builtin.file` z `state: directory`: katalog aplikacji i katalog logów. Katalogowi logów daj
`owner: www-data` i `group: www-data` — Apache zapisuje do niego jako użytkownik `www-data`.

### Krok 4 — Kod aplikacji

`ansible.builtin.copy` z `src: naszaaplikacja/`. Ukośnik na końcu ma znaczenie:
- `src: naszaaplikacja/` kopiuje **zawartość** katalogu do `dest`;
- `src: naszaaplikacja` kopiuje **katalog** — powstałby `/var/www/naszaaplikacja/naszaaplikacja/`.

```bash
ansible-playbook wgraj_aplikacje.yml
ansible webservers -m command -a "ls /var/www/naszaaplikacja"
```

### Krok 5 — virtualenv i zależności

```yaml
    - name: Utwórz virtualenv i zainstaluj zależności
      ansible.builtin.pip:
        requirements: "{{ aplikacja_katalog }}/requirements.txt"
        virtualenv: "{{ aplikacja_katalog }}/venv"
        virtualenv_command: python3 -m venv
```

Jedno zadanie robi to, co w instrukcji dewelopera dwa polecenia: `python3 -m venv venv` i `pip install -r requirements.txt`.

```bash
ansible-playbook wgraj_aplikacje.yml
ansible webservers -m command -a "/var/www/naszaaplikacja/venv/bin/pip list"     # Flask, PyMySQL
```

### Krok 6 — Drugie uruchomienie

```bash
ansible-playbook wgraj_aplikacje.yml        # changed=0
```

**Gotowe, gdy:** `pip list` pokazuje Flask, a drugie uruchomienie daje `changed=0`.
Kod, pakiety i biblioteki są na hostach. Apache jeszcze nie wie o aplikacji — to część 2.

---

## Część 2 — konfiguracja i uruchomienie (blok 5)

### Krok 7 — Konfiguracja z szablonów

Aplikacja potrzebuje trzech plików konfiguracyjnych. Deweloper dał przykłady (`naszaaplikacja/*.example`),
ale z jego ścieżkami i portem. Gotowe szablony, w których te wartości zamieniono na zmienne z `vars`, są
w `templates/odpowiedz/`. Skopiuj je i zobacz, co się zmieniło:

```bash
cp templates/odpowiedz/config.cfg.j2 templates/odpowiedz/naszaaplikacja.wsgi.j2 templates/odpowiedz/naszaaplikacja.conf.j2 templates/
diff naszaaplikacja/config.cfg.example templates/config.cfg.j2
```

Uzupełnij trzy zadania `template`. Pierwsze:

```yaml
    - name: Wgraj konfigurację aplikacji
      ansible.builtin.template:
        src: templates/config.cfg.j2
        dest: "{{ aplikacja_katalog }}/config.cfg"
        mode: '0644'
```

Dwa kolejne tak samo — `src` i `dest` są w komentarzach `TODO`.

### Krok 8 — Włączenie strony i restart

- `a2ensite` nie ma modułu w `ansible.builtin`: `ansible.builtin.command` z `creates`
  (wzór: gotowe zadanie `a2dissite` z `removes` tuż pod nim). `creates` = „pomiń, jeśli ten plik już jest”.
- Restart Apache: `ansible.builtin.service`, `state: restarted`.

```bash
ansible-playbook wgraj_aplikacje.yml --check --diff     # przejrzyj zmiany w plikach konfiguracyjnych
ansible-playbook wgraj_aplikacje.yml
curl http://localhost:8081/
curl http://localhost:8082/
curl http://localhost:8081/health                         # OK
```

Oczekiwany wynik: strona „Nasza aplikacja” na obu hostach; web01 pokazuje `Środowisko: dev`, web02 `Środowisko: prod`
(jeśli w L7 uzupełniłeś `prod.yml`; inaczej `nieznane`).

### Krok 9 — Drugie uruchomienie

```bash
ansible-playbook wgraj_aplikacje.yml
```

Każdy host ma `changed=1`, choć nic się nie zmieniło: restart Apache wykonuje się zawsze. Zanotuj to — w L9
naprawimy to handlerem.

**Gotowe, gdy:** `curl` pokazuje stronę z obu hostów i wiesz, które zadanie daje `changed=1`.

> **Strona nie działa?** Logi aplikacji: `ansible web01 -b -m command -a "tail -20 /var/log/naszaaplikacja/error.log"`.
> Typowe przyczyny: literówka w ścieżce w zadaniu `template`, brak `venv` (krok 5), zostawiona domyślna strona Apache.

---

## Dodatkowe (część 2)

### D1 — Szablony samodzielnie z przykładów dewelopera

Tak powstały szablony z kroku 7. Zrób je sam (nadpiszesz skopiowane):

```bash
cp naszaaplikacja/config.cfg.example                 templates/config.cfg.j2
cp naszaaplikacja/naszaaplikacja.wsgi.example        templates/naszaaplikacja.wsgi.j2
cp naszaaplikacja/naszaaplikacja.apache.conf.example templates/naszaaplikacja.conf.j2
```

W `templates/config.cfg.j2` zamień wartości na zmienne:

| Było | Ma być |
|---|---|
| `nazwa = Nasza aplikacja` | `nazwa = {{ aplikacja_nazwa }}` |
| `srodowisko = deweloperskie` | `srodowisko = {{ srodowisko \| default('nieznane') }}` (zmienna z `group_vars`, L7) |
| `wersja = 1.0` | `wersja = {{ aplikacja_wersja }}` |
| `port = 5081` | `port = {{ aplikacja_port }}` |

W dwóch pozostałych zamień ścieżki i port:

| W przykładzie | Zmienna |
|---|---|
| `/var/www/szkolenie.pl/aplikacja` | `{{ aplikacja_katalog }}` |
| `/var/www/szkolenie.pl/logs` | `{{ aplikacja_log_dir }}` |
| `5081` | `{{ aplikacja_port }}` |

Sprawdź, czy nic nie zostało: `grep -n "szkolenie.pl/\|5081" templates/*.j2` — nie powinno nic wypisać
(nazwa serwera `naszaaplikacja.szkolenie.pl` może zostać). Uruchom playbook z `--check --diff`, potem normalnie
i sprawdź stronę.

### D2 — Port nasłuchu

Zadanie „Ustaw port nasłuchu Apache”: `ansible.builtin.lineinfile` w `/etc/apache2/ports.conf` (parametry w `TODO`).
Dla portu 80 nic się nie zmieni (taka linia już jest), ale ten sam playbook przestawi Apache na inny port, gdy
zmienisz `aplikacja_port`.

### D3 — Trzy szablony jedną pętlą

Trzy zadania `template` zastąp jednym z `loop` po liście słowników z polami `src` i `dest`
(`src: "{{ item.src }}"`). Pomysł z oryginalnego LAB 5.

---

## Sprawdzenie
- Dlaczego kod kopiujemy modułem `copy`, a konfigurację generujemy modułem `template`?
- Po co `creates` w zadaniu z `a2ensite`? Co pokaże drugie uruchomienie bez niego?
- Gdzie są parametry wdrożenia i co trzeba zmienić, żeby aplikacja działała w innym katalogu?
- (dodatkowe) Dlaczego zmiana w `config.cfg` wymaga restartu Apache? (`naszaaplikacja/README.md`, ostatni akapit)

Rozwiązanie: `wgraj_aplikacje_odpowiedz.yml` i szablony w `templates/odpowiedz/`.
