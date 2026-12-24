---
title: Çözümler
source: content/P8-high-dimensional-probability/04-convex-distance/solutions.md
source_hash: "5ff908d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tcd-opening
1. $n$ tane biri olan nokta. $A$ kümesine uzaklığı $\sqrt{5000} = 70.7$ olur. $K$ kümesine uzaklığı ise $k = 5000$ ile @eq:tcd-hull-distance gereğince $\frac{5000}{\sqrt{10\,000}} = 50$ olur.
2. $w \in K$ olsun ve $I$, $x$'in $m$ tane birinin kümesi olsun. $A$'nın her noktasında en çok $\frac n2$ tane bir vardır, bu yüzden $\sum_{i \in I} (1 - w_i) \ge m - \frac n2 = k$. Cauchy-Schwarz eşitsizliği gereğince $k \le \sqrt m \, \lvert x - w \rvert$. Demek ki $\lvert x - w \rvert \ge k/\sqrt m = \lvert x - z \rvert$.
:::

::: answer chk:tcd-distance
1. Örüntüler önce $(1, 0)$, sonra $(1, 1)$, sonra da hem $(1, 0)$ hem $(0, 1)$ olur. Uzaklıklar $1$, $\sqrt2$ ve $\frac1{\sqrt2}$ olur.
2. Her $y \in A$, $x$'ten birinci koordinatta farklıdır ve bir $y$ yalnızca orada farklıdır. Bu yüzden $d_H(x, A) = 1$ ve uzaklık en çok $1$'dir. $\alpha = (1, 0, \ldots, 0)$ fiyatları $1$'e ulaşır.
:::

::: answer chk:tcd-inequality
1. İki kez. Sabit tutulan bir $\omega$ için $X'$ üzerinden beklenen değer, varsayımı $\omega$'ya bağlı olmayan $\mathbb{P}'$ dağılımı için kullanır. Ardından $X_{n+1}$ üzerinden beklenen değer, $I(X_{n+1})$'in beklenen değeridir.
2. $\lambda = 1$ için sınır $1/p(\omega)$ olur ve bunun $\omega$ üzerinden beklenen değeri sonsuz olabilir. $\lambda = 0$ için sınır $e^{1/4}/q$ olur ve $e^{1/4} > 1$ çarpanı tümevarımın her adımında yeniden girer.
:::

::: answer chk:tcd-convex
1. Evet. $-f$ fonksiyonu dışbükey ve $1$-Lipschitz'dir, ortancası $-Mf$'dir ve $\lvert -f + Mf \rvert = \lvert f - Mf \rvert$.
2. Fonksiyon $[0, 1]^n$ üzerinde dışbükey değildir: $A$'nın iki köşesinde $0$'dır ve ortadaki noktada pozitif olabilir. $A$'nın dışbükey örtüsü $K$ için $d(x, K)$ fonksiyonu dışbükey ve $1$-Lipschitz'dir, bu yüzden teorem uygulanır.
:::

::: answer chk:tcd-certificate
1. $j$, $x_j = \max_i x_i$ olan bir indis olsun. $\alpha_j(x) = 1$ ve diğerleri için $\alpha_i(x) = 0$ alın. $x_j = y_j$ ise $f(y) \ge x_j = f(x)$. Değilse toplam $1$'dir ve $f(x) \le 1 \le f(y) + 1$.
2. O zaman toplam $d_H(x, y)$ olur ve bir değişiklik $L$'yi en çok $1$ azaltır. Burada $\sigma^2 = n$, bu yüzden pencere, sınırlı farklarda olduğu gibi $\sqrt n$ mertebesindedir.
:::

::: answer chk:tcd-tour
Kenarlar boyunca giden turun uzunluğu $4$'tür ve bu tur en kısadır: diğer her tur iki köşegeni de kullanır ve uzunluğu $2 + 2\sqrt2$'dir. Karelerin toplamı $4$'tür. Demek ki @lem:tcd-squares içindeki sabite burada da ulaşılır.
:::

::: answer chk:tcd-limits
1. Sınırlı farkların martingali beklenen değerde başlar ve $f(X)$'te biter. Dışbükey uzaklık $\{f \le a\}$ ile $\{f \ge a + t\}$ kümelerini karşılaştırır ve bunlardan birinin olasılığının bilinmesi gerekir. Ortanca en az $\frac12$ verir.
2. $n^{1/4} > 2n^{1/6}$, $n^{1/12} > 2$ demektir, bu yüzden $n > 2^{12} = 4096$.
:::

::: answer chk:tcd-computing
1. O zaman $0$ örüntülerden biridir ve en kısa vektördür. Adım 2, $0$ ve $0$ sınırlarını döndürür.
2. En küçük çarpım, $v$ ile $(0, 0, 1)$'in çarpımıdır. Bu çarpım $0$'dır, bu yüzden sınırlar $0$ ve $\frac1{\sqrt2} = 0.707$ olur. Gerçek değer $\frac1{\sqrt3} = 0.577$'dir.
:::

## Alıştırmalar

::: solution exr:tcd-by-hand
1. Örüntüler $(1, 0, 0)$ ve $(0, 1, 0)$'dır, bu yüzden $d_H(x, A) = 1$. Örtünün $0$'a en yakın noktası $(\frac12, \frac12, 0)$'dır ve $d_T(x, A) = \frac1{\sqrt2} = 0.707$.
2. @prop:tcd-hull gereğince $\alpha = \frac1{\sqrt2} (1, 1, 0)$. $A$'nın her noktasının maliyeti $\frac1{\sqrt2}$'dir. Üçüncü koordinat fiyat almaz, çünkü $A$'nın her iki noktası da orada $x$ ile aynıdır.
3. Şimdi örüntüler üç birim vektördür. En yakın nokta $\frac13(1, 1, 1)$'dir ve uzaklık $\frac1{\sqrt3} = 0.577$'dir.
:::

::: solution exr:tcd-one-point-set
@ex:tcd-one-point gereğince $d_T(X, A)^2 = d_H(X, y)$, $1 - \frac1m$ olasılıkla $1$ olan $n$ bağımsız bitin toplamıdır. Bu yüzden çarpım $m^{-n} \big( \frac1m + ( 1 - \frac1m ) e^{1/4} \big)^n \le \big( \frac1m e^{1/4} \big)^n < 1$ olur, çünkü $e^{1/4} < 1.29 < 2 \le m$.
:::

::: solution exr:tcd-maximum
1. Her ikisi için de evet. Doğrusal fonksiyonların maksimumu dışbükeydir. $x_j = \max_i x_i$ ise $f(x) - f(y) \le x_j - y_j \le \lvert x - y \rvert$ ve $x$ ile $y$ yer değiştirdiğinde de aynısı geçerlidir.
2. Sınır $4e^{-t^2/4}$'tür. Bu sınır yalnızca $t > 2\sqrt{\log4} = 2.355$ için $1$'in altındadır. Ama $f$ değerlerini $[0, 1]$ içinde alır, bu yüzden $\lvert f(X) - Mf \rvert \le 1$. Bu fonksiyon için teorem hiçbir şey söylemez.
:::

::: solution exr:tcd-hamming
1. $d_H(0, A) = 1$. Örüntüler $n$ birim vektördür ve örtünün en yakın noktası $\frac1n(1, \ldots, 1)$'dir. Bu yüzden $d_T(0, A) = \frac1{\sqrt n}$. Bu, @eq:tcd-compare içindeki alt sınırdır. Üst sınır $1$'dir.
2. $d_H(x, A) \ge s$ ise @eq:tcd-compare gereğince $d_T(x, A) \ge s/\sqrt n$. Bu yüzden teorem ve Markov eşitsizliği $e^{-s^2/(4n)}$ verir.
:::

::: solution exr:tcd-hull
1. $U = \{u_1, \ldots, u_k\}$ olsun. $\lambda_j \ge 0$ ve $\sum \lambda_j = 1$ koşullarını sağlayan $\lambda$ ağırlıklarının kümesi $\mathbb{R}^k$ içinde kapalı ve sınırlıdır, bu yüzden kompakttır. Bu kümenin $\lambda \mapsto \sum \lambda_j u_j$ sürekli dönüşümü altındaki görüntüsü $V$ kompakttır. $V$'nin iki noktasının bir ortalaması yine $V$'nin bir noktasıdır, bu yüzden $V$ dışbükeydir. Sürekli $\lvert \cdot \rvert$ fonksiyonunun $V$ üzerinde bir minimumu vardır.
2. $v = \sum \lambda_j u_j$ olsun. En küçük sayı her ortalamadan küçüktür ya da ona eşittir, bu yüzden $\min_{u \in U} \langle \alpha, u \rangle \le \sum \lambda_j \langle \alpha, u_j \rangle = \langle \alpha, v \rangle \le \lvert \alpha \rvert \lvert v \rvert = \lvert v \rvert$. $\alpha$ üzerinden supremum, bütün $v \in V$ için $d_T(x, A) \le \lvert v \rvert$ verir.
3. @thm:lsp-projection gereğince kapalı dışbükey $V$ kümesinin $0$'a en yakın noktası $v$, bütün $u \in V$ için $\langle 0 - v, u - v \rangle \le 0$ koşulunu sağlar. Bu yüzden $\langle v, u \rangle \ge \lvert v \rvert^2$. $v$'nin koordinatları negatif değildir, çünkü bütün örüntülerin koordinatları negatif değildir. Bu yüzden $\alpha = v/\lvert v \rvert$ kullanılabilir ve $\min_{u \in U} \langle \alpha, u \rangle \ge \lvert v \rvert$. Madde 2 ile birlikte bu, $d_T(x, A) = \lvert v \rvert$ verir ve $\alpha$ supremuma ulaşır. $v = 0$ için madde 2, $d_T(x, A) \le 0$ verir ve her zaman $d_T \ge 0$'dır. Demek ki iki taraf da $0$'dır.
:::

::: solution exr:tcd-exponent
1. $\lambda$'ya göre türev $-\log r - \frac12(1 - \lambda)$, ikinci türev ise $\frac12 > 0$'dır. Türev $\lambda = 1 + 2\log r$ için $0$'dır. Bu değer ancak ve ancak $r \ge e^{-1/2}$ ise $[0, 1]$ içindedir. $r < e^{-1/2}$ için türev $[0, 1]$ üzerinde pozitiftir, bu yüzden $\lambda = 0$ en iyi seçimdir.
2. $\lambda = 0$ için @eq:tcd-exponent eşitsizliğinin sol tarafı $e^{1/4} < 1.285$'tir. Sağ taraf en az $2 - e^{-1/2} > 1.39$'dur.
3. $\lambda = 1 - 2y$ ile sol tarafın logaritması $\lambda y + \frac14 (2y)^2 = y - 2y^2 + y^2 = y - y^2$ olur. Bu yüzden iddia $y - y^2 \le \log(2 - e^{-y})$'dir, yani $g(y) \ge 0$'dır. $w = e^{-y} \in (0, 1]$ alın. O zaman
$$ g'(y) = \frac w{2 - w} - 1 + 2y , \qquad g''(y) = 2 - \frac{2w}{(2 - w)^2} . $$
Demek ki $g(0) = 0$ ve $g'(0) = 0$. $w \le 1 \le (2 - w)^2$ olduğundan $g'' \ge 0$'dır. Bu yüzden $y \ge 0$ için $g' \ge 0$ ve $g \ge 0$ olur.
:::

::: solution exr:tcd-mean
1. $[0, 1]^n$ üzerinde bir Lipschitz fonksiyonu sınırlıdır, bu yüzden $Y$ integrallenebilirdir. @thm:fub-tonelli gereğince $\lvert \mathbb{E}Y - Mf \rvert \le \mathbb{E}\lvert Y - Mf \rvert = \int_0^\infty \mathbb{P}(\lvert Y - Mf \rvert \ge t) \, dt$ ve olasılık en çok $\min(1, 4e^{-t^2/4})$'tür. $a = 2\sqrt{\log4}$ olsun, böylece $4e^{-a^2/4} = 1$. $a$'ya kadar olan integral $a$'dır. Geri kalanı için
$$ \int_a^\infty 4e^{-t^2/4} \, dt \le \int_a^\infty \frac ta \, 4e^{-t^2/4} \, dt = \frac2a \cdot 4e^{-a^2/4} = \frac2a . $$
Toplam $a + \frac2a = 2.355 + 0.849 < 3.21$ olur.
2. $e^{-u/2} \ge \frac12$ ise $2e^{-u/2} \ge 1$. $e^{-u/2} < \frac12$ ise $4e^{-u} = 4e^{-u/2}e^{-u/2} < 2e^{-u/2}$. $u = \frac{t^2}4$ ile $\mathbb{P}(\lvert Y - Mf \rvert \ge t) \le 2e^{-t^2/8}$ elde ederiz. $K^2 = 8$ ile @lem:cms-median-mean içindeki madde 1, beklenen değere uzaklık için $2e^{-t^2/96}$ sınırını verir.
:::

::: solution exr:tcd-eigenvalue
1. Spektral teorem (@thm:spectral-real) gereğince $\lambda_1 = \max_{\lvert v \rvert = 1} \langle Rv, v \rangle$. Sabit tutulan bir $v$ için bu, elemanların doğrusal bir fonksiyonudur, bu yüzden maksimum dışbükeydir. İki matris için $\langle Rv, v \rangle \le \langle R'v, v \rangle + \lVert R - R' \rVert$. Bu yüzden $\lvert \lambda_1(R) - \lambda_1(R') \rvert \le \lVert R - R' \rVert$. @thm:norm-sigma gereğince bunun karesi en çok $\sum_{i,j} (r_{ij} - r'_{ij})^2 \le 2\sum_{i \le j} (r_{ij} - r'_{ij})^2$ olur, çünkü köşegen dışındaki her eleman iki kez geçer.
2. @thm:tcd-convex teoreminin yeniden ölçeklenmiş biçiminde aralığın uzunluğu $\ell = 2K$'dir ve $L = \sqrt2$. Bu yüzden $4\ell^2L^2 = 32K^2$.
:::

::: solution exr:tcd-measurable
1. $U(x^{(k)}, A)$, $\{0, 1\}^n$'nin sonlu sayıdaki alt kümelerinden biridir. Bunlardan biri sonsuz sayıda $k$ için ortaya çıkar. Bu $k$'leri alın.
2. $h(x^{(k)}, y^{(k)}) = u$ olacak şekilde $y^{(k)} \in A$ seçin. $A$ kompakt olduğundan $y^{(k)} \to y \in A$ olan bir alt diziye geçebiliriz. $u_i = 0$ ise bütün $k$'ler için $x^{(k)}_i = y^{(k)}_i$ olur, bu yüzden $x_i = y_i$ ve $h(x, y)_i = 0$. $u_i = 1$ ise gösterilecek bir şey yoktur.
3. @prop:tcd-hull gereğince $U$'nun örtüsünde $\lvert v \rvert = d_T(x^{(k)}, A) \le a$ olan bir $v = \sum_j \lambda_ju_j$ noktası vardır ve bu nokta bütün $k$'ler için aynıdır. Her $u_j$ için madde 2'deki $y_j$ noktasını alın. O zaman $\sum_j \lambda_j h(x, y_j)$, $V(x, A)$'dadır. Koordinatları $0$ ile $v$'nin koordinatları arasındadır, bu yüzden $d_T(x, A) \le \lvert v \rvert \le a$. Demek ki $\{ d_T(\cdot, A) \le a \}$ kümesi kapalıdır. $a < 0$ için bu küme boştur, bu yüzden $d_T(\cdot, A)$ bir Borel fonksiyonudur.
:::

::: solution exr:tcd-squares
1. $p = P$ ya da $p = Q$ için eşitlik vardır. Başka bir $p$ için, köşeleri $P$, $p$ ve $Q$ olan üçgende $p$'deki açı en az $90$ derecedir, çünkü $D$, çapı $P$'den $Q$'ya uzanan diskin içindedir. Bu yüzden $\langle P - p, Q - p \rangle \le 0$ ve
$$ \lvert P - Q \rvert^2 = \lvert P - p \rvert^2 + \lvert p - Q \rvert^2 - 2 \langle P - p, Q - p \rangle \ge \lvert P - p \rvert^2 + \lvert p - Q \rvert^2 . $$
2. $D$'de hiç nokta yoksa $P$'den $Q$'ya giden adımı alın. Bütün noktalar aynı $p$ yerindeyse madde 1'i kullanın. Diğer bütün durumlarda $D$'yi $R$'den inen yükseklikle kesin. İki parça yine iki kenarı eşit olan dik üçgenlerdir. $P$'den $R$'ye ve $R$'den $Q$'ya uzanan hipotenüslerinin uzunluğu $c/\sqrt2$'dir. Kesim üzerindeki noktaları birinci parçaya verin. Sonlu sayıda kesimden sonra her üçgen o kadar küçüktür ki bütün noktaları aynı yerdedir, bu yüzden iddiayı iki parça için kullanabiliriz. İki yolun birlikte toplamı en çok $\frac{c^2}2 + \frac{c^2}2 = c^2$'dir.

   Şimdi $R$'deki durağı atlayın. $p$, $R$'den önceki durak, $q$ da ondan sonraki durak olsun. Bunlar $D$'dedir, bu yüzden $\langle p - R, q - R \rangle \ge 0$, çünkü $D$'nin $R$'deki açısı $90$ derecedir. Bu yüzden $\lvert p - q \rvert^2 \le \lvert p - R \rvert^2 + \lvert R - q \rvert^2$ ve toplam büyümez.
3. Kareyi $P = (0, 0)$'dan $Q = (1, 1)$'e uzanan köşegenle kesin. Her iki üçgenin hipotenüsü $\sqrt2$'dir. Madde 2, birinci üçgenin noktalarından geçerek $P$'den $Q$'ya giden bir yol ve diğer noktalardan geçerek $Q$'dan $P$'ye giden bir yol verir. Birlikte toplamları en çok $2 + 2 = 4$'tür. Karenin açıları $90$ derece olduğundan, $P$ ve $Q$ duraklarını madde 2'deki gibi atlayın. $N \ge 2$ için bu, noktaların bir turudur. $N = 1$ için tek adımın uzunluğu $0$'dır.
:::

::: solution exr:tcd-bins
1. Nesneleri birbiri ardına o anki kutuya koyun ve bir nesne sığmadığında yeni bir kutu açın. $m$ kutuların sayısı olsun. Art arda gelen iki kutunun toplam ağırlığı $1$'in üzerindedir, bu yüzden $w \ge \lfloor \frac m2 \rfloor \ge \frac{m - 1}2$, yani $m \le 2w + 1$.
2. $y$ için en iyi bir yerleştirme alın. Bu yerleştirmede $x_i = y_i$ olan her $i$ nesnesi için bir yer vardır. Diğer nesneleri madde 1'deki gibi yerleştirin. Toplam ağırlıkları $w = \sum_i x_i \mathbf{1}_{x_i \ne y_i}$'dir, bu yüzden en çok $2w + 1$ yeni kutu gerektirirler.
3. $B$ fonksiyonu Borel'dir, çünkü $\{ B \le k \}$, nesneleri dağıtmanın her yolu için bir tane olmak üzere kapalı kümelerin sonlu bir birleşimidir. $A = \{ B \le a \}$ boş olmasın, $B(x) \ge a + 1 + t$ ve $y \in A$ olsun. Madde 2 gereğince $2\sum_i x_i \mathbf{1}_{x_i \ne y_i} \ge t$'dir. $2x$ vektörünün uzunluğu en çok $2b\sqrt n$'dir ve bu vektör $0$ değildir. Bu yüzden $d_T(x, A) \ge \frac t{2b\sqrt n}$ ve @cor:tcd-borel şunu verir:
$$ \mathbb{P}(B(X) \le a) \, \mathbb{P}(B(X) \ge a + 1 + t) \le e^{-t^2/(16b^2n)} . $$
$a = M$ ve $a = M - 1 - t$ alın ve iki kuyruğu toplayın.
:::

::: solution exr:tcd-tour-mean
1. $s_1, \ldots, s_N$, @lem:tcd-squares ile verilen turun adımları olsun. O zaman $T(x) \le \sum s_i \le \sqrt N \, \big( \sum s_i^2 \big)^{1/2} \le 2\sqrt N$.
2. $X_i = x$'i sabit tutalım. $x$ çevresindeki $r$ yarıçaplı bir disk, karenin en çok $\pi r^2 \le 1$ kadar alanını örter. Bu yüzden diğer her nokta en az $1 - \pi r^2$ olasılıkla diskin dışındadır ve diğer $N - 1$ nokta bağımsızdır. Bir turda her $X_i$ noktasından çıkan bir adım vardır. $N \ge 2$ için bu adım başka indisli bir noktaya gider, bu yüzden uzunluğu en az $D_i$'dir. $i$ üzerinden toplam $T(X) \ge \sum_i D_i$ verir.
3. @thm:fub-tonelli ve madde 2 gereğince, $\sqrt\pi \, r = \sin\varphi$ ile,
$$ \mathbb{E}D_i \ge \int_0^{1/\sqrt\pi} (1 - \pi r^2)^{N-1} \, dr = \frac1{\sqrt\pi} \int_0^{\pi/2} \cos^{2N-1}\varphi \, d\varphi = \frac{J_{2N-1}}{\sqrt\pi} . $$
$J_k$ sayıları $k$'ye göre azalır, bu yüzden $J_{2N-1}^2 \ge J_{2N-1}J_{2N} = \frac\pi{4N}$. Bu, $\mathbb{E}D_i \ge \frac1{2\sqrt N}$ ve $\mathbb{E} \, T(X) \ge N \cdot \frac1{2\sqrt N} = \frac12 \sqrt N$ verir.

İpucu $kJ_k = (k-1)J_{k-2}$ eşitliğinden (kısmi integrasyon) çıkar: $kJ_{k-1}J_k$ çarpımı $k$'ye bağlı değildir ve $k = 1$ için $J_0J_1 = \frac\pi2$'dir.
:::

::: solution exr:tcd-lower-tail
1. Uzaklığın ölçüldüğü $A = \{ f \le Mf - t \}$ kümesi. @eq:tcd-two-levels içinde $f$'nin dışbükeyliği yalnızca $\{ f \le a \}$'nın dışbükeyliği için kullanılır. Geri kalanı yalnızca $f$'nin $1$-Lipschitz olduğunu kullanır. Bu yüzden bütün $\{ f \le a \}$ kümeleri dışbükeyse teorem geçerlidir.
2. $f \le 0$ fonksiyonu $A$ üzerinde $0$'dır ve $\mathbb{P}(A) > \frac12$, bu yüzden $Mf = 0$. @sec:tcd-opening gereğince, $X$'te en az $\frac n2 + \sqrt n$ tane bir varsa $f(X) \le -n^{1/4}$ geçerlidir ve bu olasılık $0.023$'e yakınsar. İspat, $\{ f \le -n^{1/4} \}$'ün dışbükey olmasını gerektirir. Bu, büyük $n$ için yanlıştır, çünkü aksi hâlde $0$'a yakınsayan $2e^{-\sqrt n/4}$ sınırı geçerli olurdu. Bu yüzden @lem:tcd-convex-set kullanılamaz.
:::

::: solution exr:tcd-banach
1. $\lVert \varphi \rVert \le 1$ için $\varphi(v_i)^2 \le \lVert v_i \rVert^2$ olur, bu yüzden $\sigma^2 \le \sum \lVert v_i \rVert^2$. Verilen $x$ ve $y$ için $\lVert \varphi \rVert \le 1$ ve $\varphi\big( \sum (x_i - y_i)v_i \big) = \lVert \sum (x_i - y_i)v_i \rVert$ olan bir $\varphi$ fonksiyoneli vardır (@thm:hahn-norming). Bu yüzden
$$ g(x) - g(y) \le \Big\lVert \sum (x_i - y_i)v_i \Big\rVert = \sum (x_i - y_i)\varphi(v_i) \le \sigma \lvert x - y \rvert . $$
   $g$ fonksiyonu üçgen eşitsizliği gereğince dışbükeydir. @thm:tcd-convex teoreminin $\ell = 2$ ve $L = \sigma$ ile yeniden ölçeklenmiş biçimi @cor:tcd-banach sonucunu verir.
2. $\lVert \varphi \rVert \le 1$ ve $w = (\varphi(v_1), \ldots, \varphi(v_n)) \ne 0$ olsun. Küçük bir $c > 0$ için $x = cw$ noktası $[-1, 1]^n$ içindedir ve $g(x) - g(0) \ge \varphi\big( \sum x_iv_i \big) = c \lvert w \rvert^2 = \lvert w \rvert \lvert x \rvert$. Bu yüzden hiçbir Lipschitz sabiti $\lvert w \rvert$'nin altında değildir ve $\lvert w \rvert$'nin supremumu $\sigma$'dır.
3. Beklenen değer, karesel ortalamada en iyi sabittir, bu yüzden
$$ \mathbb{E}Z^2 - (\mathbb{E}Z)^2 \le \mathbb{E}(Z - M)^2 = \int_0^\infty 2t \, \mathbb{P}(\lvert Z - M \rvert \ge t) \, dt \le \int_0^\infty 8t \, e^{-t^2/(16\sigma^2)} \, dt = 64\sigma^2 . $$
:::

::: solution exr:tcd-constant
1. $x$'te $j \ge np + bs_n$ tane bir olsun ve $m$, $m \le np - as_n$ olan en büyük tam sayı olsun. Büyük $n$ için $m \ge 0$ olur. @eq:tcd-levels gereğince $d_T(x, A) = \frac{j-m}{\sqrt j} = \sqrt j - \frac m{\sqrt j}$. Bu, $j$'ye göre artar ve $m$'ye göre azalır. Bu yüzden en az $j = np + bs_n$ ve $m = np - as_n$ için aldığı değer kadardır, bu değer de $\frac{(a+b)s_n}{\sqrt{np + bs_n}}$'dir.
2. @thm:clt gereğince $\mathbb{P}(A) \to \Phi(-a)$ ve en az $np + bs_n$ tane bir olmasının olasılığı $\Phi(-b)$'ye yakınsar. Ayrıca $\frac{s_n^2}{np + bs_n} \to 1 - p$. Beklenen değer, en az madde 1'deki noktalardan gelen kısmı kadardır. Limitte bu kısım en az $\Phi(-b) \, e^{\kappa(1-p)(a+b)^2}$'dir.
3. $a \ge 0$ için $\Phi(-a) \ge \int_a^{a+1} \frac1{\sqrt{2\pi}} e^{-u^2/2} \, du \ge \frac1{\sqrt{2\pi}} e^{-(a+1)^2/2}$ olur ve $b$ için de aynısı geçerlidir. Bu yüzden madde 2'deki alt sınırın logaritması en az $\kappa'(a + b)^2 - \frac{a^2 + b^2}2 - (a + b) - 1 - \log(2\pi)$'dir. $b = \frac{2\kappa'a}{1 - 2\kappa'}$ ile $a + b = \frac a{1 - 2\kappa'}$ olur. Kareleri içeren kısım şudur:
$$ a^2 \Big( \frac{\kappa' - 2\kappa'^2}{(1 - 2\kappa')^2} - \frac12 \Big) = a^2 \Big( \frac{\kappa'}{1 - 2\kappa'} - \frac12 \Big) = \frac{(4\kappa' - 1) \, a^2}{2(1 - 2\kappa')} . $$
Bu kısım $\frac14 < \kappa' < \frac12$ için pozitiftir ve $a^2$ gibi büyür, bu yüzden $a \to \infty$ için alt sınır sonsuza ıraksar. Büyük bir $a$ ve ardından büyük bir $n$ için $\mathbb{P}(A) \, \mathbb{E} \, e^{\kappa d_T(X, A)^2} > 1$ elde ederiz.
:::

::: solution exr:tcd-passage
1. Düz yolun $n$ ayrıtı vardır, bu yüzden $T_n \le n$. $n/\delta$'dan fazla ayrıtı olan bir yolun süresi $n$'nin üzerindedir. Bu yüzden yalnızca en çok $n/\delta$ ayrıtı olan yollar önemlidir. Bunlar sonlu sayıda yoldur ve en kısa süreye bunlardan biri ulaşır. Bütün ayrıtları sonlu bir kutunun içindedir.
2. $S$'yi, bu kutunun ayrıtları üzerinden $[\delta, 1]$ aralıklarının çarpımı olarak alın. $T_n$ fonksiyonu, sonlu sayıda toplamın minimumu olarak orada süreklidir. $x, y \in S$ olsun. $\pi(x)$ yolunun $y$ değerleri için süresi en çok $T_n(x) + \sum_{k \in \pi(x)} \mathbf{1}_{x_k \ne y_k}$'dir, çünkü bir süre en çok $1$'dir. Bu yüzden $T_n(y) \le T_n(x) + \sum_k \alpha_k(x) \mathbf{1}_{x_k \ne y_k}$ ve bu, $f = -T_n$ için @eq:tcd-weights koşuludur. $\pi(x)$ yolu hiçbir ayrıtı iki kez kullanmaz, çünkü bir ilmeği atlamak en az $\delta$ kazandırırdı. Bu yüzden $\lvert \alpha(x) \rvert^2$, $\pi(x)$'in ayrıtlarının sayısıdır, dolayısıyla $\sigma^2 = \frac n\delta$. Şimdi @thm:tcd-weights teoremini kullanın ve kuyrukları toplayın.

$X_k \ge \delta$ varsayımı olmadan, en iyi yolun ayrıtlarının sayısı için bir sınır gerekir. Harry Kesten'in böyle sınırları vardır ve Kesten, $T_n$'nin dalgalanmalarını bir martingalle sınırlamıştır [@kesten1993].
:::

::: solution exr:tcd-random-set
1. `TestRandomSets` içindeki kümeler için sonuçlar şunlardır:

| $A$'daki noktalar | $\mathbb{P}(A)$ | çarpım | en büyük $d_T$ | en büyük $d_H$ | $\frac1{10}$ için çarpım |
| --- | --- | --- | --- | --- | --- |
| $10$ | $0.010$ | $0.014$ | $1.66$ | $5$ | $0.051$ |
| $50$ | $0.049$ | $0.057$ | $1.16$ | $3$ | $0.003$ |
| $100$ | $0.098$ | $0.108$ | $0.95$ | $3$ | $0.384$ |
| $300$ | $0.293$ | $0.305$ | $0.69$ | $2$ | $0.141$ |

2. Çarpımlar üçüncü sütunda ve son sütundadır. Olasılığı $\frac1{10}$ olan bitler için $0$ noktasının olasılığı $0.349$'dur. Onu yalnızca $100$ noktalı küme içerir.
3. Teoremin söylediği gibi bütün çarpımlar $1$'in altındadır. Düzgün dağılım için, $A$ küçük değilse çarpım $\mathbb{P}(A)$'ya yakındır. Demek ki eşitsizlik bu kümeler için keskin olmaktan uzaktır.
:::

::: solution exr:tcd-lean-patterns
Bir bitin karesi bitin kendisidir, bu yüzden toplam, $x$ ile $y$'nin farklı olduğu koordinatları sayar. İkinci önerme Cauchy-Schwarz eşitsizliğidir.

```lean
theorem pattern_sq {n : ℕ} {β : Type*} [DecidableEq β] (x y : Fin n → β) :
    ∑ i, (if x i ≠ y i then (1 : ℝ) else 0) ^ 2 = hammingDist x y := by
  simp [hammingDist, Finset.card_filter, ite_pow]

example {n : ℕ} {β : Type*} [DecidableEq β] (x y : Fin n → β) (α : Fin n → ℝ)
    (h : ∑ i, α i ^ 2 = 1) :
    (∑ i, α i * if x i ≠ y i then (1 : ℝ) else 0) ^ 2 ≤ hammingDist x y := by
  have hc := Finset.sum_mul_sq_le_sq_mul_sq Finset.univ α
    (fun i => if x i ≠ y i then (1 : ℝ) else 0)
  rw [h, one_mul, pattern_sq] at hc
  exact hc
```
:::
