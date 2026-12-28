---
title: "Grafiğin biçimi"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/02-expf-properties.md
source_hash: "e3525294"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:expf-family içindeki her grafik soldan sağa doğru yükselir, $x$ ekseninin yukarısında kalır ve solda eksene gittikçe yaklaşır. Bu kısımda bu özellikleri her $b > 1$ tabanı için ispatlayacağız. 0 ile 1 arasındaki tabanlar için sonuçlar, $y$ eksenine göre yansımayla elde edilir.

## Dört özellik

::: theorem thm:expf-shape ($b > 1$ için $b^x$ grafiği)
$b > 1$ ve $f(x) = b^x$ olsun. O zaman şunlar doğrudur:

1. her $x$ gerçek sayısı için $f(x) > 0$ olur;
2. $f$ [[increasing-function|artan]] bir fonksiyondur: $x < y$ ise $b^x < b^y$ olur;
3. $f$ [[one-to-one-function|birebir]] bir fonksiyondur: $b^x = b^y$ ise $x = y$ olur;
4. $f(0) = 1$, $x > 0$ için $f(x) > 1$ ve $x < 0$ için $0 < f(x) < 1$ olur.
:::

::: proof
Teoremin 1. maddesi @sec:rexp-bases kısmındaki son ifadedir. 2. madde, gerçek üsler için sıralama kuralıdır (@prop:rexp-order-real). 3. madde için $x \ne y$ olsun, örneğin $x < y$ olsun. O zaman 2. maddeye göre $b^x < b^y$ olur, dolayısıyla $b^x \ne b^y$ olur. 4. madde için $b^0 = 1$ olur ve 2. madde $b^x$ ile $b^0$'ı karşılaştırır.
:::

Artan bir fonksiyon birebirdir, S17'deki gibi (@prop:finv-monotone). Bu yüzden her yatay doğru grafikle en fazla bir kez kesişir. @fig:expf-hline, $c > 0$ olan bir $y = c$ doğrusunun grafikle tek bir kez kesiştiğini, $c \le 0$ olan bir doğrunun ise hiç kesişmediğini gösterir. Sonraki iki sonuç bunu ispatlar.

::: figure fig:expf-hline {fig=s18-expf-hline width=0.7}
Yatay doğrular ve $y = 2^x$ grafiği. $y = \frac{1}{2}$, $y = 3$ ve $y = 6$ doğruları grafikle tek bir kez kesişir. $y = -1$ doğrusu grafikle kesişmez.
:::

## Eksene yakın ama hiçbir zaman üzerinde değil

::: proposition prop:expf-left (Solda küçük, sağda büyük)
$b > 1$ olsun ve $n \ge 1$ bir doğal sayı olsun. O zaman şu eşitsizlikler geçerlidir:
$$ b^{n} > n(b - 1) \qquad \text{ve} \qquad 0 < b^{-n} < \frac{1}{n(b - 1)}. $$
:::

::: proof
$r = b - 1 > 0$ olmak üzere $b = 1 + r$ yazın. Bernoulli eşitsizliği, @prop:dbl-bernoulli, $b^n \ge 1 + nr > nr = n(b - 1)$ verir. Sonra $b^{-n} = \frac{1}{b^n} < \frac{1}{n(b - 1)}$ olur ve @thm:expf-shape gereği $b^{-n} > 0$ olur.
:::

Demek ki $b^x$ sağda her sayıyı aşacak kadar büyür. Solda ise her pozitif sayının altına düşer ve pozitif kalır. S17'nin diliyle $x$ ekseni, grafiğin sol ucundaki [[horizontal-asymptote|yatay asimptotudur]] (@def:rfn-horizontal).

::: example ex:expf-gap
$2^x < 0.01$ olması için ne kadar sola gitmeliyiz? $b = 2$ için @prop:expf-left önermesinden $2^{-n} < \frac{1}{n}$ elde ederiz, bu yüzden $n = 100$ yeterlidir: $x \le -100$ olan her $x$ için $2^x \le 2^{-100} < 0.01$ olur. Bu sınır gerekenden çok büyüktür. $2^7 = 128 > 100$ olduğundan $2^{-7} < 0.01$ zaten sağlanır ve $x \le -7$ olan her $x$ için $2^x < 0.01$ olur. @fig:expf-asymptote grafiği yüksekliği $0.01$ olan bir şeridin içinde gösterir.
:::

::: figure fig:expf-asymptote {fig=s18-expf-asymptote width=0.85}
$y = 2^x$ grafiğinin sol ucu. (a) $x = -8$ ile $x = 1$ arasında eğri $x$ eksenine gittikçe yaklaşır. (b) $-10 \le x \le -5$ için 0'a yakın yükseklikler. $x \le -7$ için eğri $0 < y < 0.01$ gölgeli şeridinin içinde kalır ama eksenle hiç kesişmez.
:::

Genel durumda, verilen her $\varepsilon > 0$ sayısı için $n > \frac{1}{\varepsilon(b - 1)}$ olan bir $n$ doğal sayısı seçin. O zaman $x \le -n$ olan her $x$ için $b^x \le b^{-n} < \varepsilon$ olur. Bu, tanımdaki koşuldur ve $M = n$ alınmıştır.

::: pitfall pit:expf-zero (Hesap makinesi 0 diyor)
Kim hesap makinesinde $2^{-2000}$ değerini hesaplar ve 0 bulur. $2^x$ grafiğinin $x$ ekseniyle bir yerde kesiştiği sonucuna varır. Ama $2^{-2000} = \frac{1}{2^{2000}}$ sayısı, ondalık noktadan sonra yaklaşık 600 sıfırla başlayan pozitif bir sayıdır. Hesap makinesi onu 0'a yuvarlar, çünkü makinenin en küçük pozitif sayısı bundan çok daha büyüktür. Tam değer, @thm:expf-shape gereği hiçbir zaman 0 değildir.
:::

## Her pozitif yükseklik

::: theorem thm:expf-range ($b^x$ fonksiyonunun görüntü kümesi)
$b > 0$ ve $b \ne 1$ olsun. Her $c > 0$ sayısı için $b^x = c$ olacak biçimde tek bir $x$ gerçek sayısı vardır. Yani $x \mapsto b^x$ fonksiyonunun [[function-range|görüntü kümesi]] bütün pozitif sayıların kümesidir.
:::

::: proof
Fonksiyon birebir olduğu için böyle bir $x$ en fazla bir tanedir. $b > 1$ için bir tane olduğunu gösteririz. $0 < b < 1$ için sonucu $\frac{1}{b}$ tabanına ve $-x$ üssüne uygulayın.

@prop:expf-left gereği $b^m \le c \le b^n$ olacak şekilde $m < n$ tam sayıları vardır. Şimdi üs aralığını tekrar tekrar ikiye böleriz. $r_0 = m$ ve $s_0 = n$ ile başlayın. $r_k$ ve $s_k$ bilindiğinde $u$ onların orta noktası olsun. $b^u \le c$ ise $r_{k+1} = u$ ve $s_{k+1} = s_k$ alın, değilse $r_{k+1} = r_k$ ve $s_{k+1} = u$ alın. Her aşamada $b^{r_k} \le c \le b^{s_k}$ olur ve üs aralığının genişliği $\frac{n - m}{2^k}$ olur.

$[r_k, s_k]$ aralıkları iç içedir ve genişlikleri 0'a iner. Gerçek sayıların tamlığı gereği (@rem:rexp-complete) bir $x$ sayısı hepsinin içinde yer alır. Sıralama kuralı gereği hem $b^x$ hem de $c$, $b^{r_k}$ ile $b^{s_k}$ arasındadır. $B = b^{n - m}$ alın. O zaman $b^{s_k - r_k} = B^{1/2^k}$ olur ve @prop:rexp-root-bound şunu verir:
$$ b^{s_k} - b^{r_k} = b^{r_k}\left(B^{1/2^k} - 1\right) \le b^{n} \cdot \frac{B - 1}{2^k}. $$
Bu genişlik her pozitif sayıdan küçük olur ve her küçük genişlikteki aralıkta yer alan iki sayı eşittir. Dolayısıyla $b^x = c$ olur.
:::

@fig:expf-bisection, $2^x = 5$ için ispatın ilk adımlarını gösterir. Arama $2^2 = 4 \le 5 \le 8 = 2^3$ ile başlar ve orta noktalar dört adım sonra $x$'i $2.3125$ ile $2.375$ arasında yakalar. Bölüm 7 bu sayıya bir ad verir: bu, $\log_2 5 \approx 2.3219$ logaritmasıdır. Okulda üstel fonksiyon $f: \mathbb{R} \to \mathbb{R}^+$, $f(x) = b^x$ biçiminde yazılır. Değer kümesi $\mathbb{R}^+$ olduğunda $f$ birebir ve örtendir, bu yüzden tersi vardır: logaritma fonksiyonu.

::: figure fig:expf-bisection {fig=s18-expf-bisection width=0.85}
$2^x = 5$ için @thm:expf-range ispatı. (a) $y = 5$ yatay doğrusu eğriyi, $x$ değeri 2 ile 3 arasında olan bir noktada keser. (b) Aralığı dört kez ikiye bölmek $[2, 3]$, $[2, 2.5]$, $[2.25, 2.5]$, $[2.25, 2.375]$ ve $[2.3125, 2.375]$ aralıklarını verir. Her biri bir öncekinin altına çizilmiştir. Noktalı doğru, yaklaşık $2.3219$ olan çözümü gösterir.
:::

## 0 ile 1 arasındaki tabanlar

$0 < b < 1$ için $b^x = \left(\frac{1}{b}\right)^{-x}$ fonksiyonu, tabanı 1'den büyük olan bir üstel fonksiyonun $y$ eksenine göre yansımasıdır (@def:rexp-small-base). Bu yüzden [[decreasing-function|azalan]] bir fonksiyondur, birebirdir ve görüntü kümesi yine bütün pozitif sayıların kümesidir. Yatay asimptotu olan $x$ ekseni sağ uçtadır.

::: proposition prop:expf-summary (Özellikler tablosu)
$b > 0$ ve $b \ne 1$ olsun ve $f(x) = b^x$ olsun.

| | $b > 1$ | $0 < b < 1$ |
|---|---|---|
| tanım kümesi | bütün gerçek sayılar | bütün gerçek sayılar |
| görüntü kümesi | bütün $y > 0$ | bütün $y > 0$ |
| $y$ eksenindeki nokta | $(0, 1)$ | $(0, 1)$ |
| sıralama | artan | azalan |
| $y = 0$ asimptotu | sol uçta | sağ uçta |
:::

::: proof
$b > 1$ sütunu @thm:expf-shape, @prop:expf-left ve @thm:expf-range sonuçlarıdır. $0 < b < 1$ sütunu, yükseklikleri koruyan ve solu sağa çeviren $y$ eksenine göre yansımadan elde edilir.
:::

::: check chk:expf-properties
1. $x \le -n$ olan her $x$ için $3^x < 0.001$ olacak biçimde bir $n$ doğal sayısı bulun. @prop:expf-left önermesini kullanın, sonra 3'ün kuvvetlerinin bir tablosuyla daha küçük bir $n$ bulun.
2. $5^x = -2$ denkleminin neden çözümü olmadığını ve $5^x = 2$ denkleminin neden tek bir çözümü olduğunu açıklayın.
3. $3^x = 20$ denkleminin çözümü hangi ardışık iki doğal sayı arasındadır? Bir ikiye bölme adımı yapın.
4. $b = 0.8$ için $f(x) = b^x$ artan mı, azalan mı? Asimptotu hangi taraftadır?
:::
