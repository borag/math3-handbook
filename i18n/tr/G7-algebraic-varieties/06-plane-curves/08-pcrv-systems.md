---
title: "Noktaları önceden verilen eğriler"
source: content/G7-algebraic-varieties/06-plane-curves/08-pcrv-systems.md
source_hash: "36fae99f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Koşulları saymak

Hiçbir dördü bir doğru üzerinde olmayan beş noktadan tek bir konik geçer (@prop:pvar-five-points). Her nokta altı katsayı için bir doğrusal denklem verir. Çift katlı bir nokta daha çok denklem verir, çünkü birinci türevler de sıfır olmalıdır.

$S_d$, $x, y, z$'nin derecesi $d$ olan formlarının, $0$ ile birlikte, uzayı olsun. @eq:pcrv-dimension gereğince boyutu $\frac{1}{2}(d + 1)(d + 2)$'dir. Derecesi $d$ olan eğriler $\mathbb{P}(S_d)$ projektif uzayının noktalarıdır.

::: definition def:pcrv-system (Doğrusal sistemler)
$W \subseteq S_d$, $W \ne 0$ olan bir doğrusal alt uzay olsun. $W$'nin sıfırdan farklı elemanlarının verdiği eğrilerin kümesine, derecesi $d$ olan bir **düzlem eğrilerinin doğrusal sistemi** (linear system of plane curves) denir. *Boyutu* $\dim W - 1$'dir. Boyutu $1$ olan bir doğrusal sistem bir *eğri demetidir*. *Taban noktası*, sistemin bütün eğrilerinin üzerinde olan bir noktadır.
:::

::: lean def:pcrv-system
:::

Bir eğri demeti, $F$ ve $G$ onun iki farklı eğrisi olmak üzere, $[s : t] \in \mathbb{P}^1$ olan $sF + tG$ eğrilerinden oluşur. Taban noktaları $F$ ve $G$'nin ortak noktalarıdır. Başka herhangi bir $p$ noktasından eğri demetinin tek bir eğrisi geçer, çünkü $sF(p) + tG(p) = 0$'ın tek bir $[s : t]$ çözümü vardır.

::: proposition prop:pcrv-conditions (Katlı noktalardan gelen koşullar) {lean="none: Mathlib has the homogeneous components of polynomials, but not the count of the linear conditions that a multiple point puts on forms of degree d"}
$p_1, \dots, p_r$, $\mathbb{P}^2$'nin farklı noktaları, $m_1, \dots, m_r \ge 0$ ve $d \ge 1$ tam sayılar olsun. $W \subseteq S_d$, $0$'dan ve bütün $i$'ler için $m_{p_i}(F) \ge m_i$ olan bütün $F$ formlarından oluşsun.

1. $W$, $S_d$'nin bir doğrusal alt uzayıdır ve koboyutu en çok $\sum_i \frac{1}{2}m_i(m_i + 1)$'dir.
2. Tek bir nokta varsa ve $m_1 \le d + 1$ ise koboyut tam $\frac{1}{2}m_1(m_1 + 1)$'dir.
:::

::: proof
Önce tek bir $p$ noktası alın ve $m = m_1$ koyun. Bir koordinat değişikliği $S_d$'nin doğrusal bir izomorfizmasını verdiğinden, @prop:pcrv-invariant gereğince $p = [0 : 0 : 1]$ olan koordinatlar seçebiliriz. Şunu yazın:
$$ F = \sum_{i + j \le d} c_{ij}\,x^iy^jz^{d - i - j} . $$
O zaman $m_p(F) \ge m$, bütün $i + j < m$ için $c_{ij} = 0$ demektir. Bunlar farklı katsayılar için doğrusal denklemlerdir. $i + j = l$ olan $l + 1$ çift vardır. $m \le d + 1$ ise bu çiftlerin hepsi $F$'nin katsayılarına aittir, dolayısıyla koboyut şudur:
$$ 1 + 2 + \cdots + m = \tfrac{1}{2}m(m + 1) . $$
$m > d + 1$ ise geriye yalnızca $F = 0$ kalır. Koboyutu $\frac{1}{2}(d + 1)(d + 2)$'dir ve bu, $\frac{1}{2}m(m + 1)$'den küçüktür.

Birden çok nokta için $W$, tek tek noktalara ait uzayların kesişimidir. Bir kesişimin koboyutu en çok koboyutların toplamıdır.
:::

Demek ki $\frac{1}{2}(d + 1)(d + 2) > \sum_i \frac{1}{2}m_i(m_i + 1)$ olduğu anda $W \ne 0$'dır.

::: pitfall pit:pcrv-dependent (Koşullar birbirine bağlı olabilir)
Birden çok nokta için eşitsizlik kesin olabilir. $p \ne q$ olan iki noktada çift katlı noktaları olan konikleri alın. Sayım $6$ koşul verir ve $\dim S_2 = 6$'dır. Ama $L$, $p$ ve $q$'dan geçen doğru olmak üzere, $L^2$ böyle bir koniktir. Başkası yoktur: @prop:pcrv-lines gereğince $L$ bir bileşendir ve kalan doğru da iki noktadan geçer. Demek ki koboyut $5$'tir.
:::

::: example ex:pcrv-grid (Dokuz noktadan geçen kübikler)
$\operatorname{char} k \ne 2$ olsun ve $a, b \in \{-1, 0, 1\}$ olan dokuz $(a, b)$ noktasını alın. $S_3$ uzayının boyutu $10$'dur. Bu yüzden dokuz noktadan tek bir kübiğin geçmesini bekleriz. Ama $x^3 - xz^2$ ve $y^3 - yz^2$'nin ikisi de dokuz noktanın hepsinde sıfırdır ve orantılı değillerdir.

Bunların eğri demetinin dışında başkası yoktur. $f$'nin derecesi en çok $3$ olsun ve $f$ dokuz noktada sıfır olsun. $x^3$ ve $y^3$ terimleri kalmayacak biçimde $x^3 - x$ ve $y^3 - y$'nin katlarını çıkarın. Sabit tutulan $b \in \{-1, 0, 1\}$ için $f(x, b)$ polinomunun derecesi en çok $2$'dir ve üç sıfırı vardır, dolayısıyla $0$'dır. Demek ki $x$'in bir polinomu olarak görülen $f$'nin her katsayısı, $y$'nin derecesi en çok $2$ olan ve üç sıfırı bulunan bir polinomudur. Bu nedenle $f = 0$'dır. Dokuz nokta yalnızca $8$ koşul verir.
:::

@fig:pcrv-pencil bu kübiklerden bazılarını gösterir.

::: figure fig:pcrv-pencil {fig=g7-pcrv-pencil width=0.62}
$s(x^3 - x) + t(y^3 - y)$ eğri demetinin altı eğrisi; $st < 0$ için kesikli çizilmiştir. Hepsi ızgaranın dokuz noktasından geçer.
:::

Bölüm 7'de daha fazlasını gösteririz: bu noktaların sekizinden geçen her kübik dokuzuncudan da geçer.

## Katlılığı dereceden bir eksik olan bir nokta

Derecesi $d \ge 2$ olan indirgenemez bir eğrinin katlılığı $d$ olan noktası yoktur, çünkü iki değişkenli, derecesi $d$ olan bir form doğruların bir çarpımıdır. $d - 1$ katlılığı mümkündür: $d = 3$ için @thm:pcrv-cubics teoreminin tekil kübiklerini elde ederiz.

::: proposition prop:pcrv-monoid (Katlılığı dereceden bir eksik olan bir nokta) {lean="none: Mathlib has no rational curves in P^2 and no lines through a point of multiplicity d - 1 as a parametrization"}
$F$, derecesi $d \ge 2$ olan ve katlılığı $d - 1$ olan bir $p$ noktası bulunan indirgenemez bir eğri olsun. O zaman $V(F)$ rasyonel bir eğridir.
:::

::: proof
$p$'yi $[0 : 0 : 1]$'e koyun. O zaman, $A$'nın derecesi $d - 1$ ve $B$'nin derecesi $d$ olan formlarla $F = z\,A(x, y) + B(x, y)$'dir. $F$ indirgenemez, $d \ge 2$ ve $m_p(F) = d - 1$ olduğundan ikisi de sıfırdan farklıdır. Ortak çarpanları yoktur. Şimdi $[s : t] \in \mathbb{P}^1$ olsun. $p$'den $(s, t)$ yönünde geçen doğru, $p$'den ve $[s : t : c]$ noktalarından oluşur. Böyle bir nokta ancak ve ancak $c\,A(s, t) + B(s, t) = 0$ ise $F$ üzerindedir. $A(s, t) \ne 0$ ise tek bir $c$ çözümü vardır. Bu yüzden şunu tanımlarız:
$$ \varphi : \mathbb{P}^1 \to V(F) , \qquad \varphi([s : t]) = [\,sA(s, t) : tA(s, t) : -B(s, t)\,] . $$ {#eq:pcrv-monoid}
Üç formun derecesi aynıdır: $d$. $A$ ve $B$'nin ortak sıfırı olmadığından üç formun da ortak sıfırı yoktur. Demek ki $\varphi$ bir morfizmadır ve görüntüsü $V(F)$'nin içindedir, çünkü
$$ F(sA, tA, -B) = -B \cdot A(sA, tA) + B(sA, tA) = -BA^{d - 1}A + A^dB = 0 . $$
$V(F)$'den $\mathbb{P}^1$'e giden $[x : y : z] \mapsto [x : y]$ rasyonel dönüşümü, $A \ne 0$ ve $(x, y) \ne (0, 0)$ olan yerde bir terstir. Demek ki $V(F)$ ile $\mathbb{P}^1$ birasyoneldir.
:::

Demek ki $p$'den geçen doğrular eğriyi parametrize eder (@fig:pcrv-monoid).

::: figure fig:pcrv-monoid {fig=g7-pcrv-monoid width=0.6}
Üç katlı noktasıyla $x^4 + y^4 = xy(x + y)$ kuartiği. Bu noktadan geçen her doğru eğriyi en çok bir noktada daha keser.
:::

::: example ex:pcrv-monoid (Üç katlı noktası olan bir kuartik)
$\operatorname{char} k \ne 2$ olsun. @fig:pcrv-monoid içindeki kuartik, $A = -xy(x + y)$ ve $B = x^4 + y^4$ ile $zA + B$'dir. $B$, $(1, 0)$, $(0, 1)$ ve $(1, -1)$'de $0$ olmadığından $A$ ve $B$ formlarının ortak çarpanı yoktur. Demek ki kuartik indirgenemezdir. Afin koordinatlarda $y = tx$ doğrusu şunu verir:
$$ x = \frac{t(1 + t)}{1 + t^4} , \qquad y = \frac{t^2(1 + t)}{1 + t^4} . $$
Üç katlı noktadaki üç teğet, $t = 0$ ve $t = -1$ doğruları ile $x = 0$ doğrusudur. $t^4 = -1$ için nokta sonsuzdadır ve gerçek değildir.
:::

Demek ki bütün indirgenemez tekil kübikler rasyoneldir. Buna karşılık @prop:mrat-cubic-not-rational önermesindeki pürüzsüz kübik rasyonel değildir.

::: check chk:pcrv-systems
1. Verilen bir $p$ noktasında üç katlı noktası olan kaç kuintiğimiz vardır? Doğrusal sistemin boyutunu verin.
2. Ortak bileşeni olmayan iki konik bir konik demeti tanımlar. Bu konik demetinin bütün eğrileri tekil olabilir mi? $\operatorname{char} k \ne 2$ için $x^2$ ve $y^2$'yi deneyin.
3. $y^2z = x^3$'ün bir parametrizasyonunu bulmak için @eq:pcrv-monoid dönüşümünü kullanın.
:::
