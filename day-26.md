#### Name: Rashi Balaji Kodgirwar
#### Student ID: STU-00060
#### Organization: GIR Technologies
#### Internship Domain: DevSecOps

# GIR-internship-month1

## Day 26 – Nexus

##Practical Implementation

#Step1:
-connect to the instance

<img width="1920" height="1080" alt="Screenshot (214)" src="https://github.com/user-attachments/assets/9681b205-3f7c-458e-bc5d-ea9e6d84b11b" />

#Step2:

Updated the Ubuntu package lists using `sudo apt update` and verified the installed Java version using `java --version`. Java 21 was available on the server.

Navigated to the `/opt` directory, which is used to store application software, and initiated the download of the Sonatype Nexus 3.92.2 archive using the `wget` command.

```bash
sudo apt update
java --version
cd /opt
ls
sudo wget https://download.sonatype.com/nexus/3/nexus-3.92.2-01-linux-x86_64.tar.gz
```

The screenshot represents the initial server preparation and Nexus archive download command. Further installation and configuration will be performed after downloading the archive.
<img width="1920" height="1080" alt="Screenshot (215)" src="https://github.com/user-attachments/assets/6558271f-b5f2-4a53-8a16-d3f8f96d69da" />

#Step3:check if it is installed using ls

<img width="1917" height="543" alt="Screenshot 2026-12-30 184943" src="https://github.com/user-attachments/assets/4a7e3b80-dad0-4b7f-9ae5-71220d14098d" />

#Step4:

Renamed the extracted Nexus directory to `/opt/nexus` for easier management. Created a dedicated system user named `nexus` with restricted login access to run the Nexus application securely.

Used `getent passwd` to check the system user account information.

```bash
sudo mv /opt/nexus-3.92.2-01 /opt/nexus
sudo useradd -r -d /opt/nexus -s /bin/false nexus
getent passwd
```

<img width="1917" height="366" alt="Screenshot 2026-12-30 185027" src="https://github.com/user-attachments/assets/7cdea80b-8d85-4849-80d9-01f02fa89de3" />

#Step5:

<img width="1917" height="727" alt="Screenshot 2026-12-30 185052" src="https://github.com/user-attachments/assets/19e3b01f-75cd-4267-9125-437ef91c5024" />

#Step6:go to security an then security groups

<img width="1920" height="1080" alt="Screenshot (216)" src="https://github.com/user-attachments/assets/1c9e885f-c81e-477e-b0c5-b08833f7fa56" />

#Step7:
-Edit inbound rules 
<img width="1920" height="1080" alt="Screenshot (217)" src="https://github.com/user-attachments/assets/98e1bacb-7fa4-4a6a-8519-d03d1f2f1e30" />

#Step8:

<img width="1920" height="1080" alt="Screenshot (218)" src="https://github.com/user-attachments/assets/a47c293e-1087-44d5-9558-b7fa2b69774c" />

#Step9:

<img width="1917" height="747" alt="Screenshot 2026-12-30 190505" src="https://github.com/user-attachments/assets/8412586f-2e46-4e2b-90d7-0ffb222499a5" />

<img width="1920" height="1080" alt="Screenshot (221)" src="https://github.com/user-attachments/assets/ef9a56c8-15d1-45f8-a38e-ceed8ca7a7b9" />



#Step10:

<img width="1920" height="1080" alt="Screenshot (219)" src="https://github.com/user-attachments/assets/e01f35e0-35d9-425e-b836-bb6912d2a9c6" />

<img width="1920" height="1080" alt="Screenshot (220)" src="https://github.com/user-attachments/assets/f038ba6d-4ce0-4fa5-bdcc-6caf9e87ebed" />


#Step11:edit the pom.xml file and paste it 

<img width="1920" height="1080" alt="Screenshot (222)" src="https://github.com/user-attachments/assets/155494cd-2cff-4e6d-b757-17c2a79fbbe6" />

<img width="1917" height="452" alt="Screenshot 2026-12-30 193709" src="https://github.com/user-attachments/assets/4783ac79-2cdc-4d03-9023-49a9d5d2bad5" />

<img width="1920" height="1080" alt="Screenshot (224)" src="https://github.com/user-attachments/assets/a56831d0-dafc-43f2-85d0-87da3b421923" />

<img width="1920" height="1080" alt="Screenshot (225)" src="https://github.com/user-attachments/assets/0c404450-6068-4e03-a418-5536a31d4892" />

#Step12:after we get build success refres the page we will get the result in maven-releases

<img width="1920" height="1080" alt="Screenshot (223)" src="https://github.com/user-attachments/assets/bba6006e-cb36-42ea-8500-6adba5940707" />


