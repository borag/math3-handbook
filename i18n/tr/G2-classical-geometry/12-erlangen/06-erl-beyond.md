---
title: Düzlemin ötesi
source: content/G2-classical-geometry/12-erlangen/06-erl-beyond.md
source_hash: "a087d2b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:erl-three-reflections teoreminin ispatı formla ilgili iki olgu kullandı: $B(w, w) = B(e_3, e_3)$ olan her $w \ne e_3$ vektörü anizotrop bir $w - e_3$ verir ve $B$, $e_3^{\perp}$ üzerinde belirlidir. Genel formlarda ikisi de geçersizdir. $x_1 y_1 + x_2 y_2 - x_3 y_3 - x_4 y_4$ formunun izotrop düzlemleri vardır ve bir $w$ vektörü için $w - e_4$ izotrop olabilir. Yine de **Cartan-Dieudonné teoremi** (theorem of Cartan and Dieudonné) dejenere olmayan bütün formlar için geçerlidir.

::: theorem thm:erl-cartan-dieudonne (Cartan ve Dieudonné)
$B$, $n$ boyutlu bir $V$ gerçek vektör uzayı üzerinde dejenere olmayan simetrik bir çift doğrusal form olsun. $\mathrm{O}(B)$'nin her elemanı, $B$'nin en çok $n$ yansımasının çarpımıdır.
:::

::: proof
$n$ üzerinden tümevarım kullanırız. $n = 1$ için $\mathrm{O}(B) = \{1, -1\}$ olur; özdeşlik boş çarpımdır ve her $v \ne 0$ için $-1 = r_v$'dir. $n \ge 2$ olsun ve $f$, $\mathrm{O}(B)$ içinde olsun. Üç durum vardır.

(a) $f$, anizotrop bir $x$ vektörünü sabit tutar. O zaman $V = \mathbb{R} x \oplus x^{\perp}$ olur ve $B$, $x^{\perp}$ üzerinde dejenere değildir. $B(f y, x) = B(f y, f x) = B(y, x)$ olduğundan $f$, $x^{\perp}$'yi korur. Tümevarım gereğince $f$'nin $x^{\perp}$'ye kısıtlaması, $u$, $x^{\perp}$ içinde olmak üzere en çok $n - 1$ tane $r_u$ yansımasının çarpımıdır. Her $r_u$, $x$'i sabit tuttuğundan aynı çarpım bütün $V$ üzerinde $f$'ye eşittir.

(b) Bir anizotrop $x$ için $f(x) - x$ anizotroptur. @lem:erl-reflection-moves-vector gereğince $g = r_{f(x) - x} f$, $x$'i sabit tutar. (a) gereğince $g$ en çok $n - 1$ yansımanın, $f = r_{f(x) - x} g$ de en çok $n$ yansımanın çarpımıdır.

(c) Ne (a) ne de (b) geçerlidir. O zaman her anizotrop $x$ için $q(x) = B(f x - x, f x - x)$ sıfırdır. Anizotrop vektörler, sıfırdan farklı $B(x, x)$ polinomunun sıfır kümesinin tümleyenidir, bu yüzden $V$ içinde yoğundur. $q$ polinomu yoğun bir kümede sıfır olduğundan $V$ üzerinde sıfırdır. $W$, $f - 1$'in görüntüsü olsun. O zaman $W$ içindeki her $w$ için $B(w, w) = 0$ olur ve kutuplama ile $B$, $W \times W$ üzerinde sıfırdır. Her $x$ ve $y$ için şu eşitlik geçerlidir:
$$B(f x - x, y) = B(f x, y) - B(f x, f y) = -B(f x, f y - y).$$
$f$ örten ve $B$ dejenere olmadığından, $y$ ancak ve ancak $f y = y$ ise $W^{\perp}$ içindedir. Yani $W^{\perp}$, $f$'nin sabit vektörlerinin kümesidir. $W^{\perp}$, $W$'yi içerir, bu yüzden $(f - 1)^2 = 0$ ve $\det f = 1$ olur. (c) varsayımı gereğince $W^{\perp}$ hiç anizotrop vektör içermez, bu yüzden $B$, $W^{\perp}$ üzerinde sıfırdır ve $W^{\perp} \subseteq W$ olur. Böylece $W = W^{\perp}$ olur ve $n = \dim W + \dim W^{\perp}$ çifttir. Anizotrop bir $v$ seçin ve $g = r_v f$ olsun. O zaman $\det g = -1$ olur, bu yüzden $g$, (c) durumunda değildir ve en çok $n$ yansımanın çarpımıdır. Her yansımanın determinantı $-1$ olduğundan bu sayı tektir ve $n$ çift olduğundan en çok $n - 1$'dir. Böylece $f = r_v g$, en çok $n$ yansımanın çarpımıdır.
:::

$n$ sınırı keskindir. $k$ yansımanın çarpımı, $k$ tane $v_i^{\perp}$ hiperdüzleminin kesişimindeki, yani boyutu en az $n - k$ olan bir alt uzaydaki her vektörü sabit tutar. $-1$ dönüşümü yalnızca $0$'ı sabit tutar, bu yüzden $n$ yansıma gerektirir. $S^2$ üzerinde bu, üç koordinat düzlemine göre yansımaların çarpımı olan antipodal dönüşümdür. $\mathbb{R}^2$ ve $\mathbf{H}^2$ içinde bir kayan yansıma da üç yansıma gerektirir. Düzlemlerin boyutu $2$ olsa da matrisler $3 \times 3$'tür.

Dejenere olmama koşulu gereklidir. $\mathbb{R}^2$ üzerinde $B(x, y) = x_1 y_1$ olsun. Her anizotrop $v$ için $v_1 \ne 0$'dır ve $B(e_2, v) = 0$ olduğundan $r_v$, $e_2$'yi sabit tutar. Yani yansımaların her çarpımı $e_2$'yi sabit tutar. Ama $(x_1, x_2) \mapsto (x_1, 2 x_2)$ dönüşümü $B$'yi korur ve $e_2$'yi sabit tutmaz.

$(n, 0)$ ve $(n - 1, 1)$ imzaları için @sec:erl-three-reflections kısmındaki adımlar daha kısa bir ispat verir. $B = \operatorname{diag}(1, \ldots, 1, \varepsilon)$ yazın. Bir yansıma, Adım 1'deki gibi Cauchy-Schwarz eşitsizliği ya da @thm:hyb-reverse-cauchy-schwarz teoremiyle, $f(e_n)$'yi $e_n$'ye geri götürür. Geriye kalan dönüşüm, $B$'nin standart iç çarpım olduğu ve sıfırdan farklı her vektörün anizotrop olduğu $e_n^{\perp}$'yi korur. Orada bir yansıma $e_{n-1}$'in görüntüsünü geri götürür, sonra bir başkası $e_{n-2}$'nin görüntüsünü ve böyle devam eder; toplam en çok $n$ yansıma. Böylece $S^{n-1}$ küresinin ya da $\mathbf{H}^{n-1}$ hiperbolik uzayının her izometrisi, büyük kürelere ya da hiperdüzlemlere göre en çok $n$ yansımanın çarpımıdır. Harita aracılığıyla aynısı $\mathrm{E}(n-1)$ için de geçerlidir. Her durumda matrisler $n \times n$ boyutundadır, yani uzayın boyutundan bir fazladır, ve taban noktasının sabitleyeni, @thm:erl-homogeneous teoremindeki gibi, $\mathrm{O}(n-1)$'dir.

## Üç boyutta Klein geometrileri

Thurston anlamında bir model geometri, kompakt sabitleyenlerle geçişli etki eden bir $G$ Lie difeomorfizma grubuyla birlikte basit bağlantılı bir $X$ manifoldudur. $G$ bu türden gruplar arasında maksimal olmalıdır ve $X$ üzerine modellenmiş en az bir kompakt manifold bulunmalıdır. $2$ boyutta üç tane vardır: $S^2$, $\mathrm{E}^2$ ve $\mathbf{H}^2$, yani bu bölümün üç geometrisi. Thurston $3$ boyutta sekiz tane buldu [@thurston1982]:
$$S^3, \quad \mathrm{E}^3, \quad \mathbf{H}^3, \quad S^2 \times \mathbb{R}, \quad \mathbf{H}^2 \times \mathbb{R}, \quad \mathrm{Nil}, \quad \mathrm{Sol}, \quad \widetilde{\mathrm{SL}_2(\mathbb{R})}.$$
İlk üçü sabit eğrilikli uzaylardır ve izometri grupları $\mathrm{O}(4)$, $\mathrm{E}(3)$ ve $\mathrm{O}^+(3,1)$'dir. Sonraki ikisi çarpımlardır. Son üçü, ek dönmelerle kendi üzerlerine etki eden Lie gruplarıdır. Perelman'ın 2003'te ispatladığı Thurston geometrizasyon varsayımı, her kompakt $3$-manifoldun küreler ve simitler boyunca parçalara kesilebileceğini ve her parçanın sekiz geometriden birini taşıdığını söyler. Böylece Klein'ın homojen uzaylar listesi, manifoldların topolojisi için bir araç oldu.

Eğriliği değişen bir yüzeyin geçişli bir izometri grubu yoktur, dolayısıyla böyle bir yüzey bir Klein geometrisi değildir. Élie Cartan iki bakışı birleştirdi. Bir Cartan geometrisi her noktada birinci mertebeden $G / H$'ye benzer ve eğriliği onun $G / H$'den ne kadar uzak olduğunu ölçer. Klein geometrileri düz Cartan geometrileridir ve bir Riemann yüzeyi $\mathrm{E}^2$ üzerine modellenmiş bir Cartan geometrisidir.

::: check chk:erl-beyond
1. $\mathrm{O}(5)$ içinde $-1$ kaç yansıma gerektirir? Özdeşlik kaç yansıma gerektirir?
2. $\mathbb{R}^2$ üzerindeki $x_1 y_1 - x_2 y_2$ formu için $v = (1, 0)$ için $r_v$ yansımasını yazın ve $B$'yi koruduğunu test edin.
3. Thurston'ın sekiz geometrisinden hangilerinin izometri grubu sabit eğrilikli uzayınkidir?
:::
