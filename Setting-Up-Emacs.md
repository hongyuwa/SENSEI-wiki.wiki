## Setting up Emacs

If you want to use Emacs, open a terminal in your home directory and create a .emacs file.

Here is a sample .emacs file set up for Fortran editing:

;Code formatting stuff

;These indent settings cause Emacs to insert spaces instead of tabs

;Tabs are bad!

(setq f90-do-indent 2)

(setq f90-continuation-indent 2)

(setq f90-if-indent 2)

(setq f90-type-indent 2)

(setq f90-program-indent 2)

(setq standard-indent 2)

(setq fortran-do-indent 2)

(setq fortran-if-indent 2)

(setq next-line-add-newlines nil)

;Emacs window behavior

(setq inhibit-startup-screen t)

(setq frame-title-format "%b")

(setq make-backup-files nil)

(setq line-number-mode t)

(setq column-number-mode t)

;Adjust the frame size to fit your screen

;80 Column line limit and XX Row limit depends on screen height/font

(set-frame-size (selected-frame) 80 61)

;Trailing whitespace is bad, it clutters up commit diffs!

(add-hook 'before-save-hook 'delete-trailing-whitespace)

;Make Emacs understand that all the .fXX/.FXX extensions are f90

(add-to-list 'auto-mode-alist '("\\\\\\.f90\\\\\\'" . f90-mode))

(add-to-list 'auto-mode-alist '("\\\\\\.f95\\\\\\'" . f90-mode))

(add-to-list 'auto-mode-alist '("\\\\\\.f03\\\\\\'" . f90-mode))

(add-to-list 'auto-mode-alist '("\\\\\\.f08\\\\\\'" . f90-mode))

(add-to-list 'auto-mode-alist '("\\\\\\.F90\\\\\\'" . f90-mode))

(add-to-list 'auto-mode-alist '("\\\\\\.F95\\\\\\'" . f90-mode))

(add-to-list 'auto-mode-alist '("\\\\\\.F03\\\\\\'" . f90-mode))

(add-to-list 'auto-mode-alist '("\\\\\\.F08\\\\\\'" . f90-mode))

