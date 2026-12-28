---
title: "İki tür eliptiklik"
source: content/N11-elliptic-equations/12-elliptic-systems/02-esy-ellipticity.md
source_hash: "9ce0cbab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün matrisler ya da rankı 1 olan matrisler

Bir tek denklem için $A \xi \cdot \xi \ge a_0 |\xi|^2$'nin iki görevi vardır. Enerjiyi koersif yapar ve ikinci mertebeden kısmın hiçbir $\xi$ yönünde sıfır olmadığını söyler. Sistemler için iki görev ayrılır.

::: definition def:esy-legendre (Legendre koşulu ve Legendre-Hadamard koşulu)
$a_0 > 0$ olsun ve $A$, @eq:esy-coefficients içindeki gibi olsun.

1. $a_0$ sabitiyle **Legendre koşulu** (Legendre condition) şudur:
$$ A(x) \xi : \xi \ge a_0 |\xi|^2 \qquad \text{şu matrislerin hepsi için: } \xi \in \mathbb{R}^{N \times n} \text{ ve hemen hemen her } x \in U . $$ {#eq:esy-legendre}
2. $a_0$ sabitiyle **Legendre-Hadamard koşulu** (Legendre-Hadamard condition) şudur:
$$ A(x) (p \otimes q) : (p \otimes q) \ge a_0 |p|^2 |q|^2 \qquad \text{şunların hepsi için: } p \in \mathbb{R}^N , \ q \in \mathbb{R}^n \text{ ve hemen hemen her } x \in U . $$ {#eq:esy-hadamard}
:::

İkinci koşul yalnızca rankı $1$ olan matrisleri test eder. Demek ki birinci koşul ikinciyi gerektirir ve $N = 1$ ya da $n = 1$ için ikisi aynıdır. Rankı $1$ olan matrislerin özelliği nedir? Onlar, tek bir yönde giden $u(x) = p \, g(q \cdot x)$ dalgalarının gradyanlarıdır. Göreceğimiz gibi bu dalgalar bir Fourier integralinde her fonksiyonun parçalarıdır.

::: proposition prop:esy-separate (Onları ayıran bir örnek)
$n = N = 2$ ve $t \in \mathbb{R}$ olsun ve $A_t$, formu $A_t \xi : \xi = |\xi|^2 + t \det \xi$ olan sabit simetrik dönüşüm olsun.

1. $A_t$ Legendre koşulunu ancak ve ancak $|t| < 2$ ise sağlar. En iyi sabit $1 - \frac{|t|}{2}$'dir.
2. $A_t$ bütün $t$'ler için Legendre-Hadamard koşulunu $a_0 = 1$ ile sağlar.
3. Bütün $u \in H_0^1(U; \mathbb{R}^2)$'ler için $\int_U \det \nabla u \, dx = 0$, dolayısıyla $\int_U A_t \nabla u : \nabla u \, dx = \int_U |\nabla u|^2 \, dx$'tir.
:::

@exr:esy-separate-proof ispatı ister. Madde 2 geçerlidir, çünkü rankı $1$ olan bir matrisin determinantı $0$'dır. @fig:esy-ellipticity formu köşegen matrisler üzerinde gösteriyor.

::: figure fig:esy-ellipticity {fig=n11-esy-ellipticity width=0.9}
Köşegen elemanları $x$ ve $y$, öteki elemanları sıfır olan matrisler üzerinde $|\xi|^2 + t \det \xi = x^2 + y^2 + t \, xy$ formu. İki kalın doğru, rankı $1$ olan matrislerdir. (a) $t = 1$ için bütün düzey kümeleri elipstir. (b) $t = 3$ için form gölgeli bölgede negatiftir. Rankı $1$ olan doğrular onun dışındadır.
:::

Madde 3, sınır değerleri sıfırsa enerjinin determinantı görmediğini söyler. $t = 3$ için integrant bazı matrisler için negatiftir, ama integral yine de en az $\int |\nabla u|^2$'dir.

::: example ex:esy-determinant (Aslında bir olan üç sistem)
$A_t$'yi açık yazın. $A_t \xi$'nin elemanları şunlardır:
$$ (A_t \xi)_1^1 = \xi_1^1 + \tfrac t2 \xi_2^2 , \quad (A_t \xi)_2^1 = \xi_2^1 - \tfrac t2 \xi_1^2 , \quad (A_t \xi)_1^2 = \xi_1^2 - \tfrac t2 \xi_2^1 , \quad (A_t \xi)_2^2 = \xi_2^2 + \tfrac t2 \xi_1^1 . $$
Pürüzsüz $u$ için birinci denklem $-\Delta u^1 - \frac t2 (\partial_1 \partial_2 u^2 - \partial_2 \partial_1 u^2) = -\Delta u^1$'dir. Demek ki sistem bütün $t$'ler için $-\Delta u = f$'dir. Diferansiyel denklemler bir sistemin katsayılarını belirlemez.

$t = 1$ için formun birim normlu matrisler üzerindeki en küçük değeri $\frac12$'dir. $t = 3$ için, $\xi = \frac{1}{\sqrt2} \operatorname{diag}(1, -1)$'de, $-\frac12$'dir. Legendre koşuluyla $t = 3$'ün $t = 0$ ile aynı derecede iyi olduğunu görmezdik.
:::

## Gårding eşitsizliği

Form $H_0^1(U; \mathbb{R}^N)$ üzerinde koersifse Lax-Milgram teoremi çözümleri verir. Legendre koşulu altında ispatlanacak bir şey yoktur. Legendre-Hadamard koşulu altında bu bir teoremdir ve katsayıların sürekli olması gerekir.

::: theorem thm:esy-garding (Gårding eşitsizliği)
$U \subset \mathbb{R}^n$ sınırlı ve açık olsun. $A$'nın katsayıları $\bar U$ üzerinde sürekli ve $|A \xi| \le a_1 |\xi|$ olsun ve Legendre-Hadamard koşulu $a_0$ ile sağlansın. O zaman şunu sağlayan bir $C$ sabiti vardır:
$$ \int_U A \nabla u : \nabla u \, dx \ge \frac{a_0}{2} \int_U |\nabla u|^2 \, dx - C \int_U |u|^2 \, dx \qquad \text{şunların hepsi için: } u \in H_0^1(U; \mathbb{R}^N) . $$ {#eq:esy-garding}
Bu sabit yalnızca $n$, $N$, $a_0$ ve $a_1$'e ve $A$'nın süreklilik modülüne bağlıdır. $A$ sabitse her $U$ açık kümesi üzerinde şu geçerlidir:
$$ \int_U A \nabla u : \nabla u \, dx \ge a_0 \int_U |\nabla u|^2 \, dx \qquad \text{şunların hepsi için: } u \in H_0^1(U; \mathbb{R}^N) . $$ {#eq:esy-garding-constant}
:::

Bu, **Gårding eşitsizliği**dir (Gårding's inequality). $A$'nın süreklilik modülü $\delta \mapsto \sup \{ |A(x) - A(y)| : x, y \in \bar U, \ |x - y| \le \delta \}$ fonksiyonudur; burada $|A(x) - A(y)|$ doğrusal dönüşümün normudur.

*Plan.* Sabit katsayılar için Fourier dönüşümü $\nabla u$'yu $2\pi i \, \hat u(\xi) \otimes \xi$'ye çevirir. Bu matrisin rankı $1$'dir, dolayısıyla @eq:esy-hadamard yeterlidir. Küçük bir yuvar üzerinde sürekli bir $A$ neredeyse sabittir. $u$'yu küçük yuvarlar üzerindeki parçalara keseriz ve her kesme yalnızca $\int |u|^2$'nin bir katına mal olur.

::: proof
İki taraf da $u \in H_0^1(U; \mathbb{R}^N)$'ye göre süreklidir. Demek ki $u \in C_c^\infty(U; \mathbb{R}^N)$ olsun ve $u$'yu $0$ ile $\mathbb{R}^n$'ye genişletin.

*Adım 1: sabit katsayılar.* $\widehat{\partial_j u^\beta}(\xi) = 2\pi i \, \xi_j \hat u^\beta(\xi)$'dir. $\xi \in \mathbb{R}^n$ için $M(\xi)$, elemanları $\sum_{i,j} A_{ij}^{\alpha\beta} \xi_i \xi_j$ olan gerçek $N \times N$ matrisi olsun. O zaman $p \in \mathbb{R}^N$ için $M(\xi) p \cdot p = A(p \otimes \xi) : (p \otimes \xi) \ge a_0 |\xi|^2 |p|^2$'dir. @thm:plch-plancherel gereğince
$$ \int A \nabla u : \nabla u \, dx = 4\pi^2 \int \sum_{\alpha, \beta} M(\xi)^{\alpha\beta} \, \hat u^\beta(\xi) \, \overline{\hat u^\alpha(\xi)} \, d\xi . $$
Sol taraf gerçektir, dolayısıyla integral altında gerçek kısmı alabiliriz. $\hat u(\xi) = p + iq$, $p, q \in \mathbb{R}^N$ ile bu gerçek kısım $M p \cdot p + M q \cdot q \ge a_0 |\xi|^2 |\hat u|^2$'dir. Yine Plancherel teoremi gereğince $4\pi^2 \int |\xi|^2 |\hat u|^2 \, d\xi = \int |\nabla u|^2 \, dx$'tir. Bu, @eq:esy-garding-constant eşitsizliğidir.

*Adım 2: küçük destekler.* $A$ düzgün sürekli olduğundan, $|x - y| \le 2\delta$ olan $x, y \in \bar U$ için $|A(x) - A(y)| \le \frac{a_0}{4}$ olacak biçimde bir $\delta > 0$ vardır. $v \in H_0^1(U; \mathbb{R}^N)$, yarıçapı $\delta$ olan ve $U$'nun bir $x_0$ noktasını içeren bir $B$ yuvarının dışında sıfır olsun. Sabit $A(x_0)$ dönüşümü için Adım 1 gereğince
$$ \int A \nabla v : \nabla v \, dx \ge \int A(x_0) \nabla v : \nabla v \, dx - \frac{a_0}{4} \int |\nabla v|^2 \, dx \ge \frac{3a_0}{4} \int |\nabla v|^2 \, dx . $$

*Adım 3: bir ayrışım.* $\frac{\delta}{\sqrt n} \mathbb{Z}^n$ ızgarasının $x_k$ noktalarını alın. $\mathbb{R}^n$'nin her noktasının bunlardan birine uzaklığı en çok $\frac\delta2$'dir. $\eta \in C_c^\infty(B_\delta(0))$ negatif olmasın, $\bar B_{\delta/2}(0)$ üzerinde $\eta > 0$ olsun ve şöyle tanımlayın:
$$ \zeta_k(x) = \eta(x - x_k) \Big( \sum_l \eta(x - x_l)^2 \Big)^{-1/2} , \qquad \text{dolayısıyla} \quad \sum_k \zeta_k^2 = 1 , \quad \sum_k |\nabla \zeta_k|^2 \le C . $$
Her noktada yalnızca sınırlı sayıda terim $0$ değildir ve $C$ yalnızca $n$'ye ve $\delta$'ya bağlıdır. $\sum_k \zeta_k^2 = 1$'in türevi $2 \sum_k \zeta_k \nabla \zeta_k = 0$'dır. Demek ki $\nabla(\zeta_k u) = \zeta_k \nabla u + u \otimes \nabla \zeta_k$'daki karışık terimler toplamda birbirini götürür:
$$ \sum_k |\nabla (\zeta_k u)|^2 = |\nabla u|^2 + |u|^2 \sum_k |\nabla \zeta_k|^2 \ge |\nabla u|^2 . $$ {#eq:esy-partition}
*Adım 4: toplam.* $G_k = \nabla (\zeta_k u)$ ve $Q_k = u \otimes \nabla \zeta_k$ yazın. O zaman $\zeta_k \nabla u = G_k - Q_k$'dır ve
$$ \int A \nabla u : \nabla u \, dx = \sum_k \int A (G_k - Q_k) : (G_k - Q_k) \, dx \ge \sum_k \int \Big( A G_k : G_k - 2 a_1 |G_k| |Q_k| - a_1 |Q_k|^2 \Big) dx . $$
$v = \zeta_k u$ için Adım 2 gereğince ve $2 a_1 |G_k| |Q_k| \le \frac{a_0}{4} |G_k|^2 + \frac{4 a_1^2}{a_0} |Q_k|^2$ olduğundan, sağ taraf en az $\frac{a_0}{2} \sum_k \int |G_k|^2 \, dx - C \sum_k \int |Q_k|^2 \, dx$'tir. @eq:esy-partition ve $\sum_k |Q_k|^2 \le C |u|^2$ gereğince bu, en az @eq:esy-garding eşitsizliğinin sağ tarafıdır.
:::

Değişken katsayılar için son terim atılamaz. Düzlemde, $t(x) = k \, \tau(x)$ ile @prop:esy-separate önermesindeki $A_{t(x)}$'i alın. $\tau$ sürekliyse ve $U$'daki bir yuvar üzerinde sabit değilse bir $u \in C_c^\infty(U; \mathbb{R}^2)$ için $\int \tau \det \nabla u \, dx \ne 0$'dır ve işareti doğru seçilen büyük bir $k$ ile bu $u$'nun enerjisi negatiftir. @eq:esy-hadamard koşulu gereklidir de: @exr:esy-plancherel onu @eq:esy-garding-constant eşitsizliğinden türetir.

::: corollary cor:esy-existence (Sıfır sınır değerleri için varlık)
$U$ sınırlı ve çapı $d$ olsun, $f \in L^2(U; \mathbb{R}^N)$ ve $F \in L^2(U; \mathbb{R}^{N \times n})$ olsun. $A$, $a_0$ ile Legendre koşulunu sağlasın ya da sabit olsun ve $a_0$ ile Legendre-Hadamard koşulunu sağlasın. O zaman $-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$'nin yalnız bir $u \in H_0^1(U; \mathbb{R}^N)$ zayıf çözümü vardır ve
$$ \lVert \nabla u \rVert \le \frac{1}{a_0} \Big( \lVert F \rVert + \frac d\pi \lVert f \rVert \Big) . $$ {#eq:esy-existence}
:::

::: proof
İki durumda da $a(u, v) = \int A \nabla u : \nabla v \, dx$ formu, @eq:esy-legendre ya da @eq:esy-garding-constant gereğince, $a(u, u) \ge a_0 \lVert \nabla u \rVert^2$'yi sağlar. @prop:psv-poincare gereğince $\lVert u \rVert \le \frac d\pi \lVert \nabla u \rVert$'dir, dolayısıyla form $H_0^1(U; \mathbb{R}^N)$ üzerinde koersiftir ve @thm:hilb-lax-milgram uygulanır. $u$ ile test edin: $a_0 \lVert \nabla u \rVert^2 \le \lVert F \rVert \lVert \nabla u \rVert + \lVert f \rVert \frac d\pi \lVert \nabla u \rVert$.
:::

Sürekli $A$ ve Legendre-Hadamard koşulu için Gårding eşitsizliği, $m > C$ ise aynısını $-\operatorname{div}(A \nabla u) + mu$ için verir. $m = 0$ için @thm:ewk-fredholm teoreminin alternatifi, aynı ispatla, geçerlidir.

::: check chk:esy-ellipticity
1. Düzlemde $|\xi|^2 + t \, \xi_1^1 \xi_2^2$ hangi $t$'ler için Legendre-Hadamard koşulunu sağlar? $|\xi|^2 + t \det \xi$ ile karşılaştırın.
2. Adım 3'te $\sum_k \zeta_k^2 = 1$ neden $\sum_k \zeta_k = 1$'den daha iyi bir seçimdir?
3. @eq:esy-garding-constant bütün $u \in H^1(U; \mathbb{R}^N)$'ler için geçerli midir? @prop:esy-separate önermesindeki $A_3$'ü doğrusal bir fonksiyonla test edin.
:::
