========================================================================
NIKAL SOFTWARE _ SUDARSHAN ATOLE — GOOGLE PLAY STORE BUILD GUIDE
========================================================================

या ZIP पॅकेजमध्ये तुमच्या संपूर्ण शालेय निकाल सॉफ्टवेअरचा Android प्रोजेक्ट तयार आहे:
1. www/index.html         -> तुमचे संपूर्ण निकाल सॉफ्टवेअर (इयत्ता १ ली ते १२ वी)
2. package.json           -> Capacitor Android बिल्ड सेटअप
3. capacitor.config.json  -> App ID: com.sudarshanatole.nikalsoftware
4. privacy-policy.html    -> Play Store साठी अनिवार्य Privacy Policy पेज
5. .github/workflows/build-aab.yml -> GitHub वरून ऑटोमॅटिक APK व .aab बनवणारी स्क्रिप्ट

------------------------------------------------------------------------
पुढील सोप्या पायऱ्या:
------------------------------------------------------------------------
पायरी १ (मोफत GitHub वरून ऑटोमॅटिक .aab व .apk बनवणे - संगणकावर Android Studio न टाकता):
1. https://github.com वर जाऊन मोफत खाते उघडा (Sign Up).
2. 'New Repository' वर क्लिक करा, नाव द्या 'nikal-software' आणि 'Create repository' दाबा.
3. या ZIP मधील सर्व फाईल्स व फोल्डर्स Extract करून त्या Repository मध्ये Upload करा (Commit changes).
4. वरच्या 'Actions' टॅबमध्ये जा -> 3 ते 4 मिनिटांत हिरवी टिक (✓) दिसेल.
5. त्यावर क्लिक केल्यास खाली 'NIKAL-SOFTWARE-Debug-APK' आणि 'NIKAL-SOFTWARE-PlayStore-AAB' डाउनलोड करण्यासाठी तयार मिळतील!

पायरी २ (Windows लॅपटॉपवर Android Studio द्वारे Signed .aab बनवणे):
1. लॅपटॉपवर Node.js आणि Android Studio इन्स्टॉल करा.
2. हा फोल्डर Extract करून त्यात Command Prompt उघडा आणि खालील दोन कमांड चालवा:
   npm install
   npx cap add android
3. त्यानंतर Android Studio मध्ये 'android' फोल्डर उघडा -> Build -> Generate Signed Bundle / APK -> Android App Bundle (.aab) निवडा, नवीन Keystore पासवर्ड तयार करा आणि Signed .aab फाईल मिळवा.

पायरी ३ (Google Play Console वर अपलोड करणे):
1. https://play.google.com/console वर $25 (एकदाच) भरून खाते उघडा.
2. 'privacy-policy.html' ही फाईल GitHub Pages किंवा Google Sites वर टाकून तिची लिंक Play Console मध्ये द्या.
3. किमान १२ सहकारी शिक्षकांना १४ दिवस Closed Testing लिंकवरून ॲप वापरायला सांगा आणि त्यानंतर Production ला सबमिट करा.
========================================================================
