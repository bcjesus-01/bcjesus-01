<!-- ============ BANNER ============ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=210&section=header&text=Bruno%20Cardoso&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Dados%20%C2%B7%20IA%20%C2%B7%20GenAI&descSize=22&descAlignY=60" alt="Bruno Cardoso: Dados, IA e GenAI" width="100%" />

<a href="https://github.com/bcjesus-01">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=4FC3F7&center=true&vCenter=true&width=640&lines=Estudante+de+Ci%C3%AAncia+da+Computa%C3%A7%C3%A3o+%C2%B7+UESC;Construo+aplica%C3%A7%C3%B5es+com+LLMs+e+RAG;Transformo+dados+de+sa%C3%BAde+em+insights;Em+busca+do+meu+primeiro+est%C3%A1gio" alt="Digitando: estudante de Ciência da Computação, LLMs e RAG, dados de saúde, primeiro estágio" />
</a>

<br/>

<a href="https://assistentecacic.me/"><img src="https://img.shields.io/badge/Assistente%20CACIC-no%20ar-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Assistente CACIC no ar" /></a>
<a href="https://www.linkedin.com/in/brunocj"><img src="https://img.shields.io/badge/LinkedIn-brunocj-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:bcjesus.dev@gmail.com"><img src="https://img.shields.io/badge/E--mail-bcjesus.dev@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail" /></a>

</div>

<br/>

> [!NOTE]
> **Procurando meu primeiro estágio** em **Análise de Dados / BI**, **Automação e IA** ou **IA Generativa**.
> *🇬🇧 Computer Science student at UESC (Brazil), working with data, LLMs and RAG, and looking for a first internship.*

---

## 👋 Sobre mim

Sou estudante de **Ciência da Computação na UESC** (7º semestre, conclusão em 2028), em **Ilhéus, Bahia**.
Gosto de ver uma ideia sair do papel e chegar ao usuário: do tratamento dos dados ao modelo, da API à interface, do deploy à avaliação do resultado.

---

## 📊 Em números

<div align="center">

| 🎓 **300+** | 📚 **60+** | 🧪 **25/26 · 13/20** | 🎤 **700+** | 🤝 **80** |
|:---:|:---:|:---:|:---:|:---:|
| alunos ativos de Ciência da Computação, público do assistente | documentos oficiais na base do RAG | acertos no conjunto de desenvolvimento e no held-out | participantes na 23ª Sinform | voluntários coordenados |

</div>

---

## 🚀 Projeto em destaque: Assistente Virtual do CACIC

Chatbot com **RAG** que responde dúvidas de estudantes de Computação da UESC (regulamentos, ACC, TCC, estágio, matrícula) usando **somente documentos institucionais** como fonte. **[Está no ar](https://assistentecacic.me/)**, e o código está em **[cacic_assistant_v2](https://github.com/bcjesus-01/cacic_assistant_v2)**.

```mermaid
flowchart LR
    D["📄 60+ documentos<br/>oficiais"] --> M["Markdown +<br/>divisão por artigo"]
    M --> Q[("Qdrant<br/>embeddings bge-m3")]

    U["🎓 Estudante"] --> F["Next.js"]
    F --> A["FastAPI<br/>streaming SSE"]
    A --> G{"LangGraph<br/>roteador"}
    G -->|"pergunta acadêmica"| R["RAG: busca 8 trechos,<br/>5 vão ao prompt com a fonte"]
    R --> Q
    R --> L["Gemini"]
    G -->|"saudação"| L
    L -->|"tokens"| F
    G <--> P[("PostgreSQL<br/>memória da conversa")]
```

**Como medi a qualidade** (dois conjuntos de perguntas, e o segundo nunca foi usado para ajustar nada):

```mermaid
xychart-beta
    title "Taxa de acerto (%)"
    x-axis ["Base", "Docs", "Busca", "FAQ", "Ajuste", "Held-out"]
    y-axis "Acerto (%)" 0 --> 100
    bar [23, 62, 73, 92, 96, 65]
```

- As **5 primeiras barras** são o conjunto de desenvolvimento (26 perguntas): documentos que faltavam, busca com mais trechos sem duplicados e FAQ reorganizado em pares de pergunta e resposta levaram de **6/26 (23%) para 25/26 (96%)**.
- A **última barra** é o conjunto **held-out** (20 perguntas inéditas): **13/20 (65%, IC 95% de 43% a 82%)**. É o número mais honesto, e ele aponta a próxima etapa: melhorar a busca.
- A reescrita da pergunta de acompanhamento antes da busca levou os casos de acompanhamento de **5/8 para 7/8**. Busca híbrida (BM25 + densa) foi testada e **revertida** por piorar a avaliação.

<details>
<summary><b>🔧 Detalhes de engenharia</b></summary>

<br/>

- **Ingestão:** PDFs em Markdown (`pymupdf4llm`), divisão por artigo e seção, FAQ curado com um trecho por par de pergunta e resposta.
- **Agente:** LangGraph com roteamento, prompt de ancoragem (resposta padrão quando a informação não consta) e memória de sessão em PostgreSQL.
- **Robustez:** modelo de reserva quando a API do Gemini retorna 503, limites de uso por conversa e por IP para proteger a cota gratuita.
- **Entrega:** CI (Ruff e pytest), Docker Compose e HTTPS com Caddy; auditoria de segurança com headers e docs da API desligados em produção.

</details>

---

## 🧩 Outros projetos

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🫁 <a href="https://github.com/bcjesus-01/Analise-de-Dados-de-Tuberculose-DATASUS">Epidemiologia da Tuberculose</a></h4>
      Análise de dados do SINAN (2014–2024) em Ilhéus e Itabuna, com pipeline de limpeza e 9 notebooks.<br/>
      Um dos achados: a cura foi de <b>84%</b> entre pacientes com moradia e de <b>41,9%</b> entre pacientes em situação de rua.<br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
      <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
    </td>
    <td width="50%" valign="top">
      <h4>🚲 <a href="https://github.com/bcjesus-01/case_analise_empresarial">Case de Vendas em Power BI</a></h4>
      Case hipotético: relatório mensal de vendas com duas visões (operacional semanal e executiva mensal), pipeline em Power Query e medidas em DAX.<br/>
      Conclusão: os descontos consomem a margem, e um teto de desconto pode aumentar o lucro sem vender mais.<br/><br/>
      <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI" />
      <img src="https://img.shields.io/badge/DAX-0078D4?style=flat-square" alt="DAX" />
      <img src="https://img.shields.io/badge/Power%20Query-217346?style=flat-square" alt="Power Query" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🔏 <a href="https://github.com/bcjesus-01/certificados-api">Certificados API</a></h4>
      Emissão em lote e validação pública de certificados com <b>assinatura digital PAdES (ICP-Brasil A1)</b>, API sem estado e portal em Next.js.<br/><br/>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
      <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
    </td>
    <td width="50%" valign="top">
      <h4>♟️ <a href="https://github.com/bcjesus-01/jogo_quoridor">Quoridor Distribuído</a> e 🎮 <a href="https://github.com/bcjesus-01/jogos_pygame_zero">Jogos em Pygame Zero</a></h4>
      Jogo distribuído com XML-RPC (Sistemas Distribuídos) e três jogos 2D, incluindo um roguelike com geração procedural de mapas.<br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/XML--RPC-555555?style=flat-square" alt="XML-RPC" />
    </td>
  </tr>
</table>

---

## 🧭 Trajetória em 2026

```mermaid
timeline
    title Do primeiro semestre de gestão ao primeiro estágio
    03/2026 : Presidente do CACIC (UESC)
            : Coordenação da 23ª Sinform, com 700+ participantes e patrocínio da iFood
    04/2026 : Cientista de dados voluntário no Centro de Biotecnologia e Genética
            : Dados do SINAN (DATASUS) sobre tuberculose em Ilhéus e Itabuna
    06/2026 : Diretoria de Marketing (Automação) na Life Jr.
            : Fluxos em n8n integrados ao WhatsApp
    11/2026 : Bolsista de Iniciação Científica (PROIC/UESC e FAPESB)
            : Modelos preditivos para sífilis congênita na Bahia, hoje no primeiro ciclo (extração e estruturação dos dados)
    2026 : Monitor de Programação (Python e C), bolsista PID
         : 3º lugar no Campeonato de Programação Universitária da UESC
```

---

## 🛠️ Stack

<div align="center">

**IA generativa**<br/>
<img src="https://img.shields.io/badge/RAG-5C6BC0?style=for-the-badge" alt="RAG" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white" alt="Qdrant" />
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />

**Dados**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
<img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" alt="Databricks" />
<img src="https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Airflow" />

**Engenharia e automação**<br/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />

**Linguagens**<br/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
<img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />

*Inglês avançado · Português nativo*

</div>

---

## 🤝 Vamos conversar?

Se você está contratando estagiários em dados, IA ou GenAI, ou quer trocar uma ideia sobre RAG, avaliação de LLMs e dados de saúde pública, **me chama**:

<div align="center">

<a href="https://www.linkedin.com/in/brunocj"><img src="https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Conectar no LinkedIn" /></a>
<a href="mailto:bcjesus.dev@gmail.com"><img src="https://img.shields.io/badge/E--mail-Enviar%20mensagem-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Enviar e-mail" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=110&section=footer" alt="" width="100%" />

</div>
