# L12 — Ansible Galaxy i kolekcje (blok 3, 30 min)

Obowiązkowe: kroki 1–3 (ok. 15 minut). Potem dodatkowe D1–D3.

**Po co:** bazy danych nie piszemy od zera — weźmiemy gotową rolę z Ansible Galaxy. Zanim jej użyjemy (L13),
instalujemy ją z przypiętą wersją i sprawdzamy, jakie ma parametry.

---

## Część obowiązkowa

### Krok 1 — requirements.yml i miejsce instalacji

Przeczytaj `requirements.yml`: rola `geerlingguy.mysql` w wersji 6.5.0 i kolekcja `community.mysql`
w wersji co najmniej 5.0.0, ale poniżej 6.0.0. Wersje są przypięte, żeby za miesiąc ten sam projekt zainstalował
to samo.

W `ansible.cfg` są dwie linie, które kierują instalację do katalogu projektu:

```ini
roles_path = galaxy/roles
collections_path = galaxy/collections
```

Każdy projekt ma wtedy własne wersje zależności, a `galaxy/` jest w `.gitignore` — do repozytorium trafia tylko
`requirements.yml`.

### Krok 2 — Instalacja

```bash
ansible-galaxy install -r requirements.yml
ansible-galaxy role list
```

Rola trafia do `galaxy/roles/geerlingguy.mysql`. Przy kolekcji zobaczysz `Nothing to do. All requested
collections are already installed`: pakiet `ansible` zainstalowany przez pip ma już `community.mysql`
(skąd — w D1).

### Krok 3 — Parametry roli

Roli z Galaxy nie zmieniasz — podajesz jej parametry, tak jak `aplikacja_nazwa` w L11. Listę parametrów
z wartościami domyślnymi ma `defaults/main.yml` roli:

```bash
less galaxy/roles/geerlingguy.mysql/defaults/main.yml       # wyjście: q
```

Znajdź w nim te zmienne — w L13 ustawisz je w `group_vars/databases.yml`:

| Zmienna | Do czego |
|---|---|
| `mysql_root_password` | hasło roota MySQL |
| `mysql_bind_address` | adres, na którym MySQL przyjmuje połączenia |
| `mysql_databases` | lista baz do utworzenia (jeden element: `name: …`) |
| `mysql_users` | lista użytkowników (`name`, `password`, `host`, `priv`) |

Opis każdej zmiennej jest w `galaxy/roles/geerlingguy.mysql/README.md`, w sekcji „Role Variables”.

**Gotowe, gdy:** `ansible-galaxy role list` pokazuje `geerlingguy.mysql, 6.5.0`, a Ty wiesz, gdzie są parametry roli.

---

## Dodatkowe

### D1 — Skąd jest kolekcja i pełne nazwy modułów

```bash
ansible-galaxy collection list community.mysql      # skąd: katalog site-packages pakietu ansible
pip show ansible | head -2                          # ansible = ansible-core + zestaw kolekcji
ansible-doc community.mysql.mysql_db | head -5
```

`community.mysql.mysql_db` to: przestrzeń nazw `community`, kolekcja `mysql`, moduł `mysql_db`.
Ansible ostrzega, że moduł przeniesiono do `ansible.mysql.mysql_db` i w `community.mysql` 6.0.0 stara nazwa zniknie.
Rola `geerlingguy.mysql` 6.5.0 wciąż używa starych nazw — stąd górna granica wersji w `requirements.yml`.
Te same ostrzeżenia zobaczysz w L13 przy instalacji bazy.

> Z samym `ansible-core` (bez pakietu `ansible`) — np. w kontenerach AWX — `ansible-galaxy install` pobierze
> kolekcję do `galaxy/collections`. Dlatego `requirements.yml` wymienia ją mimo to.

### D2 — Przeczytaj rolę, zanim jej użyjesz

```bash
tree galaxy/roles/geerlingguy.mysql
less galaxy/roles/geerlingguy.mysql/tasks/main.yml
```

1. Jak rola obsługuje różne dystrybucje? (podpowiedź: `include_tasks` z `when` w `tasks/main.yml`)
2. Czym ta rola różni się od Twojej roli `aplikacja`? (pliki zadań, obsługiwane systemy, `meta/main.yml`)

### D3 — Galaxy w przeglądarce

Na <https://galaxy.ansible.com> wyszukaj `geerlingguy mysql`: wersje, data ostatniego wydania, liczba pobrań,
link do repozytorium z kodem i zgłoszeniami błędów. Tak oceniasz, czy rolę ktoś utrzymuje.

---

## Sprawdzenie
- Dlaczego wersje w `requirements.yml` są przypięte?
- Gdzie szukasz parametrów roli z Galaxy?
- (dodatkowe) Co oznaczają trzy części nazwy `community.mysql.mysql_db`? Co się stanie bez górnej granicy wersji
  przy wydaniu `community.mysql` 6.0.0?
- (dodatkowe) Co jest w pakiecie `ansible`, a czego nie ma w `ansible-core`?
- (dodatkowe) Jakie trzy rzeczy sprawdzasz w roli z Galaxy, zanim jej użyjesz?
