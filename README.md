# Daily Workspace · GitHub + Blogger

Developed by **Md. Mahidur Rahman**

## ফাইলগুলো

- **daily-workspace-blogger-theme.xml** — Blogger-এর সম্পূর্ণ থিম। এই ফাইল Blogger-এ ব্যবহার করবেন।
- **index.html** — একই অ্যাপের standalone HTML; GitHub Pages বা অন্য static hosting-এ চালানো যায়।
- **.nojekyll** — GitHub Pages-এর জন্য।

## GitHub-এ কোড রাখা

1. GitHub-এ নতুন repository তৈরি করুন, যেমন daily-workspace।
2. repository-তে **Add file → Upload files** খুলুন।
3. এই ফোল্ডারের ফাইলগুলো আপলোড করে **Commit changes** করুন। ZIP ফাইলটি সরাসরি repository-তে আপলোড না করে আগে extract করুন।
4. পরে theme XML ডাউনলোড করতে ফাইলটি খুলে **Download raw file** ব্যবহার করুন। GitHub-এর file-view ওয়েবপেইজটি XML থিম ফাইল নয়।

## Blogger-এর পুরো থিম হিসেবে ব্যবহার

1. Blogger খুলে সঠিক blog নির্বাচন করুন।
2. **Theme** থেকে বর্তমান থিমের backup নিন। এই থিমে পুরো blog-জুড়ে Workspace অ্যাপ দেখাবে; সাধারণ পোস্টের তালিকার বদলে এই অ্যাপের UI থাকবে।
3. **Theme → My theme-এর পাশের menu → Restore → Upload** থেকে daily-workspace-blogger-theme.xml নির্বাচন করুন।
4. Restore/Upload না পেলে: **Theme → menu → Edit HTML** খুলে XML ফাইলের সম্পূর্ণ লেখা বসিয়ে **Save** করুন।
5. blog-এর URL খুলে Home, sidebar, website links, profile এবং split panels যাচাই করুন।
6. যদি Blogger আলাদা পুরোনো mobile theme দেখায়, Theme-এর mobile settings-এ desktop/custom theme ব্যবহার করুন।

GitHub-এ XML রাখার পরও Blogger-এ থিমটি একবার আপলোড করতে হবে। GitHub-এর ফাইল বদলালেই Blogger-এর থিম নিজে থেকে আপডেট হবে না; নতুন XML আবার আপলোড করবেন। GitHub Pages চালু করা Blogger থিম ব্যবহারের জন্য প্রয়োজন নেই।

## চাইলে GitHub Pages-এও চালান

repository-এর **Settings → Pages → Build and deployment → Deploy from a branch** নির্বাচন করুন। **main** branch এবং **/(root)** folder দিয়ে Save করুন। index.html repository-এর root-এ রাখতে হবে। প্রকাশিত URL GitHub-এর Pages settings-এ পাওয়া যাবে।

## ব্যবহার ও ডেটা

- প্রতিবার ঢুকলে Home খুলবে।
- নাম, ছবি, ক্যাটাগরি, website links ও নোট একই browser-এ সেভ হয়; এই অ্যাপ কোনো password সংরক্ষণ করে না।
- নতুন Blogger/GitHub ঠিকানায় আগের Sites ঠিকানার browser data স্বয়ংক্রিয়ভাবে যাবে না। আগের সাইটের **Back up links** দিয়ে links রপ্তানি করে নতুন সাইটে **Restore links** ব্যবহার করতে পারেন। নাম/ছবি/নোট নতুন ঠিকানায় আবার সেট করবেন।
- মোবাইলে সাইটে tap করুন; অন্য panel যোগ করতে **+** ব্যবহার করুন। Desktop mouse-এ drag-to-split আছে।
- কোনো বাইরের সাইট embedded access বা embedded login আটকালে সেই সাইট আলাদা tab-এ খুলতে হতে পারে।

## যাচাইয়ের সীমা

এই প্যাকেজে XML গঠন ও JavaScript syntax পরীক্ষা করা হয়েছে। আপনার Blogger account-এ import ও প্রকাশ এখনো করা হয়নি।

## সরকারি নির্দেশনা

- Blogger theme edit: https://support.google.com/blogger/answer/176245
- Blogger section/widget tags: https://support.google.com/blogger/answer/46888
- Blogger CSS skin tags: https://support.google.com/blogger/answer/46871
- GitHub Pages source: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
