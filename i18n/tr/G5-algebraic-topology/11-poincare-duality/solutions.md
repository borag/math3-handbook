---
title: "Çözümler"
source: content/G5-algebraic-topology/11-poincare-duality/solutions.md
source_hash: "dca1a1f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pdual-examples
1. Dual hücreler, üçgenlerin merkezlerinde $4$ köşe, her ayrıtı kesen bir tane olmak üzere $6$ ayrıt ve $2$ boyutlu $4$ hücredir. Her köşe $3$ ayrıtın üzerindedir, dolayısıyla dual hücresi bir üçgendir. Bunlar yine bir dörtyüzlünün yüzeyini oluşturur: dörtyüzlü kendi kendisinin dualidir.
2. Dual hücresi bir beşgendir ve beşgenin her köşesinde bir tane olmak üzere $5$ üçgen köşede buluşur.
3. $\mathbb{Z}/2$ katsayılarıyla işaretler önemli değildir. $s^*$'ın kosınırı, $s$'yi bir yüz olarak içeren simplekslerin toplamıdır. $s$'nin dual hücresinin sınırı, aynı simplekslerin dual hücrelerinin toplamıdır.
:::

::: answer chk:pdual-orientation
1. $a < x < b$ olsun. Sınır dönüşümü $H_1(\mathbb{R} \mid x)$'i, $H_0(\mathbb{R} \setminus x) \cong \mathbb{Z}^2$'nin genişletme dönüşümünün, $[b] - [a]$'nın ürettiği çekirdeği üzerine gönderir. İki yerel yönlendirme $\pm ([b] - [a])$'dır: "sağa doğru" ve "sola doğru".
2. Temel grubunun mertebesi tek sayı olan bağlantılı bir manifoldun indeksi $2$ olan alt grubu yoktur, dolayısıyla @prop:pdual-orientation-cover önermesinin 4. maddesi uygulanır.
3. Her çemberin iki yönlendirmesi vardır ve bunlar birbirinden bağımsız seçilebilir. Demek ki $M$'nin $4$ yönlendirmesi ve $\hat{M}$'nin, her çember üzerinde iki tane olmak üzere, $4$ bileşeni vardır.
:::

::: answer chk:pdual-fundamental-class
1. $M$'nin bir yönlendirmesi açık bir $U$ alt kümesine kısıtlanır, çünkü $U$'daki yuvarlar $M$'de de yuvardır ve eksizyon yerel grupları özdeşleştirir. Kapalı ve bağlantılı bir manifold yönlendirilebilir olsaydı @thm:pdual-top-homology teoreminin 1. maddesi $H_n(M) \cong \mathbb{Z}$ verirdi.
2. $[S^2] = \pm ([1, 2, 3] - [0, 2, 3] + [0, 1, 3] - [0, 1, 2])$, yani içi dolu $[0, 1, 2, 3]$ simpleksinin sınırıdır.
3. Evet. $3$ tek sayı olduğundan @prop:cell-rpn gereğince $H_3(\mathbb{R}P^3) \cong \mathbb{Z}$'dir. @thm:pdual-top-homology teoreminin 2. maddesi gereğince kapalı, bağlantılı ve yönlendirilebilir olmayan bir $3$-manifold için $H_3 = 0$'dır.
:::

::: answer chk:pdual-cap
1. $\varphi \frown \sigma = \varphi([v_0, v_1, v_2]) \, [v_2, v_3]$'tür.
2. Burada $p = 0$ ve $\varphi \frown \sigma = \varphi(v_0) [v_0, v_1]$'dir, dolayısıyla $\partial (\varphi \frown \sigma) = \varphi(v_0) (v_1 - v_0)$'dır. Öteki yanda $\varphi \frown \partial \sigma = \varphi(v_1) v_1 - \varphi(v_0) v_0$ ve $\delta \varphi \frown \sigma = (\varphi(v_1) - \varphi(v_0)) v_1$'dir. Bunların farkı $\varphi(v_0) (v_1 - v_0)$'dır.
3. Madde 3 gereğince $(\alpha \smile \beta) \frown [T] = \beta \frown (\alpha \frown [T]) = \beta \frown [b]$'dir. Bu, $H_0(T)$'de bir sınıftır ve genişletme dönüşümü altındaki görüntüsü @eq:pdual-cap-top gereğince $\beta(b) = 1$'dir, dolayısıyla $[\mathrm{pt}]$'dir. @eq:cup-torus gereğince $\alpha \smile \beta = \gamma$'dır ve Kısım 11.4'teki hesap gereğince $\gamma \frown [T] = [\mathrm{pt}]$'dir.
:::

::: answer chk:pdual-duality
1. @eq:pdual-hc-rn gereğince $H^1_c(\mathbb{R}) \cong \mathbb{Z}$'dir ve öteki gruplar $0$'dır. Dualite $H^0_c(\mathbb{R}) \cong H_1(\mathbb{R}) = 0$ ve $H^1_c(\mathbb{R}) \cong H_0(\mathbb{R}) \cong \mathbb{Z}$ olduğunu söyler.
2. @thm:pdual-closed gereğince $H^2(M) \cong H_1(M) \cong \mathbb{Z}$'dir. Ayrıca, $H_0(M)$ serbest olduğundan @eq:coh-uct-z gereğince $H_2(M) \cong H^1(M) \cong \operatorname{Hom}(H_1(M), \mathbb{Z}) \cong \mathbb{Z}$'dir.
3. $\mathbb{R}^n$ kompakt değildir, dolayısıyla $H^n_c$, kompakt kümeler üzerinden bir limittir, bütün uzayın $H^n$'si değildir. Aslında $\mathbb{R}^n$ büzülebilir olduğundan $H^n(\mathbb{R}^n) = 0$'dır, oysa $H^n_c(\mathbb{R}^n) \cong \mathbb{Z}$'dir.
:::

::: answer chk:pdual-consequences
1. $b_0 = b_4 = 1$, $b_1 = b_3 = 1$ ve $b_2 = 3$'tür, dolayısıyla $\chi(M) = 1 - 1 + 3 - 1 + 1 = 3$'tür.
2. Matrisin köşegeninde iki kez $\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$ bloğu, öteki yerlerinde sıfırlar vardır. Determinantı $1 \cdot 1 = 1$'dir.
3. $H^2(\mathbb{C}P^2) \times H^2(\mathbb{C}P^2) \to \mathbb{Z}$ eşleşmesi. Matrisi $(\langle x \smile x, [\mathbb{C}P^2] \rangle)$'dir ve determinantı $\pm 1$'dir.
:::

## Alıştırmalar

::: solution exr:pdual-torus-form
$Q_T(\alpha, \alpha) = Q_T(\beta, \beta) = 0$ olduğundan $Q_T(2 \alpha + \beta, \alpha + \beta) = 2 Q_T(\alpha, \beta) + Q_T(\beta, \alpha) = 2 - 1 = 1$'dir. Form alterne olduğundan $Q_T(\alpha + \beta, \alpha + \beta) = 0$'dır. $u = \alpha + \beta$, $v = \beta$ tabanında $Q_T(u, v) = Q_T(\alpha, \beta) = 1$ ve $Q_T(v, u) = -1$'dir. Demek ki matris yine, determinantı $1$ olan $\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$'dır.
:::

::: solution exr:pdual-three-manifold
$H_0 = \mathbb{Z}$, $H_3 = \mathbb{Z}$, $H_1 = \mathbb{Z}^2$ ve $H_2 \cong H^1 \cong \operatorname{Hom}(H_1, \mathbb{Z}) \cong \mathbb{Z}^2$'dir. @eq:coh-uct-z gereğince $H^0 = \mathbb{Z}$, $H^1 = \mathbb{Z}^2$, $H^2 = \mathbb{Z}^2$ ve $H^3 = \mathbb{Z}$'dir.

$H_1 = \mathbb{Z}^2 \oplus \mathbb{Z}/3$ iken yine $H_2 \cong H^1 \cong \mathbb{Z}^2$'dir ve serbesttir. O zaman, burulma $H_1$'den yukarı kaymış olarak, $H^2 \cong \mathbb{Z}^2 \oplus \mathbb{Z}/3$ ve $H^3 \cong \mathbb{Z}$'dir. Bu, @thm:pdual-closed teoreminden gelen $H^2 \cong H_1$ ile uyuşur.
:::

::: solution exr:pdual-cpn-betti
$\mathbb{C}P^2$'ninkiler $1, 0, 1, 0, 1$, $\mathbb{C}P^3$'ünküler $1, 0, 1, 0, 1, 0, 1$'dir. İkisi de baştan ve sondan aynı okunur. $\mathbb{C}P^n$'nin, hepsinin boyutu çift olan $n + 1$ hücresi vardır, dolayısıyla $\chi(\mathbb{C}P^n) = n + 1$'dir.
:::

::: solution exr:pdual-lean-det
$\det \left( \begin{smallmatrix} a & b \\ c & d \end{smallmatrix} \right) = a d - b c$ formülü $0 \cdot 0 - 1 \cdot (-1) = 1$ verir.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Tactic

example : Matrix.det !![(0 : ℤ), 1; -1, 0] = 1 := by
  rw [Matrix.det_fin_two_of]
  norm_num
```
:::

::: solution exr:pdual-rp2
@prop:coh-rpn gereğince $H^\bullet(\mathbb{R}P^2) = \mathbb{Z}, 0, \mathbb{Z}/2$'dir. Demek ki $H^0 = \mathbb{Z}$, ama $H_2 = 0$'dır ve $H^2 = \mathbb{Z}/2$, ama $H_0 = \mathbb{Z}$'dir. $\mathbb{Z}/2$ katsayılarıyla @thm:coh-uct-homology, $k = 0, 1, 2$ için $H_k(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$ verir: $2$ derecesinde $\operatorname{Tor}(\mathbb{Z}/2, \mathbb{Z}/2)$'den, $1$ derecesinde $\mathbb{Z}/2 \otimes \mathbb{Z}/2$'den. @prop:coh-rpn kohomoloji için her derecede $\mathbb{Z}/2$ verir. Demek ki @thm:pdual-closed teoreminin grupları her derecede aynıdır ve dönüşüm, $\mathbb{Z}/2$ temel sınıfıyla $a \mapsto a \frown [\mathbb{R}P^2]$'dir.
:::

::: solution exr:pdual-odd-euler
$\chi(\mathbb{R}P^3) = 1 - 0 + 0 - 1 = 0$, $\chi(L(m, r)) = 1 - 0 + 0 - 1 = 0$ ve $\chi(T^3) = 1 - 3 + 3 - 1 = 0$'dır. $4$ boyutunda $\chi(\mathbb{C}P^2) = 3$ ve $\chi(S^4) = 2$'dir, oysa $S^1 \times S^3$'ün $0, 1, 3, 4$ boyutlarında hücreleri vardır ve $\chi = 1 - 1 - 1 + 1 = 0$'dır. $n = 4$ için $(-1)^{4-k} = (-1)^k$'dir, dolayısıyla $k$ ve $4 - k$ terimleri eşittir ve birbirini götürmek yerine toplanır.
:::

::: solution exr:pdual-cp2-ring
$\mathbb{C}P^2$, @prop:pdual-cpn ispatındaki gibi, $H^2 = \mathbb{Z} x$ ve $H^4 \cong \mathbb{Z}$ olan kapalı ve yönlendirilmiş bir $4$-manifolddur. $H^2 \times H^2 \to \mathbb{Z}$ eşleşmesinin, @thm:pdual-pairing gereğince determinantı $\pm 1$ olan $(\langle x \smile x, [\mathbb{C}P^2] \rangle)$ $1 \times 1$ matrisi vardır. Demek ki $x^2$'nin, $H_4$'ün $[\mathbb{C}P^2]$ üreteci üzerindeki değeri $\pm 1$'dir ve $x^2$, $H^4$'ü üretir.

$f^*$ kup çarpımlarını koruduğundan $f^*(x^2) = (d x)^2 = d^2 x^2$'dir. $f_* [\mathbb{C}P^2] = e [\mathbb{C}P^2]$ olsun. Doğallık gereğince
$$ e \langle x^2, [\mathbb{C}P^2] \rangle = \langle x^2, f_* [\mathbb{C}P^2] \rangle = \langle f^* x^2, [\mathbb{C}P^2] \rangle = d^2 \langle x^2, [\mathbb{C}P^2] \rangle , $$
ve $\langle x^2, [\mathbb{C}P^2] \rangle = \pm 1$'dir, dolayısıyla $e = d^2 \ge 0$'dır.
:::

::: solution exr:pdual-z2-class
Üçgenlenmiş bir yüzeyin her ayrıtı tam olarak iki üçgenin üzerindedir. Demek ki $10$ üçgenin hepsinin toplamının sınırı, ayrıtların toplamının iki katıdır ve bu, $2$ modülünde $0$'dır. $3$ boyutlu simpleks yoktur, dolayısıyla tam sayı katsayılı $2$-çevrimler @thm:shom-simplicial-singular gereğince $H_2(\mathbb{R}P^2) = 0$'dır. Üçgenlerin $\pm 1$ işaretli bir toplamı $0$ değildir, dolayısıyla bir çevrim değildir. Toplam, $H_2(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$'nin sıfırdan farklı bir elemanıdır ve @thm:pdual-fundamental-class teoreminin 2. maddesi gereğince bu $[\mathbb{R}P^2]$'dir.

Klein şişesi için @eq:coh-klein-boundary, $2$ modülünde $\partial (\sigma + \tau) = 2 b \equiv 0$ verir. $\mathbb{Z}$ üzerinde $\partial (x \sigma + y \tau) = (y - x) a + (x + y) b + (x - y) c$ yalnızca $x = y = 0$ için $0$'dır.
:::

::: solution exr:pdual-noncompact
$M$ $R$-yönlendirilmiş ise $H_n(M; R) \cong H^0_c(M; R)$'dir. Kompakt $K \subseteq M$ için $H^0(M \mid K; R)$'nin bir sınıfı, $M$ üzerinde yerel sabit, dolayısıyla sabit olan ve $M \setminus K \ne \emptyset$ üzerinde $0$ olan bir fonksiyondur. Demek ki $H^0(M \mid K; R) = 0$ ve $H_n(M; R) = 0$'dır.

Genel durumda $z$, $\alpha \in H_n(M; R)$'yi temsil eden bir çevrim olsun. Görüntüsü kompakttır, dolayısıyla kapanışı kompakt olan bir $U$ açık kümesinin içindedir. $V = M \setminus \bar{U}$ olsun. $x \in V$ için $z$ zinciri $M \setminus x$'tedir, dolayısıyla $\alpha_x = 0$'dır. $x \mapsto \alpha_x$ tutarlı ailesinin $0$ olduğu noktalar açık ve kapalı bir küme oluşturur, dolayısıyla aile bağlantılı olan $M$'nin tamamında $0$'dır. @lem:pdual-compact lemmasının 2. maddesi gereğince $\alpha$'nın $H_n(M \mid \bar{U}; R) = H_n(M, V; R)$'deki görüntüsü $0$'dır. $(M, U \cup V, V)$ üçlüsünün
$$ H_{n+1}(M, U \cup V; R) \to H_n(U \cup V, V; R) \to H_n(M, V; R) , $$
dizisinde birinci grup, @lem:pdual-compact lemmasının 1. maddesi gereğince $H_{n+1}(M \mid \bar{U} \setminus U; R) = 0$'dır. Demek ki $z$, $H_n(U \cup V, V; R) \cong H_n(U; R)$'de $0$'dır ve $z$, $U$'da, dolayısıyla $M$'de bir sınırdır.

Dualite gereğince $H^k_c(S^1 \times \mathbb{R}) \cong H_{2-k}(S^1)$'dir ve bu, $k = 0, 1, 2$ için $0$, $\mathbb{Z}$, $\mathbb{Z}$'dir. $M_g \setminus \{ x \}$'in $2 g$ çemberin bir kama toplamı üzerine bir deformasyon retraksiyonu vardır, dolayısıyla $H^k_c$, $0$, $\mathbb{Z}^{2g}$, $\mathbb{Z}$'dir. Açık Möbius şeridi bir çemberin homotopi tipine sahiptir ve $\mathbb{Z}/2$ ile $H^k_c$, $0$, $\mathbb{Z}/2$, $\mathbb{Z}/2$'dir.
:::

::: solution exr:pdual-pairing-compute
`examples/G5/duality` programı dual hücreleri simit için $14, 21, 7$, cinsi $2$ olan yüzey için $26, 39, 11$ ve cinsi $3$ olan yüzey için $38, 57, 15$ olarak, yani üçgenlerin, ayrıtların ve köşelerin sayıları olarak verir. Eşleşme matrislerinin boyutları $2$, $4$ ve $6$'dır, bu matrisler çarpık simetriktir ve determinantları $1$'dir. Simit için matris $\left( \begin{smallmatrix} 0 & -1 \\ 1 & 0 \end{smallmatrix} \right)$'dır. $\mathbb{R}P^2$ için tam sayı katsayılı eşleşme başarısız olur, çünkü üçgenler yönlendirilemez, $2$ modülündeki eşleşme ise $(1)$'dir. `TestDualTorus`, `TestDualGenusTwoAndRP2` ve `TestPairing` testleri bu değerleri kontrol eder.
:::

::: solution exr:pdual-top-homology-proof
@thm:coh-uct-homology gereğince $H_k(M \mid x; \mathbb{Z}/2) \cong H_k(M \mid x) \otimes \mathbb{Z}/2 \oplus \operatorname{Tor}(H_{k-1}(M \mid x), \mathbb{Z}/2)$'dir. Tam sayı katsayılı gruplar $n$ derecesinde $\mathbb{Z}$, öteki durumlarda $0$'dır, dolayısıyla bu, $n$ derecesinde $\mathbb{Z}/2$, öteki durumlarda $0$'dır. $\mathbb{Z}/2$ grubunun bir tek üreteci vardır, dolayısıyla her noktada $\mu_x$ için tek bir seçim vardır. Bir $B$ yuvarı için $H_n(M \mid B; \mathbb{Z}/2) \cong \mathbb{Z}/2$'nin sıfırdan farklı sınıfının $B$'nin her noktasına kısıtlaması, @lem:pdual-convex gereğince, sıfırdan farklı sınıftır. Demek ki bu seçimler yerel olarak tutarlıdır ve tek $\mathbb{Z}/2$-yönlendirmesini oluşturur.

Şimdi @lem:pdual-compact lemmasında $R = \mathbb{Z}/2$ ile $A = M$ alın. Madde 1, $k > n$ için $H_k(M; \mathbb{Z}/2) = 0$ verir. Yönlendirmeye uygulanan madde 3, her noktadaki değeri sıfırdan farklı olan bir sınıf verir, dolayısıyla $H_n(M; \mathbb{Z}/2) \ne 0$'dır. Madde 2 gereğince bir sınıfı onun tutarlı ailesi belirler. Bağlantılı $M$ için iki tutarlı aile açık ve kapalı bir küme üzerinde aynıdır, dolayısıyla bir aileyi bir noktadaki değeri belirler. Bu değer $\mathbb{Z}/2$'dedir, dolayısıyla $H_n(M; \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir. $\mathbb{Z}$ üzerinde yönlendirme 3. maddede devreye girer: değerleri üreteç olan bir aile yalnızca $M$ yönlendirilebilir ise vardır. $\mathbb{Z}/2$ ile bu adım hiçbir koşul gerektirmez.
:::

::: solution exr:pdual-cap-cup-proof
$\varphi$'nin derecesi $p$ olsun ve $\sigma \colon \Delta^n \to X$'in bir yüzü için $\sigma \vert [v_i, \ldots, v_j]$ yazın. O zaman
$$ f_\# (f^\# \varphi \frown \sigma) = \varphi(f \sigma \vert [v_0, \ldots, v_p]) \, f \sigma \vert [v_p, \ldots, v_n] = \varphi \frown f_\# \sigma . $$
$\psi$'nin derecesi $n - p$ ise $\psi(\varphi \frown \sigma) = \varphi(\sigma \vert [v_0, \ldots, v_p]) \, \psi(\sigma \vert [v_p, \ldots, v_n])$'dir ve bu, @eq:cup-cup gereğince $(\varphi \smile \psi)(\sigma)$'dır. $\psi$'nin derecesi, $p + q \le n$ olmak üzere $q$ ise $\tau = \sigma \vert [v_p, \ldots, v_n]$ alın. O zaman
$$ \psi \frown (\varphi \frown \sigma) = \varphi(\sigma \vert [v_0, \ldots, v_p]) \, \psi(\sigma \vert [v_p, \ldots, v_{p+q}]) \, \sigma \vert [v_{p+q}, \ldots, v_n] , $$
çünkü $\tau$'nun ilk $q + 1$ köşesi $v_p, \ldots, v_{p+q}$'dur. Bu, $(\varphi \smile \psi) \frown \sigma$'dır. Üç özdeşliğin hepsi $\sigma$'ya göre doğrusaldır, dolayısıyla zincirler için geçerlidir. @prop:pdual-cap-boundary gereğince bir koçevrim ile bir çevrimin kap çarpımı bir çevrimdir ve bunlardan biri bir kosınır ya da bir sınır kadar değiştiğinde kap çarpımı bir sınır kadar değişir. Demek ki özdeşlikler sınıflara geçer.
:::

::: solution exr:pdual-duality-rn
Kompakt bir $K \subseteq U$ kümesinin dışbükey örtüsü kompakttır ve $U$'nun içindedir, dolayısıyla kompakt ve dışbükey $C \subseteq U$ kümeleri kofinaldir. Eksizyon ve @lem:pdual-convex gereğince $H_\bullet(U \mid C)$, $n$ derecesinde $\mathbb{Z} g_C$, öteki derecelerde $0$'dır ve böyle iki küme arasındaki kısıtlamalar izomorfizmadır, çünkü ikisinin de ortak bir noktaya kısıtlaması bir izomorfizmadır. @thm:coh-uct gereğince $H^n(U \mid C; R) \cong \operatorname{Hom}(\mathbb{Z} g_C, R) \cong R$'dir ve öteki gruplar $0$'dır. Demek ki $H^n_c(U; R) \cong R$'dir ve $k \ne n$ için $H^k_c(U; R) = 0$'dır. $U$ büzülebilir olduğundan, genişletme dönüşümü gereğince $H_0(U; R) \cong R$'dir ve $j > 0$ için $H_j(U; R) = 0$'dır.

Demek ki $k \ne n$ derecelerinde iki grup da $0$'dır ve $n$ derecesinde bir üretecin görüntüsünü bulmak yeter. $\varphi(g_C) = 1$ olsun ve $R$'nin tersinir bir $u$ elemanıyla $\mu_C = u g_C$ olsun. @eq:pdual-cap-top gereğince $\varepsilon(\varphi \frown \mu_C) = \varphi(\mu_C) = u$'dur. Demek ki $D_U$ üreteci, üretecin $u$ katına gönderir ve bir izomorfizmadır. Tersine çevrilmiş yönlendirme $u$'nun yerine $-u$'yu koyar.
:::

::: solution exr:pdual-cp2-sum
Küçük açık yuvarlar için $M' = M \setminus B$ ve $N' = N \setminus B'$ olsun; öyle ki $M \# N = M' \cup N'$ ve $M' \cap N'$, yapıştırma küresi $S$'nin bir $S^3 \times (-1, 1)$ yakası olsun. $H^1(S^3) = H^2(S^3) = 0$ ile Mayer-Vietoris, $H^2(M \# N) \cong H^2(M') \oplus H^2(N')$ verir. $M = M' \cup \bar{B}$ için aynı argüman $H^2(M) \cong H^2(M')$ verir ve $N$ için de aynı biçimdedir. $S$'yi bir noktaya çökerten $c \colon M \# N \to M \vee N$ dönüşümü bu izomorfizmaları indükler. Kup çarpımlarını korur ve @prop:cup-wedge gereğince $M$'den ve $N$'den gelen sınıfların çarpımları $0$'dır. $c$'nin $M \vee N \to M$ çökertmesiyle bileşkesi, $M'$'nün her iç noktasının yakınında bir homeomorfizmadır, dolayısıyla @thm:pdual-top-homology gereğince $[M \# N]$'yi $[M]$'ye gönderir. Demek ki $Q_{M \# N} = Q_M \oplus Q_N$'dir.

@thm:cup-kunneth gereğince $H^2(S^2 \times S^2)$'nin tabanı, $a^2 = b^2 = 0$ ve $a b$, $H^4$'ün bir üreteci olmak üzere, $a = \mathrm{pr}_1^* u$, $b = \mathrm{pr}_2^* u$'dur. Demek ki matris, imzası $0$ olan $\left( \begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix} \right)$'dır. $\mathbb{C}P^2 \# \mathbb{C}P^2$'nin formu, imzası $2$ olan $\left( \begin{smallmatrix} 1 & 0 \\ 0 & 1 \end{smallmatrix} \right)$'dir. Bir $h$ homotopi denkliği $[X]$'i $\pm [Y]$'ye gönderir ve @prop:pdual-cap-cup gereğince $Q_Y(a, b) = \pm Q_X(h^* a, h^* b)$ verir. Demek ki imzanın mutlak değerini korur ve iki uzay farklıdır.

$\mathbb{C}P^2 \# \overline{\mathbb{C}P^2}$'nin formu, imzası $0$ olan $\left( \begin{smallmatrix} 1 & 0 \\ 0 & -1 \end{smallmatrix} \right)$'dir. $Q(v, v) = 1$ olan bir vektörü vardır ve $1$ tek sayıdır. $S^2 \times S^2$ üzerinde $Q(x a + y b, x a + y b) = 2 x y$ her zaman çift sayıdır. Bir işaret değişikliği pariteyi değiştirmez, dolayısıyla bu iki uzay da farklıdır.
:::

::: solution exr:pdual-degree-one
Doğallık (@prop:pdual-cap-cup) gereğince $f_*(f^* a \frown [M]) = a \frown f_* [M] = a \frown [N]$'dir. @thm:pdual-closed gereğince her $y \in H_k(N)$, bir $a \in H^{n-k}(N)$ için $a \frown [N]$'dir, dolayısıyla $y = f_*(f^* a \frown [M])$'dir ve $f_*$ örtendir. $f^* a = 0$ ise $a \frown [N] = 0$'dır, dolayısıyla $a = 0$'dır ve $f^*$ birebirdir. $f_* [S^2] = [T]$ olan bir $S^2 \to T$ dönüşümü, örten bir $H_1(S^2) = 0 \to H_1(T) \cong \mathbb{Z}^2$ dönüşümü verirdi; bu ise olanaksızdır.
:::

::: solution exr:pdual-hc-mv
$M = S^1 \times \mathbb{R}$ ve $C_r = S^1 \times [-r, r]$ olsun. Her kompakt küme bir $C_r$'nin içindedir. $M$ uzayı $S^1$'in homotopi tipine sahiptir ve $M \setminus C_r$, homotopi farkıyla, $S^1$'in iki kopyasıdır. $(M, M \setminus C_r)$ çiftinin kohomoloji dizisinde, $j = 0, 1$ için $H^j(M) \cong \mathbb{Z} \to H^j(M \setminus C_r) \cong \mathbb{Z}^2$ kısıtlamaları birebir olan köşegen dönüşümleridir. Demek ki $H^0(M \mid C_r) = 0$'dır ve $H^1(M \mid C_r)$ ve $H^2(M \mid C_r)$, $\mathbb{Z}^2 / \Delta \cong \mathbb{Z}$ koçekirdekleridir. $r < s$ için kısıtlamalar izomorfizmadır, dolayısıyla dualitenin @exr:pdual-noncompact alıştırmasında öngördüğü gibi $H^\bullet_c(M) = 0, \mathbb{Z}, \mathbb{Z}$'dir.

$M$, $S^1$'in homotopi tipine sahiptir, ama $H^2_c(S^1) = H^2(S^1) = 0$'dır. Demek ki $H^\bullet_c$ bir homotopi değişmezi değildir. $f \colon M \to N$ bir has dönüşüm olsun. Kompakt $K \subseteq N$ için $f$, $(M, M \setminus f^{-1}(K))$'yi $(N, N \setminus K)$'ye gönderir ve $H^k(N \mid K) \to H^k(M \mid f^{-1}(K)) \to H^k_c(M)$ verir. Bu dönüşümler $K \subseteq L$ için kısıtlamalarla değişmelidir. Demek ki toplam üzerinde, bağıntıları $0$'a gönderen bir dönüşüm, dolayısıyla bir $H^k_c(N) \to H^k_c(M)$ dönüşümü tanımlarlar.
:::

::: solution exr:pdual-poincare1899b
Bir $s$ $k$-simpleksi için $s^\vee$ dual hücresinin boyutu $n - k$'dir ve sınırı, $s$'yi içeren $t$ $(k+1)$-simpleksleri için $t^\vee$ hücrelerinin birleşimidir. $s^\vee$'yi, $s$ ve $s^\vee$ birlikte $s$'nin merkezinde $M$'nin yönlendirmesini verecek biçimde yönlendirin. O zaman, $[t : s]$, $\delta s^* = \sum_t [t : s] \, t^*$'ın geliş sayısı olmak üzere ve $\epsilon_k = \pm 1$ yalnızca $k$'ye bağlı olmak üzere, @eq:pdual-dual-matrices eşitliğinin $n = 2$ için gösterdiği gibi, hücresel sınır $\partial s^\vee = \epsilon_k \sum_t [t : s] \, t^\vee$'dir. Demek ki, her derecede sabitlenmiş işaretlerle $s^* \mapsto s^\vee$, $k$ derecesi $n - k$'ye gönderilerek, $\mathcal{K}$'nin kozincir kompleksinden dual hücrelerin hücresel zincir kompleksine bir izomorfizmadır. @thm:cell-cellular-singular ve @cor:coh-quasi-iso ile birlikte @thm:shom-simplicial-singular gereğince bu, $H_{n-k}(M) \cong H^k(M)$ verir. O zaman @eq:coh-uct-z, @cor:pdual-betti-symmetry sonucundaki gibi, Betti sayılarının ve burulmanın simetrisini verir. $\mathbb{R}P^2$ için simpleksler uyumlu yönlendirilemez, dolayısıyla $\epsilon_k [t : s]$ işaretleri seçilemez ve @prop:pdual-dual-surface önermesinin 2. maddesinin söylediği gibi izomorfizma yalnızca $2$ modülünde vardır.
:::

::: solution exr:pdual-lefschetz1926
$c_1$ eğrisi, $t \in [0, 1)$ için $t \mapsto t (p, q)$, $c_2$ ise $u \mapsto u (r, s)$'dir. $t (p, q) - u (r, s) \in \mathbb{Z}^2$ olduğunda, yani sütunları $(p, q)$ ve $(- r, - s)$ olan $A$ matrisi için $A (t, u) \in \mathbb{Z}^2$ olduğunda kesişirler. $A^{-1} \mathbb{Z}^2$ kümesi, $\mathbb{Z}^2$'yi $|\det A| = |p s - q r|$ indeksiyle içeren bir kafestir. Bunun $[0, 1)^2$'deki noktaları yan kümeleri temsil eder, dolayısıyla $|p s - q r|$ kesişme vardır. Her kesişmede teğet vektörler $(p, q)$ ve $(r, s)$'dir, dolayısıyla bütün kesişmelerin işareti $p s - q r$'ninkidir.

Homolojide $[c_1] = p [a] + q [b]$ ve $[c_2] = r [a] + s [b]$'dir. $\alpha \frown [T] = [b]$ ve $\beta \frown [T] = - [a]$ olduğundan sınıflar $a_1 = q \alpha - p \beta$ ve $a_2 = s \alpha - r \beta$'dır. @prop:pdual-cap-cup önermesinin 2. maddesi gereğince
$$ Q_T(a_1, a_2) = \langle a_2, a_1 \frown [T] \rangle = (s \alpha - r \beta)(p a + q b) = p s - q r . $$
Demek ki form, kesişmelerin işaretli sayımıyla uyuşur.
:::
