# uniqueness of this lab:
-  combines OCP-V and RHEL image mode in one lab
	Truth: Lab just utilized OCP-V. Nothing special realy. 
	=> So i want to push the OCP part further
 OCP-V Topics to highlight:
 - Lab creates qcow image which gets pushed in DataStream / PVC
	-> functionality of single PVCs , volumes might show up (depends on storage class)
 - Die IP steht im VirtualMachine-Manifest, über das Interface oder über cloud-init. Das Image enthält sie nicht. Dieselbe Disk, zweite VM, andere IP.

 Additional workflow:
 - automate via CI/CD pipeline

 - Anwendung als separater Container auf imagemode-VM => das würde den App-Deployment Gedanken iregndwie besser rüber bringen...

 - 3-tier application: mit frontend container und backend DB-VM.
   DB-Vm hat feste IP wie folgt:
   -  vm-bridge ist die NetworkAttachmentDefinition auf diese Bridge. Die Adresse 192.168.50.20 ist danach die Adresse des Gasts, wie auf einer gewöhnlichen VM.

   - Das Frontend verwendet genau diese Adresse als Verbindungsziel. Vom Pod aus klappt das, wenn das Pod-Netz dorthin routen kann, so wie zu jeder Datenbank außerhalb des Clusters. Der Rückweg sieht als Quelle die Knoten-Adresse, weil der Pod-Verkehr beim Verlassen übersetzt wird. Für eine Datenbankverbindung ist das in Ordnung.

   - Dieselbe Adresse ist von außen erreichbar. Sie liegt im normalen Netz, Nachbarn und alle, die dieses Subnetz geroutet bekommen, sprechen die VM direkt an.

   - Die Adresse bleibt nach einem bootc-Neustart erhalten: MAC und cloud-init kommen aus dem VM-Objekt. Sie gehört nicht ins Image, sonst bekäme jede VM aus derselben Disk dieselbe IP.


Zugriff:
* via DEV Spaces .... - 

Automated Rollback of bootc upgrade:
Drei Stellen, an denen „das Update klappt nicht“ etwas anderes bedeutet:

* bootc upgrade selbst scheitert, etwa weil die Registry nicht antwortet. Es wird nichts bereitgestellt. Die VM läuft weiter auf dem alten Image. Ein Rollback ist nicht nötig.
* Das neue Image startet nicht bis in den Userspace, etwa Kernel oder initramfs. Der Bootloader zählt die Versuche herunter und wählt danach den vorherigen Booteintrag. Dafür braucht es keine Prüfung der Anwendung.
* Das neue Image startet, aber die Anwendung ist falsch. Ein normales rhel-bootc-Image wertet das als erfolgreichen Boot. Zurück kommt es nur mit bootc rollback und einem Neustart, oder mit greenboot, wenn eine Pflichtprüfung fehlschlägt.

Greenboot ist der automatische Weg für Fall 3. Es ist ein Zusatz, kein Bestandteil jedes Image-Mode-Systems. Skripte in /etc/greenboot/check/required.d/ müssen sauber durchlaufen. Schlägt eines fehl, laufen die Skripte in red.d, danach startet das System neu. Standard sind drei Versuche, gesteuert über GREENBOOT_MAX_BOOTS. Danach wird das vorherige Deployment zum nächsten Boot. Skripte in wanted.d werden nur protokolliert.
=> MY IDEA: let the db not start and check via greenboot wether a db-client can connect. => This will fail.

