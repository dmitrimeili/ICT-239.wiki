# Welcome to the ICT-239 wiki!


![Infrastructure LAMP](./img/Dessin1.jpg)

### Installer ssh

	# apt-get install openssh-server

	Pour check si le status du ssh
		systemctl status ssh

	Demarer ssh si disable
		systemctl enable ssh
		systemctl start ssh
	Desactiver ssh
		systemctl disable ssh

	Pour se connecter sur le srv avec le cmder
		user@IpAddress ex

### Créer un utilisateur

	# adduser NomUser
	si ca marche pas exit jusqu'au premier login et se connecter en root

### Installer sudo
	https://www.ubuntupit.com/how-to-add-or-create-sudo-user-in-linux-system-quickstart/

	# apt-get install sudo

	Donner les droit sudo a un utilisateur
		# usermod -aG sudo NomUser
		groups NomUser // pour voir a quel groupe appartient le user



### Enlever la demande de mdp quand on utilise sudo
	https://www.makeuseof.com/using-sudo-without-password/

	sudo visudo
	Sous # Allow members of group sudo to execute any command
	modifier le %sudo en ca
	%sudo   ALL=(ALL) NOPASSWD: ALL

    Verifier que la commande existe dans le visudo
      # Allow members of group sudo to execute any command
      %sudo   ALL=(ALL:ALL) ALL

### Laisser la possibilté de se connecter en root en ssh

    modifier le fichier sshd_config
      nano /etc/ssh/sshd_config

    modifier
      #PermitRootLogin prohibit-password --> PermitRootLogin yes

### Créer une clé ssh

		ssh-keygen
