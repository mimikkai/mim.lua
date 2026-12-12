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
        label = "Язык ответа",
        description = "Язык, на котором модель пишет ответ",
        field_type = "SELECT",
        params = { options = { "ru", "en" } },
        default = "ru"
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
--   SELECT  → params = { options = { "…", "…" } }
-- editor по умолчанию — "single": одно слово или несколько слов в строке.
mim.columns = {
    A = {
        label = "Название",
        description = "Наименование товара",
        field_type = "TEXT",
        params = { editor = "single", max_length = 200 },
        is_required = true,
        read_only = false
    },
    B = {
        label = "Категория",
        description = "Категория товара из фиксированного списка",
        field_type = "SELECT",
        params = { options = { "Электроника", "Продукты", "Одежда", "Прочее" } },
        is_required = true,
        read_only = false
    },
    C = {
        label = "Цена",
        description = "Цена товара в рублях",
        field_type = "NUMBER",
        params = { min = 1, max = 1000000, step = 1 },
        is_required = true,
        read_only = false
    },
    D = {
        label = "Описание",
        description = "Несколько абзацев с markdown-разметкой",
        field_type = "TEXT",
        params = { editor = "markdown" },
        is_required = false,
        read_only = false
    },
    E = {
        label = "В наличии",
        description = "Товар есть на складе",
        field_type = "BOOLEAN",
        is_required = false,
        read_only = false
    }
}

-- Фигурные скобки в тексте подставляются значениями default из mim.variables.
mim.prompt = ([[Проанализируй строку из каталога {catalog}.
Проверь корректность названия, категории, цены в {currency}, описания и наличия.
Категория должна быть одной из: Электроника, Продукты, Одежда, Прочее.
Язык ответа: {lang}.
Если уверенность ниже {min_confidence} — снизь confidence.
Если находишь ошибки - предложи исправления]]):gsub("{([%w_]+)}", function(name)
    local value = mim.variables[name]
    if type(value) == "table" then value = value.default end
    return value ~= nil and tostring(value) or nil -- nil оставляет {name}
end)

mim.entry = {
{
A = "Ноутбук ASUS VivoBook 15",
B = "Электроника",
C = 45990,
D = [[15.6" экран, 16 ГБ ОЗУ, 512 ГБ SSD.

- подходит для офиса и учёбы
- гарантия 2 года]],
E = true
},
{
A = "Кофе молотый Jacobs Monarch 250г",
B = "Продукты",
C = 349,
D = [[Средняя обжарка, вакуумная упаковка.

**Подходит** для турки и френч-пресса.]],
E = true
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
