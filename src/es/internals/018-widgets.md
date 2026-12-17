# 018 - Widgets

Template authors use widgets repeatedly in views. Keep widget syntax concise
and easy to read and write.

## Class names

Widgets aren't postfixed or prefixed.

## Inheritance

You can use inheritance with the following restrictions.

- If a class isn't abstract, it should be final.
- Keep the hierarchy as linear as possible.

## Inmutabilidad

Widgets should:

- Have no state.
- Be immutable.

## Methods

### Names

- Unlike other classes, methods that return a clone of the object with some
  properties modified aren't prefixed.
- Keep method names as short as possible but don't hurt readability.

### Boolean flags

Name the method after the boolean attribute and give it a boolean flag
argument.
