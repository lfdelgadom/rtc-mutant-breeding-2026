# Course manual – RTC Experimental Design and Data Analysis for Mutant Populations

Quarto book and slides for the IAEA Regional Training Course (RER5030), Skopje, 9–20 November 2026.

## Structure

- `_quarto.yml` – book configuration
- `part0-precourse/`, `part1-week1/`, `part2-week2/` – chapters (one per session block)
- `slides/` – revealjs slides (condensed versions of the chapters)
- `data/` – shared datasets
- `R/` – install script, dataset checker, common plot theme
- `templates/` – chapter template for co-authors, report template for participants

## Chapter owners

| Chapter | Author |
|---|---|
| 01 R basics, 05 designs, 06 ANOVA, 09 spatial, 09b image analysis, 10 MET/G×E (book only, taught by Mirjana), 11 machine learning, 12 pipeline, 14 LLMs | Luis Fernando Delgado Muñoz |
| 02 tidy data | Mirjana Jankulovska and Luis Fernando Delgado Muñoz |
| 03 field data, 04 QC/EDA, 07 mixed models, 08 heritability | Mirjana Jankulovska |
| 13 mutant populations (Topic 10: radiosensitivity and M2 to M5 pipeline by Luis Fernando, 1-hour lecture by Mirjana), 15 selection in mutation breeding (Topic 11) | Luis Fernando Delgado Muñoz (Anand Badigannavar will not attend) |
| 16 participant projects | all experts |

## Build

```bash
quarto preview            # live preview of the book
quarto render             # full book (HTML + PDF)
quarto render slides/05-experimental-designs.qmd
quarto publish gh-pages   # publish on GitHub Pages
```

Code chunks are set to `eval: false` until the shared datasets are in `data/`. Remove that line chunk by chunk as each demo becomes runnable.

## Host your own copy of the website

You can copy this repository (fork) to your own GitHub account or organization and show the course website there. Follow these steps once.

1. Fork the repository. Untick "Copy the main branch only".
2. Open the Actions tab of your fork and click the green button to enable workflows.
3. Open Settings, then Pages. Under Build and deployment choose "Deploy from a branch", select the branch `gh-pages` and the folder `/ (root)`, and save.
4. In the Actions tab, open "Mirror website from the original repository" and click Run workflow. After a few minutes the website appears at the address shown in Settings, Pages.

The workflow then checks for a new version of the website once a day. It copies the finished website, so the links inside it still point to the original address. If you change the chapters or slides in your own copy, install R, Quarto and the packages in `R/install_packages.R`, update `repo-url` in `_quarto.yml`, and run `bash publish.sh` to build and publish your own version.
