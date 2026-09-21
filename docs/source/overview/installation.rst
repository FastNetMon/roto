Installation
============

Roto is meant to be included into a host application as a crate, to learn how
to do that, see :doc:`../embedding/setup`. In that case, you don't need a separate
compiler to use Roto. However, there is also a binary of the Roto
compiler that you can use to play around with the language.

Installing the compiler
-----------------------

The standalone compiler can be installed using cargo:

.. code-block:: console

  cargo install --git https://github.com/FastNetMon/roto.git --tag v0.7.1-fnm2 roto

Editor support
--------------

Third-party editor grammars are optional and are not maintained by this fork.

Here is the relevant documentation on adding a new language for a few common editors:

- `Helix <https://docs.helix-editor.com/master/languages.html#tree-sitter-grammar-configuration>`__
- `Neovim <https://neovim.io/doc/user/treesitter.html#_parser-files>`__
- `Zed <https://zed.dev/docs/extensions/languages#grammar>`__

.. note::

  We plan on implementing an LSP for Roto in the future. We will unfortunately
  not be able to maintain plugins for editors that do not support tree-sitter
  and LSP.
