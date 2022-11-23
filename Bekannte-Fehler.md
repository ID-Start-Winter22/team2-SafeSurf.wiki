*requests, rasa_sdk oder allgemeine SDK Fehler beheben*

Bevor wir die Fehler beheben,  **ändern wir die Python Version auf 3.9.13**. (Falls noch nicht heruntergeladen: [**hier**](https://www.python.org/downloads/release/python-3913/))
Um diese zu ändern öffnet ein .py File (z.B actions.py) im Projekt und stellt unten rechts die Version um. (siehe Screenshot)

<img src="https://wiesty.de/images/uploads/Code_RAQsRxVgcy.png" alt="Beispiel Python Version umstellen" width="300" height="229" class="img-responsive atto_image_button_text-bottom" style="box-sizing: border-box; vertical-align: text-bottom; border-style: none; margin: 0px 0.5em; max-width: calc(100% - 1em); height: auto; display: inline-block;">

Um den  *requests* **Fehler**  zu beheben im Terminal diesen Command eingeben:
pip install requests Beispiel:

<img src="https://wiesty.de/images/uploads/Code_KnL930h1xs.png" alt="Terminal mit der Eingabe pip install requests" width="399" height="135" class="img-responsive atto_image_button_text-bottom" style="box-sizing: border-box; vertical-align: text-bottom; border-style: none; margin: 0px 0.5em; max-width: calc(100% - 1em); height: auto; display: inline-block;">

Um den *rasa_sdk* **Fehler** zu beheben im Terminal diesen Command eingeben:
pip install --upgrade --force-reinstall rasa

<img src="https://wiesty.de/images/uploads/Code_jMHZgehL3A.png" alt="Terminal mit force install" width="400" height="170" class="img-responsive atto_image_button_text-bottom" style="box-sizing: border-box; vertical-align: text-bottom; border-style: none; margin: 0px 0.5em; max-width: calc(100% - 1em); height: auto; display: inline-block;">

**Rasa Chat Bot beenden:**

Ihr beendet die beiden Chatbot Sessions (Webserver und Shell), wenn ihr wieder auf das Terminal klickt und STRG (CMD-Taste bei MAC) + C oder Ctrl+C drückt.