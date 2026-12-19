# ONLINE DOKAN Admin — GitHub Pages

এটি GitHub Pages-এর static project, Blogger theme নয়।

## Upload
1. GitHub-এ `online-dokan-admin` নামে repository খুলুন।
2. ZIP extract করে সব ফাইল repository root-এ upload করুন।
3. Settings → Pages → Deploy from a branch → `main` → `/root` → Save।

## Firebase setup
`firebase/firebase-config.js`-এ Firebase Console → Project settings → Your apps থেকে আসল `messagingSenderId` এবং `appId` বসান। বাকি দেওয়া মানও Console-এর সঙ্গে যাচাই করুন।

Firebase Authentication-এ Email/Password চালু করে Admin user তৈরি করুন। তার UID নিয়ে Firestore-এ `admins` collection-এর document ID হিসেবে UID দিন; fields: `role` string `admin`, `active` boolean `true`।

## Assumed Firestore collections
`products`, `orders`, `users`, `admins`. Product fields: name, price, category, stock, image, description. Order fields: customerName/name/email, total/totalAmount, status. User fields: name/displayName, email, phone.

আপনার বর্তমান User Panel-এর schema না দেখে একই ডেটা structure নিশ্চিত করা যায় না। Collection বা field ভিন্ন হলে `script.js`-এ মান মিলিয়ে নিন।

`firestore.rules.example` একটি নিরাপত্তা নমুনা। পুরোনো rules অন্ধভাবে replace করবেন না; User Panel-এর প্রয়োজনীয় permissions রেখে merge/test করুন. 