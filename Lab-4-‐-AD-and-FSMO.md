# Lab 4 - AD and FSMO

## Group

* Liam Gérard
* Théo Mertens
* Edward Gay
* Barish Ozcelik 

AI used for formatting the wiki and translation: https://www.perplexity.ai/search/peux-tu-traduire-en-anglais-ce-rZ9OlxFTQcG7I1PzevLCAQ?preview=1#1

---

## What is a Domain Controller?

A Domain Controller is a server that hosts Active Directory. Active Directory is the database and directory service that allows an organization to manage:

* users
* groups
* computers
* authorization and access rights
* Group Policy Objects (GPOs)

The domain controller uses this information to:

* authenticate domain users
* apply security rules and GPOs set in the Active Directory
* control and secure access to resources

It ensures that only authorized users can access certain things in the network by checking login credentials.


---

# Introduction

This wiki contains all the observations made during the lab on Active Directory FSMO roles.  
The objective is to understand the behavior of an AD environment in case of unavailability of a critical role, and to learn how to transfer or seize these roles.

---

# 1. FSMO Overview

Active Directory relies on 5 FSMO roles:

| Role | Scope | Description |
|------|--------|-------------|
| **Schema Master** | Forest | Manages AD schema modifications |
| **Domain Naming Master** | Forest | Manages addition/removal of domains |
| **RID Master** | Domain | Assigns RID pools to DCs |
| **PDC Emulator** | Domain | Authentication, passwords, Time Server |
| **Infrastructure Master** | Domain | Updates cross-domain references |

Each role will be tested by simulating a failure as requested in the lab.

---

# 2. Promotion poste client en controller domain

To perform the exercises:

- Deploy a **second domain controller (DC2)**.  

<img alt="Capture d’écran du 2025-12-08 09-41-38" src="https://github.com/user-attachments/assets/2a2b3a8e-9a08-48e3-bf19-22d5698243ed" />

Next, during the promotion:

<img alt="image" src="https://github.com/user-attachments/assets/cf02a533-45ed-45d3-b6ce-518addfe7545" />

<img alt="image" src="https://github.com/user-attachments/assets/aa51fc5e-b55f-45e4-9ce1-424a1b295b4a" />

Go to Server Manager, click on the flag with the ⚠️ icon and you should see "Promote this server to a domain controller".

<img alt="image" src="https://github.com/user-attachments/assets/6e519b3e-84de-497e-ac95-96ce957205a8" />

Here, specify the name you have on your controller as well as your password; here we enter `Administrator`.

<img alt="image" src="https://github.com/user-attachments/assets/1f732d05-6713-4a1f-98df-a8d781416daf" />

After this is done, click Next using the default parameters each time.


To verify that the promotion of the client machine to domain controller was successful, enter the following command:

```bash
Get-ADDomainController -Filter *
```

<img alt="image" src="https://github.com/user-attachments/assets/aab43d6f-f686-4fa7-a1e1-e357d9d0e727" />

In the image above, we can see that it is indeed the client machine `PC-1601.stu1601.lab`

```bash
ComputerObjectDN : CN=PC-1601,OU=Domain Controllers,DC=stu1601,DC=lab
```

We have successfully promoted the client machine to a domain controller!

Before going further in the lab, let's first verify that everything is in order. To do this, enter:

```bash
repadmin /replsummary
```

And this command:

```bash
netdom query fsmo
```
This command allows us to know which domain controller holds which FSMO role. We get this output:

```bash
Schema master            DC-1601.stu1601.lab
Domain naming master     DC-1601.stu1601.lab
PDC                      DC-1601.stu1601.lab
RID pool manager         DC-1601.stu1601.lab
Infrastructure master    DC-1601.stu1601.lab
```

1. Schema Master -> DC-1601.stu1601.lab 

   It is the only DC that can modify the Active Directory schema.

2. Domain Naming Master
   
   It is the only one authorized to add or remove domains.

3. PDC Emulator → DC-1601

   It is the leader for passwords and time.

4. RID Pool Manager → DC-1601
   
   It is the DC that distributes RIDs, necessary for creating AD objects.


- Create **two domains** in the forest.  
- Verify FSMO roles via:
```powershell
netdom query fsmo
```

---

## Schema Master

### Procedures

- Stop the DC holding the Schema Master role.

<img width="378" height="384" alt="image" src="https://github.com/user-attachments/assets/2e8127cf-2d89-4f91-b30b-ece66e43e80a" />

- Attempt to add an attribute via ADSI Edit.

<img width="358" height="201" alt="image" src="https://github.com/user-attachments/assets/5ab6398c-e081-4574-ac7e-3dddda16eeea" />
<img width="863" height="511" alt="image" src="https://github.com/user-attachments/assets/de7ed9e6-8bba-4340-98bf-ac9415464d61" />
<img width="335" height="345" alt="image" src="https://github.com/user-attachments/assets/fa473baf-bc69-4224-9f41-e3c460993658" />
<img width="413" height="391" alt="image" src="https://github.com/user-attachments/assets/240cc081-9726-4938-8e31-545a778cb8eb" />
<img width="766" height="516" alt="image" src="https://github.com/user-attachments/assets/bdd4bd6d-8e27-45c8-9e49-b69aba3157c1" />
<img width="1078" height="716" alt="image" src="https://github.com/user-attachments/assets/f0910a3d-d116-4b98-b481-06fcea395719" />


### What do you see?

- We get an error message when we try try to create an attribute

### Why can't schema changes be made?

The AD schema is unique in the forest → only the Schema Master can modify it.  
If this DC is offline, no schema modifications are allowed.

### Write down the steps and results observed.

---

turn on the dc-1601 again, and once you are in the machine go to the terminal and type ```repadmin /replsummary``` and in our case we get this 

<img width="1268" height="451" alt="image" src="https://github.com/user-attachments/assets/e27c7c23-52c8-493f-a850-367c01dab6a1" />

The command `repadmin /replsummary`, executed on the domain controller DC-1601, reports replication errors. These errors are normal and expected because the domain controller was intentionally shut down during the FSMO tests, temporarily interrupting Active Directory replication.

## RID Master

turn off the dc-1601 one more time and go to the client vm that you have promoted to client and go to active directory domains and Trusts

<img width="722" height="441" alt="image" src="https://github.com/user-attachments/assets/767d4077-64bc-4adb-a51a-8684abdb1217" />

turn off the dc-1601 one more time and go to the client vm that you have promoted to client and go to active directory users and computers

<img width="825" height="625" alt="image" src="https://github.com/user-attachments/assets/da62ab04-76b3-4488-a7bb-9f769fd89464" />

go to the OU user that you have created, and create a user like shown in the images

<img width="823" height="563" alt="image" src="https://github.com/user-attachments/assets/06a6de0a-0cc1-4b63-ac80-e2ee5fb98faa" />

<img width="417" height="364" alt="image" src="https://github.com/user-attachments/assets/1a9422ab-4c0f-468c-a401-cb7584b1211c" />

the password is : ```Longpassword100!```

<img width="417" height="364" alt="image" src="https://github.com/user-attachments/assets/e5aaf093-85bd-4c4b-bed3-25ad6d684303" />

click on finish and we have created our user !, do the same with the 9 other users as required in the tp 

our model will be like this 

👤 User 1

* First name : User
* Last name : Test1
* Initial : (empty)
* User logon name : user1


👤 User 2

* First name : User
* Last name : Test2
* Initial : (empty)
* User logon name : user2


👤 User 3

* First name : User
* Last name : Test3
* Initial : (empty)
* User logon name : user3

... until ten

<img width="427" height="325" alt="image" src="https://github.com/user-attachments/assets/2db3b251-fd35-4ca0-9a45-62bcf2506aa9" />

#### What do you see?

We have been able to create our 10 users without any errors 

#### Why might new users fail to create?

Yes, creating new users may fail if the domain controller exhausts its pool of reserved RIDs. In this case, it must request more from the RID Master, but since it is offline, it is impossible to obtain new ones.

#### Write down the steps and results observed 

The domain controller holding the RID Master FSMO role was shut down. From the second domain controller, ten users were created using the Active Directory Users and Computers tool. The creation of the users proceeded without errors because the domain controller still had a pool of RIDs available.
---

## Domain Naming Master

### Procedures

- Stop the DC holding the role.
- Try to add a domain via Active Directory Domains and Trusts.

### Observations

- Adding the domain fails.
- Message indicating the unavailability of the Domain Naming Master.

### Explanation

This role manages the addition and removal of domains → the forest cannot evolve without it.

---

## RID Master

### Procedures

- Stop the RID Master DC.
- Create 10 new users.

### Observations

- The first users are created (local pool).
- After pool exhaustion: creation failure + SID/RID error.

### Explanation

- Each DC must request a RID pool from the RID Master.  
- Without this role, no new objects can be created after pool exhaustion.

---

## PDC Emulator

### Procedures


1. We identified it earlier with the command `netdom query fsmo` and it returned `dc-1601` on `pdc emulator`

2. Stop it 

3. Go to the client machine promoted to domain controller, then right-click on one of the users you created (for example User Test1) and click on `Reset Password`

<img width="375" height="419" alt="image" src="https://github.com/user-attachments/assets/4e84e280-bd36-4857-ad57-7949abc67db4" />

4. Change the password (```Unrondin100!``` in our case) then save it.

<img width="316" height="139" alt="image" src="https://github.com/user-attachments/assets/2e2a992e-bfd1-46d9-9f7b-7c721cddd865" />


### What do you see?

When a user’s password is changed while the domain controller holding the FSMO PDC Emulator role is turned off, the propagation of the password change is slow or impossible. The change cannot be immediately propagated to the PDC Emulator as long as it remains offline, which can cause temporary inconsistencies.

### Why might password changes fail?

Password changes might fail or not be immediately effective because the PDC Emulator is responsible for handling priority password updates and authentication consistency. When this role is unavailable, other domain controllers cannot validate or synchronize password changes correctly, leading to authentication issues.

### Write down the steps and results observed.

The PDC Emulator manages:

- priority passwords,
- time synchronization,
- NTLM authentication.

Its absence significantly disrupts domain security.

The domain controller DC-1601, which holds the FSMO PDC Emulator role, was turned off. From the secondary domain controller, the password of an existing user was modified using the Active Directory Users and Computers tool.
The password change was accepted locally, but its propagation could not be guaranteed while the PDC Emulator was offline. This demonstrates the critical role of the PDC Emulator in password management and authentication consistency.

---

## Infrastructure Master

### Procedures

* Turn off DC-1601
* Keep the other DC running

### What do you see ?

In our environment, there is only one Active Directory domain.
When the domain controller holding the Infrastructure Master role is shut down, no visible issues appear.

It is impossible to move a user from one domain to another because only one domain exists in the forest

### Why might references to moved objects not be updated correctly ?

The **Infrastructure Master** role is responsible for updating references between objects belonging to different domains.

In a multi-domain forest:

- if a user is moved from one domain to another,

- references to this user (groups, permissions, etc.) must be updated.

If the domain controller holding the Infrastructure Master role is shut down:

- these references may remain obsolete

- until the role is available again.

In a single-domain environment, this issue cannot occur because cross-domain references do not exist.

### Write down the steps and results observed

**Steps performed:**

- The domain controller DC-1601, holding the Infrastructure Master FSMO role, was shut down.

- The second domain controller remained online.

- An attempt was made to analyze moving an object between domains.

**Observed results:**

- Moving an object between domains was not possible.

- No issues or inconsistencies were observed.

- This behavior is normal, as the Active Directory forest contains only a single domain.
---

# 4. Failover and Role Transfer

Make sure to turn on both of your domain controllers:

- DC-1601 ON

- CLIENT-1601

Wait a moment, and once you are inside the VM, go to Active Directory Users and Computers.

<img width="711" height="442" alt="image" src="https://github.com/user-attachments/assets/e8adbda9-049c-4793-9de9-81ef81d0d1f8" />

Then, right click on your domain and then click on `Operations Masters`

<img width="361" height="442" alt="image" src="https://github.com/user-attachments/assets/e97d2cb8-dcbb-4dfc-aa77-4b196b842f6b" />

Then, `Operations Masters` should appear on your screen.

<img width="375" height="432" alt="image" src="https://github.com/user-attachments/assets/8165ec65-8d12-4526-b5fb-092f866dfe51" />

Click on `change`

<img width="716" height="503" alt="image" src="https://github.com/user-attachments/assets/519e220a-ea17-412e-b240-0d4caa7994e0" />

<img width="417" height="438" alt="image" src="https://github.com/user-attachments/assets/0ba7f667-0ca0-4a44-a186-2f0070754c76" />

The RID (Relative Identifier) role has been successfully transferred. This role is responsible for assigning RID pools to domain controllers to ensure the uniqueness of security identifiers (SIDs) for Active Directory objects such as users, groups, and computers.

We do the same to transfer the PDC, and you will also receive a validation message.

Once that is done, we can verify it. To do so, enter the command `netdom query fsmo`

and we can see this:

```bash
Schema master            DC-1601.stu1601.lab
Domain naming master     DC-1601.stu1601.lab
PDC                      PC-1601.stu1601.lab
RID pool manager         PC-1601.stu1601.lab
Infrastructure master    DC-1601.stu1601.lab
```

# 3. Questions : 

### 1. What are the impacts of each FSMO role crashing?

#### Schema Master
Impossible to modify the Active Directory schema.

#### Domain Naming Master
Impossible to add or remove domains in the forest.

#### RID Master
Creation of Active Directory objects is limited or impossible once RIDs are exhausted.

#### PDC Emulator
Authentication issues, delays in password propagation, and time synchronization problems.

#### Infrastructure Master
Inter-domain references not updated in a multi-domain forest.

### 2. What strategies could you put in place to minimize these impacts?

- Deploy multiple domain controllers.

- Distribute FSMO roles across several DCs.

- Set up monitoring for AD and DNS services.

- Maintain good time synchronization.

- Document and regularly test FSMO transfer procedures.

- Perform regular backups of domain controllers.

Migrer RID PDC
<img width="386" height="631" alt="image" src="https://github.com/user-attachments/assets/effdfcc4-e94e-475b-a793-92aacddf2eb6" />
<img width="382" height="430" alt="image" src="https://github.com/user-attachments/assets/43c62677-53f0-42b5-8a50-ef7395d2f41c" />
<img width="361" height="407" alt="image" src="https://github.com/user-attachments/assets/ed2955e0-42e4-430f-b827-ee69e5b61c8a" />

Le transfert n'est possible que si les deux serveurs sont en ligne. Si le serveur principal est hors service, utilisez la ntdsutilcommande pour prendre le contrôle du rôle.

L'objectif de l'émulateur PDC est :

Source de temps : Elle sert de serveur de référence officiel pour la synchronisation de l'heure sur l'ensemble du domaine.

Gestion des mots de passe : Elle traite les changements de mots de passe en priorité afin d'éviter les conflits et de garantir le bon fonctionnement des connexions immédiates sur différents contrôleurs.

Verrouillage de compte : Il centralise les tentatives de connexion infructueuses afin d'appliquer de manière cohérente les politiques de verrouillage de compte (anti-force brute).

Si le PDC est hors service, les choses suivantes peuvent se produire :

Dérive horaire : À long terme, les horloges des clients se désynchronisent. Si ce décalage dépasse 5 minutes, l’authentification Kerberos échouera.

Problèmes d'authentification : Si un utilisateur met à jour son mot de passe sur un contrôleur de domaine (DC) et tente de se connecter à l'aide d'un autre, il peut y avoir un délai ou un refus de connexion car le PDC n'est pas disponible pour valider immédiatement la modification.

Incohérence de verrouillage : Un compte peut être correctement verrouillé sur un contrôleur de domaine, mais rester accessible sur un autre en raison de l’absence d’une autorité centrale pour les tentatives infructueuses.
