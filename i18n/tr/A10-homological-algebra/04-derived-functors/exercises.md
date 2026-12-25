---
title: "Alıştırmalar"
source: content/A10-homological-algebra/04-derived-functors/exercises.md
source_hash: "e925e97e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:drvf-exact {level=1}
Değişmeli gruplar üzerinde $F(M) = M \otimes_{\mathbb{Z}} \mathbb{Q}$ olsun. Bütün $R^iF(\mathbb{Z})$'leri $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ çözülümünden hesaplayın ve iki yandan tam funktörler için genel kuralla karşılaştırın.
:::

::: exercise exr:drvf-injective {level=1}
$F$ soldan tam olsun.

1. İnjektif bir $I$ nesnesi için $R^iF(I)$'yı tanımdan hesaplayın.
2. $A \oplus A'$, $F$-asiklik olsun. $A$'nın $F$-asiklik olduğunu gösterin.
:::

::: exercise exr:drvf-constant-tower {level=1}
$M$ bir modül olsun. Bütün $M_n = M$ olan kulenin $\lim$'ini ve $R^1\lim$'ini, önce bütün geçiş dönüşümleri $1$, sonra bütün geçiş dönüşümleri $0$ iken bulun.
:::

::: exercise exr:drvf-flasque-sections {level=1}
$\mathcal{F}$, $X$ üzerinde gevşek bir demet olsun.

1. $U \subseteq V$ açık olsun. $\mathcal{F}(V) \to \mathcal{F}(U)$'nun örten olduğunu gösterin.
2. $s \in \mathcal{F}(U)$ ve $t \in \mathcal{F}(V)$, $U \cap V$ üzerinde uyuşsun. $X$ üzerindeki bir kesitin ikisini de genişlettiğini gösterin.
:::

::: exercise exr:drvf-hom {level=2}
$n \geq 1$ ve değişmeli gruplar üzerinde $F(M) = \operatorname{Hom}(\mathbb{Z}/n \oplus \mathbb{Z}, M)$ olsun. Bütün $R^iF(M)$'leri bulun.
:::

::: exercise exr:drvf-shifting {level=2}
@prop:drvf-shifting önermesini ispatlayın.
:::

::: exercise exr:drvf-mittag-leffler {level=2}
@prop:drvf-mittag-leffler önermesini ispatlayın. (İpucu: $M'_n \subseteq M_n$, büyük $k$ için $M_k$'nin görüntüsü olsun. $M'$ ve $M/M'$ kulelerini birbiri ardınca ele alın.)
:::

::: exercise exr:drvf-skyscraper {level=2}
Bir $x_\ast E$ gökdelen demetinin gevşek olduğunu gösterin. Buradan her $i$ için $H^i(X, x_\ast E)$'yi, $x$ noktası kapalı olmadığında da, çıkarın.
:::

::: exercise exr:drvf-irreducible {level=2}
Boş olmayan bir uzayın boş olmayan herhangi iki açık alt kümesi kesişiyorsa bu uzay indirgenemezdir. İndirgenemez bir uzay üzerindeki bir sabit demetin gevşek olduğunu gösterin. $H^i(X, A)$ nedir?
:::

::: exercise exr:drvf-discrete {level=2}
$X$ ayrık bir uzay olsun. Her $\mathcal{F}$ değişmeli grup demeti için $H^i(X, \mathcal{F})$'yi bulun.
:::

::: exercise exr:drvf-figure-eight {level=3}
$X \subseteq \mathbb{R}^2$, tek bir noktada kesişen iki çemberin birleşimi olsun. Her $i$ için $H^i(X, \mathbb{Z})$'yi hesaplayın. Tek bir noktadan geçen ve başka hiçbir yerde kesişmeyen $n$ çember için yanıt nedir?
:::

::: exercise exr:drvf-finite-dimensional {level=3}
1. Sonlu boyutlu vektör uzaylarının bir kulesi için, doğrusal dönüşümler ne olursa olsun, $R^1\lim = 0$ olduğunu gösterin.
2. $C$, geçiş dönüşümleri örten olan, vektör uzayı komplekslerinin bir kulesi olsun ve bütün $H^i(C_n)$'ler sonlu boyutlu olsun. $H^i(\lim C_n) \cong \lim H^i(C_n)$ olduğunu gösterin.
3. Boyutu sayılabilir vektör uzaylarının, dönüşümleri birebir ve $R^1\lim \neq 0$ olan bir kulesini bulun.
:::

::: exercise exr:drvf-extension-by-zero {level=3}
$U \subseteq X$ açık, kapalı tümleyeni $i\colon Z \to X$ olsun ve $\mathcal{F}$, $X$ üzerinde bir değişmeli grup demeti olsun. $j_!(\mathcal{F}|_U)$, $\mathcal{F} \to i_\ast(\mathcal{F}|_Z)$'nin çekirdeği olsun.

1. $0 \to j_!(\mathcal{F}|_U) \to \mathcal{F} \to i_\ast(\mathcal{F}|_Z) \to 0$'ın tam olduğunu gösterin ve ilk demetin saplarını bulun.
2. Bunun uzun tam dizisini $H^n(X, \mathcal{F})$ ve $H^n(Z, \mathcal{F})$ gruplarıyla yazın.
3. $X = [0, 1]$, $U = (0, 1)$ ve $\mathcal{F} = \underline{\mathbb{Z}}$ olsun. $H^1(X, j_!(\mathcal{F}|_U)) \cong \mathbb{Z}$ olduğunu gösterin ve bunu $H^1(U, \mathbb{Z})$ ile karşılaştırın.
:::

::: exercise exr:drvf-products {level=3}
$\mathcal{A}$ ve $\mathcal{B}$'de çarpımlar bulunsun, çarpımlar ikisinde de tamlığı korusun ve $\mathcal{A}$'da yeterince injektif nesne bulunsun. $F\colon \mathcal{A} \to \mathcal{B}$ soldan tam olsun ve $F$'nin çarpımlarla değişmeli olduğunu varsayın. $R^iF(\prod_j A_j) \cong \prod_j R^iF(A_j)$ olduğunu gösterin. $\mathcal{A}$'da çarpımlar tamlığı korumuyorsa hangi adım geçersiz olur?
:::

::: exercise exr:drvf-countable {level=4 source=gray1966}
$M$, sayılabilir değişmeli grupların, Mittag-Leffler koşulunu sağlamayan bir kulesi olsun.

1. $R^1\lim M_n$'den $R^1\lim A_k$ üzerine örten bir dönüşüm bulunacak biçimde, sayılabilir bir $G$ grubu ve alt grupların hiçbir zaman sabit olmayan, azalan bir $G \supseteq A_1 \supseteq A_2 \supseteq \cdots$ zinciri olduğunu gösterin.
2. $R^1\lim A_k$'nin $G \to \lim G/A_k$'nin koçekirdeği olduğunu ve sayılamaz olduğunu gösterin. Demek ki sayılabilir değişmeli grupların bir kulesinin $R^1\lim$'i ya $0$'dır ya da sayılamazdır.
3. Proje. $R^1\lim$'i, değişmeli olması gerekmeyen grupların kuleleri için, $\prod G_n$'nin kendi üzerindeki bir etkisinin yörüngeleri olarak bir küme biçiminde tanımlayın. İspatın ne kadarı geriye kalır?
:::

::: exercise exr:drvf-directed {level=4 source=mitchell1973}
$I$ yönlü bir küme olsun. $I$ üzerinde bir ters sistem, bir $M\colon I^{\mathrm{op}} \to \mathsf{Ab}$ funktörüdür. Böyle sistemlerin kategorisinde yeterince injektif nesne vardır.

1. $I$'nın bir en büyük elemanı olsun. $i > 0$ için $R^i\lim = 0$ olduğunu gösterin.
2. $i_0 \leq i_1 \leq \cdots$, $I$'da, $I$'nın her elemanı bir $i_n$'nin altında olacak biçimde bir dizi olsun. Diziye kısıtlamanın iki yandan tam olduğunu ve iki yandan tam bir sol eşleniği olduğunu gösterin. Buradan $i \geq 2$ için $R^i\lim = 0$ olduğunu çıkarın.
3. Proje. Mitchell, $R^i\lim$'in sıfırdan farklı olabildiği son derecenin, 2\. maddedeki dizi gibi bir alt kümenin en küçük $\aleph_n$ büyüklüğüne nasıl bağlı olduğunu gösterir. İspatını okuyun. İspat, büyüklüğü sürekliliğin büyüklüğü olan indis kümeleri hakkında ne söyler?
:::

::: exercise exr:drvf-compute-finite {level=2 compute=true}
En çok dört noktası olan her $X$ topolojik uzayı için $H^i(X, \mathbb{F}_2)$'yi hesaplayın. Önce, açık komşulukları aynı olan iki noktanın yerine tek bir nokta konabileceğini gösterin. Sonra kısmi sıralamaları listeleyin ve @alg:drvf-finite-space algoritmasını kullanın. Hangi uzaylar için pozitif dereceli bir grup $0$ değildir?
:::

::: exercise exr:drvf-lean-zero {level=2 lean=true}
Mathlib $R^iF$'yi `F.rightDerived i` diye yazar. Soldan tam bir funktör için $R^0F$'nin $F$ olduğunu gösterin.

```lean
import Mathlib

open CategoryTheory

example {C D : Type*} [Category C] [Category D] [Abelian C] [Abelian D]
    [EnoughInjectives C] (F : C ⥤ D) [F.Additive]
    [Limits.PreservesFiniteLimits F] :
    Nonempty (F.rightDerived 0 ≅ F) := by
  sorry
```
:::

::: lean exr:drvf-lean-zero
:::
