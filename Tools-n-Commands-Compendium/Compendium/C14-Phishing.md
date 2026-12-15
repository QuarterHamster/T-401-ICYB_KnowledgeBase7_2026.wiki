# C14 – Phishing

**Related lecture:** [N14 – Phishing](N14-Phishing)

## Phishing and AI

Tools for collecting phishing URLs and for detecting phishing webpages with machine learning, as covered in Lecture 14. Run detectors only on test data or pages you are allowed to analyse.

## Tools (order by alphabet)

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="phishintention"></a>**PhishIntention** | Reference-based phishing detector. Checks which brand a page imitates and whether the page asks for credentials. | `pixi run python -m phishintention --folder datasets/test_sites --output_fn test.json` | `--folder` folder of test sites; `--output_fn` results file. Needs Pixi and Google Chrome; a Docker image is also offered. | Linux, macOS, Windows | [PhishIntention on GitHub](https://github.com/lindsey98/PhishIntention) |
| <a name="phishpedia"></a>**Phishpedia** | Reference-based phishing detector. Finds the logo on a page and checks whether the domain matches the brand it imitates. | `pixi run python phishpedia.py --folder ./datasets/test_sites` | `--folder` folder of test sites; each site folder holds `info.txt` (the URL) and `shot.png` (a screenshot). Install with `pixi install`, then `./setup.sh` (`setup.bat` on Windows). | Linux, macOS, Windows | [Phishpedia on GitHub](https://github.com/lindsey98/Phishpedia) |
| <a name="phishtank"></a>**PhishTank** | Community blocklist of reported phishing URLs. The data feeds are updated hourly. | `curl -A "phishtank/<username>" -O https://data.phishtank.com/data/online-valid.json` | `-A` sets the descriptive User-Agent PhishTank asks for; `-O` saves the file. Also offered as `.csv`, `.xml`, `.gz` and `.bz2`. Without an app key only a few downloads a day are allowed. | Any (web service) | [PhishTank Developer Info](https://phishtank.org/developer_info.php) |
| <a name="spacephish"></a>**SpacePhish artifact** | Code from the ACSAC'22 SpacePhish paper: a feature extractor, evasion attacks and ML phishing-detector experiments (RF, LR, CNN). | `pip install -r requirements.txt`, then open `preprocessing_folder/feature_extraction.ipynb` in Jupyter | `feature_extraction.ipynb` extracts features; `PA_PSP.ipynb` creates adversarial samples; `ml_folder/` holds the experiments. Runs on CPU. The data folder is downloaded separately. | Not stated (Python + Jupyter) | [acsac22_spacephish on GitHub](https://github.com/hihey54/acsac22_spacephish) |
