Étape 2 — Lab 4 : tout recréer avec CloudFormation

3-Elle attend qu’Ollama réponde. Le conteneur est lancé mais le serveur n’est pas encore prêt ; sans
cette attente, ollama pull échouerait. On réessaie toutes les 2 secondes.

Questions de synthèse:

1-Le Learner Lab n’autorise pas la création de rôles.
2-Il masque la valeur du paramètre dans la console, l’API et les sorties CloudFormation. Il ne chiffre rien
ensuite : le code est écrit en clair dans /opt/llm/.env
3-Elle est reproductible et facile à gérer : mise à jour ou suppression de tout l’ensemble en une commande.

Étape 3 — Lab 5 : le pipeline CI/CD
Questions de synthèse

1-Le job test est l’intégration continue. Le job deploy est le déploiement continu.
2-Ceux du Learner Lab sont temporaires et les confier à un service externe augmente le risque de fuite. Le runner sur l’instance utilise le rôle de l’instance : aucune clé à stocker
3-docker compose up -d peut réussir alors que le conteneur plante juste après.



Étape 4 — Lab 6 : spécialiser l'assistant


Questions de synthèse

1-Pour vérifier que le modèle généralise et ne récite pas seulement ce qu’il a mémorisé.
2-Même architecture, même nombre de paramètres et même compression . Les corrections LoRA sont fusionnées dans les poids : les valeurs changent, pas la taille ni la quantité de calcul.
3-Sur le disque de l’instance . Si la pile est supprimée puis recréée, les deux sont perdus. C’est ce que résout l’évaluation : S3 + deploy/modele.env.
4-Mettre à jour les exemples, réentraîner, convertir et redéployer. Pour l’éviter : le RAG, qui fournit le
texte à jour au moment de la question.

Étape 5 — Lab 7 : la recherche documentaire (RAG)

1-Fine-tuning : nouvelles données, entraînement, conversion, déploiement. RAG : modifier connaissances.md et faire un commit. 
2-Il écarte les passages non pertinents. Avec 0, les 3 passages les plus proches sont pratiquement toujours ajoutés, même hors sujet . Avec 0,9, presque aucun passage ne passe : le RAG devient inutile.
3-La recherche n’utilise que la dernière question, qui ne parle plus du cycle ingénieur : les passages peuvent être mauvais. Amélioration : chercher avec les deux dernières questions, ou demander au modèle de reformuler la question de façon complète avant la recherche.
4-le modèle génère le texte le plus probable et peut extrapoler à partir de passages voisins. 

Évaluation 1 — Registre de modèles et déploiement par le pipeline

3-

- Inutile de reprendre 2 Go. Un retour en arrière devient très rapide : on change seulement .env et on redémarre l’application.
-La vérification échoue, le fichier est supprimé et le script sort avec exit 1. .env n’est pas modifié .
-Chaque version a un nom distinct 




Évaluation 3 — Interface et questions
Partie 9 — Questions de synthèse



1-Git n’est pas fait pour les gros fichiers binaire. Le dépôt contient sa description : nom, version, chemin S3, empreinte SHA-256, prompt système.
2-À vérifier que le fichier reçu est exactement celui attendu. Sur une machine qui doit le télécharger, l’empreinte diffère et le déploiement est annulé
4-Il protège contre l’écrasement ou la suppression accidentelle : si l’on renvoie un autre fichier sous le même chemin v2, l’ancien reste récupérable. Le chemin est une convention humaine ; le versionnage est une protection de S3.
5-v1 est déjà dans Ollama : ni téléchargement ni création. 20 versions de 2 Go font environ 40 Go, plus que le disque de 30 Go 
