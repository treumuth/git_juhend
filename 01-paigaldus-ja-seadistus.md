# 1. Peatükk: Paigaldus ja seadistus

Enne tööle hakkamist peame veenduma, et Git on arvutis olemas ja teab, kes sa oled.

## 1. Giti paigaldamine Windows 11-le

1.  Mine lehele [git-scm.com/download/win](https://git-scm.com/download/win).
2.  Lae alla **"64-bit Git for Windows Setup"**.
3.  Käivita installer. 
    *   **NB!** Installeri aknad võivad tunduda keerulised. Algajale sobivad **vaikeseaded (Next, Next...)**. 
    *   Kui küsitakse vaikimisi tekstiredaktorit (*default editor*), soovitame valida **Visual Studio Code**, kui see on sul juba olemas.

## 2. Kontrolli paigaldust

Ava oma terminal (PowerShell või Command Prompt) ja kirjuta:

```powershell
git --version
```

Kui näed vastust, mis sarnaneb `git version 2.xx.x.windows.1`, on kõik korras.

## 3. Sinu identiteedi seadistamine (Kohustuslik)

Iga Git-i salvestus (commit) peab teadma, kes selle tegi. Määra oma nimi ja e-posti aadress (see peaks ideaalis ühtima sinu GitHubi kontoga).

Kirjuta terminali järgmised käsud (asenda jutumärkides olev info enda omaga):

```powershell
git config --global user.name "Sinu Nimi"
git config --global user.email "sinu.email@naide.ee"
```

### Seadistuse kontrollimine
Et näha, kas info sai õigesti kirja:

```powershell
git config --list
```

---
[Tagasi sisukorda](README.md) | [Järgmine: Igapäevane töö ->](02-igapaevane-too.md)
