# HoriAtti269.github.io

Ez a repó a **Családi bevásárló** app ([horiatti269.github.io/bevasarlo](https://horiatti269.github.io/bevasarlo/)) Google-belépéséhez kell.

A `__/auth/` és `__/firebase/` mappában a Firebase belépési segédfájljai vannak, a saját domainünkről kiszolgálva.
Így a főképernyőhöz adott iPhone-appban is működik a belépés.

- A fájlokat a **Firebase segédfájlok** nevű GitHub Action tölti le, és hetente frissíti. Kézzel ne módosítsd őket.
- A `.nojekyll` fájl kell, különben a GitHub Pages nem adja ki a `__` kezdetű mappákat. Ne töröld.
- Leírás: https://firebase.google.com/docs/auth/web/redirect-best-practices (Option 4)
