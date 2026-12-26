# 🔍 Assignment AI Detector

A first-semester ICAT project that gives a rough estimate of whether assignment text looks AI-written. It runs in the browser.

**[▶️ Try it live](https://zafarikomail-cmd.github.io/assignment-ai-detector/)**

![Analysis results](screenshots/results.png)

> ⚠️ **This is a guess, not proof.** It uses simple writing patterns and can be wrong. Don't use it to accuse anyone.

## ✨ What it does
- Reads TXT, DOCX and PDF files, up to 30 at once
- Scores how AI-like the writing looks
- Compares uploaded documents with each other for similar wording
- Highlights sentences in a file preview
- Lets you download a report

## 📸 File preview
![File preview with highlighted sentences](screenshots/details.png)

## ⚙️ How it works

```mermaid
flowchart LR
    A[Upload files or paste text] --> B[Read the text] --> C[Check writing patterns] --> D[Scores, preview and report]
```

It looks for patterns in the writing. It does not use an AI model.

## 📊 What the results mean

| Result | Meaning |
|---|---|
| **AI likelihood** | A rough estimate from writing patterns |
| **Mark / 100** | An automatic writing score, not a real grade |
| **Top repeated words** | Words used most often |
| **Detected subjects** | Guessed from keywords |
| **Code content** | How much of the text looks like code |
| **Image / screenshot likely** | A large file with very little readable text |

### How the mark is calculated

| Part | Weight |
|---|:---:|
| Structure | 20% |
| Clarity | 20% |
| Language | 15% |
| Content depth | 15% |
| Originality | 10% |
| Relevance | 10% |
| Consistency | 10% |

## 🔎 Questions you might have

**Are my files uploaded to a server?**
The analysis happens in your browser.

**Can it prove someone used AI?**
No. It can be wrong in both directions.

**Does it check the internet for plagiarism?**
No. It only compares the documents you upload together.

**What format is the downloaded report?**
JSON.

## ▶️ Run it yourself
1. Download or clone this repo.
2. Open `index.html` in your browser.

An internet connection is needed for the file-reading libraries.

## 🛠️ Built with
HTML, CSS, JavaScript, Mammoth.js, PDF.js

## 🚧 Limits
- Pattern checks are simple and short texts can give odd results
- Scanned pages and images are not read as text

## 💭 Ideas for later
- Show why a text got its score
- Make the report easier to read than JSON
- Test the scoring on more samples

---

<div align="center">

### 🎓 A first-semester project, built to learn

**Treat the score as a clue, then read the work yourself.**

[▶️ Try it](https://zafarikomail-cmd.github.io/assignment-ai-detector/) · [👤 More of my projects](https://github.com/zafarikomail-cmd)

</div>

<div align="center">

[💻 Code](https://github.com/zafarikomail-cmd/assignment-ai-detector) · [⬅️ Back to all projects](../README.md)

</div>
