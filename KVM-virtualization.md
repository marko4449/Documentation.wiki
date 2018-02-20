#Centos 7 Installation

Firstly we install Centos 7 and choose it as a virtualization host with compatibility tools.
Next we install these dependancies
yum install kvm virt-manager libvirt virt-install qemu-kvm xauth dejavu-lgc-sans-fonts -y

### Adding a GUI
Secondly we'll add a GUI(this is optional btw).
yum -y groupinstall "Desktop" "Desktop Platform" "X Window System" "Fonts"
yum install gnome-classic-session gnome-terminal nautilus-open-terminal control-center liberation-mono-fonts
unlink /etc/systemd/system/default.target
ln -sf /lib/systemd/system/graphical.target /etc/systemd/system/default.target