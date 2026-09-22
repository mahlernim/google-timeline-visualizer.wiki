# Questions fréquentes

[[English|FAQ]] · [[한국어|FAQ-ko]] · [[日本語|FAQ-ja]] · [[Español|FAQ-es]] · [[Português|FAQ-pt]] · [[简体中文|FAQ-zh-CN]] · **Français**

- Android · [Installez Timeline Visualizer Original de MahlerLab depuis Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)
- iPhone, iPad ou ordinateur · [Ouvrez l’application web](https://ahn-lab.org/google-timeline-visualizer/)

## Quelles données Timeline Visualizer utilise-t-il ?

Il crée une animation de voyage à partir d’un fichier JSON Timeline exporté depuis Google Maps, comme `Timeline.json` ou `location-history.json`. Il n’utilise ni Google Photos, ni les métadonnées des photos, ni la position actuelle de l’appareil.

## Fonctionne-t-il sur iPhone, iPad ou ordinateur ?

Oui. Utilisez l’[application web](https://ahn-lab.org/google-timeline-visualizer/) dans un navigateur compatible, sans installation. Sur iPhone ou iPad, exportez les données via **Google Maps → photo de profil → Paramètres → Contenu personnel → Exporter les données de Timeline** et enregistrez le JSON dans Fichiers. Pour l’utiliser sur ordinateur, exportez le JSON depuis votre téléphone, transférez-le sur l’ordinateur et ouvrez-le dans l’application web.

La création de MP4 sur iPhone et iPad nécessite Safari 16.4 ou une version ultérieure prenant en charge l’encodage H.264. Gardez l’onglet du navigateur ouvert pendant la création de la vidéo. L’APK téléchargeable est réservé à Android.

## Comment installer l’application sur Android ?

Installez [Timeline Visualizer Original de MahlerLab depuis Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer). Android 8.0 ou une version ultérieure est requis. Google Play indique si votre appareil et votre pays sont pris en charge.

Vous pouvez aussi ouvrir la [dernière version sur GitHub](https://github.com/mahlernim/google-timeline-visualizer/releases/latest) et télécharger le fichier dont le nom se termine par `.apk`. Les archives du code source et le fichier de somme de contrôle ne sont pas nécessaires pour installer l’application. Téléchargez l’APK uniquement depuis ce dépôt.

Uniquement lors de l’installation de l’APK, Android peut demander d’autoriser temporairement le navigateur ou le gestionnaire de fichiers à installer des applications inconnues. Vous pouvez désactiver cette autorisation après l’installation.

## Comment reconnaître l’application originale ?

Sur Google Play, recherchez [Timeline Visualizer Original](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer) et vérifiez que le développeur est **MahlerLab**. Le site officiel est [ahn-lab.org/google-timeline-visualizer/](https://ahn-lab.org/google-timeline-visualizer/) et le dépôt du code source est [mahlernim/google-timeline-visualizer](https://github.com/mahlernim/google-timeline-visualizer).

D’autres applications ou sites peuvent utiliser des noms similaires. Vérifiez le développeur et utilisez ces liens officiels. Timeline Visualizer est indépendant et n’est ni affilié à Google ni approuvé par Google.

## Comment exporter Timeline.json ?

Sur Android, ouvrez **Paramètres du téléphone → Localisation → Services de localisation → Timeline → Exporter les données de Timeline**. Les noms peuvent varier selon le téléphone.

Sur iPhone ou iPad, ouvrez **Google Maps → photo de profil → Paramètres → Contenu personnel → Exporter les données de Timeline**.

Si le menu n’apparaît pas, consultez l’[aide Google Maps Timeline](https://support.google.com/maps/answer/6258979?hl=fr).

## Pourquoi ma Timeline est-elle vide ou incomplète ?

Timeline Visualizer ne peut afficher que les données Timeline que vous avez importées. Le journal de voyage sur Android peut conserver l’historique utile des importations précédentes. Il ne peut pas reconstruire les positions d’une période pendant laquelle Google Maps Timeline était désactivé.

Si l’historique a disparu après un changement ou une réinitialisation de téléphone, consultez d’abord le [guide de restauration](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.md). Restaurez l’historique dans Google Maps, puis exportez un nouveau fichier JSON.

## Apple Plans ou d’autres fichiers de localisation sont-ils pris en charge ?

Pas actuellement. Le format pris en charge est l’export JSON de Google Maps Timeline. Apple Plans utilise un format différent. Suivez ou commentez la [demande concernant Apple Plans](https://github.com/mahlernim/google-timeline-visualizer/issues/100) au lieu d’ouvrir un Issue en double.

## Mon historique de localisation est-il téléversé ?

L’application Android traite le JSON et crée les fichiers sur l’appareil. L’application web effectue le traitement dans l’onglet du navigateur. Le JSON, l’itinéraire complet, les titres, les images vidéo et les vidéos générées ne sont pas téléversés vers le développeur.

Le journal de voyage sur Android conserve les trajets importés dans le stockage privé de cet appareil. Il est exclu des sauvegardes Android et des transferts entre appareils. Effacer le stockage de l’application ou la désinstaller supprime le journal. Conservez vos exports d’origine si vous souhaitez pouvoir les importer à nouveau.

Les cartes proviennent de CARTO et utilisent les données d’OpenStreetMap. Les requêtes de tuiles et les informations réseau habituelles peuvent révéler à CARTO les zones affichées. L’application web utilise aussi Cloudflare Web Analytics sous forme agrégée, sans contenu Timeline ni coordonnées d’itinéraire.

Consultez la [notice de confidentialité Android](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.md) ou la [notice de confidentialité web](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md).

## Puis-je masquer mon domicile, mon lieu de travail ou un autre lieu privé ?

La version stable ne masque pas la position de votre domicile, de votre lieu de travail ou d’autres lieux privés. Sur Android et dans l’application web, l’option **Masquer les dates** supprime la date affichée en surimpression sur la vidéo tout en gardant la distance visible. Elle ne modifie pas le titre et ne masque pas l’itinéraire. Vérifiez le titre et l’itinéraire complet de chaque vidéo ou image avant de la partager publiquement.

## Que faire si l’importation ou la création vidéo échoue ?

1. Mettez l’application Android à jour depuis [Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer) ou la [version officielle sur GitHub](https://github.com/mahlernim/google-timeline-visualizer/releases/latest), selon votre méthode d’installation. Si vous utilisez l’application web, rechargez la page avant de sélectionner à nouveau votre fichier.
2. Vérifiez que le fichier sélectionné est un export JSON compatible de Google Maps Timeline, comme `Timeline.json` ou `location-history.json`, et non une archive ZIP ou un JSON d’une autre provenance.
3. Si l’importation réussit mais que la création vidéo échoue, essayez une période plus courte, surtout sur un appareil disposant de peu de mémoire.
4. Notez la version de l’application, la version d’Android ou du navigateur, le modèle de l’appareil, la taille approximative du JSON, la période choisie et le message d’erreur exact.
5. Posez d’abord la question dans [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a). Ouvrez un Issue si le problème est reproductible.

Ne joignez et ne publiez jamais votre fichier Timeline JSON complet. Il contient un historique de localisation sensible. Si un exemple est nécessaire, fournissez un petit échantillon anonymisé qui conserve uniquement la structure utile à la reproduction.

## Où poser une question ou proposer une fonctionnalité ?

- Utilisez [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a) pour l’aide et les questions d’utilisation.
- Utilisez [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas) pour les premières suggestions.
- Utilisez [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues) pour les anomalies reproductibles ou les fonctionnalités concrètes et vérifiables.

Recherchez d’abord dans le Wiki, les Discussions et les Issues ouvertes ou fermées.
