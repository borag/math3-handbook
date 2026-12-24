---
title: Regüler bir noktanın yakınında kanonik biçim
source: content/G4-manifolds/05-vector-fields-flows/07-vff-canonical.md
source_hash: "75e81f72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X_p \ne 0$ olan bir $p$ noktasına $X$ alanının regüler noktası, $X_p = 0$ olan bir noktaya ise tekil nokta denir. Regüler bir noktanın yakınında her alan aynı görünür: harita değiştirdikten sonra alan, sabit $\partial/\partial x^1$ alanıdır. İntegral eğrileri, @fig:vff-flow-box içindeki gibi, $x^2, \dots, x^n$ sabit olan paralel doğrulara dönüşür.

::: theorem thm:vff-flow-box (Akış kutusu teoremi) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
$X$, $M$ üzerinde pürüzsüz bir vektör alanı olsun ve $p \in M$, $X_p \ne 0$ koşulunu sağlasın. $p$ noktasında, $U$ üzerinde $X = \partial/\partial x^1$ olacak şekilde pürüzsüz bir $(U, (x^i))$ haritası vardır.
:::

::: proof
$y(p) = \mathbf{0}$ olan bir $(V, (y^i))$ haritası alın. Koordinatları doğrusal olarak değiştirdikten sonra $X_p = \partial/\partial y^1|_p$ olduğunu varsayabiliriz. $\theta$, $X$ alanının akışı olsun. @thm:vff-fundamental-flows gereğince, bir $\varepsilon > 0$ ve $\mathbb{R}^{n - 1}$ içinde $\mathbf{0}$ noktasını içeren açık bir $W$ kümesi vardır öyle ki
$$ \psi(t, u^2, \dots, u^n) = \theta_t\big( y^{-1}(0, u^2, \dots, u^n) \big) $$
fonksiyonu $(-\varepsilon, \varepsilon) \times W$ üzerinde tanımlı ve pürüzsüzdür. $t \mapsto \psi(t, \mathbf{u})$ eğrisi bir integral eğrisidir, bu yüzden
$$ d\psi_{(t, \mathbf{u})}\Big( \frac{\partial}{\partial t} \Big) = X_{\psi(t, \mathbf{u})} . $$ {#eq:vff-flow-box}
Orijinde $\psi(0, \mathbf{u}) = y^{-1}(0, \mathbf{u})$ eşitliği $j \ge 2$ için $d\psi(\partial/\partial u^j) = \partial/\partial y^j|_p$ verir ve @eq:vff-flow-box eşitliği $d\psi(\partial/\partial t) = X_p = \partial/\partial y^1|_p$ verir. Dolayısıyla $d\psi_{\mathbf{0}}$ tersinirdir. @thm:tgt-inverse-function gereğince $\psi$, $\mathbf{0}$ noktasının bir $N$ komşuluğunu $p$ noktasını içeren açık bir $U$ kümesi üzerine difeomorfizma olarak götürür. $x = \psi^{-1} \colon U \to N$ olsun ve $x^1 = t$ alın. O zaman $\psi$, $x$ haritasının tersidir ve koordinat alanlarının tanımı gereğince $d\psi(\partial/\partial t) = \partial/\partial x^1$ olur. @eq:vff-flow-box ile birlikte $U$ üzerinde $X = \partial/\partial x^1$ bulunur.
:::

Bu haritaya **akış kutusu** (flow box) denir: $x^1$ koordinatı, $x^1 = 0$ diliminden başlayarak eğriler boyunca ölçülen zamandır ve öbür koordinatlar bir noktanın hangi eğri üzerinde olduğunu söyler. Teorem düzleştirme teoremi olarak da bilinir. Eğrinin sabit olduğu tekil bir noktada bunun bir benzeri yoktur.

::: example ex:vff-polar (Dönme alanının bir akış kutusu)
$\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde $X = -y \, \partial/\partial x + x \, \partial/\partial y$ dönme alanını ve $p = (1, 0)$ noktasını alın. $p$ noktasından geçen $\{ (s, 0) : s > 0 \}$ dilimini kullanın. Yapı şunu verir:
$$ \psi(t, s) = \theta_t(s, 0) = (s\cos t, \ s\sin t) , $$
yani kutupsal koordinatlar. Jacobi determinantının mutlak değeri $s$'dir, bu yüzden $\psi$, $(-\pi, \pi) \times (0, \infty)$ kümesini, $x \le 0$, $y = 0$ ışını çıkarılmış düzlem üzerine götüren bir difeomorfizmadır. $(t, s)$ haritasında alan $\partial/\partial t$'dir ve bu alan çoğu zaman $\partial/\partial\theta$ diye yazılır. @fig:vff-flow-box içindeki resim $|t| \le 0.6$, $0.6 \le s \le 1.4$ kutusunu gösterir.
:::

::: figure fig:vff-flow-box {fig=g4-vff-flow-box width=1.0}
(a) $p = (1, 0)$ yakınında dönme alanının bir akış kutusu: çember yayları integral eğrileridir, ışınlar ise $t$ değerinin sabit olduğu eğrilerdir. (b) Aynı kutu $(t, s)$ haritasında, yani $\lvert t \rvert \le 0.6$, $0.6 \le s \le 1.4$ dikdörtgeni olarak: burada alan $\partial/\partial t$'dir ve eğrileri yatay doğrulardır.
:::

## Birden çok alan aynı anda

Birden çok alan aynı anda düzleştirilebilir mi? Koordinat alanları değişmelidir, çünkü $[\partial/\partial x^i, \partial/\partial x^j] = 0$ olur; ayrıca her noktada bağımsızdırlar. Bu yüzden $[X, Y] \ne 0$ olan iki $X$ ve $Y$ alanı hiçbir haritanın ilk iki koordinat alanı olamaz. @sec:vff-bracket içindeki $\partial/\partial x$ ve $x \, \partial/\partial y$ alanları, $x \ne 0$ olan her noktada bağımsızdır, ama böyle bir noktanın yakınında birlikte düzleştirilemezler. Karşıtı doğrudur: $X_1, \dots, X_k$ değişmeliyse ve $p$ noktasında bağımsızsa, $p$ noktasında $i \le k$ için $X_i = \partial/\partial x^i$ olan bir harita vardır. Bölüm 11 bunu, @thm:vff-commuting-flows içindeki değişmeli akışları kullanarak Frobenius teoremi ile ispatlar.

## Tekil noktalar

Tekil bir noktada akış kutusu teoremi bir şey söylemez ve eğriler pek çok şey yapabilir. $\mathbb{R}^2$ üzerindeki doğrusal alanlar ana durumları gösterir. $2 \times 2$ bir $A$ matrisi için $X(\mathbf{x}) = A\mathbf{x}$ alanının akışı, matris üsteli ile $\theta_t(\mathbf{x}) = e^{tA}\mathbf{x}$ olur ve $A$ tersinir olduğunda tek sıfırı $\mathbf{0}$'dır.

- Kaynak, $A = I$: $e^t \mathbf{x}$ eğrileri ışınlar boyunca dışarı doğru uzaklaşır.
- Çukur, $A = -I$: $e^{-t}\mathbf{x}$ eğrileri orijine doğru akar.
- Eyer, $A = \operatorname{diag}(1, -1)$: $(e^t x, e^{-t} y)$ eğrileri $xy = \text{sabit}$ hiperbolleri ile iki eksendir.
- Merkez, $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ dönme matrisi: eğriler çemberlerdir.

@fig:vff-singular-points içindeki resim bunları gösterir. $S^2$ üzerindeki dönme alanının kutupları merkezlerdir ve güney kutbu, @eq:vff-stereographic-rotation içinde düzlemin orijini olur.

::: figure fig:vff-singular-points {fig=g4-vff-singular-points width=1.0}
Orijindeki sıfırlarının yakınında dört doğrusal $A\mathbf{x}$ alanı ve bazı $e^{tA}\mathbf{x}_0$ integral eğrileri: kaynak ($A = I$), çukur ($A = -I$), eyer ($A = \operatorname{diag}(1, -1)$) ve merkez (dik açılı dönme).
:::

Bir manifold üzerinde $X_p = 0$ olan bir alan için $p$ noktasındaki doğrusal kısım, bir haritada $A = D\hat{X}(\hat{p})$ matrisidir. @exr:vff-linear-part alıştırmasının gösterdiği gibi, bu matris harita değişince bir eşlemeyle değişir, bu yüzden özdeğerleri haritaya bağlı değildir. Hiçbir özdeğerin gerçek kısmı $0$ değilse, Hartman ve Grobman'ın teoremi $p$ yakınındaki eğrilerin, bir homeomorfizma farkıyla, doğrusal alanın eğrilerine benzediğini söyler. N4 ve N10 bu soruları ele alır.

::: check chk:vff-canonical
1. $\mathbb{R}^2$ üzerinde $X = \partial/\partial x + \partial/\partial y$ için bir akış kutusu haritası bulun.
2. @fig:vff-singular-points içindeki dört resimden hangisinde, integral eğrilerinin hepsi kapalı ve tam olan bir alan vardır?
3. $\mathbb{R}$ üzerindeki $x \, \partial/\partial x$ alanının $0$ noktasında bir tekil noktası vardır. $x = 1$ yakınında bir akış kutusu haritası bulun.
:::
