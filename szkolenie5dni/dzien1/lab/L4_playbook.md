# L4 — Playbook

Część 1 po obiedzie (blok 4, 35 min): obowiązkowe kroki 1–3 (ok. 15 minut), potem dodatkowe D1–D3.
Część 2 na koniec dnia (blok 6, 20 min): obowiązkowy krok 4, potem dodatkowe D4–D6 (D6 to zadanie domowe).

Playbook to plik YAML z listą zadań. Każde zadanie to jedno wywołanie modułu z parametrami — to samo, co
w L2 robiłeś poleceniem `ansible -m ...`, tylko zapisane w pliku i wykonywane po kolei przy każdym uruchomieniu.

---

## Część 1 — pierwszy playbook (blok 4)

### Krok 1 — Uruchom i przeczytaj wynik

`pierwszy_playbook.yml` działa od razu: zadania do uzupełnienia mają na razie zastępczy `debug` z napisem `TODO`.

```bash
ansible-playbook -i inventory/hosts.yml pierwszy_playbook.yml
```

Jak czytać wynik:
- `PLAY [...]` — początek playa: na jakich hostach (`hosts: all`);
- `TASK [Gathering Facts]` — Ansible zbiera fakty o hostach (system, RAM, adresy); użyje ich zadanie „Przedstaw hosta”;
- `TASK [...]` — kolejne zadania; przy każdym hoście `ok` (nic nie zmienił) albo `changed` (zmienił);
- `PLAY RECAP` — podsumowanie: ile zadań `ok`, `changed`, `failed` na każdym hoście.

### Krok 2 — Pierwszy moduł: ping

Otwórz `pierwszy_playbook.yml` i znajdź zadanie „Sprawdz polaczenie”. Zamień zastępczy `debug` na moduł `ping`.

Było:
```yaml
    - name: Sprawdz polaczenie
      # TODO ...
      ansible.builtin.debug:
        msg: "TODO: zamien to zadanie na modul ansible.builtin.ping"
```

Ma być:
```yaml
    - name: Sprawdz polaczenie
      ansible.builtin.ping:
```

`ping` nie ma parametrów, więc po dwukropku nic nie ma. Uruchom playbook ponownie: zadanie ma status `ok`.

> W playbooku moduły zapisujemy pełną nazwą (FQCN), np. `ansible.builtin.ping`: wiadomo, z której kolekcji
> pochodzi moduł, a jego opis wypisze `ansible-doc ansible.builtin.ping`.

### Krok 3 — Katalog modułem file i idempotencja

Zadanie „Stworz katalog laboratoryjny” zamień tak samo — na moduł `file`, ten sam co w L2, krok 2:

```yaml
    - name: Stworz katalog laboratoryjny
      ansible.builtin.file:
        path: "{{ katalog_lab }}"
        state: directory
        mode: '0755'
```

- `{{ katalog_lab }}` to zmienna z sekcji `vars:` na górze playbooka (w cudzysłowie, bo wartość zaczyna się od `{{`);
- `'0755'` w apostrofach, inaczej YAML zrobi z uprawnień liczbę.

Uruchom playbook **dwa razy**. Porównaj `PLAY RECAP`: za drugim razem `changed=0` — playbook jest idempotentny.

> **Co sprawdzić, gdy coś nie działa**
> - `conflicting action statements: ansible.builtin.ping, ansible.builtin.debug` — moduł jest już wpisany,
>   ale w zadaniu został zastępczy `debug`; usuń go (razem z jego `msg`).
> - `mapping values are not allowed here` / `could not find expected ':'` — wcięcia albo brakujący dwukropek
>   (linia i kolumna są w komunikacie; wcinaj spacjami, nie tabulatorem).
> - Dodaj `-v`, żeby zobaczyć pełny wynik każdego zadania.

**Gotowe, gdy:** drugie uruchomienie daje `changed=0` i nie ma błędów.

---

### Dodatkowe (część 1)

#### D1 — Własna zmienna

Dodaj w `vars:` zmienną `powitanie` z dowolnym tekstem i wyświetl ją w zadaniu „Wyswietl powitanie”
(moduł `debug`, parametr `msg` albo `var`).

#### D2 — Wizytówka z faktów

Uzupełnij `content` w zadaniu „Zapisz wizytowke hosta do pliku”: nazwa hosta, dystrybucja i adres IP.
Nazwy faktów są w komentarzu `TODO`; wstaw je tak samo jak w zadaniu „Przedstaw hosta”.

#### D3 — Sprawdź, zanim zmienisz

```bash
ansible-playbook -i inventory/hosts.yml pierwszy_playbook.yml --syntax-check
ansible-playbook -i inventory/hosts.yml pierwszy_playbook.yml --check --diff
```

`--syntax-check` sprawdza sam plik, `--check` niczego nie zmienia na hostach, `--diff` pokazuje, co by się
zmieniło. Zmień treść wizytówki i uruchom z `--check --diff`, potem normalnie. Ile zadań jest `changed`?

> **Gdzie szukać**
> - `ansible-doc ansible.builtin.copy` — opis modułu; na końcu sekcja **EXAMPLES** z gotowymi zadaniami
>   (`/EXAMPLES` szuka, `q` kończy).
> - `ansible-doc -s ansible.builtin.copy` — tylko lista parametrów w postaci zadania do skopiowania.
> - To samo w przeglądarce: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/index.html

### Sprawdzenie (część 1)
- Czym różni się polecenie ad-hoc od playbooka?
- Z jakich części składa się play: gdzie są hosty, zmienne, zadania?
- Po czym poznajesz, że playbook jest idempotentny?
- (dodatkowe) Dlaczego zadanie z `uptime` ma `changed_when: false`?

Rozwiązanie: `pierwszy_playbook_odpowiedz.yml`.

---

## Część 2 — shell kontra moduł (blok 6)

### Krok 4 — Shell kontra moduł

`shell_kontra_modul.yml` instaluje pakiet `cowsay` dwa razy: poleceniem `apt-get` przez shell i modułem `apt`.
Niczego nie zmieniasz, tylko uruchamiasz i porównujesz:

```bash
ansible-playbook -i inventory/hosts.yml shell_kontra_modul.yml --check
ansible-playbook -i inventory/hosts.yml shell_kontra_modul.yml
ansible-playbook -i inventory/hosts.yml shell_kontra_modul.yml
```

- `--check`: zadanie `shell` jest pominięte (`skipping`) — Ansible nie wie, co zrobi polecenie, więc go nie
  uruchamia; moduł `apt` sprawdza, czy pakiet by się zainstalował.
- Drugie uruchomienie: `shell` znowu `changed`, `apt` — `ok`. Moduł sprawdza stan, polecenie wykonuje się zawsze.

**Gotowe, gdy:** wiesz, dlaczego przy drugim uruchomieniu `shell` jest `changed`, a `apt` — `ok`.

---

### Dodatkowe (część 2)

#### D4 — Pakiety w pierwszym playbooku

Dopisz na końcu `pierwszy_playbook.yml` zadanie, które zainstaluje pakiety `tree` i `jq` modułem
`ansible.builtin.apt`. Uprawnienia administratora daj tylko temu zadaniu (`become: true` na poziomie zadania).
Uruchom playbook dwa razy. Parametry: `ansible-doc ansible.builtin.apt` (`name` może być listą, `state`,
`update_cache`, `cache_valid_time`).

#### D5 — creates: polecenie, które wykona się tylko raz

Nie dla każdej operacji jest moduł. Wtedy zostaje `command` albo `shell` z parametrem `creates`: jeśli podany
plik istnieje, zadanie jest pomijane. Dopisz w `shell_kontra_modul.yml` zadanie (TODO na końcu pliku), które
wygeneruje klucz SSH tylko raz:

```bash
ssh-keygen -q -N '' -f /tmp/akademia/klucz
```

Tym samym parametrem spraw, żeby zadanie instalujące `cowsay` przez shell przestało zgłaszać zmianę.
Po zmianach drugie uruchomienie ma dać `changed=0`.

> Parametry `cmd` i `creates`: `ansible-doc ansible.builtin.command` (EXAMPLES). Jaki plik tworzy instalacja `cowsay`?
> `ansible web01 -i inventory/hosts.yml -m shell -a "dpkg -L cowsay | grep games/"`.

#### D6 — Własny playbook od zera (zadanie domowe)

Napisz nowy playbook `moj_pierwszy_playbook.yml`, który na hostach z grupy `webservers` utworzy plik
`/tmp/host_is_ready` o treści `OK`. Sposobów jest kilka: `shell` z `echo`, `copy` z `content`, `copy` z gotowego
pliku, `lineinfile`, `template`. Polecam `template` (szablon zapisz w `templates/`).

> **Jak zacząć:** skopiuj nagłówek playa z `pierwszy_playbook.yml` (`- name:`, `hosts:`, `tasks:`), zmień `hosts`
> i dopisz jedno zadanie. Parametry: `ansible-doc -s ansible.builtin.template` (`src`, `dest`).

```bash
ansible-playbook -i inventory/hosts.yml moj_pierwszy_playbook.yml
ansible webservers -i inventory/hosts.yml -m command -a "cat /tmp/host_is_ready"
```

### Sprawdzenie (część 2)
- Dlaczego zadanie z `shell` zgłasza zmianę przy każdym uruchomieniu?
- Co `--check` robi z zadaniami `shell` i `command`?
- (dodatkowe) Kiedy `command` z `creates` jest w porządku, a kiedy lepiej poszukać modułu?
- (dodatkowe) Które ze sposobów z D6 są idempotentne?

## Odpowiedzi
- `pierwszy_playbook_odpowiedz.yml` (z D1, D2 i D4)
- `shell_kontra_modul_odpowiedz.yml` (z D5)
- `moj_pierwszy_playbook_odpowiedz.yml` i `templates/host_is_ready_odpowiedz.j2`
