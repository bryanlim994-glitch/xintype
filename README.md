# 心型 XinType — 大马华人性格测验

A bilingual (中文 / English) Malaysian Chinese personality quiz with 32 questions and 16 unique food-based personality types. Built as a single static HTML file — no frameworks, no dependencies, no build step.

🌐 **Live demo:** [xintype.my](https://xintype.my) *(replace with your URL after deploying)*

---

## ✨ Features

- 32 questions across 4 personality dimensions
- 16 personality types based on iconic Malaysian food (炒粿条, 肉骨茶, 榴莲, etc.)
- Full bilingual support — 中文 / English, toggle anytime including mid-quiz
- Compatibility matches and dimension bar charts on result page
- Native share sheet on mobile, clipboard copy on desktop
- Back button — users can change previous answers
- Google AdSense ready — placeholder slots included, just uncomment after approval
- Zero dependencies — pure HTML, CSS, JavaScript

## 📁 File Structure

```
xintype/
├── index.html        # The entire app — quiz, logic, styles
├── privacy.html      # Privacy policy page (required for AdSense)
├── README.md         # This file
└── .gitignore        # Standard web gitignore
```

## 🚀 Deploy to GitHub Pages (Free Hosting)

1. **Fork or clone this repo**
   ```bash
   git clone https://github.com/YOUR_USERNAME/xintype.git
   cd xintype
   ```

2. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Initial deploy"
   git push origin main
   ```

3. **Enable GitHub Pages**
   - Go to your repo → **Settings** → **Pages**
   - Under *Source*, select `main` branch, `/ (root)` folder
   - Click **Save**
   - Your site will be live at `https://YOUR_USERNAME.github.io/xintype`

4. **Add a custom domain (optional)**
   - Buy a domain (e.g. `xintype.my`) from Namecheap or Exabytes (~RM20/year)
   - In GitHub Pages settings, enter your custom domain
   - At your domain registrar, add a CNAME record pointing to `YOUR_USERNAME.github.io`

## 💰 Monetise with Google AdSense

1. Apply at [adsense.google.com](https://adsense.google.com) with your live site URL
2. Wait for approval (a few days to a week)
3. Once approved, open `index.html` and:
   - Uncomment the `<script>` tag in the `<head>` section, replacing `YOUR_ID` with your publisher ID
   - Replace the two `.ad-slot` placeholder `<div>` blocks with your `<ins class="adsbygoogle">` tags

```html
<!-- Replace each ad-slot div with this, using your own slot IDs -->
<ins class="adsbygoogle"
     style="display:block"
     data-ad-client="ca-pub-YOUR_PUBLISHER_ID"
     data-ad-slot="YOUR_SLOT_ID"
     data-ad-format="auto"
     data-full-width-responsive="true"></ins>
<script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
```

## 🧩 Personality Dimensions

| Code | Dimension | Poles |
|------|-----------|-------|
| G/D | Social energy | Gregarious ↔ Deep/Introverted |
| V/P | Thinking style | Visionary ↔ Practical |
| L/R | Decision making | Logic ↔ Feeling |
| T/S | Lifestyle | Planned ↔ Spontaneous |

## 🍜 The 16 Types

| Code | 中文 | English |
|------|------|---------|
| GVLT | 炒粿条 | Char Kway Teow |
| GVLS | 福建面 | Hokkien Mee |
| GVRT | 点心 | Dim Sum |
| GVRS | 叻沙 | Curry Laksa |
| GPLT | 鸡饭 | Chicken Rice |
| GPLS | 云吞面 | Wantan Mee |
| GPRT | 肉骨茶 | Bak Kut Teh |
| GPRS | 杂饭 | Chap Fan |
| DVLT | 怡保白咖啡 | Ipoh White Coffee |
| DVLS | 酿豆腐 | Yong Tau Fu |
| DVRT | 榴莲 | Durian |
| DVRS | 糖水 | Tong Sui |
| DPLT | 瓦煲饭 | Claypot Rice |
| DPLS | 板面 | Pan Mee |
| DPRT | 亚参叻沙 | Assam Laksa |
| DPRS | 猪肠粉 | Chee Cheong Fun |

## 📣 Marketing Tips

- Share on Facebook groups: 马来西亚华人, Malaysian Chinese communities, mama groups
- TikTok / Instagram hook: *"你是炒粿条还是板面？测测你的心型！"*
- The Share button generates a ready-to-paste message for WhatsApp and social media

## 📄 License

MIT — free to use, modify, and deploy. Attribution appreciated but not required.

---

Made with ❤️ in Malaysia
