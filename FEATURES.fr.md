# Fonctions de HopTS

*[English](FEATURES.md) · Français*

## Sessions

- **SSH** : mot de passe, clés privées OpenSSH, PEM et PuTTY, codes à deux facteurs, keep-alive, empreintes des clés d'hôte vérifiées
- **Tunnels SSH** : local (-L), distant (-R) et SOCKS5 (-D), ouverts avec la session
- **Fichiers** : explorateur en SFTP, ou en SCP si le serveur n'a pas SFTP. Parcourir, envoyer (aussi par glisser-déposer), télécharger, renommer, supprimer, nouveau dossier
- **RDP** : NLA, bureau adapté à l'onglet ou de taille fixe, couleurs et effets visuels par connexion
- **VNC** : mots de passe VNC et partage d'écran macOS, qualité d'image, couleurs et taille du bureau par connexion
- **Telnet**
- **Consoles web** : dans un onglet HopTS ou dans le navigateur du système, page de connexion remplie avec l'identifiant de la connexion

## Au quotidien

- Arbre de connexions avec dossiers et recherche, réordonné par glisser-déposer, sessions en onglets déplaçables
- Presse-papiers dans les deux sens : terminal, RDP (texte, images et fichiers), VNC (texte)
- Terminal : police, taille, thème, historique, recherche, copie à la sélection, couleurs par connexion (rouge pour la production, par exemple)
- Diffusion de la saisie à toutes les sessions connectées
- Dupliquer une connexion, avec un autre protocole au besoin
- Documents et sessions rouverts au démarrage (au choix)
- Import des documents `.rtsx` et `.rtsz` ; export CSV, JSON ou `.rtsx`, avec les mots de passe seulement sur demande
- Interface en français, anglais, allemand et chinois, thèmes clair et sombre

## Sur Android

- Les documents sont gardés dans l'appli ; un fichier `.ots` peut être ouvert depuis le téléphone et enregistré ailleurs
- Une barre sous les terminaux et les bureaux distants a Échap, Tab, Ctrl, Alt, les flèches et les touches de fonction
- Bureaux distants : le mode *Trackpad* déplace le pointeur avec le doigt, le mode *Tactile* le place sous le doigt ; deux doigts pour défiler, faire un clic droit et zoomer
- Les consoles web s'ouvrent dans le navigateur du système, mot de passe copié dans le presse-papiers
- Le presse-papiers RDP ne prend que le texte

## Sécurité

- Chaque document `.ots` est chiffré en entier, structure comprise, avec **XChaCha20-Poly1305**. Sa clé vient de votre mot de passe maître par **Argon2id** (256 Mio, 3 passes)
- Le document n'utilise que de la cryptographie symétrique avec des clés de 256 bits, que les ordinateurs quantiques ne devraient pas pouvoir casser
- SSH propose en premier l'échange de clés hybride post-quantique `mlkem768x25519-sha256`, et RDP `X25519MLKEM768` en TLS
- Les mots de passe sont masqués, et n'arrivent dans l'interface que si vous cliquez sur l'œil pour en afficher un ; ils sont effacés de la mémoire après usage
- Verrouillage à la main (`Ctrl+L`), après une inactivité et à la sortie de veille ; les sessions d'un document verrouillé sont masquées
- L'utilisateur et le mot de passe peuvent être copiés ; le presse-papiers est vidé après un délai
- Versions précédentes datées de chaque document, corbeille pour les objets supprimés, et aucun écrasement d'un document modifié sur un autre ordinateur
- Aucune télémétrie, aucun compte

Aucune récupération n'existe : un mot de passe maître perdu ne peut pas être réinitialisé.
