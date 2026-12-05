# Khabarly — Starter Website

यह एक responsive Hindi-first news website starter है। इसमें category filters, search, article reading modal, dark mode और mobile navigation काम करते हैं।

## अभी क्या डेमो है
- लेखों का कंटेंट `app.js` में नमूने के रूप में रखा गया है।
- Newsletter फॉर्म अभी किसी सर्वर पर ईमेल सेव नहीं करता।
- कोई admin login/CMS या live news feed अभी जुड़ा नहीं है।
- डेमो लेख वास्तविक प्रकाशित खबरें नहीं हैं।

## मुफ्त में लाइव कैसे करें (Cloudflare Pages)
1. GitHub पर मुफ्त account बनाएं और नया public repository `khabarly` बनाएं।
2. इस ZIP की फाइलें repository के root में upload करें: `index.html`, `styles.css`, `app.js`, `README.md`।
3. Cloudflare पर मुफ्त account बनाएं और Workers & Pages → Create → Pages → Connect to Git चुनें।
4. GitHub repository `khabarly` चुनें। Framework preset: None; Build command खाली; Build output directory `/` रखें।
5. Deploy दबाएं। Cloudflare आपको `*.pages.dev` पर लाइव URL देगा।

## अगला production चरण
1. Supabase project: articles, categories, authors, users और newsletter subscribers के लिए database।
2. सुरक्षित admin authentication और role-based access।
3. CMS dashboard: draft, review, publish, schedule, edit और delete।
4. Image storage, SEO metadata, sitemap, RSS, social sharing और analytics।
5. Editorial workflow: source links, fact-check notes, correction history और author attribution।

**सुरक्षा:** कोई secret/API key HTML या JavaScript में न डालें। Admin और database permissions server-side/RLS से सुरक्षित करें।
