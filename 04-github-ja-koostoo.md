# 4. Peatükk: GitHub ja koostöö

Siiani oleme tegutsenud ainult sinu arvutis. Nüüd ühendame selle internetiga (GitHub).

## 1. Projekti allalaadimine (`git clone`)
Kui tahad alustada projektiga, mis on juba GitHubis olemas:
1.  Võta GitHubist projekti "HTTPS" link (roheline Code nupp).
2.  Kirjuta terminali:
    ```powershell
    git clone https://github.com/kasutaja/repo-nimi.git
    ```
See käsk laeb alla kogu projekti ja loob kausta.

## 2. Olemasoleva projekti ühendamine GitHubiga
Kui sul on arvutis projekt ja tahad selle üles laadida:
1.  Loo GitHubis uus tühi repositoorium (**New Repository**).
2.  Järgi GitHubi pakutud juhendit "…or push an existing repository from the command line":
    ```powershell
    git remote add origin https://github.com/SinuNimi/RepoNimi.git
    git branch -M main
    git push -u origin main
    ```

## 3. Muudatuste üles laadimine (`git push`)
Kui oled oma arvutis teinud `git commit`, siis need on ikka veel ainult sinu arvutis.

```powershell
git push
```
See saadab commitid pilve. (Esimest korda võib Windows küsida parooli või sisselogimist – logi sisse ja edaspidi jäetakse see meelde).

## 4. Muudatuste allatõmbamine (`git pull`)
Kui sinu tiimikaaslane (või sina teisest arvutist) on saatnud midagi GitHubi, pead sa selle alla tõmbama.

```powershell
git pull
```
See toob uuendused ja liidab need sinu praeguse koodiga.

## 5. Pull Request (PR)
Tiimitöös ei saadeta (ei "pushita") muudatusi tavaliselt otse `main` harusse.
1.  Tee oma töö eraldi harus (`git switch -c minu-haru`).
2.  Tee commitid ja pushi see haru üles: `git push origin minu-haru`.
3.  Mine GitHubi lehele. Seal näed nuppu **"Compare & pull request"**.
4.  Kirjelda, mida tegid, ja loo PR.
5.  Nüüd saavad teised su koodi üle vaadata ja vajutada **Merge**.

---
[Tagasi sisukorda](README.md) | [Järgmine: Konfliktide lahendamine ->](05-konfliktid.md)
