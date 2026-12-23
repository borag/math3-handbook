---
title: "Gerçek doğrular ve özel yüzeyler"
source: content/G7-algebraic-varieties/11-cubic-surfaces/08-cubs-real.md
source_hash: "4f032f5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Gerçek sayılar üzerinde yüzeyler

$F$, $\mathbb{C}$ üzerinde pürüzsüz olan, gerçek katsayılı, $3$ dereceli bir form olsun. Yüzeyin $27$ karmaşık doğrusu vardır. Bunların kaçının gerçek denklemleri vardır?

::: theorem thm:cubs-real (Gerçek doğrular) {lean="none: Mathlib has no real lines on real cubic surfaces with the topology of the space of these surfaces, so this count has no statement there"}
Gerçek katsayılı pürüzsüz bir kübik yüzeyin $27$, $15$, $7$ ya da $3$ gerçek doğrusu vardır. Dört sayının her biri ortaya çıkar.
:::

Segre bu yüzeyleri ayrıntılı olarak inceledi [@segre1942]. @exr:cubs-real-lines, başka sayı olmadığının bir ispatını verir. Burada dört sayının ortaya çıktığını gösterelim. Kübikler için genel konumda öyle altı nokta alın ki bunların $r$ çiftinin noktaları karmaşık eşlenik almayla yer değiştirsin, öteki $6 - 2r$ nokta ise gerçek olsun. Böyle noktalar vardır, çünkü genel konum koşulları yalnızca $0$'dan farklı sonlu sayıda polinomun sıfırlarını dışarıda bırakır. Bunlardan geçen kübiklerin $W$ uzayının gerçek katsayılı bir tabanı vardır. Demek ki yüzeyin gerçek bir denklemi vardır. Eşlenik alma, Schläfli'nin gösterimi üzerinde altı noktanın permütasyonu gibi etki eder. Gerçek doğrular, $6 - 2r$ tane $a_i$ doğrusu, bir o kadar $b_i$ ve iki noktası da gerçek olan ya da noktaları yer değiştiren bir çift olan $c_{ij}$'lerdir. Bunların toplamı şudur:
$$ 2(6 - 2r) + \binom{6 - 2r}{2} + r = 27, \ 15, \ 7, \ 3 \qquad \text{şu değerler için: } r = 0, 1, 2, 3 . $$ {#eq:cubs-real-count}

::: example ex:cubs-real-family (Dört sayı için tek bir aile)
$\alpha, \gamma \ne 0$ gerçek sayıları için şu yüzeyi ele alın:
$$ \alpha(x^3 + y^3) + \gamma(z^3 + w^3) = (x + y + z + w)^3 . $$ {#eq:cubs-real-family}
$x + y = z + w = 0$ doğrusunu içerir. Bir program öteki doğruları @sec:cubs-planes kısmındaki beş düzlemle bulur. $(\alpha, \gamma) = (1, 1)$, $(\frac{1}{2}, 3)$, $(2, 5)$, $(5, 5)$ ikilileri $27$, $15$, $7$ ve $3$ gerçek doğru verir (@fig:cubs-real).
:::

::: figure fig:cubs-real {fig=g7-cubs-real width=0.85}
@eq:cubs-real-family ailesinin dört gerçek kübik yüzeyi, bütün gerçek doğrularıyla birlikte: $27$, $15$, $7$ ve $3$. Yalnızca bir yuvarın içindeki kısım çizilmiştir.
:::

## Clebsch yüzeyi

$(\alpha, \gamma) = (1, 1)$ olan yüzeyin beş koordinatla daha simetrik bir biçimi vardır.

::: definition def:cubs-clebsch (Clebsch köşegen yüzeyi)
$\operatorname{char} k \ne 3, 5$ olsun. **Clebsch köşegen yüzeyi** (Clebsch diagonal surface), şu denklemleri sağlayan $[x_0 : \dots : x_4] \in \mathbb{P}^4$ noktalarının kümesidir:
$$ x_0 + x_1 + x_2 + x_3 + x_4 = 0 , \qquad x_0^3 + x_1^3 + x_2^3 + x_3^3 + x_4^3 = 0 . $$ {#eq:cubs-clebsch}
:::

::: lean def:cubs-clebsch
:::

Birinci denklem bir $\mathbb{P}^3$ betimler, dolayısıyla bu bir kübik yüzeydir. Pürüzsüzdür: bir tekil noktada ikinci denklemin $3x_i^2$ türevlerinin hepsi eşittir, dolayısıyla ölçekledikten sonra $x_i = \pm 1$ olur. Beş işaretin toplamı $\pm 1$, $\pm 3$ ya da $\pm 5$'tir ve $k$ içinde $0$ değildir. Karakteristik $5$'te $[1 : 1 : 1 : 1 : 1]$ noktası tekildir, karakteristik $3$'te ise ikinci denklem birincinin küpüdür.

::: proposition prop:cubs-clebsch (Clebsch yüzeyinin doğruları) {lean="none: the 27 lines of the Clebsch surface need the solution of the equations of a line in the surface, a computation that Mathlib does not give as a short proof"}
$\rho \in k$ ve $\rho^2 + \rho = 1$ olsun. Clebsch köşegen yüzeyinin $27$ doğrusu şunlardır:

- $i, j, k, l, m$ bir sırada beş indis olmak üzere $x_i + x_j = x_k + x_l = x_m = 0$ olan $15$ doğru;
- bütün $i$'ler için $x_{i - 1} + x_{i + 1} = \rho x_i$ olan doğrudan ($5$ modülünde indislerle) koordinatların bir permütasyonuyla elde edilen $12$ doğru.

$\mathbb{R}$ üzerinde $27$ doğrunun hepsi gerçektir.
:::

::: proof
Birinci türden bir doğru üzerinde koordinatlar da küpleri de ikişer ikişer birbirini götürür. Böyle $5 \cdot 3 = 15$ doğru vardır. $\zeta \ne 1$, $1$'in bir beşinci kökü olsun. O zaman $\zeta + \zeta^{-1}$, $\rho^2 + \rho = 1$'in bir köküdür ve $\zeta$'yı bu kök $\rho$ olacak biçimde seçelim. $x_i = s\zeta^i + t\zeta^{-i}$ olan noktalar, $x_{i - 1} + x_{i + 1} = \rho x_i$ olan bir doğru oluşturur. $5$, $n$'yi bölmüyorsa $\sum_i \zeta^{ni} = 0$'dır. Birinci denklem için bu, $n = \pm 1$ için gerekir. $(s\zeta^i + t\zeta^{-i})^3$ küpleri yalnızca $\zeta^{\pm 3i}$ ve $\zeta^{\pm i}$ kuvvetlerini içerir, dolayısıyla ikinci denklem de sağlanır.

Bir permütasyon beş indisi bir çembere başka bir sırada yerleştirir. Dönme ve yansıma farkıyla böyle $5!/10 = 12$ çember vardır. Böyle bir doğru üzerinde hiçbir iki koordinat orantılı değildir, dolayısıyla doğru birinci türden değildir. Doğru çemberi belirler: $i$'nin komşuları, $x_j + x_k = \rho x_i$ olan biricik $j, k$ çiftidir. Öteki iki indis için toplam $-(1 + \rho)x_i$'dir ve $\operatorname{char} k \ne 5$ olduğundan $-(1 + \rho) \ne \rho$'dur. Yalnızca $j$, $i$'nin komşusu ise $x_j + x_k = \rho x_i$, $x_k$'yi öteki komşunun koordinatına eşit yapar, ama hiçbir iki koordinat orantılı değildir. Demek ki $15 + 12 = 27$ doğru vardır. $\rho = (-1 + \sqrt{5})/2$ kökü gerçektir.
:::

## Eckardt noktaları

::: proposition prop:cubs-eckardt (İki yüzeyin Eckardt noktaları) {lean="none: the Eckardt points of the Fermat and the Clebsch surfaces need all lines of these surfaces, a computation that Mathlib does not give as a short proof"}
$\operatorname{char} k \ne 2, 3$ ise Fermat yüzeyinin $18$, $\operatorname{char} k = 2$ ise $45$ Eckardt noktası vardır. $\operatorname{char} k \ne 2, 3, 5$ ise Clebsch köşegen yüzeyinin $10$ Eckardt noktası vardır: koordinatları bir sırada $1, -1, 0, 0, 0$ olan noktalar.
:::

::: proof
*Fermat.* Koordinatların permütasyonları ve koordinatların $1$'in küpkökleriyle çarpımları $27$ doğrunun hepsini birbirine bağlar (@exr:cubs-fermat-group). Demek ki @ex:cubs-fermat-planes örneğindeki $l$ doğrusuna bakmak yeter. @eq:cubs-fermat-conic gereğince artık konik $l$'yi $\lambda x^2 + \mu z^2 = 0$ olan yerde keser. Üç teğetli bir düzlemin üç doğrusu ancak ve ancak bu yalnız bir nokta ise aynı noktadan geçer. $\operatorname{char} k \ne 2$ ise bu yalnızca $\lambda = 0$ ve $\mu = 0$ için sağlanır. Demek ki $l$ iki Eckardt noktası içerir ve bunların sayısı $27 \cdot 2/3 = 18$'dir. Karakteristik $2$'de beş düzlemin her birinde yalnız bir noktadır. $l$'nin bu beş noktası birbirinden farklıdır ve sayı $27 \cdot 5/3 = 45$'tir.

*Clebsch.* $l$, $u = x_0 + x_1$ ve $v = x_2 + x_3$ olmak üzere $u = v = 0$ doğrusu olsun. O zaman $x_4 = -u - v$'dir ve küplerin toplamı şudur:
$$ u(u^2 - 3x_0x_1) + v(v^2 - 3x_2x_3) - (u + v)^3 . $$
$l$ üzerinde $x_1 = -x_0$ ve $x_3 = -x_2$'dir. Demek ki önceki gibi, $\mu u = \lambda v$ düzleminin artık koniği $l$'yi $\lambda x_0^2 + \mu x_2^2 = 0$ olan yerde keser. Demek ki $l$, biri $x_0 = 0$, öteki $x_2 = 0$ olan tam iki Eckardt noktası içerir. Bunlar listededir. Aynısı birinci türden $15$ doğrunun hepsi için geçerlidir.

Geriye her üç teğetli düzlemin birinci türden bir doğru içerdiğini görmek kalır. $l$'den geçen $u = 0$, $v = 0$ ve $x_4 = 0$ düzlemleri, $l$'nin yanında, birinci türden altı doğru içerir. Birinci türden öteki sekiz doğru $l$ ile kesişmez, çünkü bir ortak noktanın bütün koordinatları $0$ olurdu. Demek ki $l$'den geçen üç düzlem birinci türden üç doğru, iki düzlem ise yalnız bir doğru içerir. Bu, $15 \cdot 3/3 + 15 \cdot 2 = 45$ düzlem verir. @prop:cubs-numbers gereğince bunlar hepsidir.
:::

## Tekil bir yüzey

::: example ex:cubs-cayley (Cayley yüzeyi)
Herhangi bir karakteristikte şu yüzeyi ele alın:
$$ xyz + xyw + xzw + yzw = 0 $$ {#eq:cubs-cayley}
Bir tekil noktada dört türev, $yz + yw + zw$ ve benzerleri, $0$'dır. Hiçbir koordinat $0$ değilse $e$, dört $1/x$, $1/y$, $1/z$, $1/w$ sayısının toplamı olsun. Denklem $e = 0$ olduğunu, birinci türev $e - 1/x = 0$ olduğunu söyler. Bu bir çelişkidir. $x = 0$ ise öteki üç türev $zw = yw = yz = 0$ verir, dolayısıyla iki koordinat daha $0$'dır. Demek ki tekil noktalar dört koordinat noktasıdır. $[0 : 0 : 0 : 1]$'in yakınında denklem $xy + xz + yz + xyz = 0$'dır ve @lem:cubs-conic gereğince kuadratik kısmı bir çarpım değildir. Demek ki yüzey orada pürüzsüz bir konik üzerindeki bir koniye benzer. Noktaların ikisinden geçen altı doğru yüzeyin üzerindedir; $x + y = z + w = 0$ doğrusu ve öteki eşlemelerin iki doğrusu da öyledir. Başka doğru yoktur (@exr:cubs-cayley-lines), dolayısıyla $27$ değil $9$ doğru vardır (@fig:cubs-cayley).
:::

::: figure fig:cubs-cayley {fig=g7-cubs-cayley width=0.72}
Dört tekil noktası ve dokuz doğrusuyla Cayley yüzeyi. Altı doğru, köşeleri bu noktalar olan dörtyüzlünün ayrıtlarıdır. Öteki üçü aynı düzlemdedir.
:::

::: check chk:cubs-real
1. @prop:cubs-clebsch önermesindeki doğruların hangilerinin rasyonel katsayılı denklemleri vardır?
2. Fermat yüzeyinin kaç Eckardt noktasının koordinatları gerçektir?
3. Cayley yüzeyinin, dörtyüzlünün ayrıtı olmayan üç doğrusu hangi düzlemdedir?
:::
