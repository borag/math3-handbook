---
title: Veri bir örneklem olarak
source: content/P2-statistics/01-descriptive-statistics/01-desc-samples.md
source_hash: "b4228c20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Veriler $x_1, \ldots, x_n$ sayılarıdır: on uyku farkı, iki yüz ölüm sayısı, bin bekleme süresi. Betimsel istatistik onları özetler. Bu kitabın geri kalanının konusu olan istatistiksel çıkarım ise onları, verileri üreten süreç hakkında bir şey söylemek için kullanır. Bunun için sayıları olasılığa bağlayan bir modele ihtiyacımız var.

## Model

Her $x_i$ sayısını bir $X_i$ rastgele değişkeninin değeri olarak alırız. Değişkenler bağımsızdır ve her birinin dağılım fonksiyonu aynı $F$'dir. $F$ fonksiyonu bilinmez ve veriler onun hakkındaki tek bilgimizdir.

::: definition def:desc-iid-sample (b.a.d. örneklem)
$F$ bir dağılım fonksiyonu ve $n \ge 1$ olsun. Tek bir olasılık uzayı üzerinde tanımlı, bağımsız ve her birinin dağılım fonksiyonu $F$ olan $X_1, \ldots, X_n$ rastgele değişkenlerinin listesine $F$'den alınmış $n$ büyüklüğünde bir **b.a.d. örneklem** (i.i.d. sample) denir. Harfler “bağımsız ve aynı dağılımlı” sözlerinin kısaltmasıdır. $x_1, \ldots, x_n$ verileri, bir $\omega$ sonucu için $X_1(\omega), \ldots, X_n(\omega)$ değerleridir.
:::

::: lean def:desc-iid-sample
:::

Kitap harfler için bir kurala uyar. $X_i$ ve $\overline{X}_n$ gibi büyük harfler rastgele değişkenlerdir. $x_i$ ve $\bar{x}$ gibi küçük harfler sayılardır: veriler ya da verilerden hesaplanan bir özet. İstatistik, $T = t(X_1, \ldots, X_n)$ gibi, örneklemin bir fonksiyonudur ve verilerdeki değeri $t(x_1, \ldots, x_n)$ sayısıdır. Şu ortalama
$$ \overline{X}_n = \frac1n (X_1 + \cdots + X_n) $$
P1'deki [[sample-mean|örneklem ortalamasıdır]] ve $\bar{x}$ onun verilerdeki değeridir.

Model verilerin sırası hakkında hiçbir şey söylemez. $x_1, \ldots, x_n$ sayılarının sırasını değiştirirsek aynı modelden, aynı olasılıkla gelen veriler elde ederiz. Bu yüzden bir b.a.d. örneklemin özeti sıraya bağlı olmamalıdır. Bu bölümdeki her özet, sıralanmış verilerin bir fonksiyonudur.

## S22'deki evren

S22, $N$ kişilik bir evrenin ve bu kişilerden $n$ tanesinin oluşturduğu bir basit rastgele örneklemin yer aldığı bir çalışmayı anlattı. Yukarıdaki model bu resmi içerir. $v_1, \ldots, v_N$ bir değişkenin evrendeki değerleri olsun ve
$$ F(x) = \frac{1}{N} \cdot \#\{ j : v_j \le x \} $$
evrende değeri en çok $x$ olanların oranı olsun. $n$ kişiyi birbiri ardına, iadeli olarak ve her çekilişte evren üzerinde düzgün olarak çekersek, $X_1, \ldots, X_n$ değerleri bağımsızdır ve her birinin dağılım fonksiyonu $F$'dir.

Evrenin parametreleri $F$'den hesaplanan sayılar olur. Evrenin ortalaması $\int x \, dF(x) = \frac1N \sum_j v_j$'dir; evrenin ortancası ise P1'deki [[quantile-function|kantil fonksiyonu]] ile $F^{-1}(\frac12)$'dir. Modelde verilerin bir özeti, $F$'nin aynı özetini kestirir. Bu kitabın sorusu, bu kestirimin ne kadar iyi olduğudur.

## Kitabın veri kümeleri

Kitap, adı verilen bir kaynaktan kopyalanmış gerçek veriler ile sabit bir tohum değeriyle bir programın ürettiği simüle veriler kullanır. Metin her veri kümesinin hangi türden olduğunu söyler.

::: example ex:desc-sleep-data (Uyku verileri)
1908'de Student adıyla yazan W. S. Gosset, iki uyku ilacının on hasta üzerinde incelendiği bir çalışmadan bir tablo yayımladı [@student1908]. Tablo her hasta için, ilaçsız gecelere göre her ilaçla elde edilen ek uyku saatini verir. İkinci ilaçtan birincinin çıkarılmasıyla elde edilen farklar şunlardır:
$$ 1.2, \; 2.4, \; 1.3, \; 1.3, \; 0.0, \; 1.0, \; 1.8, \; 0.8, \; 4.6, \; 1.4 . $$
Bunları bilinmeyen bir $F$'den alınmış 10 büyüklüğünde bir b.a.d. örneklem olarak modelleriz. Hastalar farklı kişiler olduğu için bağımsızlık akla yatkındır. “İkinci ilaç daha mı iyi?” sorusu $F$ hakkında bir soruya dönüşür: $F$'nin ortalaması pozitif mi? Bölüm 5 bu soruyu Student'in kendi yöntemiyle yanıtlar.
:::

::: example ex:desc-horse-kicks (At tepmeleri)
Ladislaus von Bortkiewicz, Prusya süvarisinde at tepmesiyle ölen askerleri 10 ordu kolordusunun her biri için 20 yılın her birinde saydı [@bortkiewicz1898]. 200 kolordu-yılın 109'unda kimse ölmedi, 65'inde bir asker, 22'sinde iki, 3'ünde üç ve 1'inde dört asker öldü. P1 bu sayıları Poisson dağılımını göstermek için kullandı. Burada bunlar $\{0, 1, 2, \ldots\}$ üzerindeki bir dağılımdan alınmış 200 büyüklüğünde bir b.a.d. örneklemdir. Ortalama $\bar{x} = \frac{65 + 44 + 9 + 4}{200} = 0.61$'dir.
:::

Simüle veriler P1'deki kantil dönüşümünden gelir (@thm:quantile-transform). $U_1, \ldots, U_n$ bağımsız ve $(0, 1)$ üzerinde düzgün ise $F^{-1}(U_1), \ldots, F^{-1}(U_n)$, $F$'den alınmış bir b.a.d. örneklemdir. Tohum değeri belirtilmiş bir sözde rastgele sayı üreteci her çalıştırmada aynı sayıları verir; böylece okur resimleri yeniden üretebilir. Simüle verilerde $F$'yi biliriz ve bir özetin hedefinden ne kadar uzak olduğunu görebiliriz.

## Modelin varsaydıkları

Model veriler hakkında bir varsayımdır ve geçersiz olabilir. İki bozulma sık görülür. Değerler, bir şehrin art arda günlerdeki sıcaklıkları gibi, birbirine bağlı olabilir. Ya da dağılım, yorulan bir koşucunun süreleri gibi, çalışma sırasında değişebilir.

::: pitfall pit:desc-not-iid (Zaman içinde toplanan veriler nadiren b.a.d. olur)
Bir makine torbaları dolduruyor ve bir denetçi bir saat boyunca her dakika bir torbayı tartıyor. 60 ağırlık bir örneklem gibi görünür, ama makine ısındıkça kayar. Bu durumda ilk ağırlıklar sonrakilerden düşüktür ve komşu ağırlıklar birbirine yakındır. 60 ağırlığın ortalaması yine de o saati betimler. Ama sonraki bölümlerin hata çubukları bağımsızlığı varsayar, bu yüzden burada gereğinden kısadır. Verileri b.a.d. örneklem olarak ele almadan önce toplanma sırasına göre çizin.
:::

Sıra grafiği modelin ilk kontrolüdür. Uyku verilerinde sıra, hastaların sırasıdır ve grafik hiçbir eğilim göstermez.

::: check chk:desc-samples
1. 30 öğrencilik bir sınıfta her öğrencinin boyu bir kez ölçülüyor. 30 boyu bir b.a.d. örneklem olarak modelleyebilir misiniz? Hangi $F$'den?
2. 52 kartlık bir desteden 5 kart çekiyor ve değerlerini yazıyorsunuz. Bu 5 değer bir b.a.d. örneklem midir? Her kartı bir sonraki çekilişten önce geri koyarsanız ne değişir?
3. At tepmesi verilerinde hiç ölümün olmadığı kolordu-yıllarının oranı hangi istatistiktir? Değerini bulun.
:::
