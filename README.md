# Teddy-ets — Hérault (34)

Site statique (HTML/CSS/JS, sans build) de Teddy-ets (SOS RENOV), entreprise de plomberie à Montpellier et dans tout l'Hérault (34).
Même site que celui du Gard (`GARDTEDDYETS`), mêmes rubriques, même design, adapté à l'Hérault.

## Structure

- `index.html` : accueil
- `urgence-plombier/`, `prestations/` et une page par prestation (fuite, débouchage, chauffe-eau, sanitaire, dégât des eaux, salle de bain, assainissement)
- `zones-intervention/` : secteurs et liste de toutes les communes
- `plombier/<commune>/` : une page par commune de l'Hérault (341 communes, liste officielle INSEE / geo.api.gouv.fr).
  Chaque page est **une copie exacte de l'accueil**, avec le nom de la commune à la place de « Montpellier et tout l'Hérault »,
  ses communes voisines les plus proches, et **aucune mention de l'Hérault** (pratique pour les annonces Google Ads ciblées par ville).
- 6 secteurs (pages commune principales) : Montpellier & métropole (`/plombier/montpellier/`), Béziers & Biterrois (`/plombier/beziers/`),
  Sète, Agde & bassin de Thau (`/plombier/sete/`), Lunel, Mauguio & littoral (`/plombier/lunel/`),
  Pézenas, Clermont & Lodévois (`/plombier/pezenas/`), Pic Saint-Loup & Ganges (`/plombier/saint-gely-du-fesc/`).
- `notre-entreprise/`, `realisations/`, `faq/`, `contact/`, `merci/`, mentions légales et confidentialité
- `assets/app.css` et `assets/app.js` : styles et scripts communs (identiques au site du Gard)

## À compléter avant la mise en ligne

- **Nom de domaine** : les URL canoniques, le `sitemap.xml` et `robots.txt` utilisent l'adresse provisoire
  `https://etsteddyh-rault.netlify.app`. À remplacer par le vrai domaine.
- **Mentions légales** (`mentions-legales/index.html`) : éditeur SOS RENOV (siège à Nîmes) ; restent `[À COMPLÉTER]` : TVA intracommunautaire, assureur, médiateur.
- **Suivi Google** : `assets/app.js` charge le même conteneur Google Tag Manager que le site du Gard (`GTM_ID`).
  Le remplacer si l'Hérault doit avoir son propre suivi / ses propres conversions.
- **Formulaires** : Netlify Forms (formulaires `demande` et `devis-service`), page de confirmation /merci/.
  Notification e-mail à régler dans Netlify > Forms > Form notifications.
- **Téléphone** : 07 54 86 49 39 (même numéro que le Gard).
