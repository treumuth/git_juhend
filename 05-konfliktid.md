# 5. Peatükk: Konfliktide lahendamine

Konflikt tekib, kui kaks inimest muudavad **sama faili sama rida** erinevalt ja üritavad neid liita (merge). Git ei tea, kumb variant on õige, ja palub sinul otsustada.

## Kuidas konflikt välja näeb?
Kui teed `git pull` või `git merge` ja tekib konflikt, ütleb Git:
> *CONFLICT (content): Merge conflict in fail.txt*
> *Automatic merge failed; fix conflicts and then commit the result.*

## Kuidas lahendada?

1.  **Ava fail**, kus konflikt tekkis (nt VS Code-is).
2.  Näed seal imelikke märke:
    ```text
    <<<<<<< HEAD
    Sinu kohalik muudatus (see, mis sul arvutis oli)
    =======
    Sissetulev muudatus (see, mis tuli GitHubist/teisest harust)
    >>>>>>> branch-nimi
    ```
3.  **Otsusta ja kustuta**.
    *   Vali, kumb koodijupp alles jääb (või säilita mõlemad, või kirjuta midagi uut).
    *   Kustuta ära need markerid (`<<<<<<<`, `=======`, `>>>>>>>`).

    *Näide pärast parandust:*
    ```text
    See koodirida on nüüd ilus ja korras kombineeritud variant.
    ```

4.  **Lõpeta konflikt**:
    ```powershell
    git add fail.txt
    git commit -m "Lahendasin konflikti"
    ```
    Nüüd on konflikt lahendatud ja saad tööga jätkata.

---
[Tagasi sisukorda](README.md) | [Järgmine: Ohutu Undo ->](06-ohutu-undo.md)
