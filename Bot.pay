from telegram import Update
from telegram.ext import ApplicationBuilder, ContextTypes, MessageHandler, filters

TOKEN = "8422420940:AAF9I23u6N5dCbu2NVD4HLr4t1wCNZT9Ni0"  # এখানে তোমার টোকেন বসাও

async def save_video(update: Update, context: ContextTypes.DEFAULT_TYPE):

    if update.channel_post and update.channel_post.video:

        file_id = update.channel_post.video.file_id
        print(f"Video saved! File ID: {file_id}")
        
        await context.bot.send_message(
            chat_id=update.channel_post.chat_id,
            text="ভিডিওটি ট্র্যাক করা হয়েছে।"
        )


if __name__ == '__main__':

    application = ApplicationBuilder().token(TOKEN).build()
    
    video_handler = MessageHandler(filters.VIDEO & filters.ChatType.CHANNEL, save_video)
    application.add_handler(video_handler)
    
    application.run_polling()
