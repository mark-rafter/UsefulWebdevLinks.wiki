# settings.json
```yaml
{
    "telemetry.enableCrashReporter": false,
    "telemetry.enableTelemetry": false,
    "workbench.sideBar.location": "right",
    "editor.formatOnSave": true,
    "emmet.includeLanguages": {
        "razor": "html"
    },
    "files.associations": {
        "*.cshtml": "html"
    },
    "editor.tokenColorCustomizations": {
        "[Default Dark+]": {
            "textMateRules": [
                {
                    "scope": "entity.name.type.interface.cs",
                    "settings": {
                        "foreground": "#b8d7a3"
                    }
                },
                {
                    "scope": "storage.type.interface.cs",
                    "settings": {
                        "foreground": "#b8d7a3"
                    }
                }
            ]
        }
    },
    "workbench.iconTheme": "vscode-icons",
    "editor.suggestSelection": "first",
    "vsintellicode.modify.editor.suggestSelection": "automaticallyOverrodeDefaultValue",
    "editor.accessibilityPageSize": 5
}
```

# Add C# interface syntax highlighting

### Edit "C:\Program Files\Microsoft VS Code\resources\app\extensions\csharp\syntaxes\csharp.tmLanguage.json"

Find:
`{"name":"storage.type.cs","match":"@?[_[:alpha:]][_[:alnum:]]*"}`

Replace:
`{"name":"storage.type.interface.cs","match":"@?[I][[:upper:]][_[:alpha:]][_[:alnum:]]*"},{"name":"storage.type.cs","match":"@?[_[:alpha:]][_[:alnum:]]*"}`