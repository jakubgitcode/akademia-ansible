# L2 — Polecenia ad-hoc i moduły (blok 2, 30 min)

Obowiązkowe: kroki 1–3 (ok. 15 minut). Potem dodatkowe — w dowolnej kolejności, ile zdążysz.

## Cel
Uruchomić na hostach kilka modułów prosto z linii poleceń i zobaczyć idempotencję: drugie wykonanie tej samej
operacji niczego nie zmienia.

Polecenie ad-hoc to jedno zadanie bez pliku playbooka. Schemat:
```
ansible <hosty lub grupa> -i <inventory> -m <moduł> -a "<parametry modułu>" [--become]
```

Moduł to mały program, który Ansible kopiuje na host przez SSH, uruchamia z Twoimi parametrami i odbiera
wynik: `SUCCESS` (nic nie zmienił), `CHANGED` (zmienił) albo `FAILED`.

---

## Część obowiązkowa

### Krok 1 — command i shell

```bash
ansible webservers -i inventory/hosts.yml -m command -a "uptime"
ansible webservers -i inventory/hosts.yml -m shell -a "date; whoami"
ansible webservers -i inventory/hosts.yml -m command -a "date; whoami"
```

Ostatnie polecenie kończy się błędem. `command` uruchamia **jeden** program, bez powłoki, więc nie rozumie `;`,
`|` ani `>`. `shell` oddaje całe polecenie powłoce na hoście. Domyślnie używaj `command`: jest prostszy
i bezpieczniejszy.

### Krok 2 — Moduł file i idempotencja

Utwórz katalog na obu hostach:

```bash
ansible webservers -i inventory/hosts.yml -m file -a "path=/tmp/akademia state=directory mode=0755"
```

Uruchom **to samo polecenie drugi raz** i porównaj:
- 1. raz: `CHANGED` (żółty), bo katalogu nie było,
- 2. raz: `SUCCESS` (zielony), `"changed": false`, bo katalog już jest.

To jest idempotencja: moduł opisuje stan („ma być katalog”), a nie czynność („utwórz katalog”).
Parametry modułu znajdziesz w dokumentacji: `ansible-doc -s ansible.builtin.file`.

### Krok 3 — apt i become

Instalacja pakietu wymaga uprawnień administratora:

```bash
ansible webservers -i inventory/hosts.yml -m apt -a "name=tree update_cache=true cache_valid_time=3600"
ansible webservers -i inventory/hosts.yml -m apt -a "name=tree update_cache=true cache_valid_time=3600" --become
```

Pierwsze polecenie kończy się błędem (brak uprawnień). `--become` uruchamia moduł przez `sudo`.
Uruchom drugie polecenie jeszcze raz. Jaki jest teraz status?

**Gotowe, gdy:** `file` i `apt` przy drugim uruchomieniu dają `SUCCESS`.

---

## Dodatkowe

### D1 — Fakty: co Ansible wie o hostach

```bash
ansible all -i inventory/hosts.yml -m setup -a "filter=ansible_distribution*"
ansible all -i inventory/hosts.yml -m setup -a "filter=ansible_memtotal_mb"
```

Jaka jest dystrybucja na hostach i ile mają pamięci? Bez `filter` zobaczysz wszystkie fakty.

### D2 — Dokumentacja modułu

```bash
ansible-doc ansible.builtin.file          # pełny opis; parametry path i state; na końcu EXAMPLES (/ szuka, q kończy)
ansible-doc -l ansible.builtin           # lista modułów jednej kolekcji
```

Znajdź moduł, który kopiuje plik na host, i moduł, który zarządza użytkownikami.

> Samo `ansible-doc -l` (wszystkie kolekcje) kończy się dziś błędem
> `'_AnsibleTaggedDict' object has no attribute 'strip'`. Powód: kolekcja `google.cloud` w pakiecie `ansible`
> 14.6 i 15.0 (stan na 18.11.2026). Lista dla wybranej kolekcji działa.

### D3 — copy i sprawdzenie przed zmianą

```bash
ansible webservers -i inventory/hosts.yml -m copy -a "content='Zarzadzane przez Ansible' dest=/tmp/akademia/info.txt"
ansible webservers -i inventory/hosts.yml -m copy -a "content='Nowa tresc' dest=/tmp/akademia/info.txt" --check --diff
ansible webservers -i inventory/hosts.yml -m command -a "cat /tmp/akademia/info.txt"
```

`--check` niczego nie zmienia na hostach, `--diff` pokazuje, co by się zmieniło. Jaka treść jest w pliku?

### D4 — Cudzysłowy: gdzie rozwija się zmienna

```bash
ansible webservers -i inventory/hosts.yml -m shell -a 'echo "$USER na $(hostname)"'
ansible webservers -i inventory/hosts.yml -m shell -a "echo $USER na $(hostname)"
```

Wynik jest różny:
- `'...'` — `$USER` rozwija powłoka na hoście docelowym (np. `ubuntu na web01`);
- `"..."` — `$USER` i `$(hostname)` rozwija Twoja powłoka, zanim uruchomi się Ansible; oba hosty wypiszą
  dane **Twojego** komputera.

Sposób Ansible: zmienna przekazana przez `-e` i wstawiona szablonem Jinja2:

```bash
ansible webservers -i inventory/hosts.yml -m file \
  -a "path=/tmp/akademia/stworz_mnie_{{ moj_user }} state=directory" -e moj_user=TWOJE_IMIE
ansible webservers -i inventory/hosts.yml -m command -a "ls /tmp/akademia"
```

### D5 — raw: bez Pythona na hoście

```bash
ansible webservers -i inventory/hosts.yml -m raw -a "ps ux"
```

`raw` wysyła polecenie przez SSH bez Pythona na hoście. Przydaje się np. do instalacji Pythona na nowym serwerze.

---

## Sprawdzenie
- Czym różnią się `command` i `shell`? Którego używasz domyślnie?
- Co robi flaga `--become`?
- Dlaczego przy drugim uruchomieniu `file` i `apt` dostajesz `SUCCESS`, a nie `CHANGED`?
- (dodatkowe) Którą wersję cudzysłowów wybierzesz, żeby `$USER` oznaczał użytkownika na hoście docelowym?
