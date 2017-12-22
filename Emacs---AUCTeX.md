Wollte hier mal fix reinschreiben, dass man in Emacs die `\( \)`-Klammern ganz fix schreiben kann, wenn man AUCTeX benutzt und in die `init.el` folgendes reinschreibt:

```elisp
(add-hook 'LaTeX-mode-hook
	  (lambda () (set (make-variable-buffer-local 'TeX-electric-math)
			  (cons "\\(" "\\)"))))
```