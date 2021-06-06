
###  Task 1: How to create a storage account named DevOps2021?

    Step 1: In the Azure portal, click All services. In the list of resources, type Storage Accounts. As you begin typing, the list filters based on your input. Select Storage Accounts.

    Step 2: On the Storage Accounts window that appears, choose Add.

    Step 3: Select the subscription in which to create the storage account.

    Step 4: Under the Resource group field, select DevOps2021.

    Step 5: Enter a name for your storage account: DevOps2021.

    Step 6: For Account kind select: General-purpose v2 accounts (recommended for most scenarios) General-purpose v2 accounts are recommended for most scenarios. General-purpose v2 accounts deliver the lowest per-gigabyte capacity prices for Azure Storage, as well as industry-competitive transaction prices.

    Step 7: For replication select: Read-access geo-redundant storage (RA-GRS) Read-access geo-redundant storage (RA-GRS) maximizes availability for your storage account. RA-GRS provides read-only access to the data in the secondary location, in addition to geo-replication across two regions.

### Git Commands 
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


### CLI Commands:
    az resource list --resource-group DevOps

### Lab 0: Install Azure CLI on MacOS
    brew update && brew install azure-cli
    az login


### Lab 1: Work with Azure PowerShell (Automation Account)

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

### Lab 5: Backup a Database to a Blob Container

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



### Lab 7: Azure DNS

### Lab 8: Azure Policy (Restrict Allowed Locations)

### Lab 9: Azure Pipelines with Ansible
[Run Anisble Playbook From Azure Devops Release Pipeline](https://dzone.com/articles/run-anisble-playbook-from-azure-devops-release-pip)

    1) Create New Release Pipeline ( I am creating a new Release pipeline with an empty job).

    2) Add Artifacts in Release Pipeline Job

    3) Upload and Configure Secure Key in Stage 1 for Ansible-Playbook Authentication

    4) Change File Permission

    5) Add and Configure the Ansible Task

    6) Save the Release Pipeline and Create a Release To Run the Playbook


### Lab 10: SQL on a Linux VM (IaaS)

    Step 1: Navigate to Azure SQL

    Step 2: Choose Free SQL Server on Ubuntu

    Step 3: Create an Inbound rule to allow port 1433 
            Go to the VM on Azure portal, under setting click on Networking,
            Then add inbound rule to allow destination port 1433
            Has to have higher priority than the DENYALLINBOUND rule

    Step 4: Connect to the Ubuntu VM and run the following commands:

          1. sudo /opt/mssql/bin/mssql-conf setup
          2. sudo systemctl start mssql-server

### Lab 11: SQL on a Windows VM (IaaS)

    Step 1: Navigate to Azure SQL
   
    Step 2: Choose and Create Free SQL Server License: SQL 2019 Developer on Windows Server 2019
   
    Step 3: Use the public IP address to remotely connect to the VM. (Use remote desktop connection)

    Step 4: Use SSMS to connect to the SQL Server on the Windows VM

### Lab 12: Create Azure Key Vault

### Lab 13: Express Route (Just an Idea)

### Lab 14: Install OMI Agent on Linux (Monitoring)




 
 