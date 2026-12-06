# Kuchikukan_bot-
A simple WhatsApp bot to manage groups
pkg install chromium yt-dlp ffmpeg -y
npm install whatsapp-web.js @google/genai axios qrcode-terminal
export GEMINI_API_KEY="your_new_gemini_api_key"
node bot.js
cd ~
npm init -y
npm install whatsapp-web.js @google/genai axios qrcode-terminal
pkg install chromium yt-dlp ffmpeg -y
export GEMINI_API_KEY="your_new_gemini_api_key"
node bot.js
pkg update && pkg upgrade -y
pkg install python ffmpeg -y
pip install -U "yt-dlp[default]"
yt-dlp --js-runtimes node "ytsearch1:darkhast" --get-title --get-url
cat << 'EOF' > ~/bot.js
const {
  default: makeWASocket,
  useMultiFileAuthState,
  DisconnectReason,
  fetchLatestBaileysVersion
} = require('@whiskeysockets/baileys');
const { GoogleGenAI } = require('@google/genai');
const pino = require('pino');
const readline = require('readline');
const { exec } = require('child_process');
const fs = require('fs');
const path = require('path');
const axios = require('axios');

// ==================================================
// CONFIGURATION
// ==================================================

const GEMINI_API_KEY = process.env.GEMINI_API_KEY;

if (!GEMINI_API_KEY) {
  console.error('❌ ERROR: GEMINI_API_KEY missing! Set it with: export GEMINI_API_KEY="your_key"');
  process.exit(1);
}

const ai = new GoogleGenAI({ apiKey: GEMINI_API_KEY });

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});
const askTerminal = (q) => new Promise((res) => rl.question(q, res));

// ==================================================
// SPAM & PROTECT CONFIGS
// ==================================================

const activeSpams = {};
const spamSpeeds = {};

const MIN_SPAM_SPEED = 500;
const MAX_SPAM_SPEED = 10000;
const MAX_INLINE_VIDEO_MB = 64;

const protectedNames = [
  'arpan',
  'ragini',
  'kanzaki',
  'irfaan',
  'irfan'
];

const roasts = [
  'Itna smart toh tu hai nahi, jitna smart banne ki koshish kar raha hai! 🥱',
  'Tere dimag ki speed 2G network se bhi slow hai bhai. 🐌',
  'Tujhe dekh kar lagta hai ki kudrat bhi kabhi-kabhi mistakes karti hai. 💀',
  'Bhai thoda dhyan se chal, tera ajeeb level dekh ke log pak chuke hain. 🤡',
  'Tere paas aql kam aur attitude zyada hai. 📉'
];

const loveLines = [
  'Kya tum Google ho? Kyunki jo mujhe chahiye, woh sab tum mein milta hai! ❤️',
  'Tumhari smile kaafi special hai, mood instantly accha kar deti hai. ✨',
  'Tumse baat ho jaye toh din thoda aur accha lagta hai. 💫',
  'Agar khubsurti ek jurm hoti, toh tumhein umar qaid milti! 🌹',
  'Tumhari vibe hi alag hai. 💖'
];

const birthdayWishes = [
  '🎉 Janamdin ki dher saari shubhkaamnayein! Bhagwan kare aapki saari khwahishein poori ho! 🎂✨',
  '🎈 Happy Birthday! Tumhari zindagi khushiyon se bhar jaye aur har din ek naya celebration ho! 🥳',
  '🎁 Wish you a very Happy Birthday! Khoob enjoy karo! 🍰🥳',
  '🎊 Happy Birthday dost! Aaj ka din sirf tumhara hai, khoob maje karo! 🎉'
];

const gaalis = [
  'Abe akal ke dushman, thoda dimaag ghuma liya kar kabhi! 😡',
  'Tu sudhrega nahi na? Har baar wahi faltu harkat! 🤬',
  'Bhai thoda paani pi le, shayad dimaag thoda theek chalne lage! 🤡',
  'Abe gadhe, thoda common sense use kar! 😒'
];

// ==================================================
// HELPERS
// ==================================================

function randomItem(arr) {
  return arr[Math.floor(Math.random() * arr.length)];
}

function sleep(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

function cleanCommand(text, command) {
  if (!text) return '';
  return text
    .replace(new RegExp('^\\/' + command + '(?:@\\w+)?\\s*', 'i'), '')
    .trim();
}

function sanitizeShellInput(text) {
  return text.replace(/["'$`\\]/g, '');
}

function isProtected(name) {
  if (!name) return false;
  return protectedNames.includes(
    name.toLowerCase().replace('@', '').trim()
  );
}

function findFileByPrefix(dir, prefix) {
  try {
    const files = fs.readdirSync(dir);
    const found = files.find((f) => f.startsWith(prefix));
    return found ? path.join(dir, found) : null;
  } catch (e) {
    return null;
  }
}

function extractText(msg) {
  const m = msg.message;
  if (!m) return '';
  return (
    m.conversation ||
    m.extendedTextMessage?.text ||
    m.imageMessage?.caption ||
    m.videoMessage?.caption ||
    ''
  ).trim();
}

// ==================================================
// BOT CONNECTION (PAIRING CODE FLOW)
// ==================================================

let phoneNumber = '';
let pairingRequested = false;

async function startBot() {
  const { state, saveCreds } = await useMultiFileAuthState('./session');
  const { version } = await fetchLatestBaileysVersion();

  if (!state.creds.registered && !phoneNumber) {
    const raw = await askTerminal('Enter WhatsApp number with country code (e.g. 919876543210): ');
    phoneNumber = raw.replace(/[^0-9]/g, '');
  }

  const sock = makeWASocket({
    version,
    auth: state,
    logger: pino({ level: 'silent' }),
    printQRInTerminal: false,
    browser: ['Ubuntu', 'Chrome', '20.0.04']
  });

  sock.ev.on('creds.update', saveCreds);

  sock.ev.on('connection.update', async ({ connection, lastDisconnect }) => {
    if (
      (connection === 'connecting' || connection === 'open') &&
      !state.creds.registered &&
      !pairingRequested &&
      phoneNumber
    ) {
      pairingRequested = true;
      setTimeout(async () => {
        try {
          const code = await sock.requestPairingCode(phoneNumber);
          console.log(`\n🔑 Pairing Code: ${code}\n`);
          console.log('Open WhatsApp -> Linked Devices -> Link with phone number instead\n');
        } catch (err) {
          pairingRequested = false;
          console.error('❌ Pairing code error:', err?.message || err);
        }
      }, 2500);
    }

    if (connection === 'close') {
      const statusCode = lastDisconnect?.error?.output?.statusCode;
      const shouldReconnect = statusCode !== DisconnectReason.loggedOut;
      console.log('Connection closed. Code:', statusCode, '| Reconnect:', shouldReconnect);
      if (shouldReconnect) {
        startBot();
      } else {
        console.log('Logged out. Delete ./session and restart to link again.');
        rl.close();
      }
    } else if (connection === 'open') {
      console.log('\n🤖 Kuchikukan WhatsApp Bot successfully connected!\n');
      rl.close();
    }
  });

  // ==================================================
  // MESSAGE HANDLER
  // ==================================================

  sock.ev.on('messages.upsert', async ({ messages, type }) => {
    if (type !== 'notify') return;
    const msg = messages[0];
    if (!msg.message || msg.key.fromMe) return;

    const chatId = msg.key.remoteJid;
    if (!chatId || chatId === 'status@broadcast') return;

    const text = extractText(msg);
    if (!text) return;

    const reply = (bodyText) =>
      sock.sendMessage(chatId, { text: bodyText }, { quoted: msg });

    // PING
    if (text === '!ping') {
      await reply('pong!');
      return;
    }

    // START
    if (text === '/start') {
      await reply(
`👋 Welcome to Kuchikukan Bot! 🤖

Main aapka WhatsApp AI aur Media bot hoon.
Saari commands dekhne ke liye type karein: /menu ya /help`
      );
      return;
    }

    // MENU / HELP
    if (text === '/menu' || text === '/help') {
      await reply(
`🤖 Kuchikukan WhatsApp Bot Menu 🤖

1️⃣ /start - Welcome Message
2️⃣ /ask [sawal] - Gemini AI se puchein
3️⃣ /imagine [idea] - AI Image Generator
4️⃣ /find [song] - YouTube Audio (MP3)
5️⃣ /video [video] - YouTube Video (Playable Video)
6️⃣ /roast [naam] - Funny Roast
7️⃣ /love [naam] - Love Line
8️⃣ /happybirthday [naam] - Birthday Wishes
9️⃣ /gaali [naam] - Fun Gaali
🔟 /spam [text] - Message Spamming
1️⃣1️⃣ /spam speed [ms] - Set Speed (Min: 500ms)
1️⃣2️⃣ /spam stop - Stop Spamming`
      );
      return;
    }

    // ASK (Gemini AI)
    if (text.startsWith('/ask')) {
      const question = cleanCommand(text, 'ask');
      if (!question) {
        return reply('❌ Sawal likho.\n\nExample:\n/ask India ki capital kya hai?');
      }

      await reply('🤖 Gemini AI soch raha hai...');
      try {
        const response = await ai.models.generateContent({
          model: 'gemini-2.5-flash',
          contents: question
        });
        await reply(response.text || '💡 Koi jawab nahi mil paya.');
      } catch (err) {
        console.error('Gemini API Error:', err);
        await reply(`❌ AI Error: ${err.message || 'Request failed.'}`);
      }
      return;
    }

    // IMAGINE (AI Image)
    if (text.startsWith('/imagine')) {
      const prompt = cleanCommand(text, 'imagine');
      if (!prompt) {
        return reply('❌ Idea likho.\n\nExample:\n/imagine futuristic cyberpunk city');
      }

      await reply(`🎨 "${prompt}" ki photo download aur generate ho rahi hai...`);
      const imgPath = path.join(__dirname, `img_${Date.now()}.jpg`);

      try {
        const encoded = encodeURIComponent(prompt);
        const seed = Math.floor(Math.random() * 1000000);
        const imageUrl = `https://image.pollinations.ai/prompt/${encoded}?width=512&height=512&nologo=true&seed=${seed}`;

        const response = await axios({
          url: imageUrl,
          method: 'GET',
          responseType: 'stream',
          timeout: 60000
        });

        const writer = fs.createWriteStream(imgPath);
        response.data.pipe(writer);

        await new Promise((resolve, reject) => {
          writer.on('finish', resolve);
          writer.on('error', reject);
        });

        await sock.sendMessage(
          chatId,
          {
            image: fs.readFileSync(imgPath),
            caption: `🖼️ *AI Image:* ${prompt}`
          },
          { quoted: msg }
        );
      } catch (err) {
        console.error('Imagine Error:', err.message);
        await reply(`❌ Image generate nahi ho payi: ${err.message}`);
      } finally {
        if (fs.existsSync(imgPath)) {
          try { fs.unlinkSync(imgPath); } catch (e) {}
        }
      }
      return;
    }

    // FIND AUDIO (YT-DLP)
    if (text.startsWith('/find')) {
      const rawQuery = cleanCommand(text, 'find');
      if (!rawQuery) {
        return reply('❌ Song ka naam likho.\n\nExample:\n/find Believer');
      }

      const query = sanitizeShellInput(rawQuery);
      await reply(`🔍 "${query}" ka audio download ho raha hai...`);

      const id = Date.now();
      const prefix = `song_${id}`;
      const baseOut = path.join(__dirname, prefix);
      const command = `yt-dlp --js-runtimes node -x --audio-format mp3 "ytsearch1:${query}" -o "${baseOut}.%(ext)s"`;

      exec(command, async (error, stdout, stderr) => {
        if (error) console.error('yt-dlp /find error:', error.message, stderr);
        const filename = findFileByPrefix(__dirname, prefix);

        if (error || !filename || !fs.existsSync(filename)) {
          return reply('❌ Audio download nahi ho paya!');
        }

        try {
          const stats = fs.statSync(filename);
          const fileSizeInMB = stats.size / (1024 * 1024);

          if (fileSizeInMB > 95) {
            return reply(`❌ Audio file bahut badi hai (${fileSizeInMB.toFixed(1)}MB).`);
          }

          await reply('📤 Audio file upload ho rahi hai...');
          await sock.sendMessage(
            chatId,
            {
              audio: fs.readFileSync(filename),
              mimetype: 'audio/mpeg',
              ptt: false
            },
            { quoted: msg }
          );
        } catch (err) {
          console.error('Audio send error:', err);
          await reply(`❌ Audio send error: ${err.message}`);
        } finally {
          try {
            if (filename && fs.existsSync(filename)) fs.unlinkSync(filename);
          } catch (e) {}
        }
      });
      return;
    }

    // VIDEO (YT-DLP - Playable inline video)
    if (text.startsWith('/video')) {
      const rawQuery = cleanCommand(text, 'video');
      if (!rawQuery) {
        return reply('❌ Video ka naam likho.\n\nExample:\n/video Minecraft trailer');
      }

      const query = sanitizeShellInput(rawQuery);
      await reply(`🎬 "${query}" ki video download ho rahi hai...`);

      const id = Date.now();
      const prefix = `video_${id}`;
      const baseOut = path.join(__dirname, prefix);
      const command = `yt-dlp --js-runtimes node -f "best[ext=mp4]/best" "ytsearch1:${query}" -o "${baseOut}.%(ext)s"`;

      exec(command, async (error, stdout, stderr) => {
        if (error) console.error('yt-dlp /video error:', error.message, stderr);
        const filename = findFileByPrefix(__dirname, prefix);

        if (error || !filename || !fs.existsSync(filename)) {
          return reply('❌ Video download nahi ho paya!');
        }

        try {
          const stats = fs.statSync(filename);
          const fileSizeInMB = stats.size / (1024 * 1024);

          if (fileSizeInMB > MAX_INLINE_VIDEO_MB) {
            return reply(`❌ Video file ka size ${fileSizeInMB.toFixed(1)}MB hai, jo ${MAX_INLINE_VIDEO_MB}MB inline video limit se zyada hai.`);
          }

          await reply('📤 Video upload ho rahi hai...');
          await sock.sendMessage(
            chatId,
            {
              video: fs.readFileSync(filename),
              mimetype: 'video/mp4',
              caption: `🎥 *Video:* ${query}`
            },
            { quoted: msg }
          );
        } catch (err) {
          console.error('Video send error:', err.message);
          await reply(`❌ Video send error: ${err.message}`);
        } finally {
          try {
            if (filename && fs.existsSync(filename)) fs.unlinkSync(filename);
          } catch (e) {}
        }
      });
      return;
    }

    // ROAST
    if (text.startsWith('/roast')) {
      const name = cleanCommand(text, 'roast');
      if (!name) return reply('❌ Example: /roast Rahul');
      if (isProtected(name)) return reply(`👑 ${name} ko roast karna mana hai! ✨😎`);
      await reply(`🔥 *${name} ka roast:*\n\n${randomItem(roasts)}`);
      return;
    }

    // LOVE
    if (text.startsWith('/love')) {
      const name = cleanCommand(text, 'love');
      if (!name) return reply('❌ Example: /love Priya');
      await reply(`💘 *Message for ${name}:*\n\n${randomItem(loveLines)}`);
      return;
    }

    // BIRTHDAY
    if (text.startsWith('/happybirthday')) {
      const name = cleanCommand(text, 'happybirthday');
      if (!name) return reply('❌ Example: /happybirthday Rahul');
      await reply(`🎊 *Happy Birthday ${name}!* 🥳\n\n${randomItem(birthdayWishes)}`);
      return;
    }

    // GAALI
    if (text.startsWith('/gaali')) {
      const name = cleanCommand(text, 'gaali');
      if (!name) return reply('❌ Example: /gaali Rahul');
      if (isProtected(name)) return reply(`👑 ${name} ko gaali dena mana hai! ✨😎`);
      await reply(`🤭 *Oye ${name} sun:*\n\n${randomItem(gaalis)}`);
      return;
    }

    // SPAM STOP
    if (text === '/spam stop') {
      if (!activeSpams[chatId]) {
        await reply('ℹ️ Is chat mein koi spam active nahi hai.');
        return;
      }
      activeSpams[chatId] = false;
      await reply('🛑 Spamming turant rok di gayi!');
      return;
    }

    // SPAM SPEED
    if (text.startsWith('/spam speed')) {
      const value = parseInt(cleanCommand(text, 'spam speed'), 10);
      if (isNaN(value)) return reply('❌ Speed milliseconds mein do. Example: /spam speed 1000');

      const speed = Math.max(MIN_SPAM_SPEED, Math.min(MAX_SPAM_SPEED, value));
      spamSpeeds[chatId] = speed;
      await reply(`✅ Spam speed ${speed} ms set ho gayi.`);
      return;
    }

    // SPAM START
    if (text.startsWith('/spam')) {
      const spamText = cleanCommand(text, 'spam');
      if (!spamText) return reply('❌ Spam text likho. Example: /spam Hello');

      if (activeSpams[chatId]) {
        return reply('⚠️ Is chat mein spam pehle se running hai!');
      }

      const lower = spamText.toLowerCase();
      if (protectedNames.some((name) => lower.includes(name))) {
        return reply('❌ Protected name ke saath spam allowed nahi hai. 🚫');
      }

      activeSpams[chatId] = true;
      const speed = spamSpeeds[chatId] || MIN_SPAM_SPEED;
      await reply(`🚀 Spam started! Speed: ${speed}ms. Stop ke liye /spam stop likhein.`);

      while (activeSpams[chatId]) {
        try {
          if (!activeSpams[chatId]) break;
          await sock.sendMessage(chatId, { text: spamText });
          const currentSpeed = spamSpeeds[chatId] || MIN_SPAM_SPEED;
          await sleep(currentSpeed);
        } catch (err) {
          activeSpams[chatId] = false;
          break;
        }
      }
      return;
    }
  });
}

startBot();
EOF
node bot.js
