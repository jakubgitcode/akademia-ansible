# Kolejność handlerów: pre_tasks, roles, tasks, post_tasks, kilka ról (L11, krok 10)

W dniu 2 (L9) handlery były w jednym playu bez ról. Tu zobaczysz, co się dzieje, gdy w playu są role, zależności
ról i role wołane z `tasks`. Osobny mały projekt: tylko `localhost`, zadania to `ansible.builtin.debug`, więc
nic się nie instaluje i każde uruchomienie trwa kilka sekund. Każde zadanie zgłasza zmianę (`changed_when: true`),
żeby każde `notify` naprawdę powiadamiało handler.

```
kolejnosc_handlerow/
├── site.yml            pre_tasks, roles, tasks, post_tasks i handlery między nimi
├── flush.yml           meta: flush_handlers; import_role a include_role w tasks
├── ta_sama_nazwa.yml   pułapka: dwie role z handlerem o tej samej nazwie
└── roles/
    ├── system/         rola wspólna: zależność ról baza i www (meta/main.yml)
    ├── baza/           handlery: „Restartuj baza”, „Przeładuj konfigurację”
    └── www/            handlery: „Restartuj www”, „Przeładuj konfigurację” (ta sama nazwa co w baza)
```

```bash
cd ~/dzien3/kolejnosc_handlerow
ansible-playbook site.yml
ansible-playbook flush.yml
ansible-playbook ta_sama_nazwa.yml
```

## 1. site.yml — sekcje playa

Wynik (same nagłówki zadań):

```
TASK [Pre_tasks — przed rolami]
RUNNING HANDLER [Handler playa]                  ← koniec pre_tasks: handlery z pre_tasks
TASK [system : Ustawienia systemu]               ← zależność roli baza, przed nią
TASK [baza : Konfiguracja baza]
TASK [www : Konfiguracja www]                    ← system drugi raz się NIE wykonuje
TASK [Tasks — po rolach]                         ← tasks idą zaraz po rolach, bez handlerów pomiędzy
RUNNING HANDLER [baza : Restartuj baza]          ← handlery z ról i tasks razem, na końcu tasks
RUNNING HANDLER [system : Przeładuj system]
RUNNING HANDLER [www : Restartuj www]
RUNNING HANDLER [Handler playa]                  ← drugi raz w tym playu: powiadomiony znowu w tasks
TASK [Post_tasks — po handlerach z ról i tasks]
```

Zasady:

| Co | Jak działa |
|---|---|
| Sekcje playa | `pre_tasks` → handlery → **`roles` + `tasks`** → handlery → `post_tasks` → handlery |
| `roles:` i `tasks:` | to jedna sekcja: handlery z ról czekają, aż skończą się też `tasks` |
| Kilka ról w `roles:` | po kolei, w kolejności z listy; handlery dopiero po wszystkich rolach i `tasks` |
| Zależności (`meta/main.yml`) | rola z `dependencies` wykonuje się przed rolą, która jej potrzebuje |
| Ta sama rola dwa razy w `roles:` lub w zależnościach | wykonuje się raz (system jest zależnością baza i www). Inne parametry albo `allow_duplicates: true` w `meta/main.yml` = drugi raz. `include_role`/`import_role` w `tasks` wykonuje rolę zawsze, także ponownie |
| Handler powiadomiony kilka razy | raz na sekcję (`Restartuj baza`: z roli i z `tasks`, wykonany raz) |
| Ten sam handler w kilku sekcjach | może się wykonać kilka razy w playu (`Handler playa`: po `pre_tasks` i po `tasks`) |
| Kolejność handlerów | według tego, gdzie handler jest zdefiniowany, **nie** według kolejności `notify` |
| Handler z innego playa | błąd: `The requested handler '…' was not found`. Handlery należą do playa |

> Nie polegaj na kolejności handlerów z różnych ról. Tu handler roli baza wykonał się przed handlerem jej
> zależności system, a w `flush.yml` jest odwrotnie. Gdy kolejność ma znaczenie (np. najpierw przeładuj bazę,
> potem aplikację), niech jeden handler powiadamia drugi (`notify` w handlerze, jak `Czekaj na aplikację` w L9)
> albo wstaw `meta: flush_handlers` w odpowiednim miejscu.

## 2. flush.yml — handlery wcześniej i role w tasks

```
TASK [system : Ustawienia systemu]
TASK [baza : Konfiguracja baza]                  ← import_role: zadania roli wklejone w tasks
TASK [Wykonaj teraz handlery powiadomione do tej pory]
RUNNING HANDLER [system : Przeładuj system]      ← meta: flush_handlers: teraz, nie na końcu tasks
RUNNING HANDLER [baza : Restartuj baza]
TASK [Rola www przez include_role (system już był)]
TASK [www : Konfiguracja www]
TASK [Ostatnie zadanie tasks]
RUNNING HANDLER [www : Restartuj www]            ← bez flush: na końcu tasks
```

- `import_role` i `include_role` w `tasks` to zwykłe zadania: handlery ich ról wykonują się na końcu `tasks`
  albo przy `meta: flush_handlers`.
- `meta: flush_handlers` wykonuje handlery powiadomione **do tej pory**. Potrzebne, gdy kolejne zadanie wymaga
  już przeładowanej usługi, np. test `uri` w środku `tasks`.
- Rola może mieć `meta: flush_handlers` we własnych `tasks/main.yml`. Wtedy wykonuje wszystkie powiadomione
  handlery, także z wcześniejszych ról.

## 3. ta_sama_nazwa.yml — pułapka: ta sama nazwa w dwóch rolach

Role baza i www mają handler „Przeładuj konfigurację” (częste przy rolach pisanych z jednego wzorca).

```
TASK [baza : Zmiana w baza, po której trzeba przeładować konfigurację]
TASK [www : Zmiana w www, po której trzeba przeładować konfigurację]
TASK [Wykonaj powiadomione handlery (1)]
RUNNING HANDLER [www : Przeładuj konfigurację]   ← tylko www! baza powiadomiła handler roli www
TASK [Powiadom handler konkretnej roli]
TASK [Wykonaj powiadomione handlery (2)]
RUNNING HANDLER [baza : Przeładuj konfigurację]  ← notify: "baza : Przeładuj konfigurację"
TASK [Powiadom temat „przeładuj wszystko” (handlery o tej samej nazwie)]
TASK [Wykonaj powiadomione handlery (3)]
RUNNING HANDLER [www : Przeładuj konfigurację]   ← listen też nie pomaga: znowu tylko www
TASK [Powiadom temat „restartuj wszystko” (handlery o różnych nazwach)]
RUNNING HANDLER [baza : Restartuj baza]          ← listen przy różnych nazwach: oba
RUNNING HANDLER [www : Restartuj www]
```

Przy dwóch handlerach o tej samej nazwie Ansible używa ostatniego wczytanego, bez ostrzeżenia. Konfiguracja bazy
się zmieniła, a przeładowała się tylko aplikacja. Jak tego uniknąć:

1. **Nazwy handlerów z nazwą roli**, np. „Restartuj baza” zamiast „Restartuj usługę”. To ta sama zasada co
   prefiks `aplikacja_` w zmiennych roli (L11, krok 4).
2. Handler konkretnej roli: `notify: "baza : Przeładuj konfigurację"`. Cudzysłów jest obowiązkowy, bo bez niego
   YAML zrobi z `baza : …` słownik i Ansible przerwie playbook błędem `unhashable type`.
3. `listen` (wspólny temat dla kilku handlerów) tylko przy różnych nazwach handlerów.

## Sprawdzenie

- Handler powiadomiony w roli z `roles:` — wykona się przed `tasks` czy po?
- Dwie role w `roles:` wymagają tej samej roli w `dependencies`. Ile razy wykona się ta rola?
- W jakiej kolejności wykonają się dwa handlery, jeśli zadanie ma `notify: [B, A]`, a w `handlers:` jest najpierw
  A, potem B?
- Dlaczego „Przeładuj konfigurację” z roli baza nie wykonał się w kroku 1 pliku `ta_sama_nazwa.yml`?

Dokumentacja: „Handlers: running operations on change” (sekcje „Controlling when handlers run”,
„Naming handlers”) i „Roles” (sekcja „Using role dependencies”).
