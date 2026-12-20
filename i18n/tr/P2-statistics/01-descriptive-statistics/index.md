---
title: Veri ve betimsel istatistik
source: content/P2-statistics/01-descriptive-statistics/index.md
source_hash: "880ebd7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

On hasta farklı gecelerde iki ilacın her biriyle uyudu ve bir tablo her ilacın sağladığı ek uyku saatini veriyor. İki ilaç arasındaki farklar, saat olarak, 1.2, 2.4, 1.3, 1.3, 0.0, 1.0, 1.8, 0.8, 4.6 ve 1.4'tür. @fig:desc-opening içindeki resim bunları gösteriyor. Dokuz fark 0 ile 2.4 saat arasında, biri ise çok uzakta, 4.6 saatte. Ortalama 1.58 saat, ortanca 1.3 saattir. Hangi sayı veriyi daha iyi betimliyor ve on sayı bir sonraki hasta hakkında ne söylüyor?

::: figure fig:desc-opening {fig=p2-desc-opening width=1}
Uyku verilerinin on farkı, bir doğru üzerinde noktalar olarak; ortalama 1.58 ve ortanca 1.3 işaretli. Noktaların altında kutu grafiği var: kutu 1.0 alt çeyreğinden 1.8 üst çeyreğine uzanıyor ve 4.6 değeri 3.0 üst sınırının ötesinde kalıyor.
:::

S22 okul dersi ilk soruyu özetlerle yanıtladı: ortalama, ortanca, standart sapma ve çeyrekler. Bu bölüm bu özetleri koruyor ve bir model ekliyor. Veriyi, bilinmeyen tek bir $F$ dağılım fonksiyonuna sahip bağımsız rastgele değişkenlerin değerleri olarak alırız. O zaman her özet bir rastgele değişken olur ve örneklem büyüdükçe nasıl davrandığını sorabiliriz. Yanıt iyidir. Verinin ampirik dağılım fonksiyonu 1 olasılıkla $F$'ye düzgün yakınsar ve genişliği bilinen bir bant, seçilen bir olasılıkla $F$'yi içinde tutar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- veriyi bilinmeyen bir dağılım fonksiyonundan alınmış b.a.d. örneklem olarak betimlemek ve modelin neyi varsaydığını söylemek;
- ortalamayı, ortancayı, kırpılmış ortalamayı, örneklem varyansını, ortanca mutlak sapmayı ve çeyrekler açıklığını hesaplamak ve bunlardan hangilerinin aşırı bir değere direndiğini söylemek;
- ortalamanın kare sapmaların toplamını, bir ortancanın da mutlak sapmaların toplamını en küçük yaptığını ispatlamak;
- varyansı Welford yöntemiyle tek geçişte hesaplamak ve ders kitabı formülünün neden basamak yitirdiğini açıklamak;
- bir sıra istatistiğinin dağılımını bulmak ve örneklem kantillerini iki kurala göre hesaplamak;
- ampirik dağılım fonksiyonunun yansız olduğunu ve her noktada hemen hemen kesin yakınsadığını ispatlamak, Glivenko-Cantelli teoremini ispatlamak;
- Dvoretzky, Kiefer ve Wolfowitz eşitsizliğinden $F$ için bir güven bandı çizmek;
- bir histogram ve bir çekirdek yoğunluk kestirimi kurmak ve aralık genişliğinin ya da bant genişliğinin yanlılık ile varyans arasındaki dengeyi nasıl kurduğunu açıklamak;
- bir normal kantil-kantil grafiğini okumak, iki değişkenli verinin örneklem kovaryansını ve korelasyonunu hesaplamak.

## Ön koşullar

P1'den dağılım fonksiyonlarına ve kantil fonksiyonlarına (@def:quantile-function, @thm:quantile-transform) ve bağımsız rastgele değişkenlere (@def:independent-random-variables) ihtiyacınız var. Ayrıca beklenen değer ve varyans (@thm:linearity-expectation, @thm:variance-of-sum), kovaryans ve korelasyon (@def:covariance, @def:correlation), binom dağılımı (@def:binomial) ve güçlü büyük sayılar yasası (@thm:strong-law, @cor:lln-frequency) gerekiyor. S13 ve S22'den okul özetlerini bilmelisiniz: çeyrekler, kutu grafiği, histogram ve normal yüzdelik grafiği. N1'den integralleri ve pürüzsüz bir fonksiyonun Taylor açılımını bilmelisiniz.
