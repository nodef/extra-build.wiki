Publish JSDoc on gh-pages branch.

<br>

```bash
ebuild jsdoc [options]

# --source:    set source path (src/index.ts)
# --typedoc.*: typedoc options
```

```bash
# Publish JSDoc
ebuild jsdoc

# Publish JSDoc, with a different name
ebuild jsdoc --typedoc.name "deviant-package"
```

<br>
<br>


## References

- [Typedoc, NPM](https://www.npmjs.com/package/typedoc)
- [Creating a clean gh-pages branch](https://gist.github.com/ramnathv/2227408)
