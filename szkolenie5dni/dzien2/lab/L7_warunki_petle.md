# L7 — Warunki, pętle, register, set_fact (blok 3, 30 min)

Obowiązkowe: kroki 1–4 (ok. 15 minut). Potem dodatkowe D1–D5 — ile zdążysz.

**Scenariusz:** web01 to środowisko **dev**, web02 to **prod**. Ten sam playbook konfiguruje oba hosty;
różnice opisują wyłącznie zmienne w `inventory/group_vars/`.

> **Gdzie szukać i co sprawdzić**
> - `when`, `loop`, `register`, `loop_control` to słowa **zadania**, nie modułu: wcinasz je tak jak nazwę modułu,
>   nie pod jego parametrami. Wcięte za głęboko dają `Unsupported parameters for (…) module: when`.
> - W `when` nie piszesz `{{ }}` — to już jest wyrażenie Jinja: `when: item.aktywny | bool`.
> - Warunek zaczynający się od cudzysłowu musi być w całości w cudzysłowie: `when: "'prod' in group_names"`.
> - Co jest w zmiennej z `register`? Wyświetl ją: `ansible.builtin.debug: var=konfigi` (albo `var: konfigi`).
> - Dokumentacja: https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_conditionals.html
>   i https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_loops.html (sekcje z przykładami).

---

## Część obowiązkowa

### Krok 1 — web02 staje się produkcją

Obejrzyj `inventory/group_vars/all.yml` (wspólne wartości domyślne) i `inventory/group_vars/dev.yml` (tylko różnice).
Wpisz do `inventory/group_vars/prod.yml` (pod `---`, komentarze możesz zostawić):

```yaml
srodowisko: prod
app_log_level: warning
app_replicas: 3
```

Sprawdź, co dostanie każdy host, zanim cokolwiek uruchomisz:

```bash
ansible-inventory --host web01      # srodowisko: dev
ansible-inventory --host web02      # srodowisko: prod, app_debug: false z all.yml
```

`srodowisko` przyda się w L8: strona aplikacji pokaże, na którym środowisku działa.

### Krok 2 — Pętla: katalogi z listy

W `petle.yml` uzupełnij zadanie „Utwórz strukturę katalogów aplikacji”:

```yaml
    - name: Utwórz strukturę katalogów aplikacji
      ansible.builtin.file:
        path: "{{ app_katalog }}/{{ item }}"
        state: directory
        mode: '0755'
      loop: "{{ katalogi_aplikacji }}"
```

`loop` wykonuje zadanie raz dla każdego elementu listy; bieżący element to `item`. `loop` jest wcięty tak jak
`ansible.builtin.file`, bo należy do zadania, nie do modułu.

```bash
ansible-playbook petle.yml
ansible webservers -m command -a "ls /opt/sklep"         # config data logs tmp
```

### Krok 3 — Warunek: plik tylko na produkcji

W `warunki.yml` uzupełnij zadanie „Oznacz serwer produkcyjny” — moduł `copy` z parametrami z `TODO` i warunkiem:

```yaml
      when: "'prod' in group_names"
```

`group_names` to lista grup, do których należy host. Uruchom:

```bash
ansible-playbook warunki.yml
```

Na web01 zadanie ma `skipping` (web01 nie jest w grupie `prod`), na web02 — `changed`.

```bash
ansible web02 -m command -a "cat /opt/sklep/PRODUKCJA"
```

### Krok 4 — Idempotencja

Uruchom `petle.yml` i `warunki.yml` drugi raz — oczekiwany wynik: `changed=0`.

**Gotowe, gdy:** web02 ma plik `PRODUKCJA`, web01 nie, a drugie uruchomienia dają `changed=0`.

---

## Dodatkowe

### D1 — Pętla z warunkiem: użytkownicy (`petle.yml`)

Zadanie „Utwórz użytkowników aplikacji (tylko aktywnych)”: moduł `user`, pętla po liście słowników
`uzytkownicy_aplikacji` (`item.name`, `item.comment`, `item.shell`), tylko aktywni (`when: item.aktywny | bool`),
z czytelnym logiem (`loop_control: label`).

```bash
ansible webservers -m command -a "id deploy"
ansible webservers -m command -a "id stazysta"      # oczekiwany błąd: tego użytkownika nie ma
```

### D2 — register w pętli (`petle.yml`)

Zadanie „Zgłoś brakujące pliki”: pętla po `konfigi.results`, warunek `not item.stat.exists`. Zanim zaczniesz,
wyświetl `konfigi` (`debug` z `var: konfigi`) i znajdź w wyniku `item` i `stat.exists`.

### D3 — Pozostałe warunki (`warunki.yml`)

1. `ncdu` tylko na rodzinie Debian (`ansible_facts.os_family`).
2. Komunikat trybu debug, gdy `app_debug` jest prawdą (`| default(false) | bool`).
3. Ostrzeżenie o małej ilości RAM na produkcji: **lista warunków** (wszystkie muszą być spełnione).

Przeanalizuj wynik: które zadania mają `skipping` na web01, a które na web02 — i dlaczego?

### D4 — set_fact (`warunki.yml`)

Zadanie „Wylicz własne zmienne hosta”: dwie zmienne wyliczone z `register` i faktów (podpowiedź w `TODO`).
Ostatnie zadanie playbooka pokaże je zamiast `?`.

### D5 — Konfiguracja per środowisko: `konfiguracja_srodowisk.yml`

1. `/etc/szkolenie/app_env.conf` ze wspólnego szablonu `templates/app_env.conf.j2` (obejrzyj `default()`
   i `ternary()`).
2. Flaga kopii zapasowej tylko na produkcji.

```bash
ansible-playbook konfiguracja_srodowisk.yml
ansible webservers -m command -a "cat /etc/szkolenie/app_env.conf"
```

Priorytety zmiennych w praktyce (dzień 1, L5):

```bash
ansible-playbook konfiguracja_srodowisk.yml -e app_port=9999      # -e wygrywa ze wszystkim
ansible webservers -m command -a "grep port /etc/szkolenie/app_env.conf"
ansible-playbook konfiguracja_srodowisk.yml                       # powrót do wartości z inventory
```

---

## Sprawdzenie
- Skąd web02 „wie”, że jest produkcją? (dwie odpowiedzi: grupa i zmienna)
- Co to jest `item` i skąd bierze wartość?
- (dodatkowe) Dlaczego `when: app_debug` bez `| bool` to pułapka? (podpowiedź: `-e app_debug=false` daje napis
  `"false"`; ansible-core 2.19+ zatrzyma się błędem „Conditionals must have a boolean result”, starsze wersje
  uznawały go za prawdę)
- (dodatkowe) Co zawiera `item.item` w pętli po `konfigi.results`?
- (dodatkowe) Czym różni się zmienna z `register` od zmiennej z `set_fact`? Jak długo żyją?

Rozwiązania: `petle_odpowiedz.yml`, `warunki_odpowiedz.yml`, `konfiguracja_srodowisk_odpowiedz.yml`,
`inventory/group_vars/prod_odpowiedz.yml`.
