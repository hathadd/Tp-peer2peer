**TP1 — Servlets HTTP (Tomcat 9, javax.servlet.*)**

Ce projet implémente une application web minimale pour pratiquer les Servlets HTTP comme demandé dans le TP1 de l’INPT.
Il contient un formulaire greetings.html et un GreetingServlet qui affiche un message de bienvenue et un gain de loterie aléatoire.

**1 Prérequis**

| Composant        | Version                 | Remarques                              |
| ---------------- | ----------------------- | -------------------------------------- |
| JDK              | 23.0.1                  | Oracle JDK, compatible avec Eclipse EE |
| IDE              | Eclipse EE 2024         | Support pour Dynamic Web Project       |
| Serveur Web      | Tomcat 9                | Conteneur Servlet/JSP                  |
| Navigateur       | Chrome / Firefox / Edge | Pour tester l’application              |
| Port d’exécution | 8082                    | Configuré pour Tomcat local            |

**Vérification des outils**
 Vérifier JDK : java -version

 Vérifier Eclipse EE installé

 Vérifier Tomcat 9 configuré dans Eclipse

**Installation et configuration**

JDK 23 : installer → config JAVA_HOME → ajouter %JAVA_HOME%\bin au PATH

Eclipse EE 2024 : installer → créer workspace

Tomcat 9 : décompresser → config Eclipse → Preferences → Server → Runtime → Add → Tomcat 9

Créer projet web dynamique : File → New → Dynamic Web Project → Nom : TP_Servlet → Target runtime : Tomcat 9 → Module version : 3.1

Créer package et servlet : src/main/java/exple1 → GreetingServlet.java → implémenter doGet() et doPost()


**Structure du projet**

<img width="470" height="740" alt="c" src="https://github.com/user-attachments/assets/c5c13810-7989-414c-a4a4-b2c4138475ec" />

**Compilation et déploiement**

Ajouter le projet sur Tomcat dans Eclipse :

Clic droit sur le projet → Run As → Run on Server

Sélectionner Tomcat 9 → Suivant → Terminer

Eclipse déploie automatiquement le projet sur :

http://localhost:8082/TP_Servlet/

**Test de l’application**

Ouvrir greetings.html dans le navigateur.

**Saisir un nom → Envoyer.**
<img width="1920" height="942" alt="greeting" src="https://github.com/user-attachments/assets/05a53dce-a979-4269-a450-c6ddbc8c83a1" />

**Résultat attendu :**

<img width="1920" height="878" alt="hello" src="https://github.com/user-attachments/assets/9290cb28-3539-4c0e-b8be-4af35de6b4e0" />

**Page d’erreur :404** 

<img width="581" height="212" alt="image" src="https://github.com/user-attachments/assets/3f541789-9e95-4f30-9364-38e42c1f49bb" />

**Page d’erreur :500** 

<img width="652" height="174" alt="image" src="https://github.com/user-attachments/assets/b18c3eb0-a88a-4dea-9420-151a7dd12f65" />

**Filtre de noms interdit** 

<img width="509" height="139" alt="image" src="https://github.com/user-attachments/assets/d9a7624e-8eba-4d0a-b0fb-e753591b40b5" />

