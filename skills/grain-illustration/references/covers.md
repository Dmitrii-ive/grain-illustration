# Сюжет, кадр и формат

## Сюжет для статьи

- Одна сцена из жизни, понятная без подписи. Не схема, не интерфейс, не графики.
- Взять глагол статьи (теряет, ждёт, выбирает, догоняет, сортирует) и показать это действие. Перенос темы в мастерскую, кафе или магазин — последний приём: такие картинки быстро становятся одинаковыми.
- Герой — тот, о ком статья. В инструкции — тот, кто выполняет её главный совет.
- Одна-две детали из самой статьи. Не больше трёх идей на кадр.
- Проверка: по картинке без заголовка можно сказать, о чём статья, а не только какое место нарисовано.

## Тип кадра

Перед выбором посмотреть шесть последних строк `history.md` и взять тип, которого среди них нет. В серии раздать типы кадра и время суток всем картинкам сразу, до первого промпта.

| Тип | Что в кадре | Пустая зона | Строка CAMERA |
|---|---|---|---|
| сверху | площадь, вода, стол; горизонта нет | ровная вода, снег, столешница | `straight top-down bird's-eye view, no horizon, no sky` |
| крупно | руки или один предмет | ровный фон одного тона | `close-up, the hands or the object fill the right half, no landscape, no building` |
| интерьер | комната, наружных стен не видно | пустая стена | `inside a room, the bare wall continues behind the empty zone, no exterior, no roof` |
| масштаб | огромное рядом с крошечным | небо или вода | `very wide shot, one huge form next to one tiny person` |
| пейзаж | снег, море, поле; строений нет | небо или склон | `very wide open landscape, no buildings` |
| движение | лодка, поезд, велосипед в пути | небо или вода | `the vehicle is caught mid-way and moves toward the empty zone` |
| сбоку | улица или строение с уровня глаз | небо | `eye-level side view` |

- В каждой шестёрке не меньше двух картинок не дневные и не ясные: смотреть колонку «Свет» в `history.md`.
- Облако, листья в углу и тёмный предмет в углу ставить, только если они нужны сюжету.

## Форматы и блок LAYOUT

Блок вставить в промпт сразу после первой фразы. Где SCENE ему противоречит, верен LAYOUT.

**Обложка статьи, 2.27:1.** Заголовок слева.

`LAYOUT, very important: a headline will be placed on the left. The left 45 percent of the width is one calm flat surface, {empty sky / bare wall / still water / snow / tabletop}, with nothing on it from the top down to the middle of the height. All the action, people and key objects are in the right half; nothing from the right half enters the calm zone. CAMERA: {строка из таблицы}.`

**Первый экран сайта, 3:2.** Текст и кнопка сверху по центру.

`LAYOUT, very important: a headline, a paragraph and a button will be placed over the upper center. The area from 17 to 83 percent of the width and from the top down to 62 percent of the height is completely empty flat sky. Tall things stand only in the outer left 15 percent and the outer right 16 percent. All the action happens between 62 and 84 percent of the height. The bottom 16 percent is {one flat color of the ground / calm flat water} with no objects.`

Для ретины попросить в том же чате большую версию: `Re-render this exact illustration at 3840x2560, keep composition and colors identical, only increase the sharpness`.

**Пост, 1:1 или 4:5.** Действие в нижних двух третях, сверху место под короткий текст.

`LAYOUT: the upper third is one calm flat surface with nothing on it. All the action is in the lower two thirds, centered. CAMERA: {строка из таблицы}.`

**Иллюстрация в статью или на слайд, 16:9 или свой формат.** Текста поверх не будет, пустая зона не нужна.

`LAYOUT: the main action sits near the center and is easy to read at a small size. Keep some calm space around it, no large empty zone. CAMERA: {строка из таблицы, слово "empty zone" заменить на "calm background"}.`

В строках SCENE и CAMERA `on the right`, `the right half` заменить на `near the center`. Последний абзац шаблона про шов убрать.

**Отдельный предмет или персонаж.** Блок LAYOUT не нужен.
