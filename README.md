# GRIND

Le logiciel de workflow et de rangs pour **beatmakers, artistes et ingés son**.
Tu bosses dans ton logiciel, GRIND compte ton temps, range tes projets et tes exports, et te fait monter de rang.

## ⬇️ Télécharger

👉 **[Dernière version](https://github.com/abyssesprod-tech/grind/releases/latest)** (en bas de la page, dans « Assets »)

| Ton ordi | Fichier à prendre |
|---|---|
| Windows | `GRIND-x.x.x-Windows.zip` |
| Mac M1, M2, M3, M4 (Apple Silicon) | `GRIND-x.x.x-mac-AppleSilicon.zip` |
| Mac Intel (avant 2021) | `GRIND-x.x.x-mac-Intel.zip` |

Pour savoir quel Mac tu as : menu Pomme (en haut à gauche) → À propos de ce Mac → ligne « Puce » (Apple M…) ou « Processeur » (Intel).

## 🪟 Installer sur Windows

1. Extrais le zip (clic droit → Extraire tout).
2. Double-clique sur **GRIND-Windows-Setup.exe**.
3. Si Windows affiche « Windows a protégé votre ordinateur » : **Informations complémentaires** → **Exécuter quand même**.

## 🍎 Installer sur Mac

1. Double-clique sur le zip : tu obtiens un dossier **GRIND x.x.x**.
2. Dans ce dossier, glisse **GRIND** dans le dossier **Applications** (choisis **Remplacer** si tu avais déjà GRIND).
3. Ouvre le fichier **Commandes Terminal.txt** du même dossier, copie les deux lignes, puis colle-les dans le **Terminal** et appuie sur Entrée :

```
xattr -cr /Applications/GRIND.app
codesign --force --deep --sign - /Applications/GRIND.app
```

Sans ça, macOS dit que l'appli est « endommagée » : c'est juste parce qu'elle n'est pas signée par Apple.

## 🔄 Mettre à jour

Télécharge la nouvelle version ici et installe-la par-dessus l'ancienne, comme au-dessus.
**Ta progression et ton compte sont gardés.** Pour voir ta version : Réglages (roue en haut à droite), le numéro est écrit tout en haut.

---

GRIND, fondé par **REKIN**, **Nas** et **MXZ**.
