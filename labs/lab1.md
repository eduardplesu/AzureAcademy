# Lab 01 – Crearea unei mașini virtuale cu Windows OS

## Obiective

În acest laborator vei învăța să:

- creezi o mașină virtuală (VM) Windows în Azure, guvernată de politici de securitate și conformitate;
- configurezi setările de bază: regiune, tip de image, dimensiune (size), credențiale;
- configurezi opțiunile de stocare (OS disk) și management;
- înțelegi configurația de rețea (VNet, Subnet, NSG);
- folosești **Just-in-Time VM access (JIT)** pentru a securiza accesul RDP;
- te conectezi în siguranță la VM prin Remote Desktop.

> **Notă importantă (lab only)**  
> Valorile pentru user și parolă din acest document sunt destinate exclusiv mediului de laborator. Nu folosi aceste credențiale în medii de producție.

---

## Prerechizite

- Subscription Azure activă.
- Resource group existent: `rg-azureacademy`.
- Rol minim recomandat: `Contributor` pe `rg-azureacademy`.
- Acces la [Azure Portal](https://portal.azure.com) cu un cont de lucru.

---

## 1. Crearea unei mașini virtuale Windows în Azure Portal

### 1.1. Navigarea către serviciul Virtual Machines

1. Autentifică-te în [Azure Portal](https://portal.azure.com).
2. În bara de **Search**, caută `Virtual Machines`.
3. Din meniu, selectează **Virtual Machines**.
4. Alege **Create** → **Azure virtual machine**.

---

### 1.2. Tab-ul *Basics*

Completează câmpurile după cum urmează:

1. **Subscription**: selectează subscripția de laborator.
2. **Resource group**: alege `rg-azureacademy`.
3. **Virtual machine name**:  
   de exemplu:  
   `VM#azureacademy`  
   unde `#` = numărul echipei (ex. `VM1azureacademy`, `VM2azureacademy` etc.).
4. **Region**:  
   Observă că, la nivel de resource group, este aplicată o politică de securitate care limitează regiunile disponibile.  
   Poți alege, de exemplu:
   - *France Central*
   - *Sweden Central*
   - *Poland Central*
   - *Netherlands North*
5. **Availability options**:  
   selectează `No infrastructure redundancy required`.
6. **Security type**:  
   selectează `Standard`.
7. **Image**:  
   selectează `Windows 10` (imagine de tip Windows 10 OS).
8. **Size**:  
   observă politica aplicată pentru dimensionarea VM-urilor, apoi alege:
   - `Standard_D2s_v5`.
9. **Administrator account**:
   - **Username**: `azacademy`
   - **Password**: `Tq1mnkdv.academy`
   - Confirmă parola.

> **Best practice (producție)**  
> În medii reale, folosește parole complexe generate automat, Azure Key Vault pentru gestionare și ia în considerare accesul prin Azure Bastion sau autentificare bazată pe identitate.

![Basic](../assets/images/lab1img/1.png)

---

### 1.3. Tab-ul *Disks*

1. Navighează la tab-ul **Disks**.
2. Observă opțiunile disponibile pentru:
   - **OS disk type** (de ex. `Premium SSD`, `Standard SSD`, `Standard HDD`).
   - **Key management** (Azure-managed keys vs Customer-managed keys).
3. Pentru laborator, poți lăsa valorile implicite (de ex. `Premium SSD` și Azure-managed keys).

> **Notă:**  
> În producție, alegerea tipului de disk și a modului de gestionare a cheilor are impact direct asupra performanței, costurilor și cerințelor de conformitate.

![Disks](../assets/images/lab1img/2.png)

---

### 1.4. Tab-ul *Networking*

1. Deschide tab-ul **Networking**.
2. Observă că:
   - **Virtual network (VNet)** este deja creat în avans.
   - **Subnet**: selectează subnetul `AppTier`.
   - Subnetul are un **Network Security Group (NSG)** asociat, preconfigurat.
3. Lasă restul setărilor implicite, dacă nu sunt instrucțiuni diferite în lab.

> **Observație:**  
> VNET-ul, Subnet-ul și NSG-ul au fost create în prealabil pentru a simula un mediu structurat, similar cu unul enterprise.

![Networking](../assets/images/lab1img/3.png)

---

### 1.5. Tab-ul *Management*

1. Deschide tab-ul **Management**.
2. Configurează:
   - **Auto-shutdown**: activează și setează ora locală, de exemplu `19:00` (7 PM), pentru a opri automat VM-ul zilnic.
   - **Updates**: selectează ca update-urile să se facă **manual**, deoarece în lab vor fi gestionate programatic prin Azure Arc (într-un laborator ulterior).

![Management](../assets/images/lab1img/4.png)

---

### 1.6. Tab-ul *Monitoring*

1. Deschide tab-ul **Monitoring**.
2. Observă opțiunile pentru:
   - **Boot diagnostics**
   - **OS guest diagnostics**
   - Integrarea cu **Log Analytics** (dacă este configurată).
3. Poți lăsa setările recomandate implicite pentru laborator.

![Monitoring](../assets/images/lab1img/5.png)
---

### 1.7. Tab-ul *Advanced* – instalarea extensiei Antimalware

1. Accesează tab-ul **Advanced**.
2. La secțiunea **Extensions**, selectează:
   - `Select an extension to install`.
3. Caută extensia **Microsoft Antimalware** și selecteaz-o pentru instalare.
4. Confirmă setările implicite ale extensiei (unde este cazul).

> **De ce e important:**  
> Extensiile permit instalarea și configurarea automată a agenților de securitate, monitorizare sau management pe VM (antimalware, monitorizare, backup etc.)

![Advanced](../assets/images/lab1img/6.png)

---

### 1.8. Crearea finală a VM-ului

1. Navighează la tab-ul **Review + create**.
2. Așteaptă validarea configurației.
3. Selectează **Create**.
4. Așteaptă finalizarea deployment-ului, apoi accesează resursa de tip **Virtual machine** creată.

---

## 2. Opțiuni de conectare la mașina virtuală

După ce VM-ul a fost creat, vom analiza modul în care ne conectăm la ea într-un mod securizat.

---

### 2.1. Setarea unui DNS name

1. Din pagina VM-ului, tab-ul **Overview**:
   - Selectează link-ul **DNS name** (dacă este disponibil).
   - Alege un nume DNS (de ex. `azacademy-team1`) și salvează.

Acest DNS name va fi folosit ca endpoint pentru conexiunea RDP (în loc să folosești direct adresa IP).

![DNS](../assets/images/lab1img/7.png)

---

### 2.2. Analiza regulilor de rețea

1. Mergi în tab-ul **Network settings** al VM-ului.
2. Observă:
   - Regulile pentru traficul **Inbound**.
   - Regulile pentru traficul **Outbound**.
3. Observă că, implicit, traficul Inbound din afara rețelei este blocat pentru porturile RDP/SSH prin politica de securitate **Just-in-time VM access (JIT)**.

> **Concept cheie:**  
> Just-in-time VM access ajută la reducerea suprafeței de atac, permițând accesul pe porturi precum RDP (3389) sau SSH (22) doar temporar, pentru IP-uri explicite.

![NSG](../assets/images/lab1img/8.png)

---

### 2.3. Activarea accesului Just-in-Time

1. Din pagina VM-ului, selectează butonul **Connect**.
2. Alege opțiunea de tip JIT, de exemplu:
   - `Request JIT access` sau `Request access`.
3. Specifică durata pentru care vrei să fie deschis portul RDP (ex. 1 oră).
4. Confirmă cererea.

Rezultat:

- Se creează automat o regulă **Inbound** în NSG, care permite accesul RDP doar:
  - de la IP-ul tău curent;
  - pentru perioada de timp selectată.
- Orice altă conexiune RDP din exterior este blocată.

Poți verifica acest lucru revenind în **Network settings** și analizând regulile Inbound.

![JiT](../assets/images/lab1img/9.png)

---

### 2.4. Conectarea la VM prin RDP

1. După ce ai activat accesul JIT:
   - Revin-o în tab-ul **Connect** al VM-ului.
2. Alege tipul de conexiune **RDP**.
3. Descarcă fișierul `.rdp` recomandat de portal.
4. Deschide fișierul `.rdp` pe stația ta:
   - Introdu userul: `azacademy`
   - Introdu parola: `Tq1mnkdv.academy`
5. Confirmă orice prompt de securitate (certificat etc.) și conectează-te.

![RDP](../assets/images/lab1img/10.png)

---

## 3. Recapitulare

În acest laborator ai:

- creat o mașină virtuală Windows în Azure, sub incidența unor politici de securitate (regiuni permise, dimensiune controlată);
- configurat disk-ul, rețeaua și opțiunile de management (auto-shutdown, updates);
- instalat o extensie de tip **Microsoft Antimalware**;
- învățat cum să folosești **Just-in-Time VM access** pentru a deschide temporar accesul RDP;
- realizat o conexiune remote în mod controlat și auditabil.

Aceste concepte reprezintă fundația pentru diferența dintre „am pornit o VM” și „am creat o resursă gestionată, securizată și integrată într-o arhitectură modernă de cloud hibrid.”

