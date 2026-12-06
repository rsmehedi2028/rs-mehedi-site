Rs Mehedi — বাংলা AI সহকারী
================================

এই প্যাকেজে আছে:
- বাংলা AI Chat
- ওষুধের নাম/ছবি নিয়ে প্রশ্ন
- কৃষি ও ফসলের পরামর্শ
- স্বাস্থ্য-তথ্য সহায়তা
- SVG ভিত্তিক সহজ ছবি আঁকার সুবিধা
- ছবি আপলোড, বাংলা voice typing (সমর্থিত ব্রাউজারে), dark mode
- মোবাইলে installable PWA, share, offline shell cache
- Netlify serverless API proxy — API key ব্রাউজারে প্রকাশ করে না
- SEO title/description, robots.txt, sitemap.xml

গুরুত্বপূর্ণ:
এটি ওয়েবসাইটের সম্পূর্ণ সোর্স কোড, কিন্তু কোনো সার্ভারে এখনো প্রকাশ করা হয়নি।
তাই এই ZIP ডাউনলোড করলেই Google-এ সাইট দেখা যাবে না। আগে Netlify-তে deploy করতে হবে,
AI চালাতে Anthropic API key দিতে হবে, তারপর নিজের public URL Google Search Console-এ জমা দিতে হবে।
Google-এ index হতে কয়েক দিন বা তার বেশি সময় লাগতে পারে। Google-এ নাম সার্চ করলেই সঙ্গে সঙ্গে আসার নিশ্চয়তা নেই।

প্রকাশ করার সবচেয়ে সহজ নির্ভরযোগ্য উপায় (Android ফোন থেকেও করা যায়)
---------------------------------------------------------------

ধাপ ১ — ZIP ফাইলটি Extract করুন
1. ফোনের Downloads-এ ZIP ফাইলটি খুঁজুন।
2. ZArchiver / Files অ্যাপে ZIP-এ চাপ দিন।
3. Extract করুন। ভিতরে rs-mehedi-site নামে ফোল্ডার পাবেন।
4. এই ফোল্ডারের ভেতরে index.html, netlify.toml, manifest.webmanifest এবং netlify ফোল্ডার আছে কি না দেখুন।

ধাপ ২ — GitHub-এ আপলোড
Netlify Functions চালানোর জন্য GitHub থেকে deploy করা ভালো।
1. https://github.com এ অ্যাকাউন্ট খুলে Sign in করুন।
2. New repository চাপুন; নাম দিন rs-mehedi-site; Public বা Private বেছে Create repository করুন।
3. ফোল্ডারের ভেতরের সব ফাইল ও netlify ফোল্ডার repository-র root-এ upload করুন।
   খেয়াল রাখবেন: repository-র root-এ index.html এবং netlify.toml থাকতে হবে।
4. Commit changes করুন।

ধাপ ৩ — Netlify-তে প্রকাশ
1. https://app.netlify.com এ Sign up / Log in করুন।
2. Add new project → Import an existing project → GitHub বেছে নিন।
3. rs-mehedi-site repository নির্বাচন করুন।
4. Build command ফাঁকা রাখুন; Publish directory হিসেবে . দিন।
5. Deploy চাপুন। deploy শেষ হলে Netlify একটি ঠিকানা দেবে, যেমন https://your-name.netlify.app

ধাপ ৪ — AI API Key নিরাপদে যোগ করুন
1. https://console.anthropic.com এ account খুলুন এবং Billing/Credits সক্রিয় করুন।
2. API Keys থেকে একটি API key তৈরি করুন।
3. Netlify-তে আপনার site খুলুন → Site configuration / Environment variables।
4. Add a variable:
   Key: ANTHROPIC_API_KEY
   Value: আপনার Anthropic API key
5. আরেকটি variable যোগ করুন:
   Key: MODEL
   Value: claude-sonnet-5-5
6. Save করুন। তারপর Deploys → Trigger deploy → Deploy site করুন।

সতর্কতা: API key কখনো index.html, chat.js, GitHub public repository, WhatsApp বা কাউকে পাঠাবেন না।
API ব্যবহারে খরচ হতে পারে। Anthropic Console-এ usage ও spending limit সেট করুন।

ধাপ ৫ — নিজের সাইটের URL বসান
Deploy হয়ে যে Netlify URL পাবেন, সেই URL দিয়ে:
- sitemap.xml-এ YOUR-SITE.netlify.app বদলান
- robots.txt-এ YOUR-SITE.netlify.app বদলান
তারপর GitHub-এ পরিবর্তন Commit করুন; Netlify আবার deploy করবে।
Netlify-তে custom domain যোগ করলে canonical/social metadata-তেও নিজের domain যোগ করতে হবে।

ধাপ ৬ — Google Search-এ জমা দিন
1. https://search.google.com/search-console খুলুন।
2. Add property → URL prefix বেছে আপনার সম্পূর্ণ HTTPS URL দিন।
3. Verification ধাপ সম্পন্ন করুন।
4. Sitemaps-এ sitemap.xml লিখে Submit করুন।
5. URL Inspection দিয়ে homepage পরীক্ষা করে Request indexing দিন।
Google-এর crawl/indexing সময় Google নির্ধারণ করে; তাৎক্ষণিক ফল নিশ্চিত নয়।

ধাপ ৭ — Chrome-এ ফোনে ইনস্টল
1. প্রকাশিত HTTPS website Google Chrome-এ খুলুন।
2. হেডারের ⬇ ইনস্টল বাটন থাকলে সেটি চাপুন।
3. না থাকলে Chrome-এর ⋮ menu → Add to Home screen / Install app চাপুন।

ফাইল খোলার বিষয়ে
- index.html হলো ওয়েবসাইটের মূল পেজ।
- netlify/functions/chat.js হলো সার্ভারের AI proxy।
- sw.js ও manifest.webmanifest ইনস্টল/offline shell-এর জন্য।
- icon-192.png ও icon-512.png অ্যাপ আইকন।
- chat.js-কে আলাদা করে TECNO File Viewer/QuickEdit-এ খুলতে হবে না।
- ZIP ফাইলের ভেতর থেকে শুধু index.html খুললে AI API কাজ করবে না; Netlify deployment দরকার।

স্বাস্থ্য ও ওষুধের সতর্কতা
এই AI উত্তর চিকিৎসকের রোগনির্ণয় বা প্রেসক্রিপশন নয়। জরুরি উপসর্গে চিকিৎসা নিন।
ওষুধের পরিচয়/মাত্রা AI ভুল করতে পারে; ফার্মাসিস্ট বা চিকিৎসকের সঙ্গে যাচাই করুন।
কৃষি পরামর্শে স্থানীয় কৃষি অফিস ও মাটি পরীক্ষার নির্দেশনা অনুসরণ করুন।

প্রযুক্তিগত তথ্য
- Hosting: Netlify
- AI: Anthropic Messages API
- Default model: claude-sonnet-5-5 (Netlify MODEL variable দিয়ে বদলানো যায়)
- Endpoint: /api/chat
