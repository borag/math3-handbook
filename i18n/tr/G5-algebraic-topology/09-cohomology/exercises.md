---
title: "Alıştırmalar"
source: content/G5-algebraic-topology/09-cohomology/exercises.md
source_hash: "c449ab23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:coh-tensor-zero {level=1}
@def:coh-tensor tanımından $\mathbb{Z}/2 \otimes \mathbb{Z}/3 = 0$ olduğunu ispatlayın: $a \otimes b = 3 (a \otimes b) - 2 (a \otimes b)$ yazın. Sonra $\gcd(m, n) = 1$ olduğunda $\mathbb{Z}/m \otimes \mathbb{Z}/n = 0$ olduğunu gösterin.
:::

::: exercise exr:coh-h0 {level=1}
$X$ bir uzay ve $G$ değişmeli bir grup olsun. $H^0(X; G)$'nin, $X$'in yol bileşenlerinin kümesinden $G$'ye giden fonksiyonların grubu olduğunu gösterin. $\mathbb{R}$'nin $X = \{ 0 \} \cup \{ 1/k : k \ge 1 \}$ alt uzayı için $H^0(X; \mathbb{Z})$'nin sayılamaz, $H_0(X)$'in ise sayılabilir olduğunu gösterin.
:::

::: exercise exr:coh-delta-squared {level=1}
$f$, bir $[0, 1, 2]$ üçgeninin köşeleri üzerinde bir fonksiyon olsun. $\delta f$'yi üç ayrıt üzerinde ve $\delta \delta f$'yi üçgen üzerinde hesaplayın ve $\delta \delta f = 0$ olduğunu kontrol edin. Sonra herhangi bir zincir kompleksinin kozincirleri için $\delta \delta = 0$ olduğunu ispatlayın.
:::

::: exercise exr:coh-lean-hom {level=1 lean=true}
$\mathbb{Z}/2$'den $\mathbb{Z}$'ye giden her homomorfizmanın $0$ olduğunu Lean'de ispatlayın. Mathlib'de toplamsal bir homomorfizma, tipi `ZMod 2 →+ ℤ` olan bir terimdir.

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic

example (f : ZMod 2 →+ ℤ) : f = 0 := by
  sorry
```
:::

::: lean exr:coh-lean-hom
:::

::: exercise exr:coh-sphere-wedge {level=1}
Bütün $n$'ler için $H^n(S^2 \vee S^4)$ ve $H^n(S^1 \times S^1)$'i @prop:coh-free-case ile hesaplayın. Bu gruplar $S^2 \vee S^4$'ü $\mathbb{C}P^2$'den ayırır mı?
:::

::: exercise exr:coh-ext-tor-cyclic {level=2}
$d = \gcd(m, n)$ olsun. $\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n)$ ve $\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$'nin, mertebesi $d$ olan devirli gruplar olduğunu gösterin ve her birinin bir üretecini verin. Sonra sonlu üreteçli her $A$ değişmeli grubu için $\operatorname{Tor}(A, \mathbb{Q}/\mathbb{Z})$'nin $A$'nın burulma alt grubu olduğunu gösterin.
:::

::: exercise exr:coh-klein {level=2}
$K$ Klein şişesi için $H^n(K; \mathbb{Z}/2)$'yi iki yoldan hesaplayın: katsayıları $\mathbb{Z}/2$'de olmak üzere, @eq:coh-klein-boundary ile verilen Delta kompleksinden ve @thm:coh-uct ile $H_n(K)$'den. $H^1(K; \mathbb{Z}/2)$'nin sınıflarını temsil eden koçevrimler verin.
:::

::: exercise exr:coh-lens {level=2}
$k \ge 2$ ve $d = \gcd(m, k)$ olsun. $H^n(L(m, r); \mathbb{Z}/k)$'nin $n = 0, 3$ için $\mathbb{Z}/k$, $n = 1, 2$ için $\mathbb{Z}/d$ olduğunu gösterin. Bunu bir kez hücresel kozincirlerden, bir kez de @thm:coh-uct ile yapın.
:::

::: exercise exr:coh-hom-z2-z {level=2}
$\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$ ve $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2$ olduğunu gösterin. Birinci grubu ve @thm:coh-uct teoremindeki $\operatorname{ev}$ dönüşümünü kullanarak $H^1(\mathbb{R}P^2) = 0$ olduğunu gösterin. $H^2(\mathbb{R}P^2) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$ olduğunu gösterin. İkinci grubu kullanarak bütün $n$'ler için $H^n(\mathbb{R}P^2; \mathbb{Q}/\mathbb{Z})$'yi hesaplayın.
:::

::: exercise exr:coh-mv-torus {level=2}
$T$ simidini, kesişimleri ayrık iki dairesel halka olan iki açık $A$ ve $B$ dairesel halkasıyla örtün. @thm:coh-cohomology-axioms teoremindeki Mayer-Vietoris dizisini kullanarak $H^n(T)$'yi hesaplayın ve @prop:coh-free-case ile karşılaştırın.
:::

::: exercise exr:coh-ext-compute {level=2 compute=true}
Bir $P$ tam sayı matrisi alan, $P$'nin ve $P^T$'nin Smith normal biçimiyle $A = \mathbb{Z}^m / P \mathbb{Z}^k$ ve $\operatorname{Ext}(A, \mathbb{Z})$'yi, en büyük ortak bölen kurallarıyla da $\operatorname{Ext}(A, \mathbb{Z}/q)$ ve $\operatorname{Tor}(A, \mathbb{Z}/q)$'yu döndüren bir program yazın. Onu $q = 4$ ile, satırları $(2, 4)$ ve $(6, 8)$ olan matriste ve satırları $(2, 0)$, $(0, 3)$ ve $(0, 0)$ olan matriste test edin.
:::

::: exercise exr:coh-cohomology-compute {level=2 compute=true}
Sonlu bir Delta kompleksi için $H^n(X; \mathbb{Z})$ ve $H^n(X; \mathbb{Z}/p)$'yi, sınır matrislerinin devriklerinden (@alg:coh-coboundary) hesaplayan ve aynı grupları $H_n(X)$'ten @alg:coh-uct ile hesaplayan bir program yazın. İki yöntemin simit, $\mathbb{R}P^2$, Klein şişesi, $S^1 \vee S^1$ ve $n \le 6$ olan $\mathbb{R}P^n$ projektif uzayları üzerinde aynı sonucu verdiğini kontrol edin.
:::

::: exercise exr:coh-uct-proof {level=3}
@thm:coh-uct teoremini, sonlu ranklı serbest Abel gruplarından oluşan ve sonlu sayıda derece dışında bütün derecelerde $0$ olan bir $C$ zincir kompleksi için ikinci bir yoldan ispatlayın. Smith normal biçimini kullanarak $C$'yi iki türden komplekslerin direkt toplamı olarak yazın: tek bir derecede $\mathbb{Z}$ ve, $d \ge 1$ olmak üzere, iki komşu derecede $\mathbb{Z} \xrightarrow{d} \mathbb{Z}$. Teoremi her tür için kontrol edin ve @eq:coh-uct dizisinin iki tarafının da direkt toplamları direkt toplamlara gönderdiğini gösterin.
:::

::: exercise exr:coh-hom-ext-sequence {level=3}
$0 \to G' \to G \to G'' \to 0$ değişmeli grupların kısa bir tam dizisi ve $A$ değişmeli bir grup olsun.
$$ 0 \to \operatorname{Hom}(A, G') \to \operatorname{Hom}(A, G) \to \operatorname{Hom}(A, G'') \to \operatorname{Ext}(A, G') \to \operatorname{Ext}(A, G) \to \operatorname{Ext}(A, G'') \to 0 , $$
biçiminde bir tam dizi bulunduğunu ve dönüşümlerinin, $A$'nın $\operatorname{Ext}$'i tanımlayan serbest çözülümüne bağlı olmadığını ispatlayın. @thm:coh-ext-well-defined teoremini kullanın. Bunu $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$'a uygulayın.
:::

::: exercise exr:coh-h1-direct {level=3}
@prop:coh-h1-hom önermesini $G = \mathbb{Z}$ için evrensel katsayı teoremi olmadan ispatlayın. Yol bağlantılı bir $X$ uzayının bir $\varphi$ $1$-koçevrimi için $[\gamma] \mapsto \varphi(\gamma)$'nın iyi tanımlı bir $\pi_1(X, x_0) \to \mathbb{Z}$ homomorfizması olduğunu gösterin. Sonra her homomorfizmanın bu biçimde $H^1(X)$'in tek bir sınıfından elde edildiğini gösterin.
:::

::: exercise exr:coh-circle-graphs {level=3}
$X$, $V$ köşeli ve $E$ ayrıtlı bağlantılı ve sonlu bir çizge olsun. Bir $T$ maksimal ağacı ve $T$'nin dışındaki $E - V + 1$ tane $e$ ayrıtının her biri için bir tane olmak üzere @thm:svk-graph-free teoremindeki $\gamma_e$ ilmeklerini seçin. $f \mapsto (\deg (f \circ \gamma_e))_e$'nin bir $[X, S^1] \to \mathbb{Z}^{E - V + 1}$ izomorfizması olduğunu doğrudan ispatlayın. @thm:coh-circle-maps ile ve çizgenin kozincirlerinden hesaplanan $H^1(X)$ ile karşılaştırın.
:::

::: exercise exr:coh-alexander {level=4 source=alexander1936}
Alexander ve Kolmogorov kohomolojiyi nokta sıralıları üzerindeki fonksiyonlarla tanımladı. Bir $X$ uzayı ve bir $G$ değişmeli grubu için $\bar{C}^n(X; G)$, bütün $\varphi \colon X^{n+1} \to G$ fonksiyonlarının grubu olsun ve kosınır şöyle tanımlansın:
$$ (\delta \varphi)(x_0, \dots, x_{n+1}) = \sum_{i=0}^{n+1} (-1)^i \varphi(x_0, \dots, \hat{x}_i, \dots, x_{n+1}) . $$
$X$'in bir $\mathcal{U}$ açık örtüsü için $\varphi$, $\mathcal{U}$'nun bir kümesinin içinde olan her sıralı üzerinde $0$ ise $\varphi$'ye yerel olarak sıfır deyin. Yerel olarak sıfır olan fonksiyonların bir alt kompleks oluşturduğunu gösterin ve $H^n_{AS}(X; G)$ bölüm kompleksinin kohomolojisi olsun. $H^0_{AS}(X; G)$'nin yerel sabit $X \to G$ fonksiyonlarının grubu olduğunu gösterin. $\mathbb{R}$'nin $X = \{ 0 \} \cup \{ 1/k : k \ge 1 \}$ alt uzayı için $H^0_{AS}(X; \mathbb{Z})$ ile $H^0(X; \mathbb{Z})$'yi karşılaştırın.
:::

::: exercise exr:coh-group-extensions {level=4 source=eilenbergmaclane1942}
$A$'nın $G$ ile bir genişlemesi, değişmeli grupların kısa bir $0 \to G \to E \to A \to 0$ tam dizisidir. Ortadaki gruplar arasında, $G$ ve $A$ üzerinde birim dönüşüm olan bir izomorfizma varsa iki genişleme denktir. $0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$ bir serbest çözülüm olsun. Bir genişleme verildiğinde $F_0 \to A$ dönüşümünü $F_0 \to E$'ye yükseltin ve onu, değerlerini $G$'de aldığı $F_1$'e kısıtlayın. Bunun, genişlemelerin denklik sınıflarından $\operatorname{Ext}(A, G)$ üzerine birebir örten bir dönüşüm verdiğini ve parçalanan genişlemenin $0$'a gittiğini gösterin. Bir $p$ asalı için $\mathbb{Z}/p$'nin $\mathbb{Z}/p$ ile genişlemelerini listeleyin.
:::
