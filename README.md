# 📄 Programmer CV Template

A clean, ATS-friendly, single-page LaTeX resume template built for programmers.

## ✨ Features
- Single-page, ATS-parsable PDF output
- Modular: edit only `info.tex` for each application
- Includes: Summary, Experience, Education, Projects, Technologies, Courses, Achievements
- Cover letter template included
- QR code support for portfolio/drive links
- Built with LaTeX — no design tools needed

## 🗂️ File Structure
```
programmer-cv-template/
├── resume.tex          # Main resume document
├── cover_letter.tex    # Cover letter document  
├── cover_letter_body.tex # Cover letter body text
├── style.tex           # All styling and layout (don't edit unless customizing)
├── info.tex            # ⭐ YOUR DATA GOES HERE
└── images/
    └── qr-placeholder.png  # Replace with your own QR code
```

## 🚀 Quick Start

### Option A — Use on Overleaf (recommended)
1. Click: [Open in Overleaf](OVERLEAF_TEMPLATE_LINK_HERE)
2. Click **"Open as Template"**
3. Edit `info.tex` with your personal details
4. Compile and download your PDF

### Option B — Local LaTeX
```bash
git clone https://github.com/YOUR_USERNAME/programmer-cv-template.git
cd programmer-cv-template
# Edit info.tex with your details
pdflatex resume.tex
```
Requires: TeX Live or MiKTeX with `sourcesanspro`, `fontawesome5`, `paracol`, `geometry`

## 📝 How to Customize

Open `info.tex` and fill in your details:

```latex
\newcommand{\myname}{Your Full Name}
\newcommand{\myemail}{your@email.com}
\newcommand{\mylinkedin}{your-linkedin-handle}
\newcommand{\mygithub}{your-github-handle}
\newcommand{\myphone}{+1234567890}
\newcommand{\mycountry}{City, Country}
```

Then in `resume.tex`, fill in your actual Experience, Education, Projects, etc.

## 💡 Pro Tip
For each job application:
1. Copy this folder → rename it `Resume_CompanyName`
2. Edit only `info.tex` for contact/target details
3. Tweak `resume.tex` bullet points as needed
4. Compile → done

## 📋 Sections Included
- Summary
- Experience
- Education
- Courses & Certifications
- Projects
- Technologies
- Volunteering
- Languages
- Strengths
- Achievements

## 🙏 Credits
Based on [RenderCV Classic Theme](https://www.overleaf.com/latex/templates/rendercv-classic-theme/szbrrwnrfksk) by Sina Atalay.

## 📜 License
MIT License — free to use, modify, and share.