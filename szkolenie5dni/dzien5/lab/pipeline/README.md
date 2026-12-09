# Ansible w pipeline: AWX, Ascender, Jenkins, GitHub Actions

**Dodatkowe, do przeczytania** (po L19 albo po L20). Ten sam projekt (`projekt/`) i to samo wdrożenie
co w L19, tylko uruchamiane z innego narzędzia. Pliki z przykładami:

| Plik | Narzędzie | Gdzie trafia w repozytorium projektu |
|---|---|---|
| [`Jenkinsfile.PRZYKLAD`](Jenkinsfile.PRZYKLAD) | Jenkins | `Jenkinsfile` |
| [`wdrozenie.github.PRZYKLAD.yml`](wdrozenie.github.PRZYKLAD.yml) | GitHub Actions | `.github/workflows/wdrozenie.yml` |
| [`../jakosc/ci.PRZYKLAD.yml`](../jakosc/ci.PRZYKLAD.yml) (L20) | GitHub Actions | `.github/workflows/test.yml` (sam test, bez wdrożenia) |

W obu przykładach sedno jest to samo polecenie, które znasz z dnia 4:

```bash
ansible-playbook -i inventories/prod site.yml \
  -e ansible_ssh_private_key_file=<klucz z poświadczeń> \
  --vault-id prod@<plik z hasłem z poświadczeń> \
  -e aplikacja_wersja=1.1
```

Klucz podajemy przez `-e ansible_ssh_private_key_file=…`, a nie `--private-key`: inventory ustawia
`ansible_ssh_private_key_file` samo, a zmienna z inventory wygrywa z opcją wiersza poleceń. Wygrywa z nią tylko `-e`.

## To samo pojęcie w czterech narzędziach

| W projekcie | AWX / Ascender | Jenkins | GitHub Actions |
|---|---|---|---|
| repozytorium z `site.yml` | Project | Pipeline script from SCM | repozytorium z workflow |
| `inventories/prod/hosts.yml` | Inventory (źródło z projektu) | plik w repozytorium (`-i`) | plik w repozytorium (`-i`) |
| klucz SSH, hasło vault | Credentials (Machine, Vault) | Credentials (`withCredentials`) | Secrets środowiska |
| `-e aplikacja_wersja=1.1` | Survey | `parameters` | `workflow_dispatch: inputs` |
| kto może wdrożyć na prod | RBAC: Execute na szablonie | `input` z `submitter` + uprawnienia do zadania | Environment `prod`: Required reviewers |
| co noc o 2:00 | Schedule | `triggers { cron(…) }` | `on: schedule` |
| kto, co, wynik | Jobs (log każdego zadania) | Build History | zakładka Actions |
| gdzie biegnie Ansible | kontener execution environment | agent Jenkinsa | runner (GitHuba albo własny) |
| test przed wdrożeniem | osobny szablon w Workflow | etap `ansible-lint` w tym samym pipeline | job `test` (`needs: test`) |

Ascender (CIQ) to fork AWX: te same obiekty, ten sam interfejs i ta sama kolekcja `awx.awx`.
GitLab CI wygląda prawie jak GitHub Actions: `.gitlab-ci.yml`, zmienne CI/CD typu File na klucz i hasło vault,
`when: manual` i chronione środowiska zamiast Required reviewers.

## Kiedy co

- **AWX / Ascender / AAP** — Ansible jest głównym narzędziem, uruchamia go wiele osób, także spoza zespołu
  (przycisk, ankieta, uprawnienia per szablon, inventory z chmury z synchronizacją). Koszt: Kubernetes
  i kolejny system do utrzymania. AAP — z pomocą techniczną Red Hata.
- **Jenkins** — firma już go ma i wdraża nim aplikacje. Ansible staje się jednym z etapów: build → test →
  wdrożenie. Uprawnienia per zadanie wymagają wtyczek (Matrix Authorization, Role-based Authorization Strategy).
- **GitHub Actions / GitLab CI** — kod i przeglądy zmian są już w GitHubie albo GitLabie, wdrożenie to
  kolejny workflow obok testów. Do hostów w sieci firmowej potrzebny jest własny runner w tej sieci.

Wszędzie zostaje to samo: projekt w gicie, wersje zależności przypięte w `requirements.yml`, hasła w poświadczeniach
narzędzia (nie w repozytorium), test (`ansible-lint`, Molecule) przed wdrożeniem, prod tylko po zatwierdzeniu.

## Pytania

- Gdzie w każdym z czterech narzędzi leży hasło vault prod i kto może je odczytać?
- Kolega uruchamia wdrożenie na prod z `--check`. Jak to zrobić w Jenkinsie, a jak w AWX?
- Co się stanie, gdy dwie osoby uruchomią wdrożenie naraz? Co w przykładach przed tym chroni?
