# Azure Shell
* It can be accessed from browser
* provided cloud storage to persist files such as ssh keys, scripts and more
* available for both Power-Shell and bash
* We can upload/download file
* We can open files stored in Cloudrive or file share by clicking `{}` and browse the file you want
## Use cases
- Access from any device for short amount of time
- Without installing any plugins or add-ons on your local device
- access from anywhere
## When not to use
- You are intended to keep it open for more than 20 minutes
- need admin permission using sudo
- Need tools that aren't supported in cloud shell
- need storage from different region
- need multiple session at the same time
### Add-ons
- Linux
	- bash
	- zsh
	- sh
	- tmux
	- dig (Flexible tool for interrogating DNS name serversdu)
- Azure tools
	- AzureCLI
	- AzCopy (Azure storage cp utility)
	- Azure Functions CLI
	- Azure Fabric CLI
	- Batch Shipyard  (monitor container-based batch processing and HPC workloads)
	- blobfixer (storage transfer tool)
* Text editor
	* Code
	* Vim
	* Nano
	* Emacs
* Source control
	* git
* Build tools
	* make
	* maven
	* npm
	* pip
* Containers
	* Docker Machine
	* KubeCTL
	* Helm
	* DC/OS Cli
* Databases
	* mysql client
	* postgresql client
	* sqlcmd Utility
	* mssql-scripter
* Other
	*ipython client
	cloud foundry cli
	terraform
	ansible
	chef inspec
	puppet bolt
	Hashicorp packer
	Office 365 cli

# Powershell
1) CMDLET are commands that take object inputs and return object outputs
2) Powershell support alias, pipeline and built in help system

```PowerShell
Get-Command # search for all installed command
Get-Command -Verb Get -Noun File* # get all commands that gets file related things
```

# JSON ARM (JSON Azure Resource Manager) Template
- It is a IAC Tool from Azure
- Declarative syntax
- Automate Deployments
- We can nest it split it in multiple small components 