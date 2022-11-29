1. Clone the repo

   ```
   git clone https://github.com/ID-Start-Winter22/team2-banifli.git
   cd team2-banifli
   ```
2. Install pip packages

   ```
   pip install mvg-api
   pip install requests
   pip install json
   ```
3. API Key von openweather einetzen in Line 16 `action.py`

   ```
   api_key = "API KEY eingeben"
   ```
   
4. Rasa
   
   ```
   conda activate rasaenv
   rasa train
   rasa run --cors "*" --debug
   rasa run actions
   ```

5. Server Starten
   In einem zweiten Terminal
   ```
   python -m http.server
   ```
   In einem Browser http://localhost:8000/

