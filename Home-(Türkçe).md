# career-ops-ui

<p align="center"><img src="https://raw.githubusercontent.com/Fighter90/career-ops-ui/main/images/providers.png" alt="18 LLM providers — real brand logos" width="760"></p>

**Yapay zekâ destekli iş arama hattı [career-ops](https://github.com/Fighter90/career-ops) için temiz, dokümantasyon tarzında bir web arayüzü.** Tek bir tarayıcı sekmesinden her ilanı arayın, değerlendirin, derinlemesine araştırın, başvurun ve takip edin.

> Güncel sürüm: **v1.271.15** · Node ≥ 18 · Express 4 + saf JS SPA · 140 tarayıcı adaptörü · 40 rota modülü · 19 arayüz dili · 8450 birim testi.
>
> _Resmî olmayan arayüz — career-ops / santifer ile bağlantılı değildir ve onlar tarafından onaylanmamıştır._

## Nedir

`career-ops-ui`, [`Fighter90/career-ops`](https://github.com/Fighter90/career-ops) CLI iş arama sisteminin üzerine CRM tarzı bir tarayıcı yüzeyi ekleyen bir **tek sayfa uygulamasıdır (Express + saf JavaScript)**. career-ops'un yerini almaz — bir career-ops projesinin **içinde** `career-ops/web-ui/` olarak çalışır ve aynı dosyaları (`cv.md`, `config/profile.yml`, `data/applications.md`, `reports/`, `portals.yml`, …) üst klasör (`../`) üzerinden okur/yazar.

Slash komut modları ve form doldurma CLI'da kalır; SPA aynı verilerin üzerinde görsel bir kontrol paneli sunar. Bulut hesabı yok, telemetri yok, otomatik gönderim yok.

## Temel yetenekler

- **Sıfır token ile portal taraması** — kendi kendine kaydolan 123 adaptör (118 EN + 5 RU) herkese açık iş ilanı API'lerini doğrudan çağırır; LLM maliyeti yoktur.
- **İlan değerlendirme ve raporlar** — beş boyut ve bütünsel bir genel puan içeren 0.0–5.0 değerlendirme ölçütü, derinlemesine şirket araştırması, PDF/DOCX özgeçmiş üretimi.
- **Başvuru takipçisi** — kurallı `Hired` durumu ve «işi kaptın» afişiyle eksiksiz huni.
- **CV Studio** — kendi sesinizle yeniden yazım, ilana özel CV + ön yazı, özgeçmiş tanılama, tarayıcı içinde kişisel veri maskeleme.
- **Mülakat araç seti** — hazırlık brifingleri, canlı deneme mülakatı, two-pager, networking planı, kariyer planı, kariyer yönelimi.
- **İstatistikler** — beş sekme: yapay zekâ pazar raporu, kendi hattınızın analizi, hedef rol eğilimi, ret kalıpları ve üst projeden aktarılan Lifetime özeti.
- **Temellendirilmiş yapay zekâ yardımı** — yalnızca yerleşik yardım kılavuzundan yanıt veren «Dokümana sor» asistanı ve yapay zekâ kullanım-maliyet göstergesi.
- **Önce güvenlik** — katı CSP (satır içi betik yok), SSRF koruması, tek sınırlı XSS temizleyicileri ve üst projeye karşı katı salt-okunur sözleşme.

## Dokümantasyon haritası

> **Not:** ayrıntılı başvuru sayfaları **yalnızca İngilizce** olarak tutulur.

| Sayfa | İçerik |
|---|---|
| [Getting-Started](Getting-Started) | Gereksinimler, kurulum, başlatma, üst projenin nasıl bulunduğu. |
| [Architecture](Architecture) | Express orkestratörü + 39 rota modülü, SPA, iki tarayıcı kayıt defteri, veri akışları. |
| [Features](Features) | Her `#/` görünümü ve onu destekleyen API rotaları. |
| [API-Reference](API-Reference) | Modüle göre gruplanmış REST + SSE yüzeyi. |
| [Scanner-Providers](Scanner-Providers) | 118 EN adaptörü + 5 RU kaynağı, yeni adaptör ekleme. |
| [Security](Security) | CSP, SSRF koruması, XSS sınırları, hız sınırlama. |
| [Testing-and-QA](Testing-and-QA) | Test piramidi, CI kapıları, QA metodolojisi. |
| [Localization](Localization) | 18 dil, sözlük dosyaları, RTL, yardım eşitliği. |
| [Release-Process](Release-Process) | Sürüm yükseltme, ×18 eşitlik, etiket → sürüm → yayınlama. |
| [Troubleshooting-FAQ](Troubleshooting-FAQ) | Sık karşılaşılan sorunlar ve zor kazanılmış dersler. |

## Bağlantılar

- **Depo:** https://github.com/Fighter90/career-ops-ui
- **Üst proje:** https://github.com/Fighter90/career-ops · dokümantasyon: https://career-ops.org/docs
- **Sürümler:** https://github.com/Fighter90/career-ops-ui/releases

## Diller

[English](Home) · [Español](Home-(Español)) · [Português (Brasil)](Home-(Português-Brasil)) · [한국어](Home-(한국어)) · [日本語](Home-(日本語)) · [Русский](Home-(Русский)) · [简体中文](Home-(简体中文)) · [繁體中文](Home-(繁體中文)) · [Français](Home-(Français)) · [Polski](Home-(Polski)) · [Українська](Home-(Українська)) · [Dansk](Home-(Dansk)) · [العربية](Home-(العربية)) · [Deutsch](Home-(Deutsch)) · [Italiano](Home-(Italiano))
