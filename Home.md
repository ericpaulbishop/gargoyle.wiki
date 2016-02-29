# Gargoyle

**Gargoyle** is Open Source software with advanced tools for monitoring, securing and controlling a home network while remaining easier to use than any default router firmware.

[Development](#development) : [Documentation](https://www.gargoyle-router.com/documentation.php) : [Download](https://www.gargoyle-router.com/download.php) : [Features](#features) : [Forum](https://www.gargoyle-router.com/phpbb/index.php) : [Technology](#technology) : [Website](www.gargoyle-router.com)

## <a name="features"></a>Features
Key features include:
* **Quota Management** by Device, Upload, Download, Date & Time 
* **Quality of Service Management** by Device, IP, Port, & Protocol.
* **Access Restrictions** (and exceptions) by Device, Date, Time, IP, Port, Protocol and/or URL
* **Advertisement Blocking** [new](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=14&t=7249&hilit=adblock)
* **Realtime Monitoring** of
  * Bandwidth by Device, Date, Time, QoS
  * Website visitation and Search terms
* **USB Storage** shared via CIFS, FTP & NFS
* **Languages** Arabic, Chinese, Dutch, English, French, German, Norwegian, Polish, Portugese, Russian, Spanish
* **Email Alerts.**
* **Tor anonymity** for all devices or user selected.
* **Guest WiFi** isolated from private LAN.
* **Secure Management** via web or ssh
* **Support** for:
  * **Internet Connectivity** via almost anything.
  * **Wireless 2.4GHz** (B+G & B+G+N)
  * **Wireless 5GHz** (A & A+N)
  * **USB Printer**
  * **OpenVPN** as client or server
  * **Dynamic DNS** as an alternative to hosting via a static IP
  * **DNS Server** configurable 
  * **Wake on Lan**


## <a name="technology"></a>Technology
Gargoyle is based on [OpenWRT](openwrt.org) and written in a combination of C, JavaScript, Shell script, & CSS

Router Hardware support is based on [openwrt](https://wiki.openwrt.org/toh/start) in the first instance and secondarily on [Gargoyle](https://www.gargoyle-router.com/wiki/doku.php?id=supported_routers_-_tested_routers)

## <a name="development"></a>Development
### Major
Future development effort is directed to the following areas:
* **Automated Test Suite & Upgrade Process**
  1. Automated build process. Evaluate travis-ci
  2. Virtual x86 target as test environment
  3. Robust Preserve Settings function
  4. Robust Backup/Restore function
* **Full IPv6 support.**
* **Captive portal.**
  1. Configurable landing page
  2. Access via username/password

### Underway
The following developments are underway:
* [WiFi Scanner Plugin](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=14&t=8333&hilit=scanner)
* [WiFi Compliance by Country](https://github.com/ericpaulbishop/gargoyle/pull/469)
* [Known Groups](https://github.com/ericpaulbishop/gargoyle/pull/403)
* [Table Sorting](https://github.com/ericpaulbishop/gargoyle/pull/410)
* [GUI update](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=7599)


### User Requests
Popular user requests include:
(ie great development opportunities)
* [Captive Portal](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=633)
* [Assign DNS by Device](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=6837)
* [Quota based on time](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=7497)
* [WiFi Button Support](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=7203)
* [GUI for VLAN config](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=6230)
* [Manual Quota Reset](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=8048)
* [GUI for wired bridge config](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=6341#p25714)
* [Logging suspicious behaviour](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=2676)
* [Different passwords for 2.4GHz & 5GHz](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=5043)
* [GUI disable Firewall and Bandwidth Monitor](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=7460#p31113)
* [he.net support](https://www.gargoyle-router.com/phpbb/viewtopic.php?f=13&t=7423#p30856)