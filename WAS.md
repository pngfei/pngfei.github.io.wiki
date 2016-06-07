Microsoft Windows Azure Stack Hightlight
    1. Next phase of hybird cloud strategy
    2. Azure and Azure Stack have a standardized architecture - portal, application model and common devops tools
    3. Targeted at enterprises and service providers
    4. Mobile Services is supported

Cloud Resources:
    1. Virtual Machines
    2. Storage Blobs
    3. Virutal Networks
    4. Websites - .net, php, python
    5. Service Fabric Clusters

Personas
    Service Administrator
        - resource providers
        - tenant offers
        - plans
        - services
        - quotas
        - pricing
    Tenant
        - provision, monitor and manage services they have subscribed to, such as Web Apps, Storage and Virutal Machines
        - Tenants can subscribe to multiple offers. Offers can have one or more plans, and plans can have one or more services.
        - Plan a collection of services. Offer is a collection of Plans. One subscription one offer. 
        - Offers are groups of one or more plans that providers present to tenants to buy (subscribe to).

My Comment:
    1. subscriptions, offers and plans are used to deliver services to tenants

WAP Knowledge:
    Each service added to a plan can be configured with quota settings to help you manage your cloud capacity.
        
Q&A:
    1. What is Azure Resource Manager, templates, resource group?
        A: https://azure.microsoft.com/en-us/documentation/articles/resource-group-overview/
    2. Licensing
    3. Only generation 1 VM?
    4. Azure Machine Learning and Azure Data Lake
    5. What is Marketplace items?
    6. What is the Azure Stack marketplace
    7. What is resource group?
    8. When WAP and Windows 2016 commercial?

WAS Hardware Requirement
    1. 16 physical processor cores
    2. 128GB RAM
    3. 5 physical disk drives - one dedicated OS disk(200G), 4 storing data(250G). Dell R630
    4. a cluster of 4 physical server
    5. Windows Server 2016

Concerns:
    1. WAS Licensing

My Azure Account:
pngfei@pngfeizhao.partner.onmschina.cn


References:
    https://azure.microsoft.com/en-us/documentation/azure-stack/
    https://feedback.azure.com/forums/344565-azure-stack
    https://github.com/Azure/AzureStack-QuickStart-Templates
