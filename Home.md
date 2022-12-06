# Welcome to the ROCKY_LINUX_9 wiki!

## # Install xrdp
dnf install epel-release <br>
dnf install xrdp <br>
systemctl --now enable xrdp
firewalld-cmd --add-port=3389/tcp
firewalld-cmd --runtime-to-permanent

## # Install KVM
dnf makecache ,br>
dnf update -y <br>
reboot <br>
dnf install -y qemu-kvm qemu-img libvirt virt-install <br>
https://www.centlinux.com/2022/08/setup-kvm-virtualization-host-on-rocky-linux-9.html