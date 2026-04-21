import requests
import time

TOKEN = "PUT_YOUR_TOKEN"
CHAT_ID = "PUT_CHAT_ID"

def send_message(text):
    url = f"https://api.telegram.org/bot{TOKEN}/sendMessage"
    requests.post(url, data={
        "chat_id": CHAT_ID,
        "text": text
    })

def get_price(symbol):
    url = f"https://api.binance.com/api/v3/ticker/price?symbol={symbol}"
    data = requests.get(url).json()
    return float(data["price"])

last_price = 0

while True:
    try:
        price = get_price("BTCUSDT")

        if last_price != 0:
            if price > last_price * 1.01:
                send_message(f"🚀 BUY SIGNAL BTCUSDT\nPrice: {price}")

            elif price < last_price * 0.99:
                send_message(f"🔻 SELL SIGNAL BTCUSDT\nPrice: {price}")

        last_price = price
        time.sleep(60)

    except Exception as e:
        print(e)
        time.sleep(60)
