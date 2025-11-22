Network Administration - Practical
work
Active Directory - FSMO
Introduction
In this fourth lab, you will learn more about the Active Directory service, and in particular the
concepts related to the FSMO.
1.Laboratory
Prerequisite
Reading
Before you start, I advise you to read the following articles to understand what an active
directory is and how the FSMO comes into play in this context:
• What is a domain controller de Malwarebyte
• 5 FSMO Roles in Active Directory de Varonis
• Active Directory FSMO roles in Windows de Microsoft
Second Domain Controller
In this lab, you'll need to switch roles from one active directory to another. You therefore
need to deploy a second active directory in your infrastructure. You can reuse your client for
this purpose.
You'll also need to have two different domains in your fort for some manipulations
FSMO
Schema Master
Scenario
The domain controller that holds the Schema Master role is turned off.
Actions
• Shut down the domain controller that holds the Schema Master role.
• Try adding a new attribute to the Active Directory schema using ADSI Edit.
Questions
• What do you see?
• Why can't schema changes be made?
• Write down the steps and results observed.
Domain Naming Master
Scenario
The domain controller that holds the Domain Naming Master role is turned off.
Actions
• Turn off the domain controller that holds the Domain Naming Master role.
• Try adding a new domain to the forest using the Active Directory Domains and Trusts
tool.
Questions
• What do you see?
• Why does the creation of the new domain fail?
• Write down the steps and results observed.
RID Master
Scenario
The domain controller that holds the role of RID Master is turned off.
Actions
• Turn off the domain controller that holds the role of RID Master.
• Try to create ten new users via the "Active Directory Users and Computers" tool.
Questions
• What do you see?
• Why might new users fail to create?
• Write down the steps and results observed.
PDC Emulator
Scenario
The domain controller that holds the PDC Emulator role is turned off.
Actions
• Turn off the domain controller that holds the PDC Emulator role.
• Try changing a user's password and check for propagation of the change.
Questions
• What do you see?
• Why might password changes fail?
• Write down the steps and results observed.
Infrastructure Master
Scenario
The domain controller that holds the Infrastructure Master role is turned off.
Actions
• Shut down the domain controller that holds the Infrastructure Master role.
• Move an object (for example, a user) between two different domains in the forest.
• Check references to moved objects using ADSI Edit.
Questions
• What do you see?
• Why might references to moved objects not be updated correctly?
• Write down the steps and results observed.
Failover
Choose two FSMO roles and switch them to your second Domain Controller. Document the
steps required to complete this operation.
2.Questions
1. What are the impacts of each FSMO role crashing?
2. What strategies could you put in place to minimize these impacts in an organization?
3.Deliverables
On your Github wiki, document the observations made during the above exercises.
Also, prepare a procedure for any IT professional to switch FSMO roles from one Domain
Controller to another.