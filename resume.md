
\documentclass[a4paper]{article}

\usepackage{fullpage}
\usepackage{charter}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[hidelinks]{hyperref}
\usepackage[left=1.6cm,right=1.6cm,top=1.5cm,bottom=1.5cm]{geometry}
\usepackage{enumitem}

\pagestyle{empty}
\raggedright
\setlength{\parindent}{0pt}

% Resume formatting
\newcommand{\header}[1]{
  \vspace{6pt}
  {\textsc{#1}}
  \vspace{-8pt}\\
  \hrulefill\\
}

\setlist[itemize]{
  leftmargin=15pt,
  itemsep=-2pt,
  topsep=2pt
}

\begin{document}

\vspace*{-35pt}

%================ CONTACT =================

\begin{minipage}[t]{0.68\textwidth}
    {\huge \scshape Pravargav Jetty}\\[4pt]
    Bengaluru, India\\
    \href{mailto:pravargav24@gmail.com}{pravargav24@gmail.com}\\
    \href{tel:+919391791103}{93917 91103}\\
    \textbf{\href{https://github.com/Pravargav}{GitHub}}
    \textbf{|}
    \textbf{\href{https://www.linkedin.com/in/pravargav-jetty-102662226/}{LinkedIn}}
\end{minipage}

\vspace{2mm}

%================ SUMMARY =================

\header{Professional Summary}

Software Engineer with 2 years of experience in enterprise
analytics, data warehousing, and application development.
Building expertise in Agentic AI and LLM applications using
Python, LangChain, LangGraph, MCP, and tool calling.
Hands-on experience designing multi-agent workflows,
integrating local LLMs, developing REST APIs, and building
full-stack AI applications.

%================ SKILLS =================

\header{Technical Skills}

\textbf{Programming:} Python, Java, SQL, PL/SQL\\

\textbf{AI Engineering:} LLMs, Prompt Engineering, RAG,
LangChain, LangGraph, LangSmith, Tool Calls, MCP,
Multi-Agent Systems\\

\textbf{Backend:} REST APIs, Node.js, Express.js, Flask,
JPA, Hibernate\\

\textbf{Frontend:} React.js, Streamlit, JSP, JSTL\\

\textbf{Databases:} Oracle Database, MongoDB, SAP HANA\\

\textbf{LLM \& Cloud Tools:} Mistral, Ollama, Whisper,
Gemini API, AWS, Git, TensorFlow

%================ EXPERIENCE =================

\header{Experience}

\textbf{Programmer Analyst -- Cognizant Technology Services}
\hfill \textit{2 years (Current)}

\begin{itemize}
    \item Developed enterprise analytics and planning solutions
    using \textbf{SAP Analytics Cloud (SAC)} to support
    business intelligence and decision-making.

    \item Worked on \textbf{SAC Planning}, data models,
    workflows, budgeting, and forecasting processes.

    \item Monitored and troubleshot \textbf{SAP BW/4HANA}
    process chains, data loads, and batch jobs.

    \item Worked with \textbf{SAP HANA}, data warehousing,
    and end-to-end \textbf{ETL} processes, including data
    integration, validation, root cause analysis, and troubleshooting.
\end{itemize}

\vspace{2mm}

\textbf{Junior Software Developer Intern -- KPIT Technologies}
\hfill \textit{4 Months}

\begin{itemize}
    \item Developed a Vehicle Availability System using
    \textbf{Java}, OOP, Collections, and Streams.

    \item Implemented \textbf{RESTful APIs} and database
    persistence using \textbf{JPA and Hibernate}.

    \item Built \textbf{JSP/JSTL} web interfaces and deployed
    applications on Apache Tomcat.
\end{itemize}

%================ PROJECTS =================

\header{Projects}


\textbf{Jira Ticket Router -- Multi-Agent AI System}
\textbf{| Python, Neuro SAN, Mistral, HOCON}

\begin{itemize}
    \item Built a hierarchical multi-agent workflow on
    \textbf{Neuro SAN} for enterprise ticket routing.

    \item Configured a \textbf{Supervisor agent} to delegate
    tasks across four domain agents: SAP, DataAnalytics, finance etc.

    \item Defined agent roles, instructions, and delegation
    logic using \textbf{HOCON} with Mistral LLM.
\end{itemize}


\vspace{1mm}





\textbf{Video-to-MCQ Generator -- Full-Stack AI Application}
\textbf{| Python, Flask, React, Node.js, Whisper, Ollama, FFmpeg, MongoDB}

\begin{itemize}
    \item Built an AI application to convert videos into
    transcriptions and automatically generated MCQs.

    \item Integrated \textbf{Whisper} for speech-to-text
    and local \textbf{Gemma 2B} inference via Ollama.

    \item Implemented video/audio processing using
    \textbf{FFmpeg}, Librosa, and SoundFile.

    \item Developed Flask and Express REST APIs for AI
    orchestration, MCQ parsing, and \textbf{MongoDB}
    persistence, with a React quiz interface.
\end{itemize}



%================ CERTIFICATIONS =================

\header{Certifications}

\begin{itemize}
    \item \textbf{Claude Certified Developer Foundation}
    \item \textbf{TensorFlow Developer Certificate}
    \item \textbf{AWS Certified Developer -- Associate}
\end{itemize}

%================ ACHIEVEMENTS =================

\header{Achievements}

\begin{itemize}
    \item \textbf{Team Lead \& Developer -- Cognizant OpenAI
    Codex Hackathon:} Led a 10-member team in full-stack
    application development.
\end{itemize}

%================ EDUCATION =================

\header{Education}

\textbf{KL University}
\hfill Guntur, India\\
Bachelor of Technology (CSE -- Honors in AI/ML)
\hfill 2021 -- 2025\\
\textit{CGPA: 9.08}

\end{document}
