# Enumeration
Enumeration Techniques

# Explore Google hacking and enumeration 

# AIM:

To use Google for gathering information and perform enumeration of targets

## STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various Google hacking keywords and enumeration tools as follows:


### Step 3:
Open terminal and try execute some kali linux commands

## Pen Test Tools Categories:  

Following Categories of pen test tools are identified:
Information Gathering.

Google Hacking:

Google hacking, also known as Google dorking, is a technique that involves using advanced operators to perform targeted searches on Google. These operators can be used to search for specific types of information, such as sensitive data that may have been inadvertently exposed on the web. Here are some advanced operators that can be used for Google hacking:

site: This operator allows you to search for pages that are within a specific website or domain. For example, "site:example.com" would search for pages that are on the example.com domain.
Following searches for all the sites that is in the domain yahoo.com

<img width="1920" height="1200" alt="Screenshot (79)" src="https://github.com/user-attachments/assets/ed4b415d-be49-410b-b690-a7eb8f68000b" />

filetype: This operator allows you to search for files of a specific type. For example, "filetype:pdf" would search for all PDF files.
Following searches for pdf file in the domain yahoo.com

<img width="1920" height="1200" alt="Screenshot (80)" src="https://github.com/user-attachments/assets/5b9dfa0a-b3a6-4a74-a934-a7f5e3adb787" />


intext: This operator allows you to search for pages that contain specific text within the body of the page. For example, "intext:password" would search for pages that contain the word "password" within the body of the page.

<img width="1920" height="1200" alt="Screenshot (82)" src="https://github.com/user-attachments/assets/979f02a0-9917-4eb4-9b18-c933b57bd189" />



inurl: This operator allows you to search for pages that contain specific text within the URL. For example, "inurl:admin" would search for pages that contain the word "admin" within the URL.

<img width="1920" height="1200" alt="Screenshot (78)" src="https://github.com/user-attachments/assets/2ab3fbc0-2324-4cce-964e-99378ddfa84f" />


intitle: This operator allows you to search for pages that contain specific text within the title tag. For example, "intitle:index of" would search for pages that contain "index of" within the title tag.

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/ca676273-72a8-4a46-ae45-44ebcea12b8e" />



link: This operator allows you to search for pages that link to a specific URL. For example, "link:example.com" would search for pages that link to the example.com domain.

<img width="1920" height="1200" alt="Screenshot (81)" src="https://github.com/user-attachments/assets/5aafad31-ae62-4066-a08e-a2daa85ed399" />


cache: This operator allows you to view the cached version of a page. For example, "cache:example.com" would show the cached version of the example.com website.
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/0b27fbb3-dc25-4bff-b270-ea0bc1ea17ac" />

 
#DNS Enumeration


##DNS Recon
provides the ability to perform:
Check all NS records for zone transfers
Enumerate general DNS records for a given domain (MX, SOA, NS, A, AAAA, SPF , TXT)
Perform common SRV Record Enumeration
Top level domain expansion
## OUTPUT:


<img width="988" height="609" alt="Screenshot (85)" src="https://github.com/user-attachments/assets/4b79133a-37b5-4c58-a731-466276d4e111" />



##dnsenum
Dnsenum is a multithreaded perl script to enumerate DNS information of a domain and to discover non-contiguous ip blocks. The main purpose of Dnsenum is to gather as much information as possible about a domain. The program currently performs the following operations:

Get the host’s addresses (A record).
Get the namservers (threaded).
Get the MX record (threaded).
Perform axfr queries on nameservers and get BIND versions(threaded).
Get extra names and subdomains via google scraping (google query = “allinurl: -www site:domain”).
Brute force subdomains from file, can also perform recursion on subdomain that have NS records (all threaded).
Calculate C class domain network ranges and perform whois queries on them (threaded).
Perform reverse lookups on netranges (C class or/and whois netranges) (threaded).
Write to domain_ips.txt file ip-blocks.
This program is useful for pentesters, ethical hackers and forensics experts. It also can be used for security tests.


##smtp-user-enum
Username guessing tool primarily for use against the default Solaris SMTP service. Can use either EXPN, VRFY or RCPT TO.

<img width="701" height="524" alt="Screenshot (86)" src="https://github.com/user-attachments/assets/d1208bc2-5256-4804-bf78-1d601465e5cb" />



In metasploit list all the usernames using head /etc/passwd or cat /etc/passwd:

select any username in the first column of the above file and check the same

<img width="988" height="527" alt="Screenshot (87)" src="https://github.com/user-attachments/assets/bdfeb3e4-cbd9-4f59-9a9a-57f0bc047718" />

#Telnet for smtp enumeration
Telnet allows to connect to remote host based on the port no. For smtp port no is 25
telnet <host address> 25 to connect
and issue appropriate commands
  
 ##Output
  
 <img width="977" height="586" alt="Screenshot (88)" src="https://github.com/user-attachments/assets/0eea3a6c-fac7-49aa-bf1e-53c8238fc315" />
 

## nmap –script smtp-enum-users.nse <hostname>

The smtp-enum-users.nse script attempts to enumerate the users on a SMTP server by issuing the VRFY, EXPN or RCPT TO commands. The goal of this script is to discover all the user accounts in the remote system.


## OUTPUT:

<img width="962" height="553" alt="Screenshot (89)" src="https://github.com/user-attachments/assets/422d48ad-1784-4f6f-9ae1-8f73958f43b6" />



## RESULT:
The Google hacking keywords and enumeration tools were identified and executed successfully

