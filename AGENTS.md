# homenichat-pwa

Ancien client web de Homenichat (React, Create React App). Statut : legacy, sort du dépôt pas encore
décidé. À ne pas confondre avec :
- l'application mobile, client principal : `../homenichat-app` ;
- la PWA du cabinet (L'ekip-Chat), en production : `../../ekip/PWA-Whatsapp`.

Pas de nouvelle fonctionnalité sans décision explicite du propriétaire : la PWA n'est pas alignée sur les
contrats actuels du backend `../homenichat-serv` (multi-comptes WhatsApp, modèles Zoko/Meta,
multi-BLIIOT, IVR).

Vérifier : `npm ci && npm run build`. Il n'y a aucun test, et les avertissements ESLint déjà présents
ne bloquent pas le build.

## Pièges
- L'application vit sous `/pwa`. Ce chemin est répété dans `package.json` (`homepage`), `src/App.jsx`
  (`basename`), les URL `/pwa/logo-192.png` de `src/` et le nginx des box
  (`../homenichat-serv/scripts/install-bliiot.sh`, qui sert `/opt/homenichat/public`).
- `public/service-worker.js` répond d'abord depuis son cache, page d'accueil comprise : sans changer
  `CACHE_VERSION`, les navigateurs déjà venus gardent l'ancien build.
- `npm start` n'a pas de backend : aucun `proxy` n'est configuré et la plupart des appels visent `/api`
  sur la même origine. `REACT_APP_API_URL` n'agit que sur `src/services/whatsappApi.js` (attend l'URL
  sans `/api`) et `src/services/providerApi.js` (l'attend avec `/api`).
- Les événements WebSocket sont traités dans `src/App.jsx` ; `src/hooks/usePushEvents.js` n'est importé
  nulle part.
- `docs/UPDATE-PLAN.md` (janvier 2026) est déjà appliqué pour l'essentiel : le lire comme un historique.

## Limites
- Les variables `REACT_APP_*` finissent en clair dans le bundle public : aucun secret dedans, ni dans
  le dépôt.
- `package-lock.json` reste versionné, pour des builds reproductibles.
- Pas de SDK Android ni d'outils binaires dans le dépôt : ils en ont été retirés en mai 2026.
