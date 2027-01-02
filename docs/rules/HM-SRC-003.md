# HM-SRC-003: TODO comments

**Severity:** INFO / WARNING · **Default:** off, turn it on with `-Dhygiene.checkTodos=true` · **Validator:** `TodoCommentValidator`

Counts lines of comments containing `TODO`, `FIXME`, `HACK`, `XXX`, `NOSONAR` or `BUG`. A line with several markers counts once, and only uppercase whole words match. Only comments are searched, not code or strings; in Markdown files only HTML comments (`<!-- ... -->`) count, not plain text. Test source directories are skipped. It is one finding for the whole project, naming the files and lines that have the most. Above `todoThreshold` (20) it is a WARNING.

## Why it matters

A few of them are normal. When the number only grows, they are problems that nobody has planned to solve.

## Reported

`src/main/java/shop/Order.java`:

```java
package shop;

class Order {
    // TODO: check the amount
    void pay() {
    }
}
```

### A comment in Spring Boot configuration

`src/main/resources/application.yml`:

```yaml
server:
  port: 8080 # TODO: configure per environment
```

## Not reported

`src/main/java/shop/Order.java`:

```java
package shop;

class Order {
    // the amount is checked in Cart
    void pay() {
    }
}
```

### A marker in a quoted configuration value

`src/main/resources/application.yml`:

```yaml
app:
  message: "Remember # TODO: configure the server"
```

The marker is part of the value, not a YAML comment.

### A comment in test sources

`src/test/java/shop/OrderTest.java`:

```java
package shop;

class OrderTest {
    // TODO: add a test for declined payments
}
```

## How to fix it

Do it, delete the comment, or open an issue for it. Set `todoThreshold` to the number you have today, then it can only become better.

## Accept a finding or turn the rule off

To accept one finding until a date, add a [waiver](../existing-projects.md#waivers) with `"ruleId": "HM-SRC-003"`. To turn the rule off, use `-Dhygiene.disabledRules=HM-SRC-003` or `<disabledRules>` in the [pom](../configuration.md).
