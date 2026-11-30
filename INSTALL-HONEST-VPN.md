# Honest VPN — инструкция по установке локальной версии

Дата комплекта: 2026-11-25

Эта инструкция предназначена для локального комплекта:

```text
/opt/honestvpn/honest-vpn-fork/
```

Внутри него находятся локальные исходники продуктов, goInstaller, Kaskad PRO 3 из ветки `dev`, ядра AmneziaWG и каталог шаблонов сайта.

Важно: локальный комплект избавляет от получения исходников и goInstaller с GitHub, но не гарантирует полностью автономную установку. Во время установки могут понадобиться интернет, apt-репозитории, Docker-образы, Xray-релизы, DNS, Let's Encrypt, домен или внешний API — в зависимости от выбранного продукта.

Установку выполняйте от `root` на отдельном тестовом сервере. Не устанавливайте продукты поверх production без резервной копии и проверки занятых портов.

## 1. Что нужно подготовить

Рекомендуемая система:

- Ubuntu 24.04 LTS или Debian 12/13;
- архитектура amd64/x86_64 либо arm64/aarch64;
- root-доступ или рабочий `sudo`;
- публичный IPv4;
- открытые TCP/UDP-порты, необходимые выбранному продукту;
- домен и DNS-записи для продуктов, которым нужен домен;
- доступ к apt и внешним ресурсам, если нужные пакеты ещё не закэшированы.

Для распаковки архива нужны `tar`, `zstd`, `sha256sum` и `bash`. Эти базовые программы должны быть установлены заранее или доступны через apt.

## 2. Перенос архива на новый сервер

На компьютере оператора скопируйте архив на сервер любым безопасным способом, например:

```bash
scp honest-vpn-local-fork-2026-11-25.tar.zst root@SERVER_IP:/opt/
```

Подставьте вместо `SERVER_IP` адрес нового сервера. На самом сервере проверьте размер и контрольную сумму:

```bash
sha256sum /opt/honest-vpn-local-fork-2026-11-25.tar.zst
```

Ожидаемая SHA-256 для подготовленного архива:

```text
c218986bf71416492e8c52561c310f8577e495a6303527114d7d155410007dbb
```

Распакуйте комплект:

```bash
mkdir -p /opt
tar --zstd -xf /opt/honest-vpn-local-fork-2026-11-25.tar.zst -C /opt
cd /opt/honestvpn/honest-vpn-fork
```

Проверьте, что основные файлы на месте:

```bash
test -x offline-bundle/bin/goinstall
test -f offline-bundle/goInstaller/go-installer.sh
test -f offline-bundle/kaskad-pro-dev/install.sh
test -f offline-bundle/kaskad-pro-dev/assets/templates_catalog.json.gz
test -x offline-bundle/kaskad-pro-dev/bin/amneziawg-go-linux-amd64
test -x offline-bundle/kaskad-pro-dev/bin/amneziawg-go-linux-arm64
echo "Комплект найден"
```

Проверка каталога шаблонов:

```bash
gzip -t offline-bundle/kaskad-pro-dev/assets/templates_catalog.json.gz
```

## 3. Права на локальные скрипты

Проверьте права без запуска установщика:

```bash
chmod 755 offline-bundle/bin/goinstall
chmod 755 offline-bundle/goInstaller/go-installer.sh
chmod 755 offline-bundle/kaskad-pro-dev/install.sh
bash -n offline-bundle/bin/goinstall
bash -n offline-bundle/goInstaller/go-installer.sh
bash -n offline-bundle/kaskad-pro-dev/install.sh
```

## 4. Как работает локальный goInstaller

Используйте именно этот wrapper:

```bash
/opt/honestvpn/honest-vpn-fork/offline-bundle/bin/goinstall
```

Он автоматически задаёт:

```text
GOINST_NO_NET=1
GOINST_NO_SELF_INSTALL=1
GOINST_SRC_govless=локальный goVLESS
GOINST_SRC_gotelegram=локальный goTelegram PRO
GOINST_SRC_godns=локальный goDNS PRO
GOINST_SRC_gokaskad=локальный Kaskad PRO 3
GOINST_SRC_gowarp=локальный goWARP PRO
GOINST_SRC_goamnezia=локальный goAmnezia PRO
GOINST_REF_gokaskad=dev
KASKAD_SRC_DIR=локальный Kaskad PRO 3
```

`GOINST_NO_NET=1` запрещает goInstaller обращаться к GitHub за версиями и исходниками. Это не запрещает штатному установщику продукта скачивать apt-пакеты, Docker-образы, сертификаты или runtime-зависимости, если они ему нужны.

`GOINST_NO_SELF_INSTALL=1` не устанавливает команду `goinstall` в `/usr/local/bin`. Для локального теста запускайте wrapper по полному пути.

## 5. Первый запуск: только диагностика

Эти команды не устанавливают продукты:

```bash
cd /opt/honestvpn/honest-vpn-fork
LOCAL=/opt/honestvpn/honest-vpn-fork/offline-bundle/bin/goinstall

sudo env GOINST_LANG=ru "$LOCAL" --list
sudo env GOINST_LANG=ru "$LOCAL" --ports
sudo env GOINST_LANG=ru "$LOCAL" --check gokaskad
```

Проверка конкретного режима:

```bash
sudo env GOINST_LANG=ru "$LOCAL" --check govless pro
sudo env GOINST_LANG=ru "$LOCAL" --check gotelegram pro
sudo env GOINST_LANG=ru "$LOCAL" --check godns pro
sudo env GOINST_LANG=ru "$LOCAL" --check gowarp pro
sudo env GOINST_LANG=ru "$LOCAL" --check goamnezia pro
```

Коды `--check`:

- `0` — критических препятствий не найдено;
- `1` — найдены препятствия;
- `2` — только предупреждения.

Перед установкой изучите вывод `--ports`. Не запускайте продукт, если его порты конфликтуют с nginx, HAProxy, Xray, Docker или уже установленным VPN.

## 6. Рекомендуемый порядок установки

Устанавливайте только один продукт за раз:

1. выполнить `--ports` и `--check`;
2. сохранить вывод диагностики;
3. сделать резервную копию конфигураций;
4. запустить установку;
5. проверить результат и занятые порты;
6. только после этого переходить к следующему продукту.

Не устанавливайте одновременно несколько продуктов, если они используют один и тот же публичный порт.

## 7. Установка Kaskad PRO 3

В этом комплекте Kaskad PRO 3 — это `offline-bundle/kaskad-pro-dev`, версия `3.3.7.26`. Для него обязательно использовать ветку `dev`; не подставляйте `main`, поскольку в исходном проекте `main` относится к Kaskad PRO 2.

Сначала выполните диагностику:

```bash
LOCAL=/opt/honestvpn/honest-vpn-fork/offline-bundle/bin/goinstall
sudo env GOINST_LANG=ru "$LOCAL" --check gokaskad
```

Затем запустите установку локального Kaskad PRO 3:

```bash
sudo env GOINST_LANG=ru \
  "$LOCAL" --install gokaskad dev
```

У goKaskad режим `pro` не требуется отдельным словом: третье слово `dev` распознаётся как ветка. Во время работы установщик может задать вопросы о домене, портах, языке, узлах и параметрах каскада.

Если нужно запускать Kaskad напрямую, без goInstaller:

```bash
cd /opt/honestvpn/honest-vpn-fork/offline-bundle/kaskad-pro-dev
sudo env KASKAD_BRANCH=dev \
  KASKAD_SRC_DIR=/opt/honestvpn/honest-vpn-fork/offline-bundle/kaskad-pro-dev \
  bash ./install.sh
```

Прямой запуск меняет систему и предназначен только для фактической установки. Не выполняйте его на этапе проверки.

После установки проверьте версию и ветку:

```bash
grep -E 'KASKAD_VERSION|KASKAD_BRANCH' /etc/kaskad/config 2>/dev/null || true
test -x /opt/kaskad/bin/kaskadctl && echo "kaskadctl найден"
test -x /opt/kaskad/bin/gokaskad && echo "gokaskad найден"
```

Не считайте установку успешной только по наличию файла: проверьте состояние сервисов и тестовое подключение уже по документации Kaskad.

## 8. Установка остальных продуктов

Все команды ниже используют локальные исходники через wrapper.

goVLESS PRO:

```bash
sudo env GOINST_LANG=ru "$LOCAL" --check govless pro
sudo env GOINST_LANG=ru "$LOCAL" --install govless pro main
```

goTelegram PRO:

```bash
sudo env GOINST_LANG=ru "$LOCAL" --check gotelegram pro
sudo env GOINST_LANG=ru "$LOCAL" --install gotelegram pro main
```

goDNS PRO:

```bash
sudo env GOINST_LANG=ru "$LOCAL" --check godns pro
sudo env GOINST_LANG=ru "$LOCAL" --install godns pro main
```

goWARP PRO:

```bash
sudo env GOINST_LANG=ru "$LOCAL" --check gowarp pro
sudo env GOINST_LANG=ru "$LOCAL" --install gowarp pro main
```

goAmnezia PRO:

```bash
sudo env GOINST_LANG=ru "$LOCAL" --check goamnezia pro
sudo env GOINST_LANG=ru "$LOCAL" --install goamnezia pro main
```

Для goAmnezia в режиме `lazy` заранее подготовьте домен и число ключей:

```bash
sudo env GOINST_LANG=ru \
  GOINST_LAZY_DOMAIN=vpn.example.com \
  GOINST_LAZY_KEYS=10 \
  "$LOCAL" --install goamnezia lazy main
```

Не копируйте этот пример буквально: замените домен и количество ключей на свои значения.

## 9. Установка Lite-режимов

Если нужен Lite, сначала выполните проверку, затем замените `pro` на `lite`:

```bash
sudo env GOINST_LANG=ru "$LOCAL" --check govless lite
sudo env GOINST_LANG=ru "$LOCAL" --install govless lite main
```

Для goAmnezia доступны режимы, определяемые самим мастером: `pro`, `lite`, `lite_site` и `lazy`. Перед установкой проверьте выбранный режим через `--check`.

## 10. Особенность goWARP

goWARP может потребовать ключ провайдера. Его не следует записывать в этот файл, командную историю или отчёты. Перед запуском передайте ключ только через защищённую интерактивную процедуру продукта или временную переменную окружения:

```bash
read -rsp 'GOWARP_KEY: ' GOWARP_KEY
echo
sudo env GOWARP_KEY="$GOWARP_KEY" GOINST_LANG=ru \
  "$LOCAL" --install gowarp pro main
unset GOWARP_KEY
```

Проверьте, что ключ не попал в history, журналы CI или общий чат.

## 11. Что делать при ошибке

Сначала сохраните диагностику без секретов:

```bash
sudo env GOINST_LANG=ru "$LOCAL" --list
sudo env GOINST_LANG=ru "$LOCAL" --ports
sudo env GOINST_LANG=ru "$LOCAL" --check gokaskad
df -h
free -h
uname -a
cat /etc/os-release
```

Не отправляйте вместе с выводом:

- PAT и токены;
- приватные ключи;
- VPN-конфигурации;
- QR-коды пользователей;
- файлы `/etc/kaskad`, `/etc/xray`, `/etc/wireguard` и `.env` без предварительного удаления секретов.

Типовые причины:

- занят нужный порт;
- неподдерживаемая ОС или архитектура;
- отсутствует публичный IPv4;
- не настроен DNS;
- не хватает памяти или места;
- apt/Docker/Xray не могут получить зависимость из сети;
- запуск выбран `main` вместо `dev` для Kaskad PRO 3;
- предыдущая установка оставила конфликтующие сервисы.

## 12. Обновление

Локальный комплект фиксирует подготовленную версию. Не запускайте штатное самообновление и не используйте старые команды `curl | bash` из документации, если хотите сохранить автономность локального fork.

Для обновления сначала подготовьте новый fork, сравните версии и только потом повторяйте установку на тестовом сервере. Не заменяйте файлы работающей production-инсталляции поверх неё без отдельного плана отката.

## 13. Минимальный сценарий для Kaskad PRO 3

```bash
# 1. Перейти в локальный комплект
cd /opt/honestvpn/honest-vpn-fork
LOCAL=/opt/honestvpn/honest-vpn-fork/offline-bundle/bin/goinstall

# 2. Проверить комплект
gzip -t offline-bundle/kaskad-pro-dev/assets/templates_catalog.json.gz
bash -n offline-bundle/bin/goinstall

# 3. Проверить сервер, ничего не устанавливая
sudo env GOINST_LANG=ru "$LOCAL" --ports
sudo env GOINST_LANG=ru "$LOCAL" --check gokaskad

# 4. После резервной копии и ручного подтверждения начать установку
sudo env GOINST_LANG=ru "$LOCAL" --install gokaskad dev

# 5. После завершения проверить результат
sudo env GOINST_LANG=ru "$LOCAL" --list
sudo env GOINST_LANG=ru "$LOCAL" --ports
```

На шагах 1–3 система не должна изменяться продуктовым установщиком. Шаг 4 уже выполняет реальную установку и может изменить пакеты, сервисы, firewall, маршруты, конфигурации и файлы системы.

## 14. Контакты локальной версии

- Поддержка: `@Honest_vpn_8_bot`
- Важные ссылки и статус: `https://status.h0nest.men/`

