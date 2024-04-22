## Basics

Remember that in QMD, a new slide starts with a title marked by two hashtags.

```md
## Slide title

### Smaller title

#### Even smaller title
```

## Columns

```md
:::: {.columns}

::: {.column width="50%"}
contents of column
:::

::: {.column width="50%"}
contents of other column
:::

::::
```

Note that the width of each individual column can be adjusted, e.g. 70/30, as long as the sum is 100% (or less).

## Text

To center text, use the syntax below.

```md
::: {style="text-align: center;"}
This text will be centered horizontally.
:::
```

Consider using `## Slide Title {.smaller}` to reduce the size of text in a given slide.
Documented [here](https://quarto.org/docs/presentations/revealjs/#content-overflow) in the Quarto documentation.

```md
## Slide Title {.smaller}

Text in the slide will be downsized (including the output of code chunks).
```

Custom bits of text can be styled (e.g., color) using HTML `<span>`.

```html
<span style="color:red;">Some text colored in red.</span>
```

## Figures

Generally, figures should be centered, unless there is a reason not to.

```md
#| fig-align: center
```

Use chunk options to control the output size of figures, e.g.

```md
#| out-width: 700px
#| out-height: 500px
```

## External links

- [Quarto presentations](https://quarto.org/docs/presentations/)
- [Quarto revealjs](https://quarto.org/docs/presentations/revealjs/)

## Fontawesome

In the subdirectory of the lesson -- which must be a direct subdirectory from the root of the repository -- create a symbolic link to `../_extensions`, i.e.

```
lrwxr-xr-x@ 1 kevin  staff    14B Oct 27 16:02 _extensions -> ../_extensions
```

Then, in the `.qmd` files, use shortcodes as documented at <https://github.com/quarto-ext/fontawesome>, e.g.

```qmd
{{< fa brands r-project >}}
```

## Callout

```qmd
::: {.callout-note}
Note that there are five types of callouts, including:
`note`, `warning`, `important`, `tip`, and `caution`.
:::
```

Source: <https://quarto.org/docs/authoring/callouts.html>

## Speaker notes

```qmd
::: {.notes}
Speaker notes go here.
:::
```
