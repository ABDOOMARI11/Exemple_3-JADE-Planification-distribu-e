# TP JADE : Simulation d'un Système de Livraison Multi-Agent avec Contract Net Protocol

## 🎯 Objectif du TP

Réaliser un système multi-agent simulant un service de livraison coordonnée où :
- Un **ManagerAgent** coordonne les livraisons
- Plusieurs **DeliveryAgent** (livreurs) proposent leurs services
- Le protocole **FIPA Contract Net** est utilisé pour l'attribution des tâches

---

## 📋 Prérequis

- **Java JDK 8+**
- **JADE 4.5+** (Java Agent DEvelopment Framework)
- Un IDE Java (Eclipse, IntelliJ IDEA, NetBeans, etc.)

---

## 🏗️ Architecture du Projet
```
projet-jade-livraison/
├── src/
│   └── jade/
│       ├── DeliveryTask.java      # Modèle de données (tâche de livraison)
│       ├── DeliveryAgent.java     # Agent livreur (responder)
│       ├── ManagerAgent.java      # Agent coordinateur (initiator)
│       └── MainContainer.java     # Point d'entrée du système
└── lib/
    └── jade.jar                   # Bibliothèque JADE
```

---

## 🧪 Concepts JADE Illustrés

✅ **Protocole FIPA-ContractNet** (négociation standard SMA)  
✅ **Messages ACL asynchrones** (CFP, PROPOSE, ACCEPT_PROPOSAL, REJECT_PROPOSAL, INFORM)  
✅ **Coordination distribuée** entre agents autonomes  
✅ **Communication inter-agent** via AID et MessageTemplate  

---

## 📝 Étapes du TP

### **Étape 1 : Créer le modèle de données**

Créez le fichier `DeliveryTask.java` pour représenter une tâche de livraison.
```java
package jade;

public class DeliveryTask {
    private String id;
    private String destination;
    private double distance;

    public DeliveryTask(String id, String destination, double distance) {
        this.id = id;
        this.destination = destination;
        this.distance = distance;
    }

    public String getId() {
        return id;
    }

    public String getDestination() {
        return destination;
    }

    public double getDistance() {
        return distance;
    }

    @Override
    public String toString() {
        return id + " -> " + destination + " (" + distance + " km)";
    }
}
```

**📌 Rôle :** Encapsule les informations d'une tâche (identifiant, destination, distance).

---

### **Étape 2 : Créer l'agent livreur (DeliveryAgent)**

Créez le fichier `DeliveryAgent.java` qui réagit aux appels d'offres.
```java
package jade;

import jade.core.Agent;
import jade.lang.acl.ACLMessage;
import jade.proto.ContractNetResponder;

import java.util.Random;

public class DeliveryAgent extends Agent {

    @Override
    protected void setup() {
        System.out.println(getLocalName() + " prêt à recevoir des tâches...");

        addBehaviour(new ContractNetResponder(this, null) {

            @Override
            protected ACLMessage handleCfp(ACLMessage cfp) {
                System.out.println(getLocalName() + " a reçu une CFP : " + cfp.getContent());

                // Calcul d'un coût aléatoire entre 10 et 30
                double cost = 10 + new Random().nextDouble() * 20;
                
                ACLMessage propose = cfp.createReply();
                propose.setPerformative(ACLMessage.PROPOSE);
                propose.setContent(String.valueOf(cost));
                
                System.out.println(getLocalName() + " propose un coût = " + cost);
                return propose;
            }

            @Override
            protected ACLMessage handleAcceptProposal(ACLMessage cfp, ACLMessage propose, ACLMessage accept) {
                System.out.println(getLocalName() + " a reçu ACCEPT_PROPOSAL → Exécution de la tâche...");

                // Simulation du temps de livraison
                doWait(2000);

                ACLMessage inform = accept.createReply();
                inform.setPerformative(ACLMessage.INFORM);
                inform.setContent("Livraison terminée !");
                return inform;
            }

            @Override
            protected void handleRejectProposal(ACLMessage cfp, ACLMessage propose, ACLMessage reject) {
                System.out.println(getLocalName() + " a reçu REJECT_PROPOSAL → Ignoré.");
            }
        });
    }
}
```

**📌 Rôle :** 
1. Reçoit un **CFP** (Call For Proposal)
2. Calcule et envoie une **proposition de coût**
3. Si accepté → exécute la tâche et envoie **INFORM**
4. Si rejeté → ignore la tâche

---

### **Étape 3 : Créer l'agent manager (ManagerAgent)**

Créez le fichier `ManagerAgent.java` qui coordonne les livraisons.
```java
package jade;

import jade.core.AID;
import jade.core.Agent;
import jade.lang.acl.ACLMessage;
import jade.proto.ContractNetInitiator;

import java.util.*;

public class ManagerAgent extends Agent {

    @Override
    protected void setup() {
        System.out.println(getLocalName() + " démarré. Envoi de tâches aux livreurs...");

        // Liste de tâches à livrer
        List<DeliveryTask> tasks = Arrays.asList(
                new DeliveryTask("T1", "Centre-ville", 5.0),
                new DeliveryTask("T2", "Quartier Nord", 10.0),
                new DeliveryTask("T3", "Zone Industrielle", 7.0)
        );

        // Pour chaque tâche, lancer un appel d'offres (CFP)
        for (DeliveryTask task : tasks) {
            ACLMessage cfp = new ACLMessage(ACLMessage.CFP);
            cfp.setContent(task.toString());

            // Envoi du CFP à tous les livreurs connus
            cfp.addReceiver(new AID("Livreur1", AID.ISLOCALNAME));
            cfp.addReceiver(new AID("Livreur2", AID.ISLOCALNAME));
            cfp.addReceiver(new AID("Livreur3", AID.ISLOCALNAME));

            addBehaviour(new ContractNetInitiator(this, cfp) {
                @Override
                protected void handlePropose(ACLMessage propose, Vector acceptances) {
                    System.out.println(propose.getSender().getLocalName() + " propose " + propose.getContent());
                }

                @Override
                protected void handleAllResponses(Vector responses, Vector acceptances) {
                    double bestOffer = Double.MAX_VALUE;
                    AID bestAgent = null;

                    // Chercher la meilleure offre
                    for (Object obj : responses) {
                        ACLMessage msg = (ACLMessage) obj;
                        if (msg.getPerformative() == ACLMessage.PROPOSE) {
                            double cost = Double.parseDouble(msg.getContent());
                            if (cost < bestOffer) {
                                bestOffer = cost;
                                bestAgent = msg.getSender();
                            }
                        }
                    }

                    // Préparer les réponses d'acceptation ou de rejet
                    for (Object obj : responses) {
                        ACLMessage response = (ACLMessage) obj;
                        ACLMessage reply = response.createReply();

                        if (response.getSender().equals(bestAgent)) {
                            reply.setPerformative(ACLMessage.ACCEPT_PROPOSAL);
                            reply.setContent("Tâche attribuée !");
                            System.out.println("→ Tâche " + task.getId() + " attribuée à " + bestAgent.getLocalName());
                        } else {
                            reply.setPerformative(ACLMessage.REJECT_PROPOSAL);
                            reply.setContent("Tâche refusée");
                        }

                        acceptances.add(reply);
                    }
                }

                @Override
                protected void handleInform(ACLMessage inform) {
                    System.out.println("✅ " + inform.getSender().getLocalName() + " a terminé la tâche !");
                }
            });
        }
    }
}
```

**📌 Rôle :**
1. Envoie un **CFP** pour chaque tâche
2. Reçoit les **propositions** des livreurs
3. Sélectionne le **meilleur coût**
4. Envoie **ACCEPT_PROPOSAL** au gagnant, **REJECT_PROPOSAL** aux autres
5. Reçoit **INFORM** à la fin de la livraison

---

### **Étape 4 : Créer le point d'entrée (MainContainer)**

Créez le fichier `MainContainer.java` pour démarrer le système.
```java
package jade;

import jade.core.Profile;
import jade.core.ProfileImpl;
import jade.core.Runtime;
import jade.wrapper.AgentController;
import jade.wrapper.ContainerController;

public class MainContainer {

    public static void main(String[] args) {
        try {
            Runtime rt = Runtime.instance();

            // Configuration du profil
            Profile profile = new ProfileImpl();
            profile.setParameter(Profile.GUI, "true"); // Activer l'interface graphique JADE
            profile.setParameter(Profile.LOCAL_HOST, "localhost"); // Adresse du host
            profile.setParameter(Profile.LOCAL_PORT, "1100"); // Port différent de 1099 (souvent déjà pris)

            // Création du Main Container
            ContainerController mainContainer = rt.createMainContainer(profile);

            if (mainContainer == null) {
                System.err.println("Erreur : le conteneur principal n’a pas pu être créé.");
                return;
            }

            // Création du Manager
            AgentController manager = mainContainer.createNewAgent(
                    "Manager",
                    "jade.ManagerAgent",
                    null
            );
            manager.start();

            // Création des livreurs
            for (int i = 1; i <= 3; i++) {
                AgentController delivery = mainContainer.createNewAgent(
                        "Livreur" + i,
                        "jade.DeliveryAgent",
                        null
                );
                delivery.start();
            }

            System.out.println("✅ Main Container et agents démarrés avec succès !");

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}

```

**📌 Rôle :** Lance la plateforme JADE et crée tous les agents.

---

## 🚀 Exécution du TP

### **1. Compiler le projet**
```bash
javac -cp jade.jar src/jade/*.java
```

### **2. Exécuter le système**
```bash
java -cp .:jade.jar jade.MainContainer
```

*(Sur Windows, remplacez `:` par `;`)*

---

## 📊 Résultat Attendu (Console)
```
Manager démarré. Envoi de tâches aux livreurs...
Livreur1 prêt à recevoir des tâches...
Livreur2 prêt à recevoir des tâches...
Livreur3 prêt à recevoir des tâches...

Livreur2 a reçu une CFP : T1 -> Centre-ville (5.0 km)
Livreur2 propose un coût = 13.7
Livreur1 propose un coût = 16.2
Livreur3 propose un coût = 11.5

→ Tâche T1 attribuée à Livreur3
Livreur3 a reçu ACCEPT_PROPOSAL → Exécution de la tâche...
✅ Livreur3 a terminé la tâche !

Livreur1 a reçu une CFP : T2 -> Quartier Nord (10.0 km)
...
```

---

## 🔍 Questions de Compréhension

1. **Quel agent envoie le message CFP ?**
2. **Comment le ManagerAgent choisit-il le meilleur livreur ?**
3. **Que se passe-t-il si un livreur n'est pas sélectionné ?**
4. **Modifiez le code pour prendre en compte la distance dans le calcul du coût.**
5. **Ajoutez un quatrième livreur et observez le comportement.**

---

## 📚 Pour Aller Plus Loin

- Ajouter un **système de réputation** pour les livreurs
- Implémenter une **gestion des pannes** (livreur indisponible)
- Utiliser un **Yellow Pages Service** pour découvrir dynamiquement les livreurs
- Intégrer une **interface graphique** pour visualiser les livraisons

---

## 📖 Références

- [Documentation JADE](https://jade.tilab.com/)
- [FIPA Contract Net Protocol](http://www.fipa.org/specs/fipa00029/)

---

**✅ TP Terminé ! Vous maîtrisez maintenant les bases du protocole Contract Net avec JADE.**
