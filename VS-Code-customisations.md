# Extensions
See [VSCodeExtensionRecommendations](https://gist.github.com/mark-rafter/483e8f6fac8908dc66e1a334cdf080c1)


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
                    "scope": [
                        "entity.name.type.interface.cs",
                        "storage.type.interface.cs",
                    ],
                    "settings": {
                        "foreground": "#b8d7a3"
                    }
                },
                {
                    "scope": [
                        "entity.name.type.type-parameter.cs",
                        "storage.type.type-parameter.cs",
                    ],
                    "settings": {
                        "foreground": "#f0c982"
                    }
                },
                ,
                {
                    "scope": [
                        "entity.name.type.namespace.cs",
                        "entity.name.variable.field.cs",
                        "variable.other.object.property.cs"
                    ],
                    "settings": {
                        "foreground": "#dbdbdb"
                    }
                },
                {
                    "scope": "comment",
                    "settings": {
                        "fontStyle": "italic"
                    },
                },
            ]
        }
    },
    "workbench.iconTheme": "vscode-icons",
    "editor.suggestSelection": "first",
    "vsintellicode.modify.editor.suggestSelection": "automaticallyOverrodeDefaultValue",
    "editor.accessibilityPageSize": 5,
    "vsicons.dontShowNewVersionMessage": true
}
```

# Add C# interface and generic type syntax highlighting

### Edit "C:\Program Files\Microsoft VS Code\resources\app\extensions\csharp\syntaxes\csharp.tmLanguage.json"

Find:
`{"name":"storage.type.cs","match":"@?[_[:alpha:]][_[:alnum:]]*"}`

Replace:
```
{"name":"storage.type.interface.cs","match":"@?[I][[:upper:]][_[:alpha:]][_[:alnum:]]*"},
{"name":"storage.type.type-parameter.cs","match":"@?[T][[:upper:]][_[:alpha:]][_[:alnum:]]*"},{"name":"storage.type.cs","match":"@?[_[:alpha:]][_[:alnum:]]*"}
```