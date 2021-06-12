### Common Azure Questions 
    1. What is a service endpoint? Why do you use it?
    2. What is an Azure Function App? 
    3. What is an Azure Webhook?
    4. What is the differences between ExpressRoute and VPN Gateway?
    5. What is Azure Spot prices? 
    6. What are reserved instances? 
    7. What are Azure boards?
    8. What are Azure Artifacts? 
    9. What is the difference between public and private preview?
    10. What is Azure Monitor and how do you use it?
    11. What is BYOL (Bring your Own License)? 
    12. What is BYOK (Bring your Own Key)?
    13. What is BYOI (Bring your Own Image)?
    14. What is Azure Market Place?
    15. What is the difference between Azure Load Balancer and Azure Traffic Manager?
    16. What is the differences between Azure Active Directory (AAD) vs Active Directory (AD)?
    17. What is the difference between DNS Zones and Private DNS Zone?
    18. What is the difference between a Subscription and an Organization in Azure?
    19. Give three examples of Cloud Deployment Models in Azure.
    20. What are Event Hubs, Event Grids, and Log Analytics
    21. What is Azure Service Bus?
    22. What is Microsoft Azure Data Box?
   
###  Vertical Scaling vs Horizontal Scaling cloud
    When you scale vertically, it's often called scaling up or down. When you scale horizontally, you are scaling out or in. 
    Cloud Vertical Scaling refers to adding more CPU, memory, or I/O resources to an existing server, or replacing one server with a more 
    powerful.

![vertical scaling vs horizontal scaling cloud](https://www.section.io/assets/images/blog/featured-images/horizontal-vs-vertical-scaling-diagram.png)

###  Task 1: How to create a storage account named DevOps2021?

    Step 1: In the Azure portal, click All services. In the list of resources, type Storage Accounts. As you begin typing, the list filters based on your input. Select Storage Accounts.

    Step 2: On the Storage Accounts window that appears, choose Add.

    Step 3: Select the subscription in which to create the storage account.

    Step 4: Under the Resource group field, select DevOps2021.

    Step 5: Enter a name for your storage account: DevOps2021.

    Step 6: For Account kind select: General-purpose v2 accounts (recommended for most scenarios) General-purpose v2 accounts are recommended for most scenarios. General-purpose v2 accounts deliver the lowest per-gigabyte capacity prices for Azure Storage, as well as industry-competitive transaction prices.

    Step 7: For replication select: Read-access geo-redundant storage (RA-GRS) Read-access geo-redundant storage (RA-GRS) maximizes availability for your storage account. RA-GRS provides read-only access to the data in the secondary location, in addition to geo-replication across two regions.

### Git Commands 
    1. Git init (To create a new repo) (Create a new repo (locally) 
    # git init

    2. Git clone (To clone a repo)
    # git clone https://github.com/kabary/devops

    3. Git log (To show history of commits)
    # git log

    4. Git commit (To commit changes)
    # git commit -m “A new File has been added”

    5. Git add ( To add new files)
    # git add file(s) or to add all 
    # git add file1.txt
    # git add .

    6. Git push (to upload local repository content to a remote repository)
    # git push origin main 

    7. Git pull (to update the local version of a repository from a remote)
    # git pull 

    8. Git stash (Save commits for later)
    # touch file99
    # git add file99
    # git status
    # git stash
    # git status 
    # git stash pop
    # git status

    9. Git diff (To compare commit, branches, files, and more, often used with got log and git status)
     To view differences between two commits
     # git diff commit-id1 commit-id2
     You get the commit id from the git log.

    10. Git merge (Merge two branches together)
     # git merge br1
     # git merge origin/br2

     11. Git branch 
     (To create a new branch)
     # git branch newbranch
     (To delete a branch)
     # git branch -D branch_name
     # git remote -v
     # git push -u <remote> <branch-name>

     12. Git remote ( to show you what are you connected to)
     # git remote -v (to see your remote repo)
     
     13. Git checkout (to switch between branches)
     # git checkout branch_name
     # git branch br2
     # git checkout main
     # git branch

      14. Git blame (Only operates on individual files, very good tracking command for Git. git blame shows the author information of each 
      line of the roject's last modified source file)
      # git blame <file-name>

     15. How do you resolve a git conflict?
     [Resolve a git conflict](https://opensource.com/article/20/4/git-merge-conflict)
     Git can handle most merges on its own with automatic merging features. A conflict arises when two separate branches have made edits to 
     the same line in a file, or when a file has been deleted in one branch but edited in the other. Conflicts will most likely happen when 
     working in a team environment.

     Git gives a clue to resolving conflicts in its error message. It says Merge conflict in [filename1], so you know there is a problem with 
     that file. Then it says fix conflicts and then commit the result, so if you follow directions, edit the file, then commit it, everything 
     should work fine


    **"Example 1"**
    #echo "# devops" >> README.md
    #git init
    #git add README.md
    #git commit -m "first commit"
    #git branch -M main
    #git remote add origin https://github.com/kabary/devops.git
    #git push -u origin main

    **"Example 2"**
    #git checkout br2
    #git branch
    #touch file7
    #git add file7
    #git status
    #git commit -m "Adding File7" 
    #git status
    #git push -u remote br2
    #git remote -v 
    #git push -u https://github.com/kabary/devops
    #git status

   **"Example 3"**
    #git status
    #git add *.sh
    #git status
    #git commit -m "Adding all RHCE files" 
    #git status 
    #git push -u origin main
    #git status


### CLI Commands:
    az resource list --resource-group DevOps

### Lab 0: Install Azure CLI on MacOS
    brew update && brew install azure-cli
    az login


### Lab 1: Work with Azure PowerShell (Automation Account)
    
    Step 1: Create an Automation Account
    Step 2: Create a PowerShell Runbook
    Step 3: Save and then you can test using the "Test Pane"
    Step 4: Publish the runbook (to become available)
    Step 5: Link it to a schedule (Create it first)

    $connectionName = "AzureRunAsConnection"
    try
    {
        # Get the connection "AzureRunAsConnection "
        $servicePrincipalConnection=Get-AutomationConnection -Name $connectionName         

        "Logging in to Azure..."
        Add-AzureRmAccount `
            -ServicePrincipal `
            -TenantId $servicePrincipalConnection.TenantId `
            -ApplicationId $servicePrincipalConnection.ApplicationId `
            -CertificateThumbprint $servicePrincipalConnection.CertificateThumbprint 
    }
    catch {
         if (!$servicePrincipalConnection)
         {
             $ErrorMessage = "Connection $connectionName not found."
              throw $ErrorMessage
    } else{
              Write-Error -Message $_.Exception
              throw $_.Exception
          }
    } 

    Restart-AzureRmVM -ResourceGroupName DevOps -Name vm1


### Lab 2: VNetA to VnetB Peering (Across Different Subscriptions)

    Step 1: Invite a User to your AD Tenant (For Both Subscriptions)
    Step 2: Give Network Contributor role Access (IAM) to the Resource Group (For Both Subscriptions)
    Step 3: Make sure the address spaces of both Vnets is not over lapping 
    Step 4: Create a peering A2B and include the resource ID of the Vnet of the other Subscription
    Step 5: From the other subscription Create a peering B2A
    Step 6: Test using ping for private IP addresses.

### Lab 3: Create a Load Balancer to distribute Traffic to two webservers 🥇
 
    Prerequisites: Create the following three virtual machines (all Ubuntu and in the same Vnet)
    1. Create a virtual machine named jumpbox that will have a public IP address  
    2. Create a virtual machine named webserver1 that will NOT have a public IP address (only private)
    3. Create a virtual machine named webserver2 that will NOT have a public IP address (only private)

    Step 1: On Azure, navigate to webserver1 and allow inbound port 80
    Step 2: On Azure, navigate to webserver2 and allow inbound port 80
    Step 3: Connect to jumpbox (using the public IP) and then SSH to webserver1 (using the private IP address)
    Step 4: Become root by running the following command:
           sudo su -
    Step 5: Install Apache WebServer using the following command:
           apt-get install -y apache2
    Step 6: Run the following command to edit index.html:
           echo "I am Web Server One" > /var/www/html/index.html
    Step 7: Repeat Step 3, 4, 5, and 6 but use webserver2 this time around 
           when repeating Step 6, run the following command instead:
           echo "I am Web Server Two" > /var/www/html/index.html
    Step 8: On Azure, Create a Public Load Balancer named PLB1
    Step 9: From PLB1, create a Health Probe named probe1 (Use protocol TCP & Port 80)
    Step 10: From PLB1, create a Backend Pool named bpool that includes choose webserver1 and webserver2 virtual machines
    Step 11: From PLB1, create a load balancing rule named loadbrule1 (use TCP Protocol, Port 80, Backend Port 80, and probe1)
    Step 12: On your browser, type in the public IP address of your load balancer PLB1 and hit Enter.
             Hint: Use Incognito Mode 
             Sometimes you will see a response from webserver1 and other times you will get a response from webserver2
             That means, the load balancer is working!!!! 💯 

### Lab 4: Migrate a Database to Azure
    step 1: We need to create a new azure sql database "single database"
    step 2: You can download DMA (Data Migration Assistant) 
    step 3: Use DMA to migrate local database to Azure

    *** Option 2: You can right click --> Tasks --> Deploy Database to Azure ***
    *** Option 3: Use DMS (Data Migration Services) ***


## Lab 5: Create a Database Backup to a Blob Container (Backup to URL / IaaS)
    Solution:
    Step 1: Create a Storage Account
    Step 2: Create a a Container (Blob)
    Step 3: Navigate to your Container and Under Settings, Click on Shared Access Signature (SAS)
    Step 4: Generate SAS Token and URL
    Step 5: Choose any Database on sqlonvm1 and Backup to the Container using the SAS URL
    Step 6: Observe the Database is backed up in your blob container.

### Lab 6: Create a VM using an ARM Template
    az group deployment create -g MyResourceGroup --template-file azuredeploy.json \
    --parameters "{ \"location\": { \"value\": \"westus\" } }"

    git clone https://github.com/Azure/azure-quickstart-templates    

    cd azure-quickstart-templates

    az resource list

    az resource list --resource-group DevOp

    cd 101-vm-simple-linux/

    cat azuredeploy.json

**You can change the parameters in this file:**
    
    cat azuredeploy.parameters.json

    az group deployment create -g DevOps --template-file azuredeploy.json --parameters azuredeploy.parameters.json



### Lab 7: Create an Azure Policy to Only Restrict Deployments to Canada Central

    Solution:
    Step 1: Create a new Azure Policy Definition (Allowed Locations)
    Step 2: Assign in to a Resource Group (For Example: DP300)
    Step 3: Test the Policy by trying to deploy a resource outside Canada Central

### Lab 8: Azure Pipelines with Ansible
[Run Ansible Playbook From Azure Devops Release Pipeline](https://dzone.com/articles/run-anisble-playbook-from-azure-devops-release-pip)

    1) Create New Release Pipeline ( I am creating a new Release pipeline with an empty job).

    2) Add Artifacts in Release Pipeline Job

    3) Upload and Configure Secure Key in Stage 1 for Ansible-Playbook Authentication

    4) Change File Permission

    5) Add and Configure the Ansible Task

    6) Save the Release Pipeline and Create a Release To Run the Playbook


### Lab 9: SQL on a Linux VM (IaaS)

    Step 1: Navigate to Azure SQL

    Step 2: Choose Free SQL Server on Ubuntu

    Step 3: Create an Inbound rule to allow port 1433 
            Go to the VM on Azure portal, under setting click on Networking,
            Then add inbound rule to allow destination port 1433
            Has to have higher priority than the DENYALLINBOUND rule

    Step 4: Connect to the Ubuntu VM and run the following commands:

          1. sudo /opt/mssql/bin/mssql-conf setup
          2. sudo systemctl start mssql-server

### Lab 10: SQL on a Windows VM (IaaS)

    Step 1: Navigate to Azure SQL
   
    Step 2: Choose and Create Free SQL Server License: SQL 2019 Developer on Windows Server 2019
   
    Step 3: Use the public IP address to remotely connect to the VM. (Use remote desktop connection)

    Step 4: Use SSMS to connect to the SQL Server on the Windows VM

### Lab 11: Azure DNS
[Quickstart: Create an Azure private DNS zone using the Azure portal](https://docs.microsoft.com/en-us/azure/dns/private-dns-getstarted-portal#:~:text=To%20start%20hosting%20your%20domain,resolve%20records%20within%20the%20zone.)

    step 1: create a virtual machine.
    step 2: create a private DNS zones; for example, pzone.ism.com
    step 3: add a record set "name" and "Type" 
     A - Alias record to IPv4 address
     CNAME - Link your subdomain to another record.
     TXT - Text record type
    step 4: under Settings add Virtual network links "link to the virtual network".

### Lab 12: Create an Ubuntu VM with a Customer Managed Key (Azure Key Vault)

    az keyvault secret show --name "ExamplePassword" --vault-name "<your-unique-keyvault-name>" --query "value"

    Step 1: Create an Azure Key Vault

    Step 2: Grant the "Key Vault Administrator" Role to your account from IAM (Access Control)

    Step 3: Generate a new key

    Step 4: Create a Disk Encryption Set

    Step 5: Use the Disk Encryption Set that created from the previous step to create the Windows 2019 Datacenter VM 

### Lab 13: Express Route (Just an Idea)
![Configuration](https://i.ibb.co/8KwTLbX/Snip20210606-223.png)
![Express Route - ISP](https://i.ibb.co/7nLJ5Hw/Snip20210606-224.png)


### Lab 14: Install OMI Agent on Linux (Monitoring)
    step 1: Create a new Log Analytics workspace.
    step 2: click on Log Analytics workspaces and choose virtual machine.
    step 3: choose the virtual machine and click on connect.
    step 4: ssh to the virtual machine and type ps -e | grep agent to see the omsagent installed.

### Lab 15: Implement a Disaster Recovery Solution for a Linux VM

    Solution:
    Step 1: Navigate to VM1 Virtual Machine.
    Step 2: Under Operations, Select Disaster Recovery
    Step 3: From Basics > Target region, select the target region.
    Step 4: Select Review + Start replication.
    Step 5: Do a Test FailOver
    Step 6: Do an Actual FailOver! 🦝 


 ### Lab 16: Azure PowerShell Tutorial
[Azure PowerShell Tutorial](https://www.youtube.com/watch?v=LbGNQVbb_VI&ab_channel=AdamMarczak-AzureforEveryone)

    1. What are the types of azure powershell “Two basic Module bundles”?
    AzureRm					“Old Version”
    Az  (new modules; recommended)		“New Version”

    2. What is Powershell ISE?
    Windows PowerShell Integrated Scripting Environment (ISE)

    3. PowerShell in Visual Studio Code
      https://code.visualstudio.com/docs/languages/powershell
     
    4. To run Shell azure

    5. How to install Az and modules?
    Install-Module Az -Force -AllowClobber
    Import-Module Az

    6.How to show commande?
      (Shortcut to show the list control + space)

    7. How to connect to Azure?
    connect-AzAccount

    8. How to show what kind of environment you are login right now?
    Get-AzContext

    9. How to show the type of your subscription?
    Select-AzSubscription -Subscription “Visual Studio Enterprise - MPN”

    10. How to list all the resource groups?
    Get-AzResourceGroup 

    11. How to list all the resource groups in a format way?
    Get-AzResourceGroup | format-Table
    Get-AzResourceGroup | format-List
    Get-AzResourceGroup | format-Wide

    12. How to export your result to csv format?
    Get-AzResourceGroup | Export-Csv

    13. How to show a pop window on your screen?
    Get-AzResourceGroup | Out-GridView
    Get-AzResourceGroup | Out-GridView -PassThru

    14. How to use select to show specific results or a subset of azure resource group?
    Get-AzResourceGroup | select ResourceGroupName, Location 

    15. How to filter your result in azure powershell?
    Get-AzResourceGroup | Where-Object { $_.Location -eq ‘northeurope’ } 
    Get-AzResourceGroup | Where-Object { $_.Location -eq ‘northeurope’ }  | select ResourceGroupName, Location 

    16. How to create a new resource group?
    New-AzResourceGroup -Name amdemo -Location ‘North Europe’

    17. How to create a new Virtual Machine?
    New-AzVM -ResourceGroupName amdemo -Location ‘North Europe’ -Name vmdemo -Image UbuntuLTS 
 
    18. How to create 10 storage using Visual Studio Code or powershell?
    #rg = “amdemo”
    for ($i in 1...10) {
     New-AzStorageAccount -ResourceGroupName $rg -Name “amdemostorage$i”  -SkuName Standard_LRS  -Location ‘North Europe’ -AsJob
    }

     ***** -AsJob is to the command in the background *****

 