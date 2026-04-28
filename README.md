# ARIA — তোমার ব্যক্তিগত AI অ্যাসিস্ট্যান্ট

## ফাইলের তালিকা
- `index.html` — মূল অ্যাপ
- `manifest.json` — PWA সেটিংস
- `sw.js` — অফলাইন সাপোর্ট
- `vercel.json` — Vercel deploy কনফিগ

---

## ফোনে App হিসেবে ইনস্টল করতে

### ধাপ ১ — Vercel এ Deploy করো (ফ্রি)
1. [github.com](https://github.com) এ account খোলো
2. New repository বানাও → এই ৪টা ফাইল upload করো
3. [vercel.com](https://vercel.com) এ যাও → GitHub দিয়ে login করো
4. "Import Project" → তোমার repo বেছে নাও → Deploy!
5. তুমি পাবে: `aria-xxx.vercel.app` এরকম একটা লিংক

### ধাপ ২ — ফোনে Install করো
**Android:**
1. Chrome এ লিংকটা খোলো
2. উপরে ৩ ডট মেনু → "Add to Home screen"
3. ব্যস! হোম স্ক্রিনে ARIA দেখাবে

**iPhone:**
1. Safari এ লিংকটা খোলো
2. নিচে Share বাটন → "Add to Home Screen"
3. ব্যস!

---

## কাস্টমাইজ করতে

`index.html` এর একদম উপরের `CONFIG` অংশ পরিবর্তন করো:

```javascript
const CONFIG = {
  name: "ARIA",           // নাম বদলাও
  model: "gemini-2.0-flash", // মডেল বদলাও
  systemPrompt: `...`,    // পার্সোনালিটি বদলাও
  modePrompts: { ... }    // মোডের আচরণ বদলাও
};
```

---

## আপডেট করতে
GitHub এ ফাইল edit করলে Vercel automatically আপডেট হয়ে যাবে!
