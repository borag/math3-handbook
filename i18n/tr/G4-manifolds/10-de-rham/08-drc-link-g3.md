---
title: Euler karakteristiği ve Gauss-Bonnet
source: content/G4-manifolds/10-de-rham/08-drc-link-g3.md
source_hash: "203dcd17"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G3, kompakt bir yüzeyin Euler karakteristiğini bir üçgenleme için $V - E + F$ olarak tanımladı, bunun üçgenlemeye bağlı olmadığını ispatladı ve toplam eğriliği $\int K \, dA = 2\pi\chi$ olarak hesapladı. Bu kısımda $V - E + F$ ifadesinin Betti sayılarının alterne toplamı olduğunu gösteriyoruz ve Gauss-Bonnet teoremini $H^2$ içindeki bir sınıfa dair bir ifade olarak okuyoruz.

## İki Euler karakteristiği {#sec:drc-link-g3-euler link=G3}

::: proposition prop:drc-euler (İki Euler karakteristiği aynıdır) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$S$, $V$ köşesi, $E$ ayrıtı ve $F$ yüzü olan bir $\mathcal{T}$ üçgenlemesi verilmiş kompakt bir yüzey olsun. O zaman şu eşitlik geçerlidir:
$$ V - E + F = b_0(S) - b_1(S) + b_2(S) = \chi(S) . $$ {#eq:drc-euler}
:::

::: proof
1. $n_0 = V$, $n_1 = E$, $n_2 = F$ olsun. $\partial_k$, $\mathcal{T}$'nin $\mathbb{R}$ üzerindeki sınır matrisleri olsun ve $r_k$ bunların rankları olsun; $r_0 = r_3 = 0$ alın. Simpleksel Betti sayıları @alg:drc-betti içindeki gibi $\beta_k = n_k - r_k - r_{k+1}$ olur. O zaman şu eşitlik geçerlidir:
$$ \beta_0 - \beta_1 + \beta_2 = (n_0 - r_1) - (n_1 - r_1 - r_2) + (n_2 - r_2) = n_0 - n_1 + n_2 , $$
çünkü ranklar ikişer ikişer sadeleşir.
2. $\mathcal{T}$'nin $\mathbb{R}$ üzerindeki simpleksel homolojisi, $S$'nin tekil homolojisidir [@hatcher2002, Teorem 2.27]. @thm:drc-de-rham gereğince $H^k(S) \cong \operatorname{Hom}(H_k(S; \mathbb{R}), \mathbb{R})$ olur, dolayısıyla $\beta_k = b_k(S)$.
:::

Madde 1 doğrusal cebirdir ve her sonlu kompleks için geçerlidir. Madde 2, ifade ettiğimiz iki teoreme dayanır. Sonuç, $V - E + F$ ifadesinin üçgenlemeye bağlı olmadığının yeni bir ispatını verir (@thm:ggb-chi-invariant), çünkü @eq:drc-euler eşitliğinin sağ tarafında $\mathcal{T}$ geçmez. Sonuç ayrıca @def:ggb-euler-characteristic tanımındaki Euler karakteristiğini, G3'ün ele almadığı yönlendirilemez yüzeylere genişletir: $\chi(\mathbb{R}P^2) = 1$ ve Klein şişesi için $\chi = 0$ olur.

## Gauss-Bonnet, bir sınıfa dair ifade olarak {#sec:drc-link-g3-class link=G3}

$S$, Riemann metriği verilmiş kompakt, bağlantılı ve yönlendirilmiş bir yüzey olsun ve $dA$ alan formu olsun. $K \, dA$ formu bir $2$-formdur, dolayısıyla kapalıdır. İspatsız ifade ettiğimiz @thm:drc-top-cohomology teoreminin madde 1'indeki birebirlik gereğince, sınıfı integraliyle belirlenir. $S = T^2$ için bunu @prop:drc-torus ispatlar. $\mu$, $\int_S \mu = 1$ olan herhangi bir $2$-form olsun. O zaman Gauss-Bonnet teoremi (@thm:ggb-gauss-bonnet) şunu söyler:
$$ [K \, dA] = 2\pi\chi(S) \, [\mu] \quad \text{şu uzayda: } H^2(S) . $$ {#eq:drc-gauss-bonnet-class}
Metriği değiştirin. O zaman $K$ ve $dA$ değişir ama sınıf değişmez, çünkü integral hâlâ $2\pi\chi(S)$'dir. Bölüm 9 daha fazlasını gösterdi: yerel olarak, bir çatının koneksiyon formu $\theta$ için $K \, dA = -d\theta$ olur (@eq:stk-connection-curvature). Yani $K \, dA$, çatısı olan her kümede tamdır ve sınıfı, $S$'nin tamamında bir çatı bulunmasının önündeki bir engeldir. $K \, dA / 2\pi$ sınıfı, teğet demetin Euler sınıfıdır ve integrali $\chi(S)$'dir. Planlanan G11 cildi bu tür sınıfları, bir koneksiyonun eğriliğinden başlayarak vektör demetleri için kurar.

$S \subset \mathbb{R}^3$ yüzeyi için Gauss dönüşümü $N \colon S \to S^2$, $S^2$'nin alan formunu $K \, dA$ olarak geri çeker. Böylece @eq:drc-gauss-map eşitliğinden $\deg N \cdot 4\pi = 2\pi\chi(S)$ bulunur ve cinsi $g$ olan yüzey için şu eşitlik geçerlidir:
$$ \deg N = \tfrac{1}{2}\chi(S) = 1 - g $$ {#eq:drc-gauss-map-degree}
Kürede $\deg N = 1$, simitte $0$, cinsi $2$ olan yüzeyde $-1$'dir. Simidin Gauss dönüşümü örtendir, ama dış ve iç kısımlar @eq:drc-degree-count sayımında birbirini götürür.

## Tüylü top, iki kez {#sec:drc-link-g3-hairy link=G3}

G3, $\chi \ne 0$ olan kompakt yönlendirilmiş bir yüzey üzerindeki her vektör alanının bir sıfırı olduğunu ispatladı (@thm:ggb-hairy-ball). İspat, sıfırların indekslerini topladı ve Poincaré-Hopf teoremini kullandı (@thm:ggb-poincare-hopf). @prop:drc-hairy-ball, $S^2$ durumunu başka bir yoldan ispatlar. Sıfırı olmayan bir alan, antipodal dönüşümü birim dönüşüme homotop yapardı; bu, $\deg a = -1$ ile çelişir. Derece ispatı boyutu çift sayı olan bütün $S^{2k}$ küreleri için çalışır ve $k = 1$ durumu G3'ün küresidir. İndeks ispatı $\chi \ne 0$ olan bütün yüzeyler için çalışır. Hopf bu iki fikri birleştirdi: her kompakt manifoldda, yalıtılmış sıfırları olan bir alanın indekslerinin toplamı, @eq:drc-euler-characteristic eşitliğindeki $\chi(M)$'dir [@hopf1927]. G9 bunu kesişim sayılarıyla ispatlar (@thm:oint-poincare-hopf).

::: check chk:drc-link-g3
1. Klein şişesinin bir üçgenlemesinde $V = 16$ ve $E = 48$ olsun. @prop:drc-euler ve $1, 1, 0$ Betti sayılarından $F$'yi bulun.
2. $\mathbb{R}^3$ içindeki cinsi $3$ olan yüzey için $\deg N$ değerini bulun.
3. Simitte $K \, dA$ sıfır değilken, @eq:drc-gauss-bonnet-class sınıfı neden $0$'dır?
:::
