# Table variants

Use the [doubleSlash table styles](https://doubleslash.style/?path=/docs/molecules-tables--all)
to choose how much separation readers need between cells.
Long text wraps.

Add `md_in_html` to the existing list in `mkdocs.yml` to use the wrappers.

```yaml
markdown_extensions:
  - md_in_html
```

Keep a blank line above and below the Markdown table inside the wrapper.
Use one style per wrapper and add layout options as needed.

## Default

Plain Markdown tables have a rounded outline around the body. An explicit
`ds-table-default` wrapper has the same appearance.

```markdown
| Region | Orders | Returned |
| --- | ---: | ---: |
| North | 145 | 3 |
| South | 210 | 7 |
```

<div class="result" markdown>

| Region | Orders | Returned |
| --- | ---: | ---: |
| North | 145 | 3 |
| South | 210 | 7 |

</div>

## Divider

Vertical lines separate the data columns.

```markdown
<div class="ds-table-divider" markdown>

| Region | Orders | Returned |
| --- | ---: | ---: |
| North | 145 | 3 |
| South | 210 | 7 |

</div>
```

<div class="result" markdown>
  <div class="ds-table-divider" markdown>

| Region | Orders | Returned |
| --- | ---: | ---: |
| North | 145 | 3 |
| South | 210 | 7 |

  </div>
</div>

## Quiet

A line separates the header from the rows. The body has no outer frame.

```markdown
<div class="ds-table-quiet" markdown>

| Region | Orders | Returned |
| --- | ---: | ---: |
| North | 145 | 3 |
| South | 210 | 7 |

</div>
```

<div class="result" markdown>
  <div class="ds-table-quiet" markdown>

| Region | Orders | Returned |
| --- | ---: | ---: |
| North | 145 | 3 |
| South | 210 | 7 |

  </div>
</div>

## Layout options

| Class | Effect |
| --- | --- |
| `ds-table-compact` | Reduces padding and lets the content determine row height. |
| `ds-table-key-value` | Emphasizes the first column of the body. |
| `ds-table-full-width` | Fills the available width while letting content determine column widths. |
| `ds-table-fixed` | Fills the available width with equal columns. Use it for short values in a few columns. |

### Examples

The following examples combine a style with layout options.

Quiet style with the layout options `ds-table-key-value` and `ds-table-full-width`:

```markdown
<div class="ds-table-quiet ds-table-key-value ds-table-full-width" markdown>

| Term | Meaning |
| --- | --- |
| Receipt | The order has arrived. |
| Confirmation | The supplier has committed to a delivery date. |

</div>
```

<div class="result" markdown>
  <div class="ds-table-quiet ds-table-key-value ds-table-full-width" markdown>

| Term | Meaning |
| --- | --- |
| Receipt | The order has arrived. |
| Confirmation | The supplier has committed to a delivery date. |

  </div>
</div>

Divider style with the layout options `ds-table-compact` and `ds-table-fixed`:

```markdown
<div class="ds-table-divider ds-table-compact ds-table-fixed" markdown>

| Plan | Users | Storage |
| --- | ---: | ---: |
| Basic | 5 | 10 GB |
| Team | 25 | 100 GB |

</div>
```

<div class="result" markdown>
  <div class="ds-table-divider ds-table-compact ds-table-fixed" markdown>

| Plan | Users | Storage |
| --- | ---: | ---: |
| Basic | 5 | 10 GB |
| Team | 25 | 100 GB |

  </div>
</div>
