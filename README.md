# The Evo-Devo Lab Website

Official website and content repository for **The Evo-Devo Lab** (Prof. Ariel Chipman) at **The Hebrew University of Jerusalem**.

* **Live Website**: [https://idansheizaf.github.io/chipman-lab/](https://idansheizaf.github.io/chipman-lab/)

---

## About the Lab

The **Chipman Evo-Devo Lab** investigates the evolution of the arthropod body plan and the origins of arthropod diversity. Research in the lab integrates:
- **Evolutionary Developmental Biology (Evo-Devo)** of the arthropod body plan (segmentation, tagmosis, and developmental genetics).
- **Integrative Conceptual Modeling** of morphological evolution and evolutionary transitions.
- **Comparative Functional Genomics** and transcriptomics across diverse arthropod lineages.

**Affiliation:**  
Department of Ecology, Evolution and Behavior (EEB)  
The Alexander Silberman Institute of Life Sciences  
Faculty of Science, The Hebrew University of Jerusalem  
Edmond J. Safra Campus, Givat Ram, Jerusalem, Israel  

---

## About This Project

This project contains the complete web application, visual content management system (CMS), media assets, and research records for the lab.

* **Public Website**: [`index.html`](index.html)
* **Lab Data & Records Store**: [`data.js`](data.js)
* **CMS Content Editor**: [`admin.html`](admin.html)
* **Local Dev Server**: [`server.py`](server.py) (binds to `127.0.0.1:8000` only)

> **Note:** The `src/` directory and Vite/Tailwind config files (`package.json`, `vite.config.js`, `tailwind.config.js`, `postcss.config.js`) belong to an earlier, unused React scaffold. The live site runs directly from the root HTML/JS files with no build step.
>
> **GitHub Sync Security:** When configuring the CMS GitHub Personal Access Token (PAT), use a **fine-grained token** scoped strictly to this repository (`chipman-lab`) with **Contents: Read and write** permission only and a reasonable expiration date.

---

## Contact & Credits

* **Principal Investigator**: Prof. Ariel Chipman ([Ariel.Chipman@mail.huji.ac.il](mailto:Ariel.Chipman@mail.huji.ac.il))
* **Website Developer & Maintainer**: Idan Sheizaf ([idan.sheizaf@mail.huji.ac.il](mailto:idan.sheizaf@mail.huji.ac.il))
* **Copyright**: © 2026 by the Evo-Devo Lab. All rights reserved.
