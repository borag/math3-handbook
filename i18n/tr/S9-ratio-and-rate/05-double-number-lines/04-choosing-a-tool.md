---
title: Bir araç seçmek
source: content/S9-ratio-and-rate/05-double-number-lines/04-choosing-a-tool.md
source_hash: "8581b6b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir oran için artık üç aracınız var: Bölüm 1'deki şerit modeli, oran tablosu ve çift sayı doğrusu. Her biri aynı bilgileri gösterir ama her biri farklı bilgilerin kolayca görülmesini sağlar. @fig:dnl-three-tools bir problemi üç araçla da çözüyor: 5 defter 35 lira tutuyor, peki 8 defter kaç lira tutar?

::: figure fig:dnl-three-tools {fig=s9-dnl-three-tools width=1}
Bir problem, üç araç. (a) Şeritler: 5 kutu 35 lira eder, bu yüzden bir kutu 7 lira eder ve 8 kutu 56 lira eder. (b) Bir oran tablosu: iki satırı da 5'e bölün, sonra 8 ile çarpın. (c) 7, 35 ve 56 liranın üstünde 1, 5 ve 8 defter işaretleri olan bir çift sayı doğrusu.
:::

Üç araç da aynı fikri kullanır. 1 defterin fiyatını bulurlar, $35 \div 5 = 7$ lira, sonra bunun 8 katını alırlar, $8 \times 7 = 56$ lira. Aralarındaki fark, yol boyunca neyi gösterdikleridir.

## Her araç neyi en iyi gösterir

Şerit modeli bir bütünün parçalarını gösterir. Her kutu oranın bir birimidir ve iki niceliğin toplamını ve farkını görebilirsiniz. Hikâye bir miktarı paylaştırıyorsa ya da bir toplam veya fark veriyorsa şerit kullanın, @sec:sharing-in-a-ratio kısmındaki gibi.

Oran tablosu çiftleri sütunlar hâlinde sıralar ve oklar adımları gösterir. Sütunların sıralı olması ya da ölçeğe uygun olması gerekmez. Sayılar büyükse ya da kullanışsızsa veya çok sayıda çifte ihtiyacınız varsa tablo kullanın.

Çift sayı doğrusu her değerin büyüklüğünü gösterir. 250 km'nin 200 km ile 300 km'nin tam ortasında olduğunu görebilirsiniz, böylece iki işaretin arasındaki değerleri bulabilirsiniz. Bir değer iki işaretin arasında kalıyorsa, birim değiştiriyorsanız ya da Bölüm 6'daki gibi bir doğru $\%0$'dan $\%100$'e gidiyorsa çift sayı doğrusu kullanın.

::: example ex:dnl-big-numbers (Büyük sayılar için bir tablo)
Bir fabrika sabit bir hızla 5 saatte $12\,000$ şişe dolduruyor. 8 saatte kaç şişe doldurur?

Ölçeğe uygun bir çift sayı doğrusunda $12\,000$ için bir işaret ve daha fazlası için yer gerekir, bu yüzden oran tablosu daha kolaydır. İki satırı da 5'e bölün: 1 saatte $12\,000 \div 5 = 2400$ şişe dolar. İki satırı da 8 ile çarpın: 8 saatte $8 \times 2400 = 19\,200$ şişe dolar.

| saat | 5 | 1 | 8 |
| --- | --- | --- | --- |
| şişe | $12\,000$ | 2400 | $19\,200$ |
:::

::: example ex:dnl-bars-share (Bir pay için şeritler)
Mai ile Leo 45 bilyeyi $2 : 7$ oranında paylaşıyor. Her biri kaç bilye alır?

Hikâye bir toplam veriyor, bu yüzden en iyi araç şeritlerdir. Mai için 2 kutu, Leo için 7 kutu çizin. 9 kutuda 45 bilye var, bu yüzden bir kutuda $45 \div 9 = 5$ bilye vardır. Mai $2 \times 5 = 10$ bilye alır, Leo $7 \times 5 = 35$ bilye alır. Çift sayı doğrusu toplamı göstermez, bu yüzden burada zayıf bir araçtır.
:::

::: example ex:dnl-line-between (İşaretlerin arasındaki bir değer için bir doğru)
Bir boyacı her 40 metrekare duvar için 3 L boya kullanıyor. 70 metrekare için ne kadar boyaya ihtiyacı var?

Üst doğruya metrekareleri, alt doğruya litreleri çizin. 3'ün üstüne 40'ı işaretleyin ve yarıya bölerek 1.5'in üstüne 20'yi bulun. O zaman 70 metrekare $40 + 20 + 10$ metrekaredir ve 10 metrekare, 20 metrekarenin yarısıdır, bu yüzden 0.75 L ister. Boya $3 + 1.5 + 0.75 = 5.25$ L eder. Resim, 70 metrekarenin 40 metrekarenin iki katından biraz az olduğunu gösteriyor, bu yüzden 3 L'nin iki katından biraz az olan 5.25 L makul bir cevaptır.
:::

## Çift sayı doğrusundan grafiğe

Bir çift sayı doğrusunun alt doğrusunu, 0'ı üst doğrunun 0'ında olacak şekilde dik çevirin. O zaman her değer çifti iki koordinatlı bir nokta olur. Defterler için (1, 7), (5, 35) ve (8, 56) noktalarının hepsi (0, 0) noktasından geçen tek bir doğru üzerindedir. Bölüm 9 bu grafiği ve onun $y = 7 \times x$ denklemini bir oran için dördüncü araç olarak kullanır.

::: note {for=teachers}
Çok sayıda çift sayı doğrusu çizmiş öğrenciler, doğru orantının grafiğine az çabayla geçer. Çevrilmiş doğrunun adımı, çift sayı doğrusundaki adımla aynıdır. Onlara grafiğin hangi noktasının “önce 1 birimi bulun” adımındaki çifti gösterdiğini sorun, orantı sabitini $x = 1$ noktasındaki yükseklik olarak bulurlar.
:::

::: check chk:dnl-choose
Her problem için hangi aracı kullanacağınızı ve nedenini söyleyin. Sonra problemi çözün.

1. 30 şekerlik bir torba iki çocuk arasında $1 : 4$ oranında paylaştırılıyor.
2. Bir araba her 100 km için 7 L yakıt kullanıyor. 150 km için ne kadar yakıt kullanır?
3. $60\,000$ kişilik bir kasabada her 2000 kişi için 3 doktor var. Kasabada kaç doktor var?
:::
