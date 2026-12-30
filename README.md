# DREAM — Les rêves d'aujourd'hui, les opportunités de demain

Projet statique sans serveur, Supabase, dépendances ni compte utilisateur.

# Infrastructure personnelle — GitHub + Cloudflare

## Objectif

Héberger des applications personnelles avec un dépôt privé, une base de données SQL, des automatisations et un accès sécurisé, pour un budget de 0 €/mois dans les limites des offres gratuites.

## Comparatif

| Fonctionnalité | GitHub Free | GitHub Pro | GitHub Free + Cloudflare |
|---|---|---|---|
| Abonnement | 0 $ | 4 $/mois | 0 $ |
| Dépôts privés | Oui | Oui | Oui |
| Hébergement depuis un dépôt privé | Non via GitHub Pages | Oui | Oui via Cloudflare Pages |
| GitHub Actions (Linux standard, dépôts privés) | 2 000 min/mois | 3 000 min/mois | 2 000 min/mois |
| Base SQL hébergée | Non | Non | D1 |
| Backend/API | Non via Pages | Non via Pages | Workers / Pages Functions |
| Accès au site restreint | Non via Pages | Non via Pages | Cloudflare Access, à configurer |

GitHub Pro est notamment utile pour publier avec GitHub Pages depuis un dépôt privé. Le site publié reste public sur un compte personnel Pro. Le prix est en dollars, hors taxes éventuelles.

## Solution recommandée

| Service | Rôle | Budget de départ |
|---|---|---:|
| GitHub Free | Code source et dépôts privés | 0 € |
| GitHub Actions | Tests et automatisations | 0 € |
| Cloudflare Pages | Hébergement web et déploiement automatique | 0 € |
| Cloudflare Workers / Pages Functions | Backend et API | 0 € |
| Cloudflare D1 | Base SQL compatible SQLite | 0 € |
| Cloudflare Access | Authentification et contrôle des accès | 0 € |
| Cloudflare R2 (facultatif) | Stockage de fichiers et images | 0 € dans le quota gratuit |
| **Total estimé** | | **0 €/mois** |

## Architecture

```mermaid
flowchart TD
    A[GitHub - dépôt privé] --> B[GitHub Actions - tests et automatisations]
    A --> C[Cloudflare Pages - déploiement Git]
    U[Utilisateur] --> E[Cloudflare Access]
    E --> C
    C --> F[Workers / Pages Functions - API]
    F --> D[(Cloudflare D1 - SQL)]
    F --> R[Cloudflare R2 - facultatif]
```

## Mise en place

- [ ] Créer un compte GitHub gratuit et un dépôt privé.
- [ ] Créer un compte Cloudflare gratuit.
- [ ] Connecter le dépôt GitHub à Cloudflare Pages et configurer le build.
- [ ] Créer une base D1 et la lier aux Pages Functions ou à un Worker.
- [ ] Développer une API pour lire et écrire les données.
- [ ] Configurer Cloudflare Access pour autoriser uniquement son propre compte.
- [ ] Vérifier que tous les accès au site et à l’API sont protégés, y compris les URL alternatives et de prévisualisation.
- [ ] Configurer GitHub Actions pour les tests, tâches planifiées et automatisations.
- [ ] Surveiller les quotas et sauvegarder régulièrement les données.

## Sécurité et limites

- Un dépôt privé ne rend pas automatiquement le site web privé.
- Ne jamais publier de clés secrètes dans le dépôt ou le JavaScript du navigateur. Utiliser les secrets GitHub et Cloudflare.
- D1 doit être accessible via une API sécurisée, pas directement depuis le navigateur.
- Vérifier l’authentification et les autorisations côté serveur.
- Une adresse `mon-application.pages.dev` est fournie gratuitement. Certaines configurations de protection Access peuvent nécessiter un domaine personnalisé, potentiellement payant.
- Les offres gratuites ont des quotas de calcul, de stockage, de requêtes et de déploiements. Les tarifs et quotas mentionnés sont indicatifs et doivent être vérifiés avant utilisation.

## Alternatives

- **GitLab Free** : dépôts privés, GitLab Pages et CI/CD, avec un quota d’automatisation plus limité.
- **Supabase Free** : alternative à D1 si PostgreSQL, une API intégrée ou une authentification applicative sont nécessaires.
- **GitHub Pro** : 4 $/mois si GitHub Pages depuis un dépôt privé est indispensable.

## Liens officiels

- [GitHub — Tarifs](https://github.com/pricing)
- [GitHub Actions](https://docs.github.com/en/actions)
- [Cloudflare — Tableau de bord](https://dash.cloudflare.com/)
- [Cloudflare Pages](https://developers.cloudflare.com/pages/)
- [Cloudflare Workers](https://developers.cloudflare.com/workers/)
- [Cloudflare D1](https://developers.cloudflare.com/d1/)
- [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/)
- [Cloudflare R2](https://developers.cloudflare.com/r2/)
- [GitLab](https://gitlab.com/)
- [Supabase](https://supabase.com/)

## Conclusion

Commencer avec GitHub Free + Cloudflare Pages + Workers/Pages Functions + D1 + Access. Aucun abonnement payant n’est nécessaire tant que les besoins restent compatibles avec les offres gratuites et la configuration de sécurité choisie.
