# Lab 04 – Azure PaaS: Aplicații Web & Serverless Computing

> [!IMPORTANT]
> În acest laborator vei lucra cu două servicii PaaS esențiale din Azure:
> - **Azure App Service** – pentru aplicații web moderne, securizate cu Entra ID și integrate cu Blob Storage și servicii AI;
> - **Azure Functions** – pentru execuție de cod serverless, pe bază de evenimente/requests (HTTP trigger).

---

## 🎯 Obiective

| # | Obiectiv |
|---|----------|
| 1 | Să înțelegi rolul Azure App Service ca platformă PaaS pentru aplicații web |
| 2 | Să folosești o aplicație web existentă pentru a procesa documente cu Azure Document Intelligence și a le traduce automat |
| 3 | Să urmărești cum aplicația salvează fișierele procesate în Blob Storage, într-o structură de tip „session” |
| 4 | Să înțelegi conceptul de serverless computing prin Azure Functions |
| 5 | Să execuți o Azure Function HTTP-trigger pentru transcriere audio → text → SRT și să analizezi fișierele rezultate |
| 6 | Să monitorizezi performanța și log-urile funcției prin Application Insights |

---

## 1. Azure App Service – Aplicații web PaaS

**Azure App Service** este un serviciu PaaS care îți permite să rulezi aplicații web, API-uri și backend-uri mobile fără să administrezi servere:

- tu scrii sau folosești aplicația;
- Azure se ocupă de:
  - infrastructură,
  - patching,
  - scalare,
  - high availability.

Suportă mai multe stack-uri: **.NET, Java, Python, Node.js, PHP**, dar și **containere Docker**.

---

## 2. Localizarea App Service-ului de laborator

### 2.1 – Găsirea App Service Plan-ului

1. În [Azure Portal](https://portal.azure.com), în bara de căutare scrie **App Service plans**.
2. Selectează planul de App Service cu numele:
   - `academy-plan`
3. În meniul planului, mergi la:
   - **Settings** → **Apps**
4. Din lista de aplicații, deschide Web App-ul configurat pentru acest lab (de ex. `academy-web`).

> [!NOTE]
> Planul de App Service definește **resursele de compute** (SKU, scalare), iar aplicațiile web rulează „deasupra” acestuia.

![App](../assets/images/lab4img/1.png)


---

## 3. Testarea aplicației web de laborator

Aplicația este publică și securizată cu **Entra ID (SSO)**. La autentificare, ea:

- obține identitatea utilizatorului;
- creează un **session id** unic;
- creează automat un folder de sesiune în Blob Storage (pe baza unui **SAS URL**).

### 3.1 – Deschiderea aplicației

1. Accesează URL-ul public al aplicației:

   ```text
   https://academy-web.azurewebsites.com
   ```

2. Vei fi redirecționat către pagina de login Entra ID (SSO).
3. Autentifică-te cu contul de laborator.

După login:

- aplicația generează un **session id** (un identificator unic pentru sesiunea ta);
- acest session id corespunde unui folder creat într-un container din Blob Storage (în contul `ropsaiacademy`).

![WebApp](../assets/images/lab4img/2.png)


---

## 4. Procesarea documentelor cu Azure Document Intelligence

Aplicația are o secțiune dedicată pentru procesarea documentelor PDF în format **DOCX editabil**, folosind **Azure Document Intelligence** (extragere de text, paragrafe, tabele etc.).

### 4.1 – Încărcarea și procesarea unui document PDF

1. În aplicația web, navighează la tab-ul:
   - **„Procesare în DOCX”** (numele poate fi ușor diferit, dar similar).
2. Apasă pe **„Browse files”** / **„Choose file”**.
3. Selectează fișierul:

   ```text
   Raport_mediu.pdf
   ```

   din folderul assets > files.

4. După ce fișierul a fost selectat, apasă pe butonul:
   - **„Procesează acum”**.

Aplicația va:

- încărca PDF-ul în Blob Storage (în folderul tău de sesiune);
- trimite documentul la Azure Document Intelligence;
- aștepta finalizarea procesării;
- genera un fișier **DOCX** editabil cu format păstrat (paragrafe, tabele etc.).

### 4.2 – Descărcarea DOCX-ului procesat

1. Așteaptă să apară mesajul cu verde (de tip „Documentul a fost procesat cu succes”).
2. Ar trebui să apară un link/buton pentru descărcarea fișierului rezultat (DOCX).
3. Descarcă fișierul pe PC și, dacă dorești, deschide-l local în Word pentru a observa:
   - cum au fost extrase tabelele,
   - cum sunt structurate paragrafele,
   - cum este păstrat formatul.

![Wordx](../assets/images/lab4img/3.png)

---

## 5. Traducerea documentului procesat

Aplicația include și o secțiune pentru **traducerea documentelor**, folosind serviciile de traducere (Translator) și păstrând formatul original.

### 5.1 – Traducerea DOCX-ului în limba engleză

1. În aplicația web, mergi la secțiunea / tab-ul:
   - **„Traducere documente”**.
2. La câmpul **Limbi țintă / Target language**, selectează:
   - `English`.
3. În zona de upload, selectează fișierul DOCX descărcat la pasul anterior (cel generat din `Raport_mediu.pdf`).
4. Apasă butonul:
   - **„Tradu acum”**.

![WebApp](../assets/images/lab4img/4.png)


Aplicația va:

- încărca DOCX-ul ca input pentru serviciul de traducere;
- trimite documentul către serviciul de Translator;
- genera un document tradus în limba engleză, păstrând formatul inițial.

5. Așteaptă confirmarea procesării (mesaj de succes).
6. Descarcă documentul tradus și, opțional, deschide-l în Word pentru a verifica traducerea și structura.

![WebApp](../assets/images/lab4img/5.png)


> [!TIP]
> Din perspectiva utilizatorului final, tot ce vede este o aplicație web simplă.  
> În spate însă, rulează un lanț de servicii PaaS (App Service + Blob Storage + Document Intelligence + Translator).

---

## 6. Verificarea fișierelor traduse în Azure Blob Storage

Aplicația salvează fișierele traduse într-un **container dedicat** din contul de stocare `ropsaiacademy`.

### 6.1 – Navigarea până la fișierul tradus

1. În [Azure Portal](https://portal.azure.com), caută:
   - **Storage accounts** → selectează contul de stocare:
   - `ropsaiacademy`
2. În meniul din stânga, mergi la:
   - **Data storage** → **Containers**.
3. Caută și deschide containerul:
   - `translation-container`
4. În interior, deschide folderul:
   - `sessions`
5. Identifică folderul corespunzător **session id-ului** tău (cel asociat cu sesiunea de lucru din aplicația web).
6. Deschide acest folder de sesiune:
   - aici vei vedea documentele procesate și traduse (ex. varianta originală, varianta tradusă, eventual log-uri).

![WebApp](../assets/images/lab4img/6.png)


> [!NOTE]
> Structura de tip `translation-container/sessions/{sessionId}` permite izolarea și organizarea fișierelor pe sesiuni și utilizatori, un model comun în aplicațiile PaaS moderne.

---

## 7. Azure Functions – Introducere în serverless computing

**Serverless computing** în Azure înseamnă:

- rulezi cod (funcții) care pornește la anumite **evenimente**:
  - HTTP request,
  - apariția unui fișier în storage,
  - mesaje în queue, cron jobs etc.
- nu administrezi servere / VM-uri;
- plătești pentru:
  - timpul de execuție efectiv,
  - numărul de execuții;
- Azure se ocupă de:
  - scalare,
  - disponibilitate,
  - infrastructură.

**Azure Functions** este serviciul PaaS dedicat acestui model.

În acest lab, folosim o funcție scrisă în **Python**:

- **Trigger**: HTTP (HttpTriggerTranscribe)
- **Input**: JSON cu două SAS URL-uri:
  - unul pentru fișierul audio de input;
  - unul pentru containerul de output.
- **Logica**:
  - trimite fișierul audio la Azure Speech-to-Text (batch);
  - așteaptă finalizarea transcrierii;
  - creează 3 fișiere:
    - JSON complet cu rezultatul;
    - TXT simplu cu tot transcriptul;
    - SRT (subtitrări) cu timpi și vorbitori (diarizare);
  - încarcă fișierele în containerul de Blob Storage;
- **Output**: un răspuns HTTP 200 cu link-uri către fișierele generate.

---

## 8. Localizarea funcției `transcribeaudio` în portal

### 8.1 – Deschiderea Function App-ului

1. În Azure Portal, caută:
   - **Function Apps** sau direct numele Function App-ului:
   - `transcribeaudio`
2. Deschide Function App-ul `transcribeaudio`.
3. Din meniul din stânga, selectează:
   - **Functions**.
4. Alege funcția:
   - `HttpTriggerTranscribe`.

![WebApp](../assets/images/lab4img/7.png)


---

## 9. Testarea funcției din Code & Test

### 9.1 – Deschiderea interfeței de test

1. În pagina funcției `HttpTriggerTranscribe`, mergi la:
   - **Code + Test**.
2. Apasă tab-ul:
   - **Test/Run**.

![WebApp](../assets/images/lab4img/8.png)



### 9.2 – Completarea body-ului JSON

În câmpul **Request body**, vom introduce un JSON cu:

- `input_sas_url` – SAS URL către fișierul audio de intrare;
- `output_container_sas_url` – SAS URL către containerul de ieșire (unde se vor salva fișierele rezultate).

Structura generală:

```json
{
  "inputFileSasUrl": "https://ropsaiacademy.blob.core.windows.net/test-function-input/team1.wav?sp=r&st=2025-11-23T13:38:23Z&se=2026-12-31T21:53:23Z&spr=https&sv=2024-11-04&sr=b&sig=xRPdbrIrTH9Wg1VyiNbjeoYEIVK8Q923I9HRX%2Be7HgQ%3D",
  "outputContainerSasUrl": "https://ropsaiacademy.blob.core.windows.net/test-function-output?sp=rcwl&st=2025-11-23T13:40:10Z&se=2026-12-30T21:55:10Z&spr=https&sv=2024-11-04&sr=c&sig=xl4vsS15xYhDmnmeWXjd7M8iN2Y6poCBU23ASr6tMDc%3D"
}

```

> [!IMPORTANT]
> În comanda primită în lab, înlocuiește:
> - `team1` cu numărul echipei tale: `team2`, `team3`, ... `team8`.
>
> Astfel, fiecare echipă lucrează în propriul „sub-folder” logic.

Pași:

1. Copiază JSON-ul de exemplu din documentul de lab (cel furnizat împreună cu SAS-urile corecte).
2. Lipește-l în câmpul **Body** la **Test/Run**.
3. Modifică segmentele `team1` → `teamX` în funcție de echipa ta.
4. Verifică să fie un JSON valid (ghilimele corecte, acolade închise).

### 9.3 – Rularea funcției

1. Apasă butonul **Run** / **Test**.
2. Așteaptă finalizarea execuției.

Dacă totul este corect:

- vei vedea un răspuns:
  - **HTTP 200 OK**;
- în body-ul răspunsului va apărea un JSON cu link-uri către fișierele salvate (TXT, JSON, SRT);
- în zona de **Logs** vei putea vedea mesajele interne ale funcției (stadiile procesării).

![WebApp](../assets/images/lab4img/9.png)


---

## 10. Verificarea fișierelor rezultate în Blob Storage

Funcția salvează fișierele transcrise în containerul:

- `test-function-output`

### 10.1 – Localizarea fișierelor TXT / JSON / SRT

1. În Azure Portal, mergi la:
   - **Storage accounts** → `ropsaiacademy`.
2. Navighează la:
   - **Data storage** → **Containers** → `test-function-output`.
3. În interior, caută folderul sau calea asociată echipei tale, de tip:
   - `team1`, `team2`, etc.
4. Deschide-l și identifică fișierele:
   - `*.json` – rezultatul complet al transcrierii;
   - `*.txt` – transcript simplificat;
   - `*.srt` – fișier de subtitrări.

![WebApp](../assets/images/lab4img/10.png)

---

## 11. Analiza fișierului SRT (diarizare + timestamps)

### 11.1 – Descărcarea și deschiderea fișierului `.srt`

1. Din containerul `test-function-output`, selectează fișierul cu extensia:
   - `.srt`
2. Apasă **Download** pentru a-l salva local.
3. Deschide fișierul cu un editor de text (ex. Notepad, VS Code).

![WebApp](../assets/images/lab4img/11.png)


În fișier vei observa:

- blocuri numerotate de subtitrări;
- intervale de timp (timestamp-uri) `start → end`;
- textul transcris;
- diarizare (identificarea vorbitorilor), de ex. `Speaker 1`, `Speaker 2`.

> [!TIP]
> Formatele SRT pot fi folosite ulterior pentru:
> - subtitrări video,
> - căutare în transcript,
> - analiză ulterioară prin alte servicii AI.

![WebApp](../assets/images/lab4img/12.png)


---

## 12. Monitorizarea funcției în Application Insights

Pentru Function App-ul `transcribeaudio` există un resource de **Application Insights** asociat, folosit pentru:

- monitorizarea performanței;
- analiza timpilor de execuție;
- identificarea erorilor;
- analiza request-urilor.

### 12.1 – Deschiderea Application Insights

1. În Azure Portal, caută:
   - **Application Insights**.
2. Selectează resursa Application Insights asociată funcției, de exemplu:
   - `transcribeaudio`
3. În meniul din stânga, explorează:

- **Performance** – timp mediu de răspuns, percentiles, distribuția timpilor;
- **Failures** – request-uri cu erori, excepții;
- **Requests** – lista request-urilor, coduri de status, durată;
- **Logs (Analytics)** – unde poți scrie interogări Kusto pentru a analiza în detaliu execuțiile.

![WebApp](../assets/images/lab4img/13.png)


> [!NOTE]
> Application Insights este o componentă critică în aplicațiile PaaS/Serverless – îți oferă vizibilitate în comportamentul real al aplicației fără să ai acces la „server” în sens clasic.

---

## 🔁 Recapitulare Lab 04

În acest laborator ai:

- văzut cum **Azure App Service** poate găzdui aplicații web securizate cu Entra ID;
- folosit o aplicație web care:
  - creează sesiuni și foldere dedicate în Blob Storage,
  - procesează documente cu **Azure Document Intelligence**,
  - traduce documente păstrând formatul lor;
- localizat și verificat fișierele traduse în containerul `translation-container` din `ropsaiacademy`;
- înțeles conceptul de **serverless computing** prin **Azure Functions**;
- testat funcția `HttpTriggerTranscribe`, care:
  - primește un fișier audio (prin SAS URL),
  - folosește Azure Speech-to-Text,
  - generează JSON, TXT și SRT;
- verificat fișierele rezultate în containerul `test-function-output`;
- explorat **Application Insights** pentru a monitoriza performanța și a analiza request-urile și log-urile funcției.

Acest lab arată cum poți construi scenarii reale de tip **„AI + PaaS + Serverless”** în Azure, fără să administrezi infrastructură clasică și folosind la maximum serviciile gestionate.
