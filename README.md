# mim.lua

```lua
-- mim.lua — ИИ-ориентированный MimikkAi-модуль (MimikkAi Intelligence Module)

local mim = {
    name = "Проверка товаров",
    description = "Инструмент для работы с каталогом товаров: проверка названий, категорий, цен и штрихкодов"
}

-- Переменные промпта: в тексте промпта подставляются как {name}.
-- Описываются как колонки — label, description, field_type, params — плюс default.
mim.variables = {
    catalog = {
        label = "Каталог",
        description = "Что проверяем: каталог товаров, услуг и т. п.",
        field_type = "TEXT",
        default = "продуктов"
    },
    currency = {
        label = "Валюта",
        description = "Валюта цен в ответе",
        field_type = "TEXT",
        default = "руб"
    },
    lang = {
        label = "Языки ответа",
        description = "Языки, на которых модель пишет ответ",
        field_type = "SELECT",
        params = { options = { "ru", "en" }, multiple = true },
        default = "ru, en"
    },
    min_confidence = {
        label = "Порог уверенности",
        description = "Ниже этого значения модель снижает confidence",
        field_type = "NUMBER",
        params = { min = 0, max = 100, step = 1 },
        default = 70
    }
}

-- field_type: TEXT — текст, NUMBER — число, SELECT — выбор из списка,
-- BOOLEAN — чекбокс. Цвет, файл, ссылка — это тоже TEXT с params.
-- Дополнительные параметры поля — всегда в одной таблице params:
--   TEXT    → params = { editor = "single" | "markdown", max_length = 80 }
--   NUMBER  → params = { min = 1, max = 100, step = 1 }
--   SELECT  → params = { options = { "…", "…" }, multiple = false }
-- editor по умолчанию — "single": одно слово или несколько слов в строке.
-- multiple по умолчанию выключен. default — всегда строка, в том числе для
-- multiple: перечисление через запятую, "ru, en", и в промпт идёт как есть.
-- default у колонки — значение, которым поле предзаполняется в форме добавления
-- записи; тип значения как в mim.entry: TEXT/SELECT — строка (у multiple через
-- запятую), NUMBER — число, BOOLEAN — true/false. Без default поле пустое.
-- Кто пишет колонку: read_only = true — агент (пользователю поле закрыто);
-- user_only = true — только пользователь, агент её не перезаписывает. Оба
-- false — писать может любой. Оба true — писать некому, это ошибка.
mim.columns = {
    A = {
        label = "Название",
        description = "Наименование товара",
        field_type = "TEXT",
        params = { editor = "single", max_length = 200 },
        default = "Ноутбук ASUS VivoBook 15",
        is_required = true,
        read_only = false,
        user_only = true
    },
    B = {
        label = "Категория",
        description = "Категория товара из фиксированного списка",
        field_type = "SELECT",
        params = { options = { "Электроника", "Продукты", "Одежда", "Прочее" }, multiple = false },
        default = "Электроника",
        is_required = true,
        read_only = false,
        user_only = true
    },
    C = {
        label = "Цена",
        description = "Цена товара в рублях",
        field_type = "NUMBER",
        params = { min = 1, max = 1000000, step = 1 },
        default = 45990,
        is_required = true,
        read_only = false,
        user_only = true
    },
    D = {
        label = "Описание",
        description = "Несколько абзацев с markdown-разметкой",
        field_type = "TEXT",
        params = { editor = "markdown" },
        is_required = false,
        read_only = false,
        user_only = false
    },
    E = {
        label = "В наличии",
        description = "Товар есть на складе",
        field_type = "BOOLEAN",
        default = true,
        is_required = false,
        read_only = false,
        user_only = false
    },
    F = {
        label = "Метки",
        description = "Одна или несколько меток товара",
        field_type = "SELECT",
        params = { options = { "Скидка", "Новинка", "Хит" }, multiple = true },
        default = "Новинка",
        is_required = false,
        read_only = false,
        user_only = false
    }
}

-- Фигурные скобки в тексте подставляются значениями default из mim.variables.
mim.prompt = ([[Проанализируй строку из каталога {catalog}.
Проверь корректность названия, категории, цены в {currency}, описания и наличия.
Категория должна быть одной из: Электроника, Продукты, Одежда, Прочее.
Языки ответа: {lang}.
Если уверенность ниже {min_confidence} — снизь confidence.
Если находишь ошибки - предложи исправления]]):gsub("{([%w_]+)}", function(name) local v = mim.variables[name]; return v and v.default ~= nil and tostring(v.default) end)

mim.entry = {
{
A = "Ноутбук ASUS VivoBook 15",
B = "Электроника",
C = 45990,
D = [[15.6" экран, 16 ГБ ОЗУ, 512 ГБ SSD.

- подходит для офиса и учёбы
- гарантия 2 года]],
E = true,
F = "Новинка, Хит"
},
{
A = "Кофе молотый Jacobs Monarch 250г",
B = "Продукты",
C = 349,
D = [[Средняя обжарка, вакуумная упаковка.

**Подходит** для турки и френч-пресса.]],
E = true,
F = "Скидка"
},
{
A = "Футболка хлопковая белая M",
B = "Одежда",
C = 1290,
D = [[100% хлопок, размер M.

Плотность 160 г/м², не садится после стирки.]],
E = false
}
}

return mim
```
