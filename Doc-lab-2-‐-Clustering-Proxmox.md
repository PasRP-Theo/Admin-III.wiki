<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lab 2 - Proxmox Clustering et SAN iSCSI</h1>
<h2>Informations du groupe</h2>
<p><strong>Participants :</strong></p>
<ul>
<li>Liam Gérard</li>
<li>Théo Mertens</li>
<li>Edward gay</li>
<li>Barish oczelik</li>
</ul>
<p><strong>Date :</strong> [Date]<br>
<strong>Groupe :</strong> [GID]</p>
<hr>
<h2>1. État actuel de l'infrastructure</h2>
<h3>1.1 Schéma réseau</h3>
<pre><code>┌────────────────────────────────────────────────┐
│         Cluster Proxmox: cluster-[GID]         │
└────────────────────────────────────────────────┘
         │                            │
    ┌────▼─────┐                 ┌────▼─────┐
    │ Node 1   │                 │ Node 2   │
    │ Hyp-0[X] │                 │ Hyp-0[X] │
    └──────────┘                 └──────────┘

Réseaux:
- Management:  10.250.0.[X]     &lt;-&gt;  10.250.0.[1X]
- SAN:         10.250.0.[GID]   &lt;-&gt;  10.250.0.1[GID]   MTU:9000
- Migration:   10.250.1.[GID]   &lt;-&gt;  10.250.1.1[GID]
- vmNet:       Pas d'IP         &lt;-&gt;  Pas d'IP          VLAN aware

SAN iSCSI: 10.250.0.2[HYPID]
</code></pre>
<h3>1.2 Inventaire des équipements</h3>

Équipement | Hostname | IP Management | Hyperviseur | VMs hébergées
-- | -- | -- | -- | --
Proxmox Node 1 | [À compléter] | 10.250.0.[X] | hyp-0[X] | [Liste VMs]
Proxmox Node 2 | [À compléter] | 10.250.0.[1X] | hyp-0[X] | [Liste VMs]
SAN iSCSI | - | 10.250.0.2[HYPID] | - | -


<hr>
<h2>2. Procédures</h2>
<h3>2.1 Installation du second Proxmox</h3>
<ol>
<li>
<p><strong>Booter sur l'ISO Proxmox</strong> depuis l'hyperviseur physique</p>
</li>
<li>
<p><strong>Configuration installation :</strong></p>
<ul>
<li>Hostname : pve-[GID]-02</li>
<li>IP : 10.250.0.[X+100] (ex: si Node 1 = .5, alors Node 2 = .105)</li>
<li>Netmask : /24</li>
<li>Gateway : 10.250.0.1</li>
<li>DNS : 10.250.0.1</li>
<li>Interface : celle connectée à stuMgmt</li>
</ul>
</li>
<li>
<p><strong>Post-installation :</strong></p>
</li>
</ol>
<pre><code class="language-bash">apt update &amp;&amp; apt dist-upgrade -y
</code></pre>
<ol start="4">
<li><strong>Configurer dépôts no-subscription (optionnel) :</strong></li>
</ol>
<pre><code class="language-bash"># Commenter enterprise
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/pve-enterprise.list

# Ajouter no-subscription
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" &gt; /etc/apt/sources.list.d/pve-no-subscription.list

apt update
</code></pre>
<h3>2.2 Configuration des bridges réseau</h3>
<p><strong>⚠️ À faire sur LES DEUX nœuds</strong></p>
<h4>Identifier les interfaces</h4>
<ol>
<li>Se connecter à https://10.250.0.[X]</li>
<li>Node &gt; System &gt; Network</li>
<li>Noter les MAC de chaque interface</li>
<li>Comparer avec hyp01.lssystem.be pour identifier les réseaux physiques</li>
</ol>
<h4>Créer les bridges</h4>
<p><strong>Bridge SAN :</strong></p>
<pre><code>Datacenter &gt; Node &gt; Network &gt; Create &gt; Linux Bridge

Name: san
IPv4/CIDR: 10.250.0.[GID]/24 (Node 1) ou 10.250.0.1[GID]/24 (Node 2)
Bridge ports: [interface stuSan]
MTU: 9000
Autostart: ✓
</code></pre>
<p><strong>Bridge Migration :</strong></p>
<pre><code>Name: migration
IPv4/CIDR: 10.250.1.[GID]/24 (Node 1) ou 10.250.1.1[GID]/24 (Node 2)
Bridge ports: [interface stuMig]
Autostart: ✓
</code></pre>
<p><strong>Bridge vmNet :</strong></p>
<pre><code>Name: vmNet
IPv4/CIDR: [vide]
Bridge ports: [interface stuVmNet]
VLAN aware: ✓
Autostart: ✓
</code></pre>
<p><strong>Appliquer la configuration</strong> : Cliquer sur "Apply Configuration"</p>
<h4>Vérification</h4>
<pre><code class="language-bash"># Vérifier les bridges
ip link show type bridge

# Vérifier IPs
ip addr show

# Tester connectivité SAN
ping 10.250.0.[autre_nœud]

# Tester connectivité Migration
ping 10.250.1.[autre_nœud]
</code></pre>
<h3>2.3 Création du cluster</h3>
<p><strong>⚠️ ATTENTION : Impossible de supprimer un cluster une fois créé ! En cas d'erreur = réinstallation complète.</strong></p>
<h4>Sur Node 1 (celui avec VMs existantes)</h4>
<ol>
<li><strong>Créer le cluster :</strong></li>
</ol>
<pre><code>Datacenter &gt; Cluster &gt; Create Cluster

Cluster Name: cluster-[GID]
Link 0 Network: migration
</code></pre>
<ol start="2">
<li><strong>Récupérer les infos de jonction :</strong></li>
</ol>
<pre><code>Datacenter &gt; Cluster &gt; Join Information
[Copier toutes les informations]
</code></pre>
<h4>Sur Node 2</h4>
<ol start="3">
<li><strong>Joindre le cluster :</strong></li>
</ol>
<pre><code>Datacenter &gt; Cluster &gt; Join Cluster

Information: [Coller les infos copiées]
Password: [mot de passe root du Node 1]
Link 0 Network: migration
</code></pre>
<ol start="4">
<li>Attendre 30-60 secondes</li>
</ol>
<h4>Configuration migration</h4>
<pre><code>Datacenter &gt; Options &gt; Migration Settings

Network: migration
Type: insecure (réseau dédié)
</code></pre>
<h4>Vérification</h4>
<pre><code class="language-bash"># État cluster
pvecm status

# Doit afficher:
# Nodes: 2
# Quorate: Yes

# Liste nœuds
pvecm nodes
</code></pre>
<h3>2.4 Configuration SAN iSCSI</h3>
<h4>Ajouter la cible iSCSI</h4>
<pre><code>Datacenter &gt; Storage &gt; Add &gt; iSCSI

ID: iscsi-san
Portal: 10.250.0.2[HYPID]
  (ex: 10.250.0.201 pour hyp-01)
Target: [Sélectionner celui de votre groupe]
Nodes: All
</code></pre>
<h4>Créer le LVM</h4>
<pre><code>Datacenter &gt; Storage &gt; Add &gt; LVM

ID: lvm-san
Base storage: iscsi-san
Base volume: [Choisir volume avec votre GID]
Volume group: vg_san_[GID]
Shared: ✓ (CRITIQUE!)
Nodes: All
Content: Disk image, Container
</code></pre>
<h4>Vérification</h4>
<pre><code class="language-bash"># Vérifier VG clustered
vgs -o vg_name,vg_attr

# Le 6ème caractère doit être 'c' (clustered)

# Vérifier sessions iSCSI
iscsiadm -m session

# Vérifier disque visible
lsblk
</code></pre>
<p>Dans l'interface web :</p>
<ul>
<li>Datacenter &gt; Storage</li>
<li>"lvm-san" doit avoir Shared = <strong>Yes</strong></li>
</ul>
<h3>2.5 Validation</h3>
<h4>Test 1 : Connectivité VMs</h4>
<pre><code class="language-bash"># Depuis VM1 vers VM2
ping [IP_VM2]

# Depuis VM2 vers VM1
ping [IP_VM1]
</code></pre>
<h4>Test 2 : Migration</h4>
<ol>
<li><strong>Migrer une VM :</strong></li>
</ol>
<pre><code>Clic droit sur VM &gt; Migrate

Target node: [autre nœud]
Target storage: lvm-san (IMPORTANT!)
</code></pre>
<ol start="2">
<li>
<p><strong>Attendre la fin de migration</strong></p>
</li>
<li>
<p><strong>Tester connectivité :</strong></p>
</li>
</ol>
<pre><code class="language-bash"># Les VMs doivent toujours pouvoir communiquer
ping [IP_autre_VM]
</code></pre>
<h4>Checklist finale</h4>
<ul>
<li>✓ Cluster : 2 nœuds online, quorate</li>
<li>✓ Stockage lvm-san : Shared = Yes</li>
<li>✓ VMs peuvent communiquer</li>
<li>✓ Migration fonctionne</li>
<li>✓ Connectivité réseau après migration</li>
</ul>
<hr>
<h2>3. Dépannage</h2>
<h3>Cluster ne se forme pas</h3>
<pre><code class="language-bash"># Vérifier connectivité migration
ping 10.250.1.[autre_nœud]

# Vérifier corosync
journalctl -u corosync -f

# Vérifier ports (5404-5405 UDP)
</code></pre>
<h3>iSCSI inaccessible</h3>
<pre><code class="language-bash"># Tester portail
ping 10.250.0.2[HYPID]

# Vérifier sessions
iscsiadm -m session

# Redécouvrir targets
iscsiadm -m discovery -t st -p 10.250.0.2[HYPID]
</code></pre>
<h3>Migration échoue</h3>
<ul>
<li>Vérifier "Shared" coché sur lvm-san</li>
<li>Vérifier stockage destination = lvm-san</li>
<li>Vérifier réseau migration fonctionne</li>
</ul>
<pre><code class="language-bash">journalctl -u pvedaemon -f
</code></pre>
<h3>VMs ne communiquent plus</h3>
<ul>
<li>Vérifier bridge vmNet actif</li>
<li>Vérifier interface physique liée</li>
<li>Vérifier VLAN aware si nécessaire</li>
</ul>
<hr>
<h2>4. Commandes utiles</h2>
<pre><code class="language-bash"># Cluster
pvecm status              # État cluster
pvecm nodes               # Liste nœuds
pvecm expected 1          # Si un nœud down (urgence)

# Réseau
ip addr show              # Voir IPs
ip link show              # Voir interfaces
brctl show                # Voir bridges

# Stockage
vgs                       # Volume groups
pvs                       # Physical volumes
lvs                       # Logical volumes
iscsiadm -m session       # Sessions iSCSI

# Logs
journalctl -u corosync -f      # Logs cluster
journalctl -u pve-cluster -f   # Logs Proxmox cluster
tail -f /var/log/syslog        # Logs système
</code></pre></body></html><!--EndFragment-->
</body>
</html>