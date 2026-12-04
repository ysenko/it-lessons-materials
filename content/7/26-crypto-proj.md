---
marp: true
theme: gaia
_class: lead
paginate: true
backgroundColor: #fff
backgroundImage: url('https://marp.app/assets/hero-background.svg')
footer: 🖥️ Інформатика | 7 клас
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

# 🕵️ Проєкт «Шифрувальне бюро»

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

## 🎯 Місія «Шифрувального бюро»

<div class="card text-medium-small text-left">

🕵️ Ваша команда — стажери **Шифрувального бюро**. Штаб надіслав вам **зашифроване завдання**. Щоб стати агентами, пройдіть три рівні:

1. 🟡 **Розшифруйте завдання** — до **6** балів.
2. 🟠 **Виконайте завдання** — до **3** балів.
3. 🔴 **Передайте в штаб зашифровану відповідь** — до **3** балів.

🏅 Бал **командний**, максимум — **12**.

</div>

<div class="emoji-large">🔐</div>

---

## 🏛️ Шифр Цезаря

<div class="text-small text-left">

🔒 **Зашифрувати:** кожну літеру зсуваємо на **ключ** позицій **вперед**. 🔓 **Розшифрувати:** зсуваємо на ключ позицій **назад**.

| А | Б | В | Г | Ґ | Д | Е | Є | Ж | З | И | І | Ї | Й | К | Л | М |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 |

| Н | О | П | Р | С | Т | У | Ф | Х | Ц | Ч | Ш | Щ | Ь | Ю | Я |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 |

</div>

<div class="important-to-remember text-small text-left">

- 🔁 Після **Я** рахуємо знову з **А**: ключ 3 → **Я → В**; і назад: **Б → Ю**.
- ⚠️ Не пропускайте **Ґ, Є, І, Ї** — в українській абетці **33** літери.
- 🔢 **Цифри теж шифруються** тим самим ключем — по колу **0 1 2 3 4 5 6 7 8 9**: після 9 знову 0 (ключ 3: **8 → 1**; назад: **1 → 8**).

</div>

---

## 🔍 Приклад місії

<div class="grid-container text-small text-left">
<div class="card">

### 🟡 1. Розшифрувати

📨 Картка, **ключ 3**:
`49 ҐКХКД Ц ҐГМХЙ`

Зсуваємо на 3 назад:
4→1, 9→6, Ґ→Б, К→І, Х→Т …

➡️ **16 БІТІВ У БАЙТИ**

</div>
<div class="card">

### 🟠 2. Виконати

16 : 8 = **2**

Відповідь **словом**:
➡️ **ДВА**

</div>
<div class="card">

### 🔴 3. Передати

Той самий **ключ 3** — зсув на 3 **вперед**:
Д→Ж, В→Д, А→Г

📩 На аркуш: **ЖДГ**

</div>
</div>

---

<section class="task">

## 📩 Завдання: Відповідь у штаб

<div class="grid-container text-small text-left">
<div>

📨 Отримайте від учителя **картку** з завданням і **окремий аркуш**.

🚫 **На картці нічого не пишіть** — вона знадобиться іншим класам!

✍️ **На аркуші запишіть:**

1. 🟡 Розшифроване завдання.
2. 🟠 Розв'язання і **відповідь словом** (наприклад, `СІМ`).
3. 🔴 Зашифровану відповідь — **тим самим ключем**, що й завдання (зсув **вперед**).

📤 Передайте аркуш і картку вчителю.

</div>
<div>

💡 **Поради агентам**

- 👥 Розподіліть роботу: кожен розшифровує **своє слово**.
- 🧮 Самоперевірка: **Калькулятор** → **☰** → **Програміст**.
- 🔁 Перевірте шифровку: розшифруйте її назад тим самим ключем.

| Рівень | Бали |
|---|---|
| 🟡 Розшифрувати | до 6 |
| 🟠 Виконати | до 3 |
| 🔴 Передати | до 3 |

</div>
</div>

</section>

---

## 🏠 Домашнє завдання

<div class="text-medium-small">

1. 📖 Опрацювати конспект уроку.
2. 📚 Опрацювати матеріали підручника с. 82–114.
3. ⭐ *(за бажанням)* 🕵️ **Проєкт підручника** (завдання 14, с. 114): вигадай **власний спосіб шифрування**, зашифруй ним коротке повідомлення і передай однокласнику разом із правилом — нехай розшифрує.

</div>
