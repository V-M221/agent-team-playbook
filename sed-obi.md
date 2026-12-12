# СЭД · Компоненты DS OBI

Для V-M221/ozon-sed-dashboard. [Каталог DS OBI → 2. Components](https://www.figma.com/files/987491140820622036/folder/268883359). Сверка 12.12.2026 по наборам вариантов Figma и коду СЭД 3.1.25. Справочник помогает выбрать компонент. При расхождении параметров библиотеки со справочником актуализируй запись по оригиналу.

## Выбор размера

В интерфейсе СЭД вся команда по умолчанию предпочитает компактные варианты DS OBI. Выбирайте самый компактный штатный вариант, при котором текст читается, фокус виден, а по элементам удобно попадать. Если нужен более крупный вариант, кратко укажите причину.

Для Button, InputSelect и TableCell сначала проверь размер 400, для InputSlider — 500, для Dropdown — Paddings 400 (8 px). Номер размера действует внутри конкретного семейства. Проверяй составной контрол целиком, включая подпись, ошибки и иконки. Не уменьшай компоненты вручную ради плотности.

## Как работать с компонентами

1. До проектирования найди в каталоге компонент для каждого элемента. Открой его документацию и основной набор, проверь комбинацию свойств и вложенные элементы. Исключи устаревшие ❌. Для 🚧 проверь готовность и наличие стабильной замены. Узкая панель Chrome сама по себе не означает мобильный вариант.
2. Дизайнер использует связанные экземпляры OBI, сохраняет переменные, текстовые стили и иконки. Для каждой части экрана передаёт ссылку на узел, вариант и значения свойств, размеры, отступы, радиус, типографику, токены обеих тем, правила переноса и смены состояний. Указывает, что видит пользователь при загрузке, ошибке и пустой выдаче.
3. Фронтенд сверяет свойства с оригиналом и действующим кодом. Используй общий компонент проекта, если он соответствует OBI. При отсутствии готовой реализации воспроизведи контракт OBI в переиспользуемом HTML/CSS/JS. Если штатный вариант не решает задачу, опиши ограничение и согласуй отклонение с дизайнером до реализации. Отметь причину и область действия в справочнике.
4. При первом использовании нового компонента или изменении библиотеки обнови этот файл в той же итерации. Запиши дату, ссылку на набор, допустимые состояния, параметры выбранного варианта, токены, соответствие коду и расхождения. Если доступа нет, явно укажи, что осталось проверить.

## Кнопки

[Button](https://www.figma.com/design/sHL2Z3F5b5IEGG1Rn5xSdi/Button?node-id=10-1908) · Style = ActionPrimary / ActionSecondary / AccentPrimary / Negative. State = Default / Disabled / Loading. Data = Off / On. [ButtonCustom](https://www.figma.com/design/sHL2Z3F5b5IEGG1Rn5xSdi/Button?node-id=10-683) использует Preset = Default / LightPrimary / GreyActionPrimary / AquaPrimary. Сначала проверь обычный Button.

| Size | Высота, px | Радиус, px | Отступ слева / сверху, px |
| --- | ---: | ---: | ---: |
| 400 | 32 | 10 | 12 / 8 |
| 500 | 44 | 12 | 16 / 10 |
| 600 | 56 | 16 | 24 / 16 |
| 700 | 72 | 20 | 32 / 24 |

Замеры базовых экземпляров. Ширину определяет содержимое. Для компактной панели начни с 400. В Loading исключи повторную отправку, в Disabled проверь блокировку мышью и клавиатурой.

## Поля и выпадающий список

[Input](https://www.figma.com/design/BsD3pkm0lM91gMAfdv5lwQ/Inputs?node-id=347-6833), [InputDate](https://www.figma.com/design/BsD3pkm0lM91gMAfdv5lwQ/Inputs?node-id=7053-57358) и [InputSelect](https://www.figma.com/design/BsD3pkm0lM91gMAfdv5lwQ/Inputs?node-id=2999-24289) имеют общие оси вариантов.

| Свойство | Значения |
| --- | --- |
| Size | 400 / 500 / 600 |
| Theme | Solid / Transparent |
| State | Default / Disabled / ReadOnly / Loading / Active |
| Status | Neutral / Success / Error |
| Filled | False / True |
| LabelPosition | Inside / Before / Outside |
| ErrorPosition | Outside / Inside |

Theme задаёт оформление поля. Светлый и тёмный режимы проверяй отдельно. Статус валидации независим от состояния взаимодействия. Проверяй наличие конкретной комбинации в Figma. Измеряй сам контрол отдельно от подписи и строки ошибки.

- [InputSearch](https://www.figma.com/design/BsD3pkm0lM91gMAfdv5lwQ/Inputs?node-id=5545-6147) имеет те же Size, Theme, Filled. State = Default / Loading / Disabled / Active. Status = Neutral / Error.
- [InputSlider](https://www.figma.com/design/BsD3pkm0lM91gMAfdv5lwQ/Inputs?node-id=3253-5822) имеет Size 500 / 600, State = Default / Disabled / Loading / Active, Status = Neutral / Error.
- [Dropdown](https://www.figma.com/design/PA3rW6pRHEF6f8axH15DL1/Dropdown?node-id=4001-14492) имеет Paddings 400 (8 px) / 500 (12 px), радиус образца 8 px. Открытие списка, фокус пункта, выбор и пустой результат проверяй в составе сценария InputSelect. Это не значения свойства Paddings.

## Таблицы

[TableRow](https://www.figma.com/design/g5nuBsrkOE1g3XvdQnQcIM/Table?node-id=7347-44599) имеет варианты Default / Custom. У вложенных TableCell есть state = Default / Hover / LineHover / Active / Loading / Error и v-align = Top / Center. Различай наведение на ячейку и на строку.

| Ячейка | Высота образца, px | Отступ слева / сверху, px |
| --- | ---: | ---: |
| [400](https://www.figma.com/design/g5nuBsrkOE1g3XvdQnQcIM/Table?node-id=2107-2523) | 40 | 8 / 4 |
| [500](https://www.figma.com/design/g5nuBsrkOE1g3XvdQnQcIM/Table?node-id=2107-2685) | 48 | 8 / 8 |
| [600](https://www.figma.com/design/g5nuBsrkOE1g3XvdQnQcIM/Table?node-id=2107-2847) | 64 | 8 / 16 |

[Sort](https://www.figma.com/design/g5nuBsrkOE1g3XvdQnQcIM/Table?node-id=2107-3190) занимает 16 × 16 px. Состояния Default / Hover / ActiveUp / ActiveDown. Сверяй направление со значениями в строках и aria-sort заголовка. Для Text-1-string и Number-1-string есть Placeholder = No / Yes.

## Текущая реализация СЭД

Эти значения описывают код 3.1.25. Они не подтверждают согласование отклонений.

- В ui/preview-compact-obi.css у фильтра и поля даты высота 32 px, радиус 10 px, отступы по горизонтали 10 px. У фильтра интервал 4 px, значение 14/20 px, стрелка и загрузчик 16 px. Стрелка разворачивается на 180° при открытии.
- В ui/preview-table-obi.css используется Onest, затем Inter. Основной текст 14/20 px, заголовок 14/16 px при весе 400. Высота 44 px у заголовка и части ячеек отличается от образцов TableCell. При доработке выясни, нужна ли такая плотность, и зафиксируй решение. Не переноси 44 px в новые таблицы автоматически.
- Меняй исходники в ui/. Выполни npm run build:ui, npm run lint и node --test test/*.test.cjs. Проверь собранную панель в браузере в обеих темах, в узком и полном режиме. Пройди клавиатурой, проверь видимый фокус, hover, нажатие, длинные значения и применимые состояния. Приложи сравнение с Figma и перечисли непроверенные случаи.

## Где искать остальные компоненты

В каталоге найдены следующие семейства. Перед использованием уточни свойства по их собственным наборам.

| Задача | Библиотеки |
| --- | --- |
| Навигация | Tabs, SegmentControl, TabBar, NavBar, Breadcrumbs, LeftMenu, Pagination, DotPagination, Stepper |
| Выбор и действия | Checkbox, RadioButton, Toggle, Chips, TextArea, LinkButton, ActionButton, IconButton, LinkText |
| Обратная связь | Loader, Skeleton, ProgressBar, SystemMessage, Toaster, NotificationBar, Tooltip, Modal, Badge, Indicator |
| Содержимое | Cell, SimpleCard, Accordion, Expand, Icon, Image, Island, Disclaimer, Spotlight, Onboarding, SwipeableWrapper, Rating, BankCard, Chat, PromoCard |

Для постраничной навигации и диалогов в каталоге есть PaginationDesktop / PaginationMobile и ModalDesktop / ModalMobile. Не путай Tabs с TabBar. Для кнопки с одной иконкой проверь IconButton и IconButtonMinimal.
