# Lab 03 – Managementul serviciilor multi-cloud prin Azure Arc

> [!IMPORTANT]
> În acest laborator vom conecta mașina virtuală din Lab 01/02 la **Azure Arc**, pentru a o administra ca pe un server „on-premises / multi-cloud”: inventar, update-uri, insight-uri de performanță.  
> Pentru că VM-urile Azure vin deja cu agenți nativi, folosim o procedură specială de **evaluare**, care simulează un server extern Azure.

---

## 🎯 Obiective

| # | Obiectiv |
|---|----------|
| 1 | Să înțelegi rolul Azure Arc pentru management unificat al serverelor on-premises și multi-cloud |
| 2 | Să pregătești o VM Azure pentru scenariul de evaluare Azure Arc (dezactivare guest agent, blocare IMDS) |
| 3 | Să onboardezi VM-ul în Azure Arc folosind scriptul de onboarding generat din portal |
| 4 | Să activezi **Change Tracking & Inventory**, **Updates** și **Insights** pentru serverul Arc |

---

## ✅ Prerechizite

- [x] Mașina virtuală Windows creată în Lab 01 (`VM#azureacademy`) și folosită în Lab 02  
- [x] Resource group: `rg-azureacademy`  
- [x] **Log Analytics workspace** existent: `logs-collection`  
- [x] **Data Collection Rule (DCR)** creată de trainer (pentru Insights)  
- [ ] Scriptul de pregătire `script_arc.ps1` (sau blocul PowerShell echivalent din lab)  

---

## 1. Ce este Azure Arc pentru servere

**Azure Arc-enabled servers** permite:

- înregistrarea serverelor fizice / VM-urilor din:
  - datacenter propriu (on-prem),
  - alți furnizori cloud (AWS, GCP etc.),
- aplicarea acelorași:
  - politici (Azure Policy),
  - extensii (antimalware, monitorizare, backup),
  - colectare de log-uri (Log Analytics),
  ca și în cazul VM-urilor native din Azure.

În acest lab folosim o **VM Azure**, dar o tratăm ca pe un server „extern”, doar pentru a exersa fluxul complet de onboarding și management prin Azure Arc.

---

## 2. Lansarea wizard-ului de onboarding în Azure Arc

### 2.1 – Deschiderea blade-ului Azure Arc

1. Autentifică-te în [Azure Portal](https://portal.azure.com).
2. În bara de căutare, scrie **Azure Arc** și selectează serviciul.
3. În meniul din stânga, alege **Machines**.
4. Apasă **+ Add** → **Add a machine** → **Add a single server**.

![Arc](../assets/images/lab3img/1.png)


> [!NOTE]
> Acest scenariu acoperă adăugarea *unui singur server*. Pentru implementări la scară mare există opțiuni suplimentare (ex. scripturi automatizate, integrare cu System Center / alte tool-uri).

### 2.2 – Completarea wizard-ului „Add a single server”

În wizard:

- **Prerequisites**  
  Bifează că:
  - serverul are acces outbound HTTPS către internet,
  - poți rula scripturi PowerShell cu permisiuni de Administrator.

- **Resource details**
  - **Subscription**: subscripția de lab
  - **Resource group**: `rg-azureacademy`
  - **Region**: o regiune apropiată (ex. `West Europe`, `Sweden Central`)

- **Operating system**
  - `Windows`

- **Connectivity method**
  - `Public endpoint` (suficient pentru laborator)

![Arc](../assets/images/lab3img/2.png)


- **Tags**  
  Opțional, poți adăuga:
  - `Environment = Lab`
  - `Team = 1` (sau numărul echipei tale)

![Arc](../assets/images/lab3img/3.png)


Apasă **Next** până ajungi la pasul de generare a scriptului.

### 2.3 – Descărcarea scriptului de onboarding

1. În ultima etapă a wizard-ului vei vedea un script PowerShell generat automat (conține comenzi `azcmagent`).
2. Apasă **Download** pentru a salva scriptul local (ex. `OnboardingScript.ps1`).
3. Transferă fișierul pe VM (de ex. prin:
   - copy-paste în sesiunea RDP,
   - upload într-un share și apoi download în VM).

Nu rulăm încă scriptul – mai întâi pregătim VM-ul pentru scenariul de evaluare.

![Arc](../assets/images/lab3img/4.png)


---

## 3. Pregătirea VM-ului Azure pentru scenariul de evaluare Arc

VM-urile Azure au deja:

- **Windows Azure Guest Agent** instalat și activ,
- acces la **Azure Instance Metadata Service (IMDS)**.

Pentru a simula un server „non-Azure”:

- dezactivăm guest agent-ul,
- blocăm accesul la IMDS,
- setăm o variabilă de mediu pentru a marca mașina ca parte din lab (`AzAcademy#`).

> [!WARNING]
> Acești pași sunt **exclusiv pentru laborator / pilot**.  
> Dezactivarea guest agent-ului și blocarea IMDS pot afecta:
> - backup-ul prin Azure Backup,
> - extensiile de monitorizare,
> - operațiuni de management automat în VM-uri de producție.

### 3.1 – Rularea scriptului `script_arc.ps1` în VM

1. Conectează-te la VM prin RDP (user: `azacademy`).
2. Copiază fișierul `script_arc.ps1` pe VM (ex. Desktop) **sau** folosește direct blocul de mai jos.
3. Deschide **PowerShell** ca Administrator.
4. Rulează scriptul următor, înlocuind `AzAcademy1` cu numărul echipei tale (`AzAcademy2`, `AzAcademy3` etc.):

```powershell
# Marchează mașina ca parte din lab
[System.Environment]::SetEnvironmentVariable(
    "AzAcademy1",
    "true",
    [System.EnvironmentVariableTarget]::Machine
)

# Dezactivează Windows Azure Guest Agent
Set-Service WindowsAzureGuestAgent -StartupType Disabled -Verbose
Stop-Service WindowsAzureGuestAgent -Force -Verbose

# Blochează accesul la Azure Instance Metadata Service (IMDS)
New-NetFirewallRule `
  -Name "BlockAzureIMDS" `
  -DisplayName "Block access to Azure IMDS" `
  -Enabled True `
  -Profile Any `
  -Direction Outbound `
  -Action Block `
  -RemoteAddress 169.254.169.254

```


---
### 4.2 – Verificarea VM-ului în Azure Arc

După ce scriptul de onboarding s-a finalizat cu succes:

1. Revino în [Azure Portal](https://portal.azure.com).
2. Mergi la **Azure Arc** → **Machines**.
3. Verifică faptul că:
   - VM-ul tău apare în listă (ex. `VM1azureacademy`);
   - **Status** = `Connected`.

Dacă nu îl vezi imediat, apasă **Refresh** de câteva ori – pot exista câteva minute de întârziere până se propagă informația.

![Arc](../assets/images/lab3img/5.png)


---

## 5. Activarea Change Tracking and Inventory

În continuare vom activa **Change Tracking and inventory** pentru VM-ul onboardat în Azure Arc, folosind workspace-ul de Log Analytics existent `logs-collection`.

<details open>
<summary><strong>5.1 – Enable Change Tracking and inventory</strong></summary>

1. Din **Azure Arc → Machines**, selectează VM-ul onboardat.
2. În meniul din stânga, în secțiunea **Operations**, apasă pe:
   - **Change Tracking and inventory**.
3. Apasă butonul **Enable**.
4. La configurare, selectează:
   - **Log Analytics workspace**: `logs-collection`.
   
5. Confirmă setările și așteaptă câteva minute pentru colectarea datelor.

După ceva timp, revino în aceeași secțiune și verifică faptul că poți vedea:

- Software instalat;
- Servicii;
- Alte elemente de inventar (în funcție de configurare).


</details>

![Arc](../assets/images/lab3img/6.png)

![Inventory](../assets/images/lab3img/7.png)


---

## 6. Verificarea update-urilor pentru VM

Secțiunea **Updates** îți arată update-urile de sistem de operare necesare pentru VM.

<details open>
<summary><strong>6.1 – Check for updates</strong></summary>

1. Din pagina VM-ului în Azure Arc, mergi la:
   - **Operations** → **Updates**.
2. Apasă **Check for updates**.
3. Așteaptă câteva minute până se finalizează scanarea.
4. Verifică lista de **Missing updates** afișată:
   - numărul de update-uri;
   - tipul lor (Security, Critical etc.).

</details>

![Arc](../assets/images/lab3img/8.png)


---

## 7. Activarea și utilizarea Insights

Prin **Insights** poți vedea informații detaliate despre performanța și încărcarea VM-ului (CPU, memorie, disc, conexiuni).

<details open>
<summary><strong>7.1 – Alegerea Data Collection Rule și configurarea Insights</strong></summary>

1. Din pagina VM-ului în Azure Arc, mergi la:
   - **Monitoring** → **Insights**.
2. La prima accesare, ți se va cere să configurezi colectarea de date:
   - selectează o **Data collection rule** (DCR) existentă, indicată în lab (de ex. `logs-collection-dcr`).
3. Urmează pașii din wizard pentru a asocia DCR-ul cu serverul.
4. Așteaptă câteva minute pentru ca datele să înceapă să fie colectate.

![CollectionRule](../assets/images/lab3img/9.png)


După propagare:

1. Revino în **Monitoring → Insights**.
2. Explorează tab-urile:
   - **Performance** – grafice pentru CPU, memorie, disc;
   - **Map / Connections** – conexiuni și dependențe;
   - alte tab-uri disponibile, în funcție de versiune.

Vei putea observa insight-uri despre VM precum performanță, încărcare și comportament în timp.

</details>

![Insights](../assets/images/lab3img/10.png)


---

## 🔁 Recapitulare (completare)

După onboarding-ul în Azure Arc, ai:

- văzut VM-ul apărând ca resursă gestionată în Azure Arc;
- activat **Change Tracking and inventory** și ai conectat VM-ul la workspace-ul `logs-collection`;
- rulat **Check for updates** pentru a vedea update-urile necesare;
- configurat **Insights** folosind o Data Collection Rule existentă și ai analizat performanța și încărcarea VM-ului.

Aceste capabilități transformă un „simplu server” într-o resursă complet monitorizată și gestionată din Azure, indiferent dacă este on-premises, în alt cloud sau în Azure.
