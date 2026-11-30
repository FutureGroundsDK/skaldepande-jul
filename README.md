# Skaldepandes julekalender 2026

- `index.html`: kalender med datolås efter dansk tid.
- `test.html`: kontrolversion uden datolås, uden link fra forsiden. Teståbninger gemmes ikke.
- `laager.js`: redigér titel, tekst og animation for hver dato i VS Code. Behold alle 24 datoer.
- `kalender.js`: illustrationer og kalenderlogik.

## Publicering
Upload filerne til et separat offentligt repository. Under Settings → Pages vælg Deploy from a branch, main, / (root), Save.

## Redigering
Ret laager.js, gem, commit og push. Begge sider benytter samme fil. Brug en almindelig browser og genindlæs efter publicering.

## Adgang
GitHub Pages er offentlig: test.html er ikke adgangskodebeskyttet. Datolåsen anvender enhedens ur. Brug evt. test.html kun lokalt, og undlad at uploade den, hvis du ikke vil have en offentlig testside.
