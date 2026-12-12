# AI Projects

Hands-on AI engineering projects that run **entirely in the browser**: a neural network written from scratch, a CNN image classifier, a RAG chatbot and an LLM agent. Each project is a single HTML file, so there is nothing to install.

**Live demos:** click a project below. Each opens in your browser.

| # | Project | What it shows | Live demo |
|---|---------|---------------|-----------|
| 1 | **Neural Forge** | Neural network built from scratch: forward pass, backpropagation, SGD/Adam, L2 regularization, softmax | [Open](https://zaharacodes.github.io/AI-projects/neural_forge.html) |
| 2 | **Digit Recognizer** | The same network trained on real MNIST digits, then recognizes digits you draw | [Open](https://zaharacodes.github.io/AI-projects/digit_recognizer.html) |
| 3 | **Image Classifier** | Pretrained CNN (MobileNet) classifying uploaded images, plus teach-your-own classes | [Open](https://zaharacodes.github.io/AI-projects/image_classifier.html) |
| 4 | **Live Image Classifier** | Real-time webcam classification with transfer learning | [Open](https://zaharacodes.github.io/AI-projects/image_classifier_live.html) |
| 5 | **Chat with your PDF** | Retrieval-Augmented Generation (RAG) with page citations | [Open](https://zaharacodes.github.io/AI-projects/chat_with_pdf.html) |
| 6 | **AI Agent** | Tool-using LLM agent with a visible think, act, observe loop | [Open](https://zaharacodes.github.io/AI-projects/aiagent.html) |

---

## 1. Neural Forge (`neural_forge.html`)

An interactive playground where you can watch a neural network learn.

- Written from scratch in JavaScript, with **no ML libraries**
- Backpropagation with **SGD** or **Adam**, and an **L2 regularization** slider
- Binary and **3-class (softmax)** classification
- Choose input features (x, y, x², y², xy, sin x, sin y)
- **Train/test split**: hollow dots are test data, so you can see overfitting
- Live decision boundary, loss graph and network diagram
- Save and load trained weights as JSON

## 2. Digit Recognizer (`digit_recognizer.html`)

Trains a from-scratch network (784 → 64 → 10) on the real **MNIST** dataset in your browser, then recognizes digits you draw.

- Reports accuracy on 1,000 test images the network never trained on
- Drawn digits are scaled to 20x20 and centered by center of mass in 28x28, the same way MNIST images are made
- Settings at the top of the script (hidden size, epochs, learning rate) are easy to experiment with

## 3 and 4. Image Classifiers (`image_classifier.html`, `image_classifier_live.html`)

Transfer learning with **TensorFlow.js** and **MobileNet** (a CNN).

- Classifies images into 1000 everyday categories
- **Teach your own classes**: add a few photos (or hold a button to record webcam frames) and it learns them using MobileNet embeddings and a KNN classifier, with no retraining of the CNN
- The live version classifies the webcam feed continuously

Chat with your PDF

A Retrieval-Augmented Generation (RAG) app that runs entirely in your browser. Upload a PDF, ask a question, and get an answer grounded in the document, with page citations and a view of the exact passages used.

Live demo: https://zaharacodes.github.io/AI-projects/chat_with_pdf.html

Screenshot

Single HTML file, no backend, nothing to install. Your PDF is processed on your machine. Only the few retrieved passages are sent to the AI provider, and only if you add an API key.

Features
Grounded answers. The model is told to answer only from the retrieved passages and to say "I couldn't find this in the document" otherwise.
Page citations. Every claim is tagged like [Page 12], and each answer has a "Sources used" panel showing the exact chunks, similarity scores, and highlighted keywords.
Works without a key. With no API key you still get the real retrieval: the most relevant passages from your PDF.
Free or paid LLM. Google Gemini (free tier, with automatic retry and fallback models) or Anthropic Claude.
Streaming answers (Server-Sent Events) for both providers.
Instant reloads. Chunks and embeddings are cached in IndexedDB, keyed by a SHA-256 hash of the file.
Honest refusals. If the best match is weak (cosine similarity below 0.2), it says so without calling the LLM.

flowchart LR
  A["PDF upload"] --> B["PDF.js<br/>extract text per page"]
  B --> C["Clean + chunk<br/>800 chars, 150 overlap<br/>page number kept"]
  C --> D["Sentence embeddings<br/>MiniLM, 384 dims, in-browser"]
  D --> E[("IndexedDB cache")]
  Q["Your question"] --> F["Embed question"]
  F --> G["Cosine similarity<br/>top-k chunks"]
  D --> G
  G --> H["Grounded prompt<br/>passages + page labels"]
  H --> I["Gemini or Claude<br/>streamed answer"]
  I --> J["Answer with [Page N] citations<br/>+ sources panel"]
  Extract. PDF.js reads the text page by page. Each page keeps its number so citations are possible later.
Clean and chunk. Fixes broken hyphenation and split accents, removes running headers and table-of-contents noise, then splits into about 800-character chunks with 150 characters of overlap, preferring sentence boundaries. Every chunk remembers its page.
Embed. The all-MiniLM-L6-v2 sentence-embedding model (via Transformers.js) turns each chunk into a 384-number vector, locally in the browser.
Search. The question is embedded the same way, and cosine similarity ranks every chunk. The top-k (default 4) are kept.
Prompt. The chunks are passed as [Page N] text, with rules to use only these passages and to cite pages.
Answer. The reply streams in, with [Page N] badges and a collapsible list of the sources used.
Tech stack
Part	Choice
PDF text extraction	PDF.js 3.11
Embeddings	Xenova/all-MiniLM-L6-v2 via Transformers.js (runs in the browser)
Vector search	Cosine similarity over an in-memory array
LLMs	Google Gemini (free tier) or Anthropic Claude, called directly from the browser
Caching	IndexedDB, keyed by SHA-256 of the file
Frontend	Vanilla JavaScript, HTML and CSS, no framework or build step
Run locally
Clone the repo and open the folder in VS Code.
Start a local server, either with the Live Server extension or by running python -m http.server.
Open http://localhost:8000 (or the Live Server address).

The first load downloads the embedding model (about 23 MB), which the browser then caches. Opening the file directly with file:// can work, but a local server is more reliable.

Using an API key
Gemini (free): create a key in Google AI Studio and paste it into the key box.
Claude: create a key in the Anthropic Console (API usage is paid) and switch the provider.

The key stays in the page and is never stored or sent anywhere except to the provider you chose. Don't commit a key to the repo.

Design decisions
Page numbers travel with every chunk. That one decision is what makes citations possible.
Overlap prevents cut-off sentences. A fact that sits on a chunk boundary still appears whole in one chunk.
Noise filtering matters. Table-of-contents lines and repeated page headers matched almost any keyword, so removing them improved the retrieved results.
A similarity threshold stops hallucinations. Below it, the app refuses instead of asking the LLM to guess.
Safe rendering. Model output is built with DOM nodes, never inserted as raw HTML.
Limitations and next steps
Scanned PDFs have no text layer, so they need OCR, which isn't included.
Math and layout are flattened by PDF text extraction, so equations can look garbled.
Fixed chunking. A smarter splitter could follow headings and sections.
Ranking can be improved with hybrid keyword and vector search, or a re-ranking step.
Single document. Multi-PDF search with [file, page] citations is the next feature.
Keys in the browser are fine for a personal demo, but a production app should call the LLM through a backend.
Author

Fathima Zahara · GitHub

## 6. AI Agent (`aiagent.html`)

An **agent loop**: the model thinks, picks a tool, the tool runs, the result goes back to the model, and this repeats until it can answer.

- Tools: calculator, current time, random number, save/list notes
- Tool schemas, a step limit and input validation
- Live trace of every thought, action and observation
- Works with the Claude API, or with a rule-based demo brain when no key is provided

---

## Run locally

1. Download or clone this repository.
2. In VS Code, install the **Live Server** extension, right-click any `.html` file and choose **Open with Live Server**.
3. Internet is needed to load TensorFlow.js, PDF.js and the models from CDNs.

The webcam needs `http://localhost` (Live Server) or `https` (the GitHub Pages links above).

## API keys

The Chat with PDF and AI Agent pages have an **optional** Anthropic API key box. The key is only used in your browser tab, and it is never saved or stored in the code. Never commit an API key to this repository.

## Tech

JavaScript, HTML5 Canvas, TensorFlow.js, MobileNet, KNN classifier, Universal Sentence Encoder, PDF.js, Claude API (tool use).

## Author

**Fathima Zahara**: [GitHub](https://github.com/zaharaCodes) | [LinkedIn](https://linkedin.com/in/fathima-zahara525)
