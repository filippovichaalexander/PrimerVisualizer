# 🧬 PrimerVisualizer (PrimerDesigner)

**Visualizer and browser extension for Primer API results — renders responses online via Primer3 and offline via a built-in heuristic engine.**

PrimerVisualizer streamlines PCR primer design directly from biological databases like NCBI. Whether you are in a connected laboratory or conducting fieldwork offline, it parses nucleotide sequences, evaluates primer thermodynamics, grades candidate pairs, and collects experimental feedback for ML optimization.

---

## ✨ Key Features

* **Seamless NCBI Integration:** Automatically detects NCBI Nucleotide pages (e.g., `ncbi.nlm.nih.gov/nuccore/...`) and injects a quick-launch **PrimerDesigner** button.
* **Automated Sequence & Metadata Parsing:** Extracts long sequences (5,000+ nt) along with Accession Numbers, Organism names, and Gene symbols directly into the extension popup.
* **Hybrid Online / Offline Engine:**
  * **Online Mode:** Connects to the backend server running **Primer3** for comprehensive thermodynamic analysis and top-10 candidate ranking.
  * **Offline Mode (Heuristic):** Falls back to a local rule-based JavaScript engine when disconnected, clearly flagging heuristic results.
* **A–F Grading & Thermodynamic Visualization:**
  * Ranks primer pairs from **A to F** based on Tm, GC%, product size, and 3' GC-clamp presence.
  * Expandable analytics featuring `self-any`, `self-end`, `hairpin MFE`, melting curves, and optimization tips.
* **Lab-Ready Workflow & Cloud Sync:**
  * One-click clipboard copy (`📋 Fwd` / `📋 Rev`) and local bookmarking.
  * Automatic background synchronization with the server once internet connectivity is restored.
* **Experimental Feedback Loop (ML-Ready):** Log real-world PCR outcomes (e.g., polymerase type, annealing temperature, success/failure) to build training datasets for future ML models.

---

## 🏗️ Project Architecture

Based on the repository structure:

```text
PrimerVisualizer/
├── backend/              # Server-side API & Primer3 integration
├── background/           # Extension service worker (offline detection & cloud sync)
├── content/              # Content scripts for NCBI DOM parsing & UI injection
├── dashboard/            # Full-page analytics, saved primers, and feedback logs
├── lib/                  # Local heuristic primer engine & thermodynamic calculators
├── options/              # Extension settings & API endpoint configuration
├── popup/                # Main interactive UI for quick primer generation
├── config.js             # Global environment and default parameter configuration
├── docker-compose.yml    # Containerized deployment for the backend & database
└── manifest.json         # Browser Extension Manifest (v3)
```

---

## 🚀 Getting Started

### 1. Running the Backend (Docker)
To enable full Primer3 server analysis and cloud synchronization:

```bash
git clone https://github.com
cd PrimerVisualizer
docker-compose up -d
```

### 2. Installing the Browser Extension
1. Open Chrome/Edge/Brave and navigate to `chrome://extensions/`.
2. Enable **Developer mode** in the top-right corner.
3. Click **Load unpacked** and select the root `PrimerVisualizer` directory (containing `manifest.json`).
4. *(Optional)* Open the extension **Options** page or edit `config.js` to point to your backend URL.

---

## 📖 Usage Workflow

1. Navigate to any gene record on [NCBI Nucleotide](https://www.ncbi.nlm.nih.gov/nuccore/) (or open the extension popup manually to paste a sequence).
2. Click the **PrimerDesigner** button in the page header.
3. Adjust target parameters (**Tm**, **GC%**, **Primer Length**) or keep the defaults (`60°C`, `50%`, `22 bp`).
4. Click **Design Primers** to inspect graded pairs, view melting curves, copy sequences, or save them for later lab verification.

---

## 📄 Documentation

* `readme_BL.md` — Business logic and user flow specifications.
* `readme_tech_instruction.md` — Technical setup and architecture details.
* `readme_tech_instruction_addition.md` — Supplementary developer notes.



----
logic script


Scenario 1: A Researcher Finds a Gene on NCBI

Context: Maria, a molecular biologist, is studying the BRCA1 gene on NCBI.
Workflow:
1. Maria opens the gene page on NCBI: https://www.ncbi.nlm.nih.gov/nuccore/NM_007294.4
	• The extension automatically detects the page and adds a "PrimerDesigner" button to the header.
2. Maria clicks the button:
	• The extension parses the gene sequence (5,000+ nucleotides).
	• Extracts metadata: accession number, organism, and gene name.
	• Saves the data to local storage.
	• Opens a popup with the pre-filled sequence.
3. Maria configures the parameters:
	• Tm: 60°C (kept at default)
	• GC content: 50% (kept at default)
	• Primer length: 22 (kept at default)
4. Clicks "Design Primers":
	• If online (server request):
		• The extension sends the sequence to the server.
		• The server runs Primer3 for a full analysis.
		• Returns the top 10 primer pairs with detailed characteristics.
	• If offline:
		• The extension uses a local heuristic engine.
		• Generates primers based on built-in rules.
		• Labels them as "Offline Mode (Heuristic)".
5. Maria views the results:
	• Top 5 primer pairs graded from A to F.
	• For Pair #1 (Grade A):
		• Forward: 5'-AGCTAGCTAGCTAGCTAGCTAG-3' (Tm: 61.2°C, GC: 52%)
		• Reverse: 3'-TCGATCGATCGATCGATCGATC-5' (Tm: 60.8°C, GC: 48%)
		• Product size: 245 bp
		• Warnings: "No GC-clamp at the 3'-end" (shown for Pair #3)
6. Maria clicks on Pair #1:
	• Expands detailed information.
	• Displays all parameters: self-any, self-end, and hairpin MFE.
	• Shows a melting temperature curve/chart.
	• Provides optimization recommendations.
7. Maria copies the primers:
	• Clicks "📋 Fwd" — copies the sequence to the clipboard.
	• Clicks "📋 Rev" — copies the second sequence.
	• Pastes them into her lab notebook.
8. Maria saves the pair:
	• Clicks "💾 Save".
	• Enters the name: "BRCA1_exon10_primers".
	• The primers are saved to local storage.
9. One week later, after the experiment:
	• Maria opens the extension.
	• Navigates to the "Saved" tab.
	• Finds the saved pair.
	• Clicks "📝 Feedback".
	• Selects the outcome: "✅ Successful".
	• Adds experimental conditions: Tm=60°C, polymerase=Taq.
	• This data is stored for future Machine Learning (ML) training.

Scenario 2: A Lab Technician in the Field (Offline)

Context: Alexey is working on an expedition with no internet access. He needs to quickly design and verify primers for sequencing.
Workflow:
1. Alexey opens the extension (works seamlessly without internet).
2. Sees the "Offline (Heuristic)" indicator.
3. Pastes a sequence from his field notes.
4. Adjusts the parameters to match his conditions.
5. Generates results via the local heuristic engine.
6. Sees the "⚡ Offline Mode" badge.
7. Selects the best pair and copies it.
8. When internet connectivity returns:
	• The extension automatically syncs the data.
	• Sends the sequence and selected primers to the server.
	• Receives a sync confirmation.
	• All saved data becomes available in the cloud.
