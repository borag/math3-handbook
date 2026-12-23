---
title: Moment üreten fonksiyonlar hakkındaki iki söz
source: content/P3-probability-theory/06-characteristic-functions/06-chf-mgf.md
source_hash: "b64b70c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1 cildi moment üreten fonksiyonlar hakkında iki olguyu kullandı ve ispatlarını bu bölüme bıraktı: mgf dağılımı belirler (@thm:mgf-uniqueness) ve mgf'lerin yakınsaması dağılımda yakınsamayı verir (@thm:mgf-continuity). Bu kısım ikisini de karakteristik fonksiyonlarla ispatlar. Önce bir örnek, mgf'nin neden $0$ yakınında sonlu olması gerektiğini ve momentlerin tek başına neden yetmediğini gösterir.

## Momentleri aynı olan ikizler

::: example ex:chf-lognormal-twins (Momentleri aynı olan iki dağılım)
$x > 0$ için $f(x) = \frac{1}{x \sqrt{2\pi}} e^{-(\log x)^2/2}$ lognormal yoğunluk olsun ve $a = \frac12$ alın. @ex:gf-lognormal içindeki akıl yürütmeye göre
$$ g(x) = f(x) \big( 1 + a \sin(2\pi \log x) \big) $$
fonksiyonu da bir yoğunluktur ve $k = 0, 1, 2, \ldots$ için aynı $\mathbb{E} X^k = e^{k^2/2}$ momentlerine sahiptir. Go programı $g$'nin momentlerini, $y = \log x$ değişkeninde orta nokta kuralıyla, $[-30, 30]$ üzerinde $200\,000$ adımla hesaplar. $k = 0, \ldots, 4$ için $1$, $1.648721$, $7.389056$, $90.017131$ ve $2980.957987$ bulur. Bunlar noktadan sonra altı basamağa kadar $e^{k^2/2}$ değerleridir. Yine de $f \ne g$ olur.
:::

@fig:chf-lognormal iki yoğunluğu çizer.

::: figure fig:chf-lognormal {fig=p3-chf-lognormal width=1.0 panels=2}
(a) Lognormal yoğunluk $f$ ve momentleri aynı olan ikizi $g = f \cdot (1 + \frac12 \sin(2\pi \log x))$. (b) $Y = \log X$ için aynı iki dağılım: standart normal yoğunluk ve aynı yoğunluğun $1 + \frac12 \sin(2\pi y)$ ile çarpımı.
:::

Lognormal dağılımda her $t > 0$ için $M(t) = \infty$ olur, çünkü $e^{tx}$, $f(x)$'in azalmasından daha hızlı büyür. Bu yüzden @thm:mgf-uniqueness uygulanamaz. Karakteristik fonksiyon neyin yanlış gittiğini gösterir. Onun $0$ noktasındaki Taylor serisi $\sum_k (it)^k e^{k^2/2} / k!$ serisidir ve terimleri hiçbir $t \ne 0$ için $0$'a yakınsamaz, çünkü $e^{k^2/2}$, $k!$'den daha hızlı büyür. Serinin yakınsaklık yarıçapı $0$'dır, bu yüzden momentler $\varphi$'yi yeniden kuramaz. @thm:chf-uniqueness gereğince iki dağılımın karakteristik fonksiyonları farklıdır, ama $0$ noktasındaki türevleri aynıdır.

## Teklik

::: proposition prop:chf-mgf-uniqueness (mgf dağılımı belirler)
$h > 0$ olsun ve $\lvert t \rvert < h$ için $M_X(t) = \mathbb{E} e^{tX} < \infty$ olsun. O zaman:

1. her gerçek $t_0$ noktasında $\varphi_X$, Taylor serisinin toplamıdır: $\lvert y \rvert < h$ için $\varphi_X(t_0 + y) = \sum_{k=0}^{\infty} \varphi_X^{(k)}(t_0) \, y^k / k!$;
2. ayrıca $(-h, h)$ üzerinde $M_Y = M_X$ ise $X$ ile $Y$ aynı dağılıma sahiptir.

Madde 2, @thm:mgf-uniqueness teoremini ispatlar.
:::

::: proof
1. $0 \le s < h$ için $e^{s \lvert X \rvert} \le e^{sX} + e^{-sX}$ olur, dolayısıyla $\mathbb{E} e^{s \lvert X \rvert} \le M_X(s) + M_X(-s) < \infty$ olur. $\lvert x \rvert^k \le k! \, s^{-k} e^{s \lvert x \rvert}$ olduğundan $X$'in bütün momentleri sonludur ve @thm:chf-moments, $\varphi_X^{(k)}(t_0) = \mathbb{E}[(iX)^k e^{it_0 X}]$ eşitliğini verir. $\lvert y \rvert < h$ olacak biçimde $y$'yi sabitleyin. @eq:chf-exp-series ve @lem:chf-complex-exp gereğince şu eşitlik geçerlidir:
$$ e^{i(t_0 + y)X} = \sum_{k=0}^{\infty} e^{it_0 X} \frac{(iyX)^k}{k!} , $$
ve her kısmi toplamın modülü en çok $\sum_k \lvert yX \rvert^k / k! = e^{\lvert y \rvert \lvert X \rvert}$ olur, bu da integrallenebilirdir. Baskın yakınsaklık teoremi (@thm:mct-dominated) gerçek ve sanal kısımlara uygulanırsa beklenen değeri terim terim alabiliriz:
$$ \varphi_X(t_0 + y) = \sum_{k=0}^{\infty} \frac{y^k}{k!} \mathbb{E}\big[(iX)^k e^{it_0 X}\big] = \sum_{k=0}^{\infty} \frac{\varphi_X^{(k)}(t_0)}{k!} y^k . $$

2. @thm:mgf-moments gereğince bütün $k$ için $\mathbb{E} X^k = M_X^{(k)}(0) = M_Y^{(k)}(0) = \mathbb{E} Y^k$ olur. Bu yüzden $\varphi_X^{(k)}(0) = i^k \mathbb{E} X^k = \varphi_Y^{(k)}(0)$ olur ve 1. madde $t_0 = 0$ için $(-h, h)$ üzerinde $\varphi_X = \varphi_Y$ verir. Şimdi bir açık $J$ aralığında $\varphi_X = \varphi_Y$ olduğunu varsayın. Her $t_0 \in J$ noktasında bütün türevler aynıdır, bu yüzden $t_0$ için 1. madde $(t_0 - h, t_0 + h)$ üzerinde $\varphi_X = \varphi_Y$ verir. $t_0$'ı $J$'nin uçlarından $h/2$ uzaklıkta içeride seçmek aralığı her uçta $h/2$ kadar uzatır. Bunu yineleyin; $\varphi_X = \varphi_Y$ bütün $\mathbb{R}$ üzerinde geçerli olur. @thm:chf-uniqueness gereğince $X$ ile $Y$ aynı dağılıma sahiptir.
:::

İspatın bu adımı bir tür analitik devamdır: küçük bir aralıktaki değerler bütün türevleri belirler ve seri onları daha öteye taşır. Lognormal dağılımda, örneğin gösterdiği gibi, 1. madde $t_0 = 0$ noktasında bozulur.

## Süreklilik

::: proposition prop:chf-mgf-continuity (mgf'ler için süreklilik teoremi)
$t_0 > 0$ olsun ve $Z, Z_1, Z_2, \ldots$ rastgele değişkenlerinin mgf'leri $(-t_0, t_0)$ üzerinde sonlu olsun; her $t \in (-t_0, t_0)$ için $M_{Z_n}(t) \to M_Z(t)$ olsun. O zaman $Z_n \Rightarrow Z$ olur. Bu, @thm:mgf-continuity teoremini ispatlar.
:::

::: proof
$0 < s < t_0$ olacak biçimde $s$'yi sabitleyin. $M_{Z_n}(s)$ ve $M_{Z_n}(-s)$ dizileri yakınsar, dolayısıyla bir $C$ ile sınırlıdırlar.

Adım 1: sıkılık. Markov eşitsizliği (@thm:markov-inequality) $e^{sZ_n}$ ve $e^{-sZ_n}$ için uygulanırsa şu bulunur:
$$ \mathbb{P}(\lvert Z_n \rvert > a) \le \mathbb{P}(e^{sZ_n} > e^{sa}) + \mathbb{P}(e^{-sZ_n} > e^{sa}) \le 2C e^{-sa} , $$
bu da $a \to \infty$ iken $n$'ye göre düzgün olarak $0$'a yakınsar.

Adım 2: limit. Bir alt dizi boyunca $Z_{n_k} \Rightarrow W$ olsun. $0 < \lvert t \rvert < s$ olacak biçimde $t$'yi sabitleyin ve $p = s / \lvert t \rvert > 1$ alın. O zaman, $t$'nin işaretiyle, $\mathbb{E}\big[(e^{tZ_n})^p\big] = M_{Z_n}(\pm s) \le C$ olur. @prop:pexp-bounded-lp-ui gereğince $e^{tZ_n}$ değişkenleri düzgün integrallenebilirdir. Sürekli dönüşüm teoremi (@thm:wconv-mapping) gereğince $e^{tZ_{n_k}} \Rightarrow e^{tW}$ olur ve @prop:wconv-ui-means gereğince şu bulunur:
$$ M_W(t) = \lim_k \mathbb{E} e^{tZ_{n_k}} = \lim_k M_{Z_{n_k}}(t) = M_Z(t) . $$
Böylece $(-s, s)$ üzerinde $M_W = M_Z$ olur ve @prop:chf-mgf-uniqueness gereğince $W$, $Z$'nin dağılımına sahiptir. Zayıf yakınsak her alt dizinin limiti aynıdır, bu yüzden @prop:wconv-tight-real, $Z_n \Rightarrow Z$ sonucunu verir.
:::

Böylece P1'deki merkezî limit teoreminin moment üreten fonksiyonlu ispatları tamamlanmış olur. Bu ispatlar $M$'nin $0$ yakınında sonlu olmasını ister. Karakteristik fonksiyon böyle bir koşul istemez ve sonraki kısım merkezî limit teoremini yalnızca sonlu varyansla ispatlar.

::: check chk:chf-mgf
1. $e^{k^2/2}/k!$ neden $0$'a yakınsamaz?
2. @prop:chf-mgf-continuity ispatında $\lvert t \rvert$ neden $s$'den küçük olmalıdır?
3. Üstel dağılımda $t < 1$ için $M(t) = 1/(1 - t)$ olur. @prop:chf-mgf-uniqueness için $h$ değerini ve $\varphi(t) = 1/(1 - it)$ fonksiyonunun $t_0 = 0$ noktasındaki Taylor serisinin yarıçapını bulun.
:::
