# Dossier de Conception UML — BuildTech

**Projet :** Application Web de Gestion de Location de Matériel de Chantier (BTP)  
**Équipe :** Aya Hasoune & Yahya Sanbati — ISMAGI, Cycle Ingénieur  
**Référence :** [Cahier des charges BTP1.docx](../../Cahier%20des%20charges%20BTP1.docx) (v1.0)

---

## Table des matières

1. [Architecture & Vue d'ensemble des acteurs](#1-architecture--vue-densemble-des-acteurs)
2. [Diagramme de Cas d'Utilisation (Use Case)](#2-diagramme-de-cas-dutilisation)
3. [Fiches descriptives des Cas d'Utilisation](#3-fiches-descriptives-des-cas-dutilisation)
4. [Diagramme de Classes (Modèle du Domaine)](#4-diagramme-de-classes)
5. [Dictionnaire des données & Traçabilité RG1–RG7](#5-dictionnaire-des-données--traçabilité-rg1rg7)
6. [Diagrammes de Séquences](#6-diagrammes-de-séquences)
7. [Diagrammes d'États-Transitions](#7-diagrammes-détats-transitions)

> [!TIP]
> Les fichiers sources **PlantUML** (`.puml`) correspondants sont disponibles dans [`docs/uml/plantuml/`](./plantuml/) pour export haute résolution (SVG/PNG) vers le rapport final et le support de soutenance.

---

## 1. Architecture & Vue d'ensemble des acteurs

Conformément à la section 5 du Cahier des Charges (matrice RBAC) :

| Acteur | Rôle UML | Accès système | Périmètre fonctionnel |
| :--- | :--- | :--- | :--- |
| **Agent de location** | Acteur principal | Authentifié (`AgentLocation`) | Lecture parc machines, R/W clients, réservations, contrats PDF, cautions, états des lieux, vue du jour. |
| **Administrateur** | Acteur principal (hérite de *Agent de location*) | Authentifié (`Administrateur`) | Tous les droits de l'Agent + gestion des comptes agents, CRUD/archivage machines & tarifs, dashboard financier complet. |
| **Client (Tiers)** | Acteur secondaire | Aucun accès direct dans le MVP | Représenté physiquement en agence : fournit ses justificatifs, valide les états des lieux (départ/retour) et verse la caution via l'Agent. |

---

## 2. Diagramme de Cas d'Utilisation

> Le diagramme ci-dessous utilise `flowchart LR` pour le rendu natif GitHub/Markdown. La notation UML stricte (acteurs stick-figure, frontière système, ellipses, généralisation, `<<include>>`, `<<extend>>`) est définie dans [`plantuml/01-use-case.puml`](./plantuml/01-use-case.puml).

```mermaid
flowchart LR
    Agent(["👤 Agent de location"])
    Admin(["👤 Administrateur"])
    Client(["👤 Client (Tiers)"])

    Admin -->|hérite de| Agent

    subgraph SYS["Système BuildTech — Gestion de Location BTP (MVP)"]
        direction TB
        UC0(("UC0: S'authentifier"))

        subgraph Parc["Parc & Clientèle"]
            UC1(("UC1: Consulter & filtrer\nle parc machines [BF1,BF3]"))
            UC2(("UC2: Gérer parc machines\nCRUD & Tarifs [BF1,BF2]"))
            UC3(("UC3: Gérer clients &\nhistorique [BF4,BF5]"))
        end

        subgraph Location["Réservations, Cautions & Contrats"]
            UC4(("UC4: Consulter planning\nFullCalendar [BF8]"))
            UC5(("UC5: Créer / Modifier /\nAnnuler réservation [BF6,BF9]"))
            UC5_1(("UC5.1: Vérifier disponibilité\n& non-chevauchement\n[RG1,RG2,RG7]"))
            UC6(("UC6: Enregistrer caution\n[BF13,RG4]"))
            UC7(("UC7: Générer contrat PDF\nQuestPDF [BF10,BF11,RG3]"))
        end

        subgraph Inspections["États des Lieux & Clôture"]
            UC8(("UC8: Réaliser état des lieux\nde Départ [BF15]"))
            UC9(("UC9: Réaliser état des lieux\nde Retour [BF16]"))
            UC10(("UC10: Clôturer contrat &\nrestituer caution [BF14,RG5]"))
            UC10_1(("UC10.1: Calculer retenue\ndégradation [RG6]"))
        end

        subgraph Pilotage["Pilotage & Administration"]
            UC11(("UC11: Consulter vue du jour\n[BF18]"))
            UC12(("UC12: Consulter dashboard\nfinancier & KPIs [BF18]"))
            UC13(("UC13: Gérer comptes\nutilisateurs Agents [RBAC]"))
        end
    end

    Agent --> UC0
    Agent --> UC1
    Agent --> UC3
    Agent --> UC4
    Agent --> UC5
    Agent --> UC7
    Agent --> UC8
    Agent --> UC9
    Agent --> UC10
    Agent --> UC11

    Admin --> UC2
    Admin --> UC12
    Admin --> UC13

    UC5 -. "<<include>>" .-> UC5_1
    UC7 -. "<<include>>" .-> UC6
    UC10 -. "<<include>>" .-> UC9
    UC10_1 -. "<<extend>>" .-> UC10

    UC8 --- Client
    UC9 --- Client
```

---

## 3. Fiches descriptives des Cas d'Utilisation

### UC1 (CDC) — Gérer la réservation, la caution et le contrat PDF (`UC5` + `UC6` + `UC7`)
- **Acteur principal :** Agent de location (ou Administrateur)
- **Préconditions :** L'utilisateur est authentifié (`UC0`). Le client et la machine existent dans la base.
- **Scénario nominal :**
  1. L'agent consulte le planning FullCalendar (`UC4`) et filtre les machines disponibles (`UC1`).
  2. Il sélectionne le client, la machine et la plage (`DateDebut`, `DateFin`).
  3. Le système vérifie la cohérence temporelle (`RG7`), l'état de la machine (`RG2`), et l'absence de chevauchement (`RG1`).
  4. Le système crée la réservation et calcule `PrixTotal = Jours × PrixParJour` (`RG3`).
  5. L'agent saisit obligatoirement la caution (`Montant`, `ModePaiement`, `Reference`) (`RG4`).
  6. Le système génère le contrat au statut `Réservé` et produit le PDF imprimable via **QuestPDF**.
- **Exceptions :**
  - `E1 (RG7)` : `DateFin <= DateDebut` → rejet avec message d'erreur.
  - `E2 (RG2)` : Machine `EnMaintenance` ou `Indisponible` → machine verrouillée dans le module de réservation.
  - `E3 (RG1)` : Conflit de dates avec une réservation validée existante → blocage transactionnel.
  - `E4 (RG4)` : Caution non saisie → impossibilité de valider ou d'éditer le contrat.

### UC2 (CDC) — Exécuter les états des lieux et clôturer la location (`UC8` + `UC9` + `UC10`)
- **Acteur principal :** Agent de location — **Acteur secondaire :** Client (validation contradictoire)
- **Préconditions :** Contrat au statut `Réservé` (pour Départ) ou `EnCours` (pour Retour).
- **Scénario nominal (Départ) :**
  1. Lors de la remise de l'engin, l'agent remplit l'état des lieux de départ (kilométrage/heures, niveau carburant, checklist, photos) et fait valider le client.
  2. Le système enregistre l'`EtatDesLieux (Depart)`, passe le contrat à `EnCours` et bascule la machine au statut `Louee`.
- **Scénario nominal (Retour & Clôture) :**
  1. Au retour, l'agent réalise l'état des lieux de retour contradictoire avec le client.
  2. Une fois le formulaire de retour validé (`RG5`), le système autorise le traitement de la caution.
  3. En cas de dégradation, l'agent saisit une retenue (`<= Caution.Montant`, `RG6`) et un motif.
  4. Le système calcule `MontantRestitue = Montant - Retenue`, clôture le contrat (`Cloture`) et remet la machine en statut `Disponible` (ou `EnMaintenance` si réparation nécessaire).

### UC3 (CDC) — Administrer l'agence et superviser la flotte (`UC2` + `UC12` + `UC13`)
- **Acteur principal :** Administrateur
- **Préconditions :** Compte disposant du rôle `Administrateur`.
- **Scénario nominal :**
  1. Création, modification ou désactivation des comptes `Agent de location` via ASP.NET Core Identity.
  2. Ajout, modification, ajustement des tarifs journaliers (`PrixParJour`, `MontantCaution`), mise en maintenance ou archivage des machines.
  3. Consultation du tableau de bord analytique complet (taux d'occupation, retours du jour, chiffre d'affaires sur la période).

---

## 4. Diagramme de Classes

```mermaid
classDiagram
    direction TB

    class ApplicationUser {
        +string Id
        +string Nom
        +string Prenom
        +string Email
        +string PasswordHash
        +RoleUtilisateur Role
        +bool EstActif
        +DateTime DateCreation
    }

    class Client {
        +int Id
        +string Nom
        +string? RaisonSociale
        +TypeClient TypeClient
        +string CIN_ICE
        +string Telephone
        +string Email
        +string Adresse
        +ConsulterHistorique() List~Reservation~
    }

    class Machine {
        +int Id
        +string Nom
        +string Type
        +string Reference
        +string Marque
        +string Modele
        +decimal PrixParJour
        +decimal MontantCaution
        +StatutMachine Statut
        +string? PhotoUrl
        +bool EstArchivee
        +EstReservable(DateTime debut, DateTime fin) bool
        +ChangerStatut(StatutMachine nouveauStatut) void
    }

    class Reservation {
        +int Id
        +int ClientId
        +int MachineId
        +string AgentId
        +DateTime DateDebut
        +DateTime DateFin
        +StatutReservation Statut
        +DateTime DateCreation
        +ValiderCoherenceDates() bool
        +CalculerNombreJoursEffectifs() int
        +Annuler() void
    }

    class Contrat {
        +int Id
        +int ReservationId
        +string NumeroContrat
        +DateTime DateCreation
        +decimal PrixTotal
        +StatutContrat Statut
        +CalculerPrixTotal(int jours, decimal prixJourHT) decimal
        +PeutEtreValide() bool
        +Cloturer() void
    }

    class Caution {
        +int Id
        +int ContratId
        +decimal Montant
        +ModePaiementCaution ModePaiement
        +string Reference
        +DateTime DateVersement
        +decimal MontantRestitue
        +decimal Retenue
        +string? Motif
        +StatutCaution Statut
        +DateTime? DateRestitution
        +AppliquerRetenue(decimal retenue, string motif) void
        +LibererCaution(bool etatRetourValide) void
    }

    class EtatDesLieux {
        +int Id
        +int ContratId
        +string AgentId
        +TypeEtatDesLieux Type
        +DateTime Date
        +decimal KilometrageHeures
        +string NiveauCarburant
        +string ChecklistEtat
        +string? Remarques
        +string? PhotosUrl
        +bool EstValideClient
        +bool EstValide
    }

    class RoleUtilisateur {
        <<enumeration>>
        Administrateur
        AgentLocation
    }

    class TypeClient {
        <<enumeration>>
        Particulier
        Pro
    }

    class StatutMachine {
        <<enumeration>>
        Disponible
        Louee
        EnMaintenance
        Indisponible
    }

    class StatutReservation {
        <<enumeration>>
        EnAttente
        Validee
        EnCours
        Terminee
        Annulee
    }

    class StatutContrat {
        <<enumeration>>
        Reserve
        EnCours
        Cloture
        Annule
    }

    class ModePaiementCaution {
        <<enumeration>>
        Cheque
        Empreinte
        Espece
    }

    class StatutCaution {
        <<enumeration>>
        Deposee
        RestitueeTotale
        RestitueePartielle
    }

    class TypeEtatDesLieux {
        <<enumeration>>
        Depart
        Retour
    }

    Client "1" --> "0..*" Reservation : effectue
    Machine "1" --> "0..*" Reservation : concerne
    ApplicationUser "1" --> "0..*" Reservation : cree
    ApplicationUser "1" --> "0..*" EtatDesLieux : realise
    Reservation "1" --> "0..1" Contrat : genere
    Contrat "1" *-- "0..1" Caution : couvert par
    Contrat "1" *-- "0..*" EtatDesLieux : documente par
```

---

## 5. Dictionnaire des données & Traçabilité RG1–RG7

### Dictionnaire synthétique des relations

| Relation | Cardinalité | Justification métier |
| :--- | :--- | :--- |
| `Client` → `Reservation` | `1` vers `0..*` | Un client peut effectuer zéro ou plusieurs réservations dans le temps (historique BF5). |
| `Machine` → `Reservation` | `1` vers `0..*` | Une machine possède un historique de réservations non chevauchantes (RG1). |
| `Reservation` → `Contrat` | `1` vers `0..1` | Une réservation aboutit à un contrat unique une fois la caution enregistrée (RG4). |
| `Contrat` ◆→ `Caution` | `1` vers `0..1` | Composition : la caution dépend du cycle de vie du contrat et bloque sa validation (RG4). |
| `Contrat` ◆→ `EtatDesLieux` | `1` vers `0..*` | Composition : jusqu'à 2 états des lieux par contrat (`Depart` puis `Retour`). |

### Matrice de vérification des Règles de Gestion (RG)

| Règle | Formulation exacte (CDC Section 8) | Support dans le modèle UML |
| :--- | :--- | :--- |
| **RG1** | Non-chevauchement de deux réservations validées sur une même machine | `Machine.EstReservable()` + requête d'intersection `!(DateDebut < Fin && DateFin > Debut)` sur `Reservation` actives |
| **RG2** | Machine `EnMaintenance` ou `Indisponible` verrouillée en réservation | `Machine.Statut` vérifié avant création de `Reservation` |
| **RG3** | `Prix Total = Nombre de jours effectifs × Prix Journalier HT` | `Reservation.CalculerNombreJoursEffectifs()` + `Contrat.CalculerPrixTotal()` |
| **RG4** | Contrat ne peut être édité/validé sans caution valide associée | `Contrat.PeutEtreValide()` vérifie présence d'une `Caution` valide |
| **RG5** | Caution libérée uniquement après validation complète de l'état de Retour | `Caution.LibererCaution(bool etatRetourValide)` exige `EtatDesLieux(Retour).EstValide == true` |
| **RG6** | `Retenue <= Caution.Montant` | `Caution.AppliquerRetenue()` impose `0 <= Retenue <= Montant` |
| **RG7** | `DateFin > DateDebut` (date et heure) | `Reservation.ValiderCoherenceDates()` |

---

## 6. Diagrammes de Séquences

### DS1 — Création de Réservation, Saisie Caution & Génération Contrat PDF (UC1 / Étapes 1–3)

```mermaid
sequenceDiagram
    autonumber
    actor Agent as Agent de location
    participant UI as Vue FullCalendar
    participant Ctrl as ReservationController
    participant Svc as LocationService
    participant PDF as QuestPdfService
    participant DB as SQL Server (EF Core)

    Agent->>UI: Sélectionne Client, Machine, DateDebut, DateFin
    UI->>Ctrl: POST /Reservations/Create
    Ctrl->>Svc: CreerReservationAsync(dto, agentId)

    Svc->>Svc: Vérifier DateFin > DateDebut [RG7]
    alt Dates incohérentes [RG7]
        Svc-->>Ctrl: Erreur ValidationDates
        Ctrl-->>UI: Affiche alerte dates invalides
    else Dates valides
        Svc->>DB: Charger Machine(machineId)
        DB-->>Svc: Machine (Statut, PrixParJour, MontantCaution)

        alt Machine EnMaintenance ou Indisponible [RG2]
            Svc-->>Ctrl: Erreur MachineVerrouillee
            Ctrl-->>UI: Machine indisponible à la réservation
        else Machine réservable
            Svc->>DB: Vérifier chevauchement réservations actives [RG1]
            DB-->>Svc: Liste conflits

            alt Conflit de dates [RG1]
                Svc-->>Ctrl: Erreur ChevauchementDates
                Ctrl-->>UI: Créneau déjà occupé sur FullCalendar
            else Créneau libre
                Agent->>UI: Saisit Caution (Montant, Mode, Référence) [RG4]
                UI->>Ctrl: POST /Contrats/ValiderAvecCaution
                Ctrl->>Svc: ValiderContratAvecCautionAsync(dto)
                Svc->>Svc: Calculer PrixTotal = Jours × PrixParJour [RG3]
                Svc->>DB: BEGIN TRANSACTION (ACID)
                Svc->>DB: INSERT Reservation (Validee)
                Svc->>DB: INSERT Caution (Deposee)
                Svc->>DB: INSERT Contrat (Reserve, PrixTotal)
                Svc->>DB: COMMIT TRANSACTION
                DB-->>Svc: ContratId

                Svc->>PDF: GenererContratPdf(contratId)
                PDF-->>Svc: byte[] document PDF (< 3s)
                Svc-->>Ctrl: FileResult (PDF)
                Ctrl-->>Agent: Téléchargement / Impression contrat PDF
            end
        end
    end
```

### DS2 — État des Lieux de Départ & Remise du Matériel (UC2 / Étape 4)

```mermaid
sequenceDiagram
    autonumber
    actor Agent as Agent de location
    actor Client as Client (Tiers)
    participant Ctrl as EtatDesLieuxController
    participant Storage as Stockage Photos
    participant Svc as LocationService
    participant DB as SQL Server (EF Core)

    Agent->>Ctrl: Ouvre formulaire État Départ (ContratId)
    Agent->>Client: Contrôle visuel engin (km/h, carburant, checklist)
    Agent->>Ctrl: POST /EtatDesLieux/Depart (+ photos)
    Ctrl->>Storage: Enregistrer photos d'illustration
    Storage-->>Ctrl: URLs photos

    Client-->>Agent: Valide contradictoirement le départ
    Ctrl->>Svc: EnregistrerDepartAsync(contratId, donnees, estValideClient=true)
    Svc->>DB: BEGIN TRANSACTION (ACID)
    Svc->>DB: INSERT EtatDesLieux (Type=Depart, EstValide=true)
    Svc->>DB: UPDATE Contrat SET Statut = EnCours
    Svc->>DB: UPDATE Reservation SET Statut = EnCours
    Svc->>DB: UPDATE Machine SET Statut = Louee
    Svc->>DB: COMMIT TRANSACTION
    DB-->>Svc: Succès
    Svc-->>Ctrl: Confirmation remise matériel
    Ctrl-->>Agent: Contrat EnCours & Machine Louée
```

### DS3 — État des Lieux de Retour, Calcul de Retenue & Clôture (UC2 / Étapes 5–6)

```mermaid
sequenceDiagram
    autonumber
    actor Agent as Agent de location
    actor Client as Client (Tiers)
    participant Ctrl as EtatDesLieuxController
    participant Svc as CautionClotureService
    participant DB as SQL Server (EF Core)

    Agent->>Ctrl: Ouvre formulaire État Retour (ContratId)
    Agent->>Client: Inspection contradictoire au retour
    Agent->>Ctrl: POST /EtatDesLieux/Retour (+ photos, retenue, motif)

    Ctrl->>Svc: CloturerLocationAsync(contratId, retourDto)
    Svc->>Svc: Vérifier validation complète formulaire Retour [RG5]

    alt Formulaire Retour incomplet [RG5]
        Svc-->>Ctrl: Erreur EtatRetourIncomplet
        Ctrl-->>Agent: Restitution caution bloquée
    else Formulaire Retour validé
        Svc->>DB: Charger Contrat + Caution + Machine

        alt Retenue > Caution.Montant [RG6]
            Svc-->>Ctrl: Erreur PlafonnementRetenue
            Ctrl-->>Agent: Retenue plafonnée au montant de la caution
        else Retenue valide (0 <= Retenue <= Montant)
            Svc->>Svc: MontantRestitue = Caution.Montant - Retenue
            Svc->>DB: BEGIN TRANSACTION (ACID)
            Svc->>DB: INSERT EtatDesLieux (Type=Retour, EstValide=true)
            Svc->>DB: UPDATE Caution (Retenue, MontantRestitue, Statut)
            Svc->>DB: UPDATE Contrat SET Statut = Cloture
            Svc->>DB: UPDATE Reservation SET Statut = Terminee
            Svc->>DB: UPDATE Machine SET Statut = Disponible (ou EnMaintenance)
            Svc->>DB: COMMIT TRANSACTION
            DB-->>Svc: Succès
            Svc-->>Ctrl: Reçu de restitution caution & clôture
            Ctrl-->>Agent: Contrat clôturé
        end
    end
```

### DS4 — Authentification & Autorisation RBAC (ASP.NET Core Identity)

```mermaid
sequenceDiagram
    autonumber
    actor User as Utilisateur (Admin / Agent)
    participant Ctrl as AccountController
    participant Identity as Identity (UserManager / SignInManager)
    participant Guard as Filtre RBAC [Authorize]
    participant DB as SQL Server (AspNetUsers)

    User->>Ctrl: POST /Account/Login (Email, Password, CSRF Token)
    Ctrl->>Identity: PasswordSignInAsync(email, password)
    Identity->>DB: Charger ApplicationUser + Rôle
    DB-->>Identity: PasswordHash (PBKDF2) + Role
    Identity->>Identity: Vérifier hash PBKDF2 & EstActif

    alt Identifiants invalides
        Identity-->>Ctrl: Failed
        Ctrl-->>User: 401 / Message d'erreur générique
    else Authentifié
        Identity-->>Ctrl: Success + Cookie sécurisé (HttpOnly)
        Ctrl-->>User: Redirection Dashboard selon Rôle
    end

    User->>Guard: GET /Admin/Users ou POST /Machines/Create
    Guard->>Guard: Vérifier rôle == Administrateur
    alt Rôle = AgentLocation
        Guard-->>User: 403 Forbidden (Accès refusé)
    else Rôle = Administrateur
        Guard-->>User: Exécution action autorisée
    end
```

---

## 7. Diagrammes d'États-Transitions

### Cycle de vie d'une `Machine` (BF2 & Section 11)

```mermaid
stateDiagram-v2
    [*] --> Disponible : Création machine (Admin)
    Disponible --> Louee : État des lieux Départ validé
    Louee --> Disponible : État des lieux Retour conforme + Clôture
    Louee --> EnMaintenance : Retour avec panne / dégradation grave
    Disponible --> EnMaintenance : Mise en maintenance (Admin)
    EnMaintenance --> Disponible : Fin maintenance (Admin)
    Disponible --> Indisponible : Verrouillage / Archivage (Admin)
    EnMaintenance --> Indisponible : Mise hors service (Admin)
    Indisponible --> Disponible : Réactivation (Admin)
```

### Cycle de vie d'un `Contrat` (BF12, RG4 & RG5)

```mermaid
stateDiagram-v2
    [*] --> Reserve : Réservation + Caution validées [RG4]
    Reserve --> Annule : Annulation avant départ [BF9]
    Reserve --> EnCours : État des lieux Départ validé
    EnCours --> Cloture : État des lieux Retour validé + Caution traitée [RG5, RG6]
    Cloture --> [*]
    Annule --> [*]
```
