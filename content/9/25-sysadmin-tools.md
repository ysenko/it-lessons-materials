---
marp: true
theme: gaia
_class: lead
paginate: true
backgroundColor: #fff
backgroundImage: url('https://marp.app/assets/hero-background.svg')
footer: 🖥️ Інформатика | 9 клас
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

# Основні інструменти системного адміністратора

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


## 🎯 Сьогодні ми

- ✅ Перевіримо, що ви знаєте про професію **системного адміністратора**.
- 🏓 Навчимося перевіряти зв'язок з інтернетом командою `ping`.
- 📖 Дізнаємося, що таке **DNS**, і перевіримо його командою `nslookup`.
- 📊 Знайдемо, що гальмує комп'ютер, у **Диспетчері завдань**.
- 🚀 Дізнаємося, як виміряти **швидкість інтернету** вдома.
- 📝 Заповнимо **журнал сисадміна**.

---

## 🏠 Вдома немає сисадміна

<div class="card text-medium-small text-left">

😩 Сайт не відкривається, гра «лагає», комп'ютер гальмує, відео постійно зупиняється…

🤔 **Хто винен** — ваш комп'ютер, роутер, провайдер чи сам сайт?

</div>

<div class="important-to-remember text-medium-small text-left">

🧠 Сисадмін **не панікує — він діагностує**. Сьогодні навчимося знаходити причину за 2 хвилини.

</div>

---

## 🏓 `ping` — чи є зв'язок?

<div class="grid-container">
<div class="text-small text-left">

1. **Win + R** → `cmd` → **Enter**
2. Введіть `ping 8.8.8.8` (сервер Google), потім `ping google.com`

**Як читати результат:**
- «Відповідь від…» з часом у **мс** — зв'язок є ✅
- «Перевищено інтервал очікування для запиту» — **немає зв'язку** ❌
- Підсумок: «надіслано = 4, **отримано = 4**, втрачено = 0» — без втрат

</div>
<div class="card text-small text-left">

⏱️ **Середній час відповіді:**
- до 50 мс — відмінно 🟢
- 50–100 мс — нормально 🟡
- понад 100 мс — затримки, «лаги» 🔴

🎮 «Пінг» в онлайн-іграх — це саме цей час відповіді!

</div>
</div>

---

## 📖 `nslookup` — чи працює «телефонна книга» інтернету?

<div class="notebook text-small text-left">

**DNS** — служба, яка перетворює ім'я сайту (`google.com`) на його IP-адресу, як телефонна книга перетворює ім'я людини на номер телефону.

</div>

<div class="text-small text-left">

- Команда `nslookup google.com` → з'являються **IP-адреси** сайту — DNS працює ✅
- Напис про те, що відповідь «не авторитетна» (Non-authoritative answer), — це нормально: адресу повідомив DNS-сервер провайдера
- Помилка (наприклад, «тайм-аут запиту DNS») — DNS **не працює** ❌

</div>

<div class="important-to-remember text-small text-left">

💡 `ping 8.8.8.8` працює, а сайти за іменем не відкриваються → проблема в **DNS**: перезавантажте роутер, не допомогло — зверніться до провайдера.

</div>

---

## 📊 Диспетчер завдань — що гальмує?

<div class="grid-container">
<div class="text-small text-left">

⌨️ **Ctrl + Shift + Esc** (маленьке вікно — **Докладніше**)

**Вкладка «Процеси»:**
- клацніть заголовок стовпця **ЦП** або **Пам'ять** — програма, що «з'їдає» найбільше ресурсів, опиниться вгорі
- програма «Не відповідає» → виділіть → **Зняти задачу**

</div>
<div class="card text-small text-left">

🚀 **Вкладка «Автозавантаження»** (Windows 11 — «Автозавантаження програм»):
- програми, що запускаються разом з Windows
- стовпець «Вплив на запуск»
- вимкнення зайвих (**не антивірусу!**) прискорює ввімкнення комп'ютера

⚠️ Робіть це **вдома**, на шкільних комп'ютерах нічого не вимикаємо.

</div>
</div>

---

## 🚀 Яка в мене швидкість інтернету?

<div class="grid-container">
<div class="text-small text-left">

🌐 На сайті <a href="https://fast.com" target="_blank" rel="noopener noreferrer">fast.com</a> тест починається автоматично й показує швидкість **завантаження**.

🏠 Вимірюємо **вдома**, а не на уроці: коли весь клас вимірює одночасно, усі ділять один канал школи.

🔍 **Докладніше** — **затримка** (пінг) і швидкість **вивантаження**.

📏 **Мбіт/с ≠ МБ/с:** 100 Мбіт/с ≈ 12,5 МБ/с (1 байт = 8 біт).

</div>
<div class="card text-small text-left">

📺 **Скільки потрібно:**
- відеодзвінок — 3–5 Мбіт/с
- відео HD — близько 5 Мбіт/с
- відео 4K — 25 Мбіт/с

💡 Вимірюйте кілька разів (біля роутера й далеко від нього) і порівнюйте з тарифом провайдера.

</div>
</div>

---

## 🩺 Алгоритм «Сайт не відкривається»

<div class="notebook text-medium-small text-left">

1. 🏓 `ping 8.8.8.8` — чи є інтернет?
2. 📖 `nslookup <сайт>` — чи працює DNS?
3. 🚀 <a href="https://fast.com" target="_blank" rel="noopener noreferrer">fast.com</a> — чи достатня швидкість?
4. 📊 Диспетчер завдань — може, гальмує сам комп'ютер?

</div>

<div class="important-to-remember text-medium-small text-left">

🧠 Не проблема, якщо щось не працює. Проблема — коли не знаєш, що робити далі.

</div>

---

<section class="task">

## 📝 Завдання 2: Журнал сисадміна

<div class="text-small text-left">

Відкрийте **Блокнот**, запишіть «Журнал сисадміна — Прізвище Ім'я, ПК №…» і збережіть файл у теці **Документи** як «Урок 25 Журнал сисадміна.txt». Кожен рядок: **Дія — Команда / інструмент — Результат — Висновок**.

**🟢 Середній рівень.** Перевірте зв'язок і DNS:
1. `ping 8.8.8.8` → скільки пакетів отримано з 4 і середній час (мс).
2. `nslookup google.com` → одна IP-адреса сайту.

*Приклад:* Перевірити інтернет — ping 8.8.8.8 — отримано 4 з 4, 18 мс — інтернет працює.

**🟡 Достатній рівень.** Диспетчер завдань (**Ctrl + Shift + Esc**), вкладка **Процеси**:
3. Відсортуйте за **ЦП**, потім за **Пам'ять** — яка програма використовує найбільше процесора і яка — найбільше пам'яті (скільки МБ)?

*Приклад:* Що гальмує? — Диспетчер завдань, Процеси — найбільше пам'яті: Google Chrome, 820 МБ — закрити зайві вкладки.

</div>

</section>

---

<section class="task">

## 📝 Завдання 2: Журнал сисадміна (продовження)

<div class="text-medium-small text-left">

**🔴 Високий рівень.** Розв'яжіть кейс і запишіть у журнал **висновок** (у чому проблема) та **пораду** (2 кроки).

</div>

<div class="card text-medium-small text-left">

💬 Друг пише: «YouTube і Google не відкриваються, а пінг у грі нормальний». Він виконав команди:

- `ping 8.8.8.8` — отримано **4 з 4**, середній час **21 мс**
- `nslookup youtube.com` — помилка: **тайм-аут запиту DNS**

</div>

</section>

---

## 🏠 Домашнє завдання

<div class="text-medium-small text-left">

1. 📖 Опрацювати конспект уроку.
2. 📚 Опрацювати матеріали підручника с. 80–81.
3. 🚀 Виміряти вдома пінг (`ping 8.8.8.8`) і швидкість інтернету (<a href="https://fast.com" target="_blank" rel="noopener noreferrer">fast.com</a>) біля роутера та в найдальшій кімнаті; порівняти результати з тарифом провайдера й записати висновок у зошит.

</div>
