<p align="center"><img src="plugins/landing-conversion/.claude-plugin/icon.png" width="96" alt=""></p>

<h1 align="center">landing-conversion</h1>

<p align="center"><b>Скилл для Claude, когда лендинг обязан продавать.</b><br>
10 блоков · 8 ниш · 2 заголовка для A/B · 0 выдуманных отзывов</p>

<p align="center">
<a href="https://excoder.github.io/landing-conversion/">Превью</a> ·
<a href="#установка">Установка</a> ·
<a href="#english">English</a>
</p>

![Четыре версии одного лендинга. Справа — версия, собранная этим скиллом](docs/img/four-versions.jpg)

---

Попроси Claude «сделай лендинг», и обычно получишь красивую страницу, которая ничего не продаёт: три кнопки на первом экране, «быстро и качественно», карусель, а под ней пусто. Этот скилл заставляет Claude работать как конверсионный копирайтер и продуктовый дизайнер одновременно. Цель страницы — **одно действие за одно посещение**, и каждый блок либо ведёт к нему, либо снимает сомнение, либо удаляется.

## Что делает

1. **Собирает бриф из фактов.** Продукт, одно целевое действие, аудитория, откуда трафик, реальные цифры и доказательства. Чего нет, помечает `[NEED]` вместо выдумки.
2. **Подстраивается под нишу.** AI-сервис, SaaS/B2B, мобильное приложение, онлайн-курс, e-commerce, локальные услуги, событие, агентство: у каждой своё целевое действие, доказательство, источник срочности и первый экран.
3. **Пишет тексты, которые цепляют.** Заголовок до 7 слов с цифрой (два варианта для A/B), боли голосом клиента, выгоды-результаты, FAQ из возражений, кнопки называют результат. Каждая строка проходит три вопроса: можно ли это представить, проверить, мог ли так написать конкурент.
4. **Верстает.** В стеке проекта (Next.js, Astro, React…) или одним HTML-файлом. Один акцентный цвет только для кнопок, sticky-кнопка, popup на выходе, повтор CTA каждые две секции, mobile-first.
5. **Проверяет в браузере** на ширине 1440 и 375 по чек-листу из 15 пунктов.

На выходе: документ-бриф (карта блоков, тексты, палитра, чек-лист), готовая страница, скриншоты, список того, что нужно дособрать.

## Честная срочность вместо фейков

Шаблоны «конверсионных» лендингов держатся на выдумке: «12 000 клиентов», «осталось 3 места», вечный таймер, «Мария из Казани купила 4 минуты назад». Это нарушает закон о рекламе, а посетитель, раскусивший одну выдумку, перестаёт верить всей странице. Скилл меняет каждый такой приём на реальный механизм с тем же психологическим эффектом:

| Вместо | Скилл делает |
|---|---|
| Вечный таймер «до конца акции» | Отсчёт до реальной даты: праздник, старт потока, последний день доставки |
| «Осталось 7 мест из 50» | Реальный лимит: размер группы, остаток на складе, слоты в календаре |
| Придуманные отзывы | Слоты под настоящие отзывы плюс демо результата, пока отзывов нет |
| «Выбирают 78%» | Плашка с реальной причиной выбора тарифа |
| Popup «скидка 10%» без скидки | Полезное предложение: напоминание к дате, гайд, подборка |

## Пример

Лендинг сервиса видеопоздравлений, собранный по скиллу. Страница — [`examples/dari/`](examples/dari/index.html), бриф — [`example-brief.md`](plugins/landing-conversion/skills/landing-conversion/assets/example-brief.md).

| Десктоп | Телефон | Popup на выходе |
|---|---|---|
| <img src="docs/img/example-desktop.jpg" width="300"> | <img src="docs/img/example-mobile.jpg" width="200"> | <img src="docs/img/example-popup.jpg" width="200"> |

## Установка

**Claude Code: плагин**
```bash
/plugin marketplace add ExCoder/landing-conversion
```
```bash
/plugin install landing-conversion@landing-conversion
```

**Любой агент со скиллами (Claude Code, Cursor, Codex и др.): [skills.sh](https://skills.sh)**
```bash
npx skills add ExCoder/landing-conversion
```

**claude.ai / Claude Desktop:** скачай `landing-conversion.skill` из [Releases](https://github.com/ExCoder/landing-conversion/releases) и загрузи в *Настройки → Возможности → Skills*.

**Вручную:** скопируй `plugins/landing-conversion/skills/landing-conversion/` в `~/.claude/skills/`.

Дальше просто пиши: «сделай лендинг для моего курса по английскому», «прокачай первый экран», «почему страница не конвертит». Скилл включится сам.

## Что внутри

```
plugins/landing-conversion/skills/landing-conversion/
├── SKILL.md                 процесс из 6 шагов
├── references/
│   ├── blueprint.md         бриф, 10 блоков, обязательные элементы, честные замены
│   ├── copy.md              формулы заголовков, боли, выгоды, FAQ, признаки ИИ-текста
│   ├── genres.md            адаптация под 8 ниш
│   └── visual.md            цвет, шрифты, кнопки, чек-лист вёрстки
└── assets/
    ├── example-brief.md     заполненный бриф эталонного лендинга
    └── example-*.jpg        его скриншоты (десктоп, телефон, popup)
examples/dari/index.html     исходник эталонной страницы (sticky, exit popup, mobile)
```

## Благодарности

Правила копирайтинга, CRO и popup адаптированы из [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (MIT).

## Лицензия

MIT

---

## English

**landing-conversion** is an agent skill for landing pages that have to convert. It turns Claude into a conversion copywriter and product designer: a fact-based brief, a 10-block structure tuned for 8 niches, copy with two A/B headlines, one accent colour reserved for CTAs, a sticky CTA, an exit-intent popup, a mobile-first build and a browser check. It never fakes social proof, scarcity or timers: each dark pattern is replaced with a real mechanism that has the same effect (real deadlines, real limits, real reviews or clearly marked slots). Copy defaults to Russian and adapts to the project's language.

Install with `npx skills add ExCoder/landing-conversion` or, in Claude Code, `/plugin marketplace add ExCoder/landing-conversion`.
