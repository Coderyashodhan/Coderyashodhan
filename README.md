<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:0d1117,45:1f6feb,100:8957e5&height=260&section=header&text=Yashodhan%20Sakhare&fontSize=62&fontColor=ffffff&fontAlignY=42&desc=AI%2FML%20Engineer%20%7C%20Pune%2C%20India&descSize=20&descAlignY=64&descColor=e6edf3&animation=twinkling" alt="Yashodhan Sakhare">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&pause=1400&color=58A6FF&center=true&vCenter=true&width=760&height=44&lines=What+I%27ve+built%3A+7+AI+projects;CareerPilot+AI%3A+career+platform+with+an+AI+mentor;SmartCampus+AI%3A+WhatsApp+admission+bot+in+3+languages;AI+Job+Search+Agent%3A+live+jobs+from+4+sources;Student+Attendance+System%3A+face+recognition;Learning+and+Career+System%3A+AI+quizzes+and+roadmaps;Vehicle+Speed+Detection%3A+OpenCV+object+tracking;Patient+Bed+Booking%3A+hospital+resource+tracking" alt="Typing intro">
</p>

<p align="center">
  <a href="https://builtbyyashodhan.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-8957e5?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/yashodhan-sakhare/"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:sakhareyash64@gmail.com"><img src="https://img.shields.io/badge/Email-d14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open%20to%20work-Fresher-2ea44f?style=for-the-badge" alt="Open to work">
</p>

I've built 7 AI projects, including a career platform with an AI mentor, a WhatsApp admission bot in three languages, and a job search agent that pulls live listings.

I'm a final year student at MIT ADT University, Pune, studying Computer Science with AI and Data Analytics. Most of what I build is LLM apps: a model behind a Flask API, with a React site or a WhatsApp chat in front of it.

I'm looking for a fresher role in AI/ML engineering, software engineering or data analytics. Pune, Bangalore or remote.

<br>

## Projects

### CareerPilot AI
A career platform for students: ATS resume scoring, AI generated roadmaps, an application tracker and an AI mentor chatbot. It is live, with the React frontend on Netlify and the Flask API on Render.

Stack: React, Vite, Flask, SQLite, Gemini API

[Live demo](https://careerpilotai-builtbyyashodhan.netlify.app/) &nbsp;|&nbsp; [Code](https://github.com/Coderyashodhan?tab=repositories)

<details>
<summary>How it is wired</summary>

```mermaid
flowchart LR
    A[Browser] ==> B[React on Netlify]
    B ==> C[Flask API on Render]
    C ==> D[(SQLite)]
    C ==> E[Gemini API]
```

</details>

### SmartCampus AI
A WhatsApp assistant that answers admission questions in Hindi, Marathi and English. Built for a pharmacy college, and documented in an IEEE format research paper.

Stack: Groq (LLaMA 3.3 70B), Flask, Twilio API

[Code](https://github.com/Coderyashodhan?tab=repositories)

<details>
<summary>How it is wired</summary>

```mermaid
flowchart LR
    A[Student on WhatsApp] ==> B[Twilio]
    B ==> C[Flask agent]
    C ==> D[Groq LLaMA 3.3 70B]
    D ==> C
    C ==> B
```

</details>

### AI Job Search Agent
Collects live listings from Adzuna, Greenhouse, Lever and Ashby, filters them by the roles I want, and refreshes on a schedule. I use it for my own job search.

Stack: Python, Celery, Docker

[Code](https://github.com/Coderyashodhan?tab=repositories)

<details>
<summary>How it is wired</summary>

```mermaid
flowchart LR
    A[Adzuna, Greenhouse, Lever, Ashby] ==> B[Source adapters]
    B ==> C[Celery beat schedule]
    C ==> D[Filtered job list]
    E[Manual add form] ==> D
```

</details>

### Student Attendance System
Marks classroom attendance from a camera feed using face recognition. My final year group project, with a research paper.

Stack: Python, OpenCV, Flask

[Code](https://github.com/Coderyashodhan?tab=repositories)

### AI Personalized Learning, Assessment and Career System
A Flask platform that gives each student a personalized learning path, AI generated quizzes and skill based resource recommendations, using NLP and OpenRouter APIs.

Stack: Python, Flask, NLP, OpenRouter API

[Code](https://github.com/Coderyashodhan?tab=repositories)

### Vehicle Speed Detection
Real time vehicle speed estimation with OpenCV and object tracking, tested across different traffic conditions to get accurate readings.

Stack: Python, OpenCV, Object Tracking, Video Analytics

[Code](https://github.com/Coderyashodhan?tab=repositories)

### AI Powered Patient Bed Booking and Hospital Resource Management
A healthcare system for booking patient beds and tracking hospital resources in real time.

Stack: Python, Flask

[Code](https://github.com/Coderyashodhan?tab=repositories)

<br>

## Things that broke, and what fixed them

Deploying is where most student projects stop. These are real problems I hit and solved.

| What went wrong | Fix |
|:---|:---|
| The built frontend still called localhost in production | Pointed it at the deployed API |
| The browser blocked calls from Netlify to Render (CORS) | Allowed the frontend origin on the Flask API |
| Refreshing a page on Netlify returned 404 | Added a redirect rule so every route loads the app |
| Render had no deploy config | Wrote a render.yaml |
| The Gemini key would have been visible in the browser | Moved the AI mentor to a server side endpoint |
| The job agent Docker build failed | Pinned the base image to Python 3.12 slim bookworm |
| The scheduled task only searched one role | Looped over every preferred role |
| Scraping job sites risks breaking their terms | Built the Adzuna adapter as a licensed aggregator |

<br>

## Skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,js,java,react,flask,pytorch,tensorflow,opencv,mysql,mongodb,docker,azure,git&perline=13" alt="Skills">
</p>

Also: scikit learn, Pandas, NumPy, Celery, Vite, SQLite, Power BI, Tableau, Twilio API, Gemini, Groq, OpenRouter

<br>

## Experience

| Company | Role | Work |
|:---|:---|:---|
| CodSoft | AI/ML Intern | Movie recommendation system and a Tic Tac Toe playing agent in Python |
| LaunchED Global | AI Mentorship Program | Hands on machine learning and AI projects |
| Microsoft | Azure Intern | Core Azure services and cloud deployment |

## Education

B.Tech in Computer Science (AI and Data Analytics), MIT ADT University, Pune. CGPA 8.17

Diploma in Computer Engineering, MIT World Peace University, Pune

Certificates from IBM, Google, TATA Group, LearnQuest and EDUCBA

<br>

## What drives me

I'm passionate about using AI to make everyday life simpler, and I build projects that solve real problems for real people.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:8957e5,55:1f6feb,100:0d1117&height=120&section=footer" alt="">
</p>
