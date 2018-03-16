virt-install \
--name controller \
--ram 4096 \
--disk path=/disks/ubuntu.qcow2  \
--vcpus 1 \
--os-type linux \
--os-variant ubuntu16.04 \
--network bridge=virbr0 \
--graphics none \
--console pty,target_type=serial \
--location 'http://archive.ubuntu.com/ubuntu/dists/xenial/main/installer-amd64/' \
--extra-args 'console=ttyS0,115200n8 serial' 

Go through set-up
 virsh -c qemu:///session to connect to virtualization terminal
console connec
