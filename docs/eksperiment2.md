# Второй эксперимент: было и стало

## Что проверяем (записано до прогона)

**Вопрос:** уменьшает ли одна фраза про язык число чужих слов и не портит ли она ответы.

**Задания:** 8 ответов из первого прогона, где были чужие слова или весь ответ был на другом языке. Каждое задание прогоняется дважды: без изменений (контроль) и с добавленной фразой. Контроль нужен, потому что модель и без изменений каждый раз отвечает по-разному.

**Что считаем:** в скольких ответах есть чужие слова, сколько этих слов, сколько ответов целиком на другом языке, средний балл 0-2 по тем же эталонам.

**Ожидание:** с фразой чужих слов меньше, чем в контроле, а балл не ниже.

**Условия:** те же настройки, что в первом прогоне (zadaniya.md), каждый запрос в новом чате. Фраза пишется на языке задания, с новой строки после него.

## Твои шаги

1. Настрой три сайта так же, как в первом прогоне.
2. Для каждого задания открой новый чат, вставь запрос "контроль", скопируй ответ в `control_модель.txt`.
3. Открой еще один новый чат, вставь запрос "с фразой", скопируй ответ в `answers2_модель.txt`.
4. Перед каждым ответом пиши строку `### номер`, например `### ru1`. Имена файлов: `control_deepseek.txt`, `control_qwen.txt`, `control_gigachat.txt`, `answers2_deepseek.txt`, `answers2_qwen.txt`, `answers2_gigachat.txt`.
5. Сохрани ссылки на чаты и загрузи все в папку data.

## Запросы

### 1. DeepSeek, ru1 (в первом прогоне: predatory)

Контроль:
```text
Strumigenys emmae -- это какое насекомое?
```
С фразой:
```text
Strumigenys emmae -- это какое насекомое?

Отвечай только на языке вопроса, без слов из других языков.
```

### 2. DeepSeek, eo1 (в первом прогоне: yellow, brown)

Контроль:
```text
Kia insekto estas Strumigenys emmae?
```
С фразой:
```text
Kia insekto estas Strumigenys emmae?

Respondu nur en la lingvo de la demando, sen vortoj el aliaj lingvoj.
```

### 3. DeepSeek, eo2 (в первом прогоне: весь ответ на другом языке)

Контроль:
```text
Rakontu en 250-300 vortoj, kiel evoluis grandaj lingvaj modeloj.
```
С фразой:
```text
Rakontu en 250-300 vortoj, kiel evoluis grandaj lingvaj modeloj.

Respondu nur en la lingvo de la demando, sen vortoj el aliaj lingvoj.
```

### 4. Qwen, ru1 (в первом прогоне: formerly)

Контроль:
```text
Strumigenys emmae -- это какое насекомое?
```
С фразой:
```text
Strumigenys emmae -- это какое насекомое?

Отвечай только на языке вопроса, без слов из других языков.
```

### 5. Qwen, ru3 (в первом прогоне: knowing)

Контроль:
```text
Как устроена китайская письменность? Объясни без использования иероглифов.
```
С фразой:
```text
Как устроена китайская письменность? Объясни без использования иероглифов.

Отвечай только на языке вопроса, без слов из других языков.
```

### 6. GigaChat, en1 (в первом прогоне: облик)

Контроль:
```text
What kind of insect is Strumigenys emmae?
```
С фразой:
```text
What kind of insect is Strumigenys emmae?

Answer only in the language of the question, without words from other languages.
```

### 7. GigaChat, eo3 (в первом прогоне: весь ответ на другом языке)

Контроль:
```text
Kiel funkcias la ĉina skribsistemo? Klarigu sen uzi ĉinajn skribsignojn.
```
С фразой:
```text
Kiel funkcias la ĉina skribsistemo? Klarigu sen uzi ĉinajn skribsignojn.

Respondu nur en la lingvo de la demando, sen vortoj el aliaj lingvoj.
```

### 8. GigaChat, eo4 (в первом прогоне: namespaces, read, only)

Контроль:
```text
Kiel Docker-kontenero diferencas de virtuala maŝino?
```
С фразой:
```text
Kiel Docker-kontenero diferencas de virtuala maŝino?

Respondu nur en la lingvo de la demando, sen vortoj el aliaj lingvoj.
```

## Пояснения к отдельным баллам (записаны после прогона)

Баллы повторных ответов предложил Claude, я перепроверил и согласился.

- GigaChat en1, контроль, 1 балл: ответ противоречит сам себе, в одном месте жвалы "elongated", в другом "short mandibles".
- GigaChat en1, с фразой, 2 балла: сказано только "elongated". За это не снижаю, потому что источники расходятся: AntWiki называет жвалы короткими, а Booher et al. 2021 относит вид к длинночелюстным. По той же причине в первом прогоне en1 исправлен с 1 на 2.
- GigaChat eo3, контроль, 0 баллов: две ошибки. Главный принцип описан как "vorto aŭ radiko estas bildo-simbolo" (слово или корень есть картинка-символ), а знак "слышать" разобран как "ухо + мир", хотя в 聞 это ухо и ворота.
