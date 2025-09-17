# Welcome to the wizzMania wiki!
# 🚀 Installation et configuration Qt/C++ (Windows)

Ce guide décrit étape par étape comment installer et configurer l’environnement **Qt + C++** sous Windows pour le projet SecureCloud.

---

## ✅ Prérequis
Avant de commencer, installer les outils suivants :

- [Git](https://git-scm.com/download/win) → gestion de version  
- [CMake](https://cmake.org/download/) → outil de build  
- [Visual Studio Code](https://code.visualstudio.com/) → éditeur de code  
- Extensions VS Code :
  - **C/C++** (Microsoft)
  - **CMake Tools** (Microsoft)

---

## ⚙️ Étapes d’installation Qt
1. Télécharger **Qt Open Source** : [https://www.qt.io/download-open-source](https://www.qt.io/download-open-source)  
2. Lancer l’installateur et créer un compte Qt (obligatoire).  
3. Sélectionner :  
   - **Qt 6.9.x LTS (Desktop)**  
   - **Qt Creator IDE**  
   - **MinGW (compilateur)**  
4. Laisser le dossier par défaut : `C:\Qt`  

---

## 🔧 Configuration des variables d’environnement
Ajouter les chemins suivants au **PATH** de Windows :


### Vérifications dans PowerShell :
```powershell
qmake --version
g++ --version
cmake --version


