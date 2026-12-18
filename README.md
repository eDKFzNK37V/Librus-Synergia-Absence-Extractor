## **Librus Synergia Absence Extractor** # Vibecoded

English | [Polish](README.pl.md)

This project automates the extraction of non-justified absences (NU) from the Librus Synergia portal using Playwright and Python. It logs in to the portal, navigates to the attendance page, parses absence data, and saves the results to a file. Optionally, it generates a ready-to-send mail body for absence justification.


You can skip installation process by using dedicated `.bat` files:

`First time use.bat`

`Repetetive use after installation.bat`


**Features**

- Automated login to Librus Synergia via Playwright

- Extraction of NU (non-justified absences) per date

- Saves results to a tab-separated file

- Generates a compact mail body for absence justification:
```
Dzień dobry,
Proszę o usprawiedliwienie moich nieobecności z dnia:
Absences in form of (DD.MM)  roku pańskiego (Current year).

Z wyrazami szacunku
--signer
```
- CLI interface with customizable output and signature

**Requirements**

- Python 3.8+

- git 2.51.0+ (for clone repository command, if you doens't have git, use the button for download)

**Instalation guide**
Clone the repository:
```
git clone https://github.com/eDKFzNK37V/Librus-Synergia-Absence-Extractor.git

```

or download it by hand [here](https://github.com/eDKFzNK37V/Librus-Synergia-Absence-Extractor/archive/refs/heads/dekstop-version.zip), extract it and then enter the command prompt in directory of extracted folder.

Create and run a virtual enviorament inside a cloned repository directory:
```
python -m venv .venv
.venv\Scripts\Activate
```
Instal dependencies (in activated VE):
```
pip install -r requirements.txt
```
Run the script with use of arguments described bellow:
```
python absence-extractor.py --user YOUR_LOGIN --password YOUR_PASSWORD --signer "Your Name and Surname" 

```  

**Arguments:**

- `--user` _(required)_: Your Librus login

- `--password` _(required)_: Your Librus password 

- `--out`: Output file for NU days (default: `nu_days.txt`) 

- `--skip-mail`: Mail

- `--mail-out`: Output file for mail body (default: `usprawiedliwienie.txt`) 
  
- `--headful`: Show browser window (for debugging)

- `--signer` _(required if --skip-mail is not present)_: Name to use in mail signature (required) 

**Output**

- `nu_days.txt`: Tab-separated list of dates and NU counts (only if NU > 0)

- `usprawiedliwienie.txt`: Polish mail body for absence justification```sh

**Notes**
- This script uses Playwright to automate browser actions. The first run may require browser installation.
- For best results, use a dedicated virtual environment.
- The script is intended for educational/personal use. Do not share your credentials.

**License**
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
