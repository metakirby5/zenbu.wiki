One of the major changes from whizkers is the absence of the ability to change delimiters. This is due to the switch from mustache to jinja2, where delimiter changing isn't defined in the template syntax spec. While this may seem limiting (no pun intended) at first, there are plenty of ways to remedy any escaping issues, some more elegant than others. While the official documentation has [some good notes on escaping](http://jinja.pocoo.org/docs/dev/templates/#escaping), in some situations there are even better ways of escaping.

For large blocks of static text, your best bet is the `{% raw %} ... {% endraw %}` block. This will allow you to write an entire section without worrying about delimiters.

So what should you do when you have to escape more than one delimiter mixed amongst variables? A good example is the following snippet from a shell prompt:

```
# Pretend for a moment that "!" is the variable delimiter.
# This is what we would like:
PS1='%F{!prompt!} ┄─┄┄ %F{reset_color}'

# It's not recommended to use raw blocks since a variable is
# in the middle of what we want to escape.
# One way of achieving our goal is:
PS1='%F{{ '{' }}{{ prompt }}{{ '}' }} ┄─┄┄ %F{reset_color}'

# However, this is a bit awkward to write and look at.
# We have the power of expressions, though!
# A more elegant way of handling the issue is:
{{ "PS1='%F{" + prompt + "} ┄─┄┄ %F{reset_color}'" }}
```