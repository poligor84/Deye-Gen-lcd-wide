# GEN Wide

Експериментальна повноширинна картка для окремої вкладки **Panel** у Home Assistant. У центрі розташована відкрита розподільча шафа з видимими автоматами, будинок стоїть біля дороги, а мережевий інвертор представлений моделлю **Solis S5-GC**. Світлові точки на шести проводах двоколової лінії змінюють напрям залежно від імпорту чи віддачі в мережу.

Індикатор на шафі зелений за наявності напруги, червоний при відключенні та сірий, якщо стан мережі невідомий. Під час відключення з’являються автовишка й червоний хрестик. За доступної ширини менш ніж **650 пікселів** картка автоматично переходить до компактного вигляду.

| GEN Wide · День | GEN Wide · Ніч і відключення |
| --- | --- |
| ![Денна панель із відкритою шафою, Solis S5-GC та двоколовою лінією](docs/images/gen-wide-day.webp) | ![Нічна панель із червоним індикатором шафи та ремонтною бригадою](docs/images/gen-wide-night.webp) |

## Встановлення через HACS

1. Відкрийте **HACS → ⋮ → Custom repositories**.
2. Додайте `https://github.com/poligor84/Deye-Gen-lcd-wide` у категорії **Dashboard**.
3. Відкрийте **GEN Wide** у HACS, натисніть **Download** і перезавантажте сторінку Home Assistant.
4. Створіть окрему вкладку типу **Panel** і додайте одну картку **GEN Wide**. Можна скопіювати налаштування сенсорів із компактної картки й змінити `type` на `custom:deye-lcd-gen-wide`.

Якщо вже додавали GEN Wide через jsDelivr або `/local/gen-wide/`, видаліть цей старий запис із **Ресурсів дашборду**, щоб завантажувалася версія HACS. Якщо після перейменування HACS показує стару адресу репозиторію, перевірте, що GEN Wide підключено за новою адресою. Для ресурсів, керованих через YAML, використайте `/hacsfiles/Deye-Gen-lcd-wide/deye-lcd-gen-wide.js` як **JavaScript Module**.

```yaml
views:
  - title: GEN Wide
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

GEN Wide розвивається на основі компактної картки Gen-lcd-home з проєкту Deye LCD ТЕХНіКА. Для GEN Wide додано повноширинну сцену, окремий модуль і власну назву картки у Home Assistant. [Gen-lcd-home](https://github.com/poligor84/Generate-lcd-home) · [ТЕХНіКА](https://github.com/hrudkaav/deye-lcd-tehnika)

[CC BY-NC-SA 4.0](LICENSE)
