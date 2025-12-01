Hyperviseur:

Un hyperviseur est un logiciel ou firmware qui permet de créer, gérer et exécuter des machines virtuelles sur un ordinateur physique (hôte).
Ses fonctions principales sont :

-isolation: veille à ce que chaque machine virtuelle fonctionne de manière indépendante.

-abstraction du matériel: fait croire ...?

-Gestion des ressources: il contrôle et alloue les ressources matérielles de l'hôte (CPU,RAM,...) aux différentes machines virtuelles.


Il existe deux types d'hyperviseurs qui se distinguent principalement par leur relation avec le matériel physique.

Hyperviseur Type 1 (bare-metal)auss:

-S'installe directement sur le hardware sans OS hôte

-Accès direct au CPU, RAM, stockage,... ce qui permet d'optimiser l'efficacité des VM.

Exemples d'hyperviseurs de Type 1(bare-metal):

-proxmox

-vmware ESXI

-KVM



VirtIO

Dans un hyperviseur, même si on alloue des ressources physiques (CPU, RAM, stockage,...) à une machine virtuelle, celle-ci ne voit jamais le matériel réel. Elle voit uniquement du matériel présenté par l'hyperviseur.

Pour accéder correctement à ce matériel virtuel, en particulier au contrôleur de disque et à la carte réseau, VirtIO windows a besoin de drivers verlio car ce matériel n'existe pas dans le monde réel et n'est donc pas supporté nativement.

Contrairement à un PC physique ou windows reconnait automatiquement les disques Sata ou NVMc dans une VM, les disques VirtIo ne sont pas reconnus par défaut. Il faut donc installer les drivers VirtIO pour que windows puisse accéder au disque virtuel.



File storage

Stockage en mode fichier:

Le file storage consiste a stocker les données sous forme de dossiers et de fichiers, accessibles via un système de fichiers distants.
On y accède au travers de protocoles de partage de fichiers comme (SMB/CIFS pour Windows, NFS pour Linux ou encore SMB pour MacOS)
Ce type de stockage est typiquement utilisé sur les NAS (mais aussi sur les serveurs Windows, Linux, MacOS,...) car il est idéal pour stocker des fichiers photos, vidéos, PDF, ...











