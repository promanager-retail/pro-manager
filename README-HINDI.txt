PRO MANAGER v4.3.2.1 — UPDATE PACKAGE

इस पैकेज में:
1) index.html — v4.3.2.1 सुधारा हुआ ऐप
2) firebase-config.js — मौजूदा Firebase Web App config

महत्वपूर्ण:
- आपके GitHub repository की मौजूदा firestore.rules को न बदलें। वह signed-in और active store members को ही cloud access देती है।
- manifest.webmanifest, sw.js और icon.svg जैसी मौजूदा फाइलें भी जस की तस रखें।
- यह अपडेट पुराने app data को delete/reset नहीं करता। Cloud state document वही रहता है: stores/pro-manager-main/app/state
- Firebase Cloud Sign-In के लिए Authentication में Email/Password account और Firestore में उसी UID का member document जरूरी है:
  stores/pro-manager-main/members/{Firebase Auth UID}
  Fields: role (Admin/Manager/TL/Staff), active=true, employeeId
- Admin/Manager membership का employeeId अगर staff list में न मिले तो app active Manager profile से dashboard खोलेगा। Staff/TL के लिए employeeId को staff ID से match होना चाहिए।
- Cloud sign-in के बाद app अपने-आप dashboard खोलेगा। बिना Firebase sign-in के local login local-only रहेगा; cloud sync नहीं होगा।

Firebase security note:
- Firestore access अब authenticated active store membership check के बाद ही शुरू होता है।
- मौजूदा single-document architecture में active members shared state document को read/write कर सकते हैं।
- Legacy staff passwords अभी पुराने data structure में मौजूद हैं; इस build को पूरी तरह audited production-grade authentication न मानें। अगला security phase सभी staff logins को individual Firebase Auth accounts में migrate करना होगा।
