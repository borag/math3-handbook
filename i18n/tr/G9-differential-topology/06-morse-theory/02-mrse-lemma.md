---
title: Normal biçim
source: content/G9-differential-topology/06-morse-theory/02-mrse-lemma.md
source_hash: "6ea6f806"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir manifold üzerindeki bir fonksiyonun ikinci türevleri haritaya bağlıdır. Bir kritik noktada ise haritaya bağlı olmayan bir kuadratik form verirler. Bu form dejenere değilse, fonksiyonu o noktanın yakınında bir koordinat değişimi farkıyla betimler.

## Bir kritik noktada Hessiyen

$f \colon M \to \mathbb{R}$ pürüzsüz, $\dim M = n$ olsun ve $p$ bir [[critical-point|kritik nokta]] olsun, yani $df_p = 0$. $v, w \in T_pM$ için $p$ yakınında $V_p = v$ ve $W_p = w$ olan pürüzsüz $V$ ve $W$ vektör alanları seçin ve şunu tanımlayın:
$$ \operatorname{Hess}_p f(v, w) = V(Wf)(p) . $$ {#eq:mrse-hessian}
$V(Wf)(p) - W(Vf)(p) = df_p([V, W]_p) = 0$ olduğundan bu değer $v$ ve $w$'ye göre simetriktir. Değer $v(Wf)$'dir, bu yüzden $V$'ye yalnızca $v$ aracılığıyla bağlıdır. Simetri gereğince $W$'ye de yalnızca $w$ aracılığıyla bağlıdır. Demek ki $\operatorname{Hess}_p f$, $T_pM$ üzerinde simetrik bir çift doğrusal formdur ve hiçbir harita kullanılmamıştır. $x_1, \dots, x_n$ koordinatlarında matrisi, $\bigl( \partial_i \partial_j f(p) \bigr)$ [[hessian-matrix|Hesse matrisi]]dir. $M$ içinde $\gamma(0) = p$ ve $\gamma'(0) = v$ olan bir $\gamma$ eğrisi için şu geçerlidir:
$$ (f \circ \gamma)''(0) = \operatorname{Hess}_p f(v, v) , $$ {#eq:mrse-second-derivative}
çünkü $\gamma''(0)$ içeren terim $df_p = 0$ ile çarpılır.

::: pitfall pit:mrse-hessian (Kritik noktaların dışında ikinci türevler)
$df_p \neq 0$ olan bir noktada $(\partial_i\partial_j f)$ matrisinin harita olmadan bir anlamı yoktur. $\mathbb{R}$ üzerindeki $x$ fonksiyonunun $0$ noktasındaki ikinci türevi $0$'dır. $x = y + y^2$ olan $y$ koordinatında ise $2$'dir. Bu yüzden kritik olmayan bir noktanın indeksini sormayın.
:::

::: definition def:mrse-index (Yozlaşmamış kritik noktalar, indeks, Morse fonksiyonu) {lean="none: Mathlib has the Hessian of maps between vector spaces as a second derivative, and no Hessian of a function on a manifold"}
$f \colon M \to \mathbb{R}$ pürüzsüz olsun.

- Bir $p$ kritik noktasına, $\operatorname{Hess}_p f$ dejenere olmayan bir form ise, **yozlaşmamış kritik nokta** (nondegenerate critical point) denir.
- Bir $p$ kritik noktası için **kritik noktanın indeksi** (index of a critical point), $T_pM$'nin, üzerinde $\operatorname{Hess}_p f$ negatif tanımlı olan alt uzaylarının en büyük boyutudur. Bunu $\lambda$ ile gösteririz.
- $f$'nin bütün kritik noktaları yozlaşmamış ise $f$'ye **Morse fonksiyonu** (Morse function) denir. Manifoldun sınırı varsa, sınır üzerinde hiçbir kritik nokta bulunmamasını da isteriz.
:::

Eylemsizlik yasası (@thm:form-sylvester) gereğince indeks, herhangi bir haritada $(\partial_i\partial_j f(p))$ matrisinin negatif özdeğerlerinin sayısıdır. Boyut $0$ iken her nokta, indeksi $0$ olan yozlaşmamış bir kritik noktadır. Yozlaşmamış bir yerel minimumun indeksi $0$, yozlaşmamış bir yerel maksimumun indeksi $n$'dir. Bu bölümde sınır üzerinde kritik noktalara izin verilmez. Orada bir harita yalnızca yarım bir haritadır ve aşağıdaki normal biçim fonksiyonu betimlemez.

::: example ex:mrse-torus (Bir halkanın dört konumu)
@eq:mrse-torus ile verilen halkayı eğin. Ekseni ile düşey arasındaki açı $\alpha \in [0, \pi/2]$ olduğunda yükseklik şudur:
$$ h_\alpha(u, v) = r \sin u \cos\alpha + (R + r\cos u)\cos v \sin\alpha . $$

*Yatık,* $\alpha = 0$. Bu durumda $h_0 = r \sin u$. $u = \pi/2$ ya da $u = 3\pi/2$ olan bütün noktalar kritiktir, bunlar iki tam çemberdir. Hessiyen çemberler boyunca $0$'dır, bu yüzden $h_0$ bir Morse fonksiyonu değildir.

*Eğik,* $\alpha > 0$. $R + r \cos u > 0$ olduğundan, $\partial_v h_\alpha = 0$ eşitliğinden $\cos v = \pm 1$ elde ederiz. Bu durumda $h_\alpha = \pm R\sin\alpha + r\sin(u \pm \alpha)$ olur ve $\partial_u h_\alpha = 0$ eşitliği, işaretler serbest olmak üzere $\sin(u \pm \alpha) = \pm 1$ verir. Demek ki dört kritik nokta vardır. Bu noktalarda $\partial_u\partial_v h_\alpha = 0$'dır ve $\partial_v^2 h_\alpha$'nın işareti $-\cos v$'nin işaretidir. Buradan tabloyu okuruz.

| Değer | $R\sin\alpha + r$ | $R\sin\alpha - r$ | $-R\sin\alpha + r$ | $-R\sin\alpha - r$ |
| --- | --- | --- | --- | --- |
| İndeks | $2$ | $1$ | $1$ | $0$ |

$\sin\alpha < r/R$ için ikinci nokta üçüncüden daha alçaktadır. $\sin\alpha = r/R$ için her ikisinin yüksekliği $0$'dır: aynı yatay düzlem halkaya iki noktada teğettir. $\sin\alpha > r/R$ için, özel olarak $\alpha = \pi/2$ olan ayakta duran halka için, üçüncü nokta daha alçaktadır. Demek ki bir Morse fonksiyonunun aynı seviyede iki kritik noktası olabilir ve @fig:mrse-tilt küçük bir eğmenin ne yaptığını gösterir.
:::

## Morse'un lemması

İntegral kalanlı Taylor formülü, $\mathbf{0}$ noktasında bir kritik noktası olan bir fonksiyonu, katsayıları noktaya bağlı olan bir kuadratik form olarak yazar.

::: lemma lem:mrse-hadamard (İkinci mertebeden Hadamard lemması) {lean="none: Mathlib has Taylor's formula with an integral remainder and no form with a symmetric matrix of smooth coefficients"}
$U \subseteq \mathbb{R}^n$ açık ve dışbükey, $\mathbf{0} \in U$ olsun ve $f \colon U \to \mathbb{R}$, $f(\mathbf{0}) = 0$ ve $df_{\mathbf{0}} = 0$ olan pürüzsüz bir fonksiyon olsun. O zaman $U$ üzerinde şunları sağlayan pürüzsüz $h_{ij} = h_{ji}$ fonksiyonları vardır:
$$ f(\mathbf{x}) = \sum_{i, j} h_{ij}(\mathbf{x}) \, x_i x_j , \qquad h_{ij}(\mathbf{0}) = \tfrac12 \partial_i\partial_j f(\mathbf{0}) . $$
:::

::: proof
$\mathbf{x}$'i sabit tutalım ve $t \in [0, 1]$ için $g(t) = f(t\mathbf{x})$ olsun. O zaman $g(0) = g'(0) = 0$'dır. Kısmi integrasyon $g(1) = \int_0^1 g'(t) \, dt = \int_0^1 (1 - t) g''(t) \, dt$ verir. Burada $g''(t) = \sum_{i,j} \partial_i\partial_j f(t\mathbf{x}) \, x_i x_j$'dir. Demek ki $h_{ij}(\mathbf{x}) = \int_0^1 (1 - t) \, \partial_i\partial_j f(t\mathbf{x}) \, dt$ fonksiyonları iddia edilen özelliklere sahiptir. Bunlar pürüzsüzdür, çünkü integralin altında türev alabiliriz.
:::

::: theorem thm:mrse-morse-lemma (Morse lemması) {lean="none: Mathlib has no Morse functions"}
$p$, bir $n$-manifold $M$ üzerindeki pürüzsüz bir $f$ fonksiyonunun, indeksi $\lambda$ olan yozlaşmamış bir kritik noktası olsun. O zaman $M$'nin $p$ noktasında, $p$'nin orijinde olduğu öyle bir $(x_1, \dots, x_n)$ haritası vardır ki bu haritada şu geçerlidir:
$$ f = f(p) - x_1^2 - \dots - x_\lambda^2 + x_{\lambda+1}^2 + \dots + x_n^2 . $$ {#eq:mrse-normal-form}
:::

::: proof
$n = 0$ için gösterilecek bir şey yoktur. $p$'nin $\mathbf{0}$'da olduğu ve görüntüsü $\mathbf{0}$ etrafında bir yuvar olan bir harita alalım ve $f(p)$ sabitini çıkaralım. @lem:mrse-hadamard gereğince, pürüzsüz ve simetrik bir $H(\mathbf{x})$ matrisiyle $f(\mathbf{x}) = \mathbf{x}^T H(\mathbf{x}) \mathbf{x}$ yazılır ve $H_0 = H(\mathbf{0})$ tersinirdir. $Q^T H_0 Q = H$ olan bir $Q(\mathbf{x})$ matrisi, yani bir karekök arıyoruz.

$B(\mathbf{x}) = H_0^{-1} H(\mathbf{x})$ olsun. Küçük $\mathbf{x}$ için bu matris $I$ birim matrisine yakındır. $H$ ve $H_0$ simetrik olduğundan şu geçerlidir:
$$ B^T H_0 = H H_0^{-1} H_0 = H = H_0 B . $$
Tümevarımla bütün $k$ için $(B^T)^k H_0 = H_0 B^k$ olur. Böylece her $q$ polinomu için ve $B$'de yakınsayan her kuvvet serisi için $q(B)^T H_0 = H_0 q(B)$ olur. $Q = \sum_k \binom{1/2}{k} (B - I)^k$, $B^{1/2}$'nin binom serisi olsun. Bu seri $\lVert B - I \rVert < 1$ için türevleriyle birlikte yakınsar, bu yüzden $Q(\mathbf{x})$, $\mathbf{0}$ yakınında pürüzsüzdür. $Q^2 = B$ ve $Q(\mathbf{0}) = I$ eşitliklerini sağlar. Dolayısıyla şunu elde ederiz:
$$ Q^T H_0 Q = H_0 Q^2 = H_0 B = H . $$
$\mathbf{y} = Q(\mathbf{x})\mathbf{x}$ koyalım. Bu dönüşümün $\mathbf{0}$'daki türevi $Q(\mathbf{0}) = I$'dır, bu yüzden $\mathbf{y}$, $p$ yakınında koordinatlar verir. Bu koordinatlarda $f = \mathbf{x}^T Q^T H_0 Q \mathbf{x} = \mathbf{y}^T H_0 \mathbf{y}$ sabit katsayılı bir kuadratik formdur. $\mathbf{y}$'nin doğrusal bir değişimi onu $\pm 1$ işaretli bir kareler toplamına dönüştürür ve eksi işaretlerinin sayısı @thm:form-sylvester gereğince $\lambda$'dır.
:::

Bu sonuç **Morse lemması**dır (Morse lemma). Böyle bir haritaya $p$ noktasında bir *Morse haritası* deriz. @fig:mrse-lemma, formülü olan bir durumda böyle bir harita gösterir.

::: figure fig:mrse-lemma {fig=g9-mrse-lemma width=0.95}
$f(x, y) = x^2 + x^3 - y^2$ fonksiyonunun eyer noktası yakınındaki seviye eğrileri. (a) $x$ ve $y$ koordinatlarında. (b) $f = X^2 - Y^2$ olan $X = x\sqrt{1 + x}$ ve $Y = y$ koordinatlarında. (b)'deki ızgara (a)'da da çizilmiştir.
:::

::: example ex:mrse-coordinates (Formülü olan bir harita)
$f(x, y) = x^2 + x^3 - y^2$ için @lem:mrse-hadamard içindeki matris $H = \operatorname{diag}(1 + x, -1)$ olabilir. İspat $X = x\sqrt{1 + x}$ ve $Y = y$ verir. $X$'in türevi $(1 + \frac32 x)/\sqrt{1 + x}$'tir, bu yüzden $X$ yalnızca $x > -\frac23$ için bir koordinattır. $x = -\frac23$'te $f$'nin öbür kritik noktası bulunur. Orada $f$'nin Hessiyeni $\operatorname{diag}(-2, -2)$, indeksi $2$'dir. $f = X^2 - Y^2$ olan bir harita bu noktayı içeremez.
:::

::: corollary cor:mrse-isolated (Yozlaşmamış kritik noktalar yalıtılmıştır) {lean="none: Mathlib has no Morse functions"}
Yozlaşmamış bir kritik noktanın, başka bir kritik nokta içermeyen bir komşuluğu vardır. Kompakt bir manifold üzerindeki bir Morse fonksiyonunun yalnızca sonlu sayıda kritik noktası vardır.
:::

::: proof
Bir Morse haritasında $df = 2(-x_1, \dots, -x_\lambda, x_{\lambda+1}, \dots, x_n)$ yalnızca orijinde sıfır olur. Bütün kritik noktaların kümesi kapalıdır, bu yüzden kompakt bir manifoldda bu küme kompakttır. Bütün noktaları yalıtılmış olan kompakt bir küme sonludur.
:::

::: example ex:mrse-degenerate (Yozlaşmış kritik noktalar)
$\mathbb{R}$ üzerindeki $x^3$ fonksiyonunun $0$'da yozlaşmış bir kritik noktası vardır. $\varepsilon > 0$ için $x^3 + \varepsilon x$ fonksiyonunun hiç kritik noktası yoktur, $x^3 - \varepsilon x$ fonksiyonunun ise iki kritik noktası vardır: bir maksimum ve bir minimum. Demek ki yozlaşmış bir noktanın, küçük bir değişiklikten sonra da ayakta kalan belirli bir normal biçimi yoktur.

$f(x, y) = x^3 - 3xy^2$ maymun eyerinin orijindeki Hessiyeni $0$'dır. Ondan aşağıya üç vadi iner, ikisi bacaklar, biri kuyruk içindir. Bu fonksiyon $z^3$'ün gerçek kısmıdır. Onu doğrusal bir fonksiyonla, $c \neq 0$ olmak üzere $cz$'nin gerçek kısmıyla itin. $\operatorname{Re}(z^3 + cz)$'nin kritik noktaları $3z^2 + c$'nin sıfırlarıdır, yani iki farklı noktadır. Oradaki Hesse matrisinin determinantı $-|6z|^2 < 0$'dır, bu yüzden her ikisi de indeksi $1$ olan eyer noktalarıdır. Herhangi bir yöndeki bir itme, maymun eyerini iki sıradan eyere ayırır.
:::

::: check chk:mrse-lemma
1. $f(x, y) = x^3 - 3x + y^2$ fonksiyonunun kritik noktalarını ve indekslerini bulun. Aynı noktaların $-f$ için indeksi nedir?
2. $f$, bir $p$ kritik noktasından geçen bir eğri üzerinde sabit olsun. $p$ yozlaşmamış olabilir mi? $f$ eğrinin her noktasında kritik ise ne olur?
3. @thm:mrse-morse-lemma ispatında, $Q^2 = B$ olan pürüzsüz bir $Q$ bulmak neden yeterli değildir?
:::
