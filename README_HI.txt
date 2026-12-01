ADVOCATE DIARY — CASE ZERO DISPLAY FIX v2

इस v2 पैच में तीनों मूल HTML फाइलों में Master/Admin द्वारा देखी जाने वाली दूसरी टीमों के snapshot handling को सुधारा गया है।

पहले वाले पैच में userData manifest/chunks से आने वाले खाली डेटा को रोकने का सुधार था, लेकिन teams/{gid}/cases के live listener में Firestore के cache snapshot से किसी owner की पहले से दिखाई दे रही केस सूची हट सकती थी।

v2 सुधार:
1. txApplyTeam अब Firestore cache snapshot को अधूरा मानकर पहले से प्राप्त team case documents को सुरक्षित रखता है।
2. टीम का snapshot खाली आने पर पिछली non-empty सूची अस्थायी रूप से नहीं हटती।
3. server snapshot में मौजूद del:true tombstones का सम्मान किया जाता है; वास्तविक soft-delete केस फिर भी हटे हुए रहेंगे।
4. तीनों HTML में एक जैसा सुधार लागू है।

जाँच:
- Master/Admin/User प्रत्येक HTML में 121 inline JavaScript blocks की Node syntax check पास हुई।
- Firebase project पर live test या deployed app test नहीं हुआ है। इसलिए इसे अभी live में निश्चित रूप से ठीक हुआ कहना सही नहीं होगा।

लगाने का तरीका:
GitHub में तीनों मौजूदा HTML फाइलों को संबंधित नई फाइलों से बदलें। Repository में पुराने filenames वही रखें, ताकि URL न बदले।

ध्यान दें:
यह पैच खाली/cache snapshot से पुरानी टीम केस सूची गायब होने के जोखिम को ठीक करता है। Firestore permission-denied write error अलग है और इस पैच से ठीक नहीं होगा। पुराने डेटा या Firestore collections को delete न करें।
