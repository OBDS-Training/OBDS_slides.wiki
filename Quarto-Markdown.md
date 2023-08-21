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

```md
::: {style="text-align: center;"}
This text will be centered horizontally.
:::
```

Consider using `## Slide Title {.smaller}` to reduce the size of text in a given slide.
Documented [here](https://quarto.org/docs/presentations/revealjs/#content-overflow) in the Quarto documentation.

## External links

- [Quarto presentations](https://quarto.org/docs/presentations/)
- [Quarto revealjs](https://quarto.org/docs/presentations/revealjs/)
