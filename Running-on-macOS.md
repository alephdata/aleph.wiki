
### Compiling PyICU (for Transliteration)

```bash
brew install icu4c --upgrade
 CFLAGS=-I/usr/local/opt/icu4c/include LDFLAGS=-L/usr/local/opt/icu4c/lib PATH=$PATH:/usr/local/opt/icu4c/bin pip install pyicu
```