HOUNAKEY Ebenezer- 22433352

# Checkout Payment Methods

## How to run (PHP 8.1 or later)

    php index.php

## How checkout() gives different results with the same code

`checkout()` accepts any object that implements `PaymentMethod` and calls
`getName()` and `getFee()` on it. Each class has its own version of these
methods, and PHP runs the version belonging to the object it was given. This is
polymorphism, so no `if`, `switch` or `instanceof` is needed.

## Adding a gift voucher

What to add:

- A new class, for example `GiftVoucher implements PaymentMethod`, with its own
  `getName()` and `getFee()`.
- In `index.php`, a `require_once` line and a `new GiftVoucher(...)` object in
  the array.

What does not change: `checkout()`, the `PaymentMethod` interface and the
existing payment classes.


AI toools was used to understand each concepts and verify if each question was answered accurately

https://github.com/knivesout10/DCIT-201-assignement-2-22433352.php-Polymorphism
