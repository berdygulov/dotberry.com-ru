# Анализ ссылок конкурентов (Ahrefs, 03.12.2026)

> **Черновик, отложен (решение 03.12.2026).** Полный разбор сделаем позже, вместе с Этапом 5 «Внешние факторы». Данные ниже — первичный срез, перед использованием перепроверить.

**Инструмент:** Ahrefs → Site Explorer (обзор) и Competitive Analysis → Link intersect: «ссылаются на конкурентов, но не на dotberry.com».
**Конкуренты:** njal.la, orangewebsite.com, 1984.hosting, incognet.io, nicenic.net (из списка конкурентов в [первичном аудите](2026-11-26-initial-audit.md), п. 6). Namecheap, Porkbun, Epik не брали: слишком крупные, их ссылки не про нишу.
**Ограничения:** данные Ahrefs — оценка. Атрибуты ссылок (`dofollow` / `nofollow`) и правила добавления на площадках вручную не проверялись. Просмотрены: все домены с пересечением 4–5 конкурентов и первые ~500 доменов с пересечением 3, плюс фильтры по словам `kyc`, `monero`, `privacy`, `lowendtalk`, `namepros`.

**Обновление 28.12.2026:** в списке способов оплаты от руководства нет Monero. Заявки в каталоги Monero (xmrlist.com, monerodir.com, monerofriendly.com и др.) не подавать, пока это не уточнено. Каталоги no-KYC остаются.

## 1. Сравнение с конкурентами

| Сайт | DR | Ссылающихся доменов | Органические ключи | Органический трафик (оценка) |
|---|---|---|---|---|
| **dotberry.com** | 23 | 917 | **0** | **0** |
| njal.la | 68 | 4 600 | 21 | 2 100 |
| orangewebsite.com | 57 | 3 500 | 157 | 1 000 |
| 1984.hosting | 64 | 4 300 | 8 | 152 |
| incognet.io | 46 | 1 800 | 54 | 480 |
| nicenic.net | 58 | 811 | 10 | 31 |

**Выводы:**
- Ahrefs не видит у dotberry.com ни одного органического ключа. Нужна сверка с GSC (блокер Этапа 0).
- **Ссылочный профиль dotberry.com почти целиком спам:** из 50 доменов с наибольшим DR Ahrefs пометил 48 как SPAM (сетки `.shop` / `.store`). Нормальные — только scam-detector.com (автоматический сервис) и monerica.com (каталог, ссылка появилась 28.11.2026). DR 23 держится на спаме и реального веса не отражает.
- У конкурентов те же спам-сетки: 713 общих доменов с Njalla, 771 — с 1984. Это фон ниши, не повод для действий. Отклонять ссылки через Disavow пока не нужно: Google такие ссылки обычно игнорирует. Вернуться к вопросу после доступа к GSC.

## 2. Где есть конкуренты, но нет Dotberry

**Обозначения:** ✅ — делать; 🟡 — проверить условия; ❌ — не трогать. В скобках — сколько из 5 конкурентов там есть.

### 2.1. Каталоги no-KYC и крипто-сервисов — главный источник
Заявка на добавление обычно бесплатная, аудитория точно целевая, хорошо видны в ответах ИИ.

| Площадка | DR | Конкурентов | Вердикт | Комментарий |
|---|---|---|---|---|
| kycnot.me | 64 | 3 | ✅ | Самый сильный каталог no-KYC-сервисов, есть свой трафик (~5 тыс.). Первая заявка |
| nokyc.watch | 42 | 4 | ✅ | Каталог no-KYC |
| nokycdirectory.com | 0 | 4 | ✅ | Есть категория Domains на 20+ языках, включая RU |
| xmrlist.com | 43 | 4 | ✅ | Каталог сервисов с оплатой Monero |
| monerodir.com | 37 | 2 | ✅ | То же |
| monerofriendly.com | 31 | 3 | ✅ | То же |
| xmrhub.io, lesskyc.com, nokycscore.com, dontkyc.me, notkyc.com, kycnothanks.com, nokycindex.com | 0–12 | 3–5 | ✅ | Мелкие каталоги: слабые по весу, но дешёвые по усилиям — пачкой |
| monerica.com | 58 | — | ✅ уже есть | Ссылка на Dotberry с 28.11.2026 (`/web-hosting/domains`). Проверить карточку |
| domainregistrar.top | 0,5 | 4 | ✅ | Список «Resilient, Offshore, Privacy Focused Domain Registrars» — ровно наша категория |
| buydomainscrypto.net | 0,4 | 4 | ✅ | Каталог «купить домен за крипту». У Njalla 120 ссылок оттуда |
| offshore.cat / .bz / .cx / .fail — раздел `/c/domains` | 1–26 | 5 | 🟡 | Каталог офшорных сервисов, раздел доменов. Проверить, нет ли рядом нелегальных услуг |
| saashub.com | 81 | 3 | ✅ | Каталог альтернатив: карточка Dotberry + «альтернатива Njalla» |
| alternative.to | 26 | 4 | ✅ | То же |
| privacytools.io | 74 | 3 | 🟡 | Авторитетный список, отбор строгий. Подавать после появления About / контактов (слабый E-E-A-T из аудита) |
| awesome-privacy.xyz, web3privacy.info, privacyguides.dev, privacyratings.com | 6–51 | 3 | 🟡 | Списки приватных сервисов, часть — на GitHub (pull request). Проверить, есть ли раздел регистраторов |
| whtop.com | 73 | 3 | 🟡 | Каталог хостингов; есть ли раздел регистраторов — проверить |
| findhost.app, cryptohostradar.com, hostdir.net | 0–16 | 3–4 | 🟡 | Каталоги хостинга за крипту. Регистратор — если есть раздел доменов |

### 2.2. Форумы: треды, где ищут именно наш продукт
Ссылки на форумах слабые, но это живой целевой трафик. Публиковать только честный ответ от представителя сервиса с пометкой «я из Dotberry» — скрытая реклама на этих форумах приводит к бану и негативу. На LowEndTalk по [правилам продаж](https://lowendtalk.com/discussion/153228/lowendtalk-selling-rules-updated-august-2026) (проверено 03.12) отвечать своими предложениями в тредах Requests можно только со статусом Host Rep (бесплатный) или Patron Provider. Вопрос с исходящим трансфером обязательно всплывёт: ответ в FAQ сайта есть, но противоречит `/terms` — согласовать до выхода на форумы.

| Площадка | Треды, где упоминают конкурентов |
|---|---|
| **lowendtalk.com** (DR 72, все 5 конкурентов; у Incognet 809 ссылок) | «Best registrars with a great reputation for freedom of speech» (#186621), «Good Privacy Domain Registrars?» (#171422), «Looking for a domain registrar that ignores copyright» (#211575), «Any DMCA ignore Domain provider & Hosting VPS?» (#187688), «List of Offshore Hosting and Server Providers» (#60301), «Shoot your Offshore Hosting» (#177140) |
| **namepros.com** (DR 83, 4 из 5) | «Where to buy domains for bitcoin?», «Domain Registrars Who Respect Privacy WHOIS & Free Speech?», «Is it possible to buy a domain and host it anonymously?» |
| stacker.news (DR 66, 3) | Биткоин-сообщество; посты о приватных сервисах |
| Lemmy (lemdro.id, lemmy.one, 4) | Обсуждения приватности |
| blackhatworld.com (DR 75, все 5), wjunction.com (DR 51, 4) | 🟡 Серая аудитория (арбитраж, варез). Упоминание приведёт клиентов, но может навредить репутации бренда. Решение — за руководством |

### 2.3. Статьи и подборки, куда стоит попасть
Писать авторам с предложением добавить Dotberry: тест-аккаунт, промокод.

| Страница | Комментарий |
|---|---|
| thethriftydev.com — «Njalla Alternatives in 2026» и «Sovereign stack 2026» | Прямо про альтернативы Njalla — лучшая цель |
| volcanovps.com, grizzhost.com — «Best offshore hosting providers» | Подборки офшорных сервисов, все 4–5 конкурентов |
| servury.com/compare, vpscrypto.com, direwolfvps.com (`best/no-kyc-vps`, `monero-vps`) | Сравнения no-KYC сервисов |
| hostingrevelations.com, sethforprivacy.com, digital-defense.io | Обзоры и гайды по приватности |

### 2.4. Не трогать ❌
- Сетки спам-ссылок: домены `.shop` / `.store` / `.xyz` / `.site` с SEO-словами в названии, `*.space`-чекеры.
- Криминальные площадки: carder.pw, hackingforum.net, ddosforhire.cat, darkweb-guide.com — связь бренда с ними опасна.
- torproject.org (страница good-bad-isps): там перечислены хостинги для Tor-узлов, регистратор доменов туда не подходит.
- github.io / gitlab / vercel и прочие хостинги страниц: ссылки с пользовательских страниц, под нашу задачу не управляемы.

## 3. Что делать — по порядку
1. Заявки в каталоги no-KYC и Monero (2.1, ✅): kycnot.me, nokyc.watch, nokycdirectory.com, xmrlist.com, monerodir.com, monerofriendly.com, domainregistrar.top, buydomainscrypto.net, затем мелкие пачкой. Перед заявкой — короткое описание сервиса EN (и RU для nokycdirectory).
2. Карточки на saashub.com и alternative.to с позиционированием «альтернатива Njalla».
3. Письма авторам подборок (2.3), начиная с thethriftydev.com.
4. Ответы в тредах LowEndTalk и NamePros (2.2) — после решения по FAQ об исходящем трансфере.
5. privacytools.io и списки на GitHub — после страницы About и контактов (E-E-A-T из аудита).

**Связь с планом:** по [PLAN.md](../PLAN.md) это Этап 5 «Внешние факторы» (с 5-го месяца). Каталоги — дешёвая и быстрая часть, их можно начать раньше, параллельно техническим правкам.
