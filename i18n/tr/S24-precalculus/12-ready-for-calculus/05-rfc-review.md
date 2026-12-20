---
title: "Geriye bakış, ileriye bakış"
source: content/S24-precalculus/12-ready-for-calculus/05-rfc-review.md
source_hash: "45c039db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap dört kısımdan oluşuyor. Bölüm 1 ile 3 bir fonksiyon araç takımı oluşturdu. Bölüm 4 ile 7 eğriler çizdi. Bölüm 8 ile 10 analizin iki sorusunu sordu. Bölüm 11, verileri ve yasaları anlatmak için fonksiyonlar seçti. Bu kısım dört kısmı bir kez daha gezer ve bundan sonra gelenlerin bir haritasıyla biter.

## Fonksiyonlar

Bölüm 1, bakınca tanınması gereken on iki fonksiyonu bir araya getirdi: $x$, $x^2$, $x^3$, $\frac1x$, $\sqrt x$, $e^x$, $\ln x$, $\sin x$, $\cos x$, $|x|$, $\lfloor x \rfloor$ ve lojistik fonksiyon. Bölüm 2 bunlardan yeni fonksiyonlar kurdu. Bölüm 3 eşitsizliklerin kurallarını ve hiç grafik çizmeden bazı en iyi değerleri bulan ortalamalar eşitsizliğini (@thm:ieq-mean) verdi. @sec:rfc-sketch kısmındaki $x^2 e^{-x}$ çizimi üç bölümü de kullandı: işareti çarpanlardan, uçları büyüme merdiveninden, zirvesi eşitsizliklerden geldi.

## Eğriler

Bölüm 4 ile 5 konik kesitleri tanıttı: bir koninin kesitleri olarak, denklemler olarak ve bir odağı ile bir doğrultmanı olan eğriler olarak. Bölüm 6 ile 7 eğrileri zamanda ve kutupsal koordinatlarda çizdi. Bu bölümdeki elipsin her dilde bir adı var.

::: example ex:rfc-three-languages (Bir elips, dört anlatım)
$a = 3$ ve $b = 2$ olan elipste $c = \sqrt{a^2 - b^2} = \sqrt5$ ve dış merkezlik $e = \frac{c}{a} = \frac{\sqrt5}{3} = 0.745$ olur.

- *$x$ ve $y$ cinsinden bir denklem*, @thm:con-ellipse-equation teoremindeki gibi: $\frac{x^2}{9} + \frac{y^2}{4} = 1$.
- *Uzaklıkların toplamı*: $(-\sqrt5, 0)$ ve $(\sqrt5, 0)$ noktalarına uzaklıkları toplamı $2a = 6$ olan noktalar.
- *Bir parametrik eğri*, @sec:pmc-motion kısmındaki gibi: $x = 3\cos t$, $y = 2\sin t$.
- *Odağı kutupta olan bir kutupsal eğri*, @thm:plr-conic teoremindeki gibi. Sol odak kutba taşınınca $ep = \frac{b^2}{a} = \frac43$ olur ve eğri şudur:
$$ r = \frac{4/3}{1 - \frac{\sqrt5}{3}\cos\theta} = \frac{4}{3 - \sqrt5\cos\theta}. $$
$\theta = 0$ için $r = 3 + \sqrt5$ bulunur, bu, odaktan uzak tepe noktasına olan uzaklıktır. $\theta = \pi$ için $r = 3 - \sqrt5$ bulunur, bu da yakın tepe noktasına olan uzaklıktır.
:::

Denklem, bir noktanın eğri üzerinde olup olmadığını sınar. Parametrik biçim karekök kullanmadan noktalar verir. Kutupsal biçim ise Güneş'in çevresindeki bir gezegeni, Güneş bir odakta olacak şekilde anlatır.

## Limitler, eğimler ve alanlar

Bölüm 8, bir dizinin limitini @def:sql-limit ile kesin hâle getirdi. Bölüm 9 ile 10 bir eğrinin ne kadar dik olduğunu ve altında ne kadar alan kaldığını sordu. İki cevap da birer limittir. Elipsin alanı için de bir limit gerekir ve bir uzatma onu bilinen bir alana çevirir.

::: proposition prop:rfc-ellipse-area (Bir elipsin alanı)
$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ elipsi $\pi ab$ alanını sınırlar. Bu bölümdeki elipsin alanı $6\pi = 18.85$'tir.
:::

::: proof
Yarıçapı $a$ olan daire, $|y| \le \sqrt{a^2 - x^2}$ koşulunu sağlayan noktalardan oluşur. Elips ise $|y| \le \frac{b}{a}\sqrt{a^2 - x^2}$ koşulunu sağlayan noktalardan oluşur. İki bölgeyi de eşit genişlikte $n$ düşey şeride bölelim ve her şeritte, bölgenin içine sığan en yüksek dikdörtgeni alalım. Elips için alınan her dikdörtgenin genişliği daire için alınanla aynıdır ve yüksekliği onun $\frac{b}{a}$ katıdır. Bu yüzden elips için toplam, her $n$ için dairenin toplamının $\frac{b}{a}$ katıdır. Her şeridi örten en küçük dikdörtgenler için de aynısı geçerlidir. $n$ büyüdükçe toplamlar, Bölüm 10'daki gibi alanlara yakınsar. Bu yüzden elipsin alanı, dairenin $\pi a^2$ alanının $\frac{b}{a}$ katıdır, yani $\pi ab$'dir. Bu toplamların alana yakınsadığını N1 ispatlar.
:::

Elipsin çevresi daha zordur: on iki fonksiyon cinsinden bir formülü yoktur.

## Modeller

Bölüm 11, verilere ve yasalara uyması için fonksiyonlar seçti: bir doğru, bir üstel fonksiyon, bir lojistik eğri, bir sinüs (@sec:fit-laws). Bu bölümün araçları modellere hizmet eder. Bir çizim, bir modelin çok ilerisi için ne öngördüğünü söyler. İkiye bölme yöntemi, modelin bir düzeye ne zaman ulaştığını bulur. Doğrusal yaklaşım ise 70 kuralı gibi kurallar verir.

## Kendinizi sınayın

Aşağıdaki her görev kitabın bir kısmını kullanır. Bir görev zor gelirse bakılacak yer son sütundaki bölümdür.

| görev | bölüm |
|---|---|
| On iki grafik arasında $\ln x$ grafiğini bulun ve tanım kümesini yazın. | 1 |
| $\frac{\ln(4 - x^2)}{x - 1}$ ifadesinin tanım kümesini bulun. | 2 |
| $x > 0$ için $x + \frac{1}{x} \ge 2$ olduğunu gösterin. | 3 |
| $\frac{x^2}{9} + \frac{y^2}{4} = 1$ elipsinin odaklarını bulun. | 4 |
| $y = \frac{x^2}{8}$ parabolünün doğrultmanını bulun. | 5 |
| $x = 3\cos t$, $y = 2\sin t$ denklemlerinden $t$'yi yok edin. | 6 |
| $r = \cos 2\theta$ gülünü çizin. | 7 |
| $\frac{n^{10}}{2^n}$ dizisinin 0'a yakınsayıp yakınsamadığına karar verin. | 8 |
| $y = x^3$ eğrisinin $x = 2$ noktasındaki eğimini tahmin edin. | 9 |
| $[0, 2]$ üzerinde $y = x^2$ eğrisinin altındaki alanı tahmin edin. | 10 |
| $120$, $180$, $270$ verilerine bir üstel fonksiyon uydurun. | 11 |
| $x^2 e^{-x}$ grafiğini çizin, $x e^x = 1$ denklemini çözün, $\sqrt{101}$ değerini tahmin edin. | 12 |

## Bundan sonra gelenler

@fig:rfc-map içindeki resim bu kitabın kısımlarının nereye çıktığını gösteriyor.

::: figure fig:rfc-map {fig=s24-rfc-map width=0.85}
Bu kitabın dört kısmı ve onu izleyen üç kitap. Fonksiyonlar, eğriler ve eğim ile alan soruları N1 Analiz kitabına çıkar. Modeller, doğruları en küçük kareler yöntemiyle uyduran A1 Doğrusal Cebir kitabına ve F1 İspatlar kitabına çıkar.
:::

*N1 Analiz*, Bölüm 8 ile 10'u kesin hâle getirir: eğim türev, alan ise integral olur. Doğrusal yaklaşım Taylor serisine dönüşür. İkiye bölme yöntemine, teğet doğruyu eksene kadar izleyen Newton yöntemi eklenir. *A1 Doğrusal Cebir*, vektörleri ve sistemleri çok bilinmeyenli hâle getirir ve verilerden geçen en iyi doğruyu en küçük kareler yöntemiyle bulur. *F1 İspatlar*, “her tolerans için bir nokta vardır” cümlesindeki iki niceleyici gibi, ispat dilini kesin hâle getirir.

::: check chk:rfc-review
1. $x^2 + y^2 = 4$ çemberini parametrik bir eğri olarak ve merkezi kutupta olan bir kutupsal eğri olarak yazın.
2. $\frac{x^2}{25} + \frac{y^2}{16} = 1$ elipsinin alanını bulun.
3. “$\cos x = x$ denklemini üç ondalık basamağa kadar çözün” görevi hangi bölümleri kullanır?
:::
