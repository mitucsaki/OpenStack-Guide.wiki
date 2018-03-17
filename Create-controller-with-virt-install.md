qemu-img create -f qcow2 controller.qcow2 10G

virt-install \
--name controller \
--ram 4096 \
--disk path=/disks/controller.qcow2 \
--vcpus 1 \
--os-type linux \
--os-variant ubuntu16.04 \
--network bridge=virbr0 \
--graphics none \
--console pty,target_type=serial \
--location /iso/ubuntu-16.04.4-server-amd64.iso \
--extra-args console=ttyS0

Go through set-up
 virsh -c qemu:///session to connect to virtualization terminal
console connec
