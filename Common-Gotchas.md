- Types are preserved in Jinja2 expressions. This means that any numeric values that are used in an arithmetic expression must not be in quotes, or must be cast using a filter like `{{ x|float / 7 }}`.
- When putting expressions in variables, they must be encased in quotes to ensure they are treated as strings. For example:

  ```yaml
  # Illegal
  foo: {{ bar }}
  # Legal
  foo: "{{ bar }}"
  ```