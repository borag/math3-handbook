---
title: "Ortogonal izdüşüm"
source: content/N7-functional-analysis/02-hilbert-spaces/03-hilb-projection.md
source_hash: "a67d3392"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ ile başlayalım. $M$, $x_1 + x_2 + x_3 = 0$ düzlemi ve $x = (1, 2, 3)$ olsun. $M$'nin normali $n = (1, 1, 1)$'dir ve $x$'ten $n$'nin bir katını çıkarınca, bu kat koordinatların ortalaması olan $2$ ise sonuç $M$ içinde olur. Demek ki $Px = (-1, 0, 1) \in M$ ve $n$'nin bir katı olan $x - Px = (2, 2, 2)$ ile $x = Px + (x - Px)$ olur. @fig:hilb-decomposition içindeki resim bu ayrışımı gösteriyor. $Px$ noktası, $M$'nin $x$'e en yakın noktasıdır ve uzaklığı $\lVert (2, 2, 2) \rVert = 2 \sqrt3$'tür. Bu kısım aynı ayrışımı her Hilbert uzayında, her kapalı alt uzay boyunca yapar.

::: figure fig:hilb-decomposition {fig=n7-hilb-decomposition width=0.6}
$\mathbb{R}^3$ içinde $x_1 + x_2 + x_3 = 0$ ile verilen $M$ düzlemi, $x = (1, 2, 3)$ vektörü, onun $M$ içindeki $Px = (-1, 0, 1)$ izdüşümü ve $M$'ye dik olan $x - Px = (2, 2, 2)$ parçası. Üç vektör $Px$ noktasında bir dik açı oluşturur.
:::

## Ayrışım teoremi

N6, izdüşüm teoremini gerçek Hilbert uzayları için ispatladı (@thm:lsp-projection). Kapalı bir $M$ alt uzayı için en yakın nokta $y_0$, $M$'nin $x - y_0 \in M^\perp$ koşulunu sağlayan tek noktasıdır. Burada $M^\perp$, A1'deki gibi, $\{ z \in H : \langle u, z \rangle = 0 \text{ şu elemanların her biri için: } u \in M \}$ [[orthogonal-complement|ortogonal tümleyenidir]]. Şimdi bunu, gerçek ya da karmaşık skalerlerle, uzayın bir ayrışımı olarak ifade ediyoruz.

::: theorem thm:hilb-decomposition (Ortogonal ayrışım)
$M$, $\mathbb{K}$ üzerindeki bir $H$ Hilbert uzayının kapalı bir alt uzayı olsun. O zaman $M^\perp$ kapalı bir alt uzaydır ve her $x \in H$ tek bir biçimde $x = m + z$ olarak yazılır; burada $m \in M$ ve $z \in M^\perp$'dir. $m$ vektörü, $M$'nin $x$'e en yakın noktasıdır ve $\lVert x \rVert^2 = \lVert m \rVert^2 + \lVert z \rVert^2$ olur.
:::

::: proof
Her $u$ için $z \mapsto \langle u, z \rangle$ dönüşümü doğrusaldır ve Cauchy-Schwarz eşitsizliği gereğince süreklidir. Demek ki $M^\perp$ kapalı alt uzayların kesişimidir, dolayısıyla kapalı bir alt uzaydır.

@thm:lsp-projection teoreminin 1. maddesi yalnızca paralelkenar yasasını ve tamlığı kullanır, dolayısıyla ispatı $\mathbb{K} = \mathbb{C}$ için de bir $m \in M$ en yakın noktası verir. $z = x - m$ olsun. $u \in M$ ve gerçek $t$ için $m + t u$ noktası $M$ içindedir, dolayısıyla şu olur:
$$ \lVert z \rVert^2 \le \lVert z - t u \rVert^2 = \lVert z \rVert^2 - 2 t \operatorname{Re} \langle u, z \rangle + t^2 \lVert u \rVert^2 . $$
Bu, her gerçek $t$ için geçerlidir, dolayısıyla $\operatorname{Re} \langle u, z \rangle = 0$ olur. Bunu $u$ yerine $i u$ ile uygulayın. $\langle i u, z \rangle = -i \langle u, z \rangle$ olduğundan $\operatorname{Im} \langle u, z \rangle = 0$ elde ederiz. Demek ki $z \in M^\perp$ olur.

$x = m + z = m' + z'$ böyle iki yazılış ise $m - m' = z' - z$ hem $M$ hem $M^\perp$ içindedir. Kendisine ortogonaldir, dolayısıyla $0$'dır. Son olarak $\langle m, z \rangle = 0$, $\lVert m + z \rVert^2 = \lVert m \rVert^2 + \lVert z \rVert^2$ eşitliğini verir.
:::

::: lean thm:hilb-decomposition
:::

$m$ vektörü, A1'deki gibi, $x$'in $M$ üzerine [[orthogonal-projection|ortogonal izdüşümü]] $P_M x$'tir. $M$'nin hangisi olduğu belliyse $P_M$ yerine $P$ yazarız. $H$'nin $M \oplus M^\perp$ ortogonal toplamı olduğu söylenir.

::: example ex:hilb-half-interval (Bir yarıda sıfır olan fonksiyonlar)
$L^2[0, 1]$ içinde $M$, $[0, \frac12]$ üzerinde hemen her yerde $f = 0$ olan $f$'lerin kümesi olsun. O zaman $M^\perp$, $(\frac12, 1]$ üzerinde hemen her yerde $g = 0$ olan $g$'lerin kümesidir ve
$$ f = \mathbf{1}_{(1/2, 1]} f + \mathbf{1}_{[0, 1/2]} f $$
eşitliği ayrışımdır, dolayısıyla $P f = \mathbf{1}_{(1/2, 1]} f$ olur. $f(x) = x$ için $f$'nin $M$'ye uzaklığı $\lVert \mathbf{1}_{[0, 1/2]} f \rVert = \big( \int_0^{1/2} x^2 \, dx \big)^{1/2} = \frac{1}{\sqrt{24}} \approx 0.204$'tür.
:::

## Bir operatör olarak izdüşüm

$\mathbb{R}^3$ örneğinde $x \mapsto Px$ dönüşümü $I - \frac13 n n^{\mathsf T}$ matrisidir. Sıradaki önerme, bu matrisin her kapalı alt uzay için geçerli olan özelliklerini sıralar.

::: proposition prop:hilb-projection-operator (İzdüşümün özellikleri)
$M \ne \{0\}$, bir $H$ Hilbert uzayının kapalı bir alt uzayı ve $P = P_M$ olsun.

1. $P$ doğrusaldır, $P^2 = P$ olur, $P$'nin görüntü kümesi $M$, çekirdeği $M^\perp$'dir.
2. Her $x$ için $\lVert P x \rVert \le \lVert x \rVert$ olur ve $x \in M$ için eşitlik sağlanır. Demek ki $P$ sınırlıdır ve normu $1$'dir.
3. Her $x, y \in H$ için $\langle P x, y \rangle = \langle x, P y \rangle$ olur.
4. $M^{\perp}$ kapalıdır ve $I - P$, $P_{M^\perp}$ izdüşümüdür.
:::

::: proof
1. $x = m + z$ ve $x' = m' + z'$ iki ayrışım olsun. O zaman teklik gereğince $a x + b x' = (a m + b m') + (a z + b z')$, $a x + b x'$ vektörünün ayrışımıdır. Demek ki $P$ doğrusaldır. $m \in M$ için ayrışım $m = m + 0$'dır, dolayısıyla $P m = m$ ve $P^2 = P$ olur. Ayrıca ancak ve ancak $x = z \in M^\perp$ ise $P x = 0$ olur.
2. Teorem gereğince $\lVert P x \rVert^2 = \lVert x \rVert^2 - \lVert z \rVert^2 \le \lVert x \rVert^2$ olur. $x \in M$ için $P x = x$'tir.
3. $y = m' + z'$ yazın. O zaman $\langle P x, y \rangle = \langle m, m' + z' \rangle = \langle m, m' \rangle$ ve $\langle x, P y \rangle = \langle m + z, m' \rangle = \langle m, m' \rangle$ olur.
4. $x = z + m$ ayrışımında $z \in M^\perp$ ve $m \in M \subseteq (M^\perp)^\perp$ olur. Teoremin $M^\perp$ kapalı alt uzayı için verdiği teklik gereğince $P_{M^\perp} x = z = x - P x$ olur.
:::

::: lean prop:hilb-projection-operator
:::

Tersine, $Q^2 = Q$ ve $\langle Q x, y \rangle = \langle x, Q y \rangle$ koşullarını sağlayan sınırlı bir doğrusal $Q$ dönüşümü, kendi görüntü kümesi üzerine izdüşümdür. @exr:hilb-projection-char alıştırması bunu ispatlar ve $Q^2 = Q$ koşulunun tek başına yetmediğini gösterir.

## İkinci tümleyen

$\mathbb{R}^n$ içinde her $M$ alt uzayı için $(M^\perp)^\perp = M$ olur. Sonsuz boyutta bir alt uzay kapalı olmak zorunda değildir ve ikinci tümleyen onun yalnızca kapanışını görür.

::: proposition prop:hilb-perp-perp (İkinci tümleyen)
$M$, bir $H$ Hilbert uzayının kapalı olan ya da olmayan bir alt uzayı olsun. O zaman $(M^\perp)^\perp = \overline{M}$ olur. Özel olarak $M$, ancak ve ancak $M^\perp = \{0\}$ ise $H$ içinde yoğundur.
:::

::: lean prop:hilb-perp-perp
:::

İspatı @exr:hilb-perp-perp verir. İspat, @thm:hilb-decomposition teoremini $M$'nin kapanışına uygular.

“$M^\perp = \{0\}$” testi, bir alt uzayın yoğun olduğunu ispatlamanın alışılmış yoludur. İşte $\ell^2$'nin iki alt uzayı; biri kapalı, biri yoğundur.

::: example ex:hilb-l2-hyperplanes ($\ell^2$ içinde iki hiperdüzlem)
$a = (2^{-k})_{k \ge 1}$ olsun, dolayısıyla $\lVert a \rVert^2 = \sum 4^{-k} = \frac13$ olur. $M = \{ x \in \ell^2 : \langle a, x \rangle = 0 \}$ kümesi kapalı bir alt uzaydır ve @prop:hilb-perp-perp gereğince $M^\perp = \overline{\operatorname{span} \{a\}} = \operatorname{span} \{a\}$ olur. $\langle a, e_1 \rangle / \lVert a \rVert^2 = \frac32$ olduğundan $e_1$'in ayrışımı $e_1 = (e_1 - \frac32 a) + \frac32 a$'dır ve $e_1$'in $M$'ye uzaklığı $\frac32 \lVert a \rVert = \frac{\sqrt3}{2} \approx 0.866$'dır.

Şimdi $D \subseteq c_{00}$, $\sum_k x_k = 0$ olan sonlu dizilerin kümesi olsun. $y \perp D$ ise $y \perp e_1 - e_k$ olur, dolayısıyla her $k$ için $y_k = y_1$ ve $y \in \ell^2$ olduğundan $y = 0$ olur. Demek ki $D$, $\ell^2$ içinde yoğundur; oysa $\mathbb{R}^n$ içinde toplamı $0$ olan vektörler bir hiperdüzlem, yani yoğun olmayan kapalı bir alt uzay oluşturur. @exr:hilb-dense-perp alıştırması iki yoğun alt uzay daha bulur.
:::

## Sonlu bir sistemle en iyi yaklaşım

$u_1, \dots, u_m$, $H$ içinde doğrusal bağımsız vektörler ve $M$ onların germesi olsun. Sonlu boyutlu bir alt uzay tamdır (@sec:bsp-finite-dim), dolayısıyla $M$ kapalıdır. $P x = \sum_j c_j u_j$ yazın. Her $i$ için $x - P x \perp u_i$ koşulu şudur:
$$ \sum_{j = 1}^{m} \langle u_i, u_j \rangle c_j = \langle u_i, x \rangle \qquad (i = 1, \dots, m) . $$
Bunlar, her Hilbert uzayında, A1'deki [[normal-equations|normal denklemlerdir]]. $G = (\langle u_i, u_j \rangle)$ matrisi sistemin Gram matrisidir. $c \ne 0$ için $\overline{c}^{\mathsf T} G c = \lVert \sum c_j u_j \rVert^2 > 0$ olduğundan bu matris tersinirdir. Hata teoremden çıkar: $\lVert x - P x \rVert^2 = \lVert x \rVert^2 - \lVert P x \rVert^2$ ve $\lVert P x \rVert^2 = \langle P x, x \rangle$.

::: example ex:hilb-best-quadratic ($L^2$'de en iyi ikinci dereceden polinom)
$L^2[-1, 1]$ içinde $f(x) = |x|$ ve $u_1, u_2, u_3 = 1, x, x^2$ alın. İç çarpımlar, $i + j$ çiftken $\langle x^i, x^j \rangle = \frac{2}{i + j + 1}$, $i + j$ tekken $0$ ve $i$ çiftken $\langle x^i, |x| \rangle = \frac{2}{i + 2}$ olur. Demek ki normal denklemler şunlardır:
$$ \begin{pmatrix} 2 & 0 & 2/3 \\ 0 & 2/3 & 0 \\ 2/3 & 0 & 2/5 \end{pmatrix} \begin{pmatrix} c_0 \\ c_1 \\ c_2 \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \\ 1/2 \end{pmatrix} . $$
İkinci satır $c_1 = 0$ verir. Üçüncü satırın üç katından birinci satırı çıkarmak $\frac{8}{15} c_2 = \frac12$, dolayısıyla $c_2 = \frac{15}{16}$ verir. Sonra birinci satır $c_0 = \frac{3}{16}$ verir. Demek ki @sec:hilb-examples kısmında söylendiği gibi $p = \frac{3}{16} + \frac{15}{16} x^2$ olur. $\lVert f \rVert^2 = \frac23$ ve $\langle p, f \rangle = \frac{3}{16} \cdot 1 + \frac{15}{16} \cdot \frac12 = \frac{21}{32}$ ile hata şudur:
$$ \lVert f - p \rVert^2 = \frac23 - \frac{21}{32} = \frac{1}{96} . $$
:::

Tek terimlilerin Gram matrisi kötü koşulludur, bu yüzden aşağıdaki algoritma kesin kesirlerle çalışır.

::: algorithm alg:hilb-best (Normal denklemlerle en iyi yaklaşım)
1. girdi: $u_1, \dots, u_m$ vektörlerinin $G$ Gram matrisi ve $b_i = \langle u_i, x \rangle$ olan $b$ vektörü
2. $k = 1, \dots, m$ için:
3. | $i = k + 1, \dots, m$ için:
4. | | $[G \mid b]$ matrisinin $i$ satırından $k$ satırının $G_{ik}/G_{kk}$ katını çıkarın
5. $i = m, \dots, 1$ için:
6. | $c_i = \big( b_i - \sum_{j > i} G_{ij} c_j \big) / G_{ii}$ olsun
7. $P x = \sum c_i u_i$ izdüşümünün katsayıları olan $c_1, \dots, c_m$ sayılarını döndürün
:::

Adım 4'teki $G_{kk}$ pivotu, pozitif tanımlı $G$'nin iki öncü minörünün oranıdır, dolayısıyla pozitiftir. Go fonksiyonu `math/big` paketinin kesirleriyle çalışır.

```go file=examples/N7/hilbert/hilbert.go region=best
for k := 0; k < m; k++ {
    // G is positive definite, so the pivot A[k][k] is positive
    for i := k + 1; i < m; i++ {
        r := new(big.Rat).Quo(A[i][k], A[k][k])
        for j := k; j <= m; j++ {
            A[i][j].Sub(A[i][j], new(big.Rat).Mul(r, A[k][j]))
        }
    }
}
c := make([]*big.Rat, m)
for i := m - 1; i >= 0; i-- {
    s := new(big.Rat).Set(A[i][m])
    for j := i + 1; j < m; j++ {
        s.Sub(s, new(big.Rat).Mul(A[i][j], c[j]))
    }
    c[i] = s.Quo(s, A[i][i])
}
return c
```

::: check chk:hilb-projection
1. $x = (1, 0, 0)$ vektörünün $x_1 + x_2 + x_3 = 0$ düzlemi üzerine izdüşümünü ve $x$'in düzleme uzaklığını bulun.
2. $L^2[0, 1]$ içinde $M$, @ex:hilb-half-interval örneğindeki gibi olsun. $f = 1$ için $P f$'yi ve $f$'nin $M$'ye uzaklığını bulun.
3. $M$, $H$'nin $M^\perp = \{0\}$ olan bir alt uzayı olsun. $M$, $H$'ye eşit olmak zorunda mıdır?
:::
