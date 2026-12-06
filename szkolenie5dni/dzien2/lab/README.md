# Dzień 2 — laby

Wszystkie laby dnia 2 robisz w tym katalogu. Inventory (`inventory/hosts.yml`) i `ansible.cfg` są gotowe,
więc polecenia piszesz bez `-i inventory/hosts.yml`.

Każdy lab ma **część obowiązkową**: kilka kroków z gotowymi fragmentami kodu i krótkim wyjaśnieniem
(ok. połowa czasu bloku). Potem **dodatkowe** (D1, D2, …) w normalnej trudności: rób je, gdy skończysz
obowiązkowe; czego nie zdążysz, zrób w domu albo pomiń. Przy każdym `TODO` w playbooku jest napisane, który to krok.

| Lab | Kiedy | Temat | Obowiązkowe | Czas bloku |
|---|---|---|---|---|
| [L6, część 0](L6_0_konfiguracja.md) | blok 1 | skąd Ansible bierze ustawienia: `ansible.cfg`, `ANSIBLE_*`, opcje, zmienne, `-e` | kroki 1–3 (5 min) | 7 min |
| [L6, część A](L6_administracja.md) | blok 1 | pakiety i usługa | kroki 1–3 (15 min) | 20 min |
| [L6, część B](L6_administracja.md#część-b--pliki-konfiguracyjne-blok-2) | blok 2 | `template`, `lineinfile`; dodatkowe: `blockinfile`, `fetch` | kroki 4–5 (15 min) | 30 min |
| [L7](L7_warunki_petle.md) | blok 3 | zmienne per środowisko, `loop`, `when`; dodatkowe: `register`, `set_fact` | kroki 1–4 (15 min) | 30 min |
| [L8, część 1](L8_wdrozenie.md) | blok 4 | wdrożenie aplikacji: pakiety, kod, virtualenv | kroki 1–6 | 35 min |
| [L8, część 2](L8_wdrozenie.md#część-2--konfiguracja-i-uruchomienie-blok-5) | blok 5 | konfiguracja z szablonów, uruchomienie | kroki 7–9 (20 min) | 35 min |
| [L9](L9_handlery.md) | blok 6 | handlery; dodatkowe: `wait_for`, `pre_tasks` i `post_tasks` | kroki 1–2 (15 min) | 30 min |
| [L10](L10_tagi.md) | blok 7 | tagi; dodatkowe: `never`, playbook z asystentem AI | kroki 1–2 (10 min) | 20 min |

## Środowisko

Te same hosty co w dniu 1: web01 (grupa `dev`) i web02 (grupa `prod`), obie w grupie `webservers`.

```bash
source ~/venv-ansible/bin/activate      # Ansible z dnia 1 (L1)
cd ~/dzien2                             # albo: cd szkolenie5dni/dzien2/lab
ansible all -m ping                     # 2 × SUCCESS
```

Strony WWW hostów (od L8) otwierasz z maszyny, na której pracujesz:

```bash
curl http://localhost:8081/     # web01
curl http://localhost:8082/     # web02
```

> Ansible nie widzi hostów (`provided hosts list is empty`)? Sprawdź, czy jesteś w katalogu labu.
> W katalogu zapisywalnym dla wszystkich (np. `/mnt/c` w WSL) Ansible pomija `ansible.cfg` —
> dopisz wtedy `-i inventory/hosts.yml` albo przenieś katalog do domowego.

Masz inne hosty niż `lab-env`? Skopiuj swoje inventory z dnia 1: `cp ../dzien1/inventory/hosts.yml inventory/`
(w repozytorium: `cp ../../dzien1/lab/inventory/hosts.yml inventory/`).

## Gdy coś nie wychodzi

- Rozwiązania są obok zadań: pliki `*_odpowiedz.yml`, szablony w `templates/odpowiedz/`.
- Laby L8–L10 rozbudowują jeden playbook (`wgraj_aplikacje.yml`). Jeśli nie skończysz L8, zacznij L9 od kopii
  rozwiązania: `cp wgraj_aplikacje_odpowiedz.yml wgraj_aplikacje.yml` (szablony z `templates/odpowiedz/`).
- Zatrzymaj się i zawołaj prowadzącego, zanim spędzisz nad jednym błędem więcej niż 5 minut.
