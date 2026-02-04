# 2. Peatükk: Igapäevane töö

Git-i põhitöö koosneb kolmest sammust:
1. **Töö tegemine** (failide muutmine).
2. **Lavastamine (Staging)** (valimine, millised failid salvestusse lähevad).
3. **Salvestamine (Committing)** (ajalukku salvestamine).

## 1. Uue projekti alustamine (`git init`)

Mine kausta, kus tahad oma projekti hoida.
```powershell
# Liigu soovitud kausta (näiteks Documents)
cd Documents/MinuProjekt

# Tee kaustast Git repositoorium
git init
```
Nüüd jälgib Git kõiki faile selles kaustas.

## 2. Hetkeseisu kontroll (`git status`)
See on käsk, mida kasutad **kõige sagedamini**. See näitab, mis failid on muutunud.

```powershell
git status
```
*Punased failid:* Muudetud, aga Git ei ole neid veel "valmis pannud".
*Rohelised failid:* Valmis ("lavastatud") salvestamiseks.

## 3. Failide lisamine (`git add`)
Enne salvestamist pead ütlema Git-ile, millised failid kaasa võtta.

```powershell
# Lisa üks konkreetne fail
git add fail.txt

# VÕI lisa kõik muudetud failid korraga (kõige tavalisem)
git add .
```

## 4. Salvestamine (`git commit`)
Nüüd teeme "foto" hetkeseisust koos sõnumiga. Sõnum peaks kirjeldama, *mida* sa tegid.

```powershell
git commit -m "Lisasin esilehele pealkirja"
```

*   `-m` tähendab *message* (sõnum).
*   Kirjuta sõnum alati selgelt, nt "Parandasin vea sisselogimises", mitte "asdasd".

## 5. Ajaloo vaatamine (`git log`)
Et näha, mis on varem tehtud:

```powershell
git log
```
Vajuta `q`, et logist väljuda.
Kui logi on pikk, kasuta `git log --oneline` lühema vaate jaoks.

---
[Tagasi sisukorda](README.md) | [Järgmine: Harud ja Merge ->](03-harud-ja-merge.md)
