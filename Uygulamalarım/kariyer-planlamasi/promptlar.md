# Promptlar

Kariyer planlama süreci 5 adımlık bir akış olarak tasarlandı:

**Keşif → Beceri eksiği analizi → 12 aylık plan → Freelance profili → Network ve ilk müşteri**

Her adımda iki versiyon var:
- **İlk prompt:** Çoğu kişinin soracağı kısa ve genel soru.
- **İyileştirilmiş prompt:** Prompt yazımının 5 temel öğesini içeren versiyon.

| Öğe | Açıklama |
|---|---|
| Rol | Yapay zekâya bir uzman kimliği vermek |
| Bağlam | Kim olduğumu, becerilerimi, hedefimi anlatmak |
| Görev | Ne istediğimi tek ve net bir cümleyle söylemek |
| Format | Tablo, sütunlar, kelime sınırı gibi çıktı biçimi |
| Kurallar | Uydurmayı önleme, gerçekçilik, gizlilik gibi kısıtlar |

---

## Prompt 1 – Alan keşfi

**İlk prompt**
```
Yapay zeka alanında hangi işleri yapabilirim?
```

**İyileştirilmiş prompt**
```
Sen Türkiye'deki teknoloji ve dijital içerik sektörünü bilen, freelance ve uzaktan çalışma konusunda deneyimli bir kariyer danışmanısın.

Hakkımda: Türkiye'de yapay zekâ operatörlüğü 1. sınıf öğrencisiyim. Python'da temel seviyede pratik yapıyorum. YouTube ve Instagram için CapCut ve Canva ile video editörlüğü ve tasarım yaptım. Hedefim freelance veya uzaktan çalışmak.

Görev: Yapay zekâ ve içerik üretimi becerilerimi birleştirebileceğim, freelance/uzaktan yapılabilen 6–8 rol öner.

Çıktıyı şu sütunlarla bir tablo olarak ver:
Rol | Ne iş yapar (1 cümle) | Gereken temel beceriler | Bana uygunluk (1–5) ve nedeni | Giriş seviyesine uygun mu? | Türkiye'den yapılabilir mi? | İş genelde nerede bulunur

Kurallar:
- Emin olmadığın bilgiyi kesin gibi yazma, "doğrulanmalı" diye belirt.
- Maaş/ücret rakamı verme.
- Tablonun altında bana en uygun 2 rolü seç ve neden seçtiğini 3–4 cümleyle açıkla.
```

**Ne değişti, neden?**
| Değişiklik | Gerekçe |
|---|---|
| Kariyer danışmanı rolü | Yanıtın bakış açısını iş piyasasına yönlendirmek |
| Kişisel bağlam | Genel liste yerine bana özel öneri almak |
| "6–8 rol" sınırı | Ne çok kısa ne dağınık bir liste almak |
| 7 sütunlu tablo | Rolleri aynı ölçütlerle karşılaştırabilmek |
| "Doğrulanmalı" kuralı | Uydurma bilgiyi işaretletmek |
| Maaş yasağı | Yapay zekânın en çok yanıldığı alanı dışarıda bırakmak |
| "En uygun 2 rol" | Listeyle bırakmayıp net bir karar almak |

---

## Prompt 2 – Beceri eksiği analizi

**İlk prompt**
```
Freelance çalışmak için hangi becerilere ihtiyacım var?
```

**İyileştirilmiş prompt**
```
Sen freelance yapay zekâ ve dijital içerik işlerinde deneyimli bir mentorsun.

Hakkımda: Yapay zekâ operatörlüğü 1. sınıf öğrencisiyim. Mevcut becerilerim: temel Python, CapCut ile video editörlüğü, Canva ile tasarım, YouTube/Instagram içerik deneyimi. Hedef rolüm: [Freelance Çalışan].

Görev: Hedef rolüm için gereken becerilerle mevcut becerilerimi karşılaştır.

Becerileri 3 grupta ele al:
1. Teknik beceriler
2. Freelance iş becerileri (fiyatlandırma, müşteri iletişimi, teklif yazma, zaman yönetimi)
3. Kişisel beceriler

Çıktı tablosu:
Beceri | Gereken seviye | Tahmini mevcut seviyem | Eksik | Öncelik (Yüksek/Orta/Düşük)

Tablonun altında en kritik 3 eksiği ve bunları neden önce kapatmam gerektiğini açıkla. Bilmediğin konularda bana soru sorabilirsin.
```

**Ne değişti, neden?**
| Değişiklik | Gerekçe |
|---|---|
| Mevcut becerilerin listesi | Analizin "boşluk" üzerinden yapılabilmesi |
| 3 beceri grubu | Sadece teknik değil, iş ve kişisel becerileri de görmek |
| Öncelik sütunu | Neye önce odaklanacağımı belirlemek |
| "Bana soru sorabilirsin" | Tahmin yerine bilgi istemesine izin vermek |

> **Süreçte fark edilen hata:** Planlamada `[ROL]` alanına Prompt 1'de seçilen rolün yazılması gerekiyordu. Uygulamada genel bir ifade ("Freelance Çalışan") yazıldı. Bu, yanıtların daha genel kalmasına yol açtı (bkz. `karsilastirma.md`).

---

## Prompt 3 – 12 aylık yol haritası

**İlk prompt**
```
Bana 1 yıllık kariyer planı hazırla.
```

**İyileştirilmiş prompt**
```
Sen öğrencilere uygulanabilir öğrenme planları hazırlayan bir kariyer koçusun.

Hakkımda: Yapay zekâ operatörlüğü 1. sınıf öğrencisiyim, okulum devam ediyor. Haftada yaklaşık [2-6] saat ayırabilirim. Hedef rolüm: [Freelance Çalışan].

Görev: 12 aylık, aylara bölünmüş bir yol haritası hazırla.

Çıktı tablosu:
Ay | Hedef | Öğrenilecek konu | Önerilen kaynak (adı + sağlayıcısı) | Ücretsiz mi? | Ay sonunda üreteceğim somut çıktı (portfolyo parçası)

Kurallar:
- Ücretsiz kaynaklara öncelik ver.
- Link uydurma. Sadece kaynağın adını ve sağlayıcısını yaz.
- Her ay en az bir portfolyoya eklenebilir iş çıksın.
- 3., 6., 9. ve 12. ayların sonuna "kontrol noktası" ekle: o noktada neyi başarmış olmam gerektiğini yaz.
- Okul yükümü düşünerek gerçekçi ol.
```

**Ne değişti, neden?**
| Değişiklik | Gerekçe |
|---|---|
| Haftalık süre | Gerçekçi, okulla uyumlu bir plan almak |
| Kaynak + ücretsiz mi sütunu | Kaynakları doğrulanabilir ve bütçeye uygun hale getirmek |
| "Link uydurma" | Yapay zekânın sahte link üretme riskini azaltmak |
| Aylık portfolyo çıktısı | Sadece "öğrenme" değil, "üretme" odaklı plan |
| Kontrol noktaları | İlerlemeyi ölçülebilir hale getirmek |

> **Not:** Planlamada "Planı haftada 3 saate göre kur, fazla vaktim olan haftalar için ek görev öner" cümlesinin eklenmesi kararlaştırılmıştı. Uygulamada bu cümle unutuldu, yalnızca "[2-6] saat" yazıldı. ChatGPT bu aralıktan kendisi 4 saat seçti.

---

## Prompt 4 – Freelance profili ve portfolyo

**İlk prompt**
```
Bana bir CV hazırla.
```

**İyileştirilmiş prompt**
```
Sen freelance platformlarında ve LinkedIn'de profil optimizasyonu konusunda uzman bir danışmansın.

Hakkımda: Yapay zekâ operatörlüğü 1. sınıf öğrencisiyim, profesyonel iş deneyimim az. Sahip olduklarım: temel Python, CapCut ile video editörlüğü, Canva ile tasarım, YouTube/Instagram içerik deneyimi. Hedef rolüm: Yapay zekâ destekli sosyal medya içerik üreticisi / kısa video editörü.

Görev: Az deneyime rağmen güven veren bir freelance profili hazırla.

İstenen çıktılar:
1. LinkedIn başlığı için 3 alternatif
2. LinkedIn "Hakkımda" metni (en fazla 150 kelime, Türkçe)
3. Freelance platformu için 2 hizmet ilanı (başlık, açıklama, temel/standart/premium paket içerikleri; fiyat yazma)
4. Portfolyoma ekleyebileceğim 5 proje fikri (her biri: ne yapılacak, hangi beceriyi gösterir, kaç günde biter)

Kurallar:
- Abartma, olmayan deneyim veya başarı uydurma.
- Mevcut sosyal medya deneyimimi değere dönüştür.
- Kişisel bilgiler için [AD SOYAD] gibi yer tutucular kullan.
```

**Ne değişti, neden?**
| Değişiklik | Gerekçe |
|---|---|
| CV yerine freelance profili | Hedefim şirket değil, freelance müşteri |
| 4 somut çıktı | Doğrudan kullanılabilir metinler almak |
| 150 kelime sınırı | LinkedIn'e uygun kısa bir metin |
| "Abartma, uydurma" kuralı | Etik ve güvenilir bir profil |
| Yer tutucu kuralı | Kişisel bilgilerin paylaşılmasını önlemek |

---

## Prompt 5 – Network ve ilk müşteri

**İlk prompt**
```
Freelance işte nasıl müşteri bulurum?
```

**İyileştirilmiş prompt**
```
Sen sıfırdan başlayan freelancer'lara ilk müşterilerini bulmalarında yardım eden bir mentorsun.

Hakkımda: Yapay zekâ operatörlüğü 1. sınıf öğrencisiyim. Hedef rolüm: [ROL]. Henüz müşterim, referansım ve profesyonel network'üm yok. Sosyal medya hesaplarım ve küçük ölçekli içerik deneyimim var.

Görev: İlk ücretli müşterimi bulmam için 90 günlük bir plan hazırla.

İstenen çıktılar:
1. Haftalara bölünmüş eylem planı (her hafta 2–3 somut görev)
2. Network kurma stratejisi: LinkedIn, online topluluklar, okul çevresi
3. Potansiyel müşteriye gönderebileceğim kısa bir ilk mesaj şablonu (Türkçe, en fazla 80 kelime)
4. Yeni başlayanlar için fiyatlandırma yaklaşımı (rakam değil, yöntem)
5. Freelance dolandırıcılıklarına karşı dikkat etmem gereken 5 uyarı işareti

Kurallar:
- Gerçekçi ol, garanti vaat etme.
- Ölçülebilir hedefler koy (ör. "haftada 10 kişiye ulaş").
```

**Ne değişti, neden?**
| Değişiklik | Gerekçe |
|---|---|
| 90 günlük çerçeve | Belirsiz tavsiye yerine takvimli plan |
| Sıfırdan başlangıç bağlamı | Gerçek durumuma uygun öneriler |
| Mesaj şablonu + kelime sınırı | Hemen kullanılabilir bir metin |
| Rakam değil yöntem | Yanlış fiyat bilgisi riskini önlemek |
| Dolandırıcılık uyarıları | Yeni başlayanların en büyük risklerinden birini kapsamak |
| Ölçülebilir hedefler | Planın takip edilebilir olması |

> **Süreçte fark edilen hata:** `[ROL]` yer tutucusu doldurulmadan gönderildi. ChatGPT bunu fark edip kendi varsayımını açıkça belirtti (bkz. `karsilastirma.md`).
