# help-shortdoc-example

This package allows to display shortdoc examples to `*Help*` buffer.

> [!CAUTION]
> This package is archived because the same functionality can now be achieved in Emacs 30. Please use `shortdoc-help-fns-examples-function`.
>
> e.g.
> ```lisp
> (add-hook 'help-fns-describe-function-functions #'shortdoc-help-fns-examples-function)
> ```

## Usage

Add the following to your init file:

```lisp
(help-shortdoc-example-mode 1)
```

For example, if you type `M-x describe-function car`, the following will be shown:

```
car is a built-in function in ‘C source code’.

(car LIST)

Return the car of LIST.  If LIST is nil, return nil.
Error if LIST is not nil and not a cons cell.  See also ‘car-safe’.

See Info node ‘(elisp)Cons Cells’ for a discussion of related basic
Lisp concepts such as car, cdr, cons cell and list.

  Other relevant functions are documented in the list group.
  Probably introduced at or before Emacs version 1.2.
  This function does not change global state, including the match data.

  Examples:
    (car '(one two three))
      ⇒ one
    (car '(one . two))
      ⇒ one
    (car nil)
      ⇒ nil

[back]
```

## License

GPLv3
