---
title: "Pürüzsüz noktalar"
source: content/G7-algebraic-varieties/06-plane-curves/04-pcrv-order.md
source_hash: "0972e683"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir çember üzerinde mertebeler

$\operatorname{char} k \ne 2$ için $x^2 + y^2 = 1$ çemberini $(1, 0)$ noktasının yakınında ele alın. $y$ ve $x - 1$ fonksiyonlarının ikisi de orada sıfırdır. Çember üzerinde $(x - 1)(x + 1) = -y^2$'dir. Demek ki $x - 1$, $y^2$ ile yerel halkanın $-1/(x + 1)$ tersinir elemanının çarpımıdır ve sıfır kümesi teğet doğrudur. Pürüzsüz bir noktada her fonksiyon bu yolla tek bir fonksiyonla karşılaştırılabilir.

::: theorem thm:pcrv-dvr (Pürüzsüz bir noktadaki yerel halka) {lean="none: Mathlib has discrete valuation rings, but no local ring of a plane curve at a smooth point to compare with them"}
$F$, $k[x, y, z]$ içinde sabit olmayan bir form ya da $f$, $k[x, y]$ içinde sabit olmayan bir polinom olsun ve katlı çarpanı olmasın. $C$, $V(F)$ ya da $V(f)$ varyetesi ve $p$, $C$'nin pürüzsüz bir noktası olsun. O zaman $\mathcal{O}_{C, p}$ yerel halkası bir ayrık değerleme halkasıdır. $p$'den geçen, teğet doğru dışındaki her doğrunun denklemi bir yerel üreteçtir.
:::

Bir form için $p$'yi içeren bir afin parça kullanırız. $k$'nin karakteristiği keyfîdir.

::: proof
$p$'yi bir afin parçanın orijinine taşıyın ve $f$ oradaki denklem olsun. $f$'nin katlı çarpanı yoktur ve $p$'den yalnızca bir bileşen geçer (@prop:tspc-one-component). @prop:pcrv-local-ring gereğince, $R = k[x, y]_{(x, y)}$ olmak üzere, $\mathcal{O}_{C, p} = R/(f)$'dir. $R$ halkası, boyutu $2$ olan düzenli bir halkadır (@prop:rlr-polynomial-local). $\mathfrak{n} = (x, y)R$ onun maksimal ideali olsun. @prop:pcrv-simple gereğince $f$'nin en düşük dereceli $f_1$ kısmının derecesi $1$'dir. $f$'nin $\mathfrak{n}/\mathfrak{n}^2 = kx \oplus ky$ içindeki sınıfı $f_1 \ne 0$'dır, dolayısıyla $f \notin \mathfrak{n}^2$'dir. @cor:rlr-hypersurface gereğince $R/(f)$ halkası düzenlidir. Boyutu $1$'dir (@prop:hsam-plane-curve). Demek ki @prop:rlr-dimension-one gereğince bir ayrık değerleme halkasıdır.

$\ell = \alpha x + \beta y$, $f_1 = 0$ teğeti olmayan bir doğrunun denklemi olsun. O zaman $\ell$ ve $f_1$, $\mathfrak{n}/\mathfrak{n}^2$'nin bir tabanını oluşturur. Nakayama lemması gereğince (@thm:jrad-nakayama) $\ell$ ve $f$, $\mathfrak{n}$'yi üretir. Demek ki $\ell$'nin sınıfı $R/(f)$'nin $\mathfrak{m}_p$ maksimal idealini üretir. @lem:dede-powers ve @def:dede-uniformizer gereğince, bir ayrık değerleme halkasının maksimal idealinin bir üretecinin değeri $1$'dir.
:::

$\operatorname{ord}_p$, $\mathcal{O}_{C, p}$'nin değerlemesi olsun ve $\operatorname{ord}_p(0) = \infty$ koyun. $t$ bir yerel üreteçse $\operatorname{ord}_p(g) = n$, $u(p) \ne 0$ olmak üzere $g = ut^n$ demektir. $\operatorname{ord}_p(g)$'ye $g$'nin $p$'deki *mertebesi* deriz. Bir çarpımda mertebeler toplanır. Bir form $C$ üzerinde bir fonksiyon değildir, ama onun da bir mertebesi vardır.

::: definition def:pcrv-order (Bir formun mertebesi) {lean="none: Mathlib has no local ring of a plane curve at a smooth point as a discrete valuation ring, so the order of a form has no statement there"}
$F$, katlı çarpanı olmayan bir eğri ve $p$, $C = V(F)$'nin pürüzsüz bir noktası olsun. $G \in k[x, y, z]$, $0$ ya da derecesi $e$ olan bir form olsun. $G$'nin $p$'deki *mertebesi*, $L$ doğrusal formu $L(p) \ne 0$ sağlamak üzere, $\operatorname{ord}_p(G) = \operatorname{ord}_p(G/L^e)$'dir.
:::

$L$'nin seçimi önemli değildir. Başka bir $L'$ seçimi için $(L/L')^e$ oranı $\mathcal{O}_{C, p}$'nin bir tersinir elemanıdır, dolayısıyla mertebesi $0$'dır.

Mertebe sonsuz olabilir. $F_1$, $F$'nin $p$'den geçen bileşeni olsun. @prop:pcrv-simple gereğince yalnızca bir tane vardır. O zaman ancak ve ancak $F_1$, $G$'yi bölüyorsa $\operatorname{ord}_p(G) = \infty$ olur. Bunu görmek için $f$'nin öteki indirgenemez çarpanlarının $R$'nin tersinir elemanları olduğuna dikkat edin. Demek ki $F_1$'in indirgenemez $f_1$ polinomuyla $R/(f) = R/(f_1)$'dir ve $g$ bu halkada ancak ve ancak $f_1$, $g$'yi bölüyorsa $0$'dır.

::: example ex:pcrv-order-infinity (Sonsuzdaki bir nokta)
$\operatorname{char} k \ne 2$ ve $F = y^2z - x^3 + xz^2$, yani $y^2 = x^3 - x$'in eğrisi olsun. $z = 0$ olan biricik noktası $p = [0 : 1 : 0]$'dır. $y = 1$ afin parçasında denklem $z = x^3 - xz^2$'dir. Doğrusal kısım $z$'dir, dolayısıyla $p$, teğeti $z = 0$ olan pürüzsüz bir noktadır ve $x$ bir yerel üreteçtir. $z(1 + xz) = x^3$'ten $\operatorname{ord}_p(z) = 3$ elde ederiz.
:::

## Bir noktadan geçen doğrular

Her noktada, tekil bir noktada da, denklemi bir doğruya kısıtlayabiliriz.

::: proposition prop:pcrv-lines (Bir noktadan geçen doğrular) {lean="none: Mathlib has no restriction of a form to a line of P^2 with the order of its zero, so the comparison with the multiplicity has no statement there"}
$F$, derecesi $d$ olan bir eğri, $p \in \mathbb{P}^2$ ve $L$, $p$'den geçen bir doğru olsun. $L$, $F$'nin bir bileşeni değilse $r$, $F|_L$ formunun $p$'deki sıfırının mertebesi olsun, $F(p) \neq 0$ ise $r = 0$ olsun.

1. $L$, $F$'nin bir bileşeni değilse $m_p(F) \le r \le d$'dir. Ancak ve ancak $L$, $F$'nin $p$'deki bir teğet doğrusu değilse $r = m_p(F)$ olur.
2. $L$, $F$'nin bir bileşeniyse $L$, her noktasında $F$'nin bir teğet doğrusudur.
3. $q \ne p$, $L$'nin ikinci bir noktasıysa ve $m_p(F) + m_q(F) > d$ ise $L$, $F$'nin bir bileşenidir.
4. $p$, $F$'nin pürüzsüz bir noktasıysa, $F$'nin katlı çarpanı yoksa ve $L$ bir bileşen değilse $r = \operatorname{ord}_p(L)$, yani $L$ doğrusal formunun $V(F)$ üzerindeki mertebesidir.
:::

::: proof
$p$'yi bir afin parçanın orijinine koyun ve $L$, $(t\alpha, t\beta)$ noktalarından oluşsun. $m = m_p(F)$ ile kısıtlama şudur:
$$ f(t\alpha, t\beta) = t^m f_m(\alpha, \beta) + t^{m + 1} f_{m + 1}(\alpha, \beta) + \cdots . $$
Demek ki $t = 0$'daki mertebesi en az $m$'dir ve ancak ve ancak $f_m(\alpha, \beta) \ne 0$ ise, yani $L$ bir teğet doğru değilse, $m$'dir. İki değişkenli, derecesi $d$ olan, sıfırdan farklı bir formun bir sıfırının mertebesi en çok $d$'dir. Bu, 1'i ispatlar. $L$ bir bileşense bütün $f_j(\alpha, \beta)$'lar, özel olarak $f_m(\alpha, \beta)$, $0$'dır. Bu, 2'yi ispatlar. 3'te, $L$ bir bileşen olmasaydı, derecesi $d$ olan $F|_L$ formunun, mertebeleri toplamı $d$'den büyük olan sıfırları olurdu.

4 için $\ell$, $L$'nin orijindeki denklemi olsun. $R/(f, \ell)$ halkası, $R/(\ell) \cong k[t]_{(t)}$'nin $f(t\alpha, t\beta)$ sınıfına göre bölüm halkasıdır, dolayısıyla $k$ üzerindeki boyutu $r$'dir. Aynı zamanda $R/(f)$ değerleme halkasının $\ell = u\pi^n$'ye göre bölüm halkasıdır; burada $n = \operatorname{ord}_p(\ell)$, $u$ bir tersinir eleman ve $\pi$ bir yerel üreteçtir. Her $\mathfrak{m}_p^i/\mathfrak{m}_p^{i + 1}$ bölüm uzayının boyutu $1$ olduğundan bu halkanın boyutu $n$'dir. Demek ki $r = n$'dir.
:::

Demek ki $m_p(F)$, $p$'den geçen bir doğrunun eğriyle kesişmesindeki en küçük mertebedir (@fig:pcrv-line-order).

::: figure fig:pcrv-line-order {fig=g7-pcrv-line-order width=0.62}
$y^2 = x^3$'ün sivri noktasından geçen doğrular. $c \neq 0$ olan bir $y = cx$ doğrusunun sivri noktada mertebesi $2$ olan bir sıfırı vardır ve bu doğru eğriyi $(c^2, c^3)$'te bir kez daha keser. $y = 0$ teğetinin mertebesi $3$ olan bir sıfırı vardır ve başka noktası yoktur.
:::

Dördüncü madde aynı sayıyı bir kez doğru üzerinde, bir kez de eğri üzerinde sayar. Bölüm 7, ortak bileşeni olmayan herhangi iki eğriye böyle bir sayı bağlar.

::: check chk:pcrv-order
1. $C$, $y = x^2$ parabolü ve $p$ orijin olsun. $x$, $y$, $y - x$ ve $y^3 - x^5$'in $p$'deki mertebelerini bulun.
2. Bir $F$ eğrisinin derecesi $4$'tür ve iki üç katlı noktası vardır. $F$'nin bir bileşeninin bir doğru olduğunu gösterin.
3. @thm:pcrv-dvr teoreminin ispatı $y^2 = x^3$'ün orijindeki sivri noktası için nerede bozulur?
:::
