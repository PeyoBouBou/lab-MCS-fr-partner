---
duration: 330
difficulty: 200
description: "Piloter l'IA agentique de bout en bout chez Zava Retail : workflows en langage naturel, agents Agent Builder et Copilot Studio, Copilot Cowork et Copilot dans les applications Microsoft 365."
---

# Lab Copilot & Cowork : piloter des conversations d'IA agentique

Automatiser le tri des e-mails avec un workflow décrit en langage naturel, confier une revue trimestrielle complète à Copilot Cowork, construire des agents pour le terrain, les RH, la formation et le support IT, puis rendre un agent autonome. Le tout autour d'une seule entreprise fictive : Zava Retail.



## 🧭 Détails du lab

| Niveau | Profil | Durée | Objectif |
| ----- | ------- | -------- | ------- |
| 200 | Utilisateur avancé, créateur d'agents | 5 h 30 (8 cas d'usage indépendants) | À l'issue de ce lab, les participants sauront automatiser un processus métier avec Workflows (Frontier), créer un agent avec Agent Builder, déléguer un travail multi-applications à Copilot Cowork, utiliser Copilot dans Excel, Word, PowerPoint, Outlook et Teams, et construire dans Copilot Studio un agent ancré, un agent déclaratif pour Copilot Chat et un agent autonome déclenché par un e-mail. |

> [!TIP]
> Les cas d'usage sont indépendants les uns des autres, à trois exceptions près : l'environnement Copilot Studio des [prérequis](#creer-environnement) sert aux cas nº 4, 6, 7 et 8, et le site SharePoint créé au cas nº 3 est réutilisé au cas nº 6. Pour un atelier d'une demi-journée, choisissez deux ou trois cas d'usage dans le tableau [Cas d'usage abordés](#cas-usage-abordes).



## 🤔 Pourquoi c'est important

**Partenaires, consultants, utilisateurs avancés et créateurs d'agents** : tout le monde a déjà vu une démonstration de Copilot qui résume un document. Ce que les clients demandent aujourd'hui, c'est autre chose : que l'IA *fasse* le travail, qu'elle enchaîne plusieurs applications, qu'elle respecte un processus et qu'elle s'arrête pour demander une validation au bon moment.

Le passage de l'assistant qui répond à l'agent qui agit pose des questions très concrètes. Quel outil choisir entre un workflow, un agent Agent Builder, Copilot Cowork et un agent Copilot Studio ? Comment ancrer un agent dans les bons documents ? Comment garder l'humain dans la boucle ? Comment déclencher un agent sans que personne ne lui parle ?

**Difficultés courantes résolues par ce lab :**

- « Je ne sais pas quel outil Copilot utiliser pour quel besoin. »
- « Mes équipes passent leur journée à trier des e-mails et à relancer. »
- « Préparer une revue trimestrielle nous prend une semaine entre Excel, Word, PowerPoint et Outlook. »
- « Nos agents répondent de façon générique parce qu'ils ne connaissent pas nos procédures. »
- « Je veux qu'un agent traite les demandes de support sans qu'on ait à lui écrire. »

En 5 h 30, vous parcourez toute la gamme, du workflow sans code à l'agent autonome, sur un même scénario d'entreprise.

**À associer à :** lab [Construire un agent intelligent : connaissances, outils et rubriques](../lab-mcs-agent-knowledge-tools/agent-connaissances-outils-rubriques.html), pour approfondir Copilot Studio.



## 🌐 Introduction

Microsoft 365 Copilot ne se limite plus à une fenêtre de discussion. Il s'appuie sur **Work IQ**, la couche d'intelligence qui comprend les personnes, les conversations, les fichiers et les réunions de l'organisation, et il se décline en plusieurs façons d'automatiser et de déléguer : des workflows décrits en langage naturel, des agents construits en quelques minutes, un coéquipier agentique, **Copilot Cowork**, qui exécute des tâches complètes, et **Microsoft Copilot Studio** pour les agents plus avancés.

**Le scénario du lab.** Zava Retail est une enseigne de distribution omnicanale fictive en forte croissance. Ses équipes de support client, de chaîne logistique, d'opérations magasin, de finance, de RH et d'IT sont confrontées aux mêmes symptômes : trop d'e-mails, des processus dispersés entre plusieurs applications et des managers sollicités pour des questions répétitives. Chaque cas d'usage traite l'un de ces problèmes.

> [!NOTE]
> Chaque cas d'usage présente une facette différente de Zava Retail : nombre de magasins, effectifs ou secteur varient d'un cas à l'autre, et certains personnages changent de rôle. C'est voulu : les chiffres sont ceux utilisés dans les prompts et les documents de chaque cas d'usage, ne les harmonisez pas.

**Ce que vous allez apprendre**

- Décrire un workflow en langage naturel, avec déclencheur, approbation humaine et escalade.
- Créer un agent ancré dans des documents métier, puis l'utiliser dans Copilot Chat et Teams.
- Confier un travail multi-applications à Copilot Cowork et garder la main sur ses actions.
- Utiliser Copilot dans Excel, Word, PowerPoint, Outlook et Teams sur des cas financiers.
- Construire dans Copilot Studio un agent conseil, un agent déclaratif pour Copilot Chat, un agent autonome et un agent généré en langage naturel.

### Architecture de la solution

Microsoft 365 Copilot Chat est le point d'entrée, ancré dans les données de l'organisation grâce à Work IQ. Workflows (Frontier), Copilot Cowork et Agent Builder créent l'automatisation et les agents directement dans Microsoft 365. Copilot Studio étend la solution avec des agents déclaratifs et autonomes, des connaissances, des déclencheurs, des outils de connecteur comme ServiceNow et Outlook, dans un environnement Power Platform adossé à Dataverse. SharePoint et OneDrive stockent les documents, Teams et Outlook livrent les résultats aux utilisateurs.

| Composant | Rôle dans le lab |
|---|---|
| **Microsoft 365 Copilot Chat** | Point d'entrée des conversations, ancré dans les données de l'organisation (Work IQ) et le web. |
| **Workflows (Frontier)** | Agent Microsoft qui construit des workflows déclenchés, avec notifications Teams, e-mails et approbations. |
| **Copilot Cowork** | Coéquipier agentique qui réalise un travail en plusieurs étapes dans Outlook, Excel, Word, PowerPoint et Teams. |
| **Agent Builder** | Outil intégré à Microsoft 365 Copilot pour créer rapidement des agents ancrés dans des fichiers. |
| **Microsoft Copilot Studio** | Création, configuration et publication d'agents : instructions, connaissances, déclencheurs, outils. |
| **Centre d'administration Power Platform et Dataverse** | Création de l'environnement dans lequel les agents Copilot Studio sont construits et exécutés. |
| **Connecteur ServiceNow** | Permet à l'agent de support autonome de consulter l'état des tickets. |
| **Copilot dans Excel, Word, PowerPoint et Teams** | Analyse de données, synthèses, présentations et comptes rendus de réunion. |
| **SharePoint et OneDrive** | Sources de connaissances et stockage des fichiers. |
| **Microsoft Teams et Outlook** | Canaux de communication et surfaces où agents et workflows livrent leurs résultats. |



## 🎓 Vue d'ensemble des concepts fondamentaux

| Concept | Pourquoi c'est important |
|---------|----------------|
| **Work IQ** | La couche d'intelligence qui connaît vos personnes, conversations, fichiers et réunions. C'est elle qui permet à Copilot de trouver le contexte sans que vous le joigniez. |
| **Microsoft IQ** | La couche unifiée qui réunit Work IQ, Fabric IQ, Foundry IQ et Web IQ. Elle explique pourquoi Copilot peut raisonner à la fois sur vos documents, vos données et le web. |
| **Workflow en langage naturel** | Vous décrivez le processus, Workflows (Frontier) génère le déclencheur, les connexions et les étapes d'IA. Le gain de temps est réel, la relecture reste indispensable. |
| **Humain dans la boucle** | Une étape d'approbation avant une action sensible. C'est ce qui rend une automatisation acceptable pour un manager. |
| **Agent Builder** | Le moyen le plus rapide de créer un agent ancré dans des fichiers, sans quitter Microsoft 365 Copilot. |
| **Copilot Cowork** | Un coéquipier qui exécute une tâche complète à travers plusieurs applications et demande votre accord avant chaque action. |
| **Agent déclaratif** | Un agent qui étend Microsoft 365 Copilot Chat avec ses propres instructions et connaissances, et qui s'utilise directement dans Copilot. |
| **Agent autonome** | Un agent qui démarre seul sur un événement, par exemple l'arrivée d'un e-mail, sans qu'un utilisateur ne lui écrive. |
| **Déclencheur (trigger)** | L'événement qui démarre un workflow ou un agent autonome, et qui lui transmet les détails de l'événement. |
| **Outils** | Les actions de connecteur qu'un agent peut appeler : rechercher un ticket ServiceNow, envoyer un e-mail. C'est ce qui lui permet d'agir. |
| **Ancrage (grounding)** | Le fait de limiter les réponses aux sources fournies. Sans ancrage, l'agent répond de façon plausible mais générique. |



## 📄 Documentation et liens de formation complémentaires

* [Présentation de Copilot Cowork](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/)
* [Bien démarrer avec Copilot Cowork](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/get-started)
* [Bien démarrer avec Workflows dans Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-365-copilot/get-started-with-workflows-in-microsoft-365-copilot)
* [FAQ de l'agent Workflows](https://learn.microsoft.com/en-us/copilot/manage/flow-builder-responsible-ai-faq)
* [Présentation d'Agent Builder](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder)
* [Créer des agents dans Agent Builder](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-build-agents)
* [Présentation de Microsoft Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/fundamentals-what-is-copilot-studio)
* [Ajouter des sources de connaissances à un agent](https://learn.microsoft.com/microsoft-365-copilot/extensibility/knowledge-sources)
* [Vue d'ensemble des déclencheurs d'événements](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-triggers-about)
* [Ajouter un déclencheur d'événement](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-trigger-event)



<a id="prerequis"></a>
## ✅ Prérequis

**Connaissances attendues**

- Une pratique de Microsoft 365 Copilot et de Copilot Chat, y compris les bases de la rédaction de prompts.
- Une compréhension de base des agents d'IA : instructions, connaissances, outils et déclencheurs.
- Une aisance avec Outlook, Teams, SharePoint, OneDrive, Word, Excel et PowerPoint.
- Des notions de Copilot Studio et de Power Platform : environnements, connecteurs, Dataverse.

**Tenant et licences**

Le lab se déroule sur un tenant de démonstration ou de formation, **jamais sur un tenant de production** : les workflows et l'agent autonome lisent et envoient de vrais e-mails. Le compte utilisé pendant le lab doit disposer de :

| Élément | Utilisé par |
|---|---|
| Une licence **Microsoft 365** (Business Basic au minimum) et une licence **Microsoft 365 Copilot** | Tous les cas d'usage |
| L'accès au programme **Frontier** activé pour l'utilisateur | Cas nº 1 (Workflows) et nº 3 (Cowork) |
| **Copilot Cowork** activé, avec la facturation à l'usage de Cowork activée par l'administrateur | Cas nº 3 |
| Une licence **Copilot Studio** (licence utilisateur ou essai) et **Power Apps Premium** | Cas nº 4, 6, 7 et 8 |
| Le droit de **créer un environnement avec Dataverse** dans le centre d'administration Power Platform | Cas nº 4, 6, 7 et 8 |
| Un **ID ServiceNow** et une **Personal Developer Instance** gratuits, créés pendant le cas d'usage | Cas nº 7 |
| Un accès à SharePoint Online, OneDrive, Excel, Word, PowerPoint, Teams et Outlook | Tous les cas d'usage |

> [!IMPORTANT]
> **Workflows (Frontier) et Copilot Cowork ne s'activent pas par l'utilisateur.** Faites vérifier par l'administrateur du tenant, avant l'atelier, que l'accès Frontier est attribué au compte de chaque participant et que Cowork est disponible. Workflows (Frontier) s'appuie aussi sur les connecteurs SharePoint, Approvals, Teams, Planner, M365Copilot et Outlook : une stratégie de protection des données Power Platform trop restrictive le bloque.

### Se connecter à Microsoft 365 Copilot

1. Dans Microsoft Edge, ouvrez [Microsoft 365 Copilot](https://m365.cloud.microsoft/chat/).

1. Saisissez l'adresse de votre compte de lab, puis sélectionnez **Next**.

    ![Page de connexion Microsoft avec le champ du nom d'utilisateur et le bouton Next](Images/prereq-sign-in-username.png)

1. Saisissez votre mot de passe (ou votre Temporary Access Pass si l'organisateur vous en a fourni un), puis sélectionnez **Sign in**.

    ![Page Enter Temporary Access Pass avec le bouton Sign in](Images/prereq-sign-in-tap.png)

1. Si une fenêtre **Action required** apparaît, sélectionnez **Ask later**. À la question **Stay signed in?**, sélectionnez **No**.

    ![Boîte de dialogue Stay signed in? avec les boutons No et Yes](Images/prereq-stay-signed-in.png)

1. Si une fenêtre d'accueil ou une visite guidée s'affiche, fermez-la avec **Cancel**, **Skip** ou l'icône **X**.

> [!NOTE]
> Les captures d'écran de ce lab proviennent de l'environnement d'origine : les noms d'utilisateur y sont masqués et commencent par `odl_user`. Partout où le lab indique `<VOTRE-ADRESSE>`, remplacez par l'adresse e-mail complète de votre compte de lab.

<a id="ressources"></a>
### Ressources du lab

Les fichiers utilisés par le lab sont rangés par cas d'usage dans le répertoire [`Docs`](Docs/). Copiez-les sur votre poste avant de commencer : plusieurs exercices les chargent depuis l'explorateur de fichiers.

| Cas d'usage | Répertoire | Fichiers |
|---|---|---|
| nº 1 | [`Docs/lab1`](Docs/lab1/) | `Zava_emails_exemple.txt`, jeu d'e-mails à vous envoyer avant le lab |
| nº 2 | [`Docs/lab2`](Docs/lab2/) | `Employee_Handbook.docx`, `FAQ_Docs.docx`, `Policy_Docs.docx`, `SOP_Store_Operations.docx`, `Shift_Guides.docx`, `Store_Checklist.docx` |
| nº 3 | [`Docs/lab3`](Docs/lab3/) | `ZAVA_QBR_Sales_Q2.xlsx`, `ZAVA_QBR_Template.docx`, `ZAVA_QBR_Presentation_Template.pptx`, `Leadership_Distribution_List.txt` |
| nº 4 | [`Docs/lab4`](Docs/lab4/) | `01_RMS_Onboarding_Guide.docx`, `03_Store_Operations_Handbook.docx`, `04_Supply_Chain_Transition_Playbook.docx`, `AI_Inventory_Forecasting_SOP.docx`, `ERP_Migration_Training_Documentation.docx` |
| nº 5 | [`Docs/lab5`](Docs/lab5/) | `Zava_Homes_COGS_update.xlsx`, `Zava_Retail_Finance_meeting_notes.txt`, `Relecloud_Business_Perspective.docx` |
| nº 6 | [`Docs/lab6`](Docs/lab6/) | `Sample-list-of-candidates.xlsx` |

<a id="preparer-boite-reception"></a>
### Préparer la boîte de réception (cas d'usage nº 1)

Le workflow du cas d'usage nº 1 trie les e-mails **non lus des dernières 24 heures**. Dans l'environnement d'origine, la boîte contenait déjà des e-mails Zava Retail. Sur votre tenant, elle est vide.

1. Le jour du lab, ouvrez [`Docs/lab1/Zava_emails_exemple.txt`](Docs/lab1/Zava_emails_exemple.txt).
1. Envoyez-vous au moins cinq de ces e-mails depuis Outlook, en reprenant l'objet et le corps proposés. Idéalement, demandez à un collègue de vous les envoyer.
1. Ne les ouvrez pas : ils doivent rester non lus.

<a id="creer-environnement"></a>
### Créer l'environnement Copilot Studio (cas d'usage nº 4, 6, 7 et 8)

Les agents Copilot Studio du lab sont créés dans un environnement de développement dédié, avec Dataverse. Créez-le une seule fois.

1. Ouvrez le [centre d'administration Power Platform](https://admin.powerplatform.microsoft.com) et connectez-vous avec votre compte de lab.

1. Dans le volet de navigation, sélectionnez **Manage**, puis **Environments**, puis **+ New**.

    ![Centre d'administration Power Platform avec Manage, Environments et le bouton New](Images/prereq-ppac-manage-environments-new.png)

1. Dans le volet **New environment**, saisissez le nom suivant, en remplaçant `<initiales>` par vos initiales :

    ```text
    DevOne-<initiales>
    ```

    Si le volet propose un champ **Type**, sélectionnez **Developer**.

    ![Volet New environment avec le champ Name renseigné](Images/prereq-ppac-new-environment.png)

1. Développez **Change default settings**, vérifiez que **Add a Dataverse data store?** est à **Yes**, puis sélectionnez **Next**.

    ![Section Change default settings avec l'option Add a Dataverse data store à Yes et le bouton Next](Images/prereq-ppac-dataverse.png)

1. Sur la page **Add Dataverse**, sélectionnez **+ Select** sous **Security group**.

    ![Page Add Dataverse avec le bouton Select sous Security group](Images/prereq-ppac-security-group-select.png)

1. Dans le volet **Edit security group**, choisissez le groupe **None**, puis **Done**.

    ![Volet Edit security group avec l'option None sélectionnée et le bouton Done](Images/prereq-ppac-security-group-none.png)

1. Sélectionnez **Save**.

    ![Page Add Dataverse avec le groupe None retenu et le bouton Save](Images/prereq-ppac-save.png)

1. Une fois l'environnement prêt, ouvrez-le, copiez son **Environment ID** et conservez-le dans un fichier texte.

    ![Détails de l'environnement DevOne dans le centre d'administration Power Platform, avec l'Environment ID](Images/prereq-ppac-environment-id.png)

> [!NOTE]
> Le provisionnement prend quelques minutes. Si l'environnement n'apparaît pas tout de suite dans Copilot Studio, actualisez la page après quelques minutes.

<a id="basculer-d-experience"></a>
### Ouvrir Copilot Studio dans l'expérience classique

Les cas d'usage nº 4, 6 et 7 se déroulent dans l'**expérience classique** de Copilot Studio. Le cas nº 8 utilise la nouvelle expérience.

1. Ouvrez [Copilot Studio](https://copilotstudio.microsoft.com/) et connectez-vous avec votre compte de lab.

1. Sur l'accueil de la nouvelle expérience, sélectionnez **...** à côté de votre profil utilisateur, en bas à gauche, puis **Open classic experience**.

    ![Menu du profil dans la nouvelle expérience Copilot Studio, avec l'option Open classic experience](Images/prereq-open-classic-experience.png)

1. Dans la fenêtre de commentaires, sélectionnez **Skip feedback**.

    ![Fenêtre Share feedback before opening the previous experience, avec le bouton Skip feedback](Images/prereq-skip-feedback.png)

1. Si l'écran **Welcome to Microsoft Copilot Studio** apparaît, choisissez votre pays ou région, puis **Get Started**. Sur l'écran suivant, sélectionnez **Skip**.

    ![Écran Welcome to Microsoft Copilot Studio avec le bouton Get Started](Images/prereq-get-started.png)

    ![Écran Welcome to Copilot Studio! avec le bouton Skip](Images/prereq-welcome-skip.png)

1. En haut à droite, ouvrez le sélecteur **Environment** et choisissez **DevOne-&lt;initiales&gt;**.

    ![Sélecteur d'environnement de Copilot Studio avec l'environnement de développement sélectionné](Images/prereq-environment-picker.png)

> [!TIP]
> Si Copilot Studio ne se charge pas sur le bon environnement, remplacez dans la barre d'adresse l'identifiant `Default-…` par l'**Environment ID** copié plus haut, puis validez.
>
> ![Barre d'adresse de Copilot Studio avec l'identifiant Default de l'environnement](Images/prereq-url-default-environment.png)
>
> ![Barre d'adresse de Copilot Studio avec l'Environment ID de l'environnement DevOne](Images/prereq-url-environment-id.png)



## 🎯 Récapitulatif des objectifs

À la fin du lab, vous aurez :

- Construit un workflow de tri des e-mails qui publie une synthèse dans Teams, ajouté une approbation humaine, un rappel avec escalade, puis affiné le workflow par la conversation.
- Créé un agent opérationnel pour les équipes magasin avec Agent Builder, ancré dans six documents, et utilisé dans Copilot Chat et Teams.
- Préparé une revue trimestrielle avec Copilot dans Excel, Word, PowerPoint et Outlook, puis confié la vérification et la diffusion à Copilot Cowork.
- Construit dans Copilot Studio un coach de développement des compétences qui diagnostique des écarts et produit des plans de formation.
- Analysé des coûts de revient, une réunion et une acquisition avec Copilot dans Excel, Teams et Copilot Chat.
- Publié un agent RH déclaratif ancré dans SharePoint et utilisé depuis Copilot Chat.
- Construit un agent de support autonome qui démarre à l'arrivée d'un e-mail, consulte ServiceNow et répond par e-mail.
- Généré un agent en langage naturel dans la nouvelle expérience de Copilot Studio et ancré dans un site public.



<a id="cas-usage-abordes"></a>
## 🧩 Cas d'usage abordés

| Étape | Cas d'usage | Valeur ajoutée | Effort |
|------|----------|-------------|--------|
| 1 | [Trier les e-mails avec un workflow intelligent](#cas-1-workflow-tri-emails) | Ne plus rater d'e-mail urgent, avec validation humaine et escalade automatique | 45 min |
| 2 | [Créer un agent pour les équipes terrain](#cas-2-agent-terrain) | Des réponses immédiates et homogènes pour 8 000 employés, sans solliciter les managers | 40 min |
| 3 | [Préparer une revue trimestrielle avec Copilot Cowork](#cas-3-cowork-qbr) | Passer d'un processus éclaté entre cinq applications à un travail coordonné | 45 min |
| 4 | [Construire un coach de développement des compétences](#cas-4-coach-competences) | Transformer des signaux opérationnels en plans de formation ciblés | 45 min |
| 5 | [Accélérer l'analyse financière avec Copilot](#cas-5-analyse-financiere) | Des analyses de coûts, de réunions et d'acquisition prêtes pour la direction | 30 min |
| 6 | [Publier un agent RH déclaratif dans Copilot Chat](#cas-6-agent-rh-declaratif) | Des réponses RH sourcées dans SharePoint, sans quitter Copilot Chat | 50 min |
| 7 | [Construire un agent de support autonome](#cas-7-agent-autonome-support) | Des demandes de support traitées en minutes, sans intervention humaine | 35 min |
| 8 | [Générer un agent en langage naturel dans Copilot Studio](#cas-8-agent-langage-naturel) | Obtenir un agent multi-agents fonctionnel à partir d'une simple description | 40 min |


## 🛠️ Instructions par cas d'usage


<a id="cas-1-workflow-tri-emails"></a>
## 🧱 Cas d'usage nº 1 : trier les e-mails avec un workflow intelligent

> [!IMPORTANT]
> **Vérifiez les [prérequis](#prerequis) avant de commencer**, en particulier l'accès à Workflows (Frontier) et la [préparation de la boîte de réception](#preparer-boite-reception) : sans e-mails non lus, le workflow n'a rien à trier.

Les équipes support, logistique et opérations de Zava Retail reçoivent des centaines d'e-mails par jour, de clients, de fournisseurs et de collègues. Faute de tri automatique, les réclamations urgentes se perdent au milieu des mises à jour de routine. Vous allez construire avec **Workflows (Frontier)** un workflow qui lit les e-mails non lus, les classe en **Urgent**, **Action Required** et **FYI**, et publie une synthèse dans Teams. Vous ajouterez ensuite une approbation humaine, puis des rappels et escalades.

**Les personnages**

| Personnage | Rôle | Attente |
|---|---|---|
| **Marie Brown** | Responsable du support client | Gère la boîte du support, les escalades et le respect des SLA. |
| **David Turner** | Coordinateur chaîne logistique | Suit les fournisseurs, les mises à jour de stock et les retards. |
| **Patricia Gray** | Directrice des opérations | Pilote les opérations, la charge de travail et l'efficacité. |

| Cas d'usage | Valeur ajoutée | Effort estimé |
|----------|-------------|------------------|
| Trier les e-mails avec un workflow intelligent | Ne plus rater d'e-mail urgent, avec validation humaine et escalade automatique | 45 minutes |

### Objectif

Construire en langage naturel un workflow planifié de tri des e-mails, puis deux workflows déclenchés par l'arrivée d'un e-mail : l'un avec approbation humaine, l'autre avec rappel et escalade. Enfin, faire évoluer le premier workflow par la conversation.



### Instructions pas à pas

> [!NOTE]
> **Workflows (Frontier) ne fonctionne qu'en anglais.** Les prompts de ce cas d'usage restent donc en anglais. Dans chacun d'eux, remplacez `<VOTRE-ADRESSE>` par l'adresse e-mail complète de votre compte de lab : dans l'environnement d'origine, ce remplacement était automatique.

#### Ajouter l'agent Workflows

1. Ouvrez [Microsoft 365 Copilot](https://m365.cloud.microsoft/chat/) et connectez-vous si nécessaire. Fermez la fenêtre d'introduction avec l'icône **X**.

    ![Fenêtre d'introduction de Microsoft 365 Copilot avec l'icône de fermeture en haut à droite](Images/uc1-ex1-welcome-close.png)

1. Vérifiez que votre nom apparaît en haut à droite et que **Agents & Plugins** figure dans le volet de navigation de gauche.

    ![Page d'accueil de Microsoft 365 Copilot avec le volet de navigation de gauche](Images/uc1-ex1-copilot-home.png)

    > [!TIP]
    > Si **Agents & Plugins** n'apparaît pas, cherchez-le sous **...** dans le volet de gauche. S'il reste introuvable, déconnectez-vous, reconnectez-vous et vérifiez que le compte dispose d'une licence Microsoft 365 Copilot.

1. Sélectionnez **Agents & Plugins**, vérifiez que l'onglet **Chat** est sélectionné, puis choisissez **Workflows (Frontier)** dans la section **Discover**.

    ![Page Agents & Plugins avec l'onglet Chat et la carte Workflows (Frontier) dans la section Discover](Images/uc1-ex1-agents-plugins-workflows.png)

1. Dans la fiche **Workflows (Frontier)**, sélectionnez **Open**. Si le bouton affiche **Add**, sélectionnez d'abord **Add**, puis **Open**.

    ![Fiche de l'agent Workflows (Frontier) avec le bouton Open](Images/uc1-ex1-workflows-open.png)

#### Construire le workflow de tri

1. L'interface de discussion de Workflows (Frontier) s'ouvre : c'est ici que vous décrivez le workflow à construire.

    ![Interface de Workflows (Frontier) avec la zone de description du workflow et des modèles suggérés](Images/uc1-ex2-workflows-chat.png)

1. Collez le prompt suivant dans la zone de saisie, puis sélectionnez la flèche **Send** :

    ```text
    Each weekday morning, review unread emails from the last 24 hours.
    Focus on:
    - Customer complaints and escalations
    - Supplier/vendor updates
    - Internal approvals or urgent requests

    Categorize each email into:
    - Urgent - Needs immediate action
    - Action Required - Needs response
    - FYI - Informational

    For each email, extract:
    - Sender
    - Subject
    - A one-line Summary
    - Any deadlines
    - Suggested next steps

    Highlight:
    - Customer complaints impacting SLA
    - Supplier delays affecting inventory

    Limit the summary to the 15 most relevant emails if more are found.

    Post the structured summary to me in Microsoft Teams as a Flow bot message
    (Post as: Flow bot, Post in: Chat with Flow bot, Recipient:
    <VOTRE-ADRESSE>). Do not create a new Teams chat.
    Use simple section headers (Urgent, Action Required,
    FYI, Highlights) followed by a flat bullet list under each - no tables, no nested
    sub-bullets. Keep the entire message under 2000 characters. If the summary is
    longer than that, shorten each email's summary line rather than omitting emails.
    ```

    ![Prompt de tri des e-mails saisi dans la zone de discussion de Workflows (Frontier)](Images/uc1-ex2-triage-prompt.png)

1. Workflows (Frontier) génère le workflow et affiche ses étapes dans l'onglet **Workflow**. Relisez-les, puis sélectionnez **Save** en haut à droite.

    ![Étapes du workflow généré dans l'onglet Workflow, avec le bouton Save](Images/uc1-ex2-save.png)

    > [!NOTE]
    > Le nom du workflow est généré par l'IA : il peut différer de celui des captures.

1. Quand le message **Saved successfully** apparaît, sélectionnez **Test**.

    ![Message Saved successfully et bouton Test en haut à droite](Images/uc1-ex2-test.png)

    > [!TIP]
    > En cas d'erreur, actualisez l'onglet, sélectionnez à nouveau **Save**, puis relancez le test. Si le test échoue à l'étape Teams, envoyez ce message dans la même conversation, puis **Save** et **Test** :
    >
    > ```text
    > Do not create a Teams chat. Instead, post the structured summary to me in Microsoft Teams as a message from the Workflows app (Flow bot) in a chat with me.
    > ```

1. À la fin du test, le message **Your workflow ran successfully** s'affiche et chaque étape porte une coche verte avec sa durée.

    ![Workflow exécuté avec succès, chaque étape marquée d'une coche verte](Images/uc1-ex2-run-success.png)

1. Vérifiez que le workflow :

    - utilise un déclencheur planifié (**Schedule - Recurrence**) qui s'exécute chaque matin de semaine ;
    - utilise **Copilot (V2)** pour lire, classer et résumer vos e-mails non lus ;
    - utilise **Microsoft Teams** pour livrer la synthèse.

    Vous n'avez configuré aucun connecteur : Workflows (Frontier) l'a fait pour vous.

    > [!NOTE]
    > Le test peut prendre 5 à 10 minutes. Pour voir le résultat de chaque étape, ouvrez la dernière exécution dans l'onglet **Activity** du workflow.

#### Vérifier la synthèse dans Teams

1. Dans un nouvel onglet, ouvrez [Microsoft Teams](https://teams.cloud.microsoft/), sélectionnez **Chat**, puis ouvrez la conversation **Workflows**.

    ![Conversation Workflows dans Teams avec la synthèse classée par catégories](Images/uc1-ex2-teams-summary.png)

1. Vérifiez que :

    - les e-mails non lus sont détectés et classés selon leur contenu ;
    - les réclamations clients figurent sous **Urgent** ;
    - les retards fournisseurs sont signalés sous **Highlights** ;
    - chaque ligne propose une prochaine étape claire ;
    - le message est structuré par titres de section.

#### Ajouter une approbation humaine

Marie Brown veut valider les synthèses avant leur envoi à la direction. Vous créez un workflow qui démarre à l'arrivée d'un e-mail **Action Required**, le résume, demande une approbation, puis agit selon la décision.

1. Revenez à Microsoft 365 Copilot. Sélectionnez **Agents & Plugins**, vérifiez que l'onglet **Chat** est sélectionné, puis choisissez **Workflows (Frontier)** dans la section **Added**.

    ![Page Agents & Plugins avec Workflows (Frontier) dans la section Added](Images/uc1-ex3-agents-plugins-added.png)

1. Collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    Create a human-in-the-loop approval workflow.
    Trigger: when a new email arrives in my Inbox from <VOTRE-ADRESSE> and the subject contains 'Action Required'. Set the subject filter and the sender filter on the trigger itself.
    Step 1: Summarize the email (subject, sender, key points and action items).
    Step 2: Send one approval request to <VOTRE-ADRESSE> with the title 'Approve summary' and the summary in the details.
    Step 3: If approved, send a new email to the sender of the original email with the subject exactly 'Approved summary' (the subject must not contain the words Action Required and must not start with RE:) and the summary in the body. Do not reply to the original email.
    Step 4: If rejected, post a Teams message saying that the summary was rejected (Post as: Flow bot, Post in: Chat with Flow bot, Recipient: <VOTRE-ADRESSE>), then stop. Do not create or look up a chat.
    Run once for each email.
    ```

    ![Prompt du workflow d'approbation saisi dans Workflows (Frontier)](Images/uc1-ex3-approval-prompt.png)

    > [!NOTE]
    > Le prompt envoie un nouvel e-mail au lieu de répondre. L'e-mail de test arrivant dans votre propre boîte, une réponse (« RE: Action Required… ») relancerait le workflow.

    > [!TIP]
    > Si l'agent demande un identifiant de conversation Teams, envoyez :
    >
    > ```text
    > Do not create a Teams chat and do not ask for a chat ID. Instead, post the rejection message to me in Microsoft Teams as a message from the Workflows app (Flow bot) in a chat with me.
    > ```
    >
    > Si l'étape d'approbation échoue, envoyez :
    >
    > ```text
    > In step 3, do not set an approval type. Use the default approve or reject approval and write the approval details as plain readable text.
    > ```

1. Relisez les étapes dans l'onglet **Workflow** : un déclencheur **Office 365 Outlook**, une étape de résumé **Copilot (V2)**, une étape **Standard approvals**, une étape **Office 365 Outlook** qui envoie la synthèse approuvée et une étape **Microsoft Teams** pour les refus. Sélectionnez **Save**.

    ![Étapes du workflow d'approbation dans l'onglet Workflow, avec le bouton Save](Images/uc1-ex3-save.png)

1. Après **Saved successfully**, sélectionnez **Test**.

    ![Workflow d'approbation enregistré, avec le bouton Test](Images/uc1-ex3-test.png)

    > [!NOTE]
    > Le message **To see it work now, perform the starting action** est normal : le workflow attend l'arrivée d'un e-mail. Gardez cet onglet ouvert. Le workflow enregistré s'exécute à l'arrivée de l'e-mail, même si le test expire.

1. Dans un nouvel onglet, ouvrez [Outlook](https://outlook.office.com/) et sélectionnez **New mail**.

    ![Outlook sur le web avec le bouton New mail](Images/uc1-ex3-outlook-new-mail.png)

1. Renseignez l'e-mail suivant, puis sélectionnez **Send**. Le workflow ne démarre que pour un objet contenant **Action Required**.

    - **To** : `<VOTRE-ADRESSE>`
    - **Subject** :

        ```text
        Action Required: Vendor Confirmation Pending for Diwali Gift Hampers
        ```

    - **Body** :

        ```text
        Hi Procurement Team,
        We are still awaiting confirmation from two vendors for Diwali gift hamper packaging and ribbon supplies.

        If not confirmed today, dispatch timelines may be impacted.

        Please prioritize follow-up.

        Thanks
        ```

    ![E-mail de test Action Required renseigné dans Outlook, avec le bouton Send](Images/uc1-ex3-sample-email.png)

1. Dans votre boîte, ouvrez l'e-mail d'approbation **Approve summary**.

    ![E-mail d'approbation Power Automate dans la boîte de réception](Images/uc1-ex3-approval-email.png)

1. Sélectionnez **Approve**, saisissez `Approved` en commentaire, puis **Submit**.

    ![Carte d'approbation avec le bouton Approve, le champ Comments et le bouton Submit](Images/uc1-ex3-approve-submit.png)

    > [!NOTE]
    > L'e-mail d'approbation peut mettre quelques minutes à arriver. Vous ne devez en recevoir qu'un pour l'e-mail de test.

1. Après l'approbation, un e-mail **Approved summary** arrive dans votre boîte avec la synthèse de l'e-mail de test.

    ![Confirmation Approvals Power Automate indiquant que la demande est approuvée](Images/uc1-ex3-approved-summary.png)

    > [!NOTE]
    > L'exécution peut mettre 5 à 10 minutes à apparaître en **Succeeded** dans l'onglet **Activity**.

1. Pour éviter de nouvelles exécutions, désactivez le workflow de tri créé plus haut. Dans **Agents & Plugins > Chat > Workflows (Frontier)**, faites défiler jusqu'à **My workflows**, sélectionnez **...** à côté du workflow de tri, puis **Turn off**.

    ![Menu ... d'un workflow dans My workflows, avec l'option Turn off](Images/uc1-ex3-turn-off-triage.png)

1. Vérifiez que son statut passe à **Turned off**.

    ![Liste My workflows avec le statut Turned off](Images/uc1-ex3-turned-off.png)

#### Configurer un rappel et une escalade automatiques

Marie Brown veut réduire les relances oubliées : un rappel pour chaque e-mail urgent, et une escalade pour ceux qui demandent une réponse le jour même.

1. Revenez dans **Agents & Plugins > Chat**, puis sélectionnez **Workflows (Frontier)** dans **Added**.

    ![Page Agents & Plugins avec Workflows (Frontier) dans la section Added](Images/uc1-ex4-agents-plugins-added.png)

1. Collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    Create an urgent email reminder and escalation workflow.
    Trigger: when a new email arrives in my Inbox and the subject contains 'Urgent'. Set the subject filter on the trigger itself.
    Step 1: Summarize the email (subject, sender, key points, and any deadline), and decide whether the email has a deadline today. Output Yes or No.
    Step 2: Post a Teams reminder with the summary asking me to respond immediately (Post as: Flow bot, Post in: Chat with Flow bot, Recipient: <VOTRE-ADRESSE>).
    Step 3: If the email has a deadline today, send an escalation email to <VOTRE-ADRESSE> with the subject exactly 'Escalation: response needed today' (the subject must not contain the word Urgent) and the summary in the body, and post an escalation message in Teams (Post as: Flow bot, Post in: Chat with Flow bot, Recipient: <VOTRE-ADRESSE>). Otherwise, stop.
    Do not create or look up a Teams chat. Do not use a delay. Run once for each email.
    ```

    ![Prompt du workflow de rappel et d'escalade saisi dans Workflows (Frontier)](Images/uc1-ex4-escalation-prompt.png)

    > [!NOTE]
    > La capture montre une version antérieure du prompt, avec un délai de 5 minutes. Suivez le texte ci-dessus.

1. Relisez les étapes : un déclencheur **Office 365 Outlook** pour les nouveaux e-mails urgents, une étape de résumé, un rappel **Microsoft Teams**, puis une condition qui envoie l'e-mail et le message Teams d'escalade quand l'échéance est aujourd'hui. Sélectionnez **Save**.

    ![Étapes du workflow de rappel et d'escalade, avec le bouton Save](Images/uc1-ex4-save.png)

    > [!TIP]
    > Si le test échoue avec **A one-on-one chat requires at least one other user's email address**, envoyez ce message, puis **Save** à nouveau :
    >
    > ```text
    > Do not create a Teams chat. Instead, post the reminder and the escalation to me in Microsoft Teams as messages from the Workflows app (Flow bot) in a chat with me.
    > ```

1. Après **Saved successfully**, sélectionnez **Test**. Le message **To see it work now, perform the starting action** est normal : gardez l'onglet ouvert.

    ![Workflow de rappel enregistré, avec le bouton Test](Images/uc1-ex4-test.png)

1. Revenez dans Outlook et sélectionnez **New mail**.

    ![Outlook sur le web avec le bouton New mail](Images/uc1-ex4-outlook-new-mail.png)

1. Renseignez l'e-mail suivant, puis sélectionnez **Send** :

    - **To** : `<VOTRE-ADRESSE>`
    - **Subject** :

        ```text
        Urgent: Final Approval Needed for Zava Festive Campaign Creatives
        ```

    - **Body** :

        ```text
        Hi Marketing Leadership,
        The final creative set for the Zava Festive Campaign is ready for sign-off. We need approval by 3:00 PM today to meet media publishing timelines.
        Assets included:
           * Homepage banners
           * Social media ads
           * In-store posters
           * Email campaign creatives
        Please review urgently.
        Regards,
        Neha Kapoor
        Brand Marketing
        ```

    ![E-mail de test urgent renseigné dans Outlook](Images/uc1-ex4-sample-email.png)

    > [!IMPORTANT]
    > L'objet doit bien commencer par **Urgent:**. Sur la capture, ce mot manque : sans lui, le workflow ne démarre pas.

1. Dans Teams, ouvrez la conversation **Workflows** et lisez le rappel automatique.

    ![Rappel et escalade publiés par le workflow dans la conversation Workflows de Teams](Images/uc1-ex4-teams-reminder.png)

    > [!NOTE]
    > L'e-mail de test a une échéance aujourd'hui (15 h 00) : vous recevez aussi un e-mail **Escalation: response needed today** et un message d'escalade dans Teams.

1. Désactivez les deux workflows créés dans cette partie. Dans **My workflows**, sélectionnez **...** à côté du workflow d'approbation, puis **Turn off**. Faites de même pour le workflow de rappel.

    ![Menu ... du workflow d'approbation avec l'option Turn off](Images/uc1-ex4-turn-off.png)

1. Vérifiez que les deux workflows affichent **Turned off**.

    ![Liste My workflows avec tous les workflows au statut Turned off](Images/uc1-ex4-turned-off.png)

#### Affiner le workflow de tri par la conversation

Patricia Gray veut des indicateurs de charge de travail à côté de la synthèse. Plutôt que de reconstruire le workflow, vous décrivez la modification.

1. Dans **Agents & Plugins > Chat > Workflows (Frontier)**, faites défiler jusqu'à **My workflows** et ouvrez le workflow de tri.

    ![Liste My workflows avec les workflows créés dans ce cas d'usage](Images/uc1-ex5-my-workflows.png)

    > [!NOTE]
    > Vous avez désactivé ce workflow plus haut. S'il est **Turned off**, sélectionnez **...** puis **Turn on** avant de continuer.

1. Collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    Each weekday morning, review unread emails from the last 24 hours.
    Categorize each email into Urgent, Action Required, or FYI, and for each email list the sender, subject, a one-line summary, any deadline, and a suggested next step.
    Add a Highlights section for customer complaints impacting SLA and supplier delays affecting inventory.
    After the Urgent, Action Required, FYI, and Highlights sections, add a Workload Insights section with the total number of emails reviewed, the count in each category, and the sender who sent the most emails.
    Use simple section headers followed by a flat bullet list - no tables, no nested sub-bullets. Keep the entire message under 2000 characters.
    Post the summary in Microsoft Teams (Post as: Flow bot, Post in: Chat with Flow bot, Recipient: <VOTRE-ADRESSE>). Do not create or look up a Teams chat and do not send an email.
    ```

    ![Prompt d'ajout de la section Workload Insights dans Workflows (Frontier)](Images/uc1-ex5-refine-prompt.png)

1. Relisez le workflow mis à jour, sélectionnez **Save**, puis **Test**.

    ![Workflow mis à jour avec le bouton Save](Images/uc1-ex5-save.png)

    ![Workflow mis à jour enregistré, avec le bouton Test](Images/uc1-ex5-test.png)

    ![Exécution réussie du workflow mis à jour](Images/uc1-ex5-run-success.png)

1. À la fin du test, ouvrez la conversation **Workflows** dans Teams et vérifiez la présence de la nouvelle section **Workload Insights**.

    ![Synthèse dans Teams avec la nouvelle section Workload Insights](Images/uc1-ex5-teams-insights.png)

1. Comparez avec le message de la première synthèse et repérez ce que Copilot a modifié dans le workflow.

1. Désactivez à nouveau le workflow de tri : **...** à côté de lui dans **My workflows**, puis **Turn off**.

    ![Menu ... du workflow de tri avec l'option Turn off](Images/uc1-ex5-turn-off.png)

### 🏅 Félicitations ! Vous avez terminé le cas d'usage nº 1 !



### Testez votre compréhension

* Pourquoi le workflow d'approbation envoie-t-il un nouvel e-mail plutôt qu'une réponse ?
* Qu'est-ce qui distingue un déclencheur planifié d'un déclencheur sur arrivée d'un e-mail, et lequel consomme le plus d'exécutions ?
* Dans quels processus de votre organisation une étape d'approbation humaine est-elle indispensable avant une action automatique ?


<a id="cas-2-agent-terrain"></a>
## 🧱 Cas d'usage nº 2 : créer un agent pour les équipes terrain

> [!IMPORTANT]
> Gardez à portée de main les six documents du répertoire [`Docs/lab2`](Docs/lab2/) : vous les chargez depuis votre poste comme connaissances de l'agent.

Zava Retail exploite 250 magasins et emploie 8 000 personnes : caissiers, vendeurs, préparateurs, superviseurs et managers. Les managers passent trop de temps à répondre aux mêmes questions, les procédures varient d'un magasin à l'autre, les pics saisonniers mettent les équipes sous pression et l'intégration des nouveaux arrivants reste manuelle. Vous allez créer avec **Agent Builder** un assistant opérationnel disponible dans Copilot Chat et Teams, ancré dans les procédures officielles.

**Les personnages**

| Personnage | Rôle | Attente |
|---|---|---|
| **Patricia Gray** | Directrice régionale des opérations | Voir les problèmes récurrents entre magasins et accélérer les escalades. |
| **Marie Brown** | Vendeuse en magasin | Répondre vite aux clients sur les produits, les promotions et les ruptures. |
| **David Turner** | Caissier | Résoudre les litiges de prix et de remise, gérer les files d'attente. |
| **Fratini Greens** | Directeur de magasin | Moins de questions répétitives, des priorités quotidiennes claires. |

| Cas d'usage | Valeur ajoutée | Effort estimé |
|----------|-------------|------------------|
| Créer un agent pour les équipes terrain | Des réponses immédiates et homogènes pour 8 000 employés, sans solliciter les managers | 40 minutes |

### Objectif

Créer un agent Agent Builder avec ses instructions, l'ancrer dans six documents en coupant les autres sources, puis l'éprouver sur des situations réelles de magasin, pour plusieurs rôles.



### Instructions pas à pas

#### Créer l'agent

1. Ouvrez [Microsoft 365 Copilot](https://m365.cloud.microsoft/) et connectez-vous si nécessaire.

1. Sélectionnez **Agents & Plugins**, vérifiez que l'onglet **Chat** est sélectionné, puis choisissez **+ New agent**.

    ![Page Agents & Plugins avec l'onglet Chat et le bouton New agent](Images/uc2-ex1-new-agent.png)

1. Sur l'écran **Build your own specialist agent**, sélectionnez **Skip** pour passer directement à la configuration.

    ![Écran Build your own specialist agent avec le bouton Skip](Images/uc2-ex1-skip-template.png)

1. Sur la page **What's new in Agent Builder**, sélectionnez **Get started**.

    ![Fenêtre What's new in Agent Builder avec le bouton Get started](Images/uc2-ex1-whats-new-get-started.png)

1. Renseignez les champs suivants :

    - **Name** :

        ```text
        Frontline Operations Assistant
        ```

    - **Description** :

        ```text
        Supports store staff, field workers, frontline teams with schedules, SOPs, customer help, daily operations.
        ```

    - **Instructions** :

        ```text
        You are a frontline operations assistant for employees. Help workers with shift guidance, store procedures, customer service responses, escalation steps, daily checklists, safety reminders, and quick answers. Keep responses concise and mobile-friendly.
        ```

    ![Onglet Configure d'Agent Builder avec le nom, la description et les instructions renseignés](Images/uc2-ex1-agent-details.png)

    > [!TIP]
    > Les documents de connaissances sont en anglais, d'où des instructions en anglais. Vous pouvez ajouter une ligne comme `Always answer in the user's language.` pour que l'agent réponde en français à une question posée en français.

#### Ajouter les connaissances

1. Descendez jusqu'à la section **Knowledge** et sélectionnez **Add knowledge**.

    ![Section Knowledge d'Agent Builder avec le bouton Add knowledge](Images/uc2-ex1-add-knowledge.png)

1. Sélectionnez l'icône **Attach file** pour charger un fichier depuis votre poste.

    ![Zone de recherche de connaissances avec l'icône Attach file](Images/uc2-ex1-attach-file.png)

1. Dans l'explorateur, ouvrez le dossier où vous avez copié [`Docs/lab2`](Docs/lab2/), sélectionnez les six fichiers, puis **Open** :

    - `Employee_Handbook.docx`
    - `FAQ_Docs.docx`
    - `Policy_Docs.docx`
    - `SOP_Store_Operations.docx`
    - `Shift_Guides.docx`
    - `Store_Checklist.docx`

    ![Explorateur de fichiers avec les six documents sélectionnés et le bouton Open](Images/uc2-ex1-select-files.png)

1. Vérifiez que les six documents apparaissent sous **Attachments**.

    ![Section Attachments listant les six documents chargés](Images/uc2-ex1-attachments.png)

1. Désactivez les boutons bascule **Cloud files**, **Outlook**, **Teams**, **Copilot connectors** et **Web search**. L'agent répondra ainsi uniquement à partir des six documents joints.

    ![Section Work content avec toutes les sources désactivées](Images/uc2-ex1-toggles-off.png)

    > [!NOTE]
    > C'est ce qui garantit des réponses homogènes d'un magasin à l'autre : l'agent applique les procédures de Zava, pas ce qu'il trouve dans les boîtes mail ou sur le web.

1. Sélectionnez **Create** pour créer l'agent.

    ![Configuration de l'agent avec les sources désactivées, les pièces jointes et le bouton Create](Images/uc2-ex1-create.png)

    ![Fenêtre Creating your agent pendant la création](Images/uc2-ex1-creating.png)

    > [!NOTE]
    > La création prend 3 à 4 minutes.

1. Quand l'agent est créé, sélectionnez **Start chat**.

    ![Fenêtre Your agent was created successfully avec le bouton Start chat](Images/uc2-ex1-start-chat.png)

    ![Conversation vide avec l'agent Frontline Operations Assistant dans Copilot](Images/uc2-ex1-agent-chat.png)

#### Retrouver l'agent dans Teams

Patricia Gray veut accéder à l'agent depuis Teams, là où elle travaille au quotidien.

1. Ouvrez [Microsoft Teams](https://teams.microsoft.com), sélectionnez l'icône **Copilot** dans le volet de gauche, puis **Agents & Plugins**.

    ![Copilot dans Teams avec l'entrée Agents & Plugins](Images/uc2-ex2-teams-agents-plugins.png)

1. Vérifiez que l'onglet **Chat** est sélectionné, puis choisissez **Frontline Operations Assistant** dans la section **Added**.

    ![Page Agents & Plugins dans Teams avec l'agent dans la section Added](Images/uc2-ex2-added-agent.png)

1. L'agent s'ouvre directement dans Teams.

    ![Agent Frontline Operations Assistant ouvert dans Teams](Images/uc2-ex2-agent-in-teams.png)

#### Préparer la prise de poste d'un caissier

David Turner ouvre sa caisse et veut une checklist rapide.

1. Revenez sur [Microsoft 365 Copilot](https://m365.cloud.microsoft/), ouvrez l'agent **Frontline Operations Assistant**, collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    I am the opening cashier at Zava Retail. Using the attached files Store_Checklist and SOP_Store_Operations, give me a startup checklist for the first 20 minutes of my shift. Mention which file each step comes from.
    ```

    ![Prompt de checklist de prise de poste saisi dans la conversation avec l'agent](Images/uc2-ex3-t1-checklist-prompt.png)

    > [!NOTE]
    > La capture montre une formulation antérieure du prompt. Suivez le texte ci-dessus.

1. Lisez la réponse : chaque étape cite le document dont elle provient.

    ![Début de la checklist de prise de poste, avec les étapes et leurs sources](Images/uc2-ex3-t1-checklist-output-1.png)

    ![Suite de la checklist de prise de poste, organisée par tranches de minutes](Images/uc2-ex3-t1-checklist-output-2.png)

> [!NOTE]
> Les réponses générées varient d'un utilisateur, d'une session et d'un environnement à l'autre.

#### Résoudre des situations client

Marie Brown fait face à deux problèmes récurrents : une remise mal appliquée et un produit en rupture pendant une promotion.

1. Collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    Customer says wrong discount applied. What should I do?
    ```

    ![Prompt sur la remise erronée saisi dans la conversation avec l'agent](Images/uc2-ex3-t2-wrong-discount-prompt.png)

1. Lisez la réponse : l'agent s'appuie sur les politiques et procédures officielles.

    ![Réponse de l'agent sur la remise erronée, avec la première étape et sa source](Images/uc2-ex3-t2-wrong-discount-output-1.png)

    ![Suite de la réponse sur la remise erronée : vérification et correction en caisse](Images/uc2-ex3-t2-wrong-discount-output-2.png)

1. Collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    Product out of stock during sale. What are the next steps?
    ```

    ![Prompt sur la rupture de stock saisi dans la conversation avec l'agent](Images/uc2-ex3-t2-out-of-stock-prompt.png)

1. Lisez la réponse.

    ![Réponse de l'agent sur la rupture de stock : accueil du client et vérification du stock](Images/uc2-ex3-t2-out-of-stock-output-1.png)

    ![Suite de la réponse sur la rupture de stock : escalade et passation](Images/uc2-ex3-t2-out-of-stock-output-2.png)

#### Aider le directeur de magasin

Fratini Greens veut ses priorités pour le rush du week-end et une checklist d'intégration pour un nouvel arrivant.

1. Collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    Create my top 5 priorities for Store #118 during weekend rush.
    ```

    ![Prompt sur les priorités du magasin 118 saisi dans la conversation](Images/uc2-ex3-t3-store118-prompt.png)

1. Lisez la réponse.

    ![Top 5 des priorités du week-end pour le magasin 118](Images/uc2-ex3-t3-store118-output-1.png)

    ![Suite des priorités : disponibilité des stocks et escalade immédiate](Images/uc2-ex3-t3-store118-output-2.png)

1. Collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    A new hire joined today as sales associate. Give Day 1 onboarding checklist.
    ```

    ![Prompt sur l'intégration d'un nouveau vendeur saisi dans la conversation](Images/uc2-ex3-t3-onboarding-prompt.png)

1. Lisez la réponse.

    ![Checklist d'intégration du premier jour pour un nouveau vendeur](Images/uc2-ex3-t3-onboarding-output-1.png)

    ![Suite de la checklist d'intégration : service client et tâches en rayon](Images/uc2-ex3-t3-onboarding-output-2.png)

#### Tester plusieurs rôles à la fois

Patricia Gray veut voir comment l'agent répond à des besoins de rôles différents dans une seule demande.

1. Collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    As a regional operations manager, identify top recurring operational issues likely across 250 Zava stores and recommend fixes.

    Cashier: Help with queue rush handling
    Supervisor: Closing checklist
    Manager: Weekly priorities
    New Hire: First shift guidance
    Regional Lead: Store risk summary
    ```

    ![Prompt multi-rôles saisi dans la conversation avec l'agent](Images/uc2-ex3-t4-multipersona-prompt.png)

1. Lisez la réponse : elle traite chaque rôle séparément, avec le problème récurrent et la correction recommandée.

    ![Réponse multi-rôles : problème de file d'attente côté caisse](Images/uc2-ex3-t4-multipersona-output-1.png)

    ![Réponse multi-rôles : checklist de fermeture côté superviseur](Images/uc2-ex3-t4-multipersona-output-2.png)

    ![Réponse multi-rôles : priorités hebdomadaires côté manager](Images/uc2-ex3-t4-multipersona-output-3.png)

    ![Réponse multi-rôles : visibilité des risques côté responsable régional](Images/uc2-ex3-t4-multipersona-output-4.png)

#### Affiner et exporter la réponse

1. Évaluez si la synthèse répond à vos attentes.

1. Si elle est trop large ou s'il manque des détails, affinez le prompt. Par exemple :

    ```text
    Narrow this summary to focus only on critical risks and delivery blockers.
    ```

1. Copiez ou exportez la synthèse pour la documentation, un rapport ou un compte rendu de réunion, avec les icônes affichées sous la réponse.

    ![Exemple de réponse avec les icônes Copier et Modifier mises en évidence](Images/uc2-ex3-t5-export.png)

    > [!NOTE]
    > Rôle des icônes affichées sous chaque réponse :
    >
    > ![Barre d'icônes sous une réponse : copier, j'aime, je n'aime pas, lecture audio, modifier](Images/uc2-ex3-t5-icons.png)
    >
    > | Icône | Usage |
    > |---|---|
    > | Presse-papiers | Copier la réponse |
    > | Pouce levé | Signaler une réponse utile |
    > | Pouce baissé | Signaler une réponse insatisfaisante |
    > | Haut-parleur | Lire la réponse à voix haute |
    > | Crayon | Ouvrir la réponse pour la modifier ou l'exporter |

### 🏅 Félicitations ! Vous avez terminé le cas d'usage nº 2 !



### Testez votre compréhension

* Pourquoi désactiver Cloud files, Outlook, Teams et Web search pour cet agent, et dans quel cas les laisseriez-vous activés ?
* Comment vérifier qu'une réponse de l'agent provient bien d'un document joint et non des connaissances générales du modèle ?
* Quel agent de ce type construiriez-vous pour les équipes terrain de l'un de vos clients ?


<a id="cas-3-cowork-qbr"></a>
## 🧱 Cas d'usage nº 3 : préparer une revue trimestrielle avec Copilot Cowork

> [!IMPORTANT]
> Ce cas d'usage demande **Copilot Cowork** activé pour votre compte, ainsi que les quatre fichiers du répertoire [`Docs/lab3`](Docs/lab3/). Le site SharePoint que vous créez ici est réutilisé au [cas d'usage nº 6](#cas-6-agent-rh-declaratif) : ne le supprimez pas.

Chez Zava Retail, la revue trimestrielle (QBR, Quarterly Business Review) est éclatée entre Excel, Word, PowerPoint, Outlook et Teams, et repose sur une coordination manuelle entre analystes et dirigeants. Vous êtes responsable de la QBR. Vous préparez d'abord les livrables avec Copilot dans chaque application, puis vous confiez à **Copilot Cowork**, un coéquipier agentique fondé sur Microsoft IQ, Work IQ et Web IQ, la vérification des chiffres, l'e-mail à la direction et la checklist de préparation.

| Cas d'usage | Valeur ajoutée | Effort estimé |
|----------|-------------|------------------|
| Préparer une revue trimestrielle avec Copilot Cowork | Passer d'un processus éclaté entre cinq applications à un travail coordonné | 45 minutes |

### Objectif

Comprendre les couches d'intelligence sur lesquelles repose Copilot, produire les livrables de la QBR avec Copilot dans Excel, Word et PowerPoint, exploiter le contexte de la boîte mail, puis déléguer à Cowork une tâche multi-applications et l'affiner.



### Instructions pas à pas

#### Comprendre les couches d'intelligence

1. Ouvrez [Microsoft 365 Copilot](https://m365.cloud.microsoft/chat/) et connectez-vous si nécessaire.

1. Sélectionnez **Home**, puis **New** pour démarrer une nouvelle conversation, et vérifiez que **Chat** est sélectionné dans la zone de saisie.

    ![Accueil de Microsoft 365 Copilot avec Home, New et le mode Chat sélectionné](Images/uc3-ex1-new-chat.png)

1. Collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    I'm preparing for a retail Quarterly Business Review (QBR) for a company called ZAVA Retail.
    Without searching for any ZAVA-specific files or data, explain conceptually:
    1. What is Work IQ, and how would it typically help with QBR preparation
    2. What is Microsoft IQ, and how does it unify intelligence layers across Microsoft 365?
    ```

    ![Prompt sur Work IQ et Microsoft IQ saisi dans Copilot Chat](Images/uc3-ex1-prompt.png)

1. Vérifiez que la réponse explique :

    - **Work IQ** : la couche d'intelligence du travail, qui comprend les personnes, les conversations, les fichiers et les réunions de l'organisation ;
    - **Microsoft IQ** : la couche unifiée qui réunit Work IQ, Fabric IQ, Foundry IQ et Web IQ.

    ![Réponse de Copilot Chat expliquant Work IQ](Images/uc3-ex1-workiq-response.png)

    ![Réponse de Copilot Chat expliquant Microsoft IQ, avec le tableau des couches Work IQ, Fabric IQ, Foundry IQ et Web IQ](Images/uc3-ex1-microsoftiq-response.png)

    > [!NOTE]
    > La réponse générée par Copilot peut varier.

#### Créer le site SharePoint de la QBR

1. Sélectionnez le lanceur d'applications en haut à gauche, puis **SharePoint**.

    ![Lanceur d'applications Microsoft 365 avec l'icône SharePoint](Images/uc3-ex2-app-launcher-sharepoint.png)

1. Si la fenêtre **Explore SharePoint** s'affiche, fermez-la avec l'icône **X**.

    ![Fenêtre Explore SharePoint avec l'icône de fermeture en haut à droite](Images/uc3-ex2-sharepoint-welcome-close.png)

1. Dans SharePoint, sélectionnez **Build** dans le volet de gauche, puis **Site** sous **Start building**.

    ![Page Start building de SharePoint avec l'entrée Build et la carte Site](Images/uc3-ex2-build-site.png)

1. Sur la page **Select a site template**, choisissez **Communication site**, puis le modèle **Standard communication**.

    ![Page Select a site template avec Communication site et le modèle Standard communication](Images/uc3-ex2-communication-site.png)

1. Sélectionnez **Use template**.

    ![Aperçu du modèle Standard communication avec le bouton Use template](Images/uc3-ex2-use-template.png)

1. Sur la page **Set up your site**, saisissez le nom suivant, en remplaçant `<initiales>` par vos initiales. Vérifiez que l'adresse du site est disponible, puis sélectionnez **Create site** :

    ```text
    ZavaSite<initiales>
    ```

    ![Page Set up your site avec le nom du site, l'adresse disponible et le bouton Create site](Images/uc3-ex2-site-name.png)

1. Quand le message **Your site is ready!** apparaît, sélectionnez **Go to site**.

    ![Message Your site is ready! avec le bouton Go to site](Images/uc3-ex2-site-ready.png)

1. Copiez l'URL du site depuis la barre d'adresse et conservez-la. Elle a la forme `https://<votre-tenant>.sharepoint.com/sites/ZavaSite<initiales>`.

    ![Barre d'adresse du navigateur avec l'URL du site ZavaSite](Images/uc3-ex2-site-url.png)

1. Dans la bibliothèque **Documents**, sélectionnez **Create or upload**, puis **Files upload**.

    ![Bibliothèque Documents avec le menu Create or upload et l'option Files upload](Images/uc3-ex2-files-upload.png)

1. Sélectionnez les quatre fichiers de [`Docs/lab3`](Docs/lab3/), puis **Open**.

    ![Explorateur de fichiers avec les quatre fichiers de la QBR sélectionnés](Images/uc3-ex2-select-files.png)

1. Vérifiez que la bibliothèque contient :

    - `ZAVA_QBR_Sales_Q2.xlsx`
    - `ZAVA_QBR_Template.docx`
    - `ZAVA_QBR_Presentation_Template.pptx`
    - `Leadership_Distribution_List.txt`

    ![Bibliothèque Documents du site ZavaSite avec les quatre fichiers de la QBR](Images/uc3-ex2-documents-uploaded.png)

> [!NOTE]
> Le lab d'origine fait ensuite partager le site à l'utilisateur du lab avec **Site access**. Vous avez créé le site vous-même et en êtes propriétaire : cette étape est inutile.

#### Analyser les ventes dans Excel

1. Ouvrez `ZAVA_QBR_Sales_Q2.xlsx` depuis la bibliothèque **Documents**.

    ![Bibliothèque Documents avec le fichier ZAVA_QBR_Sales_Q2.xlsx mis en évidence](Images/uc3-ex2-open-excel.png)

1. Sélectionnez l'icône **Copilot** en bas à droite.

    ![Classeur ZAVA_QBR_Sales_Q2 dans Excel avec l'icône Copilot en bas à droite](Images/uc3-ex2-excel-copilot-icon.png)

1. Dans le volet Copilot, collez le prompt suivant et envoyez-le :

    ```text
    Analyze regional revenue trends and highlight underperforming stores.
    ```

    ![Volet Copilot dans Excel avec le prompt d'analyse saisi](Images/uc3-ex2-excel-prompt.png)

1. Lisez l'analyse.

    ![Classeur mis à jour par Copilot avec l'analyse des tendances régionales et des magasins en retrait](Images/uc3-ex2-excel-analysis.png)

    > [!NOTE]
    > Si Copilot pose une question de précision, choisissez une option, puis **Submit**. Les questions et les résultats varient.
    >
    > ![Question de Copilot sur la définition d'un magasin en retrait, avec le bouton Submit](Images/uc3-ex2-excel-question.png)

1. Sélectionnez **Done**.

#### Rédiger la synthèse dans Word

1. Ouvrez `ZAVA_QBR_Template.docx` depuis la bibliothèque **Documents**.

    ![Bibliothèque Documents avec le fichier ZAVA_QBR_Template.docx mis en évidence](Images/uc3-ex2-open-word.png)

1. Sélectionnez l'icône **Copilot** à droite du ruban.

    ![Document ZAVA_QBR_Template dans Word avec l'icône Copilot à droite du ruban](Images/uc3-ex2-word-copilot-icon.png)

1. Dans le volet Copilot, collez le prompt suivant et envoyez-le :

    ```text
    Convert analysis into an executive summary for leadership.
    ```

    ![Volet Copilot dans Word avec le prompt de synthèse saisi](Images/uc3-ex2-word-prompt.png)

    > [!NOTE]
    > Si la boîte de dialogue **Verify sources for your request** apparaît, sélectionnez **Approve**. Pour ne plus la voir pendant cette tâche, sélectionnez la flèche à côté de **Approve**, puis **Always approve for this file**.
    >
    > ![Boîte de dialogue Verify sources for your request avec les options Approve et Always approve for this file](Images/uc3-ex2-word-verify-sources.png)

1. Lisez la synthèse.

    ![Synthèse pour la direction insérée dans le modèle Word de la QBR](Images/uc3-ex2-word-summary.png)

    > [!TIP]
    > Si la synthèse n'est pas ajoutée automatiquement au document, sélectionnez la suggestion **Yes, add the summary to the document**. Si elle n'apparaît pas, saisissez ce texte dans la zone de prompt et envoyez-le.
    >
    > ![Volet Copilot avec la suggestion Yes, add the summary to the document](Images/uc3-ex2-word-add-summary.png)

1. Sélectionnez **Done**.

#### Construire la présentation dans PowerPoint

1. Ouvrez `ZAVA_QBR_Presentation_Template.pptx` depuis la bibliothèque **Documents**.

    ![Bibliothèque Documents avec le fichier ZAVA_QBR_Presentation_Template.pptx mis en évidence](Images/uc3-ex2-open-powerpoint.png)

1. Sélectionnez l'icône **Copilot** en haut à droite pour ouvrir le volet Copilot.

    ![Présentation ZAVA_QBR_Presentation_Template dans PowerPoint avec l'icône Copilot en haut à droite](Images/uc3-ex2-powerpoint-copilot-icon.png)

1. Dans le volet Copilot, sélectionnez **+ Add content**, puis **ZAVA_QBR_Sales_Q2**. Recommencez pour joindre **ZAVA_QBR_Template**. Si un fichier n'apparaît pas, utilisez la zone de recherche.

    > [!IMPORTANT]
    > Vérifiez que les deux fichiers apparaissent bien en pièces jointes dans la zone de saisie. Sinon, Copilot peut répondre qu'il ne les trouve pas.

1. Collez le prompt suivant sous les pièces jointes, puis sélectionnez **Send** :

    ```text
    Using the files "ZAVA_QBR_Sales_Q2.xlsx",and "ZAVA_QBR_Template.docx" stored in the Documents library of the ZavaSite SharePoint site, create a 5-slide QBR presentation based on the executive summary and sales analysis in these files.
    ```

    ![Volet Copilot dans PowerPoint avec les deux fichiers joints et le prompt saisi](Images/uc3-ex2-powerpoint-prompt.png)

    > [!NOTE]
    > Si Copilot propose de choisir un style, sélectionnez **Keep current style**, puis **Confirm**.
    >
    > ![Question de Copilot sur le style, avec Keep current style et le bouton Confirm](Images/uc3-ex2-powerpoint-style.png)

    > [!NOTE]
    > Si Copilot demande de choisir des sources, sélectionnez les fichiers concernés, puis **Use selected**. Les sources proposées peuvent varier.
    >
    > ![Liste des sources proposées par Copilot avec les deux fichiers cochés et le bouton Use selected](Images/uc3-ex2-powerpoint-sources.png)

1. Relisez la présentation : Copilot ajoute cinq diapositives fondées sur la synthèse et l'analyse des ventes.

    ![Présentation QBR de cinq diapositives générée par Copilot dans PowerPoint](Images/uc3-ex2-powerpoint-deck.png)

#### Exploiter le contexte de la boîte mail

Copilot utilise le contexte de votre boîte mail et de votre agenda sans que vous ayez à le joindre.

1. Sélectionnez le lanceur d'applications en haut à gauche, puis **Outlook**.

    ![Lanceur d'applications Microsoft 365 avec l'icône Outlook](Images/uc3-ex3-app-launcher-outlook.png)

1. Dans Outlook, sélectionnez **Copilot** en haut à droite.

    ![Outlook sur le web avec l'icône Copilot en haut à droite](Images/uc3-ex3-outlook-copilot.png)

1. Collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    Search my Outlook inbox for emails that mention "QBR" or "Zava" and summarize the priority items and action points. Then check my Outlook calendar for meetings this week related to QBR and tell me what I should prepare for each, using "ZAVA_QBR_Sales_Q2.xlsx", and "ZAVA_QBR_Template.docx" from the Documents library of the ZavaSite SharePoint site as reference.
    ```

    ![Volet Copilot dans Outlook avec le prompt saisi](Images/uc3-ex3-outlook-prompt.png)

    > [!TIP]
    > Si Copilot ne trouve pas les e-mails ou les fichiers, tapez `/` dans la zone de prompt, recherchez et joignez **ZAVA_QBR_Sales_Q2** et **ZAVA_QBR_Template**, puis renvoyez le prompt.

1. Lisez la réponse : Copilot résume les éléments prioritaires de votre boîte et propose ce qu'il faut préparer pour la QBR.

    ![Volet Copilot dans Outlook avec les priorités de la boîte et la préparation de la QBR](Images/uc3-ex3-outlook-priorities.png)

    > [!NOTE]
    > S'il n'y a ni e-mail ni réunion sur la QBR dans votre boîte, Copilot s'appuie sur les fichiers cités. Pour une démonstration plus parlante, envoyez-vous au préalable un ou deux e-mails mentionnant « QBR » ou « Zava », par exemple ceux du [cas d'usage nº 1](#preparer-boite-reception), et planifiez une réunion « Zava QBR review » cette semaine.

#### Confier la QBR à Copilot Cowork

1. Revenez sur Microsoft 365 Copilot. Sélectionnez **New**, choisissez **Cowork** dans la zone de saisie, collez le prompt suivant, puis sélectionnez **Send** :

    ```text
    Using the ZAVA_QBR_Sales_Q2.xlsx, ZAVA_QBR_Template.docx, and the executive summary and presentation we've already created in the Zava Site, do the following: 1) Verify the presentation's numbers match the latest Excel analysis, 2) Draft a leadership summary email highlighting top 3 risks and top 3 opportunities, 3) Suggest a QBR readiness checklist for this week's Teams meeting.
    ```

    ![Microsoft 365 Copilot avec New, le mode Cowork sélectionné et le prompt saisi](Images/uc3-ex4-cowork-prompt.png)

    > [!TIP]
    > Si **Cowork** n'apparaît pas dans la zone de saisie, faites vérifier par l'administrateur que l'accès Frontier et Copilot Cowork sont activés pour votre compte.

1. Observez le travail de Cowork : il affiche chaque étape au fur et à mesure. À la fin, vérifiez qu'il a contrôlé les chiffres de la présentation par rapport à l'analyse Excel, enregistré l'e-mail de synthèse en brouillon dans Outlook et proposé une checklist de préparation.

    ![Session Cowork avec le tableau de vérification des chiffres entre la présentation et Excel](Images/uc3-ex4-cowork-session.png)

    > [!NOTE]
    > Le résultat produit par Copilot Cowork peut varier.

#### Affiner la session Cowork

1. Dans la même session Cowork, collez le prompt suivant :

    ```text
    Review the checklist and leadership summary you just produced. Tighten the summary to under 150 words, flag any number that you could not verify against ZAVA_QBR_Sales_Q2.xlsx, and group the readiness checklist by owner (Finance, Sales, Operations).
    ```

    ![Prompt d'affinage saisi dans la session Cowork](Images/uc3-ex5-refine-prompt.png)

1. Observez comment Cowork met à jour les livrables, et vérifiez s'il liste les chiffres qu'il n'a pas pu vérifier.

    ![Synthèse resserrée par Cowork avec le contrôle des chiffres par rapport au classeur](Images/uc3-ex5-refined-output.png)

1. Préparez la passation avec le prompt suivant. Le brouillon vous est adressé à vous seul, pas à la liste de diffusion de la direction :

    ```text
    Draft the leadership summary as an email addressed only to me. Do not send it to anyone else. Add the readiness checklist as a bulleted list below the summary.
    ```

    ![Prompt de passation saisi dans la session Cowork, sous la checklist groupée par responsable](Images/uc3-ex5-handoff-prompt.png)

    > [!IMPORTANT]
    > Cowork demande votre accord avant toute action en votre nom. Lisez chaque demande avant de l'approuver : c'est vous qui gardez la main.

1. Ouvrez Outlook et vérifiez que le brouillon se trouve dans le dossier **Drafts**.

    ![Brouillon de l'e-mail de synthèse et de la checklist dans le dossier Drafts d'Outlook](Images/uc3-ex5-outlook-draft.png)

### 🏅 Félicitations ! Vous avez terminé le cas d'usage nº 3 !



### Testez votre compréhension

* Qu'a fait Cowork que Copilot dans chaque application ne pouvait pas faire seul ?
* Pourquoi faire adresser le brouillon à vous-même plutôt qu'à la liste de diffusion, et quand accepteriez-vous un envoi direct ?
* Quelles informations Copilot a-t-il trouvées dans votre boîte sans que vous les joigniez, et lesquelles a-t-il dû déduire des fichiers ?


<a id="cas-4-coach-competences"></a>
## 🧱 Cas d'usage nº 4 : construire un coach de développement des compétences

> [!IMPORTANT]
> Ce cas d'usage demande l'environnement **DevOne-&lt;initiales&gt;** créé dans les [prérequis](#creer-environnement) et les cinq documents du répertoire [`Docs/lab4`](Docs/lab4/).

Dans ce cas d'usage, Zava Retail est une chaîne de taille moyenne : 4 grappes régionales de magasins et environ 600 employés entre opérations magasin, chaîne logistique, expérience client et marchandisage. L'entreprise migre vers un nouveau Retail Management System (RMS) et déploie des outils d'IA pour la prévision des stocks et l'analyse client. Le directeur des opérations veut savoir où les équipes ne sont pas prêtes et quoi faire. Vous allez construire dans **Copilot Studio** un coach qui diagnostique les écarts de compétences et produit des plans de formation personnalisés.

| Cas d'usage | Valeur ajoutée | Effort estimé |
|----------|-------------|------------------|
| Construire un coach de développement des compétences | Transformer des signaux opérationnels en plans de formation ciblés | 45 minutes |

### Objectif

Créer un agent Copilot Studio avec ses instructions et cinq documents de connaissances, lui donner le contexte de l'entreprise, diagnostiquer les écarts de trois collaborateurs, générer leurs plans de formation, puis l'utiliser pour un jeu de rôle de coaching et une note de synthèse pour la direction.



### Instructions pas à pas

#### Créer l'agent

1. Ouvrez Copilot Studio dans l'expérience classique, sur l'environnement **DevOne-&lt;initiales&gt;**, comme décrit dans [Ouvrir Copilot Studio dans l'expérience classique](#basculer-d-experience).

1. Sélectionnez **Agents**, puis **Create blank agent**.

    ![Page Agents de Copilot Studio avec le bouton Create blank agent](Images/uc4-ex1-create-blank-agent.png)

1. Dans la boîte de dialogue **Name your agent**, saisissez le nom suivant, puis sélectionnez **Create** :

    ```text
    Zava Retail Workforce Coach
    ```

    ![Boîte de dialogue Name your agent avec le nom de l'agent et le bouton Create](Images/uc4-ex1-name-agent.png)

1. Une fois l'agent provisionné, collez les instructions suivantes dans la section **Instructions**, puis sélectionnez **Save** :

    ```text
    You are Zava Retail's Workforce Coach.

    Your purpose is to help leaders identify workforce capability gaps, generate personalized learning plans, support coaching simulations, and recommend interventions during digital transformation.

    Focus on:
    - RMS adoption
    - AI inventory forecasting literacy
    - Customer analytics interpretation
    - Supply chain risk management
    - Change adoption coaching

    Always tailor recommendations based on:
    - Employee role
    - Operational urgency
    - Experience level
    ```

    ![Section Instructions de l'agent avec le texte collé et le bouton Save](Images/uc4-ex1-instructions.png)

1. Dans la section **Knowledge**, sélectionnez **Add knowledge**.

    ![Page Overview de l'agent avec le bouton Add knowledge de la section Knowledge](Images/uc4-ex1-add-knowledge.png)

1. Dans le volet **Add knowledge**, sélectionnez la zone **Upload file**.

    ![Volet Add knowledge avec la zone Upload file](Images/uc4-ex1-upload-file.png)

1. Sélectionnez les cinq documents de [`Docs/lab4`](Docs/lab4/), puis **Open** :

    - `01_RMS_Onboarding_Guide.docx`
    - `03_Store_Operations_Handbook.docx`
    - `04_Supply_Chain_Transition_Playbook.docx`
    - `AI_Inventory_Forecasting_SOP.docx`
    - `ERP_Migration_Training_Documentation.docx`

    ![Explorateur de fichiers avec les cinq documents sélectionnés et le bouton Open](Images/uc4-ex1-select-files.png)

    > [!NOTE]
    > La numérotation des fichiers commence à 01 et saute 02 : c'est le jeu de documents d'origine, il est complet. Sur les captures, deux noms se terminent encore par « (1) ».

1. Dans la fenêtre **Upload files**, vérifiez la liste des cinq fichiers, puis sélectionnez **Add to agent**. Attendez que chaque fichier soit à l'état **Ready**.

    ![Fenêtre Upload files avec les cinq documents et le bouton Add to agent](Images/uc4-ex1-add-to-agent.png)

#### Donner le contexte de l'entreprise

Toutes les conversations qui suivent se déroulent dans le volet **Test your agent**. Ouvrez-le avec le bouton **Test** en haut à droite, puis gardez la même session d'un bout à l'autre : l'agent s'appuie sur ce qui a été dit avant.

1. Collez le prompt suivant, puis envoyez-le :

    ```text
    I am the COO of Zava Retail, a mid-sized retail chain specializing in consumer electronics and home goods, with 4 regional store clusters and approximately 600 employees across store operations, supply chain, customer experience, and merchandising.

    We are currently migrating to a new Retail Management System (RMS) and deploying AI-powered inventory forecasting and customer analytics tools.

    Our key upskilling priorities are:
    1. RMS system adoption
    2. AI inventory and analytics supervisory skills
    3. Supply chain risk management for mid-career analysts
    ```

    ![Bouton Test et volet Test your agent avec le prompt de contexte saisi](Images/uc4-ex2-context-prompt.png)

    ![Réponse de l'agent avec la carte d'activité montrant la recherche dans les connaissances](Images/uc4-ex2-context-output.png)

1. Vérifiez que l'agent a compris le contexte avec le prompt suivant :

    ```text
    What are the most critical workforce skill domains I should prioritize during this retail digital transformation?
    ```

    ![Prompt de validation saisi dans le volet de test](Images/uc4-ex2-validate-prompt.png)

    ![Réponse de l'agent sur les domaines de compétences prioritaires](Images/uc4-ex2-validate-output.png)

#### Diagnostiquer trois écarts de compétences

Vous partez de signaux de comportement opérationnel pour formuler des hypothèses sur trois collaborateurs.

1. **Alex Chen**, superviseur des opérations magasin. Collez le prompt suivant :

    ```text
    I have a Store Operations Supervisor named Alex who is consistently overriding AI-powered inventory replenishment alerts without reviewing them - approximately 3 times per week over the past month.
    Based on this behavioral signal, what skill gaps should I hypothesize, and what targeted learning plan should I create?
    ```

    ![Prompt de diagnostic d'Alex saisi dans le volet de test](Images/uc4-ex3-alex-prompt.png)

    ![Diagnostic d'Alex par l'agent, avec les sources consultées](Images/uc4-ex3-alex-output.png)

1. **Maria Santos**, analyste chaîne logistique. Collez le prompt suivant :

    ```text
    One of our supply chain analysts, Maria, is leaving in 60 days. She owns four sole-source supplier relationships with no documented handover process.
    What urgent learning and knowledge transfer plan should I implement?
    ```

    ![Prompt de diagnostic de Maria saisi dans le volet de test](Images/uc4-ex3-maria-prompt.png)

    ![Plan de transfert de connaissances pour Maria, avec les sources consultées](Images/uc4-ex3-maria-output.png)

1. **Derek Okonkwo**, utilisateur expérimenté de l'ancien système. Collez le prompt suivant, puis lisez la réponse :

    ```text
    Our RMS went live 6 months ago. Derek is at 31% system utilization - lowest on his team.
    He has 11 years of legacy system experience.
    What resistance patterns and skill gaps should I address?
    ```

    ![Prompt de diagnostic de Derek saisi dans le volet de test](Images/uc4-ex3-derek-prompt.png)

    ![Analyse des freins et des écarts de compétences de Derek](Images/uc4-ex3-derek-output.png)

#### Générer les plans de formation

1. Plan de 6 semaines pour Alex :

    ```text
    Generate a structured 6-week learning plan for Alex with:
    - Learning objectives
    - Weekly activities
    - Resources
    - Checkpoints
    - Success metrics
    ```

    ![Prompt du plan de 6 semaines pour Alex saisi dans le volet de test](Images/uc4-ex4-alex-plan-prompt.png)

    ![Plan de formation de 6 semaines pour Alex](Images/uc4-ex4-alex-plan-output.png)

1. Plan de transition de 60 jours pour Maria :

    ```text
    Generate a 60-day knowledge transfer and upskilling plan for Maria's transition scenario.
    Include parallel tracks for:
    1. Knowledge transfer
    2. Analyst upskilling
    ```

    ![Prompt du plan de 60 jours pour Maria saisi dans le volet de test](Images/uc4-ex4-maria-plan-prompt.png)

    ![Plan de transition de 60 jours pour Maria](Images/uc4-ex4-maria-plan-output.png)

1. Plan d'adoption de 8 semaines pour Derek :

    ```text
    Create an 8-week adoption-focused learning plan for Derek that positions RMS mastery as a career growth opportunity.
    ```

    ![Prompt du plan de 8 semaines pour Derek saisi dans le volet de test](Images/uc4-ex4-derek-plan-prompt.png)

    ![Plan d'adoption de 8 semaines pour Derek](Images/uc4-ex4-derek-plan-output.png)

1. Pour chaque plan, repérez ce qui vient des documents de connaissances : guide d'intégration RMS, procédure de prévision des stocks, guide de transition logistique.

#### Coacher un manager et préparer la note pour la direction

1. Lancez un jeu de rôle de coaching avec le prompt suivant, puis répondez à l'agent comme si vous étiez le directeur du magasin :

    ```text
    Run a coaching role-play. You are Alex, the Store Operations Supervisor who overrides AI replenishment alerts. I am his store manager. Start the conversation, stay in character, and after 4 exchanges give me feedback on how well I handled it.
    ```

    ![Prompt du jeu de rôle de coaching saisi dans le volet de test](Images/uc4-ex5-roleplay-prompt.png)

1. Lisez le retour de l'agent, puis collez le prompt suivant :

    ```text
    Prepare an executive workforce readiness briefing for the Zava Retail leadership team. Summarize the skill gaps for Alex, Maria, and Derek, the interventions you recommend, the expected timeline, and the risks if we take no action. Keep it to one page.
    ```

    ![Prompt de la note pour la direction saisi après le jeu de rôle](Images/uc4-ex5-briefing-prompt.png)

1. Confrontez la note à la conversation qui précède.

    ![Note de synthèse pour la direction sur la préparation des équipes](Images/uc4-ex5-briefing.png)

    > [!TIP]
    > Si la note contient des éléments que vous n'avez pas fournis, demandez à l'agent : `Which statements in the briefing come from the uploaded knowledge files and which are assumptions?` C'est un bon réflexe à transmettre aux clients avant toute diffusion d'un contenu généré.

### 🏅 Félicitations ! Vous avez terminé le cas d'usage nº 4 !



### Testez votre compréhension

* Qu'apportent les cinq documents de connaissances par rapport aux seules instructions de l'agent ?
* Pourquoi le prompt de contexte du directeur des opérations améliore-t-il les diagnostics qui suivent ?
* Comment distinguer, dans la note pour la direction, ce qui est sourcé de ce qui est supposé ?


<a id="cas-5-analyse-financiere"></a>
## 🧱 Cas d'usage nº 5 : accélérer l'analyse financière avec Copilot

> [!IMPORTANT]
> Gardez à portée de main les trois fichiers du répertoire [`Docs/lab5`](Docs/lab5/). Ce cas d'usage n'utilise aucun agent : il montre Copilot directement dans Excel, Teams et Copilot Chat.

Vous êtes analyste financier chez Zava Retail. L'équipe finance finalise les coûts de revient (COGS, Cost of Goods Sold) de la nouvelle gamme **Zava Home**, vient de tenir une réunion de fin d'année, et la direction étudie l'acquisition de **Relecloud, Ltd.** Vous utilisez Copilot pour analyser les données, transformer une réunion en tâches et produire une analyse d'acquisition prête pour la direction.

**Les personnages**

| Personnage | Rôle |
|---|---|
| **Vous** | Analyste financier : analyse, reporting et évaluation stratégique. |
| **Robin Kline** | Responsable financier : contexte, priorités et arbitrages. |
| **Amari Rivera**, **Quincy Brooks**, **Miguel Reyes**, **Eric Solomon** | Membres de l'équipe finance : contributions opérationnelles, planification, coordination, conformité. |
| **Comité de direction** | Destinataire des analyses pour décider du lancement produit et de l'acquisition. |

| Cas d'usage | Valeur ajoutée | Effort estimé |
|----------|-------------|------------------|
| Accélérer l'analyse financière avec Copilot | Des analyses de coûts, de réunions et d'acquisition prêtes pour la direction | 30 minutes |

### Objectif

Contrôler la qualité d'un jeu de données de coûts avec Copilot dans Excel, transformer des notes de réunion en compte rendu, tâches et e-mail de suivi avec Copilot dans Teams, puis produire une analyse d'acquisition de plus en plus détaillée avec Copilot Chat.



### Instructions pas à pas

#### Analyser les coûts de revient dans Excel

1. Ouvrez [Microsoft 365 Copilot](https://m365.cloud.microsoft/), sélectionnez le lanceur d'applications, puis **OneDrive**.

1. Dans OneDrive, sélectionnez **Create or upload**, puis **Files upload**. Chargez les trois fichiers de [`Docs/lab5`](Docs/lab5/) :

    - `Zava_Homes_COGS_update.xlsx`
    - `Zava_Retail_Finance_meeting_notes.txt`
    - `Relecloud_Business_Perspective.docx`

    ![Menu Create or upload de OneDrive avec l'option Files upload](Images/uc5-ex1-onedrive-upload.png)

    ![Explorateur de fichiers avec les trois fichiers du cas d'usage sélectionnés et le bouton Open](Images/uc5-ex1-select-files.png)

    > [!NOTE]
    > Sur les captures, les fichiers portent leur nom d'origine (`Zava Homes COGS update (3).xlsx`, etc.). Dans [`Docs/lab5`](Docs/lab5/), ils ont été renommés sans espaces.

1. Dans **My files**, ouvrez `Zava_Homes_COGS_update.xlsx` et prenez connaissance de son contenu.

    ![OneDrive, My files, avec le classeur de coûts mis en évidence](Images/uc5-ex1-open-cogs.png)

1. Sélectionnez l'icône **Copilot** dans l'onglet **Home** du ruban.

    ![Classeur des coûts de revient dans Excel avec l'icône Copilot](Images/uc5-ex1-excel-copilot-icon.png)

1. Collez le prompt suivant, puis envoyez-le :

    ```text
    I'm a financial analyst for Zava Retail. I was asked to analyze the Zava Home COGS Estimates spreadsheet for Zava Retail's new Zava Home product line. Can you please review the dataset in this spreadsheet and provide two things in a new sheet: (1) a clear description of each key column and its purpose, and (2) a list of any missing or inconsistent data points that could affect accuracy. Present your findings in a concise, structured format in a new sheet.
    ```

1. Lisez le résultat dans la nouvelle feuille : la description des colonnes et la liste des données manquantes ou incohérentes.

    ![Nouvelle feuille Excel créée par Copilot avec la description des colonnes et les anomalies](Images/uc5-ex1-excel-cogs.png)

#### Résumer la réunion finance dans Teams

Vous avez participé à une réunion avec Robin Kline et l'équipe finance, sans prendre de notes détaillées. Les notes brutes sont dans `Zava_Retail_Finance_meeting_notes.txt`, déjà chargé dans votre OneDrive.

1. Dans OneDrive, sélectionnez **My files**, puis ouvrez `Zava_Retail_Finance_meeting_notes.txt` pour prendre connaissance des notes.

    ![OneDrive, My files, avec le fichier des notes de réunion mis en évidence](Images/uc5-ex2-open-meeting-notes.png)

    > [!NOTE]
    > Le lab d'origine partage ensuite ce fichier avec l'utilisateur du lab (**Share > Manage access > Grant access**). Le fichier est dans votre propre OneDrive : cette étape est inutile.

1. Ouvrez [Microsoft Teams](https://teams.cloud.microsoft/) et sélectionnez **Copilot** dans le volet de navigation.

    ![Teams sur le web avec Copilot sélectionné dans le volet de navigation](Images/uc5-ex2-teams-copilot.png)

1. Collez le prompt suivant, puis envoyez-le :

    ```text
    Summarize the meeting notes from OneDrive into a document that includes three clearly labeled sections: Decisions Made, Next Steps, and Responsibilities (with owner names where mentioned). Generate this as a downloadable file I can share with meeting participants.
    ```

    ![Prompt de compte rendu saisi dans Copilot dans Teams](Images/uc5-ex2-meeting-prompt.png)

    > [!TIP]
    > Si Copilot ne trouve pas le fichier, tapez `/` dans la zone de prompt, recherchez **Zava_Retail_Finance_meeting_notes** et joignez-le avant d'envoyer.

1. Ouvrez le document généré par Copilot et relisez-le.

    ![Compte rendu de réunion généré par Copilot avec les décisions, les prochaines étapes et les responsabilités](Images/uc5-ex2-meeting-summary.png)

#### Créer la liste des tâches

1. Collez le prompt suivant, puis envoyez-le :

    ```text
    Based on the action items and next steps in the meeting summary, create a detailed task list for each participant. Assign responsibilities clearly and include suggested deadlines or priority levels for each task, such as high, medium, or low priority where appropriate
    ```

1. Relisez la liste : chaque participant a ses tâches, avec une échéance ou une priorité.

    ![Liste de tâches par participant avec priorités et échéances](Images/uc5-ex2-task-list.png)

#### Rédiger l'e-mail de suivi

1. Collez le prompt suivant, puis envoyez-le :

    ```text
    Draft a follow-up email to the team summarizing the meeting outcomes and including the assigned task list with responsibilities, deadlines, and priority levels for each participant.
    ```

1. Relisez le brouillon d'e-mail. Il reprend les résultats de la réunion et la liste des tâches.

    ![Brouillon d'e-mail de suivi généré par Copilot avec les résultats de la réunion](Images/uc5-ex2-followup-email.png)

    > [!NOTE]
    > Le lab d'origine intitule cette tâche « Generate a Calendar Invite », mais le prompt produit un e-mail de suivi. Le titre a été aligné sur le prompt.

#### Analyser l'acquisition de Relecloud

Robin Kline vous a transmis le dossier de présentation de Relecloud : positionnement, performance financière, clients, opérations, propriété intellectuelle, feuille de route, risques et perspectives. Vous allez constater qu'un prompt détaillé produit un résultat nettement plus exploitable qu'un prompt vague.

1. Revenez sur [Microsoft 365 Copilot](https://m365.cloud.microsoft/). Sélectionnez **New**, choisissez **Chat** dans la zone de saisie, puis **Upload images and files**.

    ![Microsoft 365 Copilot avec New, le mode Chat et l'option Upload images and files](Images/uc5-ex3-upload-file.png)

1. Sélectionnez `Relecloud_Business_Perspective.docx` dans le dossier où vous avez copié [`Docs/lab5`](Docs/lab5/), puis **Open**.

    ![Explorateur de fichiers avec le document Relecloud Business Perspective sélectionné](Images/uc5-ex3-select-relecloud.png)

1. Collez le prompt suivant, puis envoyez-le :

    ```text
    Review the attached Relecloud Business Perspective document and create a business perspective summary with the following three sections: (1) Relecloud's financial data, (2) Operations analysis of Relecloud, and (3) Integration plan for the acquisition. Present the summary in a clear and structured executive format suitable for leadership review.
    ```

    ![Document Relecloud joint et prompt de synthèse saisi dans Copilot Chat](Images/uc5-ex3-acquisition-prompt.png)

1. Lisez la synthèse en trois sections.

    ![Synthèse de l'acquisition de Relecloud en trois sections dans Copilot Chat](Images/uc5-ex3-acquisition-summary.png)

#### Produire le rapport d'acquisition complet

1. Collez le prompt suivant, puis envoyez-le :

    ```text
    Expand the previous Relecloud acquisition report and include all prior information, plus the following additional analysis:

    Financial Analysis Section:
    - Valuation and deal structure, including valuation multiples and deal structure implications
    - Financial health and ratios, including liquidity, solvency, profitability trends, gross-to-net retention by cohort, regional ARR dynamics, and cash flow analysis
    - Revenue and customer concentration, including revenue breakdown, concentration risks by customer and sector, churn drivers, and retention trends
    - Include line or bar charts showing revenue, EBITDA, net income, gross margin, and operating margin trends over time

    Operations Analysis Section:
    - Cost structure and efficiency, including COGS, OpEx, efficiency metrics, and scalability assessment
    - Competitive positioning, including SWOT analysis and peer benchmarking
    - Include a SWOT Matrix visual summarizing strengths, weaknesses, opportunities, and threats
    - Include a Scalability Assessment Diagram illustrating DevSecOps maturity, infrastructure readiness, and organizational scalability

    Integration Planning Section:
    - Synergy and integration modeling, including synergy realization opportunities, integration risks, and post-merger integration planning
    - Leadership and organizational review, including management track record and organizational structure assessment
    - Include an Integration Timeline (Gantt Chart) showing phases and milestones for post-merger integration

    Format the report as a detailed executive acquisition analysis suitable for finance leadership decision-making.
    ```

1. Relisez le rapport : graphiques financiers, matrice SWOT, diagramme d'évolutivité et planning d'intégration.

    ![Rapport d'acquisition détaillé avec graphiques, matrice SWOT et planning d'intégration](Images/uc5-ex3-acquisition-report.png)

    > [!NOTE]
    > Le document de Relecloud indique avoir été préparé pour Fabrikam : c'est le jeu de données d'origine, cela ne change rien à l'exercice.

### 🏅 Félicitations ! Vous avez terminé le cas d'usage nº 5 !



### Testez votre compréhension

* Quelles anomalies du fichier de coûts Copilot a-t-il relevées, et lesquelles auriez-vous ratées à la lecture ?
* Qu'est-ce qui, dans le second prompt Relecloud, a le plus changé la qualité du rapport : la structure, les indicateurs demandés ou les visuels ?
* Quelles réunions de votre quotidien gagneraient à être transformées automatiquement en tâches assignées ?


<a id="cas-6-agent-rh-declaratif"></a>
## 🧱 Cas d'usage nº 6 : publier un agent RH déclaratif dans Copilot Chat

> [!IMPORTANT]
> Ce cas d'usage demande l'environnement **DevOne-&lt;initiales&gt;** créé dans les [prérequis](#creer-environnement), le site **ZavaSite&lt;initiales&gt;** créé au [cas d'usage nº 3](#cas-3-cowork-qbr) et le fichier [`Docs/lab6/Sample-list-of-candidates.xlsx`](Docs/lab6/Sample-list-of-candidates.xlsx). Si vous n'avez pas fait le cas nº 3, utilisez n'importe quel site SharePoint dont vous êtes propriétaire.

Dans ce cas d'usage, Zava est une société mondiale de services professionnels et de solutions technologiques, avec des équipes réparties. Les collaborateurs posent sans cesse les mêmes questions sur les politiques RH, l'évolution de carrière, les parcours de formation et les données de recrutement stockées dans SharePoint. Les équipes IT et RH décident de construire un agent RH **déclaratif**, hébergé dans Microsoft 365 Copilot Chat et enrichi par les connaissances de SharePoint.

| Cas d'usage | Valeur ajoutée | Effort estimé |
|----------|-------------|------------------|
| Publier un agent RH déclaratif dans Copilot Chat | Des réponses RH sourcées dans SharePoint, sans quitter Copilot Chat | 50 minutes |

### Objectif

Déposer une liste de candidats dans SharePoint, créer dans Copilot Studio un agent déclaratif pour Microsoft 365 Copilot, l'ancrer dans ce fichier, le publier, l'ajouter à Copilot Chat et vérifier qu'il respecte ses instructions.



### Instructions pas à pas

#### Déposer la liste des candidats dans SharePoint

1. Ouvrez [Microsoft 365 Copilot](https://m365.cloud.microsoft/chat/), sélectionnez le lanceur d'applications en haut à gauche, puis **SharePoint**.

    ![Lanceur d'applications Microsoft 365 avec l'icône SharePoint](Images/uc6-ex1-app-launcher-sharepoint.png)

    > [!TIP]
    > Si SharePoint n'apparaît pas, sélectionnez **More apps** et recherchez-le.

1. Sur la page d'accueil de SharePoint, ouvrez le site **ZavaSite&lt;initiales&gt;** depuis la liste des sites récents.

    ![Page d'accueil SharePoint avec la liste des sites récents](Images/uc6-ex1-zavahr-recent-site.png)

1. Sélectionnez **Documents** dans la navigation du site, puis **Create or upload** et **Files upload**.

    ![Bibliothèque Documents du site avec le menu Create or upload et l'option Files upload](Images/uc6-ex1-documents-upload.png)

1. Sélectionnez `Sample-list-of-candidates.xlsx` dans le dossier où vous avez copié [`Docs/lab6`](Docs/lab6/), puis **Open**.

    ![Explorateur de fichiers avec le fichier Sample-list-of-candidates.xlsx sélectionné](Images/uc6-ex1-select-candidates-file.png)

1. À la fin du chargement, sélectionnez **Show actions (...)** à côté de `Sample-list-of-candidates.xlsx`, puis **Share**.

    ![Menu Show actions du fichier avec l'option Share](Images/uc6-ex1-show-actions-share.png)

1. Dans la boîte de dialogue **Share**, sélectionnez **Copy link** et conservez le lien : c'est la source de connaissances de l'agent.

    ![Boîte de dialogue Share avec le bouton Copy link](Images/uc6-ex1-copy-link.png)

#### Créer l'agent pour Microsoft 365 Copilot

1. Ouvrez Copilot Studio dans l'expérience classique, sur l'environnement **DevOne-&lt;initiales&gt;**, comme décrit dans [Ouvrir Copilot Studio dans l'expérience classique](#basculer-d-experience).

1. Sélectionnez **Agents** dans la barre de navigation de gauche, puis l'agent **Microsoft 365 Copilot** dans la liste.

    ![Liste des agents de Copilot Studio avec l'agent Microsoft 365 Copilot](Images/uc6-ex2-agents-m365-copilot.png)

1. Si une fenêtre annonce une mise à jour de version, sélectionnez **Got it!**.

    ![Fenêtre de mise à jour de Copilot Studio avec le bouton Got it!](Images/uc6-ex2-m365-copilot-got-it.png)

1. La page **Microsoft 365 Copilot** s'ouvre. Sélectionnez **+ Add** pour créer un nouvel agent pour Copilot Chat.

    ![Page Microsoft 365 Copilot avec le bouton Add dans la section Agents](Images/uc6-ex2-add-agent.png)

1. Renseignez les champs suivants, puis sélectionnez **Create** :

    - **Name** :

        ```text
        Agentic HR
        ```

    - **Description** :

        ```text
        You are an agent helping employees to find information about HR policies and procedures, about how to improve their career, and about how to define learning pathways.
        ```

    - **Instructions** :

        ```text
        Emphasize everything that helps team building, inclusion, and the growth mindset. Have a professional tone.
        When users ask about candidates, answer only from the Sample-list-of-candidates.xlsx file in your knowledge sources. Do not look up people in the organization directory.
        ```

    ![Formulaire de l'agent Agentic HR avec le nom, la description, les instructions et le bouton Create](Images/uc6-ex2-agent-details.png)

#### Ajouter la connaissance et publier l'agent

1. Dans la section **Knowledge**, sélectionnez **+ Add knowledge**.

    ![Page de l'agent Agentic HR avec le bouton Add knowledge](Images/uc6-ex3-add-knowledge.png)

1. Sélectionnez **SharePoint**, collez le lien du fichier `Sample-list-of-candidates.xlsx`, puis **Add**.

    ![Fenêtre SharePoint avec le lien du fichier collé et le bouton Add](Images/uc6-ex3-sharepoint-link.png)

1. Sur l'écran suivant, sélectionnez **Add to agent**.

    ![Fichier SharePoint ajouté à la liste, avec le bouton Add to agent](Images/uc6-ex3-add-to-agent.png)

1. Sélectionnez **Publish**.

    ![Agent Agentic HR avec la connaissance prête et le bouton Publish](Images/uc6-ex3-publish.png)

1. Dans le volet **Publish agent**, sélectionnez à nouveau **Publish**.

    ![Volet Publish agent avec les canaux Microsoft 365 Copilot et Teams, et le bouton Publish](Images/uc6-ex3-publish-confirm.png)

1. Dans **Availability options**, sélectionnez **Copy** sous **Share link**, conservez le lien de l'agent, puis **Done**.

    ![Fenêtre Availability options avec le bouton Copy du lien de partage](Images/uc6-ex3-copy-share-link.png)

#### Ajouter l'agent à Copilot Chat

1. Dans un nouvel onglet, collez le lien de l'agent et validez. Si la page propose l'application Teams de bureau, sélectionnez **Use the web app instead**.

    ![Page proposant l'application Teams de bureau, avec le lien Use the web app instead](Images/uc6-ex3-open-web-app.png)

1. Dans la fenêtre **Agentic HR**, sélectionnez **Add**.

    ![Fiche de l'agent Agentic HR avec le bouton Add](Images/uc6-ex3-add-agent-copilot.png)

    > [!TIP]
    > En cas de message **Something went wrong**, ouvrez [Microsoft 365 Copilot](https://m365.cloud.microsoft/chat/), sélectionnez **Agents** dans le volet de gauche et vérifiez si **Agentic HR** y figure déjà.

1. Si un écran de présentation apparaît, sélectionnez **Open**.

    ![Écran Added successfully avec le bouton Open](Images/uc6-ex3-intro-screen.png)

#### Tester l'agent

1. Dans la conversation **Agentic HR**, saisissez le message suivant, puis sélectionnez **Send** :

    ```text
    From the Sample-list-of-candidates.xlsx file in my knowledge sources, list the candidates whose role is HR Director or HR Manager.
    ```

    ![Prompt de recherche des candidats saisi dans la conversation Agentic HR](Images/uc6-ex3-test-prompt.png)

    > [!TIP]
    > Si l'agent répond qu'il ne trouve pas ces personnes dans l'annuaire de l'organisation, démarrez une nouvelle conversation et renvoyez le prompt : un fichier fraîchement chargé peut mettre 10 à 15 minutes à devenir consultable. Si une demande **Data to be shared with Agentic HR** apparaît, sélectionnez **Allow once**.

1. L'agent renvoie les candidats dont le rôle est **HR Director** ou **HR Manager**, avec le fichier en source citée.

    ![Réponse de l'agent avec les candidats HR Director et HR Manager](Images/uc6-ex3-candidates-result.png)

    ![Réponse de l'agent avec la référence à la source citée](Images/uc6-ex3-candidates-source.png)

    > [!NOTE]
    > La capture montre une formulation légèrement différente du prompt. Le résultat attendu est le même : **David Wilson** pour HR Director et **John Doe** pour HR Manager.

1. Testez maintenant le respect des instructions avec le message suivant :

    ```text
    I want to move from HR Manager to HR Director. What learning pathway should I follow, and how can my team support me?
    ```

1. Vérifiez que le ton est professionnel et que la réponse met en avant l'esprit d'équipe, l'inclusion et l'état d'esprit de développement, comme le demandent les instructions.

    ![Réponse de l'agent proposant un parcours d'évolution de HR Manager vers HR Director](Images/uc6-ex3-learning-pathway.png)

### 🏅 Félicitations ! Vous avez terminé le cas d'usage nº 6 !



### Testez votre compréhension

* Qu'est-ce qui distingue un agent déclaratif publié pour Microsoft 365 Copilot d'un agent Copilot Studio classique ?
* Pourquoi l'instruction « Do not look up people in the organization directory » est-elle nécessaire ici ?
* Quelles autres sources SharePoint ajouteriez-vous pour couvrir les politiques RH et les parcours de formation de votre organisation ?


<a id="cas-7-agent-autonome-support"></a>
## 🧱 Cas d'usage nº 7 : construire un agent de support autonome

> [!IMPORTANT]
> Ce cas d'usage demande l'environnement **DevOne-&lt;initiales&gt;** créé dans les [prérequis](#creer-environnement), une licence Copilot Studio qui autorise les agents autonomes (déclencheurs) et l'accès à la boîte mail de votre compte. Vous créez pendant le cas d'usage un **ID ServiceNow** et une **Personal Developer Instance** gratuits : prévoyez un vrai numéro de téléphone et l'accès à la boîte qui recevra les codes de vérification.

Le help desk IT interne de Zava Retail reçoit des centaines d'e-mails par semaine, presque toujours les mêmes : « Comment réinitialiser mon mot de passe ? », « Où en est mon ticket ? ». L'équipe de trois personnes passe ses journées à chercher dans la base de connaissances, à consulter ServiceNow et à taper des réponses, pendant que les sujets complexes attendent. Vous allez construire un agent **autonome** : contrairement à un agent conversationnel qui attend une question, il démarre seul à l'arrivée d'un e-mail, cherche les réponses, consulte les tickets ServiceNow et répond à l'expéditeur dans sa langue.

**Les personnages**

| Personnage | Rôle | Attente |
|---|---|---|
| **Marie Brown** | Responsable du support IT | Que les e-mails de routine soient traités sans travail manuel. |
| **David Turner** | Créateur d'agents Copilot Studio | Construire et maintenir les agents du help desk. |
| **Patricia Gray** | Responsable des opérations magasin | Des réponses rapides et justes, avec l'état de ses tickets. |

**Les notions clés**

| Notion | Signification dans ce cas d'usage |
|---|---|
| **Agent autonome** | Un agent qui s'exécute sans qu'un utilisateur ne lui écrive. Il démarre quand un déclencheur se produit. |
| **Déclencheur** | L'événement qui démarre l'agent, ici **When a new email arrives**. Les détails de l'événement (expéditeur, objet, corps) sont transmis à l'agent. |
| **Connaissances** | Les sources où l'agent cherche ses réponses : sites publics, sites SharePoint, fichiers. |
| **Outils** | Les actions de connecteur que l'agent peut appeler, comme **ServiceNow - List records** ou **Office 365 Outlook - Send an email**. |
| **Instructions** | Le texte en langage naturel qui indique à l'orchestration générative quelles étapes suivre et dans quel ordre. |

| Cas d'usage | Valeur ajoutée | Effort estimé |
|----------|-------------|------------------|
| Construire un agent de support autonome | Des demandes de support traitées en minutes, sans intervention humaine | 35 minutes |

### Objectif

Créer un agent, lui donner une source de connaissances et deux outils (recherche de ticket ServiceNow et réponse par e-mail), écrire les instructions qui les enchaînent, ajouter un déclencheur sur l'arrivée d'un e-mail, puis tester, publier, affiner et retester l'agent.



### Instructions pas à pas

#### Créer l'agent

1. Ouvrez Copilot Studio dans l'expérience classique, sur l'environnement **DevOne-&lt;initiales&gt;**, comme décrit dans [Ouvrir Copilot Studio dans l'expérience classique](#basculer-d-experience).

1. Sélectionnez **Agents**, puis **Create blank agent**.

    ![Page Agents de Copilot Studio avec le bouton Create blank agent](Images/uc7-ex1-create-blank-agent.png)

1. Dans la boîte de dialogue **Name your agent**, saisissez le nom suivant, puis sélectionnez **Create** :

    ```text
    Autonomous Support Agent
    ```

    ![Boîte de dialogue Name your agent avec le nom Autonomous Support Agent et le bouton Create](Images/uc7-ex1-name-agent.png)

1. Dans le champ **Description**, saisissez le texte suivant, puis sélectionnez **Save** :

    ```text
    Autonomous IT help desk agent for Zava Retail. When a support email arrives, it answers the questions from the knowledge base, checks ServiceNow ticket status, and replies to the sender by email.
    ```

    ![Section Details de l'agent avec la description renseignée et le bouton Save](Images/uc7-ex1-description.png)

1. Dans la section **Instructions**, saisissez une première version des instructions, puis **Save**. Vous la compléterez plus loin :

    ```text
    You are the Zava IT help desk agent. You answer support emails automatically.
    1. Only handle emails with "Support" in the subject. Ignore all others.
    2. Search your knowledge sources to answer each question in the email.
    3. For each ticket number (e.g., INC0000059), use "Get ServiceNow ticket details" with the query numberCONTAINS<ticket number>.
    4. Use "Reply to email" to send one reply to the sender with the answers, ticket status, and source links, in the sender's language.
    ```

    ![Section Instructions de l'agent avec le texte saisi et le bouton Save](Images/uc7-ex1-instructions.png)

1. Prenez un instant pour parcourir le concepteur de l'agent :

    - la navigation supérieure propose **Overview**, **Knowledge**, **Tools**, **Agents**, **Topics**, **Activity**, **Evaluation**, **Monitor** et **Channels** ;
    - l'onglet **Overview** affiche les sections **Instructions**, **Knowledge**, **Web Search**, **Tools** et **Triggers** ;
    - le volet **Test your agent**, à droite, permet de dialoguer avec l'agent pour le valider.

    ![Page Overview de l'agent Autonomous Support Agent avec ses sections et le volet de test](Images/uc7-ex1-agent-overview.png)

#### Ajouter la source de connaissances

1. Dans la section **Knowledge**, sélectionnez **+ Add knowledge**.

    ![Section Knowledge avec le bouton Add knowledge](Images/uc7-ex2-add-knowledge.png)

1. Dans la boîte de dialogue **Add knowledge**, sélectionnez **Public websites**.

    ![Boîte de dialogue Add knowledge avec l'option Public websites](Images/uc7-ex2-public-websites.png)

1. Dans le champ **Public website link**, saisissez l'URL suivante, puis sélectionnez **Add** :

    ```text
    https://support.servicenow.com/
    ```

    ![Volet Add public websites avec l'URL saisie et le bouton Add](Images/uc7-ex2-website-url.png)

1. Donnez à la source un nom et une description clairs, pour que l'agent sache quand l'utiliser, puis sélectionnez **Add to agent** :

    - **Name** :

        ```text
        ServiceNow Support Documentation
        ```

    - **Description** :

        ```text
        How-to articles for ServiceNow and Now Support, including account access and password resets.
        ```

    ![Site ajouté avec son nom, sa description et le bouton Add to agent](Images/uc7-ex2-website-name.png)

1. Vérifiez que le site apparaît dans la section **Knowledge**, à l'état **Ready**.

    ![Section Knowledge avec le site ServiceNow Support Documentation à l'état Ready](Images/uc7-ex2-public-website.png)

#### Créer le compte et l'instance ServiceNow

1. Ouvrez la [page de connexion ServiceNow](https://signon.servicenow.com/x_snc_sso_auth.do?pageId=login) et sélectionnez **Sign up** pour créer un compte.

1. Renseignez le formulaire :

    - **Email** : l'adresse de votre compte de lab ;
    - **First name** et **Last name** : votre prénom et votre nom ;
    - **Company** : `Zava` ;
    - un numéro de téléphone valide ;
    - **Job Level** : **Developer/Engineer** ;
    - **Department** : **Cloud Operations** ;
    - **Job Function** : **Cloud Operations** ;
    - votre pays et votre région ;
    - un mot de passe d'au moins 8 caractères, avec majuscules, minuscules, chiffres et caractères spéciaux.

    Acceptez les conditions, puis sélectionnez **Continue**.

    ![Formulaire Sign up for a ServiceNow ID avec les champs numérotés et le bouton Continue](Images/uc7-ex2-servicenow-signup.png)

1. Dans un nouvel onglet, ouvrez [Outlook](https://outlook.office.com), ouvrez l'e-mail de vérification de ServiceNow et copiez le code. Revenez sur la page **Check your email**, collez le code dans **Enter Verification Code**, puis sélectionnez **Verify**.

    ![Page Check your email avec le champ du code de vérification et le bouton Verify](Images/uc7-ex2-servicenow-verify.png)

1. Sur la page **Sign in with your ServiceNow ID**, saisissez l'adresse de votre compte dans **Email**, puis **Next**.

    ![Page Sign in with your ServiceNow ID avec le champ Email et le bouton Next](Images/uc7-ex2-servicenow-signin.png)

1. Revenez dans Outlook, ouvrez l'e-mail de vérification MFA de ServiceNow et copiez le code à 6 chiffres. Collez-le dans **Enter code**, puis **Submit**.

    ![Page Additional Authentication Required avec le champ du code à 6 chiffres et le bouton Submit](Images/uc7-ex2-servicenow-mfa-code.png)

1. Sur la page **Set up Multifactor Authentication**, sélectionnez **Skip**.

    ![Page Set up Multifactor Authentication avec le bouton Skip](Images/uc7-ex2-servicenow-mfa-skip.png)

1. Dans la liste **Time Zone**, choisissez votre fuseau horaire, puis **Save**.

    ![Fenêtre Fill in Time zone avec la liste des fuseaux et le bouton Save](Images/uc7-ex2-servicenow-timezone.png)

1. Vérifiez que votre compte ServiceNow ID est créé et que les informations de profil sont correctes.

    ![Profil ServiceNow ID avec le nom, la société et l'adresse vérifiée](Images/uc7-ex2-servicenow-profile.png)

1. Ouvrez le portail développeur de ServiceNow et, dans la section **Explore and experiment in a Personal Developer Instance**, sélectionnez **Request instance**.

    ![Portail développeur ServiceNow avec le bouton Request instance](Images/uc7-ex2-servicenow-request-instance.png)

    > [!NOTE]
    > Comptez 3 à 5 minutes pour la création de l'instance.

1. Sélectionnez l'icône **Expand** pour ouvrir le panneau **Developer Instance**, puis **Manage my instance**.

    ![Panneau Developer avec l'icône Expand et le bouton Manage my instance](Images/uc7-ex2-servicenow-manage-instance.png)

1. Notez dans un fichier sécurisé le **Instance name**, le **User name** et le **Current password** : vous en avez besoin pour la connexion ServiceNow.

    ![Page Manage my instance avec le nom de l'instance, l'utilisateur et le mot de passe](Images/uc7-ex2-servicenow-instance.png)

    > [!TIP]
    > Une Personal Developer Instance contient des incidents de démonstration, dont **INC0000059** et **INC0000055** utilisés plus loin.

#### Ajouter l'outil de recherche de ticket ServiceNow

1. Revenez dans Copilot Studio. Dans l'onglet **Overview**, section **Tools**, sélectionnez **Add tool**.

    ![Section Tools de la page Overview avec le bouton Add tool](Images/uc7-ex2-add-tool.png)

1. Dans la boîte de dialogue **Add tool**, sélectionnez l'onglet **Connector**, puis **ServiceNow**.

    ![Boîte de dialogue Add tool avec l'onglet Connector et la carte ServiceNow](Images/uc7-ex2-connector-servicenow.png)

1. Parmi les actions proposées, sélectionnez uniquement **List Records**.

    ![Liste des actions ServiceNow avec List Records mise en évidence](Images/uc7-ex2-list-records.png)

    > [!NOTE]
    > Ne donner à l'agent que les actions dont il a besoin rend ses choix plus prévisibles et plus sûrs.

1. Dans la fenêtre **Connect to ServiceNow**, choisissez **Basic Authentication**, puis renseignez le **Username**, le **Password** et l'**Instance** notés plus haut. Sélectionnez **Create**.

    ![Fenêtre Connect to ServiceNow avec le type d'authentification, l'utilisateur, le mot de passe, l'instance et le bouton Create](Images/uc7-ex2-servicenow-connection.png)

1. Dans le volet **Add tool**, vérifiez que la connexion ServiceNow est sélectionnée, puis **Add and configure**.

    ![Volet Add tool avec la connexion ServiceNow et le bouton Add and configure](Images/uc7-ex2-add-and-configure.png)

1. La page de l'outil **List Records** s'ouvre sur ses détails : nom, description, outil et connexion.

    ![Page de l'outil List Records avec ses détails et sa connexion ServiceNow](Images/uc7-ex2-tool-details.png)

    > [!TIP]
    > **Recommandé, absent du lab d'origine :** dans le champ **Name**, remplacez `List Records` par `Get ServiceNow ticket details`, le nom que citent les instructions de l'agent. L'agent fait ainsi le lien plus sûrement. Les captures suivantes gardent le nom par défaut.

1. Dans le panneau **Inputs**, sous **Record Type**, choisissez **Custom value** dans la liste **Fill using**.

    ![Panneau Inputs avec la liste Fill using de Record Type et l'option Custom value](Images/uc7-ex2-record-type-custom.png)

1. Dans le champ **Value**, saisissez `Incident` et sélectionnez **Incident** dans les suggestions.

    ![Champ Value de Record Type avec la saisie Incident et la suggestion Incident](Images/uc7-ex2-record-type-incident.png)

1. Sélectionnez **Add input**, puis **Query**.

    ![Volet Add input avec la liste des entrées disponibles](Images/uc7-ex2-add-input-query.png)

1. Dans le champ **Description** de **Query**, saisissez :

    ```text
    The output of this variable is the concatenation of numberCONTAINS and the incident number. E.g., 'numberCONTAINSINC0007001'. Only the incident number should be obtained from the email (e.g., INC0007001)
    ```

    ![Entrée Query avec la description saisie](Images/uc7-ex2-query-description.png)

1. Sélectionnez **Add input**, puis **Limit**.

    ![Volet Add input avec l'entrée Limit mise en évidence](Images/uc7-ex2-add-input-limit.png)

1. Pour **Limit**, réglez **Fill using** sur **Custom value**, puis saisissez `1`.

    ![Liste Fill using de l'entrée Limit avec l'option Custom value](Images/uc7-ex2-limit-custom.png)

    ![Entrée Limit avec la valeur 1](Images/uc7-ex2-limit-value.png)

    > [!NOTE]
    > ServiceNow attend des requêtes dans un format précis. La description de **Query** apprend à l'agent à transformer un numéro comme INC0000059 en requête valide. Si le panneau ne permet pas de décrire **Query**, passez : les instructions de l'agent expliquent aussi le format.

1. Sélectionnez **Save**.

    ![Outil List Records configuré avec le bouton Save](Images/uc7-ex2-servicenow-inputs.png)

#### Ajouter l'outil de réponse par e-mail

1. Dans la liste des outils, sélectionnez **+ Add a tool**.

    ![Liste des outils de l'agent avec le bouton Add a tool](Images/uc7-ex3-add-a-tool.png)

1. Sélectionnez l'onglet **Connector**, puis **Office 365 Outlook**.

    ![Boîte de dialogue Add tool avec l'onglet Connector et la carte Office 365 Outlook](Images/uc7-ex3-connector-outlook.png)

1. Sélectionnez uniquement l'action **Send an email (V2)**.

    ![Liste des actions Office 365 Outlook avec Send an email (V2) mise en évidence](Images/uc7-ex3-send-email-v2.png)

1. Dans la liste **Connection**, sélectionnez **Create new connection**.

    ![Volet Add tool avec la liste Connection et l'option Create new connection](Images/uc7-ex3-create-connection.png)

1. Dans la fenêtre **Connect to Office 365 Outlook**, saisissez `Reply to email` comme nom d'affichage, vérifiez que **Office 365 (sign in as user)** est le type d'authentification, puis **Create**.

    ![Fenêtre Connect to Office 365 Outlook avec le nom Reply to email et le bouton Create](Images/uc7-ex3-connection-name.png)

1. Quand la connexion est demandée, choisissez votre compte de lab.

    ![Fenêtre Pick an account avec le compte de lab](Images/uc7-ex3-pick-account.png)

1. Vérifiez que la connexion **Reply to email** est sélectionnée, puis **Add and configure**.

    ![Volet Add tool avec la connexion Reply to email et le bouton Add and configure](Images/uc7-ex3-add-and-configure.png)

    > [!TIP]
    > **Recommandé, absent du lab d'origine :** dans les détails de l'outil, remplacez le nom `Send an email (V2)` par `Reply to email`, le nom que citent les instructions. Les captures gardent le nom par défaut.

1. Pour **To**, réglez **Fill using** sur **Custom value** et saisissez `<VOTRE-ADRESSE>`.

    ![Entrée To avec Custom value et l'adresse du destinataire](Images/uc7-ex3-to-custom.png)

1. Pour **Subject**, sélectionnez **Customize**, puis saisissez la description suivante :

    ```text
    Always use exactly: "Zava IT Help Desk - Response to your request".
    ```

    ![Entrée Subject avec le lien Customize](Images/uc7-ex3-subject-customize.png)

    ![Description de l'entrée Subject renseignée](Images/uc7-ex3-subject-description.png)

1. Pour **Body**, sélectionnez **Customize**, puis vérifiez ou saisissez la description suivante :

    ```text
    Write the email body using minimal HTML that renders well in Outlook. Use <p> for paragraphs, <br> for line breaks, and <ul>/<ol> for bullet points. Format all URLs as HTML links using <a href="...">. Do not use Markdown. Do not include <html> or <head> tags.
    ```

    ![Description de l'entrée Body renseignée](Images/uc7-ex3-outlook-tool.png)

    > [!NOTE]
    > Dans ce lab, l'e-mail de test vient de votre propre boîte, d'où un destinataire fixe : la réponse de l'agent arrive aussi chez vous. En production, laissez l'agent remplir **To** avec l'expéditeur de l'e-mail reçu. L'objet de la réponse ne contient pas « Support » : elle ne redéclenche donc pas l'agent.

1. Sélectionnez **Save**.

    ![Outil Send an email (V2) configuré avec le bouton Save](Images/uc7-ex3-save.png)

1. Dans la liste des outils, vérifiez que **List Records** et **Send an email (V2)** apparaissent.

    ![Liste des outils de l'agent avec Send an email (V2) et List Records](Images/uc7-ex3-tools-list.png)

#### Écrire les instructions de l'agent

1. Dans l'onglet **Overview**, sélectionnez **Edit** dans la section **Instructions**.

1. Remplacez le texte par les instructions suivantes, puis sélectionnez **Save** :

    ```text
    You are the Zava Retail IT help desk agent. You are started by a new email.

    1. Only handle emails whose subject contains the word "Support". If the subject does not contain "Support", stop and do nothing.
    2. Read the email body and list each separate question the sender asks.
       For each question, do a separate search of your knowledge sources.
    3. If the email mentions a ticket number, for example INC0000059, use the "Get ServiceNow ticket details" tool once for each ticket.
       Build the query as numberCONTAINS followed by the ticket number, for example numberCONTAINSINC0000059.
    4. When you have the answers and ticket details, use the "Reply to email" tool to reply to the sender.
       - Answer every question, and give the status and latest update of every ticket.
       - Include links to the knowledge articles you used.
       - Reply in the same language as the original email.
       - Keep a friendly, professional tone and sign the email "Zava IT Help Desk".
    5. Never send more than one reply for the same email.
    ```

    ![Section Instructions avec les instructions complètes et le bouton Save](Images/uc7-ex3-instructions.png)

#### Ajouter le déclencheur sur l'arrivée d'un e-mail

C'est le déclencheur qui rend l'agent autonome.

1. Dans l'onglet **Overview**, section **Triggers**, sélectionnez **+ Add trigger**.

    ![Section Triggers de la page Overview avec le bouton Add trigger](Images/uc7-ex4-add-trigger.png)

1. Dans la fenêtre **Add trigger**, sélectionnez **When a new email arrives (V3)** (Office 365 Outlook), puis **Next**.

    ![Fenêtre Add trigger avec When a new email arrives (V3) et le bouton Next](Images/uc7-ex4-select-trigger.png)

1. Relisez les détails du déclencheur, puis sélectionnez **Continue**.

    ![Détails du déclencheur When a new email arrives (V3) avec le bouton Continue](Images/uc7-ex4-trigger-continue.png)

1. Vérifiez que les connexions nécessaires sont actives, avec une coche verte, puis sélectionnez **Next**.

    ![Connexions du déclencheur avec leurs coches vertes et le bouton Next](Images/uc7-ex4-trigger-connections.png)

    > [!NOTE]
    > Si la connexion Outlook n'a pas de coche verte, sélectionnez le compte, puis choisissez votre compte de lab ou créez une nouvelle connexion.

1. Dans les options du déclencheur, réglez **Folder** sur **Inbox**. Laissez **To**, **CC** et **To or CC** vides.

    ![Sélecteur de dossier du déclencheur avec Inbox mis en évidence](Images/uc7-ex4-trigger-folder.png)

1. Si le champ **Subject Filter** est disponible, saisissez `Support`, puis sélectionnez **Create trigger**.

    ```text
    Support
    ```

    ![Options du déclencheur avec le dossier Inbox, le champ Subject Filter et le bouton Create trigger](Images/uc7-ex4-create-trigger.png)

    > [!NOTE]
    > Le filtre sur l'objet garantit que seuls les e-mails contenant « Support » démarrent l'agent, ce qui économise des crédits Copilot. Si l'option n'existe pas, laissez-la : l'étape 1 des instructions demande déjà à l'agent d'ignorer les autres e-mails.

1. Quand le message **Time to test your trigger!** apparaît, sélectionnez **Close**.

    ![Message Time to test your trigger! avec le bouton Close](Images/uc7-ex4-trigger-added.png)

1. Vérifiez que **When a new email arrives (V3)** apparaît sous **Triggers**.

    ![Section Triggers avec le déclencheur When a new email arrives (V3)](Images/uc7-ex4-trigger.png)

#### Tester le déclencheur

1. Sous **Triggers**, sélectionnez l'icône en forme de fiole de test à côté du déclencheur. L'agent attend un e-mail correspondant.

    ![Déclencheur When a new email arrives (V3) avec l'icône de test](Images/uc7-ex4-test-flask.png)

    > [!NOTE]
    > Vous pouvez aussi lancer le test depuis l'onglet **Preview**.

1. Dans un nouvel onglet, ouvrez [Outlook](https://outlook.office.com/) et sélectionnez **New mail**.

    ![Outlook sur le web avec le bouton New mail](Images/uc7-ex4-outlook-new-mail.png)

1. Renseignez l'e-mail suivant, puis **Send** :

    - **To** : `<VOTRE-ADRESSE>`
    - **Subject** : l'agent ne traite que les e-mails dont l'objet contient **Support**.

        ```text
        Support: Password reset and ticket updates
        ```

    - **Body** :

        ```text
        Hi!

        I hope you're doing well!

        I had a couple of questions - what are the steps again to reset your Now Support user password?
        Also, was wondering if you had an update on my cases INC0000059 and INC0000055

        Much appreciated.
        Thanks!
        Patricia Gray
        Store Operations
        ```

    ![E-mail de test Support renseigné dans Outlook avec le bouton Send](Images/uc7-ex4-sample-email.png)

1. Revenez dans Copilot Studio. Le test démarre automatiquement à l'arrivée de l'e-mail.

    > [!NOTE]
    > Le déclencheur vérifie les nouveaux e-mails périodiquement : le test peut mettre 1 à 5 minutes à démarrer.

1. Dans le volet de test, vérifiez que **End user preview** est désactivé et lisez le suivi d'activité à côté de la conversation. Vérifiez que l'agent :

    - a reçu les détails de l'e-mail depuis le déclencheur (**Trigger detected**) ;
    - a lancé une recherche dans les connaissances pour la question sur le mot de passe ;
    - a appelé l'outil ServiceNow pour INC0000059 et INC0000055 ;
    - a appelé l'outil d'envoi d'e-mail une seule fois.

    ![Volet de test avec le suivi d'activité de l'agent déclenché par l'e-mail](Images/uc7-ex4-activity-map.png)

    > [!TIP]
    > Sélectionnez la carte de raisonnement pour voir pourquoi l'agent a choisi chaque étape.

1. Dans Outlook, ouvrez l'e-mail **Zava IT Help Desk - Response to your request**. Vérifiez que la réponse :

    - explique les étapes de réinitialisation du mot de passe Now Support, avec les liens vers la source ;
    - donne l'état de chacun des deux incidents ;
    - est mise en forme avec des paragraphes lisibles et des listes à puces.

    ![Réponse de l'agent dans Outlook avec les étapes de réinitialisation et l'état des tickets](Images/uc7-ex4-reply-email.png)

#### Publier, affiner et retester l'agent

L'agent ne s'exécute pas seul tant qu'il n'est pas publié.

1. En haut à droite, sélectionnez **Publish**.

    ![Page de l'agent avec le bouton Publish en haut à droite](Images/uc7-ex5-publish.png)

1. Dans la boîte de dialogue **Publish this agent**, relisez les informations : s'il manque le nom, la description ou les instructions, complétez-les d'abord dans l'onglet **Overview**. Confirmez avec **Publish** et attendez la fin de la publication.

    ![Boîte de dialogue Publish this agent avec les avertissements et le bouton Publish](Images/uc7-ex5-publish-dialog.png)

    > [!NOTE]
    > La boîte de dialogue rappelle que le déclencheur utilise les identifiants de l'auteur de l'agent : c'est votre compte qui lit la boîte et envoie les réponses.

1. Dans l'onglet **Overview**, section **Instructions**, sélectionnez **Edit**. Ajoutez les lignes suivantes à la fin des instructions, puis **Save** :

    ```text
    6. For each ticket that is not Resolved or Closed, add a "Next steps" section to the reply that says the IT team will follow up within 4 business hours.
    7. End every reply with: "Reply to this email if you need more help."
    ```

    ![Instructions complétées des lignes 6 et 7 avec le bouton Save](Images/uc7-ex5-instructions-update.png)

1. Dans le volet **Test your agent**, sélectionnez **New test session**.

    ![Volet de test avec le bouton New test session](Images/uc7-ex5-new-test-session.png)

1. Sélectionnez **...** en haut du volet de test, puis **Test trigger**, et choisissez **When a new email arrives (V3)**.

    ![Menu ... du volet de test avec l'option Test trigger et le déclencheur When a new email arrives (V3)](Images/uc7-ex5-test-trigger-menu.png)

1. Dans la fenêtre **Test your trigger**, choisissez l'événement correspondant à l'e-mail **Support: Password reset and ticket updates**, puis **Start testing**.

    ![Fenêtre Test your trigger avec la liste des événements précédents et le bouton Start testing](Images/uc7-ex5-select-event.png)

    > [!NOTE]
    > Rejouer un événement passé relance l'agent sur le même e-mail : inutile d'en envoyer un nouveau.

1. Attendez **Trigger detected** et la fin de l'exécution. Dans le suivi d'activité, vérifiez que l'agent a interrogé la connaissance, appelé **List Records** pour INC0000059 et INC0000055, et appelé **Send an email (V2)** une seule fois.

    ![Suivi d'activité de la nouvelle exécution avec l'envoi de la réponse](Images/uc7-ex5-activity-map.png)

1. Dans Outlook, ouvrez le nouvel e-mail **Zava IT Help Desk - Response to your request** et vérifiez que :

    - les tickets ouverts ont une section **Next steps** ;
    - la réponse se termine par **Reply to this email if you need more help.**

    ![Nouvelle réponse de l'agent dans Outlook](Images/uc7-ex5-reply-email.png)

1. Revenez dans Copilot Studio, sélectionnez **Publish**, puis **Publish** à nouveau pour mettre en service les instructions mises à jour.

    ![Page de l'agent avec le bouton Publish](Images/uc7-ex5-republish.png)

    ![Boîte de dialogue Publish this agent avec le bouton Publish](Images/uc7-ex5-republish-confirm.png)

    > [!IMPORTANT]
    > Une fois publié, l'agent répond à chaque e-mail dont l'objet contient « Support ». Pensez à le désactiver ou à supprimer son déclencheur à la fin de l'atelier, ou supprimez l'environnement comme décrit dans [Nettoyer l'environnement](#nettoyage).

### 🏅 Félicitations ! Vous avez terminé le cas d'usage nº 7 !



### Testez votre compréhension

* Pourquoi le filtre sur l'objet est-il placé à la fois dans le déclencheur et dans les instructions ?
* Qu'apporteraient des noms d'outils alignés sur les instructions à l'orchestration générative ?
* Quelles précautions prendre avant de laisser un agent autonome répondre à de vrais utilisateurs : destinataire, langue, nombre de réponses, crédits consommés ?


<a id="cas-8-agent-langage-naturel"></a>
## 🧱 Cas d'usage nº 8 : générer un agent en langage naturel dans Copilot Studio

> [!IMPORTANT]
> Ce cas d'usage demande l'environnement **DevOne-&lt;initiales&gt;** créé dans les [prérequis](#creer-environnement). Contrairement aux cas nº 4, 6 et 7, il se déroule dans la **nouvelle expérience** de Copilot Studio.

Jusqu'ici, vous avez écrit vous-même les instructions de chaque agent. La nouvelle expérience de Copilot Studio permet de décrire en une phrase l'agent voulu et de laisser Copilot Studio construire un agent principal accompagné de sous-agents spécialisés. Vous allez générer un assistant de questions-réponses ancré dans un site public, puis observer comment il traite une question dans son périmètre, une question en limite de périmètre et une demande créative.

| Cas d'usage | Valeur ajoutée | Effort estimé |
|----------|-------------|------------------|
| Générer un agent en langage naturel dans Copilot Studio | Obtenir un agent multi-agents fonctionnel à partir d'une simple description | 40 minutes |

> [!NOTE]
> Le titre et la synthèse du lab d'origine annoncent la création d'une **action d'invite** (prompt action) dans une rubrique « Generate questions for a quiz », avec des paramètres d'entrée. Les étapes correspondantes ne figurent pas dans le lab d'origine : ce cas d'usage reprend fidèlement les étapes disponibles, centrées sur la génération d'un agent en langage naturel. Le quiz est demandé directement à l'agent.

### Objectif

Générer un agent à partir d'une description, l'ancrer dans un site public, puis le tester dans le volet **Preview** en lisant la carte d'activité.



### Instructions pas à pas

#### Générer l'agent

1. Ouvrez [Copilot Studio](https://copilotstudio.microsoft.com/) dans la nouvelle expérience. En bas du volet de gauche, vérifiez que l'environnement **DevOne-&lt;initiales&gt;** est sélectionné, puis sélectionnez **Other ways to build**.

    ![Accueil de la nouvelle expérience Copilot Studio avec l'environnement en bas à gauche et la carte Other ways to build](Images/uc8-ex1-other-ways-to-build.png)

1. Sur la page **Other ways to build**, sélectionnez **Customer Assist Agent**.

    ![Page Other ways to build avec la carte Customer Assist Agent](Images/uc8-ex1-customer-assist-agent.png)

1. Sur la page **Create your Customer Assist Agent**, saisissez la description suivante sous **Describe what you want to build**, puis sélectionnez **Generate** :

    ```text
    I want you to be a question and answering assistant that can answer common questions from users using the content of a website
    ```

    ![Page Create your Customer Assist Agent avec la description saisie et le bouton Generate](Images/uc8-ex1-describe-generate.png)

1. Une fois l'agent généré, dans l'onglet **Build**, sélectionnez la carte de l'agent principal **Website Q&A Assistant** pour ouvrir ses paramètres.

    ![Onglet Build avec l'agent principal Website Q&A Assistant et ses sous-agents](Images/uc8-ex1-primary-agent-card.png)

    > [!NOTE]
    > L'agent est créé avec des sous-agents, comme **Content Lookup** et **Clarification & Context**. Attendez la fin de l'état **Setting up** avant de continuer.

#### Ancrer l'agent dans un site public

1. Dans le volet **Website Q&A Assistant**, descendez jusqu'à la section **Knowledge** et sélectionnez l'icône **+**.

    ![Volet de l'agent principal avec la section Knowledge et l'icône d'ajout](Images/uc8-ex1-knowledge-add.png)

1. Sur la page **Add knowledge**, sous **Featured**, sélectionnez **Public websites**.

    ![Page Add knowledge avec l'option Public websites](Images/uc8-ex1-public-websites.png)

1. Sur la page **Add public websites**, saisissez l'adresse suivante dans **Public website link**, puis sélectionnez **Add to agent** :

    ```text
    www.microsoft.com
    ```

    ![Page Add public websites avec l'adresse saisie et le bouton Add to agent](Images/uc8-ex1-add-website.png)

#### Tester l'agent

1. Sélectionnez l'onglet **Preview**, vérifiez que **Web Chat** est sélectionné, saisissez le message suivant, puis sélectionnez **Send** :

    ```text
    What is Copilot Studio?
    ```

    ![Onglet Preview avec Web Chat et la question saisie](Images/uc8-ex1-preview-copilot-studio.png)

1. Lisez la réponse. Dans le volet **Activity map**, constatez que l'agent a interrogé la source connectée et renvoyé des citations issues de microsoft.com.

    ![Réponse de l'agent avec la carte d'activité montrant la recherche dans les connaissances et les citations](Images/uc8-ex1-response-citations.png)

1. Saisissez le message suivant, puis **Send** :

    ```text
    What is the latest xbox model?
    ```

    ![Question sur le dernier modèle Xbox saisie dans Web Chat](Images/uc8-ex1-prompt-xbox.png)

1. Lisez la réponse et les citations associées.

    ![Réponse de l'agent sur la Xbox avec ses citations dans la carte d'activité](Images/uc8-ex1-response-xbox.png)

1. Saisissez le message suivant, puis **Send** :

    ```text
    Create 5 questions for a quiz based on geography and format the quiz as multiple choice with the correct option in parentheses.
    ```

    ![Demande de quiz de géographie saisie dans Web Chat](Images/uc8-ex1-prompt-quiz.png)

1. Lisez la réponse : l'agent génère un quiz de géographie à choix multiples, avec la bonne réponse entre parenthèses pour chaque question.

    ![Quiz de géographie à choix multiples généré par l'agent](Images/uc8-ex1-response-quiz.png)

### 🏅 Félicitations ! Vous avez terminé le cas d'usage nº 8 !



### Testez votre compréhension

* Quels sous-agents Copilot Studio a-t-il générés, et quel rôle joue chacun ?
* Pour la question sur la Xbox, la réponse vient-elle de microsoft.com ou des connaissances générales du modèle ? Comment le vérifier dans la carte d'activité ?
* Dans quel cas préféreriez-vous une action d'invite dans une rubrique, avec des paramètres explicites, plutôt qu'une demande libre comme le quiz ?



<a id="nettoyage"></a>
## 🧹 Nettoyer l'environnement (facultatif)

À faire uniquement quand vous avez terminé **tous** les cas d'usage Copilot Studio. Supprimer l'environnement supprime aussi les agents des cas nº 4, 6, 7 et 8, ainsi que le déclencheur de l'agent autonome.

1. Ouvrez le [centre d'administration Power Platform](https://admin.powerplatform.microsoft.com) et sélectionnez **Manage** dans le volet de gauche.

1. Sélectionnez **Environments**, puis l'environnement **DevOne-&lt;initiales&gt;**. Sélectionnez **...** dans la barre de commandes, puis **Delete**.

    ![Liste des environnements avec le menu ... et l'option Delete](Images/cleanup-delete-environment.png)

1. Dans la boîte de dialogue **Delete environment**, saisissez le nom exact de l'environnement, puis sélectionnez **Confirm**.

    ![Boîte de dialogue Delete environment avec le champ de confirmation et le bouton Confirm](Images/cleanup-confirm-delete.png)

    > [!NOTE]
    > Les administrateurs disposent de 7 jours pour récupérer un environnement supprimé.

Pensez aussi à vérifier que les workflows du [cas d'usage nº 1](#cas-1-workflow-tri-emails) sont tous à l'état **Turned off**.



## 🏆 Synthèse des apprentissages

Les huit cas d'usage parcourent toute la gamme de l'IA agentique Microsoft : de l'automatisation décrite en une phrase à l'agent qui agit seul.

* **Le bon outil pour le bon besoin.** Workflows (Frontier) pour un processus répétitif avec des étapes claires, Agent Builder pour un agent ancré dans quelques documents, Copilot Cowork pour une tâche complète à travers plusieurs applications, Copilot Studio dès qu'il faut des outils, des déclencheurs ou une publication contrôlée.
* **L'humain reste dans la boucle.** Approbation avant envoi au cas nº 1, validation de chaque action par Cowork au cas nº 3, brouillon adressé à soi-même avant diffusion : l'automatisation est acceptable quand elle laisse la décision au bon endroit.
* **Ancrer, c'est aussi restreindre.** Couper Outlook, Teams et le web dans l'agent terrain, interdire l'annuaire à l'agent RH : les réponses deviennent homogènes et vérifiables.
* **Le contexte fait la qualité.** Work IQ trouve les e-mails et les réunions sans qu'on les joigne. Le prompt de contexte du directeur des opérations rend les diagnostics pertinents. Un prompt détaillé transforme une synthèse d'acquisition en rapport exploitable.
* **Ce que l'agent lit détermine ce qu'il fait.** Nom des outils, description des entrées, instructions numérotées : ce sont ces textes que l'orchestration utilise pour décider. Un outil mal nommé est un outil que l'agent n'appelle pas.
* **Un agent autonome se teste avant de se publier.** Rejouer un événement passé, lire la carte d'activité, vérifier le nombre de réponses : un agent qui écrit seul à des utilisateurs mérite plus de tests qu'un agent conversationnel.



## 🔍 Conclusions et recommandations

**Les règles d'or à emporter en projet réel :**

* **Commencez par le processus, pas par l'outil.** Décrivez qui fait quoi, quand et avec quelle validation, puis choisissez entre workflow, agent ou Cowork.
* **Relisez toujours ce que l'IA a généré.** Un workflow ou un agent produit en langage naturel est un brouillon : vérifiez le déclencheur, les filtres, les destinataires et les conditions avant de l'activer.
* **Mettez une approbation humaine avant toute action visible par un tiers** : e-mail à la direction, réponse à un client, publication dans un canal.
* **Limitez les sources et les actions au strict nécessaire.** Moins de sources, c'est moins de réponses à côté. Moins d'actions, c'est des choix plus prévisibles et plus sûrs.
* **Nommez et décrivez soigneusement outils et entrées.** C'est souvent là que se joue un agent qui fonctionne ou non.
* **Surveillez la consommation.** Déclencheurs, workflows et agents autonomes consomment des crédits Copilot à chaque exécution : filtrez au plus près de la source et désactivez ce qui ne sert plus.
* **Travaillez sur un environnement dédié.** Environnement de développement pour construire, tenant de démonstration pour les ateliers, jamais la production pour expérimenter.

En appliquant ces principes, vous accompagnerez vos clients du premier workflow à l'agent autonome, avec des automatisations qui font gagner du temps sans faire perdre le contrôle.
