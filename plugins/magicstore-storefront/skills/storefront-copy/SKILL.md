---
name: storefront-copy
description: >-
  Words for this MagicStore storefront in plain, human ru / uz / en: the voice read from the shop's
  data, where every string lives, length per slot, what may never be invented, and a final
  `humanizer` pass. Load it before writing or changing any buyer-facing text — interface messages
  in `lib/i18n.ts`, theme section defaults, hero and banner copy, empty states, error framing, SEO
  titles and descriptions — and whenever asked for "тексты", "copy", "write the text", "human
  language", "человеческим языком", "звучит как робот" or "sounds like AI".
---

# Storefront copy

A storefront's words do one job: help a buyer find, choose and pay. They should read as if the
merchant wrote them on a good day, in the buyer's own language: short, concrete, unhurried. Not like
a template, a translation or a chatbot.

The copy skills work together:

- **This skill** decides what the storefront says, where it lives, and what is off limits.
- **`humanizer`** (`.claude/skills/humanizer/`) is the last pass: it finds the patterns that make
  text sound generated. It is written for English prose; apply its patterns to ru and uz by sense,
  and where it disagrees with this skill, **this skill wins** (see [Overrides](#overrides)).
- **`frontend-design`**, "More on writing in design": interface words are design content. Read it
  once; its rules are folded in below.

## 1. Read the voice before writing

Write from the shop's data, the same way `storefront-design` reads the design from it. Read, through
`lib/api.ts`: `api.shop()` (`name`, `description`), `api.collectionsIndex()`, a few
`api.productsIndex()` (titles, price range, how products are described). Then write the voice read:

> Voice: a _category_ shop for _audience_. Speaks _register_ (formal / warm / playful / technical),
> addresses the buyer as _вы · siz · you_, sentences _short / medium_. Words to use: _2–4 from the
> catalog_. Words to avoid: _what would sound wrong here_.

A pharmacy, a toy store and a hardware shop must not sound alike. The register follows the
merchant's own description and product titles; when they are empty, default to calm and neutral.

## 2. Never invent

The server owns every fact. Copy may only **frame** what the API returns, never add to it:

| Never write                                            | Instead                                                                        |
| ------------------------------------------------------ | ------------------------------------------------------------------------------ |
| Delivery terms, times or prices ("доставка за 1 день") | Delivery options come from checkout; link to a content page the merchant wrote |
| Guarantees, returns, certificates, "original"          | Only if a shop page (`api.pagesShow()`) says so, and link to it                |
| Discounts, "sale", "−30%", "best price"                | Badges and struck prices come from `compareAtPrice` only                       |
| Stock or urgency ("осталось 2", "only today")          | `availableForSale` / `quantityAvailable` as the API returns                    |
| Reviews, ratings, testimonials, buyer counts           | `rating` / reviews from the API; testimonial settings stay empty by default    |
| Founding year, awards, "№1", "thousands of clients"    | Nothing, unless the merchant's `description` says it                           |

Theme section defaults that would need a fact stay **empty** (`default: ''`) and the section
renders nothing for them, exactly like `testimonials` does today.

## 3. Where strings live

No buyer-facing word is hard-coded in a component. Every string exists in **all three languages**.

| Text                                           | Where                                                                                                                                                  |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Interface: buttons, labels, states, errors     | `lib/i18n.ts` — the `en`, `ru`, `uz` objects (`Messages` type keeps them in step)                                                                      |
| Section setting defaults the merchant can edit | `theme/sections/*.tsx` — `default: message('key')` (from `lib/i18n.ts`, `theme/text.ts`)                                                               |
| Editor labels and hints in the admin           | `theme/text.ts` `label(en, ru, uz)` — written for the merchant, not the buyer                                                                          |
| Home layout and its per-section text           | `theme/templates/*.json`                                                                                                                               |
| Page titles and descriptions                   | `pageMeta()` from `@magicstoreai/hydrogen/seo`: the merchant's SEO fields first, then the page's own. Write only the fallback (`title`, `description`) |
| Product, collection, page and article content  | The merchant's data in the API. Not this repository's text: never override it in code                                                                  |

## 4. Length per slot

| Slot                     | Limit                                     | Notes                                                  |
| ------------------------ | ----------------------------------------- | ------------------------------------------------------ |
| Hero heading             | ≤ 8 words (setting `maxLength` 120)       | Says what the shop sells or why it is different        |
| Hero subheading          | ≤ 25 words                                | One concrete sentence; empty → the shop description    |
| Button                   | 1–3 words, a verb                         | Says what happens: «В корзину», not «Подробнее»        |
| Badge                    | 1 word                                    | Only from data (`isNew`, `compareAtPrice`, `preOrder`) |
| Section heading          | ≤ 5 words                                 | Names the content: «Новинки», not «Откройте для себя»  |
| Empty state              | heading ≤ 5 words + one hint + one action | An invitation to act, not a mood                       |
| Error framing            | ≤ 1 short sentence around `error.detail`  | The API's `detail` is the message; never rewrite it    |
| SEO title fallback       | ≤ 60 characters with the shop name        | `pageMeta` adds `— <shop name>` itself                 |
| SEO description fallback | 120–160 characters                        | Plain sentence about this page, no keyword lists       |

Uzbek and Russian run 20–40% longer than English: check the longest language in the layout, not
the English one.

## 5. Rules for every language

- Name things the way the buyer does, not the way the system is built: «Мои заказы», not
  «История транзакций»; "Delivery address", not "Shipping entity".
- One action keeps one name through the flow: the button «Оформить заказ» leads to a page titled
  «Оформление заказа», not «Checkout».
- Errors say what happened and what to do next. They never apologise and never blame the buyer.
- Sentence case everywhere; no ALL CAPS labels, no exclamation marks outside a success message.
- No filler adjectives (`уникальный`, `качественный`, `премиальный`, "amazing", "seamless",
  "elevate"). If a word fits any shop, cut it.

## 6. Per-language notes

**Русский.**

- Обращение на «вы», со строчной буквы: «ваш заказ», «войдите». Заглавная «Вы» — только в личном
  письме, на витрине её нет.
- Без канцелярита: «оформить заказ», а не «осуществить оформление заказа»; «нет в наличии», а не
  «отсутствует в наличии». Глагол сильнее отглагольного существительного.
- Без кальки с английского: «В корзину», не «Добавить в корзину» на карточке; «Войти», не
  «Залогиниться»; «Подробнее о доставке», не «Узнать больше».
- Кавычки «ёлочки», внутри — „лапки“. Буква «ё» там, где без неё читается иначе («всё»).
- Тире — нормальная русская пунктуация на месте пропущенного глагола («Пусто — название
  магазина»). Правило `humanizer` о тире здесь не действует; убирайте только тире-«связку» между
  двумя мыслями, которые лучше разделить точкой.
- Числа и деньги не пишутся руками: `<Money>` / `formatMoney` уже знают формат магазина.

**Oʻzbekcha.**

- Lotin yozuvi. Apostrof — oddiy `'` (o', g', tutuq belgisi): `lib/i18n.ts` shunday yozadi,
  bitta faylda ikki xil belgi bo'lmasin. Satrda `'` bo'lsa, TypeScript satrini `"…"` bilan oching.
- Murojaat — «siz»: «Buyurtmangiz qabul qilindi», «Kiring».
- Rus tilidan so'zma-so'z tarjima qilmang: «Savatga qo'shish», «Buyurtma berish» — tabiiy
  o'zbekcha iboralar. Ruscha so'zni faqat o'zbekcha muqobili bo'lmasa qoldiring.
- Fe'l jumla oxirida; tugmada qisqa buyruq shakli: «Saqlash», «Davom etish».

**English.**

- Plain and short; contractions are fine ("we'll", "it's").
- Verbs on buttons ("Add to cart", "Save address"), nouns on headings.
- American spelling, matching the existing `en` messages.

## 7. Worked examples

Hero, a children's clothing store (`description`: "Одежда для детей от 0 до 12 лет"):

| Lang | Before (generated)                                                     | After                                         |
| ---- | ---------------------------------------------------------------------- | --------------------------------------------- |
| ru   | «Откройте для себя мир уникальной одежды — стиль, комфорт и качество!» | «Одежда для детей от рождения до 12 лет»      |
| uz   | «Noyob kiyimlar dunyosini kashf eting — uslub, qulaylik va sifat!»     | «Tug'ilgandan 12 yoshgacha bolalar kiyimlari» |
| en   | "Discover a world of unique clothing — style, comfort and quality!"    | "Clothes for kids from newborn to 12"         |

Empty collection:

| Lang | Before                                  | After                                                                    |
| ---- | --------------------------------------- | ------------------------------------------------------------------------ |
| ru   | «Упс! Здесь пока ничего нет 😔»         | «Здесь пока пусто» + «Посмотрите другие разделы» + кнопка «В каталог»    |
| uz   | «Voy! Bu yerda hali hech narsa yo'q 😔» | «Hozircha bo'sh» + «Boshqa bo'limlarni ko'ring» + «Katalogga»            |
| en   | "Oops! Nothing here yet 😔"             | "Nothing here yet" + "Have a look at other categories" + "Go to catalog" |

Error framing (`MagicStoreError` `INSUFFICIENT_STOCK`, `detail` from the API):

| Lang | Before                                                 | After                                                         |
| ---- | ------------------------------------------------------ | ------------------------------------------------------------- |
| ru   | «Произошла ошибка. Пожалуйста, попробуйте позже.»      | `detail` as is, then «Измените количество и попробуйте снова» |
| uz   | «Xatolik yuz berdi. Iltimos, keyinroq urinib ko'ring.» | `detail`, then «Miqdorni o'zgartirib, qayta urinib ko'ring»   |
| en   | "An error occurred. Please try again later."           | `detail`, then "Change the quantity and try again"            |

## 8. The pass, in order

1. Voice read (§1) written down in your notes or the report.
2. Draft every new string in all three languages, in its place (§3), within its limit (§4).
3. Check against §2 (nothing invented) and §5–6.
4. Run `humanizer` on each language's new strings; keep only the changes that respect §2–6.
5. Read every changed screen in the longest language at 390px (`storefront-verify`): nothing
   truncated mid-word, no line of one word.
6. `npm run typecheck` (the `Messages` type catches a string missing in one language) and
   `npm run theme:check` (section defaults).

## Overrides

Where `humanizer` or `frontend-design` disagree with this skill, this skill wins:

- Russian and Uzbek dashes that replace a verb stay (`humanizer` §8 is about English).
- The API's `detail` is shown verbatim even if it would fail a `humanizer` pattern: the server owns
  it. Report such texts to the owner instead of rewriting them in code.
- `frontend-design` lets a designer write placeholder copy when the brief has none. A storefront
  has real content: never invent placeholder products, prices, reviews or claims (§2); leave the
  setting empty.
