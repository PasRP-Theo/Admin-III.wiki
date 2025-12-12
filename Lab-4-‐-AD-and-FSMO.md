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

<img alt="—Pngtree—modern isometric server illustrated on_6202098(1)" src="https://github.com/user-attachments/assets/2a5c5f99-32f5-4798-ba06-7f241a180a79" />

---

## The 5 FSMO roles 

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

# 2. Lab Preparation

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

# 3. FSMO Role Testing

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
<img width="383" height="338" alt="image" src="https://github.com/user-attachments/assets/59b0efd6-77dd-4c6a-9185-b13ca23f564b" />
<img width="383" height="338" alt="image" src="https://github.com/user-attachments/assets/3c619312-78f7-43c5-9c08-eb8a33819b96" />
<img width="383" height="338" alt="image" src="https://github.com/user-attachments/assets/e69bfb1a-7679-4acf-8e29-4b4026e4aaca" />
<img width="1078" height="716" alt="image" src="https://github.com/user-attachments/assets/9da27b94-7151-4478-a96a-f3d15ac98bc2" />
<img width="1078" height="716" alt="image" src="https://github.com/user-attachments/assets/f0910a3d-d116-4b98-b481-06fcea395719" />


### What do you see?

- Comme nous pouvons le voir on obtient une erreur quand noous souhaiton créer un attribut cela est normal car même si Active Directory est répliqué sur nos contrôleurs de domaine, les modifications du schéma ne peuvent être validées et appliquées que par le contrôleur de domaine qui détient le rôle FSMO Schema Master. Mais comme celui ci est éteint cela est impossible 

### Explanation

The AD schema is unique in the forest → only the Schema Master can modify it.  
If this DC is offline, no schema modifications are allowed.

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

Each DC must request a RID pool from the RID Master.  
Without this role, no new objects can be created after pool exhaustion.

---

## PDC Emulator

### Procedures

- Stop the PDC Emulator.
- Change a user's password.

### Observations

- Slow or impossible propagation.
- Possible authentication problems.

### Explanation

The PDC Emulator manages:

- priority passwords,
- time synchronization,
- NTLM authentication.

Its absence significantly disrupts domain security.

---

## Infrastructure Master

### Procedures

- Stop the Infrastructure Master.
- Move a user between two domains.
- Verify references via ADSI Edit.

### Observations

- Cross-domain references are no longer updated.
- Consistency problems in attributes.

### Explanation

The Infrastructure Master maintains cross-domain references.  
In a multi-domain environment, its absence causes inconsistencies.

---

# 4. Failover and Role Transfer

Two methods allow transferring FSMO roles to another DC.

## GUI Method (MMC)


Depending on the role:

**For Schema Master:**
- Open the Schema Admin console.
- Operations Master → Change.

**For Domain Naming Master:**
- Active Directory Domains and Trusts.
- Operations Master → Change.

**For RID, PDC Emulator, Infrastructure:**
- Active Directory Users and Computers.
- Operations Master → Change.
