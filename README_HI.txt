ADVOCATE DIARY — CASE ZERO DISPLAY FIX

इस पैच में तीनों मूल HTML फाइलों में ग्रुप डेटा के अस्थायी खाली सर्वर जवाब से पुराने केस मिटने/छिपने की समस्या को रोका गया है।

मुख्य सुधार:
1. userData manifest में n=0 या chunks अस्थायी रूप से खाली आने पर पहले से प्राप्त non-empty केस सूची को खाली सूची से replace नहीं किया जाएगा।
2. सफल non-empty group data को localStorage में प्रति account सुरक्षित रखा जाएगा और अस्थायी empty response पर वही fallback मिलेगा।
3. autoSources अब सीधे OV.srcs को overwrite नहीं करेगा; वह ovSet guard का उपयोग करेगा। इससे teams listener द्वारा आए team source को userData की खाली/पुरानी copy overwrite नहीं कर सकेगी।
4. Filter, multi-select और group loader paths भी उसी guarded setter का उपयोग करते हैं।
5. IndexedDB cache restore किसी मौजूदा खाली source को cached non-empty group data से ठीक कर सकता है।

फाइलें:
- master.html = master(5).html से
- admin.html = admin(2).html से
- user.html = user(4).html से

जाँच:
तीनों HTML में सभी 125 inline JavaScript blocks की Node syntax check पास हुई। यह syntax validation है; आपके Firebase project पर live runtime test नहीं है।

लगाने का तरीका:
GitHub में संबंधित तीन पुरानी HTML फाइलों को इनसे replace करें। यदि आपके repo में अलग filenames हैं, तो उन्हीं existing filenames को बनाए रखें ताकि URL न बदले। इस zero-display patch के लिए Firestore Rules बदलना आवश्यक नहीं है।

महत्वपूर्ण:
यह पैच transient empty/partial data response पर पहले से प्राप्त group cases को सुरक्षित रखता है। वास्तविक deletion के लिए ऐप के मौजूदा delete controls का उपयोग करें। तस्वीरों में दिखा permission-denied write error अलग समस्या है; यह पैच उसे ठीक करने का दावा नहीं करता।
