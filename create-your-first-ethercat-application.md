# Creating Your First EtherCAT Application

## Introduction
This tutorial is a getting-started guide to creating a MPLAB® Harmony 3 based EtherCAT application project. The tutorial implements a simple EtherCAT application on a **EVB_LAN9252_SAMD51** microcontroller development board. It will guide you through the steps required to create a new EtherCAT application using MPLAB® Harmony 3 modules.

The tutorial contains the following sections:
* MPLAB® Harmony Software Setup
* Hardware Tools Setup
* TwinCAT Initial Setup/Control PC Ethernet Interface Setup
* MPLAB® Harmony Repository Download
* Slave Stack Code Generation
* Creating a New EtherCAT Project
* Running the demo application

**Note** : This getting-started guide demonstrates the creation of a EtherCAT demo on the **EVB_LAN9252_SAMD51** board. These steps can be also be implemented on other development boards after implementing device/board specific configuration changes.

**Note**: The MPLAB® Harmony EtherCAT repository contains a EtherCAT FoE application production hex image in the **<Harmony Repo>/ethercat/apps/ethercat_counter_foe_app/firmware/production/sam_d51_lan9252_counter_foe_v3_0.hex**. This application can be programmed directly onto the board to validate the EtherCAT functionality without any source code. Browse to the Running the demo application section for instructions on executing the demo application.

## **MPLAB® Harmony Software Setup**
The following MPLAB® software components are a prerequisite for the rest of the steps in this tutorial. Please follow the download and installation instructions available at below links.
* [MPLAB® X Integrated Development Environment](https://www.microchip.com/mplab/mplab-x-ide)
* [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers)
* [MPLAB® Harmony Configurator](https://github.com/Microchip-MPLAB-Harmony/)

## **Hardware Setup**
 The following tools can be used to program and debug the application on the target hardware.
 * [MPLAB® ICD4]( https://www.microchip.com/DevelopmentTools/ProductDetails/DV164045) + ICD4/PICKIT 4 Target Adapter Board using JTAG interface.

The following development boards can be used to develop EtherCAT applications for the respective device family. The instructions in this guide are applicable to any of these development boards. Hardware settings are board dependent and may vary between boards.

 * [SAMD51 LAN9252 EVB ( correct web link need to be added )](https://www.microchip.com/developmenttools/ProductDetails/EVB_LAN9252_SAMD51)

## **TwinCAT Initial Setup/Control PC Ethernet Interface Setup**
1.	On the management PC, download and Install on the TwinCAT 3 Engineering Full Setup at https://www.beckhoff.com/english.asp?download/tc3-download-xae.htm
2. 	Select the latest TwinCAT 3.1 Version and click on the link. Note the dialog box shows the TwinCAT tool that will be installed **TC31-Full-Setup.3.1.XXXX.XX** and click on "Start Download". Follow instructions to download.
3. 	After download and installation, check for TwinCAT XAE (VS XXXX) application in the Windows Search bar. This verifies that the installation was successful.
4.	In the Windows Search bar, type “TwinCAT XAE”. See screen capture below. Click on TwinCAT XAE to open the TwinCAT XAE application.

    ![TwinCAT manager](images/twincat_manager_startup.png)

5. Go to TwinCAT->Show Real Time Ethernet Compatible Devices.

    ![TwinCAT manager](images/twincat_manager_interface_compartibility.png)

6. Select the Network adapter and install the TwinCAT driver.

    ![TwinCAT manager](images/select_network_adapter.png)

7. Upon successful installation of the TwinCAT driver, the network adapter will be moved to Installed and ready to use devices section as shown in the following figure.

    ![TwinCAT manager](images/eth_adapter_ready_to_use.png)

8. To setup the selected Ethernet interface, in Windows Search toolbar, type “Settings” and select the Settings App.

    ![TwinCAT manager](images/windows_settings_app.png)

9. On the Settings App, click on Network and Internet

    ![TwinCAT manager](images/windows_settings_network_adapter.png)

10. In the Network and Internet window, click **Change adapter options**

    ![TwinCAT manager](images/windows_settings_network_adapter_2.png)

11. All the available Network Adaptor will now displayed. Identify the Network Adaptor that was installed in step 6. Right-Click on this adaptor and select Properties.

    ![TwinCAT manager](images/windows_settings_network_adapter_3.png)

12. In the Local Area Connection Properties, enable the TwinCAT Ethernet Protocol option and click on the OK button.

    ![TwinCAT manager](images/local_network_adapter_setting.png)

## **MPLAB® Harmony Repositories Installation**

There are two options available for downloading/installing the MPLAB® Harmony Software Repositories from github & gitee.

The required repositories can be cloned from the github (or gitee) by using a local git client (such git bash). The MPLAB® Harmony Repositories are available at the following links:

 <https://github.com/Microchip-MPLAB-Harmony/>

 <https://gitee.com/Microchip-MPLAB-Harmony/>

The csp, dev_packs, mhc and ethercat repositories should be cloned. The repositories can also be cloned (downloaded) or previously downloaded repositories can be updated by using the MPLAB® Harmony 3 Content Manager. The following sections provide details on using the MPLAB® Harmony 3 Content Manager to download the repositories.

### I. Plugin Installation

The MPLAB® Harmony 3 Content Manager is a part of the MPLAB® Harmony Configurator (MHC). The MHC is available as a plugin extension to the MPLAB® X IDE and as a standalone Java application for use with other tool suites. The MHC is not automatically installed with MPLAB® X IDE. You will need to take additional steps to download and install it through Microchip Plugins Update Center:

1. Open the MPLAB® X IDE and from the top-level menu, select to Tools > Plugins.

    ![MPLAB® X Plugin Installation](images/mplabx_plugin.png)

2. In the Plugins window, select the Available Plugins tab.
3. Select MPLAB® Harmony Configurator 3 from the list of available plugins and click the Install button. The Plugin Installer opens.
4. Click Next and review the License Agreement.
5. Click Install when you are ready for the Plugin Installer to begin downloading the MHC plugin. When the MHC plugin download is complete, MPLAB® X IDE will ask to be restarted.

    ![MPLAB® X Harmony3 Configurator Plugin Install](images/MplabHarmony3_install.png)

6. Select Restart Now and click Finish. Upon restart, the plugin is installed.
7. In the MPLAB® X IDE main menu, click on **Tools > Embedded > MPLAB® Harmony 3 Content Manager** to start the Harmony 3 Content Manager.

    ![Launch Content Manager](images/figure_1.2.png)

### II. Downloading Harmony Packages

* After launching the MPLAB® Harmony Content Manager, specify the path to the local folder where the Harmony 3 repositories should be downloaded. Next specify the link  to source git repository server to be used. The following options are available:

    * *Server1:*  <https://github.com/Microchip-MPLAB-Harmony/>

    * *Server2:* <https://gitee.com/Microchip-MPLAB-Harmony/>

    ![Framework Installation Path](images/figure_1.3.png)

* From the MPLAB® Harmony Content Manager, select the following packages: csp, dev_packs, ethercat and mhc, either from **Local Packages** ( if this is not a first time install) or from the **Remote Packages** and update all four packages.

* **Local Package**

    ![Local Package Selection](images/local_packages.png)

* **Remote Packages**

    ![Remote Packages selection](images/remote_package.png)

* Remote Package Download Process

    ![Figure 1-8. Remote Package download process](images/remote_package_download_1.png)

* When the repositories are downloaded successfully, this will show up in the Local packages section.

    ![Figure 1-9. Remote Package download completed](images/remote_packages_download_completed.png)

## **Slave Stack Code Generation**

1.	Download the Slave Stack Code (SCC) Tool from EtherCAT.org website. An EtherCAT membership is necessary to download the code. The following link can be used to download the tool.

    [EtherCAT Slave Stack Code (SSC) v5.12](https://www.ethercat.org/en/downloads/downloads_01DCC32A10294F2EA866F7E46FB0285F.htm)

2.	Install the SSC Tool on the control/management PC
3.	Open the SSC Tool and navigate to File => New to create a New Project
4.	Select Custom and then click Import

    ![SSC Tool](images/ssc_import_configuration_file.png)

5.	Import “Microchip-SAMD51-LAN925x-SSC_Config.xml” configuration file from **< Harmony Directory >/ethercat/apps/ethercat_counter_foe_app/firmware/src/slave_stack**. After importing this configuration file, the **Microchip - EtherCAT Slave Controller < Microchip >**  will appear in the custom field.

    ![SSC Tool](images/Custom_SSCFile_selected.png)

    Select this and click OK. Click Yes to the next two prompts

    ![SSC Tool](images/ssc_import_configuration_file_2.png)

6.	The driver **drv_lan9252.c** is required for this configuration and to select file , Click **yes**. In the SSC tool navigate to the **< Harmony Directory >/ethercat/apps/ethercat_counter_foe_app/firmware/src/config/sam_d51_lan9252_evb/driver/lan9252** directory to point to the **drv_lan9252.c** file and click Open. This will load the code.

    ![SSC Tool](images/drv_lan9252_selection.png)

7.	Click on **Tools=>Application=>Import**  and select **sample_app.xlsx** application file from the path **< Harmony Directory >/ethercat/apps/ethercat_counter_foe_app/firmware/src/slave_stack** . Click OK to the next prompt

    ![SSC Tool](images/ssc_import_configuration_file_3.png)

8.	Click on **Tools=>Create New Slave Files**. When prompted to save the project, save the project in the directory provided with name **SAMD51_EtherCAT_Slave.esp**.
    *  Click the Project drop-down menu in the tool bar and select Create New Slave Files. The pop-up windows open the newly slave file project ( SAMD51_EtherCAT_Slave.esp ),

        ![SSC Tool](images/ssc_import_configuration_file_4.png)

    * Click the Start button to create a new project file, **Src** folder, and **ESI** file (Slave Information file) in the desired directory path.

    * A pop-up window will indicate that the files have been successfully created. Click OK to continue.

    * Along with generated new slave files, ESI file (.xml file) also will be generated. This ESI file will have information about new Vendor ID and object configuration. This ESI file will be used by the **TwinCAT Manager** and is used to be programmed using "EEPROM Programming".

    **NOTE** - **EEPROM Programming** is described in **Running the demo application** section

9. Browse to the directory where the new files were created, as shown in the example:
    * Src (Folder): This folder contains the Beckhoff Slave Stack code.
    * SAMD51_EtherCAT_Slave (ESP): This is the SSC Tool project file.
    * SAMD51_EtherCAT_Slave (XML): This is the EtherCAT® slave information file that must be used as an input to the EtherCAT master tool to configure EtherCAT® slave controllers.

10. The generated sample_app.c , does not have the counter, trigger configuration details and FoE read/write operations. So, the present **sample_app.c, sample_app.h, sample_appObject.h** can be updated from the location **< Harmony Directory >/ethercat/apps/ethercat_counter_foe_app/firmware/src/slave_stack**.



## **Creating a New ETherCAT Project**

Creating an EtherCAT project using MPLAB® Harmony involves the following steps.

* MHC Configuration
* Code Generation
* Application Coding
* SSC Sample Application Coding
* Building the Application
* Programming the Application

### I. MHC Configuration

1. Open the **MPLAB® X IDE**.
2. Create a New Project by clicking the New Project icon ![Microchip Technology](images/01_btn_new_project.png) or by selecting **File > New Project**.

3. In the New Project window select **32-Bit MPLAB® Harmony 3 Project** and click **Next**

    ![Microchip Technology](images/02_new_project_step1.png)

    **Note:** The MPLAB® Harmony 3 Project will not be displayed if the MPLAB® Harmony 3 Configurator plug-in is not installed. It has to be installed before continuing with the next steps.

4. In the **Framework Path**, enter the path of the folder that contains the downloaded MPLAB® Harmony 3 repositories.

    ![Microchip Technology](images/03_new_project_h3_location.png)

5. In the Project Setting dialog window, fill in or select the information needed as follows:
    * **Location**: First, create a "ethercat_counter_foe_app" folder in the location of your choice (for example, create the application project inside the 'h3\ethercat\apps' folder). Then enter the path in this field.
    * **Folder**: Project Folder name. For example, **samd51_lan9252_evb**.
    * **Name**: Project Name i.e. **ethercat_counter_foe_app**.
    * **Path**: Selecting the above fields auto populates the **Path**.

    ![Microchip Technology](images/04_new_project_h3_name_folder.png)

    * Click **Next**.

6. In the Configuration Settings dialog window, fill in or select the information needed as follows:
     * **Name**: Configuration Name. For example, **samd51_lan9252_evb**.
     * **Target Device**: ATSAMD51J19A ( This is for EVB_LAN9252_SAMD51 Hardware board)

    ![Microchip Technology](images/05_new_project_device_select.png)

    * Click **Finish**.

7. If this is the first time that a Harmony 3 project is being created, a "Window Manager Selection Dialog" window will appear. Select "Standalone" or "Native" depending upon preference. The "Standalone" option opens MHC in a separate window. The "Native" option opens MHC as a window within MPLAB® X IDE.

   ![Microchip Technology](images/06_new_project_step5.png)

8. Click **Launch** in Configuration Database Setup dialog box. This will then launch MHC plugin.  

    ![Microchip Technology](images/configuration_database_setup_launch.png)

9. The different part of MHC plugin, after launch, are shown below. They are,
    * **Available Components**
    * **Active Components**
    * **Project Graph**
    * **Configuration Options**
    * **Console Window**  

    ![Microchip Technology](images/default_mhc_project_graph.png)

    **[NOTE]** - MHC can be launched from **Tools -> Embedded -> MPLAB® Harmony 3 Configurator**.
10. Required components can be added to project from the **Available Components**. In the **Available Components** window, navigate to  **Libraries -> EtherCAT** and double click on **EtherCAT Stack**.

    ![Microchip Technology](images/ethercat_component_selection.png)

    The project graph window will now show that the EtherCAT component has been added to the project. The diamond-shaped buttons on the component indicate unsatisfied mandatory dependencies.

    ![Microchip Technology](images/project_graph_ethercat_component.png)

11. Add the **LAN 9252** driver to satisfy the **EtherCAT Unsatisfied Direct Dependency**. To find the satisfier, right click on Yellow button on the EtherCAT component and select LAN 9252 as shown in the figure below.

    ![Microchip Technology](images/lan9252_component_selection.png)

    LAN9252 component is now added to the project graph.

    ![Microchip Technology](images/lan9252_component_selection_1.png)

12. Add **QSPI** SPI and **TC0** timer to **LAN 9252** unsatisfied Direct Dependencies

    ![Microchip Technology](images/QSPI_and_TC0_selection.png)

    * As per the EVB_LAN9252_SAMD51 Hardware board configuration, the **QSPI** peripheral is selected. User can also select **SERCOM** as per the hardware configuration.
    * In the MHC **Configuration Options**, select the QSPI **Baudrate** as **15MHz** and **Data Length** as **8-bits transfer**. While updating these options, ensure to press enter for the option changes to be accepted.

      ![Microchip Technology](images/QSPI_baudrate_bit_configuration.png)

    * The default Clock configuration is considered for TC0 timer.

      ![Microchip Technology](images/clock_configuration_gclk1.png)

    * TC0 timer interrupt is expected at **1 milliseconds** and this time is expected for SYNC0 and SYNC1 EtherCAT external interrupt handler processing. To generate 1 milliseconds timer period, the correct selection of **Counter Mode** and **Select Prescaler** are required. By default **GCLK_TC** points to the **GCLK Generator1** of the **Clock Configurator**, the 60MHz is the output clock frequency generated from **GCLK Generator1** and the 1 milliseconds of **Timer Period** is expected with this timer resolution **16.666nS**. The **counter mode** can be either 16-bit mode or 32-bit mode.

      ![Microchip Technology](images/TC0_timer_configuration_1ms.png)

    **NOTE** - For 120MHz output clock frequency for **GCLK Generator1** from **Clock Configurator** and this will help to generate 1 milliseconds, The **counter mode** is set to 32-bit mode.


13. The LAN9252 driver interrupt lines(IRQ, SYNC0 and SYNC1) can be interfaced to the ATSAMD51 microcontroller via the ATSAMD51 External Interrupt Controller (EIC) peripheral. Add the EIC peripheral to the project by selecting this from the **Available Components** window.

    ![Microchip Technology](images/EIC_peripheral_selection.png)

14. Click on the EtherCAT Stack in the Project Graph window. In the Configuration window,   
    * Specify the **Slave Stack source directory path** to point to the folder that contains the files generated by the SSC tool.
    * In this tutorial, a File over Ethercat feature will be demonstrated. Select the **FoE** option.

    ![Microchip Technology](images/ethercat_slave_object_configuration.png)

15. Click on **LAN9252** component from the project graph and configure the objects from the configuration  options.
    * **EtherCAT Interrupt Priority Level** :- This is the range, equal to or more than this value, all the interrupts will be disabled during EtherCAT interrupt handler in process.
    * Following table maps EtherCAT interrupt name with respective peripheral channel selection. **EIC interrupt handler and the SPI ship select Configuration for EVB_LAN9252_SAMD51**

        | Interrupt  Name   |   EIC Channel  |    
        |-------------------|:--------------:|
        | SYNC0  Interrupt  |  EIC_EXTINT0   |
        | SYNC1  Interrupt  |  EIC_EXTINT1   |
        | IRQ    Interrupt  |  EIC_EXTINT7   |

        | Other Usage       |   Port Pin     |
        |:-----------------:|:--------------:|
        | SPI Chip Select   |  PORT RB11     |

    **NOTE** - As per the Microcontroller and LAN9252 interrupt support,  EIC/GPIO/PIO pins can be selected for External event registration and event handler processing.

    ![Microchip Technology](images/lan925x_configuration_option.png)

16. **EIC peripheral configuration** -
    Click on EIC in the Project Graph. In the Configuration Window, enable all interrupts. Select falling edge detection and clock synchronous operation.

    ![Microchip Technology](images/eic_interrupt_enable.png)

17. Go to MHC on the menu bar and select Tools=>Pin configuration. Update the pin settings as shown in the table below:
 	* **QSPI PIN Configuration for EVB_LAN9252_SAMD51**

        | QSPI Custom Name  |   Function       | PORT PIN ID  |
        |:-----------------:|:----------------:|:------------:|
        | QSPI_MOSI         |  QSPI_DATA0      |    PA08      |
        | QSPI_MISO         |  QSPI_DATA1      |    PA09      |
        | QSPI_SCK          |  QSPI_SCK        |    PB10      |
        | SPI_CS            |   GPIO           |    PB11      |

    * **PIN Configuration for EtherCAT External Interrupt Pins for EVB_LAN9252_SAMD51**

        | EIC Custom Name |   EIC Channel  |    Port Pin    |
        |-----------------|:--------------:|:--------------:|
        | EIC_EXTINT0     |  EIC_EXTINT0   |   PORT  PB16   |
        | EIC_EXTINT1     |  EIC_EXTINT1   |   PORT  PB17   |
        | EIC_EXTINT7     |  EIC_EXTINT7   |   PORT  PB23   |

        ![Microchip Technology](images/required_pin_configuration.png)

18. Open **NVIC configuration** window from MHC→Tools. Set the QSPI Interrupt Priority Level to 2.

    ![Microchip Technology](images/nvic_QSPI_priority_change.png)

19. The application will use the default clock options. No changes are required in clock settings.

### II. Code Generation

With the required components added and configured in the project, the project code can now be generated.

1. Generate the code by clicking the **Generate Code** button (marked in red).

    ![Microchip Technology](images/ethercat_demo_project_generation_1.png)

2.  Click the **Save** button to save the generated configuration.

    ![Microchip Technology](images/ethercat_demo_project_generation_2.png)

3. Select the **Merge Strategy** as **USER ALL**. Refer to the MHC documentation for different merge strategy options. Then Click **Generate** button

    ![Microchip Technology](images/ethercat_demo_project_generation_3.png)

4. MHC will generate the code.

    ![Microchip Technology](images/ethercat_demo_project_generation_4.png)

5. Verify successful code generation by checking the **Project Explorer** tab in MPLAB® X IDE.

    ![Microchip Technology](images/ethercat_demo_project_generation_5.png)

### III. Application Coding

At this point, the project will contain the MPLAB® Harmony components required for an EtherCAT application. The EtherCAT application files can now be added to the project.

The MPLAB® Harmony EtherCAT repository contains an EtherCAT demo application. The source files for which are available in **Harmony_Repo_Path/h3/ethercat/apps/ethercat_counter_foe_app/firmware/src**. This tutorial uses these already available source files to implement the application. Optionally, these application files can be created from scratch.
1. Copy the application files from **../h3/ethercat/apps/ethercat_counter_foe_app/firmware/src**.

    Copy the **app.c**, **app.h**, **main.c** and **ethercat_foe.ld** files. The **ethercat_foe.ld** - is an updated linker file which is used for FoE demonstration. **ROM_LENGTH** of the linker file is modified to 0x40000 for ATSAMD51J19A. The memory mapped for Bank A is from 0x00000 to 0x3FFFF and the memory mapped for Bank B is from 0x40000 to 0x7FFFF.

    ![Microchip Technology](images/ethercat_application_modfication_1.png)

2. Paste the copied files in **../h3/framework/ethercat/apps/ethercat_counter_foe_app/firmware/src**. This is the newly created project.

    ![Microchip Technology](images/update_application_files_1.png)

3. In MPLAB® X IDE, add these files to the respective **Header Files** and **Source Files** of the MPLAB® X IDE "ethercat_counter_foe_app" project.

    ![Microchip Technology](images/addExisting_application_files.png)

4. Add **ethercat_foe.ld** linker file to the MPLAB® X project

    ![Microchip Technology](images/addExisting_linker_files.png)

### IV. SSC Sample application Coding
The MPLAB® Harmony EtherCAT repository already contains  EtherCAT Sample application files. This tutorial uses these files. These are available at **Harmony_Repo_Path/h3/ethercat/apps/ethercat_counter_foe_app/firmware/src/slave_stack**.

1. Copy the sample application files from **../h3/ethercat/apps/ethercat_counter_foe_app/firmware/src**.

    Copy **sample_app.c**, **sample_app.h** and **sample_appObjects.h** files.

    ![Microchip Technology](images/ethercat_sample_app.png)

    These are the above files which are already shared with EtherCAT **ethercat_counter_foe_app**  demo release.

### V. Build the Application
1. Right Click on the Project in the MPLAB® X IDE Project explorer window and select the **Properties** option.
2. Verify the **XC32** Compiler Toolchain version and set the **Connected Hardware Tool** to **ICD4** or **PICkit 3**. Press **Apply** button and then press **OK** button.

    ![Microchip Technology](images/project_propoties_config.png)

3. Build the application by clicking on the **Build Main Project**.

    ![Microchip Technology](images/build_main_project.png)

4.  Verify the build results for successful build.

    ![Microchip Technology](images/verify_build_process.png)

### VI. Program the Application
Now, the project is ready to be programmed on the hardware board. Refer to the hardware user-guide to see the different programming options supported.
The EVB_LAN9252_SAMD51 board can be programmed using the **ICD4** or **PICkit 3** or **Atmel ICE**.

1. Connect a micro-USB cable from computer to the **DEBUG USB** port to power the board.

2. Connect the ICD4 programmer to the computer.

3. Program the application by clicking on the **Make and Program Device Main Project**  or the **Run Main Project**

    ![Microchip Technology](images/run_main_project.png)

4. Verify that the programming operation was successful.

    ![Microchip Technology](images/successful_programming.png)

## **Running the demo application**

### I. TwinCAT Master and LAN9252 communication

1. Copy the  newly generated **SAMD51_EtherCAT_Slave.xml** file from **< harmony-repo >/ethercat/slave_stack** directory to the **TwinCAT\3.1\Config\Io\EtherCAT** directory.

2. In TwinCAT XAE, create a New Project **(File=>New=>Project)**. In the New Project Window, select the TwinCAT Projects option and then click OK

    ![Application_Execute](images/twincat_new_project.png)

3. Connect Port zero of the device to the EtherCAT master using a RJ45 Ethernet cable, and then power up the board. The Link/Act LED should be ON at Port zero when the cable is connected. If the Link/Act LED is not ON, this indicates that there is an issue with the connection or the cable.

4. Expand the IO option in the TwinCAT XAE project window and right click on Devices. Select Scan.

   ![Application_Execute](images/twincat_scan_new_devices.png)

5. Click OK  if the TwinCAT network interface is selected  and continue scanning as shown in the below image.

    ![Application_Execute](images/scanned_twincat_network_interface.png)

6. Click OK to continue scanning  and Click Yes in the Scan for boxes prompt.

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

14. After clicking **Download** button , select **BIN** file that need to be downloaded and configure the **Password** as per the **EtherCAT component password** configuration.

    ![Application_Execute](images/download_bin_file_using_foe.png)

    One can find the sample **BIN** files in **<harmony-repo>/ethercat/apps/ethercat_counter_foe_app/firmware/src/FoE_Hex_imagefiles** which can be used for the FoE verification.

     **NOTE** - One can generate **BIN** file from the generated EtheCAT **HEX** image after configuring the **Project Properties->Conf:->Building->Execute This Line After Build** ${MP_CC_DIR}/xc32-objcopy" -I ihex -O binary "${DISTDIR}/${PROJECTNAME}.${IMAGE_TYPE}.hex" "${DISTDIR}/${PROJECTNAME}.${IMAGE_TYPE}.bin


    ![Application_Execute](images/HextoBinFileConversion.png)

15. The download process can be tracked as shown in the figure below-

    ![Application_Execute](images/download_bin_file_is_is_process.png)

16. After successful download, change the state from BOOT to INIT mode. This helps the application switch the bank from BANK B to BANK A and the newly downloaded firmware  will be executed from BANK A. The new application starts running from flash location 0x0.

    ![Application_Execute](images/after_file_download_boot_to_init_mode.png)

You have successfully created and tested your first EtherCAT Application

## **References**
1. [MPLAB® Harmony Configurator (MHC) User’s Guide](https://www.microchip.com/mplab/mplab-harmony)

2. [Create your first peripheral library project](https://github.com/Microchip-MPLAB-Harmony/csp/wiki/Create-your-first-peripheral-library-project)

3. [MPLAB® X IDE User’s Guide](https://www.microchip.com/mplab/mplab-x-ide) see Documentation section at bottom of the page.
    * [User’s Guide direct download](http://ww1.microchip.com/downloads/en/DeviceDoc/50002027D.pdf)

4. [MPLAB® Harmony 3 Wiki](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki)

5. [MHC User’s Guide Wiki](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)

6. [Content Manager Help](https://microchip-mplab-harmony.github.io/contentmanager/wiki)
