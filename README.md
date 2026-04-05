import telebot
import random    
  
bot = telebot.TeleBot("секретный код")
    
@bot.message_handler(commands=['start'])
def send_welcome(message):
    bot.reply_to(message, "Привет! Я твой Telegram бот. Напиши что-нибудь!")
    
@bot.message_handler(commands=['hello'])
def send_hello(message):
    bot.reply_to(message, "Привет! Как дела?")
    
@bot.message_handler(commands=['bye'])
def send_bye(message):
    bot.reply_to(message, "Пока! Удачи!")

    
@bot.message_handler(commands=["coin"])
def send_coin(message):
    bot.reply_to(message, random.choice(["орел", "решка"]))
    
bot.polling()
