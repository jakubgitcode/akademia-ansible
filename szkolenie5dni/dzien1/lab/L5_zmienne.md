# L5 — Zmienne i ich priorytety (blok 5, 30 min)

Obowiązkowe: kroki 1–4 (ok. 15 minut). Potem dodatkowe — ile zdążysz.

## Cel
Zobaczyć, skąd host bierze wartość zmiennej, gdy jest ona zdefiniowana w kilku miejscach.

Ta sama zmienna `ciekawa_zmienna` czeka (zakomentowana) w kilku plikach w `inventory/`. Odkomentowujesz ją
po kolei i patrzysz, która wartość wygrywa. Od najsłabszej do najsilniejszej:

```
group_vars/all.yml        wszystkie hosty                      krok 2
group_vars/webservers.yml grupa (web01 i web02)                 D1
group_vars/prod.yml       grupa podrzędna (tylko web02)         D1
host_vars/web01.yml       jeden host                           krok 3
vars w playbooku                                               D2
-e (extra vars)           zawsze wygrywa                       krok 4
```

**Zasada ćwiczenia:** przed każdym uruchomieniem powiedz, jaki wynik przewidujesz dla web01 i web02. Potem sprawdź.

---

## Część obowiązkowa

### Krok 1 — Zmienna, której nie ma

Polecenie wyświetla zmienną na obu hostach (`{{ }}` to Jinja2 z L3):

```bash
ansible webservers -i inventory/hosts.yml -m debug -a 'msg={{ ciekawa_zmienna }}'
```

Oczekiwany błąd: `'ciekawa_zmienna' is undefined`. Zmienna jest w plikach, ale jeszcze zakomentowana:

```bash
grep -R ciekawa_zmienna inventory/
```

### Krok 2 — Wartość dla wszystkich: group_vars/all

Otwórz `inventory/group_vars/all.yml` i usuń `# ` przed `ciekawa_zmienna:` (razem ze spacją — linia ma
zaczynać się od nazwy zmiennej). Uruchom polecenie z kroku 1. Oba hosty: `z group_vars/all.yml`.

### Krok 3 — Wartość dla jednego hosta: host_vars/web01

Odkomentuj zmienną w `inventory/host_vars/web01.yml` i uruchom polecenie z kroku 1.
web01 ma teraz własną wartość, web02 — nadal tę z `all`. Host wygrywa z grupą.

Ansible pokaże zmienne hosta bez uruchamiania czegokolwiek na hostach:

```bash
ansible-inventory -i inventory/hosts.yml --host web01
ansible-inventory -i inventory/hosts.yml --host web02
```

### Krok 4 — Z linii poleceń: -e

```bash
ansible webservers -i inventory/hosts.yml -m debug -a 'msg={{ ciekawa_zmienna }}' -e 'ciekawa_zmienna="w extra vars"'
```

Zmienna podana przez `-e` wygrywa ze wszystkim — na obu hostach.

**Gotowe, gdy:** umiesz powiedzieć, dlaczego web01 i web02 mają w kroku 3 różne wartości.

> **Wynik inny niż przewidywany?**
> - Linia z `ciekawa_zmienna:` musi zaczynać się od początku linii (bez `#` i bez spacji).
> - `ansible-inventory -i inventory/hosts.yml --graph` — do jakich grup należy host (web01 i web02 są w różnych).

---

## Dodatkowe

### D1 — Grupa i grupa podrzędna

Odkomentuj zmienną w `inventory/group_vars/webservers.yml`, uruchom polecenie z kroku 1, potem to samo
z `inventory/group_vars/prod.yml`. Przed każdym uruchomieniem przewiduj wynik:
- dlaczego wartość z `webservers` widać tylko na web02?
- dlaczego `prod` zmienia tylko web02, a web01 dalej ma swoją wartość?

```bash
ansible-inventory -i inventory/hosts.yml --graph --vars     # grupy i ich zmienne w jednym widoku
```

### D2 — Zmienne w playbooku

```bash
ansible-playbook -i inventory/hosts.yml zmienne.yml
```

Odkomentuj sekcję `vars` w `zmienne.yml` i uruchom ponownie. Co wygrało: `host_vars/web01` czy `vars` w playbooku?
Na koniec:

```bash
ansible-playbook -i inventory/hosts.yml zmienne.yml -e 'ciekawa_zmienna="z linii poleceń"'
```

> Uwaga na cudzysłowy. Bez zewnętrznych `'...'` (`-e ciekawa_zmienna="z linii poleceń"`) powłoka zdejmie `"`
> i Ansible dostanie `ciekawa_zmienna=z linii poleceń` — wartością będzie samo `z`. Sprawdź!

### D3 — Wszystko jest słownikiem

```bash
ansible web01 -i inventory/hosts.yml -m debug -a 'var=hostvars[inventory_hostname]'
ansible web01 -i inventory/hosts.yml -m debug -a 'var=group_names'
```

Wśród zmiennych hosta są też te z inventory (`ansible_host`, `ansible_port`) i zmienne specjalne
(`inventory_hostname`, `group_names`). Fakty z modułu `setup` dostępne są w playbooku jako `ansible_facts`.

Pełna lista priorytetów (22 poziomy):
https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#understanding-variable-precedence

---

## Sprawdzenie
- Co wygrywa: `group_vars/all`, `host_vars/web01` czy `-e`?
- Gdzie umieścisz port aplikacji, który na jednym serwerze jest inny niż na pozostałych?
- Jak sprawdzisz, jaką wartość zmiennej dostanie host, zanim uruchomisz playbook?
- (dodatkowe) Dlaczego `group_vars/prod.yml` nie zmienia wartości na web01?

W następnych dniach poznasz kolejne miejsca definiowania zmiennych (role, `register`, `set_fact`) i ich użycie
w szablonach konfiguracji.

## Odpowiedzi
- `inventory_odpowiedz/` — wszystkie zmienne odkomentowane:
  `ansible webservers -i inventory_odpowiedz/hosts.yml -m debug -a 'msg={{ ciekawa_zmienna }}'`
- `zmienne_odpowiedz.yml`
