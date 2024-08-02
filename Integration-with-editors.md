C3-LSP can be used with any editor that supports integration with a Langauge Server.

## Visual Studio Code

There are two extensions that allow integration with C3-LSP:

- **C3 LSP Client extension.**  
  Always synchronized with last version of C3-LSP. Whenever a new option is added to the server, this extension is updated to support and be able to configure it.  
  Available as `.vsix` file in releases page: https://github.com/pherrymason/c3-lsp/releases
  
  **Notes**:
  - You need to install C3-lsp binary by yourself.
  - Not available (yet) in the VSCode marketplace.  
  - Does not include C3 syntax highlighting.

- **C3 extension** https://marketplace.visualstudio.com/items?itemName=tonios2.c3-vscode  
  Includes the C3-lsp binary already, but **might not be the last version**.
  **Notes**: 
  - Includes C3 syntax highlighting + integration with the LSP. 

A way to use the last version of C3-lsp while keeping syntax highlighting could be installing both extensions, disabling c3-lsp in **C3 extension** and enabling it in **C3 LSP Client extension**.  
This way you use can use the specific lsp version you want 