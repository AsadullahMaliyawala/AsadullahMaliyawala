<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark-v6.svg">
  <img alt="Asadullah Maliyawala, Data & AI Engineer and language-model researcher" src="assets/banner-light-v6.svg" width="100%">
</picture>

<p align="center">
  <a href="https://arxiv.org/abs/2611.31790"><img src="https://img.shields.io/badge/arXiv-2611.31790-b31b1b?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv paper"></a>&nbsp;
  <a href="https://huggingface.co/Asadullah1569"><img src="https://img.shields.io/badge/Hugging%20Face-Asadullah1569-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"></a>&nbsp;
  <a href="https://www.linkedin.com/in/asadullah-maliyawala/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHJlY3Qgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiByeD0iNCIgZmlsbD0iI2ZmZiIvPjxyZWN0IHg9IjQuNSIgeT0iOS41IiB3aWR0aD0iMyIgaGVpZ2h0PSIxMCIgZmlsbD0iIzBhNjZjMiIvPjxjaXJjbGUgY3g9IjYiIGN5PSI2LjIiIHI9IjEuOCIgZmlsbD0iIzBhNjZjMiIvPjxwYXRoIGQ9Ik0xMCA5LjVoMi45djEuNGMuNS0uOSAxLjYtMS43IDMuMi0xLjcgMyAwIDMuNSAyIDMuNSA0LjV2NS44aC0zdi01LjFjMC0xLjIgMC0yLjctMS43LTIuN3MtMS45IDEuMy0xLjkgMi42djUuMkgxMHoiIGZpbGw9IiMwYTY2YzIiLz48L3N2Zz4=" alt="LinkedIn"></a>
</p>

<br>

I build AI systems that run in production, and I study how language models work underneath.

I work as a **Data & AI Engineer** at The Media Gale, shipping LLM pipelines, agentic automation and ML models. Since 2023 I've also been an independent software engineer for clients in the US, UK, Canada and Australia. Based in Karachi, Pakistan.

## 🛠️ Products I build

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/logos/clausign.png" width="20" height="20" align="top" alt="Clausign logo">&nbsp;<b><a href="https://www.clausign.com">Clausign</a></b><br>
      <sub>Secure e-signature &amp; contract platform</sub><br><br>
      Sequential signing, identity-checked links, NDA-gated data rooms and contract tracking. AES-256 at rest, a SHA-256 tamper-evident audit trail, SSO and GDPR. Ships as web, iOS and Android apps, with a public REST API and webhooks.
    </td>
    <td width="50%" valign="top">
      <img src="assets/logos/fregio.png" width="20" height="20" align="top" alt="Fregio logo">&nbsp;<b><a href="https://www.fregio.ai">Fregio</a></b><br>
      <sub>AI agent that builds and runs websites</sub><br><br>
      Fregio's agent provisions, builds and edits WordPress sites end to end, generating PHP and theme code. Python orchestration with preflight checks, concurrency, backoff and webhook callbacks.
    </td>
  </tr>
</table>

**Now building: Canopy**, an AI operating system. A Secretary agent takes requests in plain language, plans the work and spawns specialist agents. Each agent has its own identity, tasks, isolated computer, tools, permissions, memory and audit trail. Security is enforced outside the model: sensitive tool calls go through a permission engine and a token-bound approval center, credentials are stored only as references, and workspaces never share data. Phase 1 (control plane and live command center) is built with FastAPI, Next.js, PostgreSQL, Redis and server-sent events; Docker sandboxes and Playwright browsers come next.

## 📄 Research

<a href="https://arxiv.org/abs/2611.31790"><img src="https://img.shields.io/badge/arXiv-cs.LG-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"></a>
<a href="https://huggingface.co/Asadullah1569/bytelm-local64-350m"><img src="https://img.shields.io/badge/weights-bytelm--local64--350m-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="weights"></a>
<a href="https://github.com/AsadullahMaliyawala/bytelm-local64"><img src="https://img.shields.io/badge/code-bytelm--local64-24292f?style=flat-square&logo=github" alt="code"></a>

**Byte Patches versus BPE at Matched Data: A Matched-Twin Comparison at 350M Parameters** (2026)<br>
A. Maliyawala, A. Lisal · [arXiv:2611.31790](https://arxiv.org/abs/2611.31790)

- Pre-trained two 350M-parameter language models on the same 10B bytes with matched compute: a tokenizer-free byte-patch model (`local64`) and an 8k-BPE twin.
- Built a matched-span evaluation so both models are scored on exactly the same byte ranges, with paired bootstrap and Holm-corrected tests.
- Result: the byte model wins on character-level tasks (CharBench **53.7% vs 40.0%**), while BPE stays about 5% ahead in bits-per-byte.
- Fully reproducible: frozen checkpoints with SHA-256 hashes, locked eval suites, and public weights and validation data.

**Crop Disease Detection Using Deep Learning**, Journal of Innovative Sciences Research and Computing (JISRC) · [DOI 10.31645/JISRC.25.23.1.8](https://doi.org/10.31645/JISRC.25.23.1.8)

Earlier work: Pakistani Sign Language recognition with deep learning and OpenCV, including robustness under degraded input.

## 🤝 Recent open-source contributions

Merged fixes in the Python AI and data ecosystem, each with tests.

<table>
  <tr>
    <td align="center" width="96"><a href="https://github.com/lancedb/lancedb/pulls?q=is%3Apr+is%3Amerged+author%3AAsadullahMaliyawala"><img src="https://github.com/lancedb.png?size=80" width="48" alt="LanceDB"><br><sub><b>LanceDB</b></sub></a><br><sub>✅ 4 merged</sub></td>
    <td align="center" width="96"><a href="https://github.com/qdrant/qdrant-client/pulls?q=is%3Apr+is%3Amerged+author%3AAsadullahMaliyawala"><img src="https://github.com/qdrant.png?size=80" width="48" alt="Qdrant"><br><sub><b>Qdrant</b></sub></a><br><sub>✅ 1 merged</sub></td>
    <td align="center" width="96"><a href="https://github.com/pydata/xarray/pulls?q=is%3Apr+is%3Amerged+author%3AAsadullahMaliyawala"><img src="https://github.com/pydata.png?size=80" width="48" alt="xarray"><br><sub><b>xarray</b></sub></a><br><sub>✅ 1 merged</sub></td>
  </tr>
</table>

- **xarray** · [Treat masked values as missing in in-place operations like `+=`, instead of silently using the data under the mask](https://github.com/pydata/xarray/pull/11955)
- **LanceDB** · [Support pydantic's `PastDate`, `FutureDate`, `PastDatetime` and `FutureDatetime` in table schemas](https://github.com/lancedb/lancedb/pull/5424)
- **LanceDB** · [Skip rows with no text when reranking with the AnswerDotAI and ColBERT rerankers, instead of failing the whole call](https://github.com/lancedb/lancedb/pull/5414)
- **LanceDB** · [Write `pandas.NA` as `NULL` in `table.update` instead of raising](https://github.com/lancedb/lancedb/pull/5408)
- **Qdrant** · [Use the per-call timeout as the gRPC deadline for collection and index operations](https://github.com/qdrant/qdrant-client/pull/1732)
- **LanceDB** · [Re-enable Python tests that were skipped on Windows and now pass there](https://github.com/lancedb/lancedb/pull/5326)

## 🧰 Stack

**AI & ML**<br>
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/static/v1?label=&message=scikit-learn&color=F7931E&style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Transformers">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
</p>

**AI tools & agents**<br>
<p>
  <img src="https://img.shields.io/badge/Microsoft%20Copilot-1F1F1F?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHJlY3QgeD0iMSIgeT0iMSIgd2lkdGg9IjEwLjUiIGhlaWdodD0iMTAuNSIgZmlsbD0iI0YyNTAyMiIvPjxyZWN0IHg9IjEyLjUiIHk9IjEiIHdpZHRoPSIxMC41IiBoZWlnaHQ9IjEwLjUiIGZpbGw9IiM3RkJBMDAiLz48cmVjdCB4PSIxIiB5PSIxMi41IiB3aWR0aD0iMTAuNSIgaGVpZ2h0PSIxMC41IiBmaWxsPSIjMDBBNEVGIi8+PHJlY3QgeD0iMTIuNSIgeT0iMTIuNSIgd2lkdGg9IjEwLjUiIGhlaWdodD0iMTAuNSIgZmlsbD0iI0ZGQjkwMCIvPjwvc3ZnPg==" alt="Microsoft Copilot">
  <img src="https://img.shields.io/badge/GitHub%20Copilot-000000?style=flat-square&logo=githubcopilot&logoColor=white" alt="GitHub Copilot">
  <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude">
  <img src="https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white" alt="Cursor">
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama">
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n">
</p>

**Cloud & DevOps**<br>
<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZD0iTTIuNSAxNC41YzUuNSA0IDEzLjUgNCAxOSAwIiBmaWxsPSJub25lIiBzdHJva2U9IiNGRjk5MDAiIHN0cm9rZS13aWR0aD0iMi40IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMTguMiAxMi42bDMuNiAxLjYtMS4zIDMuNyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjRkY5OTAwIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8+PHRleHQgeD0iMTIiIHk9IjEwLjUiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtZmFtaWx5PSJBcmlhbCxzYW5zLXNlcmlmIiBmb250LXdlaWdodD0iNzAwIiBmb250LXNpemU9IjkiIGZpbGw9IiNmZmYiPmF3czwvdGV4dD48L3N2Zz4=" alt="AWS">
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHJlY3QgeD0iMSIgeT0iMSIgd2lkdGg9IjEwLjUiIGhlaWdodD0iMTAuNSIgZmlsbD0iI0YyNTAyMiIvPjxyZWN0IHg9IjEyLjUiIHk9IjEiIHdpZHRoPSIxMC41IiBoZWlnaHQ9IjEwLjUiIGZpbGw9IiM3RkJBMDAiLz48cmVjdCB4PSIxIiB5PSIxMi41IiB3aWR0aD0iMTAuNSIgaGVpZ2h0PSIxMC41IiBmaWxsPSIjMDBBNEVGIi8+PHJlY3QgeD0iMTIuNSIgeT0iMTIuNSIgd2lkdGg9IjEwLjUiIGhlaWdodD0iMTAuNSIgZmlsbD0iI0ZGQjkwMCIvPjwvc3ZnPg==" alt="Azure">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>

**Web & back end**<br>
<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue.js">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP">
</p>

**Data & platforms**<br>
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white" alt="WordPress">
  <img src="https://img.shields.io/badge/Shopify-7AB55C?style=flat-square&logo=shopify&logoColor=white" alt="Shopify">
  <img src="https://img.shields.io/badge/Odoo-714B67?style=flat-square&logo=odoo&logoColor=white" alt="Odoo">
</p>

Also: RAG and embeddings, tool-using agents, LLM evaluation, Kafka, SSO, GDPR and SOC 2 controls, and authorized bug-bounty testing.

## 🎓 Education

- **B.Sc. (Hons) Data Science**, Ziauddin University, Karachi · 2021 – 2025
- Diploma in Software Development, Aptech · 2023

---

<p align="center">Open to <b>ML / AI engineering roles</b> (remote or in Pakistan) and to research collaborations on language models.<br>
The best way to reach me is <a href="https://www.linkedin.com/in/asadullah-maliyawala/">LinkedIn</a>.</p>
