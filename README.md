# Deye-Gen-lcd-wide

Повноширинна картка для окремої вкладки **Panel** у Home Assistant. На сцені є відкрита розподільча шафа, будинок біля дороги, гібридний інвертор **Deye**, мережевий **Solis S5-GC**, мікроінвертор, акумулятор і контролер **MakeSkyBlue**. Від верхньої та нижньої траверс опори дві короткі дуги сходяться на горизонтальній лінії біля опори. Світлові імпульси проходять між проводами двоколової лінії та шафою і змінюють напрям залежно від імпорту чи віддачі в мережу.

Індикатор на шафі зелений за наявності напруги, червоний при відключенні та сірий, якщо стан мережі невідомий. Під час відключення з’являються автовишка й червоний хрестик. На вузьких екранах і в попередньому перегляді та сама сцена масштабується за шириною.

До 12:00 за часом Home Assistant панель показує ранкову сцену з променями сонця. Після 12:00 з’являється тепліше світло біля горизонту. Нічний фон вмикається, коли `sun.sun` переходить у стан `below_horizon`. У всіх трьох сценах видно розширену водойму.

| До обіду | Після обіду | Ніч | Відключення мережі |
| --- | --- | --- | --- |
| ![Ранкова сцена з променями сонця](docs/images/gen-wide-day.webp) | ![Післяобідня сцена з теплим світлом біля горизонту](docs/images/gen-wide-afternoon.webp) | ![Нічна сцена з місяцем біля опори](docs/images/gen-wide-night.webp) | ![Нічна сцена з червоним індикатором шафи й ремонтною бригадою](docs/images/gen-wide-night-outage.webp) |

## Встановлення через HACS

1. Відкрийте **HACS → ⋮ → Custom repositories**.
2. Додайте `https://github.com/poligor84/Deye-Gen-lcd-wide` у категорії **Dashboard**.
3. Відкрийте **Deye-Gen-lcd-wide** у HACS, натисніть **Download** і перезавантажте сторінку Home Assistant.
4. Створіть окрему вкладку типу **Panel** і додайте одну картку **Deye-Gen-lcd-wide**. Можна скопіювати налаштування сенсорів із компактної картки й змінити `type` на `custom:deye-lcd-gen-wide`.

У вкладці типу **Panel** картка автоматично підлаштовується під доступну ширину й висоту, щоб уся сцена вміщалася на екрані. У режимі **Секції** нова картка за замовчуванням займає ширину секції. Розмір уже доданої картки можна змінити в її налаштуваннях.

Якщо вже додавали тестову картку через jsDelivr або `/local/gen-wide/`, видаліть цей старий запис із **Ресурсів дашборду**, щоб завантажувалася версія HACS. Для ресурсів, керованих через YAML, використайте `/hacsfiles/Deye-Gen-lcd-wide/deye-lcd-gen-wide.js` як **JavaScript Module**.

Якщо наявна вкладка досі має назву **GEN Wide**, змініть її заголовок у редакторі дашборду. Home Assistant зберігає назву вкладки в її власних налаштуваннях.

```yaml
views:
  - title: Deye-Gen-lcd-wide
    path: gen-wide
    type: panel
    cards:
      - type: custom:deye-lcd-gen-wide
        pv_power: sensor.solar_power
        grid_power: sensor.grid_power
        hybrid_inverter_power: sensor.hybrid_output_power
        grid_inverter_power: sensor.grid_inverter_output_power
```

Підставте власні ID сутностей. Акумулятор, контролер, мікроінвертор і мережеві сенсори налаштовуються тими самими полями, що й у звичайній картці GEN. [Документація Home Assistant](https://www.home-assistant.io/dashboards/panel/)

## Ручне встановлення

Розпакуйте архів релізу в `/config/www/gen-wide/` і додайте `/local/gen-wide/deye-lcd-gen-wide.js` як **JavaScript Module**. [ZIP останнього релізу](https://github.com/poligor84/Deye-Gen-lcd-wide/releases/latest/download/deye-lcd-gen-wide.zip)

## Походження та ліцензія

Deye-Gen-lcd-wide розвивається на основі компактної картки Gen-lcd-home з проєкту Deye LCD ТЕХНіКА. Широка картка має повноширинну сцену й окремий модуль для Home Assistant. [Gen-lcd-home](https://github.com/poligor84/Generate-lcd-home) · [ТЕХНіКА](https://github.com/hrudkaav/deye-lcd-tehnika)

[CC BY-NC-SA 4.0](LICENSE)
