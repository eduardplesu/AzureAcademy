# Lab 02 – Scalabilitate și stocare în Microsoft Azure

> [!IMPORTANT]
> Acest laborator folosește resurse create anterior (VM-ul din Lab 01).  
> Valorile și credențialele sunt destinate exclusiv mediului de laborator.

---

## 🎯 Obiective

| # | Obiectiv |
|---|----------|
| 1 | Să scalezi vertical o mașină virtuală (schimbarea tipului de VM) |
| 2 | Să atașezi un disk de date suplimentar (Managed Disk) și să îl configurezi în Windows |
| 3 | Să creezi și să explorezi un container Blob cu acces public și link direct în browser |
| 4 | Să te conectezi la un container folosind SAS prin Azure Storage Explorer |
| 5 | Să creezi un file share în Azure Files și să îl mapezi în VM ca unitate de rețea |

---

## ✅ Prerechizite

- [x] Subscription Azure activă  
- [x] Resource group de laborator (ex. `rg-azureacademy`)  
- [x] O mașină virtuală creată în Lab 01 (Windows 10)  
- [x] Acces la [Azure Portal](https://portal.azure.com)  

---

## 1. Scalarea verticală a mașinii virtuale

În acest pas creștem resursele alocate VM-ului (vCPU, RAM) schimbând **size-ul**.

<details open>
<summary><strong>1.1 – Deschiderea paginii VM</strong></summary>

1. Autentifică-te în [Azure Portal](https://portal.azure.com).
2. Mergi la **Virtual Machines**.
3. Selectează mașina virtuală creată în Lab 01 (ex. `VM1azureacademy`).

</details>

<details open>
<summary><strong>1.2 – Schimbarea tipului de VM (Size)</strong></summary>

1. În meniul din stânga al VM-ului, selectează **Size**.
2. Folosește filtrul de **vCPUs** și selectează o opțiune cu **4 vCPUs**.
3. Alege un SKU de tip, de exemplu:  
   - `D4as_v5`
4. Apasă **Resize** și confirmă modificarea.

> [!NOTE]
> Operațiunea de „resize” va reporni VM-ul. În producție, această schimbare trebuie planificată în ferestre de mentenanță.

![Resize](../assets/images/lab2img/1.png)


5. Revino în tab-ul **Overview** al VM-ului și confirmă că noul **Size** este afișat.

</details>

![CheckSize](../assets/images/lab2img/2.png)



---

## 2. Atașarea unui Managed Disk și pregătirea lui în Windows

În continuare adăugăm un disk de date suplimentar la VM și îl „vedem” în sistemul de operare.

### 2.1 – Atașarea unui disk de date la VM

<details open>
<summary><strong>Pași pentru atașarea disk-ului</strong></summary>

1. Din pagina VM-ului în Azure Portal, mergi la:
   - **Settings** → **Disks**.
2. În secțiunea **Data disks**, selectează:
   - **Add data disk** → **Create and attach a new disk**.
3. Alege:
   - **Disk name**: de exemplu `datadisk-team1`
   - **Storage type**: `Standard SSD` sau `Premium SSD` (în funcție de laborator)
   - **Size**: de ex. `64 GiB` (suficient pentru test)
4. Apasă **Save** pentru a crea și atașa disk-ul.

> [!TIP]
> Discurile de tip **Managed Disks** sunt resurse gestionate separat, cu propriile lor opțiuni de backup, replicare și criptare.

</details>

![Resize](../assets/images/lab2img/3.png)


### 2.2 – Inițializarea și formatarea disk-ului în Windows

<details open>
<summary><strong>Configurarea disk-ului în Windows</strong></summary>

1. Conectează-te la VM prin RDP (folosind metoda din Lab 01).
2. În Windows, deschide **Start** și tastează `Disk Management` sau:
   - `Create and format hard disk partitions`.
3. În fereastra **Disk Management**:
   - Identifică noul disk (va apărea ca „Unallocated”).
   - Dacă e nevoie, confirmă inițializarea lui (ex. stil de partiționare **GPT**).
4. Fă clic dreapta pe spațiul nealocat:
   - Alege **New Simple Volume**.
   - Urmează wizard-ul:
     - Alocă întregul spațiu
     - Atribuie o literă de unitate (ex. `E:`)
     - Formatează în **NTFS** cu `Quick format`.
5. La final, deschide **This PC** și verifică faptul că noua unitate apare și este accesibilă.

</details>

![Attach1](../assets/images/lab2img/4.png)

![Attach2](../assets/images/lab2img/5.png)

---

## 3. Crearea unui cont de storage folosind Azure CLI

În acest pas vom folosi un script Bash (`storage_cli`) care:

- setează subscripția de laborator;
- îți cere un **prefix** (ex. `team1`, `team2`);
- generează un nume unic de cont de stocare;
- creează contul de stocare în resource group-ul `rg-azureacademy`, în regiunea `swedencentral`.

> [!NOTE]
> Prefixul trebuie să conțină **doar litere mici și cifre** (fără spații, fără `#`).  
> Exemple valide: `team1`, `pslab2`, `grp3`.

---

### 3.1 – Deschiderea Azure Cloud Shell (Bash)

1. În [Azure Portal](https://portal.azure.com), apasă iconița de **Cloud Shell** (sus, în bară).
2. Dacă ți se cere tipul de shell, alege **Bash**.
3. Așteaptă inițializarea shell-ului. La final ar trebui să vezi un prompt de tipul:

   ```bash
   username@azure:~$
   ```

---

### 3.2 – Crearea contului de storage (Bash)


1. Lipește în editor conținutul de mai jos:

   ```bash
   #!/usr/bin/env bash

   # -------------------------
   # Storage Account – Lab CLI
   # -------------------------

   # Variables
   subscriptionId="2a95a0e2-468a-4888-a586-b66c18b66815"
   resourceGroup="rg-azureacademy"
   location="swedencentral"

   # Set subscription
   az account set --subscription "$subscriptionId"

   # Ask user for prefix
   read -p "Enter the storage account prefix (lowercase letters and numbers only): " prefix

   # Generate unique storage account name (max 24 chars, lowercase only)
   # Using last 5 digits of current timestamp to ensure uniqueness
   uniqueId=$(date +%s | tail -c 5)
   storageAccountName="${prefix}${uniqueId}"

   echo "Creating storage account: $storageAccountName in resource group: $resourceGroup"

   # Create storage account
   az storage account create \
     --name "$storageAccountName" \
     --resource-group "$resourceGroup" \
     --location "$location" \
     --sku Standard_LRS \
     --kind StorageV2

   echo "Storage account '$storageAccountName' created successfully."
   ```

2. Când apare promptul:

   ```text
   Enter the storage account prefix (lowercase letters and numbers only):
   ```

   introdu un prefix pentru echipa ta, de exemplu:

   ```text
   1team
   ```

7. La final, notează numele complet al contului de stocare afișat în mesajul:

   ```text
   Storage account '1teamxxxxx' created successfully.
   ```

> [!TIP]
> Poți verifica existența contului și din CLI:
> ```bash
> az storage account list -g rg-azureacademy -o table
> ```

![CLI](../assets/images/lab2img/6.png)


---

### 3.3 – Activarea „Allow Blob anonymous access” în contul de stocare

1. În Azure Portal, mergi la **Storage accounts**.
2. Caută și selectează contul de stocare creat (numele începe cu prefixul pe care l-ai ales, ex. `1teamxxxx`).
3. Din meniul din stânga, selectează **Configuration**.
4. Găsește opțiunea **Allow Blob anonymous access**.
5. Seteaz-o pe **Enabled**.
6. Apasă **Save**.

![Anonymous](../assets/images/lab2img/7.png)

7. Crează un container nou cu denumirea (`publicendpoint`).
8. După ce containerul a fost creat, selectează-l din listă (`publicendpoint`).
9. În partea de sus, apasă pe **Change access level** și setează:
   - **Public access level**: `Container`
10. Confirmă modificarea.
11. Cu containerul `publicendpoint` deschis, apasă pe **Upload**.

![Upload](../assets/images/lab2img/8.png)

12. Selectează fișierul `background.jpg` din folderul assets > files și apasă **Upload**.
13. După ce fișierul a fost încărcat, dă click pe `background.jpg` în lista de blobs.
14. În panoul din dreapta, la secțiunea **Properties**, identifică câmpul **URL**.
15. Copiază valoarea completă a câmpului **URL** (link-ul public al fișierului).

![Copy](../assets/images/lab2img/9.png)


16. Deschide o fereastră nouă de browser (ideal în modul **Incognito/Private**) și lipește URL-ul copiat.
17. Verifică faptul că imaginea `background.jpg` este vizibilă fără să fie nevoie să te autentifici.

![View](../assets/images/lab2img/10.png)


> [!WARNING]
> Acest exemplu demonstrează **accesul public anonim** pentru un blob din containerul `publicendpoint`.  
> În medii de producție, astfel de scenarii trebuie atent controlate și, de regulă, se preferă accesul prin SAS, identitate Azure AD sau private endpoints.



---

## 4. Conectare cu SAS prin Azure Storage Explorer

Acum vom folosi un **SAS (Shared Access Signature)** pentru a ne conecta la container dintr-un client dedicat.

### 4.1 – Generarea unui SAS pentru container (Blob SAS URL)

<details open>
<summary><strong>Pași pentru SAS</strong></summary>

1. În portal, în pagina containerului (același folosit la pasul anterior):
   - Caută opțiunea de tip **Generate SAS** / **Shared access tokens** / **Shared Access…** (în funcție de UI).
2. Configurează:
   - Permissions: `Read` (R) `Create` (C) `List` (L)– suficient pentru lab.
   - Time range: o perioadă limitată (ex. 1–2 ore).
3. Generează SAS.
4. Copiază **Blob SAS URL**.

![SAS](../assets/images/lab2img/11.png)


> [!TIP]
> SAS-ul permite acces limitat în timp și ca permisiuni, fără a expune cheia principală a contului de stocare.

</details>

### 4.2 – Descărcarea și configurarea Azure Storage Explorer

<details open>
<summary><strong>Conectarea din Azure Storage Explorer</strong></summary>

1. În pagina contului de stocare, mergi la **Storage browser** sau accesează:
   - [Azure Storage Explorer](https://azure.microsoft.com/features/storage-explorer/) (link oficial).
2. Descarcă și instalează clientul **Azure Storage Explorer** pe stația locală.
3. Deschide Azure Storage Explorer.
4. Alege **Connect to Azure Storage** și apoi **Blob Container or Directory**.

![View](../assets/images/lab2img/13.png)


5. Selectează opțiunea de conectare folosind:
   - `Use a shared access signature (SAS) URI`.
6. Lipește **Blob SAS URL** copiat din portal.
7. Confirmă și verifică faptul că:
   - Containerul apare în listă.
   - Poți vedea fișierul încărcat anterior.
   - Poți încărca sau descărca fișiere (în funcție de permisiunile SAS).
   - Încearcă să ștergi un fișier existent pentru a vedea ce se întâmplă

![View](../assets/images/lab2img/15.png)


</details>

---

## 5. File share în Azure Files și mapare în VM

În acest pas creăm un **file share** în Azure Files și îl montăm în VM ca unitate de rețea.

### 5.1 – Crearea unui file share

<details open>
<summary><strong>Crearea file share-ului</strong></summary>

1. În pagina contului de stocare, în meniul din stânga, selectează **File shares**.
2. Apasă **+ File share**.
3. Alege:
   - **Name**: `localshare`
   - **Quota**: valoarea implicită este suficientă pentru lab.
4. Apasă **Create**.

</details>

![View](../assets/images/lab2img/16.png)


### 5.2 – Script de mapare pentru Windows

<details open>
<summary><strong>Obținerea scriptului de conectare</strong></summary>

1. Deschide file share-ul `localshare` creat la pasul anterior.
2. Selectează butonul **Connect** / **Connect to this share**.
3. Alege:
   - **Operating system**: `Windows`
   - **Authentication method**: `Storage account key`
4. Selectează **Show script**.
5. Copiază scriptul PowerShell afișat (va conține comanda `net use` și cheia contului de stocare).

![Script](../assets/images/lab2img/17.png)


> [!WARNING]
> Scriptul conține **Storage account key** în clar. Nu versiona și nu distribui astfel de scripturi în repo-uri publice.  
> În producție, se recomandă integrarea cu identitate (Azure AD) sau mecanisme mai sigure de management al secretelor.

</details>

### 5.3 – Maparea file share-ului în VM

<details open>
<summary><strong>Executarea scriptului în VM</strong></summary>

1. Conectează-te la VM prin RDP.
2. Deschide **PowerShell** ca Administrator.
3. Lipește scriptul copiat din portal (pasul anterior).
4. Rulează scriptul.

Dacă scriptul a rulat cu succes:

- Se va mapa un nou drive de rețea (ex. `Z:`) în **This PC**.
- Acesta indică spre file share-ul `localshare` din contul de stocare.

![View](../assets/images/lab2img/18.png)


5. Deschide **This PC** și verifică apariția drive-ului de rețea.
6. Copiază un fișier de test (ex. un `.txt` sau `.jpg`) în acest drive de ex. fișierul mediu.png din assets > files.

</details>

![View](../assets/images/lab2img/19.png)


### 5.4 – Verificarea în portal

<details open>
<summary><strong>Confirmarea fișierelor în Azure Portal</strong></summary>

1. Revino în Azure Portal în pagina file share-ului `localshare`.
2. Reîncarcă (refresh) lista de fișiere.
3. Confirmă faptul că fișierul copiat din VM apare acum în file share.

</details>

![View](../assets/images/lab2img/20.png)


---

## 🔁 Recapitulare Lab 02

În acest laborator ai:

- schimbat tipul mașinii virtuale (scalare verticală: `D2` → `D4` etc.);
- atașat un **Managed Disk** suplimentar și l-ai inițializat în Windows;
- testat un **container Blob** cu acces public, accesând direct fișierele din browser;
- generat un **SAS (Blob SAS URL)** și l-ai folosit în **Azure Storage Explorer** pentru conectare;
- creat un **Azure File share** (`localshare`), pe care l-ai mapat în VM ca drive de rețea, testând sincronizarea fișierelor.

> [!TIP]
> Aceste concepte formează baza pentru:
> - extinderea spațiului de stocare pentru VM-uri,
> - centralizarea fișierelor în share-uri de rețea,
> - publicarea controlată a conținutului prin Blob Storage,
> - utilizarea SAS în locul expunerii directe a cheilor de cont.

În lab-ul următor vei vedea cum poți gestiona resurse **multi-cloud** și on-premises folosind **Azure Arc**, construind un model de management unitar pentru toate serverele tale.
