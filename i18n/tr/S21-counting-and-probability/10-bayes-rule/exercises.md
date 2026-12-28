---
title: Alıştırmalar
source: content/S21-counting-and-probability/10-bayes-rule/exercises.md
source_hash: "8ac2c332"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bay-table {level=1}
Bir hastalığın temel oranı $\%2$'dir. Bu hastalık için bir testin duyarlılığı $\%95$, özgüllüğü $\%90$'dır. 10 000 kişilik tabloyu yapın ve $P(I \mid T)$ ile $P(I \mid T^{c})$ değerlerini bulun.
:::

::: exercise exr:bay-formula {level=1}
$P(A) = 0.3$, $P(B \mid A) = 0.6$ ve $P(B \mid A^{c}) = 0.2$ olsun. $P(B)$, $P(A \mid B)$ ve $P(A \mid B^{c})$ değerlerini bulun.
:::

::: exercise exr:bay-words {level=1}
Bir raporda şöyle yazıyor: “Tarama testi kanserlerin $\%85$'ini buluyor. Kanseri olmayan kişilerin $\%92$'si temiz sonuç alıyor. Taranan kişilerin yaklaşık 1000'de 3'ü kanserli.” Duyarlılığı, özgüllüğü ve temel oranı belirtin. Sonra pozitif bir sonuçtan sonra kanser olasılığını bulun.
:::

::: exercise exr:bay-odds-convert {level=1}
$\frac{1}{2}$, $\frac{3}{4}$ ve $0.01$ olasılıklarını bahis oranına çevirin. 1'e 4 ve 5'e 2 bahis oranlarını olasılığa çevirin.
:::

::: exercise exr:bay-bags {level=1}
A torbasında 3 kırmızı ve 2 mavi, B torbasında 1 kırmızı ve 4 mavi pul var. Hilesiz bir madenî para torbayı seçiyor ve o torbadan rastgele bir pul çekiliyor. Pul kırmızı. Pulun A torbasından gelme olasılığını bulun.
:::

::: exercise exr:bay-forecast {level=1}
Bir kasabada günlerin $\%20$'sinde yağmur yağar. Hava tahmini, yağmurlu günlerin $\%90$'ında ve yağmursuz günlerin $\%10$'unda “yağmur” der. Bugün tahmin “yağmur” diyor. Yağmur olasılığını bulun.
:::

::: exercise exr:bay-machines {level=2}
Bir fabrikada üç makine vidaların sırasıyla $\%25$'ini, $\%35$'ini ve $\%40$'ını üretiyor. Bu makinelerin vidalarının sırasıyla $\%5$'i, $\%4$'ü ve $\%2$'si kusurlu. Bir vida kusurlu. Vidayı her makinenin üretmiş olma olasılığını bulun.
:::

::: exercise exr:bay-clinic {level=2}
Duyarlılığı $\%90$, özgüllüğü $\%95$ olan testi kullanın. (a) Temel oranı $\%1$ olan bir grupta 10 000 kişiden kaçının sonucu negatif ama kendisi hastadır? (b) Bir klinikte temel oran $\%30$'dur. Orada $P(I \mid T)$ ve $P(I \mid T^{c})$ değerlerini bulun.
:::

::: exercise exr:bay-rare {level=2}
Bir hastalık 10 000 kişiden 1'ini etkiliyor. Bir testin duyarlılığı $\%99$, özgüllüğü $\%99$'dur. Pozitif bir sonuçtan sonra hastalık olasılığının tam olarak $\frac{1}{102}$ olduğunu gösterin.
:::

::: exercise exr:bay-taxi {level=2}
Bir şehirde taksilerin $\%85$'i yeşil, $\%15$'i mavidir. Gece bir taksi bir arabaya çarptı. Bir tanık taksinin mavi olduğunu söylüyor. Gece yapılan denemelerde tanık rengi 100 denemenin 80'inde doğru söylüyor. Taksinin mavi olma olasılığını bulun.
:::

::: exercise exr:bay-what-specificity {level=2}
Temel oran $\%1$'dir. (a) Özgüllük $\%95$ iken hiçbir duyarlılığın $P(I \mid T) \ge \frac{1}{2}$ vermediğini gösterin. (b) Duyarlılık $\%90$ iken hangi özgüllük $P(I \mid T) \ge \frac{1}{2}$ verir?
:::

::: exercise exr:bay-plus-minus {level=2}
Bir testin duyarlılığı $\%80$, özgüllüğü $\%90$'dır ve temel oran $\%5$'tir. Bir kişinin ilk sonucu pozitif, ikinci sonucu negatiftir. İki sonuç, her hasta kişi için ve her sağlıklı kişi için bağımsızdır. Bahis oranlarını kullanarak hastalık olasılığını bulun.
:::

::: exercise exr:bay-four-doors {level=2}
Bir oyunda dört kapı var. Kapılardan birinin arkasında araba, diğerlerinin arkasında keçi var. Siz 1 numaralı kapıyı seçiyorsunuz. Sunucu arabanın yerini biliyor ve diğer kapılardan ikisini açıyor, açtığı kapıların arkasında her zaman keçi var. Sonra size kalan son kapalı kapıya geçmeyi öneriyor. Kapıyı değiştirirseniz arabayı kazanma olasılığını bulun.
:::

::: exercise exr:bay-raise {level=3}
$A_1, \dots, A_k$ bir parçalanış olsun, her $i$ için $P(A_i) > 0$ ve $P(B) > 0$ olsun. (a) @thm:bay-general ile verilen $k$ cevabın toplamının 1 olduğunu ispatlayın. (b) Ancak ve ancak $P(B \mid A_j) > P(B)$ ise $P(A_j \mid B) > P(A_j)$ olduğunu ispatlayın.
:::

::: exercise exr:bay-order {level=3}
İki testin pozitif sonuç için olabilirlik oranları $L_1$ ve $L_2$'dir ve sonuçları her hasta kişi için ve her sağlıklı kişi için bağımsızdır. İki pozitif sonucun, hangi sırayla gelirse gelsin, hastalık için aynı olasılığı verdiğini ispatlayın. Sonra sonuç çiftinin olabilirlik oranının $L_1 L_2$ olduğunu ispatlayın.
:::

::: exercise exr:bay-random-host {level=3}
Üç kapı oyununda sunucu arabanın yerini bilmiyor. Siz 1 numaralı kapıyı seçiyorsunuz ve o rastgele 2 ya da 3 numaralı kapıyı açıyor. $G$, “3 numaralı kapıyı açıyor ve arkasında keçi var” olayı olsun. $i = 1, 2, 3$ için $P(G \mid C_i)$ değerlerini bulun ve $P(C_1 \mid G) = P(C_2 \mid G) = \frac{1}{2}$ olduğunu gösterin.
:::

::: exercise exr:bay-blood {level=3}
@pit:cnd-prosecutor kutusundaki durumda bir şehirde 200 000 kişi var ve bunlardan tam olarak biri kanı bıraktı. Diğer kişilerin her biri, birbirinden bağımsız olarak, $\frac{1}{1000}$ olasılıkla bu kan grubuna sahip. Polis bir erkeği yalnızca bu kan grubuna sahip olduğu için seçiyor. Bu adamın kanı bırakmış olma olasılığının neden yaklaşık $\frac{1}{201}$ olduğunu açıklayın.
:::

::: exercise exr:bay-many-tests {level=4}
Duyarlılığı $\%90$, özgüllüğü $\%95$ olan testi ve $\%1$ temel oranı kullanın. Sonuçlar her hasta kişi için ve her sağlıklı kişi için bağımsızdır. (a) Hastalık olasılığını en az 0.999 yapan en küçük pozitif sonuç sayısını bulun. (b) Bir testin pozitif sonuç için olabilirlik oranı $L > 1$ olsun. $n$ pozitif sonuçtan sonra hastalık olasılığının $n$ büyüdükçe 1'e yaklaştığını ispatlayın. (c) Bir kişinin $k$ pozitif ve $m$ negatif sonucu var. Hastalığın bahis oranını iki olabilirlik oranıyla yazın.
:::

## Konuşalım

1. Bir şehir, nadir görülen bir hastalık için her yetişkini test etmeyi planlıyor. Bir doktor, yalnızca hastalık belirtisi olan kişileri test etmenin daha iyi olduğunu söylüyor. Doktorun görüşünü temel oranı kullanarak açıklayın. Herkesin taranması yine de ne verebilir?
2. Bir reklam şöyle diyor: “Testimiz $\%99$ doğrudur.” Pozitif bir sonucun $\%99$ anlamına geldiğine inanmadan önce ne sormalısınız?
3. Bir mahkemede bir uzman, kanın tesadüfen eşleşme şansının milyonda 1 olduğunu söylüyor. Mahkemenin, sanığın suçlu olma olasılığını söyleyebilmesi için başka neyi bilmesi gerekir?
4. Proje. Üç kapı oyununu bir arkadaşınızla 30 kez oynayın, arkadaşınız sunucu olsun ve kapılar için üç kart kullanın. 15 oyunda ilk seçiminizi koruyun, 15 oyunda değiştirin. Kazanma sayılarını sayın. Sonuçlarınızı sınıfın sonuçlarıyla birleştirin ve oranları $\frac{1}{3}$ ve $\frac{2}{3}$ ile karşılaştırın.
