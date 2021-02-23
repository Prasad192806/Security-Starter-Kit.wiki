# Quick Start of Security Starter Kit with STM32MP1 and OPTIGA™ TPM 2.0

<h1 id=link1>Introduction</h1>

<img align="right" src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg" width="500" height="300" >
This page will provide AWS IoT Greengrass Demo running on the Avenger96 using the Infineon OPTIGA™ TPM 2.0 (Infineon SLB9670 or SLM9670). This demo showcases the security features and functionality of provisioning, authentication, and secure communication between the STM32MP157 and the Cloud via WiFi with AWS IoT Greengrass.

## Prerequisite

Below is the list of hardware and software needed to enable demonstration of the AWS IoT Greengrass and OPTIGA™ TPM 2.0 security,

* Security Starter Kit Setup will require following
   * Arrow 96boards Avenger96 SBC (with the STM32MP157CAC MPU installed)
   * Arrow 96boards Tresor Mezzanine card (with the OPTIGA™ TPM 2.0 installed)
   * SD card – 16GB
   * MicroUSB debug cable
   * Autec [WM24P6-12-A-QL](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables) Power Supply
* Linux PC with Minicom OR Windows PC with Putty
* Internet connectivity (Wi-Fi/Ethernet) of Board and Host PC should be on the same Network.

## Scope of Detailed Design

The integration of AWS IoT Greengrass with STM32MP157 & OPTIGA™ TPM 2.0 to provide a secure, hardware-based gateway/edge computing device. This integration ensures the use of a private key to establish device identity, which is securely stored in tamper-proof hardware devices, which prevents the device from being compromised, impersonated, and other malicious activities.

<p align="center"><img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg" ></p>

# Installation Steps

## Hardware Setup

The STM32MP1 board is shipped from the factory, pre-configured with the proper S3 Dip Switch settings, and the SD card pre-installed. If this is not a new board out of the box, please confirm the proper hardware setup in the [Developer_Guide_STM32MP1_SSK.docx](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#images) Section for the Hardware Setup details.  
[https://www.arrow.com/en/products/stm32mp157-ssk/arrow-development-tools](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables)

   * Connect the power supply and connect MicroUSB cable to HOST PC as shown below:  
   The mezzanine will be mounted on top of the Avenger96 board as shown below. When the Avenger96 board is powered-up, the Power LED on the OPTIGA™ TPM2.0 board turns on, indicating that the board is correctly connected.

<p align="center"><img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg" ></p>

## Software Setup

### AWS Account creation and Arrow Cloud Connect tool configuration

The items mentioned below are specific to enabling AWS Cloud Services with the Security Starter Kit and only need to be completed once. The output from these configuration steps can be reused to connect other Security Starter Kits to AWS Cloud Services. **These steps must be completed prior to running the included demo.**

1. It is presumed that the user has an AWS Management Console account needed to complete the steps listed below. Otherwise, you will need to create an account; https://aws.amazon.com/console/

2. Amazon Elastic Compute Cloud (Amazon EC2) is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web-scale cloud computing easier for developers.

The user will need to configure a unique EC2 instance, which will provide a unique URL and login credentials (tied to your AWS account for the Arrow Cloud Connect Tool).

   The EC2 configuration instructions are outlined in the **Security Starter Kit Cloud Connect Installation & Setup Guide.docx;**  
   [https://www.arrow.com/en/products/stm32wb55-ssk/arrow-development-tools](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables)

### Software Setup on Linux Host PC (For Linux Users)

1. Install console application **Minicom** on Linux PC

2. On Linux PC, open Minicom in the Linux PC. (For debugging purpose)  
   `<pre><b>Linux_PC:~$</b> sudo minicom -s</pre>`

3. Set baud rate and other settings as per below  
   a. Baud rate 115200  
   b. Parity none  
   c. Hardware flow control/software flow control none  
   d. Serial device /dev/ttyUSB0  
   e. **save the setup as DFL**

4. After the Avenger96 board boots up, it will display below the login console on the minicom terminal on Linux PC.

5. Username for the board is “root” without any password (if asked for)

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">


### Software Setup on Windows Host PC (For Windows Users)

1. Install console application Putty on Windows Host PC

2. Open the Host PC Device Manager and make note of the COM port assigned for the USB connection, as shown below

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

3. Open the Putty application and set the parameters as shown below.  
   **Note:** Set the COM port using the one assigned by the Device Manager in step #2.

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

## Wi-Fi Setup Avenger96 Board

1. To connect with the Wi-Fi access point, execute the below command from the minicom terminal (Linux Host) or Putty (Windows Host) console application.

   1. Once the terminal window open’s, if you don’t see a command line, then hit enter.  
   `**root@stm32mp1-av96:~# .**/SSK_Suit_Configuration/wifi_avg.sh`

   **Note:** Enter Wi-Fi SSID and Password in the minicom or Putty (Windows Host) console.

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

2. Verify the IP address using the below command to ensure that the Host PC and Avenger96 board are in the same network. This is needed in the next steps for copying the data.  
   `**root@stm32mp1-av96:~#** ifconfig wlan0`

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

### File Sharing Setup between Host PC and Avenger96 Board

1. **For Linux Host PC**

   1. File sharing between Linux Host PC and Avenger96 board can be performed using Secure Shell Transfer Protocol i.e. SCP shown in the below example.  
   `**Linux_Host@dell:~$** scp root@<Avg96_IPAddr>:`

   **Note:** The <Avg96_IPAddr> required in the command line, is as shown next to “inet addr” in the screen above. Please note Username (root) Password (root) and IP

2. **For Windows Host PC**

   1. File sharing between Windows Host PC and AI_ML board can be performed using the Winscp tool.  
      **Note:** The Winscp tool can be downloaded from the link: https://winscp.net/eng/download.php1

   2. Double-click on the Winscp icon to start the application.

   3. Please enter the board’s IP address (“inet addr” notated in yellow above), Username (root), and Password (root-optional) and press “Login” to connect with the Avenger96 Board.

      <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

   4. Once the user is connected to the board, the files can be transferred using the drag-and-drop feature from the left to the right pane.

      <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

## CA Registration on SSK Cloud Connect

Open the SSK Cloud connect tool using the newly created URL and login credentials for the SSK Cloud Connect EC2 instance, as outlined in section [AWS Account creation and Arrow Cloud Connect tool configuration](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables);

1. Login to the SSK Cloud Connect Provided with your AWS Active Credentials.

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

2. Register Intermediate ROOTCA with AWS Account

   1. User will need AWS Account registration code. To do so, collect from the SSK Cloud Connect >> Option >> Settings >> Registration code.

      <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

   2. Run the Generate_Verification_Cert.sh script.  
   'root@stm32mp1-av96:~# ./SSK_AWS_Demo/Generate_Verification_Cert.sh'

   3. Script will ask for registration code, please copy the registration code from SSK cloud connect and paste, as shown below:

      <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

   4. Copy “/IoT Greengrass/certs/rootCA.pem” and “/IoT Greengrass/certs/verificationCert.crt” from Avenger96 board to Linux PC or use winscp for Windows Host mentioned in section [Wi-Fi Setup Avenger96 Board](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables)

      **Linux :**  
      `root@stm32mp1-av96:# scp /IoT Greengrass/certs/rootCA.pem <Linux_PC_usename>@<Linux_PC_IP_Addr>:/PATH`  
      `root@stm32mp1-av96:# scp /IoT Greengrass/certs/verificationCert.crt <Linux_PC_usename>@<Linux_PC_IP_Addr>:/PATH`

      **Windows:**  
      Use the “WINSCP” tool to copy the files from Avenger96 boards to Windows host PC.

   5. Upload the CA certificate (rootCA.pem) and verification certificate (verification certs.crt), SSK cloud connect >> Certificate >> Register CA on SSK Cloud Connect. This will get the notification “CA Certificate registered successfully”.

      **Note:** This step may produce an “error” but will continue to function properly if the board CA certificate was previously uploaded and registered.

      <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">


   > **Note:** Please save CA Certificate Number in the Notepad, this will be needed for the next steps

3. Add OPTIGA™ TPM 2.0 Generated Device Certificate to Registered CA

   1. Copy the content of the Gateway device certificate using the below command

     `root@stm32mp1-av96:~# cat /IoT Greengrass/certs/aws_device_cert.pem`  
                      `* "-----BEGIN CERTIFICATE-----\n"\`  
                      `* "...base64 data...\n"\`  
                      `"-----END CERTIFICATE-----\n"`

   And upload this certificate on SSK Cloud Connect >> Certificate >> Add Certificate >> Select CA certificate (Saved CA number) >> “paste certificate here” >> press, “Register”

    <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">


     > **Note:** Please save (newly generated see the Creation date) Device Certificate Number in the Notepad. This will be needed to attach the certificate to the group

## Demo Setup

### AWS Traffic Light Demo configuration

1. Collect the Gateway MAC Address using the below command on Avenger96 Board using minicom console on Linux PC or putty in case of Windows Host.

   `root@stm32mp1-av96:~# ifconfig wlan0 | grep -i HWaddr`

    <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

2. Open the STM32MP1-SSK demo page. Go to SSK Cloud Connect >> Demo >> STM32MP1-SSK

3. Press on the “Setup” button.

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

4. Enter the MAC address and select Device Certificate (Saved certificate as defined in Section [CA Registration on SSK Cloud Connect](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables)).

5. Press Click “Setup” button

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

6. Please see the dialog window as shown below, and download the Avenger-setup.zip file as shown below:

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

      * **Unzip within Linux**  
        `Linux_PC:~$ unzip Avenger-setup.zip`  

         <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">  

      * **Unzip within Windows**  
      Use Winzip or another favorite tool

7. You will need to check the OPTIGA™ TPM 2.0 silicon soldered in your kit, using the command below. This information is required in the next step.

   `root@stm32mp1-av96:~# p11tool --list-token-urls`

    <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

   **Note:** Difference in the silicon part number prefix mentioned above;

   * SLB (Commercial Temp grade)
   * SLM (Industrial Temp grade)

8. Edit the config.json file with the appropriate silicon that was provided in step #7. This file will be found in the directory you recently created when unzipping the Avenger-setup.zip;  
_/IoT Greengrass/config/config.json _

   **Note:** The user can use the following methods to edit the file;

      1. From the Windows command prompt, type; **notepad config.json** and make the change show below.
      2. The “vi” command is referenced and used below, but you can use any Editor to perform the same function.

        root@stm32mp1-av96:~# vi /IoT Greengrass/config/config.json  
         "principals" : {
           "IoTCertificate": {
             "privateKeyPath" : "pkcs11:model=SLB9670;manufacturer=Infineon;token=IoTGreengrass;object=greenkey;type=private;pin-valu,
             "certificatePath" : "file:///IoT Greengrass/certs/aws_device_cert.pem"
           }
         },

9. The unzipped file contains the GG_Trafic_Light and GG_Switch certificates and keys. The user needs to copy all the files to the Avenger96 board as mentioned below using commands or use WinSCP for Windows Host mentioned in section [Wi-Fi Setup Avenger96 Board](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables):

   **Linux:**

       **Linux_PC:~$** scp GG_TrafficLight/*   root@:/home/root/SSK_AWS_Demo/  
       **Linux_PC:~$** scp GG_Switch/*   root@< AV96_IPAddr>:/home/root/SSK_AWS_Demo/  
       **Linux_PC:~$** scp Demo.config   root@< AV96_IPAddr>:/home/root/SSK_AWS_Demo/  
       **Linux_PC:~$** scp config.json   root@< AV96_IPAddr>:/IoT Greengrass/config/

   **Windows:**

      1. Use the “WINSCP” tool to copy ONLY the files contained in the directory (not the entire directory) from the GG_TrafficLight and GG_Switch directories on the Windows host PC to Avenger96 Board directory here; SSK_AWS_Demo.
      2. Use the “WINSCP” tool to copy the files; Demo. config and config.json to the SSE_AWS_Demo directory on the Avenger96 board.

### Deploying IoT Greengrass Group

1. Run the IoT Greengrass demo on STM32MP157-SSK using the command below, before moving to the next step.

   `root@stm32mp1-av96:~# ./IoT Greengrass/ggc/core/IoT Greengrassd start`

2. Go to SSK Cloud Connect >> Group >> Gateway_Avenger96 >> Deployments, choose Deploy Option Provided

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

3. After the successful deployment of AWS IoT Greengrass, the user will get an updated status of the deployment process as shown below.

   **Note:** You may need to refresh your page to see the changes.

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

   Setup completed on SSK Cloud Connect for AWS Traffic Light Demo

### Run AWS Traffic Light Demo

This demo shows how an AWS IoT Greengrass enabled device can interact with an IoT Connected device and shadows in an AWS IoT Greengrass group **[Gateway_Avenger96]**. An IoT Greengrass shadow is a JSON document that is used to store current or desired state information for devices.

In this demo, one can observe how one AWS IoT Greengrass connected device **[GG_Switch]** can modify the state of another AWS IoT Greengrass connected device **[GG_TrafficLight**] and how these states can be synced to the **AWS Cloud:**

<p align="center"><img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg"></p>

* Run the Demo script on the Avenger96 Board,

    <pre><b>root@stm32mp1-av96:~#</b> cd SSK_AWS_Demo
  <b>root@stm32mp1-av96:~# .</b>/Gateway_Demo_avg.sh Demo.config</pre>

  **Note:** When prompted for (y/n), type “y”

  <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

### Demo Result

**SSK Cloud Connect >> Demo >> STM32MP1-SSK**

* On SSK Cloud Connect dashboard, Traffic Light indication changed from Green to Yellow to Red according to Traffic switch condition.

* On the Right Side, the shadow of the traffic light signal displayed the same color as indicated on Amazon cloud. Avenger96 board sends the traffic signals to the cloud securely using hardware security chip - OPTIGA™ TPM 2.0.

* Device Details – Avenger96 board sends the current firmware version, IoT Greengrass version, EUI64 ID to AWS cloud and displays the same on the Dashboard.

* Background Logs – Displays the secure boot, UBoot, Kernel, and OPTIGA™ TPM 2.0 messages on the dashboard and continuously scrolled.

  <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

* On Avenger96 board, the User can see the Traffic light indication logs, as shown below:

  <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

   * If a user wants to reset the Setup  
    Please follow **SSK Cloud Connect >> Demo >> STM32MP1-SSK >> Press “Reset” button**

* Kill the demo process (or by pressing “CRTL + C”) and reboot the Avenger96 board, using the below command.

   `root@stm32mp1-av96:~# reboot -f`

   <img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg">

### Demo Inference

Security Stater kit with STM32MP1 and OPTIGA™ TPM 2.0 Demo provides an example and showcases the below-listed functionalities:

1. **AWS Provisioning** – Secure AWS Device Provisioning using OPTIGA™ TPM 2.0 chip to securely store the Gateway Device Certificate and Keys.
2. **AWS Authentication** – Secure OPTIGA™ TPM 2.0 chip stores the Gateway Device Certificate, which is authenticated with AWS Intermediate ROOTCA.
3. **Secure Communication** – Using OPTIGA™ TPM 2.0 securely communicated between AWS and Avenger96 gateway by storing the session credentials.
4. **AWS IoT Greengrass** – Enabled AWS IoT Greengrass feature in the Avenger96 gateway for device Shadow Service.
5. **Secure Boot** – Enabled secure boot features on the Avenger96 Gateway Board.
6. **Measure boot** – Using OPTIGA™ TPM 2.0, Gateway is verifying the boot sequence.

   **Note:** For more details about all above functionalities, please refer to the following documents, located here;   [https://www.arrow.com/en/products/stm32mp157-ssk/arrow-development-tools](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables)

* Developer_Guide_STM32MP1_SSK.docx
* Security Starter Kit Cloud Connect Installation & Setup Guide.docx
* Security Starter Kit Cloud Connect Users Guide.docx

### [Return to Top](https://github.com/Prasad192806/Security-Starter-Kit/wiki/STM32MP1_Quick-Start#link1)

### [Return to the Parent page](https://github.com/Prasad192806/Security-Starter-Kit/wiki/STM32MP1_Quick-Start)