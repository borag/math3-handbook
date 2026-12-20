---
title: Bir üreteci ve bir örnekleyiciyi test etmek
source: content/P1-probability/13-simulation/08-sim-testing.md
source_hash: "de31a919"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki her yöntem, ideal düzgün sayılar için doğrudur ve her program yine de yanlış olabilir. Üreteç zayıf olabilir, örnekleyicide bir hata olabilir, bir zarf fazla alçak olabilir (@pit:sim-wrong-envelope uyarısında). Testler bu tür hataları bulur. Bir programın çıktısını, sahip olması gereken dağılımla karşılaştırırlar. Bir test, bir örnekleyicinin yanlış olduğunu gösterebilir. Bir örnekleyicinin doğru olduğunu asla gösteremez; yalnızca bir hata bulamayabilir. Bu kısım bir örnekleyici için iki test ve bir üretecin ünlü bir başarısızlığını veriyor.

## Ki-kare istatistiği

Bir örnekleyici $n$ değer çeksin ve her değer $k$ gözden birine düşsün. Bunlar bir zarın yüzleri ya da bir kesikli dağılımın değerleri olabilir. Dağılım, bir değerin $i$ gözüne $p_i$ olasılıkla düştüğünü söyler. $O_i$, $i$ gözündeki değerlerin sayısı, yani gözlenen sayı olsun. $E_i = n p_i$ ise beklenen sayı olsun.

::: definition def:sim-chi-squared (Ki-kare istatistiği)
$O_1, \dots, O_k$ sayılarının $p_1, \dots, p_k$ olasılıklarına göre **ki-kare istatistiği** (chi-squared statistic) şudur:
$$ X^2 = \sum_{i=1}^{k} \frac{(O_i - E_i)^2}{E_i} , \qquad E_i = n p_i . $$
:::

Büyük bir $X^2$, bazı sayıların beklenen değerlerinden, her gözün doğal ölçeğinde ölçülerek, uzak olduğunu söyler. Ne kadar büyük “büyük”tür? $X^2$'nin ortalamasını bulmak kolaydır.

::: proposition prop:sim-chi-squared-mean (İstatistiğin ortalaması)
$n$ değer bağımsızsa ve her biri $i$ gözüne $p_i > 0$ olasılıkla düşüyorsa $\mathbb{E}[X^2] = k - 1$ olur.
:::

::: proof
Her $O_i$, $p_i$ olasılıklı $n$ bağımsız denemedeki başarı sayısıdır. Bu yüzden $O_i$ binom dağılımlıdır ve ortalaması $n p_i$, varyansı $n p_i (1 - p_i)$ olur (@thm:binomial-mean-variance). Böylece $\mathbb{E}[(O_i - E_i)^2] = n p_i (1 - p_i)$ olur ve şu eşitlik vardır:
$$ \mathbb{E}[X^2] = \sum_{i=1}^{k} \frac{n p_i (1 - p_i)}{n p_i} = \sum_{i=1}^{k} (1 - p_i) = k - 1 . $$
:::

Ortalama $k$ değil $k - 1$'dir, çünkü sayıların toplamı $n$'dir: $k - 1$ tanesi bilinince sonuncusu belli olur. Karl Pearson 1900'de, $n \to \infty$ iken $X^2$'nin dağılımının $k - 1$ serbestlik dereceli ki-kare dağılımına, yani @def:cl-chi-squared tanımındaki $\chi^2(k - 1)$ dağılımına yaklaştığını ispatladı [@pearson1900]. Bunu ispatsız veriyoruz. Her $E_i$ en az 5 olduğunda yaklaşım iyidir. Bu dağılımların yüzde 95 noktaları, yani $\mathbb{P}(\chi^2(k - 1) > c) = 0.05$ olan $c$ sayıları şunlardır:

| $k - 1$ | 1 | 2 | 3 | 4 | 5 | 9 |
|---|---:|---:|---:|---:|---:|---:|
| $c$ | $3.84$ | $5.99$ | $7.81$ | $9.49$ | $11.07$ | $16.92$ |

Test, $X^2 > c$ olduğunda dağılımı $0.05$ düzeyinde reddeder. Doğru bir örnekleyici bu testte, kötü şans yüzünden, çalıştırmaların yüzde 5'inde kalır. Paketin `ChiSquared` fonksiyonu $X^2$'yi hesaplar.

## Ampirik dağılım fonksiyonu

Sürekli bir dağılım için göz yoktur. Bölüm 3'te bir $x_1, \dots, x_n$ örneğini $F$ ile, $F_n(x) = \frac1n \#\{k : x_k \le x\}$ ampirik dağılım fonksiyonu ve şu uzaklık üzerinden karşılaştırmıştık:
$$ D_n = \sup_x |F_n(x) - F(x)| , $$
bir program bu uzaklığı sıralanmış örnekten hesaplar (@fig:rv-ecdf içindeki resim). `examples/P1/sampling` içindeki `KS` fonksiyonu bunu hesaplar. Testin, doğru bir örnekleyici için $D_n$'nin ne kadar büyük olduğunu bilmesi gerekir. Ters dönüşüm bu sorunun bir kısmını yanıtlar.

::: proposition prop:sim-ks-free (Uzaklığın dağılımı F'ye bağlı değildir)
$X_1, \dots, X_n$ bağımsız olsun ve sürekli bir $F$ dağılım fonksiyonuna sahip olsun. O zaman $D_n$'nin dağılımı bütün bu $F$'ler için aynıdır: $(0, 1)$ üzerinde $n$ bağımsız düzgün değişkenin ampirik dağılım fonksiyonu $G_n$ olmak üzere, $\sup_{0 \le t \le 1} |G_n(t) - t|$ dağılımıdır.
:::

İspatı @exr:sim-ks-free alıştırmasına bırakıyoruz. Planı, @thm:inverse-transform ile $X_k = F^{-1}(U_k)$ yazmaktır, böylece $F_n(x) = G_n(F(x))$ olur.

Böylece tek bir tablo bütün sürekli dağılımlara hizmet eder. Andrey Kolmogorov limiti 1933'te buldu [@kolmogorov1933b]: her $x > 0$ için
$$ \mathbb{P}\big( \sqrt n \, D_n \le x \big) \to K(x) = 1 - 2 \sum_{j=1}^{\infty} (-1)^{j-1} e^{-2 j^2 x^2} . $$
Bunu ispatsız veriyoruz. $K(1.36) \approx 0.95$ olduğundan Kolmogorov-Smirnov testi, $D_n > 1.36 / \sqrt n$ olduğunda $0.05$ düzeyinde reddeder. $n = 10^5$ için sınır $0.00430$'dur. Bu bölümdeki örnekleyiciler testi geçer:

| örnekleyici | dağılım | $n = 10^5$ için $D_n$ |
|---|---|---:|
| ters dönüşüm | $\operatorname{Exp}(2)$ | $0.00209$ |
| üstelden reddetme | $\mathcal N(0, 1)$ | $0.00173$ |
| Box-Muller, ilk koordinat | $\mathcal N(0, 1)$ | $0.00142$ |

Test sabit bir dağılım ister. Bazen $F$'nin parametreleri, örneğin bir normal dağılımın ortalaması ve varyansı, aynı örnekten kestirilir. O zaman $D_n$ tablonun söylediğinden küçüktür ve $1.36 / \sqrt n$ sınırı fazla cömert olur.

## Kantil-kantil grafiği

$D_n$ gibi bir sayı, bir örneğin dağılımdan ne kadar uzak olduğunu söyler ama hangi yönde olduğunu söylemez. Bir resim bunu gösterir. Örneği sıralayın, $x_{(1)} \le \dots \le x_{(n)}$, ve şu noktaları çizin:
$$ \Big( F^{-1}\Big( \frac{k - \frac12}{n} \Big), \ x_{(k)} \Big) , \qquad k = 1, \dots, n . $$
$n$ değerin $k$'inci en küçüğü, $\frac{k - 1/2}{n}$ mertebesindeki kantile yakın olmalıdır. Bu yüzden $F$'den alınmış bir örnek için noktalar $y = x$ doğrusuna yakın durur. Bu, kantil-kantil grafiği ya da Q-Q grafiğidir (@fig:qq-plot). Sapmanın biçimi türünü söyler. İki ucunda da doğrunun üstünde kalan dışbükey bir eğri, uzun bir sağ kuyruk ve kısa bir sol kuyruk demektir. Dağılım sağa çarpıktır. S biçiminde bir eğri, iki yanda da fazla ağır ya da fazla hafif kuyruklar demektir. Başka eğimli bir doğru, yanlış bir ölçek demektir.

::: figure fig:qq-plot {fig=p1-qq-plot width=0.9}
$\mathcal N(0, 1)$'e karşı kantil-kantil grafikleri ve $y = x$ doğrusu (kesikli). (a) 200 Box-Muller örneği: noktalar doğruyu izler. (b) $E \sim \operatorname{Exp}(1)$ olmak üzere 200 tane $E - 1$ örneği; ortalaması 0, varyansı 1. Sol uç $-1$'in üstünde kalır, sağ uç doğrunun çok üstüne çıkar; bu, uzun bir sağ kuyruğun işaretidir.
:::

Konumu ve ölçeği bilinmeyen bir dağılım için $\mathcal N(0, 1)$'e karşı grafik yine bir doğrudur; eğimi $\sigma$, kesim noktası $\mu$'dür (@thm:normal-affine). Bu yüzden Q-Q grafiği, parametreler bilinmediğinde de bir dağılımın biçimini kontrol eder.

## Kötü bir üreteç: RANDU

Bir örnekleyicinin testleri iyi bir üreteç varsayar. Bir üretecin testleri ise sayılarının bağımsız düzgün sayılar gibi davrandığını kontrol eder: değerlerin, ikililerin, üçlülerin sıklıkları, dizilerin uzunlukları, tekrarlar arasındaki boşluklar ve çok daha fazlası. Donald Knuth bu tür testleri 1969'da derledi [@knuth1997]. George Marsaglia 1995'te Diehard takımını, Pierre L'Ecuyer ve Richard Simard 2007'de TestU01 kütüphanesini yayımladı [@lecuyer2007]. En büyük bataryası BigCrush 106 test çalıştırır. Go'nun üreteçleri bunu geçer.

Ünlü bir başarısızlık, testlerin neden üçlülere baktığını gösterir. 1960'ların IBM System/360 bilgisayarlarıyla birlikte, tek sayı bir tohumdan başlayan şu RANDU üretecini içeren bir kütüphane geliyordu:
$$ x_{k+1} = 65539 \, x_k \bmod 2^{31} , \qquad u_k = \frac{x_k}{2^{31}} , $$
Bu, @eq:sim-lcg üretecinde $a = 65539$, $c = 0$ ve $m = 2^{31}$ alınmasıdır.

::: algorithm alg:randu (RANDU üreteci)
Girdi: $x_0 < 2^{31}$ olan tek sayı bir tohum. Çıktı: $(0, 1)$ içinde $u_1, u_2, \dots$ sayıları.

1. $k = 0, 1, 2, \dots$ için:
2. | $x_{k+1} = 65539 \, x_k \bmod 2^{31}$ olsun ve $u_{k+1} = x_{k+1} / 2^{31}$ değerini döndürün.
:::

Çarpan, $65539 = 2^{16} + 3$ olduğu için seçildi; böylece çarpım bir kaydırma ve iki toplamadır ve o zamanın makinelerinde hızlıdır. Ölümcül bir özelliği var. $2^{32}$, $2^{31}$'in katı olduğu için karesi şudur:
$$ 65539^2 = 2^{32} + 6 \cdot 2^{16} + 9 \equiv 6 \cdot 2^{16} + 9 = 6 \cdot 65539 - 9 \pmod{2^{31}} , $$
Yani $x_{k+2} = 65539^2 x_k \equiv 6 x_{k+1} - 9 x_k$ ve $9 x_k - 6 x_{k+1} + x_{k+2}$ sayısı $2^{31}$'in katıdır. $2^{31}$'e bölünce şu bulunur:
$$ 9 u_k - 6 u_{k+1} + u_{k+2} \in \mathbb{Z} \quad \text{şu değerlerin hepsi için: } k . $$ {#eq:sim-randu-planes}
Her $(u_k, u_{k+1}, u_{k+2})$ üçlüsü, $c$ bir tam sayı olmak üzere $9x - 6y + z = c$ düzlemi üzerindedir. @eq:sim-randu-planes denkleminin sol tarafı $-6$'dan büyük ve $10$'dan küçüktür, bu yüzden $c$, $-5$ ile $9$ arasındaki 15 tam sayıdan biridir. @exr:sim-randu-planes alıştırmasında bu 15 düzlemin hepsinin ortaya çıktığı gösteriliyor.

Paketin testi, 1 tohumundan başlayarak $10^6$ üçlü üretir. Her üçlü @eq:sim-randu-planes denklemini sağlar ve $c$'nin 15 değerinin hepsi ortaya çıkar. @fig:bad-generator içindeki resim üçlüleri gösteriyor. Genel bir yönden bakınca küp eşit dolu görünür. Düzlemlerin içinden bir yönden bakınca 15 düzlem, aralarında hiçbir şey olmayan 15 çizgi olarak görünür.

::: figure fig:bad-generator {fig=p1-bad-generator width=1}
RANDU'nun 1 tohumundan 3000 tane $(u_{3k}, u_{3k+1}, u_{3k+2})$ üçlüsü. (a) Küp genel bir yönden: noktalar eşit dağılmış görünür. (b) Aynı noktalar $9x - 6y + z = c$ düzlemleri boyunca görülüyor: noktalar 15 düzlem üzerindedir ve aralarında boş yer vardır.
:::

RANDU ile üç boyutta yapılan bir simülasyon, bir bulut yerine bir kafes görür. Fizikçiler RANDU'yu yıllarca kullandı ve üçlülere bağlı sonuçlar yanlıştı. Marsaglia'nın (1968) bir teoremine göre her doğrusal kongrüans üretecinin bu türden bir kafesi vardır [@marsaglia1968], ama iyi bir çarpan düzlemleri çok ve birbirine yakın yapar.

::: pitfall pit:sim-tests-not-proof (Testleri geçmek bir ispat değildir)
Bir örnekleyici $10^5$ örnekle ki-kare testini ve Kolmogorov-Smirnov testini geçebilir ve yine de yanlış olabilir. Hata uzak bir kuyrukta, ardışık örnekler arasındaki bağımlılıkta ya da testlerin denemediği bir parametrede olabilir. RANDU, tek değerlerin ve ikililerin ki-kare testini geçer; yalnızca test üçlülere bakınca kalır. Örnekleyicinin doğruluğunu bu bölümün yaptığı gibi ispatlayın, sonra örneklerin yaptığı gibi programı test edin.
:::

::: check chk:sim-testing
1. Bir zar 600 kez atılıyor ve sayılar $(90, 110, 100, 95, 105, 100)$ çıkıyor. $X^2$'yi hesaplayın. Test $0.05$ düzeyinde reddediyor mu?
2. $n = 400$ için $D_n$'nin hangi değeri Kolmogorov-Smirnov testini $0.05$ düzeyinde reddettirir?
3. $\mathcal N(0, 1)$'e karşı bir Q-Q grafiği, $(0, 3)$ noktasından geçen ve eğimi 2 olan bir doğrudur. Bu, örnek hakkında ne söyler?
:::
