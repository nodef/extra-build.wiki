Generate main javascript file.

<br>

```bash
ebuild main [options]

# --cleanup:  cleanup after build complete? (true)
# --source:   set source path (src/index.ts)
# --outEs:    set output module JS file (index.mjs)
# --outJs:    set output common JS file (index.js)
# --outDts:   set output declaration file (index.d.ts)
# --tsc.*:    typescript compiler options
# --rollup.*: rollup options
# --dts.*:    dts-bundle-generator options
# --jsdocWiki:           add wiki link to JSDocs (true)
# --jsdocExample:        add example to JSDocs from wiki (true)
# --jsdocExampleRequire: keep require in examples for JSDocs (false)
# --jsdocExampleSymbol:  keep symbol in examples for JSDocs (false)
```

```bash
# Generate main javascript file
ebuild main
```

<br>
<br>


## References

- [TypeScript, NPM](https://www.npmjs.com/package/typescript)
- [Rollup, NPM](https://www.npmjs.com/package/rollup)
- [DTS Bundle Generator, NPM](https://www.npmjs.com/package/dts-bundle-generator)
