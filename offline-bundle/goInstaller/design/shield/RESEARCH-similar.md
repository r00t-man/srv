# Похожие проекты и подходы: как не выдать VPN-сервер сканерам и активному зондированию

Исследование от 03.11.2026, код не менялся. Дата последнего коммита, лицензия и звёзды взяты из GitHub API в тот же
день. Пересечения списков посчитаны по текущим файлам: строгий разбор `ipaddress`, сеть считается покрытой, если
целиком входит в объединение сетей другого списка. Где проверить не удалось, так и написано.

## 0. Коротко

- Мы берём C24Be, а он покрывает российские госорганы и ВК. Мировые сканеры-поисковики (Censys, Shodan, FOFA,
  Quake, Netlas, IPinfo и другие) он не покрывает совсем: из 21 528 записей OpenFilters в нём **0**. СКИПА (CyberOK)
  и НКЦКИ он покрывает почти полностью мимо: из 145 записей списка СКИПА в C24Be есть только **4**.
- Лучший второй источник — **OpenFilters/internet-scanners**: лицензия Unlicense, данные разложены по организациям,
  есть v4 и v6. В списке около 21,5 тыс. записей, но это всего ~70 тыс. адресов, а самая широкая сеть — /21, так что
  ложных срабатываний мало.
- Профильные списки по СКИПА и ГРЧЦ ведут вручную и без лицензии. В них много одиночных /32 в Selectel, Yandex Cloud
  и Ростелекоме, а такие адреса переназначают другим. Риск — отрезать своих клиентов или российские узлы каскада.
- Против DPI-зондирования ТСПУ или GFW, которое запускается по подозрительному трафику, списки адресов не помогают:
  у GFW зонды приходили с тысяч адресов. Списки помогают против другого — массовой инвентаризации, по которой
  пополняются базы «это VPN/прокси» и поисковики серверов.

## 1. Списки сетей

| Название | Ссылка | Что делает | Обновляется | Лицензия | Годится ли нам и почему |
|---|---|---|---|---|---|
| C24Be/AS_Network_List (используем) | [github](https://github.com/C24Be/AS_Network_List) | Отбирает сети из RIPE по словам `uvd, umvd, fgup, grchc, roskomnad, federalnaya sluzhba, ufsb, zonatelecom` и словам ВК; есть форматы txt/nft/ipset/nginx/route | авто, ежедневно (последний коммит 03.11.2026) | BSD-2-Clause | Да, уже стоит. Пробел — СКИПА/НКЦКИ и мировые сканеры (см. п. 0). 1 151 v4, ~424 тыс. адресов, самая широкая сеть — /16 |
| OpenFilters/internet-scanners (раньше MDMCK10) | [github](https://github.com/OpenFilters/internet-scanners) | ~90 организаций: Censys, Shodan, FOFA, 360 Quake, ZoomEye, Hunter, Netlas, LeakIX, ONYPHE, BinaryEdge, Criminal IP, Driftnet, IPinfo census, CyberOK, Shadowserver, Rapid7, Palo Alto Xpanse, BitSight, университеты. Файлы по организациям, `cidr/*_v4.txt`, `*_v6.txt` и `.nft`. Источники — PTR, официальные страницы, наблюдения (у FOFA, Quake, Netlas и Hunter PTR нет) | авто-коммиты, 2–6 раз в месяц (последний 30.10.2026) | Unlicense | **Да, кандидат №1.** 21 528 v4 + 3 231 v6, ~70 тыс. адресов, самая широкая сеть — /21. С C24Be не пересекается. Автор сам помечает файлы `a10networks`, `internetresearchproject`, `odin` как «for reference only», а у `ipinfo` пишет, что адреса «change often»: это /32 в облаках, их потом получают другие |
| tread-lightly/CyberOK_Skipa_ips | [github](https://github.com/tread-lightly/CyberOK_Skipa_ips) | СКИПА (CyberOK), ГРЧЦ, НКЦКИ: 145 записей (6×/24, 2×/30, 137×/32); собрано автором по логам NGFW | вручную, редко (последние коммиты: 26.05.2026, 26.03.2026, 18.03.2025) | **нет** | **Частично, как опция.** 141 из 145 записей нет в C24Be. Но /32 лежат в Selectel и Yandex Cloud (там бывают российские узлы каскада клуба) и в Ростелекоме, откуда подключаются клиенты (проверено через RIPE RDAP). Без лицензии файл нельзя распространять, только скачивать с источника |
| shadow-netlab/traffic-guard-lists | [github](https://github.com/shadow-netlab/traffic-guard-lists) | `antiscanner.list` (162 записи: 151 — это СКИПА, плюс сети ГРЧЦ 212.192.156.0/22, 195.209.120.0/22, 185.224.228.0/22 и v6 2a0c:a9c7:156–158::/48), `skipa.list`, `government_networks.list` (2 818 сетей госорганов по ASN) | вручную (последний коммит 05.09.2026) | **нет** | `antiscanner` по сетям ГРЧЦ ничего не добавляет: три /22 C24Be покрывает целиком, остальное — список СКИПА. `government` — **нет**: ложные срабатывания задокументированы: [issue #3](https://github.com/shadow-netlab/traffic-guard-lists/issues/3) (212.192.0.0/18 накрыл хостинг 4vps.su, и VPS перестали видеть друг друга), [issue #1](https://github.com/shadow-netlab/traffic-guard-lists/issues/1) (подсети МегаФона), PR #4 и #6 (X5 Retail — «не госорган») |
| Gist sngvy (список AntiScanner) | [gist](https://gist.github.com/sngvy/07cee7ac810c9d222fbebddff8c1d1b8) | 2 046 строк по разделам: 360 Quake 685, FOFA 408, Academic 323, LeakIX 188, ГРЧЦ/CyberOK 159, Shodan 74, Censys 20, VK 3… | вручную (последняя правка 21.10.2026) | у gist лицензии нет | **Нет как источник.** 1 605 из 1 799 разобранных записей уже есть в OpenFilters. Gist правит один человек, ревью нет |
| Connie-Wild/scanner-ip-list | [github](https://github.com/Connie-Wild/scanner-ip-list) | 23 организации | последний коммит 06.05.2026 | нет | Нет: это подмножество OpenFilters, и обновляется реже |
| Censys — официальный список | [docs.censys.com](https://docs.censys.com/docs/opt-out-of-data-collection) | 16 v4 /24, 4 v6, AS398324/398705/398722 | страница от 28.10.2026 | — | Для сверки: в OpenFilters те же сети, местами объединены в /23–/22, плюс ещё две /24 |
| CyberOK — политика сканирования | [cyberok.ru/policy](https://www.cyberok.ru/policy.html) | 85.142.100.0/24, PTR `scan-NN.skipa.cyberok.ru`, исключение — письмом | — | — | Эта сеть уже есть в OpenFilters (`cyberok`) и в списке СКИПА |
| stamparm/ipsum | [github](https://github.com/stamparm/ipsum) | Сводит 30+ фидов «плохих IP» и считает, в скольких списках встречается адрес | авто, ежедневно (03.11.2026) | Unlicense | **Нет.** Там атакующие и боты, а не те, кто ищет VPN. Есть домашние адреса заражённых устройств, так что можно отрезать клиентов. Уровень ≥3 — около 18 тыс. IP. SSH у нас по решению не блокируется, поэтому и «только для SSH» не нужен |
| FireHOL `firehol_level1` | [github](https://github.com/firehol/blocklist-ipsets), [iplists](https://iplists.firehol.org/?ipset=firehol_level1) | Сводит dshield, feodo, fullbogons и spamhaus_drop | постоянно (03.11.2026) | у репозитория лицензии нет, у каждого списка своя | **Нет в исходном виде.** В списке есть 10.0.0.0/8, 127.0.0.0/8, 192.168.0.0/16 и **224.0.0.0/3**, поэтому наша проверка «шире /8 → отказ» отвергнет его целиком. mtg в своём примере конфига прямо предупреждает про RFC1918 в этом списке |
| Spamhaus DROP | [spamhaus.org](https://www.spamhaus.org/blocklists/do-not-route-or-peer/) (`drop_v4.json`, `drop_v6.json`) | Сети, угнанные или арендованные преступниками; EDROP влит в DROP 10.04.2024 | пересчёт ежедневно; качать «не чаще раза в час», раз в сутки достаточно | бесплатно для всех, но с указанием Spamhaus | Можно, но **низкий приоритет**: против детекторов VPN почти бесполезен. 1 757 v4 + ~90 v6, ложных почти нет |
| blocklist.de | [export](https://www.blocklist.de/en/export.html) | Адреса из отчётов fail2ban за последние 48 ч | каждые 30 мин | лицензия не указана, «на свой риск» | Нет: брутфорсеры, домашние адреса, быстро меняется |
| borestad/blocklist-abuseipdb | [github](https://github.com/borestad/blocklist-abuseipdb) | Выжимка AbuseIPDB с уверенностью ~100%, окна от 1 до 365 дней | несколько раз в день | нет; условия данных AbuseIPDB не ясны | Нет, по тем же причинам, что ipsum |
| CrowdSec Community Blocklist | [docs](https://docs.crowdsec.net/docs/next/central_api/community_blocklist) | Список под сценарии агента | — | движок MIT, список — по условиям CrowdSec | **Нет для установщика.** Нужен агент. Без отправки сигналов дают только Lite (≤3 000 IP). В сигналах уходят [IP нападающего, сценарий, время и machine_id](https://docs.crowdsec.net/docs/next/central_api/intro) |
| GreyNoise Block | [greynoise.io](https://greynoise.io/products/greynoise-block) | Список по URL, своему для каждого аккаунта | ежечасно | коммерческий, пробный период 14 дней | Нет: на каждом сервере нужен аккаунт или ссылка с ключом |
| X4BNet/lists_vpn | [github](https://github.com/X4BNet/lists_vpn) | Сети VPN-провайдеров и дата-центров по ASN | авто (03.11.2026) | нет | **Не для блокировки.** Показывает, как детекторы видят наш адрес: хостинг — значит «не домашний». Файрволом это не исправить |
| SANS ISC (research scanners) | isc.sans.edu/api | исследовательские сканеры | — | — | **Не проверено**: сайт отвечал нашему чтению 403 |

## 2. Готовые инструменты

| Название | Ссылка | Что делает | Обновляется | Лицензия | Годится ли нам и почему |
|---|---|---|---|---|---|
| AntiScanner (sngvy) | [github](https://github.com/sngvy/AntiScanner) | bash: ipset + UFW или iptables, список — gist выше | 21.10.2026, 65★ | GPL-3.0 | Нет: ставит и удаляет iptables-persistent, правит UFW. У нас nftables и правило «чужие правила не трогать». Взять можно только набор категорий |
| Skipa Watchdog (FlexEbat) | [github](https://github.com/FlexEbat/skipa_watchdog) | bash: ipset + iptables (INPUT, DOCKER-USER, KUBE-*); источники — tread-lightly и gist sngvy; дополнительно Spamhaus, FireHOL, AbuseIPDB; уведомления в Telegram и Matrix | 03.11.2026 (живой), 1★ | GPL-3.0 | Код не берём, а **идеи проверок стоит взять** (п. 4): сети шире `min_prefix` (по умолчанию /20) выбрасываются; источник, который покрывает больше ~4 млн адресов, не принимается; если записей вдвое меньше, остаётся прошлая версия; только https, редирект на http — отказ; на первой загрузке минимум записей |
| TrafficGuard (dotX12) | [github](https://github.com/dotX12/traffic-guard) | iptables + ipset, списки shadow-netlab, журнал в CSV по ASN | 12.03.2026, 344★ | MIT | Нет: то же, что выше, плюс сомнительный список госсетей |
| antiscan (dimon27254) | [github](https://github.com/dimon27254/antiscan), [тема на форуме Keenetic](https://forum.keenetic.ru/topic/21009-antiscan-%d0%b2%d1%8b%d1%8f%d0%b2%d0%bb%d0%b5%d0%bd%d0%b8%d0%b5-%d0%b8-%d0%b1%d0%bb%d0%be%d0%ba%d0%b8%d1%80%d0%be%d0%b2%d0%ba%d0%b0-%d0%bf%d0%be%d0%b4%d0%be%d0%b7%d1%80%d0%b8%d1%82%d0%b5%d0%bb%d1%8c%d0%bd%d1%8b%d1%85-ip/) | Для роутеров Keenetic: бан за частоту соединений (по умолчанию 15 за 30 с), бан всей /24, если из неё 5 кандидатов, ловушка-порт (выключена по умолчанию) | 14.08.2026 | MIT | Только идея ловушки (п. 3) |
| CrowdSec | [github](https://github.com/crowdsecurity/crowdsec) | Агент: читает журналы и банит по сценариям, общий список сообщества | 30.10.2026, 15k★ | MIT | Нет для 1 400 серверов: тяжёлый агент, нужна регистрация и отправка данных |
| fail2ban | [github](https://github.com/fail2ban/fail2ban) | Бан по журналам | 02.11.2026 | GPL-2.0 | Против сканеров VPN не помогает: Reality и AWG не пишут в журнал неудачные зонды |
| psad | [github](https://github.com/mrash/psad) | Ловит сканирование портов по журналам iptables | последний коммит 17.11.2018 | GPL-2.0 | Нет, проект заброшен |
| portsentry (новый форк) | [github](https://github.com/portsentry/portsentry) | Демон: ловит сканирование портов и отвечает на него | 18.10.2026 | BSD-2 | Нет: тот же приём делается средствами самого nftables, без демона (п. 3) |
| fwknop (SPA) | [github](https://github.com/mrash/fwknop) | Порт открывается после одного подписанного пакета | 01.06.2026 | GPL-2.0 | Для клиентов VPN не годится. Для SSH сломал бы вход клубу. Нет |
| mtg (MTProxy) | [github](https://github.com/9seconds/mtg) | Встроенный `[defense.blocklist]`: по умолчанию FireHOL level1, раз в 24 ч | 03.11.2026 | MIT | Пример того же приёма в MTProxy. У нас MTProxy — telemt, а защита уже на уровне ядра |
| telemt | [github](https://github.com/telemt/telemt) | TLS-fronting с маскировкой: нераспознанные соединения уходят на настоящий сайт, есть защита от повторов | 31.10.2026 | своя (NOASSERTION) | Уже используется в goTelegram pro. Проверить, что маскировка включена (п. 4) |
| XTLS/RealiTLScanner | [github](https://github.com/XTLS/RealiTLScanner) | Ищет подходящие цели Reality в той же сети | 30.05.2026 | MPL-2.0 | Для продукта (goVLESS pro), не для защиты |
| ByeByeVPN | [github](https://github.com/pwnnex/ByeByeVPN), [ntc.party](https://ntc.party/t/byebyevpn/24325) | Смотрит на сервер, как детектор: все TCP-порты 1–65535, пробы WG и AWG на UDP, согласованность TLS и SNI, crt.sh, JA4/JA4S, 8 зондов «J3/ТСПУ», RTT против GeoIP | 06.10.2026, 463★ | GPL-3.0 | **Как приёмка на стенде** (Windows или Wine), а не на серверах клуба. Хорошо показывает, что видит детектор |
| sing-box | [github](https://github.com/SagerNet/sing-box) | Удалённые `rule-set` с `update_interval` (можно блокировать по адресу источника), ShadowTLS `strict_mode`, AnyTLS `padding_scheme` | 03.11.2026 | своя | Блокировка на уровне приложения хуже: порт всё равно отвечает SYN-ACK. Ядро лучше |
| Панели Hiddify, Marzban, 3x-ui, Remnawave | — | — | — | — | Поиском кода по `censys`/`shodan` в их репозиториях **ничего не нашлось**. Встроенной защиты от сканеров по спискам у них не видно |

## 3. Приёмы против зондирования: что реально помогает

| Приём | От чего помогает | Чего не делает / риск | Вывод для нас |
|---|---|---|---|
| Drop в ядре по спискам сканеров (наш) | Массовые сканеры-поисковики не видят открытых портов. Меньше шансов попасть в базы «VPN/прокси» (по [пересказу методички Минцифры](https://habr.com/ru/news/1020186/), такие базы и GeoIP — главный серверный признак) и в выдачу FOFA или Censys | Не помогает против DPI-зондирования. В [исследовании GFW](https://censorbib.nymity.ch/pdf/Alice2020a.pdf) пробы шли «from thousands of unique IP addresses». Публичных списков адресов зондов ТСПУ **не нашёл** | Оставить и расширить источники (п. 4) |
| Reality-fallback (чужой зонд получает настоящий сайт) | Зонд видит сертификат цели | [Документация XTLS](https://github.com/XTLS/Xray-docs-next/blob/main/docs/ru/config/transports/reality.md): лучше брать цель **в той же ASN**. Если цель за Cloudflare, сервер превращается в порт-форвардер. `limitFallbackUpload/Download` сами по себе отпечаток, «не рекомендуется»; если ставить — со случайными значениями | Вопрос к продукту goVLESS pro. Цель из чужой сети (vk.com на VPS в Финляндии) — признак, который ByeByeVPN проверяет («TLS + SNI consistency, crt.sh»). Это компромисс с белыми списками SNI, решать владельцу продукта |
| Маскировка MTProxy (telemt) | Нераспознанный клиент получает настоящий сайт | — | Проверить, что включено |
| WireGuard / AmneziaWG молчат | Сервер «does not even respond at all to an unauthorized client» ([wireguard.com](https://www.wireguard.com/protocol/)) | ByeByeVPN пробует AWG на 51820 | Порт не по умолчанию — дешёвый плюс |
| Port knocking / SPA (fwknop) | Порт не виден без «стука» | Клиентские VPN-приложения стучать не умеют, SSH клуба сломается | Нет |
| Лимит новых соединений | Защищает от перебора и флуда | Против одиночного прохода zmap бесполезен (СКИПА шлёт ~12–13 пакетов на хост, [по данным tread-lightly](https://github.com/tread-lightly/CyberOK_Skipa_ips)). За CGNAT мобильных операторов один адрес на многих клиентов | Нет |
| Порт-ловушка + динамический набор с таймаутом (как antiscan и portsentry) | Ловит прицельный перебор всех портов, то есть ровно то, что делает «детектор» вроде ByeByeVPN, и сканеры, которых нет в списках | **Подделка источника**: SYN на ловушку можно отправить от имени клиента или узла каскада и забанить его. CGNAT. Защита — synproxy в nftables (бан только после настоящего рукопожатия), короткий таймаут, исключения | Позже, как эксперимент, по умолчанию выключено |
| Отпечаток TCP | — | ByeByeVPN использует его только для справки, ОС не угадывает | Ничего не делать |
| Закрыть лишние порты и панели | ByeByeVPN сканирует 1–65535: чем меньше открыто, тем меньше признаков | — | Для продуктов: панели наружу не выставлять |

## 4. Что встроить в goInstaller — по приоритету

1. **Второй источник — OpenFilters/internet-scanners.** Средний риск, польза высокая.
   - Что брать: `cidr/*_v4.txt` и `cidr/*_v6.txt` всех организаций. Без `inactive/` и без трёх файлов «for reference
     only» (`a10networks`, `internetresearchproject`, `odin`). `ipinfo` оставить: IPinfo — одна из баз, по которым
     узнают VPN.
   - Как брать: хеш `commits/main` без ключа, файлы с `raw…/<sha>/`, как у C24Be.
   - Свои пороги для этого источника: сеть шире /20 (v4) — отказ всему списку, сейчас самая широкая /21; больше
     ~1 млн адресов в сумме — отказ, сейчас ~70 тыс.; меньше половины или больше трёх прошлых — отказ.
   - Нагрузка: в `cidr/` 93 файла (72 v4 + 21 v6), общего файла нет. Это либо ~90 запросов к raw в сутки с сервера
     (на клуб ~125 тыс. в сутки с разных адресов, ключ не участвует), либо один архив дерева
     `codeload.github.com/OpenFilters/internet-scanners/tar.gz/<sha>` (весь репозиторий по API — ~1,5 МБ вместе с
     историей). Архив проще и дешевле.
   - В nftables прибавится ~24 тыс. элементов в interval-наборах. Память — порядка единиц МБ: это оценка, проверить
     на стенде.
   - «Старость» считать от последней успешной проверки, а не от даты коммита: источник законно не меняется неделями.
2. **Исключения для своих и защита от порчи — до любого нового источника.** Риск высокий, если не сделать.
   - Всегда пропускать адреса пиров каскада: goKaskad pro их знает. Плюс свой список исключений человека.
   - Почему: ложные срабатывания реальны (4vps 212.192.0.0/18, подсети МегаФона, X5 в traffic-guard-lists), а /32 из
     списка СКИПА лежат в Selectel и Yandex Cloud, где живут российские узлы каскада.
   - У каждого источника свои пороги (п. 1) и своя отметка в статусе. Отказ одного источника не трогает остальные.
3. **Список СКИПА / ГРЧЦ / НКЦКИ (tread-lightly) — опцией, по умолчанию выключен.** Риск средний.
   - Брать только сети (/24, /30) — их 8, и по ним меньше всего сомнений. Одиночные /32 в Ростелекоме и облаках —
     только по явному выбору человека, с предупреждением.
   - Лицензии нет: каждый сервер скачивает список сам из источника, мы его не пересобираем и не раздаём.
   - Сети ГРЧЦ из antiscanner.list (212.192.156.0/22, 195.209.120.0/22, 185.224.228.0/22) C24Be уже покрывает
     целиком, проверено. Добавлять не нужно.
4. **Гигиена протоколов в продуктах (не в защите).** Риск низкий для goInstaller.
   - goVLESS pro: цель Reality — в той же ASN или свой домен (RealiTLScanner), `limitFallback*` не включать.
   - goTelegram pro: проверить, что маскировка telemt включена.
   - goAmnezia pro: порт не 51820.
   - Панели наружу не выставлять.
   - ByeByeVPN — как приёмка на стенде после установки: «что видит детектор».
5. **Порт-ловушка — отдельный шаг, позже.** Риск высокий.
   - Только с synproxy (бан после настоящего рукопожатия), таймаут ≤24 ч, исключения из п. 2; по умолчанию выключено.
   - Без synproxy любой может забанить клиента или узел каскада подделанным SYN.

**Не встраивать:**
- FireHOL level1 как есть: бого-сети и 224.0.0.0/3.
- ipsum, blocklist.de, AbuseIPDB: домашние адреса и не по теме, а SSH у нас и так не блокируется.
- Госсписок traffic-guard: задокументированные ложные срабатывания.
- CrowdSec: агент и отправка данных.
- GreyNoise: ключ на каждом сервере.
- Gist sngvy: дублирует OpenFilters, правит один человек.

Spamhaus DROP допустим, но пользы против детекторов мало. Если брать — раз в сутки и с указанием Spamhaus.

## Источники

- Репозитории: ссылки в таблицах; метаданные — GitHub API 03.11.2026.
- XTLS, Reality (RU): https://github.com/XTLS/Xray-docs-next/blob/main/docs/ru/config/transports/reality.md
- Censys opt-out: https://docs.censys.com/docs/opt-out-of-data-collection
- CyberOK policy: https://www.cyberok.ru/policy.html
- Spamhaus DROP: https://www.spamhaus.org/blocklists/do-not-route-or-peer/
- blocklist.de: https://www.blocklist.de/en/export.html
- CrowdSec: https://docs.crowdsec.net/docs/next/central_api/community_blocklist , https://docs.crowdsec.net/docs/next/central_api/intro
- GreyNoise Block: https://greynoise.io/products/greynoise-block
- WireGuard protocol: https://www.wireguard.com/protocol/
- GFW и Shadowsocks (IMC 2020): https://censorbib.nymity.ch/pdf/Alice2020a.pdf
- Методичка Минцифры (пересказы): https://habr.com/ru/news/1020186/ , https://xakep.ru/2026/04/08/vpn-checks/
- ТСПУ и Reality, наблюдения форумов (не подтверждено): https://ntc.party/t/byebyevpn/24325 , https://habr.com/ru/articles/1009542/
- Владельцы адресов из списка СКИПА — RIPE RDAP (rdap.db.ripe.net), выборочно 8 адресов: Selectel, Yandex Cloud,
  Ростелеком, IOT Network Operations.

## Решение владельца 03.11.2026

Оставляем только списки C24Be/AS_Network_List. OpenFilters, СКИПА и другие источники не добавляем.
