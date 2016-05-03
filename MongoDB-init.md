# MongoDB init

## Instalace & konfigurace

Viz https://docs.mongodb.org/manual/installation/#mongodb-community-edition a postupuj podle návodu pro svůj OS, použij výchozí konfiguraci a podle instrukcí databázi spusť a zkontroluj, že běží.

## Import "schématu"

Pro vytvoření kolekcí s indexy použij nástroj `mongorestore`. Nejdřív rozbal soubor `data/annotator.tar.gz` z repozitáře a pak ho importuj:

```bash
$ mongorestore --db=annotator annotator/
```

Pokud ti Mongo neběží s výchozím nastavením, viz `mongorestore --help` pro možnosti připojení.

Že se kolekce správně vytvořily můžeš ověřit přes (v mongo konzoli):

```
> use annotator
switched to db annotator

> db.getCollectionNames()
[ "activePackages", "packages", "types", "users", "votes", "words" ]
```