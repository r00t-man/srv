# Установка Kaskad PRO 3 из Honest VPN

Актуальная версия сборки: `3.3.7.26`.

Актуальный коммит установщика: `b011837`.

Источник: `https://github.com/r00t-man/srv`

## Подготовка

Выполняйте от имени `root` на чистом Ubuntu 24.04 или Debian 12/13:

```bash
apt-get update
apt-get install -y git curl ca-certificates bash gzip zstd tar iproute2 procps file
```

## Загрузка с GitHub

```bash
mkdir -p /opt/antenka
git clone --depth 1 --branch main \
  https://github.com/r00t-man/srv.git \
  /opt/antenka/honest-vpn
cd /opt/antenka/honest-vpn
```

## Проверка комплекта

```bash
grep '^KASKAD_VERSION=' offline-bundle/kaskad-pro-dev/install.sh
chmod +x offline-bundle/bin/goinstall
test -f offline-bundle/goInstaller/go-installer.sh
test -f offline-bundle/kaskad-pro-dev/install.sh
test -f offline-bundle/kaskad-pro-dev/assets/templates_catalog.json.gz
test -x offline-bundle/kaskad-pro-dev/bin/amneziawg-go-linux-amd64
test -x offline-bundle/kaskad-pro-dev/bin/awg-linux-amd64
gzip -t offline-bundle/kaskad-pro-dev/assets/templates_catalog.json.gz
echo "Комплект Honest VPN найден"
```

Ожидаемая версия:

```text
KASKAD_VERSION="3.3.7.26"
```

## Проверка сервера

```bash
LOCAL=/opt/antenka/honest-vpn/offline-bundle/bin/goinstall
bash "$LOCAL" --list
bash "$LOCAL" --ports
bash "$LOCAL" --check gokaskad
ss -lntup
```

Желательно, чтобы порты `80` и `443` были свободны. Если их занимают nginx, Xray, 3x-ui или другой VPN, возможен конфликт.

## Установка Kaskad PRO 3

Используйте ветку `dev`:

```bash
cd /opt/antenka/honest-vpn
env GOINST_LANG=ru \
  bash offline-bundle/bin/goinstall \
  --install gokaskad dev
```

Мастер может запросить домен или IP, протоколы, язык, порты и параметры каскада.

## Проверка после установки

```bash
test -x /opt/kaskad/bin/gokaskad && echo "gokaskad установлен"
test -x /opt/kaskad/bin/kaskadctl && echo "kaskadctl установлен"
grep -R "KASKAD_VERSION\|KASKAD_BRANCH" /etc/kaskad /opt/kaskad 2>/dev/null | head -30
systemctl --no-pager --type=service | grep -Ei 'kaskad|xray|awg' || true
ls -lh /opt/kaskad/bin/amneziawg-go /opt/kaskad/bin/awg 2>/dev/null
/opt/kaskad/bin/amneziawg-go --version 2>/dev/null || true
/opt/kaskad/bin/awg --version 2>/dev/null || true
```

## Обновление сборки

```bash
cd /opt/antenka/honest-vpn
git pull --ff-only origin main
grep '^KASKAD_VERSION=' offline-bundle/kaskad-pro-dev/install.sh
```

Не используйте старые URL `raw.githubusercontent.com/anten-ka/...`. Для этой сборки используется только `https://github.com/r00t-man/srv`.

Установка изменяет систему: устанавливает компоненты, создаёт конфигурации и службы Kaskad. Перед запуском убедитесь, что сервер чистый.
