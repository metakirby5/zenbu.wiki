- Types are preserved in Jinja2 expressions. This means that any numeric values that are used in an arithmetic expression must not be in quotes, or must be cast using a filter like `{{ x|float / 7 }}`.
- When putting expressions in variables, they must be encased in quotes to ensure they are treated as strings. For example:

  ```yaml
  # Illegal
  foo: {{ bar }}
  # Legal
  foo: "{{ bar }}"
  ```

- The filter operator `|` has extremely high precedence (like a bitwise or), so take that into account when designing expressions. For example, `{{ (a|float) / 2 + (b|float) / 2 | int }}` won't do as you expect. You can write this as `{{ ((a|float) / 2 + (b|float) / 2) | int }}`, but it's better to let operator precedence do its job and write `{{ (a|float / 2 + b|float / 2)|int }}`. I like to leave out the spaces between filter operands to remind myself of its high precedence.