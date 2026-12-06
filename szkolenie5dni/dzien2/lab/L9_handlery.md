# L9 — Handlery, wait_for, pre_tasks i post_tasks (blok 6, 30 min)

Obowiązkowe: kroki 1–2 (ok. 15 minut). Potem dodatkowe D1–D3 — ile zdążysz.

**Problem z L8:** Apache restartuje się przy każdym uruchomieniu playbooka, także wtedy, gdy nic się nie zmieniło.
Na produkcji to przerwa w działaniu aplikacji przy każdym wdrożeniu. Restart ma się wykonać tylko wtedy,
gdy zmieniła się konfiguracja albo kod.

Pracujesz dalej na swoim `wgraj_aplikacje.yml`. Nie skończyłeś L8? `cp wgraj_aplikacje_odpowiedz.yml wgraj_aplikacje.yml`
(w tej kopii szablony są w `templates/odpowiedz/`).

---

## Część obowiązkowa

### Krok 1 — Restart jako handler

Handler to zadanie, które czeka, aż ktoś je powiadomi (`notify`). Wykonuje się raz, po wszystkich zadaniach,
i tylko wtedy, gdy powiadamiające zadanie coś zmieniło (`changed`).

1. Zadanie „Zrestartuj Apache” zamień na zadanie, które tylko pilnuje, żeby usługa działała:

   ```yaml
       - name: Apache działa i startuje z systemem
         ansible.builtin.service:
           name: apache2
           state: started
           enabled: true
   ```

2. Na końcu playa dodaj sekcję `handlers:` — wciętą tak samo jak `tasks:` (2 spacje), nie wewnątrz `tasks`:

   ```yaml
     handlers:
       - name: Restartuj Apache
         ansible.builtin.service:
           name: apache2
           state: restarted
   ```

3. Do zadań, po których Apache musi wczytać zmiany, dopisz `notify: Restartuj Apache` — na poziomie zadania,
   tak jak `loop` i `when` w L7. Przykład:

   ```yaml
       - name: Wgraj konfigurację aplikacji
         ansible.builtin.template:
           src: templates/config.cfg.j2
           dest: "{{ aplikacja_katalog }}/config.cfg"
           mode: '0644'
         notify: Restartuj Apache
   ```

   Zadania do powiadomienia: kod, virtualenv, trzy szablony, `a2ensite`, `a2dissite` (i port, jeśli zrobiłeś D2 w L8).

```bash
ansible-playbook wgraj_aplikacje.yml --syntax-check
ansible-playbook wgraj_aplikacje.yml        # changed=0, handler się nie wykonuje
```

### Krok 2 — Zmiana wersji: handler w akcji

W sekcji `vars` zmień `aplikacja_wersja` na `"1.1"` i uruchom:

```bash
ansible-playbook wgraj_aplikacje.yml
curl http://localhost:8081/                 # Wersja: 1.1
```

Obserwuj: zmienia się tylko konfiguracja, a na końcu `RUNNING HANDLER [Restartuj Apache]` na obu hostach.
Uruchom jeszcze raz: `changed=0`, handler się nie wykonuje.

**Gotowe, gdy:** po zmianie wersji handler wykonuje się raz, a przy kolejnym uruchomieniu wcale.

> **Co sprawdzić, gdy coś nie działa**
> - `The requested handler 'Restartuj apache' was not found` — nazwa w `notify` musi być dokładnie taka jak `name`
>   handlera (wielkość liter też).
> - Handler się nie wykonał po zmianie — `notify` wcięty pod parametrami modułu zamiast na poziomie zadania.

---

## Dodatkowe

### D1 — Czekanie na aplikację: wait_for

Po restarcie Apache potrzebuje chwili, zanim zacznie przyjmować połączenia. Dodaj drugi handler i wywołaj go
z pierwszego (handler też może mieć `notify`):

```yaml
    - name: Restartuj Apache
      ansible.builtin.service:
        name: apache2
        state: restarted
      notify: Czekaj na aplikację

    - name: Czekaj na aplikację
      ansible.builtin.wait_for:
        port: "{{ aplikacja_port }}"
        timeout: 30
```

### D2 — pre_tasks i post_tasks

Dodaj do playa dwie sekcje (na poziomie `tasks:`):

- `pre_tasks:` — zadanie `ansible.builtin.debug` z komunikatem, co i gdzie wdrażasz, np.
  `"{{ aplikacja_nazwa }} {{ aplikacja_wersja }} → {{ inventory_hostname }}"`;
- `post_tasks:` — test po wdrożeniu: `ansible.builtin.uri` z `url: "http://localhost:{{ aplikacja_port }}/health"`
  (moduł zgłasza błąd, gdy odpowiedź nie ma kodu 200).

Zmień wersję na `"1.2"` i uruchom. Przeczytaj wynik od góry i zapisz kolejność:
`pre_tasks` → `tasks` → handlery → `post_tasks`. Handlery wykonują się na końcu każdej sekcji, więc test
w `post_tasks` sprawdza aplikację już po restarcie.

### D3 — Pułapka: błąd po zmianie

1. Zmień wersję na `"1.3"` i na końcu `tasks` dopisz zadanie, które zawsze kończy się błędem:
   `ansible.builtin.command: /bin/false` (nazwa: „Symulowany błąd”).
2. Uruchom: konfiguracja się zmienia, potem błąd. Handler **nie** wykonuje się na hostach z błędem.
3. Usuń zadanie z błędem i uruchom ponownie: `changed=0`, handler też się nie wykonuje — konfiguracja już jest
   na miejscu, więc nic go nie powiadamia.
4. `curl http://localhost:8081/` — strona nadal pokazuje starą wersję: Apache działa ze starą konfiguracją.

Jak temu zapobiec: `--force-handlers` (handlery wykonują się mimo błędu) albo `force_handlers: true` w playu.
Naprawa po fakcie: restart ręczny `ansible webservers -b -m ansible.builtin.service -a "name=apache2 state=restarted"`.

---

## Sprawdzenie
- Ile razy wykona się handler, gdy powiadomią go trzy zadania na tym samym hoście?
- Dlaczego zadanie „Apache działa i startuje z systemem” zostaje, skoro restart robi handler?
- (dodatkowe) Dlaczego test z `post_tasks` widzi aplikację po restarcie, choć handler jest zdefiniowany na końcu playa?
- (dodatkowe) Do czego służy `wait_for` i co by się stało bez niego, gdyby aplikacja startowała 10 sekund?
- (dodatkowe) Co robi `meta: flush_handlers`? (dokumentacja: „Handlers: running operations on change”)

Rozwiązanie: `wgraj_aplikacje_odpowiedz_handlers.yml` (z D1 i D2, bez D3).
