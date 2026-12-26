Installed sherlock:

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ sherlock --version
Sherlock v0.16.0
```

Print all sites where specific nickname appeared:

```bash
me@DESKTOP-5SEGD0I:~/devops_learning/Cybersecurity/tasks/osint/DevOps_Cybersec_Lab_OSINT$ sherlock --print-all sofserve
Update available! 0.16.0 --> 0.16.2
https://github.com/sherlock-project/sherlock/releases/tag/v0.16.2
[*] Checking username sofserve on:

[-] OP.GG: Illegal Username Format For This Site!
[-] ResearchGate: Illegal Username Format For This Site!
[-] 1000Kitap: Not Found!
[-] 1337x: Blocked by bot detection (proxy may help)
[-] 23HQ: Not Found!
[-] Baekjoon: Not Found!
[-] BitChute: Not Found!
[-] Crackmes.one: Not Found!
[-] Gab: Not Found!
[-] Gettr: Not Found!
[-] OldSchoolRunescape: Not Found!
[-] OpenAI Community: Not Found!
[-] Otzovik: Not Found!
[-] Poshmark: Not Found!
[-] Inflearn: Not Found!
[-] Rive: Not Found!
[+] 7Cups: https://www.7cups.com/@sofserve
[-] 9GAG: Not Found!
[-] EpicDuel: Not Found!
[-] About.me: Not Found!
[-] Familjeliv: Not Found!
[-] Academia.edu: Not Found!
[-] Acast: Not Found!
[-] cryptocraft: Not Found!
[-] Airbit: Not Found!
[-] energyexch: Not Found!
[+] Airliners: https://www.airliners.net/user/sofserve/profile/photos
[-] forexfactory: Not Found!
[-] metalsmine: Not Found!
```

In version 0.16.0 after this was an error which doesn't allow to write result in a file
Version 0.16.2 attempt in docker container:

```bash
me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$ docker run --rm sherlock/sherlock:latest --version
Sherlock v0.16.2
```

```bash
me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$ docker run --rm sherlock/sherlock:latest softserve --print-all
[*] Checking username softserve on:

[-] OP.GG: Illegal Username Format For This Site!
[-] ResearchGate: Illegal Username Format For This Site!
[-] 1000Kitap: Not Found!
[-] 1337x: Blocked by bot detection (proxy may help)
[-] 23HQ: Not Found!
[-] Baekjoon: Not Found!
[-] BitChute: Not Found!
[-] Crackmes.one: Not Found!
[-] Gab: Not Found!
[-] Gettr: Not Found!
[-] OldSchoolRunescape: Not Found!
[-] OpenAI Community: Not Found!
[-] Otzovik: Not Found!
[+] Poshmark: https://poshmark.com/closet/softserve
[-] Inflearn: Not Found!
[-] Rive: Not Found!
[+] 7Cups: https://www.7cups.com/@softserve
[+] 9GAG: https://www.9gag.com/u/softserve
[-] EpicDuel: Not Found!
[-] About.me: Not Found!
```

Saving result to file:

```bash
me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$ docker run --rm sherlock/sherlock:latest softserve -o ~/result.txt
[*] Checking username softserve on:
```

Or it can be made with --local flag

```bash
me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$ sherlock sortserve --local -o ~/result.txt
[*] Checking username sortserve on:

[+] 7Cups: https://www.7cups.com/@sortserve
[+] Airliners: https://www.airliners.net/user/sortserve/profile/photos
[+] AniWorld: https://aniworld.to/user/profil/sortserve
[+] Apple Developer: https://developer.apple.com/forums/profile/sortserve
[+] Apple Discussions: https://discussions.apple.com/profile/sortserve
[+] Archive.org: https://archive.org/details/@sortserve
[+] Championat: https://www.championat.com/user/sortserve
[+] Chatujme.cz: https://profil.chatujme.cz/sortserve
[+] Codolio: https://codolio.com/profile/sortserve
[+] Discord.bio: https://discords.com/api-v2/bio/details/sortserve
[+] Envato Forum: https://forums.envato.com/u/sortserve
[+] F3.cool: https://f3.cool/sortserve/
[+] GaiaOnline: https://www.gaiaonline.com/profiles/sortserve
[+] GeeksforGeeks: https://auth.geeksforgeeks.org/user/sortserve
[+] Hashnode: https://hashnode.com/@sortserve
[+] Hubski: https://hubski.com/user/sortserve
[+] Instapaper: https://www.instapaper.com/p/sortserve
[+] Kongregate: https://www.kongregate.com/accounts/sortserve
[+] Memrise: https://www.memrise.com/user/sortserve/
[+] Odysee: https://odysee.com/@sortserve
[+] PCGamer: https://forums.pcgamer.com/members/?username=sortserve
[+] Pychess: https://www.pychess.org/@/sortserve
[+] Reddit: https://www.reddit.com/user/sortserve
[+] Realmeye: https://www.realmeye.com/player/sortserve
[+] ReverbNation: https://www.reverbnation.com/sortserve
[+] Shelf: https://www.shelf.im/sortserve
[+] SlideShare: https://slideshare.net/sortserve
[+] Spotify: https://open.spotify.com/user/sortserve
[+] Trakt: https://www.trakt.tv/users/sortserve
[+] TryHackMe: https://tryhackme.com/p/sortserve
[+] Velog: https://velog.io/@sortserve/posts
[+] Velomania: https://forum.velomania.ru/member.php?username=sortserve
[+] Vero: https://vero.co/sortserve
[+] Wikipedia: https://en.wikipedia.org/wiki/Special:CentralAuth/sortserve?uselang=qqx
[+] YandexMusic: https://music.yandex/users/sortserve/playlists
[+] YouTube: https://www.youtube.com/@sortserve
[+] authorSTREAM: http://www.authorstream.com/sortserve/
[+] dailykos: https://www.dailykos.com/user/sortserve
[+] fixya: https://www.fixya.com/users/sortserve
[+] hunting: https://www.hunting.ru/forum/members/?username=sortserve
[+] igromania: http://forum.igromania.ru/member.php?username=sortserve
[+] interpals: https://www.interpals.net/sortserve
[+] mercadolivre: https://www.mercadolivre.com.br/perfil/sortserve
[+] opennet: https://www.opennet.ru/~sortserve
[+] phpRU: https://php.ru/forum/members/?username=sortserve
[+] social.tchncs.de: https://social.tchncs.de/@sortserve
[+] threads: https://www.threads.net/@sortserve
[+] BabyRu: https://www.baby.ru/u/sortserve

[*] Search completed with 48 results
```

But there is a problem, no resulting file in home directory:

```bash
me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$ ls ~/ | grep result
me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$
```

Problem is: in version 0.16.0 + it's necessary to put --txt flag:

And also it doesn't work if file doesn't exist:

```bash
Traceback (most recent call last):
  File "/usr/local/bin/sherlock", line 8, in <module>
    sys.exit(main())
             ^^^^^^
  File "/usr/local/lib/python3.12/site-packages/sherlock_project/sherlock.py", line 837, in main
    with open(result_file, "w", encoding="utf-8") as file:
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
FileNotFoundError: [Errno 2] No such file or directory: '/home/me/result.txt'
```

Tried with .txt flag and it also didn't work and being ignored, so the one variant is to use ***" > ~/result.txt"***

```bash
me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$ sherlock sortserve --local > ~/result.txt
```

With csv worked only via docker container:

```bash
me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$ docker run --rm -v "$PWD:/workdir" -w /workdir sherlock/sherlock sortserve --csv
[*] Checking username sortserve on:

[+] 7Cups: https://www.7cups.com/@sortserve
[+] Airliners: https://www.airliners.net/user/sortserve/profile/photos
[+] Apple Developer: https://developer.apple.com/forums/profile/sortserve
[+] Envato Forum: https://forums.envato.com/u/sortserve
[+] Realmeye: https://www.realmeye.com/player/sortserve
[+] TrashboxRU: https://trashbox.ru/users/sortserve
[+] fixya: https://www.fixya.com/users/sortserve
[+] hunting: https://www.hunting.ru/forum/members/?username=sortserve
[+] igromania: https://forum.igromania.ru/member.php?username=sortserve

[*] Search completed with 9 results

Go deeper than a username. Explore public profiles and export your findings.
Try OSINTSearch: https://osintsearch.org
me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$ ls
devel  Dockerfile  docs  LICENSE  pyproject.toml  pytest.ini  sherlock_project  sortserve.csv  tests  tox.ini
me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$

me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$ cat sortserve.csv
username,name,url_main,url_user,exists,http_status,response_time_s
sortserve,7Cups,https://www.7cups.com/,https://www.7cups.com/@sortserve,Claimed,202,0.6200784979737364
sortserve,Airliners,https://www.airliners.net/,https://www.airliners.net/user/sortserve/profile/photos,Claimed,202,1.2622030490310863
sortserve,Apple Developer,https://developer.apple.com,https://developer.apple.com/forums/profile/sortserve,Claimed,200,2.398495992005337
sortserve,Envato Forum,https://forums.envato.com/,https://forums.envato.com/u/sortserve,Claimed,200,8.821060787013266
sortserve,Realmeye,https://www.realmeye.com/,https://www.realmeye.com/player/sortserve,Claimed,200,20.863419772009365
sortserve,TrashboxRU,https://trashbox.ru/,https://trashbox.ru/users/sortserve,Claimed,200,84.76876353396801
sortserve,fixya,https://www.fixya.com,https://www.fixya.com/users/sortserve,Claimed,202,140.9913356709876
sortserve,hunting,https://www.hunting.ru/forum/,https://www.hunting.ru/forum/members/?username=sortserve,Claimed,403,152.05971132201375
sortserve,igromania,https://forum.igromania.ru/,https://forum.igromania.ru/member.php?username=sortserve,Claimed,200,154.13820879196282
me@DESKTOP-5SEGD0I:~/sherlock-0.16.2$
```
