---
title: "Çözümler"
source: content/C5-data-analysis/03-pca/solutions.md
source_hash: "6fe2de3a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:eym-opening
1. Bu üç pikselin merkezlenmiş sütunları 0'dır, dolayısıyla her biri için $S$'nin $l$ sütunu 0'dır. O zaman $S e_l = 0$ olur ve bu piksellerin üç $e_l$ birim vektörü, özdeğeri 0 olan özvektörlerdir.
2. Merkezlenmiş veri 2 ile, dolayısıyla $S$ 4 ile çarpılır. Özdeğerler 4 ile çarpılır ve özvektörler aynı kalır. Demek ki temel doğrultular ve varyansın payları değişmez.
3. Hayır. @thm:best-subspace gereğince bütün düzlemler arasında en çok varyansı ilk iki temel doğrultu tutar ve @eq:eym-trace-max biçiminde $\operatorname{tr}(W^{\mathsf T} S W)$'nin en büyük değeri $\lambda_1 + \lambda_2$'dir.
:::

::: answer chk:eym-svd
1. $\lambda_j = \sigma_j^2 / (n - 1)$, $36 / 9 = 4$, $9 / 9 = 1$ ve 0 verir. Birinci bileşenin payı $4 / 5 = 0.8$'dir.
2. Tekil değer ayrışımı doğru kalmalıdır: $X_c = U \Sigma V^{\mathsf T}$ için $u_j = X_c v_j / \sigma_j$ gerekir. $v_j$ işaretini değiştirir ve $u_j$ değiştirmezse $\sigma_j u_j v_j^{\mathsf T}$ teriminin işareti değişir ve çarpım artık $X_c$ olmaz.
3. Mertebesi 10 000 olan $S$ yerine, mertebesi 50 olan $G = X_c X_c^{\mathsf T}$ Gram matrisini köşegenleştirir.
:::

::: answer chk:eym-choose
1. Özdeğerlerin toplamı izdir. Bir korelasyon matrisinin her köşegen elemanı, bir değişkenin kendisiyle korelasyonudur ve bu 1'dir. Dolayısıyla iz $p$'dir.
2. Özdeğerlerin ortalaması $4.5729 / 4 = 1.1432$'dir. Yalnızca $\lambda_1 = 4.2282$ bunun üstündedir, dolayısıyla Kaiser kuralı bir bileşen tutar.
3. Bir örneklem kovaryansının en büyük özdeğeri, bütün birim doğrultular üzerindeki en büyük örneklem varyansıdır. Dolayısıyla en az her sütunun örneklem varyansı kadardır. Bunların her birinin beklenen değeri gerçek varyanstır, dolayısıyla en büyük özdeğerin beklenen değeri en az o kadar büyüktür ve uygulamada daha büyüktür.
:::

::: answer chk:eym-milestone
1. Tekil değerler 4, 2 ve 1, en iyi matris $\operatorname{diag}(4, 0, 0)$'dır. Hatalar 2-normda 2, Frobenius normunda $\sqrt{2^2 + 1^2} = \sqrt 5$, nükleer normda $2 + 1 = 3$'tür.
2. Hayır. Bir normdur ve elemanların yer değiştirmesi onu değiştirmez, ama bir işaret değişikliği değiştirir: $\Phi(1, -1) = 1$ ve $\Phi(1, 1) = 3$.
3. Burada $\sigma_1 = \sigma_2 = 1$'dir, dolayısıyla $\sigma_k > \sigma_{k+1}$ koşulu sağlanmaz. Her $u$ birim vektörü için $u u^{\mathsf T}$ matrisinin rankı 1'dir ve $I - u u^{\mathsf T}$'nin Frobenius normu 1, yani en küçük hatadır. Demek ki sonsuz sayıda en iyi yaklaşım vardır.
:::

::: answer chk:eym-stability
1. Bir yük yalnızca işareti farkıyla belirlidir, dolayısıyla $v_j$ ve $-v_j$ aynı bileşeni anlatır. Doğrular arasındaki açı bu işaretlere bağlı değildir.
2. $0.1 \le g / 2$ olduğundan ikinci biçim $\sin \theta_{\max} \le 2 \cdot 0.1 / 1 = 0.2$ verir.
3. $S$'nin ilk iki özvektörünün gerdiği uzay. $\lambda_2(\Sigma) - \lambda_3(\Sigma)$ boşluğu pozitif olduğundan bu uzay, $k = 2$ ile @thm:eym-direction-stability gereğince kararlıdır. Tek tek $v_1$ ve $v_2$ doğrultuları kararlı değildir.
:::

::: answer chk:eym-mds
1. Satır ortalamalarının hepsi ve ortalama $\frac12$'dir, dolayısıyla @eq:eym-double-centre, $b_{11} = b_{22} = \frac14$ ve $b_{12} = -\frac14$ verir. $\frac12$ özdeğerinin özvektörü $(1, -1) / \sqrt 2$'dir ve klasik ölçekleme, aralarındaki uzaklık 1 olan $\frac12$ ve $-\frac12$ noktalarını verir.
2. $J \mathbf{1} = 0$ olduğundan $B \mathbf{1} = -\frac12 J D J \mathbf{1} = 0$ elde ederiz.
3. @thm:eym-torgerson ispatı gereğince, boyutu $100 \times 5$ olan bir $Y$ ile $B = (JY)(JY)^{\mathsf T}$'dir. Dolayısıyla $\operatorname{rank} B \le 5$ olur.
:::

::: answer chk:eym-beyond
1. $h_j$'nin elemanları, $j$ değişkeninin ilk iki skorla korelasyonlarıdır. $p$ bileşenin hepsiyle skorlar $Z = U \Sigma V^{\mathsf T}$'yi tam olarak verir ve $j$ değişkeninin bütün skorlarla korelasyonlarının karelerinin toplamı, onun varyansı olan 1'dir. Demek ki bunların ilk ikisinin toplamı en çok 1'dir.
2. $\hat \sigma^2 = (1 + 1 + 1) / 3 = 1$. $R = I$ için $\hat W$'nin sütunlarının uzunluklarının kareleri $6 - 1 = 5$ ve $3 - 1 = 2$'dir. Başka $R$'ler için sütunlar değişir ve uzunlukların karelerinin toplamı 7 kalır.
3. Temel bileşenler artıkların karelerinin toplamını minimize eder. Büyüklüğü 10 olan bir artık toplama 100, büyüklüğü 1 olan bir artık 1 ekler. Demek ki uzak bir nokta birçok yakın nokta kadar ağır basar ve en iyi düzlem ona doğru döner.
:::

## Alıştırmalar

::: solution exr:eym-iris-share
Toplam varyans $4.2282 + 0.2427 + 0.0782 + 0.0238 = 4.5729$'dur. Paylar $\%92.46$, $\%5.31$, $\%1.71$ ve $\%0.52$'dir. Bir bileşen $\%92.46$'yı, iki bileşen $\%97.77$'yi tutar, dolayısıyla $\%95$'i iki bileşen tutar.
:::

::: solution exr:eym-rank-one
Matris simetriktir; özdeğerleri 4 ve 2, özvektörleri $(1, 1) / \sqrt 2$ ve $(1, -1) / \sqrt 2$'dir. İki özdeğer de pozitiftir, dolayısıyla $\Sigma = \operatorname{diag}(4, 2)$ ve $U = V$ bu özvektörlerin matrisi olmak üzere $A = U \Sigma U^{\mathsf T}$ bir tekil değer ayrışımıdır. O zaman
$$ A_1 = 4 \cdot \frac12 \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} = \begin{pmatrix} 2 & 2 \\ 2 & 2 \end{pmatrix} , \qquad A - A_1 = \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix} . $$
$A - A_1$ matrisinin sıfırdan farklı tek tekil değeri $\sigma_2 = 2$'dir. Demek ki iki hata da 2'dir.
:::

::: solution exr:eym-double-centre
Uzaklıkların kareleri şunu verir:
$$ D = \begin{pmatrix} 0 & 1 & 9 \\ 1 & 0 & 4 \\ 9 & 4 & 0 \end{pmatrix} , \qquad r = \bigl( \tfrac{10}{3}, \tfrac53, \tfrac{13}{3} \bigr) , \qquad m = \tfrac{28}{9} . $$
O zaman @eq:eym-double-centre şunu verir:
$$ B = \frac19 \begin{pmatrix} 16 & 4 & -20 \\ 4 & 1 & -5 \\ -20 & -5 & 25 \end{pmatrix} = y y^{\mathsf T} , \qquad y = \bigl( -\tfrac43, -\tfrac13, \tfrac53 \bigr) . $$
Demek ki $B$'nin rankı 1'dir. Özdeğeri, $y / \lVert y \rVert$ özvektörüyle, $\lVert y \rVert^2 = \frac{42}{9} = \frac{14}{3}$'tür. Klasik ölçekleme işaret farkıyla $Y_1 = y$'yi, yani $-\frac43$, $-\frac13$ ve $\frac53$ noktalarını verir. Bunlar, verilen noktaların $\frac43$ ortalamaları kadar kaydırılmış hâlidir.
:::

::: solution exr:eym-ky-fan-small
$n - 1 = 149$ ile tekil değerler $\sqrt{149 \cdot 4.2282} = 25.10$, $6.01$, $3.41$ ve $1.88$'dir. @thm:eym-mirsky-approximation ve sonuçları gereğince en küçük hatalar 2-normda $\sigma_2 = 6.01$, Frobenius normunda $(\sigma_2^2 + \sigma_3^2 + \sigma_4^2)^{1/2} = 7.17$'dir. Nükleer normda $\sigma_2 + \sigma_3 + \sigma_4 = 11.31$, Ky Fan 2-normunda $\sigma_2 + \sigma_3 = 9.43$'tür. $A_1 = \sigma_1 u_1 v_1^{\mathsf T} = X_c v_1 v_1^{\mathsf T}$ matrisi, yani merkezlenmiş çiçeklerin birinci bileşenden yeniden oluşturulması, dördüne de ulaşır. `TestIrisEigenvalues` testi bu değerleri kontrol eder.
:::

::: solution exr:eym-gauge-monotone
$x$'in $D y$ vektörlerinin dışbükey bir bileşimi olduğunu $\nu$ üzerinde tümevarımla gösteririz. $\nu = 1$ için, $y_1 > 0$ ise $t = x_1 / y_1$, $y_1 = 0$ ise $t = 1$ olsun. O zaman $x_1 = \frac{1 + t}{2} y_1 + \frac{1 - t}{2} (-y_1)$ olur.

Tümevarım adımı için $x', y' \in \mathbb{R}^{\nu - 1}$ ile $x = (x', x_\nu)$ ve $y = (y', y_\nu)$ yazın. Tümevarımla, $c_{D'} \ge 0$ ve $\sum c_{D'} = 1$ olmak üzere $x' = \sum_{D'} c_{D'} D' y'$ olur. $\nu = 1$ durumu gereğince, $0 \le a \le 1$ ile $x_\nu = a y_\nu + (1 - a)(-y_\nu)$'dür. O zaman
$$ x = \sum_{D'} c_{D'} \Bigl( a \begin{pmatrix} D' y' \\ y_\nu \end{pmatrix} + (1 - a) \begin{pmatrix} D' y' \\ -y_\nu \end{pmatrix} \Bigr) , $$
olur; bu, $D y$ vektörlerinin $c_{D'} a$ ve $c_{D'} (1 - a)$ ağırlıklarıyla dışbükey bir bileşimidir.

Bir norm dışbükeydir ve her $D$ için $\Phi(D y) = \Phi(y)$'dir. Dolayısıyla $\Phi(x) \le \sum_D c_D \Phi(D y) = \Phi(y)$ olur.
:::

::: solution exr:eym-ui-gauge
1. Burada $\nu = 2$'dir ve $\operatorname{diag}(x)$, satırları $(x_1, 0, 0)$ ve $(0, x_2, 0)$ olan $2 \times 3$ matristir. Şunları alın:
$$ \tilde P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} , \qquad \tilde P' = \begin{pmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix} . $$
$\tilde P$ çarpanı satırların, $\tilde P'^{\mathsf T}$ ilk iki sütunun yerini değiştirir. Dolayısıyla $\tilde P \operatorname{diag}(x) \tilde P'^{\mathsf T}$'nin satırları $(x_2, 0, 0)$ ve $(0, x_1, 0)$'dır; bu, $\operatorname{diag}(Px)$'tir.
2. $\operatorname{diag}(1, 0)$'ın ve $\operatorname{diag}(0, 1)$'in tekil değerleri $(1, 0)$'dır, dolayısıyla $N$ ikisi için de $\Phi(1, 0) = 1$'dir. Toplamları olan $I$'nın tekil değerleri $(1, 1)$'dir ve $N(I) = 3$'tür. $3 > 1 + 1$ olduğundan üçgen eşitsizliği sağlanmaz.
:::

::: solution exr:eym-gram-trick
İndirgenmiş tekil değer ayrışımından, $V^{\mathsf T} V = I_r$ olduğundan, $G = U \Sigma V^{\mathsf T} V \Sigma U^{\mathsf T} = U \Sigma^2 U^{\mathsf T}$ olur. Dolayısıyla $j \le r$ için $G u_j = \sigma_j^2 u_j$'dir ve $G$, $U$'nun sütunlarının ortogonal tümleyeni üzerinde 0'dır. Sonra $X_c^{\mathsf T} u_j = V \Sigma U^{\mathsf T} u_j = \sigma_j v_j$ olur; bu, @eq:eym-gram-trick içindeki birinci formülü verir. Son olarak $X_c v_j = U \Sigma V^{\mathsf T} v_j = \sigma_j u_j$'dir.

$G$'yi oluşturmanın maliyeti yaklaşık $n^2 p = 2 \cdot 10^8$ işlem, özdeğerlerinin maliyeti $n^3 = 10^6$ mertebesindedir. $S$'yi oluşturmanın maliyeti yaklaşık $n p^2 = 4 \cdot 10^{10}$, özdeğerlerinin maliyeti $p^3 = 8 \cdot 10^{12}$ mertebesindedir. Demek ki $G$ üzerinden giden yol yaklaşık $4 \cdot 10^4$ kat hızlıdır.
:::

::: solution exr:eym-two-norm-unique
$A - B = \operatorname{diag}(2 - b, 1)$'in 2-normu $\max(\lvert 2 - b \rvert, 1)$'dir. Bu, ancak ve ancak $1 \le b \le 3$ ise, @thm:eym-mirsky-approximation gereğince en küçük hata olan $\sigma_2 = 1$'e eşittir. $\sqrt{(2 - b)^2 + 1}$ Frobenius hatası yalnızca $b = 2$ için, yani $B = A_1$ için en küçüktür. @thm:eym-frobenius-unique yalnızca Frobenius normunda teklik iddia eder ve orada $\sigma_1 = 2 > \sigma_2 = 1$ tek en iyi $B = A_1$'i verir. 2-normda en iyi yaklaşım tek olmayabilir.
:::

::: solution exr:eym-standardize
$Z$'nin her sütununun varyansı 1'dir, dolayısıyla $R$'nin her köşegen elemanı 1'dir ve $R$'nin özdeğerlerinin toplamı $\operatorname{tr} R = p$'dir. Ortalamaları 1'dir ve Kaiser kuralı ortalamanın üstündeki bileşenleri tutar. Penguenler için $2.754 + 0.773 + 0.365 + 0.108 = 4.000 = p$'dir.

Kovaryans matrisinde eşik, $\operatorname{tr}(S) / p$ ortalamasıdır. Kütle g cinsinden olduğunda özdeğerler yaklaşık $6.43 \cdot 10^5$, 51.54, 16.04 ve 2.34, ortalamaları 160 840.63'tür. Kaiser kuralı bir bileşen tutar. Bu bileşen varyansın $\%99.99$'unu tutar ve yükü neredeyse kütle eksenidir. Kütle kg cinsinden olduğunda özdeğerler 213.44, 16.12, 2.37 ve 0.15, ortalamaları 58.02'dir. Kaiser kuralı yine bir bileşen tutar ve bu, varyansın $\%91.97$'sini taşır, ama bu kez yükü en büyük olan yüzgeç uzunluğudur.

Demek ki sayım aynıdır, ama bileşen farklı bir değişkeni ölçer. Birimlerin değişmesi bir varyansı bir sabitle çarpar ve hangi değişkenin baskın olduğunu belirleyebilir. Farklı birimlerdeki değişkenler bu yüzden önce standartlaştırılır. `TestPenguinUnits` testi bu sayımları, payları ve yükleri kontrol eder.
:::

::: solution exr:eym-schatten-direct
@eq:eym-weyl-shift gereğince $\sigma_i(A - B) \ge \sigma_{i+k}(A) \ge 0$'dır ve $i + k > \nu$ için $\sigma_{i+k}(A) = 0$'dır. $t \mapsto t^p$, $[0, \infty)$ üzerinde arttığından
$$ \lVert A - B \rVert_{S_p}^p = \sum_{i=1}^{\nu} \sigma_i(A - B)^p \ge \sum_{i=1}^{\nu - k} \sigma_{i+k}(A)^p = \sum_{j > k} \sigma_j^p . $$
2-norm için $\lVert A - B \rVert_2 = \sigma_1(A - B) \ge \sigma_{k+1}(A)$ olur; bu, $i = 1$ durumudur. İki durumda da $A_k$ sınıra ulaşır. Monotonluk adımı terim terim yapıldığından bu akıl yürütmeler @prop:eym-gauge-monotone önermesinin yerini alır. C3 bu normları zaten tekil değerlerin fonksiyonları olarak yazdığından @prop:eym-ui-gauge önermesinin de yerini alırlar.
:::

::: solution exr:eym-frobenius-unique
1. Burada $\sigma_1 = \sigma_2 = 1$ ve $\sigma_3 = 0$'dır, dolayısıyla rankı 1 olan yaklaşımların en küçük hatası 1'dir. $e_1$ ve $e_2$'nin gerdiği uzaydaki bir $w$ birim vektörü için $A w = w$'dur, dolayısıyla $B = w w^{\mathsf T}$'nin rankı 1'dir. O zaman $A - B$, bu düzlemde $w$'ya dik olan doğru üzerine ortogonal izdüşüm matrisidir ve Frobenius normu 1'dir. Demek ki böyle her $B$ bir en iyi yaklaşımdır ve bunların hepsi birbirinden farklıdır.
2. $P$, $B$'nin sütun uzayı üzerine ortogonal izdüşüm matrisi olsun; o zaman $PB = B$'dir. @eq:eym-pythagoras içindeki gibi $\lVert A - B \rVert_F^2 = \lVert (I - P) A \rVert_F^2 + \lVert PA - B \rVert_F^2$ olur. $PA$ matrisinin sütunları $B$'nin sütun uzayındadır, dolayısıyla rankı en çok $k$'dir ve $\lVert A - PA \rVert_F \le \lVert A - B \rVert_F$ olur. $B$ bir en iyi yaklaşımsa eşitlik vardır, dolayısıyla $\lVert PA - B \rVert_F = 0$ ve $B = PA$ olur.
:::

::: solution exr:eym-torgerson
1. $B \mathbf{1} = 0$'dır. $q_1, \dots, q_r$ özvektörleri sıfırdan farklı özdeğerlere aittir, dolayısıyla 0 özdeğerinin bir özvektörü olan $\mathbf{1}$'e ortogonaldirler. Demek ki $\mathbf{1}^{\mathsf T} Q_r = 0$ ve $\mathbf{1}^{\mathsf T} Y = \mathbf{1}^{\mathsf T} Q_r \Lambda_r^{1/2} = 0$ olur.
2. Farklı noktalar arasındaki uzaklıklar pozitiftir. Dört noktanın herhangi üçü, kenarları 1, 1 ve 2 olmak üzere, iki komşu çift ve bir karşılıklı çift oluşturur. $2 \le 1 + 1$ olduğundan üçgen eşitsizliği sağlanır, dolayısıyla bu bir metriktir. Noktalar döngünün sırasındayken
$$ D = \begin{pmatrix} 0 & 1 & 4 & 1 \\ 1 & 0 & 1 & 4 \\ 4 & 1 & 0 & 1 \\ 1 & 4 & 1 & 0 \end{pmatrix} . $$
Bütün satır ortalamaları ve ortalama $\frac32$'dir, dolayısıyla $b_{ij} = -\frac12 (d_{ij} - \frac32)$ olur. Demek ki $B$, birinci satırı $(\frac34, \frac14, -\frac54, \frac14)$ olan dairesel matristir. Özvektörleri $\omega = 1, \mathrm{i}, -1, -\mathrm{i}$ için $(1, \omega, \omega^2, \omega^3)$'tür. Özdeğerleri $\frac34 + \frac14 \omega - \frac54 \omega^2 + \frac14 \omega^3$, yani 0, 2, $-1$ ve 2'dir. $-1$ özdeğeri negatiftir, dolayısıyla @thm:eym-torgerson gereğince hiçbir $\mathbb{R}^k$'nin noktaları bu uzaklıklara sahip değildir.
:::

::: solution exr:eym-direction-stability
$\varepsilon = \lVert S - \Sigma \rVert_2$ olsun. @cor:man-weyl gereğince $\lvert \lambda_k(S) - \lambda_k(\Sigma) \rvert \le \varepsilon$, dolayısıyla $\lambda_k(S) \ge \lambda_k(\Sigma) - \varepsilon$ olur. O zaman $\varepsilon \le g / 2$ iken $\delta = \lambda_k(S) - \lambda_{k+1}(\Sigma) \ge g - \varepsilon \ge g / 2$'dir. Birinci iddia $\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le \varepsilon / \delta \le 2 \varepsilon / g$ verir.

$\Sigma = \operatorname{diag}(1, 0)$ için boşluk $g = 1$, birinci doğrultu $e_1$'dir. $S = \operatorname{diag}(\frac12, \frac12 + \varepsilon)$ olsun. O zaman $S - \Sigma = \operatorname{diag}(-\frac12, \frac12 + \varepsilon)$'un 2-normu $\frac12 + \varepsilon$'dur. $S$'nin en büyük özdeğeri, $e_2$ özvektörüyle, $\frac12 + \varepsilon$'dur, dolayısıyla $\sin \theta = 1$ olur. Demek ki her $\varepsilon > 0$ için birinci doğrultu bir dik açı kadar döner ve $\lVert S - \Sigma \rVert_2 > g / 2$ olunca 1'den küçük hiçbir sınır geçerli değildir.
:::

::: solution exr:eym-mirsky-gauge
$\Phi^D$ fonksiyonu $\Phi$'nin dual normudur (@def:cond-dual-norm), dolayısıyla bir normdur. $Q$ bir permütasyon matrisi ya da elemanları $\pm 1$ olan köşegen bir matris olsun. O zaman $Q$ ortogonaldir ve $\Phi(Q^{\mathsf T} x) = \Phi(x)$'tir, dolayısıyla
$$ \Phi^D(Q y) = \max_{\Phi(x) \le 1} (Q^{\mathsf T} x)^{\mathsf T} y = \max_{\Phi(x') \le 1} x'^{\mathsf T} y = \Phi^D(y) . $$
Demek ki $\Phi^D$ simetrik bir ayar fonksiyonudur. $\Phi(x) = \max \{ x^{\mathsf T} y : \Phi^D(y) \le 1 \}$ formülü, $\Phi^D$'nin dualinin $\Phi$ olduğunu söyler; bu, @prop:cond-dual-dual önermesidir. $\Phi^D$'nin tanımı gereğince bütün $x$ ve $y$ için $x^{\mathsf T} y \le \Phi(x) \Phi^D(y)$ olur.

$\Phi^D(\sigma(B)) \le 1$ olsun. @eq:cond-trace-inequality gereğince
$$ \operatorname{tr}(B^{\mathsf T} A) \le \sum_i \sigma_i(A) \sigma_i(B) \le \Phi(\sigma(A)) \, \Phi^D(\sigma(B)) \le \Phi(\sigma(A)) . $$
Eşitlik için $\Phi^D(y) \le 1$ ve $\sigma(A)^{\mathsf T} y = \Phi(\sigma(A))$ olan bir $y$ seçin; @prop:cond-dual-dual gereğince böyle bir $y$ vardır. $A = U \operatorname{diag}(\sigma(A)) V^{\mathsf T}$ bir tam tekil değer ayrışımı ve $B = U \operatorname{diag}(y) V^{\mathsf T}$ olsun. $B$'nin tekil değerleri azalan sırada $\lvert y_i \rvert$'lerdir, dolayısıyla $\Phi^D$'nin simetrisi gereğince $\Phi^D(\sigma(B)) = \Phi^D(y) \le 1$ olur. Ayrıca $\operatorname{tr}(B^{\mathsf T} A) = \sum_i y_i \sigma_i(A) = \Phi(\sigma(A))$'dır. Bu, formülü ispatlar.

Şimdi $\operatorname{tr}(B^{\mathsf T} (A + A')) = \operatorname{tr}(B^{\mathsf T} A) + \operatorname{tr}(B^{\mathsf T} A')$'dür. Solda $B$ üzerinden maksimum alın ve sağdaki her terimi kendi maksimumuyla sınırlayın. Bu, $\Phi(\sigma(A + A')) \le \Phi(\sigma(A)) + \Phi(\sigma(A'))$ verir.
:::

::: solution exr:eym-ppca
$C = W W^{\mathsf T} + \sigma^2 I$ olsun. $\log \det C$'nin türevi $\operatorname{tr}(C^{-1} \, dC)$, $\operatorname{tr}(C^{-1} S_n)$'ninki $-\operatorname{tr}(C^{-1} \, dC \, C^{-1} S_n)$'dir. $dC = dW \, W^{\mathsf T} + W \, dW^{\mathsf T}$ ile bu şunu verir:
$$ d \ell = -n \operatorname{tr} \bigl( W^{\mathsf T} (C^{-1} - C^{-1} S_n C^{-1}) \, dW \bigr) . $$
Bir durağan noktada $C^{-1} W = C^{-1} S_n C^{-1} W$ olur. $C$ ile çarparak $W = S_n C^{-1} W$ elde edin.

$U$, sütunları ortonormal olan $p \times q$ boyutlu bir matris, $L = \operatorname{diag}(l_1, \dots, l_q)$ ve $R$ ortogonal olmak üzere $W = U L R^{\mathsf T}$ olsun. O zaman $C U = U (L^2 + \sigma^2 I)$, dolayısıyla $C^{-1} U = U (L^2 + \sigma^2 I)^{-1}$ olur. Denklem $S_n U (L^2 + \sigma^2 I)^{-1} L R^{\mathsf T} = U L R^{\mathsf T}$ hâline gelir. $R$ ile çarpın ve $j$. sütunları karşılaştırın. $l_j > 0$ için bu $S_n u_j = (l_j^2 + \sigma^2) u_j$ verir. Demek ki $u_j$, bir $\lambda$ özdeğeriyle $S_n$'nin bir özvektörüdür ve $l_j^2 = \lambda - \sigma^2$'dir.

Maksimumu bulmak için $c_1 \ge \dots \ge c_p$, $C$'nin özdeğerleri olsun. Bunlar, bir sırayla, $i \le q$ için $\sigma^2 + l_i^2$ ve $i > q$ için $\sigma^2$'dir. @eq:cond-trace-inequality eşitsizliğini $S_n$'ye ve özdeğerleri azalan sırada $c_p^{-1} - c_i^{-1}$ olan pozitif yarı tanımlı $c_p^{-1} I - C^{-1}$ matrisine uygulayın. Bu, $\operatorname{tr}(C^{-1} S_n) \ge \sum_i \lambda_i / c_i$ verir ve $C$'nin özvektörleri aynı sırada $v_i$'ler olduğunda eşitlik vardır. Dolayısıyla
$$ -\frac{2 \ell}{n} - p \log 2 \pi \ge \sum_{i \le q} \Bigl( \log c_i + \frac{\lambda_i}{c_i} \Bigr) + \sum_{i > q} \Bigl( \log \sigma^2 + \frac{\lambda_i}{\sigma^2} \Bigr) . $$
$c \mapsto \log c + \lambda / c$ fonksiyonu en küçük değerini $c = \lambda$'da alır. $c_i \ge \sigma^2$ olduğundan en iyi seçim, $i \le q$ için $c_i = \max(\lambda_i, \sigma^2)$'dir.

Bu seçimle sağ tarafa $h(\sigma^2)$ deyin. $s = \sigma^2 \le \lambda_q$ için $h(s) = \sum_{i \le q} (\log \lambda_i + 1) + (p - q) \log s + \sum_{i > q} \lambda_i / s$'dir. Türevi yalnızca $s = \hat \sigma^2 = \frac{1}{p - q} \sum_{i > q} \lambda_i$'de sıfırdır ve $\hat \sigma^2 \le \lambda_{q+1} < \lambda_q$'dur. $s > \lambda_q$ için $h$'nin $s$'ye bağlı olan her terimi, $\lambda_i < s$ olmak üzere $\log s + \lambda_i / s$'dir ve türevi $(s - \lambda_i) / s^2$ pozitiftir. Demek ki $h$, $i \le q$ için $c_i = \lambda_i$ olmak üzere, $\hat \sigma^2$'de en küçüktür.

Demek ki maksimum, $l_i^2 = \lambda_i - \hat \sigma^2$ ile, en büyük $q$ özdeğeri alır ve $U$'nun sütunları $v_1, \dots, v_q$ ile aynı uzayı gerer. Bu, ortogonal bir $R$ için $\hat W = V_q (\Lambda_q - \hat \sigma^2 I)^{1/2} R$ verir. $\lambda_q > \lambda_{q+1}$ koşulu bu alt uzayı tek yapar.
:::

::: solution exr:eym-digits-tails
1. Sayımlar 13, 21 ve 29 bileşendir; $k = 13$'te varyansın $\%80.29$'u tutulur.
2. Her $k$ için $X_c - A_k$'nin üç normu, $\lVert X_c \rVert_F$'ye göre $10^{-9}$ bağıl hata içinde $\sigma_{k+1}$, $(\sum_{j > k} \sigma_j^2)^{1/2}$ ve $\sum_{j > k} \sigma_j$ ile uyuşur. `TestEckartYoungTails` testi bunu $k$'nin yedi değeri için kontrol eder.
3. $\sigma_1 = 567.01$, $\lVert X_c \rVert_F = 1469.37$ ve $\lVert X_c \rVert_* = 8175.50$ ile $k = 13$'teki bağıl hatalar 2-normda $195.70 / 567.01 = 0.3451$, Frobenius normunda $652.35 / 1469.37 = 0.4440$, nükleer normda $3696.86 / 8175.50 = 0.4522$'dir. Ky Fan 2-normundaki hata, @cor:eym-ky-fan gereğince $\sigma_{14} + \sigma_{15} = 373.68$'dir.
:::

::: solution exr:eym-cities-chord
1. $B$'nin 10 pozitif özdeğeri, 9 negatif özdeğeri ve $\mathbf{1}$ için 0 özdeğeri vardır. Demek ki büyük çember uzaklıkları hiçbir $\mathbb{R}^k$'nin noktalarının uzaklıkları değildir.
2. Kiriş uzaklığı, kürenin iki noktası arasındaki $\mathbb{R}^3$ içindeki doğru parçasının uzunluğudur. Dolayısıyla @thm:eym-torgerson gereğince $B$ pozitif yarı tanımlıdır ve rankı en çok 3'tür; hesap üç pozitif özdeğer ve yuvarlama hatası içinde 0 olan 17 özdeğer bulur. $Y_3$ noktaları kiriş uzaklıklarını $10^{-9}$ km hatayla geri verir.
3. En büyük iki özdeğer pozitif olanların toplamının $\%75.07$'sini, en büyük üç özdeğer $\%95.42$'sini tutar.
:::

::: solution exr:eym-lean-trace
```lean
import Mathlib.Analysis.Matrix.Spectrum

theorem eym_trace_eq_sum_eigenvalues {n : Type*} [Fintype n] [DecidableEq n]
    (S : Matrix n n ℝ) (hS : S.IsHermitian) :
    S.trace = ∑ i, hS.eigenvalues i := by
  simpa using hS.trace_eq_sum_eigenvalues
```
`Matrix.IsHermitian.trace_eq_sum_eigenvalues` lemması, her gerçek $\lambda_i$ skalerlere dönüştürülmüş olarak, $\operatorname{tr} S = \sum_i \lambda_i$ olduğunu ifade eder. $\mathbb{R}$ üzerinde bu dönüştürme birim dönüşümdür ve `simpa` onu kaldırır.
:::
