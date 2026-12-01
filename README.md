<div align="center">

<!-- Animated Waving Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0f12,55:b93822,100:f55036&height=210&section=header&text=LLM%20Playground&fontSize=54&fontColor=eef1f6&fontAlignY=38&animation=fadeIn&desc=Single-File%20%C2%B7%20Zero-Dependency%20%C2%B7%20Live%20Groq%20API%20Playground&descAlignY=62&descColor=ffd7cf&descSize=16" width="100%" alt="LLM Playground Banner" />

<!-- Animated Typing Tagline -->
<a href="https://github.com/Ayaan-20-11/LLM-Playground-">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=2800&pause=900&color=F55036&center=true&vCenter=true&width=720&height=42&lines=Real+SSE+Streaming+Calls+to+the+Groq+API;Rule-Based+Zero%2FOne%2FFew-Shot+Prompt+Analyzer;Live+Reasoning+Panel+%26+Built-In+Web+Search;One+index.html+File+%E2%80%94+Zero+Dependencies" alt="Animated Typing Tagline" />
</a>

<br />

<!-- Status & Tech Badges -->
[![Live Demo](https://img.shields.io/badge/Live_Demo-llmplayground2011.netlify.app-22c55e?style=for-the-badge&logo=netlify&logoColor=white)](https://llmplayground2011.netlify.app/)
![Single File](https://img.shields.io/badge/App-Single_File_index.html-f55036?style=for-the-badge&logo=html5&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-14171d?style=for-the-badge&logo=javascript&logoColor=f7df1e)
![Groq API](https://img.shields.io/badge/Groq_API-LIVE_Streaming-22c55e?style=for-the-badge&logo=lightning&logoColor=white)

<br />

> **Teaching material for first-year engineering students** — readable, plain HTML, CSS, and JavaScript with every section commented (`WHAT THIS DOES`). No frameworks, no build step, no backend, no hardcoded keys.

</div>

---

## 🌐 Live URL

<div align="center">

### 👉 **[Launch LLM Playground Live](https://llmplayground2011.netlify.app/)**

`https://llmplayground2011.netlify.app/`

</div>

> Open the live link, paste your Groq API key (`gsk_...`) in the left sidebar at runtime, and start streaming immediately.

---

## ✨ What's Inside

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Real-Time SSE Streaming</h3>
      <p>Streams tokens directly from <code>api.groq.com</code> using <code>fetch()</code> + <code>ReadableStream</code> with partial-line buffering, instant <b>Stop</b> (<code>AbortController</code>) &amp; <code>Esc</code> cancellation, and a safe hand-written Markdown renderer.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🔍 Rule-Based Prompt Analyzer</h3>
      <p>Debounced 300 ms live analysis detecting <code>ZERO-SHOT</code>, <code>ONE-SHOT</code>, and <code>FEW-SHOT (n)</code> across 6 independent rules (using max, never sum), 4 prompting technique chips, and a transparent <b>Why</b> breakdown.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 Reasoning &amp; 🌐 Web Search</h3>
      <p>Loads your live Groq model catalog alphabetically, gates unsupported toggles with one-line reasons, streams thinking into an auto-collapsing <b>Thinking...</b> panel, and renders web search source cards + <code>[1][2][3]</code> links.</p>
    </td>
    <td width="50%" valign="top">
      <h3>📊 Telemetry &amp; Code Export</h3>
      <p>Tracks <b>Time to first token</b>, <b>Total time</b>, <b>Tokens per second</b>, API token usage, and rate-limit headers — plus a <b>View code</b> modal exporting safe <code>curl</code> and Python snippets using <code>$GROQ_API_KEY</code>.</p>
    </td>
  </tr>
</table>

---

## 🗺️ Architecture

```mermaid
flowchart LR
    A["Browser (index.html)<br/>Zero Dependencies"] -->|"POST /openai/v1/chat/completions<br/>Authorization: Bearer gsk_..."| B["Groq API<br/>(CORS Allowed)"]
    A -->|"GET /openai/v1/models"| B
    B -->|"SSE Stream (data: chunks)<br/>delta.reasoning · delta.content · executed_tools"| A
    A --> C["Live UI<br/>Markdown · Thinking Panel · Source Cards · Speed & Usage"]
```

---

## 🚀 Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/Ayaan-20-11/LLM-Playground-.git
   cd LLM-Playground-
   ```
2. **Open `index.html`** directly in Chrome, Safari, Edge, or Firefox — no server or `npm install` needed.
3. **Paste your Groq API key** (`gsk_...`) in the left sidebar at runtime (optionally tick *Remember key in this tab* to keep it in `sessionStorage`).
4. **Click Submit** (or press `Ctrl + Enter` / `Cmd + Enter`) to test the pre-filled few-shot sentiment prompt.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Enter` *(Windows/Linux)* | Submit the current prompt |
| `Cmd + Enter` *(macOS)* | Submit the current prompt |
| `Esc` *(while streaming)* | Stop generation immediately &amp; keep partial text |
| `Esc` *(modal open)* | Close the **View code** dialog |

---

## 🧱 Built in 6 Teaching Stages

| Stage | Focus | Highlights |
| :---: | :--- | :--- |
| **1** | **Layout &amp; Controls** | Dark theme CSS variables, 3-column responsive grid (`280px \| chat \| 340px`), synced Temperature &amp; Max Tokens sliders, `sessionStorage` key toggle |
| **2** | **Prompt Analysis** | 6 answered-example rules (max wins), `ZERO-SHOT` / `ONE-SHOT` / `FEW-SHOT (n)`, 4 technique chips, quoted **Why** rule list |
| **3** | **First Live API Call** | Real `POST` to Groq, multi-turn history, stop-reason badges, token usage panel, plain-language error cards (`401`, `429`, model, length, network) |
| **4** | **Streaming &amp; Markdown** | SSE chunk reader with partial-line buffer, `AbortController` Stop/`Esc`, XSS-safe Markdown renderer + code copy buttons, **Request sent** JSON, Speed panel |
| **5** | **Models, Reasoning &amp; Search** | Live `/models` loader with fallback list, per-model capability map, auto-collapsing **Thinking...** panel, built-in `browser_search` source cards &amp; citations |
| **6** | **Code View &amp; Polish** | **View code** modal (`curl` + Python OpenAI client), environment-variable-only key placeholders, copy buttons, rate-limit header handling, mobile layout |

---

## ☁️ Deploy to Vercel

Deploy as a static site in seconds — no build command or output directory configuration required:

```bash
npx vercel --prod
```

Or import **`Ayaan-20-11/LLM-Playground-`** directly on [vercel.com/new](https://vercel.com/new) with Framework Preset set to **Other**.

---

## 🔒 Security Note

- Your Groq API key is **never hardcoded** and **never committed** (no `.env` file).
- The key stays strictly in memory (or optionally in `sessionStorage` for the current tab only) and is sent solely to `https://api.groq.com`.
- **View code** prints only `$GROQ_API_KEY` (cURL) and `os.environ["GROQ_API_KEY"]` (Python).

<div align="center">

<!-- Animated Waving Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:f55036,50:b93822,100:0d0f12&height=110&section=footer" width="100%" alt="Footer Wave" />

</div>
