---
marp: true
theme: gaia
_class: lead
paginate: true
backgroundColor: #fff
backgroundImage: url('https://marp.app/assets/hero-background.svg')
footer: 🖥️ Інформатика | 9 клас
header: 🏫 Урок 26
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

# Усунення типових проблем з використанням інструментів та навичок системного адміністратора

## 🏫 Урок **26**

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

- 🧑‍🔧 Станемо сисадміном для друзів і рідних.
- 📱 Застосуємо алгоритм діагностики до проблем зі **смартфоном**.
- 📝 Складемо план, як знайти й усунути проблему.
- 🗣️ Представимо свій план класу.

---

## 🩺 Алгоритм діагностики

<div class="notebook text-medium-small text-left">

1. ❓ **З'ясувати симптом** — що саме не працює і відколи?
2. 🔌 **Перевірити просте** — увімкнено? заряджено? перезавантажено?
3. 🔍 **Діагностувати** — звузити пошук, перевірити налаштування.
4. 🛠️ **Усунути проблему** — від простих дій до складних.
5. ✅ **Перевірити результат** і дати пораду, як уникнути проблеми.

</div>

<div class="important-to-remember text-medium-small text-left">

💡 Працює на **іншому** пристрої? Отже, причина — саме в **цьому** пристрої.

</div>

---

## 🧰 «Скринька» сисадміна у смартфоні

<div class="grid-container text-medium-small text-left">

<div class="card">

⚙️ **Налаштування**
- 📶 Wi-Fi, ✈️ режим польоту
- 🎧 Bluetooth
- 💾 Сховище / Пам'ять
- 🔋 Акумулятор
- 🔄 Оновлення ПЗ

</div>

<div class="card">

🔁 **Прості дії**
- Перезавантажити телефон
- Закрити застосунки
- «Забути» пристрій або мережу
- Підключитися знову

</div>

</div>

<div class="important-to-remember text-small text-left">

👀 На уроці в налаштуваннях лише **дивимося** — нічого не видаляємо, не скидаємо й не змінюємо.

</div>

---

<section class="task">

## 📱 Завдання 2: Заявка сисадміну

<div class="text-small text-left">

На телефоні створіть **Google Документ** «Урок 26 План діагностики — Прізвище Ім'я». Опишіть кроки діагностики нумерованим списком: **що перевіряю → де / як → що означає результат**. Позначте, хто виконує крок: 👤 сам користувач чи 🛠️ фахівець.

### 🟢 Середній

💬 «Бездротові навушники не підключаються до мого телефона. З телефоном брата вони працюють.»
Складіть план на 4–5 кроків.

### 🟡 Достатній

💬 «Телефон дуже гальмує, застосунки самі закриваються, пише "Пам'ять майже заповнена".»
Складіть план на 5–6 кроків і 2 поради, як цього уникнути. Подивіться на своєму телефоні, скільки вільної пам'яті й що займає найбільше місця, — запишіть у план.

</div>

</section>

---

<section class="task">

## 📱 Завдання 2 (продовження)

<div class="text-medium-small text-left">

### 🔴 Високий

💬 «Телефон підключено до домашнього Wi-Fi, але пише "Без доступу до інтернету". Ноутбук у цій самій мережі працює нормально.»

- Складіть план діагностики й усунення на 5–6 кроків.
- Поясніть, чому факт «ноутбук працює» звужує пошук.
- Опишіть, як перевірити, що проблему усунуто.

</div>

</section>

---

## 🏠 Домашнє завдання

<div class="text-medium-small text-left">

1. 📖 Опрацювати конспект уроку.
2. 📚 Опрацювати матеріали підручника с. 81–82.
3. 📝 Пригадати проблему з комп'ютером або телефоном, яка траплялася вдома, і скласти для неї план діагностики й усунення (у зошиті, 4–5 кроків).

</div>
