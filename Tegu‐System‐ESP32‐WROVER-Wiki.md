# Monit-Door: Tegu-System

Welcome to the Tegu-System-ESP32-WROVER wiki!

This wiki will act as a guide for users who wish to take part in building their own Monit-Door security system.

Creating this project will involve various physical tools, and software tools.

You will need to consider various things while proceeding through, such as *which* hardware and software you will be using.

If you are concerned about using only open-source software and keeping privacy as your number one priority, then refer to the *All*

Initially, we will focus on three major categories that will further determine what requirements we will have. The three categories will include the following:
1) Intermediary devices (microcontroller(s)), otherwise known as our **Tier** category.
2) Primary controller device (SBC), otherwise known as our **Controller** category.
3) VPN service provider, known as the **VPN** category.

To make this guide as precise as possible for readers, a naming system has been developed to help the user figure out which path in the wiki they should follow: (tier)-(controller)-(vpn)

Let's learn more about each category involved in the naming convention.

## Tiers (Intermediary Devices)

The first part of the naming convention is your **tier**.

The Monit-Door system versions are split into three tiers: Gila, **Tegu**, Komodo, and Wizard Lizard:
- You have chosen the **Tegu tier**, which uses the Freenove ESP32-WROVER microcontroller(s) as our security systems intermediary monitoring device(s)!
- It's good to note that you can really use any ESP32 microcontroller device with an 0V2640 camera, but the Freenove WROVER model is fantastic option because it comes with the OV2640 camera already attached to the microcontroller.

Let's start to build our naming convention, which will begin as: **(Tegu)-(xxxx)-(xxxx)**

## Controller

We need to choose a device that will be our primary controller.

At Monit-Door, we highly recommend using a single board computer (SBC) such as a **Pine64 RockPro64**, and we also suggest installing **DietPi** onto this device for ease of use and user friendliness.
- NOTE: The operating system that we suggest using is [DietPi](https://dietpi.com/) . Realistically any Linux distro will work, but DietPi has great advantages for SBCs, including optimized software that will ensure you get peak performance through specific apps that the security system relies on.
- If you are feeling confident enough to do manual installations on a different Linux distro, we encourage you to do so and become even more autonomous and self sufficient (see the *Lizard Wizard* section to learn how to do this using completely open-source software)!
- If you are using the RockPro64 with DietPi, follow the path: **(Tegu)-(Rock)-(xxxx)**

**NOTE**: In theory, any SBC with decent enough RAM and processing power should work as the primary controller, but we suggest the RockPro64 and will be using it throughout the guide.

Users also have the option of using their own **custom Controller** that they have at their disposal. This could include existing devices such as extra desktops/laptops, servers, SBCs, you name it.
- As long as users are able to run Linux on their machine, can keep it on for extended periods of time (ideally indeFinitely for constant video stream access), and have some experience with networking safely and securely, you should be fine.
- As mentioned above, we will be using DietPi for this guide. During certain sections where we go over downloading software, you may need to refer elsewhere for installation guidance.
- If you are using a custom Controller, follow the path: **(Tegu)-(Custom)-(xxxx)**

## VPN

Finally we will cover the VPN section.

For a completely privacy focused and open-sourced VPN option, we suggest self hosting a VPN by using WireGuard, or consider following the **Wizard Lizard** path found at the bottom of the page.
- WireGuard VPN path: **(Tegu)-(xxxx)-(WireGuard)**

For user-friendliness and total ease of use, with very simple configuration setup, we will utilize the VPN service Tailscale. 
- This service offers a mesh network so that we do not have to open any ports on our router, and can still gain access remotely to our systems by installing the Tailscale app on mobile devices, or using the web interface and logging into your Tailscale account.
- Tailscale path to follow would be: **(Tegu)-(xxxx)-(Tailscale)**

You can also very easily use your own pre-existing VPN service if you have one.
- In this case you would go to the path: **(Tegu)-(xxxx)-(Custom)**

# Tegu Lizard Wizard, fully open-source and privacy focused!

The above options are fantastic for user friendliness. However, it's important to consider some things:

1) **DietPi is not a fully open-source project, feel free to use whichever OS you prefer.**
	- It makes installations amazingly easy and straight forward, and helps devices such as single board computers efficiently operate.
	- This operating system is awesome, and very useful for beginners but as well as individuals who just want to get things rolling out quickly.
	- Any Linux distro is going to work, it just requires some more manual configuration and will take a bit more time, but we highly recommend that you eventually migrate over to this sort of setup and not rely on third-party Linux distributors.
	If you want to be even more privacy and security conscious, we recommend you use a different OS, but you will need to refer elsewhere for installation/configuration/operation instructions.

2) **Tailscale is not a fully open-source project, feel free to use whichever VPN you prefer.**
	- Tailscale makes VPN configuration unbelievably easy, and it also matches the theme of Monit-Door very well! ;)
	- This service uses WireGuard, which is an exceptionally well made and well respected VPN service.
		- A self-hosted WireGuard route will also be available.
	- Even though Tailscale is 95% open-source, there is still a fraction of proprietary functionality that has reasonable concern for privacy enthusiasts.
	- Self-hosting a VPN is entirely the best option, and should be the number one thing you should strive for when you are using a VPN and want to get remote access to certain services and resources on your LAN, and you can do this with WireGuard or your own existing VPN service provider.
	- Tailscale is extremely user friendly and easy to use. This makes it awesome for getting systems up and running quickly with little hassle, but that of course comes with the trade off of relying on a third party company to be privacy conscious/responsible, and to keep providing the service for free.

If you want to go down the completely open-source & privacy based route, the naming convention that you will follow will be: (Tegu)-(Custom)-(Custom).
Keep in mind that we will not guide you on how to install or operate your custom OS or custom VPN; this responsibility is on you to conduct your own research.
This guide will likely help as a skeleton for you to figure out how to utilize the other tools and procedures that Monit-Door suggests for it's default tiers.

The naming convention is as follows: **(Tegu)-(Custom)-(Custom)**

### Note: **Apache is utilized for the webserver.**
- Code provided by Freenove examples utilizes Apache for the web server which has been modified for our use case. If you would like to make your own custom web server please feel free to do so. As long as you give a static IP to your device, it should be able to hook up to motionEye (surveillance interface) with the same steps.