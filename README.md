# Server
Documentaion of my miniserver/upcoming server and bash input

##Miniserver:

Dell OptiPlex3050 micro/ Intel I5 7500T, 8Gb RAM, 256Gb SSD
24/7 Betrieb

##Betriebssystem:

Ubuntu Server 26.04.1 LTS
OpenSSH vorinstalliert  
Statische IP-Adresse zugewiesen  //Hatte kein Zugriff auf den Router und habe mit cmd ipconfig eingegeben um zu gucken in welcher Adresse. Danach habe ich ein ping nach der beliebigen Adresse gemacht um zu überprüfen ob die erreichbar ist oder nicht.
Benutzer angelegt 

##SSH/ Bash

sudo apt update //Aktualisiert Paketlisten

sudo apt upgrade //Aktualisiert vorinstallierte Programme 



#Installieren von Docker
curl -fsSL https://get.docker.com | sh //Installieren docker 

sudo usermod -aG docker $USER //Docker als User hinzugefügt damit man nicht dauerhaft sudo schreibt 

#Installieren von Samba

sudo apt install -y samba //Samba installieren 

sudo smbpasswd -a $USER //Samba als User anlegen 

sudo nano /etc/samba/smb.conf //Samba konfigurieren


path = /home/nutzer/ordner 
valid users = nutzer
read only = no
browsable = yes
create mask = 0664
directory mask = 0775


testparm //überprüfen oder die nano Konfiguration übernommen wurde 

#Tailscale 

curl -fsSL https://tailscale.com/install.sh | sh //Installieren von Tailsacle für ein Fernzugriff

echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf

sudo sysctl -p /etc/sysctl.d/99-tailscale.conf

sudo tailscale up --advertise-routes=192.168.x.0/24 //Meldet den Server bei Tailscale an




