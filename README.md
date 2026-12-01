# OSINT

| Sub-Category | Description |
| :--- | :--- |
| [OSINT - Beware. Your data is out there.](presentation/README.md) | Two part presentation on OSINT and privacy awareness |
| [OSINT](README.md#osint) | Notes on OSINT |
| [Book](README.md#book) | Link to OSINT Handbook 2020 |
| [Trainings](01_training.md) | Trainings on OSINT |
| [Shodan](shodan/README.md) | Notes on Shodan |
| [TraceLabs CTF](TraceLabs/README.md) | Introductory notes to TraceLabs CTF |
| [TraceLabs Guide - Hacktoria](02_guide.md) | Small guide to do an OSINT Investigation |
| [Hacktoria](hacktoria/README.md) | Hacktoria's Challenges Write-ups |
| [TryHackMe OSINT Challenges](TryHackMe/README.md) | TryHackMe OSINT Challenges Write-ups |

---

# Table of contents

- [OSINT](#osint)
- [Table of contents](#table-of-contents)
  - [Starting point](#starting-point)
  - [OSINT Bookmarks](#osint-bookmarks)
  - [External Resource](#external-resource)
    - [Tools list](#tools-list)
    - [Resources](#resources)
    - [Videos](#videos)
    - [Solved OSINT Challenges](#solved-osint-challenges)
  - [Book](#book)
  - [Tracelabs CTF](#tracelabs-ctf)
  - [Challenges](#challenges)
  - [Local IP](#local-ip)
  - [VMs](#vms)
  - [Search Engines](#search-engines)
  - [Google Dorks](#google-dorks)
    - [Operators](#operators)
  - [Dorks](#dorks)
  - [Image Solve](#image-solve)
  - [Video Search Engines](#video-search-engines)
  - [Image Search Engines](#image-search-engines)
    - [Image Tools](#image-tools)
  - [Geolocation Recon](#geolocation-recon)
    - [Maps](#maps)
    - [Street View](#street-view)
    - [Satelite](#satelite)
    - [Misc tools](#misc-tools)
  - [Geolocation Recon tips and tricks](#geolocation-recon-tips-and-tricks)
    - [3 word location](#3-word-location)
  - [Google Alerts](#google-alerts)
  - [IOT](#iot)
  - [Brands](#brands)
  - [Portugal](#portugal)
  - [Find people](#find-people)
  - [Social Networking Recon](#social-networking-recon)
    - [Social Media](#social-media)
    - [Security questions](#security-questions)
    - [Facebook](#facebook)
    - [Twitter](#twitter)
    - [Instagram](#instagram)
  - [Username OSINT](#username-osint)
  - [Personal Information](#personal-information)
  - [Bitcoin](#bitcoin)
  - [Job Board Recon](#job-board-recon)
  - [Search Code](#search-code)
  - [Deep/Dark Web Recon](#deepdark-web-recon)
    - [Access](#access)
    - [Sites](#sites)
    - [Onion sites](#onion-sites)
  - [Metadata Recon](#metadata-recon)
  - [Email Tracking](#email-tracking)
  - [Email Reputation](#email-reputation)
  - [Website Information](#website-information)
  - [Public Network Footprinting](#public-network-footprinting)
    - [Network Range](#network-range)
    - [Autonomous System Numbers](#autonomous-system-numbers)
    - [WHOIS and DNS](#whois-and-dns)
    - [DNS Zone Transfer](#dns-zone-transfer)
    - [Reverse DNS Lookup](#reverse-dns-lookup)
    - [Traceroute](#traceroute)
    - [Sub-Domain Enumeration](#sub-domain-enumeration)
    - [Recon-ng](#recon-ng)
    - [Maltego](#maltego)
  - [Other Footprinting Tools](#other-footprinting-tools)
  - [Wifi](#wifi)
  - [WaybackMachine](#waybackmachine)
  - [Canary Tokens](#canary-tokens)
  - [Shodan, Censys, and Thingful](#shodan-censys-and-thingful)
    - [Shodan Guide](#shodan-guide)
      - [Shodan Dorks](#shodan-dorks)
  - [Website cloner](#website-cloner)
  - [Website sandbox](#website-sandbox)
  - [Password OSINT](#password-osint)
  - [Temporary Email](#temporary-email)
  - [VPN](#vpn)
  - [DNS Leak](#dns-leak)
  - [Sock Puppets](#sock-puppets)
    - [Sock Puppets Tutorials](#sock-puppets-tutorials)
  - [Scams](#scams)
  - [Browser OSINT](#browser-osint)
  - [Browser Plugin](#browser-plugin)
  - [Firefox](#firefox)
  - [Chrome](#chrome)
  - [Search Engines List](#search-engines-list)

---

## Starting point

- [Training](01_training.md)

- [OSINT Guide](02_guide.md)

- [Cherrytree Template](template/README.md)

- [OSINT - Beware. Your data is out there.](presentation/README.md)

---

## OSINT Bookmarks

- [OSINT Combine Bookmarks](https://www.osintcombine.com/osint-bookmarks)

---

## External Resource

---

### Tools list

- [Intel Techniques](https://inteltechniques.com/tools/)

- [OSINT Techniques](https://www.osinttechniques.com/osint-tools.html)

- [Technisette](https://technisette.com/p/tutorials)

- [Cyber Detective](https://github.com/cipher387/osint_stuff_tool_collection)

- [OSINT4ALL](https://start.me/p/L1rEYQ/osint4all)

- [Curated List](https://github.com/jivoi/awesome-osint)

- [OSINT Link](https://osint.link/)

- [Aware Online](https://www.aware-online.com/en/osint-tools/)

- [Photo OSINT](https://start.me/p/0PgzqO/photo-osint)

---

### Resources

- [TCM](https://github.com/TCM-Course-Resources/Open-Source-Intellingence-Resources)

- [OSINT Framework](https://osintframework.com/)

- [OSINT Framework DE](https://osintframework.de/)

- [Technisette](https://technisette.com/)

- [OSINT Dojo](https://www.osintdojo.com/resources/)

- [OSINT CURIOUS](https://osintcurio.us/)

- [Yoga](https://yoga.osint.ninja/)

---

### Videos

- [TCM - Open-Source Intelligence (OSINT) in 5 Hours - Full Course - Learn OSINT!](https://www.youtube.com/watch?v=qwA6MmbeGNo)

- OSINT Dojo - <https://www.youtube.com/c/OSINTDojo>

- OSINT Curious - <https://www.youtube.com/c/TheOSINTCuriousProject>

- Network Chuck - Instagram OSINT - <https://www.youtube.com/watch?v=NWyqSbnsvGU>

- David Bombal - OSINT: You can't hide - <https://www.youtube.com/watch?v=ImWJgDQ-_ek>

- STOK - 10+ Free OSINT tools (secure yourself today!) - <https://www.youtube.com/watch?v=z6ghArAWwWc>

- Sumsub - How to Stalk People Effectively and Legally Through OSINT - <https://www.youtube.com/watch?v=lF3yQFtYRBY>

- Penn State - OSINT The Art of Finding Information on Anyone - <https://www.youtube.com/watch?v=SvL9bpsY-ZQ>

- Benjamin Strick - Bendobrown - OSINT At Home - <https://www.youtube.com/playlist?list=PLrFPX1Vfqk3ehZKSFeb9pVIHqxqrNW8Sy>

- conINT - <https://www.youtube.com/c/conINT_io>

---

### Solved OSINT Challenges

- 0x4rkØ - Solved OSINT Challenges - <https://www.youtube.com/playlist?list=PLc_hdO4HVYGCg21E7lSQY6UltFigzwbbw>

---

## Book

- OSINT Handbook 2020 - [link](https://i-intelligence.eu/uploads/public-documents/OSINT_Handbook_2020.pdf)

- OSINT Handbook 2020 (local) - [link](OSINT_Handbook_2020.pdf)

---

## Tracelabs CTF

- [Tracelabs CTF](https://www.tracelabs.org/initiatives/search-party)

- [Notes](TraceLabs/README.md)

---

## Challenges

- <https://hacktoria.com/>

- [Hacktoria Notes](hacktoria/README.md)

- <https://tryhackme.com/>

- [TryHackMe Notes](tryhackme/README.md)

- <https://investigator.cybersoc.wales/>

- <https://ctf.cybersoc.wales/>

- <https://www.geoguessr.com/>

- <https://sourcing.games/>

---

## Local IP

- `http://ipinfo.io/ip`

---

## VMs

- Tracelabs OSINT VM - <https://www.tracelabs.org/initiatives/osint-vm>

- TraceLabs OSINT VM Installation Guide - <https://download.tracelabs.org/Trace-Labs-OSINT-VM-Installation-Guide-v2.pdf>
  
- ThreatPursuit-VM - <https://github.com/mandiant/ThreatPursuit-VM>
  
- REMnux - <https://docs.remnux.org/install-distro/get-virtual-appliance>
  
- Genymotion - <https://www.genymotion.com/download/>
  
- CSILinux - <https://csilinux.com/>

- OSINT Combine - <https://drive.google.com/file/d/16T-3_PnNbsXV-IBe5EpT2EVGfkOJWXDD/view?usp=sharing>

---

## Search Engines

- Google - <https://www.google.com>

- Bing - <https://www.bing.com>

- Yahoo - <https://www.yahoo.com>

- Ask - <https://www.ask.com/>

- Aol - <https://www.aol.com>

- Baidu - <https://www.baidu.com/>

- WolframAlpha - <https://www.wolframalpha.com/>

- DuckDuckGo - <https://duckduckgo.com/>

- Yandex - <https://yandex.com/>

---

## Google Dorks

- Google Advanced Search <https://www.google.com/advanced_search>

- Google Hacking Database - <https://www.exploit-db.com/google-hacking-database>

- gbhackers - <https://gbhackers.com/latest-google-dorks-list/>

- google-dork-list - <https://www.boxpiper.com/posts/google-dork-list>

- Google Guide - <http://www.googleguide.com/using_advanced_operators.html> - <http://www.googleguide.com/print/adv_op_ref.pdf>

### Operators

- **filetype:** search your results based on the file extension

- **cache:** This operator allows you to view cached version of the web page.

- **allinurl:** This operator restricts results to pages containing all the query terms specified in the URL.

- **inurl:** This operator restricts the results to pages containing the word specified in the URL

- **allintitle:** This operator restricts results to pages containing all the query terms specified in the title.

- **inanchor:** This operator restricts results to pages containing the query terms specified in the anchor text on links to the page.

- **allinanchor:** This operator restricts results to pages containing all query terms specified in the anchor text on links to the page.

- **link:** This operator searches websites or pages that contain links to the specified website or page.

- **related:** This operator displays websites that are similar or related to the URL specified.

- **info:** This operator finds information for the specified web page.

- **location:** This operator finds information for a specific location.

- 42 Advanced Operators - <https://ahrefs.com/blog/google-advanced-search-operators/>

---

## Dorks

- `recibo vencimento ext:pdf`

- `indexof site:pt`

- `inurl:admin site:pt`

- `password`

- `hackedby`

---

## Image Solve

- Aperisolve - <https://www.aperisolve.com/>

---

## Video Search Engines

- YouTube - <https://www.youtube.com/>

- YouTube DataViewer - <https://citizenevidence.amnestyusa.org/>

- Google Videos - <https://www.google.com/videohp>

- Yahoo Video Search - <https://video.search.yahoo.com>

- Video Reverse - <https://www.videoreverser.com/>

---

## Image Search Engines

- Google Images - <https://images.google.com/>

- Yahoo Images - <https://images.search.yahoo.com/>

- Yandex Images - <https://yandex.com/images/>

- Image Reverse - TinEye - <https://tineye.com/>

- Image Reverse - ezgif - <https://ezgif.com/reverse>

- Pimeyes - <https://pimeyes.com/en>

---

### Image Tools

- Remove Background - <https://www.remove.bg/>

- Cleanup Pictures - <https://cleanup.pictures>

---

## Geolocation Recon

### Maps

- Google Maps - <https://www.google.com/maps>

- Bing Maps - <https://www.bing.com/maps/>

- Yandex: <https://www.yandex.com/maps>

- Baidu: <https://www.map.baidu.com>

- Zoom Earth - <https://zoom.earth/>

- Wikimapia - <https://wikimapia.org>

- Apple Maps: <https://www.apple.com/maps>

- KartaView: <https://www.kartaview.org>

- Dual Maps - <http://data.mashedworld.com/dualmaps/>

### Street View

- Google Street View: <https://www.google.com/maps>

- Mapillary: <https://www.mapillary.com>

### Satelite

- Satelite Tracking - <https://www.n2yo.com/>

- Sentinel Hub - <https://www.sentinel-hub.com/explore/sentinelplayground/>

- Sentinel Hub Playground - <http://apps.sentinel-hub.com/sentinel-playground/>

- Sentinel Hub EO Browser - <https://www.sentinel-hub.com/explore/eobrowser/>

- World Imagery - <https://livingatlas.arcgis.com/>

- World Imagery Wayback - <https://livingatlas.arcgis.com/wayback/>

### Misc tools

- Mountains - <https://peakvisor.com/>

- Sun Calc - <https://suncalc.org>

- Open Infrastructure Map - <https://openinframap.org/>

---

## Geolocation Recon tips and tricks

- Tips, Tricks and Techniques - <https://somerandomstuff1.wordpress.com/2019/02/08/geoguessr-the-top-tips-tricks-and-techniques/>

- Guide to using reverse image - <https://www.bellingcat.com/resources/how-tos/2019/12/26/guide-to-using-reverse-image-search-for-investigations/>

### 3 word location

- what3words - <https://what3words.com/>

---

## Google Alerts

- Google Alerts - <https://www.google.com/alerts>

---

## IOT

- [FCC ID Search](https://www.fcc.gov/oet/ea/fccid)
- [](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm)


- [FCCID.IO](https://fccid.io/)

---

## Brands

- <https://branddb.wipo.int/branddb/en/>

---

## Portugal

- [Public Contracts in Portugal](https://www.base.gov.pt)

- [Publicações Min. Justiça](https://publicacoes.mj.pt/Pesquisa.aspx)

- [Search DRE](https://dre.tretas.org)

- [Penhorados](https://www.pesquisabenspenhorados.com/leiloes-vendas-financas/default.aspx)

- [Automovel - Pedido da Certidão Permanente do Registo Automóvel dos Registos em Vigor](https://www.automovelonline.mj.pt/AutoOnlineProd/FrontOfficeController?action=validaMatricula&url=FrontOfficeController%3Faction%3Dpedidocertidao&contr=FrontOfficeController)

- [VIN Search](https://www.lastvin.com/)

- [Predial](https://www.predialonline.pt/)

- [Sistema de Certificação Energética dos Edifícios / Artigo matricial](https://www.sce.pt/pesquisa-certificados/)

- [DGES](https://www.dges.gov.pt)

- [Seguro](https://www.consumidor.asf.com.pt/servi%C3%A7os/verificar-seguro-atrav%C3%A9s-da-matr%C3%ADcula)

- [Marcas Registadas](https://servicosonline.inpi.pt/pesquisas/main/marcas.jsp?lang=PT)

---

## Find people

- Hunter - <https://hunter.io>

- Phonebook.cz - <https://phonebook.cz/>

- VoilaNorbert - <https://www.voilanorbert.com/>

- Clearbit Connect - <https://connect.clearbit.com/>

- Email Hippo - <https://tools.emailhippo.com/>

- Email Checker - <https://email-checker.net/>

---

## Social Networking Recon

- **theHarvester** - <https://github.com/laramies/theHarvester>
  - `theHarvester -d microsoft.com -l 200 -b baidu`

  - `theHarvester -d eccouncil -l 200 -b linkedin`

  - `theHarvester -f theHarvester_results.xml -b 'baidu,bing,duckduckgo,google,yahoo,netcraft,linkedin,twitter' -l 500 -d somedomain.com`

- Sherlock - <https://github.com/sherlock-project/sherlock>
  - `python3 sherlock satya nadella`

- Social Searcher - <https://www.social-searcher.com/>

- UserRecon - <https://github.com/issamelferkh/userrecon>
  - `./userrecon.sh`

---

### Social Media

- Friends and followers

- Media (pictures, videos, audio)

- Posts/Comments

- Phone numbers/ Dates / Schedules

- Likes / Dislikes

---

### Security questions

- What was your childhood nickname?

- What is the first school you attended?

- What was your first pets name?

- What street did you grow up on?

- What's the ciry where your parents met?

- What was the city you where born in?

- What's the name of your oldest cousin?

---

### Facebook

- StalkFace - <https://stalkface.com/en/>

- Sowdust Github - <https://www.sowsearch.info/>

- IntelligenceX Facebook Search - <https://intelx.io/tools?tab=facebook>

---

### Twitter

- Twitter Advanced Search - <https://twitter.com/search-advanced>

- Twint - <https://github.com/twintproject/twint>

- Botometer - <https://botometer.osome.iu.edu/>

---

### Instagram

- Instaloot - <https://github.com/althonos/InstaLooter>

---

## Username OSINT

- NameChk - <https://namechk.com/>

- WhatsMyName - <https://whatsmyname.app/>

- NameCheckup - <https://namecheckup.com/>

- KnowEM - <https://knowem.com/>

- User search - <https://usersearch.org>

- My Life - <https://www.mylife.com/>

---

## Personal Information

- Social Bearing - <https://socialbearing.com/>

- Peek You - <https://www.peekyou.com/>

- Pipl - <https://pipl.com/>

- Family Tree - <https://familytreenow.com>

- That's Them - <https://thatsthem.com>

- Intelius - <https://www.intelius.com/>

- Sync me - <https://sync.me/>

- True Caller - <https://www.truecaller.com/>

- Rocket reach - <https://rocketreach.co>

- Luscha - <https://www.lusha.com>

---

## Bitcoin

- Bitcoin Whos Who - <https://www.bitcoinwhoswho.com/>

- Bit Ref - <https://bitref.com>

---

## Job Board Recon

- Monster - <https://www.monster.com/>

- Smart Recruiters - <https://www.smartr.me/>

- Linkedin - <https://www.linkedin.com/>

- Xing - <https://www.xing.com/>

- Glassdoor - <https://www.glassdoor.com/>

---

## Search Code

- Search code - <https://searchcode.com/>

---

## Deep/Dark Web Recon

- Dark Nets
  - Friend-2-Friend
    - Very anonymous Peer-2-Peer network
      - <https://freenetproject.org>
      - <https://retroshare.cc/>

  - Privacy Networks
    - Tor

---

### Access

- Tor - <https://www.torproject.org/>
  - Check if Ip is Tor - ExoneraTor - <https://metrics.torproject.org/exonerator.html>

- **Tails** - <https://tails.boum.org/>

- Whonix - <https://www.whonix.org/>

---

### Sites

- <https://iaca-darkweb-tools.com/>

- <https://onionsearchengine.com/>

- <https://thehiddenwiki.org>

---

### Onion sites

- The Hidden Wiki - <http://zqktlwi4fecvo6ri.onion/wiki/index.php/Main_Page> is an onion site that works as a Wikipedia service of hidden websites

- FakeID - <http://fakeidskhfik46ux.onion> is an onion site for creating fake passports

- The Paypal Cent - <http://nare7pqnmnojs2pg.onion> is an onion site that sells PayPal accounts with good balances

---

## Metadata Recon

- strings
  - `strings file`

- On-line - <http://exif.regex.info/exif.cgi>

- exif - sudo apt install exif
  - `exif file`

- metagoofil - <https://github.com/opsdisk/metagoofil> - <https://github.com/laramies/metagoofil>
  - `metagoofil -d certifiedhacker.com -t pdf,doc,xls,ppt,txt -e 200`
  - `metagoofil -o metagoofil_results -u 'Randomize User-Agent' -r 10 -e 45 -l 100 -n 100 -w -t 'pdf,doc,docx,xls,xlsx' -d somedomain.com`

- exiftool - <https://exiftool.org/>
  - `exiftool file`

---

## Email Tracking

- Infoga - <https://github.com/m4ll0k/Infoga>

- EmailTrackerPro - <http://www.emailtrackerpro.com/>

- bitly - <https://bitly.com/>

- Linkly - <https://linklyhq.com/>

## Email Reputation

- Simple Email Reputation - <https://emailrep.io/>

---

## Website Information

- robots.txt

- sitemap.xml

- viewsource

- Measure page quality - <https://web.dev/measure/>

- seo-analyzer - <https://neilpatel.com/seo-analyzer/>

- whatweb - <https://morningstarsecurity.com/research/whatweb>

- wappalyzer - <https://www.wappalyzer.com/>

- Builtwith - <https://builtwith.com/>

- Website Informer - <https://website.informer.com/>

- Web Data Extractor - <http://www.webextractor.com/>

---

## Public Network Footprinting

- <https://mxtoolbox.com>

- <https://dnschecker.org/all-dns-records-of-domain.php>

- <https://dnsspy.io/scan/>

- <https://centralops.net/co/DomainDossier.aspx>

### Network Range

- IANA (Internet Assigned Numbers Authority) - <https://www.iana.org/numbers>

- ARIN  (American Registry for Internet Numbers) - <https://www.arin.net/about/welcome/region/>

- RIPE  () - <https://www.ripe.net/>

---

### Autonomous System Numbers

- IP address into an ASN - <https://www.ultratools.com/tools/asnInfo>

---

### WHOIS and DNS

- **Domain Tools Whois** - <https://whois.domaintools.com/>

- Network Tools - <https://network-tools.com/>

- DNS Stuff - <https://www.dnsstuff.com/freetools>

- Batch IP Converter - <http://www.sabsoft.com/BatchIPConverter.htm>

- WHOIS - <https://who.is/>

- nslookup
  - `nslookup certifiedhacker.com`
    - interactive: set type=a
    - cname: set type=cname

- dmtry
  - `dmitry -i www.certifiedhacker.com`

- dig
  - `dig certifiedhacker.com`
  - `dig yahoo.com mx`
  - `dig yahoo.com SOA`
  - `dig yahoo.com ANY +noall +answer`

- dnsrecon
  - `dnsrecon -d certifiedhacker.com`

- nslookup - <http://www.kloth.net/services/nslookup.php>

---

### DNS Zone Transfer

- dig
  - `dig axfr @nsztm1.digi.ninja zonetransfer.me`

- digi.ninja - <https://digi.ninja/projects/zonetransferme.php>

---

### Reverse DNS Lookup

- Network Tools - <https://www.yougetsignal.com/>

- dnsrecon - <https://github.com/darkoperator/dnsrecon>
  - `dnsrecon -r 162.241.216.0/24`

---

### Traceroute

- Traceroute
  - `traceroute www.certifiedhacker.com`
  - ICMP
    - `traceroute -I`
  - TCP
    - `traceroute -T`

- tcptraceroute
  - `tcptraceroute`

- Path Analyzer Pro - <https://www.pathanalyzer.com>

- VisualRoute  - <https://www.visualroute.com>

---

### Sub-Domain Enumeration

- Domains - gTLD (Generic Top-Level Domain)

- Sub-Domains

- Google - <https://www.google.com>
  - `site:itpro.tv`

- Netcraft Tools - <https://www.netcraft.com/tools/>
  - **Netcraft Site Report** - <https://sitereport.netcraft.com/?url=https://www.eccouncil.org/>
  - **Netcraft Search DNS** - <https://searchdns.netcraft.com/?host=*.eccouncil.org>

- sublist3r - <https://github.com/aboul3la/Sublist3r>
  - `python3  ./sublist3r.py -d domain.com -o domain.com.txt`

- httprobe - <https://github.com/tomnomnom/httprobe>

- **Amass** - <https://github.com/OWASP/Amass>

- crt.sh - <https://crt.sh/>

- **DNS Dumpster** - <https://dnsdumpster.com/>

- **Hacker Target** - <https://hackertarget.com>

- **ipinfo.io** - <https://ipinfo.io>

- Pentest Tools - <https://pentest-tools.com/>

**More Info** - <https://hover.blog/whats-a-domain-name-subdomain-top-level-domain/>

---

### Recon-ng

- **Recon-ng** - <https://github.com/lanmaster53/recon-ng>

---

### Maltego

- Maltego - <https://www.maltego.com/ce-registration/>

---

## Other Footprinting Tools

- Foca - <https://www.elevenpaths.com/innovation-labs/technologies/foca>

- OSINT Framework - <https://osintframework.com/>

- Recon-Dog - <https://github.com/s0md3v/ReconDog>

- Maltego - <https://www.maltego.com/>

- BillCipher - <https://github.com/84KaliPleXon3/BillCipher>

- OSRFramework - <https://github.com/i3visio/osrframework>

- Th3inspector - <https://github.com/Moham3dRiahi/Th3inspector>

- Raccoon - <https://github.com/evyatarmeged/Raccoon>

- orb - <https://github.com/epsylon/orb>

- spiderfoot - <https://github.com/smicallef/spiderfoot>

---

## Wifi

- wigle.net - <https://wigle.net>

---

## WaybackMachine

- WaybackMachine - <https://archive.org/web/>

- Archive.is - <http://archive.is/>

- Cached Pages - <http://www.cachedpages.com/>

- Cached View - <http://cachedview.com/>

- OldWeb.Today - <https://oldweb.today/>

- Time Travel - <http://timetravel.mementoweb.org/>

---

## Canary Tokens

- Canary Tokens - <https://canarytokens.org/generate>

---

## Shodan, Censys, and Thingful

- Shodan - <https://help.shodan.io/the-basics/what-is-shodan>

- Censys - <https://about.censys.io/>

- Thingfull - <https://www.thingful.net/site/about>

---

### Shodan Guide

- [Shodan Guide](shodan/README.md)

---

#### Shodan Dorks

- `Remote desktop country:pt city:"Braga"`

- `winrest port:5901 country:pt`

- `smb contabilidade country:pt`

- `smb series country:pt`

---

## Website cloner

- wget
  - `wget -mkEpnp site`

- HTTrack Website Copier - <https://www.httrack.com/>

---

## Website sandbox

- Urlscan.io - <https://urlscan.io/>

- Browserling - <https://www.browserling.com/>
	
- Wannabrowser - <https://www.wannabrowser.net/>

---

## Password OSINT

- HaveIBeenPwned - <https://haveibeenpwned.com/>

- Hudson Rock - <https://www.hudsonrock.com/threat-intelligence-cybercrime-tools> 

- Dark Radar - <https://investigation.darkradar.com/investigate>

- Breach-Parse - <https://github.com/hmaverickadams/breach-parse>

- Dehashed - <https://dehashed.com/>

- WeLeakInfo - <https://weleakinfo.to/v2/>

- LeakCheck - <https://leakcheck.io/>

- SnusBase - <https://snusbase.com/>

---

## Temporary Email

- 10 minute email - <https://10minutemail.com/>

- 20 minute email - <https://www.20minutemail.com/>

---

## VPN

- ProtonVPN - <https://protonvpn.com/>

- PrivadoVPN - <https://privadovpn.com/>

- Windscribe - <https://windscribe.com>

Always check everything is working correctly by confirming - <https://mylocation.org/>

---

## DNS Leak

- DNS Leak Test - <https://dnsleaktest.com/>

---

## Sock Puppets

- Fake Identity - <https://datafakegenerator.com/>

- Fake Identity - <https://www.fakenamegenerator.com/>

- Fake Photo - <https://thispersondoesnotexist.com/>

- Geolocation extensions - <https://chrome.google.com/webstore/category/extensions>

- Privacy.com - <https://privacy.com/join/LADFC>

---

### Sock Puppets Tutorials

- Intro to Creating an Effective Sock Puppet (wayback archive): <https://web.archive.org/web/20210307173507/https://jakecreps.com/sock-puppets/>

- The Art Of The Sock - <https://www.secjuice.com/the-art-of-the-sock-osint-humint/>

- My Process for Setting up Anonymous Sock Puppet Accounts - <https://garrettmickley.com/sockpuppet-account-creation/>

---

## Scams

- Scam Digger -  <https://scamdigger.com>
- Chain Abuse - <https://www.chainabuse.com/>

---

## Browser OSINT

- <https://webbrowsertools.com/>

- <https://browserleaks.com/>

---

## Browser Plugin

- InVID - <https://weverify.eu/verification-plugin/>

- Google Translate

- Map Switcher

- RevEye

- Vortimo OSINT-tool - <https://www.vortimo.com/>

- Vortimo UI

- EXIF Viewer Pro

- Search by Image - <https://github.com/dessant/search-by-image>

- TinEye Reverse Image Search - <https://tineye.com/>

---

## Firefox

- [uBlock Origin] - <https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/>

- [Multi-Account Containers] - <https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/>

- [Wayback Machine] - <https://addons.mozilla.org/en-US/firefox/addon/wayback-machine_new/>

- [Fireshot] - <https://addons.mozilla.org/en-US/firefox/addon/fireshot/>

- [Translate] - <https://addons.mozilla.org/en-US/firefox/addon/simple-translate/>

- [Video Download Helper] - <https://addons.mozilla.org/en-US/firefox/addon/video-downloadhelper/>

- [Netcraft] - <https://addons.mozilla.org/en-US/firefox/addon/netcraft-toolbar/>

- [IP Address and Domain] - <https://addons.mozilla.org/en-US/firefox/addon/ip-address-and-domain-info/>

- [Shodan] - <https://addons.mozilla.org/en-US/firefox/addon/shodan-addon/>

- [Firefox Relay] - <https://addons.mozilla.org/en-US/firefox/addon/private-relay/>

---

## Chrome

- [Google Translate] - <https://chrome.google.com/webstore/category/extensions>

- [User-Agent Swircher for Chrome] - <https://chrome.google.com/webstore/category/extensions>

- [Wayback Machine] - <https://chrome.google.com/webstore/category/extensions>

- [Fireshot] - <https://chrome.google.com/webstore/category/extensions>

- [Video Download Helper] - <https://chrome.google.com/webstore/category/extensions>

- [Change Geolocation] - <https://chrome.google.com/webstore/category/extensions>

- invid verify

- vortimo osint-tool

- reveye

- tineye

- map switcher

- exif viewer pro

- google translate

- vortimo browser extension

- data miner scraper <https://chrome.google.com/webstore/detail/data-scraper-easy-web-scr/>
https://chrome.google.com/webstore/detail/data-scraper-easy-web-scr/nndknepjnldbdbepjfgmncbggmopgden?hl=en-GB


- hunter.io

- vlc video downloader

- Full Page Screen Capture: <https://chrome.google.com/webstore/detail/gofullpage-full-page-scre/fdpohaocaechififmbbbbbknoalclacl?hl=en-GB>

---

## Ransomware

- <https://www.ransomware.live/>
- <https://www.ransomware.live/map/PT>
- <https://x.com/H4ckManac>
- <https://ransomwatch.telemetry.ltd>
- <https://www.breachsense.com>
- <https://www.hookphish.com>

---

## Search Engines List

1. Dehashed—View leaked credentials.
2. SecurityTrails—Extensive DNS data.
3. DorkSearch—Really fast Google dorking.
4. ExploitDB—Archive of various exploits.
5. ZoomEye—Gather information about targets.
6. Pulsedive—Search for threat intelligence.
7. GrayHatWarfare—Search public S3 buckets.
8. PolySwarm—Scan files and URLs for threats.
9. Fofa—Search for various threat intelligence.
10. LeakIX—Search publicly indexed information.
11. DNSDumpster—Search for DNS records quickly.
12. FullHunt—Search and discovery attack surfaces.
13. AlienVault—Extensive threat intelligence feed.
14. ONYPHE—Collects cyber-threat intelligence data.
15. Grep App—Search across a half million git repos.
16. URL Scan—Free service to scan and analyse websites.
17. Vulners—Search vulnerabilities in a large database.
18. WayBackMachine—View content from deleted websites.
19. Shodan—Search for devices connected to the internet.
20. Netlas—Search and monitor internet connected assets.
21. CRT sh—Search for certs that have been logged by CT.
22. Wigle—Database of wireless networks, with statistics.
23. PublicWWW—Marketing and affiliate marketing research.
24. Binary Edge—Scans the internet for threat intelligence.
25. GreyNoise—Search for devices connected to the internet.
26. Hunter—Search for email addresses belonging to a website.
27. Censys—Assessing attack surface for internet connected devices.
28. IntelligenceX—Search Tor, I2P, data leaks, domains, and emails.
29. Packet Storm Security—Browse latest vulnerabilities and exploits.
30. SearchCode—Search 75 billion lines of code from 40 million projects.
