# Neovim Plugin Workspace

A centralized repository for developing, testing, and managing custom Neovim plugins. 

## Included Plugins

* **float-runner.nvim**: [Add brief description of what this does]
* **split-pane.nvim**: [Add brief description of what this does]

## Local Testing

To test and develop these plugins locally, you can configure your Neovim package manager to load them directly from this workspace directory rather than fetching them from GitHub.

### Lazy.nvim Example

If you use `lazy.nvim`, you can use the `dir` property to point to your local paths:

```lua
return {
  {
    dir = "~/path/to/nvim-plugins/float-runner.nvim",
    name = "float-runner",
    config = function()
      -- setup here
    end
  },
  {
    dir = "~/path/to/nvim-plugins/split-pane.nvim",
    name = "split-pane",
    config = function()
      -- setup here
    end
  }
}
