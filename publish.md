Publish package to NPM.

<br>

```bash
ebuild publish [options]

# --publishMin:    enable publish of minified package (true)
# --publishBranch: enable publish per function package (true)
# --name:          set package name
# --symbol:        set symbol name used in wiki
# --standalone:    set global variable name for min package
```

```bash
# Publish package
ebuild publish

# Publish package, with a different global
ebuild publish --standalone "deviant"
```

<br>
<br>


## References

- [Browserify, NPM](https://www.npmjs.com/package/browserify)
- [Uglify ES, NPM](https://www.npmjs.com/package/uglify-es)
