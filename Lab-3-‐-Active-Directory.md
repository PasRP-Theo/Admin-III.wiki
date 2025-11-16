<html>
<body>
<h2>Group</h2>
<ul>
<li>Liam Gérard</li>
<li>Théo Mertens</li>
<li>Edward Gay</li>
<li>Barish Oczelik</li>
</ul>
<p><em>Use of AI for formatting the wiki and translation.</em></p>
<hr>
<h2>Introduction</h2>
<p>This third laboratory will allow you to explore the Active Directory service by deploying a Windows Server 2025 domain controller and configuring a complete domain environment.</p>
<hr>
<h2>Prerequisites</h2>
<h3>Storage Modification</h3>
<p>As part of this lab, you will need storage space to place relatively large ISOs. We recommend that you:</p>
<ul>
<li>Empty the storage space previously created on the local disks of your hypervisors</li>
<li>Remove the ZFS storage space on these two disks</li>
<li>Create a new Directory-type storage:
<ul>
<li>By creating a directory on the hypervisor itself</li>
<li>Then, by creating a directory at the Datacenter level</li>
<li><strong>Warning</strong>: Make sure to enable the "ISO image" content</li>
</ul>
</li>
</ul>
<h3>Windows Installation</h3>
<p>For this lab, you must deploy <strong>two virtual machines</strong> with Windows Server 2025:</p>
<ul>
<li>One VM will play the role of <strong>server</strong> (domain controller)</li>
<li>The other will be a <strong>client workstation</strong></li>
</ul>
<p><strong>These two VMs must be in separate subnets.</strong></p>
<h4>Important Points</h4>
<ul>
<li><strong>Disk Space</strong>: Do not allocate more than 50 GB of virtual hard disk to your Windows machines to avoid consuming too much disk space</li>
<li><strong>Virtio Drivers</strong>: If you attach virtio-type virtual hardware (recommended), you will need the corresponding drivers as Windows does not have them natively
<ul>
<li>Driver ISO available here: <a href="https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso">virtio-win.iso</a></li>
</ul>
</li>
</ul>
<blockquote>
<p><strong>Note</strong>: Make sure you have also read the Active Directory presentation document written by Mr. Batugowski, available on the course Moodle.</p>
</blockquote>
<hr>
<h2>Domain Configuration</h2>
<h3>Domain Controller Preparation (DC01)</h3>
<p>With your first Windows machine that will be your Domain Controller:</p>
<ol>
<li><strong>Change the server name</strong> by choosing a consistent naming convention (e.g., <code>DC01</code>)</li>
<li><strong>Configure the appropriate time zone</strong> (Brussels)</li>
<li><strong>Configure static IP addressing</strong>:
<ul>
<li>IP Address: <code>10.21.0.101</code></li>
<li>Subnet Mask: according to your addressing plan</li>
<li>DNS: <code>10.21.0.101</code> (the server itself)</li>
</ul>
</li>
</ol>
<h3>Role Installation</h3>
<p>Configure the roles that your server will hold and the associated features:</p>
<ul>
<li><strong>Active Directory Domain Services</strong> (AD DS)</li>
<li><strong>DNS Server</strong></li>
<li><strong>DHCP Server</strong></li>
<li><strong>File Sharing</strong></li>
</ul>
<h4>Installation Procedure</h4>
<ol>
<li>Open <strong>Server Manager</strong></li>
<li>Go to <strong>Manage &gt; Add Roles and Features</strong></li>
<li>Select and install the above roles</li>
</ol>
<h3>Domain Controller Promotion</h3>
<ol>
<li>After installing the roles, <strong>promote the server</strong> as a Domain Controller</li>
<li>Choose a domain name in the <code>.lab</code> TLD (example: <code>example.lab</code>)</li>
<li><strong>Restart the server</strong> after promotion</li>
</ol>
<h3>Post-Installation Verification</h3>
<ol>
<li>Open <strong>Command Prompt</strong></li>
<li>Execute the following commands:
<pre><code>dcdiagdcdiag /test:DNS
</code></pre></li>
<li>Explore the different consoles (DNS, DHCP) to see what can be done with them</li>
</ol>
<hr>
<h2>AD Management with the ADUC Console</h2>
<p>In the <strong>Server Manager</strong> of your Windows server, from the <strong>"Tools"</strong> menu, open the <strong>"Active Directory Users and Computers"</strong> (ADUC) console. It will allow you to manage Active Directory objects, which are primarily users, user groups, and machines.</p>
<h3>Creating Organizational Units (OUs)</h3>
<p>Organizational Units (OUs) are like "directories" of objects, with a hierarchical structure (an OU can contain either objects or other OUs).</p>
<p>At the root of your domain, there are already "containers" (builtin, Users, etc.). These containers are not very practical because they have a non-hierarchical structure. It is recommended to use OUs instead.</p>
<p><strong>Create three new OUs</strong>:</p>
<ul>
<li><code>users</code></li>
<li><code>groups</code></li>
<li><code>computers</code></li>
</ul>
<h3>Creating Users and Groups</h3>
<ol>
<li><strong>Create a user</strong> with your name in the <code>users</code> OU</li>
<li><strong>Create a group</strong> named <code>students</code> in the <code>groups</code> OU</li>
<li><strong>Add your user</strong> to the <code>students</code> group</li>
</ol>
<hr>
<h2>Client Workstation Configuration</h2>
<p>Now return to your Windows client workstation.</p>
<h3>Domain Join</h3>
<ol>
<li><strong>Configure the AD server as DNS server</strong> on the client machine</li>
<li><strong>Join the domain</strong> created in the previous step</li>
</ol>
<p>You should then be able to find your machine in the server's ADUC console.</p>
<ol start="3">
<li><strong>Move the machine</strong> to the <code>computers</code> OU</li>
<li><strong>Verify</strong> that you can log in to this client workstation with the user account created previously</li>
</ol>
<hr>
<h2>Domain Management with GPOs</h2>
<p>Using <strong>Group Policy Objects (GPOs)</strong>, implement a unified strategy for:</p>
<h3>1. NTP Configuration</h3>
<p>Configure network time synchronization settings</p>
<h3>2. Password Complexity Policy</h3>
<p>Define security rules for passwords (minimum length, special characters, etc.)</p>
<h3>3. RDP Authorization</h3>
<p>Allow RDP (Remote Desktop Protocol) connection for all members of the <code>students</code> group</p>
<hr>
<h2>Questions</h2>
<h3>1. What does the acronym "fsmo" stand for in this course? Briefly explain the associated concept.</h3>
<p><strong>FSMO</strong> stands for <strong>Flexible Single Master Operations</strong> (also called "operation masters").</p>
<p><strong>Concept Explanation</strong>:</p>
<p>In Active Directory (AD), most modifications can be performed on any domain controller (DC) - a server that manages the domain. This is called "multi-master replication," which means that multiple servers can make modifications.</p>
<p>However, some special tasks must be performed by ONLY ONE server at a time to avoid conflicts. These special tasks are called <strong>FSMO roles</strong>.</p>
<p><strong>There are 5 FSMO roles</strong>:</p>
<h4>For the entire forest:</h4>
<ol>
<li><strong>Schema Master</strong>: The only server authorized to modify the AD structure (what types of objects exist)</li>
<li><strong>Domain Naming Master</strong>: The only server authorized to add or remove domains</li>
</ol>
<h4>For each domain:</h4>
<ol start="3">
<li><strong>RID Master</strong>: Distributes unique identification numbers so that each user/computer has a unique identifier</li>
<li><strong>PDC Emulator</strong>: Manages password changes, maintains time synchronization, and manages Group Policies</li>
<li><strong>Infrastructure Master</strong>: Updates information about objects from other domains</li>
</ol>
<p><strong>Analogy</strong>: In a company, most decisions can be made by any manager (multi-master), but certain critical decisions (such as hiring/firing or changing the budget) require approval from a specific executive (FSMO role).</p>
<hr>
<h3>2. What is a GPO? What is it for?</h3>
<p><strong>GPO</strong> stands for <strong>Group Policy Object</strong>.</p>
<p>A GPO is like a set of rules that automatically applies settings to computers and users in your domain.</p>
<h4>Main Uses:</h4>
<ul>
<li><strong>Security Settings</strong>: Enforce strong passwords, lock accounts after failed login attempts</li>
<li><strong>System Configuration</strong>: Set time server (NTP), configure regional settings, configure printers</li>
<li><strong>User Experience</strong>: Control desktop wallpapers, map network drives, install software</li>
<li><strong>Access Control</strong>: Allow or block remote desktop access (RDP)</li>
</ul>
<p><strong>Example</strong>: Instead of manually configuring 100 computers to have the same password policy, you create one GPO that automatically applies to all.</p>
<h4>How It Works:</h4>
<p>GPOs are applied at different levels:</p>
<ul>
<li><strong>Site</strong>: Physical network locations</li>
<li><strong>Domain</strong>: Your entire domain</li>
<li><strong>OU (Organizational Unit)</strong>: Specific groups like "students" or "computers"</li>
</ul>
<p>This allows you to apply different rules to different groups of users or computers.</p>
<hr>
<h3>3. In User Groups, what is the difference between a Security Group and a Distribution Group? What are the possible scopes of a Security Group and what does each scope mean?</h3>
<h4>Security Groups vs Distribution Groups</h4>
<p><strong>Security Groups</strong>:</p>
<ul>
<li>Used to grant permissions (such as access to folders, printers, or RDP)</li>
<li>Can also be used for email distribution</li>
<li><strong>Example</strong>: Create a "Students" security group and give it access to a shared folder</li>
</ul>
<p><strong>Distribution Groups</strong>:</p>
<ul>
<li>Used <strong>only</strong> to send emails to multiple people at once</li>
<li><strong>Cannot</strong> be used to grant permissions</li>
<li>Only useful if you have an email server (like Microsoft Exchange)</li>
</ul>
<blockquote>
<p>In most cases, you will use <strong>Security Groups</strong>.</p>
</blockquote>
<hr>
<h4>Security Group Scopes</h4>
<p>There are <strong>3 types of Security Groups</strong>, each with different rules:</p>
<h5>1. Domain Local Group (DLG)</h5>
<ul>
<li><strong>Contains</strong>: Users and groups from anywhere in the forest</li>
<li><strong>Grants access to</strong>: Resources only in its own domain</li>
<li><strong>Best for</strong>: Granting permissions to local resources like shared folders</li>
<li><strong>Example</strong>: "Printer_Users_DLG" group that grants access to a printer in your domain</li>
</ul>
<h5>2. Global Group (GG)</h5>
<ul>
<li><strong>Contains</strong>: Users and groups from its own domain only</li>
<li><strong>Grants access to</strong>: Resources in all domains</li>
<li><strong>Best for</strong>: Grouping users with similar roles (like "Students" or "Teachers")</li>
<li><strong>Example</strong>: "Students_GG" group containing all student users</li>
</ul>
<h5>3. Universal Group</h5>
<ul>
<li><strong>Contains</strong>: Users and groups from all domains</li>
<li><strong>Grants access to</strong>: Resources in all domains</li>
<li><strong>Downside</strong>: Uses more network resources (replication traffic), so use sparingly</li>
<li><strong>Best for</strong>: Groups that need to work across multiple domains</li>
</ul>
<hr>
<h4>Simple Best Practice: A-G-DL-P Rule</h4>
<p>A common approach is:</p>
<ol>
<li><strong>A</strong>ccounts (Users) → go into → <strong>G</strong>lobal Groups</li>
<li><strong>G</strong>lobal Groups → go into → <strong>D</strong>omain <strong>L</strong>ocal Groups</li>
<li><strong>D</strong>omain <strong>L</strong>ocal Groups → get <strong>P</strong>ermissions on resources</li>
</ol>
<p><strong>Practical Example</strong>:</p>
<ol>
<li>Place student users → in "Students_GG" (Global Group)</li>
<li>Place "Students_GG" → in "SharedFolder_Access_DLG" (Domain Local Group)</li>
<li>Give "SharedFolder_Access_DLG" → permission to access the shared folder</li>
</ol>
<p>This approach makes management easier, especially in multi-domain environments.</p>
<hr>
<h2>Addressing Plan</h2>

Equipment | IP Address
-- | --
DC01 (Domain Controller) | 10.21.0.101
DNS Server (on DC01) | 10.21.0.101
Client Workstation | DHCP or static in a different subnet


<hr>
<h2>Topology Summary</h2>
<p>The setup includes:</p>
<ul>
<li>One Windows Server 2025 VM configured as domain controller (named DC01)</li>
<li>One Windows client VM joined to the domain</li>
<li>Static IP configuration on the DC: 10.21.0.101, DNS: 10.21.0.101</li>
<li>Two separate subnets for server/client isolation</li>
<li>Installation of required virtio drivers for the Windows VM</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Lab 3 - Active Directory

## Group
- Liam Gérard  
- Théo Mertens  
- Edward Gay  
- Barish Oczelik  

*Use of AI for formatting the wiki and translation.*

---

## Introduction

This third laboratory will allow you to explore the Active Directory service by deploying a Windows Server 2025 domain controller and configuring a complete domain environment.

---

## Prerequisites

### Storage Modification

As part of this lab, you will need storage space to place relatively large ISOs. We recommend that you:

- Empty the storage space previously created on the local disks of your hypervisors
- Remove the ZFS storage space on these two disks
- Create a new Directory-type storage:
  - By creating a directory on the hypervisor itself
  - Then, by creating a directory at the Datacenter level
  - **Warning**: Make sure to enable the "ISO image" content

### Windows Installation

For this lab, you must deploy **two virtual machines** with Windows Server 2025:
- One VM will play the role of **server** (domain controller)
- The other will be a **client workstation**

**These two VMs must be in separate subnets.**

#### Important Points

- **Disk Space**: Do not allocate more than 50 GB of virtual hard disk to your Windows machines to avoid consuming too much disk space
- **Virtio Drivers**: If you attach virtio-type virtual hardware (recommended), you will need the corresponding drivers as Windows does not have them natively
  - Driver ISO available here: [[virtio-win.iso](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)

> **Note**: Make sure you have also read the Active Directory presentation document written by Mr. Batugowski, available on the course Moodle.

---

## Domain Configuration

### Domain Controller Preparation (DC01)

With your first Windows machine that will be your Domain Controller:

1. **Change the server name** by choosing a consistent naming convention (e.g., `DC01`)
2. **Configure the appropriate time zone** (Brussels)
3. **Configure static IP addressing**:
   - IP Address: `10.21.0.101`
   - Subnet Mask: according to your addressing plan
   - DNS: `10.21.0.101` (the server itself)

### Role Installation

Configure the roles that your server will hold and the associated features:

- **Active Directory Domain Services** (AD DS)
- **DNS Server**
- **DHCP Server**
- **File Sharing**

#### Installation Procedure

1. Open **Server Manager**
2. Go to **Manage > Add Roles and Features**
3. Select and install the above roles

### Domain Controller Promotion

1. After installing the roles, **promote the server** as a Domain Controller
2. Choose a domain name in the `.lab` TLD (example: `example.lab`)
3. **Restart the server** after promotion

### Post-Installation Verification

1. Open **Command Prompt**
2. Execute the following commands:
   ```
   dcdiag
   dcdiag /test:DNS
   ```
3. Explore the different consoles (DNS, DHCP) to see what can be done with them

---

## AD Management with the ADUC Console

In the **Server Manager** of your Windows server, from the **"Tools"** menu, open the **"Active Directory Users and Computers"** (ADUC) console. It will allow you to manage Active Directory objects, which are primarily users, user groups, and machines.

### Creating Organizational Units (OUs)

Organizational Units (OUs) are like "directories" of objects, with a hierarchical structure (an OU can contain either objects or other OUs).

At the root of your domain, there are already "containers" (builtin, Users, etc.). These containers are not very practical because they have a non-hierarchical structure. It is recommended to use OUs instead.

**Create three new OUs**:
- `users`
- `groups`
- `computers`

### Creating Users and Groups

1. **Create a user** with your name in the `users` OU
2. **Create a group** named `students` in the `groups` OU
3. **Add your user** to the `students` group

---

## Client Workstation Configuration

Now return to your Windows client workstation.

### Domain Join

1. **Configure the AD server as DNS server** on the client machine
2. **Join the domain** created in the previous step

You should then be able to find your machine in the server's ADUC console.

3. **Move the machine** to the `computers` OU
4. **Verify** that you can log in to this client workstation with the user account created previously

---

## Domain Management with GPOs

Using **Group Policy Objects (GPOs)**, implement a unified strategy for:

### 1. NTP Configuration
Configure network time synchronization settings

### 2. Password Complexity Policy
Define security rules for passwords (minimum length, special characters, etc.)

### 3. RDP Authorization
Allow RDP (Remote Desktop Protocol) connection for all members of the `students` group

---

## Questions

### 1. What does the acronym "fsmo" stand for in this course? Briefly explain the associated concept.

**FSMO** stands for **Flexible Single Master Operations** (also called "operation masters").

**Concept Explanation**:

In Active Directory (AD), most modifications can be performed on any domain controller (DC) - a server that manages the domain. This is called "multi-master replication," which means that multiple servers can make modifications.

However, some special tasks must be performed by ONLY ONE server at a time to avoid conflicts. These special tasks are called **FSMO roles**.

**There are 5 FSMO roles**:

#### For the entire forest:
1. **Schema Master**: The only server authorized to modify the AD structure (what types of objects exist)
2. **Domain Naming Master**: The only server authorized to add or remove domains

#### For each domain:
3. **RID Master**: Distributes unique identification numbers so that each user/computer has a unique identifier
4. **PDC Emulator**: Manages password changes, maintains time synchronization, and manages Group Policies
5. **Infrastructure Master**: Updates information about objects from other domains

**Analogy**: In a company, most decisions can be made by any manager (multi-master), but certain critical decisions (such as hiring/firing or changing the budget) require approval from a specific executive (FSMO role).

---

### 2. What is a GPO? What is it for?

**GPO** stands for **Group Policy Object**.

A GPO is like a set of rules that automatically applies settings to computers and users in your domain.

#### Main Uses:

- **Security Settings**: Enforce strong passwords, lock accounts after failed login attempts
- **System Configuration**: Set time server (NTP), configure regional settings, configure printers
- **User Experience**: Control desktop wallpapers, map network drives, install software
- **Access Control**: Allow or block remote desktop access (RDP)

**Example**: Instead of manually configuring 100 computers to have the same password policy, you create one GPO that automatically applies to all.

#### How It Works:

GPOs are applied at different levels:
- **Site**: Physical network locations
- **Domain**: Your entire domain
- **OU (Organizational Unit)**: Specific groups like "students" or "computers"

This allows you to apply different rules to different groups of users or computers.

---

### 3. In User Groups, what is the difference between a Security Group and a Distribution Group? What are the possible scopes of a Security Group and what does each scope mean?

#### Security Groups vs Distribution Groups

**Security Groups**:
- Used to grant permissions (such as access to folders, printers, or RDP)
- Can also be used for email distribution
- **Example**: Create a "Students" security group and give it access to a shared folder

**Distribution Groups**:
- Used **only** to send emails to multiple people at once
- **Cannot** be used to grant permissions
- Only useful if you have an email server (like Microsoft Exchange)

> In most cases, you will use **Security Groups**.

---

#### Security Group Scopes

There are **3 types of Security Groups**, each with different rules:

##### 1. Domain Local Group (DLG)

- **Contains**: Users and groups from anywhere in the forest
- **Grants access to**: Resources only in its own domain
- **Best for**: Granting permissions to local resources like shared folders
- **Example**: "Printer_Users_DLG" group that grants access to a printer in your domain

##### 2. Global Group (GG)

- **Contains**: Users and groups from its own domain only
- **Grants access to**: Resources in all domains
- **Best for**: Grouping users with similar roles (like "Students" or "Teachers")
- **Example**: "Students_GG" group containing all student users

##### 3. Universal Group

- **Contains**: Users and groups from all domains
- **Grants access to**: Resources in all domains
- **Downside**: Uses more network resources (replication traffic), so use sparingly
- **Best for**: Groups that need to work across multiple domains

---

#### Simple Best Practice: A-G-DL-P Rule

A common approach is:

1. **A**ccounts (Users) → go into → **G**lobal Groups
2. **G**lobal Groups → go into → **D**omain **L**ocal Groups
3. **D**omain **L**ocal Groups → get **P**ermissions on resources

**Practical Example**:
1. Place student users → in "Students_GG" (Global Group)
2. Place "Students_GG" → in "SharedFolder_Access_DLG" (Domain Local Group)
3. Give "SharedFolder_Access_DLG" → permission to access the shared folder

This approach makes management easier, especially in multi-domain environments.

---

## Addressing Plan

| Equipment | IP Address |
|-----------|------------|
| DC01 (Domain Controller) | 10.21.0.101 |
| DNS Server (on DC01) | 10.21.0.101 |
| Client Workstation | DHCP or static in a different subnet |

---

## Topology Summary

The setup includes:
- One Windows Server 2025 VM configured as domain controller (named DC01)
- One Windows client VM joined to the domain
- Static IP configuration on the DC: 10.21.0.101, DNS: 10.21.0.101
- Two separate subnets for server/client isolation
- Installation of required virtio drivers for the Windows VM