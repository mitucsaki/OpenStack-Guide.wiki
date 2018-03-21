## Controller Verify VMs
```nova list```

## Compute Verify VMs
Verify existing VMs:

```virsh list --all```

Verify existing VM interface info

```virsh domiflist INTERFACENAME```

Verify existing VM network info (bridge, VXLAN)

```brctl show```



## Neutron Verify
Verify existing openstack networks

```openstack network list```

Verify Existing routers:

```neutron router-list```

Add network to existing router:

```neutron router-interface-add ROUTERNAME NETWORKNAME```

Verify existing ports/subnets on existing routers

```neutron router-port-list ROUTERNAME```

Check URL for existing VMS:

```openstack console url show provider-instance```