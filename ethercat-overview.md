# EtherCAT Overview
This section provides a brief overview of MPLAB® Harmony support for EtherCAT.

## Description
This repository contains EtherCAT related firmware projects that demonstrates the capabilities of the [MPLAB® Harmony 3](https://www.microchip.com/mplab/mplab-harmony) **FoE** (File Over EtherCAT) and EtherCAT Solution on **Distributed clock synchronous** communication for EVB_LAN925x_SAMD51. Every example application project describes its hardware setup, block diagram, requirements, hardware compatibility and operation. These applications can be used as the basis for full
 featured products.

![Ethercat Technology](images/EVB-LAN925x_Blocks.png)

Prior to using this demonstration, it is recommended to review the MPLAB® Harmony Release Notes for any known issues.

The sample demonstration projects are available in the [ethercat/apps](https://github.com/Microchip-MPLAB-Harmony/ethercat/tree/master/apps) folder.

A pre-compiled production hex image **<Harmony Repo>/ethercat/apps/ethercat_counter_foe_app/firmware/production/sam_d51_lan9252_counter_foe_v3_0.hex** is included in **ethercat_counter_foe_app** demo application. This can be used to validate the EtherCAT fucntionality without modifying source code.

The LAN9252  ethercat drivers are available in the **ethercat/driver** folder. EtherCAT driver adapter files that are needed for the Ethercat stack are available in the [ethercat/driver](https://github.com/Microchip-MPLAB-Harmony/ethercat/tree/master/driver) folder.

![Microchip Technology](images/Important%20Star.png)
**Important!** This repository only contains files for EtherCAT applications, drivers and templates. Although you can build the applications contained  this repository, you will not be able to run MHC or regenerate code without other Harmony repositories. Please refer to the MPLAB Harmony Release Notes in the [ethercat/doc](https://github.com/Microchip-MPLAB-Harmony/ethercat/tree/master/doc) for information on other Harmony repositories required by the EtherCAT repository.

## Legal
Please review the Software License Agreement (mplab_harmony_license.txt) prior to using MPLAB® Harmony. It is the responsibility of the end-user to know and understand the software license agreement terms regarding  Microchip and third-party software that is provided in this installation. A copy of the agreement is available in the [ethercat/doc](https://github.com/Microchip-MPLAB-Harmony/ethercat/tree/master/doc) folder of your MPLAB® Harmony installation.

## MPLAB® Harmony EtherCAT Stack Key Features
* One Framework supporting different type of interfaces like QSPI ( with SPI mode),SERCOM4 across MCUs
* The Slave Stack Code supports different modes of synchronization which are based on three physical
signals: (PDI_)IRQ, Sync0 and Sync1
* Distributed Clocks (DC) allow for precisely synchronized generation of output signals and input sampling, as well as
time stamp generation of events
  * **Timer Interrupt** : platform internal 1ms timer to set the EtherCAT LEDs and watchdogs. If no timer interrupt is configured (ECAT_TIMER_INT = 0) the required 1ms cycle is based on the mainloop an platform internal counter.
  * **Sync0** : Process data handling and application synchronization with Distributed Clocks (DC).
  * **Sync1** : Process data handling and application synchronization with Distributed Clocks (DC).
  * **PDI Interrupt**: Process data handling and application synchronization.
* CAN application protocol over EtherCAT (CoE)  
* File Access over EtherCAT (FoE)
  * FoE can be used to download and upload a file to an EtherCAT device. The protocol is similar to TFTP service. To enable FoE set the define “FOE_SUPPORTED“ to 1. The slave application has to implement and register the FoE callback functions

EtherCAT Slave Controller Interface layer is designed for Microchip MCUs to communicate with LAN925x EtherCAT Slave controller. This EtherCAT framework is configured with the communication interfaces (QSPI ( SPI mode), GPIO). This communication Interface layer which will acts like bridge between EtherCAT Slave Stack Code (SSC) and Host peripherals to communicate with LAN925x. SSC Stack (generated from standard SSC tool) have feature to transfer the File over EtherCAT (FoE) for MCU firmware upgrade from TwinCAT tool.

![Ethercat Technology](images/EtherCAT_module_diagram.png)

## MPLAB® Harmony EtherCAT Demonstrations
See the [release notes](https://github.com/Microchip-MPLAB-Harmony/ethercat/blob/master/release_notes.md) for a complete list of the EtherCAT demonstrations that are part of this release.
