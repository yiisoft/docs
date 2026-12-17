# 017 - Tags

Template authors use tags repeatedly in views. Keep tag syntax concise and
easy to read and write.

## Class names

- Tags aren't postfixed or prefixed unless it's an abstract base class.
- If the tag represents a specification, use a name used in the
  specification.

## Inheritance

You can use inheritance with the following restrictions.

- If a class isn't abstract, it should be final.
- Keep the hierarchy as linear as possible.

## Inmutabilidad

Tags should:

- Have no state.
- Be immutable. Every method that modifies a setting returns a clone with
  the setting changed.
- Be free of side effects. Many calls of the same method with the same
  argument should give the same result.

## Methods

### Names

- Unlike other classes, methods that return a clone of the object with some
  properties modified aren't prefixed.
- Keep method names as short as possible but don't hurt readability.
- If the tag represents a specification, use a name used in the
  specification.

### Boolean flags

Name the method after the boolean attribute and give it a boolean flag
argument.
