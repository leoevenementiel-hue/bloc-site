# Site de BLOC

Site MIZ SOFTWARE : présentation de BLOC et page Plugins, publié par GitHub Pages.

- `index.html` : la page entière (styles et script inclus).
- `plugins.html` : l'onglet Plugins (Pack Note MIZ SOFTWARE, plugins BlocTC et BlocMsg). Coller le lien de la fiche AddOnDesk dans `const ADDONDESK = ""` en bas du fichier : le bouton d'achat s'active tout seul.
- `assets/` : logos MIZ SOFTWARE et BLOC, icônes.
- Le formulaire de bêta envoie au serveur de licences (`SERVEUR`) ; il s'affiche quand la clé de site Turnstile est collée dans `const TURNSTILE = ""` en bas de `index.html`. Les demandes arrivent dans BLOC Licences → Demandes de bêta.
- Offres (section `#offres`, **masquée pendant la bêta**, voir le commentaire au-dessus) : BLOC 9 € TTC / mois, BLOC Pro 19 € TTC / mois (90 € et 190 € à l'année). Coller les liens de paiement dans `const ACHAT_BLOC` et `const ACHAT_PRO` en bas de `index.html` ; vides, les boutons ouvrent un mail de commande à `leo@mizvisuel.com`. BLOC ouvre `#offres` depuis « Pour en acheter une » et « Passer à BLOC Pro ».

Aucune image d'artiste ni de tournée réelle dans ce dépôt : l'écran SHOW est reconstitué avec la tournée de démonstration.
- Adresse : **https://mizsoftware.com** (fichier `CNAME`, GitHub Pages ; DNS chez Cloudflare). L'ancienne adresse github.io y renvoie toute seule.
- `telecharger/` : lien stable du téléchargement (mails, site), qui renvoie vers le zip de la dernière release.
