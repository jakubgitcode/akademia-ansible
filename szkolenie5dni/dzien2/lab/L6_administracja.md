# L6 — Typowe operacje administracyjne

Część A robisz w bloku 1 (25 min): obowiązkowe kroki 1–3 (ok. 15 minut), potem dodatkowe D1–D3.
Część B w bloku 2 (30 min): obowiązkowe kroki 4–5 (ok. 15 minut), potem dodatkowe D4–D5.

**Scenariusz:** firma ma standard serwera: zestaw narzędzi, działający `cron`, firmowy MOTD i konfigurację aplikacji.
Doprowadź oba hosty do tego standardu.

Playbooki działają od razu: zadania z `TODO` mają zastępczy `debug`. Zamieniasz go na właściwy moduł i uruchamiasz
playbook po każdej zmianie — tak samo we wszystkich labach dnia 2. Przy każdym `TODO` jest napisane, czy jest
obowiązkowe, czy dodatkowe.

> **Gdzie szukać**
> - `ansible-doc ansible.builtin.apt` — parametry modułu; na końcu **EXAMPLES** z gotowymi zadaniami
>   (`/EXAMPLES` szuka, `q` kończy). Krócej: `ansible-doc -s ansible.builtin.apt` — same parametry.
> - W przeglądarce: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/apt_module.html
>   (w adresie zamień `apt` na nazwę innego modułu: `service`, `lineinfile`, `blockinfile`, `fetch`…).
>
> **Co sprawdzić, gdy coś nie działa**
> - `conflicting action statements: ansible.builtin.apt, ansible.builtin.debug` — moduł jest już wpisany,
>   ale w zadaniu został zastępczy `debug`; usuń go (z jego `msg`).
> - `no module/action detected in task` — w zadaniu jest tylko `name:` i komentarze, brakuje modułu.
> - `Unsupported parameters for (ansible.builtin.apt) module: …` — literówka w nazwie parametru albo parametr
>   wcięty nie tam, gdzie trzeba (parametry modułu o 2 spacje głębiej niż nazwa modułu).
> - `-v` pokazuje pełny wynik każdego zadania.

---

## Część A — pakiety i usługi (blok 1)

### Krok 1 — Zestaw narzędzi: `apt` z listą pakietów

W `operacje_pakiety.yml` znajdź zadanie „Zainstaluj firmowy zestaw narzędzi”.

Było:
```yaml
    - name: Zainstaluj firmowy zestaw narzędzi
      # TODO (krok 1, obowiązkowe): ...
      ansible.builtin.debug:      # zastępczy — zamień na moduł z TODO
        msg: "TODO: uzupełnij zadanie „Zainstaluj firmowy zestaw narzędzi”"
```

Ma być:
```yaml
    - name: Zainstaluj firmowy zestaw narzędzi
      ansible.builtin.apt:
        name: [htop, vim, curl, tree]
        state: present
        update_cache: true
        cache_valid_time: 3600
```

- `name` przyjmuje listę: jedno wywołanie `apt` instaluje wszystkie pakiety;
- `update_cache` odświeża listę pakietów (`apt update`), `cache_valid_time` — nie częściej niż raz na godzinę.

```bash
ansible-playbook operacje_pakiety.yml
ansible webservers -m command -a "htop --version"
```

### Krok 2 — Pakiet i usługa `cron`

Uzupełnij dwa zadania tak samo:
- „Zainstaluj harmonogram zadań cron” — `ansible.builtin.apt`, `name: cron`, `state: present`;
- „Uruchom cron i włącz go przy starcie systemu” — `ansible.builtin.service` z `name: cron`, `state: started`,
  `enabled: true`.

`state: started` — usługa ma działać teraz; `enabled: true` — ma wstać sama po restarcie serwera.

```bash
ansible-playbook operacje_pakiety.yml
ansible webservers -b -m command -a "systemctl is-active cron"      # active
```

### Krok 3 — Drugie uruchomienie

```bash
ansible-playbook operacje_pakiety.yml
```

Oczekiwany wynik: `changed=0` na obu hostach. Pakiety są, usługa działa — moduły nic nie zmieniają.

**Gotowe, gdy:** drugie uruchomienie daje `changed=0`, a `systemctl is-active cron` — `active`.

### Dodatkowe (część A)

#### D1 — Usuń `nano` razem z konfiguracją

Zadanie „Usuń nano razem z konfiguracją”: `ansible.builtin.apt` z `state: absent`, `purge: true`, `autoremove: true`.

```bash
ansible webservers -m command -a "which nano"            # oczekiwany błąd: rc=1, nano nie ma
```

#### D2 — Bezpieczna aktualizacja systemu

Zadanie „Bezpieczna aktualizacja systemu”: `ansible.builtin.apt` z `upgrade: safe`. Pierwsze uruchomienie trwa
1–3 minuty. Drugie może znów zgłosić zmianę, jeśli między uruchomieniami wyszły nowe pakiety.

Przeczytaj też dwa gotowe zadania na końcu pliku (`stat`, `register`, `when`) — wrócimy do nich w L7.

#### D3 — Bezpieczna kolejność: najpierw sprawdź

Na nowym serwerze uruchamiasz playbook w trzech krokach:

```bash
ansible-playbook operacje_pakiety.yml --syntax-check
ansible-playbook operacje_pakiety.yml --check --diff
ansible-playbook operacje_pakiety.yml
```

Usuń `cron` (`ansible webservers -b -m apt -a "name=cron state=absent"`) i uruchom `--check --diff`. Zatrzyma się
na usłudze: `Could not find the requested service cron`. To nie błąd w playbooku: w trybie `--check` moduł `apt`
niczego nie instaluje, więc usługi `cron` jeszcze nie ma. Uruchom bez `--check`. Więcej o tym w L10.

### Sprawdzenie (część A)
- Co oznacza `enabled: true` w module `service`, a co `state: started`?
- Po co `cache_valid_time`? Co by się działo bez niego przy każdym uruchomieniu?
- (dodatkowe) Czym różni się `state: present` od `state: latest`? Który zapis daje ten sam wynik za tydzień?

Rozwiązanie: `operacje_pakiety_odpowiedz.yml`.

---

## Część B — pliki konfiguracyjne (blok 2)

### Krok 4 — Zmiana jednej linii: `lineinfile`

W `operacje_pliki.yml` najpierw przeczytaj gotowe zadania:
- MOTD z szablonu `templates/motd.j2` (`template` z `backup: true`) — zajrzyj do szablonu: fakty hosta w pliku;
- konfiguracja początkowa aplikacji (`copy` z `force: false`) — plik powstaje tylko wtedy, gdy go jeszcze nie ma.

Uzupełnij zadanie „Włącz logowanie debug”: ma zamienić `log_level=info` na `log_level=debug`.

```yaml
    - name: Włącz logowanie debug
      ansible.builtin.lineinfile:
        path: "{{ plik_konfiguracji }}"
        regexp: '^log_level='
        line: log_level=debug
```

`regexp` znajduje linię do zamiany, `line` to jej nowa treść. Gdy takiej linii nie ma, moduł dopisze `line` na końcu.

```bash
ansible-playbook operacje_pliki.yml
ansible webservers -m command -a "cat /etc/motd"
ansible webservers -m command -a "cat /etc/szkolenie/app.conf"     # log_level=debug, tylko jeden
```

### Krok 5 — Ręczna zmiana wraca do stanu z playbooka

```bash
ansible-playbook operacje_pliki.yml                    # changed=0
ansible web01 -b -m lineinfile -a "path=/etc/szkolenie/app.conf regexp=^log_level= line=log_level=info"
ansible-playbook operacje_pliki.yml --check --diff     # Ansible pokazuje, co przywróci
ansible-playbook operacje_pliki.yml                    # web01: changed=1, web02: changed=0
```

Ktoś zmienił plik ręcznie na serwerze — następne uruchomienie playbooka przywraca stan opisany w kodzie.

**Gotowe, gdy:** po ręcznej zmianie `--check --diff` pokazuje `+log_level=debug`, a uruchomienie zmienia tylko web01.

> Tu nie zaczynamy od `--check`: na czystym hoście nie ma jeszcze `/etc/szkolenie/app.conf`, a w trybie `--check`
> zadanie `copy` go nie utworzy, więc `lineinfile` skończy się błędem `Destination ... does not exist`.

### Dodatkowe (część B)

#### D4 — Blok kilku linii: `blockinfile`

Zadanie „Dopisz sekcję monitoringu”: `ansible.builtin.blockinfile` z `path`, `marker` i dwiema liniami w `block`
(parametry w `TODO`). Dwie linie zapisz blokiem YAML: `block: |` i linie pod spodem, wcięte głębiej.
Uruchom dwa razy i obejrzyj plik: blok jest między znacznikami `BEGIN` i `END`, drugi raz się nie dopisuje.

#### D5 — Pobierz plik z hostów: `fetch`

Zadanie „Pobierz gotową konfigurację z hostów”: `ansible.builtin.fetch` z `src` i `dest: pobrane/`.

```bash
ansible-playbook operacje_pliki.yml
find pobrane/ -type f        # pobrane/<host>/etc/szkolenie/app.conf
```

> Parametry: `ansible-doc -s ansible.builtin.blockinfile` (`path`, `block`, `marker`)
> i `ansible-doc -s ansible.builtin.fetch` (`src`, `dest`).

### Sprawdzenie (część B)
- Kiedy `template`, kiedy `lineinfile`, a kiedy `blockinfile`?
- Po co `force: false` w zadaniu `copy` z konfiguracją początkową? (co by się działo z `log_level` przy każdym
  uruchomieniu bez tej opcji?)
- (dodatkowe) Dlaczego `fetch` zapisuje pliki w `pobrane/<host>/...`, a nie od razu w `pobrane/`?

Rozwiązanie: `operacje_pliki_odpowiedz.yml`.
