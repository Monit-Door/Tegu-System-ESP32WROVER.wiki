# Welcome to the Monit-Door Tegu-System-ESP32WROVER wiki!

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

## Tier

The first part of the naming convention is your **tier**.

The Monit-Door system versions are split into three tiers: Gila, **Tegu**, Komodo:
- You have chosen the **Tegu tier**, which uses the Freenove ESP32-WROVER microcontroller(s) as our security systems intermediary monitoring device(s)!
- It's good to note that you can really use any ESP32 microcontroller device with an 0V2640 camera, but the Freenove WROVER model is fantastic option because it comes with the OV2640 camera already attached to the microcontroller.

Let's start to build our naming convention, which will begin as: **(Tegu)-(xxxx)-(xxxx)**
## Controller

We need to choose a device that will be our primary controller.

At Monit-Door, we highly recommend using a single board computer (SBC) such as a **Pine64 RockPro64**, and we also suggest installing **DietPi** onto this device for ease of use and 

In theory, any SBC with decent enough RAM and processing power should work as the primary controller, but we suggest the RockPro64 and will be using it throughout the guide.

- NOTE: The operating system that we suggest using is [DietPi](https://dietpi.com/) . Realistically any Linux distro will work, but DietPi has great advantages for SBCs, including optimized software that will ensure you get peak performance through specific apps that the security system relies on.
- If you are feeling confident enough to do manual installations on a different Linux distro, we encourage you to do so and become even more autonomous and self sufficient (see the *All Open-Source, All Day* section to learn how to do this using completely open source software)!

Users also have the option of using their own **custom Controller** that they have at their disposal. This could include existing devices such as extra dekstops/laptops, servers, SBCs, you name it.
- As long as users are able to run Linux on their machine, can keep it on for extended periods of time (ideally indefinitely for constant video stream access), and have some experience with networking safely and securely, you should be fine.
- As mentioned above, we will be using DietPi for this guide. During certain sections where we go over downloading software, you may need to refer elsewhere for installation guidance.

## Intermediary Device

## VPN

## Open-Source all Day, Privacy All Night!

The above options are fantastic for user friendliness. However, it's important to consider some things.

1) DietPi is not a fully open-source project.
	- It makes installations amazingly easy and straight forward, and helps devices such as single board computers efficiently operate.
	- This operating system is awesome, and very useful for beginners but as well as individuals who just want to get things rolling out quickly.
	- Any Linux distro is going to work, it just requires some more manual configuration and will take a bit more time, but we highly recommend that you eventually migrate over to this sort of setup and not rely on third-party Linux distributors.
	If you want to be even more privacy and security conscious, we recommend you use a different OS, but you will need to refer elsewhere for installation/configuration/operation instructions.

2) Tailscale is not a fully open-source project.
	- Tailscale makes VPN configuration unbelievably easy, and it also matches the theme of Monit-Door very well! ;)
	- This service uses WireGuard, which is an exceptionally well made and well respected VPN service.
	- Even though the service is 95% open-source, there is still a fraction of proprietary functionality that has reasonable concern for privacy enthusiasts.

The first part of the naming convention is your **tier**.

The Monit-Door system versions are split into three tiers: Gila, **Tegu**, Komodo:
- You have chosen the **Tegu tier**, which uses the Freenove ESP32-WROVER microcontroller(s) as our security systems intermediary monitoring device!
- It's good to note that you can really use any ESP32 microcontroller device with an 0V2640 camera, but the Freenove WROVER model is fantastic option because it comes with the OV2640 camera already attached to the microcontroller.

Let's start to build our naming convention, which will begin as: **<Tegu><xxxx><xxxx>**

# Controllers

Secondly, we need to choose a device that will be our primary controller.

At Monit-Door, we highly recommend using a single board computer (SBC) such as a Pine64 RockPro64. In theory, any SBC with decent enough RAM and processing power should work as the primary controller, but we suggest the RockPro64 and will be using it throughout the guide. The RockPro64
- **NOTE: The operating system that we suggest using is [DietPi](https://dietpi.com/) **. Realistically any Linux distro will work, but DietPi has great advantages for SBCs, including optimized software that will ensure you get peak performance through specific apps that the security system relies on.
- If you are feeling confident enough to do manual installations on a different Linux distro, we encourage you to do so and become even more autonomous and self sufficient!

Users also have the option of using their own **custom Controller** that they have at their disposal. This could include existing devices such as extra dekstops/laptops, servers, SBCs, you name it.
- As long as users are able to run Linux on their machine, can keep it on for extended periods of time (ideally indefinitely for constant video stream access), and have some experience with networking safely and securely, you should be fine.
- As mentioned above, we will be using DietPi for this guide. During certain sections where we go over downloading software, you may need to refer elsewhere for installation guidance.