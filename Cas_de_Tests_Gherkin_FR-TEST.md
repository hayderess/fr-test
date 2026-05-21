# Cas de tests E2E CRM NG — format Gherkin (FR-TEST)

**Projet :** FR-TEST — CRM NG Aareon  
**Total :** 30 scénarios automatisés

Chaque cas ci-dessous est présenté sous forme Gherkin (mots-clés en français).

---

## Fonctionnalité : Authentification espace locataire

> **✅ Cas 1 — Se connecter à l'espace locataire**
>
> ```gherkin
> Scénario: Se connecter à l'espace locataire
>   Étant donné que je suis sur la page de connexion de l'espace locataire
>   Quand je saisis un identifiant valide
>   Et je saisis un mot de passe valide
>   Et je clique sur le bouton de connexion
>   Alors je suis redirigé vers mon espace locataire
>   Et mon tableau de bord est affiché
> ```

> **✅ Cas 2 — Connexion échoue avec un mauvais mot de passe**
>
> ```gherkin
> Scénario: Connexion échoue avec un mauvais mot de passe
>   Étant donné que je suis sur la page de connexion de l'espace locataire
>   Quand je saisis un identifiant valide
>   Et je saisis un mot de passe incorrect
>   Et je clique sur le bouton de connexion
>   Alors un message d'erreur de connexion est affiché
>   Et je reste sur la page de connexion
> ```

> **✅ Cas 3 — Connexion échoue avec un identifiant inconnu**
>
> ```gherkin
> Scénario: Connexion échoue avec un identifiant inconnu
>   Étant donné que je suis sur la page de connexion de l'espace locataire
>   Quand je saisis un identifiant inexistant
>   Et je saisis un mot de passe quelconque
>   Et je clique sur le bouton de connexion
>   Alors un message d'erreur de connexion est affiché
>   Et je reste sur la page de connexion
> ```

> **✅ Cas 4 — Connexion échoue avec un mot de passe vide**
>
> ```gherkin
> Scénario: Connexion échoue avec un mot de passe vide
>   Étant donné que je suis sur la page de connexion de l'espace locataire
>   Quand je saisis un identifiant valide
>   Et je laisse le champ mot de passe vide
>   Et je clique sur le bouton de connexion
>   Alors un message de validation est affiché pour le mot de passe
>   Et la connexion n'est pas établie
> ```

> **✅ Cas 5 — Connexion échoue avec identifiant et mot de passe vides**
>
> ```gherkin
> Scénario: Connexion échoue avec identifiant et mot de passe vides
>   Étant donné que je suis sur la page de connexion de l'espace locataire
>   Quand je laisse le champ identifiant vide
>   Et je laisse le champ mot de passe vide
>   Et je clique sur le bouton de connexion
>   Alors des messages de validation sont affichés
>   Et la connexion n'est pas établie
> ```

> **✅ Cas 6 — Connexion échoue avec un mot de passe trop court**
>
> ```gherkin
> Scénario: Connexion échoue avec un mot de passe trop court
>   Étant donné que je suis sur la page de connexion de l'espace locataire
>   Quand je saisis un identifiant valide
>   Et je saisis un mot de passe de moins de 8 caractères
>   Et je clique sur le bouton de connexion
>   Alors un message de validation est affiché pour le mot de passe
>   Et la connexion n'est pas établie
> ```

> **✅ Cas 7 — Connexion échoue avec un identifiant mal formé**
>
> ```gherkin
> Scénario: Connexion échoue avec un identifiant mal formé
>   Étant donné que je suis sur la page de connexion de l'espace locataire
>   Quand je saisis un identifiant au format invalide
>   Et je saisis un mot de passe valide
>   Et je clique sur le bouton de connexion
>   Alors un message de validation est affiché pour l'identifiant
>   Et la connexion n'est pas établie
> ```

> **✅ Cas 8 — Se déconnecter de l'espace locataire**
>
> ```gherkin
> Scénario: Se déconnecter de l'espace locataire
>   Étant donné que je suis connecté à mon espace locataire
>   Quand je clique sur le bouton de déconnexion
>   Alors je suis redirigé vers la page de connexion
>   Et ma session est terminée
> ```

---

## Fonctionnalité : Récupération d'accès

> **✅ Cas 9 — Récupérer l'identifiant oublié**
>
> ```gherkin
> Scénario: Récupérer l'identifiant oublié
>   Étant donné que je suis sur la page de connexion
>   Quand je clique sur le lien "Identifiant oublié"
>   Et je saisis mon adresse e-mail enregistrée
>   Et je valide la demande de récupération
>   Alors un message de confirmation est affiché
>   Et un e-mail contenant mon identifiant m'est envoyé
> ```

> **✅ Cas 10 — Récupérer le mot de passe oublié — nouveau mot de passe**
>
> ```gherkin
> Scénario: Récupérer le mot de passe oublié avec un nouveau mot de passe
>   Étant donné que je suis sur la page "Mot de passe oublié"
>   Quand je saisis mon identifiant et mon e-mail valides
>   Et je définis un nouveau mot de passe conforme aux règles
>   Et je confirme le nouveau mot de passe
>   Et je valide la réinitialisation
>   Alors le mot de passe est mis à jour avec succès
>   Et je peux me connecter avec le nouveau mot de passe
> ```

> **✅ Cas 11 — Récupérer le mot de passe oublié — mot de passe d'origine**
>
> ```gherkin
> Scénario: Récupérer le mot de passe oublié et restaurer le mot de passe d'origine
>   Étant donné que j'ai réinitialisé mon mot de passe via "Mot de passe oublié"
>   Quand je restaure le mot de passe à sa valeur d'origine
>   Alors le mot de passe d'origine est rétabli
>   Et je peux me connecter avec le mot de passe d'origine
> ```

> **✅ Cas 12 — Récupérer le mot de passe oublié — cas non passant**
>
> ```gherkin
> Scénario: Récupération du mot de passe oublié en cas non passant
>   Étant donné que je suis sur la page "Mot de passe oublié"
>   Quand je saisis des informations invalides ou incomplètes
>   Et je tente de valider la réinitialisation
>   Alors un message d'erreur est affiché
>   Et le mot de passe n'est pas modifié
> ```

> **✅ Cas 13 — Récupérer le mot de passe oublié pour un locataire sorti — nouveau mot de passe**
>
> ```gherkin
> Scénario: Récupérer le mot de passe oublié pour un locataire sorti avec un nouveau mot de passe
>   Étant donné que je suis un locataire sorti sur la page "Mot de passe oublié"
>   Quand je saisis mes informations valides
>   Et je définis un nouveau mot de passe conforme
>   Et je valide la réinitialisation
>   Alors le nouveau mot de passe est accepté pour le locataire sorti
> ```

> **✅ Cas 14 — Récupérer le mot de passe oublié pour un locataire sorti — mot de passe d'origine**
>
> ```gherkin
> Scénario: Récupérer le mot de passe oublié pour un locataire sorti et restaurer le mot de passe d'origine
>   Étant donné que je suis un locataire sorti ayant modifié son mot de passe
>   Quand je restaure le mot de passe à sa valeur d'origine
>   Alors le mot de passe d'origine est rétabli pour le locataire sorti
> ```

---

## Fonctionnalité : Gestion de compte — données personnelles

> **✅ Cas 15 — Visualiser mes données personnelles**
>
> ```gherkin
> Scénario: Visualiser mes données personnelles
>   Étant donné que je suis connecté à mon espace locataire
>   Quand j'accède à la rubrique "Mes données personnelles"
>   Alors mes informations personnelles sont affichées
>   Et les champs sont en lecture seule ou éditables selon les règles métier
> ```

> **✅ Cas 16 — Modification catégorie socioprofessionnelle**
>
> ```gherkin
> Scénario: Modifier la catégorie socioprofessionnelle
>   Étant donné que je suis sur la page "Mes données personnelles"
>   Quand je modifie la catégorie socioprofessionnelle
>   Et je valide la modification
>   Alors la nouvelle catégorie est enregistrée
>   Et elle est affichée à la réouverture de la page
> ```

> **✅ Cas 17 — Restauration catégorie socioprofessionnelle**
>
> ```gherkin
> Scénario: Restaurer la catégorie socioprofessionnelle
>   Étant donné que j'ai modifié la catégorie socioprofessionnelle
>   Quand je restaure la valeur d'origine
>   Et je valide la modification
>   Alors la catégorie d'origine est rétablie
> ```

> **✅ Cas 18 — Modification de l'employeur**
>
> ```gherkin
> Scénario: Modifier l'employeur dans les données personnelles
>   Étant donné que je suis sur la page "Mes données personnelles"
>   Quand je modifie le champ employeur
>   Et je valide la modification
>   Alors le nouvel employeur est enregistré
>   Et il est affiché à la réouverture de la page
> ```

---

## Fonctionnalité : Gestion de compte — données de contact

> **✅ Cas 19 — Modifier mes données de contact — cas passant**
>
> ```gherkin
> Scénario: Modifier mes données de contact avec succès
>   Étant donné que je suis sur la page "Mes coordonnées"
>   Quand je saisis des numéros de téléphone valides
>   Et je valide la modification
>   Alors les coordonnées sont enregistrées
>   Et un message de succès est affiché
> ```

> **✅ Cas 20 — Téléphone domicile commençant par 06 (interdit)**
>
> ```gherkin
> Scénario: Validation du téléphone domicile commençant par 06
>   Étant donné que je suis sur la page "Mes coordonnées"
>   Quand je saisis un numéro de téléphone domicile commençant par "06"
>   Et je valide la modification
>   Alors un message d'erreur de validation est affiché
>   Et les coordonnées ne sont pas enregistrées
> ```

> **✅ Cas 21 — Téléphone domicile de moins de 10 chiffres**
>
> ```gherkin
> Scénario: Validation du téléphone domicile avec moins de 10 chiffres
>   Étant donné que je suis sur la page "Mes coordonnées"
>   Quand je saisis un numéro de téléphone domicile de moins de 10 chiffres
>   Et je valide la modification
>   Alors un message d'erreur de validation est affiché
>   Et les coordonnées ne sont pas enregistrées
> ```

> **✅ Cas 22 — Téléphone travail de moins de 10 chiffres**
>
> ```gherkin
> Scénario: Validation du téléphone travail avec moins de 10 chiffres
>   Étant donné que je suis sur la page "Mes coordonnées"
>   Quand je saisis un numéro de téléphone travail de moins de 10 chiffres
>   Et je valide la modification
>   Alors un message d'erreur de validation est affiché
>   Et les coordonnées ne sont pas enregistrées
> ```

> **✅ Cas 23 — Téléphone mobile commençant par 05 (interdit)**
>
> ```gherkin
> Scénario: Validation du téléphone mobile commençant par 05
>   Étant donné que je suis sur la page "Mes coordonnées"
>   Quand je saisis un numéro de téléphone mobile commençant par "05"
>   Et je valide la modification
>   Alors un message d'erreur de validation est affiché
>   Et les coordonnées ne sont pas enregistrées
> ```

> **✅ Cas 24 — Téléphone mobile de moins de 10 chiffres**
>
> ```gherkin
> Scénario: Validation du téléphone mobile avec moins de 10 chiffres
>   Étant donné que je suis sur la page "Mes coordonnées"
>   Quand je saisis un numéro de téléphone mobile de moins de 10 chiffres
>   Et je valide la modification
>   Alors un message d'erreur de validation est affiché
>   Et les coordonnées ne sont pas enregistrées
> ```

> **✅ Cas 25 — Numéros de téléphone non obligatoires — cas passant**
>
> ```gherkin
> Scénario: Validation avec numéros de téléphone non obligatoires
>   Étant donné que je suis sur la page "Mes coordonnées"
>   Quand je laisse les champs téléphone optionnels vides
>   Et je valide la modification
>   Alors la modification est acceptée
>   Et les coordonnées sont enregistrées
> ```

---

## Fonctionnalité : Mise à jour du mot de passe

> **✅ Cas 26 — Mettre à jour le mot de passe**
>
> ```gherkin
> Scénario: Mettre à jour le mot de passe
>   Étant donné que je suis connecté et sur la page de changement de mot de passe
>   Quand je saisis mon mot de passe actuel
>   Et je saisis un nouveau mot de passe conforme
>   Et je confirme le nouveau mot de passe
>   Et je valide la modification
>   Alors le mot de passe est mis à jour avec succès
> ```

> **✅ Cas 27 — Remettre le mot de passe à sa valeur d'origine**
>
> ```gherkin
> Scénario: Remettre le mot de passe à sa valeur d'origine
>   Étant donné que j'ai modifié mon mot de passe
>   Quand je rétablis le mot de passe à sa valeur d'origine
>   Alors le mot de passe d'origine est actif à nouveau
> ```

> **✅ Cas 28 — Mise à jour mot de passe — mots de passe différents (non passant)**
>
> ```gherkin
> Scénario: Mise à jour du mot de passe échoue si confirmation différente
>   Étant donné que je suis sur la page de changement de mot de passe
>   Quand je saisis un nouveau mot de passe
>   Et je saisis une confirmation différente du nouveau mot de passe
>   Et je valide la modification
>   Alors un message d'erreur est affiché
>   Et le mot de passe n'est pas modifié
> ```

> **✅ Cas 29 — Mise à jour mot de passe — même mot de passe (non passant)**
>
> ```gherkin
> Scénario: Mise à jour du mot de passe échoue si identique à l'ancien
>   Étant donné que je suis sur la page de changement de mot de passe
>   Quand je saisis le même mot de passe que l'actuel comme nouveau mot de passe
>   Et je valide la modification
>   Alors un message d'erreur est affiché
>   Et le mot de passe n'est pas modifié
> ```

---

## Fonctionnalité : Paiement

> **✅ Cas 30 — Télécharger le RIB/IBAN du contrat**
>
> ```gherkin
> Scénario: Télécharger le RIB/IBAN du contrat
>   Étant donné que je suis connecté à mon espace locataire
>   Quand j'accède à la section paiement ou contrat
>   Et je clique sur "Télécharger le RIB/IBAN"
>   Alors le fichier RIB/IBAN est téléchargé
>   Et le document correspond au contrat actif
> ```
