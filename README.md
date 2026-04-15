# Wariant Git + pelne IndexNow

Ten katalog jest przygotowany do wrzucenia do repozytorium Git i podpiecia bezposrednio pod Netlify.

## Co zawiera

- `index.html` i katalog `assets/` jako gotowa statyczna strona
- `netlify.toml` z ustawieniem `publish = "."`
- lokalny plugin `plugins/netlify-plugin-indexnow/`
- plik klucza IndexNow `6f2dc5b7-44c7-4b17-8e4d-2ad4d4a3f2bd.txt` publikowany w root strony

## Jak wdrozyc

1. Umiesc zawartosc tego katalogu w repozytorium Git.
2. Podlacz repozytorium w Netlify jako nowy projekt albo zaktualizuj istniejacy.
3. Przy imporcie projektu Netlify odczyta ustawienia z `netlify.toml`.
4. Produkcyjny deploy opublikuje strone i po udanym wdrozeniu wysle zgloszenie IndexNow.

## Jak to dziala

- IndexNow uruchamia sie tylko dla `context.production`, wiec nie zglasza preview deployow ani branch deployow.
- Obecnie zglaszana jest strona glowna `/`.
- Aby zglaszac dodatkowe adresy, dopisz je w tablicy `urls` w `netlify.toml`, na przyklad:

```toml
urls = ["/", "/kontakt", "/oferta"]
```

## Gdy zmieni sie domena

Jesli domena strony bedzie inna niz `https://arturszczepanski.pl`, zaktualizuj:

- `site_url` w `netlify.toml`
- `canonical`, `og:url` i podobne adresy w `index.html`
