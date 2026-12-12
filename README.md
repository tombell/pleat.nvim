<p align="center">
    <img src="docs/pleat.png" alt="pleat.nvim" width="600">
</p>

# pleat.nvim

> **pleat**\
> noun\
> a pleat at the edge of the curtain. Fold, tuck, crease, gather, pucker, crimp; _rare_ plication.

**WARNING**: this plugin is a work in progress, I don't recommend using it yet.

`pleat.nvim` is a [Neovim](https://neovim.io) plugin for providing a `foldtext` function.

## Requirements

- Neovim 0.11+

## Installation

Using [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
  "tombell/pleat.nvim",
  lazy = false,
  init = function()
    vim.g.pleat_opts = {
      -- your options, see below
    }
  end,
  config = function()
    vim.o.foldtext = "v:lua.require'pleat'.get()"
  end,
}
```

Using the built-in `vim.pack` (Neovim 0.12+):

```lua
vim.pack.add { "https://github.com/tombell/pleat.nvim" }
```

## Usage

Set `foldtext` to call `pleat`:

```lua
vim.o.foldtext = "v:lua.require'pleat'.get()"
```

A closed fold shows its first line, the collapsed character, and its trimmed
last line, so a Lua function folds to something like:

```
function M.get() … end
```

Indentation is kept, and runs of three or more spaces are replaced with
`fill_char`. To fill the rest of the line after the fold text, set the `fold`
item in `fillchars`:

```lua
vim.opt.fillchars:append { fold = " " }
```

## Configuration

Options are read from `vim.g.pleat_opts` the first time `pleat` is required,
so set it before setting `foldtext`. Anything you leave out uses the default.

```lua
vim.g.pleat_opts = {
  -- The character used in place of leading indentation and runs of spaces.
  fill_char = " ",

  -- The character shown between the first and last lines of the fold.
  collapsed_char = "…",

  -- Filetypes whose folds don't show the last line, typically languages
  -- without a closing delimiter.
  foldend_exclude_filetypes = {
    "markdown",
    "python",
    "toml",
    "yaml",
  },
}
```

Setting `foldend_exclude_filetypes` replaces the default list rather than
extending it.
