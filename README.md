# Khine Zar Thwe

**Software Engineer · System Analyst · .NET Developer** | New Zealand

I am a software engineer with over 10 years of experience in software development, system analysis, application modernisation and production support. I work mainly with C#, .NET, SQL and REST APIs, from understanding requirements through to testing and release.

I recently completed a Master of Computer and Information Sciences with First Class Honours at Auckland University of Technology (AUT). My dissertation studied how far we can trust the explanations given by large language models.

[LinkedIn](https://www.linkedin.com/in/khine-zar-thwe)

## Featured projects

### StyleHub

A web app that brings products from several fictional fashion stores into one catalogue. Shoppers search in plain English and get complete outfit ideas, each with a short reason.

- AI reads the request, while price, size, category and colour are applied as strict filters in SQL
- Outfits are scored by unit-tested C# rules, then AI chooses the best ones and explains them
- Search and outfit ideas keep working without AI, using keywords and rules

**Tech:** C#, ASP.NET Core, EF Core, PostgreSQL with pgvector, Azure OpenAI, React, TypeScript, Docker, xUnit, GitHub Actions

**Status:** Finishing touches in progress. Code to be published soon.

<img src="images/stylehub-outfits.jpg" alt="StyleHub outfit ideas for a smart casual winter dinner under $500" width="700">

### Trustworthiness of LLM Explanations

My master's dissertation. It proposes a framework that measures how trustworthy AI explanations are when checking facts, comparing LLaMA-3.1-8B and GPT-4o-mini with a DistilBERT baseline on the FEVER dataset.

- Measures three things: use of evidence, logical consistency and hallucination risk
- Looks for correct answers that come with untrustworthy explanations

**Tech:** Python, NLP, Transformers, LLMs

**Main finding:** The more accurate model did not get higher trust scores. GPT-4o-mini gave more correct answers, but LLaMA's explanations scored higher on average.

<img src="images/accuracy-and-trust.png" alt="Chart of accuracy and trustworthiness score. GPT-4o-mini is more accurate, and LLaMA 3.1-8B has higher trust scores on average." width="600">

[Read the paper (PDF)](documents/trustworthiness-of-llm-explanations.pdf)

### Archer

A freelance marketplace with a web app, a mobile app and a shared REST API. Clients post jobs, and freelancers find them and send proposals. The web app works in English and Burmese. Built with an AI-assisted workflow.

**Tech:** React, React Native, TypeScript, Node.js, Express, Prisma, SQLite

<img src="images/archer-freelancers.png" alt="Archer page for finding freelancers" width="700">

[Web app](https://github.com/khinezarthwedev/archer-app) · [Mobile app](https://github.com/khinezarthwedev/archer-mobile) · [API](https://github.com/khinezarthwedev/archer-api)

## Skills

| Area | Details |
|------|--------------|
| **Backend** | C#, .NET, ASP.NET Core, Entity Framework, REST APIs, Node.js |
| **Frontend** | React, TypeScript, JavaScript, HTML, CSS |
| **Database** | SQL Server, PostgreSQL, Oracle, SQLite |
| **Cloud and DevOps** | Microsoft Azure, Docker, Git, GitHub Actions |
| **AI and data** | Azure OpenAI, Python, machine learning, NLP |
| **Analysis** | Requirements, system integration, testing, release preparation, production support |

## Open to work

I am looking for Software Engineer, .NET Developer and System Analyst roles in New Zealand. The best way to reach me is on [LinkedIn](https://www.linkedin.com/in/khine-zar-thwe).
