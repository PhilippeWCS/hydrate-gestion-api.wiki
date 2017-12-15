# User story

En tant qu'utilisateur, je peux m'inscrire et créer une auto entreprise ou une association.

# Description fonctionnelle

Lors de l'inscription, l'utilisateur choisira si son inscription concerne une association ou une auto entreprise.
Par la suite, il saisira ses identifiants (nom, prénom, adresse mail, fonction => liste déroulante dépendante du choix auto entreprise ou association) et le numéro RNA (association) ou SIREN (auto entreprise).
Une vérification sera effectuée en BDD afin de s'assurer que la structure n'est pas déjà présente (l'utilisateur qui inscrit une structure en est l'administrateur et peux ainsi inscrire d'autres utilisateurs) et un appel à l'API ASSOCIATION ou ENTREPRISE sera effectué pour récupérer les informations de la structure si celle-ci n'est pas présente en BDD.
Pour une association, si plusieurs établissements sont actifs, proposer à l'utilisateur de les créer.

# Champs demandés

* Radio bouton => Auto entreprise ; Association
* Champ Input => Nom ; Prénom ; Adresse email ; numéro RNA ou SIREN
* Liste déroulante => Fonction (si association)

# Liens

* [Vous n'avez pas encore déclaré votre association ? Par ici !](https://www.service-public.fr/associations/vosdroits/F1119)
* [Vous n'avez pas encore déclaré votre auto entreprise ? Par ici !](https://www.cfe.urssaf.fr/autoentrepreneur/CFE_Bienvenue)