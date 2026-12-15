---
title: "Планировщик скидок и кулдаунов"
hide:
  - toc
pdf: false
---

# 🏷️ Планировщик скидок и кулдаунов

Steam не даёт ставить скидки как попало: между скидками — 30 дней, после релиза и после повышения цены — тоже по 30, и считаются они от точного момента (скидки переключаются в 10:00 PT). Укажи, **когда закончилась последняя скидка** и **когда вышла игра** (дата и время) — и узнай, когда можно следующую и под какие распродажи и фесты ты успеваешь.

<div class="cl cl-warn" markdown>

🧪 **Калькулятор в бете.** Логика свежая — возможны ошибки и упрощения. Бери результат как ориентир, а не как точную бухгалтерию. Нашёл ошибку или недочёт — напиши в [чат STEAMиздат](https://t.me/+71EnXbVVfg83MzUy), поправим.

</div>

<div class="izd-disc" data-calc="discounts">
<div class="izd-calc__controls">
<label>Когда закончилась последняя скидка <small class="izd-calc__hint">(скидки Steam заканчиваются в 10:00 PT — у тебя обычно вечер; скидок не было — оставь пустым)</small><br><input type="datetime-local" class="izd-disc__last"></label>
<label>Дата и время релиза <small class="izd-calc__hint">(или выхода в Early Access; ещё не вышла — впиши план. После релиза 30 дней без скидок, и в сезонную распродажу тоже не войти)</small><br><input type="datetime-local" class="izd-disc__release"></label>
<label>Целишься в конкретное событие? <small class="izd-calc__hint">(необязательно)</small><br>
<select class="izd-disc__target">
<option value="">— показать ближайшие —</option>
</select></label>
</div>
<details class="izd-faq izd-calc__adv">
<summary>Было повышение цены?</summary>
<div class="izd-calc__advbody">
<label>Дата повышения цены<br><input type="date" class="izd-disc__priceinc"></label>
</div>
</details>
<div class="izd-disc__out"></div>
</div>

<div class="cl cl-note" markdown>

**Правила, по которым считает планировщик** <span class="stamp stamp--date">сверено с докой Steamworks, Июнь 2026</span>

- **Между скидками — 30 дней**, **после релиза — 30 дней** (и после выхода в Early Access, и после 1.0), **после повышения цены — 30 дней**. Кулдаун после релиза и после повышения цены не пускает даже в сезонную распродажу, пока не кончится.
- **Сезонные распродажи** — вне кулдауна между скидками: участвовать можно, даже если прошло меньше 30 дней с прошлой скидки (но повышение цены и 30-дней-после-релиза на них распространяются: с таким кулдауном в сезонку не войти до его конца). <span class="stamp stamp--date">актуально на 2026-11</span> Кончается такой кулдаун посреди распродажи — войти можно с этого момента, уже по ходу; заранее скидку не поставить ([Discounting](https://partner.steamgames.com/doc/marketing/discounts)).
- **Тематические фесты** — скидка там обычная dev-скидка (под все кулдауны), но **участвовать по тегу без скидки можно в любой момент**.
- **Launch-скидка** (на релиз) — только до релиза, 7–14 дней, не больше 40%. <span class="stamp stamp--date">актуально на 2026-11</span> Её можно поставить и при выходе из Early Access в 1.0, если EA идёт больше 30 дней и цену не поднимали последние 30 дней ([Discounting](https://partner.steamgames.com/doc/marketing/discounts)). Daily, Midweek и Weekend Deals на паузе с 29.09.2026 — см. [«Цены, скидки, финансы»](../05-pricing/index.md).

Разбор правил — в [«Цены, скидки, финансы»](../05-pricing/index.md); даты событий — в [Календаре фестивалей](../04-marketing/fest-calendar.md). В планировщике зашиты события по 1-е полугодие 2027 включительно <span class="stamp stamp--date">2026-12</span>: официальное расписание из [Upcoming Events](https://partner.steamgames.com/doc/marketing/upcoming_events), отменённый февральский Next Fest исключён. Второе полугодие 2027 Valve ещё не объявила.

</div>
