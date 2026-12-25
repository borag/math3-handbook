---
title: "Çözümler"
source: content/N16-ergodic-theory/05-invariant-measures/solutions.md
source_hash: "e7163d3a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:uqe-opening
1. $F(x, y) = (x + \alpha, y + x + \alpha)$ dönüşümünü ve $(0, 0)$ noktasını alın. $F^n(0, 0) = (n\alpha, \frac{n(n+1)}{2}\alpha)$ ise sonraki ikinci koordinat $\frac{n(n+1)}{2}\alpha + (n + 1)\alpha = \frac{(n+1)(n+2)}{2} \alpha$ olur.
2. $\alpha = \log_{10} 2$ sayısı irrasyoneldir, ama $\log_{10} 10 = 1$'dir. $\alpha = 1$ için $(0, 0)$'ın yörüngesi tek bir noktadır ve $F$ birçok ölçüyü korur.
3. Örneğin $\frac12(\delta_0 + \delta_{1/2})$ ve $m$.
:::

::: answer chk:uqe-measures
1. $Tx = \frac x2$ için her $x$'te $T^n x \to 0$ olur, dolayısıyla $\int f \, d\mu = \int f \circ T^n \, d\mu \to f(0)$'dır. Demek ki $M(X, T) = \{\delta_0\}$'dır. Birim dönüşüm her ölçüyü korur, dolayısıyla $M(X, T)$, $p_i \ge 0$ ve toplamı $1$ olan bütün $(p_1, p_2, p_3)$ ağırlıklarından oluşur; bu bir üçgendir.
2. Hayır, bu bir uç nokta değildir. $E$, @thm:uqe-extreme içindeki küme, yani $1_B$'nin ortalamalarının $\mu(B)$'ye yakınsadığı noktaların kümesi olsun. Bu küme değişmezdir, $T^{-1}E = E$, ve ölçüsü $\frac12$'dir.
3. $2$ tabanında normal olan sayıların kümesi ya da $\mathbb{T} \setminus \{0\}$.
:::

::: answer chk:uqe-generic
1. $1, 2, 4, \dots$ yerlerinden $N$'yi aşmayanların sayısı en çok $1 + \log_2 N$ olduğundan $0$ sembolünün oranı $0$'a yakınsar. $0$ içeren, $l$ uzunluğundaki bir kelimenin oranı da $0$'dır. Demek ki $x$, $\delta_{111\ldots}$ için jeneriktir. Kaydırılmış hiçbir $\sigma^n x$ dizisi $111\ldots$ değildir, dolayısıyla yörünge her zaman $U$'dadır ve $\delta_{111\ldots}(U) = 0$'dır. $U$'nun sınırı $111\ldots$ noktasıdır ve ölçüsü $1$'dir. Demek ki lemmanın varsayımı sağlanmaz.
2. @cor:sw-separable için: $C(X)$ uzayının sayılabilir ve yoğun bir kümesi vardır. Fonksiyonların düzgün sınırı da bunu kullanır.
3. $n$ sıfır ve ardından $n$ birden oluşan $0^n 1^n$ periyodunu alın. $0^l$ ya da $1^l$ olan, $l$ uzunluğundaki bir $w$ kelimesi için $[w]$'nin ölçüsü, $l \le n$ için $\frac{n - l + 1}{2n}$'dir ve bu $\frac12$'ye yakınsar. $l$ uzunluğundaki öbür kelimelerin her biri bir periyotta en çok $2(l - 1)$ kez bulunur ve ölçüsü $0$'a yakınsar.
:::

::: answer chk:uqe-groups
1. Grup değişmeli değildir. @thm:uqe-group-rotation gereğince ergodik bir dönme grubu değişmeli yapar. Ya da doğrudan: bir elemanın kuvvetleri en çok üç tanedir.
2. $\tau(2201\ldots) = 0011\ldots$'dir, çünkü iki $2$ basamağı $0$ olur ve üçüncü basamağa elde verir. $222\ldots$ noktası $000\ldots$'a gönderilir.
3. Hayır. $k = (-2, 2)$ için $k \cdot \alpha = 1$ elde ederiz. $e_k(x) = e^{2\pi i(2x_2 - 2x_1)}$ fonksiyonu süreklidir, değişmezdir ve sabit değildir.
:::

::: answer chk:uqe-skew
1. O zaman $c$ sabit bir vektördür ve $F$, $\mathbb{T}^d$'nin bu vektör kadar dönmesidir. Teorem, simidin $m$ için ergodik olan bir dönmesinin tek türlü ergodik olduğunu söyler. Bu, @thm:uqe-group-rotation teoreminin bir parçasıdır.
2. İkinci adımda: $\pi_*\rho$ görüntüsü $M(X, T)$'dedir ve bu kümenin biricik elemanı $\nu$'dür.
3. Evet, $T = R_{\sqrt2}$ ve $c = \sqrt3$ sabitiyle. @ex:uqe-torus gereğince tek türlü ergodiktir.
:::

::: answer chk:uqe-weyl
1. $\alpha = 3! \cdot \frac{\sqrt2}{6} = \sqrt2$.
2. Evet, $n$'nin $\sqrt5$ katsayısı irrasyoneldir. İspat $j = 1$ ve $s = 3$ alır.
3. $n! \, e$ sayıları, $n$'nin bir polinomunun değerleri değildir.
:::

::: answer chk:uqe-substitutions
1. Hayır. $0$ harfi $\zeta^n(1) = 1$ içinde bulunmaz. Bulunan kelimeler $1^l$ ve $01^l$'dir. İki yönlü bir dizide bir $0$'ın önünde bir harf olurdu, ama bu kelimelerin hiçbirinde ilk yerden sonraki bir yerde $0$ yoktur. Demek ki $\dots 111 \dots$ sabit dizisi böyle olan biricik dizidir.
2. Her $b$'den sonra $a$ gelir, dolayısıyla $\mu([ba]) = \mu([b]) = 1 - \frac1r = \frac{1}{r^2}$, aynı biçimde $\mu([ab]) = \frac{1}{r^2}$ olur. Geri kalan $\mu([aa]) = \mu([a]) - \mu([ab]) = \frac1r - \frac{1}{r^2} = \frac{1}{r^3} = 0.2360\ldots$'dır.
3. $0111$ kelimesi bulunmaz, dolayısıyla her $011$'den sonra $0$ gelir. Buradan $\mu([0110]) = \frac16$ olur.
:::

::: answer chk:uqe-not-unique
1. $T^{-1}K$ kümesi kapalıdır ve $\mu(T^{-1}K) = \mu(K) = 1$'dir, dolayısıyla $K \subseteq T^{-1}K$ ve $T(K) \subseteq K$ olur. Minimal bir $Y$ kümesi, @prop:uqe-set gereğince bir değişmez ölçü taşır ve bu $\mu$'dür. Demek ki $\mu(Y) = 1$ ve $K \subseteq Y$'dir. $Y$ minimal, $K$ ise boş olmayan, kapalı ve değişmez olduğundan $K = Y$ olur.
2. $A_1 = 0001$'de oran $\frac14$, $B_1 = 0111$'de $\frac34$'tür. $A_2$'de oran $\frac14(3 \cdot \frac14 + \frac34) = \frac38$, $B_2$'de ise $\frac14(\frac14 + 3 \cdot \frac34) = \frac58$'dir.
3. $g$'nin grafiği, $F(x, g(x)) = (x + \alpha, g(x + \alpha))$ olan kapalı bir kümedir. Demek ki değişmezdir, boş değildir ve simidin tamamı değildir.
:::

::: answer chk:uqe-computing
1. $ab$'den $\zeta(ab) = aba$ elde ederiz; ilk iki yerdeki kelimeler $ab, ba$'dır, dolayısıyla ilk tabloda $ab$ ve $ba$ birer kez vardır. $ba$'dan $\zeta(ba) = aab$ elde ederiz; ilk yerdeki kelime $aa$'dır. Demek ki ikinci tabloda $ab$, $ba$ ve $aa$ birer kez vardır. $2$ uzunluğundaki bütün kelimeler bunlardır.
2. Her birinin $2$ kelimelik bir sırası olan $6$ kelime ve $10$ tekrar vardır. Bunlar en çok $120$ kelimedir; buna karşılık $\zeta^{10}(0)$'ın $1024$ sembolü vardır.
3. Yörünge, $\lvert \alpha' - \alpha \rvert < 2^{-64}$ olan bir $\alpha'$ rasyonel sayısı için $F$'nin kesin yörüngesidir. $n \le 10^6$ numaralı noktalarının gerçek noktalara uzaklığı $10^{-7}$'den küçüktür. Periyot ancak çok daha büyük zamanlarda kendini gösterir.
:::

## Çözümler

::: solution exr:uqe-permutation
Bir ölçü, $p_x \ge 0$ ve toplamı $1$ olan ağırlıklarla verilir. Ancak ve ancak her $x$ için $p_{Tx} = p_x$ ise, yani $p$, $T$'nin her döngüsü üzerinde sabitse değişmezdir. $C_1, \dots, C_r$ döngüler olsun ve $\nu_i$, $C_i$'nin her noktasındaki kütlesi $\frac{1}{\lvert C_i \rvert}$ olan ölçü olsun. O zaman $M(X, T)$, $s_i \ge 0$ ve $\sum s_i = 1$ olan $\sum s_i \nu_i$'lerin kümesidir. $s_i = \mu(C_i)$ sayılarını $\mu$ belirler, dolayısıyla bu, $r$ köşesi $\nu_i$'ler olan bir simplekstir. Ergodik ölçüler bunlardır. $T$, ancak ve ancak tek bir döngüsü varsa tek türlü ergodiktir.
:::

::: solution exr:uqe-three-ergodic
Örneğin $\delta_0$, $\frac12(\delta_{1/3} + \delta_{2/3})$ ve $m$. İlk ikisinin her biri bir döngü üzerindedir, dolayısıyla değişmez bir küme döngüyü ya içerir ya da ona hiç değmez ve bu ölçüler ergodiktir. $m$ için bkz. @prop:mps-doubling. @thm:uqe-extreme gereğince bunların herhangi ikisi karşılıklı tekildir. Doğrudan: $\{0\}$, $\{\frac13, \frac23\}$ kümeleri ve çemberin geri kalanı ayrıktır ve her ölçünün kütlesi bunlardan biri üzerinde $1$'dir.
:::

::: solution exr:uqe-fibonacci-word
$\zeta^5(a) = abaababaabaab$'dir ve daha uzun kelimeler bununla başlar. İlk on harf $abaababaab$'dir. Bunların altısı $a$'dır, dolayısıyla oran $0.6$'dır. Limit $\frac1r = 0.6180\ldots$'dır.
:::

::: solution exr:uqe-torus-rotation
Hayır. $k = (2, -1)$ için $k \cdot \alpha = 2\sqrt2 - 2\sqrt2 = 0$'dır. $e_k(x) = e^{2\pi i (2x_1 - x_2)}$ fonksiyonu süreklidir, değişmezdir ve sabit değildir. @ex:uqe-torus gereğince dönme $m$ için ergodik değildir ve tek türlü ergodik değildir. Her yörünge bir $2x_1 - x_2 = \text{sabit}$ kapalı eğrisi üzerinde kalır.
:::

::: solution exr:uqe-constant-limit
$T$ tek türlü ergodik olsun. @thm:erg-unique-uniform gereğince ortalamalar, üstelik düzgün olarak, $c(f) = J(f)$'ye yakınsar.

Tersine, her $x$ için $A_N f(x) \to c(f)$ olsun. $\mu \in M(X, T)$ olsun. O zaman her $N$ için $\int A_N f \, d\mu = \int f \, d\mu$ ve $\lvert A_N f \rvert \le \lVert f \rVert_\infty$ olur. Baskın yakınsaklık gereğince $\int f \, d\mu = c(f)$'dir. Demek ki bütün $f \in C(X)$ fonksiyonlarının integralleri belirlidir ve $\mu$, @prop:uqe-set gereğince boş olmayan $M(X, T)$'nin biricik elemanıdır. İlk kısma göre yakınsama düzgündür. Demek ki bütün sürekli fonksiyonların ortalamaları her noktada sabitlere yakınsıyorsa düzgün yakınsar.
:::

::: solution exr:uqe-no-limit
Bir $j \ge 0$ için $4^j \le n + 1 < 2 \cdot 4^j$ ise $x_n = 1$, değilse $x_n = 0$ olsun. $f = 1_{[1]}$ fonksiyonu $\Sigma_2$ üzerinde süreklidir. @ex:bkh-blocks gereğince $x$'teki ortalamalarının limiti $N = 4^{j+1} - 1$ boyunca $\frac13$, $N = 2 \cdot 4^j - 1$ boyunca $\frac23$'tür. Demek ki $x$ hiçbir ölçü için jenerik değildir.

İlk $N$ sembol arasında $0$ ile $1$ arasındaki geçişlerin sayısı en çok $2 + 2\log_4 N$'dir. Demek ki sabit olmayan bir kelimenin oranı $0$'a yakınsar ve $1^l$ kelimesinin limit oranı, her alt dizi boyunca, $1$'inkiyle aynıdır. Buradan iki limit $\frac23 \delta_{000\ldots} + \frac13 \delta_{111\ldots}$ ve $\frac13 \delta_{000\ldots} + \frac23 \delta_{111\ldots}$'dir.
:::

::: solution exr:uqe-odometer-mixing
Odometre @prop:uqe-odometer gereğince minimaldir. $f(x) = (-1)^{x_0}$ olsun. $\tau$ dönüşümü ilk basamağı her zaman değiştirir, dolayısıyla $f \circ \tau = -f$'dir. Bu $f$, $-1$ özdeğeri için bir özfonksiyondur ve hemen her yerde bir sabite eşit olan bir fonksiyon değildir, çünkü $[0]$ ve $[1]$ silindirlerinin her ikisinin de ölçüsü $\frac12$'dir. @thm:wmx-eigenfunctions gereğince $\tau$ zayıf karıştırıcı değildir.

$e^{2\pi i/8}$ için, $r_3(x) = x_0 + 2x_1 + 4x_2$ olmak üzere $f(x) = e^{2\pi i r_3(x) / 8}$ alın. $r_3(x)$, $8$ modülünde bir sayı olduğundan bu iyi tanımlıdır ve $8$ modülünde $r_3(\tau(x)) = r_3(x) + 1$'dir.
:::

::: solution exr:uqe-powers-of-three
$3$ sayısı $10$'un bir kuvveti değildir. @cor:uqe-leading-digits gereğince $1$ basamağının limit oranı $\log_{10} 2 = 0.3010\ldots$'dur. $1000$ sayı için yasa $301.0, 176.1, 124.9, 96.9, 79.2, 66.9, 58.0, 51.2, 45.8$ verir. Farklar, bir ondalık basamağa yuvarlandıktan sonra $8.0, -3.1, 7.1, -8.9, -8.2, 7.1, 6.0, -0.2, -7.8$'dir. En büyüğü $4$ basamağına aittir.
:::

::: solution exr:uqe-thue-morse-matrix
1. Her harf $\zeta(0) = 01$'de bir kez ve $\zeta(1) = 10$'da bir kez bulunur. Demek ki $Q$'nun dört elemanının hepsi $1$'dir. Özdeğerler $2$ ve $0$'dır, toplamı $1$ olan Perron vektörü de $(\frac12, \frac12)$'dir. Her iki harfin sıklığı $\frac12$'dir.
2. $\zeta(w)$'nin $0$ ve $1$ yerlerindeki kelimeleri alırız:
$$ 001 \to 010, 101 \qquad 010 \to 011, 110 \qquad 011 \to 011, 110 $$
$$ 100 \to 100, 001 \qquad 101 \to 100, 001 \qquad 110 \to 101, 010 . $$
Altı kelimenin her biri sağda tam iki kez bulunur. Demek ki $Q_3$'ün her satırının toplamı $2$'dir ve bütün elemanları $\frac16$ olan vektör $Q_3 p = 2p$'yi sağlar. Bu vektör pozitiftir ve toplamı $1$'dir, dolayısıyla Perron vektörüdür ve @thm:uqe-substitution ispatı gereğince elemanları sıklıklardır.
:::

::: solution exr:uqe-uncountable
$0 < p < 1$ için $\beta_p$, $\Sigma_2$ üzerinde basamakları bağımsız ve $1$'in olasılığını $p$ yapan ölçü olsun. Kaydırma $\beta_p$ için ergodiktir (@prop:mps-bernoulli-ergodic). $\pi(x) = \sum_{i \ge 0} x_i 2^{-i-1} \bmod 1$ olsun. Bu $\Sigma_2 \to \mathbb{T}$ dönüşümü süreklidir ve $T$ ikiye katlama dönüşümü için $\pi \sigma = T \pi$'dir. $\mu_p = \pi_* \beta_p$ olsun.

$\mu_p(T^{-1}A) = \beta_p(\sigma^{-1}\pi^{-1}A) = \beta_p(\pi^{-1}A) = \mu_p(A)$ olduğundan $T$ dönüşümü $\mu_p$'yi korur. $T^{-1}A = A$ ise $\sigma^{-1}(\pi^{-1}A) = \pi^{-1}A$ olur, dolayısıyla $\mu_p(A) = \beta_p(\pi^{-1}A)$ ya $0$ ya da $1$'dir. Demek ki $\mu_p$ ergodiktir. $\pi^{-1}[\frac12, 1)$ kümesi, iki nokta farkıyla $[1]$'dir ve noktaların $\beta_p$ için ölçüsü $0$'dır. Demek ki $\mu_p([\frac12, 1)) = p$'dir ve farklı $p$'ler farklı ölçüler verir. Bunlardan sayılamaz çoklukta vardır.
:::

::: solution exr:uqe-circle-homeo
1. $\mu(\{x\}) = s > 0$ olsun. $f$ birebir olduğundan ve $\mu$'yü koruduğundan her $f^n(x)$ noktasının kütlesi $s$'dir. Toplam kütle $1$'dir, dolayısıyla $x$'in yörüngesi sonludur ve $f$'nin bir periyodik noktası vardır. O zaman dönme sayısı @thm:rotn-rational gereğince rasyoneldir; bu bir çelişkidir.
2. Noktaların ölçüsü $0$ olduğundan $x \mapsto \mu([0, x))$ fonksiyonu $[0, 1)$ üzerinde süreklidir. $x \to 1$ iken $1$'e yakınsar, dolayısıyla $h$ çember üzerinde süreklidir. $f$ yönü koruduğundan $[0, x)$ yayını, ölçüsü aynı olan $[f(0), f(x))$ yayına gönderir. Demek ki $1$ modülünde $h(f(x)) - h(f(0)) = \mu([f(0), f(x))) = h(x)$ olur. Buradan, $\beta = h(f(0))$ ile $h \circ f = R_\beta \circ h$ çıkar. $\beta = \rho$ olduğunu gösteriyoruz. $\tilde f$, $f$'nin $\mathbb{R}$'ye bir yükseltmesi, $\tilde h$ de $h$'nin $\tilde h(0) = 0$ olan yükseltmesi olsun. Bu azalmayandır ve $\tilde h(x + 1) = \tilde h(x) + 1$'dir, dolayısıyla $\lvert \tilde h(x) - x \rvert \le 1$ olur. Her $x$ için $\tilde h(\tilde f(x)) = \tilde h(x) + \tilde\beta$ olan ve $1$ modülünde $\tilde\beta \equiv \beta$ olan bir $\tilde\beta$ sayısı vardır. Demek ki $\tilde f^n(0) = n\tilde\beta$ eşitliği en çok $1$ hatayla geçerlidir ve $\frac1n \tilde f^n(0) \to \tilde\beta$ olur. Bu limit, $1$ modülünde, dönme sayısıdır.
3. $h$ bir homeomorfizma ise $f = h^{-1} R_\rho h$ olur. $R_\rho$'nun yörüngeleri yoğundur, dolayısıyla $f$'ninkiler de yoğundur ve $f$ minimaldir. $h$ bir homeomorfizma değilse, kompakt bir uzayda sürekli ve örten olduğundan, birebir değildir. $\tilde h$ azalmayan olduğundan bir açık $I$ yayı üzerinde sabittir ve $\mu(I) = 0$'dır. $K$, $\mu(K) = 1$ olan en küçük kapalı küme olsun. Bu küme $I$ ile kesişmez. $\mu(f^{-1}K) = 1$ olduğundan $K \subseteq f^{-1}K$, dolayısıyla $f(K) \subseteq K$ olur. Demek ki $f$ minimal değildir.
:::

::: solution exr:uqe-linear-term
$\alpha$ rasyonelse $n^2\alpha$, $1$ modülünde sonlu sayıda değer alır ve eşit dağılımlı değildir. Demek ki $\alpha$ irrasyoneldir. @ex:uqe-squares-again gereğince $F(x, y) = (x + \alpha, y + 2x + \alpha)$ dönüşümü tek türlü ergodiktir. Tümevarımla $F^n(x, y) = (x + n\alpha, y + 2nx + n^2\alpha)$ olur. $(\frac\beta2, 0)$'dan başlarız ve ikinci koordinat olarak $n^2\alpha + n\beta$ elde ederiz. $l \ne 0$ ile $f(x, y) = e^{2\pi i l y}$ olsun. O zaman
$$ \frac1N \sum_{n < N} e^{2\pi i l(n^2\alpha + n\beta)} = A_N f(\tfrac\beta2, 0) . $$
@thm:erg-unique-uniform gereğince simit üzerinde $A_N f \to \int f \, dm = 0$ yakınsaması düzgündür. Demek ki $\beta$ üzerinden supremum $0$'a yakınsar. Weyl ölçütü (@thm:erg-weyl) gereğince her $\beta$ için $n^2\alpha + n\beta$, $1$ modülünde eşit dağılımlıdır.
:::

::: solution exr:uqe-word-count
Dilin $l$ uzunluğundaki her kelimesi, @thm:uqe-substitution ispatının ilk adımı gereğince, bütün büyük $i$'ler ve her iki $a$ harfi için $\zeta^i(a)$ içinde bulunur.

1. $2^n \ge l$ ve $2^n < 2l$ olan bir $n \ge 0$ seçin. $l$ uzunluğundaki bir $u$ kelimesi, uzunluğu $2^n$ olan blokların bir sırası olan $\zeta^i(a) = \zeta^n(\zeta^{i-n}(a))$ içinde bulunur. Dilin her kelimesi, dilin içinde sağa doğru sürdürülebilir, dolayısıyla $u$'nun son blokta başlamadığını varsayabiliriz. Demek ki $u$, dilin bir $bc$ kelimesi için $\zeta^n(bc)$'nin içindedir ve ilk blokta başlar. En çok $4$ tane $bc$ kelimesi ve $2^n$ yer vardır. Buradan $P(l) \le 4 \cdot 2^n < 8l$ çıkar.
2. $l \ge 4$ olsun. $l$ uzunluğundaki bir $u$ kelimesi, dildeki bir $z$ için $\zeta(z)$ içinde bulunur ve numarası çift ya da tek sayı olan bir yerde başlar. Her ikisini de yapabildiğini varsayalım. Çift numaralı bir yerde başlarsa $u_0 \ne u_1$ ve $u_2 \ne u_3$ olur. Tek numaralı bir yerde başlarsa $u_1 \ne u_2$ olur. Demek ki $u$, $0101$ ya da $1010$ ile başlar. Tek numaralı bir yerden başlayınca bunlar $\zeta(111)$'den ya da $\zeta(000)$'dan gelir, ama $111$ ve $000$ dilde değildir. Demek ki her $u$'nun yalnız bir paritesi vardır.
$l = 2j$ olsun. Çift numaralı yerde başlayan kelimeler $\lvert z \rvert = j$ olan $\zeta(z)$'lerdir ve bunlardan $P(j)$ tane vardır. Tek numaralı yerde başlayanlar, $\lvert z \rvert = j + 1$ olan $\zeta(z)$ kelimelerinin ilk ve son sembolü atılmış hâlleridir. Bir bloğun bir sembolü bloğu belirlediğinden $u$ kelimesi $z$'yi belirler. Demek ki bunlardan $P(j + 1)$ tane vardır. $l = 2j + 1$ olsun. Çift numaralı yerde başlayan kelimeler, $\lvert z \rvert = j + 1$ olan $\zeta(z)$'lerin son sembolü atılmış hâlleri, tek numaralı yerde başlayanlar ise $\zeta(z)$'lerin ilk sembolü atılmış hâlleridir. Her iki türden de $P(j + 1)$ kelime vardır.
3. $P(1) = 2$'dir ve $2$ uzunluğundaki dört kelimenin hepsi $01101001$ içinde bulunur, dolayısıyla $P(2) = 4$'tür. $000$ ve $111$ kelimeleri bulunmaz, öbür altısı bulunur, dolayısıyla $P(3) = 6$'dır. 2\. madde gereğince $P(4) = 4 + 6 = 10$, $P(5) = 2 \cdot 6 = 12$, $P(6) = 6 + 10 = 16$, $P(7) = 2 \cdot 10 = 20$ ve $P(8) = 10 + 12 = 22$ olur.
:::

::: solution exr:uqe-skew-k
$f \in L^2(m)$, $f \circ F = f$ olsun ve Fourier katsayıları $c_{(a, b)}$ olsun. $e_{(a, b)} \circ F = e^{2\pi i a \alpha} e_{(a + kb, \, b)}$ olduğundan $c_{(a + kb, b)} = e^{2\pi i a \alpha} c_{(a, b)}$ elde ederiz. $b \ne 0$ ise $j \ge 0$ olan $(a + jkb, b)$ vektörlerinin hepsi birbirinden farklıdır ve katsayılarının modülü aynıdır. Karelerin toplamı sonludur, dolayısıyla $c_{(a, b)} = 0$'dır. $b = 0$ ve $a \ne 0$ ise $c_{(a, 0)} = e^{2\pi i a \alpha} c_{(a, 0)}$ eşitliği, $\alpha$ irrasyonel olduğundan, $c_{(a, 0)} = 0$ verir. Demek ki $f$ sabittir ve $m$ ergodiktir. $R_\alpha$ dönmesi tek türlü ergodiktir, dolayısıyla $F$, @thm:uqe-furstenberg gereğince tek türlü ergodiktir ve $m$ onun biricik değişmez ölçüsüdür.
:::

::: solution exr:uqe-minimal-torus
$\delta_i = 100^{-i}$ olsun. $g_i$ çadırının eğimleri, $s_i = \frac{2q_i}{\delta_i}$ olmak üzere $\pm s_i$'dir ve $g_i \ne 0$ olan kümenin ölçüsü en çok $\delta_i$'dir. $q_i$, $q_{i+1}$'i böldüğünden $q_i \sum_{j \le i} \frac{1}{q_j}$ bir tam sayıdır. Geri kalan $\alpha_i = \sum_{j > i} \frac{1}{q_j}$, $0 < \alpha_i < \frac{2}{q_{i+1}}$ koşulunu sağlar. $\alpha$ sayısı irrasyoneldir: $b \ge 1$ için $b\alpha$ bir tam sayıysa her $i$ için $b q_i \alpha_i$ bir tam sayıdır, ama kesin olarak $0$ ile $2b \cdot 1000^{-i-1}$ arasındadır.

1. $\sum_i \delta_i < \infty$'dur, dolayısıyla hemen hemen her $x$ için $g_i(x) \ne 0$ yalnızca sonlu sayıda $i$ için olur (@prop:mct-borel-cantelli). Demek ki $G$ hemen her yerde sonludur. $g_i$ fonksiyonunun periyodu $\frac{1}{q_i}$'dir, dolayısıyla $g_i(x + \alpha) = g_i(x + \alpha_i)$ ve
$$ \lVert g_i \circ R_\alpha - g_i \rVert_\infty \le s_i \alpha_i \le \frac{2 q_i}{\delta_i} \cdot \frac{2}{q_{i+1}} = \frac{4 \cdot 100^i}{1000^{i+1}} \le 10^{-i} . $$
Demek ki seri sürekli bir $c$'ye düzgün yakınsar ve hemen her yerde $c(x) = G(x + \alpha) - G(x)$ olur. $c$'yi $1$ modülünde kullanırız.
2. $y - G(x) \bmod 1$ fonksiyonu simitte hemen her yerde tanımlıdır ve hemen her yerde $F$ altında değişmezdir. Bu fonksiyonun $[0, \frac12)$'de olduğu kümenin ölçüsü, önce $y$'ye göre integral alınınca, $\frac12$'dir. Demek ki $F$, $m$ için ergodik değildir (@thm:mps-ergodic-forms). $F$ tek türlü ergodik olsaydı biricik ölçüsü $m$ olurdu ve @thm:uqe-extreme gereğince bu ergodik olurdu. Demek ki $F$ tek türlü ergodik değildir.
3. $Y \ne \mathbb{T}^2$, $F$'nin bir minimal kümesi olsun; bu, @prop:erg-minimal-exists gereğince vardır. İlk koordinata izdüşümü kapalıdır ve $R_\alpha$ altında değişmezdir, dolayısıyla $\mathbb{T}$'dir. $V_t(x, y) = (x, y + t)$ ve $H = \{ t : V_t Y = Y \}$ olsun. Bu, $\mathbb{T}$'nin kapalı bir alt grubudur. $V_t$, $F$ ile değişmeli olduğundan $V_t Y$ kümesi de minimaldir, dolayısıyla $Y$'ye eşittir ya da $Y$ ile ayrıktır. $(x, y), (x, y') \in Y$ ise $V_{y' - y}Y$, $Y$ ile kesişir, dolayısıyla $y' - y \in H$ olur. Böylece $Y \cap (\{x\} \times \mathbb{T}) = \{x\} \times (y + H)$'dir. $H = \mathbb{T}$ ise $Y = \mathbb{T}^2$ olur; bunu dışlamıştık. Demek ki $H$, eleman sayısı bir $l$ olan sonlu bir gruptur, $H = \{0, \frac1l, \dots, \frac{l-1}{l}\}$. O zaman $(x, y) \in Y$ için $h(x) = l y$ iyi tanımlıdır. Grafiği, kompakt $Y$ kümesinin $(x, y) \mapsto (x, ly)$ altındaki görüntüsüdür, dolayısıyla kapalıdır ve $h$ süreklidir. $F(Y) \subseteq Y$ olduğundan $h(x + \alpha) = h(x) + l \, c(x)$'tir. Demek ki $h - lG \bmod 1$, hemen her yerde $R_\alpha$ altında değişmezdir ve @thm:mps-rotation gereğince hemen her yerde bir sabittir. Sabiti $h$'den çıkarırız.
4. $\lVert t \rVert_{\mathbb{Z}}$, $t$'nin en yakın tam sayıya uzaklığı olsun. $i$'yi sabit tutun ve $G_1 = \sum_{j < i} g_j$ ile $G_2 = \sum_{j > i} g_j$ olmak üzere $G = G_1 + g_i + G_2$ yazın. $G_2 \ne 0$ olan $E$ kümesinin ölçüsü en çok $\sum_{j > i} \delta_j = \frac{\delta_i}{99}$'dur. Çember, uzunluğu $\frac{1}{q_i}$ olan $q_i$ yayın, yani $g_i$'nin periyotlarının birleşimidir. Demek ki bunlardan biri, ona $J$ diyelim, $m(E \cap J) \le \frac{\delta_i}{99 q_i}$ koşulunu sağlar.
$J$ içinde $P$, $\lVert l g_i(x) - \frac12 \rVert_{\mathbb{Z}} \le \frac18$ olan küme olsun. Çadırın her yanında $l g_i$, $0$'dan $l$'ye ya da geriye doğrusal gider, dolayısıyla $P$ çadırın dörtte biridir ve $m(P) = \frac{\delta_i}{4q_i}$'dir. $Z$, $g_i = 0$ olan küme olsun; o zaman $m(Z) = \frac{1 - \delta_i}{q_i}$'dir. İkisi de $m(E \cap J)$'den büyüktür. Demek ki $1$ modülünde $h(x) = l G(x)$ ve $h(x') = l G(x')$ olan $x \in P \setminus E$ ve $x' \in Z \setminus E$ noktaları vardır. O zaman
$$ \lVert h(x) - h(x') \rVert_{\mathbb{Z}} \ge \lVert l g_i(x) \rVert_{\mathbb{Z}} - l \, \lvert G_1(x) - G_1(x') \rvert \ge \frac38 - \frac{l}{q_i} \sum_{j < i} s_j . $$
$j < i$ için $s_j \le s_{i-1} = 2q_{i-1} 100^{i-1}$'dir, dolayısıyla son toplamın $q_i$'ye bölümü en çok $(i - 1) \cdot 2 \cdot 100^{i-1} \cdot 1000^{-i}$'dir ve bu $0$'a yakınsar. Demek ki büyük $i$ için, aralarındaki uzaklık en çok $\frac{1}{q_i}$ olan ve $\lVert h(x) - h(x') \rVert_{\mathbb{Z}} \ge \frac14$ olan $x, x'$ noktaları vardır. Ama $h$ düzgün süreklidir; bu bir çelişkidir. Demek ki $F$ minimaldir.
:::

::: solution exr:uqe-minimal-subshift
$\ell_i$, $A_i$ ile $B_i$'nin ortak uzunluğu olsun, dolayısıyla $\ell_{i+1} = (n_i + 1)\ell_i$'dir. $j \ge i$ için $A_j$ ve $B_j$ kelimeleri, her biri $A_i$'ye ya da $B_i$'ye eşit olan blokların sıralarıdır. Dil, bir $A_i$ ya da $B_i$ içinde bulunan kelimelerin kümesidir.

*$X$ kümesi.* Kapalıdır ve $\sigma(X) = X$'tir. $A_i, B_i$ kelimelerinin her biri $A_{i+2}$ içinde bir iç yerde bulunur. Çünkü $n_{i+1} \ge 2$ olduğundan $A_{i+2}$, $A_{i+1}A_{i+1}$ ile başlar ve $A_{i+1}$, $A_i$ ile $B_i$'yi içerir. İlk $A_{i+1}$, $B_i$ ile biter, ikincisi $A_i$ ile başlar, dolayısıyla ikisi de iki yanında harflerle bulunur. Tekrarlama ve kompaktlıkla dilin her kelimesi $X$'in bir noktasında bulunur ve onu $0$ yerine koyabiliriz.

*Minimal.* Dilin bir $u$ kelimesi bir $i$ için $A_i$ ya da $B_i$ içinde bulunur, dolayısıyla hem $A_{i+1}$ hem $B_{i+1}$ içinde bulunur. Dilin $\lvert z \rvert \ge 2\ell_{i+1}$ olan bir $z$ kelimesi, $j \ge i + 1$ olan bir $A_j$ ya da $B_j$ kelimesinin içindedir, çünkü uzunluklar büyür ve her $A_{j'}$ ve $B_{j'}$ sonraki kelimelerde bulunur. Bu, $A_{i+1}, B_{i+1}$ bloklarının bir sırasıdır. Demek ki $z$ tam bir bloğu, böylece $u$'yu içerir. @thm:uqe-substitution ispatındaki gibi, $\sigma(Y) \subseteq Y$ olan, boş olmayan her kapalı $Y \subseteq X$ kümesi $X$'tir.

*İki oran.* $a_i$ ve $b_i$, $1$ sembolünün $A_i$ ve $B_i$ içindeki oranları olsun. O zaman $a_0 = 0$, $b_0 = 1$ ve
$$ a_{i+1} = \frac{n_i a_i + b_i}{n_i + 1} , \qquad b_{i+1} = \frac{a_i + n_i b_i}{n_i + 1} , \qquad b_{i+1} - a_{i+1} = \Big( 1 - \frac{2}{n_i + 1} \Big) (b_i - a_i) . $$
$t_i \in [0, 1]$ sayıları için tümevarımla $\prod (1 - t_i) \ge 1 - \sum t_i$ olur. Demek ki her $i$ için $b_i - a_i \ge 1 - \sum_j \frac{2}{n_j + 1} \ge 1 - \sum_{j \ge 0} 2^{-j-2} = \frac12$'dir.

*Tek türlü ergodik değil.* $x, x' \in X$ noktalarının $0, \dots, \ell_i - 1$ yerlerindeki kelimeleri $A_i$ ve $B_i$ olsun. Sürekli $1_{[1]}$ fonksiyonunun $N = \ell_i$ için ortalamaları $x$'te $a_i$, $x'$'te $b_i$'dir. Bunlar her $i$ için en az $\frac12$ farklıdır. Demek ki ortalamalar bir sabite düzgün yakınsamaz. @thm:erg-unique-uniform gereğince $X$ üzerinde $\sigma$ tek türlü ergodik değildir ve @cor:uqe-one-ergodic gereğince en az iki ergodik ölçüsü vardır.
:::

::: solution exr:uqe-discrepancies
$n^2\alpha$ için çarpık çarpımın 64 bitlik tam sayılardaki yörüngesi yeter. $n \le 10^6$ olmak üzere $n^3$ için, $\alpha$'daki $2^{-64}$'lük bir hata $10^{18} \cdot 2^{-64} \approx 0.05$ olurdu. Bu yüzden $\alpha \bmod 1$'i $2^{-128}$'in bir tam sayı katı olarak saklarız ve onu $2^{128}$ modülünde $n^3 < 2^{63}$ tam sayısıyla çarparız. O zaman hata $10^{-20}$'den küçüktür.

| $N$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ | eğim |
| --- | --- | --- | --- | --- | --- | --- |
| $n^2\sqrt2$ | $0.0748$ | $0.0195$ | $0.0064$ | $0.0029$ | $0.0006$ | $-0.50$ |
| $n^2\pi$ | $0.0848$ | $0.0570$ | $0.0100$ | $0.0024$ | $0.0006$ | $-0.57$ |
| $n^3\sqrt2$ | $0.0770$ | $0.0383$ | $0.0076$ | $0.0053$ | $0.0025$ | $-0.38$ |

Eğimler, beş noktadan geçen en küçük kareler doğrusunun eğimleridir. Rastgele noktaların eğimleri $-\frac12$ yakınındadır. $N$'nin beş değeriyle eğim belirsizdir, dolayısıyla tablo üç dizinin farklı biçimlerde davrandığını göstermez.
:::

::: solution exr:uqe-lean
```lean
import Mathlib.Dynamics.Ergodic.MeasurePreserving
import Mathlib.MeasureTheory.Measure.Typeclasses.Probability

open MeasureTheory
open scoped ENNReal

variable {X : Type*} [MeasurableSpace X]

theorem mix_invariant {T : X → X} {μ ν : Measure X}
    (hμ : MeasurePreserving T μ μ) (hν : MeasurePreserving T ν ν)
    (a b : ℝ≥0∞) :
    MeasurePreserving T (a • μ + b • ν) (a • μ + b • ν) := by
  refine ⟨hμ.measurable, ?_⟩
  rw [Measure.map_add _ _ hμ.measurable, Measure.map_smul,
    Measure.map_smul, hμ.map_eq, hν.map_eq]
  all_goals exact hμ.measurable.aemeasurable

theorem mix_probability {μ ν : Measure X} [IsProbabilityMeasure μ]
    [IsProbabilityMeasure ν] {a b : ℝ≥0∞} (h : a + b = 1) :
    IsProbabilityMeasure (a • μ + b • ν) :=
  ⟨by simp [h]⟩
```

Birinci teorem $a$ ve $b$ üzerinde hiçbir koşul gerektirmez, ikincisi yalnızca $a + b = 1$ gerektirir. Mathlib'de `MeasurePreserving T μ μ`, $T$'nin ölçülebilir olduğunu ve $\mu$'nün görüntü ölçüsünün $\mu$ olduğunu söyler. Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
