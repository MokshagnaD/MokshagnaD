<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="assets/profile-mobile.svg">
  <img width="100%" src="assets/profile-banner.svg" alt="Mokshagna D · Machine learning and computer vision · Computer Science, KLE Technological University, Hubballi · Class of 2027">
</picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mokshagnaa-d/"><picture><source media="(max-width: 600px)" srcset="assets/link-linkedin-mobile.svg"><img width="25%" src="assets/link-linkedin.svg" alt="LinkedIn"></picture></a><a href="https://github.com/MokshagnaD/MokshagnaD/raw/refs/heads/main/Mokshagna_D_Resume.pdf"><picture><source media="(max-width: 600px)" srcset="assets/link-resume-mobile.svg"><img width="25%" src="assets/link-resume.svg" alt="Download Mokshagna D’s résumé (PDF)"></picture></a><a href="https://github.com/MokshagnaD?tab=repositories"><picture><source media="(max-width: 600px)" srcset="assets/link-repos-mobile.svg"><img width="25%" src="assets/link-repos.svg" alt="Repositories"></picture></a><a href="#research"><picture><source media="(max-width: 600px)" srcset="assets/link-research-mobile.svg"><img width="25%" src="assets/link-research.svg" alt="Research"></picture></a>
</p>

I’m **Mokshagna**, a Computer Science student at **KLE Technological University**. I build tools that help readers trace answers back to the right page in a paper. I also train computer vision models to turn CT scans into 3D meshes.

## Featured work

<a href="https://github.com/MokshagnaD/Hybrid-Rag-Research-Assistant"><picture><source media="(max-width: 600px)" srcset="assets/paper-search-mobile.svg"><img width="100%" src="assets/paper-search.svg" alt="Hybrid RAG Research Assistant. Ask questions across PDFs and check the cited pages. Hybrid search averaged 33 ms per retrieval on QASPER. Built with BM25, BGE, Ollama and FastAPI."></picture></a>

[Hybrid RAG Research Assistant](https://github.com/MokshagnaD/Hybrid-Rag-Research-Assistant) · [Watch the demo](https://github.com/MokshagnaD/Hybrid-Rag-Research-Assistant#demo) · [Eight retrieval methods on 131 QASPER questions](notes/retrieval.md)

<a href="https://github.com/MokshagnaD/3D-Skull-Reconstruction"><picture><source media="(max-width: 600px)" srcset="assets/ct-model-mobile.svg"><img width="100%" src="assets/ct-model.svg" alt="3D skull reconstruction. A 3D Attention U-Net segments skulls in CT scans. Validation Dice reached 0.952 after 50 epochs. Built with PyTorch, SimpleITK and marching cubes."></picture></a>

[3D Skull Reconstruction](https://github.com/MokshagnaD/3D-Skull-Reconstruction) · [From CT scans to STL meshes](notes/reconstruction.md)

<a href="https://github.com/MokshagnaD/AI-Based-Tumor-Detection"><picture><source media="(max-width: 600px)" srcset="assets/brain-mri-mobile.svg"><img width="100%" src="assets/brain-mri.svg" alt="Brain MRI analysis. DenseNet121 flags possible tumors in MRI slices and U-Net outlines the suspected tumor region. Built with PyTorch using BraTS 2020 data."></picture></a>

[Brain MRI Analysis](https://github.com/MokshagnaD/AI-Based-Tumor-Detection) · [DenseNet121 classifier](https://github.com/MokshagnaD/AI-Based-Tumor-Detection/blob/main/dense_net_code.py) · [U-Net segmentation](https://github.com/MokshagnaD/AI-Based-Tumor-Detection/blob/main/unet_complete.py)

<a href="https://github.com/MokshagnaD/AC-WGAN-GP-Network-IDS"><picture><source media="(max-width: 600px)" srcset="assets/traffic-mobile.svg"><img width="100%" src="assets/traffic.svg" alt="Network intrusion detection. I compared two classifiers on 96,000 real traffic flows. The XGBoost baseline reached 97.12% accuracy."></picture></a>

[Network Intrusion Detection](https://github.com/MokshagnaD/AC-WGAN-GP-Network-IDS) · [Baseline and augmented model results](https://github.com/MokshagnaD/AC-WGAN-GP-Network-IDS/blob/main/results/evaluation_metrics.json)

<details>
<summary><strong>All 12 projects and technologies</strong></summary>

### AI and information retrieval

- **[Hybrid RAG Research Assistant](https://github.com/MokshagnaD/Hybrid-Rag-Research-Assistant)** — Search multiple PDFs, verify answers against cited pages and compare eight retrieval methods on QASPER.  
  `FastAPI` `React` `BM25` `ChromaDB` `Ollama`
- **[Nukkad Natak Studio](https://github.com/MokshagnaD/Bilingual-Street-Theatre-RAG)** — Generate a rehearsal script in English and one of nine Indian languages, with timed scenes and a Word export.  
  `Python` `Hybrid RAG` `NLP` `DOCX`

### Computer vision

- **[3D Skull Reconstruction](https://github.com/MokshagnaD/3D-Skull-Reconstruction)** — Segment a CT volume with a 3D attention U-Net and turn the resulting mask into an STL mesh.  
  `PyTorch` `SimpleITK` `Marching cubes` `Trimesh`
- **[Brain MRI Analysis](https://github.com/MokshagnaD/AI-Based-Tumor-Detection)** — Classify MRI slices and compare predicted tumor regions with reference masks from BraTS 2020.  
  `PyTorch` `DenseNet121` `U-Net` `HDF5`
- **[Automated Resistor Identification](https://github.com/MokshagnaD/Automated-Resistor-Identification)** — Classify resistors from photographs across **15 resistance classes**, ranging from 1 Ω to 100 kΩ.  
  `TensorFlow` `EfficientNet-B3` `OpenCV`

### Data and security

- **[Network Intrusion Detection](https://github.com/MokshagnaD/AC-WGAN-GP-Network-IDS)** — Compare six-class traffic classifiers trained with and without synthetic data on 96,000 real test flows.  
  `Python` `XGBoost` `AC-WGAN-GP`
- **[Flight Delay Analysis](https://github.com/MokshagnaD/Flight-Delay-Bigdata-Spark-ML)** — Study airline delay patterns at scale and evaluate predictions against recorded flight outcomes.  
  `Apache Spark` `Python` `XGBoost`
- **[Secure IoT Office](https://github.com/MokshagnaD/Secure-IOT-Smart-Office)** — Simulate how staff roles govern access to office locks and climate controls.  
  `Python` `IoT` `Role-based access control`

### Web applications

- **[Luxora Ledger](https://github.com/MokshagnaD/Luxora-Ledger)** — Test escrow payments, dispute resolution and purchase-verified reviews in a local marketplace.  
  `Solidity` `React` `Express` `MongoDB`
- **[Movie Ticket Booking](https://github.com/MokshagnaD/Movie_Ticket_Booking)** — Select seats, lock them during checkout and download PDF tickets with QR codes.  
  `React` `JavaScript` `QR codes`
- **[Mobile Recharge](https://github.com/MokshagnaD/Mobile_Recharge_Application)** — Manage mobile recharges, refund requests, notifications and support tickets.  
  `React` `Node.js` `Express` `MongoDB`
- **[Sakshi Tours & Travels](https://github.com/MokshagnaD/Sakshi_Tours_Travels)** — Browse tour packages and manage travel reservations through a full-stack booking app.  
  `React` `Vite` `Express` `MongoDB`

</details>

## Research

<a href="https://github.com/MokshagnaD/Automated-Resistor-Identification"><picture><source media="(max-width: 600px)" srcset="assets/resistor-mobile.svg"><img width="100%" src="assets/resistor.svg" alt="Automated resistor classification · CVR 2026, NIT Goa · 1,681 images, 15 resistor values, eight neural networks."></picture></a>

I co-authored **A Dataset-Driven Deep Learning Framework for Automated Resistor Value Classification**, presented at [CVR 2026 at NIT Goa](https://scrs.in/conference/cvr2026/page/cvr_2026_program_schedule). We compared eight convolutional neural networks on **1,681 labeled images across 15 resistance classes**. ConvNeXt-Tiny achieved the highest accuracy in the study. [Explore the dataset and methods](https://github.com/MokshagnaD/Automated-Resistor-Identification#conference-research).

## Technical toolkit

<picture>
  <source media="(max-width: 600px)" srcset="assets/toolkit-mobile.svg">
  <img width="100%" src="assets/toolkit.svg" alt="Machine learning — Python, PyTorch, TensorFlow, XGBoost. Retrieval — BM25, BGE, ChromaDB, Ollama. Applications — FastAPI, React, Streamlit. Data — Apache Spark, SQLite, Parquet.">
</picture>

**NPTEL certifications** · Human Computer Interaction (in Hindi) · Software Testing

<a href="https://www.linkedin.com/in/mokshagnaa-d/"><picture><source media="(max-width: 600px)" srcset="assets/connect-mobile.svg"><img width="100%" src="assets/connect.svg" alt="Connect with Mokshagna D on LinkedIn"></picture></a>
