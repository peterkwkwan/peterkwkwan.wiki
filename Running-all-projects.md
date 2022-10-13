Steps:
1. Make sure all your projects are in a similar folder structure

```
some_name/
├─ .vscode/
├─ xxx-auth/
├─ xxx-auth-frontend/
├─ xxx-client-api/
├─ xxx-dashboard-frontend/
├─ xxx-db/
├─ xxx-docs/
├─ xxx-service-api/
```

2. Open up VSCode in the root dir (`./xxx` in the above example)
3. Inside `.vscode` folder, make a `tasks.json` and copy & paste the code below
4. Select `Preferences: Open Keyboard Shortcuts` command using Command Palette. This should open up `keybindings.json`

![image](https://user-images.githubusercontent.com/110086842/185060641-768a28ba-0a60-44a0-9b58-907bc81bcab0.png)


5. Inside `keybindings.json`, copy + paste the below settings (you can change the "key" to another shortcut)

6. Use your key binding (e.g. `ctrl+shift+h`) and enjoy!

```
// keybindings.json
[
    {
        "key": "ctrl+shift+h",
        "command": "workbench.action.tasks.runTask",
        "args": "Init Terminals"
    }
]
```
------

```

// tasks.json
{
  "version": "2.0.0",
  "presentation": {
    "panel": "dedicated"
  },
  "tasks": [
    {
      "label": "Init Terminals",

      "dependsOrder": "sequence", // or parallel

      "dependsOn": [
        "OpenNewTerminal",
        "RunInTerminal1",
        "RenameTerminal1",

        "SplitTerminal1",
        "RunInTerminal1b",
        "RenameTerminal1b",

        "OpenNewTerminal",
        "RunInTerminal2a",
        "RenameTerminal2a",

        "SplitTerminal2",
        "RunInTerminal2b",
        "RenameTerminal2b",

        "SplitTerminal2",
        "RunInTerminal2c",
        "RenameTerminal2c",

        "OpenNewTerminal",
        "RunInTerminal3",
        "RenameTerminal3",

        "SplitTerminal3",
        "RunInTerminal3b",
        "RenameTerminal3b",
      ],
      "runOptions": { "runOn": "default" } // or trigger with keybinding
    },
    {
      "label": "OpenNewTerminal",
      "command": "${command:workbench.action.terminal.new}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "RunInTerminal1",
      "command": "${input:runTerminal1}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "RenameTerminal1",
      "command": "${input:renameTerminal1}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "SplitTerminal1",
      "command": "${command:workbench.action.terminal.split}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "RunInTerminal1b",
      "command": "${input:runTerminal1b}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "RenameTerminal1b",
      "command": "${input:renameTerminal1b}",
      "type": "shell",
      "problemMatcher": []
    },
    // ------------------------------------------------------------------
    {
      "label": "RunInTerminal2a",
      "command": "${input:runTerminal2a}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "RenameTerminal2a",
      "command": "${input:renameTerminal2a}",
      "type": "shell",
      "problemMatcher": []
    },
    // ------------------------------------------------------------------
    {
      "label": "SplitTerminal2",
      "command": "${command:workbench.action.terminal.split}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "RunInTerminal2b",
      "command": "${input:runTerminal2b}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "RenameTerminal2b",
      "command": "${input:renameTerminal2b}",
      "type": "shell",
      "problemMatcher": []
    },
    // ------------------------------------------------------------------
    {
      "label": "RunInTerminal2c",
      "command": "${input:runTerminal2c}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "RenameTerminal2c",
      "command": "${input:renameTerminal2c}",
      "type": "shell",
      "problemMatcher": []
    },
    // ------------------------------------------------------------------
    {
      "label": "RunInTerminal3",
      "command": "${input:runTerminal3}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "RenameTerminal3",
      "command": "${input:renameTerminal3}",
      "type": "shell",
      "problemMatcher": []
    },
    // ------------------------------------------------------------------
    {
      "label": "SplitTerminal3",
      "command": "${command:workbench.action.terminal.split}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "RunInTerminal3b",
      "command": "${input:runTerminal3b}",
      "type": "shell",
      "problemMatcher": []
    },
    {
      "label": "RenameTerminal3b",
      "command": "${input:renameTerminal3b}",
      "type": "shell",
      "problemMatcher": []
    },
    // ------------------------------------------------------------------
  ],
  "inputs": [
    {
      "id": "openTerminal1",
      "type": "command",
      "command": "workbench.action.terminal.new"
    },
    {
      "id": "runTerminal1",
      "type": "command",
      "command": "workbench.action.terminal.sendSequence",
      "args": {
        "text": "cd xxx-dashboard-frontend\u000D npm run start:local \u000D"
      }
    },
    {
      "id": "renameTerminal1",
      "type": "command",
      "command": "workbench.action.terminal.renameWithArg",
      "args": {
        "name": "dashboard"
      }
    },
    {
      "id": "runTerminal1b",
      "type": "command",
      "command": "workbench.action.terminal.sendSequence",
      "args": {
        "text": "cd xxx-auth-frontend\u000D npm run start:local \u000D"
      }
    },
    {
      "id": "renameTerminal1b",
      "type": "command",
      "command": "workbench.action.terminal.renameWithArg",
      "args": {
        "name": "auth-fe"
      }
    },

    {
      "id": "openTerminal2",
      "type": "command",
      "command": "workbench.action.terminal.new"
    },
    {
      "id": "runTerminal2a",
      "type": "command",
      "command": "workbench.action.terminal.sendSequence",
      "args": {
        "text": "cd xxx-auth\u000D npm run start:local \u000D"
      }
    },
    {
      "id": "renameTerminal2a",
      "type": "command",
      "command": "workbench.action.terminal.renameWithArg",
      "args": {
        "name": "auth"
      }
    },
    {
      "id": "runTerminal2b",
      "type": "command",
      "command": "workbench.action.terminal.sendSequence",
      "args": {
        "text": "cd xxx-client-api\u000D npm run start:local \u000D"
      }
    },
    {
      "id": "renameTerminal2b",
      "type": "command",
      "command": "workbench.action.terminal.renameWithArg",
      "args": {
        "name": "client-api"
      }
    },
    {
      "id": "runTerminal2c",
      "type": "command",
      "command": "workbench.action.terminal.sendSequence",
      "args": {
        "text": "cd xxx-service-api\u000D npm run start:local \u000D"
      }
    },
    {
      "id": "renameTerminal2c",
      "type": "command",
      "command": "workbench.action.terminal.renameWithArg",
      "args": {
        "name": "service-api"
      }
    },
    {
      "id": "runTerminal3",
      "type": "command",
      "command": "workbench.action.terminal.sendSequence",
      "args": {
        "text": "cd xxx-db\u000D docker-compose up \u000D"
      }
    },
    {
      "id": "renameTerminal3",
      "type": "command",
      "command": "workbench.action.terminal.renameWithArg",
      "args": {
        "name": "db"
      }
    },
    {
      "id": "runTerminal3b",
      "type": "command",
      "command": "workbench.action.terminal.sendSequence",
      "args": {
        "text": "cd xxx-db\u000D npm run studio:local \u000D"
      }
    },
    {
      "id": "renameTerminal3b",
      "type": "command",
      "command": "workbench.action.terminal.renameWithArg",
      "args": {
        "name": "db"
      }
    },
  ],
}
```