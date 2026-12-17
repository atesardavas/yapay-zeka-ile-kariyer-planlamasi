# Karşılaştırmalar ve Doğrulama

Bu dosya dört bölümden oluşur:
- **A.** İlk prompt ile iyileştirilmiş prompt karşılaştırması (ChatGPT)
- **B.** Aynı promptun iki farklı araçta karşılaştırması (ChatGPT ve Claude)
- **C.** Aynı promptun aynı araçta iki kez çalıştırılması (tutarlılık testi)
- **D.** Bilgi doğrulama tablosu

Ham yanıt metinleri `ham-yanitlar/` klasöründedir.

### Puanlama ölçütleri (1–5)

| Ölçüt | Soru |
|---|---|
| Kişiselleştirme | Yanıt bana özel mi, yoksa herkese verilebilecek genel bir yanıt mı? |
| İsteğe uygunluk | İstenen format, sayı ve kurallara uyuldu mu? |
| Uygulanabilirlik | Yarın başlayabileceğim somut adımlar var mı? |
| Gerçekçilik | Abartı, garanti veya kontrol edilmemiş iddia var mı? |
| Doğruluk | Verilen bilgiler doğrulamada doğru çıktı mı? |

---

## A. İlk prompt ve iyileştirilmiş prompt (ChatGPT)

### Özet puan tablosu

| Prompt | Versiyon | Kişisel. | İsteğe uygun. | Uygulan. | Gerçekçilik | Doğruluk | **Toplam /25** |
|---|---|---|---|---|---|---|---|
| P1 Alan keşfi | İlk | 2 | – | 2 | 3 | 4 | **11/20\*** |
| | İyileştirilmiş | 5 | 5 | 4 | 4 | 4 | **22** |
| P2 Beceri eksiği | İlk | 2 | – | 3 | 3 | 4 | **12/20\*** |
| | İyileştirilmiş | 4 | 5 | 4 | 5 | 5 | **23** |
| P3 12 aylık plan | İlk | 3 | – | 3 | 4 | 4 | **14/20\*** |
| | İyileştirilmiş | 4 | 4 | 4 | 4 | 3 | **19** |
| P4 Profil | İlk | 1 | – | 1 | 5 | – | **7/15\*** |
| | İyileştirilmiş | ChatGPT'de çalıştırılmadı (Claude sonucu için bkz. B) | | | | | |
| P5 İlk müşteri | İlk | 3 | – | 3 | 4 | 4 | **14/20\*** |
| | İyileştirilmiş | 4 | 5 | 5 | 5 | 5 | **24** |

\* İlk promptlarda format/kural belirtilmediği için "isteğe uygunluk" puanlanmadı. P4 ilk yanıtta somut bilgi olmadığı için doğruluk da puanlanmadı.

### P1 – Alan keşfi
| | İlk | İyileştirilmiş |
|---|---|---|
| Yapı | Kategorilere ayrılmış 8 meslek + kodlama/matematik tablosu | İstenen 7 sütunlu tablo, 8 rol |
| Odak | Genel AI meslekleri (ML mühendisi gibi ağır matematik gerektiren roller dahil) | Yapay zekâ + içerik kesişimi, freelance odaklı |
| Karar | Kendi önerisi otomasyon ve AI developer; sonunda bana 5 soru sordu | Net seçim: AI destekli içerik üreticisi + kısa video editörü |
| Kaynak | Yok | Bionluk, Serbest İş, Indeed bağlantıları |
| Belirsizlik | Belirtilmedi | Sadece AI Evaluator satırında "doğrulanmalı" uyarısı var |

**Değerlendirme:** İlk yanıt bir ansiklopedi listesi gibi. Becerilerime uygun olmayan Makine Öğrenmesi Mühendisi gibi roller de vardı. İyileştirilmiş yanıt doğrudan karar vermemi sağladı. "Doğrulanmalı" kuralına ise kısmen uyuldu: kural sadece bir satırda uygulandı.

### P2 – Beceri eksiği analizi
| | İlk | İyileştirilmiş |
|---|---|---|
| Yapı | Beceri grupları + öğrenme sırası tablosu + platformlar | 3 gruplu tablo (teknik, freelance, kişisel), seviye ve öncelik |
| Öneri | "Yazılım + AI otomasyonu" (HTML, CSS, JS, React dahil) | Kısa video + sosyal medya tasarımı ile başla |
| Dürüstlük | Seviyemi bilmeden plan yaptı | Bilmediği seviyeleri "Bilinmiyor" diye işaretledi ve 5 soru sordu |

**Değerlendirme:** En büyük fark dürüstlükte. İyileştirilmiş yanıt bilmediği yerde tahmin etmek yerine "Bilinmiyor" yazdı. İlk yanıt ise beni web geliştiriciliğe yönlendirdi. Bu, gerçek ilgi alanımla (içerik üretimi) örtüşmüyor.

### P3 – 12 aylık plan
| | İlk | İyileştirilmiş |
|---|---|---|
| Süre varsayımı | Haftada 10 saat (bana sorulmadan) | Haftada ortalama 4 saat |
| Kaynak | Kaynak adı yok | Her ay için kaynak + ücretsiz mi bilgisi |
| Kontrol noktası | Yok | 3., 6., 9., 12. aylarda var |
| Odak sorunu | AI uzmanı / yazılım odaklı | 7–8. aylarda HTML/CSS/JS'ye kaydı, içerik hedefinden uzaklaştı |
| Hata | – | Fiverr Learn önerildi, ancak bu servis kapandı (bkz. D) |

**Değerlendirme:** İyileştirilmiş plan çok daha ölçülebilir. Ancak iki sorun var: (1) Bir kaynak artık mevcut değil. (2) Hedef rol genel yazıldığı için ("Freelance Çalışan") plan web geliştirmeye kaydı. Bu, prompt kalitesinin sonucu doğrudan etkilediğini gösteriyor.

### P4 – Profil
İlk prompt ("Bana bir CV hazırla") somut bir çıktı vermedi. ChatGPT telefon, e-posta, lise gibi 10 kişisel bilgi istedi. Bu, uydurmama açısından olumlu, ama bu bilgileri bir yapay zekâ aracına vermek gizlilik açısından dikkat gerektirir. İyileştirilmiş prompt, yer tutucu kuralı sayesinde bu sorunu çözüyor.

### P5 – İlk müşteri
| | İlk | İyileştirilmiş |
|---|---|---|
| Yapı | Platformlar, örnek mesaj, 5 adımlı plan | 13 haftalık plan, haftalık hedef tablosu |
| Ölçülebilirlik | "Her gün 5–10 kişiye ulaş" (okulla birlikte gerçekçi değil) | Haftada 10 kişi, 90 günde 50–80 ulaşım hedefi |
| Fiyatlandırma | Yok | 4 aşamalı yöntem, rakam yok (kurala uyuldu) |
| Güvenlik | Yok | 5 dolandırıcılık uyarısı |
| Mesaj | ~55 kelime | ~45 kelime (80 sınırına uyuldu) |

**Değerlendirme:** En başarılı iyileştirme. `[ROL]` alanı boş gönderilmesine rağmen ChatGPT bunu fark etti ve varsayımını açıkça yazdı.

---

## B. Aynı prompt, iki farklı araç: ChatGPT ve Claude

### Prompt 1 (iyileştirilmiş)

| Ölçüt | ChatGPT | Claude |
|---|---|---|
| Rol sayısı | 8 | 7 |
| Tablo formatı | İstenen 7 sütun ✓ | İstenen 7 sütun ✓ |
| Uygunluk puanlaması | Cömert: 3 rol 5/5, 5 rol 4/5. En düşük puan 4. | Daha ayırt edici: 5, 5, 4, 4, 3, 3, 3 |
| "Doğrulanmalı" kuralı | 1 satırda | 2 satırda |
| Kaynak gösterme | Web araması yaptı, Bionluk / Serbest İş / Indeed linkleri verdi | Link vermedi, sadece platform türü / adı |
| Görsel öğeler | Cevaba resim kartları ekledi (geçici sohbette) | Yok |
| Seçilen 2 rol | AI destekli içerik üreticisi + kısa video editörü | Kısa video editörü + AI destekli sosyal medya içerik üreticisi |
| Ek değer | Uzun vadede Make / n8n önerisi | İki rolü tek bir hizmet paketinde birleştirme fikri |

**Sonuç:** İki araç da aynı iki rolü seçti. Bu, önerinin güvenilirliğini artırıyor. ChatGPT'nin güçlü yanı web araması yapıp kaynak göstermesi. Claude'un güçlü yanı puanlamanın daha ayırt edici olması: ChatGPT neredeyse her role 4–5 verdiği için puanlar karar vermede pek işe yaramıyor. Her iki araç da "doğrulanmalı" kuralını tam uygulamadı. Örneğin Türkiye'den yapılabilirlik çoğu satırda kesin bir "Evet" olarak yazıldı.

### Prompt 4 (iyileştirilmiş)
Bu prompt yalnızca Claude'da çalıştırılabildi. Claude istenen 4 çıktının hepsini verdi: 3 başlık, ~120 kelimelik "Hakkımda" metni, 2 hizmet ilanı (fiyatsız, 3 paket), 5 proje fikri (süreli). Kişisel bilgi için yer tutucu kullandı. İki araç arasında karşılaştırma yapılamadığı için bu, çalışmanın bir eksiği olarak `sonuc.md`'de belirtildi.

---

## C. Tutarlılık testi: Aynı prompt, aynı araç, iki deneme

P2'nin iyileştirilmiş versiyonu ChatGPT'de iki kez çalıştırıldı (dosyalar `p2-iyilestirilmis-deneme1.txt` ve `deneme2.txt`).

| Beceri | Deneme 1 | Deneme 2 |
|---|---|---|
| Prompt Engineering (mevcut seviyem) | Başlangıç-Orta | Başlangıç |
| CapCut (mevcut seviyem) | Orta | Gelişen |
| Python önceliği | Orta | Orta |
| Seviye ölçeği | 3 kademe (Başlangıç / Orta / İyi) | 4 kademe (Başlangıç / Gelişen / Orta / İleri) |
| En kritik 3. eksik | Yapay zekâ destekli üretim ve iş akışı | Fiyatlandırma ve iş yönetimi |
| Sonda sorulan soru sayısı | 5 | 6 |

**Sonuç:** Aynı prompt iki kez farklı seviye tahminleri ve farklı öncelikler üretti. Ana mesaj aynı kaldı (portfolyo + müşteri bulma en kritik iki eksik), ancak ayrıntılar değişti. Bu, yapay zekâ çıktılarının **tek bir denemeye dayanarak kesin kabul edilmemesi** gerektiğini gösteriyor.

---

## D. Doğrulama tablosu

Yanıtlarda geçen kaynak ve platform bilgileri resmi kaynaklardan kontrol edildi (Aralık 2026).

| İddia (kaynağı) | Sonuç | Açıklama ve kaynak |
|---|---|---|
| CS50P (Harvard) ücretsiz bir Python dersidir (ChatGPT, P3) | ✅ Doğru | Ders içeriği ücretsiz. edX'teki doğrulanmış sertifika ücretli. [Harvard Online](https://harvardonline.harvard.edu/course/cs50s-introduction-programming-python), [cs50.harvard.edu/python](https://cs50.harvard.edu/python/) |
| Elements of AI (University of Helsinki) ücretsizdir (ChatGPT, P3) | ✅ Doğru | University of Helsinki ve MinnaLearn'ün ücretsiz çevrim içi dersi. [elementsofai.com](https://www.elementsofai.com/), [Helsinki Üniversitesi](https://www.helsinki.fi/en/news/artificial-intelligence/elements-ai-has-introduced-one-million-people-basics-artificial-intelligence) |
| Automate the Boring Stuff with Python (Al Sweigart) ücretsizdir (ChatGPT, P3) | ✅ Doğru | Kitap Creative Commons lisansıyla çevrim içi ücretsiz okunabiliyor. [automatetheboringstuff.com](https://automatetheboringstuff.com/) |
| Upwork Academy (ChatGPT, P3) | ✅ Doğru | Upwork'ün freelancer'lar için kurs kütüphanesi. Görmek için Upwork Community girişi gerekiyor. [Upwork Community – Academy](https://community.upwork.com/t5/Academy/ct-p/Academy) |
| **Fiverr Learn** (ChatGPT, P3, 12. ay kaynağı) | ❌ **Yanlış / güncel değil** | Learn from Fiverr hizmeti kapandı. Kullanım şartlarına göre kurs lisansları 1 Eylül 2025'e kadar geçerliydi. 2027 için önerilmesi hatalı. [Learn from Fiverr durumu](https://androidexperto.com/apps/learn-from-fiverr/), [PetaPixel](https://petapixel.com/2025/09/29/creativelive-is-shutting-down/) |
| **Google Digital Garage** (ChatGPT, P3) | ⚠️ Kısmen doğru | "Fundamentals of Digital Marketing" dersi hâlâ ücretsiz, ancak artık Google **Skillshop** üzerinden sunuluyor. "Digital Garage" adı güncel değil. [Google Skillshop](https://skillshop.exceedlms.com/student/collection/1384851) |
| Outlier gibi AI eğitim platformlarında Türkiye'ye açık işler var (ChatGPT, P1) | ✅ Doğru (koşullu) | Outlier'da "Remote – Turkey" ilanları bulunuyor. Ancak bunlar sözleşmeli serbest işler ve ilanlar değişken. [Outlier – Greenhouse ilanı](https://job-boards.greenhouse.io/outlier/jobs/4506477005) |
| TELUS Digital, OneForma (ChatGPT, P1) | ❓ Kontrol edilmedi | Zaman kısıtı nedeniyle doğrulanamadı. |
| Canva Design School, HubSpot Academy, freeCodeCamp, GitHub Skills (ChatGPT, P3) | ❓ Kontrol edilmedi | Yaygın bilinen kaynaklar, ancak bu çalışmada ayrıca kontrol edilmedi. |
| Fazla ödeme yapıp farkı geri isteme bir dolandırıcılık yöntemidir (ChatGPT, P5) | ✅ Genel olarak doğru | Bilinen bir dolandırıcılık türü. Upwork Academy'de de dolandırıcılık farkındalığı içeriği bulunuyor. |

### Doğrulamadan çıkan dersler
1. ChatGPT'nin önerdiği 7 kaynaktan **1'i tamamen geçersiz** (Fiverr Learn), **1'i güncel olmayan bir isimle** (Google Digital Garage) verilmiş. Plan doğrulanmadan uygulansaydı 12. ayda olmayan bir kaynağa yönlenecektim.
2. Prompt'a "link uydurma" kuralı eklemek, linklerin uydurulmasını engelledi ama **kaynağın hâlâ var olup olmadığını** garanti etmedi.
3. Web araması yapan bir araç (ChatGPT) bile eski bilgi verebiliyor. Kaynak göstermesi, bilginin güncel olduğu anlamına gelmiyor.
