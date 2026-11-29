# Ответ goKaskad pro на запрос goInstaller (shield, адреса узлов каскада), 04.11.2026

Ответ на `REQUEST-kaskad-dev-cascade-nodes.md`. Номера разделов совпадают с номерами вопросов. Ссылки «файл:строка» даны так:
- 3.x — ветка dev = test, коммит `ca0687d0`, выпуск 3.3.7.16. Пути от корня репозитория: `install.sh`, `lib/kaskad/...`.
- 2.x — ветка main, коммит `05e2c1a6`, выпуск 2.13.2. Почти весь код — один файл `install.sh`.

Во всех примерах адреса только служебные (203.0.113.x, 2001:db8::, example.com). Секреты заменены на `…`.

**Коротко**
- В 3.x машиночитаемый список уже есть: `kaskadctl gw exits --json` (поля `addr` и `ip`, начиная с 3.3.7.16). Его дополняют `kaskadctl fwd list --json` (пересылки) и `kaskadctl gw addresses --json` (собственные адреса узла). Адресов клиентов в этих трёх командах нет.
- В 2.x команды с JSON нет. Узлы — это цели DNAT в `iptables -t nat` с комментарием `kaskad:`.
- Все связи с выходами открывает узел РФ. Входящие на узел РФ — только от клиентов, администратора и Let's Encrypt.
- Важное для блока ВК (§3.2). Трафик клиентов через выход AmneziaWG проходит хуки forward и output узла РФ с адресом сайта в `daddr`. Поэтому `vk_forward` и `vk_output` режут ВК клиентам и без раздельной маршрутизации, если выход — AmneziaWG. Через выходы VLESS, Hysteria2 и TrustTunnel адрес сайта на узле РФ не виден.
- Команду `nodes --json` и проверку по вашей таблице добавим в следующей версии, если решит владелец. Сейчас у нас пауза после выпуска (§7).

---

## 1. Где лежат адреса узлов

### 3.x — надёжные машиночитаемые источники

Эти команды мы держим стабильными. Ответ — JSON. При ошибке команда возвращает `{"ok": false, "error", "code", "data"}` и ненулевой код выхода (`lib/kaskad/gw/cli.py:55–62`, `:105–110`). Команда `/usr/local/bin/kaskadctl` — ссылка на `/opt/kaskad/bin/kaskadctl` (`install.sh:13145–13147`, `lib/kaskad/paths.py:77`).

**1) `kaskadctl gw exits --json` — все выходы пула.** Это главный источник.
- Код: `cmd_exits` — `lib/kaskad/gw/cli.py:636`, строка в JSON — `exits.public()` — `lib/kaskad/gw/exits.py:1779`.
- Ответ: `{"ok": true, "exits": [...], "ru_exits": [...], "subs": [...], "default_route": {...}, "groups": [...]}`.
  - `exits` — зарубежные выходы (файл `upstream.txt`).
  - `ru_exits` — выходы российских групп (файл `upstream-ru.txt`).
- Поля строки, нужные вам:

| Поле | Что это |
|---|---|
| `id` | постоянный id выхода (`e-` + 10 hex) |
| `kind` | `awg`, `xray` или `bad` (ключ не разобран) |
| `proto` | `awg`, `vless`, `hysteria2`, `shadowsocks`, `trojan`, `tt` |
| `role` | `abroad` или `ru` |
| `iface` | `kawgN` у AmneziaWG |
| `mark` | метка выхода |
| `enabled` | выход включён |
| `group`, `tier` | группа и уровень (`t1`, `t2`, …) |
| `host` | сервер из ключа, как записан: `203.0.113.10:51820`, `exit.example.com:443`. IPv6 у старых ключей бывает **без скобок**: `2001:db8::10:51820`, последняя группа — порт. |
| `addr` | новое в 3.3.7.16: то же, IPv6 всегда в скобках: `[2001:db8::10]:51820`. `""` — адрес неизвестен. |
| `ip` | новое в 3.3.7.16: `v4`, `v6`, `name` (в ключе имя, §4) или `null` |

- Берите `addr`. Хост — то, что в квадратных скобках; иначе часть до единственного `:`; иначе вся строка (`host_only`, `exits.py:1675`).
- В 3.3.3 – 3.3.7.15 полей `addr` и `ip` нет, есть только `host`.
- Адресов клиентов здесь нет. Секретов тоже: ключ, UUID и пароли в JSON не попадают.
- `subs[].domain` — домен подписки выходов. Ключи подписки уже стоят в `exits` со своими адресами.

**2) `kaskadctl fwd list --json` — пересылки («мосты», DNAT).**
- Код: `lib/kaskad/cli_fwd.py:28` → `forwards.list_forwards` (`lib/kaskad/forwards.py:58`).
- Поля `forwards[]`: `proto`, `port`, `to`, `to_port`, `name`, `origin`, `added`. `to` — IPv4 цели (проверка `lib/kaskad/state.py:103`).
- Работает только на движке `nft`. На узле, обновлённом с 2.x, который остался на движке `legacy`, команда отвечает кодом 5 (`UnsupportedError`, `forwards.py:26–27`). Тогда пересылки — это правила iptables 2.x, их разбор описан ниже.
- Цель бывает частным адресом (сосед в сети хостера). Оставляйте только глобальные адреса.
- Адресов клиентов нет.

**3) `kaskadctl gw addresses --json` — собственные адреса узла РФ.**
- Код: `lib/kaskad/gw/cli.py:294`.
- Поля:
  - `addresses[]`: `ip`, `iface`, `origin` (`iface`, `nat`, `manual` или `host`), `primary`, `client`;
  - `mip.pool[]`: `id`, `name`, `kind`, `src` — с какого своего IPv4 узел ходит к каждому выходу (`mip.exit_src`, `lib/kaskad/gw/mip.py:136`).
- Это не узлы для проверки на узле РФ. Это адреса, которые надо **разрешить на выходах** (§2, §7).
- IPv6 узла: `ip -6 -o addr show scope global`.

**4) `kaskadctl gw policy --json` — группы и уровни.**
- Здесь только id выходов, без адресов: `groups[].tiers[].exits` (`lib/kaskad/gw/policy.py:124`, `:181`).
- Хранится в `state.json` → `exit_policy`.
- По практике каскада (§6) уровень `t1` — ключи по IPv6, `t2` «IPv4 · резерв» — те же выходы по IPv4. Названия уровней задаёт человек, поэтому опирайтесь на `addr` и `ip`, а не на имя уровня.

**5) Живой адрес ног AmneziaWG (что реально стоит в ядре).**
- Команда: `/etc/kaskad/egress/awg/awg show all endpoints`. С модулем ядра подходит и системный `awg`.
- Берите **только** интерфейсы `kawg[0-9]+`. Пример строки: `kawg1	[2001:db8::10]:51820`.
- У интерфейсов входов (`kgw-wg`, `kgw-awg*`, …) пиры — **клиенты**. Эти строки не берите.

### 3.x — внутренние файлы

Это для понимания. Не разбирайте их: формат меняется, внутри секреты.

| Файл | Что внутри | Адреса | Клиенты |
|---|---|---|---|
| `/etc/kaskad/egress/upstream.txt` (`paths.py:33`) | пул выходов, один ключ на строку: `vless://…`, `awg://<base64>`, `tt://…` и другие ссылки | IP, имя, IPv6, порт — внутри ключа, рядом секреты | нет |
| `/etc/kaskad/egress/upstream-ru.txt` (`paths.py:34`) | выходы российских групп, до 32 (`exits.py`, `RU_MAX`) | то же | нет |
| `/etc/kaskad/egress/subs.json` (`gw/exitsubs.py:6`, `:117`) | подписки выходов; URL — секрет | домен подписки | нет |
| `/etc/kaskad/egress/tofu-pins.json` (`paths.py:31`) | закреплённые сертификаты выходов VLESS TLS, ключ `host:port\|sni` | имя или IP, порт | нет |
| `/etc/kaskad/egress/awg/.kawgN.conf` и `.kawgN.env` (`install.sh:10607–10617`) | конфиг ноги; `Endpoint` уже IP; внутри PrivateKey | IP, порт | нет |
| `/etc/kaskad/gw/xray.json`, `/etc/kaskad/gw/ttc/<id>.toml` | конфиги xray и клиентов TrustTunnel, с секретами | адреса выходов | нет |
| `/etc/kaskad/gw/exits.json` | снимок здоровья по id выхода | адресов не держит | нет |
| `/etc/kaskad/state.json` (`paths.py:25`, 0600) | основное состояние: входы, пользователи, `forwards[]`, `exit_policy`, `gateway.addresses` | цели пересылок, свои адреса узла; адресов выходов нет (`gw/model.py:1–40`) | нет |
| `/etc/kaskad/aliases`, `/etc/kaskad/monitors/` | наследие 2.x, 3.x их читает (ниже) | IPv4 | нет |
| `/run/kaskad/live.json`, метрики, сессии, журнал входов | живые данные сборщика | — | **да**, не читайте |

### 2.x

В 2.x пул выходов (`upstream.txt`) обслуживает **только бота**: «Прокси для API Telegram». Трафик клиентов в 2.x — это пересылки ядра (DNAT) на цели.

**1) Цели пересылок — главный источник.**
- Команда: `iptables -t nat -S PREROUTING`, строки `DNAT` с комментарием `kaskad:<порт>:<proto>`.
- Разбор у нас: `get_rules_list` (`install.sh:416`) и `get_target_ips` (`:426`). Правила ставит `install.sh:479–490`.
- Пример строки: `-A PREROUTING -p udp -m udp --dport 51820 -m comment --comment "kaskad:51820:udp" -j DNAT --to-destination 203.0.113.20:51820`
- Сохраняются через `netfilter-persistent save` (`:384`) в `/etc/iptables/rules.v4`.
- Только IPv4 (`validate_ip`, `:194`).
- Старые правила без комментария `migrate_dnat_comments` (`:621`) и `adopt_free_kaskad_rules` (`:652`) переводят на комментарий при запуске. Чужие DNAT без `kaskad:` не берите.
- Адресов клиентов нет.

**2) `/etc/kaskad/aliases`** (`:15`, запись — `set_alias_full`, `:70`).
- Формат строки: `203.0.113.20=Мост FI|заметка|FI|провайдер`.
- Это подписи целей. Может остаться адрес уже удалённой цели. Клиентов нет.

**3) `/etc/kaskad/monitors/<ip>.conf`** (`:14`, запись — `add_monitor`, `:991`).
- Строки: `MON_IP="203.0.113.20"`, `MON_INTERVAL=…`, `MON_THRESHOLD=…`, `MON_COOLDOWN=…`.
- Обычно это те же цели. Администратор может добавить любой IPv4.

**4) `/etc/kaskad/egress/upstream.txt`** (`:1711`).
- Ключи выходов бота с секретами. Разбирать не советуем.
- Живые ноги бота видны так: `/etc/kaskad/egress/awg/awg show all endpoints`, интерфейсы `kawgN`.

### Можем ли добавить `nodes --json`

Да, в следующей версии, по решению владельца. Сейчас пауза после выпуска 3.3.7.16, новых задач не начинаем. Предложение формы — §7.

## 2. Кто кому открывает соединение

Узел РФ сам открывает все связи с выходами, целями, подписками и проверками. К узлу РФ подключаются только клиенты, администратор и Let's Encrypt. Обмена ключами между серверами нет: ключ выхода вставляет человек в мастере, в панели, в SSH-меню или через `kaskadctl gw exit-add < ключ`.

| Связь | Кто открывает | Порт и протокол | v4 / v6 | Где сработает защита |
|---|---|---|---|---|
| Узел РФ → выход AmneziaWG (нога `kawgN`) | узел РФ | UDP, порт из `Endpoint` ключа | как в ключе: литерал IPv6 → v6, IPv4 → v4, имя → сначала IPv4 (§4) | на выходе: новый входящий с адреса узла РФ, `scan4`. На узле РФ: `vk_output`, если выход в `vk4` |
| Узел РФ → выход VLESS / Hysteria2 / Shadowsocks / Trojan (xray) | узел РФ: `kaskad-gw-xray` для клиентов, `kaskad-egress` для бота | TCP (VLESS Reality или TLS, обычно 443 или 8443), Hysteria2 — UDP | литерал — как есть; имя — только IPv4 (§4) | то же |
| Узел РФ → выход TrustTunnel | узел РФ (`kaskad-gw-ttc@<id>`) | HTTP/2 по TCP или HTTP/3 по UDP, порт из ключа | как в ключе | то же |
| Проверка живости ноги AWG | узел РФ, через саму ногу | внутри: TCP 443 к публичным DNS Cloudflare, Google, Quad9 (`exits.py:1–30`). Снаружи — тот же UDP к выходу | — | как у ноги |
| Проверка выходов xray | узел РФ, через сам выход | HTTP generate_204 внутри туннеля | — | как у выхода |
| Сверка сертификата выхода VLESS TLS (TOFU) | узел РФ напрямую | TCP/TLS на `host:port` ключа | как в ключе | на выходе: новый входящий |
| Пересылка («мост», DNAT; 2.x и 3.x) | клиент → узел РФ; ядро узла РФ → цель, с подменой адреса (masquerade) | TCP/UDP, порт пересылки | только IPv4 | на цели: новый входящий с адреса узла РФ. На узле РФ: `vk_forward`, если цель в `vk4` |
| Мониторинг целей (2.x и 3.x, `kaskad-monitor`) | узел РФ | ICMP, затем TCP-подключение к `ip:port` (`install.sh` 2.x `:1074`) | IPv4 | на цели |
| Подписки выходов (`kaskad-exit-sub.timer`) | узел РФ напрямую, `curl -L` | HTTPS, TCP 443 или порт URL | по системному резолверу | — |
| Списки правил RoscomVPN (`kaskad-gw-rules.timer`) | узел РФ напрямую, GitHub или jsDelivr (`lib/kaskad/rules/source.py:1–20`) | HTTPS 443 | v4 / v6 | — |
| Бот | узел РФ → API Telegram (long polling, `lib/kaskad/bot/telegram.py:182`), через выходы (`kaskad-egress`, SOCKS `127.0.0.1:10808`) или через `BOT_PROXY` | TCP 443 | v4 | — |
| Панель | администратор → узел РФ | по умолчанию только через SSH-туннель; открытый режим — HTTPS на своём порту; режим за nginx — 443 с доменом (`lib/kaskad/panel/conf.py:1–30`) | v4 / v6 | вход узла РФ |
| Сертификат по IP или домену (ACME http-01) | Let's Encrypt → узел РФ | TCP 80 (`lib/kaskad/ipcert/__init__.py:5`) | v4, v6 при AAAA | вход узла РФ: если адреса проверки LE попадут в `scan4`, сертификат не выпустится |
| Клиенты → узел РФ | клиент | порты в списке под таблицей | v4; v6 — когда выбраны адреса IPv6 узла (`in6`) | вход узла РФ |
| Связь по IPv6 и резерв по IPv4 | узел РФ | тот же выход двумя ключами: литерал IPv6 (уровень `t1`) и IPv4 (уровень `t2`) | v6 и v4 | на выходе — оба адреса узла РФ |

Порты входов клиентов по умолчанию:

| Вход | Порт |
|---|---|
| WireGuard | 51820/udp (`gw/inbounds/wg.py:142`) |
| AmneziaWG | случайный 30000–60999/udp (`gw/inbounds/awg.py:68`) |
| OpenVPN | 1194, udp и tcp (`openvpn.py:219`) |
| OpenConnect | 4443 (`ocserv.py:129`) |
| IKEv2 и L2TP поверх IPsec | 500 и 4500/udp |
| PPTP | 1723/tcp + GRE |
| SSTP | 4433/tcp (`accel.py:110`) |
| VLESS | 443 или 8443/tcp (`vless.py:70`) |
| Hysteria2 | 443 или 8443/udp (`hy2.py:51`) |
| SOCKS5 | 1080/tcp (`socks5.py:144`) |
| TrustTunnel | случайный высокий, tcp + udp |
| Общий 443 | nginx stream (`kaskad-gw-sni`) разбирает соединения по SNI на наши локальные службы |

Что из этого важно для вашей защиты:
- **На узле РФ** ответы выходов, целей и подписок — это обратное направление соединения, которое открыл узел. Правило `ct direction original drop` их не режет.
  - Исключение — UDP ноги AWG без keepalive. Мы ставим `PersistentKeepalive = 25` (`install.sh:9077–9082`). Если ключ задаёт 0, запись conntrack может истечь. Тогда пакет выхода (например, повторное рукопожатие) придёт как новое входящее и будет отброшен, если выход в `scan4`.
- **На выходах** с вашей защитой узел РФ — это новый входящий. Его надо держать в `allow4` и `allow6` или в исключениях. Узнать адреса узла РФ сам выход не может: обмена нет. Источник адресов — `kaskadctl gw addresses --json` на узле РФ (`addresses[]` и `mip.pool[].src`) и `ip -6 addr`.
  - Пиры в `awg show` у goAmnezia — это и узел РФ, и прямые клиенты выхода. По одним только пирам их не различить.
- **Блок ВК на узле РФ** режет и наши исходящие к выходу или цели, если её адрес в `vk4`. Это возможно у российских выходов в российских облаках (`upstream-ru.txt`). Зарубежные выходы туда вряд ли попадут.

## 3. Пересылка и маршрутизация на узле РФ

### 3.1. Наши таблицы, хуки и приоритеты (3.x)

Таблица `ip kaskad` и `ip6 kaskad6`. Описание целиком — `lib/kaskad/gw/net.py:13–95`.

| Цепочка | Хук, приоритет | Код | Что делает |
|---|---|---|---|
| `gw_pre` | filter prerouting **-150** | `net.py:237` | метки маршрута устройств, TPROXY в xray, защита от подмены |
| `gw_edge` | filter prerouting -149 | `gw/edgenet.py:82` | счётчики на входе |
| `gw_dns` | nat prerouting -102 | `net.py:241` | DNS клиентов → наш dnsmasq |
| `gw_fwd` | filter forward -4 | `net.py:238` | выключатель (kill switch), пропуск путей шлюза |
| `gw_out` | filter output -4 | `net.py:239` | защита локальных портов xray |
| `gw_post` | nat postrouting 100 | `net.py:240` | masquerade |
| `fwd_pre` | nat prerouting -101 | `lib/kaskad/nft.py:98–100` | DNAT пересылок |
| `fwd_count` | filter forward -5 | `nft.py:98–100` | счётчики пересылок |
| `fwd_post` | nat postrouting 101 | `nft.py:98–100` | masquerade пересылок |
| `gw_fwd6`, `gw_out6` | forward и output -4 | `net.py:261–263` | — |
| `gw_pre6` | prerouting -150 | `net.py:264–265` | только когда выбраны адреса IPv6 узла |
| `gw_cap6` | input -4 | `net.py:266–267` | — |
| `gw_tun6` | prerouting -151 | `lib/kaskad/gw/v6net.py:74–77` | IPv6 внутри туннеля (V6T), включается из панели |
| `gw_post6` | nat postrouting 100 | `v6net.py:74–77` | snat для IPv6 внутри туннеля |

В 2.x вместо nft — iptables:
- `filter INPUT` — ACCEPT по комментарию `kaskad:<порт>:<proto>`;
- `nat PREROUTING` — DNAT;
- `nat POSTROUTING -o <внешний интерфейс>` — MASQUERADE `kaskad:masq`;
- `FORWARD` — пропуск к цели и обратно (`install.sh:479–490`).

Ещё в 3.x:
- **iptables:** правило `kaskad:compat` в FORWARD и `kaskad:compat-in` в INPUT пропускает наши соединения по `ct mark` (`lib/kaskad/compat.py:19–36`). Это нужно на машинах с ufw или Docker. С IPv6 внутри туннеля есть копии в ip6tables.
- **Метки:**
  - meta mark — младшие 16 бит;
  - выходы AWG — `256+N` (таблица маршрутов `256+N`);
  - пул через балансировщик xray — `0x200` (TPROXY `127.0.0.1:12345`);
  - напрямую — `0x201`;
  - узел — `0x202`;
  - блок — `0x2ff`;
  - выход xray — `0x300+N` (TPROXY `127.0.0.1:12400+N`);
  - ответы — `0x10000` (`REPLY_MARK`, `net.py:277`);
  - ct mark — старший байт `0x4b000000` (`lib/kaskad/nft.py:96`).
  - Просьба: не меняйте meta mark и ct mark в своих цепочках.
- **ip rule:** один блок своих pref начиная с 4000 (`RULE_HOME`, `net.py:2281`; устройство блока — `:2255–2300`).
  - Таблица 200 — TPROXY (`net.py:270`).
  - Таблица 199 — выключатель, `unreachable default` (`:271`).
  - Таблица `256+N` — нога `kawgN` (`ip rule fwmark 256+N`).
  - В 2.x правила `fwmark 256+N table 256+N` есть только у ног бота (`install.sh` 2.x `:2411–2450`).

Конфликта по смыслу с вашими цепочками нет:
- Ваши `incoming`, `vk_forward` и `vk_output` только пропускают, отбрасывают или отвечают отказом.
- Цепочки с одинаковым приоритетом в разных таблицах выполняются в порядке регистрации. У нас `gw_pre` -150 и ваша `incoming` -150 — порядок между ними не задан, и это неважно.
- Drop или reject в любой базовой цепочке окончателен. Accept в нашей цепочке ваши не пропускает.
- Пакеты клиентов из туннелей (интерфейсы `kgw-*`, адреса 10.x и 100.64.x) проходят вашу `incoming` с частными адресами в `saddr`, `scan4` их не трогает.

### 3.2. Идут ли российские сайты, в том числе ВК, напрямую с узла РФ

**Да, у устройств с профилем «Россия напрямую» (`ru_direct`).**
- Входы ядра (WG, AWG, OpenVPN, OpenConnect, IKEv2, L2TP, PPTP, SSTP) — так:
  - адреса из списков (`gw_ru`) и адреса российских доменов, которые dnsmasq кладёт в `gw_ru_dns`, получают метку `0x201`;
  - пакет уходит пересылкой ядра через основной интерфейс узла;
  - ваш `vk_forward` его режет.
- Входы xray (VLESS, SOCKS5, Hysteria2, TrustTunnel) — так:
  - правила xray «напрямую» по доменам и `geoip direct` ведут в outbound `direct` (freedom, `UseIPv4`, `lib/kaskad/gw/xray.py:454`);
  - соединение открывает процесс xray;
  - ваш `vk_output` его режет.
- Списки — RoscomVPN: geoip `direct`, geosite `category-ru` и другие (`lib/kaskad/rules/lists.py:1–20`). Сети ВК в них российские.
- Значения по умолчанию:
  - новый узел — «всё через выход», пока человек не дал согласие (`lib/kaskad/rules/rfgate.py:12–17`);
  - установка без терминала с `KASKAD_CONFIRM_NOT_RF=1` включает «Россию напрямую» (`install.sh:103445`);
  - обновлённый узел сохраняет прежнее «Россия напрямую»;
  - значение по умолчанию в модели — `ru_direct` (`lib/kaskad/gw/model.py:80`).
- **Российские группы (T15):** Россия идёт через российский выход (`gw_rx`, `upstream-ru.txt`), а не напрямую.

**Важно: без «Россия напрямую» ВК тоже может резаться на узле РФ — это зависит от типа выхода.**

| Путь трафика клиента | Что видит узел РФ | Блок ВК |
|---|---|---|
| Вход ядра → выход **AmneziaWG** (нога `kawgN`) | пакет проходит хук forward с `daddr` = адрес сайта и только потом шифруется в ноге | `vk_forward` (без условия на `oif`) режет ВК, хотя трафик идёт за рубеж |
| Вход xray (VLESS, SOCKS5, Hysteria2, TrustTunnel) → выход AWG | xray открывает соединение к сайту с меткой `256+N` (freedom + sockopt mark, `xray.py:16–17`); хук output видит `daddr` = сайт | `vk_output` режет |
| Любой вход → выход xray или TrustTunnel | вход ядра попадает по TPROXY в локальный xray (это input, не forward). Наружу уходит соединение к адресу выхода. | ВК не режется |

Если цель — «ВК закрыт только при прямом выходе с узла РФ», то в `vk_forward` нужно условие по выходному интерфейсу (`oifname != "kawg*"`). С `vk_output` для xray так не получится: узел не видит, куда пойдёт сокет. Можно смотреть на `meta mark` (`256…511` — выход AWG), но это наша внутренняя деталь. Лучше договориться об этом через интерфейс из §7.

IPv6: `vk4` — только IPv4. Если включён IPv6 внутри туннеля (V6T), российские IPv6-сайты у «Россия напрямую» уходят напрямую (`gw_post6`, snat), и `vk4` их не видит. Outbound `direct` у xray ходит только по IPv4.

### 3.3. Юниты, из которых выходит трафик клиентов

**3.x, узел РФ** — трафик уходит из процесса (cgroup службы):

| Юнит | Что |
|---|---|
| `kaskad-gw-xray.service` | xray шлюза. Входы VLESS, SOCKS5, Hysteria2. Мост TrustTunnel. Выходы VLESS, Hysteria2, Shadowsocks, Trojan. `direct` для входов xray. Соединения через ноги AWG (метка). DNS клиентов через пул. |
| `kaskad-gw-ttc@<id>.service` | клиент TrustTunnel на каждый выход `tt://`, пользователь `kaskad-ttc` (`lib/kaskad/gw/exit_tt.py:1–25`) |
| `kaskad-leg@kawgN.service` | нога AmneziaWG на `amneziawg-go`: шифрованный UDP к выходу. С модулем ядра (`kaskad-gw-awgkmod.service`) UDP шлёт ядро, cgroup службы у него нет. |
| `kaskad-egress.service` | xray бота, только API Telegram, не клиенты, но к тем же выходам |

Пересылка ядра, без процесса:
- входы `kaskad-gw-wg`, `kaskad-gw-awg1/2/3`, `kaskad-gw-ovpn-udp/-tcp`, `kaskad-gw-ocserv`;
- `kaskad-gw-ipsec` (strongSwan, IKEv2 и L2TP);
- `kaskad-gw-accel` (accel-ppp: L2TP, PPTP, SSTP).

Их расшифрованный трафик уходит пересылкой ядра: напрямую (`0x201`) или в ногу `kawgN`. Если выход xray, трафик идёт по TPROXY в `kaskad-gw-xray`. Отдельных процессов hysteria или awg-quick у нас нет.

Список юнитов — `install.sh:12991` (`K3_UNITS`). Все наши юниты — `kaskad-*`.

**2.x, узел РФ:**
- Трафик клиентов — только пересылка ядра (DNAT), процесса нет.
- `kaskad-egress.service` — xray и ноги `amneziawg-go`, их поднимает `ExecStartPre=--egress-awg-up` в cgroup этой службы (`install.sh` 2.x `:2199–2219`). Только трафик бота.
- `kaskad-bot.service` (`:1690`), `kaskad-monitor.service` (`:1031`), `kaskad-egress-probe.timer` (`:2861–2874`).

**Выходы** — это юниты goAmnezia Pro и goVLESS, не наши. По нашей практике каскада:
- у goVLESS — `x-ui` и `xray`;
- у goAmnezia — контейнер Docker: UDP принимает `docker-proxy`, дальше пересылка ядра.

## 4. Имена хостов

Да, выход может быть задан именем: `Endpoint` ключа AWG, сервер `vless://`, `tt://`, ключи из подписок. Подписка — это URL по имени.

Как мы резолвим имена:
- **AmneziaWG.**
  - Имя разрешается при подъёме ноги через getaddrinfo, сначала IPv4 (`install.sh:9019`, `_awg_endpoint_ip` — `:7690`).
  - Адрес проверяется: только глобальный (`_public`, `:8366`). В `.kawgN.conf` пишется IP (`awg_setconf`, `:9062`).
  - Если выход мёртв 60 с, `--egress-reresolve N` разрешает имя заново, не чаще раза в 5 минут (`lib/kaskad/gw/collect.py:641–643`, `install.sh:11190`).
  - Если системный резолвер не ответил, есть запасной путь — прямой запрос к публичному DNS (`install.sh:11190–11215`).
- **xray (VLESS и другие).**
  - Имя разрешается при каждом подключении. Встроенный DNS xray для имён выходов идёт к системному резолверу (`localhost`).
  - Настройки: `queryStrategy UseIPv4`, `sockopt ForceIPv4` (`lib/kaskad/gw/xray.py:365–391`). Итог: выход по имени — **только IPv4**.
- **TrustTunnel.** В ключе есть имя и список адресов. Клиент ходит по адресам ключа.
- **Подписки.** `curl -L` с узла, системный резолвер. Раз в сутки (`kaskad-exit-sub.timer`) состав ключей может смениться: выходы появляются и уходят сами.

**Да, адреса могут меняться без нашего ведома:**
- если поменялась A-запись;
- если подписка заменила ключи.

Для живого адреса берите `awg show all endpoints` (ноги `kawgN`). Для выходов xray по имени резолвьте имя сами, только A-записи. Временный файл `/run/kaskad/egress/awgdns.json` (60 с) — внутренний, на него не опирайтесь.

## 5. Переменные и зависимости в коде

### 3.x (`ca0687d0`)

| Что | Где |
|---|---|
| пути: `state.json`, `config`, `aliases`, `monitors`, `egress/`, `upstream.txt`, `upstream-ru.txt`, `tofu-pins.json`, `gw/`, `live.json`, `kaskadctl`, `gokaskad` | `lib/kaskad/paths.py:25–36`, `:44`, `:48`, `:77–79` |
| `EGRESS_*`, `AWG_DIR=/etc/kaskad/egress/awg`, `AWG_TOOL` | `install.sh:7268–7295` |
| адрес из ключа: `_vless_addr`, `_awg_endpoint`, `_awg_endpoint_ip`, `_awg_addr` | `install.sh:7425`, `:7663`, `:7690`, `:7733` |
| проверка «адрес глобальный»: `_public` | `install.sh:8366` |
| конфиг ноги: `awg_setconf` (Endpoint = IP, keepalive 25) | `install.sh:9062`, `:9077–9082` |
| юнит ноги `kaskad-leg@kawgN`, `.kawgN.conf` и `.kawgN.env` | `install.sh:10607–10617` |
| повторное разрешение имени: `egress_reresolve` | `install.sh:11190` |
| список юнитов: `K3_UNITS` | `install.sh:12991` |
| разбор пула: `pool()` (поля id, kind, proto, role, mark, iface, host, …) | `lib/kaskad/gw/exits.py:1065` |
| метки и константы: `AWG_MARK_BASE=256`, `MARK_XRAY=0x200`, `VLESS_MARK_BASE=0x300`, `VLESS_PORT_BASE=12400`, `RU_INDEX_BASE=200`, `RU_MAX=32` | `exits.py:105–160` |
| роли выходов: `ROLES` | `exits.py:338` |
| `host_port`, `host_only`, `addr_of`, `addr_family` | `exits.py:1656`, `:1675`, `:1683`, `:1690` |
| строка JSON выхода: `public()` | `exits.py:1779`, `addr` и `ip` — `:1794–1795` |
| `cmd_exits`, `cmd_addresses`, `cmd_exit_add` | `lib/kaskad/gw/cli.py:636`, `:294`, `:775` |
| поля этапа 1 (group, tier, health, country, …): `exit_fields` | `lib/kaskad/gw/policy_ops.py:2126` |
| вид выходов (`source` — подписка, `usable`, `handshake`): `exits_view` | `lib/kaskad/gw/ops.py:3746` |
| подписки: `public()`, `listing` | `lib/kaskad/gw/exitsubs.py:392`, `:414` |
| свои адреса узла и `exits[id].src` | `lib/kaskad/gw/addresses.py:1–25`, `lib/kaskad/gw/mip.py:136` |
| пересылки: `list_forwards`, `parse_target_ip` | `lib/kaskad/forwards.py:58`, `lib/kaskad/state.py:103` |
| хуки nft | `net.py:237–241`, `:261–267`; `nft.py:98–100`; `edgenet.py:82`; `v6net.py:74–77` |
| TPROXY, таблицы, `REPLY_MARK`, `RULE_HOME` | `net.py:268–271`, `:277`, `:2281` |
| DNS xray для имён выходов | `lib/kaskad/gw/xray.py:365–391` |
| интерфейсы: ноги `kawgN` (`exits.py:1114`), входы `kgw-<вид>` (`gw/inbounds/wg.py:113`), `kgw-ovpn-u` и `kgw-ovpn-t` (`openvpn.py:110–111`), `kgw-oc` (`ocserv.py:52`) | |

### 2.x (`05e2c1a6`, `install.sh`)

| Что | Где |
|---|---|
| `KASKAD_VERSION`, `KASKAD_DIR`, `KASKAD_CONF`, `MONITOR_DIR`, `ALIASES_FILE` | `:10–15` |
| `BOT_PROXY` в `/etc/kaskad/config`; может быть URL внешнего прокси с паролем — секрет | `:42` |
| `IFACE` — внешний интерфейс, по маршруту по умолчанию | `:24`, `:371` |
| `set_alias_full` | `:70` |
| `validate_ip` (IPv4) | `:194` |
| `get_rules_list`, `get_target_ips` | `:416`, `:426` |
| установка правил | `:479–490` |
| `migrate_dnat_comments`, `adopt_free_kaskad_rules` | `:621`, `:652` |
| `add_monitor`, `monitor_daemon`, юнит монитора | `:991`, `:1074`, `:1031` |
| `EGRESS_DIR`, `EGRESS_UP`, `EGRESS_CFG`, `EGRESS_SERVICE=kaskad-egress`, `EGRESS_SOCKS_PORT=10808`, `AWG_DIR` | `:1709–1723` |
| `kaskad-egress.service` | `:2199–2219` |
| ноги `kawgN` и `ip rule fwmark 256+N` | `:2411–2450` |

### Что скоро поменяется

Сейчас пауза после выпуска 3.3.7.16. Дальше по плану:
- **Ш11–Ш13** — «напрямую» по пользователям, вид «Вернуть», переключатель сторожа на экране «Адреса». Касается выдачи адресов узла устройствам, не хранения выходов.
- **Предложено в 3.3.7.18, ждёт владельца:**
  - Ш14 «адреса / имена / оба» и Ш16 «IP + имя» — как адрес узла попадает в ссылки клиентов;
  - Ш15 — OpenVPN с несколькими `remote`;
  - Ш6а и Ш6б — имена для VLESS TLS. Станет больше выходов и входов, заданных именем.
- **Доводка TrustTunnel** (В5 и дальше).
- **Уже в 3.3.7.16** и отличается от 3.3.7.15:
  - поля `addr` и `ip` в `gw exits --json`;
  - выходы `tt://`;
  - несколько своих IPv4 узла (`exits[id].src`), их смена при блокировке.

  Свои адреса узла РФ могут меняться и добавляться. Список для исключений на выходах снимайте каждый раз, а не один раз.

Формат `upstream.txt`, `state.json` и `.kawgN.conf` — внутренний, может измениться в любом выпуске. Поля `gw exits --json` (`id`, `kind`, `proto`, `role`, `iface`, `host`, `addr`, `ip`, `enabled`) мы сохраняем.

## 6. Что приложить

### 6.1. Узел РФ 3.x: выходы AWG и VLESS, уровни IPv6 и IPv4 · резерв

Это фикстура, а не вывод с сервера. Поля урезаны. Наш разборщик пометит 203.0.113.x как «адрес не глобальный», поле `addr` при этом останется.

```
/etc/kaskad/                 0700
├── state.json               0600   forwards[], exit_policy, gateway.addresses (адресов выходов нет)
├── config                   0600   KEY="value" (секреты — не читать)
├── aliases                         203.0.113.30=Мост FI|||FI|
├── monitors/203.0.113.30.conf
├── egress/
│   ├── upstream.txt         0600   6 строк: awg://… ×4, vless://… ×2 (FI и SE)
│   ├── upstream-ru.txt      0600   (нет — российских групп нет)
│   ├── subs.json            0600
│   ├── tofu-pins.json
│   └── awg/  awg  amneziawg-go  .kawg1.conf … .kawg4.conf  .kawg1.env …
├── gw/  xray.json  exits.json  ttc/
└── net/kaskad.nft
/run/kaskad/live.json               (сессии клиентов — не читать)
/usr/local/bin/gokaskad, /usr/local/bin/kaskadctl → /opt/kaskad/bin/kaskadctl
```

Пул (`upstream.txt`), схема строк, секреты заменены на `…`:
```
awg://…                                    (внутри: Endpoint = [2001:db8::10]:51820)
awg://…                                    (Endpoint = [2001:db8::20]:51820, SE)
vless://…@[2001:db8::10]:443?security=reality&sni=…#FI VLESS IPv6
awg://…                                    (Endpoint = 203.0.113.10:51820)
awg://…                                    (Endpoint = 203.0.113.20:51820, SE)
vless://…@exit.example.com:443?security=reality&sni=…#SE VLESS
```

`kaskadctl gw exits --json`, фрагмент:
```json
{"ok": true,
 "exits": [
  {"id": "e-0a1b2c3d4e", "index": 1, "kind": "awg", "proto": "awg", "role": "abroad", "iface": "kawg1", "mark": 257,
   "host": "2001:db8::10:51820", "addr": "[2001:db8::10]:51820", "ip": "v6", "name": "FI AWG IPv6",
   "enabled": true, "health": "ok", "group": "main", "tier": "t1"},
  {"id": "e-1b2c3d4e5f", "index": 3, "kind": "xray", "proto": "vless", "role": "abroad", "iface": null, "mark": 771,
   "host": "2001:db8::10:443", "addr": "[2001:db8::10]:443", "ip": "v6", "name": "FI VLESS IPv6",
   "enabled": true, "health": "ok", "group": "main", "tier": "t1"},
  {"id": "e-2c3d4e5f60", "index": 4, "kind": "awg", "proto": "awg", "role": "abroad", "iface": "kawg4", "mark": 260,
   "host": "203.0.113.10:51820", "addr": "203.0.113.10:51820", "ip": "v4", "name": "FI AWG IPv4",
   "enabled": true, "health": "standby", "group": "main", "tier": "t2"},
  {"id": "e-3d4e5f6071", "index": 6, "kind": "xray", "proto": "vless", "role": "abroad", "iface": null, "mark": 774,
   "host": "exit.example.com:443", "addr": "exit.example.com:443", "ip": "name", "name": "SE VLESS",
   "enabled": true, "health": "ok", "group": "main", "tier": "t2"}
 ],
 "ru_exits": [],
 "subs": [{"id": "s-1", "name": "Подписка 1", "domain": "sub.example.com", "auto": true}],
 "default_route": {"…": "…"}, "groups": [{"id": "main", "…": "…"}]}
```

`kaskadctl fwd list --json`:
```json
{"ok": true, "forwards": [
  {"proto": "udp", "port": 51821, "to": "203.0.113.30", "to_port": 51820, "name": "Мост FI", "origin": "k3", "added": "2026-11-01T10:00:00Z"}]}
```

`kaskadctl gw addresses --json`, фрагмент (адреса узла РФ — для исключений на выходах):
```json
{"ok": true,
 "addresses": [{"ip": "203.0.113.5", "iface": "eth0", "origin": "iface", "primary": true, "client": true},
               {"ip": "203.0.113.6", "iface": "eth0", "origin": "iface", "primary": false, "client": false}],
 "mip": {"pool": [{"id": "e-0a1b2c3d4e", "name": "FI AWG IPv6", "kind": "awg", "src": ""},
                  {"id": "e-2c3d4e5f60", "name": "FI AWG IPv4", "kind": "awg", "src": "203.0.113.6"}]}}
```

Живые ноги: `/etc/kaskad/egress/awg/awg show all endpoints`
```
kawg1	[2001:db8::10]:51820
kawg2	[2001:db8::20]:51820
kawg4	203.0.113.10:51820
kawg5	203.0.113.20:51820
kgw-awg1	203.0.113.77:40211      ← это КЛИЕНТ (вход kgw-*), не брать
```

### 6.2. Узел РФ 2.x с двумя выходами (целями пересылок)

```
/etc/kaskad/  config  aliases  monitors/203.0.113.20.conf  monitors/203.0.113.30.conf  egress/ (только бот)
/etc/iptables/rules.v4
```
`iptables -t nat -S PREROUTING`:
```
-A PREROUTING -p udp -m udp --dport 51820 -m comment --comment "kaskad:51820:udp" -j DNAT --to-destination 203.0.113.20:51820
-A PREROUTING -p tcp -m tcp --dport 443 -m comment --comment "kaskad:443:tcp" -j DNAT --to-destination 203.0.113.30:443
```
`iptables -t nat -S POSTROUTING`: `-A POSTROUTING -o eth0 -m comment --comment "kaskad:masq" -j MASQUERADE`

`/etc/kaskad/aliases`:
```
203.0.113.20=FI AWG|||FI|
203.0.113.30=SE VLESS|||SE|
```
`/etc/kaskad/monitors/203.0.113.20.conf`:
```
MON_IP="203.0.113.20"
MON_INTERVAL=60
MON_THRESHOLD=3
MON_COOLDOWN=300
```

### 6.3. Как поставить без ключа клуба

Ключ клуба нужен только для приватного репозитория: самообновление и скачивание ядра AmneziaWG из сети. Без ключа ставим файлом. Так ставим и свои стенды.

**3.x:**
1. Возьмите `install.sh` и папку `bin/` из нужного коммита: `git show ca0687d0:install.sh` и `bin/amneziawg-go-linux-<arch>`, `bin/awg-linux-<arch>`.
   - `install.sh` самодостаточен: ядро на Python лежит внутри скрипта.
2. Положите их рядом в `/root/kaskad-pro/`. Ядро AWG ищется на диске: `KASKAD_SRC_DIR`, папка скрипта, `/opt/kaskad-pro`, `/opt/gokaskad`, `~/kaskad-pro`, `/root/kaskad-pro` (`install.sh:10290`). Без `bin/` выходы и входы AmneziaWG не поднимутся.
3. Запустите: `KASKAD_LANG=ru KASKAD_BRANCH=dev bash /root/kaskad-pro/install.sh`. Ветка и язык читаются из окружения (`install.sh:18–21`).
   - **С терминалом** — вопросы: часовой пояс, затем мастер.
   - **Без терминала** (stdin не TTY — так ставит goInstaller) — без вопросов и без мастера (`k3_can_ask`, `install.sh:13515`; установка без мастера — `:103445`).
   - `KASKAD_CONFIRM_NOT_RF=1` при первой установке включает «Россию напрямую».
   - Флага `--lazy` или отдельного безголового флага нет.
4. Дальше — по CLI:
   - `kaskadctl gw enable`;
   - `kaskadctl gw inbound install wg` и другие входы;
   - `kaskadctl gw user add …`, `kaskadctl gw device add …`;
   - `kaskadctl gw exit-add < файл_с_ключом` — ключ читается из stdin, в аргументы и журнал не попадает.

   Или то же через мастер в SSH-меню `gokaskad` или в панели.
5. xray и клиент TrustTunnel скачиваются из публичных релизов GitHub, ключ не нужен.
6. Чистая установка на 2 ГБ идёт 2–4 минуты (на стенде — 120–216 с).
7. Запуск 3.x поверх 2.x — обновление до 3.x. Пересылки 2.x остаются на движке `legacy`, `aliases` и `monitors` читаются.

**2.x:**
1. Возьмите `git show 05e2c1a6:install.sh` и ту же `bin/`, положите рядом в `/root/kaskad-pro/`. Порядок поиска ядра тот же (`install.sh` 2.x `:2251`).
2. Запустите `bash install.sh`. Скрипт копирует себя в `/usr/local/bin/gokaskad` (`:3140–3142`) и открывает меню.
3. Пересылки — пунктом меню добавления правила: цель — IPv4 выхода, порт тот же.
4. Безголового режима в 2.x нет: только меню. Для теста можно ставить правила руками в том же виде, что в §6.2 (комментарий `kaskad:<порт>:<proto>`) — 2.x их подхватит.

Ключи и адреса наших стендов не передаём. Для автоматизации первого запуска с терминалом можем поделиться нашим expect-скриптом.

### 6.4. На что опирается ответ

- 3.x: ветка dev = test, коммит `ca0687d0` (3.3.7.16, 04.11.2026).
- 2.x: ветка main, коммит `05e2c1a6` (2.13.2).
- Что поменяется — §5.

## 7. Предложение интеграции

Нам это полезно: узел РФ часто ставят рядом с вашей защитой. Сейчас при сбое человек видит «выход не отвечает» и не знает причины. Включим в следующей версии по решению владельца. Сейчас пауза, ничего не меняем.

Удобный вид — **код выхода + JSON**, без разбора текста:

```
goinstall --shield check --json <addr> [<addr> …]
→ код 0: нигде не найден; 1: найден хотя бы в одном наборе; 2: защиты нет или выключена; 3: ошибка
→ {"ok": true, "version": "1.2.7", "results": [
     {"addr": "203.0.113.10", "family": "v4", "sets": ["scan4"], "excluded": false},
     {"addr": "2001:db8::10", "family": "v6", "sets": [], "excluded": false}]}
goinstall --shield exclude add --json <addr|net> --by gokaskad --note "<id выхода>"
→ код 0 добавлено или уже было, 2 защиты нет, 3 ошибка; запись с меткой источника, чтобы мы могли её снять
goinstall --shield exclude del --json <addr|net> --by gokaskad
```

Что сделаем с нашей стороны (предложение):
- При добавлении выхода, пересылки или подписки, и раз в сутки, проверяем адреса из `addr`. Имена — после разрешения, все A и AAAA. Пишем человеку понятную строку: «адрес выхода в списке сканеров (scan4) защиты goInstaller» или «в блоке ВК (vk4)».
- Исключение не добавляем сами: только по согласию человека, кнопкой «Разрешить». Иначе любой ключ из подписки мог бы открыть защиту.
- Команда `kaskadctl nodes --json`. Пока её нет — используйте `kaskadctl gw exits --json`.
  - Поля: `role` (`exit`, `ru_exit`, `forward`, `subscription`), `id`, `kind`, `proto`, `host`, `port`, `family`, `resolved[]`, `iface`, `units[]`, `enabled`.
  - Отдельный блок `self[]`: свои адреса узла РФ — их разрешать на выходах.
  - Коды выхода: 0 — есть, 1 — шлюз выключен, 3 — ошибка.
  - Адресов клиентов там не будет.
- Вызов `nft get element` напрямую нам неудобен: он привязан к вашим внутренним именам (`inet goinstall_shield`, `scan4`, `vk4`). Лучше ваша команда.

Что неясно с нашей стороны (просим ответить):
1. Есть ли `scan6` и `vk6`? В навыке каскада упоминается `@scan6`. Связь узлов идёт по IPv6 (уровень `t1`).
2. Задуман ли `vk_forward` для трафика клиентов, который уходит в ногу AWG (§3.2)? Если нет — нужно условие по `oif`.
3. Попадут ли в `scan4` адреса проверки Let's Encrypt (TCP 80)? Если да, у узла не выпустится сертификат.
