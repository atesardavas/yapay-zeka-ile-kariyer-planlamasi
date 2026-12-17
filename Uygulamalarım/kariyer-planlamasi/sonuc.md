# Sonuç ve Değerlendirme

## 1. Ne yaptım?

Freelance veya uzaktan çalışma hedefim için yapay zekâ araçlarıyla 5 adımlı bir kariyer planlama süreci yürüttüm. Her adım için ilk ve iyileştirilmiş bir prompt yazdım, ChatGPT'de toplam 10 çalıştırma yaptım, iki promptu Claude'da da denedim ve yanıtlardaki kaynakları kontrol ettim. Sonunda kendime ait 12 aylık bir kariyer yol haritası çıkardım.

En önemli sonuç: Hem ChatGPT hem Claude bana aynı iki rolü önerdi: **yapay zekâ destekli sosyal medya içerik üreticisi** ve **kısa video editörü**. Bu yüzden planımı bu yönde kurdum.

## 2. Prompt iyileştirmenin etkisi

İyileştirilmiş promptlar her adımda daha iyi sonuç verdi. ChatGPT'deki ortalama puan ilk promptlarda yaklaşık 3,0/5, iyileştirilmiş promptlarda yaklaşık 4,4/5 oldu (bkz. `karsilastirma.md`).

En çok fark yaratan öğeler:
- **Bağlam vermek:** Kim olduğumu ve becerilerimi yazınca genel listeler yerine bana özel öneriler geldi.
- **Format istemek:** Tablo isteyince yanıtları birbiriyle karşılaştırmak kolaylaştı.
- **Kural koymak:** "Rakam verme", "garanti vaat etme" gibi kurallar yanıtları daha gerçekçi yaptı.
- **"Bana soru sorabilirsin" demek:** Yapay zekâ bilmediği yerde tahmin etmek yerine "Bilinmiyor" yazdı ve soru sordu.

Şunu da öğrendim: **Prompt'a yazdığım her eksik doğrudan yanıta yansıyor.** Hedef rolü "Freelance Çalışan" gibi genel yazınca 12 aylık plan web geliştirmeye kaydı. `[ROL]` alanını boş bırakınca yapay zekâ kendi varsayımını yaptı.

## 3. Karşılaştığım sorunlar

1. **Geçici sohbete rağmen kişisel bilgi sızdı.** ChatGPT'yi "Geçici sohbet" modunda kullanmama rağmen ilk promptlarda bölümümü biliyordu. Bir yanıtta daha önce başka bir sohbette bahsettiğim kişisel projemin adını da yazdı. Bu, geçici sohbetin tek başına tam bağımsız bir test sağlamadığını gösteriyor. Hesap ayarlarındaki bilgiler veya hafıza hâlâ etkili olabilir. Bu yüzden ilk ve iyileştirilmiş prompt karşılaştırması tamamen "temiz" değil.
2. **Zaman yetmedi.** Prompt 4'ün iyileştirilmiş versiyonunu ChatGPT'de çalıştıramadım. Claude'da ise sadece 2 prompt deneyebildim. Daha fazla zamanım olsaydı 10 promptun hepsini iki araçta da çalıştırırdım.
3. **Yer tutucuları doldurmayı unuttum.** P2 ve P3'te hedef rolü genel yazdım, P5'te `[ROL]` alanını boş bıraktım. P3'te planlanan "haftada 3 saate göre kur" cümlesini eklemeyi unuttum.
4. **Dosya adlarını karıştırdım.** P2'nin iyileştirilmiş yanıtını yanlışlıkla "chat 4 iyileştirilmiş" adıyla kaydettim. Ama bu hata, aynı promptu iki kez çalıştırmış olmamı sağladı ve tutarlılık testi yapabildim.
5. **Ekran görüntüsü azdı.** Bazı çalıştırmaların yalnızca metnini kaydedebildim.

## 4. Yapay zekânın avantajları

- **Hız:** Normalde günler sürecek bir kariyer araştırmasının taslağını dakikalar içinde aldım.
- **Yapılandırma:** Dağınık düşüncelerimi tablolara, aylara, haftalara bölünmüş bir plana dönüştürdü.
- **Bakmadığım açılar:** Dolandırıcılık uyarıları, revizyon sınırı, iş kapsamı gibi aklıma gelmeyecek konuları ekledi.
- **Uyarlanabilirlik:** İyi bir prompt'la sonuç çok daha kişisel oldu.
- **Çapraz kontrol:** İki aracın aynı rolleri seçmesi bana kararımda güven verdi.

## 5. Yapay zekânın sınırlılıkları

- **Güncel olmayan bilgi:** ChatGPT, kapanmış olan Fiverr Learn'ü 2027 planına koydu ve Google'ın kurs platformunu eski adıyla verdi. Web araması yapsa bile bilgi eski olabiliyor.
- **Tutarsızlık:** Aynı prompt'u iki kez çalıştırdığımda beceri seviyelerimi farklı tahmin etti ve farklı öncelikler verdi.
- **Kuralları kısmen uygulama:** "Emin değilsen doğrulanmalı yaz" dedim, iki araç da bunu sadece 1–2 satırda yaptı.
- **Cömert puanlama:** ChatGPT neredeyse her role 4–5 puan verdi. Bu da puanları karar vermede işe yaramaz hale getirdi.
- **Bağlamdan sapma:** Hedef net değilse araç kendi bildiği "popüler" yola (yazılım, web) yöneliyor.
- **Gizlilik riski:** "Bana CV hazırla" deyince telefon, e-posta, okul gibi kişisel bilgiler istendi.

## 6. Etik değerlendirme

Bu ödevde yapay zekâyı hem test ettiğim bir araç hem de çalışmayı planlamamda ve dokümantasyonda yardımcı olarak kullandım. Bunu README'de açıkça belirttim. Yapay zekânın verdiği bilgileri doğrudan kullanmadım, kaynakları kontrol ettim ve yanlış çıkanları planımdan çıkardım. Repoda kişisel bilgilerimi paylaşmadım.

## 7. Öğrendiklerim

- Yapay zekâdan alacağım cevabın kalitesi, büyük ölçüde benim sorduğum sorunun kalitesine bağlı.
- Yapay zekâ bir **danışman taslağı** gibi kullanılmalı, son karar ve kontrol bende olmalı.
- Özellikle kurs, platform ve fiyat gibi değişen bilgiler mutlaka resmi kaynaktan kontrol edilmeli.
- Tek bir denemeye ve tek bir araca güvenmek yerine birden fazla deneme ve araç kullanmak daha güvenilir.

**Bir sonraki adımım:** Kariyer yol haritamın 1. ayına başlamak ve bu ödevi portfolyomdaki ilk "yapay zekâ ile çalışma" örneği olarak kullanmak.
