### Jump to: 

- [Prerequisites](#prerequisites)
- [Installing](#installing) 
- [Using](#using) 
- [Modifying](#modifying)

## Prerequisites
- Git installed on your system
- [[GCC|GCC]] >= 4.7.4, 4.8.3, 4.9.0 ( previous versions may have ICE's ) or [ifort] >= 14.0
- A text editor, Vim, gVim, Emacs, etc...
- [pFunit]

For more information on using Git, see Joe's Guide to Git.
## Setting up your .bashrc

Since the AOE CFD lab computers default to a bash environment,
we'll set up some environment variables and aliases in the .bashrc file:

- Open up a terminal and open .bashrc with a text editor.
- Prepend our custom built GCC (4.7.4) compiler collection and its libraries to our path:

```js
source /aoe/bin/compilervars.sh intel64
export PATH=/home/roycfd/Software/gcc/gcc.4.7.4/bin:$PATH
export LD_LIBRARY_PATH=/home/roycfd/Software/gcc/gcc.4.7.4/lib64/:$LD_LIBRARY_PATH
```
- Prepend our custom built Doxygen to our path:

```js
export PATH=/home/roycfd/Software/doxygen-1.8.3.1/bin:$PATH
```
- In addition, the location of the pFUnit directory must be known:

```js
export PFUNIT=/home/roycfd/Software/pfunit;
```
 - Run 'source .bashrc' to activate them
 - Run 'gcc --version' and make sure it says 4.7.4, otherwise you may have a typo.

## Setting up on NCSU ARC

Once you've gotten an account on the ARC cluster, use their website to add the PGI compiler and any other software you need to your PATH.

SENSEI requires newer versions of the autoconf and automake utilities than what is available on ARC.  Run the following script to download, install, and add autoconf, automake, and pFUnit to your PATH:

```js
#!/bin/bash

# This script will create a SOFTWARE_DIR folder in your home directory.
# It will then download and install the new autoconf, automake, and pfunit.
# When it is done running, just source your .bashrc again and you should be
# good to go!

#Set the following four vars
SOFTWARE_DIR=Software_pre_reqs
AUTOCONF_VER=2.69
AUTOMAKE_VER=1.13.1
F90_COMPILER=PGI

# Return to home and create dirs to hold pre req software
cd $HOME
mkdir $SOFTWARE_DIR && cd $SOFTWARE_DIR
mkdir autoconf automake pfunit

# Setup autoconf first, add it to path, and source .bashrc
cd autoconf
wget http://ftp.gnu.org/gnu/autoconf/autoconf-$AUTOCONF_VER.tar.gz
tar xzf autoconf-$AUTOCONF_VER.tar.gz
cd autoconf-$AUTOCONF_VER

./configure --prefix=`pwd`/.. && make && make install

cd .. && echo -e "\nexport PATH=`pwd`/bin:\$PATH" >> $HOME/.bashrc

rm autoconf-$AUTOCONF_VER.tar.gz

source $HOME/.bashrc

# Setup automake, add it to path, and source .bashrc
cd ../automake
wget http://ftp.gnu.org/gnu/automake/automake-$AUTOMAKE_VER.tar.gz
tar xvf automake-$AUTOMAKE_VER.tar.gz
cd automake-$AUTOMAKE_VER

./configure --prefix=`pwd`/.. && make && make install

cd .. && echo -e "export PATH=`pwd`/bin:\$PATH" >> $HOME/.bashrc

rm automake-$AUTOMAKE_VER.tar.gz

source $HOME/.bashrc

# Now get pfunit and create the PFUNIT var that SENSEI expects
cd ../pfunit && mkdir pfunit
wget http://www.sourceforge.net/projects/pfunit/files/Source/pFUnit.tar.gz
tar -C pfunit -xvf pFUnit.tar.gz
cd pfunit

make F90_VENDOR=$F90_COMPILER && make install INSTALL_DIR=`pwd`/..

cd .. && echo -e "export PFUNIT=`pwd`" >> $HOME/.bashrc

rm pFUnit.tar.gz
```
If nothing happens when you run the script, make sure it is executable by running 'chmod u+x setup_ncsu_arc.sh'.  Once the script is complete ( it will take a few minutes ), either log out and back in or run 'source ~/.bashrc' to load all the new settings.  You will then be able to build SENSEI.

## Setting up your text editor
By default, the AOE CFD lab computers should have Vim/gVim 7.2 and Emacs 23.1.
See the following for helpful configuration files.

### Setting up gVim
If you want to use Vim or gVim, create a .vimrc file in your home directory. A sample is located in the resources folder and linked to here:  {link:.vimrc|worksite:/Scripts/.vimrc}

```js
" --- Shortcuts ------------------------------------------------------------- "

" Use to edit this file while in Vim
nnoremap <esc>ev :vsplit $VIMRC<cr><esc>
" Use to apply changes to this file
nnoremap <esc>sv :source $VIMRC<cr><esc>
" Use to remove Windows EOL characters
nnoremap <esc>rm :%s/\r$<cr><esc>

" Navigate Vim split windows more easily
" (Use <Ctrl>+i,j,k,l)
nmap <C-j> <C-W>h<C-W>=<esc>sv
nmap <C-l> <C-W>l<C-W>=<esc>sv
nmap <C-i> <C-W>k<C-W>=<esc>sv
nmap <C-k> <C-W>j<C-W>=<esc>sv

" --- Formatting/Behavior of Vim -------------------------------------------- "

let &winwidth = 80
let &winheight = &lines * 7/10

" Set file formatting
filetype plugin indent on
syntax on
set autoread
set autowriteall

" Tab Settings
"   Set globally here by uncommenting or
"   copy to ~/.vim/after/ftplugin/fortran.vim
"     and change 'set' to 'setlocal'
"set shiftwidth=2
"set tabstop=2
"set softtabstop=2
"set expandtab

" Default to free format Fortran
let fortran_free_source=1
autocmd BufReadPre,BufNewFile *.f90 setfiletype fortran
autocmd BufReadPre,BufNewFile *.F90 setfiletype fortran
autocmd BufReadPre,BufNewFile *.f95 setfiletype fortran
autocmd BufReadPre,BufNewFile *.F95 setfiletype fortran
autocmd BufReadPre,BufNewFile *.f03 setfiletype fortran
autocmd BufReadPre,BufNewFile *.F03 setfiletype fortran
autocmd BufReadPre,BufNewFile *.f08 setfiletype fortran
autocmd BufReadPre,BufNewFile *.F08 setfiletype fortran

"Highlight characters beyond 80 char limit
autocmd FileType fortran,c,cpp,java,php autocmd BufRead,BufNewFile <buffer> match ErrorMsg '\%>80v.\+'

"Highlight/Remove trailing space
autocmd FileType fortran,c,cpp,java,php autocmd BufRead,BufNewFile <buffer> 2match ErrorMsg '\s\+$'
autocmd FileType fortran,c,cpp,java,php autocmd BufWritePre <buffer> :%s/\s\+$//e
```

### Setting up Emacs

If you want to use Emacs, open a terminal in your home directory and create a .emacs file.

Here is a sample .emacs file set up for Fortran editing:

```js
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
```

You could also use gedit or any other text editor you wish.
Do note that the current version of gedit has a bug where tabs don't automatically get turned into spaces.

### Checking out SENSEI

SENSEI uses the Git distributed version control system ( DVCS ).
With Subversion, you 'check out' a repository, with Git, you 'clone' your repository.
The difference is that Subversion uses one central repository that everyone commits to while in Git,
each clone is it's own repository.
This means that you can commit to your local repository before pushing to the global repository, allowing you
to check your work and only push information when you're ready.

To clone SENSEI, open a terminal and run the following, you must be connected to the AOE domain!

git clone file:///home/roycfd/Repository/SENSEI.git/ <path-to-local-repository>

This will create a directory called SENSEI within your <path-to-local-repository>.
If you leave <path-to-local-repository> blank, Git will create the SENSEI directory in your current working directory.

[Cloning on Windows w/ TortoiseGit]