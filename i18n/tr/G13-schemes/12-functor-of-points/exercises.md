---
title: "Alıştırmalar"
source: content/G13-schemes/12-functor-of-points/exercises.md
source_hash: "59b3027a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fop-integer-circle {level=1}
$x^2 + y^2 = 1$ çemberinin $\mathbb{Z}$ üzerindeki bütün noktalarını bulun. Hangi grubu oluştururlar?
:::

::: exercise exr:fop-gl2-six {level=1}
$\operatorname{GL}_2(\mathbb{Z}/6)$'nın kaç elemanı vardır? $\mathbb{Z}/2$ ve $\mathbb{Z}/3$ üzerindeki noktaları kullanın.
:::

::: exercise exr:fop-mu4 {level=1}
$\mathbb{F}_5$, $\mathbb{F}_7$ ve $\mathbb{F}_2$ üzerinde $\mu_4$ şemasının noktalarını ve noktalarının derecelerini betimleyin. Her durumda $\mu_4(k)$ grubunu bulun.
:::

::: exercise exr:fop-cross {level=1}
$xy = 0$'ın orijindeki teğet uzayını dual sayılarla bulun. Aynısını $(1, 0)$ noktasında yapın.
:::

::: exercise exr:fop-idempotents {level=2}
$F(A) = \{ e \in A : e^2 = e \}$ funktörünün bir afin şemayla temsil edildiğini gösterin. Bir $T$ şeması için $F(T)$'nin anlamı nedir?
:::

::: exercise exr:fop-squares {level=2}
$F(A) = \{ a^2 : a \in A \}$ olsun. $F$'yi hiçbir şemanın temsil etmediğini gösterin. $F(\mathbb{Q})$ ve $F(\mathbb{Q}(\sqrt{2}))$'nin elemanlarını karşılaştırın.
:::

::: exercise exr:fop-circle-gm {level=2}
$R$, $1/2$'yi ve $i^2 = -1$ olan bir $i$ elemanını içeren bir halka olsun. $R$ üzerindeki çemberin ve $\mathbb{G}_m$'nin, $R$ üzerinde izomorf grup şemaları olduğunu gösterin. $R = \mathbb{F}_{13}$ için nokta sayısını kontrol edin.
:::

::: exercise exr:fop-characters {level=2}
$k$ bir cisim olsun. $k$ üzerindeki grup şemalarının bütün $\mathbb{G}_m \to \mathbb{G}_m$ homomorfizmalarını bulun.
:::

::: exercise exr:fop-count-subspaces {level=2}
$q$, sonlu bir cismin eleman sayısı olsun. $\mathbb{F}_q^n$'nin, $r$ boyutlu $\prod_{i = 0}^{r - 1}(q^n - q^i)/(q^r - q^i)$ alt uzayı olduğunu gösterin. Bunu $r = 2$, $n = 4$ ve $q = 2, 3$ için kontrol edin.
:::

::: exercise exr:fop-sequences {level=3}
$k = \mathbb{F}_2$ ve $F(A)$, bir $A$ $k$-cebirindeki, sıfırdan farklı terimlerinin sayısı sonlu olan bütün $(a_1, a_2, \dots)$ dizilerinin kümesi olsun.

1. $F$'nin $k$-cebirleri üzerinde bir Zariski demeti olduğunu gösterin ve $T_0F$'yi bulun.
2. $F$'yi hiçbir $k$-şemasının temsil etmediğini gösterin. $T_0F$'nin boyutunu, $\mathfrak{m}/\mathfrak{m}^2$'nin dualinin boyutuyla karşılaştırın.
:::

::: exercise exr:fop-separated {level=3}
$G$, bir $k$ cismi üzerinde bir grup şeması olsun.

1. $k$-şemalarının bir $\operatorname{Spec} k \to X$ morfizmasının bir kapalı daldırma olduğunu gösterin.
2. $G$'nin $k$ üzerinde ayrılmış olduğunu gösterin. Köşegeni, etkisiz elemanın bir ters görüntüsü olarak betimleyin.
:::

::: exercise exr:fop-orthogonal {level=3}
$k$ bir cisim ve $\operatorname{O}_n$, $\operatorname{O}_n(A) = \{ M : M^{\mathsf{T}}M = 1 \}$ olan grup şeması olsun. $1$'deki teğet uzayını ve bu uzayın boyutunu bulun. $\operatorname{char} k = 2$ durumunu da ele alın. $\operatorname{O}_1$ pürüzsüz müdür?
:::

::: exercise exr:fop-alpha-mu {level=3}
1. $\mathbb{F}_p$ üzerinde $\alpha_p$ ve $\mu_p$'nin şema olarak izomorf olduğunu gösterin.
2. $\mathbb{F}_p$ üzerindeki grup şemalarının her $\alpha_p \to \mathbb{G}_m$ homomorfizmasının aşikâr olduğunu gösterin. Demek ki $\alpha_p$ ve $\mu_p$ grup şeması olarak izomorf değildir.
:::

::: exercise exr:fop-distinct-points {level=3}
$\Delta \in \mathbb{Z}[c_1, \dots, c_n]$, @eq:fop-monic içindeki polinomun diskriminantı ve $T$ bir yerel Noether şeması olsun. $Z \in F_n(T)$'nin, ancak ve ancak $Z$'nin $T \to \mathbb{A}^n$ morfizmasının görüntüsü $\Delta \neq 0$ olan açık kümede ise $T$ üzerinde étale olduğunu gösterin.
:::

::: exercise exr:fop-frobenius {level=3}
$k$, karakteristiği $p$ olan bir cisim ve $G$, $\varphi : G \to G$, $a \mapsto a^p$ homomorfizmasıyla birlikte, $k$ üzerinde $\mathbb{G}_a$ ya da $\mathbb{G}_m$ olsun.

1. $\varphi$'nin $K$ çekirdeğini bulun ve $\varphi$'nin $G$ uzayının noktaları üzerinde birebir örten olduğunu gösterin.
2. $K$'nin aşikâr olmadığını ve $\varphi$'nin, $A$ cebirsel kapalı bir cisim ise bir $G(A) \to G(A)$ dönüşümü olarak örten olduğunu, ama bunun her $A$ $k$-cebiri için doğru olmadığını gösterin.
:::

::: exercise exr:fop-hilbert-tangent {level=4 source=grothendieck1961b}
$k$ bir cisim, $B$ bir $k$-cebiri ve $I \subseteq B$ bir ideal olsun. $I$'nın bir *deformasyonu*, $B$'deki görüntüsü $I$ olan ve $B[\varepsilon]/J$, $k[\varepsilon]$ üzerinde düz olacak biçimde bir $J \subseteq B[\varepsilon] = B \otimes_k k[\varepsilon]$ idealidir.

1. $k[\varepsilon]$ üzerindeki bir $M$ modülünün, ancak ve ancak $\varepsilon m = 0$ olan her $m \in M$, $\varepsilon M$'de ise düz olduğunu gösterin.
2. $\operatorname{Hom}_B(I, B/I)$'dan $I$'nın deformasyonlarının kümesine bir birebir eşleme kurun.
3. Hilbert şemasının, $k[x, y]$'nin $I = (x, y)^2$ idealindeki teğet uzayının boyutunu bulun.
:::

::: exercise exr:fop-count-mod-m {level=2 compute=true}
1. Küçük $r$, $n$ ve $m$ için $(\mathbb{Z}/m)^n$'nin rankı $r$ olan direkt toplam terimlerini programla sayın. Minörleri birim ideali üreten matrisleri kullanın.
2. Bir çarpım formülü bulun ve karşılaştırın. Hangi $m$'ler için $\operatorname{Gr}(1, 2)(\mathbb{Z}/m)$'nin eleman sayısı ile $m + 1$ aynıdır?
:::

::: exercise exr:fop-lean {level=2 lean=true}
Laurent polinomlarının, tersinir elemanlar funktörünü temsil ettiğini Lean'de ispatlayın: bir $A$ halkasının her $u$ tersinir elemanı, yalnız bir $\mathbb{Z}[T, T^{-1}] \to A$ homomorfizması altında $T$'nin görüntüsüdür.

```lean
import Mathlib

open LaurentPolynomial

example (A : Type*) [CommRing A] (u : Aˣ) :
    ∃! f : ℤ[T;T⁻¹] →+* A, f (T 1) = u := by
  sorry
```
:::

::: lean exr:fop-lean
:::

## Konuşalım

1. “Bir şema, halkalara yaptığı şeydir.” Bu cümleyle ne kazanırsınız ve neyi, demetiyle birlikte uzayda daha iyi görürsünüz?
2. Bir modül uzayının bir noktası bir nesnedir. Simetrisi olan bir nesnenin, böyle bütün nesnelerin uzayı için neden bir sorun çıkardığını bir arkadaşınıza açıklayın.
3. Yoneda lemması, bir nesnenin ona giden dönüşümlerle bilindiğini söyler. Matematiğin dışında, bir şeyi ilişkileriyle bildiğimiz örnekler bulun ve karşılaştırmanın nerede geçersiz olduğunu söyleyin.

Proje: uzayda genel konumda dört doğru seçin. Hangi doğrular bunların dördünü de keser? Verilen bir doğruyu kesen doğruları, Plücker koordinatlarında tek bir denklemle betimleyin ve @sec:fop-computing kısmının programıyla bazı sonlu cisimler üzerindeki çözümleri sayın. $\mathbb{F}_p$ üzerinde bunların sayısı ne sıklıkla $0$, $1$ ya da $2$'dir?
