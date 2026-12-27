---
title: "Mükemmel halkalar"
source: content/T5-local-fields/09-witt-vectors/05-lwit-perfect.md
source_hash: "ee23c49c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karakteristiği $p$ olan bir $A$ halkasına, $a \mapsto a^p$ Frobenius dönüşümü $A$ üzerinde birebir örten ise *mükemmel* denir. O zaman her $a \in A$'nın $A$'da tam olarak bir $p^n$-inci kökü vardır ve bu, $a^{1/p^n}$ ile yazılır. Karakteristiği $p$ olan mükemmel cisimler bu anlamda mükemmeldir. $\mathbb{F}_p$ üzerinde $t$, $t^{1/p}$, $t^{1/p^2}, \ldots$'nin bütün polinomlarının halkası da öyledir. Böyle halkalar için $W(A)$ iyi bildiğimiz bir halkadır.

::: theorem thm:lwit-perfect (Mükemmel bir halkanın Witt vektörleri) {lean="none: Mathlib has the Witt vectors of a perfect field as a discrete valuation ring, but not the case of a perfect ring"}
$A$, karakteristiği $p$ olan mükemmel bir halka olsun.

1. $p$, $W(A)$'da bir sıfır bölen değildir.
2. Bütün $n \geq 0$ için $p^nW(A) = V^nW(A)$'dır. Demek ki $n \geq 1$ için $W(A)/p^nW(A) \cong W_n(A)$'dır ve $x \mapsto x_0$ ile $W(A)/pW(A) \cong A$'dır.
3. $W(A) \to \varprojlim W(A)/p^nW(A)$ dönüşümü birebir örtendir.
4. Her $x \in W(A)$ ve her $n \geq 1$ için şu geçerlidir:
$$ x \equiv \sum_{i = 0}^{n - 1} [x_i^{1/p^i}]\,p^i \pmod{p^nW(A)} . $$ {#eq:lwit-teichmuller-series}
:::

::: proof
@eq:lwit-times-p gereğince $px = 0$, bütün $i$'ler için $x_i^p = 0$ demektir ve o zaman $x_i = 0$'dır, çünkü Frobenius dönüşümü birebirdir. Bu, 1. maddedir. @prop:lwit-frobenius önermesinin 5. maddesi gereğince $p^nx = V^nF^n(x)$'tir. $F^n$ dönüşümü $W(A)$ üzerinde birebir örtendir, çünkü her bileşenin $p^n$-inci kuvvetini alır. Demek ki $p^nW(A) = V^nW(A)$'dır ve @eq:lwit-ideals 2. maddeyi verir. 2. madde gereğince 3. maddedeki limit, $W_n(A)$ halkalarının limitidir ve bu, $W(A)$'dır.

4\. madde için $b = x_i^{1/p^i}$ olsun. O zaman $V^i[x_i] = V^iF^i([b]) = p^i[b]$'dir ve @eq:lwit-expansion iddiayı verir.
:::

Limitte $x = \sum_{i \geq 0} [x_i^{1/p^i}]p^i$ olur. Bunlar @eq:lwit-coordinates eşitliğinin koordinatlarıdır. $W(A)$'nın üç özelliğine bir ad veriyoruz.

::: definition def:lwit-strict (Kesin p-halkası) {lean="none: this library has no strict p-rings yet"}
$p$, $B$'de bir sıfır bölen değilse, $B \to \varprojlim B/p^nB$ dönüşümü birebir örtense ve $B/pB$, karakteristiği $p$ olan mükemmel bir halkaysa $B$ halkasına bir **kesin p-halkası** (strict p-ring) denir.
:::

Demek ki $W(A)$, karakteristiği $p$ olan her mükemmel $A$ halkası için bir kesin $p$-halkasıdır. Başkalarının bulunmadığını ve dönüşümlerin yükseldiğini göstereceğiz. Daha sonra kullanmak üzere, hedef halka için daha genel bir filtrasyona izin veriyoruz.

::: theorem thm:lwit-universal (Dönüşümler Witt vektörlerine yükselir) {lean="none: Mathlib has no universal property of the Witt vectors of a perfect ring"}
$A$, karakteristiği $p$ olan mükemmel bir halka olsun. $B$ bir halka, $J$ de onun, $p \in J$ olan ve $B \to \varprojlim B/J^n$ dönüşümü birebir örten olan bir ideali olsun. $h: A \to B/J$ bir halka homomorfizması olsun.

1. Şu koşulu sağlayan tam olarak bir $H: W(A) \to B$ halka homomorfizması vardır: bütün $x \in W(A)$ için $H(x)$, $J$ modülünde $h(x_0)$ sınıfındadır.
2. Şu koşulu sağlayan tam olarak bir çarpımsal $\tau: A \to B$ dönüşümü vardır: bütün $a \in A$ için $\tau(a)$, $h(a)$ sınıfındadır. $\tau(a) = H([a])$'dır ve şu geçerlidir:
$$ H(x) \equiv \sum_{i = 0}^{n} \tau(x_i^{1/p^i})\,p^i \pmod{J^{n + 1}} \qquad \text{bütün değerler için: } n \geq 0 . $$ {#eq:lwit-lift}
3. $J = pB$ ise, $B$ bir kesin $p$-halkasıysa ve $h$ bir izomorfizmaysa $H$ bir izomorfizmadır.
:::

::: proof
Plan şudur. Önce $\tau$'yu Bölüm 4'teki gibi kuruyoruz. Sonra @eq:lwit-lift bağıntısının $J^{n + 1}$ modülünde bir homomorfizma tanımladığını gösteriyoruz, çünkü o, $n$-inci hayalet bileşenin bir değeridir. Limit $H$'dir.

*$\tau$ dönüşümü.* $a \in A$ olsun. Her $n$ için $h(a^{1/p^n})$ sınıfında bir $b_n \in B$ seçin. O zaman $J$ modülünde $b_{n + 1}^p \equiv b_n$'dir ve @lem:lwit-congruence gereğince $J^{n + 1}$ modülünde $b_{n + 1}^{p^{n + 1}} \equiv b_n^{p^n}$'dir. $B$, $B/J^n$'lerin limiti olduğundan, şunu sağlayan tam olarak bir $\tau(a) \in B$ vardır:
$$ \tau(a) \equiv b_n^{p^n} \pmod{J^{n + 1}} \qquad \text{bütün değerler için: } n \geq 0 . $$ {#eq:lwit-tau}
@lem:lwit-congruence gereğince bu, $b_n$'lerin seçimine bağlı değildir. $n = 0$ için $\tau(a)$'nın $h(a)$ sınıfında olduğunu görürüz. $a$ ve $a'$ için seçimlerin çarpımı $aa'$ için bir seçimdir, dolayısıyla $\tau$ çarpımsaldır. $\tau'$ bu özelliği taşıyan başka bir çarpımsal dönüşümse $\tau'(a) = \tau'(a^{1/p^n})^{p^n}$'dir ve $\tau'(a^{1/p^n})$ olanaklı bir $b_n$'dir. Demek ki $\tau' = \tau$'dur.

*$J^{n + 1}$ modülünde homomorfizma.* $w_n: W(B) \to B$ dönüşümü bir halka homomorfizmasıdır. $y \in W(B)$'nin $y_i$ bileşenlerini $J$'nin elemanları kadar değiştirirsek $y_i^{p^{n - i}}$, $J^{n - i + 1}$'in bir elemanı kadar, $p^iy_i^{p^{n - i}}$ ise $J^{n + 1}$'in bir elemanı kadar değişir. Demek ki $w_n(y)$'nin $B/J^{n + 1}$'deki sınıfı yalnızca $y$'nin $W(B/J)$'deki görüntüsüne bağlıdır. $W(B) \to W(B/J)$ dönüşümü örten bir homomorfizmadır. Buradan, $w_n$ bir $\omega_n: W(B/J) \to B/J^{n + 1}$ halka homomorfizması verir. Şöyle olsun:
$$ H_n = \omega_n \circ W(h) \circ F^{-n} : \; W(A) \to W(A) \to W(B/J) \to B/J^{n + 1} . $$
Bu bir halka homomorfizmasıdır. $F^{-n}(x)$ vektörünün bileşenleri $x_i^{1/p^n}$'dir ve $\tau(x_i^{1/p^n})$, $h(x_i^{1/p^n})$'nin $B$'ye bir yükseltmesidir. Demek ki $H_n(x)$ şunun sınıfıdır:
$$ \sum_{i = 0}^{n} p^i\,\tau(x_i^{1/p^n})^{p^{n - i}} = \sum_{i = 0}^{n} p^i\,\tau(x_i^{1/p^i}) . $$

*Limit.* $i = n$ olan terim $J^n$'dedir. Demek ki $H_n(x)$ ve $H_{n - 1}(x)$'in $B/J^n$'deki görüntüleri aynıdır. Bu yüzden $H_n$'ler, @eq:lwit-lift özelliğini taşıyan bir $H: W(A) \to \varprojlim B/J^n = B$ halka homomorfizması tanımlar. $n = 0$ için $H(x)$'in $h(x_0)$ sınıfında olduğunu, $x = [a]$ için ise $H([a]) = \tau(a)$ olduğunu elde ederiz.

*Biriciklik.* $H'$, 1. maddedeki gibi bir homomorfizma olsun. $a \mapsto H'([a])$ dönüşümü çarpımsaldır ve $h$'yi yükseltir, dolayısıyla $\tau$'dur. @eq:lwit-teichmuller-series gereğince bütün $n$'ler için $p^{n + 1}B \subseteq J^{n + 1}$ modülünde $H'(x) \equiv \sum_{i \leq n} \tau(x_i^{1/p^i})p^i$'dir. Demek ki $H' = H$'dir.

*Madde 3.* $x \neq 0$ olsun. @thm:lwit-perfect teoreminin 2. maddesi gereğince $y_0 \neq 0$ ile $x = p^my$'dir. O zaman $H(y) \notin pB$'dir, çünkü $h(y_0) \neq 0$'dır. Özel olarak $H(y) \neq 0$'dır ve $p$, $B$'de bir sıfır bölen olmadığından $H(x) = p^mH(y) \neq 0$'dır. Demek ki $H$ birebirdir. $b \in B$ olsun. $h$ örten olduğundan $b - H(x^{(0)}) = pb_1$ olan bir $x^{(0)} \in W(A)$, sonra $b_1 - H(x^{(1)}) = pb_2$ olan bir $x^{(1)}$ vardır ve bu böyle devam eder. @thm:lwit-perfect teoreminin 3. maddesi gereğince, öyle bir $x \in W(A)$ vardır ki bütün $n$'ler için $p^{n + 1}$ modülünde $x \equiv \sum_{i \leq n} p^ix^{(i)}$'dir. O zaman bütün $n$'ler için $p^{n + 1}B$ modülünde $H(x) \equiv b$'dir ve $H(x) = b$'dir.
:::

Teoremin iki kullanımı vardır. $A'$ mükemmel bir halka olmak üzere $B = W(A')$ için, her $A \to A'$ homomorfizmasının tam olarak bir $W(A) \to W(A')$ yükseltmesi olduğunu ve bunun $W(h)$ olduğunu söyler. @fig:lwit-perfect kareyi gösterir. Bir kesin $p$-halkası olan $B$ için $B \cong W(B/pB)$ olduğunu söyler. Özel olarak $W(A)$, kalan sınıfı halkası $A$ olan biricik kesin $p$-halkasıdır; bu, $A$ üzerinde birim dönüşümü veren tam olarak bir izomorfizma farkıyladır.

::: figure fig:lwit-perfect {fig=t5-lwit-perfect width=0.8}
Karakteristiği $p$ olan mükemmel halkaların bir $h$ homomorfizması ve onun $H = W(h)$ yükseltmesi. Düşey dönüşümler $p$ modülünde indirgemelerdir, $x \mapsto x_0$. Kesikli ok, kareyi değişmeli yapan biricik halka homomorfizmasıdır.
:::

::: corollary cor:lwit-unramified (Sonlu cisimler) {lean="none: this library has only the prime field, not the other finite fields"}
1. $W(\mathbb{F}_p) \cong \mathbb{Z}_p$ ve $W_n(\mathbb{F}_p) \cong \mathbb{Z}/p^n$'dir.
2. $q = p^f$ olsun ve $K_f$, $\mathbb{Q}_p$'nin derecesi $f$ olan dallanmamış genişlemesi olsun. O zaman $W(\mathbb{F}_q) \cong \mathcal{O}_{K_f}$'dir. İzomorfizma $[a]$'yı $a$'nın Teichmüller temsilcisine, $F$'yi ise @cor:lunr-each-degree sonucundaki, $\operatorname{Gal}(K_f/\mathbb{Q}_p)$'nin $\varphi$ üretecine götürür.
:::

::: proof
$\mathcal{O}_{K_f}$ halkası tamdır, $p$ bir yerel üreteçtir ve sıfır değildir ve $\mathbb{F}_q$ kalan sınıfı cismi mükemmeldir. Demek ki bu bir kesin $p$-halkasıdır ve teoremin 3. maddesi $W(\mathbb{F}_q) \cong \mathcal{O}_{K_f}$ verir. @thm:lcdv-teichmuller teoremindeki biriciklik gereğince $\tau$ dönüşümü $a \mapsto [a]$'dır. $F$ de $\varphi$ de $\mathbb{F}_q$'nun $a \mapsto a^p$ dönüşümünü yükseltir, dolayısıyla 1. madde gereğince aynıdırlar. $f = 1$ için bu, birinci ifadedir ve $p^n$ modülünde indirgiyoruz.
:::

::: example ex:lwit-components-of-two (Bileşenler ve basamaklar)
@ex:lcdv-digits-of-two gereğince $2 \in \mathbb{Z}_5$ sayısının Teichmüller basamakları $2, 4, 3, 0, \ldots$'dır. $\mathbb{F}_5$'te $a^{1/5^i} = a$'dır. Demek ki $W(\mathbb{F}_5)$'te $2 = (2, 4, 3, 0, \ldots)$'dır.

$\mathbb{F}_4$ üzerinde basamaklar ve bileşenler farklıdır. @ex:lwit-first-carries gereğince $1 + \omega \in \mathbb{Z}_2[\omega]$ elemanının basamakları $a_0 = \omega^2$ ve $a_1 = \omega^2$'dir. Bileşenleri $x_0 = \omega^2$ ve $x_1 = a_1^2 = \omega$'dır. $S_1$ polinomu aynısını verir: $(1, 0) + (\omega, 0)$ için değeri $-1 \cdot \omega = \omega$'dır.
:::

::: corollary cor:lwit-dvr (Mükemmel cisimler) {lean="none: this library has not stated the completeness, the residue field and the uniqueness yet"}
$k$, karakteristiği $p$ olan mükemmel bir cisim olsun. O zaman $W(k)$, karakteristiği $0$, yerel üreteci $p$ ve kalan sınıfı cismi $k$ olan bir tam [[discrete-valuation-ring|ayrık değerleme halkasıdır]]. Böyle olan başka her $B$ halkası, $k$ üzerinde birim dönüşümü veren tam olarak bir izomorfizmayla $W(k)$'ye izomorftur.
:::

::: proof
$x_0 \neq 0$ olan bir $x \in W(k)$ alalım. $y_0 = x_0^{-1}$ olan bir $y$ vardır ve o zaman bir $z$ için $xy = 1 - pz$'dir. $\sum p^iz^i$ serisi @thm:lwit-perfect teoreminin 3. maddesi gereğince yakınsar ve $1 - pz$'nin tersidir. Demek ki $x$ bir birimdir. Sıfırdan farklı her eleman, böyle bir $x$ ile $p^mx$'tir. Bu yüzden $W(k)$, sıfırdan farklı her elemanın bir birim ile $p$'nin bir kuvvetinin çarpımı olduğu bir tamlık bölgesidir ve $p$ bir birim değildir. Bu bir ayrık değerleme halkasıdır ve tamdır. $p$ bir sıfır bölen olmadığından karakteristik $0$'dır. Böyle bir $B$ halkası, $B/pB = k$ olan bir kesin $p$-halkasıdır ve @thm:lwit-universal uygulanır.
:::

::: pitfall pit:lwit-nonperfect (“Mükemmel”i unutmayın)
$k = \mathbb{F}_p(s)$ olsun. $V([s])$ elemanı $pW(k)$'de değildir, çünkü @eq:lwit-times-p gereğince $pW(k)$'nin bir elemanının $x_1$ bileşeni bir $p$-inci kuvvettir. Demek ki $W(k)/pW(k)$, $k$ değildir ve $p$, $W(k) \to k$'nin çekirdeği olan $VW(k)$'yi üretmez. $W(k)$ halkası bir ayrık değerleme halkası değildir. Noether halkası bile değildir (@exr:lwit-not-noetherian). Yerel üreteci $p$ ve kalan sınıfı cismi $k$ olan bir tam ayrık değerleme halkası vardır [@cohen1946], ama bu, $W(k)$ değildir.
:::

::: check chk:lwit-perfect
1. Şu halkalardan hangileri mükemmeldir: $\mathbb{F}_9$, $\mathbb{F}_p[t]$, $\mathbb{F}_p \times \mathbb{F}_p$, $\mathbb{F}_p[t]/(t^2)$?
2. $W(\mathbb{F}_p \times \mathbb{F}_p)$'yi betimleyin.
3. Kaç tane $W(\mathbb{F}_4) \to W(\mathbb{F}_{16})$ halka homomorfizması vardır?
:::
