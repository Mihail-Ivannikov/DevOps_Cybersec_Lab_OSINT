Installed shodan:
```bash
urity/tasks/osint$ shodan -h
Usage: shodan [OPTIONS] COMMAND [ARGS]...

Options:
  -h, --help  Show this message and exit.

Commands:
  alert       Manage the network alerts for...
  convert     Convert the given input data...
  count       Returns the number of results...
  data        Bulk data access to Shodan
  domain      View all available information...
  download    Download search results and...
  honeyscore  Check whether the IP is a...
  host        View all available information...
  info        Shows general information about...
  init        Initialize the Shodan command-line
  myip        Print your external IP address
  org         Manage your organization's...
  parse       Extract information out of...
  radar       Real-Time Map of some results...
  scan        Scan an IP/ netblock using Shodan.
  search      Search the Shodan database
  stats       Provide summary information...
  stream      Stream data in real-time.
  trends      Search Shodan historical database
  version     Print version of this tool.
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint$
```

Shodan init:

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint$ shodan init xxxxxxxxxxxxxx
Successfully initialized
```

"myip" command (using vpn):

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ shodan myip
219.100.37.239
```

"count" command:

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ shodan count apache
13338001
```

Chech credits:

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ shodan info
Query credits available: 0
Scan credits available: 0
```

Show those servers under domain google.com which have Apache in their html code:

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ shodan stats http.html:Apachhe google.com
Top 0 Results for Facet: country

Top 0 Results for Facet: org

```

Defining target's IP:

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ ping -c 1 softserveinc.com
```

List ports, used by server:

```bash
#ip address hidden under x.x.x.x not to reveal it to public in a repository
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ shodan stats --facets port net:xx.xx.xx.xx
Top 10 Results for Facet: port
25                                     1
80                                     1
81                                     1
82                                     1
83                                     1
84                                     1
88                                     1
135                                    1
389                                    1
443                                    1
```

Scanning entire subnet with mask 24:

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ shodan stats --facets port net:xx.xx.xx.0/24
Top 10 Results for Facet: port
443                                  123
4040                                 123
50000                                122
3001                                 120
8112                                 117
80                                   101
2222                                 100
4096                                  99
5009                                  96
1965                                  92
```