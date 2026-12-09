---
name: theme-section
description: >-
  Create or change a theme section — a part of a page the merchant edits in the admin's theme
  editor (a hero, a size guide, a lookbook, a FAQ). Use whenever a page gets a new block of content,
  when asked for a "section", or when a section's settings change. Covers the five steps, the setting
  types a section may use, and a worked example.
---

# Creating a new section

A section is a file in `theme/sections/`: its schema (`defineSection`) and its React component. The
backend has no code per section: `theme push` sends the schema, and the admin's editor, the API's
validation and the merchant's AI tools work for that section at once. **So invent any section the
design needs** (`size-guide`, `lookbook`, `faq`) — no one touches the backend.

What the backend does not know is a new **setting type**. Compose sections from the types below;
never invent one. A field no type covers is a contract change in magicbot, made there first.

`GET /home` is optional: the theme builds the home page. Data sections fetch through the catalog
operations (`productsIndex`, `collectionsProducts`, …), never through `/home`.

## The five steps

1. Create `theme/sections/<type>.tsx` with `defineSection` and the component (`SectionProps<typeof
section>` types its `settings` and `blocks`).
2. Register it in `theme/index.ts`: in `sections` of `defineTheme`, and its component in `components`.
3. Put it in a template (`theme/templates/index.json` or `page.json`) or give it `presets`, so the
   merchant can add it in the editor.
4. Every word the buyer sees comes from a setting with a default in `en`, `ru` and `uz` (or from
   `lib/i18n.ts` through `message()`), so the merchant can change it. Editor labels use `label(en,
ru, uz)` from `theme/text.ts`. No copy written into the component.
5. Run `npm run theme:check` (it must pass), then `npm run theme:push`, and bump `version` in
   `theme/index.ts`. While developing, `npm run dev` with `MAGICSTORE_THEME_TOKEN` set pushes on
   every change (`theme dev`).

`theme check` fails on a file in `theme/sections/` that is not registered (`SECTION_NOT_REGISTERED`),
a template that uses an unknown type, and a text setting without a default in every locale; it warns
on copy in a component (`HARDCODED_COPY`; `// theme-copy-ok` on the line opts out).

## Setting types

The component receives the served value. Ids are camelCase (`^[a-z][a-zA-Z0-9]{0,63}$`); `SELECT`
values are `UPPER_SNAKE_CASE`; every setting takes `label`, optional `info` and `default`.

| Type              | Extra members                           | The component receives                                    |
| ----------------- | --------------------------------------- | --------------------------------------------------------- |
| `TEXT`            | `maxLength` (≤ 500)                     | `string`                                                  |
| `TEXTAREA`        | `maxLength` (≤ 5 000)                   | `string`                                                  |
| `RICHTEXT`        | —                                       | sanitised HTML `string` (the only HTML a section renders) |
| `URL`             | —                                       | `string \| null`                                          |
| `COLOR`           | —                                       | `#rrggbb` or `null`                                       |
| `CHECKBOX`        | —                                       | `boolean`                                                 |
| `NUMBER`          | `min`, `max` (optional)                 | `number \| null`                                          |
| `RANGE`           | `min`, `max`, `step`, `unit` (optional) | `number`                                                  |
| `SELECT`          | `options: [{ value, label }]` (≤ 100)   | one option `value`                                        |
| `IMAGE`           | —                                       | `{ url, altText: null, width, height }` or `null`         |
| `COLLECTION`      | —                                       | `{ id, handle, title }` or `null`                         |
| `PRODUCT`         | —                                       | `{ id, handle, title }` or `null`                         |
| `COLLECTION_LIST` | `limit` (1–50)                          | `{ id, handle, title }[]`                                 |
| `PRODUCT_LIST`    | `limit` (1–50)                          | `{ id, handle, title }[]`                                 |
| `HEADER`          | `content` (no `id`)                     | — (a heading in the editor form)                          |
| `PARAGRAPH`       | `content` (no `id`)                     | — (a note in the editor form)                             |

Text settings are stored per locale and served in the request's; the component only sees a string.
`IMAGE`, `COLLECTION`, `PRODUCT` and the lists reference shop data, so their default is empty; a
reference is not a full product — fetch what you show by `handle` through the catalog operations.
`IMAGE` has no alt text: declare a `TEXT` setting for it. Blocks (`defineBlock`) are repeatable
children with their own settings: slides, quotes, table rows (`maxBlocks` caps them).

## Example: `size-guide`

A heading and a table of `row` blocks, in `theme/sections/size-guide.tsx`:

```tsx
import { defineBlock, defineSection, type SectionProps } from '@magicstoreai/hydrogen/theme';

import { label } from '../text';

const row = defineBlock({
  type: 'row',
  name: label('Size', 'Размер', "O'lcham"),
  settings: [
    { id: 'size', type: 'TEXT', label: label('Size', 'Размер', "O'lcham"), default: '' },
    { id: 'chest', type: 'TEXT', label: label('Chest', 'Грудь', "Ko'krak"), default: '' },
    { id: 'waist', type: 'TEXT', label: label('Waist', 'Талия', 'Bel'), default: '' },
  ],
});

export const sizeGuide = defineSection({
  type: 'size-guide',
  name: label('Size guide', 'Таблица размеров', "O'lchamlar jadvali"),
  maxBlocks: 30,
  settings: [
    {
      id: 'heading',
      type: 'TEXT',
      label: label('Heading', 'Заголовок', 'Sarlavha'),
      default: { en: 'Size guide', ru: 'Таблица размеров', uz: "O'lchamlar jadvali" },
    },
    {
      id: 'columns',
      type: 'TEXT',
      label: label('Column names', 'Названия колонок', 'Ustun nomlari'),
      info: label('Separated by commas.', 'Через запятую.', 'Vergul bilan.'),
      default: {
        en: 'Size, Chest cm, Waist cm',
        ru: 'Размер, Грудь см, Талия см',
        uz: "O'lcham, Ko'krak sm, Bel sm",
      },
    },
  ],
  blocks: [row],
  presets: [
    {
      name: label('Size guide', 'Таблица размеров', "O'lchamlar jadvali"),
      blocks: [{ type: 'row' }, { type: 'row' }, { type: 'row' }],
    },
  ],
});

/** A size table the merchant fills row by row; nothing shows until a row has a size. */
export function SizeGuide({ settings, blocks }: SectionProps<typeof sizeGuide>) {
  const rows = blocks.filter((block) => block.settings.size !== '');
  if (rows.length === 0) {
    return null;
  }
  return (
    <section className="stack">
      <h2>{settings.heading}</h2>
      <table>
        <thead>
          <tr>
            {settings.columns.split(',').map((name) => (
              <th key={name}>{name.trim()}</th>
            ))}
          </tr>
        </thead>
        <tbody>
          {rows.map(({ id, settings: cells }) => (
            <tr key={id}>
              <td>{cells.size}</td>
              <td>{cells.chest}</td>
              <td>{cells.waist}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </section>
  );
}
```

Then in `theme/index.ts`: `import { SizeGuide, sizeGuide } from './sections/size-guide';`, add
`sizeGuide` to `sections` and `'size-guide': SizeGuide` to `components`. The preset lets the merchant
add it from the editor; to show it by default, add `"size": { "type": "size-guide" }` to a template's
`sections` and `"size"` to its `order`. Run `npm run theme:check` and `npm run theme:push`.
