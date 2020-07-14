## Důvod
Výkon, způsob jakým se získavanjí potřebné soubory je výkonově náročný, tudíž se pro to vymyslel jednoduchý cache systém.

## 
cache se ukládá do
wp-content/cache/

generují se 2 soubory
* RequiredFiles
* ClassesConfigable


## Princip
Primitiní cache systém. Pokud soubor s neexistuje, tak ho vygeneruje. Tudíž je potřeba při přidání nebo odebrání smazat cache


## smazaní cache

### gulp
V rootu panda frameworku je připravený jednoduchý gulpfile, který hlídá jestli se přidali nebo odebrali určitý soubory a připadně změny cache smaže.

Spušení gulpu:
```
gulp
```
Nebo jednorázový task:
```
gulp clean
```

### php script
❗❗ Na produkci se nedostaneš do `wp-content/cache/` proto musíš cache promazat přes php script. V rootu je připravený:
```
panda-cache-delete.php
```


### ručně
smazat soubory v `wp-content/cache/`