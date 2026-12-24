<h1 align='center'>Awesome Wails</h1>

<div align="center">
<picture>
  <source
    srcset="./assets/images/logo-dark.png"
    media="(prefers-color-scheme: dark)"
  />
  <source
    srcset="./assets/images/logo-light.png"
    media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)"
  />
  <img width="50%" src="./assets/images/logo-light.png" />
</picture>
</div>

<p align="center">
Подборка лучших материалов из экосистемы Wails и сообщества.
</p>

<p align="center">
  <a href="https://github.com/wailsapp/awesome-wails/blob/main/LICENSE">
    <img alt="GitHub" src="https://img.shields.io/github/license/wailsapp/awesome-wails"/>
  </a>
  <a href="https://github.com/misitebao/yakia">
    <img alt="Yakia" src="https://cdn.jsdelivr.net/gh/misitebao/standard-repository@main/assets/badge_flat.svg"/>
  </a>
    <a href="https://github.com/wailsapp/wails">
    <img alt="For" src="https://img.shields.io/badge/For-Wails-brightgreen?style=flat-square&color=ff3c3c"/>
  </a>
</p>

<div align="center">
<strong>
<samp>

[English](README.md) · [简体中文](README.zh-Hans.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

</samp>
</strong>
</div>

## Содержание

- [Содержание](#содержание)
- [Шаблоны](#шаблоны)
- [Стартер](#стартер)
- [Приложения](#приложения)
  - [С открытым исходным кодом](#с-открытым-исходным-кодом)
  - [С закрытым исходным кодом](#с-закрытым-исходным-кодом)
- [Учебные материалы](#учебные-материалы)
- [Статьи](#статьи)

## Шаблоны

- [wails-template-vue](https://github.com/misitebao/wails-template-vue) - Шаблон Wails на основе Vue и Vue-Router.
- [wails-template-primevue-sakai](https://github.com/TekWizely/wails-template-primevue-sakai) - Шаблон Wails на основе [Free PrimeVue Sakai Application Template](https://sakai.primevue.org) (Vite, Vue, PrimeVue, TailwindCSS, маршрутизация, темы, темный режим, UI-компоненты и многое другое).

## Старт

- [My App](https://github.com/jinyaoMa/my-app/tree/starter-code) - Wails v2 с Systray и Gin для бэкенда и API + Vue3 с монорепозиторной структурой для фронтенда.

## Приложения

### С открытым исходным кодом

- [Imagecaster](https://github.com/Zazza/imagecaster) - Локальная десктоп-студия для Stable Diffusion: опишите сцену обычным языком — LLM напишет промпт, стили-пресеты понесут технические настройки. Принципиальная золотая середина между голым WebUI и нод-комбинатами. Правка фото по инструкции, многошаговые пайплайны, качественный апскейл и MCP-сервер для ИИ-агентов.
- [Partscaster](https://github.com/Zazza/partscaster) - Превращает сгенерированные треки в записи, звучащие как живая группа: меняет инструменты на настоящие, генерирует партии гитары и барабанов по аккордам песни и сводит дорожки по образцу настоящих записей. Десктоп-приложение и MCP-сервер для ИИ-агентов.
- [MQ Studio](https://github.com/amigoer/mq-studio) - Локальный десктопный клиент для очередей сообщений. Единая модель подключаемых драйверов для RocketMQ, RabbitMQ и Kafka: топики, группы потребителей, сообщения и состояние кластера на одних и тех же экранах. Развёртывание веб-консоли не требуется.
- [LumeTerm](https://github.com/wmwlwmwl/LumeTerm) - Лёгкий, быстрый и кроссплатформенный SSH-клиент на основе Go-конкурентности + локальный WebSocket + xterm.js. Встроены: мониторинг ресурсов системы, удалённый файловый менеджер, AI-чат и интеграция с MCP.
- [uniTerm](https://github.com/ys-ll/uniterm) - Терминальное ПО с автономным AI Agent, поддерживающее SSH/Telnet/Mosh, SFTP/FTP, RDP/VNC/SPICE, базы данных, SSH-туннели и мониторинг серверов.
- [Klustr](https://github.com/SametKUM/klustr) - Быстрый и лёгкий десктопный клиент для Kubernetes. Агрегация нескольких кластеров, живой UI на информерах, встроенная поддержка Helm, Argo CD, Flux CD и Gateway API. Ничего не устанавливается в кластер.
- [MockWails](https://github.com/tacheraSasi/mockwails) - Комплексное десктопное приложение для разработчиков, тестировщиков и API-дизайнеров для эффективного создания и управления mock HTTP-серверами.
- [Transok](https://github.com/bent2685/transok-wails) - На основе Wails + React, инструмент для передачи файлов в локальной сети.
- [Cantor](https://github.com/evercyan/cantor) - Личное приложение для хранения изображений на основе Wails + Vue + GitHub API.
- [DevToolKit](https://github.com/qaware/dev-tool-kit) - Десктопное приложение с множеством полезных инструментов для разработчиков ПО.
- [eDEX-UI Golang](https://github.com/GxxkX/edex-ui-golang) - Кроссплатформенный настраиваемый эмулятор терминала в научно-фантастическом стиле, переписанный с использованием Go и Wails. Включает мониторинг системы в реальном времени, поддержку сенсорных экранов и футуристические темы. Размер уменьшен с больших размеров Electron до всего 41.9MB.
- [Restmate](https://github.com/aunjaffery/restmate) - Современный легковесный кроссплатформенный клиент для Rest API, предназначенный для упрощения и ускорения процесса тестирования для разработчиков.
- [Justnotes](https://github.com/justmiles/justnotes) - Редактор Markdown, похожий на Typora.
- [Optimus](https://github.com/Splode/optimus) - Десктопное приложение для сжатия, оптимизации и конвертации изображений.
- [Triangula GUI](https://github.com/RH12503/triangula-gui) - Легковесное приложение, использующее Triangula для генерации треугольных изображений и Wails для фронтенда.
- [Modal File Manager](https://github.com/raguay/ModalFileManager) - Файловый менеджер в стиле Vim, расширяемый и настраиваемый.
- [EmailIt](https://github.com/raguay/EmailIt) - Простой отправитель писем в формате Markdown с блокнотами, шаблонами и скриптами для обработки текста.
- [ScriptBar](https://github.com/raguay/ScriptBarApp) - xBar в одном окне с выводами от сервера Node-Red.
- [Bulletin Board](https://github.com/raguay/BulletinBoard) - Простое диалоговое окно для обмена сообщениями с шаблонами, созданными пользователями.
- [Spirit](https://github.com/o8x/spirit) - Получите изображение из буфера обмена или локально и разместите его на рабочем столе.
- [Owlly](https://github.com/asunlabs/owlly) - Уведомляйте свою команду Slack об изменениях .env одним бинарным файлом.
- [GitHelper](https://github.com/xusenlin/git-helper) - Простой и красивый помощник для работы с Git.
- [CryptoBox](https://github.com/istommao/CryptoBox) - Простой и полезный инструмент для криптографии.
- [MT-SATA-server](https://github.com/newproplus/MT-SATA-server) - Полуавтоматический сервер помощника для торговли на платформе MetaTrader.
- [CFN Tracker](https://github.com/GreenSoap/cfn-tracker) - Инструмент для отслеживания данных о живых матчах любого аккаунта Street Fighter V CFN.
- [Hatt](https://github.com/FrenchGithubUser/Hatt) - Мета-поисковая система для прямой загрузки и потоковых файлов в интернете.
- [ChYing](https://github.com/yhy0/ChYing) - Комплексный инструмент безопасности, предназначенный для упрощения различных задач тестирования безопасности.
- [QuickQuery](https://github.com/mmghv/QuickQuery) - Простой инструмент для выполнения запросов к SQL-базам данных, созданный с использованием Wails (Go и Vue.js).
- [Loris Tunnel](https://github.com/RangerWolf/loris-tunnel-app/) - Быстрый и надежный менеджер SSH-туннелей с графическим интерфейсом для создания, управления и мониторинга туннелей с автоматическим переподключением.
- [RWKV-Runner](https://github.com/josStorer/RWKV-Runner) - Инструмент управления, запуска и взаимодействия с RWKV LLM, совместимый с API OpenAI.
- [SpLE](https://github.com/Vovan-VE/supaplex-levels-editor) - Редактор уровней Supaplex для веба и десктопа.
- [Rolens](https://github.com/garraflavatra/rolens) - Интуитивно понятный кроссплатформенный GUI для MongoDB.
- [Moo](https://github.com/imf4ll/moo) - Музыкальный плеер на основе YouTube.
- [PasswordME](https://github.com/avelex/passwordme) - Миниатюрный кроссплатформенный менеджер паролей с функцией генерации.
- [Status Updater](https://github.com/turnkey-commerce/status-updater) - Доступный интерфейс для пользователей с ограниченным зрением для регулярного обновления статуса или запроса контакта с удаленными опекунами.
- [PF_Tools](https://github.com/pfinal-nc/wails_pf) - Простое крутое приложение-часы для рабочего стола.
- [Quran-Terjeman_Org](https://github.com/nnttoo/quran-terjemah_org) - Десктопное приложение для чтения и воспроизведения рецитаций Корана.
- [Swallow](https://github.com/rangwea/swallow-wails) - Крутой клиент для статических блогов.
- [Go-Architect](https://github.com/go-architect/go-architect) - Инструмент анализа архитектуры для проектов на Golang.
- [RemoteController](https://github.com/PiterWeb/RemoteController) - Альтернатива Steam Remote Play, основанная на P2P и игровых контроллерах.
- [Tiny RDM](https://github.com/tiny-craft/tiny-rdm) - Современный легковесный кроссплатформенный менеджер Redis для Mac, Windows и Linux.
- [Nuga](https://github.com/mishamyrt/nuga-app) - Приложение для управления клавиатурами NuPhy®.
- [Easygen](https://github.com/faith0831/easygen) - Простой и удобный генератор кода, который эффективно сокращает повторяющуюся работу и повышает эффективность разработки.
- [Nui](https://natsnui.app/) - Бесплатный и открытый GUI для управления NATS. Легко управляйте ядром NATS, потоками и хранилищами.
- [Gahara Video Editor](https://github.com/Gahara-Editor/gahara) - Видеоредактор, вдохновленный Vim.
- [RocketBlend Desktop](https://github.com/rocketblend/rocketblend-desktop) - Автономный клиент, лаунчер и инструменты для проектов Blender.
- [Ai Gui](https://github.com/pwh-pwh/ai-gui) - Простое программное обеспечение для ежедневных вопросов и ответов с использованием AI, значки можно уменьшить для удобного использования в любое время.
- [Serpico](https://github.com/leoantony72/serpico) - Органайзер файлов: организуйте файлы по году, месяцу и типу.
- [Iconium](https://github.com/beyenilmez/iconium) - Инструмент для создания, применения, настройки и обмена пакетами значков для файлов и папок.
- [Resizem](https://github.com/barats/resizem) - Приложение, предназначенное для массовой обработки изображений. Особенно полезно для пользователей, которым нужно изменять размер, конвертировать и управлять большим количеством файлов изображений одновременно.
- [Callie](https://github.com/MikeyA-yo/callie) - Десктопное приложение для групповых и конференц-звонков.
- [wechatDataBackup](https://github.com/git-jiadong/wechatDataBackup) - Приложение для Windows для экспорта и просмотра истории чатов WeChat на ПК.
- [WailsTerm](https://github.com/rlshukhov/wailsterm) - Простое полупрозрачное терминальное приложение, созданное с использованием Wails и Xterm.js.
- [Kafka-King](https://github.com/Bronya0/Kafka-King) - Современный и практичный GUI-клиент для Kafka.
- [ES-King](https://github.com/Bronya0/ES-King) - Современный и практичный GUI-клиент для Elasticsearch.
- [Minesweeper XP](https://git.new/Minesweeper-XP) - Испытайте классический Minesweeper XP (+ 98 и 3.1) на macOS, Windows и Linux!
- [grpcmd-gui](https://grpc.md/gui) - Современное кроссплатформенное десктопное приложение и клиент API для разработки и тестирования gRPC.
- [go-stock](https://github.com/ArvinLovegood/go-stock) - Просмотр данных китайских акций, созданный с использованием Wails и NavieUI.
- [Sync Folder](https://github.com/zaaack/sync-folder) - Простое приложение для синхронизации папок, использование памяти в фоновом режиме очень низкое.
- [serial reader window](https://github.com/nnttoo/serial_reader/) - Открытое приложение для чтения данных с последовательных портов (COM) на Windows.
- [PZ Admin](https://github.com/beyenilmez/pz-admin) - Десктопное приложение для управления серверами Project Zomboid с использованием RCON.
- [SRSC-Client](https://github.com/ooyyh/SRSC-Client) - Простой клиент для управления объектами S3, теоретически поддерживающий управление всеми хранилищами, совместимыми с протоколом S3.
- [Zen](https://github.com/ZenPrivacy/zen-desktop) - Эффективный блокировщик рекламы и защитник конфиденциальности для Windows, macOS и Linux.
- [Balance Timer](https://github.com/gVguy/balance-timer) - Приложение, которое помогает управлять продуктивностью и периодами отдыха в течение дня.
- [goer](https://github.com/Illusionna/LocalTransfer) - Быстрый кроссплатформенный HTTP-файловый сервер.
- [Maxx-gui](https://github.com/dusbot/maxx-gui) - Мощный универсальный сетевой сканер, созданный на Wails.
- [WailBrew](https://github.com/wickenico/WailBrew) - Минималистичный GUI для Homebrew на macOS.
- [Yaimg](https://github.com/asktiny/yaimg) - Лаконичное и эффективное десктопное ПО для сжатия изображений, поддерживает популярные форматы.
- [HurlStudio](https://github.com/the-sumeet/hurlstudio) - GUI для [Hurl](https://hurl.dev/).
- [Kite Desktop](https://github.com/eryajf/kite-desktop) - Десктопное приложение для управления несколькими кластерами Kubernetes, созданное на Wails v3.
- [SpaceBrowser](https://github.com/Kiord/SpaceBrowser) - Кроссплатформенный визуализатор файловой системы на основе treemap.
- [Voidraft](https://github.com/landaiqing/voidraft.git) - Инструмент для разработчиков для удобной записи текстовых фрагментов
- [Peirato's Piano](https://piano.peirato.com/) - Легковесная десктопная клавиатура пианино с поддержкой подключения MIDI-устройств.
- [Zettl](https://github.com/vlin02/zettl) - Быстрый и легкий буфер обмена для macOS с автоматической подсветкой синтаксиса.
- [Checklist](https://github.com/nicolasghs/checklist) - Чистое кроссплатформенное приложение для управления задачами.
- [WhoDB](https://github.com/clidey/whodb) - Легкое современное средство управления базами данных, поддерживающее Postgres, MySQL, MariaDB, SQLite, Redis, MongoDB и многое другое.
- [Twitter/X Media Batch Downloader](https://github.com/afkarxyz/Twitter-X-Media-Batch-Downloader) - GUI-инструмент для пакетной загрузки изображений и видео оригинального качества из аккаунтов Twitter/X, работает на базе gallery-dl от [@mikf](https://github.com/mikf/gallery-dl)
- [cattail](https://github.com/nerdyslacker/cattail) - Неофициальный клиент Tailscale/Headscale для Windows и Linux.
  - [Ya-GUI](https://github.com/d3uceY/Ya-GUI) – Современное настольное приложение для управления ярлыками командной строки и алиасами для [Ya CLI](https://github.com/d3uceY/Ya-CLI). Автор: [@d3uceY](https://github.com/d3uceY).
  - [Clipcat](https://github.com/d3uceY/Clipcat) – Креативный и стильный менеджер буфера обмена для Windows, созданный на Wails. Автоматически сохраняет всё, что вы копируете, с красивым бумажным интерфейсом и мощными функциями. Автор: [@d3uceY](https://github.com/d3uceY).
  - [Cokpyt](https://github.com/d3uceY/Cokpyt) – Графический интерфейс для pip с прямым доступом к PyPI. Потому что жизнь слишком коротка для терминала. [[Документация](https://d3ucey.github.io/Cokpyt/)] Автор: [@d3uceY](https://github.com/d3uceY).
  - [Vectile](https://github.com/d3uceY/vectile) – Локальное RAG-приложение для рабочего стола: индексирует хранилища Obsidian, документы и код в локальную базу SQLite и ищет по смыслу с помощью гибридного векторного и полнотекстового поиска, а доступ к данным открывается AI-агентам через MCP. Без сервера, облака и API-ключа. Автор: [@d3uceY](https://github.com/d3uceY).
- [NetraX](https://github.com/jigarvarma2k20/NetraX) - Инструментарий для перехвата HTTP-трафика и анализа безопасности, представляющий собой базовую open-source альтернативу Burp Suite.
- [MicroFIX](https://github.com/Infinage/microfix) - Современный, легковесный инструмент для тестирования протокола FIX, написанный на Go.
- [Clustta](https://github.com/eaxum/clustta-client) - Программное обеспечение с открытым исходным кодом для управления ассетами и контроля версий в сфере искусства, игр, визуальных эффектов и анимации.
- [AIRemoteWorkspace](https://github.com/MrFengJian/AIRemoteWorkspace) - AI SSH-рабочее пространство для разработчиков: SFTP и Ops Agent в одном клиенте.
- [lemontea](https://github.com/MikeLINGxZ/lemontea) - Кроссплатформенный AI десктопный клиент, созданный на Wails v3.
- [VorPilot](https://github.com/vortilis/vorpilot) - kubectl, but with hands: keyboard-driven Kubernetes-клиент для macOS, Windows и Linux.
- [ViPlay](https://github.com/ctengiz/viplay) - Кроссплатформенный десктопный видеоплеер на Wails v3. На macOS воспроизводит MKV, AVI, HEVC и другие форматы через libmpv; миниатюры в плейлисте, разрезка по маркерам без потери качества, контактные листы и перекодирование.
- [Zentro](https://github.com/ZentroIDE/Zentro) - A project-centric desktop SQL IDE for PostgreSQL, MySQL, SQL Server and SQLite, with environment-aware write guardrails, schema explorer and ERD, Git-backed script tracking, an in-app terminal and a bring-your-own-key AI assistant. Open core: GPL-3.0 core with an optional paid Pro tier. Built with Wails v2.
- [Tetiva](https://github.com/tetiva-app/client) - Десктопный API-клиент для HTTP, gRPC, GraphQL и WebSocket. Коллекции, окружения, история с diff ответов и импорт из Postman, всё хранится в локальном файле SQLite. Работает офлайн и без аккаунта.
- [Kosmika](https://github.com/xydojhuk/Kosmika) - Кроссплатформенное десктопное приложение для хорарной астрологии с собственным движком астрономических расчётов на Go. Работает офлайн. Создано с использованием Wails v2, React и TypeScript.

### С закрытым исходным кодом

- [Xiaobaitu AI](https://xiaobaituai.com/download) - Простое в использовании приложение с искусственным интеллектом.
- [Firebox](https://gitee.com/fireclub/firebox) - Десктопное приложение, разработанное на основе интерфейса Riot LCU для League of Legends.
- [Krater](https://moonguard.dev/krater) - Легковесное кроссплатформенное десктопное приложение, которое революционизирует отладку приложений Laravel.
- [Mchat](https://marcio199226.github.io/mchat-site/public/) - Анонимный мультиплатформенный чат с некоторыми уникальными возможностями ([Webapp](https://mchat-web-client.vercel.app/#/home)).
- [Tuna Desktop](https://tuna.am/blog/tuna-desktop-first/) - Приложение для создания HTTP/TCP туннелей для доступа из интернета к localhost.
- [DBNova](https://dbnova.ruiransoft.com/) - Клиент баз данных для разработчиков (SQL/NoSQL) со встроенным TypeScript-конструктором запросов.
- [Redis Viewer](https://redisviewer.com) - Бесплатный десктопный клиент Redis для просмотра больших объёмов данных, декодирования Java-сериализации и локального анализа производительности.
- [RacePulse](https://racepulse.racing/) - Бесплатные оверлеи телеметрии в реальном времени для симрейсинга в iRacing, Le Mans Ultimate, F1 25/24, Assetto Corsa, ACC и Assetto Corsa EVO, с VR-виджетами. Создано на Wails v3 и React.

## Учебные материалы

- [Создание кроссплатформенного десктопного приложения с Go и Wails](https://www.twilio.com/blog/build-cross-platform-desktop-application-go-wails) - Учебник от Twilio.
- [Введение в Go, используя ваш любимый JS](https://dev.to/mvaodhan/an-introduction-to-go-by-leveraging-your-favorite-js-flavor-192o).
- [flybird-m3u8downloader](https://github.com/youwen21/flybird-m3u8downloader) - Простой в использовании загрузчик m3u8.

## Статьи
