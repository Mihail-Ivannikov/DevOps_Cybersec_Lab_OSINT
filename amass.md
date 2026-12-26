# Amass task:

### 1. Installed amass:

```bash
me@DESKTOP-5SEGD0I:~$ amass -h

        .+++:.            :                             .+++.
      +W@@@@@@8        &+W@#               o8W8:      +W@@@@@@#.   oW@@@W#+
     &@#+   .o@##.    .@@@o@W.o@@o       :@@#&W8o    .@#:  .:oW+  .@#+++&#&
    +@&        &@&     #@8 +@W@&8@+     :@W.   +@8   +@:          .@8
    8@          @@     8@o  8@8  WW    .@W      W@+  .@W.          o@#:
    WW          &@o    &@:  o@+  o@+   #@.      8@o   +W@#+.        +W@8:
    #@          :@W    &@+  &@+   @8  :@o       o@o     oW@@W+        oW@8
    o@+          @@&   &@+  &@+   #@  &@.      .W@W       .+#@&         o@W.
     WW         +@W@8. &@+  :&    o@+ #@      :@W&@&         &@:  ..     :@o
     :@W:      o@# +Wo &@+        :W: +@W&o++o@W. &@&  8@#o+&@W.  #@:    o@+
      :W@@WWWW@@8       +              :&W@@@@&    &W  .o#@@W&.   :W@WWW@@&
        +o&&&&+.                                                    +oooo.

                                                                      v4.2.0
                                           OWASP Amass Project - @owaspamass
                         In-depth Attack Surface Mapping and Asset Discovery


Usage: amass intel|enum [options]
```

### 2. Amass subdomain enumeration:

```bash
me@DESKTOP-5SEGD0I:~$ amass enum -d softservinc.com
softservinc.com (FQDN) --> mx_record --> mail2.softservinc.com (FQDN)
softservinc.com (FQDN) --> mx_record --> mail.softservinc.com (FQDN)
softservinc.com (FQDN) --> ns_record --> ns2.softservinc.com (FQDN)
softservinc.com (FQDN) --> ns_record --> ns.softservinc.com (FQDN)
softservinc.com (FQDN) --> ns_record --> ns3.softservinc.com (FQDN)
mail2.softservinc.com (FQDN) --> a_record --> 195.160.232.35 (IPAddress)
mail.softservinc.com (FQDN) --> a_record --> 195.160.232.17 (IPAddress)
ns2.softservinc.com (FQDN) --> a_record --> 52.33.140.131 (IPAddress)
ns3.softservinc.com (FQDN) --> a_record --> 195.160.234.169 (IPAddress)
195.160.232.0/22 (Netblock) --> contains --> 195.160.234.169 (IPAddress)
195.160.232.0/22 (Netblock) --> contains --> 195.160.232.17 (IPAddress)
195.160.232.0/22 (Netblock) --> contains --> 195.160.232.35 (IPAddress)
28776 (ASN) --> managed_by --> SOFTSERVE-AS (RIROrganization)
28776 (ASN) --> announces --> 195.160.232.0/22 (Netblock)
softservinc.com (FQDN) --> a_record --> 20.84.205.23 (IPAddress)
ns.softservinc.com (FQDN) --> a_record --> 195.160.232.20 (IPAddress)
www.softservinc.com (FQDN) --> a_record --> 20.84.205.23 (IPAddress)
195.160.232.0/22 (Netblock) --> contains --> 195.160.232.20 (IPAddress)
52.32.0.0/14 (Netblock) --> contains --> 52.33.140.131 (IPAddress)
20.64.0.0/10 (Netblock) --> contains --> 20.84.205.23 (IPAddress)
16509 (ASN) --> managed_by --> AMAZON-02 - Amazon.com, Inc. (RIROrganization)
16509 (ASN) --> announces --> 52.32.0.0/14 (Netblock)
^C
The enumeration has finished
```

### 3. Passive enumeration of subdomains with data sources:

```bash
me@DESKTOP-5SEGD0I:~$ amass enum -passive -d softserveinc.com -src
flag provided but not defined: -src
```

This happens because **-src** option is discontinued in version 4.2.0

```bash
me@DESKTOP-5SEGD0I:~$ amass -version
v4.2.0
```

![amass issue screenshot](./images/amass-src-issue.png)

### 4. Searching for information about organisation:

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ amass intel -org google
ASN: 44384 - Test a hrefwww.google.comtesta.
        92.61.192.0/20
        185.111.140.0/22
```

### 5. Get whois information on a specific domain:

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ amass intel -d softserveinc.com -whois
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$
```

No result

### 6. Search for new subdomains:

```bash
Subcommands:

        amass intel - Discover targets for enumerations
        amass enum  - Perform enumerations and network mapping
```

No result, likely also discontinued

Tried to run it via docker container using newer version of amass, but there is no result, by the way also no errors

```bash
me@DESKTOP-5SEGD0I:~/amass/config$ docker run --rm -it -v ~/.config/amass:/.config/amass amass:latest -version
v5.1.3
me@DESKTOP-5SEGD0I:~/amass/config$ docker run --rm -it -v ~/.config/amass:/.config/amass amass:latest track -d softserveinc.com
me@DESKTOP-5SEGD0I:~/amass/config$
```

### 7. Viewing previously performed scans

Again discontinued

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ amass db -show -d softserveinc.com
Usage: amass intel|enum [options]

  -h    Show the program usage message
  -help
        Show the program usage message
  -version
        Print the version number of this Amass binary


Subcommands:

        amass intel - Discover targets for enumerations
        amass enum  - Perform enumerations and network mapping
```

With amass v5.1.3 the same problem

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ docker run --rm -it -v ~/.config/amass:/.config/amass amass:latest db -show -d softserveinc.com
subcommand provided but not defined: db
```