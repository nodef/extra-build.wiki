Update description, keywords in package.json.

<br>

```bash
ebuild meta [options]

# --metaDescription: enable description update from README.md (true)
# --metaVersion:     enable version update from NPM (true)
# --metaKeywords:    enable keywords update from directory (true)
# --keywordsDir:     directory filenames to be used (src/)
```

```bash
# Update package.json
ebuild meta

# Update package.json (novel!)
ebuild meta --keywordsDir "src"

# Update package.json, but dont touch version
ebuild meta --metaVersion=false
```
