# Сборка промпта

Модель — GPT Image, качество high. Промпт на английском.

## Вопросы к сюжету до генерации

Большая часть ошибок в анатомии и физике закладывается ещё в промпте. До отправки ответить на вопросы по каждому герою и предмету и записать ответы в SCENE и HERO. Ответа нет — упростить сцену.

| Вопрос | Как писать |
|---|---|
| Какой один момент показан? | Одно состояние, а не два. Не «кот касается первого домино, четыре уже падают», а `the cat has just pushed the first domino; its paw is in the air with an empty gap, touching nothing` |
| Чем держат или касаются? | У человека назвать руку и точку хвата. Животные предметы не держат: `a simple rounded paw, no fingers, no grip` |
| Куда идут? | Дорога, корпус, ступни и лицо на одной линии: `the path runs horizontally in side view; face, chest, knees and both shoes point left, exactly along the path`. Голову назад поворачивать, только если этого требует сюжет, и писать `only the head is turned back` |
| Сколько рук и ног и что делает каждая? | Расписать каждую руку отдельно, не «машет обеими руками»: `exactly two arms and two legs; the left arm is raised, the right arm hangs down along the body` |
| Левая или правая, если кисти крупно? | Хватает одной руки — рисовать одну. Нужны две — описать каждую по разделу «Две руки крупно» ниже |
| На чём висит? | Что на что надето и куда предмет тянет вес: `each mug hangs by its handle, the hook passes through the handle loop, the open rim is visible on the side, the mug hangs straight down below the hook` |
| На чём стоят? | Каждая ступня и каждое колесо на опоре. В воде: `the water covers the feet up to the ankles` |
| Как устроен механизм? | Число деталей, место и крепление: `strict side view, exactly two wheels visible, one under the front end, one under the back end, each on its axle, both on the ground` |
| Чем кончается предмет у пустой зоны? | Острым скосом или уходит за край кадра: `never a vertical cut` |

Не просить:

- колесо или ногу в воздухе, если это не бег и не прыжок;
- детали механизма «с видимыми зазорами»;
- предмет на колёсах в три четверти;
- дорогу по диагонали, если человек на ней в профиль;
- человека строго сверху крупно, если видны руки и ноги: модель теряет им счёт. Брать вид сверху под углом или делать фигуру мелкой;
- ряд одинаковых предметов на крючках, если сюжет обходится полкой: на полке предметы просто стоят;
- человека на верхней ступеньке лестницы: он стоит на две-три ступени ниже верха и держится рукой;
- две руки одного человека с одной стороны на одной ручке, если сюжет обходится одной рукой или руками с разных сторон предмета.

### Две руки крупно

Без левой и правой модель рисует одну кисть дважды. Для каждой руки написать пять вещей: левая или правая, откуда выходит, где большой палец, где костяшки, видны ли кончики пальцев. Одной фразы `left hand, knuckles visible` мало: вышел кулак без пальцев.

Обе руки выходят справа:

- **Держат одну ручку.** Правая: `the RIGHT hand: its palm side faces the viewer, four fingertips are visible on the front of the handle, thumb on top`. Левая: `the LEFT hand in a hammer grip, seen from the back of the hand: the thumb lies on the top edge of the handle and points left; the four knuckles form a diagonal row along the lower left part of the hand; four clearly separated fingers go under the lower edge of the handle to the far side, fingertips hidden behind it; not a closed round fist, not a mitten`.
- **Одна работает, другая держит предмет.** Правая: `the RIGHT hand turns the key, thumb nearest to the viewer`. Левая: `the LEFT hand seen from its back: four fingers lie side by side on the near side of the object, fingertips pointing left; the thumb goes over the top to the far side, only its base is visible`.

Руки выходят слева — поменять местами RIGHT и LEFT и направления. В конец описания добавить: `The two hands belong to one person: one right hand and one left hand, they look clearly different.`

## Шаблон

Заполнить `{…}`. Цвета `{ACCENT}`, `{ACCENT_DARK}`, `{ACCENT2}` взять из настроек и писать с названием: `orange #FF8833`. В STYLE и CONSTRAINTS заполнить скобки и сделать правки из таблицы «Замены», остальное вставить дословно. Пустую стену, небо и другую зону под текст в список крупных масс не вписывать: на них осколков нет. После первой фразы — блок LAYOUT из [covers.md](covers.md).

```
Create a {формат} flat illustration: {сюжет одной фразой}.

{LAYOUT}

SCENE, back to front:
1. Sky: {пусто; облако, только если нужно сюжету}.
2. Far distance: {что}, pale grey #A6AABD and #949CB3.
3. Side masses: {что и где}, unequal height and shape, slate #626D88, #3F4C68, #27304A.
4. Middle ground: {что}, olive #7E8D67, #627457, shadows #334C4A.
5. Lower ground: {вода: calm water, long horizontal bands of muted blue #5E89A6, #41698B, #2B4D6C / улица, пол: dry paved street, long horizontal bands of slate grey #949CB3, #7C849C, #626D88, not water}.
6. Foreground: {тёмный силуэт из сюжета; не нужен — строку убрать}, near-black indigo #19273D.

HERO: {кто, поза, действие}, {размер в кадре}, the lightest shape against a dark one. {из каких граней состоит}. Everyone who is not behind a desk or window is drawn in full height, with both legs and shoes visible.

STYLE: flat cut-paper vector illustration with airbrushed grain. Every large form is one clean silhouette split into 3 to 7 flat facets of close tones; edges are defined by tone, with zero outlines. Straight knife-cut edges combined with single long curves that end in sharp points. Every large {крупные массы этой сцены: roof, tree, hill, cabinet} carries 5 to 9 clearly visible sharp shards laid along its slope: dark #27304A wedges, long needle-pointed crescents and parallelograms as shadows, semi-transparent pale ones as light; on one large face a pale slanted patch is broken by two or three thin irregular gaps into uneven slivers, never a regular window with a cross. Coarse visible stipple, like dry airbrush spray, is dense at one edge of a facet and fades to clean flat color by its middle; sky, clouds, water and small details stay perfectly smooth. Light comes from the bright opening behind the scene: it lands as separate broken plates of warm cream #F1E7C5 to #E9D9BF on 4 to 7 short edges facing it, each plate a different width and length, tapering to a point, with bare dark edges between them, about 2 percent of the image. Planes get darker toward the viewer: pale distance, slate and olive middle, near-black foreground. Sky is a quiet flat pale lavender #DAD6E8 to #DEDEEC. Rows of {small trees, windows, lamps} give scale. Small details are simple geometric shapes. Saturated color appears only in small accents: {ACCENT} with darker facets {ACCENT_DARK} on the one key object or group and on 2 to 4 tiny details, {ACCENT2} on 1 or 2 tiny details, everything else stays muted; all {ACCENT} together covers no more than 3 percent of the image. No other saturated colors. Mood: silent, spacious, early morning.

CONSTRAINTS: no outlines, no continuous light line along a silhouette, no 3D render, no glossy or plastic surfaces, no soft drop shadows, no glow, no lens flare, no photographic texture, no uniform noise overlay, no low-poly triangle mesh. No text, letters, logos or interface chrome. No watermark. Every hand, paw, foot, wheel, rope and tool is physically correct: it is attached, supported and points in the direction of the action.

REFERENCE: use the attached image only for technique, grain and light. Take all colors from this text, not from the image. Do not copy its {tree, person and cart / hand, stamps and envelope}, layout or any object.

The scene is one continuous picture: the ground, floor, wall, water or surface and its fine grain run unbroken from the left edge to the right edge. There is no vertical seam, panel or colour step between the empty part and the rest.
```

В строке REFERENCE оставить один вариант: первый для `reference-wide.png`, второй для `reference-closeup.png`.

## SCENE для других кадров

- **Сверху:** `1. Ground plane: {вода, площадь, стол} in 3 to 5 large flat tones. 2. Large shapes seen from above: {что}. 3. People and small objects seen from above, each with one hard flat shadow wedge on the same side.`
- **Крупно:** `1. Background: one flat tone with 2 or 3 large faceted planes. 2. Main object: {руки, предмет}, cut into 5 to 9 facets. 3. One small secondary detail: {что}.`
- **Интерьер:** `1. Back wall: bare, flat, pale lavender grey #DAD6E8, at night #27304A. 2. Furniture and people on the right: {что}. 3. Floor in long horizontal bands. 4. Light source: {лампа, окно вне кадра}.`

## Замены

| Когда | Что заменить | На что |
|---|---|---|
| ночь, закат, снег, туман | STYLE: `Sky is a quiet flat pale lavender #DAD6E8 to #DEDEEC` и `early morning` | небо и время из [style.md](style.md) |
| сверху, крупно, интерьер | STYLE: `the bright opening behind the scene` | источник света и сторона: `a lamp at the upper right` |
| сверху, крупно, интерьер | STYLE: от `Planes get darker` до `#DEDEEC.` | убрать |
| сверху, крупно, интерьер | STYLE: `sky, clouds, water and small details stay` | `large calm surfaces and small details stay` |
| крупно, главный предмет в цвете акцента | STYLE: `all {ACCENT} together covers no more than 3 percent of the image` | `the {предмет} is the only large {ACCENT} object` |
| руки или предмет крупно, людей в рост нет | HERO: фраза `Everyone who is not…` | убрать |
| нет рядов мелких деталей | STYLE: `Rows of … give scale.` | убрать |
| в сцене небольшие дома | STYLE: после `as light;` | `small houses carry only 2 to 4 shards each;` |
| гор в сюжете нет | CONSTRAINTS: в конец | `No mountains.` |
| герой в воде, траве или снегу | HERO: `with both legs and shoes visible` | `with both legs visible, the feet hidden by the {water, grass, snow}` |

**Отдельный предмет:** SCENE заменить на `Single object on a plain flat #DEDEEC background, light from upper right`, из STYLE убрать фразы про планы, небо и ряды.
