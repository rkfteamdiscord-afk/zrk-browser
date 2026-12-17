<div align="center">

# Ȥrk

### Le navigateur cosmique, ultra léger, fait pour toi.

**Windows 10 / 11 · installeur de 6,5 Mo · moteur Chromium (WebView2) · écrit en Rust**

### [⬇️ Télécharger Ȥrk pour Windows](download/Zrk-Setup-0.1.0.exe?raw=true)

<sub>Version 0.1.0 · gratuit · sans compte · par <a href="https://varhex.com">Ȥrk Team</a></sub>

<br />

<img src="images/accueil.jpg" alt="La page d'accueil de Ȥrk : ciel cosmique animé, planètes, île dynamique qui affiche la musique en cours" width="100%" />

<sub>Aperçu de l'interface (données d'exemple)</sub>

</div>

---

## Ce qui change par rapport aux autres navigateurs

| | **Ȥrk** | Chrome | Edge | Opera GX | Brave |
|---|:---:|:---:|:---:|:---:|:---:|
| Installeur léger : utilise le moteur déjà présent dans Windows | ✅ 6,5 Mo | ❌ | intégré à Windows | ❌ | ❌ |
| Bloqueur de pubs et de traqueurs intégré | ✅ | ❌ | ❌ | ✅ | ✅ |
| **Île dynamique** (musique, téléchargements, minuteur, caméra/micro) | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Partage entre appareils sans compte ni cloud** | ✅ Ȥrk Drop | compte Google | compte Microsoft | via Opera | ❌ |
| Fond animé (planètes, étoiles filantes) et sons | ✅ | ❌ | ❌ | ✅ | ❌ |

<sub>Comparaison des versions standard, sans extensions, à notre connaissance en décembre 2026.</sub>

**Compatible avec tous tes sites** : Ȥrk affiche les pages avec WebView2, le moteur Chromium
de Microsoft Edge. YouTube, Netflix, Discord, Twitch, Google Docs, les jeux web… tout ce qui
marche dans Chrome ou Edge marche dans Ȥrk. Ȥrk n'embarque pas une deuxième copie de Chromium :
c'est pour ça que l'installeur ne pèse que quelques mégaoctets.

---

## Les fonctions

### 🏝️ Île dynamique
Comme sur l'iPhone : une petite pilule en haut de la fenêtre affiche la musique qui joue dans
n'importe quel onglet (pause, suivant, précédent), les téléchargements, un minuteur, et allume
un point quand un site utilise ta caméra ou ton micro. Couleur, taille et position se règlent.

### 📡 Ȥrk Drop : partage instantané, chiffré, sans compte
Envoie des fichiers, du texte ou un lien à un autre ordinateur qui a Ȥrk, sur le même réseau.
Pas de QR code, pas de compte, pas de cloud : les appareils autour apparaissent comme des
planètes sur un radar, tu glisses, l'autre reçoit une notification et accepte.
Chiffré de bout en bout (Noise, ChaCha20-Poly1305), avec un code à 6 chiffres pour vérifier.

<img src="images/zrk-drop.jpg" alt="Ȥrk Drop : le radar cosmique des appareils autour de soi" width="100%" />

### ⚡ Actions rapides dans la barre d'adresse
Tape « zen », « capture », « mots de passe »… ou juste `>` pour voir toutes les actions de Ȥrk,
directement depuis la barre d'adresse, sans menus.

<img src="images/actions.jpg" alt="Les actions de Ȥrk dans la barre d'adresse" width="100%" />

### 📖 Mode lecture avec voix
`F9` ou `Ctrl+Alt+R` : le texte de la page seul, en grand, sans pubs ni menus. Le bouton
« Écouter » te le lit à voix haute, paragraphe par paragraphe.

<img src="images/lecture.jpg" alt="Le mode lecture de Ȥrk" width="100%" />

### Et aussi
- **Écran partagé** : deux onglets côte à côte, avec une barre à glisser pour régler la largeur.
- **Mode zen** (`Ctrl+Maj+F`) : toutes les barres disparaissent, la page prend tout l'écran.
- **Capture d'écran** (`Ctrl+Maj+S`) : sélectionne une zone, copie-la ou enregistre-la.
- **Gestes de la souris** : clic droit maintenu ← précédent, → suivant, ↓ nouvel onglet,
  ↑↓ recharger, ↓→ fermer l'onglet.
- **Sons cosmiques** : petits sons quand tu ouvres ou fermes un onglet (désactivables).
- **Vidéos en plein écran** : la vidéo prend vraiment toute la fenêtre.
- **Import en un clic** depuis Chrome, Edge, Opera GX, Brave, Vivaldi et Firefox (favoris et
  onglets ouverts), et import des mots de passe (fichier CSV exporté par ton navigateur).
- **Gestionnaire de mots de passe chiffré** : Ȥrk propose de les enregistrer et les remplit d'un clic.
- **Assistant IA** (`Ctrl+Maj+A`) qui lit la page pour te répondre : gratuit sans clé, 100 % local
  avec Ollama, ou avec ta clé Groq, OpenAI ou Anthropic.
- **Onglets en veille** : les onglets que tu n'utilises pas libèrent leur mémoire tout seuls.
- **Personnalisation totale** : 10 thèmes (Verre liquide, Cosmos, Néon, Matrix…), couleurs, fond
  d'écran image ou vidéo, onglets en haut ou sur le côté, mods par site, et un code `ZRK1:` pour
  partager ton setup.
- **Extensions Chrome** depuis le Chrome Web Store.
- **En français et en anglais**, au choix.

---

## Installer Ȥrk sur Windows

<img src="images/installateur.jpg" alt="L'installeur cosmique de Ȥrk" width="100%" />

1. **Télécharge** [`Zrk-Setup-0.1.0.exe`](download/Zrk-Setup-0.1.0.exe?raw=true) (6,5 Mo).
2. **Double-clique** sur le fichier téléchargé.
3. Si Windows affiche **« Windows a protégé votre ordinateur »** : clique sur
   **« Informations complémentaires »** puis **« Exécuter quand même »**.
   (L'installeur n'a pas encore de certificat de signature payant ; c'est normal pour un
   nouveau logiciel.)
4. Clique sur **« Installer Ȥrk »**. Pas besoin des droits administrateur : Ȥrk s'installe pour
   toi seul, en quelques secondes, puis s'ouvre.
5. Au premier lancement, Ȥrk te propose de devenir ton navigateur par défaut et d'importer tes
   favoris et onglets depuis ton ancien navigateur.

**Configuration** : Windows 10 ou 11, 64 bits. Ȥrk utilise Microsoft Edge WebView2, déjà présent
sur Windows 11 et sur les Windows 10 à jour ; s'il manque, l'installeur le télécharge tout seul.

**Ȥrk Drop** : la première fois, Windows demande d'autoriser Ȥrk sur le réseau. Accepte pour les
réseaux privés, sinon les autres appareils ne te verront pas.

**Désinstaller** : Paramètres Windows → Applications → Ȥrk → Désinstaller.

---

## Raccourcis clavier

| Action | Raccourci |
|---|---|
| Nouvel onglet / fermer l'onglet | `Ctrl+T` / `Ctrl+W` |
| Rouvrir l'onglet fermé | `Ctrl+Maj+T` |
| Fenêtre privée | `Ctrl+Maj+N` |
| Barre d'adresse et actions rapides | `Ctrl+L` ou `Ctrl+K` (puis `>`) |
| Mode lecture | `F9` ou `Ctrl+Alt+R` |
| Mode zen | `Ctrl+Maj+F` |
| Capture d'écran | `Ctrl+Maj+S` |
| Assistant IA | `Ctrl+Maj+A` |
| Onglets verticaux | `Ctrl+Maj+B` |
| Paramètres | `Ctrl+,` |

---

## Bon à savoir

- **Vitesse des pages** : elles sont affichées par le même moteur qu'Edge. Ȥrk ne les affiche pas
  plus vite qu'Edge ; il gagne sur la légèreté, la mise en veille des onglets et le blocage des pubs.
- **Ȥrk Drop** fonctionne entre ordinateurs qui ont Ȥrk, sur le même réseau.
- **Pour l'instant sur Windows** ; macOS et Linux arrivent.

---

<div align="center">

**Ȥrk** est fait par **Ȥrk Team** · [varhex.com](https://varhex.com)

</div>

<details>
<summary><b>English</b></summary>

### Ȥrk, the cosmic, ultra-light browser

A Windows 10/11 browser written in Rust. It renders pages with WebView2, the Chromium engine of
Microsoft Edge, so every site that works in Chrome or Edge works in Ȥrk, from a 6.5 MB installer.

**What's different**: a dynamic island (music from any tab, downloads, timer, camera and mic
dots), Ȥrk Drop (encrypted sharing of files, text and links with the Ȥrk computers around you on
the same network, with no account, no cloud and no QR code), a built-in ad and tracker blocker,
an animated cosmic sky with sounds, quick actions in the address bar, a reading mode that reads
aloud, split screen, zen mode, screenshots, mouse gestures, one-click import from Chrome, Edge,
Opera GX, Brave, Vivaldi and Firefox, an encrypted password manager, and an AI assistant (free with
no key, fully local with Ollama, or your own key).

**Install**: download [`Zrk-Setup-0.1.0.exe`](download/Zrk-Setup-0.1.0.exe?raw=true), run it
(if SmartScreen appears: *More info* → *Run anyway*, the installer is not code-signed yet), then
click *Install*. No admin rights needed.

</details>
