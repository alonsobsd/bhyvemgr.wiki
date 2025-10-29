# Creating a virtual machine

## Requeriments

- A FreeBSD host
- A bhyvemgr ready to run
- A minimal or optimal network configuration used by bhyvemgr. Take a look at [network configuration guide](https://github.com/alonsobsd/bhyvemgr/wiki/network_config)


## Adding a new virtual machine

There are two ways to add a new virtual machine to bhyvemgr: Click on Add button or right click over a Virtual machines category like BSD, Linux, Windows or Other.

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/3a062ea8-225a-4290-97ea-3f7849a9924a" />

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/d1472eb4-229b-40a2-b880-14d19d0211a4" />

Choose one of them to create your first virtual machine.

<img width="745" height="782" alt="image" src="https://github.com/user-attachments/assets/149c050f-a3f4-410b-b4d3-6b95b9c7c15c" />

When all fields are filled, click on Create Virtual Machine button. It will add your new virtual machine accord to options selected and filled. In this case, the virtual machine will use a CD/DVD image like a installation or livecd media.

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/9ad9c325-0ef5-4c6a-8785-f60aa40d2c37" />

The virtual machine will be created with some Global settings default values, but you can change them before of start it. The same way, the virtual machine will include minimal devices needed to run it. If you want, you can add new ones or modify them.

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/a5726870-75f8-45c6-bf63-462263229555" />

When it is done, you can start the virtual machine click on Start button.

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/a4b2581e-9656-462d-ba55-c1ac525e94aa" />

By default, vnc support is enabled to connect a vnc client to the virtual machine. Take a look at fbuf device from Device settings.

<img width="355" height="378" alt="image" src="https://github.com/user-attachments/assets/41632bb8-9d14-4686-99f1-c720186fc049" />

bhyvemgr can use remote-viewer for vnc connection. It works even when fbuf device includes a vnc password session.

<img width="1024" height="825" alt="image" src="https://github.com/user-attachments/assets/bfc96fd8-210a-44ba-98eb-9695d07f51fd" />


Also, you can connect from console to the new virtual machine althrought of nmdm device. By default an com1 interface is attached to lpc device.

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/b7bbc34d-d594-4c5c-8518-329cff436ad4" />

```
# cu -l /dev/nmdm-freebsd16.1B
```
Finish the installation and you will have a virtual machine ready to use

<img width="1023" height="817" alt="image" src="https://github.com/user-attachments/assets/a196bc13-8253-47a1-a3dd-7e5c2cdf14aa" />

## Notes

If you have issues running a virtual machine, you can obtain useful information from bhyvemgr log file. Bhyvemgr save a log file to ~/.config/bhyvemgr/bhyvemgr.log