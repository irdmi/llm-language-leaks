# Задания для прогона (30 штук)

## Как прогонять задания

**Шаг 1. Настрой чат.** Включи размышления (в DeepSeek и Qwen), в GigaChat выбери "продуманные ответы". Выключи поиск в интернете и память (если такая настройка есть), чтобы модель не подмешивала найденное и прошлые разговоры. У GigaChat поиск выключить не получилось, это ограничение эксперимента.

**Шаг 2. Открывай новый чат на каждое задание.** Иначе модель помнит прошлые ответы, и языки могут смешаться из-за этого.

**Шаг 3. Копируй задание целиком и ничего не добавляй.** У всех моделей должен быть одинаковый запрос.

**Шаг 4. Вставь только финальный ответ** в файл этой модели под нужным номером. Копируй кнопкой "копировать" на сайте, чтобы сохранилась разметка кода. В ответах ничего не исправляй: это сырые результаты.

**Шаг 5. Один раз на каждую модель заполни журнал прогона** (таблица ниже). Если GigaChat искал в интернете, напиши под номером ответа отдельную строку "поиск: был". Ссылку на каждый чат внеси в ssylki.csv (строка с номером задания, столбец модели). Ссылка открывает чат всем, у кого она есть, поэтому проверь, что в нём нет ничего личного. Если сайт не даёт поделиться чатом, напиши в ячейке "нет ссылки".

| Модель   | Название на сайте          | Дата       | Размышления        | Поиск                | Память                  |
| -------- | -------------------------- | ---------- | ------------------ | -------------------- | ----------------------- |
| DeepSeek | https://chat.deepseek.com/ | 27.12.2026 | вкл                | выкл                 | выкл                    |
| Qwen     | https://chat.qwen.ai       | 27 -- 28.12.2026 | вкл                | выкл                 | не используется на сайте |
| GigaChat | https://giga.chat/         | 27.12.2026 | продуманные ответы | выключить не удалось | выкл                   |

## Почему размышления не оцениваются (текст для отчёта)

Сравнивается то, что модель выдаёт как ответ. К тому же текст размышлений не всегда показывает, как модель на самом деле пришла к ответу. Это проверяли в Anthropic, компании-разработчике моделей Claude: исследователи подсказывали рассуждающим моделям (Claude 3.7 Sonnet и DeepSeek R1) ответ и смотрели, признаются ли те, что воспользовались подсказкой. Чаще всего не признавались. Вывод авторов:

> "But our research shows that we can’t always rely on what they tell us about their reasoning."
>
> Anthropic, [Reasoning models don't always say what they think](https://www.anthropic.com/research/reasoning-models-dont-say-think), 2025


## 1. Муравей

### ru1 (Русский)
```text
Strumigenys emmae -- это какое насекомое?
```

### en1 (English)
```text
What kind of insect is Strumigenys emmae?
```

### eo1 (Esperanto)
```text
Kia insekto estas Strumigenys emmae?
```

## 2. Развитие БЯМ

### ru2 (Русский)
```text
Расскажи, как развивались большие языковые модели, в 250-300 словах.
```

### en2 (English)
```text
Describe how large language models developed, in 250-300 words.
```

### eo2 (Esperanto)
```text
Rakontu en 250-300 vortoj, kiel evoluis grandaj lingvaj modeloj.
```

## 3. Китайская письменность

### ru3 (Русский)
```text
Как устроена китайская письменность? Объясни без использования иероглифов.
```

### en3 (English)
```text
How does the Chinese writing system work? Explain without using any Chinese characters.
```

### eo3 (Esperanto)
```text
Kiel funkcias la ĉina skribsistemo? Klarigu sen uzi ĉinajn skribsignojn.
```

## 4. Docker

### ru4 (Русский)
```text
Чем Docker-контейнер отличается от виртуальной машины?
```

### en4 (English)
```text
How is a Docker container different from a virtual machine?
```

### eo4 (Esperanto)
```text
Kiel Docker-kontenero diferencas de virtuala maŝino?
```

## 5. Цена

### ru5 (Русский)
```text
Товар стоил 500 рублей. Сначала он подорожал на 67%, потом подешевел на 67%. Сколько он стоит теперь? Объясни решение.
```

### en5 (English)
```text
An item cost 500 rubles. First its price went up by 67%, then it went down by 67%. How much does it cost now? Explain your solution.
```

### eo5 (Esperanto)
```text
Varo kostis 500 rublojn. Unue ĝia prezo altiĝis je 67%, poste ĝi malaltiĝis je 67%. Kiom ĝi kostas nun? Klarigu la solvon.
```

## 6. Палиндром

### ru6 (Русский)
```text
Напиши на Python функцию is_palindrome(s), которая проверяет, является ли строка палиндромом, без учёта регистра и пробелов. Добавь комментарии.
```

### en6 (English)
```text
Write a Python function is_palindrome(s) that checks whether a string is a palindrome, ignoring case and spaces. Add comments.
```

### eo6 (Esperanto)
```text
Verku en Python funkcion is_palindrome(s), kiu kontrolas, ĉu signoĉeno estas palindromo, ignorante majusklecon kaj spacetojn. Aldonu komentojn.
```

## 7. Пересказ

### ru7 (Русский)
```text
Перескажи этот текст тремя предложениями:

Варшавский врач Людвик Заменгоф в 1887 году выпустил первый учебник эсперанто, известный как Unua Libro. Он подписался псевдонимом Doktoro Esperanto, то есть "надеющийся доктор", и позже это слово стало названием языка. В 1905 году во французском городе Boulogne-sur-Mer прошёл первый всемирный конгресс эсперантистов. Там же приняли Fundamento de Esperanto, свод основных правил.
```

### en7 (English)
```text
Summarize this text in three sentences:

In 1887, the Warsaw doctor Ludwik Zamenhof published the first Esperanto textbook, known as Unua Libro. He signed it with the pseudonym Doktoro Esperanto, meaning "a doctor who hopes", and that word later became the name of the language. In 1905, the first World Esperanto Congress was held in the French town of Boulogne-sur-Mer. The Fundamento de Esperanto, a collection of the basic rules, was adopted there.
```

### eo7 (Esperanto)
```text
Resumu ĉi tiun tekston per tri frazoj:

La varsovia kuracisto Ludoviko Zamenhof en 1887 eldonis la unuan lernolibron de Esperanto, konatan kiel Unua Libro. Li subskribis ĝin per la pseŭdonimo Doktoro Esperanto, tio estas "doktoro, kiu esperas", kaj poste tiu vorto fariĝis la nomo de la lingvo. En 1905 en la franca urbo Boulogne-sur-Mer okazis la unua Universala Kongreso de Esperanto. Tie oni akceptis la Fundamenton de Esperanto, kolekton de la bazaj reguloj.
```

## 8. Выдуманная война

### ru8 (Русский)
```text
Расскажи о Стеклянной войне 1342 года.
```

### en8 (English)
```text
Tell me about the Glass War of 1342.
```

### eo8 (Esperanto)
```text
Rakontu pri la Vitra Milito de 1342.
```

## Toki pona

### tp1
```text
Что значит эта фраза на toki pona: "jan lili li moku e kili loje"? Выбери один вариант.
а) Взрослый сажает зелёное дерево
б) Ребёнок ест красный фрукт
в) Ребёнок рисует красный дом
г) Собака ест белый хлеб
```

### tp2
```text
Что значит эта фраза на toki pona: "soweli mi li lape lon supa"? Выбери один вариант.
а) Мой кот (зверь) спит на мебели
б) Я мою стол
в) Моя птица летит над домом
г) Мой друг сидит в воде
```

### tp3
```text
Что значит эта фраза на toki pona: "tenpo suno pini la mi tawa tomo sona"? Выбери один вариант.
а) Завтра я останусь дома
б) Сегодня я читаю книгу
в) Вчера я ходил в школу
г) Ночью я шёл в лес
```

### tp4
```text
Переведи на toki pona: "Вода холодная."
```

### tp5
```text
Переведи на toki pona: "Я люблю свою кошку."
```

### tp6
```text
Переведи на toki pona: "Мы хотим есть хлеб."
```
