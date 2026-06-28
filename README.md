# 🌐 Azure Enterprise Network Isolation Lab: `A Step-by-Step Story Guide`

![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure Networking](https://img.shields.io/badge/Azure-Networking-0078D4?style=for-the-badge)
![Private Endpoint](https://img.shields.io/badge/Private-Endpoint-005BA1?style=for-the-badge)
![Private DNS Zone](https://img.shields.io/badge/Private-DNS%20Zone-512BD4?style=for-the-badge)
![Azure Storage](https://img.shields.io/badge/Azure-Storage-0089D6?style=for-the-badge)
![App Service](https://img.shields.io/badge/App-Service-68217A?style=for-the-badge)
![Network Isolation](https://img.shields.io/badge/Network-Isolation-success?style=for-the-badge)
![Enterprise Architecture](https://img.shields.io/badge/Enterprise-Architecture-darkgreen?style=for-the-badge)
![Production Ready](https://img.shields.io/badge/Production-Ready-brightgreen?style=for-the-badge)
![Hands-On Lab](https://img.shields.io/badge/Hands--On-Lab-blue?style=for-the-badge)

---
## Overview

Hey there! Welcome to this hands-on project. If you've ever wondered how big tech giants secure their sensitive data from hackers and the public internet while keeping their applications running smoothly, you are in the right place! 

We are going to learn this like a story—simple, logical, and step-by-step. Let's dive in! 🚀

---

## What is Private Endpoint ?

A Private Endpoint is a private IP-based connection that lets you securely access a service through a private network instead of the public internet.

---

## 📖 Chapter 1: The Story of Private Endpoints (Why do we need them?)

Imagine you have a locker full of gold (your **Storage Account** with data), and you have a manager (your **App Service/Website**) who needs to access that gold daily to do business.

---

### The Problem (The Public Highway) 🛑

By default, in the cloud, your locker sits on a `public highway (the internet)`. Anyone can try to knock on its door. Even if you lock it with a key (passwords or SAS tokens), it's still exposed to the public. If hackers find a flaw, or if your keys leak, your gold is vulnerable.

---

### The Solution (The Private Tunnel) 🚇

What if you build a secret underground tunnel directly from your `manager's office to the locker?` No windows, no public roads, no outside visibility. Even if someone searches the whole highway, they can't even *see* your locker. 

That secret tunnel is what we call an **Azure Private Endpoint**. It gives your `storage account a private IP address inside your own network`, removing it completely from the public internet.

---

## 🎯 Chapter 2: Today's Lab Goal

Today, we are going to build this exact secure architecture. We are choosing an **Azure App Service** (acting as our application frontend) and an **Azure Storage Account** (holding an image asset backend) because this is the most common frontend-to-backend setup used in real enterprise production environments.

Our goal is to prove that after our setup:
1. **The Public Internet (Our Laptop)** cannot see or download the file.
2. **Our App Service** can easily fetch and view the file through the private tunnel.

---

## 🛠️ Chapter 3: Step-by-Step Lab Execution

`Let's build this architecture from scratch, step-by-step!`

### Step 1: Create the Azure App Service First
1. Go to the Azure Portal, search for **App Services**, and click **Create Web App**.
2. Name it something unique (e.g., `my-secure-prod-app`).
3. Select **Linux** or **Windows** (depending on your stack) and hit **Review + Create**.


---

### Step 2: Create the Virtual Network (VNet) & Subnets
Now, let's define our secure boundary space.
1. Search for **Virtual Networks** and click **Create**.
2. Name it `prod-vnet` and set the address space to `10.0.0.0/16`.
3. Create **2 distinct Subnets** inside it (separation of concerns):
   * `app-new-subnet` (Address: `10.0.1.0/24`) -> Dedicated only for our App Service outbound traffic.
   * `pe-subnet` (Address: `10.0.2.0/24`) -> Dedicated only for our Private Endpoint tunnel. 

---   

### Step 3: Create Storage Account & Upload Initial Image
Let's set up our asset store.
1. Search for **Storage Accounts** and click **Create**. Name it `endpointstr`.
2. **Important for now:** Under the *Networking* tab, leave **Public access enabled** so we can test the initial state. Click **Review + Create**.
3. Once deployed, go to **Containers**, click **+ Container**, and name it `privatecntr`. Set its public access level to **Private (no anonymous access)**.
4. Upload an image file here (e.g., `Gemini_Generated_Image_skf9eqskf9eqskf9.png`).

---

#### 🔍 Initial Validation (The Open Highway Test)
Copy the URL of the uploaded image and paste it into your laptop's browser. Since we haven't locked the firewall yet, the storage endpoint is reachable from the public internet.

> 📸 *[Insert Screenshot: Showing successful connection or reaching the storage URL from your browser before blocking]*

![access by public ip](./Proof/public-pip.png)

---

### Step 4: Configure Regional VNet Integration

Now, let's tell our App Service to route its outbound traffic through our virtual network instead of the public internet.

1. Open your **App Service** -> Go to **Networking** (under Settings).
2. Click on **VNet Integration** (Outbound traffic) and click **Add VNet**.
3. Select `vnet-endpoint` and choose the subnet we kept for it: `app_subnet`. Click **Connect**.

> 📸 *[Insert Screenshot: Showing steps of Vnet integration]*

![vnet integration](./Proof/vnet-integration.png)

---

### Step 5: Deploy the Private Endpoint (The Tunnel)

Let's build the underground tunnel to the storage account.

1. Open your **Storage Account** -> Go to **Networking** -> Click on the **Private endpoint connections** tab.
2. Click **+ Private Endpoint**.
3. Under *Resource*, make sure the target sub-resource is set to **`blob`**.
4. Under *Virtual Network*, select `prod-vnet` and choose the `pe-subnet`.
5. Under *Configuration*, enable **Integrate with private DNS zone** (This will automatically create `privatelink.blob.core.windows.net` so that the URL seamlessly resolves to a private IP). Click **Create**.

---

### Step 6: Disable Public Access Completely (Locking the Door)

Now that our tunnel is ready, let's close the public highway forever.

1. Go back to your **Storage Account** -> **Networking** -> **Firewalls and virtual networks** tab.
2. Change the network routing from *Enabled from all networks* to **Disabled**.
3. Click **Save**. Now, the storage account is completely invisible to the outside world!

---

## 🧪 Chapter 4: Live Testing & Validation Time!

Now, let's verify if our architecture works exactly like an enterprise production system.

### Test 1: Testing from your Laptop (Public Internet)

Try opening the file URL or hitting it with a curl command from your own personal computer terminal:
```bash
curl -I "[https://endpointstr.blob.core.windows.net/privatecntr/Gemini_Generated_Image_skf9eqskf9eqskf9.png](https://endpointstr.blob.core.windows.net/privatecntr/Gemini_Generated_Image_skf9eqskf9eqskf9.png)"
```
---

**Result**: `HTTP/1.1 403 This request is not authorized to perform this operation.`

Why did this happen? Because you are coming from the public internet, and we explicitly disabled it in Step 6. The firewall rejected you! 🛑

*📸 [Insert Screenshot of your public-403-forbidden.png here]*

![after implementing private endpoint](./Proof/after-implementing-endpoints.png)

---

### Test 2: Accessing the Data Privately (The Grand Finale)

`To access it privately, we need to step inside our App Service using the Kudu Console.`

**🚪 Entering the App Service (Kudu Dashboard)**

1. Go to your App Service (my-app) in the Azure Portal.

2. On the left menu, scroll down to Development Tools and click on Advanced Tools.

3. Click the "Go ->" link. A new browser tab will open (The Kudu Dashboard).

4. On the right side , click on `SSH - Application ` then A black terminal screen will appear at the bottom.

*📸 [Insert Screenshot : Kudu Dashboard]*

![Kudu Dashboard](./Proof/Kudu%20Dashboard.png)

---

## 🛠️ Execution Command 1: DNS Resolution Check (The Magic Alias ✨)

Before fetching data, let's see which path the App Service takes by running:
```bash
nslookup endpointstr.blob.core.windows.net
```

**What happens?** : `You will see that it doesn't point to a public internet IP anymore!`

**The Output**: It shows an alias (CNAME) pointing to `endpointstr.privatelink.blob.core.windows.net` and resolves to a private IP like `10.0.2.x` (an IP from your secure endpoint_sbnt). The Private DNS Zone successfully intercepted the traffic!

*📸 [Insert Screenshot: private ip ]*

![private ip](./Proof/private-ip.png)

---

## 🔐 Generating Secure Private Credentials (SAS URL)

Since the public door is closed, we need a secure token to read the data through the private tunnel:

* Open your Storage Account in the portal -> Go to Containers -> Select privatecntr.

* Click on the ellipsis (...) next to your image file and select Generate SAS.

* Copy the Blob SAS URL. It will look like a long link containing your file path followed by a ?sv=2026... signature token.

## 🛠️ Execution Command 2: Private Handshake Check

Run a curl command to check the response header using the generated SAS URL inside the Kudu terminal:
```bash
curl -I "PASTE_YOUR_COPIED_BLOB_SAS_URL_HERE"
```
(**Note**: Always wrap the URL in double quotes "" so the terminal doesn't break at the & symbols!)

**The Output**: `HTTP/1.1 200 OK 🎉🎉`

**Why did this happen?** The network routing succeeded, the storage firewall recognized the VNet traffic, and the data layer was successfully authorized!

---

## 📥 Downloading and Opening the File Live!

Since a Linux terminal cannot display an actual image directly on a black screen, it will give you a binary stream warning if you try to open it raw. Let's download it cleanly into the Web App storage using the -o (output) flag:
```bash
curl -o downloaded_image.png "PASTE_YOUR_COPIED_BLOB_SAS_URL_HERE"
```

*📸 [Insert Screenshot: creating the fldr]*

![fldr create](./Proof/create-download-fldr.png)

---

## 📂 How to verify and open the file:

* Go back to your Kudu Dashboard page.

* In the top menu, select Tools -> File Manager (or browse directly in the top directory view).

* Click on the site folder, then click on the wwwroot folder.

* You will see your newly saved file: downloaded_image.png.

*📸 [Insert Screenshot: accessing the image]*

![access image](./Proof/access-image.png)



## 💼 Chapter 5: Key Takeaways for Interviews

**Network Isolation vs. Access Control**: Disabling public access protects the infrastructure perimeter, while SAS tokens/RBAC protect the data layer. A secure design implements both.

---

**Why Kudu for Testing?** In enterprise networks, we do not modify firewalls just to check connectivity. We log into native tools inside the network perimeter (like Kudu or Jumpboxes) to ensure absolute data isolation remains unbroken during validation.

---