For the Quick Start exemple, let's say you are a pentester in an LAN / internal network pentest situation.
Let's assume that you have installed PollenisatorGUI inside an exegol container (https://github.com/ThePorgs/Exegol)
Let's say the client is **ecorp** and the report shall be written in english.

The prerequisites are:
1. **Having a up and running pollenisator server listening** (see https://github.com/fbarre96/Pollenisator)
2. **Installation of the PollenisatorGUI is already done**

Run the `pollenisator-gui` command to start the pollenisator graphical Client.
(If that's not the case, follow the instructions steps once again or refer to the troubleshoot section in the Installation section.)

# Connection to your pollenisator server


![Connection_dialog](https://github.com/fbarre96/PollenisatorGUI/assets/16072608/178c6ba6-40d9-45c6-b18e-4215e5ad7b9b)

A connection dialog will appear, asking you for:
* **host** : the hostname or IP of the pre-installed pollenisator server (if not done yet, refer to https://github.com/fbarre96/Pollenisator)
* **port** : the port of pollenisator on the server (default is 5000)
* **https** : Switch it on if the pollenisator API is configured for https
* **login** : Your login as communicated by the administrator. If the installation is fresh, use admin.
* **password** : Your password. If the installation is fresh, use admin as password

# Pentest Manager

Once logged in, the pentest manager opens automatically

![pentest_manager](https://github.com/fbarre96/PollenisatorGUI/assets/16072608/bd877137-c639-4926-a837-857836edef29)

Here you can:
* Create a new pentest / Duplicate an existing one
* Connect to a pentest
* Export/import a Pollenisator pentest

## Create a pentest

To create a pentest you have to be in the pentest manager. 
If not open, Ctrl+O or File->Pentest Manager

Then click on **Create new Pentest**.

The following window opens:

![create_pentest_filled](https://github.com/fbarre96/PollenisatorGUI/assets/16072608/01cc2517-fe7d-4960-bed3-3cd1a759e97c)

Here you can fill many information, here is what they are:
* **Pentest name** : The pentest cosmetic name, it will appear on the Pentest manager list.
* **Mission name** : It is only used as a data for the report generation, choose something generic
* **Client's name**: It is only used as a data for the report generation
* **Report language**: This is fully depending on the report templates that exists on the server. Only defects written in this language will be searched whenever a defect is searched.
* **Pentest type**: The option available are editable in the global settings of pollenisator. It allows to restrict the defects and cheatsheets loaded.
* **Starting and Ending**: the starting and ending date of the pentest engagement. This will limit scans only to this date time interval.

* **Scope**: The initial scope of the pentest engagement. It should be IPs, hostnames or range of IPs in the X.X.X.X/YY format

* **Pentester search**: Search for other collaborators on this pentest, only those selected here plus yourself and admins will have access to this pentest. You can add pentesters laters in the settings.

* **Settings** (CAUTION): Those settings will expand the scope of the engagement automatically if selected.
  * **Add domains whose IP are in scope** :   If selected, pollenisator will perform a DNS lookup on each domain name that will be added to the pentest (with nmap, Reverse DNS lookup, sub-domaine bruteforce etc.). If the DNS reply match a IP range scope, it will be added to the scope.
  * **Add domains who have a parent domain in scope**:  If selected, all domains found will be checked against existing scope to see if there is a parent domain in scope. Exemple: if your scope is mydomain.com and you find the subdomain sub.mydomain.com with a subdomain bruteforcer, sub.mydomain.com will be added to the scope.
  *  **(WARNING) Add all domains found** : If selected, all domains found though the engagement will be considered in scope.
 
## 1st step : Start recon phase

For the scope section, I supplied the Network range in which my computer was. We can add more later as we discover other networks.

Now the dashboard is open. Here we have two choices:
1. start an autoscan to perform the recon command for us, and  click on "Start auto scan"
2. do everything yourself and click on "Go to pentest".

### (Optionnal) Autoscan

Autoscan is a feature that will automatically launch tools queued for execution. The number of parallel tool execution, allowed commands and whether or not new tools will be automatically queued is customizable. The tools queued are executed on **"workers"**. any computer/docker can be registered as a pollenisator worker.

If you chose the autoscan option, the following dialog may open:

![worker_choose](https://github.com/fbarre96/PollenisatorGUI/assets/16072608/02cca142-a44f-4360-b306-64be48086af0)

This dialog only occurs when there is no worker yet on the pentest, which will likely be the case here. It allows you to start a worker with 3 options:
1. **Use this computer** : the system where you install the GUI will be used (exegol here). **WARNING** If you choose this option, any pentester that is allowed on your pentest will be able to execute anything he wants on a worker, so it is highly recommended to use this option in a virtual machine or container only (or trust your teammates).
2. **inside a preconfigured docker on the server**: If you choose this option and the server allows it (docker is installed and pollenisator does not run inside a docker), the server will try to start the Pollenisator-Worker docker (https://hub.docker.com/r/algosecure/pollenisator-worker) and register it as a worker.
3. **Inside a preconfigured docker locally)** : If you have docker installed and you are not running pollenisatorGUI in a docker container, you can use this button to pull and start the Pollenisator-Worker docker locally (https://hub.docker.com/r/algosecure/pollenisator-worker). 

If you are following this quickstart guide and you are running an exegol container as a host, you can choose the first option **use this computer**.


