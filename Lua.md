- <https://www.tutorialspoint.com/lua/lua_debugging.htm>
- <https://www.lua.org/docs.html>

`lsp_debug.lua` helper for nvim-lspconfig:
```lua
local lsp_debug = {}

local file = io.open("my.log", "w")
file:write(os.date().."\n")
file:close()

function lsp_debug.log_msg(msg)
  local file = io.open("my.log", "a")
  file:write(msg.."\n")
  file:close()
end

function lsp_debug.log_stack()
  lsp_debug.log_msg(debug.traceback())
end

function lsp_debug.log_config(config)
  short_config = {}
  if config.capabilities then
    short_config.capabilities = {}
    if config.capabilities.experimental then
      short_config.capabilities.experimental = config.capabilities.experimental
    end
    if config.capabilities.textDocument.completion.contextSupport then
      short_config.capabilities.textDocument = {
        completion = {
          contextSupport = config.capabilities.textDocument.completion.contextSupport
        }
      }
    end
  end
  if config.cmd then
    short_config.cmd = config.cmd
  end
  if config.settings then
    short_config.settings = config.settings
  end
  if config.init_options then
    short_config.init_options = config.init_options
  end
  lsp_debug.log_msg(vim.inspect(short_config))
end

function lsp_debug.tprint(tbl, indent)
  if not indent then indent = 0 end
  for k, v in pairs(tbl) do
    formatting = string.rep("  ", indent) .. k .. ": "
    if type(v) == "table" then
      print(formatting)
      tprint(v, indent+1)
    elseif type(v) == 'boolean' then
      print(formatting .. tostring(v))
    elseif type(v) == 'function' then
      print(formatting .. "function()")
    else
      print(formatting .. v)
    end
  end
end

return lsp_debug
```