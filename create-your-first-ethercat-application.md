# Creating First EtherCAT Application

## Introduction
This tutorial is a getting-started guide to create a MPLAB® Harmony 3 based EtherCAT application project. The tutorial implements a simple EtherCAT application on **EVB_LAN9252_SAMD51** a microcontroller development board. It will guide you through the steps required to create a new EtherCAT application using MPLAB® Harmony 3 modules.

Production Hex image **<Harmony Repo>/ethercat/apps/ethercat_counter_foe_app/firmware/production/sam_d51_lan9252_counter_foe_v3_0.hex** is included to the released **ethercat_counter_foe_app** demo application to validate the EtherCAT fucntionality without any source code.

The tutorial contains the following sections:
* MPLAB Harmony Software Setup
* Hardware Tools Setup
* TwinCAT Initial Setup/Control PC Ethernet Interface Setup
* Slave Stack Code Generation
* MPLAB Harmony Content Manager
* Creating a New EtherCAT Project
* Running the demo application

**Note** : This getting-started guide demonstrates the creation of a EtherCAT demo on the **EVB_LAN925x_SAMD51** board. These steps can be also be implemented on other development boards after implementing device/board specific configuration changes.

## **Software Setup**
The instructions in this tutorial assume that you have already installed the following software.
* [MPLAB® X Integrated Development Environment](https://www.microchip.com/mplab/mplab-x-ide)
* [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers)
* [MPLAB® Harmony Configurator](https://github.com/Microchip-MPLAB-Harmony/)


## **Hardware Setup**
 The following tools can be used to program and debug the application on the target hardware.
 * [MPLAB® ICD4]( https://www.microchip.com/DevelopmentTools/ProductDetails/DV164045) + ICD4/PICKIT 4 Target Adapter Board using JTAG interface.


The following development board can be used to develop EtherCAT applications for the respective device family. The instructions in this guide are applicable to any of these development boards. Hardware settings are board dependent and may vary between boards.

 * [SAMD51 LAN925x EVB ( correct web link need to be added )](https://www.microchip.com/developmenttools/ProductDetails/EVB_LAN9252_SAMD51)

## **TwinCAT Initial Setup/Control PC Ethernet Interface Setup**
1.	On the management PC, download and Install on the TwinCAT 3 Engineering Full Setup at https://www.beckhoff.com/english.asp?download/tc3-download-xae.htm
2. Click Download for **TC31-Full-Setup.3.1.4024.10**
3. After installation, check for TwinCAT XAE (VS XXXX) application. This verifies the installation completed properly.
4.	In the Windows Search bar, type “TwinCAT XAE” and the TWINCAT XAE should come up. Click on it to open the TwinCAT XAE application.

    ![TwinCAT manager](images/twincat_manager_startup.png)

5. Go to TwinCAT->Show Real Time Ethernet Compatible Devices.

    ![TwinCAT manager](images/twincat_manager_interface_compartibility.png)

6. Select the Network adapter and install the TwinCAT driver.
    ![TwinCAT manager](images/select_network_adapter.png)

7. Once the TwinCAT driver is installed successfully, the driver is compatible with the TwinCAT master. Now the network adapter will be moved to Installed and ready to use devices as shown in the following figure.
    ![TwinCAT manager](images/eth_adapter_ready_to_use.png)

8. Select the Network adapter and install the TwinCAT driver.

9. To setup the selected Ethernet interface, in the Windows Search toolbar, type “Settings” and select the Settings App.

    ![TwinCAT manager](images/windows_settings_app.png)

10. On the Settings App, click on Network and Internet
    ![TwinCAT manager](images/windows_settings_network_adapter.png)

11. On the Network and Internet section, click Change adapter options
    ![TwinCAT manager](images/windows_settings_network_adapter_2.png)
12. After click Change adapter options, all of the current Internet interfaces are displayed. Right-Click on the Internet interface previously configured in the TwinCAT Ethernet Adapter installation and select Properties.
    ![TwinCAT manager](images/windows_settings_network_adapter_3.png)

13. In the Local Area Connection Properties, checkmark the TwinCAT Ethernet Protocol, then hit OK.

    ![TwinCAT manager](images/local_network_adapter_setting.png)

## **Slave Stack Code Generation**

1.	Download the Slave Stack Code (SCC) Tool from EtherCAT.org website. An EtherCAT membership is necessary to download the code.
Please use this link to download a authorized

    [EtherCAT Slave Stack Code (SSC) v5.12](https://www.ethercat.org/en/downloads/downloads_01DCC32A10294F2EA866F7E46FB0285F.htm)

2.	Install the SSC Tool on the control/management PC
3.	Open the SSC Tool and navigate to File => New to create a New Project
4.	Select Custom and then click Import
    ![SSC Tool](images/ssc_import_configuration_file.png)

5.	Import “Microchip-SAMD51-LAN925x-SSC_Config.xml” configuration file from <Harmony Directory>\ethercat\apps\ethercat_counter_foe_app\firmware\src\slave_stack. After importing this configuration file, the Microchip SAMD51 will appear in the custom field. Select this and click OK. Click Yes to the next two prompts

    ![SSC Tool](images/ssc_import_configuration_file_2.png)

6.	Navigate to the **<Harmony Directory>\ethercat\apps\ethercat_counter_foe_app\firmware\src\config\sam_d51_lan9252_evb\driver\lan9252** directory to point to the **drv_lan9252.c** file and click Open. This will load the code.
7.	Tools=>Application=>Import the sample_app application in the <Harmony Directory>\ethercat\apps\ethercat_counter_foe_app\firmware\src\slave_stack. Click OK to the next prompt

    ![SSC Tool](images/ssc_import_configuration_file_3.png)

8.	Go to **Tools=>Create New Slave Files**. When prompted to save the project, save the project in the directory provided. Click the Start button to create the slave files with **FoE** files . When complete, click Open Folder to open a window with all of the slave files.
    ![SSC Tool](images/ssc_import_configuration_file_4.png)

9.	Copy these files from the directory in the previous step (including the **sample_app.c, sample_app.h, sample_appObject.h** and the **SAMD51_EtherCAT_Slave.xml** files) and paste them to the <Harmony Directory>\ethercat\slave_stack directory.


## **MPLAB Harmony Content Manager**

### I. Plugin Installation

The MHC is available as a plugin extension to the MPLAB® X IDE and as a standalone Java application for use with other tool suites (see here for details). Regardless which form you choose, there are some prerequisites that you must have installed first. Additionally, you will need to have a supported 32-bit MCU board on which to program, run, and debug your application.

Installing MPLAB® Harmony Configurator from the Microchip Plugins Update Center
The MHC is not automatically installed with MPLAB® X IDE. You will need to take additional steps to download and install it through Microchip Plugins Update Center:

### II. Steps MPLAB X IDE Configuration

1. Open the MPLAB® X IDE and from the top-level menu, select to Tools > Plugins.
    ![MPLABx Plugin Installation](images/mplabx_plugin.png)
2. In the Plugins window, select the Available Plugins tab.
3. Select MPLAB® Harmony Configurator 3 from the list of available plugins and click the Install button. The Plugin Installer opens.
4. Click Next and review the License Agreement.
5. Click Install when you are ready for the Plugin Installer to begin downloading the MHC plugin. When the MHC plugin download is complete, MPLAB® X IDE will ask to be restarted.
    ![MPLABx Harmony3 Configurator Plugin Install](images/MplabHarmony3_install.png)
6. Select Restart Now and click Finish. Upon restart, the plugin is installed. You can now open MHC on a new or already existing MPLAB® X IDE project.
7. From the **Tools > Embedded > mplab® Harmony 3 Content Manager** menu option.

    ![Launch Content Manager](images/figure_1.2.png)

### III. Downloading Harmony Packages

After launching the MPLAB® Harmony Content Manager, you will need identify the local folder to which you wish to download the MPLAB® Harmony Content Manager packages and you will need to direct the downloader to the repository server.

*Server1:*  <https://github.com/Microchip-MPLAB-Harmony/>

*Server2:* <https://gitee.com/Microchip-MPLAB-Harmony/>

* In the Content Manager input Path dialog, select the desired framework installation folder (create a new folder if required, by using __browse__ button).
    ![Framework Installation Path](images/figure_1.3.png)

* From the MPLAB Harmony Content Manager, select the following packages: csp, dev_packs and mhc, either from **Local Packages** ( if this is not the first time desired framework is selected) or from the **Remote Packages** and update all three packages.

* **Local Package**
    ![Local Package Selection](images/local_packages.png)

* **Remote Packages**
    ![Remote Packages selection](images/remote_package.png)

* Remote Package Download Process
![Figure 1-8. Remote Package download process](images/remote_package_download_1.png)

* Remote Package Download Completed and all the Components are part of now Local packages.
![Figure 1-9. Remote Package download completed](images/remote_packages_download_completed.png)

* Start MPLAB Harmony configurator. Pick the default directory given upon setup (should be the same as the directory as the MPLAB Harmony Content Manager).
* Download the EtherCAT Project files from GitHub <https://github.com/Microchip-MPLAB-Harmony/ethercat/> or <https://gitee.com/Microchip-MPLAB-Harmony/ethercat/> into the Harmony directory created earlier. Unzip contents into a separate folder and rename the folder “ethercat”.

## **Creating a New ETherCAT Project**

1. Open the **MPLAB® X IDE**.
2. Create a New Project by clicking the New Project icon ![Microchip Technology](images/01_btn_new_project.png) or by selecting **File > New Project**.

3. In the New Project window select **32-Bit MPLAB® Harmony 3 Project** and click **Next**
    ![Microchip Technology](images/02_new_project_step1.png)

    **Note:** The MPLAB® Harmony 3 Project will not be displayed if the MPLAB® Harmony 3 Configurator plug-in is not installed. It has to be installed before continuing with the next steps.

4. In the **Framework Path**, enter the path of the folder to which the MPLAB Harmony 3 packages are downloaded.
 ![Microchip Technology](images/03_new_project_h3_location.png)

5. In the Project Setting dialog window, fill in or select the information needed as follows:
    * **Location**: First, create a "ethercat_counter_foe_app" folder in the location of your choice (for example, create the application project inside the 'h3\ethercat\apps' folder). Then enter the path in this field.
    * **Folder**: Project Folder name. For example, **samd51_lan925x_evb**.
    * **Name**: Project Name i.e. **ethercat_counter_foe_app**.
    * **Path**: Selecting the above fields auto populates the **Path**.

    ![Microchip Technology](images/04_new_project_h3_name_folder.png)

    * Click **Next**.

6. In the Configuration Settings dialog window, fill in or select the information needed as follows:
     * **Name**: Configuration Name. For example, **samd51_lan9252_evb**.
     * **Target Device**: ATSAMD51J19A ( This is for EVB_LAN9252_SAMD51 HW)

    ![Microchip Technology](images/05_new_project_device_select.png)
    * Click **Finish**.

7. First time when you create a Harmony 3 project, "Window Manager Selection Dialog" appears. The user can select "Standalone" or "Native" depending upon the preference. "Standalone" opens the MHC in a separate window. "Native" opens MHC as a window within MPLAB® X IDE.
    ![Microchip Technology](images/06_new_project_step5.png)

8. Click **Launch** in Configuration Database Setup dialog, to open MPLAB® Harmony Configurator plugin.   
    ![Microchip Technology](images/configuration_database_setup_launch.png)

9. MHC is launched and the default standalone Harmony configurator will be as shown below.
 Different parts of configurator are,
    * **Available Components**
    * **Active Components**
    * **Project Graph**
    * **Configuration Options**
    * **Console Window**  
    ![Microchip Technology](images/default_mhc_project_graph.png)
    **[NOTE]** - MHC can be launched from **Tools -> Embedded -> MPLAB® Harmony 3 Configurator**.
10. Depending upon the application needs, the necessary components can be added from the **Available Components**. By double click the **EtherCAT** component can be added from the **Available Components**. Go to **Available Components -> Libraries -> EtherCAT**

    ![Microchip Technology](images/ethercat_component_selection.png)

    The **Root** layer of the project graph will be as shown below with EtherCAT component. The diamond-shaped buttons are unsatisfied mandatory dependencies.

    ![Microchip Technology](images/project_graph_ethercat_component.png)
11. Add **LAN 9252** to satisfy the **EtherCAT Unsatisfied Direct Dependency**. To find the satisfier, right click on Yellow button near **EtherCAT**.
    ![Microchip Technology](images/lan9252_component_selection.png)
    LAN9252 component added to the project graph.
    ![Microchip Technology](images/lan9252_component_selection_1.png)
12. Add **QSPI** SPI and **TC0** timer to statisfy the **LAN 9252** unsatisfied Direct Dependencies
    ![Microchip Technology](images/QSPI_and_TC0_Selection.png)
    * As per the EVB_LAN9252_SAMD51 HW connection **QSPI** peripheral is selected. User can also select **SERCOM** as per the HW configuration.
    * QSPI **Baudrate** is set to **15MHz** and **Data Length** is set to **8-bits transfer** from the **Configuration Options** of the MHC. While configuring QSPI options, please press enter for each option selection.

    ![Microchip Technology](images/QSPI_baudrate_bit_configuration.png)
    **NOTE** There is no configuration modification required for TC0 timer.  
    * **QSPI PIN Configuration for EVB_LAN925x_SAMD51**

    | QSPI Custom Name  |   Function       | PORT PIN ID  |
    |:-----------------:|:----------------:|:------------:|
    | QSPI_MOSI         |  QSPI_DATA0      |    PA08      |
    | QSPI_MISO         |  QSPI_DATA1      |    PA09      |
    | QSPI_SCK          |  QSPI_SCK        |    PB10      |
    | SPI_CS            |   GPIO           |    PB11      |

13. Adding **EIC** (External Interrupt Controller) peripheral component to the project graph is very specific to this SAMD51 device and this is required to activate LAN925x driver interrupts(IRQ, SYNC0 and SYNC1).
    ![Microchip Technology](images/EIC_peripheral_selection.png)
14. Click on the EtherCAT Stack in the Active components window   
    * Add the **Slave Stack source directory path** generated by the SSC tool.
    * Select **FoE** if the application supports **FoE** (File over EtherCAT)
    ![Microchip Technology](images/ethercat_slave_object_configuration.png)
15. Click on **LAN9252** component from the project graph and configure the objects from the configuration  options.
    * **EtherCAT Interrupt Priority Level** :- This is the range, equal to or more than this value, all the interrupts will be disabled during EtherCAT interrupt handler in process.
    * **PIN Configuration for EVB_LAN925x_SAMD51**

    | Interrupt  Name   |      EIC Channel      |    Port Pin          |
    |-------------------|:---------------------:|:--------------------:|
    | SYNC0  Interrupt  |  EIC_EXTINT0          |   PORT  PB16         |
    | SYNC1  Interrupt  |  EIC_EXTINT1          |   PORT  PB17         |
    | IRQ    Interrupt  |  EIC_EXTINT7          |   PORT  PB23         |

    | Other Usage       |      Port Pin         |
    |-------------------|:---------------------:|
    | SPI Chip Select   |    PORT RB11          |

    **NOTE** - As per the Microcontroller and LAN925x interrupt support,  EIC/GPIO/PIO pins can be selected for External event registration and event handler processing.
    ![Microchip Technology](images/lan925x_configuration_option.png)

16. **EIC peripheral configuration** -
    Click on EIC in Active components and for each interrupt make sure Enable interrupt checkbox is selected ,they are on falling edge detection and clock synchronously operated
    ![Microchip Technology](images/eic_interrupt_enable.png)

17. Go to MHC on the menu bar and select Tools and then Pin configuration. Change the pin settings which are part of **Index 12 QSPI and Index 15 EIC Configuration**.
    ![Microchip Technology](images/required_pin_configuration.png)
18. Open ‘NVIC configuration’ window from MHC→Tools. Change  the priority for QSPI  and should be set to 2.
    ![Microchip Technology](images/nvic_QSPI_priority_change.png)

19. There is no change in Clock configuration. Default clock configuration will be used for this application.

### I. Code Generation

After verifying everything and once Harmony components are added using MHC to the Project Graph, it's time to generate the source files based on the configurations.
1. Generate the code by clicking the **Generate Code** button (marked in red).
    ![Microchip Technology](images/ethercat_demo_project_generation_1.png)
2.  Click the **Save** button to save the generated configuration.
    ![Microchip Technology](images/ethercat_demo_project_generation_2.png)
3. Select the **Merge Strategy** as **USER ALL**. Refer to the MHC documentation for different merge strategy options. Then Click **Generate** button
    ![Microchip Technology](images/ethercat_demo_project_generation_3.png)
4. Generating project after clicking **Generate** button.
    ![Microchip Technology](images/ethercat_demo_project_generation_4.png)
5. After the successful code generation, verify it by checking the **Projects** tab on left-hand side.
    ![Microchip Technology](images/ethercat_demo_project_generation_5.png)

### II. Application Coding

Now, the MPLAB® Harmony components configured for a EtherCAT application.

There is already an EtherCAT demo application implemented at **Harmony_Repo_Path/h3/ethercat/apps/ethercat_counter_foe_app/firmware/src**. Let's make use of those source files for the **framework/ethercat/apps/ethercat_counter_foe_app/firmware/src** demo.
1. Copy the application files from **../h3/ethercat/apps/ethercat_counter_foe_app/firmware/src**.

    The files are **app.c**, **app.h**, **main.c** and **ethercat_foe.ld** to be copied to the newly created demo to run the EtherCAT application successfully.

    **ethercat_foe.ld** - This is the updated linker file which is used FoE demonstration. Bank switching is used to demonstrate File over EtherCAT.
    ![Microchip Technology](images/ethercat_application_modfication_1.png)
2. Paste the application related files at **../h3/framework/ethercat/apps/ethercat_counter_foe_app/firmware/src**.
    ![Microchip Technology](images/update_application_files_1.png)
3. Add these files to the respective **Header Files** and **Source Files** of the MPLABx "ethercat_counter_foe_app" project.
    ![Microchip Technology](images/addExisting_application_files.png)
4. Add **ethercat_foe.ld** linker file to the MPLABx project
    ![Microchip Technology](images/addExisting_linker_files.png)

### III. SSC Sample application Coding
There is already the EtherCAT Sample application files and which are already implemented at **Harmony_Repo_Path/h3/ethercat/apps/ethercat_counter_foe_app/firmware/src/slave_stack**. Let's make use of those source files and merge these files to the **framework/ethercat/apps/ethercat_counter_foe_app/firmware/src/slave_stack** demo.

1. Copy the sample application files from **../h3/ethercat/apps/ethercat_counter_foe_app/firmware/src**.

    The files are **sample_app.c**, **sample_app.h** and **sample_appObjects.h** to be used for the newly created demo to run the EtherCAT application successfully.
    ![Microchip Technology](images/ethercat_sample_App.png)
    These are the above files which are already shared with EtherCAT **ethercat_counter_foe_app**  demo release.

### IV. Build the Application
1. Open the project **Properties** by Right Clicking on the project name (ethercat_counter_foe_app).
2. Ensure that the **XC32** Compiler Toolchain is selected and also update the **Connected Hardware Tool** to **ICD4** or **PICkit 3**. After proper selection, press **Apply** button and then press **OK** button.
    ![Microchip Technology](images/project_propoties_config.png)
3. Build the application by clicking on the **Build Main Project**.
    ![Microchip Technology](images/build_main_project.png)
4.  Verify the build results. Make sure that the build is successful.
    ![Microchip Technology](images/verify_build_process.png)

### V. Program the Application
Now, the project is ready to be programmed on the hardware board. Refer to the hardware user-guide to see the different programming options supported.
The EVB_LAN925x_SAMD51 board can be programmed using the **ICD4** or **PICkit 3** or **Atmel ICE**.

1. Connect a micro-USB cable from computer to the **DEBUG USB** port on the board.

2. Also connect ICD4 programmer to the computer

3. Program the application by clicking on the **Make and Program Device Main Project**  or the **Run Main Project**
    ![Microchip Technology](images/run_main_project.png)
4. Successful Programming
    ![Microchip Technology](images/successful_programming.png)

## **Running the demo application**

### I. TwinCAT Master and LAN925x communication

1. Copy the  newly generated **SAMD51_EtherCAT_Slave.xml** file from **SSC Tool** or from the exiting **ethercat\apps\ethercat_counter_foe_app\firmware\src\slave_stack** to the directory path: **TwinCAT\3.1\Config\Io\EtherCAT** for TwinCAT 3.1

2. In TwinCAT XAE, create New Project **(File=>New=>Project)**. In the New Project Window, select the TwinCAT Projects and then click OK
    ![Application_Execute](images/twincat_new_project.png)

3. Connect Port zero of the device to the master using a RJ45 Ethernet cable, and then power up the board. The Link/Act LED should be ON at Port zero when the cable is present. If the Link/Act LED is not ON, it indicates there is an issue with the connection or cable.

4. Expand the IO in the project window and right click on Devices. Select Scan.
    ![Application_Execute](images/twincat_scan_new_devices.png)

5. Click OK  if the TwinCAT network interface is selected  and continue scanning as shown in the below image.
    ![Application_Execute](images/scanned_twincat_network_interface.png)

6. Click OK to continue scanning  and Click Yes to choose to scan for boxes.
    ![Application_Execute](images/device_confirmation_box.png)

7. **EEPROM Programming** After a successful scan, click on Device 2 (EtherCAT) in the solution explorer window of the TwinCAT tool  and Click Online in the TwinCAT project window. Once this is done, highlight the Device, and it should read OP.
    ![Application_Execute](images/twincat_eeprom_update.png)

8. **Input Trigger configuration** - From I/O level on the Solution Explorer (left window), go to **Devices=>Device # (EtherCAT)=>Box 1 (SAMD51 EtherCAT Slave)=>Outputs** process data **mapping=>Trigger**.

9. In the top center window, select Online tab. Click Write and then enter **1** in Decimal: field and click OK.
    ![Application_Execute](images/twincat_start_trigger.png)

10. **Output Counter Observation** - From I/O level on the Solution Explorer (left window), go to Devices=>Device # (EtherCAT)=>Box 1 (SAMD51 EtherCAT Slave)=>Inputs process data mapping=>Counter.

11.	In the top center window, select Online tab. The counter should be incrementing.
    ![Application_Execute](images/twincat_output_counter.png)

12. **FoE (File over EtherCAT) Test Update** - Click on Box1, Select "Online" tab.
    Before FoE test **Curent state** and **Requested state** should be in **OP** mode.
    ![Application_Execute](images/before_foe.png)

13. For file download, change the mode from INIT to BOOT mode.
    ![Application_Execute](images/init_to_boot_mode.png)

14. After clicking **Download** button , select **BIN** file that need to be downloaded and configure the **Password** as per the **EtherCAT component password** configruation.
    ![Application_Execute](images/download_bin_file_using_foe.png)
    One can find the sample **BIN** files in **<harmony-repo>/ethercat/apps/ethercat_counter_foe_app/firmware/src/FoE_Hex_imagefiles** which can be used for the FoE verification.

    **NOTE** - One can generate **BIN** file from the generated EtheCAT **HEX** image after configuring the **Project Properties->Conf:->Building->Execute This Line After Build** ${MP_CC_DIR}/xc32-objcopy" -I ihex -O binary "${DISTDIR}/${PROJECTNAME}.${IMAGE_TYPE}.hex" "${DISTDIR}/${PROJECTNAME}.${IMAGE_TYPE}.bin
    ![Application_Execute](images/HextoBinFileConversion.png)

15. To figure out the download process, please find the below picture-
    ![Application_Execute](images/download_bin_file_is_is_process.png)

16. After successful download, change the state from BOOT to INIT mode. This helps the application switch the bank from BANK B to BANK A and the newly downloaded firmware  will be booted from BANK A. The new application starts running from flash location 0x0.
    ![Application_Execute](images/after_file_download_boot_to_init_mode.png)

You have successfully created and tested your first EtherCAT Application

## **References**
1. [MPLAB® Harmony Configurator (MHC) User’s Guide](https://www.microchip.com/mplab/mplab-harmony)

2. [Create your first peripheral library project](https://github.com/Microchip-MPLAB-Harmony/csp/wiki/Create-your-first-peripheral-library-project)

3. [MPLAB® X IDE User’s Guide](https://www.microchip.com/mplab/mplab-x-ide) see Documentation section at bottom of the page.
    * [User’s Guide direct download](http://ww1.microchip.com/downloads/en/DeviceDoc/50002027D.pdf)

4. [MPLAB Harmony 3 Wiki](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki)

5. [MHC User’s Guide Wiki](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)

6. [Content Manager Help](https://microchip-mplab-harmony.github.io/contentmanager/wiki)
