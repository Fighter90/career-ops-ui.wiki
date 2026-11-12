# career-ops-ui

<p align="center"><img src="https://raw.githubusercontent.com/Fighter90/career-ops-ui/main/images/providers.png" alt="18 LLM providers — real brand logos" width="760"></p>

**[career-ops](https://github.com/Fighter90/career-ops) AI जॉब-सर्च पाइपलाइन के लिए एक स्वच्छ, डॉक्स-शैली वाला वेब इंटरफ़ेस।** एक ही ब्राउज़र टैब से हर ऑफर को खोजें, मूल्यांकन करें, गहराई से जानें, आवेदन करें और ट्रैक करें।

> वर्तमान रिलीज़: **v1.271.14** · Node ≥ 18 · Express 4 + वैनिला-JS SPA · 140 स्कैनर एडेप्टर · 40 रूट मॉड्यूल · 19 UI भाषाएं · 8411 यूनिट टेस्ट।
>
> _अनौपचारिक UI — career-ops / santifer से संबद्ध नहीं और न ही उनके द्वारा अनुमोदित।_

## क्या है

`career-ops-ui` एक **एकल-पृष्ठ ऐप (Express + वैनिला JavaScript)** है जो [`Fighter90/career-ops`](https://github.com/Fighter90/career-ops) CLI जॉब-सर्च सिस्टम के ऊपर एक CRM-शैली की ब्राउज़र सतह जोड़ता है। यह career-ops की जगह नहीं लेता — यह career-ops प्रोजेक्ट के **अंदर** `career-ops/web-ui/` के रूप में चलता है और वही फ़ाइलें (`cv.md`, `config/profile.yml`, `data/applications.md`, `reports/`, `portals.yml`, …) पैरेंट फ़ोल्डर `../` के माध्यम से पढ़ता/लिखता है।

CLI slash-कमांड मोड और फ़ॉर्म-फ़िलिंग के लिए ज़िम्मेदार बना रहता है; SPA उसी डेटा पर एक विज़ुअल डैशबोर्ड देता है। कोई क्लाउड खाता नहीं, कोई टेलीमेट्री नहीं, कोई ऑटो-सबमिट नहीं।

## प्रमुख क्षमताएं

- **ज़ीरो-टोकन पोर्टल स्कैनिंग** — 123 स्व-पंजीकृत एडेप्टर (118 EN + 5 RU) सार्वजनिक जॉब-बोर्ड API को सीधे, बिना LLM लागत के कॉल करते हैं।
- **ऑफर मूल्यांकन और रिपोर्ट** — छह-आयामी 0.0–5.0 रूब्रिक मूल्यांकन, गहन कंपनी अनुसंधान, और जनरेट किए गए PDF/DOCX रिज़्यूमे।
- **आवेदन ट्रैकर** — कैननिकल `Hired` स्टेटस और "जॉब लैंडेड" बैनर के साथ पूरा पाइपलाइन फ़नल।
- **CV Studio** — आपकी अपनी आवाज़ में पुनर्लेखन, JD के अनुरूप CV + कवर लेटर, रिज़्यूमे डायग्नोस्टिक्स, ब्राउज़र में ही PII मास्किंग।
- **इंटरव्यू टूलकिट** — तैयारी ब्रीफ़िंग, लाइव मॉक-इंटरव्यू, टू-पेजर, नेटवर्किंग प्लानर, करियर प्लान, करियर ओरिएंटेशन।
- **आंकड़े** — पांच टैब: AI मार्केट रिपोर्ट, अपनी पाइपलाइन का विश्लेषण, टारगेट-रोल ट्रेंड, अस्वीकृति पैटर्न, और पैरेंट प्रोजेक्ट से रिले की गई Lifetime सारांश।
- **आधारभूत AI सहायता** — "Ask the docs" सहायक जो केवल इन-ऐप हेल्प गाइड से जवाब देता है, साथ ही एक AI उपयोग व लागत HUD।
- **सुरक्षा सबसे पहले** — सख़्त CSP (कोई इनलाइन स्क्रिप्ट नहीं), SSRF-सुरक्षा, सिंगल-बाउंड्री XSS सैनिटाइज़र, और पैरेंट प्रोजेक्ट के लिए सख़्त रीड-ओनली अनुबंध।

## दस्तावेज़ीकरण मानचित्र

> **नोट:** विस्तृत रेफ़रेंस पृष्ठ केवल **अंग्रेज़ी** में बनाए रखे जाते हैं।

| पृष्ठ | विवरण |
|---|---|
| [Getting-Started](Getting-Started) | आवश्यकताएं, इंस्टॉलेशन, स्टार्ट, पैरेंट प्रोजेक्ट कैसे खोजा जाता है। |
| [Architecture](Architecture) | Express ऑर्केस्ट्रेटर + 39 रूट मॉड्यूल, SPA, दोनों स्कैनर रजिस्ट्रियां, डेटा फ़्लो। |
| [Features](Features) | हर `#/` व्यू और उसके पीछे के API रूट। |
| [API-Reference](API-Reference) | मॉड्यूल के अनुसार समूहित REST + SSE सतह। |
| [Scanner-Providers](Scanner-Providers) | 118 EN एडेप्टर + 5 RU स्रोत, नया कैसे जोड़ें। |
| [Security](Security) | CSP, SSRF सुरक्षा, XSS सीमाएं, रेट लिमिटिंग। |
| [Testing-and-QA](Testing-and-QA) | टेस्ट पिरामिड, CI गेट्स, QA मेथोडोलॉजी। |
| [Localization](Localization) | 18 भाषाएं, डिक्शनरी फ़ाइलें, RTL, हेल्प पैरिटी। |
| [Release-Process](Release-Process) | वर्ज़न बंप, ×18 पैरिटी, टैग → रिलीज़ → पब्लिश। |
| [Troubleshooting-FAQ](Troubleshooting-FAQ) | सामान्य समस्याएं और कठिन अनुभव से सीखे गए सबक। |

## लिंक

- **रिपॉज़िटरी:** https://github.com/Fighter90/career-ops-ui
- **पैरेंट प्रोजेक्ट:** https://github.com/Fighter90/career-ops · दस्तावेज़ीकरण: https://career-ops.org/docs
- **रिलीज़:** https://github.com/Fighter90/career-ops-ui/releases

## भाषाएं

[English](Home) · [Español](Home-(Español)) · [Português (Brasil)](Home-(Português-Brasil)) · [한국어](Home-(한국어)) · [日本語](Home-(日本語)) · [Русский](Home-(Русский)) · [简体中文](Home-(简体中文)) · [繁體中文](Home-(繁體中文)) · [Français](Home-(Français)) · [Polski](Home-(Polski)) · [Українська](Home-(Українська)) · [Dansk](Home-(Dansk)) · [العربية](Home-(العربية)) · [Deutsch](Home-(Deutsch)) · [Italiano](Home-(Italiano)) · [Türkçe](Home-(Türkçe))
