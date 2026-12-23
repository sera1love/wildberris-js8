## Online Shopping — ТЗ №8 — CSS Refactoring & Design System

Frontend v8.0. Логика и данные модульной версии ТЗ №7 сохранены.
Все деньги, вход и права администратора — учебная имитация. Java Backend не подключается.

ДЕРЕВО ПРОЕКТА
index.html
products.json
README.md
styles/
  main.css          точка входа CSS, только @import
  tokens.css        переменные дизайн-системы
  base.css          box model, типографика, фон, скроллбары, фокус
  layout.css        шапка, контейнер, навигация, сетки разделов
  components.css    кнопки, карточки, поля, бейджи, таблицы, сообщения, итоги
  pages.css         особенности каталога, корзины, кабинета, банка, заказов, админки, аналитики
  responsive.css    медиа-запросы
  utilities.css     служебные классы, правило скрытия
js/
  main.js           точка входа JS, обработчики, запуск
  constants.js      ключи, статусы, стадии, 10%, лимит, стартовый Debit
  validators.js     чистые проверки строк, ID, количества, сумм, структур
  storage.js        единственное место с localStorage и JSON; чтение products.json
  store.js          одно состояние, загрузка шести ключей, подтверждённые изменения
  catalog.js        товары, категории, фильтры, сортировка, архив, проверка ссылок
  cart.js           корзина, количество, предварительная сумма
  account.js        регистрация, вход, выход, Google-кнопка
  orders.js         создание заказа со снимком, чтение истории
  bank.js           счета, переводы, проценты, погашение, оплата, факт оплаты
  admin.js          допуск к изменениям и стадии обработки
  analytics.js      продажи, средний чек, рейтинг по оплаченным снимкам
  ui.js             отрисовка DOM и сообщений

Старый монолитный style.css в рабочем проекте отсутствует и не подключается.
Резервная версия v7.0 хранится отдельно.

ЗАПУСК
1. Открыть папку проекта в VS Code.
2. Расширение Live Server → правый клик по index.html → Open with Live Server.
3. Один и тот же адрес и порт, обычно http://127.0.0.1:5500/index.html.
Прямой запуск file:// не используется: ES-модули и fetch требуют HTTP.

ПОРЯДОК ПОДКЛЮЧЕНИЯ CSS
index.html содержит одну строку: <link rel="stylesheet" href="./styles/main.css">
styles/main.css содержит только @import в таком порядке:
  tokens → base → layout → components → pages → responsive → utilities
Все @import стоят в начале файла, до любых правил. Пути внутри CSS считаются
от самого CSS-файла, поэтому "./tokens.css" resolveится в styles/tokens.css.
Порядок задуман так: сначала значения, затем базовые правила, затем каркас,
затем общие элементы, затем частные экраны, затем адаптация, затем служебные
переопределения. Специфичность не наращивается цепочками селекторов.

ТОКЕНЫ (styles/tokens.css, 60 переменных в :root)
Цвета доминирующей семьи: --color-brand, --color-brand-deep, --color-brand-violet,
  --color-brand-mid. Палитра взята из темы маркетплейса: фуксия и фиолет.
Акценты и семантика: --color-info (Debit, справочные бейджи),
  --color-success (оплачено, доступный кредит), --color-warning (архив, ссылки,
  учебный админ-режим), --color-danger (ошибки, удаление).
Нейтральные слои: --color-bg, --color-bg-sunken, --color-surface,
  --color-surface-raised, --color-surface-overlay, --color-border,
  --color-border-strong, --color-scrim.
Текст: --color-text, --color-text-dim, --color-text-muted,
  --color-text-placeholder, --color-on-brand, --color-focus.
Градиенты: --gradient-brand, --gradient-brand-soft, --gradient-success,
  --gradient-danger, --gradient-edge.
Типографика: --font-base, --font-size-xs…3xl, --line-height-base,
  --line-height-loose, --font-weight-normal/medium/bold.
Отступы: --space-2xs, xs, sm, md, lg, xl, 2xl, 3xl.
Размеры и форма: --radius-sm/md/lg/pill, --container-max, --sidebar-width,
  --control-height, --step-size, --border-width, --shadow-sm/md/header, --ring-focus.
Движение: --motion-fast/base/slow, --easing.

Проверка С5: изменить --color-brand или --space-lg в tokens.css — обновятся
все кнопки, карточки, поля и отступы, которые используют var(). Вернуть значение.

ПРАВИЛА ИМЁН КЛАССОВ
Роль элемента — базовый класс: .btn, .card, .field, .badge, .notice.
Вариант роли — модификатор: .btn-primary, .btn-ghost, .btn-danger, .btn-sm, .btn-block.
Состояние — отдельный класс: .active, .selected, .archived, .editing, .done, .current.
Семантика сообщения — .notice.ok и .notice.error; текст сообщения всегда словами.
Служебное скрытие — .hidden.
Исторические классы проекта (.primary, .ghost, .small, .wide, .remove, .step,
.more, .panel, .filters, .product, .order, .category, .sort, .admin-tab, .nav-btn)
сохранены, потому что их выставляет ui.js через className и classList.
Они не дублируют правила, а входят в общие группы селекторов components.css.

КАРТА ПЕРЕНОСА СЕЛЕКТОРОВ (старый style.css → новый файл)
:root, все переменные                        → tokens.css (переименованы в токены)
*, html, body, body::before                  → base.css
::-webkit-scrollbar*, scrollbar-color        → base.css
:focus-visible, ::selection                  → base.css
@keyframes rise, prefers-reduced-motion      → base.css
.header, .header-inner, .logo, .logo span    → layout.css
.nav, .header-cart, .header-cart-label       → layout.css
.container, .section, .columns, .side        → layout.css
.list-head, .filter-row, .filter-title       → layout.css
.buttons, .fields, .panel-head, .admin-head  → layout.css
.admin-tabs, .admin-toolbar                  → layout.css
.bank-cards, .guest, .admin-stats, .admin-payments → layout.css
.footer                                      → layout.css
button, .primary, .ghost, .small, .wide      → components.css (группа .btn)
.remove, .step, .more, .pay-btn, .nav-btn    → components.css
input, select, .field-label, .search, .num   → components.css (группа .field)
.form-error, .hint, .block-title             → components.css / pages.css
.panel, .filters, .text-block, .card         → components.css (общая поверхность)
.notice, .notice.ok, .notice.error           → components.css
.badge, .ref-chip, .stage-step, .version,
.admin-mode-chip                             → components.css (общая группа бейджей)
.admin-table, th, td, tr.archived, tr.editing→ components.css
.table-wrap (новый общий контейнер)          → components.css
.muted-cell, .ref-chips, .admin-actions      → components.css
.totals, .total-row, .total-row.sum          → components.css
#catalog, .product, .name, .category-label,
.price, #catalog.empty, #details, #counter   → pages.css
.cart-by-id                                  → pages.css
.account-name/email/orders, .google-block    → pages.css
.bank-sum, .bank-line, .bank-form            → pages.css
.history-list, .order, .order-head/items/foot→ pages.css
.admin-form-mode, #productForm, #categoryForm→ pages.css
.cat-row, .cat-name, .cat-counts, .cat-rename→ pages.css
.stage-track, .stage-step, .stage-note       → pages.css
.stat-card, .stat-label, .stat-value         → pages.css
.pay-card, .pay-card-head, .pay-card-note    → pages.css
.share-bar, .share-bar i, .rating-row        → pages.css
все @media                                   → responsive.css
.hidden                                      → utilities.css

ОБЩИЕ ВИЗУАЛЬНЫЕ СЕМЕЙСТВА
Кнопка: одно базовое правило button, .btn задаёт высоту, отступы, шрифт, радиус.
  Варианты только меняют цвет: .primary/.btn-primary, .ghost/.btn-ghost,
  .remove/.btn-danger, размер .small/.btn-sm, ширина .wide/.btn-block.
  Состояния :hover, :active, :focus-visible, :disabled описаны один раз.
Карточка: .card, .panel, .filters, .product, .order, .stat-card, .pay-card,
  .text-block, .admin-form-mode, .account-orders получают общий фон, рамку, радиус.
Поле: input, select, .field — общая высота, рамка, фокус-кольцо.
Таблица: .admin-table внутри .table-wrap с overflow-x: auto.
Статус: .badge и его варианты .pay/.status/.stage, .ref-chip.cart/.order,
  .stage-step.done/.current, .notice.ok/.error — различаются и текстом, и цветом.
Навигация: .nav-btn и .nav-btn.active, счётчик корзины .header-cart.

АДАПТИВНОСТЬ
Базовый макет компактный, расширения через min-width.
375 px: каталог 1 колонка, навигация переносится, формы в столбик,
  wide-таблицы прокручиваются внутри .table-wrap, страница не скроллится по горизонтали.
560 px: каталог 2 колонки, показатели 2 колонки.
768 px: каталог 2 колонки, банк и гостевые формы в 2 колонки, показатели 3 колонки,
  строка фильтра становится горизонтальной.
1080 px: сайдбар 340 px, каталог 3 колонки, показатели 4 колонки.
1440 px: каталог 4 колонки, контейнер ограничен 1200 px.
Промежуточные ширины обслуживаются теми же правилами, резких переломов нет.

ОБОСНОВАННЫЕ ИСКЛЮЧЕНИЯ
1. .hidden { display: none !important; } в utilities.css. Разделы и панели
   используют display: grid/flex; при равной специфичности они переопределили бы
   обычное правило скрытия и показали бы закрытые личные и административные данные.
   Это единственное !important в проекте, оно служебное и объяснено в комментарии.
2. prefers-reduced-motion отключает анимации через !important — служебное правило
   доступности, иначе частные transition переопределили бы его.
3. Динамический inline-стиль width у .share-bar i задаёт ui.js по вычисленной доле
   выручки. Это данные, а не оформление, поэтому в CSS не выносится.
4. Внешний скрипт accounts.google.com/gsi/client — сторонний сервис входа,
   сохранён из предыдущих версий, не относится к CSS.
5. Литералы в медиа-порогах, процентах и единичных размерах (1px полоса, 3px маркер
   заказа, 6px высота share-bar) оставлены числами: это не повторяющиеся роли.

СОХРАНЕНИЕ HTML/JS-КОНТРАКТА
Все ID, data-tab и классы, которые используют querySelector, classList и ui.js,
сохранены без переименования. Изменения в JS касаются только строковых className
при создании элементов: к .product, .order, .stat-card, .pay-card добавлен общий
класс .card, к кнопке «Подробнее» — .btn .btn-ghost .btn-block. Логика, расчёты,
проверки, ключи и форматы данных не менялись.
isLoggedIn и isAdmin остаются временными и сбрасываются перезагрузкой.
Визуальное скрытие не заменяет проверку доступа: requireAdmin и ensureBank
по-прежнему проверяются в функциях изменения.

ХРАНЕНИЕ (шесть ключей, форматы не менялись)
os_profile, os_cart, os_orders, os_bank, os_catalog, os_order_admin.
Повреждённый JSON не подменяется стартовыми данными, стартовые 10 000 ₽ повторно
не выдаются, сохранённый пустой каталог остаётся пустым.

УЧЕБНЫЕ ДАННЫЕ
Имя: Алексей
Email: student@example.com
Адрес: Учебная, 10
Оплата: Debit или Credit
Админ-режим: войти → «Режим администратора» в личном кабинете.

ПОДГОТОВКА ТЕСТОВОЙ КОПИИ
DevTools → Application → Local Storage → адрес проекта → скопировать значения
шести ключей в отдельный текстовый файл. Для чистого состояния удалять только
эти шесть ключей. Программный экспорт/импорт не добавлялся.

ОГРАНИЧЕНИЯ
Вход, права и деньги — имитация. Реальные пароли, токены и платёжные данные
не используются. Балансы, лимиты и окончательные цены проверит Java Backend.
