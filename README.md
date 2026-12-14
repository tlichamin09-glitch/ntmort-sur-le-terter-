# gestionnaire de comptabilité

Premier jalon de l’interface web : tableau de bord responsive en français, construit sans étape de compilation.

L’identité visuelle utilise une palette forêt et ivoire, une typographie nette, des cartes aérées et des micro-animations. Aucun filigrane n’est ajouté.

Le tableau de bord propose un parcours de démarrage et un camembert de répartition qui reste vide tant qu’aucune dépense n’est enregistrée.

## Démarrer

Ouvrir `index.html` dans un navigateur, ou lancer un serveur local :

```sh
python -m http.server 8000
```

Puis ouvrir `http://localhost:8000`.

## Fonctions

- Soldes vierges à 0 € et graphiques sans chiffres simulés.
- Menu latéral animé à trois points, navigation, recherche et thème clair/sombre.
- Panneau latéral défilant jusqu’au profil sur les petits écrans ; profil et nom d’entreprise modifiables localement.
- Scan depuis la caméra (autorisation du navigateur requise sur HTTPS ou localhost) ou import de photos/PDF.
- Conservation des originaux dans IndexedDB sur cet appareil, horodatage local et empreinte SHA-256, téléchargement et suppression.
- Espace Paie : salariés, estimations mensuelles ajustables, historique local et export imprimable marqué comme simulation.
- Assistant de gestion local : résumés des dépenses, estimations de coût salarial et tri chronologique selon la date d’ajout des justificatifs.
- Adaptation aux écrans mobiles, réduction des animations et contrôles clavier.

Les salariés, estimations et documents sont conservés dans le navigateur et ne sont pas synchronisés entre appareils. Les taux moyens de paie sont ajustables mais ne remplacent pas le calcul réglementaire ou un bulletin conforme ; utilisez le simulateur Urssaf et un professionnel. L’assistant est local et fondé sur quelques analyses déterministes, pas un modèle conversationnel connecté. La date vient de l’horloge de l’appareil et l’empreinte aide à détecter une modification ; ceci n’est pas un horodatage de confiance ni un archivage probant certifié. La vérification SIRET et la connexion bancaire réelle ne sont pas configurées.

## Architecture cible

Garder cette interface web indépendante de PySide6. Le développement du produit peut ensuite ajouter une API FastAPI et PostgreSQL avec isolation tenant testée, authentification et permissions, stockage documentaire chiffré, puis activer les fournisseurs Sirene et DSP2 par des intégrations serveur configurées. OCR et écritures proposées doivent rester à confirmer. Les clients desktop PySide6 et mobiles Flutter pourront consommer la même API une fois ces contrats stabilisés. Ne pas connecter une banque en production ou traiter de données d’entreprise tant que les contrôles de sécurité, la conservation et le cadre réglementaire ne sont pas établis.
