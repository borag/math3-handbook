---
title: "H'den L'ye"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/06-phj-duality.md
source_hash: "1dffb283"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir karakteristik boyunca $u$'nun değeri $p \cdot DH(p) - H(p)$ hızıyla büyür ve hız vektörü $q = DH(p)$'dir. $u$ için bir formül elde etmek üzere, bu büyüme hızını $q$ hız vektörünün bir fonksiyonu olarak istiyoruz. $H = \frac12 |p|^2$ için bu $\frac12 |q|^2$'dir.

$H \colon \mathbb{R}^n \to \mathbb{R}$ dışbükey ve [süperlineer]{.idx} olsun; süperlineer olması şu demektir:
$$ \frac{H(p)}{|p|} \to \infty \qquad \text{şu durumda: } |p| \to \infty . $$ {#eq:phj-superlinear}
Şu fonksiyona
$$ L(q) = \max_{p \in \mathbb{R}^n} \big( p \cdot q - H(p) \big) $$ {#eq:phj-lagrangian}
$H$'nin Lagranjiyeni denir. Dışbükey analizde ona $H$'nin dışbükey eşleniği ya da Legendre dönüşümü denir. Tanım hemen şunu verir:
$$ p \cdot q \le H(p) + L(q) \qquad \text{şunların hepsi için: } p, q \in \mathbb{R}^n . $$ {#eq:phj-young}

$n = 1$ ve sabit tutulan bir $q$ için $p \cdot q - H(p)$, orijinden geçen $q$ eğimli doğrunun $H$'nin grafiğinin üstündeki yüksekliğidir. En büyük yükseklik, grafiğin eğiminin $q$ olduğu yerde bulunur. Doğruyu $L(q)$ kadar aşağı kaydırırsak grafiğe alttan değer ve düşey eksenle $-L(q)$'da buluşur. @fig:phj-duality içindeki resim bunu gösteriyor.

::: figure fig:phj-duality {fig=n9-phj-duality width=0.65}
$H(p) = \frac12 p^2 + \frac18 p^4$'ün grafiği ve orijinden geçen $q = \frac32$ eğimli doğru. Doğrunun grafiğin üstündeki en büyük yüksekliği $p = 1$'dedir ve $L(q) = \frac78$'dir. Grafiğe orada değen paralel doğru eksenle $-L(q)$'da buluşur.
:::

::: example ex:phj-powers (Kuvvetler)
$a > 1$ ile $H(p) = \frac{|p|^a}{a}$ olsun ve $b$, $\frac1a + \frac1b = 1$ olan sayı olsun. Sabit tutulan $|p| = r$ için $p \cdot q$ çarpımı en çok $r|q|$'dur ve $p$, $q$ yönünü gösteriyorsa eşitlik sağlanır. $r|q| - \frac{r^a}{a}$ fonksiyonu $r^{a - 1} = |q|$'da en büyüktür. $r^a = |q|^{a/(a - 1)} = |q|^b$ olduğundan bu, $L(q) = r^a \big( 1 - \frac1a \big) = \frac{|q|^b}{b}$ verir. Demek ki @eq:phj-young, Young eşitsizliğidir. $a = 2$ için $L = H$'dir.
:::

::: proposition prop:phj-duality (L, H'yi belirler) {lean="none: Mathlib has no Legendre transform of a convex superlinear function with the duality H = L*"}
$H \colon \mathbb{R}^n \to \mathbb{R}$ dışbükey ve süperlineer olsun.

1. @eq:phj-lagrangian içindeki maksimum her $q$ için vardır ve $L$ dışbükey ve süperlineerdir.
2. Her $p$ için, öyle bir $q$ vardır ki bütün $r \in \mathbb{R}^n$'ler için $H(r) \ge H(p) + q \cdot (r - p)$ olur.
3. Her $p$ için $H(p) = \max_{q \in \mathbb{R}^n} \big( p \cdot q - L(q) \big)$'dur.
:::

::: proof
Önce, $\mathbb{R}^n$ üzerindeki bir dışbükey fonksiyon her $|p| \le R$ yuvarı üzerinde Lipschitz'dir, dolayısıyla $H$ süreklidir. $[-R - 1, R + 1]^n$ küpü $|p| \le R + 1$ yuvarını içerir ve küp üzerinde $H$, en çok köşelerdeki en büyük değeri olan $M$'dir. Dışbükeylik gereğince orada $H(p) \ge 2H(0) - H(-p) \ge 2H(0) - M$'dir. Demek ki orada $|H| \le M'$'dür. $p \ne r$ olmak üzere $|p|, |r| \le R$ için, $p$'den $r$'ye giden doğru parçasını $r$'nin ötesine $1$ uzunluğu kadar uzatın. Bu doğru boyunca $H$'nin fark bölümleri büyür, dolayısıyla $\frac{H(r) - H(p)}{|r - p|} \le 2M'$ olur.

Madde 1. Sabit tutulan $q$ için, $|p| \to \infty$ iken $p \cdot q - H(p) \le |p| \big( |q| - \frac{H(p)}{|p|} \big) \to -\infty$ olur. Demek ki büyük bir yuvarın dışındaki değerler $0$'daki değerden küçüktür ve bu sürekli fonksiyonun bir maksimumu vardır. $0 \le \lambda \le 1$ olmak üzere $q = (1 - \lambda)q_1 + \lambda q_2$ için ve her $p$ için şu geçerlidir:
$$ p \cdot q - H(p) = (1 - \lambda)(p \cdot q_1 - H(p)) + \lambda(p \cdot q_2 - H(p)) \le (1 - \lambda)L(q_1) + \lambda L(q_2) , $$
dolayısıyla $L$ dışbükeydir. $M > 0$ ve $q \ne 0$ olsun. $p = M\frac{q}{|q|}$ ile $L(q) \ge M|q| - \max_{|p| = M} H(p)$ elde ederiz. Demek ki $\liminf_{|q| \to \infty} \frac{L(q)}{|q|} \ge M$'dir ve $M$ keyfîydi.

Madde 2. $H$, $p$'de türevlenebilirse $q = DH(p)$ işe yarar (@prop:ext-convex-tangent). Genel durumda, bir $\varphi$ yumuşatıcısı ve $0 < \varepsilon \le 1$ ile $H_\varepsilon(r) = \int \varphi_\varepsilon(y) H(r - y) \, dy$ olsun. Bu fonksiyon pürüzsüzdür ve dışbükey fonksiyonların bir ortalaması olduğu için dışbükeydir. Demek ki $q_\varepsilon = DH_\varepsilon(p)$ ile $H_\varepsilon(r) \ge H_\varepsilon(p) + q_\varepsilon \cdot (r - p)$ olur. $p$ yakınında bütün $H_\varepsilon$'ların Lipschitz sabiti aynıdır, dolayısıyla $q_\varepsilon$ vektörleri sınırlıdır. Bunlardan oluşan bir dizi bir $q$ vektörüne yakınsar (@thm:bolzano-weierstrass-rn). $H$ sürekli olduğundan her $r$ için $H_\varepsilon(r) \to H(r)$ olur ve eşitsizlik limite geçer.

Madde 3. @eq:phj-young gereğince bütün $q$'lar için $H(p) \ge p \cdot q - L(q)$'dur. $q$, 2. maddenin vektörü olsun. O zaman bütün $r$'ler için $q \cdot r - H(r) \le q \cdot p - H(p)$'dir, dolayısıyla $L(q) = q \cdot p - H(p)$ olur. Bu, $H(p) = p \cdot q - L(q)$ demektir.
:::

$H$, $p$'de türevlenebilirse şu geçerlidir:
$$ H(p) + L(q) = p \cdot q \quad \text{ancak ve ancak} \quad q = DH(p) , $$ {#eq:phj-equality}
çünkü $p \cdot q - H(p)$, $p$'nin içbükey bir fonksiyonudur ve maksimum noktaları kritik noktalarıdır. Demek ki, istediğimiz gibi, $L(DH(p)) = p \cdot DH(p) - H(p)$, @eq:phj-lines içindeki $u$'nun büyüme hızıdır. Dışbükey olmayan $H$ için 3. madde bozulur, çünkü sağ tarafı $p$'ye göre dışbükeydir.

::: check chk:phj-duality
1. Sabit tutulan bir $b \in \mathbb{R}^n$ ile $H(p) = \frac12 |p|^2 + b \cdot p$ için $L$'yi bulun.
2. $n = 1$ ve $H(p) = e^p$ için, var olduğu yerde $L$'yi bulun. Neden bütün $q$'lar için var değildir?
:::
