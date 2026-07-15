# Mila — Glamping A-frame kućica na Zlatiboru

Statični sajt za glamping kućicu „Mila" na Zlatiboru. Dve stranice: početna i utisci gostiju.

## Sadržaj

```
site/
├── index.html        # početna stranica
├── utisci.html       # recenzije gostiju
├── images/           # fotografije (ovde ubaci svoje slike)
└── README.md
```

## Fotografije

Ubaci svoje slike u folder `images/` sa TAČNO ovim imenima (JPG). Sajt ih automatski učitava:

| Fajl                     | Gde se prikazuje                    |
|--------------------------|-------------------------------------|
| `images/hero.jpg`        | Velika slika na vrhu početne        |
| `images/enterijer.jpg`   | Sekcija „Priča o kućici"            |
| `images/galerija-1.jpg`  | Galerija — velika slika levo        |
| `images/galerija-2.jpg`  | Galerija — gornja desna             |
| `images/galerija-3.jpg`  | Galerija — treća slika              |
| `images/kupatilo.jpg`    | Galerija — kupatilo                 |

Preporuka: vodoravne (landscape) slike, širine bar 1600px, optimizovane za web (< 500 KB po slici).

## Objava na GitHub Pages

1. Napravi novi repozitorijum na GitHub-u.
2. Ubaci sve iz foldera `site/` u koren repozitorijuma (index.html mora biti u korenu).
3. Idi na **Settings → Pages**.
4. Pod **Source** izaberi **Deploy from a branch**, granu `main` i folder `/ (root)`, pa **Save**.
5. Za par minuta sajt je dostupan na `https://<korisnicko-ime>.github.io/<repo>/`.

## Izmene teksta

Sav tekst (opis, cene, sadržaji, FAQ, recenzije) je direktno u `index.html` i `utisci.html` — otvori u bilo kom editoru i izmeni.

Ne zaboravi da zameniš placeholder kontakt: **+381 6X XXX XXX** i **@mila.zlatibor**, kao i linkove za rezervaciju (`https://airbnb.com`, `https://booking.com`).
