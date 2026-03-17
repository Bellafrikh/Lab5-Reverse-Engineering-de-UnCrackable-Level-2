# Lab 5 : Reverse Engineering Android (JNI & Native Library)
**Auteur :** Zaynab Bellafrikh  
**Contexte :** 4ème année Ingénierie Cybersécurité & Réseaux (4IIR-G10) – EMSI  
**Sujet :** Reverse Engineering Android : Analyse de bibliothèques natives (.so) et ponts JNI  
**Environnement :** * **Système Hôte :** Windows 11  
* **Outils d'Analyse :** JADX GUI, Ghidra (NSA), ADB, Python 3  
**Cible :** UnCrackable-Level2.apk (OWASP MASTG)

Ce dépôt contient le compte rendu et la méthodologie d'analyse du challenge **UnCrackable-Level2**. L'objectif est de retrouver un secret caché dans une bibliothèque native (`.so`) en utilisant l'ingénierie inverse.

---

## 🎯 Objectifs Pédagogiques
* Comprendre l'architecture d'un APK et le rôle du dossier `lib/`.
* Identifier le pont entre Java et le code natif via **JNI** (Java Native Interface).
* Utiliser **JADX** pour l'analyse statique du code Java.
* Utiliser **Ghidra** pour décompiler et analyser une bibliothèque ELF.
* Extraire et décoder des données (Hexadécimal, ASCII, Endianness).

---

## 🛠️ Outils Utilisés
* **Émulateur :** Genymotion ou Android Studio (AVD).
* **Analyse Java :** [JADX-GUI](https://github.com/skylot/jadx).
* **Analyse Native :** [Ghidra](https://ghidra-sre.org/).
* **Communication :** ADB (Android Debug Bridge).
* **Décodage :** Python 3.

---

##  Méthodologie d'Analyse

### 1. Analyse Comportementale
Installation de l'APK et test des premières saisies pour observer les messages d'erreur.
> `adb install UnCrackable-Level2.apk`

<img width="1471" height="227" alt="image" src="https://github.com/user-attachments/assets/191b722e-4b70-4ac8-8b7f-125c4d118150" />

<img width="427" height="552" alt="image" src="https://github.com/user-attachments/assets/2cbbd1e7-9dd8-48f0-bd35-0ea26d5d8787" />

---

### 2. Analyse du Code Java (JADX)
Exploration de la `MainActivity` pour trouver le point de validation. On remarque que la logique est déléguée à une méthode `native`.

<img width="1600" height="807" alt="image" src="https://github.com/user-attachments/assets/c61b02a5-1574-41c4-9cde-a19092cca432" />

<img width="1531" height="505" alt="image" src="https://github.com/user-attachments/assets/9cb0cdd4-530a-4c72-baba-37307c649e78" />

<img width="1048" height="392" alt="image" src="https://github.com/user-attachments/assets/83c70cfc-0e5c-4208-8089-f3f51d4a3dbd" />

* **Observation :** La bibliothèque chargée s'appelle `foo` (donc `libfoo.so`).

---

### 3. Extraction de la Bibliothèque Native
Extraction de l'APK pour isoler le fichier binaire selon l'architecture de l'appareil.

<img width="631" height="478" alt="image" src="https://github.com/user-attachments/assets/eb91f37b-1aad-4828-b1dc-bbd568b5399b" />

<img width="641" height="292" alt="image" src="https://github.com/user-attachments/assets/cd0d5090-fcd0-43a4-941f-be1ecfdb2d8e" />

---

### 4. Ingénierie Inverse avec Ghidra
Ouverture de `libfoo.so` dans Ghidra et recherche de la fonction JNI correspondante : `Java_sg_vantagepoint_uncrackable2_CodeCheck_bar`.

<img width="897" height="687" alt="image" src="https://github.com/user-attachments/assets/1b3d02eb-7e60-42fe-a1a9-55d18eb0897b" />

<img width="652" height="107" alt="image" src="https://github.com/user-attachments/assets/06a2b0a4-95b2-4b00-b136-37e890a5aeeb" />

* **Analyse :** La fonction utilise `strncmp` pour comparer notre saisie à une valeur stockée en mémoire.

---

### 5. Extraction et Décodage du Secret
Pour décoder la valeur trouvée dans Ghidra, j'ai utilisé un script Python exécuté sous Windows (PowerShell/CMD).

**Script de décodage :**
```python
# Conversion de l'Hexadécimal vers ASCII
hex_data = "6873696620656874206c6c6120726f6620736b6e616854"
intermediate = bytes.fromhex(hex_data).decode("ascii")

# Inversion de la chaîne (Little-Endian / Obfuscation)
final_secret = intermediate[::-1]
print(final_secret)
```
<img width="1257" height="278" alt="image" src="https://github.com/user-attachments/assets/8b6bdb05-6e16-4668-84fb-ff4e4a263369" />
