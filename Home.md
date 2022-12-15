# Welcome to the ROCKY_LINUX_9 wiki!

## # Install xrdp
dnf install epel-release <br>
dnf install xrdp <br>
systemctl --now enable xrdp <br>
firewalld-cmd --add-port=3389/tcp <br>
firewalld-cmd --runtime-to-permanent <br>
firewalld-cmd --rreload <br>

## # Install KVM
dnf makecache ,br>
dnf update -y <br>
reboot <br>
dnf install -y qemu-kvm qemu-img libvirt virt-install <br>

https://www.centlinux.com/2022/08/setup-kvm-virtualization-host-on-rocky-linux-9.html <br>
https://computingforgeeks.com/install-use-kvm-virtualization-on-rocky/ <br>
https://www.server-world.info/en/note?os=Rocky_Linux_8&p=kvm&f=1 <br>


SSH
for HOSTNAME in ${HOSTS} ; do 
    sshpass -p password ssh -t -t ${USERNAME}@${HOSTNAME} '(
        pwd
        <put your script here>
    )'
done

sleep 3m

cat <<-'EOF'<br>
                        You're using '$lsb_dist' version '$dist_version'.<br>
                        EOF<br>
