# L3 — YAML i Jinja2 (blok 3, 30 min)

Obowiązkowe: kroki 1–3 (ok. 15 minut). Potem dodatkowe — ile zdążysz; reszta w domu.

## Cel
Czytać dane w YAML (listy, słowniki) i wstawiać je do tekstu wyrażeniami Jinja2 `{{ }}`.
Tego samego zapisu użyjesz od jutra w każdym playbooku i szablonie konfiguracji.

## Środowisko
Ten lab wykonujesz **lokalnie** (`hosts: localhost`) — nie potrzebujesz hostów web01 i web02.

> Ansible wypisze ostrzeżenie `provided hosts list is empty, only localhost is available` — to oczekiwane.

---

## Część obowiązkowa

### Krok 1 — Przeczytaj dane (3 min)

Otwórz `dane.yml`. Dwa rodzaje struktur:
- **lista** — elementy z myślnikiem `- ...`, liczone od 0 (np. `pakiety`),
- **słownik** — pary `klucz: wartość` (np. `aplikacja`).

Odpowiedz w głowie: czym jest `uzytkownicy`? (podpowiedź: lista, której elementy są słownikami)

### Krok 2 — Dostęp do danych (7 min)

Otwórz `struktury_danych.yml`. Zadanie 1 jest rozwiązane jako przykład:

```yaml
msg: "Aplikacja {{ aplikacja.nazwa }} w wersji {{ aplikacja.wersja }}"
```

Uruchom playbook (działa od razu, w miejscach do uzupełnienia wypisuje `TODO`):

```bash
ansible-playbook struktury_danych.yml
```

Uzupełnij **zadania 2 i 3**: zamień słowo `TODO` w `msg` na wyrażenie Jinja2. Wzory:

```yaml
{{ slownik.klucz }}           # klucz słownika:          aplikacja.nazwa
{{ lista[0] }}                # pierwszy element listy:   pakiety[0]
{{ lista[0].pole }}           # pole pierwszego elementu: uzytkownicy[0].uid
```

Uruchamiaj playbook po każdej zmianie. Oczekiwany wynik zadania 2: `Drugi pakiet to: postgresql`.

### Krok 3 — Filtry (5 min)

Filtr przerabia wartość: `{{ wartość | filtr }}`. Otwórz `jinja_filtry.yml` i uzupełnij **zadania 1 i 2**:

```yaml
{{ opis_projektu | default('brak opisu') }}   # wartość zastępcza, gdy zmiennej nie ma
{{ pakiety | join(', ') }}                     # lista → jeden tekst
```

```bash
ansible-playbook jinja_filtry.yml
```

Oczekiwany wynik zadania 2: `Pakiety: nginx, postgresql, redis`.

**Gotowe, gdy:** zadania 2–3 w `struktury_danych.yml` i 1–2 w `jinja_filtry.yml` wypisują dane zamiast `TODO`.

---

## Dodatkowe

### D1 — Reszta zadań

- `struktury_danych.yml`, zadania 4–6: grupy anny, baza prod (spróbuj obu zapisów: `srodowiska.prod.db_host`
  i `srodowiska['prod']['db_host']`), pętla po użytkownikach (`item.name`).
- `jinja_filtry.yml`, zadania 3–7: `length`, `upper`, `map(attribute='name')`, `selectattr('aktywny')`,
  `srodowiska.keys()`. Po `map` i `selectattr` dopisz `| list`, inaczej zobaczysz `<generator object ...>`.

Sprawdź też, że plik jest poprawnym YAML-em: `python3 -c "import yaml; print(yaml.safe_load(open('dane.yml')))"`.

### D2 — Pętla w szablonie (albo zadanie domowe)

Otwórz `templates/raport.txt.j2` i uzupełnij miejsca `TODO`. Playbook `generuj_raport.yml` wygeneruje z szablonu plik.

```bash
ansible-playbook generuj_raport.yml
cat /tmp/akademia/raport.txt
```

Składnia pętli w szablonie:
```jinja2
{% for element in lista %}
 - {{ element.pole }}
{% endfor %}
```

### D3 — Przykłady ze slajdów

Dwa przykłady, które prowadzący pokazał przed filtrami. Zmieniaj zmienne i uruchamiaj:

```bash
ansible-playbook jinja_w_playbooku.yml                 # {{ }} w argumentach modułów
ansible-playbook konfiguracja.yml                      # szablon templates/aplikacja.conf.j2 → /tmp/aplikacja.conf
cat /tmp/aplikacja.conf
ansible-playbook konfiguracja.yml                      # 2. raz: changed=0
ansible-playbook konfiguracja.yml -e aplikacja_port=9090 --check --diff
```

---

## Sprawdzenie
- Jak dostać się do elementu listy, a jak do klucza słownika w Jinja2?
- Po co filtr `default()` i przed jakim błędem chroni?
- (dodatkowe) Co zwraca `uzytkownicy | map(attribute='name')` i po co na końcu `| list`?
- (dodatkowe) Czym różni się `{{ }}` od `{% %}`?

## Odpowiedzi
- `struktury_danych_odpowiedz.yml`
- `jinja_filtry_odpowiedz.yml`
- `templates/raport_odpowiedz.txt.j2` — test: `ansible-playbook generuj_raport.yml -e szablon=raport_odpowiedz.txt.j2`
