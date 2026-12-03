# Kabuto

**Par Kyoju Production** · application Mac gratuite · français et anglais

Kabuto suit environ 880 marchés en direct (actions, ETF et ETC, indices, matières premières, devises, cryptos) et surveille tes positions XTB : au comptant, en CFD ou en option. Son nom vient de Kabutochō (兜町), le quartier de la Bourse de Tokyo.

![Page Marchés](captures/marches.png)

## Télécharger

1. Télécharge **`Kabuto.zip`** dans la dernière version publiée (*Releases*, à droite de cette page).
2. Décompresse-le et glisse **Kabuto** dans le dossier Applications.
3. Au premier lancement, le Mac refuse l'appli, car elle ne vient pas de l'App Store. Va dans **Réglages Système → Confidentialité et sécurité**, tout en bas, puis clique sur **« Ouvrir quand même »**. C'est à faire une seule fois.

Si macOS dit que l'appli est « endommagée », ouvre l'app Terminal, colle cette ligne puis appuie sur Entrée :

```bash
xattr -dr com.apple.quarantine /Applications/Kabuto.app
```

Il faut un Mac à puce Apple (M1 ou plus récent) avec macOS 13 ou plus récent. Au premier lancement, Kabuto télécharge l'historique des marchés : quelques minutes, ensuite c'est instantané.

## Ce que fait Kabuto

- **Marchés en direct :** indices, or, pétrole, bitcoin, état du marché, plus fortes hausses et baisses. Les indices américains et le Nikkei suivent leur contrat à terme, comme les CFD d'XTB.
- **Scanner :** 880 actifs à filtrer par pays, type, devise, et selon qu'ils se prennent au comptant, en CFD ou en option chez XTB.
- **Fiche de chaque actif :** score court terme et long terme, graphique depuis la première cotation (1927 pour le S&P 500), comparaison avec un autre actif, chiffres sur toute son histoire, grands événements de marché et plus fortes séances, avec les articles de presse de ces dates.
- **Tes positions XTB :** au comptant, en CFD (lots et valeur du point pour 17 indices) ou en option. Résultat après frais, alertes de perte et de marge, ventes, courbe de profits.
- **Actualités :** presse française et anglaise, sources officielles (AMF, BCE, Fed…), rattachées aux actifs concernés.
- **Lexique :** près de 80 mots de la Bourse expliqués simplement, avec des exemples chiffrés.
- **Sur ton téléphone :** un lien sécurisé par mot de passe vers ton Mac, à ajouter à l'écran d'accueil. Il faut installer `cloudflared` (`brew install cloudflared`) et garder le Mac réveillé.
- **À ton goût :** 5 fonds (dont sombre, nuit bleue et sépia), 8 couleurs, français ou anglais.

![Fiche d'un indice](captures/fiche.png)

## À savoir

- Kabuto **ne donne aucun conseil en investissement et ne passe aucun ordre**. Ses scores décrivent une situation ; la page *Fiabilité* montre ce qu'ils ont réellement donné sur 10 ans. Investir comporte un risque de perte, en particulier avec les CFD.
- Les cours viennent de sources gratuites et non officielles (Yahoo Finance). Certaines Bourses ont 15 minutes de retard, signalé à côté de chaque cours. Le bon prix pour passer un ordre reste celui de xStation.
- Les frais et conditions XTB viennent des grilles publiques françaises de 2025 et 2026 et peuvent avoir changé.
- Kabuto n'est affilié ni à XTB, ni à Yahoo, ni à Google, ni à Cloudflare.

---

## English

**By Kyoju Production** · free Mac app · French and English

Kabuto follows about 880 markets live (stocks, ETFs and ETCs, indices, commodities, currencies, crypto) and tracks positions held at the broker XTB: cash, CFDs or options.

![Markets page in English](captures/markets-en.png)

**Download:** get `Kabuto.zip` from the latest *Release*, unzip it and drag Kabuto into Applications. On first launch, go to **System Settings → Privacy & Security** and click **"Open Anyway"**. If macOS says the app is "damaged", run `xattr -dr com.apple.quarantine /Applications/Kabuto.app` in Terminal. Requires Apple silicon (M1 or later) and macOS 13 or later. Switch the language with the **Appearance** button, top right.

**Features:** live markets, an 880-asset scanner, asset pages with short- and long-term scores, full price history with comparison, notable market events, XTB position tracking (cash, CFDs with lot and point values for 17 indices, options), loss and margin alerts, news, a glossary, phone access through a secure link, themes and accent colours.

Kabuto gives no investment advice and places no orders. Prices come from free, unofficial sources and some exchanges are delayed by 15 minutes. Not affiliated with XTB, Yahoo, Google or Cloudflare.

---

## Licence

© 2026 Kyoju Production. Tous droits réservés.

Kabuto est **gratuit à utiliser**. Il est interdit de le modifier, de le revendre ou d'en distribuer une version modifiée, et de retirer les mentions « Kabuto » et « Kyoju Production ». Voir [LICENSE](LICENSE).

Kabuto is **free to use**. Modifying it, selling it, distributing a modified version or removing the "Kabuto" and "Kyoju Production" notices is not allowed. See [LICENSE](LICENSE).
