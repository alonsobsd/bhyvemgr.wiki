# Share folder with virtio-9p
One easy way to share a host folder with a guest on bhyve is using virtio-9p devices.

## Requeriments

- FreeBSD host running bhyvemgr
- FreeBSD guest

### FreeBSD host and bhyvemgr configuration

My host is a FreeBSD 15-amd64. From bhyvemgr, add a new virtio-9p (Shared folders) device from Devices Settings. **_Sharename_** will be used to identify **_virtio-9p_** device which will mount in the guest. I'm putting host-folder like name. Path is the folder location in the host that will be share with the guest. In this case, I'm sharing **_/home/acm/sample-folder_** directory.

<img width="833" height="699" alt="image" src="https://github.com/user-attachments/assets/1c38124a-7ddb-4846-a12c-b208e91693ab" />

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/c6b35ae6-68b4-46bd-bba1-a7e8fe219bc0" />

### FreeBSD guest configuration

In this guide, I'm using a **_FreeBSD 16.x CURRENT_** like a guest. It supports **_virtio-p9fs_** module. 

When the guest boot is done, you can look into dmesg output if virtio-9p device is detected.

```
virtio_pci1: <VirtIO PCI (legacy) Entropy adapter> port 0x2240-0x225f mem 0xc2002000-0xc2003fff irq 17 at device 20.0 on pci0
virtio_pci2: <VirtIO PCI (legacy) 9P Transport adapter> port 0x2000-0x21ff mem 0xc2000000-0xc2001fff irq 19 at device 22.0 on pci0
```

The **_virtio-p9fs_** module is not loaded by default on boot time. You can add an entry to **_/boot/loder.conf_** to change it.

```
# echo virtio_p9fs_load=\"YES\" >> /boot/loader.conf
```

For testing purpose, load the driver manually

```
# kldload virtio_p9fs
virtio_p9fs0: <VirtIO 9P Transport> on virtio_pci2
virtio_p9fs0: Mount tag: host-folder
```

Now, mount **_virtio-9p_** filesystem into the guest

```
# mount -t p9fs host-folder /mnt
# ls /mnt
testfile		testfile1		testfile2
```

Also, you can put an entry to **_/etc/fstab_** file

```
# echo "host-folder     /mnt    p9fs    rw      0       0" >> /etc/fstab
```

## Notes
virtio-9p driver support is included in FreeBSD 14-STABLE, 15-STABLE, 15-RELEASE and 16-CURRENT branches.