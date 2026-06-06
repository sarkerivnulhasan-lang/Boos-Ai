# 🤖 Boss AI
### Personal AI Assistant — by Ibnul Hasan Atik & Moqaddis

---

## 📁 Project Structure

```
boss-ai/
├── api/
│   └── chat.js          ← Backend API (API key এখানে safe থাকে)
├── src/
│   ├── main.jsx          ← React entry point
│   └── App.jsx           ← সব features এখানে
├── index.html
├── package.json
├── vite.config.js
└── vercel.json
```

---

## 🚀 Deploy করার ৩টি উপায়

---

### ✅ Option 1 — Vercel (BEST — Free + Secure)

**ধাপ ১:** GitHub-এ upload করুন
- github.com → New Repository → "boss-ai" নাম দিন
- সব files upload করুন

**ধাপ ২:** Vercel-এ deploy করুন
- vercel.com → Sign up (GitHub দিয়ে)
- "New Project" → আপনার boss-ai repo select করুন
- Deploy করুন

**ধাপ ৩:** API Key add করুন
- Vercel Dashboard → Project → Settings → Environment Variables
- `ANTHROPIC_API_KEY` = `sk-ant-xxxxxxxxxx` (আপনার real key)
- Save → Redeploy

✅ **Done! Link share করুন — সবাই use করতে পারবে।**

---

### ✅ Option 2 — Netlify (Free + Easy)

**ধাপ ১:** Build করুন
```bash
npm install
npm run build
```

**ধাপ ২:** netlify.com → "Deploy manually" → `dist` folder drag করুন

**⚠️ Note:** Netlify-তে `/api/chat.js` কাজ করবে না।
`src/App.jsx`-এ `DIRECT_API_KEY` তে key বসান।

---

### ✅ Option 3 — Local Use (নিজের PC-তে)

**ধাপ ১:** `src/App.jsx` খুলুন, এই line খুঁজুন:
```js
const DIRECT_API_KEY = "";
```
এটা বদলান:
```js
const DIRECT_API_KEY = "sk-ant-xxxxxxxxxxxxxxxxxx";
```

**ধাপ ২:** Run করুন
```bash
npm install
npm run dev
```
Browser-এ: `http://localhost:5173`

---

## 🔑 Anthropic API Key কোথা থেকে পাবেন?

1. console.anthropic.com → Sign up
2. API Keys → Create Key
3. Key copy করুন: `sk-ant-api03-...`

**💡 Free credit পাওয়া যায় নতুন account-এ!**

---

## ⚙️ Customization

### নাম বদলাতে চাইলে:
`src/App.jsx` এর উপরে:
```js
const BOSS_NAME = "Boss";  // ← যা খুশি দিন
```

### নতুন Known Face যোগ করতে:
```js
const KNOWN_FACES = [
  { id: 1, name: "আতিক", greeting: "স্বাগতম আতিক ভাই! 🎉" },
  { id: 2, name: "মোকাদ্দিস", greeting: "মোকাদ্দিস ভাই এসেছেন! 🙌" },
  // এখানে আরো add করুন
];
```

### AI Personality বদলাতে:
`SYSTEM_PROMPT` variable এ নিজের মতো করে লিখুন।

---

## 🌟 Features

| Feature | Status |
|---------|--------|
| 💬 AI Chat (Bengali + English) | ✅ Working |
| 🎤 Voice Input (Speech-to-Text) | ✅ Chrome-এ কাজ করে |
| 🔊 Voice Output (Text-to-Speech) | ✅ Working |
| 📷 Camera Vision | ✅ Working |
| 🖼️ Image Upload & Analysis | ✅ Working |
| 👤 Face Recognition (Demo) | ✅ Simulated |
| 🔒 Secure API (Vercel) | ✅ Working |

---

## ❓ সমস্যা হলে

**"API key not configured" error:**
→ Vercel Environment Variables-এ `ANTHROPIC_API_KEY` add করুন

**Voice কাজ করছে না:**
→ Chrome browser use করুন, HTTPS লাগবে

**Camera কাজ করছে না:**
→ Browser-এ camera permission allow করুন

---

Made with ❤️ by **Ibnul Hasan Atik** & **Moqaddis**
