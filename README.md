# Hi, I'm Ciao-Yu Chuang 莊喬宇

**AI security undergraduate building guards that stop LLM jailbreaks before the first token.**
研究方向：在大型語言模型輸出第一個字之前，從內部狀態偵測並攔下越獄攻擊。

AI & Information Security, Fu Jen Catholic University (minor in Information Management) · New Taipei City, Taiwan
輔仁大學 人工智慧與資訊安全學士學位學程（輔系 資訊管理）· GPA 3.81 / 4.0

> **Open to internships** in AI / security engineering — Summer 2027 through the 2027–28 academic year.
> 尋找 AI／資安工程實習機會：2027 暑假起至大四整年皆可。

---

## At a glance｜成果一覽

| | |
|---|---|
| **Black Hat Asia 2027** | Briefings submission, first author, under review｜Briefings 投稿審查中，第一作者 |
| **2026 Taiwan–France Workshop on Cybersecurity & AI** | Student poster, first author｜學生海報，第一作者 |
| **CYBERSEC 2027** | Track talk submission, speaker, under review｜分堂議程演講投稿審查中，講者 |
| **AMEE 2026** | Short Communication presented, co-author｜研討會摘要已發表，共同作者 |
| **Team lead** | 5-student research team, Prof. Ching-Hao Mao's lab｜五人研究團隊組長 |

---

## Featured work｜代表作品

### 1. Hidden-state jailbreak guard for LLMs｜LLM 隱藏狀態越獄偵測
`LLM Security` `Interpretability` `PyTorch` `Transformers` · Team lead · 2026–present

**Problem｜問題** — Output filters only catch a jailbreak after the model has already started answering.
輸出端過濾只能在模型開始回答之後才攔截。

**Approach｜做法** — Read the model's internal hidden states *before generation* and decide whether to stop the request. We compared two "lenses" for reading those states (Jacobian lens vs. logit lens), then built the guard on raw hidden states and are evaluating it across 7 small open-weight models (≤2B).
在生成之前讀取模型內部的隱藏狀態判斷是否攔截；比較 Jacobian lens 與 logit lens 兩種讀法後，改以原始隱藏狀態建立守門員，並在 7 個 2B 以下的開源小模型上評估。

**My role｜我的角色** — Team lead: set the research direction, designed the experiments, and wrote the papers as first author.
擔任組長：訂研究方向、設計實驗，並以第一作者撰寫論文。

**Output｜成果**
- *Check Your Lens Before You Guard: Jacobian vs. Logit Lens for Jailbreak Monitoring in an SLM* — student poster, 2026 Taiwan–France Joint Research Workshop on Cybersecurity & AI (first author)
- *Detecting Jailbreaks Before the First Token: A Hidden-State Guard* — Black Hat Asia 2027 Briefings (first author, under review)
- *讓小模型自己帶守門員：邊緣 AI 越獄防護的多模型實測與踩坑紀錄* — CYBERSEC 2027 track talk (speaker, under review)

**Status｜狀態** — Detector evaluation in progress, built on the baseline below. Code is lab-internal.
偵測器評估進行中，建立在下方的 baseline 之上；程式碼為實驗室內部資料，暫不公開。

---

### 2. J-space Jailbreak Study — reproducible baseline｜可重現的越獄研究 baseline
`Reproducibility` `Qwen2.5` `PyTorch` · Author · 2026

**Problem｜問題** — Hidden-state jailbreak research is hard to compare when every team measures differently.
各團隊量測方式不同，隱藏狀態越獄研究很難互相比較。

**Approach｜做法** — A Stage-0 instrumentation baseline: a fixed 10-case jailbreak test set (JBB-10), local Qwen2.5-0.5B / 1.5B models, and multi-layer hidden-state measurements captured *before* generation, alongside the model's behavior. Designed so the full run reproduces with a single command across machines.
Stage-0 量測 baseline：固定的 JBB-10 測試集、本機執行的 Qwen2.5-0.5B／1.5B，在生成前擷取多層隱藏狀態並記錄模型行為；設計成一行指令就能在不同電腦重現。

**Output｜成果**
- 120 cases completed (60 per model) on a laptop (Apple M2 Pro, 16 GB) — median ~3.4 s/case (0.5B), ~6.7 s/case (1.5B)
  兩個模型各完成 60 個案例，筆電即可執行
- Cross-hardware / cross-OS reproduction runs in progress
  正在不同硬體與作業系統上進行重現測試

**Status｜狀態** — Code is lab-internal. Next: matching J-Lens comparison, blind human review, held-out classifier, causal experiments.
程式碼為實驗室內部資料，暫不公開。

---

### 3. Classifying residents' reflections with Chinese BERT｜以中文 BERT 分類住院醫師反思
`NLP` `Multi-label Classification` `TensorFlow` · Co-author · 2026

**Problem｜問題** — Grading reflective writing against Bloom's taxonomy by hand is slow and inconsistent.
人工依 Bloom 認知層級評分反思文章，費時又不一致。

**Approach｜做法** — Fine-tuned a Chinese BERT (`hfl/chinese-bert-wwm-ext`) as a multi-label classifier over five Bloom levels, with per-label threshold tuning.
微調中文 BERT 做五個 Bloom 層級的多標籤分類，並逐標籤最佳化判斷門檻。

**My role｜我的角色** — Built the training and evaluation pipeline and delivered results to the research team.
負責模型訓練與測試流程，將結果交給研究團隊。

**Output｜成果** — AMEE 2026 Short Communication, Vienna (co-author).
AMEE 2026 研討會摘要已發表（共同作者）。

---

## Also｜其他經歷

- Teaching Assistant, Information and Communication Security Practices (Fall 2026)｜資通訊安全實務 課程助教
- Vice President, Department Student Association (2025–2026)｜系學會副會長
- Founding member, FRC Team 8725 (FIRST Robotics Competition), 2021｜FRC 8725 創隊成員

## Skills｜技能

**Languages** Python · C++ · Java
**ML / AI** PyTorch · TensorFlow · Hugging Face Transformers · Google Colab
**Tools** Linux · Git · Arduino

**Certifications｜證照** iPAS Information Security Engineer (Associate) · Jamf Certified Associate · Google Cloud Computing Foundations

## Links

- Website: [ciaoyu0911.github.io](https://ciaoyu0911.github.io)
- LinkedIn: [Ciao-Yu Chuang](https://www.linkedin.com/in/ciao-yu-chuang-137b6137a)
