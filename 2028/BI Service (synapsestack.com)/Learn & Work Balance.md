This 28-week schedule follows a **"Learn-Build-Deploy"** loop. It assumes you can dedicate roughly 15–20 hours a week.

Average on 1.5 Courses per week.

---

## **Phase 1: The Foundation (Weeks 1–7)**

**Goal:** Build the "Ingestion Engine" and a database that doesn't crash.
Weeks 1-5: Learning
Weeks 6-7: Developing

- **Study:**
    - [Golang]([[LearningResources#Golang]]) (Focus on Syntax & Goroutines).
    - [Linux]([[Learning Resources#System (Linux)]]) (Focus on Memory & Cgroups).
    - [PostgreSQL]([[Learning Resources#[PostgreSQL](https //www.coursera.org/specializations/vector-database-fundamentals)]]) (Focus on Basic SQL & pgvector setup).
    - [Git]([[Learning_Resources#Git]]).
    - [Docker]([[Learning Resources#[Docker & Kubernetes](https //www.coursera.org/learn/ibm-containers-docker-kubernetes-openshift)]]).
    - [AWS]([[Learning Required#[AWS Development]([https //www.coursera.org/learn/packt-application-scalability-monitoring-and-developer-tools-m8eur?specialization=packt-aws-certified-developer-associate](https //www.coursera.org/specializations/packt-aws-certified-developer-associate)).

- **Build:** 
	- Set up your **AWS Lightsail** instance (2GB RAM).
	- Set up Development & Deployment Pipelines.
    - Configure a **4GB Swap File** and **Cgroups** to cap RAM.
    - Write a **Go (Colly)** scraper for one industry.
    - Store the scrapped data in a PostgreSQL database.

- **Milestone:** Data is flowing from the web into a PostgreSQL table.

---

## **Phase 2: Data Engineering & Analytics (Weeks 8–12)**

**Goal:** Turn "Raw Scrapes" into "Business Logic."
Weeks 8-10: Learning
Weeks 11-12: Development

- **Study:** 
	- [Data Engineering]([[Learning Resources#AI & DATA]]) *(DeepLearning.AI & AWS Data Engineering)* (Focus on Ingestion & Transformation).
    - [Business & Financial Modelling]([[Learning Resources#Business and Financial Modeling]]) (Focus on Success Metrics).

- **Build:** 
	- Write the Go "Wrangler" to clean the scraped data (Entity Resolution).
    - Create SQL Views in **PostgreSQL** that calculate "Average Startup Cost" and "Success Density" per zip code.
    - Perform your first **Vector Search** using `pgvector` to find "Lookalike" businesses.

- **Milestone:** You can run a manual query to see the "Gap Analysis" for an industry.

---

## **Phase 3: The Intelligence Layer (Weeks 13–19)**

**Goal:** Integrate the "Brain" using Python and Local AI.
Weeks 13-17: Learning
Weeks 18-19: Development

- **Study:** 
	- [LLMs]([[Learning Resources#AI & DATA]]) *(LLM)* (Focus on Quantisation Llama-cpp/Ollama).
	- [AI]([[Learning Resources#AI & DATA]]) *(AWS Artificial Intelligence, RAG & Agentic AI)*.
    - [BI]([[Learning Resources#Business Analysis]]) (Focus on visualising outcomes).
    - [Business Strategy]([[Learning Resources#[Business Strategy](https //www.coursera.org/specializations/business-strategy)]]).
    
- **Build:** 
	- Train a small **XGBoost** model in Python to predict "Probability of Success."
    - Quantize a **Llama 3 (3B)** model to 4-bit (GGUF format) and run it via **Ollama**.
    - Create a Go-to-Python bridge (API) so Go can request a "Success Score."

- **Milestone:** Your backend can now "predict" the future based on user input.

---

## **Phase 4: The Delivery & Launch (Weeks 20–28)**

**Goal:** Professional UI and Stress-Testing for 1,000 Users.
Weeks 20-26: Learning
Weeks 27-28: Development

- **Study:** 
	- [NuxtJS & VueJS Fundamentals]([[Learning Resources#Web Development]]).
	- [Networking]([[Learning Resources#[Networking](https //www.coursera.org/specializations/pearson-linux-networking-basics-and-beyond)]]).
    - [Marketing]([[Learning_Resources#Marketing]]) (Focus on SEO/User Experience).

- **Build:** 
	- Develop the **NuxtJS + Vuetify** frontend (The "Wizard" UI).
    - Implement the **Go Connection Pool** (SetMaxOpenConns) to save RAM.
    - Run a load test (using a tool like `k6`) to simulate 50 concurrent users.

- **Milestone:** **FoundryFlow** is live, stable, and ready for your portfolio.    

---

## **The "Daily Ritual" for Success**

To stay on track, split your time using the **70/30 Rule**:

- **70% Building:** Writing code, debugging SQL, or configuring AWS.
- **30% Learning:** Watching Coursera videos specifically to solve the _next_ block in your code.

### **Pro-Tip: Start with "Constraint First"**

Do not wait until Week 8 to worry about memory. **This week**, as soon as you get your AWS instance, try to run a simple Go script and a PostgreSQL container simultaneously and monitor them with the `top` or `htop` command. If you can keep the "Idle" RAM usage under 500MB, you are winning.

---
## **Phase 5: CI/CD**

**Goal:** Focus on continues improvements.

- **Study:** 
	- [Add-ons]([[Learning Resources#Finance & Evaluations (Extra)]])

- **Milestone:** Add extra features to your Web App to help users with more in-depth analysis of markets and competition.

---
