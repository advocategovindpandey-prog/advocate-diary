ADVOCATE DIARY — CASE COUNT / FIRESTORE RULES FIX

ZIP में शामिल:
- master.html
- admin.html
- user.html
- firestore.rules (पूरा Rules)
- firestore_rules_copy.html (Rules कॉपी करने का बटन)
- firestore_rules_copy.txt

मुख्य सुधार:
1. Admin/Master के case count को पुराने userData/{uid}.caseCount के बजाय teams/{gid}/cases के वास्तविक documents से गिना जाता है। deleted/merged records नहीं गिने जाते। पुराना userData count केवल legacy fallback है।
2. Sync जाँच अब meta/syncping पर गलत write नहीं करती। यह __diag__ temporary case बनाती है, उसी पर version 2 update जाँचती है और फिर उसे delete करती है। Rules में केवल अपने diagnostic case को सामान्य member delete कर सकता है; असली case delete अभी भी Admin/Master head तक सीमित है।
3. Master conflict inbox अब सभी Admin groups के open conflicts subscribe करता है। Admin केवल अपना group देखता है। Master द्वारा “इस कॉपी को रखें” चुनने पर वास्तविक case में अगला version लिखकर conflict resolved होता है और group listeners को update मिलता है।
4. Master और Admin account status active होने पर expiry से बंद नहीं होंगे। Regular User के लिए expiresAt आवश्यक और भविष्य का होना चाहिए।
5. एक Admin group में shared (sh=true) cases group members को पढ़ने और versioned update करने योग्य हैं। User का perms.edit=false होने पर user edit रोक दिया जाएगा।

INSTALL:
1. पहले मौजूदा GitHub repository और Firebase Firestore का JSON backup रखें।
2. ZIP खोलें। अपनी repository में पुराने master.html, admin.html, user.html को इन तीन फाइलों से replace करें। अगर आपके project में index.html user app का entry point है, तो user.html की जगह index.html नाम रखें (या index.html में user.html का content रखें)।
3. Firebase Console → Firestore Database → Rules में firestore.rules का पूरा code paste करें और Publish दबाएँ। सिर्फ GitHub पर rules file डालने से Firebase Rules publish नहीं होते।
4. GitHub पर तीनों HTML commit/push करें। Pages deployment पूरा होने के बाद Chrome में hard refresh करें या site data/cache clear करके दोबारा login करें।
5. App में “सिंक जाँच” खोलकर केस create/update टेस्ट देखें। टेस्ट के बाद __diag__ केस अपने-आप delete हो जाना चाहिए।

IMPORTANT:
- Rules में Master email अभी वही रखा गया है जो आपके दिए हुए Rules में था: advocategovindpandey@gmail.com. अगर Master account email अलग है, Publish से पहले इसे सही करें।
- Master/Admin expiry exemption लागू है; status फिर भी active होना चाहिए।
- Existing Firestore data delete/migrate न करें। यह package data wipe नहीं करता।
- Firestore rules publish किए बिना HTML बदलाव से permission-denied ठीक नहीं होगा।
- यदि user profile में gid/parentId गलत है या Admin profile status active नहीं है, group access अभी भी deny होगा।
