---
title: Merkez manifoldu
source: content/N10-dynamical-systems/03-stable-manifolds/07-stm-center.md
source_hash: "34948e6b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir denge noktasındaki türevin özdeğerlerinden bazıları sanal eksen üzerindeyse, doğrusal kısım artık ne olacağına karar vermez: $x' = -x^3$ ve $x' = x^3$ denklemlerinin doğrusal kısmı aynıdır, $0$, ama davranışları zıttır. Kararlı ve kararsız manifoldlar yine vardır, ancak önemli olan yönleri kaçırırlar. Bu yönler üçüncü bir değişmez manifold oluşturur. Bu manifold üzerinde doğrusal olmayan terimler belirleyici olur ve sistem ona indirgenebilir. Bölüm 5 bu indirgemeyi çatallanmaları incelemek için kullanır.

## Teorem

$0$, $x' = f(x)$ denkleminin bir ötelemeden sonraki denge noktası olsun ve $f$, $1 \le k < \infty$ için $C^k$ sınıfından olsun. $f(x) = Bx + g(x)$ yazın, burada $B = Df(0)$ olduğundan $g(0) = 0$ ve $Dg(0) = 0$ olur. $E^s$, $E^c$ ve $E^u$, $B$'nin gerçek kısmı sırasıyla negatif, sıfır ve pozitif olan özdeğerlerine karşılık gelen genelleştirilmiş özuzayların toplamları olsun. Bunlar $B$ altında değişmezdir ve $\mathbb{R}^n = E^s \oplus E^c \oplus E^u$ olur. $E^c$ alt uzayı *merkez alt uzayıdır*. $c$ ve $su$ alt indisleri, vektörlerin ve $B$'nin $E^c$ içindeki ve $E^s \oplus E^u$ içindeki kısımlarını gösterir.

::: definition def:stm-center-manifold (Merkez manifoldu)
$0$ noktasından geçen, $0$'da $E^c$'ye teğet olan ve yerel olarak değişmez olan bir $C^1$ $M$ manifolduna $0$ noktasının bir **merkez manifoldu** (centre manifold) denir. Yerel olarak değişmez olmak, $0$'ın öyle bir $U$ komşuluğunun bulunması demektir ki $M \cap U$ üzerinde başlayan bir çözüm, $U$ içinde kaldığı sürece zamanda ileriye ve geriye doğru $M$ üzerinde kalır.
:::

::: theorem thm:stm-center-manifold (Merkez manifoldu teoremi)
Bu kurulumda $0$ noktasının $C^k$ sınıfından bir merkez manifoldu vardır. Bu manifold, $0$'ın $E^c$ içindeki bir komşuluğundan $E^s \oplus E^u$ içine giden, $h(0) = 0$ ve $Dh(0) = 0$ koşullarını sağlayan bir $C^k$ $h$ dönüşümünün $\{ a + h(a) \}$ grafiğidir. $E^u = 0$ ise şu indirgeme geçerlidir. $E^c$ üzerindeki indirgenmiş
$$ a' = B_c \, a + g_c\big( a + h(a) \big) $$ {#eq:stm-reduced}
denklemi için $0$ kararlı, asimptotik kararlı ya da kararsızsa, $x' = f(x)$ için de $0$ sırasıyla kararlı, asimptotik kararlı ya da kararsızdır.
:::

Teoremi ispatlamıyoruz. Varlık için Kelley'e [@kelley1967], indirgeme için Carr'ın kitabına [@carr1981] bakın. Varlık ispatı, bir kesme işleminden sonra merkez yönlerinin kararsız yönlerin rolünü oynadığı, @sec:stm-graph-transform kısmındaki grafik dönüşümüdür. Teklik kesme işleminde kaybolur, çünkü farklı kesmeler farklı manifoldlar verebilir. Aynı teorem dönüşümler için de geçerlidir. Bu durumda sanal eksendeki özdeğerlerin yerine modülü $1$ olan özdeğerler gelir.

$h$'yi bulmak için $x = a + h(a)$ ifadesini denklemde yerine koyun. Değişmezlik, grafik boyunca hız vektörünün grafiğe teğet olduğunu söyler:
$$ Dh(a) \, \big( B_c a + g_c(a + h(a)) \big) = B_{su} h(a) + g_{su}\big( a + h(a) \big) . $$ {#eq:stm-center-equation}
Bu denklemi kuvvet serisiyle çözeriz.

::: example ex:stm-center-reduction (Merkez manifolduna indirgeme)
$x' = xy$, $y' = -y - x^2$ olsun. Başlangıç noktası, $B = \operatorname{diag}(0, -1)$ olan bir denge noktasıdır. Bu yüzden $E^c$, $x$ eksenidir ve $E^s$, $y$ eksenidir. Sistem $x \mapsto -x$ altında değişmez, bu yüzden $h(x) = c_2 x^2 + c_4 x^4 + O(x^6)$ biçiminde çift bir fonksiyon deneriz. O zaman @eq:stm-center-equation denklemi $h'(x) \, x h(x) = -h(x) - x^2$ olur, yani
$$ (2c_2 x + 4c_4 x^3)(c_2 x^3 + c_4 x^5) = -(c_2 + 1) x^2 - c_4 x^4 + O(x^6) . $$
$x^2$ katsayısı $c_2 = -1$ verir, $x^4$ katsayısı $2c_2^2 = -c_4$ verir. Böylece $c_4 = -2$ ve $h(x) = -x^2 - 2x^4 + O(x^6)$ olur. İndirgenmiş denklem
$$ x' = x \, h(x) = -x^3 - 2x^5 + O(x^7) , $$
olur ve $0$ bu denklem için asimptotik kararlıdır. @thm:stm-center-manifold gereğince, doğrusallaştırmasının özdeğerlerinden biri $0$ olsa da başlangıç noktası asimptotik kararlıdır. Yakındaki çözümler önce $e^{-t}$ hızıyla merkez manifolduna düşer, sonra onun boyunca $x \approx 1/\sqrt{2t}$ gibi sürünerek $0$'a ilerler (@fig:stm-center).
:::

::: figure fig:stm-center {fig=n10-stm-center width=0.62}
$x' = xy$, $y' = -y - x^2$ denkleminin başlangıç noktası yakınındaki çözümleri. Çözümler hızla $y = h(x) \approx -x^2 - 2x^4$ merkez manifolduna (vurgulu) düşer, sonra onun boyunca yavaşça başlangıç noktasına girer. Noktalar, çözümleri $t = 0, 1, 2, 4, 8, 16, 32$ zamanlarında gösterir.
:::

## Merkez manifoldları tek olmak zorunda değildir

::: proposition prop:stm-center-nonunique (Birçok merkez manifoldu)
$x' = x^2$, $y' = -y$ sistemi ve her $c \in \mathbb{R}$ için
$$ M_c = \{ (x, c \, e^{1/x}) : x < 0 \} \cup \{ (x, 0) : x \ge 0 \} $$
eğrisi başlangıç noktasının bir $C^\infty$ merkez manifoldudur.
:::

::: proof
$0$'daki özdeğerler $0$ ve $-1$'dir ve $E^c$, $x$ eksenidir. $x < 0$ için $k(x) = c e^{1/x}$ ve $k(0) = 0$ ile tanımlı fonksiyon $(-\infty, 0]$ üzerinde $C^\infty$'dur ve bütün türevleri $0$'da $0$'dır. Çünkü $e^{1/x}$'in her türevi, $1/x$'te bir polinom çarpı $e^{1/x}$'tir ve bu, $x \to 0^-$ iken $0$'a yakınsar. Dolayısıyla $M_c$, $\mathbb{R}$ üzerinde bir $C^\infty$ fonksiyonun grafiğidir ve $0$'da $x$ eksenine teğettir. $x < 0$ için bir çözüm boyunca $\frac{d}{dt} \big( c e^{1/x} \big) = -\frac{x'}{x^2} c e^{1/x} = -c e^{1/x}$ olur. Bu, $y = c e^{1/x}$ için $y'$'dür. Yani $M_c$ üzerinde $x < 0$ ile başlayan çözümler onun üzerinde kalır ve $x$'leri $0$'a doğru artar. $y = 0$, $x \ge 0$ yarı doğrusu da değişmezdir.
:::

Bütün $M_c$ manifoldları $x \ge 0$ için aynıdır. Burada çözümler merkez yönü boyunca $0$'dan uzaklaşır. $x < 0$ tarafında çözümler $0$'a o kadar yavaş yaklaşır ki kararlı yönün yakındaki her çözümü içeri çekmeye zamanı olur. Bu tarafta her $c$ için bir manifold vardır. Tekliğin olmaması indirgemeye zarar vermez: bütün merkez manifoldları kuvvet serisinin her mertebesine kadar aynı indirgenmiş denklemi taşır, burada bu denklem $x' = x^2$'dir. Bir $C^\infty$ sistemin merkez manifoldu da $C^\infty$ olmayabilir. Her $k$ için manifold, $k$ büyüdükçe daralabilen bir komşulukta $C^k$'dir [@carr1981].

::: check chk:stm-center
1. $x' = -x + y^2$, $y' = y^3$ sisteminin $0$ denge noktasının merkez alt uzayını ve bir merkez manifoldunun ilk terimini bulun.
2. @prop:stm-center-nonunique içinde, $x > 0$ tarafında $y = 0$ dışında neden başka bir merkez manifoldu yoktur?
3. @thm:stm-center-manifold, $x' = x^2$, $y' = -y$ için $0$'ın kararlılığına karar verir mi?
:::
