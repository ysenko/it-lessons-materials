---
marp: true
theme: gaia
_class: lead
paginate: true
backgroundColor: #fff
backgroundImage: url('https://marp.app/assets/hero-background.svg')
footer: 🖥️ Інформатика | 8 клас
header: 🏫 Урок 25
style: |
  .grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
  }
  .grid-item {
    border: 1px solid #eee;
    padding: 15px;
    border-radius: 5px;
    background-color: #fafafa;
  }
  .text-left {
    text-align: left;
    padding: 5px;
  }
  .image-center {
    max-width: 100%; /* Ensures the image scales within its space */
    height: auto;
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }
  .text-large {
    font-size: 40px;
  }
  .text-medium {
    font-size: 30px;
  }
  .text-medium-small {
    font-size: 25px;
  }
  .text-small {
    font-size: 18px;
  }
  .text-tiny {
    font-size: 14px;
  }
  .card {
    border: 1px solid #ddd;
    border-radius: 8px;
    padding: 15px;
    margin: 10px 0;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    background-color: #f9f9f9;
  }
  .important-to-remember {
    background-color: #fff3cd;
    border-left: 6px solid #ffecb5;
    padding: 15px;
    margin: 15px 0;
  }
  .borderless {
    border: 0px;
  }
  .task {
    background-color: #e3f2fd;
    border-left: 5px solid #2196f3;
    padding: 15px;
    border-radius: 8px;
  }
  .emoji-large {
    font-size: 3em;
    text-align: center;
    display: block;
  }
  .notebook {
    background-color: #f1f8e9;
    border-left: 6px solid #8bc34a;
    border-radius: 8px;
    padding: 15px;
    margin: 10px 0;
  }
  .notebook::before {
    content: "✍️ Запишіть у зошит";
    display: block;
    font-size: 0.8em;
    font-weight: bold;
    color: #558b2f;
    margin-bottom: 5px;
  }

---

# Проєкт «Діаграма за даними»

## 🏫 Урок **25**

---

## 🛡️ Пригадуємо: техніка безпеки

<div class="important-to-remember text-medium-small text-left">

- 🖥️ Сідаємо рівно, відстань до екрана — довжина витягнутої руки.
- 🚫 Без їжі, напоїв та верхнього одягу в кабінеті інформатики.
- 🔌 Не чіпаємо кабелі, роз'єми, задню панель монітора чи системного блока.
- ⚡ Не вмикаємо/вимикаємо комп'ютер самостійно, не відкриваємо системний блок.
- 🔥 Побачили дим, почули незвичний звук або сталася помилка — одразу повідомляємо вчителя.

</div>

---

## 🎯 Наш проєкт сьогодні

<div class="text-medium-small">

Покажи, чого ти навчився(-лася) на уроках 23–24: **самостійно** побудуй і оформи **одну діаграму** за готовими даними 📊

</div>

<div class="grid-container text-small">
<div class="card">

### ♻️ Варіант 1
Еко-челендж: скільки вторсировини зібрали класи.

</div>
<div class="card">

### ☀️ Варіант 2
Сонячна станція школи: скільки енергії вироблено і спожито.

</div>
</div>

<div class="important-to-remember text-small">

🔢 Варіант призначить учитель. 👤 Працюємо індивідуально, ⏱️ ~30 хв. Рівні: 🟢 Середній → 🟡 Достатній → 🔴 Високий.

</div>

---

## 🔁 Пригадуємо: діаграми

<div class="grid-container text-small">
<div>

| Що показуємо? | Тип діаграми |
|---|---|
| Порівняння значень | 📊 Стовпчаста |
| Порівняння, довгі назви категорій | 📶 Лінійчата |
| Частки цілого, один ряд | 🥧 Кругова |
| Зміна з часом | 📈 Графік |

</div>
<div>

- ➕ Виділити дані **разом із заголовками** → **Вставлення → Діаграма**.
- ⚙️ **Налаштування** — тип, діапазон, ряди, вид (з накопиченням).
- 🖌️ **Оформлення** — заголовки, легенда, ряди, осі.
- 🖱️ **Подвійне клацання** по складовій — швидке налаштування.

</div>
</div>

<div class="important-to-remember text-small">

🎯 Одну точку можна виділити окремо: *Оформлення → Ряд даних →* **Форматувати точку даних → Додати**.

</div>

---

<section class="task">

## ⌨️ Практична робота. Як почати

<div class="text-medium-small">

1. 📋 Відкрий <a href="https://docs.google.com/spreadsheets/d/14-LV5hni-v1VZF-hZwtgXreALTcwO7mKe8tprhLi8Go/copy" target="_blank" rel="noopener noreferrer">таблицю з даними</a> і натисни **Створити копію**.
2. ✏️ Перейменуй копію на `Урок25_Прізвище`.
3. 🔢 Відкрий аркуш **свого варіанта**, який назвав учитель.
4. 📊 Будуй **одну діаграму**: кожен наступний рівень доповнює ту саму діаграму.

</div>

<div class="grid-container text-small">
<div class="card">

### ♻️ Варіант 1. Еко-челендж
Скільки макулатури й пластику (кг) зібрали класи — `A1:C8`.

</div>
<div class="card">

### ☀️ Варіант 2. Сонячна станція школи
Скільки енергії (кВт·год) вироблено і спожито з вересня по травень — `A1:C10`.

</div>
</div>

<div class="important-to-remember text-small">

👀 Завершив(-ла) рівень? Підніми руку — учитель перевірить роботу на твоєму комп'ютері.

</div>

</section>

---

<section class="task">

## ⌨️ Практична робота. Середній рівень 🟢

<div class="grid-container text-small">
<div>

### ♻️ Варіант 1

1. Побудуй **лінійчату** (горизонтальну) діаграму за `A1:C8`.
2. Додай підписи (*Оформлення → Заголовки діаграми й осей*):
   - назва діаграми — «Еко-челендж: зібрано вторсировини»;
   - назва вертикальної осі — «Клас»;
   - назва горизонтальної осі — «Маса, кг».

</div>
<div>

### ☀️ Варіант 2

1. Побудуй діаграму **Графік** за `A1:C10`.
2. Додай підписи (*Оформлення → Заголовки діаграми й осей*):
   - назва діаграми — «Сонячна станція школи»;
   - назва горизонтальної осі — «Місяць»;
   - назва вертикальної осі — «Енергія, кВт·год».

</div>
</div>

</section>

---

<section class="task">

## ⌨️ Практична робота. Достатній рівень 🟡

<div class="grid-container text-small">
<div>

### ♻️ Варіант 1

3. Зміни вид діаграми на **лінійчату з накопиченням**.
4. Перенеси легенду **знизу**.
5. Налаштуй ряди:
   - «Макулатура» — колір 🟤 коричневий;
   - «Пластик» — колір 🔵 синій;
   - для обох рядів — ☑️ **Мітки даних**.

</div>
<div>

### ☀️ Варіант 2

3. Перенеси легенду **знизу**.
4. Налаштуй ряд «Вироблено»:
   - колір 🟠 помаранчевий;
   - розмір точки — **7 px**;
   - ☑️ **Мітки даних**.
5. Налаштуй ряд «Спожито»:
   - колір 🔵 синій;
   - розмір точки — **7 px**.

</div>
</div>

</section>

---

<section class="task">

## ⌨️ Практична робота. Високий рівень 🔴

<div class="grid-container text-small">
<div>

### ♻️ Варіант 1

6. У ряді «Пластик» виділи іншим кольором клас, що зібрав **найбільше пластику**.
7. Для **горизонтальної** осі встанови максимальне значення **100**.
8. У `E1` запиши: який клас зібрав **найбільше вторсировини разом**? Чому для цього зручна діаграма з накопиченням?

</div>
<div>

### ☀️ Варіант 2

6. Виділи точку з **найменшим** виробленням іншим кольором і більшим розміром.
7. Для вертикальної осі встанови мінімум **0** і максимум **1500**.
8. У `E1` запиши: у яких місяцях станція виробила **більше**, ніж школа спожила? Як це видно на діаграмі?

</div>
</div>

<div class="important-to-remember text-small">

💡 Окрема точка: *Оформлення → Ряд даних →* **Форматувати точку даних → Додати**. Межі осі: *Оформлення →* **Горизонтальна / Вертикальна вісь**.

</div>

</section>

---

## 🏠 Домашнє завдання

<div class="text-medium-small">

1. 📖 Опрацювати конспект уроку.
2. 📚 Опрацювати матеріали підручника **с. 87–98**.
3. 📊 Завершити практичну роботу «Діаграма за даними» свого варіанта (до 🟡 достатнього рівня включно).

</div>
