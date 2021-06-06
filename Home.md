### CLI Commands:
    az resource list --resource-group DevOps

Task 1:
How to create a storage account named DevOps2021?

### Step 1: In the Azure portal, click All services. In the list of resources, type Storage Accounts. As you begin typing, the list filters based on your input. Select Storage Accounts.

### Step 2: On the Storage Accounts window that appears, choose Add.

### Step 3: Select the subscription in which to create the storage account.

### Step 4: Under the Resource group field, select corpdatalod8548984.

### Step 5: Enter a name for your storage account: corpdata8548984n1

### Step 6: For Account kind select: General-purpose v2 accounts (recommended for most scenarios) General-purpose v2 accounts are recommended for most scenarios. General-purpose v2 accounts deliver the lowest per-gigabyte capacity prices for Azure Storage, as well as industry-competitive transaction prices.

### Step 7: For replication select: Read-access geo-redundant storage (RA-GRS) Read-access geo-redundant storage (RA-GRS) maximizes availability for your storage account. RA-GRS provides read-only access to the data in the secondary location, in addition to geo-replication across two regions.


Task 1:
How to create a Virtual Machine on azure?




Task 2:
How to create a a virtual private network that contains three subnets named subnet0, subnet1, and subnet2?


Task:
How to create 


Task :
How to create a storage?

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

### Lab 3: Load Balancer to Distribute Traffic on Two Webservers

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

You can change the parameters in this file:
    
    cat azuredeploy.parameters.json

    az group deployment create -g DevOps --template-file azuredeploy.json --parameters azuredeploy.parameters.json



### Lab 7: Azure DNS

### Lab 8: Azure Policy (Restrict Allowed Locations)

### Lab 9: Azure Pipelines with Ansible

### Lab 10: SQL on a Linux VM (IaaS)

### Lab 11: SQL on a Windows VM (IaaS)

### Lab 12: Elastic Pool Azure Databases (PaaS)

### Lab 13: Express Route (Just an Idea)

### Lab 14: Install OMI Agent on Linux (Monitoring)




 
 