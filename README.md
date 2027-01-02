<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=200&section=header&text=Vidit%20Shrimali&fontSize=50&fontColor=00fff9&animation=twinkling&fontAlignY=40" width="100%"/>

<a href="https://github.com/Vidit-lab">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=FF66FF&center=true&vCenter=true&width=650&lines=AI+%26+ML+Engineer;Multi-Agent+Systems+Architect;Competitive+Programmer+%40+Codeforces;First-Principles+%E2%86%92+Production+Code" alt="Typing SVG" />
</a>

📍 Udaipur, India&nbsp;&nbsp;•&nbsp;&nbsp;🎓 IIT Bhilai — B.Tech. Data Science &amp; AI, 2028&nbsp;&nbsp;•&nbsp;&nbsp;🏆 Codeforces Specialist

<br/>

[![OpenLake](https://img.shields.io/badge/OpenLake-Maintainer-00fff9?style=for-the-badge&logo=github&logoColor=white&labelColor=0d0221)](https://github.com/OpenLake)
[![Email](https://img.shields.io/badge/Email-viditshrimali2006%40gmail.com-00fff9?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d0221)](mailto:viditshrimali2006@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d0221)](https://www.linkedin.com/in/vidit-shrimali-71a26331a)
[![Codeforces](https://img.shields.io/badge/Codeforces-Specialist-1E90FF?style=for-the-badge&logo=codeforces&logoColor=white&labelColor=0d0221)](https://codeforces.com/profile/vidit_shrimali)
[![GitHub](https://img.shields.io/badge/GitHub-Vidit--lab-181717?style=for-the-badge&logo=github&logoColor=00fff9&labelColor=0d0221)](https://github.com/Vidit-lab)
[![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white&labelColor=0d0221)](https://medium.com/@viditshrimali2006)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white&labelColor=0d0221)](https://x.com/vidit_shrimali)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f0c29,50:302b63,100:24243e&height=3&width=100%25" width="100%"/>

</div>

## 🧠 About Me

```yaml
engineer:
  name: "Vidit Shrimali"
  role: "AI Engineer & Competitive Programmer"
  focus: ["Machine Learning", "Multi-Agent Systems", "Real-world Deployment"]
  philosophy: "Bottom-up tinkering > Top-down theories"
  currently: "B.Tech in Data Science & AI @ IIT Bhilai (CGPA: 8.97/10)"
```

I build AI systems that leave the lab and actually ship — from a computer-vision pipeline deployed across 54 government health centres, to multi-agent voice systems making real outbound calls, to autonomous trading agents running 24/7. I compete on Codeforces to stay sharp on algorithms, and apply the same rigor to production ML.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f0c29,50:302b63,100:24243e&height=3&width=100%25" width="100%"/>

## 🌍 Open Source Contributions

I fix production problems in AI infrastructure: agent harnesses, model serving, inference routing, budget accounting and observability. The work spans 13 projects, including vLLM's semantic-router and AIBrix, NVIDIA's NemoClaw, LiteLLM, KServe, AG-UI and Hugging Face's smolagents.

**28 contributions:** 25 merged PRs · 2 co-authored · 1 credited fix

<details>
<summary><b>View all 28 contributions</b></summary>
<br/>

| PR and title | Broad area | Why it matters in production |
|---|---|---|
| **AG-UI Protocol** · [ag-ui #3715](https://github.com/ag-ui-protocol/ag-ui/pull/3715)<br/><sub>fix(adk-js): finish aborted runs as cancelled in default subagents="off" mode</sub> | Harness engineering | A deliberately stopped agent run ends as cancelled instead of as an error |
| **AG-UI Protocol** · [ag-ui #3716](https://github.com/ag-ui-protocol/ag-ui/pull/3716)<br/><sub>fix(claude-agent-sdk): emit RUN&#95;ERROR on is&#95;error results in nativeChildRecovery</sub> | Harness engineering | Failed agent runs report an error instead of appearing successful |
| **AG-UI Protocol** · [ag-ui #3719](https://github.com/ag-ui-protocol/ag-ui/pull/3719)<br/><sub>fix(adk-js): preserve streamed assistant message id across aggregate and tool-call parts</sub> | Harness engineering | Tool calls stay attached to the right message, with no phantom empty messages |
| **AG-UI Protocol** · [ag-ui #3720](https://github.com/ag-ui-protocol/ag-ui/pull/3720)<br/><sub>fix(adk-js): exclude unpersisted activity messages from unseen input checks</sub> | Harness engineering | UI-only messages no longer block human-approval resumes |
| **Microsoft** · [apm #7976](https://github.com/microsoft/apm/pull/7976)<br/><sub>fix(install): skip traversing hook set-aside paths and strip Windows drive (#7886)</sub> | Harness engineering | An unsafe hook path is skipped and named instead of crashing the tool |
| **Microsoft** · [apm #7977](https://github.com/microsoft/apm/pull/7977)<br/><sub>fix(hooks): share canonical+legacy recorded check in adoption&#95;pattern (#7884)</sub> | Harness engineering | Install and CI audit agree on upgraded repositories |
| **Perplexity AI** · [SPACE #3713](https://github.com/perplexityai/SPACE/pull/3713) (credited)<br/><sub>&#91;space&#93; seal a streamed btrfs restore from its own durable record</sub> | Harness engineering | Completed sandbox restores are no longer rejected or downloaded again |
| **NVIDIA** · [NemoClaw #15549](https://github.com/NVIDIA/NemoClaw/pull/15549)<br/><sub>fix(cli): let a closed terminal interrupt an apply instead of losing its state</sub> | Harness engineering | A dropped terminal session no longer kills a deployment before its state is saved |
| **NVIDIA** · [NemoClaw #15550](https://github.com/NVIDIA/NemoClaw/pull/15550)<br/><sub>fix(fabric-provider): recreate a sandbox deleted outside NemoClaw with its agent</sub> | Harness engineering | A deleted sandbox is recreated on the next apply instead of blocking the whole deployment |
| **NVIDIA** · [NemoClaw #15554](https://github.com/NVIDIA/NemoClaw/pull/15554)<br/><sub>fix(openshell-provider): clear a sandbox's cpu and memory limits when omitted</sub> | Harness engineering | Removing a CPU or memory limit takes effect instead of being silently ignored |
| **vLLM** · [aibrix #3799](https://github.com/vllm-project/aibrix/pull/3799)<br/><sub>&#91;Bug&#93; Grant the metadata service get on jobs/status for K8sJobRuntime</sub> | Model serving | A missing permission no longer fails every Kubernetes batch job |
| **vLLM** · [aibrix #3801](https://github.com/vllm-project/aibrix/pull/3801)<br/><sub>&#91;Bug&#93; Initialize batch storage and metastore in the batch worker</sub> | Model serving | Batch workers can read their input and write their output |
| **vLLM** · [aibrix #3802](https://github.com/vllm-project/aibrix/pull/3802)<br/><sub>&#91;Bug&#93; Read prepared output file IDs from the metastore in the batch worker</sub> | Model serving | Batch jobs can finish instead of running without output files |
| **KServe** · [kserve #6804](https://github.com/kserve/kserve/pull/6804)<br/><sub>fix(python): return the predictor's error status from a transformer</sub> | Model serving | Clients get the real error status, so retries work on 503 and 504 |
| **vLLM** · [vllm-omni #12672](https://github.com/vllm-project/vllm-omni/pull/12672)<br/><sub>&#91;Bugfix&#93;&#91;Diffusion&#93; Fix eager VAE tile memory profiling on MPS</sub> | Model serving | VAE tile memory profiling works on Apple Silicon instead of crashing |
| **vLLM** · [semantic-router #8436](https://github.com/vllm-project/semantic-router/pull/8436)<br/><sub>&#91;Bug&#93; Keep every Gemini parallel tool call in Chat streams</sub> | Inference routing | Streamed Gemini parallel tool calls all arrive instead of failing the turn |
| **vLLM** · [semantic-router #8438](https://github.com/vllm-project/semantic-router/pull/8438)<br/><sub>&#91;Bug&#93; Stop Qdrant semantic cache writes from replacing other partitions' entries</sub> | Inference routing | A reused request ID can't overwrite another tenant's cached answer |
| **vLLM** · [semantic-router #8439](https://github.com/vllm-project/semantic-router/pull/8439)<br/><sub>&#91;Bug&#93; Reclaim expired in-memory exact cache entries and evict them first</sub> | Inference routing | Expired cache entries free memory and are evicted before live ones |
| **BerriAI** · [litellm #59710](https://github.com/BerriAI/litellm/pull/59710) (co-author)<br/><sub>fix(router): apply an updated max&#95;parallel&#95;requests without a restart</sub> | Inference routing | Concurrency limit changes apply without a proxy restart |
| **PicadoLabs** · [ai-model-router #140](https://github.com/PicadoLabs/ai-model-router/pull/140)<br/><sub>fix(router): hydrate Thompson Sampling posteriors on startup and use atomic DB updates</sub> | Inference routing | Learned model preferences survive restarts and are no longer overwritten by other workers |
| **vLLM** · [semantic-router #9342](https://github.com/vllm-project/semantic-router/pull/9342)<br/><sub>&#91;Bug&#93; Settle token budgets with the provider's prompt tokens</sub> | Budget accounting | Token budgets count the provider's actual input tokens, not estimates |
| **BerriAI** · [litellm #59719](https://github.com/BerriAI/litellm/pull/59719) (co-author)<br/><sub>fix(router): bill the served fallback when a client hangs up after a mid-stream fallback</sub> | Budget accounting | Fallback output is charged to the right budget after a client hangs up |
| **Hugging Face** · [smolagents #3403](https://github.com/huggingface/smolagents/pull/3403)<br/><sub>Report streamed token usage once per request in API models</sub> | Budget accounting | Streamed token usage is no longer multiplied by the number of chunks |
| **vLLM** · [semantic-router #8435](https://github.com/vllm-project/semantic-router/pull/8435)<br/><sub>&#91;Bug&#93; Validate observability settings and honor the caller's trace sampling decision</sub> | Observability | Bad metrics settings are rejected at load instead of crashing the router |
| **vLLM** · [aibrix #3933](https://github.com/vllm-project/aibrix/pull/3933)<br/><sub>&#91;Perf&#93; vtc-basic: gate routine per-pod logs at V(4) and drop user IDs from logs</sub> | Observability | Less log noise on the routing hot path, and no user IDs in logs |
| **llm-d** · [llm-d-router #4740](https://github.com/llm-d/llm-d-router/pull/4740)<br/><sub>test(semconv): remove llm&#95;d&#95;test.go and cover target&#95;endpoints</sub> | Observability | Tests catch accidental renaming of a telemetry attribute |
| **vLLM** · [semantic-router #10143](https://github.com/vllm-project/semantic-router/pull/10143)<br/><sub>&#91;CI/Build&#93; Defer Go setup in Dequeue Report until a stale-base check is needed</sub> | CI and docs | CI skips expensive setup when no check is needed |
| **sktime** · [skpro #1123](https://github.com/sktime/skpro/pull/1123)<br/><sub>&#91;DOC&#93; Add formula docs for &#96;Uniform&#96; distribution</sub> | CI and docs | The Uniform distribution's formulas are documented |

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f0c29,50:302b63,100:24243e&height=3&width=100%25" width="100%"/>

## 💼 Experience

### Machine Learning Engineer Intern — Anveo Innovations
**Aug 2025 – Dec 2025 · Chhattisgarh, India**

Built and deployed an AI-powered child growth assessment system for the District Collector of Dhamtari — automated height & weight estimation directly from images, replacing manual anthropometric measurement.

- Collected and curated data from **8,568 children** across **258 centres**, deployed across **54 centres**
- Built an end-to-end inference pipeline (body segmentation → regression) served via AWS for scalable field use

<div align="center">

![Children Data](https://img.shields.io/badge/Children_Data-8%2C568-00fff9?style=flat-square&labelColor=0d0221)
![Centres Deployed](https://img.shields.io/badge/Centres_Deployed-54-ff66ff?style=flat-square&labelColor=0d0221)
![Centres Surveyed](https://img.shields.io/badge/Centres_Surveyed-258-bc13fe?style=flat-square&labelColor=0d0221)
![MAE Weight](https://img.shields.io/badge/MAE_Weight-1.8kg-00fff9?style=flat-square&labelColor=0d0221)
![MAE Height](https://img.shields.io/badge/MAE_Height-5.4cm-ff66ff?style=flat-square&labelColor=0d0221)
![R2 Weight](https://img.shields.io/badge/R2_Weight-0.77-bc13fe?style=flat-square&labelColor=0d0221)
![R2 Height](https://img.shields.io/badge/R2_Height-0.82-00fff9?style=flat-square&labelColor=0d0221)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f0c29,50:302b63,100:24243e&height=3&width=100%25" width="100%"/>

## 🚀 Featured Projects

### 🔹 [Velorah — Competitive Programming Intelligence Platform](https://github.com/Vidit-lab/Codeforces-Analytics-Website)
Analyzed 100,000+ Codeforces records to uncover the real drivers of rating progression, then turned the findings into an interactive analytics platform.
- Feature-engineered log-linear regression models on contest activity & consistency metrics
- 10 interactive visualizations delivering data-driven improvement insights

<div align="center">

![Records](https://img.shields.io/badge/Records_Analyzed-100K%2B-00fff9?style=flat-square&labelColor=0d0221)
![R2 Score](https://img.shields.io/badge/Model_R2-75%25%2B-ff66ff?style=flat-square&labelColor=0d0221)
![Visualizations](https://img.shields.io/badge/Visualizations-10-bc13fe?style=flat-square&labelColor=0d0221)

</div>

### 🔹 [Cold Calling Army — Multi-Agent Customer Acquisition Platform](https://github.com/Vidit-lab/Cold-Calling-Army)
A Hindi-first multi-agent voice system that autonomously qualifies leads and syncs to CRM in real time using the Gemini Live APIs.
- Production-grade agent orchestration on GCP with real-time tool use and observability
- Validated live in the field, not just in simulation

<div align="center">

![Concurrent Agents](https://img.shields.io/badge/Concurrent_Agents-3-00fff9?style=flat-square&labelColor=0d0221)
![Latency](https://img.shields.io/badge/Avg_Latency-1.4s-ff66ff?style=flat-square&labelColor=0d0221)
![Live Calls](https://img.shields.io/badge/Live_Calls-78-bc13fe?style=flat-square&labelColor=0d0221)
![Cost](https://img.shields.io/badge/Cost_per_Min-Rs._2.5-00fff9?style=flat-square&labelColor=0d0221)

</div>

### 🔹 [AlphaMemoir — Memory-Native Multi-Agent Trading System](https://github.com/Vidit-lab/HFT-Agent-Team)
A self-improving, 24/7 crypto trading platform (ccxt/Binance) orchestrating 8 LLM agents across a LangGraph pipeline with code-enforced risk guardrails.
- Retrieval-augmented memory layer on self-hosted Supermemory — 5 memory types, 768-dim ONNX vectors, hybrid semantic search
- Full-stack React dashboard backed by a 20-endpoint REST API

<div align="center">

![LLM Agents](https://img.shields.io/badge/LLM_Agents-8-00fff9?style=flat-square&labelColor=0d0221)
![Cycle Time](https://img.shields.io/badge/Cycle_Time-3s-ff66ff?style=flat-square&labelColor=0d0221)
![Memory Types](https://img.shields.io/badge/Memory_Types-5-bc13fe?style=flat-square&labelColor=0d0221)
![Tests](https://img.shields.io/badge/Automated_Tests-145-00fff9?style=flat-square&labelColor=0d0221)
![Endpoints](https://img.shields.io/badge/API_Endpoints-20-ff66ff?style=flat-square&labelColor=0d0221)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f0c29,50:302b63,100:24243e&height=3&width=100%25" width="100%"/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f0c29,50:302b63,100:24243e&height=3&width=100%25" width="100%"/>

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,cpp,pytorch,sklearn,opencv,fastapi,docker,aws,gcp,supabase,postgres,git,github,linux&theme=dark" />

<br/><br/>

![LangChain](https://img.shields.io/badge/-LangChain-1a1a2e?style=for-the-badge&logoColor=00fff9)
![LangGraph](https://img.shields.io/badge/-LangGraph-24243e?style=for-the-badge&logoColor=ff66ff)
![RAG](https://img.shields.io/badge/-RAG-302b63?style=for-the-badge&logoColor=bc13fe)
![Multi Agent Systems](https://img.shields.io/badge/-Multi--Agent%20Systems-1a1a2e?style=for-the-badge&logoColor=00fff9)
![LLM Applications](https://img.shields.io/badge/-LLM%20Applications-24243e?style=for-the-badge&logoColor=ff66ff)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f0c29,50:302b63,100:24243e&height=3&width=100%25" width="100%"/>
