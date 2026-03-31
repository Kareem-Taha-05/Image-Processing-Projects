<div align="center">

<br/>

```
██╗███╗   ███╗ █████╗  ██████╗ ███████╗    ██████╗ ██████╗  ██████╗  ██████╗███████╗███████╗███████╗██╗███╗   ██╗ ██████╗
██║████╗ ████║██╔══██╗██╔════╝ ██╔════╝    ██╔══██╗██╔══██╗██╔═══██╗██╔════╝██╔════╝██╔════╝██╔════╝██║████╗  ██║██╔════╝
 ██║██╔████╔██║███████║██║  ███╗█████╗      ██████╔╝██████╔╝██║   ██║██║     █████╗  ███████╗███████╗██║██╔██╗ ██║██║  ███╗
 ██║██║╚██╔╝██║██╔══██║██║   ██║██╔══╝      ██╔═══╝ ██╔══██╗██║   ██║██║     ██╔══╝  ╚════██║╚════██║██║██║╚██╗██║██║   ██║
 ██║██║ ╚═╝ ██║██║  ██║╚██████╔╝███████╗    ██║     ██║  ██║╚██████╔╝╚██████╗███████╗███████║███████║██║██║ ╚████║╚██████╔╝
╚═╝╚═╝     ╚═╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝    ╚═╝     ╚═╝  ╚═╝ ╚═════╝  ╚═════╝╚══════╝╚══════╝╚══════╝╚═╝╚═╝  ╚═══╝ ╚═════╝
```

### A curated collection of open-source image processing & medical imaging tools

<br/>

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776ab?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen?style=flat-square)](LICENSE)
[![Projects](https://img.shields.io/badge/Projects-3-blueviolet?style=flat-square)](#projects)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](#contributing)

</div>

---

## About

This repository is an index of three independent open-source projects spanning **medical image visualisation** and **signal processing education**. Each project is self-contained with its own codebase, documentation, and install instructions, this repo exists purely to give you a single place to find them, understand what they do, and navigate between them.

All projects are built on the Python open-source stack and carry an MIT licence.

> **Not for clinical use.** All medical imaging projects are intended for research and educational purposes only.

---

## Projects

<br/>

### 1 · [MEDVOL: 3D Medical Image Viewer](https://kareem-taha-05.github.io/medvol/)

<table>
<tr>
<td width="250" align="center">
<img src="https://kareem-taha-05.github.io/medvol/assets/branding/logo.svg" width="180" alt="MEDVOL logo"/>
</td>
<td>

A desktop application for visualising 3D medical imaging volumes. Opens DICOM and NIfTI files, renders the full volume in 3D using VTK ray-casting, and shows linked axial / sagittal / coronal slice views, all in sync. Designed to be fast, visually distinct, and correct in its voxel spacing.

**Stack:** Python · PyQt5 · VTK · pydicom · nibabel · Matplotlib · SciPy

</td>
</tr>
</table>

#### Quick install

```bash
git clone https://github.com/Kareem-Taha-05/medvol
cd medvol
pip install .
python -m medvol
```

#### Links

| | |
|---|---|
|  Repository | [github.com/Kareem-Taha-05/medvol](https://github.com/Kareem-Taha-05/medvol) |
|  Documentation | [kareem-taha-05.github.io/medvol](https://kareem-taha-05.github.io/medvol/) |
|  Bug reports | [Open an issue](https://github.com/Kareem-Taha-05/medvol/issues/new?template=bug_report.md) |
|  Feature requests | [Open an issue](https://github.com/Kareem-Taha-05/medvol/issues/new?template=feature_request.md) |

<br/>

---

### 2 · [Dicentra: Clinical DICOM Viewer](https://kareem-taha-05.github.io/dicentra/)

<table>
<tr>
<td width="250" align="center">
<img src="https://kareem-taha-05.github.io/dicentra/assets/branding/logo.png" width="180" alt="Dicentra logo"/>
</td>
<td>

A desktop DICOM viewer focused on clinical 2D imaging workflows. Opens any DICOM file or multi-slice series, auto-computes the correct Window/Level from actual pixel data, and keeps the series browser, histogram, and metadata panel in perfect sync. 43 tests, all passing.

**Stack:** Python · PyQt5 · pydicom · NumPy · Matplotlib · Pillow

</td>
</tr>
</table>

#### Quick install

```bash
git clone https://github.com/Kareem-Taha-05/dicentra.git
cd dicentra
pip install -r requirements.txt
python main.py
```

#### Links

| | |
|---|---|
|  Repository | [github.com/Kareem-Taha-05/dicentra](https://github.com/Kareem-Taha-05/dicentra) |
|  Documentation | [kareem-taha-05.github.io/dicentra](https://kareem-taha-05.github.io/dicentra/) |
|  Bug reports | [Open an issue](https://github.com/Kareem-Taha-05/dicentra/issues/new?template=bug_report.md) |
|  Feature requests | [Open an issue](https://github.com/Kareem-Taha-05/dicentra/issues/new?template=feature_request.md) |

<br/>

---

### 3 · [Fourier Studio: 2D Fourier Transform Learning Platform](https://kareem-taha-05.github.io/Fourier-Studio)

<table>
<tr>
<td width="250" align="center">
<img src="https://kareem-taha-05.github.io/Fourier-Studio/assets/branding/ft_logo.png" width="180" alt="Fourier Studio"/>
</td>
<td>

A full-stack interactive platform for exploring the 2D Discrete Fourier Transform on images. Two independent modes — **Mixer** (combine FT components from up to 4 images via weighted IFFT) and **Emphasizer** (apply 9 classical FT properties and watch the spatial ↔ frequency duality in real time), with every operation updating live. Built for students and engineers who want to build intuition fast.

**Stack:** Python · FastAPI · NumPy · Pillow · React 19 · Vite · Zustand · Axios

</td>
</tr>
</table>

#### Quick start

```bash
# Terminal 1 — backend
git clone https://github.com/Kareem-Taha-05/Fourier-Studio.git
cd "Fourier Studio/backend"
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Terminal 2 — frontend
cd ../frontend-app
npm install
npm run dev
# → open http://localhost:5173
```

#### Links

| | |
|---|---|
|  Repository | [github.com/Kareem-Taha-05/Fourier-Studio](https://github.com/Kareem-Taha-05/Fourier-Studio) |
| Documentation | [kareem-taha-05.github.io/Fourier-Studio](https://kareem-taha-05.github.io/Fourier-Studio/) |
| Report a Bug | [Open an issue](https://github.com/Kareem-Taha-05/Fourier-Studio/issues) |

<br/>

---

## At a Glance

| Project | Domain | Interface | Core dependency | Format support |
|---------|--------|-----------|----------------|---------------|
| [MEDVOL](https://github.com/Kareem-Taha-05/medvol) | Medical imaging — 3D | Desktop (PyQt5) | VTK | DICOM, NIfTI |
| [Dicentra](https://github.com/Kareem-Taha-05/dicentra) | Medical imaging — 2D | Desktop (PyQt5) | pydicom | DICOM |
| [Fourier Studio](https://github.com/Kareem-Taha-05/Fourier-Studio) | Signal processing education | Web (FastAPI + React) | NumPy FFT | PNG, JPEG, BMP |

---

## Compatible Public Datasets

All three projects can be tested with freely available imaging datasets.

| Dataset | Format | Used by | Link |
|---------|--------|---------|------|
| IXI Brain Dataset | NIfTI | MEDVOL | [brain-development.org](https://brain-development.org/ixi-dataset/) |
| OpenNeuro | NIfTI | MEDVOL, Dicentra | [openneuro.org](https://openneuro.org) |
| TCIA Collections | DICOM | MEDVOL, Dicentra | [cancerimagingarchive.net](https://www.cancerimagingarchive.net) |
| RSNA AI Challenges | DICOM | Dicentra | [rsna.org](https://www.rsna.org/education/ai-resources-and-training/ai-image-challenge) |
| Visible Human Project | DICOM | Dicentra | [nlm.nih.gov](https://www.nlm.nih.gov/research/visible/visible_human.html) |

---

## Contributing

Each project has its own `CONTRIBUTING.md` with code standards and PR process. The general workflow is the same across all three:

```bash
# 1. Fork the target repo
# 2. Clone your fork
git clone https://github.com/<your-username>/<repo>.git

# 3. Create a feature branch
git checkout -b feature/my-improvement

# 4. Make changes and test
# 5. Commit with a descriptive message
git commit -m "feat: describe your change"

# 6. Push and open a pull request
git push origin feature/my-improvement
```

Contributing guidelines for each project:

- [MEDVOL: CONTRIBUTING.md](https://github.com/Kareem-Taha-05/medvol/blob/main/CONTRIBUTING.md)
- [Dicentra: CONTRIBUTING.md](https://github.com/Kareem-Taha-05/dicentra/blob/main/CONTRIBUTING.md)
- [Fourier Studio: CONTRIBUTING.md](https://github.com/Kareem-Taha-05/Fourier-Studio/blob/main/CONTRIBUTING.md)

---

## License

All projects in this collection are released under the **MIT License**.

---

<div align="center">

Built with Python · VTK · PyQt5 · FastAPI · React · NumPy

If any of these projects helped your work, a ⭐ on the individual repo goes a long way.

[MEDVOL ⭐](https://github.com/Kareem-Taha-05/medvol) &nbsp;·&nbsp;
[Dicentra ⭐](https://github.com/Kareem-Taha-05/dicentra) &nbsp;·&nbsp;
[Fourier Studio ⭐](https://github.com/Kareem-Taha-05/Fourier-Studio)

</div>
