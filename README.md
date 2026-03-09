import cv2
import numpy as np
from telegram import Update
from telegram.ext import ApplicationBuilder, MessageHandler, filters, ContextTypes

TOKEN = "YOUR_TELEGRAM_BOT_TOKEN"

def analyze_chart(image):

    img = cv2.imread(image)
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

    height, width = gray.shape

    # Split image into left and right for trend
    left = gray[:, :width//2]
    right = gray[:, width//2:]

    left_mean = np.mean(left)
    right_mean = np.mean(right)

    if right_mean > left_mean:
        return "📈 CALL (BUY)"
    else:
        return "📉 PUT (SELL)"


async def handle_photo(update: Update, context: ContextTypes.DEFAULT_TYPE):

    photo = update.message.photo[-1]
    file = await photo.get_file()
    await file.download_to_drive("chart.png")

    signal = analyze_chart("chart.png")

    await update.message.reply_text(f"Signal: {signal}")


app = ApplicationBuilder().token(TOKEN).build()

app.add_handler(MessageHandler(filters.PHOTO, handle_photo))

app.run_polling()
