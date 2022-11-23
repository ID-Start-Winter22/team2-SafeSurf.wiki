## Erstmalige Installation

* [Rasa installieren](https://github.com/michaeleggers/RasaIntro)
* `git clone https://github.com/ID-Start-Winter22/team2-banifli.git`
* `cd team2-banifli`
* `pip install mvg-api`
* `pip install requests`
* `pip install json`
* `conda activate rasaenv`
* `rasa train`
* `rasa run --cors "*"`


in einem zweiten Terminal:

* `python -m http.server`

im Browser http://localhost:8000/


### Vorraussetzungen

Um den Bot zu deployen, werden folgende NPM Packete benötigt:

* npm

  ```
  npm install npm@latest -g
  npm install rasa
  npm install mvg
  
  ```
  * Python

  ```
  Python Version 9.13.3
  ```

### Installation

1. Clone the repo

   ```
   git clone https://github.com/ID-Start-Winter22/team2-banifli/
   ```
2. Install NPM packages

   ```
   npm install rasa
   npm install mvg
   ```
3. API Key von openweather einetzen in Line 16 `action.py`

   ```
   api_key = "API KEY eingeben"
   ```
