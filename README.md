# tailwindcss-if

> [!NOTE]
> This was an experiment for Tailwind CSS 3 and was never published to npm. Tailwind CSS 4 can do the same thing in plain CSS, so you don't need it.

The idea: style things based on conditions in your app, like the platform it runs on. `win:hidden` hides something on Windows, and `not-linux:hidden` hides it everywhere except on Linux.

## How to do it in Tailwind CSS 4

Set the condition on a parent element, for example `<html class="is-windows">`, and declare a variant for it next to your Tailwind import:

```css
@import "tailwindcss";

@custom-variant win (&:where(.is-windows, .is-windows *));
@custom-variant mac (&:where(.is-mac, .is-mac *));
@custom-variant linux (&:where(.is-linux, .is-linux *));
```

Then combine them:

| Condition | Classes                 |
| --------- | ----------------------- |
| Is        | `win:hidden`            |
| Not       | `not-linux:hidden`      |
| And       | `win:not-mac:hidden`    |
| Or        | `win:hidden mac:hidden` |

If you use an "or" a lot, give it its own variant:

```css
@custom-variant desktop (&:where(.is-windows, .is-windows *, .is-mac, .is-mac *));
```

For a one-off, you don't need to declare anything: `in-[.is-windows]:hidden` and `not-in-[.is-windows]:hidden` work out of the box.

See the Tailwind CSS docs on [custom variants](https://tailwindcss.com/docs/adding-custom-styles#adding-custom-variants) for more.
