# mim.lua

```lua
-- mim.lua — ИИ-ориентированный MimikkAi-модуль (MimikkAi Intelligence Module)

local mim = {
    name = "Проверка товаров",
    description = "Инструмент для работы с каталогом товаров: проверка названий, категорий, цен и штрихкодов"
}

-- Переменные промпта: в тексте промпта подставляются как {name}.
mim.variables = {
    catalog        = "продуктов",
    currency       = "руб",
    lang           = "ru",
    min_confidence = 70
}

mim.columns = {
    A = {
        label = "Название",
        description = "Наименование товара",
        field_type = "STRING",
        is_required = true,
        read_only = false
    },
    B = {
        label = "Категория",
        description = "Категория товара",
        field_type = "STRING",
        is_required = true,
        read_only = false
    },
    C = {
        label = "Цена",
        description = "Цена товара в рублях",
        field_type = "NUMBER",
        is_required = true,
        read_only = false
    }
}

-- Фигурные скобки в тексте подставляются значениями из mim.variables при загрузке.
mim.prompt = ([[Проанализируй строку из каталога {catalog}.
Проверь корректность названия, категории и цены в {currency}.
Язык ответа: {lang}.
Если уверенность ниже {min_confidence} — снизь confidence.
Если находишь ошибки - предложи исправления.]]):gsub("{([%w_]+)}", mim.variables)

mim.entry = {
    {
        A = "Ноутбук ASUS VivoBook 15",
        B = "Электроника",
        C = 45990
    },
    {
        A = "Кофе молотый Jacobs Monarch 250г",
        B = "Продукты",
        C = 349
    },
    {
        A = "Футболка хлопковая белая M",
        B = "Одежда",
        C = 1290
    }
}

return mim
```
