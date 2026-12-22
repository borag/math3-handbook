---
title: Alıştırmalar
source: content/A6-modules/10-semisimple-modules/exercises.md
source_hash: "e45111b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ssm-z12 {level=1}
1. $\mathbb{Z}/12$ modülünü ayrışmaz $\mathbb{Z}$-modüllerinin toplamı olarak yazın. $\mathbb{Z}/4$ modülünün ayrışmaz olduğunu gösterin.
2. $\mathbb{Z}/12$ yarı basit midir? Kaidesini bulun ve $(6)$ için $\mathbb{Z}/12$ içinde bir tümleyen olmadığını gösterin.
3. Basit $\mathbb{Z}/12$-modüllerini izomorfizma farkıyla bulun.
:::

::: exercise exr:ssm-char2 {level=1}
$k$ bir cisim olsun ve $M = k[x]/(x^2 - 1)$ bir $k[x]$-modülü olarak alınsın. $\operatorname{char} k \neq 2$ iken $M$'nin yarı basit olduğunu gösterin ve iki basit direkt toplam terimi bulun. $\operatorname{char} k = 2$ iken $M$'nin yarı basit olmadığını gösterin.
:::

::: exercise exr:ssm-z36 {level=1}
$\mathbb{Z}/36$ ve $\mathbb{Z}/6 \oplus \mathbb{Z}/36$ modüllerinin kaidesini bulun. Her kaideyi izotipik bileşenlerin toplamı olarak yazın.
:::

::: exercise exr:ssm-which-simple {level=1}
Hangi modüllerin basit olduğuna karar verin ve her basit modülün endomorfizma halkasını bulun.

1. $\mathbb{Z}$ üzerinde $\mathbb{Q}$ ve $\mathbb{Q}$ üzerinde $\mathbb{Q}$.
2. $k(t)$ cismi üzerinde $k(t)$ ve $k[t]$ üzerinde $k(t)$.
3. $\mathbb{R}[x]$ üzerinde $\mathbb{R}^2$; burada $x$, $\pi/3$ kadar dönme olarak etki eder.
:::

::: exercise exr:ssm-quaternion-matrix {level=2}
$\mathbb{H}$ gerçek kuaterniyonlar olsun ve $R = M_2(\mathbb{H})$ alınsın.

1. $\mathbb{H}^2$ modülünün basit bir sol $R$-modülü olduğunu gösterin. Gerçek boyutu kaçtır?
2. $\operatorname{End}_R(\mathbb{H}^2)$ halkasını bulun ve $\mathbb{H}$ ile izomorf olduğunu gösterin.
3. $R$'nin gerçek boyutunu ve ${}_R R$ içindeki $\mathbb{H}^2$ kopyalarının sayısını bulun.
:::

::: exercise exr:ssm-q-c4 {level=2}
1. $\mathbb{Q}[C_4]$ halkasını cisimlerin çarpımı olarak yazın ve basit modüllerinin boyutlarını bulun.
2. Aynısını $\mathbb{F}_3[C_4]$ ve $\mathbb{F}_5[C_4]$ için yapın.
3. $\mathbb{F}_2[C_4] \cong \mathbb{F}_2[x]/((x+1)^4)$ olduğunu gösterin ve kaidesini bulun.
:::

::: exercise exr:ssm-f2-dim3 {level=2}
$\mathbb{F}_2$ üzerinde boyutu $3$ olan yarı basit $\mathbb{F}_2[x]$-modüllerini izomorfizma farkıyla sınıflandırın. $8$ sınıf olduğunu gösterin ve her biri için bir matris verin.
:::

::: exercise exr:ssm-no-nilpotent-ideal {level=2}
Bir $I$ sol ideali, bir $n$ için $I^n = 0$ ise nilpotenttir. $R$ yarı basit bir halka olsun.

1. $I$, $R$'nin bir sol ideali olsun. $e^2 = e$ olan bir $e$ elemanı için $I = Re$ olduğunu gösterin. Bir $J$ tümleyenini kullanın ve $e \in I$, $f \in J$ olmak üzere $1 = e + f$ yazın.
2. $R$'nin $0$ dışında nilpotent sol ideali olmadığını sonuçlandırın.
3. $T_2(k)$ ve $\mathbb{Z}/8$ için nilpotent bir sol ideal bulun.
:::

::: exercise exr:ssm-submodules-count {level=2}
1. $p$ bir asal olsun. $(\mathbb{Z}/p)^2$ modülünün tam olarak $p + 3$ alt modülü olduğunu gösterin.
2. $\mathbb{Q}[C_6]$ halkasının tam olarak $16$ alt modülü olduğunu ve her birinin bir ideal olduğunu gösterin.
:::

::: exercise exr:ssm-multiplicities {level=2}
$M = \mathbb{Z}/6 \oplus \mathbb{Z}/10 \oplus \mathbb{Z}/15$ olsun. $M$'yi basit modüllerin direkt toplamı olarak yazın ve izotipik bileşenlerini ve katlılıklarını bulun. $S = \mathbb{Z}/2$ için @prop:ssm-multiplicity önermesini, $2v = 0$ olan $v$ elemanlarını sayarak kontrol edin. $\operatorname{End}_{\mathbb{Z}}(M)$ halkasının mertebesini bulun.
:::

::: exercise exr:ssm-real-blocks {level=3}
$S_1 = \mathbb{R}[x]/(x^2 + 1)$ ve $S_2 = \mathbb{R}[x]/(x - 1)$ olsun, $M = S_1^2 \oplus S_2$ de gerçek boyutu $5$ olan modül olsun.

1. $x$'in $M$ üzerindeki $A$ matrisini, direkt toplam terimlerinin $1, x$ tabanlarından oluşan bir tabanda yazın.
2. @thm:ssm-end-isotypic teoremini kullanarak $\operatorname{End}_{\mathbb{R}[x]}(M) \cong M_2(\mathbb{C}) \times \mathbb{R}$ olduğunu gösterin. $A$ ile değişmeli olan gerçek matrisler uzayının gerçek boyutunu bulun.
3. Bu matrisleri blok matrisler olarak betimleyin.
:::

::: exercise exr:ssm-c2xc2 {level=3}
$G = C_2 \times C_2$ olsun ve üreteçleri $a$ ile $b$ olsun.

1. Halkalar olarak $\mathbb{F}_3[G] \cong \mathbb{F}_3^4$ olduğunu gösterin. $(1 \pm a)(1 \pm b)/4$ elemanlarını kullanın.
2. $\mathbb{F}_2[G]$ halkasının yarı basit olmadığını ve kaidesinin $(1 + a)(1 + b)$ elemanının gerdiği doğru olduğunu gösterin.
:::

::: exercise exr:ssm-socle-essential {level=3}
$M$ sonlu uzunluklu bir modül olsun. $M$'nin $0$ olmayan her $N$ alt modülünün, $\operatorname{soc}(M)$ ile kesişiminin $0$'dan farklı bir alt modül olduğunu gösterin. Bir $f : M \to M'$ dönüşümünün $\operatorname{soc}(M)$ üzerine kısıtlaması birebir ise $f$'nin birebir olduğunu sonuçlandırın. Kaidesi $0$ olan $M \neq 0$ bir $\mathbb{Z}$-modülü bulun.
:::

::: exercise exr:ssm-tensor-split {level=3}
@prop:tnsm-cc önermesini kullanarak $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ halkasının yarı basit olduğunu gösterin. Basit modüllerini bulun ve $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{R}[x]/(x^2)$ $\mathbb{R}$-cebiri ile karşılaştırın.
:::

::: exercise exr:ssm-schur1905 {level=4 source=schur1905}
Schur, grup karakterleri teorisini kendi lemmasına dayandırdı [@schur1905]. $G$ sonlu bir grup, $k = \mathbb{C}$ olsun ve $\rho : G \to \operatorname{GL}_n(\mathbb{C})$, $\mathbb{C}^n$'yi basit bir $\mathbb{C}[G]$-modülü yapan bir homomorfizma olsun.

1. $X$ herhangi bir $n \times n$ matris olsun. $\bar X = \sum_{g \in G} \rho(g) X \rho(g)^{-1}$ matrisinin her $\rho(h)$ ile değişmeli olduğunu gösterin.
2. @prop:ssm-schur-closed önermesini kullanarak $\bar X = (|G| \operatorname{tr} X / n) I$ olduğunu gösterin.
3. İkinci maddeyi, $g \mapsto i$ ile $\mathbb{C}^1$ üzerinde etki eden $C_4$ grubu için kontrol edin.
:::

::: exercise exr:ssm-maschke1899 {level=4 source=maschke1899}
Maschke, sonlu bir grubun karakteristik $0$'daki her temsilinin basit temsillerin toplamı olduğunu ispatladı [@maschke1899]. $G$ sonlu olsun, $k$, $k$ içinde $|G| \neq 0$ olan bir cisim olsun, $V$ bir $k[G]$-modülü ve $W$ bir alt modülü olsun.

1. $\pi : V \to W$, $W$ üzerine $k$-doğrusal bir izdüşüm olsun. $\bar\pi = \frac{1}{|G|} \sum_{g \in G} g \pi g^{-1}$ dönüşümünün $k[G]$-doğrusal ve $W$ üzerine örten olduğunu, $W$ üzerinde de $\pi$'ye eşit olduğunu gösterin.
2. $\ker \bar\pi$ çekirdeğinin $W$'nin bir tümleyeni olduğunu, dolayısıyla $V$'nin yarı basit olduğunu sonuçlandırın.
3. $G = C_2$, $k = \mathbb{F}_2$, $V = k[G]$ ve $W$, $1 + g$ doğrusu olsun. @prop:ssm-f2-c2 önermesine göre olması gerektiği gibi ortalama almanın işe yaramadığını gösterin.
:::

::: exercise exr:ssm-compute {level=2 compute=true}
`examples/A6/semisimple` içindeki `Dims` ve `Test` fonksiyonlarını ya da @alg:ssm-cyclic ile @alg:ssm-test algoritmalarını izleyen kendi programınızı kullanın.

1. $n \leq 30$ için $\mathbb{Q}[C_n]$ halkasının basit direkt toplam terimlerinin boyutlarını listeleyin. Sayılarının $n$'nin bölen sayısı olduğunu kontrol edin.
2. $n \leq 21$ olan $n$ tek sayıları için $\mathbb{F}_2[C_n]$ halkasının basit direkt toplam terimi sayısını listeleyin. Hangi $n$ için bu sayı $2$'dir?
3. Elemanları $\{0, 1\}$ içinde olan $2 \times 2$ matrislerden hangilerinin $\mathbb{Q}$ üzerinde yarı basit bir $V_A$ verdiğine karar verin.
:::

::: exercise exr:ssm-lean {level=2 lean=true}
Mathlib'de `IsSimpleModule R M`, $M$'nin basit bir $R$-modülü olduğunu söyler. Schur lemmasını @thm:ssm-schur biçiminde ispatlayın: basit modüller arasında $0$ olmayan bir dönüşüm birebir ve örtendir.

```lean
example {R M N : Type*} [Ring R] [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    [IsSimpleModule R M] [IsSimpleModule R N] (f : M →ₗ[R] N) (h : f ≠ 0) :
    Function.Bijective f := by
  sorry
```
:::
