---
title: Alıştırmalar
source: content/A5-galois-theory/06-galois-fundamental-theorem/exercises.md
source_hash: "3a0a23c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ftgt-x2-minus-3 {level=1}
$x^2 - 3$ polinomunun Galois grubunu $\mathbb{Q}$ üzerinde, $\mathbb{Q}(\sqrt 3)$ üzerinde ve $\mathbb{Q}(\sqrt 2)$ üzerinde bulun. Her durumda grubun kökler üzerinde nasıl etki ettiğini söyleyin.
:::

::: exercise exr:ftgt-galois-or-not {level=1}
Bu genişlemelerden hangileri Galois genişlemesidir? Her biri için bir gerekçe verin: $\mathbb{Q}(\sqrt 2 + \sqrt 3)/\mathbb{Q}$, $\mathbb{Q}(\sqrt[3]{5})/\mathbb{Q}$, $\mathbb{Q}(i, \sqrt[3]{2})/\mathbb{Q}$, $\mathbb{Q}(e^{2\pi i/5})/\mathbb{Q}$ ve $\mathbb{F}_9/\mathbb{F}_3$.
:::

::: exercise exr:ftgt-fourth-root-2 {level=1}
$\delta = \sqrt[4]{2}$ gerçek sayı olsun. $\operatorname{Aut}(\mathbb{Q}(\delta)/\mathbb{Q})$ grubunu ve sabit cismini bulun. @thm:ftgt-galois-equiv teoremindeki dört koşuldan hangileri $\mathbb{Q}(\delta)/\mathbb{Q}$ için sağlanmaz?
:::

::: exercise exr:ftgt-orbit-v4 {level=1}
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ içinde $\sqrt 2 + \sqrt 6$ elemanının $V_4$ altındaki yörüngesini ve $\mathbb{Q}$ üzerindeki minimal polinomunu bulun. $\sqrt 2 + \sqrt 6$ elemanı $L$'yi üretir mi? $V_4$'ün hangi elemanları $\sqrt 2\sqrt 3$ elemanını sabit bırakır?
:::

::: exercise exr:ftgt-zeta7-real {level=1}
$\zeta = e^{2\pi i/7}$ ve $c = \zeta + \zeta^6 = 2\cos(2\pi/7)$ olsun. Karmaşık eşlenik almanın $\sigma_6$ olduğunu ve sabit cisminin 3. dereceden $\mathbb{Q}(c)$ olduğunu gösterin. $c$ elemanının minimal polinomunu, $\{\zeta + \zeta^6, \zeta^2 + \zeta^5, \zeta^3 + \zeta^4\}$ yörüngesi üzerindeki çarpım olarak bulun.
:::

::: exercise exr:ftgt-three-quadratics {level=2 compute=true}
$L$, $(x^2 - 2)(x^2 - 3)(x^2 - 5)$ polinomunun $\mathbb{Q}$ üzerindeki parçalanma cismi olsun. $\operatorname{Gal}(L/\mathbb{Q}) \cong (\mathbb{Z}/2)^3$ olduğunu gösterin. Grubun indeksi 2 olan 7 alt grubu olduğunu gösterin ve $L$ içindeki 7 kuadratik cismi yazın. Sonra `examples/A5/galois` paketinin `Correspondence` fonksiyonunu altı kök üzerinde çalıştırın ve bulduğu alt grup sayısını ve kuadratik cisimleri kontrol edin.
:::

::: exercise exr:ftgt-zeta8 {level=2}
$\zeta = e^{2\pi i/8}$ olsun. $\operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q}) \cong (\mathbb{Z}/8)^\times$ grubunun bir Klein dörtlü grubu olduğunu gösterin. Mertebesi 2 olan üç alt grubunu ve sabit cisimlerini bulun. Her sabit cisim için, $\zeta$ elemanının bir kuvvetinin yörünge toplamı olan bir üreteç verin.
:::

::: exercise exr:ftgt-x4-minus-5-over-i {level=2}
$x^4 - 5$ polinomunun $\mathbb{Q}(i)$ üzerindeki Galois grubunu ve $\mathbb{Q}(i)$ ile parçalanma cismi arasındaki bütün cisimleri bulun.
:::

::: exercise exr:ftgt-cyclic-four {level=2}
$L/K$, grubu mertebesi 4 olan devirli grup olan bir Galois genişlemesi olsun. $K$ ile $L$ arasında, ikisinden de farklı tek bir cisim olduğunu ve bu cismin $K$ üzerinde Galois olduğunu gösterin. $\zeta = e^{2\pi i/5}$ olmak üzere $L = \mathbb{Q}(\zeta)$ için bu cismi bulun.
:::

::: exercise exr:ftgt-a4-fields {level=2}
$L/K$, grubu $A_4$ olan bir Galois genişlemesi olsun. $K$ üzerinde her derecede kaç ara cisim vardır? Bunlardan hangileri $K$ üzerinde Galois'dır? $L$ içinde $K$ üzerinde derecesi 2 olan bir cisim bulunmadığını gösterin.
:::

::: exercise exr:ftgt-sylow-subfield {level=2}
$L/K$, derecesi $2^km$ ve $m$ tek sayı olan bir Galois genişlemesi olsun. $[E : K] = m$ olan bir ara cisim $E$ bulunduğunu gösterin. Grup $S_4$ ise böyle bir $E$'nin derecesi nedir ve $E$, $K$ üzerinde Galois mıdır?
:::

::: exercise exr:ftgt-lean-card-aut {level=2 lean=true}
Derecesi 6 olan bir Galois genişlemesinin tam olarak 6 otomorfizması olduğunu Lean'de ispatlayın. Bu, @thm:ftgt-galois-equiv teoremindeki (c) koşulunun sayımıdır. `IsGalois.card_aut_eq_finrank` ile yeniden yazın.

```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L]
    [IsGalois K L] (h : Module.finrank K L = 6) :
    Nat.card (L ≃ₐ[K] L) = 6 := by
  sorry
```
:::

::: lean exr:ftgt-lean-card-aut
:::

::: exercise exr:ftgt-dedekind-embeddings {level=3}
$L/K$ sonlu bir genişleme, $M$ bir cisim ve $\sigma_1, \dots, \sigma_n \colon L \to M$, $K$ üzerinde çakışan farklı cisim homomorfizmaları olsun.

1. $\sigma_1, \dots, \sigma_n$ homomorfizmalarının $M$ üzerinde doğrusal bağımsız olduğunu gösterin.
2. @thm:ftgt-artin teoreminin ispatının ilk yarısındaki akıl yürütmeyle $n \leq [L : K]$ olduğunu çıkarın.
:::

::: exercise exr:ftgt-rational-functions {level=3}
$k$ bir cisim ve $L = k(t)$ rasyonel fonksiyonlar cismi olsun. Şu altı ifadenin her biri için $t \mapsto r(t)$ yerine koymasını yapmak
$$ t, \quad 1 - t, \quad \frac{1}{t}, \quad \frac{1}{1 - t}, \quad \frac{t - 1}{t}, \quad \frac{t}{t - 1} $$
$L$'nin $k$ üzerinde altı otomorfizmasını verir ve bunlar $H \cong S_3$ grubunu oluşturur. Şu ifadenin
$$ j = \frac{(t^2 - t + 1)^3}{t^2(t - 1)^2} $$
$H$ tarafından sabit bırakıldığını ve $L^H = k(j)$ olduğunu gösterin. (@thm:ftgt-artin teoremini kullanın ve $k(j)$ üzerinde kökü $t$ olan 6. dereceden bir polinom bulun.)
:::

::: exercise exr:ftgt-normal-closure-core {level=3}
$L/K$ sonlu ve ayrılabilir, $M$ bu genişlemenin bir normal kapanışı, $G = \operatorname{Gal}(M/K)$ ve $H = \operatorname{Gal}(M/L)$ olsun.

1. $M$ cisminin, $\sigma \in G$ için $\sigma(L)$ cisimlerinin bileşik cismi olduğunu gösterin.
2. $\sigma \in G$ için $\sigma H\sigma^{-1}$ eşleniklerinin kesişiminin aşikâr grup olduğunu gösterin.
3. Her iki ifadeyi $\mathbb{Q}$ üzerinde $L = \mathbb{Q}(\sqrt[3]{2})$ için kontrol edin.
:::

::: exercise exr:ftgt-finitely-many-fields {level=3}
1. Sonlu ve ayrılabilir bir $L/K$ genişlemesinin yalnızca sonlu sayıda ara cismi olduğunu gösterin.
2. Sonsuz bir cisim üzerindeki bir vektör uzayının, sonlu sayıda has alt uzayın birleşimi olmadığını gösterin.
3. $K$ sonsuz ise bir $\alpha \in L$ için $L = K(\alpha)$ olduğunu çıkarın.
:::

::: exercise exr:ftgt-galois1846 {level=4 source=galois1846}
Galois, bir denklemin grubunu kökleri arasındaki bağıntılarla tanımladı. $f \in K[x]$ ayrılabilir olsun ve bir parçalanma cismi $L$ içindeki kökleri $\alpha_1, \dots, \alpha_n$ olsun. $P(\alpha_1, \dots, \alpha_n) = 0$ olan her $P \in K[x_1, \dots, x_n]$ polinomu için $P(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)}) = 0$ da oluyorsa, $\{1, \dots, n\}$ kümesinin bir $\pi$ permütasyonuna kabul edilebilir diyelim.

1. Kabul edilebilir permütasyonların, tam olarak köklerin $\sigma \in \operatorname{Gal}(f)$ ile verilen $\pi_\sigma$ permütasyonları olduğunu gösterin.
2. Galois'nın I. Önermesi şunu da ekler: değeri her kabul edilebilir permütasyon altında değişmeyen, köklerin bir rasyonel ifadesi $K$ içindedir. Bunu ispatlayın.
:::

::: exercise exr:ftgt-artin1944 {level=4 source=artin1944}
Artin, bir Galois genişlemesinin ara cisimlerini polinomlarla listeledi. $L/K$ Galois, $L = K(\gamma)$ ve $H$, $\operatorname{Gal}(L/K)$ grubunun bir alt grubu olsun. Şunu tanımlayın:
$$ g_H = \prod_{h \in H}\,(x - h(\gamma)) . $$
$g_H$ polinomunun katsayılarının $K$ üzerinde $L^H$ cismini ürettiğini gösterin. Her ara cisim $m_\gamma$ polinomunun $L[x]$ içindeki bir monik çarpanının katsayılarıyla üretildiği için, $L/K$ genişlemesinin en çok $2^{[L : K]}$ ara cismi olduğunu çıkarın.
:::
