# Auto Display Switcher

Utilitaire pour Windows 11 x64 et Chrome Remote Desktop. Il passe sur l’écran du PC lors de la première connexion et conserve ce mode pendant les reconnexions.

## [Télécharger la dernière version](https://github.com/Turiko313/AutoDisplaySwitcher-Releases/releases/latest)

1. Télécharger **AutoResolutionChanger.exe** dans les fichiers de la version et le lancer. Le runtime .NET est inclus.
2. Choisir le mode de retour dans la fenêtre de réglages.
3. Pour rétablir les écrans, faire un clic droit sur l’icône près de l’horloge et choisir **Restaurer l’affichage**.

L’icône bleue signale que la détection est active. Elle devient verte quand le mode un écran est maintenu et orange après une restauration en cours de connexion.

Pour vérifier le téléchargement, comparer le résultat de la commande PowerShell suivante avec le fichier **SHA256SUMS.txt** de la même version.

    Get-FileHash .\AutoResolutionChanger.exe -Algorithm SHA256

Ce dépôt distribue les exécutables et les notes de version. Les archives automatiques « Source code » de GitHub contiennent uniquement les fichiers du dépôt de distribution.