# 3. Peatükk: Harud (Branches) ja liitmine

Harud (Branches) on nagu paralleeluniversumid. Sa saad teha uue haru, et katsetada uut funktsiooni. Kui midagi läheb katki, on sinu põhiline kood (`main` haru) endiselt terve.

## 1. Uue haru loomine
Tavaliselt oled sa harus nimega `main` või `master`. Teeme uue haru nimega "uus-funktsioon".

```powershell
# Loo uus haru ja mine sinna kohe sisse (switch -c = create)
git switch -c uus-funktsioon
```
*(Vanasti kasutati `git checkout -b uus-funktsioon`, mis töötab ka, aga `switch` on moodsam).*

> **PROBLEEM?** Kui saad veateate `git: 'switch' is not a git command`, on sul **liiga vana Git** (vanem kui 2.23, mis tuli välja 2019).
> *   **Lahendus 1 (Soovitatav):** Uuenda Git-i (vaata 1. peatükki).
> *   **Lahendus 2:** Kasuta vana käsku `git checkout -b uus-funktsioon` (loomiseks) ja `git checkout main` (liikumiseks).

Nüüd kõik failid, mida muudad ja commitid, jäävad ainult sellesse harusse.

## 2. Harude vahel liikumine
Tagasi põhiversiooni juurde:

```powershell
git switch main
```
Vaata, kuidas failid sinu kaustas muutuvad tagasi selliseks, nagu nad olid enne uue haru tegemist!

Mine tagasi uude harusse:
```powershell
git switch uus-funktsioon
```

## 3. Harude liitmine (Merge)
Oletame, et lõpetasid töö harus `uus-funktsioon` ja tahad muudatused tuua `main` harusse.

1.  Mine vastuvõtvasse harusse (tavaliselt main):
    ```powershell
    git switch main
    ```
2.  Liida teine haru siia:
    ```powershell
    git merge uus-funktsioon
    ```

Nüüd on muudatused ka peamises koodis olemas.

## 4. Haru kustutamine
Kui haru on liidetud ja seda pole enam vaja:
```powershell
git branch -d uus-funktsioon
```

---
[Tagasi sisukorda](README.md) | [Järgmine: GitHub ja koostöö ->](04-github-ja-koostoo.md)
