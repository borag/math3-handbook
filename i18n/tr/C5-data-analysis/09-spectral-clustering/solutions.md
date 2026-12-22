---
title: "Çözümler"
source: content/C5-data-analysis/09-spectral-clustering/solutions.md
source_hash: "0a2549a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:spc-opening
1. Derecelerin toplamı ayrıt sayısının iki katı, $2 \cdot 78 = 156$'dır. $L = D - A$'nın köşegeni derecelerdir, dolayısıyla $L$'nin izi de 156'dır.
2. $f$ Fiedler vektörü, $\lambda_1 = 0$'ın $\mathbf{1}$ özvektörüne ortogonaldir, dolayısıyla $\sum_i f_i = 0$'dır. $f \ne 0$ olduğundan iki işaretten de elemanları vardır.
3. Negatif bir elemanın eğitmenin kulübü anlamına geldiği kuralını korursak işaret, 3 ve 9 dışında bütün üyeleri yanlış yerleştirir. Ama iki kümeye ayrım aynıdır. Her tarafı, üyelerinin çoğunun kulübüyle eşleştirdiğimizde işaret yine yalnızca üye 3 ve 9'u yanlış yerleştirir.
:::

::: answer chk:spc-graphs
1. $\sum_i d_i = \sum_i \sum_j w_{ij}$. Köşegen terimleri 0'dır ve her $i < j$ çifti, $w_{ij}$ ve $w_{ji} = w_{ij}$ olarak iki kez görünür.
2. $k$-en yakın komşu çizgesinde her nokta kendi en yakın $k$ noktasıyla birleşir. Karşılıklı çizgede bir nokta $j$ ile yalnızca kendisi de $j$'nin en yakın $k$ noktası arasındaysa birleşir. Öteki bütün noktalardan uzak bir nokta hiçbirinin en yakınları arasında değildir, dolayısıyla derecesi 0 olur.
3. $\sigma \to 0$ iken her ağırlık 0'a yakınsar ve en yakın çiftlerin ağırlığı ötekilere giderek daha çok baskın gelir. $\sigma \to \infty$ iken her ağırlık 1'e yakınsar ve $W$, veri hakkında hiçbir bilgi taşımayan tam çizgeye yakınsar.
:::

::: answer chk:spc-laplacians
1. $D^{-1/2} L_{\mathrm{sym}} D^{1/2} = D^{-1/2} D^{-1/2} L D^{-1/2} D^{1/2} = D^{-1} L = L_{\mathrm{rw}}$.
2. Boyut 3'tür. Üç $A_j$ bileşeni için bir taban $D^{1/2} \mathbf{1}_{A_1}$, $D^{1/2} \mathbf{1}_{A_2}$, $D^{1/2} \mathbf{1}_{A_3}$'tür.
3. Bağlantılı bir çizgenin tek bir bileşeni vardır, dolayısıyla @thm:spc-laplacians teoreminin 4. maddesi gereğince 0 özdeğerinin katlılığı 1'dir ve $\lambda_2 > \lambda_1 = 0$ olur.
:::

::: answer chk:spc-cuts
1. $\{1, 2\}$ ve $\{3, 4\}$ yarılarının kesiminin ağırlığı 1, büyüklükleri 2 ve 2, hacimleri 3 ve 3'tür. Demek ki oran kesimi $\frac12 + \frac12 = 1$, normalleştirilmiş kesim $\frac13 + \frac13 = \frac23$'tür.
2. Tek bir köşenin kesimi onun derecesidir; bu, az ayrıtı olan bir köşe için küçüktür. Yoğun grupları olan bir çizgenin iki büyük kümeye ayrımı, grupları izlemedikçe birçok ayrıt kesmek zorundadır.
3. $L_{\mathrm{rw}}$'nin $\lambda_2$ için bir $g$ özvektörü, yani $L_{\mathrm{sym}}$'nin bir $u$ özvektörü için $g = D^{-1/2} u$. $L g = \lambda_2 D g$ denklemini sağlar.
:::

::: answer chk:spc-algorithm
1. Başka bir taban, $Q$ ortogonal olmak üzere $U Q$'dur ve $t_i$'yi $Q^{\mathsf T} t_i$'ye götürür. Noktalar arasındaki bütün uzaklıklar aynı kalır, dolayısıyla her bölüntünün amaç fonksiyonu değeri aynıdır ve k-ortalamalar++ aynı olasılıklarla seçim yapar.
2. Satırlar $i \in A_j$ için $u_i = \sqrt{d_i / \operatorname{vol} A_j} \, q_j$'dir. $\sqrt{d_i / \operatorname{vol} A_j}$ uzunlukları, $d_i$ küçük olduğunda küçüktür.
3. Her Lanczos adımı $L_{\mathrm{sym}}$ ile bir çarpım gerektirir; bunun maliyeti $O(nk)$ işlemdir ve birkaç yüz adım bize gereken özvektörleri verir. Yoğun bir çözücünün maliyeti $O(n^3)$ işlemdir ve $n^2$ sayı saklar.
:::

::: answer chk:spc-perturbation
1. Derece matrisi ve $W$'nin ikisi de ağırlıklara göre doğrusaldır, dolayısıyla $W_0 + W_1$'in Laplasyeni $(D_0 + D_1) - (W_0 + W_1) = L_0 + E$'dir.
2. $\lambda_{k + 1}(L_0)$, grupların sıfırdan farklı özdeğerlerinin en küçüğüdür, dolayısıyla en kötü grubun ne kadar iyi bir arada durduğunu ölçer. Boşluk $\delta \ge \lambda_{k + 1}(L_0) - \lVert E \rVert$'yi sağlar, dolayısıyla küçük bir $\lambda_{k + 1}(L_0)$ küçük bir boşluk ve büyük bir sınır verir.
3. Hiçbir şey söylemez, çünkü bir açının sinüsü zaten her durumda en çok 1'dir.
:::

::: answer chk:spc-cheeger
1. $a, b > 0$ için $\frac{1}{\min(a, b)} \le \frac1a + \frac1b \le \frac{2}{\min(a, b)}$'dir. $a = \operatorname{vol} S$ ve $b = \operatorname{vol} \bar S$ ile $w(S, \bar S)$ ile çarpın.
2. @prop:spc-sweep, hacmi en çok $\operatorname{vol} V / 2$ olan bir destek gerektirir. Ağırlıklı ortanca kadar kaydırmak hem $z^+$'nın hem de $z^-$'nin desteğini yeterince küçük yapar ve Rayleigh bölümünü büyütmez.
3. $0.01 \le \varphi(G) \le \sqrt{0.04} = 0.2$.
:::

## Alıştırmalar

::: solution exr:spc-path-laplacian
$D = \operatorname{diag}(1, 2, 2, 1)$'dir. $L$'nin satırları $(1, -1, 0, 0)$, $(-1, 2, -1, 0)$, $(0, -1, 2, -1)$, $(0, 0, -1, 1)$'dir. $L_{\mathrm{sym}}$'nin köşegeni 1'dir; $\{1, 2\}$ ve $\{3, 4\}$ ayrıtları için elemanları $-1/\sqrt 2$, $\{2, 3\}$ için $-\frac12$'dir. $L_{\mathrm{rw}} g = \lambda g$ için ilk iki satır $g_1 - g_2 = \lambda g_1$ ve $g_2 - (g_1 + g_3)/2 = \lambda g_2$ olarak okunur. $g = (a, b, b, a)$ için bunlar $b = (1 - \lambda) a$ ve $\lambda = 0$ ya da $\lambda = \frac32$ verir. $g = (a, b, -b, -a)$ için $\lambda = \frac12$ ya da $\lambda = 2$ verirler. Özvektörler $0$, $\frac12$, $\frac32$, $2$ için sırasıyla $(1, 1, 1, 1)$, $(2, 1, -1, -2)$, $(2, -1, -1, 2)$ ve $(1, -1, 1, -1)$'dir. @thm:spc-laplacians gereğince $L_{\mathrm{sym}}$'nin özdeğerleri $L_{\mathrm{rw}}$'ninkilerle aynıdır.
:::

::: solution exr:spc-conductance-hand
Dereceler 0, 2, 3, 7, 8 köşeleri için 5, sonra 1, 4, 5, 6, 9 için 4 ve yaprak için 1'dir, dolayısıyla $\operatorname{vol} V = 46$'dır. Yaprak için $\varphi = 1/1 = 1$'dir. Sağdaki grubun kesimi 2 ve hacmi 22'dir, dolayısıyla $\varphi = 2/22 = 1/11 = 0.0909$'dur. $\{0, \dots, 4\}$ kümesinin kesimi, iki köprüden ve yapraktan gelen 3, hacmi 23'tür, dolayısıyla $\varphi = 3/23 = 0.1304$'tür. Üçü de $\lambda_2 / 2 = 0.0695$'i aşar.
:::

::: solution exr:spc-star
Merkezin derecesi $m$, her yaprağın derecesi 1'dir, dolayısıyla $M = D^{-1/2} W D^{-1/2}$'nin merkez ile her yaprak arasındaki elemanı $1/\sqrt m$'dir. Merkezde 0 olan ve yapraklar üzerindeki toplamı 0 olan bir vektör için $M x = 0$'dır; bu, $L_{\mathrm{sym}} = I - M$'nin 1 özdeğerini $m - 1$ katlılıkla verir. Merkezin $e_c$'si ile yaprakların $v$ göstergesinin gerdiği uzayda $M e_c = v / \sqrt m$ ve $M v = \sqrt m \, e_c$'dir. Demek ki $M$'nin orada özdeğerleri $\pm 1$'dir ve $L_{\mathrm{sym}}$'nin özdeğerleri 0 ve 2'dir. $a$ yapraktan oluşan bir kümenin kesimi $a$, hacmi $a \le m$'dir, dolayısıyla $\varphi = 1$'dir. Merkezi içeren bir kümenin tümleyeni yapraklardan oluşur ve iletkenliği aynıdır. Demek ki $\varphi(K_{1, m}) = 1$'dir.
:::

::: solution exr:spc-incidence
$B$'nin $e$ satırında $i$'de $+1$ ve $j$'de $-1$ vardır, dolayısıyla $(B f)_e = f_i - f_j$ ve $f^{\mathsf T} B^{\mathsf T} \Omega B f = \sum_e w_e (f_i - f_j)^2$ olur. $B^{\mathsf T} \Omega B$'nin $(i, i)$ elemanı $\sum_{e \ni i} w_e = d_i$, $(i, j)$ elemanı $-w_{ij}$'dir. Demek ki $B^{\mathsf T} \Omega B = L$'dir ve form, ayrıtlar üzerinden toplamdır.
:::

::: solution exr:spc-gershgorin
$L_{\mathrm{rw}} = I - D^{-1} W$'nin $i$. satırında köşegen elemanı 1, öteki elemanlar $-w_{ij} / d_i$'dir ve bunların mutlak değerlerinin toplamı 1'dir. Demek ki her diskin merkezi 1 ve yarıçapı 1'dir ve disk gerçek sayı doğrusuyla $[0, 2]$'de kesişir. Özdeğerler @thm:spc-laplacians gereğince gerçektir, dolayısıyla $[0, 2]$ içindedir. $L$ için $i$. satırın diskinin merkezi $d_i$ ve yarıçapı $d_i$'dir; bu $[0, 2 d_{\max}]$'ı verir.
:::

::: solution exr:spc-d-inner
$\langle L_{\mathrm{rw}} x, y \rangle_D = (D^{-1} L x)^{\mathsf T} D y = x^{\mathsf T} L y$'dir; $L$ simetrik olduğundan bu, $x$ ve $y$'ye göre simetriktir. Demek ki $L_{\mathrm{rw}}$, $\langle \cdot, \cdot \rangle_D$ iç çarpımı için öz-eşleniktir ve bu iç çarpım uzayındaki spektral teorem, gerçek özdeğerler ve onun için ortonormal olan özvektörlerden oluşan bir taban verir.
:::

::: solution exr:spc-bipartite
Bir $C$ bileşeni, parçaları $X$ ve $Y$ olan iki parçalı bir çizge olsun ve $g = \mathbf{1}_X - \mathbf{1}_Y$ olsun. $C$'nin her ayrıtı için $(g_i - g_j)^2 = 4 = 2 g_i^2 + 2 g_j^2$'dir ve öteki ayrıtlar iki tarafta da 0 verir. Demek ki $g^{\mathsf T} L g = 2 g^{\mathsf T} D g$ ve $R(g) = 2$'dir. $L_{\mathrm{sym}}$'nin en büyük özdeğeri $R(D^{-1/2} v)$'nin maksimumudur; bu en çok 2'dir ve burada 2'ye eşittir, dolayısıyla 2 bir özdeğerdir. Tersine, $R(g) = 2$ olsun. $(g_i - g_j)^2 \le 2 g_i^2 + 2 g_j^2$'de eşitlik $(g_i + g_j)^2 = 0$ demektir, dolayısıyla her ayrıtta $g_j = -g_i$ olur. $g$'nin her yerde 0 olmadığı bir bileşende $\lvert g \rvert$ sabit ve pozitiftir; $g > 0$ ve $g < 0$ olan kümeler bileşeni, hiçbirinin içinde ayrıt olmayan iki parçaya böler.
:::

::: solution exr:spc-kway-ratio
1. Sütunların destekleri ayrıktır ve uzunlukları 1'dir. $j$ sütunu için bir ayrıt, $A_j$'yi $\bar A_j$ ile birleştirdiğinde $(h_{ij} - h_{lj})^2 = 1 / \lvert A_j \rvert$, diğer durumlarda 0 verir. Demek ki $h_j^{\mathsf T} L h_j = w(A_j, \bar A_j) / \lvert A_j \rvert$'dir ve iz bunların toplamıdır.
2. @eq:eym-trace-max gereğince $\operatorname{tr}(H^{\mathsf T} (-L) H)$'nin maksimumu $-L$'nin en büyük $k$ özdeğerinin toplamı olan $-(\lambda_1 + \dots + \lambda_k)$'dir ve ona özvektörlerde ulaşılır.
3. $\lambda_1 = 0$'dır, dolayısıyla $\operatorname{RatioCut} = \operatorname{tr}(H^{\mathsf T} L H) \ge \lambda_2 + \dots + \lambda_k$ olur.
:::

::: solution exr:spc-kway-ncut
Şimdi $h_j^{\mathsf T} D h_j = \operatorname{vol} A_j / \operatorname{vol} A_j = 1$'dir ve $H^{\mathsf T} D H$'nin öteki elemanları 0'dır. Önceki gibi $h_j^{\mathsf T} L h_j = w(A_j, \bar A_j) / \operatorname{vol} A_j$'dir. $T = D^{1/2} H$ ile $T^{\mathsf T} T = I_k$ ve $\operatorname{tr}(H^{\mathsf T} L H) = \operatorname{tr}(T^{\mathsf T} L_{\mathrm{sym}} T)$ olur. $-L_{\mathrm{sym}}$ için @eq:eym-trace-max, $\lambda_1 = 0$ olmak üzere, $L_{\mathrm{sym}}$'nin $\lambda_1 + \dots + \lambda_k$ sınırını verir. Sütunları ortonormal olan bütün $T$'ler üzerindeki en küçük değere özvektörlerde, yani $U$'da ulaşılır.
:::

::: solution exr:spc-perturbation-rows
1. $\lVert \hat U - Z Q \rVert_F^2 = \operatorname{tr}(\hat U^{\mathsf T} \hat U) + \operatorname{tr}(Q^{\mathsf T} Z^{\mathsf T} Z Q) - 2 \operatorname{tr}(Q^{\mathsf T} Z^{\mathsf T} \hat U) = 2k - 2 \operatorname{tr}(R P^{\mathsf T} P \cos \Theta \, R^{\mathsf T}) = 2k - 2 \sum_i \cos \theta_i$. $c \in [0, 1]$ için $1 - c \le 1 - c^2$'dir.
2. $\theta_{\max}$ en büyük açı olmak üzere, @thm:spc-perturbation gereğince $\sum_i \sin^2 \theta_i \le k \sin^2 \theta_{\max} = k \lVert \sin \Theta \rVert^2 \le k \lVert E \rVert^2 / \delta^2$ olur.
3. $N$ satır $r$ ya da daha fazla uzaklıktaysa $N r^2 \le \lVert \hat U - Z Q \rVert_F^2 \le 2k \lVert E \rVert^2 / \delta^2$ olur.
:::

::: solution exr:spc-cheeger-tight
1. $Q_d$'nin köşeleri $x \in \{0, 1\}^d$ vektörleridir. $s \subseteq \{1, \dots, d\}$ için $\chi_s(x) = (-1)^{\sum_{b \in s} x_b}$ olsun. $b$ koordinatını değiştirmek, $b \in s$ olduğunda $\chi_s$'nin işaretini değiştirir, dolayısıyla $L \chi_s = 2 \lvert s \rvert \chi_s$ olur. Çizge $d$-düzenlidir, dolayısıyla $L_{\mathrm{sym}} = L / d$ ve $\lambda_2 = 2/d$'dir. $\{x_1 = 0\}$ kümesinin $2^{d - 1}$ köşesi vardır, hacmi $d \, 2^{d - 1}$ ve kesimi $2^{d - 1}$'dir, dolayısıyla iletkenliği $1/d = \lambda_2 / 2$'dir. Demek ki $\varphi(Q_d) \le 1/d$'dir ve @thm:spc-cheeger teoreminin sol tarafı $\varphi(Q_d) \ge \lambda_2 / 2 = 1/d$ verir.
2. $\cos(2 \pi j v / n)$ ve $\sin(2 \pi j v / n)$ vektörleri $L$'nin $2 - 2 \cos(2 \pi j / n)$ için özvektörleridir ve $L_{\mathrm{sym}} = L / 2$'dir, dolayısıyla $\lambda_2 = 1 - \cos(2\pi/n)$ olur. $r \ge 1$ yayın birleşimi olan bir kümenin kesimi $2r \ge 2$'dir ve küçük tarafın hacmi en çok $n$'dir, dolayısıyla $\varphi \ge 2/n$ olur; eşitlik $n/2$ köşeli bir yay için sağlanır. $\sqrt{2 \lambda_2} = 2 \sin(\pi/n)$ olduğundan oran $(2/n) / (2 \sin(\pi / n)) \to 1/\pi$'dir.
:::

::: solution exr:spc-ncut-assoc
$\operatorname{vol} A = w(A, A) + w(A, B)$'dir, dolayısıyla $w(A, B) / \operatorname{vol} A = 1 - w(A, A) / \operatorname{vol} A$ olur; $B$ için de aynısı geçerlidir. Toplamak $\operatorname{Ncut} = 2 - \operatorname{Nassoc}$ verir. Oran kesimi için böyle bir özdeşlik geçerli değildir: $\lvert A \rvert$ ayrıtlara bağlı değildir ve büyüklükleri ve kesimi aynı olan iki ayrımın içindeki ağırlıklar çok farklı olabilir.
:::

::: solution exr:spc-ncut-walk
$(\pi P)_j = \sum_i (d_i / \operatorname{vol} V) (w_{ij} / d_i) = d_j / \operatorname{vol} V$'dir, dolayısıyla $\pi$ durağandır. $\Pr(X_0 \in A, X_1 \in \bar A) = \sum_{i \in A} \sum_{j \in \bar A} (d_i / \operatorname{vol} V)(w_{ij} / d_i) = w(A, \bar A) / \operatorname{vol} V$ ve $\Pr(X_0 \in A) = \operatorname{vol} A / \operatorname{vol} V$'dir. Demek ki birinci koşullu olasılık $w(A, \bar A) / \operatorname{vol} A$, ikincisi $w(A, \bar A) / \operatorname{vol} \bar A$'dır ve toplamları $\operatorname{Ncut}(A, \bar A)$'dır. $\varphi(A)$ iletkenliği ikisinin büyüğüdür.
:::

::: hint exr:spc-karate-lanczos
@sec:spc-algorithm kısmındaki başlangıç vektörüyle 17 adım yeterlidir. $\lambda_2$'nin hatası 16 adımdan sonra $5.3 \cdot 10^{-10}$, 17 adımdan sonra $3.0 \cdot 10^{-11}$'dir. Vektör, @thm:arn-kaniel-paige teoremine göre bekleneceği gibi, daha yavaş yakınsar: 16 adımdan sonra en büyük eleman hatası $1.0 \cdot 10^{-5}$'tir. En iyi tarama kümesi, üye 9 ile birlikte yöneticinin kulübüdür ve iletkenliği $10/76 = 0.1316$'dır.
:::

::: hint exr:spc-moons-graph
Önce bileşenleri sayın. İkiden çok bileşeni olan bir çizge bir hilali böler ve hilallerin uçlarının yakınında aralarında ayrıtlar olan bir çizge onları birleştirebilir. Gauss çizgesi her zaman bağlantılıdır, dolayısıyla yalnızca hilaller arasındaki ağırlıkların büyüklüğü önemlidir.
:::

::: hint exr:spc-digits-variants
Her çizge için tam yeniden ortogonalleştirmeli Lanczos yöntemini 200 adımla kullanın ve Ritz çiftlerinin artıklarını kontrol edin. 1 rakamlarının kümelerini, @fig:spc-digits içindeki gibi, çapraz tablodan bulun.
:::

::: hint exr:spc-blobs-gap
Her $\sigma$ için en küçük altı özdeğeri yoğun bir çözücüyle hesaplayın. Küçük $\sigma$ için çizge üçten çok parçaya ayrılır, büyük $\sigma$ için üç grup birleşir.
:::

::: solution exr:spc-lean-ones
`ext i`'den sonra hedef, $L \mathbf{1}$'in $i$. satırıdır. Satır formülü onu $\sum_{j \sim i} (1 - 1)$'e dönüştürür; `simp` bunu 0'a indirger.

```lean
import Mathlib.Combinatorics.SimpleGraph.LapMatrix

open Matrix

theorem spc_lap_ones {V : Type*} [Fintype V] [DecidableEq V] (G : SimpleGraph V) [DecidableRel G.Adj] :
    G.lapMatrix ℝ *ᵥ (fun _ => (1 : ℝ)) = 0 := by
  ext i
  rw [SimpleGraph.lapMatrix_mulVec_apply']
  simp
```
:::
