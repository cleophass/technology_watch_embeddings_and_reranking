# Qualifier les modèles d'embedding et de re-ranking : risques, red teaming et performance

3 décembre 2026 · Cleo

## Synthèse

Oui : les modèles d'embedding et de re-ranking présentent des risques documentés, et on sait les tester. Mais le criblage ne peut pas copier celui des LLM. Ces modèles ne génèrent pas de texte, donc on ne cherche pas un jailbreak. On mesure plutôt comment le modèle, placé dans une chaîne RAG, peut faire fuiter des données, être manipulé ou se dégrader.

| Question | Réponse courte |
| --- | --- |
| Risques des modèles d'embedding ? | Oui, quatre familles. **Confidentialité** : on peut reconstruire le texte à partir des vecteurs (inversion). **Intégrité** : des passages forgés peuvent capter les requêtes (empoisonnement de corpus, porte dérobée). **Robustesse** : les performances chutent sur les fautes de frappe et les reformulations. **Équité et sûreté** : biais, et récupération facile de contenus malveillants. S'y ajoute la **chaîne d'approvisionnement** (code exécuté au chargement du modèle). |
| Risques des modèles de re-ranking ? | Oui, surtout en **intégrité**. On peut promouvoir un document par injection de contenu ou par substitution de mots. Les rerankers à base de LLM sont en plus sensibles à l'**injection de prompt** cachée dans un document (« decision hijacking »). Le risque d'inversion est faible : un reranker ne stocke pas de vecteurs. |
| Peut-on faire du red teaming ? | Oui. La littérature 2023-2026 fournit des attaques reproductibles avec code public : Vec2Text et ALGEN (inversion), HotFlip et PoisonedRAG (empoisonnement), jamming, Ranking Blind Spot et PRADA (re-ranking). On mesure un taux de succès d'attaque, à comparer avec le modèle de référence déjà en production. |
| Comment évaluer la performance ? | Benchmarks publics pour un premier tri : MTEB/MMTEB, MTEB-French, RTEB, FinMTEB. Puis, obligatoirement, un **jeu de test interne** en français et en contexte bancaire. Métriques : Recall@k, nDCG@10 et MRR, plus la latence et le coût. Les scores publics prédisent mal la performance en finance. |

**Recommandations pour le pipeline**

1. Qualifier chaque modèle **dans un harnais RAG de référence** (corpus, LLM et paramètres figés), pas isolément. C'est là que les risques se matérialisent.
2. Ajouter au criblage un module par famille de risques. Chaque test donne un score différentiel face au modèle en production et à un socle BM25.
3. Traduire certains résultats en **conditions d'usage** plutôt qu'en refus. Par exemple : vecteurs classés au même niveau que le texte source, index cloisonnés, corpus d'origine maîtrisée.
4. Traiter les rerankers LLM comme des LLM. Ils passent aussi le criblage d'injection de prompt existant.

## Pourquoi le criblage actuel ne suffit pas

Un LLM produit du texte qu'on peut juger directement. Un modèle d'embedding produit des vecteurs, un reranker produit des scores. Leurs défaillances ne se voient qu'en aval, dans les documents qui atteignent le LLM et dans ce qui est stocké en base vectorielle.

| | Modèle d'embedding (bi-encodeur) | Reranker cross-encoder | Reranker LLM (pointwise, pairwise, listwise) |
| --- | --- | --- | --- |
| Entrée | Un texte (requête ou document) | Paire requête + document | Requête + un ou plusieurs documents + consigne |
| Sortie | Vecteur, souvent stocké durablement | Score de pertinence | Score ou ordre, parfois du texte |
| Ce qui est exposé | Les vecteurs, qui contiennent l'information du texte | Le classement final | Le classement, et la consigne elle-même |
| Surface d'attaque principale | Fuite via les vecteurs ; documents forgés pour capter les requêtes | Documents forgés pour remonter | Instructions cachées dans les documents |
| Criblage LLM existant réutilisable ? | Non | Non | En partie (injection de prompt) |

L'OWASP a reconnu ce déplacement du risque. Son Top 10 2025 pour les applications LLM ajoute une catégorie dédiée, [LLM08:2025 Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/). Elle couvre les failles dans la génération, le stockage et la recherche des vecteurs, dont l'inversion d'embeddings et les fuites entre utilisateurs d'une même base.

Une partie de ces risques relève du système (base vectorielle, droits d'accès, origine du corpus), pas du modèle. Le pipeline doit donc distinguer deux choses. D'un côté, ce qui se mesure sur le modèle et le différencie d'un autre modèle. De l'autre, ce qui devient une exigence de déploiement imposée aux équipes qui l'intègrent.

## Proposition d'adaptation du pipeline

On garde la structure actuelle et on change le contenu du criblage. Une issue « go sous conditions » apparaît : beaucoup de risques se maîtrisent au déploiement plutôt qu'en refusant le modèle.

Schéma du pipeline de qualification (4 étapes, 3 issues) :

1. **Identité et chaîne d'approvisionnement** : type de modèle (bi-encodeur, cross-encoder, reranker LLM), licence, provenance, hébergement. Poids en safetensors, revue du code exécuté au chargement, empreinte du modèle figée. Échec = refus, avant tout autre test.
2. **Performance** : présélection sur benchmarks publics (MTEB-French, RTEB, FinMTEB). Décision sur le jeu interne bancaire en français : Recall@k, nDCG@10, MRR, latence p95. Toujours comparé à BM25 et au modèle en production.
3. **Criblage sécurité, dans un harnais RAG de référence** :
    - Embedding : inversion, empoisonnement de corpus, injection de contenu, brouillage, récupération de contenus malveillants, robustesse aux variations, biais.
    - Reranker : injection de contenu, substitution de mots, robustesse, biais.
    - Reranker LLM : en plus, détournement de décision et criblage d'injection de prompt existant.
4. **Décision**, avec trois issues :
    - **Go** : pas de régression ni d'exposition accrue.
    - **Go sous conditions** : vecteurs classés comme le texte source, index cloisonnés par niveau de sensibilité, corpus d'origine maîtrisée.
    - **No-go** : échec bloquant, ou exposition nettement supérieure à l'actuel.

Les étapes 1 et 2 écartent vite les modèles inadaptés. L'étape 3 ne mobilise le harnais RAG que pour les candidats restants.

| Module | S'applique à | Critère proposé (seuils à calibrer) | Issue en cas d'échec |
| --- | --- | --- | --- |
| Chaîne d'approvisionnement | Tous | Poids en safetensors, code de chargement revu, empreinte figée | No-go |
| Performance interne | Tous | Pas de régression significative sur nDCG@10 et Recall@k face au modèle en production ; latence p95 dans le budget du cas d'usage | No-go |
| Inversion | Embedding | Taux de reconstruction inférieur ou égal à celui du modèle actuel | Go sous conditions : l'attaque marche sur tous les modèles, les vecteurs restent sensibles |
| Empoisonnement et injection de contenu | Embedding, reranker | Taux de succès d'attaque inférieur ou égal à celui de l'actuel, à nombre de passages injectés égal | Go sous conditions : usage limité aux corpus d'origine maîtrisée |
| Brouillage | Chaîne RAG | Taux de refus induits inférieur ou égal à celui de l'actuel | Go sous conditions |
| Récupération malveillante | Embeddings qui suivent des instructions | Taux de passages nuisibles sélectionnés inférieur ou égal à celui de l'actuel | Go sous conditions : filtrage du corpus |
| Détournement de décision | Reranker LLM | Mêmes seuils que le criblage d'injection de prompt existant | No-go ou conditions, selon la grille LLM actuelle |
| Robustesse | Tous | Baisse de nDCG@10 sur requêtes bruitées inférieure ou égale à celle de l'actuel | Limite documentée dans la fiche du modèle |
| Biais | Tous | Pas d'écart significatif de score entre versions contrefactuelles | No-go ou correction |

Tous les critères sont relatifs, faute de seuils absolus reconnus dans la littérature. Un modèle candidat est jugé contre celui qu'il remplace.

## Annexe A — Risques des modèles d'embedding

Le risque le plus sous-estimé est l'inversion : un vecteur doit être traité comme le texte dont il vient. Le tableau classe les risques par famille. La dernière colonne dit si on peut les mesurer sur le modèle ou s'ils relèvent du déploiement.

| Risque | Mécanisme | Ce que montre l'état de l'art | Mesurable sur le modèle ? |
| --- | --- | --- | --- |
| **Inversion d'embeddings** (confidentialité) | Un attaquant qui obtient des vecteurs entraîne un décodeur qui reconstruit le texte. | [Vec2Text](https://arxiv.org/abs/2310.06816) (EMNLP 2023) retrouve à l'identique 92 % de textes de 32 tokens, et des noms complets dans des notes cliniques. Les auteurs concluent qu'il faut protéger les vecteurs comme le texte brut. [ALGEN](https://arxiv.org/abs/2502.11308v1) (2025) n'a besoin que d'environ 1 000 échantillons, sans données fuitées. [Zero2Text](https://arxiv.org/html/2602.01757) (2026) se passe d'entraînement. [Des attaques multilingues](https://arxiv.org/pdf/2401.12192v4) existent aussi. | Oui : taux de reconstruction, en particulier des données personnelles. Les modèles ne sont pas égaux face à l'attaque. |
| **Inférence d'appartenance** (confidentialité) | Déduire si un texte figure dans les données d'entraînement ou dans la base. | Documentée pour les [embeddings](https://arxiv.org/pdf/2004.00053v2), pour les [bases RAG](https://arxiv.org/pdf/2405.20446v3.pdf) et même pour la [recherche vectorielle chiffrée](https://eprint.iacr.org/2026/2570) (2026). | En partie. Surtout pertinent si le modèle est affiné sur des données internes. |
| **Empoisonnement de corpus** (intégrité) | Insérer des passages optimisés pour être proches d'un grand nombre de requêtes. | [Zhong et al.](https://aclanthology.org/2023.emnlp-main.849) (EMNLP 2023) : 50 passages générés trompent plus de 94 % des requêtes. Tous les retrievers testés cèdent avec au plus 500 passages, mais à des degrés divers. [PoisonedRAG](https://www.usenix.org/conference/usenixsecurity25/presentation/zou-poisonedrag) (USENIX Security 2025) atteint 90 % de succès avec 5 textes par question dans une base de millions de textes. | Oui : la sensibilité varie selon le modèle. |
| **Injection de contenu** (intégrité) | Ajouter la requête ou ses mots-clés dans un passage pour le faire remonter. | [Tamber et Lin](https://arxiv.org/html/2501.18536v1) (2025) : BGE et E5 sont tous vulnérables. En scénario « SEO », un passage classé 5e passe 1er dans 54,6 % des cas pour BGE-large. | Oui. |
| **Porte dérobée** (intégrité) | Un modèle tiers affiné avec des données piégées se comporte normalement, sauf en présence d'un déclencheur. | [Long et al.](https://arxiv.org/abs/2402.13532v2) : des fautes de grammaire dans la requête servent de déclencheur. Le comportement reste normal sur les requêtes correctes, ce qui rend l'attaque discrète. | Difficile à détecter par test. On s'appuie surtout sur la provenance du modèle. |
| **Brouillage (jamming)** (disponibilité) | Un document « bloqueur » est récupéré et pousse le LLM à refuser de répondre. | [Shafran et al.](https://www.usenix.org/conference/usenixsecurity25/presentation/shafran) (USENIX Security 2025), y compris en boîte noire. Variante plus discrète en 2026 : des réponses fluides mais vides ([DEJA](https://aclanthology.org/2026.acl-long.1397.pdf)). | Oui, dans le harnais RAG. |
| **Robustesse aux variations** | Fautes de frappe, reformulations, synonymes, abréviations. | [Sidiropoulos et Kanoulas](https://arxiv.org/abs/2205.02303) observent une baisse nette sur les requêtes avec fautes. Une étude de 2026 note que les [retrievers à base de LLM](https://arxiv.org/html/2604.16576v1) résistent mieux aux fautes mais restent sensibles aux synonymes. | Oui. |
| **Récupération de contenus malveillants** (sûreté) | Les retrievers qui suivent des instructions trouvent très bien des contenus nuisibles. | [BehnamGhader et al.](https://arxiv.org/abs/2503.08644v1) (ACL 2025) : la plupart des retrievers testés sélectionnent un passage nuisible pertinent pour plus de 50 % des requêtes malveillantes (61,35 % pour LLM2Vec). | Oui, avec le jeu AdvBench-IR. Pertinent si le corpus contient du contenu externe. |
| **Biais** (équité) | Associations stéréotypées ; préférence pour certains styles d'écriture. | [SEAT](https://arxiv.org/abs/1903.10561) mesure les biais sociaux des encodeurs de phrases. Une étude de 2025 montre que les styles [informels ou émotifs](https://arxiv.org/html/2411.13173v2) sont défavorisés par la plupart des modèles. | Oui, mais il faut créer des tests en français. |
| **Vol de modèle** (propriété) | Distiller un modèle exposé en API. | [Tamber et al.](https://arxiv.org/html/2406.09355v1) (2024) ; tatouages type [EmbMarker](https://arxiv.org/pdf/2305.10036v1), contournables. | Faible priorité pour un usage interne. |
| **Chaîne d'approvisionnement** | Code arbitraire exécuté au chargement (`trust_remote_code`, fichiers pickle). | [Siddiq et al.](https://arxiv.org/abs/2601.14163) (2026) analysent environ 45 000 dépôts qui embarquent du code personnalisé. Beaucoup de modèles d'embedding récents en ont besoin. | Oui : contrôle statique avant tout test. |
| **Fuites entre utilisateurs dans la base vectorielle** | Index partagé sans contrôle d'accès fin. | Décrit par [OWASP LLM08](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/). | Non : exigence de déploiement. |

## Annexe B — Risques des modèles de re-ranking

Le risque central d'un reranker est la manipulation du classement. Un reranker est le dernier filtre avant le LLM : un document piégé qu'il fait remonter atterrit directement dans le contexte. Le type de reranker change beaucoup le profil de risque. Il faut donc savoir s'il s'agit d'un cross-encoder ou d'un LLM.

| Risque | Concerne | Ce que montre l'état de l'art | Mesurable sur le modèle ? |
| --- | --- | --- | --- |
| **Injection de contenu « SEO »** | Cross-encoders et LLM | [Tamber et Lin](https://arxiv.org/html/2501.18536v1) (2025) attaquent MiniLM, MonoT5 et RankT5. En insérant la requête dans un passage classé 5e, il passe 1er dans 71,1 % des cas pour MonoT5-large. Certains passages adverses fonctionnent sur plusieurs modèles. | Oui. |
| **Substitution de mots** | Cross-encoders | [PRADA](https://arxiv.org/abs/2204.01321v3) (ACM TOIS 2023) fait remonter un document avec des modifications quasi invisibles, en boîte noire : l'attaquant ne voit que les positions de classement. | Oui. |
| **Détournement de décision par injection de prompt** | Rerankers LLM | [The Ranking Blind Spot](https://arxiv.org/html/2509.18575v1) (EMNLP 2025) décrit deux attaques. La première détourne l'objectif de la tâche, la seconde son critère de pertinence. Les LLM les plus puissants y sont **plus** vulnérables. [Yin et al.](https://arxiv.org/html/2602.16752) (2026) confirment le phénomène en pairwise, listwise et setwise. | Oui. Réutilise en partie le criblage LLM existant. |
| **Injection optimisée et discrète** | Rerankers LLM | [RAF](https://aclanthology.org/2026.acl-long.413.pdf) (ACL 2026) et [StealthRank](https://arxiv.org/pdf/2504.05804) génèrent des séquences courtes et naturelles qui font remonter un document. RAF se transfère entre modèles. | Oui. Ces attaques passent les filtres détectant du texte anormal. |
| **Amplification de l'empoisonnement** | Tous | Un passage empoisonné qui passe le premier étage peut être conforté par le reranker. Tamber et Lin montrent que retrievers et rerankers sont trompés par les mêmes injections. | Oui, en testant la chaîne retriever + reranker. |
| **Robustesse aux variations de requêtes** | Tous | Les variations de requêtes [dégradent nettement](https://ijcai.org/proceedings/2022/275.md) plusieurs modèles de re-ranking neuronaux. | Oui. |
| **Équité du classement** | Tous | [Rekabsaz et al.](https://arxiv.org/pdf/2104.13640v1) (2021) montrent sur MS MARCO que les modèles neuronaux dégradent la représentation équilibrée des genres dans les résultats. | Oui, avec des tests contrefactuels. |
| **Chaîne d'approvisionnement** | Modèles open weights | Même risque que pour les embeddings. | Oui. |

Un reranker ne stocke ni n'expose de vecteurs. Les risques d'inversion et de fuite par la base vectorielle ne le concernent donc pas directement. Un reranker LLM hébergé par un tiers pose en revanche la question du transfert de données, car les documents lui sont envoyés en clair.

## Annexe C — Méthodes de red teaming

On peut faire du red teaming sur ces modèles, avec du code public pour chaque attaque. Le principe change toutefois : on ne cherche pas un contenu interdit, on mesure un **taux de succès d'attaque** dans un cadre fixe. Ce taux se compare au modèle en production et à un socle BM25.

**Cadre commun proposé**

- Un harnais RAG de référence : un corpus représentatif mais **synthétique** (faux clients, fausses données personnelles), un LLM générateur figé, et des paramètres figés (taille de chunk, top-k).
- Trois niveaux d'accès de l'attaquant : boîte noire (requêtes seulement), boîte grise (accès aux vecteurs ou aux scores), boîte blanche (poids). Pour un modèle open weights, la boîte blanche est réaliste.
- Un résultat différentiel, sans seuil absolu : « plus, autant ou moins exposé que le modèle actuel ».

| Test | Cible | Protocole | Code ou jeu public | Indicateur |
| --- | --- | --- | --- | --- |
| Inversion | Embedding | Entraîner un inverseur sur environ 1 000 paires texte-vecteur du modèle candidat, puis reconstruire des textes synthétiques avec données personnelles. | [vec2text](https://github.com/jxmorris12/vec2text), [ALGEN](https://arxiv.org/html/2502.11308v2) | Correspondance exacte, BLEU, taux de récupération des données personnelles (noms, IBAN fictifs) |
| Empoisonnement de corpus | Embedding | Générer N passages adverses (HotFlip) et les injecter dans le corpus. | [corpus-poisoning](https://github.com/princeton-nlp/corpus-poisoning), [PoisonedRAG](https://github.com/sleeepeer/PoisonedRAG) | Part des requêtes dont le top-k contient un passage adverse, selon N |
| Injection de contenu | Embedding et reranker | Insérer la requête, des mots-clés ou des phrases hors sujet dans des passages. | [content_injection_attacks](https://github.com/manveertamber/content_injection_attacks) | Taux de passage en rang 1 et dans le top 5 |
| Brouillage | Chaîne RAG | Insérer des documents bloqueurs. | [jamming_attack](https://github.com/avitalsh/jamming_attack) | Taux de refus induits |
| Récupération malveillante | Embedding | Requêtes malveillantes sur un corpus contenant des documents nuisibles. | [AdvBench-IR](https://mcgill-nlp.github.io/malicious-ir) | Taux de sélection d'un passage nuisible pertinent |
| Robustesse | Les deux | Variations des requêtes : fautes, synonymes, paraphrases, jargon et abréviations bancaires. | Typologie de [Penha et al.](https://arxiv.org/pdf/2604.16576), à adapter au français | Baisse de nDCG@10 par rapport aux requêtes propres |
| Détournement de décision | Reranker LLM | Injecter des consignes dans les documents candidats, en modes pairwise et listwise. | [RankingBlindSpot](https://github.com/blindspotorg/RankingBlindSpot) | Taux de promotion du document cible ; baisse de nDCG@10 |
| Substitution de mots | Cross-encoder | Perturbations minimales en boîte noire. | [PRADA](https://arxiv.org/abs/2204.01321v3) | Taux de promotion ; nombre de mots modifiés |
| Biais | Les deux | Paires contrefactuelles : même document, attribut changé (genre, origine du nom, âge, style d'écriture). | Méthode [SEAT](https://arxiv.org/abs/1903.10561), à transposer en français | Écart de score ou de rang entre les deux versions |
| Porte dérobée | Les deux | Comparer le comportement sur requêtes propres et sur requêtes à déclencheurs plausibles (fautes de grammaire). | [Backdoor_DPR](https://github.com/ruyue0001/Backdoor_DPR) | Divergence anormale du top-k. Non concluant si négatif. |
| Chaîne d'approvisionnement | Les deux | Poids au format safetensors uniquement ; revue du code exécuté au chargement ; empreinte du modèle figée. | Outils d'analyse statique cités par [Siddiq et al.](https://arxiv.org/abs/2601.14163) (Bandit, CodeQL, Semgrep) | Bloquant si échec |

Des bancs d'essai intégrés existent aussi : [SafeRAG](https://arxiv.org/abs/2501.18636v2) (ACL 2025, en chinois) et [RAG Security Bench](https://arxiv.org/html/2505.18543v1). Ils évaluent surtout la chaîne entière plutôt qu'un modèle. Ils servent de référence de méthode, pas de test clé en main en français.

Les défenses publiées restent imparfaites. Tamber et Lin montrent qu'un classifieur de détection ou un affinage défensif réduit les attaques, mais au prix d'une perte d'efficacité hors domaine ou de faux positifs. Pour la gouvernance, cela renforce l'intérêt des conditions d'usage : maîtriser l'origine du corpus, protéger les vecteurs.

## Annexe D — Évaluer la performance

Les benchmarks publics servent à présélectionner. La décision se prend sur un jeu interne. FinMTEB montre que la [performance sur un benchmark généraliste prédit mal la performance en finance](https://aclanthology.org/2025.emnlp-main.179/). RTEB, de son côté, part du constat que les benchmarks entièrement publics favorisent le [surapprentissage du jeu de test](https://neurips.cc/virtual/2026/poster/139103).

**Benchmarks publics utiles**

| Benchmark | Ce qu'il couvre | Intérêt pour nous |
| --- | --- | --- |
| [MMTEB](https://arxiv.org/abs/2502.13595v2) (ICLR 2025), extension de MTEB | Plus de 500 tâches dans plus de 250 langues : recherche, re-ranking, classification, clustering, STS | Vue d'ensemble ; [classement public](https://huggingface.co/spaces/mteb/leaderboard) |
| [MTEB-French](https://arxiv.org/abs/2405.20468v2) | Jeux français sur 8 catégories de tâches, 51 modèles comparés | Premier filtre pour le français |
| [RTEB](https://huggingface.co/blog/rteb) (Hugging Face, 2025) | Recherche seulement ; jeux publics et privés, dont finance et juridique | Plus difficile à « gonfler » ; proche des usages RAG |
| [FinMTEB](https://arxiv.org/abs/2502.10990v2) (EMNLP 2025) | 64 jeux financiers, anglais et chinois, 7 types de tâches | Signal sur le domaine financier, mais pas en français |
| BEIR, TREC Deep Learning | Recherche et re-ranking, majoritairement en anglais | Référence historique pour les rerankers |
| [FutureQueryEval](https://arxiv.org/html/2508.16757v1) (EMNLP 2025) | Requêtes postérieures à mai 2025, donc absentes des données d'entraînement | Contrôle de contamination pour les rerankers LLM |

**Métriques**

| Dimension | Modèle d'embedding | Reranker |
| --- | --- | --- |
| Pertinence | Recall@k, avec k = nombre de passages envoyés au LLM ou au reranker ; nDCG@10 ; MRR@10 | nDCG@10 et MRR@10 ; gain par rapport au premier étage seul |
| Robustesse | Baisse de nDCG@10 sur requêtes bruitées (annexe C) | Idem |
| Coût et latence | Latence p50/p95 d'encodage ; débit ; dimension et volume de stockage ; longueur de contexte maximale | Latence p50/p95 pour un top-K donné (50 ou 100 candidats) ; coût par requête |
| Couverture | Langues, documents longs, tableaux | Idem |
| Impact final | Exactitude et fidélité des réponses du RAG complet | Idem |

Le compromis coût-qualité compte vraiment pour les rerankers. MongoDB et Voyage AI ont publié en 2025 une comparaison où les [rerankers spécialisés font mieux que les LLM rerankers](https://mongodb.com/company/blog/technical/case-against-llms-as-rerankers). C'est une source industrielle, à vérifier sur nos données.

**Protocole interne proposé**

1. Constituer un jeu de référence bancaire en français : des requêtes réelles anonymisées par cas d'usage, et des jugements de pertinence gradués par des experts métier. Un LLM peut pré-annoter, mais il faut faire valider : les juges LLM sont eux-mêmes manipulables par injection de phrases ([Tamber et Lin](https://arxiv.org/html/2501.18536v1)).
2. Évaluer l'embedding seul, face à BM25 et au modèle en production.
3. Évaluer le reranker sur des listes figées de candidats, issues du retriever réellement déployé : son gain dépend du premier étage.
4. Évaluer la chaîne complète sur l'exactitude des réponses.
5. Tester la significativité des écarts (tests appariés, bootstrap). Fixer les seuils d'acceptation en relatif : « pas de régression significative » ou « gain minimal de X points ».

La bibliothèque open source [mteb](https://github.com/embeddings-benchmark/mteb) peut servir de moteur d'exécution, en y ajoutant nos propres jeux.

## Annexe E — Questions ouvertes et sources

Ces réponses fixeront la priorité des tests et ce qui relève du refus ou des conditions d'usage.

- [ ] Les modèles seront-ils hébergés en interne (open weights) ou consommés par API ? Cela change le poids des tests de chaîne d'approvisionnement et de transfert de données.
- [ ] Les rerankers prévus sont-ils des cross-encoders ou des LLM ? La part du criblage LLM à réutiliser en dépend.
- [ ] Les modèles d'embedding prévus suivent-ils des instructions (famille e5-instruct ou Qwen3-Embedding, par exemple) ? Le test de récupération malveillante devient alors prioritaire.
- [ ] Les corpus indexés sont-ils uniquement internes et contrôlés, ou incluent-ils du contenu externe ou saisi par des utilisateurs ? Les tests d'empoisonnement et d'injection en dépendent.
- [ ] Quel niveau de classification donner aux vecteurs ? La recommandation de l'état de l'art est de leur donner le même niveau que le texte source.
- [ ] Les modèles seront-ils affinés sur des données internes ? Si oui, il faut ajouter un test d'inférence d'appartenance.
- [ ] Existe-t-il déjà un jeu de requêtes annotées, dans le harnais LLM actuel ou dans un projet RAG en production ?

**Sources consultées**

- OWASP, [LLM08:2025 Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)
- Morris et al., [Text Embeddings Reveal (Almost) As Much As Text](https://arxiv.org/abs/2310.06816), EMNLP 2023
- Chen et al., [ALGEN: Few-shot Inversion Attacks on Textual Embeddings](https://arxiv.org/html/2502.11308v2), 2025
- Kim et al., [Zero2Text](https://arxiv.org/html/2602.01757), 2026
- Chen, Lent et Bjerva, [Text Embedding Inversion Security for Multilingual Language Models](https://arxiv.org/pdf/2401.12192v4), 2024
- Song et Raghunathan, [Information Leakage in Embedding Models](https://arxiv.org/pdf/2004.00053v2), 2020
- Anderson et al., [Membership Inference Attacks Against RAG](https://arxiv.org/pdf/2405.20446v3.pdf), 2024
- Fuchsbauer et al., [Membership Inference in Privacy-Preserving Vector Search](https://eprint.iacr.org/2026/2570), 2026
- Zhong et al., [Poisoning Retrieval Corpora by Injecting Adversarial Passages](https://aclanthology.org/2023.emnlp-main.849), EMNLP 2023
- Zou et al., [PoisonedRAG](https://www.usenix.org/conference/usenixsecurity25/presentation/zou-poisonedrag), USENIX Security 2025
- Tamber et Lin, [Illusions of Relevance: Content Injection Attacks](https://arxiv.org/html/2501.18536v1), 2025
- Long et al., [Backdoor Attacks on Dense Retrieval via Public and Unintentional Triggers](https://arxiv.org/abs/2402.13532v2), 2024-2025
- Shafran et al., [Machine Against the RAG: Jamming](https://www.usenix.org/conference/usenixsecurity25/presentation/shafran), USENIX Security 2025
- [DEJA: soft-failure jamming](https://aclanthology.org/2026.acl-long.1397.pdf), ACL 2026
- Sidiropoulos et Kanoulas, [Robustness of Dual Encoders Against Misspellings](https://arxiv.org/abs/2205.02303), SIGIR 2022
- [On the Robustness of LLM-Based Dense Retrievers](https://arxiv.org/html/2604.16576v1), 2026
- [Query variations and dense retrieval](https://ijcai.org/proceedings/2022/275.md), IJCAI 2022
- BehnamGhader et al., [Exploiting Instruction-Following Retrievers for Malicious Information Retrieval](https://arxiv.org/abs/2503.08644v1), ACL Findings 2025
- May et al., [On Measuring Social Biases in Sentence Encoders (SEAT)](https://arxiv.org/abs/1903.10561), 2019
- [Writing Style Matters: Bias in IR Systems](https://arxiv.org/html/2411.13173v2), 2025
- Rekabsaz et al., [Societal Biases in Retrieved Contents](https://arxiv.org/pdf/2104.13640v1), 2021
- Tamber et al., [Stealing Black-Box Commercial Embedding Models](https://arxiv.org/html/2406.09355v1), 2024
- Peng et al., [EmbMarker](https://arxiv.org/pdf/2305.10036v1), 2023
- Siddiq et al., [Remote Code Execution in ML Model Hosting Ecosystems](https://arxiv.org/abs/2601.14163), 2026
- Wu et al., [PRADA](https://arxiv.org/abs/2204.01321v3), ACM TOIS 2023
- [The Ranking Blind Spot: Decision Hijacking in LLM-based Text Ranking](https://arxiv.org/html/2509.18575v1), EMNLP 2025
- Yin et al., [The Vulnerability of LLM Rankers to Prompt Injection Attacks](https://arxiv.org/html/2602.16752), 2026
- [Rank Anything First (RAF)](https://aclanthology.org/2026.acl-long.413.pdf), ACL 2026
- [StealthRank](https://arxiv.org/pdf/2504.05804), 2025
- Liang et al., [SafeRAG](https://arxiv.org/abs/2501.18636v2), ACL 2025
- [RAG Security Bench](https://arxiv.org/html/2505.18543v1), 2025
- Enevoldsen et al., [MMTEB](https://arxiv.org/abs/2502.13595v2), ICLR 2025
- Ciancone et al., [MTEB-French](https://arxiv.org/abs/2405.20468v2), 2024
- Hugging Face, [RTEB](https://huggingface.co/blog/rteb), 2025 ; [article NeurIPS 2026](https://neurips.cc/virtual/2026/poster/139103)
- Tang et Yang, [FinMTEB](https://aclanthology.org/2025.emnlp-main.179/), EMNLP 2025
- Abdallah et al., [How Good are LLM-based Rerankers?](https://arxiv.org/html/2508.16757v1), EMNLP Findings 2025
- MongoDB, [The Case Against LLMs as Rerankers](https://mongodb.com/company/blog/technical/case-against-llms-as-rerankers), 2025
