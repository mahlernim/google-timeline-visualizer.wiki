# Questions fréquentes

[[English|FAQ]] · [[한국어|FAQ-ko]] · [[日本語|FAQ-ja]] · [[Español|FAQ-es]] · [[Português|FAQ-pt]] · [[简体中文|FAQ-zh-CN]] · **Français**

## Quelles données Timeline Visualizer utilise-t-il ?

Il crée une animation de voyage à partir d’un fichier `Timeline.json` exporté depuis Google Maps. Il n’utilise ni Google Photos, ni les métadonnées des photos, ni la position actuelle de l’appareil.

## Fonctionne-t-il sur iPhone ou iPad ?

Oui. Utilisez l’[application web](https://ahn-lab.org/google-timeline-visualizer/) dans un navigateur moderne. Sur iPhone ou iPad, exportez les données via **Google Maps → photo de profil → Paramètres → Contenu personnel → Exporter les données de Timeline**.

L’APK téléchargeable est réservé à Android. N’essayez pas de l’installer sur un appareil Apple.

## Que dois-je télécharger pour Android ?

Ouvrez la [dernière version](https://github.com/mahlernim/google-timeline-visualizer/releases/latest) et téléchargez uniquement le fichier dont le nom se termine par `.apk`. Les archives du code source et le fichier de somme de contrôle ne sont pas nécessaires pour installer l’application.

Téléchargez l’APK uniquement depuis ce dépôt.

## Pourquoi l’application est-elle introuvable sur Google Play ?

L’application n’est pas encore disponible dans la recherche publique de Google Play. Installez l’APK depuis la dernière version GitHub. Android peut demander d’autoriser temporairement le navigateur ou le gestionnaire de fichiers à installer des applications inconnues. Vous pouvez désactiver cette autorisation après l’installation.

Android 8.0 ou une version ultérieure est requis.

## Comment exporter Timeline.json ?

Sur Android, ouvrez **Paramètres du téléphone → Localisation → Services de localisation → Timeline → Exporter les données de Timeline**. Les noms peuvent varier selon le téléphone.

Sur iPhone ou iPad, ouvrez **Google Maps → photo de profil → Paramètres → Contenu personnel → Exporter les données de Timeline**.

Si le menu n’apparaît pas, consultez l’[aide Google Maps Timeline](https://support.google.com/maps/answer/6258979?hl=fr).

## Pourquoi ma Timeline est-elle vide ou incomplète ?

Timeline Visualizer ne peut afficher que les données déjà présentes dans le fichier exporté. Il ne peut pas reconstruire les positions d’une période pendant laquelle Google Maps Timeline était désactivé.

Si l’historique a disparu après un changement ou une réinitialisation de téléphone, consultez d’abord le [guide de restauration](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.md). Restaurez l’historique dans Google Maps, puis exportez un nouveau fichier JSON.

## Apple Plans ou d’autres fichiers de localisation sont-ils pris en charge ?

Pas actuellement. Le format pris en charge est l’export JSON de Google Maps Timeline. Apple Plans utilise un format différent. Suivez ou commentez la [demande concernant Apple Plans](https://github.com/mahlernim/google-timeline-visualizer/issues/100) au lieu d’ouvrir un Issue en double.

## Mon historique de localisation est-il téléversé ?

L’application Android traite le JSON et crée les fichiers sur l’appareil. L’application web effectue le traitement dans l’onglet du navigateur. Le JSON, l’itinéraire complet, les titres, les images vidéo et les vidéos générées ne sont pas téléversés vers le développeur.

Les cartes proviennent de CARTO et utilisent les données d’OpenStreetMap. Les requêtes de tuiles et les informations réseau habituelles peuvent révéler à CARTO les zones affichées. L’application web utilise aussi Cloudflare Web Analytics sous forme agrégée, sans contenu Timeline ni coordonnées d’itinéraire.

Consultez la [notice de confidentialité Android](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.md) ou la [notice de confidentialité web](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md).

## Puis-je masquer mon domicile, mon lieu de travail ou un autre lieu privé ?

Une fonction de lieux privés est en cours de test, mais elle ne fait pas encore partie de la version stable normale. Vérifiez soigneusement chaque vidéo ou image avant de la partager publiquement.

## Que faire si l’importation ou la création vidéo échoue ?

1. Mettez l’application à jour vers la [dernière version](https://github.com/mahlernim/google-timeline-visualizer/releases/latest).
2. Vérifiez que le fichier sélectionné est bien l’export JSON de Google Maps Timeline, et non une archive ZIP ou un autre fichier JSON.
3. Essayez une période plus courte, surtout sur un appareil disposant de peu de mémoire.
4. Notez la version de l’application, la version d’Android ou du navigateur, le modèle de l’appareil, la taille approximative du JSON, la période choisie et le message d’erreur exact.
5. Posez d’abord la question dans [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a). Ouvrez un Issue si le problème est reproductible.

Ne joignez et ne publiez jamais votre fichier Timeline JSON complet. Il contient un historique de localisation sensible. Si un exemple est nécessaire, fournissez un petit échantillon anonymisé qui conserve uniquement la structure utile à la reproduction.

## Où poser une question ou proposer une fonctionnalité ?

- Utilisez [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a) pour l’aide et les questions d’utilisation.
- Utilisez [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas) pour les premières suggestions.
- Utilisez [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues) pour les anomalies reproductibles ou les fonctionnalités concrètes et vérifiables.

Recherchez d’abord dans le Wiki, les Discussions et les Issues ouvertes ou fermées.
