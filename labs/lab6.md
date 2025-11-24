# Lab 06 – Utilizarea serviciilor serverless și low-code pentru automatizarea task-urilor

> [!IMPORTANT]
> În acest laborator vei vedea cum poți automatiza cap-coadă procesarea fișierelor audio folosind:
> - **servicii serverless** – Logic Apps, funcții și servicii AI gestionate;
> - **low-code** – un flow Logic Apps configurat vizual;
> - **stocare și raportare** – salvarea transcriptelor și a rezultatelor analitice într-un fișier Excel (sau într-o bază de date PaaS).

---

## 🎯 Obiective

| # | Obiectiv |
|---|----------|
| 1 | Să înțelegi un flux complet de tip „event-driven” pe baza unui fișier audio încărcat în Blob Storage |
| 2 | Să vezi cum un Logic App poate orchestra transcrierea audio folosind servicii AI |
| 3 | Să urmărești cum transcriptul brut (raw) este salvat cu diarizare și text într-un container dedicat |
| 4 | Să analizezi cum se aplică sumarizare, detecție de sentiment și extragere de entități pe transcript |
| 5 | Să verifici cum rezultatele sunt scrise într-un fișier Excel (sau într-o bază de date PaaS) pentru analiză ulterioară |

---

## 1. Contextul laboratorului

În acest lab vei lucra cu un flux complet de automatizare:

1. **Trigger** – un fișier audio (`.mp3` sau `.wav`) este încărcat într-un container din contul de storage `ropsaiacademy`.
2. **Logic App (low code)** – pornește automat la apariția fișierului și:
   - trimite fișierul la un serviciu de **Speech-to-Text** pentru transcriere;
   - salvează transcriptul în format **raw** (JSON/text) într-un container dedicat, incluzând:
     - diarizare (diferențierea vorbitorilor),
     - text complet al conversației.
3. **Procesare AI pe transcript** – textul este analizat pentru:
   - **sumarizare**,
   - **detecție de sentiment**,
   - **extragere de entități** (nume, organizații, locații etc., în funcție de scenariu).
4. **Output structurat** – rezultatele sunt salvate într-un **fișier Excel** (sau într-o altă bază de date), astfel încât:
   - fiecare fișier audio să aibă o înregistrare cu câmpurile relevante.

---

## 2. Încărcarea fișierului audio în Azure Storage

În primul pas, vei trimite un fișier audio către Blob Storage, care va declanșa întregul flux.

### 2.1 – Accesarea contului de storage `ropsaiacademy`

1. În [Azure Portal](https://portal.azure.com), caută:
   - **Storage accounts**
2. Din listă, selectează contul:
   - `ropsaiacademy`

### 2.2 – Upload-ul unui fișier audio pentru Lab 6

1. În meniul contului de storage, mergi la:
   - **Data storage** → **Containers**
2. Selectează containerul `incoming-audio`.
3. Apasă butonul:
   - **Upload**
4. Din folderul assets, sub-folderul files, selectează unul dintre fișierele audio:
   - (de tip `.mp3` sau `.wav`)
5. Confirmă încărcarea prin butonul:
   - **Upload**

![WebApp](../assets/images/lab6img/1.png)


> [!NOTE]
> Acest upload va declanșa logica de procesare din Logic App – fie automat, fie la următoarea verificare (poll) a containerului.

---

## 3. Explorarea Logic App-ului `speechprocessing`

Următorul pas este să vezi cum arată fluxul de automatizare construit în **Logic Apps**.

### 3.1 – Deschiderea Logic App-ului

1. În Azure Portal, caută:
   - **Logic Apps**
2. Din listă, selectează Logic App-ul cu numele:
   - `speechprocessing`
3. În meniul din stânga, apasă:
   - **Logic app designer**

### 3.2 – Analiza flow-ului vizual

În **Logic app designer**:

- identifică **trigger-ul** de început – de tip:
  - „When a blob is added or modified…” sau un conector similar pentru Blob Storage;
- observă că:
  - flow-ul este configurat să verifice update-urile/fișierele noi la un interval regulat (de ex. **la fiecare 3 minute**);
- urmărește, pas cu pas, acțiunile din flow:
  - preluarea fișierului audio din storage;
  - trimiterea fișierului la serviciul de transcriere;
  - salvarea transcriptului în containerul de output;
  - apelarea serviciilor/actiuni AI pentru:
    - sumarizare,
    - sentiment,
    - entități;
  - scrierea rezultatelor analitice într-un fișier Excel sau într-o bază de date PaaS.

> [!TIP]
> Poți da click pe fiecare pas din flow pentru a vedea:
> - parametrii de intrare și ieșire,
> - conexiunile folosite (storage, AI, Excel),
> - expresiile de tip „dynamic content” folosite pentru a lega output-ul unui pas la input-ul următorului.

![WebApp](../assets/images/lab6img/2.png)


---

## 4. Rularea manuală a flow-ului de Logic App

Deși Logic App-ul rulează automat la apariția unui fișier nou, în laborator poți declanșa o execuție și manual.

### 4.1 – Pornirea manuală a Logic App-ului

1. În pagina Logic App-ului `speechprocessing`, în partea de sus, selectează:
   - **Run** → **Run**
2. Așteaptă câteva momente ca flow-ul să fie inițiat și să proceseze fișierele existente (inclusiv cel încărcat în pasul anterior).

> [!NOTE]
> În mod normal, Logic App-ul ar porni oricum în background atunci când detectează noul fișier în container – „Run” manual este util pentru a forța imediat o execuție în context de demo/lab.

---

## 5. Analiza execuției în „Run history”

După ce Logic App-ul a rulat, îi poți inspecta fiecare pas pentru a înțelege exact ce s-a întâmplat.

### 5.1 – Accesarea istoricului de rulări

1. În pagina Logic App-ului, mergi la meniul:
   - **Overview** sau **Runs history** (în funcție de versiune/UI).
2. Vei vedea o listă de execuții cu coloane precum:
   - **Status** (Succeeded, Failed, Running),
   - **Start time**,
   - **Duration**.

### 5.2 – Deschiderea unei rulări specifice

1. Dă click pe cea mai recentă rulare (de ex. `Succeeded`).
2. Se va deschide o diagramă cu pașii flow-ului:
   - trigger-ul,
   - acțiuni pentru transcriere,
   - acțiuni pentru analiză AI,
   - acțiunea de scriere în Excel / DB.

Pentru fiecare pas poți verifica:

- **Inputs** – ce date au intrat (de ex. link către fișierul audio sau transcriptul text);
- **Outputs** – ce date au ieșit (de ex. textul transcris, rezultatele de sentiment, sumarizare, entități);
- eventuale **erori** sau mesaje de warning.

> [!TIP]
> Dacă un pas a eșuat, poți vedea mesajul de eroare în detaliu – Logic Apps este foarte util pentru debugging vizual al fluxurilor.

![WebApp](../assets/images/lab6img/3.png)


---

## 6. Verificarea datelor în fișierul Excel (sau baza de date)

La final, Logic App-ul scrie rezultatele analitice (sumarizare, sentiment, entități) într-un fișier Excel disponibil la acest link. [https://eduardplesuoutlook-my.sharepoint.com/:x:/g/personal/eduard_plesu_eu/IQBCpc-0RzYdQoGAR4WZT0jEAb7RwxQSSP4F7oexL97X94M?e=ULpCYv].

![WebApp](../assets/images/lab6img/4.png)


### 6.1 – Analiza câmpurilor populate

În fișierul Excel vei observa pentru fiecare fișier audio procesat:

- un **identificator** (nume fișier),
- câmpuri asociate transcriptului:
  - **Sumar** (rezumatul conversației),
  - **Sentiment** (pozitiv / negativ / neutru),
  - **Entități extrase** (numele apelantului),

> [!NOTE]
> Important aici nu este doar conținutul exact al coloanelor, ci faptul că:
> - un flux complet serverless + low-code a prelucrat audio-ul,
> - a rulat AI peste transcript,
> - și a centralizat rezultatele într-o structură ușor de analizat (Excel / DB).

---

## 🔁 Recapitulare Lab 06

În acest laborator ai:

- folosit **Azure Blob Storage** ca punct de intrare pentru fișiere audio `.mp3` / `.wav`;
- analizat un **Logic App** (`speechprocessing`) care:
  - se declanșează automat la apariția unui fișier nou,
  - orchestrează transcrierea audio → text,
  - salvează transcriptul brut (raw + diarizare) într-un container dedicat,
  - aplică **sumarizare**, **sentiment analysis** și **entity recognition** peste transcript;
- văzut cum rezultatele sunt scrise într-un **fișier Excel** (sau într-o bază de date PaaS), pregătite pentru raportare și analiză;
- verificat pașii de execuție în **Run history**, înțelegând cum fiecare acțiune primește și furnizează date mai departe.

Acest lab demonstrează cum poți construi, cu efort minim de cod, un **pipeline complet de procesare audio + AI** folosind servicii **serverless** și **low-code** în Azure.
