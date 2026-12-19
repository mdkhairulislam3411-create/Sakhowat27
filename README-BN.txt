ONLINE DOKAN ADMIN PANEL
========================

ফাইল:
- index.html       : Admin UI
- style.css        : ডিজাইন
- app.js           : Firebase Auth + Firestore logic
- firebase-config.js : Firebase config
- firestore.rules.example : উদাহরণ Security Rules

১) firebase-config.js খুলে Firebase Console > Project settings > Your apps থেকে
   আসল messagingSenderId এবং appId বসান। আগের config-এর বাকি মানও যাচাই করুন।

২) Firebase Console > Authentication > Sign-in method থেকে Email/Password চালু করুন।
   Authentication > Users থেকে Admin email/password account তৈরি করুন।

৩) তৈরি হওয়া Admin account-এর UID কপি করুন। Firestore-এ admins নামে collection তৈরি করে
   document ID হিসেবে ওই UID দিন। Document fields:
   role: "admin" (string)
   active: true (boolean)

৪) Firestore-এ আপনার User Panel-এর সঙ্গে একই collection ব্যবহার করতে হবে।
   এই starter panel ধরে নিচ্ছে:
   products, orders, users, admins
   Product fields: name, price, category, stock, image, description
   Order fields: customerName/name/email, total/totalAmount, status
   Customer fields: name/displayName, email, phone

৫) firestore.rules.example কেবল নমুনা। আপনার বর্তমান User Panel-এর create/read rules
   আলাদা হতে পারে। পুরো rules ফাইল অন্ধভাবে replace করবেন না। User Panel-এর নিয়মের সঙ্গে
   merge করে পরীক্ষা করুন, বিশেষ করে order create ও user profile update।

৬) ফাইলগুলো Cloudflare Pages-এর একটি নতুন project-এ upload/deploy করুন।
   Module import চালাতে HTTPS hosting প্রয়োজন; file:// দিয়ে সরাসরি খুলবেন না।

গুরুত্বপূর্ণ:
- Firebase Web API key browser-এ দেখা যায়; এটি স্বাভাবিক। নিরাপত্তা আসে Authentication
  ও Firestore Security Rules থেকে।
- Admin UID-কে কখনো client-side code-এ hardcode করবেন না।
- User Panel-এর collection/field names ভিন্ন হলে app.js-এ সেগুলো মিলিয়ে নিতে হবে।
