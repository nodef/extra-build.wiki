Update Wiki from code.

<br>

```bash
ebuild wiki [options]

# --wikiDir:         set wiki directory (wiki/)
# --sourceDir:       set source directory (src/)
# --wikiHeader:      set header update (false/light/heavy) (light)
# --wikiDescription: enable description update from code (true)
# --wikiDescriptionSymbol: use short or full symbol (short)
# --wikiDefinition:  enable definition update from code (true)
# --wikiExample:     enable example update from code (true)
# --wikiLinks:       enable links update (true)
# --wikiAsciinema:   enable asciinema for example (true)
# --asciinema:       enable asciinema, global (true)
```

```bash
# Update wiki
ebuild wiki

# Update wiki, but dont touch definition or example
ebuild wiki --wikiDefinition=false --wikiExample=false
```

<br>
<br>


## References

- [GitHub Wiki](https://docs.github.com/en/github/building-a-strong-community/about-wikis)
