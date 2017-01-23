Installation
-------------

 1. Run "Install-ADCSOfflineCA.ps1" on the server dedicated for the Root/Offline CA Role.

 ![Install-ADCSOfflineCA.ps1](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/1_PKI.png)
> - **Company:** Used to populate the and AIA/CRL and CA Common names.
> - **DomainURL:** Used for CDP and AIA publishing.
> - **ConfigNC:** Used for publishing Root CA in the Active Directory.

 ![Install-ADCSOfflineCA.ps1](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/2_PKI.png)

 2. Confirm the installation when/if prompted. The installation of the Root/Offline CA Role is now done.

 ![Root CA Installation fininshed](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/3_PKI.png)

 3. Run "Install-ADCSSubordinateCA.ps1" on the server dedicated for the Enterprise/Subordinate CA Role. 

 ![Install-ADCSSubordinateCA.ps1](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/4_PKI.png)
> - **Company:** Used to populate the and AIA/CRL and CA Common names.
> - **DomainURL:** Used for CDP and AIA publishing.
> - **SMTPServer:** Mail server used to send the PKI maintenance/job reminder.
> - **ToAddress:** Recipient address for the PKI maintenance/job reminder.
> - **FromAddress:** Sender address for the PKI maintenance/job reminder.
> - **City:** Used to populate the ADCS Web Enrollment information template.
> - **State:** Used to populate the ADCS Web Enrollment information template.
> *Country is not available as a parameter as of now, default is Sweden. *
> *ADCS Web Enrollment Template can easily be modified in the $env:WinDir\System32\certsrv\certdat.inc file. *

 ![Install-ADCSSubordinateCA.ps1](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/5_PKI.png)
 
 ![Install-ADCSSubordinateCA.ps1](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/6_PKI.png)

 4. Each next setup provides a prompt that encourages a manual routine / process.
 
 4.1. Create an Internal DNS-Zone and/or an A-record pointed to the Enterprise Subordinate CA server.
 *It's highly recommended to create an external publishing for the $DomainURL so the CDP is reachable from the outside.*
 ![Create a DNZ-Zone](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/7_PKI.png)


 4.2 Sign/Issue the Enterprise/Subordinate CA Certificate on the Root/Offline CA server.
 *It's recommended to not have a network connection on the Root/Offline CA Server when running in production. *
 ![Issue Subordinate CA](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/8_PKI.png)

 Example Submit request:
 ![Example Sign/Issue](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/9_PKI.png)
 
 ![Example Sign/Issue](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/10_PKI.png)
 
 ![Example Sign/Issue](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/11_PKI.png)
 
 ![Example Sign/Issue](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/12_PKI.png)
 

 ![Example Sign/Issue](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/14_PKI.png)
 
 ![Example Sign/Issue](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/15_PKI.png)
    


 4.3 Publish a new CRL on the Root/Offline CA server.
 
 ![enter image description here](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/16_PKI.png)

 Example: 
 ![Example New CRL Publish](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/17_PKI.png)


 4.4. Rename the Root/Offline CA Certificate to match the AIA location.
 
 ![Rename Root CA certificate](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/18_PKI.png)

 ![Rename Root CA certificate](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/19_PKI.png)

 ![Rename Root CA certificate](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/20_PKI.png)
 
 4.5. Copy the CRL and CRT files from the Root/Offline CA server to the Enterprise/Subordinate server.
 
 ![Copy CRL and CRT files](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/21_PKI.png)

 Example:

 ![Example Copy](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/22_PKI.png)


 4.6. Unzip / Move the copied CRL and CRT files (*Step 4.5*) to the correct paths on the Enterprise/Subordinate CA Server. 
 ![Move CRL and CRT files](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/23_PKI.png)

 ![Move CRL and CRT files](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/24_PKI.png)
 
 ![Move CRL and CRT files](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/25_PKI.png)

 ![Move CRL and CRT files](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/26_PKI.png)


 4.7 Automatically trying to add the Root/Offline CA certificate to the Active Directory Configuration.
 
 ![Add Root CA to Active Directory](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/27_PKI.png)

 View in adsiedit.msc after Step 7.
 
 ![AD ConfigNC](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/28_PKI.png)


 4.8. Install the Enterprise/Subordinate Certificate.
 
 ![Install Subordinate Certificate](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/29_PKI.png)

 Example:

 ![Install CA Certificate](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/30_PKI.png)

 ![Install CA Certificate](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/31_PKI.png)

 4.9. Automatically modifying "certdat.inc" file to match the Company information.
 
 ![Modify certdat.inc](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/32_PKI.png)


 4.10. Create a Group Policy for Certificate  Auto Enrollment (*Only recommended*).
 
 ![Create Group Policy](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/33_PKI.png)

 ![Create Group Policy](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/34_PKI.png)
 
 ![Create Group Policy](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/35_PKI.png)
 
 ![Create Group Policy](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/36_PKI.png)
 
 ![Create Group Policy](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/37_PKI.png)
 
 ![Create Group Policy](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/38_PKI.png)


 Installation is now done.
 ![Installation finished](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/39_PKI.png)
 


 Verify the setup in pkiview.msc.
 
 ![Installation finished](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/40_PKI.png)

 ![pkivewi.msc](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/41_PKI.png)

 Verify that no default templates are published.
 
 ![ADCS Templates](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/42_PKI.png)

 Verify that the Scheduled Tasks is created.
 
 ![Scheduled Tasks](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/43_PKI.png)

 Remove the copied Root/Offline CA Files from the Enterprise/Subordinate CA Server.
 
 ![Remove Copied files](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/44_PKI.png)

 Verify the physical paths for AIA and CDP locations.
 
 ![AIA](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/45_PKI.png)
 
 ![CDP](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/46_PKI.png)

 Verify the physical paths for the created PowerShell-scripts used in Scheduled Tasks Actions.
 
 ![Backup Scripts](https://raw.githubusercontent.com/PhilipHaglund/ADCS/master/images/47_PKI.png)
