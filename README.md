# Franks Piano Chaos School

Pianoträning för iPad med en robot som lärare. Ren HTML, inget byggsteg.

## Testa på datorn

    cd ~/code/franks-piano-chaos-school
    python3 -m http.server 8000

Öppna http://localhost:8000. Avsluta med Ctrl+C.

## Lägga den på iPaden

Mikrofonen på iPad kräver en adress som börjar med `https`. Därför räcker det
inte att öppna datorns lokala adress från iPaden.

1. Lägg upp mappen i ett GitHub-repo och slå på Pages:
   Settings > Pages > Deploy from a branch > main > / (root).
   Med ett gratiskonto måste repot vara publikt.
2. Öppna adressen i Safari på iPaden.
3. Tryck på Dela och sedan Lägg till på hemskärmen.
4. Starta appen från ikonen. Välj notfil och mp3 där, inte i Safari.

Lägg inte notfilen eller mp3:an i mappen. Då skulle de också hamna på webben.

## Filer

- `index.html`: hela appen
- `sw.js`: gör att appen fungerar utan internet. Höj `v1` om du byter namn på filer.
- `manifest.webmanifest`, `icon-*.png`: namn och ikon på hemskärmen
- `chakra-petch-*.woff2`: typsnittet (licens i `FONT-LICENSE.txt`)

Resultat, låtar och ljudfiler sparas bara på den enhet där appen används.
