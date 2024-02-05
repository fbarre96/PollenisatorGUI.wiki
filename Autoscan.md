
### Autoscan (Optional)

Autoscan is a feature that will automatically launch tools queued for execution. The number of parallel tool execution, allowed commands and whether or not new tools will be automatically queued is customizable. The tools queued are executed on **"workers"**. any computer/docker can be registered as a pollenisator worker.

If you chose the autoscan option, the following dialog may open:

![worker_choose](https://github.com/fbarre96/PollenisatorGUI/assets/16072608/02cca142-a44f-4360-b306-64be48086af0)

This dialog only occurs when there is no worker yet on the pentest, which will likely be the case here. It allows you to start a worker with 3 options:
1. **Use this computer** : the system where you install the GUI will be used (exegol here). **WARNING** If you choose this option, any pentester that is allowed on your pentest will be able to execute anything he wants on a worker, so it is highly recommended to use this option in a virtual machine or container only (or trust your teammates).
2. **inside a preconfigured docker on the server**: If you choose this option and the server allows it (docker is installed and pollenisator does not run inside a docker), the server will try to start the Pollenisator-Worker docker (https://hub.docker.com/r/algosecure/pollenisator-worker) and register it as a worker.
3. **Inside a preconfigured docker locally)** : If you have docker installed and you are not running pollenisatorGUI in a docker container, you can use this button to pull and start the Pollenisator-Worker docker locally (https://hub.docker.com/r/algosecure/pollenisator-worker). 

If you are following this quickstart guide and you are running an exegol container as a host, you can choose the first option **use this computer**.

The next step is to acknowledge/modify the tools installed in the worker system, this window may be skipped if all tools are installed.
 
![local_tools_available](https://github.com/fbarre96/PollenisatorGUI/assets/16072608/ebd50cb5-b126-4231-b99f-497d826f2ac0)

In my setup, almost all the commands registered in my pentest Cheatsheet are installed in the exegol full setup except for the Knockpy, bluekeep, runfinger, nikto, sshscan and crtsh.
If you want to install these tools you can do it now, or if one of these is installed and not detected, you can indicate its local path by double clicking on the line and typing the path or alias you want to use.

Let's keep it this way and press "OK".

#### Auto scan options

![Autoscan_configuration](https://github.com/fbarre96/PollenisatorGUI/assets/16072608/7c6b7da4-c54d-481b-a918-0038ea0e5f4d)

On the next dialog, you can configure the autoscan. To allow a command to be run by the worker, you just select it and the press OK.
The other important component here is the switch above **"Continuously queue selected command(s)"**. If enabled, each time a pentest object (like a IP, a scope, a computer, a port etc.) is added to the pentest, the commands registered in all cheatsheet applying to this pentest object will be queued automatically.

For our LAN pentest, let's say that I want to perform the host and port recon automatically on each scope or host that is added.

![recon_tools](https://github.com/fbarre96/PollenisatorGUI/assets/16072608/6e18f81e-9d19-4817-b3a4-5cfde443225e)

1. type "recon" inside the Category filter, press enter
2. click on ALL to select all of them.
3. click on the switch to "Continuously queue selected command(s)" because I will add discovered scopes to my pentest.
4. click ok

After this, the "start autoscan" button in the dashboard should become "stop autoscan", indicating that one is running.

let's check in the scan module:
![scan_module](https://github.com/fbarre96/PollenisatorGUI/assets/16072608/7bc26d7d-1de1-47d0-a809-180c938794b8)

You see here 3 commands are running, DNSrecon, nmap.tcp and Nmap.all.tcp.
For more options here, consult the "Scan" module.

