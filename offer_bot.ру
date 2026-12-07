import asyncio, html, os, re, sqlite3
from aiogram import Bot, Dispatcher, F
from aiogram.client.default import DefaultBotProperties
from aiogram.types import (CallbackQuery, InlineKeyboardButton as Btn,
                           InlineKeyboardMarkup as Kb, LinkPreviewOptions, Message)

TOKEN = os.environ["BOT_TOKEN"]
OWNER_ID = int(os.environ["OWNER_ID"])
OWNER_USERNAME = os.environ["OWNER_USERNAME"]  # без @

db = sqlite3.connect("offers.db")
db.row_factory = sqlite3.Row
db.execute(
    "create table if not exists offers(id integer primary key autoincrement, chat_id integer, "
    "msg_id integer, link text, price integer, lang text, status text default 'new', "
    "target_id integer, buyer_id integer)"
)
bot = Bot(TOKEN, default=DefaultBotProperties(parse_mode="HTML"))
dp = Dispatcher()

T = {
    "ru": {
        "title": "🎁 <b>Оффер на NFT</b>",
        "offer": "Предлагаю за ваш NFT",
        "terms": "Оплата отправляется сразу после получения NFT.",
        "new": "Примите или отклоните оффер.",
        "accepted": "✅ Принято. Передайте NFT пользователю @{o} и нажмите «Я передал».",
        "sent": "⏳ Ждём, пока @{o} подтвердит получение NFT.",
        "received": "📥 NFT получен. @{o} отправляет оплату.",
        "paid": "💸 Оплата отправлена. Подтвердите, что получили её.",
        "done": "🎉 Сделка завершена.",
        "declined": "❌ Оффер отклонён.",
        "b_ok": "✅ Принять", "b_no": "❌ Отклонить", "b_give": "🎁 Передать NFT",
        "b_sent": "✔️ Я передал", "b_got": "📥 NFT получил", "b_paid": "💸 Оплату отправил",
        "b_done": "✅ Оплату получил",
        "n_sent": "{b} передал NFT. Проверьте и подтвердите получение.",
        "n_received": "NFT получен, отправляю оплату.",
        "n_paid": "{b}, оплата отправлена. Проверьте и подтвердите.",
    },
    "en": {
        "title": "🎁 <b>NFT offer</b>",
        "offer": "I offer for your NFT",
        "terms": "Payment is sent right after I receive the NFT.",
        "new": "Accept or decline the offer.",
        "accepted": "✅ Accepted. Transfer the NFT to @{o} and press “I sent it”.",
        "sent": "⏳ Waiting for @{o} to confirm the NFT was received.",
        "received": "📥 NFT received. @{o} is sending the payment.",
        "paid": "💸 Payment sent. Please confirm you received it.",
        "done": "🎉 Deal completed.",
        "declined": "❌ Offer declined.",
        "b_ok": "✅ Accept", "b_no": "❌ Decline", "b_give": "🎁 Transfer NFT",
        "b_sent": "✔️ I sent it", "b_got": "📥 NFT received", "b_paid": "💸 Payment sent",
        "b_done": "✅ Payment received",
        "n_sent": "{b} sent the NFT. Please check and confirm.",
        "n_received": "NFT received, sending the payment.",
        "n_paid": "{b}, payment sent. Please check and confirm.",
    },
}


def mention(uid):
    return f'<a href="tg://user?id={uid}">user</a>'


def lp(o):
    return LinkPreviewOptions(url=o["link"], prefer_large_media=True, show_above_text=True)


def render(o):
    t = T[o["lang"]]
    text = (
        f"{t['title']}\n\n{t['offer']}:\n💰 <b>{o['price']} ⭐</b>\n\n"
        f"{t['terms']}\n\n" + t[o["status"]].format(o=OWNER_USERNAME)
    )
    oid, st = o["id"], o["status"]
    rows = {
        "new": [[Btn(text=t["b_ok"], callback_data=f"ok:{oid}"), Btn(text=t["b_no"], callback_data=f"no:{oid}")]],
        "accepted": [[Btn(text=t["b_give"], url=f"https://t.me/{OWNER_USERNAME}")],
                     [Btn(text=t["b_sent"], callback_data=f"sent:{oid}")]],
        "sent": [[Btn(text=t["b_got"], callback_data=f"got:{oid}")]],
        "received": [[Btn(text=t["b_paid"], callback_data=f"paid:{oid}")]],
        "paid": [[Btn(text=t["b_done"], callback_data=f"done:{oid}")]],
    }.get(st)
    return text, (Kb(inline_keyboard=rows) if rows else None)


def get(oid):
    return db.execute("select * from offers where id=?", (oid,)).fetchone()


CMD = re.compile(r"^плм\s+(https?://\S+)\s+(\d+)(?:\s*(?:⭐|зв\S*|stars?))?\s+(\S+)\s*$", re.I)


@dp.message(F.text.regexp(r"(?i)^плм\b"))
async def cmd(m: Message):
    if m.from_user.id != OWNER_ID:
        return
    mt = CMD.match(m.text.strip())
    lang = None
    if mt:
        l = mt.group(3).lower()
        lang = "ru" if l.startswith(("ру", "ru")) else "en" if l.startswith(("ан", "en")) else None
    if not mt or not lang:
        return await m.reply("Формат: плм ссылка_на_nft цена язык(ру/англ)\nПример: плм https://t.me/nft/PlushPepe-1 1200 ру")
    target = m.reply_to_message.from_user.id if m.reply_to_message and m.reply_to_message.from_user else None
    cur = db.execute(
        "insert into offers(chat_id, link, price, lang, target_id) values(?,?,?,?,?)",
        (m.chat.id, mt.group(1), int(mt.group(2)), lang, target),
    )
    db.commit()
    o = get(cur.lastrowid)
    text, kb = render(o)
    sent = await bot.send_message(m.chat.id, text, reply_markup=kb, link_preview_options=lp(o),
                                  reply_to_message_id=m.reply_to_message.message_id if m.reply_to_message else None)
    db.execute("update offers set msg_id=? where id=?", (sent.message_id, o["id"]))
    db.commit()


# действие: (нужный статус, новый статус, кто может нажать)
FLOW = {
    "ok": ("new", "accepted", "buyer"), "no": ("new", "declined", "buyer"),
    "sent": ("accepted", "sent", "buyer"), "got": ("sent", "received", "owner"),
    "paid": ("received", "paid", "owner"), "done": ("paid", "done", "buyer"),
}


@dp.callback_query(F.data.regexp(r"^(ok|no|sent|got|paid|done):\d+$"))
async def flow(c: CallbackQuery):
    act, oid = c.data.split(":")
    o = get(oid)
    if not o:
        return await c.answer("Оффер не найден", show_alert=True)
    need, new, who = FLOW[act]
    uid = c.from_user.id
    if o["status"] != need:
        return await c.answer("Действие уже выполнено", show_alert=True)
    if who == "owner":
        ok = uid == OWNER_ID
    elif act in ("ok", "no"):
        ok = uid != OWNER_ID and o["target_id"] in (None, uid)
    else:
        ok = uid == o["buyer_id"]
    if not ok:
        return await c.answer("Это действие не для вас", show_alert=True)

    if act == "ok":
        db.execute("update offers set buyer_id=? where id=?", (uid, oid))
    db.execute("update offers set status=? where id=?", (new, oid))
    db.commit()
    o = get(oid)
    text, kb = render(o)
    await c.message.edit_text(text, reply_markup=kb, link_preview_options=lp(o))

    t = T[o["lang"]]
    note = {"sent": t["n_sent"], "received": t["n_received"], "paid": t["n_paid"]}.get(new)
    if note:
        await c.message.reply(note.format(b=f"@{OWNER_USERNAME}" if new == "sent" else mention(o["buyer_id"])))
    await c.answer()


async def main():
    await dp.start_polling(bot)


asyncio.run(main())
