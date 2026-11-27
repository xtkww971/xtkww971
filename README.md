<div align="center">
<h4> Introduction </h4>
[Kongju University] [Computer Science] <br> 

Contact <br>
<a href="mailto:xtkww97178@gmail.com"><img src="https://img.shields.io/badge/Gmail-xtkww97178@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"/></a><br>
<a href="https://xtkww971.tistory.com/"><img src="https://img.shields.io/badge/Blog-000000?style=flat-square&logo=tistory&logoColor=white"/></a><br>
</div>

<h2> Tech Stack </h2>

**Language** <br>
<img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white"/>

**Backend** <br>
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white"/>

**Database** <br>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white"/>
<img src="https://img.shields.io/badge/PgBouncer-336791?style=flat-square&logo=postgresql&logoColor=white"/>

**Cloud** <br>
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/>
<img src="https://img.shields.io/badge/Amazon%20EKS-FF9900?style=flat-square&logo=amazoneks&logoColor=white"/>
<img src="https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white"/>
<img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/>
<img src="https://img.shields.io/badge/GKE-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/>
<img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white"/>

**Infra & DevOps** <br>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/k3s-FFC61C?style=flat-square&logo=k3s&logoColor=black"/>
<img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white"/>
<img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white"/>
<img src="https://img.shields.io/badge/Envoy-AC6199?style=flat-square&logo=envoyproxy&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>

<h2> Experience </h2>
[Traning] [AI based AWS Cloud WebService Development - fourth term] (2025.06.30 ~ 2025.07.25) 
<a href="./files/AWS_cloud_certification.pdf"><img src="https://img.shields.io/badge/PDF-EA4335?style=flat-square&logo=adobeacrobatreader&logoColor=white"/></a><br>
<br>
[Circle] [Nimda Security] [Vice President] (2026.03 ~ ) <br>

<h2> Awards </h2>
🏆 [SoftBank Hackathon 2026 in Korea (Powered by Progate & KOREC)] [Main Round - Excellence Award (2nd Place)] [Team Echo] (2026.11.07 ~ 2026.11.08)
<a href="./files/2026_softbank_hackathon_award.pdf"><img src="https://img.shields.io/badge/PDF-EA4335?style=flat-square&logo=adobeacrobatreader&logoColor=white"/></a><br>

<h2> Project </h2>

### [EchoPort - Multi-Cloud Disaster Migration Platform] 🏆
- Link : [[Team Echo](https://github.com/Softbank-Hackathon-2026-Team-Echo)] [[echo-infra](https://github.com/Softbank-Hackathon-2026-Team-Echo/echo-infra)]
- Feature : A multi-cloud management platform that manages AWS, GCP and on-premise clusters from a single console, and migrates live services (including the DB) to a safe region before a disaster without downtime, then rolls them back once it is over. Won the Excellence Award at SoftBank Hackathon 2026.
- Role : [Infrastructure Engineer]
  - Built the DB cutover / rollback pipeline with PostgreSQL logical replication and PgBouncer (AWS Tokyo → GCP Seoul), run as a Kubernetes Job on GKE
  - Split the PgBouncer pool layer from the DB and implemented source-DB failure promotion & resync
  - Added request journaling and replay at the Envoy entry point to prevent lost writes during failover
  - Provisioned the AI sandbox VM and test DB for isolated AI-driven verification
- Tech : [AWS EKS, GCP GKE, k3s, Terraform, Envoy, PostgreSQL, PgBouncer, Cloudflare]
- Date : `2026.11`

### [Nimda-Security Web Service]
- Link : [[Nimda Security Web](https://github.com/Nimda-Security/Nimda)]
- Feature : An internal community platform for security club members, integrated with a CTF server to manage problem solving, real-time scoreboards, and knowledge sharing.
- Role : [Backend Engineer]
- Tech : [Spring Boot, MySQL, Java, AWS, Docker, Nginx]
- Date : `2025.09` ~ 

### [CTF Server]
- Link : [[CTF Server](https://github.com/Nimda-Security/Nimda-CTF)]
- Feature : A microservice-based CTF challenge core platform designed to handle problem serving, flag verification, and real-time score calculation independently from the main community service.
- Role : [Backend Engineer,  Infrastructure Engineer]
- Tech : [Go ,AWS , Docker, Redis]
- Date : `2026.07` ~ `2026.12`
