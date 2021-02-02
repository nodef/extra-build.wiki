Publish package to NPM, GitHub.

<br>

```bash
ebuild publish [options]

# --publishMin:    enable publish of minified package (true)
# --publishBranch: enable publish per function package (true)
# --publishGithub: enable publish to GitHub packages (true)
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
- [Configuring npm for use with GitHub Packages](https://docs.github.com/en/packages/guides/configuring-npm-for-use-with-github-packages)
