# Connection to a pollenisator server

Once installed, you should be able to run it using the command

`pollenisator-gui`

If that's not the case, follow the instructions steps once again or refer to the troubleshoot section in the Installation section.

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

![create_pentest](https://github.com/fbarre96/PollenisatorGUI/assets/16072608/957f3ff8-71d1-44b6-9363-ecbc0d737bd1)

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
 
## Dashboard

Once the pentest is setup, you land on the dashboard page.

![Capture_Dashboard](https://github.com/fbarre96/PollenisatorGUI/assets/16072608/01e9a43b-a869-4035-831d-97955b02466b)

This module goal is to show you the pentest global results (number of hosts and vulnerability detected) or eventually start your investigation.

In the image above each zone is delimited in red, here are the numbers described:
1. Pentest results: the number of hostnames and IPs discvered is shown here and underneath is the number of total security defects discovered.
2. Go to Pentest: This button brings you directly to to the "Main View" module in order to start the pentest manually.
3. Start autoscan: this will start a serie of dialog so you can choose which security tools you want to automatically launch, and which computer will serve as the worker. This part enable you to start your recon phase quickly and continuously if you want.
4. Results : below is the table for your pentests findings. You will find here every tagged object and every security defect in the pentest. The other buttons and input are here to help you filter and search for what you want to see.
