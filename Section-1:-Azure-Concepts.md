# Section 1: Azure Concepts

### Setting Budgets
- Head to the Subscriptions tab in the burger menu (NOTE: If it's not there, go to All Services and search for it)
- Select your subscription to bring up the overview. 
- To add a budget go to Cost Management -> Budgets -> Add
    - To create one at a resource group-level, you can add a filter to filter down beyond the scope into specific filter options (i.e. resource groups)
    - Give the budget a name, reset period, creation, and expiration date.
    - When you enter "amount", this will alert you when the budget hits the target value. Hit next.
      - When the budget hits the target amount, it does not stop charging, only notifies you. This next page lets you set conditions for alerting - i.e. when you reach 50% of your target value, send a notification via the action group (you can make it send a text, email, whatever)
      - With the "forcasted cost" type, you can have it send you an alert when the resource is set to reach the target value (i.e. you have a VM that costs a dollar a day, it will alert you the next time the forecast is recalculated even if it hasn't hit that target yet)
      - The alert recipients email field is MANDATORY - these will come from "azure-noreply@microsoft.com"
- Now, go to Subscriptions -> select your Subscription -> Settings -> Resource Providers -> select Microsoft.Insights as the provider, and hit next.
- It is a good idea to create an Action Group so that you are notified of budget alerts. Go back to Budgets and edit the budget, and go to Manage Action Groups, and create a new one. You will need a Resource Group to target, so make one if you haven't already. Give the Action Group a name, and a display name, and it next.
  - The notifications step is optional, but here you can set it to notify users of a certain role, or to send push notifications via email/SMS. Hit next.
  - On the Actions page, you can set automations that trigger when the conditions for your Action Group are met. This step is also optional. Same with the next page, Tags.
- Once your Action Group is created, edit the Budget and add the Action Group to your conditions.

### Azure Services
- Core Services
  - VMs
    - Infrastructure as a Service (IaaS)
    - Windows or Linux
    - Can be remotely connected to via RDP or SSH
    - Can be placed on a virtual network, arranged in "availability sets", placed behind load balancers
  - Virtual Networking
  - Storage
  - Identity Services (Microsoft Entra)
- Virtual Machine Abstractions
  - Other services in Azure that are made up of VMs behind the scenes
    - Azure Batch service lets you run large scale paralell jobs 
      - Can have hundreds of VMs performing the same tasks
    - Scale Sets allow you to automatically scale VMs in and out
    - Containers like Azure Kubernetes Service (AKS)
      - 
