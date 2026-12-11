# Hi there, I'm Sandeep Maity 👋

### Cloud and AI solutions architect

I design AWS platforms and ship GenAI/RAG to production. I've spent 10+ years building and running systems in the cloud, and most of my work now sits where cloud architecture, DevOps and AI meet.

### 🧭 What I care about

- Infrastructure that one person can understand, run and afford: start simple, and add complexity only when the workload really asks for it.
- AI features that are measured with evals, latency and cost per request, not demos that only work on a good day.
- Writing decisions down: every significant choice gets a decision record with the options, the trade-offs and why one of them won.

### 🛠️ What I work on

- **Cloud:** AWS architecture across compute, networking, storage and security, designed with cost in mind from day one.
- **DevOps:** infrastructure as code with Terraform, CI/CD with GitHub Actions, containers, and release pipelines that roll back on their own.
- **AI:** generative AI and retrieval-augmented generation (RAG) on Amazon Bedrock, from the first prototype to a production service.
- **System design:** clear boundaries between components, typed contracts, and architectures that are easy to change later.

### 🌱 Now

- Building [sandeepmaity.dev](https://sandeepmaity.dev), my own self-hosted publishing platform, in public, on AWS with Terraform.
- Writing a hands-on guide to Amazon Ergo, AWS's new open-weight model for coding and agent work, running on Amazon Bedrock.
- Learning applied AI, and preparing for **AWS Certified Solutions Architect – Professional (SAP-C03)** and **Claude Certified Architect**.

### ✍️ Recent writing

- **Amazon Ergo on Amazon Bedrock: a hands-on guide** · in progress, Dec 2026

### 🏗️ Things I've built

**[sandeepmaity.dev](https://sandeepmaity.dev):** a self-hosted, Ghost-like publishing platform with a private admin, a block editor and swappable themes. It runs on Next.js, Payload CMS and MongoDB, on AWS, provisioned with Terraform and deployed with GitHub Actions. The code goes public soon.

```mermaid
flowchart LR
  R[Readers] --> CF[CloudFront + WAF]
  CF --> H[EC2 host · Docker Compose]
  H --> W[Next.js site]
  H --> C[Payload CMS]
  W -->|typed SDK| C
  C --> DB[(MongoDB Atlas)]
  C --> S3[(S3 media)]
  O[Me] -->|admin · TOTP| CF
```

### 🔗 Connect with me

<a href="https://sandeepmaity.dev"><img align="left" width="22" alt="sandeepmaity.dev" src="assets/website.svg" /></a>
<a href="https://in.linkedin.com/in/sandeepmaity-dev"><img align="left" width="22" alt="Sandeep Maity | LinkedIn" src="assets/linkedin.svg" /></a>
<br />
