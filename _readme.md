Update header, index, and links in README.

<br>

```bash
ebuild readme [options]

# --readme:          set readme path (README.md)
# --readmeHeader:    set header update (false/light/heavy) (heavy)
# --readmeIndex:     enable index update (true)
# --readmeLinks:     enable links update (true)
# --readmeAsciinema: enable asciinema for example (true)
# --asciinema:       enable asciinema, global (true)
```

```bash
# Update README
ebuild readme

# Update README, but dont need asciinema
ebuild readme --readmeAsciinema=false
```

<br>
<br>


## References

- [Asciinema](https://asciinema.org)
