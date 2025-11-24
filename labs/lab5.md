# Lab 05 – Scalabilitate pentru serviciile PaaS

> [!IMPORTANT]
> În acest laborator vei explora opțiunile de **scalare verticală și orizontală** pentru serviciile PaaS din Azure:
> - **Scale up** – creșterea resurselor pe o singură instanță (vCPU, RAM, caracteristici);
> - **Scale out** – creșterea numărului de instanțe care rulează aplicația;
> - concepte de scalare pentru baze de date PaaS.

---

## 🎯 Obiective

| # | Obiectiv |
|---|----------|
| 1 | Să înțelegi diferența dintre scalarea pe verticală și pe orizontală pentru un Web App PaaS |
| 2 | Să configurezi „Scale up” pentru o aplicație web, trecând la un plan superior (ex. Standard S1) |
| 3 | Să configurezi „Scale out” cu reguli bazate pe CPU utilizând autoscale rule-based |
| 4 | Să configurezi o regulă de „scale down” pentru reducerea numărului de instanțe când încărcarea scade |
| 5 | Să cunoști opțiuni tipice de scalare pentru baze de date PaaS (Azure SQL, etc.) |

---

## 1. Concept: Scale Up vs Scale Out

În Azure, scalabilitatea serviciilor PaaS se face în principal în două moduri:

- **Scale up (vertical)** – crești „puterea” unei instanțe:
  - mai multe vCPU,
  - mai multă memorie,
  - caracteristici suplimentare (sloturi de deployment, backup, etc.).
- **Scale out (orizontal)** – crești numărul de instanțe:
  - mai mulți workeri care rulează aceeași aplicație,
  - distribuirea load-ului între instanțe,
  - scenarii de high availability.

> [!NOTE]
> În App Service, **Scale up** se configurează la nivel de **App Service Plan**, iar **Scale out** se configurează la nivel de **App Service Plan** → **Scale out (App Service plan)**.

---

## 2. Scalare pe verticală (Scale up) pentru Web App

În acest pas vom crește resursele pentru planul de App Service pe care rulează aplicația de laborator, trecând pe un SKU de tip **Standard S1**.

### 2.1 – Localizarea planului de App Service

1. În [Azure Portal](https://portal.azure.com), în bara de căutare scrie:
   - `App Service plans`
2. Din listă, selectează planul de laborator, de exemplu:
   - `academy-plan`
3. Verifică în **Overview**:
   - regiunea,
   - SKU-ul curent (de ex. Free / Basic / alt Standard).

### 2.2 – Trecerea la un plan Standard S1 (Scale up)

1. În meniul planului `academy-plan`, mergi la:
   - **Scale up (App Service plan)**.
2. Vor fi afișate mai multe straturi (tiers):
   - Free, Shared, Basic, **Standard**, Premium, etc.
3. Selectează stratul **Standard** și SKU-ul:
   - `S1`
4. Confirmă schimbarea (Save / Apply).

![WebApp](../assets/images/lab5img/1.png)


> [!WARNING]
> În medii reale, „Scale up” poate avea impact de cost și poate presupune un scurt downtime. În contexte de producție, aceste modificări se planifică în ferestre de mentenanță.

5. După aplicarea modificării, revino în **Overview** și verifică faptul că:
   - **App Service plan** este acum de tip `Standard S1`.

---

## 3. Scalare pe orizontală (Scale out) – Rule-based autoscale

În acest pas vom configura **autoscale rule-based**, astfel încât numărul de instanțe să crească atunci când încărcarea pe CPU este ridicată și să scadă atunci când traficul se reduce.

### 3.1 – Accesarea Scale out

1. Rămâi în pagina planului de App Service `academy-plan`.
2. Din meniul din stânga, selectează:
   - **Scale out (App Service plan)**.
3. Asigură-te că este selectată opțiunea:
   - **Rule-based scaling** (nu „Manual scale”).

![WebApp](../assets/images/lab5img/2.png)


### 3.2 – Configurarea unui profil de autoscale

1. Creează sau editează un **profil de autoscale** (de ex. `Default profile`).
2. Setează:
   - **Minimum instances**: `1`
   - **Maximum instances**: de ex. `3`
   - **Default instance count**: `1` sau `2` (în funcție de scenariul dorit în lab).

![WebApp](../assets/images/lab5img/3.png)


> [!TIP]
> Limitele de minimum și maximum te ajută să controlezi costurile și să eviți supra-scalarea.

---

## 4. Adăugarea unei reguli de scale out (CPU > 80%)

Vom defini o regulă custom care:

- monitorizează **CPU Percentage**;
- dacă media CPU depășește `80%` pentru `15` minute;
- crește numărul de instanțe cu +1 (până la maximumul definit).

![WebApp](../assets/images/lab5img/4.png)


### 4.1 – Crearea regulii de Scale out

1. În pagina de **Scale out (App Service plan)**, în profilul activ de autoscale:
   - apasă pe **Add a rule**.
2. Configurează condiția astfel:

   - **Metric source**: `Current resource`
   - **Metric name**: `CPU Percentage`
   - **Time aggregation**: `Average`
   - **Operator**: `Greater than`
   - **Threshold**: `80`
   - **Duration (Time window)**: `15 minutes`
   - **Frequency of evaluation**: (de ex. `1 minute` / `5 minutes` – conform imaginii/indicatiilor din lab)

3. La acțiune (Scale action):

   - **Operation**: `Increase count by`
   - **Instance count**: `1`
   - **Cool down**: de ex. `5` sau `10` minute (timp în care nu se aplică o nouă creștere pentru a evita „flapping”).

4. Salvează regula.

> [!NOTE]
> În imaginea din lab, regula este setată astfel încât, dacă „încărcarea medie a CPU-ului va fi peste 80% într-un bucket de 15 minute”, se adaugă o instanță suplimentară.

---

## 5. Adăugarea unei reguli de scale down

Pentru a evita să rămânem cu prea multe instanțe în perioadele de trafic redus, definim și o regulă de **scale down**.

### 5.1 – Crearea regulii de Scale down

1. În același profil de autoscale, apasă din nou:
   - **Add a rule**.
2. Configurează condiția inversă, de exemplu:

   - **Metric name**: `CPU Percentage`
   - **Time aggregation**: `Average`
   - **Operator**: `Less than`
   - **Threshold**: de ex. `40`
   - **Duration**: `15 minutes` (sau conform imaginii din lab)

3. La acțiune:

   - **Operation**: `Decrease count by`
   - **Instance count**: `1`
   - **Cool down**: de ex. `10` minute.

4. Salvează configurația profilului de autoscale.

> [!TIP]
> Regula de scale down asigură faptul că, atunci când traficul scade, numărul de instanțe se reduce automat, optimizând costurile.

---

## 6. Scalabilitatea bazelor de date PaaS – exemple

Pe lângă App Service, și bazele de date de tip PaaS (de ex. **Azure SQL Database**) oferă opțiuni multiple de scalare, atât verticală, cât și orizontală (acolo unde se aplică).

Câteva exemple tipice (reflectate și în imaginile din document):

- **Azure SQL Database – Single database**:
  - scalare prin schimbarea SKU-ului (DTU-based sau vCore-based);
  - trecere la niveluri de servicii diferite (General Purpose, Business Critical, Hyperscale);
  - ajustarea numărului de vCore-uri și a cantității de storage.
- **Elastic pools**:
  - permit partajarea resurselor (DTU/vCore) între mai multe baze de date;
  - scalarea pool-ului afectează toate bazele de date din pool.
- **Serverless compute (unde este disponibil)**:
  - auto-pause atunci când baza de date nu este utilizată;
  - auto-resume la prima conexiune;
  - ajustarea automată a resurselor în intervalul configurat.

> [!NOTE]
> Principiul este similar cu cel folosit pentru App Service:
> - **Scale up**: alegerea unei configurații superioare (mai mult compute / IOPS / storage);
> - **Scale down**: revenirea la un nivel mai mic atunci când cerințele sunt reduse.

![WebApp](../assets/images/lab5img/5.png)

![WebApp](../assets/images/lab5img/6.png)

![WebApp](../assets/images/lab5img/7.png)

---

## 🔁 Recapitulare Lab 05

În acest laborator ai:

- analizat diferențele dintre **scalarea verticală (Scale up)** și **scalarea orizontală (Scale out)** pentru aplicațiile PaaS;
- configurat **Scale up** pentru App Service Plan (ex. trecerea la `Standard S1`);
- configurat **Scale out** cu **autoscale rule-based**, pe baza metricii **CPU Percentage**:
  - regulă de **scale out** (CPU > 80% pentru 15 minute → +1 instanță),
  - regulă de **scale down** (CPU < un anumit prag pentru o perioadă → -1 instanță);
- discutat opțiunile de scalare pentru baze de date PaaS (Azure SQL Database, elastic pools, serverless).

Aceste concepte stau la baza designului de aplicații moderne în Azure, unde poți adapta resursele dinamic la trafic și la cerințele de business, menținând în același timp controlul costurilor.
