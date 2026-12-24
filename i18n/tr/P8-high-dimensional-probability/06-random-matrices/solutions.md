---
title: Çözümler
source: content/P8-high-dimensional-probability/06-random-matrices/solutions.md
source_hash: "250167a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rmn-opening
1. Matris, $e = (1, \ldots, 1) \in \mathbb{R}^m$ ve $f = (1, \ldots, 1) \in \mathbb{R}^n$ olmak üzere $\pm e f^{\mathsf T}$ matrisidir. Rankı $1$, tekil değerleri $\sqrt{mn}, 0, \ldots, 0$ olur.
2. Her elemanın karesi $1$'dir, bu yüzden toplam $mn = 250\,000$ olur. Karelerin ortalaması $m = 1000$, bunun karekökü $31.6$'dır.
:::

::: answer chk:rmn-covering
1. $\varepsilon \le 1$ için yarıçapı $\varepsilon$ olan bir yuvar yalnızca merkezini içerir ve bütün uzaklıklar en az $\varepsilon$ olur. Demek ki $N = P = k$. $\varepsilon > 1$ için bir yuvar bütün noktaları içerir ve bir paketlemede iki noktaya izin verilmez. Demek ki $N = P = 1$.
2. $9^{100} = 10^{100 \log_{10} 9}$, yaklaşık $10^{95.4}$.
3. Hayır. $\varepsilon = 1.01$ için $0$ çevresindeki yuvar $B$'yi örter, bu yüzden $N(B, \varepsilon) = 1$ olur. Uç noktalar arasındaki uzaklık $2$'dir ve bir ağın noktaları $T$'de olmalıdır. Demek ki $N(T, \varepsilon) = 2$.
:::

::: answer chk:rmn-upper
1. Birleşim sınırı, $\langle Ax, y \rangle$ ifadesinin kuyruğunu $A$'ya bağlı olmayan $x$ ve $y$ vektörleri için gerektirir. $A$'ya bağlı bir ağ için noktalar rastgeledir ve @eq:sgv-hoeffding-weights bunlar hakkında hiçbir şey söylemez.
2. Ağların en çok $17^n$ ve $17^m$ noktası vardır ve lemmanın çarpanı $\frac43$'tür. Bu, $\frac83 \sqrt{\log 17} = 4.488\ldots$ verir, dolayısıyla $4.5$ yeterlidir.
3. $2 e^{-t^2} < 1$ için, yani $t > \sqrt{\log 2} = 0.83$ için.
:::

::: answer chk:rmn-two-sided
1. Matris, elemanları bağımsız olan tek bir sütundur; $\mathbb{E} a_i^2 = 1$ ve $s_1(A) = \lvert A \rvert$ olur. Teorem $\big\lvert \lvert A \rvert - \sqrt m \big\rvert \le CK^2(1 + t)$ der. Sabitler dışında bu, @thm:rvd-norm teoremidir.
2. Her $n$ için $K = \sqrt{8/3}$ (@thm:rvd-sphere).
3. $\lvert e \rvert = \sqrt m$ olmak üzere $A = e X^{\mathsf T}$ olur, bu yüzden tekil değerler $\sqrt m \, \lvert X \rvert, 0, \ldots, 0$'dır. Satırlar bağımsız değildir ve teorem uygulanamaz.
:::

::: answer chk:rmn-chaos
1. $B = (b)$ için sol taraf $b^2 \, \mathbb{E} X_1^4$, sağ taraf $16 b^2 (\mathbb{E} X_1^2)^2$ olur. $\mathbb{E} X_1^4 > 16 (\mathbb{E} X_1^2)^2$ ve $b \ne 0$ ise eşitsizlik yanlıştır.
2. Form her durumda $\sum_i a_{ii} X_i^2 = \operatorname{tr} A$ olur, bu yüzden olasılık her $t > 0$ için $0$'dır. Teorem yalnızca üstel bir sınır verir, çünkü karelerin sabit olduğunu değil, $\psi_2$ normunu kullanır.
3. $\mathbb{E} X_i X_j$, $i = j$ için $1$, diğer durumlarda $0$'dır. Demek ki beklenen değer $\operatorname{tr} A$ olur.
:::

::: answer chk:rmn-communities
1. Adım 2'de. $q = 0$ için $\bar A$'nın iki özdeğeri eşittir ve birinci özvektör $e/\sqrt n$, $v/\sqrt n$ ile aynı özdeğere sahiptir. O zaman $e$ ile $v$'nin düzlemindeki her birim vektör bir özvektördür.
2. Tablonun $v$ ve $-v$ için dağılımları aynıdır.
3. Küçük bir $\delta > 0$ ile $T = S + \delta y y^{\mathsf T}$ alın. En büyük özdeğer $1 + \delta$ olur, özvektörü $y$'dir ve $\lVert T - S \rVert = \delta$ olur.
:::

::: answer chk:rmn-square
1. $G$, dağılımı $N(0, 1)$ olan bir $g_1$ değişkenidir ve $s_1(G) = \lvert g_1 \rvert$ olur. Kesin olasılık $\mathbb{P}(\lvert g_1 \rvert \le \varepsilon)$ en çok $\sqrt{2/\pi} \, \varepsilon$'dur. Teoremin sınırı bunun dört katıdır.
2. $\nu$, $G_1$'e bağlıysa $\langle G_1, \nu \rangle$ ifadesinin dağılımı $N(0, 1)$ olmak zorunda değildir. $G_1$'e ortogonal bir $\nu$ için bu ifade $0$'dır.
3. $\lVert G^{-1} \rVert \ge \lvert G^{-1} e_1 \rvert$ olur ve bunun dağılımı $1/\lvert g_1 \rvert$'in dağılımıdır. $\lvert g_1 \rvert$'in yoğunluğu $[0, 1]$ üzerinde bir $a > 0$ sabitinden küçük değildir, bu yüzden beklenen değer en az $\int_0^1 \frac as \, ds = \infty$ olur.
:::

::: answer chk:rmn-computing
1. Her başlangıç ve her $k$ için $\lvert x \rvert = 1$ döndürür.
2. $1000^{-1/(4k + 2)} \ge 0.99$, $4k + 2 \ge \log 1000 / \log(1/0.99) = 687.3$ demektir, bu yüzden $k \ge 172$ olur.
3. Liste $1$'i ya da $-1$'i ya da aralarındaki uzaklık $2 \ge 1$ olan her iki noktayı içerir. Yalnızca her iki noktayı içeren liste bir ağdır. Diğer listeler, ilk noktadan sonraki ilk $R$ çekiliş bu noktayı tekrarlarsa ortaya çıkar.
:::

## Alıştırmalar

::: solution exr:rmn-interval
Altı nokta $0, 0.2, \ldots, 1$ arasındaki uzaklıklar en az $0.2$'dir ve yedi nokta için $1.2$ uzunluğu gerekirdi. Demek ki $P(T, 2\varepsilon) = 6$. Aynı şekilde $P(T, \varepsilon) = 11$. @eq:rmn-packing gereğince $N(T, \varepsilon) \ge 6$ olur ve aynı altı nokta bir ağ değildir, çünkü $0.1$'in $0$'a ve $0.2$'ye uzaklığı $0.1$'dir. Ama $0.18$'lik adımlarla $0.05$'ten $0.95$'e giden altı nokta bir ağdır. Demek ki $N(T, \varepsilon) = 6$. $0.1, 0.3, \ldots, 0.9$ çevresindeki beş kapalı yuvar $T$'yi örter. Dört kapalı yuvarın toplam uzunluğu $0.8$'dir ve bunlar örtmez.
:::

::: solution exr:rmn-row
Matrisin rankı $1$'dir (ya da $0$'dır), bu yüzden $s_1(A) = \lvert X \rvert$ ve $n \ge 2$ için $s_n(A) = 0$ olur. Teoremin alt sınırı en çok $1 - 12K^2 \sqrt n < 0$ olur ve hiçbir şey söylemez. Üst sınır $\lvert X \rvert \le 1 + CK^2 (\sqrt n + t)$ olur. Koordinatlar bağımsızsa @thm:rvd-norm daha fazlasını söyler: $\lvert X \rvert$ ile $\sqrt n$ arasındaki fark $K^2$ mertebesinde bir terimdir. Genel bir izotrop $X$ için bir alt sınır yanlıştır. Vektör pozitif bir olasılıkla $0$ olabilir.
:::

::: solution exr:rmn-diagonal
1. Her durumda $\lVert D \rVert = \max_i \lvert D_{ii} \rvert = 1$ olur. @eq:rmn-upper ile verilen sınır $\sqrt n$ mertebesindedir. Teorem, elemanların büyük bölümünün $0$ olduğunu kullanmaz.
2. $\lVert D \rVert = \max_i \lvert g_i \rvert$ en az $\max_i g_i$'dir ve $\mathbb{E} \max_i g_i / \sqrt{2 \log n} \to 1$ olur. @prop:sgv-maximum gereğince $\mathbb{E} \max_i \lvert g_i \rvert \le \sqrt{2 \log(2n)}$ olur. Demek ki $\mathbb{E} \lVert D \rVert / \sqrt{2 \log n} \to 1$.
:::

::: solution exr:rmn-equality
1. $T = \{0, 1\}$ ve $\varepsilon = \frac12$. İki nokta arasındaki uzaklık en az $2 \varepsilon = 1$'dir ve bunlardan birinin çevresindeki $\frac12$ yarıçaplı hiçbir açık yuvar öbürünü içermez.
2. Bütün uzaklıkları $1$'e eşit olan üç nokta ve $\varepsilon = 1$. Bunlardan hiçbir ikisi arasındaki uzaklık en az $2$ değildir ve $1$ yarıçaplı bir açık yuvar yalnızca merkezini içerir.
:::

::: solution exr:rmn-packing
*Birinci eşitsizlik.* $N(T, d, \varepsilon) = \infty$ ise ispatlanacak bir şey yoktur. Değilse $y_1, \ldots, y_N \in T$, $N = N(T, d, \varepsilon)$ noktalı bir ağ olsun ve $x_1, \ldots, x_k \in T$ noktaları arasındaki uzaklıklar en az $2 \varepsilon$ olsun. Her $x_i$ için $d(x_i, y_j) < \varepsilon$ olan bir $y_j$ seçin. Farklı iki $x_i$ ve $x_l$ noktası aynı $y_j$'yi almaz, çünkü o zaman $d(x_i, x_l) < 2 \varepsilon$ olur. Demek ki $k \le N$.

*İkinci eşitsizlik.* $P(T, d, \varepsilon) = \infty$ ise ispatlanacak bir şey yoktur. Değilse doğal sayılardan oluşan bir kümenin supremumuna, aralarındaki uzaklıklar en az $\varepsilon$ olan $x_1, \ldots, x_P \in T$ noktalarıyla ulaşılır. Hepsine uzaklığı en az $\varepsilon$ olan bir $x \in T$ noktası bunlara eklenebilirdi. Demek ki böyle bir nokta yoktur, $x_i$ noktaları bir ağdır ve $N(T, d, \varepsilon) \le P$ olur.
:::

::: solution exr:rmn-net-norm
Her maddenin birinci eşitsizliği Cauchy ve Schwarz eşitsizliğidir: $\lvert \langle Ax, y \rangle \rvert \le \lVert A \rVert \lvert x \rvert \lvert y \rvert$.

1. $M$, ağlar üzerindeki supremum olsun. $\langle Ax, y \rangle = \lVert A \rVert$ olan $x$ ve $y$ birim vektörleri vardır: birinci tekil vektör çifti. $\lvert x - x_0 \rvert \le \varepsilon$ ve $\lvert y - y_0 \rvert \le \varepsilon$ olacak şekilde $x_0 \in \mathcal N$ ve $y_0 \in \mathcal M$ seçin. O zaman şu elde edilir:
$$ \langle Ax, y \rangle = \langle Ax_0, y_0 \rangle + \langle A(x - x_0), y \rangle + \langle Ax_0, y - y_0 \rangle \le M + 2 \varepsilon \lVert A \rVert , $$
çünkü $\lvert y \rvert = \lvert x_0 \rvert = 1$. Demek ki $(1 - 2 \varepsilon) \lVert A \rVert \le M$ ve $1 - 2 \varepsilon > 0$ olur.
2. Mutlak değeri en büyük olan bir özdeğerin bir özvektörü için $\lvert \langle Sx, x \rangle \rvert = \lVert S \rVert$ olur. $\lvert x - x_0 \rvert \le \varepsilon$ olacak şekilde $x_0 \in \mathcal N$ seçin. Aynı üç terim, $y = x$ ve $y_0 = x_0$ ile $\lVert S \rVert \le M + 2 \varepsilon \lVert S \rVert$ verir.
:::

::: solution exr:rmn-cube
1. Uzaklıkları en az $r + 1$ olan en büyük bir küme alın. Küpün her noktasının bu kümenin noktalarından birine uzaklığı en çok $r$'dir, yoksa o nokta kümeye eklenebilirdi. Demek ki $r$ yarıçaplı yuvarlar küpü örter ve $2^n \le P(T, d_H, r + 1) \, V(n, r)$ olur. Uzaklıklar en az $2s + 1$ ise noktaların çevresindeki $s$ yarıçaplı yuvarlar üçgen eşitsizliği gereğince ayrıktır. Demek ki $P(T, d_H, 2s + 1) \, V(n, s) \le 2^n$.
2. $r = \lfloor n/4 \rfloor$ olsun. $2^{-n} V(n, r)$ sayısı, $n$ bağımsız adil bitin toplamının en çok $\frac n4 = \frac n2 - \frac n4$ olma olasılığıdır. @thm:hoeffding gereğince bu, en çok $e^{-2 (n/4)^2/n} = e^{-n/8}$'dir. Demek ki madde 1, uzaklıkları en az $r + 1 > \frac n4$ olan en az $e^{n/8}$ nokta verir.
:::

::: solution exr:rmn-symmetric
$K > 0$ kabul edebiliriz. Bir $x$ birim vektörü için $\langle Sx, x \rangle = \sum_i S_{ii} x_i^2 + \sum_{i<j} S_{ij} \cdot 2 x_i x_j$ bağımsız terimlerin bir toplamıdır. Ağırlıkların karelerinin toplamı $\sum_i x_i^4 + 4 \sum_{i<j} x_i^2 x_j^2 \le 2 \lvert x \rvert^4 = 2$ olur. Demek ki @eq:sgv-hoeffding-weights şunu verir: $\mathbb{P}( \lvert \langle Sx, x \rangle \rvert \ge u) \le 2 e^{-u^2/(8K^2)}$. $\mathcal N$, $S^{n-1}$'in en çok $9^n$ noktalı bir $\frac14$-ağı ve $u = K \sqrt{8 (n \log 9 + t^2)}$ olsun. Birleşim sınırı ve @eq:rmn-net-symmetric gereğince, en az $1 - 2e^{-t^2}$ olasılıkla $\lVert S \rVert \le 2u$ olur. Ayrıca $2u \le 2 \sqrt{8 \log 9} \, K (\sqrt n + t) \le 9K (\sqrt n + t)$.
:::

::: solution exr:rmn-decoupling
$i \ne j$ olan $X_i X_j$ ve $X_i X_j'$ çarpımları integrallenebilirdir. $\mathbb{R}$ üzerinde dışbükey bir fonksiyon, afin bir fonksiyonla alttan sınırlıdır. Bu yüzden aşağıda $F$'nin bütün beklenen değerleri, belki $\infty$ değeriyle, vardır ve iki beklenen değerin sırası değiştirilebilir.

1. $i \ne j$ için $\mathbb{E} \, \delta_i (1 - \delta_j) = \frac14$ ve $b_{ii} = 0$ olur. Demek ki $Y_\delta = 4 \sum_{i,j} \delta_i (1 - \delta_j) b_{ij} X_i X_j$ olmak üzere $\langle X, BX \rangle = \mathbb{E}_\delta Y_\delta$ olur. $\delta$ üzerinden beklenen değer için Jensen eşitsizliği $F(\langle X, BX \rangle) \le \mathbb{E}_\delta F(Y_\delta)$ verir.
2. $X$ üzerinden beklenen değer alın: $\mathbb{E} F(\langle X, BX \rangle) \le \mathbb{E}_\delta \, \mathbb{E}_X F(Y_\delta)$. $\delta$'nın $2^n$ değeri üzerinden ortalama, en çok en büyük değer kadardır. Demek ki $\mathbb{E} F(\langle X, BX \rangle) \le \mathbb{E} F(Y_\delta)$ olan bir $I = \{ i : \delta_i = 1 \}$ kümesi vardır. Burada $Y_\delta = 4 \sum_{i \in I, j \notin I} b_{ij} X_i X_j$, bağımsız olan $(X_i)_{i \in I}$ ve $(X_j)_{j \notin I}$ ailelerine bağlıdır. İkinci ailenin yerine $(X_j')_{j \notin I}$ koyarsak toplamın dağılımı aynı kalır. Yeni toplama $Z$ diyelim.
3. $\mathcal G$, $i \in I$ için $X_i$ ve $j \notin I$ için $X_j'$ tarafından üretilsin. $4 \langle X, BX' \rangle$ ifadesinin diğer terimleri, $i \notin I$ ya da $j \in I$ olan $X_i X_j'$ çarpımlarının katlarıdır. Birinci durumda $X_i$, $\mathcal G$ ve $X_j'$'den bağımsızdır ve beklenen değeri $0$'dır; ikinci durumda $X_j'$, $\mathcal G$ ve $X_i$'den bağımsızdır ve beklenen değeri $0$'dır. Demek ki bu terimlerin her birinin koşullu beklenen değeri $0$'dır ve $\mathbb{E}[ 4 \langle X, BX' \rangle \mid \mathcal G ] = Z$ olur. @thm:cexp-conditional-jensen gereğince $\mathbb{E} F(Z) \le \mathbb{E} F(4 \langle X, BX' \rangle)$ olur. Sağ taraf $\infty$ ise ispatlanacak bir şey yoktur.
:::

::: solution exr:rmn-mean-norm
$a = 6K (\sqrt m + \sqrt n)$ olsun ve integralde $u = a + 6Kt$ koyun. $C = 6$ ile @thm:rmn-upper gereğince şu elde edilir:
$$ \mathbb{E} \lVert A \rVert \le a + 6K \int_0^\infty 2 e^{-t^2} \, dt = a + 6K \sqrt\pi \le 12K (\sqrt m + \sqrt n) , $$
çünkü $\sqrt\pi < 2 \le \sqrt m + \sqrt n$.
:::

::: solution exr:rmn-lower
1. Cauchy ve Schwarz eşitsizliği gereğince $\lVert G \rVert \ge \lvert G e_1 \rvert \ge \frac{1}{\sqrt m} \sum_{i=1}^m \lvert g_{i1} \rvert$ olur. $\mathbb{E} \lvert g_{i1} \rvert = \sqrt{2/\pi}$ olduğundan $\mathbb{E} \lVert G \rVert \ge \sqrt{2/\pi} \, \sqrt m$ olur. Devrik matris $\sqrt{2/\pi} \, \sqrt n$ verir. İki sınırın ortalaması $\frac{1}{\sqrt{2\pi}} (\sqrt m + \sqrt n)$'dir.
2. $Gx$'in birinci koordinatı $\lvert G_1 \rvert$'dir. $G_2, \ldots, G_m$ satırları $x$'ten bağımsızdır, bu yüzden $G_1$'in her değeri için diğer $\langle G_i, x \rangle$ koordinatları bağımsızdır ve dağılımları $N(0, 1)$'dir. Demek ki $\lvert Gx \rvert^2$'nin dağılımı, $n + (m - 1)$ tane bağımsız standart Gauss değişkeninin karelerinin toplamının dağılımıdır. Beklenen değeri $m + n - 1$'dir ve $\lVert G \rVert \ge \lvert Gx \rvert$ olur.
:::

::: solution exr:rmn-distance
$P$, $H$'nin boyutu $k$ olan ortogonal tümleyenine ortogonal izdüşüm olsun. O zaman $\operatorname{dist}(X, H)^2 = \lvert PX \rvert^2 = \langle X, PX \rangle$ olur ve bunun beklenen değeri $\sum_i P_{ii} = \operatorname{tr} P = k$'dir. Ayrıca $\lVert P \rVert_F^2 = \operatorname{tr} P^{\mathsf T} P = k$ ve $\lVert P \rVert = 1$ olur. @prop:sgv-norm gereğince $1 = \mathbb{E} X_i^2 \le K^2$, dolayısıyla $K \ge 1$ olur.

$z = \operatorname{dist}(X, H)/\sqrt k$ ve $\delta = t/\sqrt k$ olsun. $\lvert z - 1 \rvert \ge \delta$ ise $\lvert z^2 - 1 \rvert = \lvert z - 1 \rvert (z + 1) \ge \max(\delta, \delta^2)$ olur, çünkü $z + 1 \ge \max(1, \lvert z - 1 \rvert)$. Demek ki $u = \max(t \sqrt k, t^2)$ olmak üzere $\lvert \langle X, PX \rangle - k \rvert \ge u$ olur. @eq:rmn-hanson-wright eşitsizliğinde şunlar geçerlidir:
$$ \frac{u^2}{K^4 k} \ge \frac{t^2}{K^4} \qquad \text{ve} \qquad \frac{u}{K^2} \ge \frac{t^2}{K^2} \ge \frac{t^2}{K^4} . $$
Bu, aynı $c$ ile @eq:rmn-distance eşitsizliğidir.
:::

::: solution exr:rmn-low-rank
$X = \sum_{k \le r} s_k u_k v_k^{\mathsf T}$ bir tekil değer ayrışımı olsun; burada bazı $s_k$ değerleri $0$ olabilir. $Y$'nin sütunları $s_k u_k$, $Z$'nin sütunları ortonormal $v_k$ vektörleri olsun. O zaman $X = Y Z^{\mathsf T}$ ve $\lVert Y \rVert_F = \lVert X \rVert_F \le 1$ olur.

$Y$ matrisleri, $\mathbb{R}^{mr}$'nin $\lVert \cdot \rVert_F$ normuna göre birim yuvarını oluşturur. $Z$ matrisleri, $\mathbb{R}^{nr}$'nin operatör normuna göre birim yuvarındadır. @eq:rmn-volume ispatında, $\mathbb{R}^d$'de $\rho$ yarıçaplı bir yuvarın hacmi her norm için $\rho^d v$'dir. Demek ki bu iki kümenin içinde $\varepsilon/2$ yarıçapı için, en çok $(1 + \frac4\varepsilon)^{mr} \le (\frac5\varepsilon)^{mr}$ ve $(\frac5\varepsilon)^{nr}$ noktalı ağlar vardır. $X = Y Z^{\mathsf T}$ için ağlardan $Y'$ ve $Z'$ seçin. O zaman şu elde edilir:
$$ \lVert Y Z^{\mathsf T} - Y' Z'^{\mathsf T} \rVert_F \le \lVert Y - Y' \rVert_F \lVert Z \rVert + \lVert Y' \rVert_F \lVert Z - Z' \rVert < \frac\varepsilon2 + \frac\varepsilon2 . $$
$Y' Z'^{\mathsf T}$ matrisleri $R_r$'dedir ve bunlardan en çok $(5/\varepsilon)^{(m+n)r}$ tane vardır.
:::

::: solution exr:rmn-density
1. @lem:rmn-inverse gereğince $1/R$'nin dağılımı $\lvert g_1 \rvert$'in dağılımıdır ve yoğunluğu $s > 0$ için $\sqrt{2/\pi} \, e^{-s^2/2}$'dir. Demek ki $\mathbb{P}(R \le r) = \mathbb{P}(\lvert g_1 \rvert \ge 1/r)$ olur ve $R$'nin yoğunluğu $r > 0$ için $\sqrt{2/\pi} \, r^{-2} e^{-1/(2r^2)}$'dir. Bu yoğunluk yalnızca $r^{-2}$ gibi azalır.
2. Ortogonal bir $U$ için $(GU)^{-1} e_1 = U^{\mathsf T} G^{-1} e_1$ olur. Demek ki $z = G^{-1} e_1$ vektörünün dağılımı ortogonal dönüşümler altında değişmez. $V$, $G$'den bağımsız ve Haar dağılımlı (@thm:rmk-haar) rastgele bir ortogonal matris olsun. O zaman $z$'nin dağılımı $Vz$'nin dağılımıdır. $z$ verildiğinde $Vz/\lvert Vz \rvert$'nin dağılımı dönmeler altında değişmez, bu yüzden küre üzerinde düzgündür ve $\lvert Vz \rvert = \lvert z \rvert$ olur. Demek ki yön düzgün dağılımlıdır ve uzunluktan bağımsızdır.
3. $s_n(G) \le \varepsilon/\sqrt n$ ise $\lVert G^{-1} \rVert_F \ge \lVert G^{-1} \rVert \ge \sqrt n/\varepsilon$ olur ve $n$ tane $G^{-1} e_i$ vektöründen birinin uzunluğu en az $1/\varepsilon$'dur. Birleşim sınırı ve @eq:rmn-inverse şunu verir: $\mathbb{P}(s_n(G) \le \varepsilon/\sqrt n) \le \sqrt{2/\pi} \, n \, \varepsilon$. Rastgele yön, $n$ çarpanının yerine $4$ koyar.
:::

::: solution exr:rmn-three-groups
1. $\bar A = q \, e e^{\mathsf T} + (p - q) \sum_a \mathbf{1}_a \mathbf{1}_a^{\mathsf T}$ olur; burada $\mathbf{1}_a$, $a$ grubu için birler içeren vektördür. Üç $\mathbf{1}_a$ vektörünün germesi üzerinde ikinci kısım, birim dönüşümün $h$ katıdır. Demek ki özdeğerler şunlardır: $e$ için $nq + h$, germenin toplamı $0$ olan vektörleri için iki kez $h$, geri kalanı için $0$. $h$ özdeğeri çift katlıdır, bu yüzden teoremin $\gamma$ boşluğu $0$'dır.
2. $\Lambda$, $A$'nın en büyük üç özdeğerinin köşegen matrisi olsun; o zaman $AY = Y \Lambda$ olur. @cor:man-weyl gereğince bunlar en az $h - \lVert E \rVert \ge h/2$'dir. $(I - \Pi) \bar A = 0$ olduğundan şu elde edilir:
$$ (I - \Pi) Y \Lambda = (I - \Pi) A Y = (I - \Pi) E Y . $$
Demek ki $\lVert Y - \Pi Y \rVert \le \lVert E \rVert \, \lVert \Lambda^{-1} \rVert \le 2 \lVert E \rVert / h$.
3. $\bar A$'nın görüntüsü $\mathbf{1}_a$ vektörlerinin germesidir, bu yüzden $\Pi Y$'nin sütunları gruplar üzerinde sabittir. $\Pi Y = UM$ yazın; burada $U$'nun sütunları ortonormal $\sqrt{3/n} \, \mathbf{1}_a$ vektörleridir ve $M = U^{\mathsf T} Y$ bir $3 \times 3$ matristir. $\sqrt n \, \Pi Y$'nin $a$ grubuna ait satırı, $M$'nin $a$ satırının $\sqrt3$ katıdır. Ayrıca $M^{\mathsf T} M = Y^{\mathsf T} \Pi Y = I - (Y - \Pi Y)^{\mathsf T} (Y - \Pi Y)$ olur. $\lVert E \rVert \le h/4$ ise bunun en küçük özdeğeri en az $1 - \frac14$'tür. Demek ki farklı iki satır arasındaki uzaklık en az $\sqrt3 \cdot \sqrt{3/4} \cdot \sqrt2 = \frac{3}{\sqrt2} > 2$'dir.

    $\sqrt n (Y - \Pi Y)$ matrisinin rankı en çok $3$'tür, bu yüzden Frobenius normunun karesi en çok $3n (2 \lVert E \rVert/h)^2$ olur. Uzunluğu $\frac12$'den büyük olan her satır buna $\frac14$'ten fazla ekler. Demek ki böyle satırların sayısı $48 n \lVert E \rVert^2/h^2$'den azdır. @eq:rmn-noise ispatı üç grup için de, en az $1 - 2e^{-n}$ olasılıkla $\lVert E \rVert \le 6 \sqrt n$ verir. $h = n(p - q)/3$ ile bu sayı $15\,552/(p - q)^2$'nin altındadır ve bu, $n$'ye bağlı olmayan bir sınırdır. Diğer bütün satırların kendi gruplarının satırına uzaklığı en çok $\frac12$'dir, bu yüzden bir grubun kişileri birbirlerine, başka bir grubun kişilerine olduğundan daha yakındır.
:::

::: solution exr:rmn-komlos
$X_1, \ldots, X_n$ satırlar, $V_k$, $X_1, \ldots, X_k$ vektörlerinin germesi ve $N = n - L$ olsun. Matris, ancak ve ancak bir $k \in \{0, \ldots, n - 1\}$ için $X_{k+1} \in V_k$ ise tekildir.

1. Boyutu $d$ olan bir alt uzayda, her vektörü belirleyen $d$ koordinat vardır. Demek ki alt uzay en çok $2^d$ işaret vektörü içerir. $X_{k+1}$, $V_k$'den bağımsız ve $\dim V_k \le k$ olduğundan $\mathbb{P}(X_{k+1} \in V_k) \le 2^{k-n}$ olur. $k < N$ üzerinden toplam $2^{-L}$'nin altındadır.
2. $a_i \ne 0$ olan $k$ koordinat seçin, diyelim ki ilk $k$ koordinatı, ve diğer işaretleri sabit tutun. O zaman $\sum_{i \le k} a_i \varepsilon_i$ sabit bir $b$ sayısı olmalıdır. $a_i$ ile $\varepsilon_i$'nin işaretlerini birlikte değiştirebiliriz, bu yüzden $i \le k$ için $a_i > 0$ olsun. $\mathcal S$, çözümlere ait $\{ i \le k : \varepsilon_i = 1 \}$ kümelerinin ailesi olsun. $\mathcal S$'deki hiçbir küme bir başkasını içermez, çünkü daha büyük bir küme daha büyük bir toplam verir. $\{1, \ldots, k\}$'nin elemanlarını düzgün rastgele bir sırayla birer birer ekleyin. $j$ elemanlı belirli bir küme bu yol üzerinde $1/\binom kj \ge 1/\binom{k}{\lfloor k/2 \rfloor}$ olasılıkla ortaya çıkar. $\mathcal S$'nin en çok bir kümesi ortaya çıkar. Demek ki $\mathcal S$'nin en çok $\binom{k}{\lfloor k/2 \rfloor}$ üyesi vardır. Her kümenin olasılığı $2^{-k}$'dir, bu yüzden sınır, diğer işaretlerin bütün değerleri için geçerlidir.

    Sınır $k = 1, 2$ için $\frac12$'dir ve $k$ ile artmaz. Ayrıca en çok $1/\sqrt k$'dir. $k = 2m$ için $\binom{2m}{m} 4^{-m}$'nin karesi $\prod_{j \le m} \big( \frac{2j-1}{2j} \big)^2 \le \prod_{j \le m} \frac{2j-1}{2j} \cdot \frac{2j}{2j+1} = \frac{1}{2m+1}$ olur ve $k = 2m - 1$ için sınırın değeri $2m$ için olanla aynıdır.
3. Böyle bir vektörün var olduğunu varsayalım. Sıfırdan farklı koordinatlarının sayısı $k \ge 1$ en az olan bir $a$ alın ve $S$ bu koordinatların kümesi olsun. İlk $N$ satır, $S$'ye kısıtlandığında bir $N \times k$ matris oluşturur. Bunun çekirdeğinin boyutu $1$'dir. Öyle olmasaydı çekirdeğin bağımsız iki vektörünün bir bileşiminin sıfırdan farklı koordinatları daha az olurdu. Demek ki satırlardan $k - 1$ tanesi $a$'yı bir çarpan farkıyla belirler ve diğer $N - k + 1$ satır bunlardan bağımsızdır ve $a$'ya ortogonaldir. Madde 2 gereğince, $S$ ve $k - 1$ satır sabit tutulduğunda bunun olasılığı en çok $2^{-(N - k + 1)}$'dir. Birleşim sınırı en çok şunu verir:
$$ \sum_{1 \le k < n/20} \binom nk \binom{N}{k-1} 2^{-(N - k + 1)} \le \frac{n}{20} \, (20e)^{n/10} \, 2^{-0.95n + L} \le \frac{n}{20} \, 2^{L - 0.37n} \to 0 . $$
Burada $k \le n$ için $k$ ile artan $\binom nk \le (en/k)^k$ sınırını ve $(20e)^{1/10} < 2^{0.58}$ eşitsizliğini kullandık.

*Son kısım.* $k \ge N$ olsun ve madde 3'teki olayın gerçekleştiğini ve $V_k \ne \mathbb{R}^n$ olduğunu varsayalım. @lem:rmn-inverse ispatındaki gibi, $V_k$'ye ortogonal olan ve $X_1, \ldots, X_k$'nin ölçülebilir bir fonksiyonu olan bir $a$ birim vektörü vardır. Bu vektörün sıfırdan farklı en az $n/20$ koordinatı vardır, bu yüzden madde 2, $X_{k+1} \in V_k$ olayının koşullu olasılığı için $\sqrt{20/n}$ sınırını verir. Hepsi birlikte şunu verir:
$$ \mathbb{P}(A \text{ tekildir}) \le 2^{-L} + \frac{n}{20} \, 2^{L - 0.37n} + L \sqrt{\frac{20}{n}} \to 0 \qquad \text{şu değer için: } L = \lceil \log n \rceil . $$
:::

::: solution exr:rmn-errors
1. Paketin testi, tabloları $0, \ldots, 19$ tohumlarıyla çeker.

| $p - q$ | $0.20$ | $0.16$ | $0.12$ | $0.08$ | $0.04$ |
| --- | --- | --- | --- | --- | --- |
| ortalama hata sayısı | $0$ | $0$ | $0.65$ | $14.5$ | $147.05$ |
| $n(p - q)/2$ | $40$ | $32$ | $24$ | $16$ | $8$ |

2. Bilgi olmadan bu sayı $\frac n2 = 200$'e yakındır, biraz altındadır, çünkü iki adlandırmadan daha iyi olanını alırız. $n(p-q)/2$, gürültünün $16$ olan normuna yaklaşınca hatalar hızla artar. $p - q = 0.08$ için iki sayı eşittir ve $0.04$'te kişilerin üçte birinden fazlası yanlış gruptadır.
:::

::: solution exr:rmn-lean-net
Formun $x$'teki değerini, ağın $y$ noktasındaki değeri ile $x - y$ içeren iki terime ayırın. Bu ikisinin her biri en çok $\lVert S \rVert \varepsilon$'dur.

```lean
open scoped InnerProductSpace

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (S : E →L[ℝ] E) (N : Set E) (ε M : ℝ) (hε : ε < 1 / 2)
    (hS : ∃ x, ‖x‖ = 1 ∧ |⟪S x, x⟫_ℝ| = ‖S‖)
    (hN : ∀ x, ‖x‖ = 1 → ∃ y ∈ N, ‖y‖ = 1 ∧ ‖x - y‖ ≤ ε)
    (hM : ∀ y ∈ N, |⟪S y, y⟫_ℝ| ≤ M) :
    ‖S‖ ≤ M / (1 - 2 * ε) := by
  obtain ⟨x, hx, hSx⟩ := hS
  obtain ⟨y, hyN, hy, hxy⟩ := hN x hx
  have split : ⟪S x, x⟫_ℝ = ⟪S y, y⟫_ℝ + (⟪S (x - y), x⟫_ℝ + ⟪S y, x - y⟫_ℝ) := by
    rw [map_sub, inner_sub_left, inner_sub_right]
    ring
  have small : ‖S‖ * ‖x - y‖ ≤ ‖S‖ * ε := mul_le_mul_of_nonneg_left hxy (norm_nonneg S)
  have first : |⟪S (x - y), x⟫_ℝ| ≤ ‖S‖ * ε := by
    have h1 := abs_real_inner_le_norm (S (x - y)) x
    rw [hx, mul_one] at h1
    exact h1.trans ((S.le_opNorm (x - y)).trans small)
  have second : |⟪S y, x - y⟫_ℝ| ≤ ‖S‖ * ε := by
    have h1 := abs_real_inner_le_norm (S y) (x - y)
    have h2 := S.le_opNorm y
    rw [hy, mul_one] at h2
    exact h1.trans ((mul_le_mul_of_nonneg_right h2 (norm_nonneg _)).trans small)
  have total : ‖S‖ ≤ M + (‖S‖ * ε + ‖S‖ * ε) := by
    have h1 := abs_add_le ⟪S y, y⟫_ℝ (⟪S (x - y), x⟫_ℝ + ⟪S y, x - y⟫_ℝ)
    have h2 := abs_add_le ⟪S (x - y), x⟫_ℝ ⟪S y, x - y⟫_ℝ
    rw [← split, hSx] at h1
    linarith [hM y hyN]
  rw [le_div_iff₀ (by linarith)]
  linarith
```
:::
