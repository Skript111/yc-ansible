# yc-ansible

Ansible-плейбук подготовки виртуальной машины к деплою контейнерного приложения.

Полная документация проекта: https://github.com/Skript111/devops-diploma

## Что делает `playbooks/docker.yml`

1. Обновляет кеш `apt`, ставит базовые пакеты (`ca-certificates`, `curl`, `gnupg`).
2. Подключает официальный репозиторий Docker (GPG-ключ в `/etc/apt/keyrings/docker.asc`).
3. Устанавливает `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`,
   `docker-compose-plugin`.
4. Включает и запускает сервис `docker`.
5. Добавляет пользователя (`ubuntu`) в группу `docker`.
6. Создаёт каталог приложения `/opt/app` (владелец — `ubuntu`).
7. Кладёт `/usr/local/bin/cr-login.sh` — логин в Yandex Container Registry
   IAM-токеном сервисного аккаунта ВМ из metadata-сервиса
   (`169.254.169.254/computeMetadata/v1/instance/service-accounts/default/token`);
   на диске ВМ секретов нет.
8. Проверяет: `docker version`, `docker compose version`, запуск тестового контейнера
   `hello-world` и успешность его вывода.

Плейбук идемпотентен: повторный запуск ничего не ломает.

## Структура

```
ansible.cfg                 # inventory, отключение host_key_checking, pipelining
inventory/
├── hosts.example.yml       # пример (копируется в hosts.yml)
└── hosts.yml               # реальный inventory (в .gitignore)
playbooks/
└── docker.yml              # основной playbook
.github/workflows/
└── ansible.yml             # запуск playbook из GitHub Actions (workflow_dispatch)
```

## Запуск

### Вариант 1. Локально (WSL / Linux)

Ansible не работает на Windows напрямую — используется WSL (Ubuntu) или любой Linux.

```bash
# в WSL: поставить ansible
sudo apt update && sudo apt install -y ansible sshpass   # или: pip install ansible-core

# скопировать SSH-ключ в WSL
mkdir -p ~/.ssh && cp /mnt/c/Users/<user>/.ssh/yc_diploma* ~/.ssh/ && chmod 600 ~/.ssh/yc_diploma

git clone https://github.com/Skript111/yc-ansible.git && cd yc-ansible
cp inventory/hosts.example.yml inventory/hosts.yml   # вписать IP ВМ и путь к ключу
ansible-playbook playbooks/docker.yml
```

Dry-run:

```bash
ansible-playbook playbooks/docker.yml --check --diff
```

### Вариант 2. GitHub Actions

В репозитории → Actions → **Ansible — подготовка ВМ** → Run workflow.

Нужны секреты репозитория (Settings → Secrets and variables → Actions):

| Секрет | Значение |
|---|---|
| `VM_HOST` | публичный IP ВМ (`terraform output vm_external_ip` из `yc-terraform`) |
| `VM_USER` | `ubuntu` |
| `VM_SSH_KEY` | приватный SSH-ключ ВМ (`~/.ssh/yc_diploma`) |

Workflow генерирует `inventory/hosts.yml` из секретов, ставит `ansible-core` и запускает
`ansible-playbook playbooks/docker.yml`.

## Проверка

```bash
ssh -i ~/.ssh/yc_diploma ubuntu@<VM_IP> \
  "docker --version && sudo docker compose version && ls -ld /opt/app && ls -l /usr/local/bin/cr-login.sh"
```

Проверить логин в реестр (сервисный аккаунт ВМ привязан в `yc-terraform`, роль
`container-registry.images.puller`):

```bash
ssh -i ~/.ssh/yc_diploma ubuntu@<VM_IP> "sudo /usr/local/bin/cr-login.sh"
```

