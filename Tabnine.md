If there are multiple version of TabNine installed under ~/.TabNine, it will break lsp-bridge auto completion with follow error 

```
tabnine-bridge-start-process: Symbol’s value as variable is void: it
```

Solution: delete old version of TabNine binary and only keep one version