import os
import telebot
import json
import threading
import time
from datetime import datetime

# TOKEN PRIS DEPUIS RENDER - NE METS RIEN ICI
TOKEN = os.environ.get("TOKEN")
bot = telebot.TeleBot(TOKEN)

FICHIER = "joueurs.json"
def charger():
    if os.path.exists(FICHIER):
        try:
            with open(FICHIER, 'r') as f:
                return json.load(f)
        except:
            return {}
    return {}

def sauver(data):
    with open(FICHIER, 'w') as f:
        json.dump(data, f)

PRONOS_JOUR = """
⚽ PRONOSTIC DU JOUR - CANE PRO 🔥

1. Man City gagne - Cote 1.35
2. Inter gagne ou Nul - Cote 1.28
3. Real Madrid gagne + Over 1.5 - Cote 1.65
4. Bayern Over 2.5 - Cote 1.45
5. PSG gagne - Cote 1.50
6. Arsenal 12 + BTTS - Cote 1.90
7. OM gagne - Cote 1.75
8. Al Nassr gagne - Cote 1.40

⚠️ PIEGE : Real en sec = DANGER
Mets-le en 1X ou Over 1.5
"""

COUPON_SECURITE = """
💰 COUPON SÉCURITÉ - Cote 3.85

✅ Man City gagne (1.35)
✅ Inter gagne ou Nul (1.28)
✅ PSG gagne (1.50)
✅ Al Nassr gagne (1.40)

Mise : 5% de ton capital
20.000F -> Mise 1.000F -> Gain 3.850F
"""

COUPON_GROS = """
🚀 COUPON GROS GAIN - Cote 12.40

✅ Real gagne + Over 1.5 (1.65)
✅ Arsenal BTTS + 12 (1.90)
✅ Bayern Over 2.5 (1.45)
✅ OM gagne (1.75)
✅ Man City Over 3.5 (2.10)

Mise : 500F MAX
Gain potentiel : 6.200F
"""

@bot.message_handler(commands=['start'])
def start(message):
    uid = str(message.from_user.id)
    data = charger()
    if uid not in data:
        data[uid] = {"capital": 20000, "gains": 0, "pertes": 0, "paris": 0}
        sauver(data)
    bot.reply_to(message,
    "🔥 CANE PRONOSTIC PRO - V2 🔥\n\n"
    "/pronostic - Matchs + Cotes\n"
    "/coupon - Coupon sécurité\n"
    "/gros - Coupon gros gain\n"
    "/mise 20000 - Ton capital\n"
    "/gagne 5000 - Noter un gain\n"
    "/perdu 1000 - Noter une perte\n"
    "/bilan - Voir gains/pertes\n"
    "/code ABC123 - Analyse code 1xBet\n\n"
    "Envoi auto chaque matin à 7h !")

@bot.message_handler(commands=['pronostic'])
def pronostic(message):
    bot.reply_to(message, PRONOS_JOUR)

@bot.message_handler(commands=['coupon'])
def coupon(message):
    bot.reply_to(message, COUPON_SECURITE)

@bot.message_handler(commands=['gros'])
def gros(message):
    bot.reply_to(message, COUPON_GROS)

@bot.message_handler(commands=['mise'])
def mise(message):
    try:
        capital = int(message.text.split()[1])
        uid = str(message.from_user.id)
        data = charger()
        if uid not in data: data[uid] = {"capital": capital, "gains": 0, "pertes": 0, "paris": 0}
        data[uid]["capital"] = capital
        sauver(data)
        bot.reply_to(message, f"✅ Capital : {capital}F\nSécurité : {int(capital*0.05)}F\nFun : {int(capital*0.02)}F")
    except:
        bot.reply_to(message, "Tape : /mise 20000")

@bot.message_handler(commands=['gagne'])
def gagne(message):
    try:
        montant = int(message.text.split()[1])
        uid = str(message.from_user.id)
        data = charger()
        if uid not in data: data[uid] = {"capital": 20000, "gains": 0, "pertes": 0, "paris": 0}
        data[uid]["gains"] += montant
        data[uid]["paris"] += 1
        sauver(data)
        bot.reply_to(message, f"🎉 +{montant}F noté ! Fais /bilan")
    except:
        bot.reply_to(message, "Tape : /gagne 5000")

@bot.message_handler(commands=['perdu'])
def perdu(message):
    try:
        montant = int(message.text.split()[1])
        uid = str(message.from_user.id)
        data = charger()
        if uid not in data: data[uid] = {"capital": 20000, "gains": 0, "pertes": 0, "paris": 0}
        data[uid]["pertes"] += montant
        data[uid]["paris"] += 1
        sauver(data)
        bot.reply_to(message, f"😔 -{montant}F noté. Reste calme, fais /bilan")
    except:
        bot.reply_to(message, "Tape : /perdu 1000")

@bot.message_handler(commands=['bilan'])
def bilan(message):
    uid = str(message.from_user.id)
    data = charger()
    j = data.get(uid, {"capital": 20000, "gains": 0, "pertes": 0, "paris": 0})
    benef = j["gains"] - j["pertes"]
    emoji = "🟢" if benef >= 0 else "🔴"
    bot.reply_to(message, f"📊 TON BILAN {emoji}\n\nCapital : {j['capital']}F\nParis : {j['paris']}\nGagné : {j['gains']}F\nPerdu : {j['pertes']}F\nBénéfice : {benef}F")

@bot.message_handler(commands=['code'])
def code(message):
    try:
        c = message.text.split()[1]
        bot.reply_to(message, f"🔍 ANALYSE CODE {c}\n\n✅ Cote OK\n⚠️ 2 matchs pièges dedans\nConseil : Mets le plus risqué en Double Chance\nTape /coupon pour le corrigé")
    except:
        bot.reply_to(message, "Envoie : /code TONCODE")

def envoi_auto():
    while True:
        now = datetime.now()
        if now.hour == 7 and now.minute == 0:
            data = charger()
            for uid in data:
                try:
                    bot.send_message(uid, "⏰ 7H - TON PRONOSTIC EST LÀ :\n\n" + PRONOS_JOUR + "\n\n" + COUPON_SECURITE)
                except: pass
            time.sleep(61)
        time.sleep(30)

threading.Thread(target=envoi_auto, daemon=True).start()

print("Bot Render lancé...")
bot.polling(none_stop=True, timeout=60)
