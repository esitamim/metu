SHUVO DIAMOND TOPUP — FULL FEATURE PACKAGE

ফাইল:
- FFX.html: মূল ওয়েবসাইট
- server.js: Node.js backend/API
- admin.html: আগের সাইট/অর্ডার অ্যাডমিন
- admin-tools.html: Customer, Wallet, Coupon, Support, Notice ম্যানেজমেন্ট
- customer.html: Customer account portal
- track.html: অর্ডার ট্র্যাকিং
- orders.html: অর্ডার ড্যাশবোর্ড

মূল ফিচার:
1. Free Fire পণ্য/প্যাকেজ অর্ডার ও Manual bKash/Nagad পেমেন্ট
2. Rocket Coming Soon
3. Transaction ID duplicate check, Order ID ও Order Tracking
4. Admin login, order status update, order search/export
5. Customer registration/login (scrypt password hash + signed token)
6. Customer profile, account order list, wallet ledger
7. Manual wallet deposit request; Admin approval হলে wallet balance credit
8. Support ticket create/list; Admin status management
9. Coupon create/list এবং coupon validation API
10. Customer notice publishing/list
11. Admin overview/customer list

DEPLOY:
- Node.js 16+ (Node 18/20 LTS সুপারিশ)
- npm start
- Environment variables: FFX_PASS = শক্তিশালী আলাদা admin password
- DATA_DIR = persistent disk path (অত্যাবশ্যক, না হলে redeploy/restart-এ JSON data হারাতে পারে)
- HTTPS ব্যবহার করুন। Admin password, customer token বা API secret কারও সাথে শেয়ার করবেন না।
- /admin এ Admin login করুন; একই ব্রাউজারে /admin-tools.html খুলুন।
- Customer portal: /customer.html

PAYMENT / DELIVERY IMPORTANT:
- bKash 01888181320 এবং Nagad 01319274693 কেবল Manual Send Money নম্বর। Admin নিজে TrxID ও টাকা যাচাই করবেন।
- Wallet deposit approve করলে customer wallet ledger-এ credit হয়।
- Coupon validation endpoint: POST /api/coupon/validate {"code":"...","amount":100}; বর্তমান মূল checkout flow-তে coupon auto-apply এখনও যুক্ত নয়। Coupon ব্যবহার সীমা validation-এ পরীক্ষা হয়, কিন্তু successful checkout-এ use count increment/atomic reservation এখনো সংযুক্ত নয়।
- Customer checkout account linking এখনও মূল checkout-এ সম্পূর্ণ সংযুক্ত নয়; customer portal-এর account order list-এ শুধু account-linked orders আসবে। বিদ্যমান guest checkout/track flow আগের মতো কাজ করে।
- Support ticket-এ customer message ও admin status update আছে; live chat/email/SMS notification নেই।
- OTP/Google login, bKash/Nagad merchant API auto payment, automatic Free Fire UID delivery/provider integration নেই। এসব চালাতে official provider credentials/API access এবং আলাদা integration প্রয়োজন।
- Wallet ব্যবহার করে order checkout/automatic wallet deduction এখনও নেই; wallet balance শুধু deposit ledger-এ দেখায়।
- JSON storage ছোট/মাঝারি সাইটের প্রাথমিক ব্যবহারের জন্য; বড়/production scale-এ managed database, backups, monitoring, CSRF/rate-limit hardening এবং audit review সুপারিশ।

SECURITY:
- Password plaintext-এ সংরক্ষণ করা হয় না; scrypt hash + random salt ব্যবহৃত।
- Customer API token signed ও মেয়াদযুক্ত; browser localStorage-এ থাকে। Shared/public device-এ logout করুন।
- DATA_DIR অবশ্যই persistent এবং web থেকে inaccessible রাখুন।
- Manual payment যাচাই ছাড়া order Completed বা wallet deposit approved করবেন না।
