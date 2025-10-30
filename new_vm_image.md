# Creating a virtual machine from vm image

## Requirements

- A FreeBSD host
- A bhyvemgr ready to run
- A minimal or optimal network configuration used by bhyvemgr. Take a look at [network configuration guide](https://github.com/alonsobsd/bhyvemgr/wiki/network_config)


## Adding a new virtual machine

There are two ways to add a new virtual machine to bhyvemgr: Click on Add button or right click over a Virtual machines category like BSD, Linux, Windows or Other. Choose one of them to create your first virtual machine.

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/d0dc0876-6a3d-46b3-ad93-de6219228e07" />

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/df05106e-eac5-40f2-ab98-40b7da2e7177" />


From Initial configuration, select the option **Create a virtual disk from image**. A virtual disk from image will be used and a new Image tab will show.

<img width="745" height="782" alt="image" src="https://github.com/user-attachments/assets/78039cf9-3081-4f16-b26d-ab0c14a6767a" />

Now, you can download an image or select it from local disk. The best is use a **cloud-init/nuageinit** support image because it can be customized on first boot time. Take on mind that only **img.xz**, **raw.xz**, **qcow2.xz**, **qcow2**, **img**, and **raw** files are supported to download and *raw* image is supported to select it from a local disk.

<img width="745" height="782" alt="image" src="https://github.com/user-attachments/assets/26d122a3-444e-4173-8f25-acdba5c39149" />

If you are using a **cloud-init/nuageinit** support image, you have two options for configure the image: minimal configuration or files configuration. If you use minimal configuration, you can select and put minimal settings to be applied to the virtual machine image. 

<img width="745" height="782" alt="image" src="https://github.com/user-attachments/assets/36743b1a-22c7-4631-98b0-505cb643fdba" />

If you want to use files configuration, you can use user-data, meta-data and network-config files for a more advanced image settings. Custom changes will depend on content that you put inside of these files.

You can keep _**%%UUID%%**_ and _**%%HOSTAME%%**_ inside of them as you can look at samples directory. Also, you can keep _**%%MACADDRESS%%**_, _**%%GATEWAY4%%**_, _**%%IP4ADDRESS%%**_, and _**%%DNS4SERVERS%%**_ wildcards inside of network-config file.

They will be replaced with virtual machine values depending on selected options.

<img width="745" height="782" alt="image" src="https://github.com/user-attachments/assets/160d4de8-073a-4488-8f2c-d1cf60b2f416" />

Optionally, you can defined IPv4 addresss. It is useful when you want to assign directly an static IPv4 address to your virtual machine.

<img width="745" height="782" alt="image" src="https://github.com/user-attachments/assets/356c9334-b192-4dff-b9a5-d77d2a60e334" />

When it is done, you can click on **Create Virtual Machine** button.

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/90c9d35e-65b1-4a63-9942-4bf87964d3b9" />

The virtual machine will be created with some **Global settings** default values, but you can change them before of start it. The same way, the virtual machine will include minimal devices needed to run it. If you want, you can add new ones or modify them. I will change disk size to 30G.

<img width="605" height="625" alt="image" src="https://github.com/user-attachments/assets/11f80b83-b404-458d-8d5d-291d73da9bf9" />

If every changes are done, you can start the virtual machine click on **Start** button. Cloud-init or nuageinit service will apply changes on first boot time.

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/f77c523e-cc00-4f61-91e6-231deb3f8d18" />

By default, vnc support is enabled to connect a vnc client to the virtual machine. Take a look at fbuf device from Device settings.

<img width="355" height="378" alt="image" src="https://github.com/user-attachments/assets/9491cbd9-2e64-44ae-bb28-1de2d213abac" />

Bhyvemgr can use remote-viewer for vnc connection. It works even when fbuf device includes a vnc password session.

<img width="1023" height="819" alt="image" src="https://github.com/user-attachments/assets/1376a322-142c-43d9-8740-0510703c1d82" />

Otherwise, you can connect from console to the new virtual machine althrought of nmdm device. By default a com1 interface is attached to lpc device.

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/18bbc6b0-4299-4174-8a04-a9dbd3b2b281" />

```
# cu -l /dev/nmdm-freebsd16.1B
```

When the first boot time is done, your virtual machine is ready to use. Try connect to it using your ssh public key and doas.

## Notes

- If you have issues running a virtual machine, you can obtain useful information from bhyvemgr log file. Bhyvemgr save a log file to ~/.config/bhyvemgr/bhyvemgr.log
- An image without cloud-init or nuageinit support can be used, but no changes will be applied to it. Generally this kind of images only includes a dhcp client configuration and it has defined an user/pass by default.