# 6. Peatükk: Ohutu "Undo" (Vigade parandus)

Kõik teevad vigu. Siin on paar ohutut viisi, kuidas asju tagasi võtta.

## 1. Muutsin faili, aga tahan muudatusest loobuda (`git restore`)
Oled faili muutnud, pole veel `add` teinud, aga said aru, et see oli halb mõte ja tahad vana seisu tagasi.

```powershell
git restore fail.txt
```
Fail on nüüd tagasi selline, nagu viimase commiti ajal.

## 2. Tegin `git add`, aga ei taha veel commitida
Lisasid faili kogemata "lavale" (Staging area), aga tahad seda sealt maha võtta (ilma faili sisu kaotamata).

```powershell
git restore --staged fail.txt
```

## 3. Viimane commit läks valesti (`--amend`)
Tegid commiti, aga unustasid ühe faili lisada või kirjutasid sõnumisse kirjavea.

1.  Tee oma parandused failides ja lisa need (`git add .`).
2.  Käivita:
    ```powershell
    git commit --amend -m "Uus ja parandatud sõnum"
    ```
See asendab sinu eelmise commiti uuega. Ajalugu jääb puhtaks.
*NB! Ära tee seda, kui oled commiti juba GitHubi saatnud (pushinud)!*

## 4. Tahan minna ajas tagasi
Kui tahad lihtsalt vaadata vana seisu (nagu ajamasinaga), aga mitte ajalugu muuta:
1.  Leia vana commiti kood (räsi) käsuga `git log` (nt `a1b2c3d`).
2.  Mine sinna:
    ```powershell
    git checkout a1b2c3d
    ```
    Nüüd oled "detached HEAD" seisundis (ainult vaatamine).
3.  Tagasi oleviku juurde saamiseks:
    ```powershell
    git switch main
    ```

---
[Tagasi sisukorda](README.md) | [Järgmine: Graafilised liidesed ->](07-graafilised-liidesed.md)
