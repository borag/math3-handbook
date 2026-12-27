---
title: "Alıştırmalar"
source: content/A10-homological-algebra/13-total-derived-functors/exercises.md
source_hash: "04887d88"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tdrf-integers {level=1}
Değişmeli grupların her $C$ kompleksi için $\mathbf{R}\operatorname{Hom}(\mathbb{Z}, C) \cong C$ olduğunu gösterin.
:::

::: exercise exr:tdrf-coprime {level=1}
$\mathbb{Z}/2 \otimes^{\mathbf{L}} \mathbb{Z}/3 = 0$ ve $\mathbf{R}\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/3) = 0$ olduğunu gösterin.
:::

::: exercise exr:tdrf-exact {level=1}
$F\colon \mathcal{A} \to \mathcal{B}$ iki yandan tam olsun. Bütün komplekslerin $F$'ye uyarlanmış bir sınıf olduğunu gösterin ve $\mathbf{R}F$ ile $\eta$'yı bulun.
:::

::: exercise exr:tdrf-dual-free {level=1}
$0$ derecesindeki $R^n$ sol modülünün dualini ve $R$'nin $e^2 = e$ olan bir $e$ elemanı için $Re$'nin dualini bulun.
:::

::: exercise exr:tdrf-rational {level=2}
$C$ değişmeli grupların bir kompleksi olsun. $H^i(\mathbb{Q} \otimes^{\mathbf{L}} C) \cong \mathbb{Q} \otimes H^i(C)$ olduğunu gösterin. $C \to \mathbb{Q} \otimes^{\mathbf{L}} C$ ne zaman $\mathsf{D}(\mathbb{Z})$'de bir izomorfizmadır?
:::

::: exercise exr:tdrf-profinite {level=2}
$\widehat{\mathbb{Z}}$, $\mathbb{Z}/n$ gruplarının limiti olmak üzere, $\mathbf{R}\operatorname{Hom}(\mathbb{Q}/\mathbb{Z}, \mathbb{Z}) \cong \widehat{\mathbb{Z}}[-1]$ olduğunu gösterin.
:::

::: exercise exr:tdrf-adjoint-check {level=2}
Değişmeli gruplar üzerinde $F = \mathbb{Z}/2 \otimes -$ ve $G = \operatorname{Hom}(\mathbb{Z}/2, -)$ olsun. $A = \mathbb{Z}/2$ ve $B = \mathbb{Z}/2$ için ve $A = \mathbb{Z}/2$ ve $B = \mathbb{Z}/2[1]$ için @eq:tdrf-adjoint-pair izomorfizmasının iki tarafını da hesaplayın.
:::

::: exercise exr:tdrf-base-change {level=2}
@prop:tdrf-base-change önermesini ispatlayın. (Madde 3 için ipucu: $S$ üzerinde K-projektif $E \to N$ ve $R$ üzerinde $Q \to E$ ile $R'$ $R$-modülünün serbest bir çözülümünü alın.)
:::

::: exercise exr:tdrf-progenerator {level=2}
$n \geq 1$ olmak üzere $R^n$'nin bir eğme modülü olduğunu gösterin. $S$'yi ve $\Phi$'yi bulun.
:::

::: exercise exr:tdrf-k0 {level=2}
Türetilmiş denk halkaların mükemmel komplekslerinin $K_0$ gruplarının izomorf olduğunu gösterin. $n$ basit modülü olan sonlu boyutlu bir cebir için bu grubun $\mathbb{Z}^n$ olduğunu gösterin.
:::

::: exercise exr:tdrf-center {level=3}
$T$, $R$ üzerinde bir eğme modülü ve $S = \operatorname{End}_R(T)^{\mathrm{op}}$ olsun. $R$ ve $S$'nin merkezlerinin izomorf olduğunu gösterin. (İpucu: önce, @def:tdrf-tilting tanımının 3. koşuluna uygulanan $\operatorname{Hom}_R(-, T)$ ile, $R$'nin $T$'nin $S$-doğrusal endomorfizmalarının halkası olduğunu gösterin.)
:::

::: exercise exr:tdrf-five {level=3}
$R$, @ex:tdrf-opening içindeki cebir olsun. $i' \leq i - 1 \leq j' < j$ ise $\operatorname{Ext}^1_R([i, j], [i', j']) = k$ olduğunu, aksi durumda $0$ olduğunu gösterin. $R$'nin, farklı ayrışmaz modüllerin toplamı olan tam olarak beş eğme modülü olduğunu çıkarın. Endomorfizma cebirlerini bulun.
:::

::: exercise exr:tdrf-duality-groups {level=3}
$C$, değişmeli grupların, kohomolojisi sonlu üreteçli olan ve yalnızca sonlu sayıda grubu $0$'dan farklı olan bir kompleksi olsun. $C \cong C^{\vee\vee}$ ve $H^n(C^\vee) \cong \operatorname{Hom}(H^{-n}(C), \mathbb{Z}) \oplus \operatorname{Ext}^1(H^{1-n}(C), \mathbb{Z})$ olduğunu gösterin.
:::

::: exercise exr:tdrf-global-dimension {level=3}
$R$ ve $S$, aralarında $k$-doğrusal bir türetilmiş denklik bulunan sonlu boyutlu $k$-cebirleri olsun. $\operatorname{gl.dim} R$'nin ancak ve ancak $\operatorname{gl.dim} S$ sonlu ise sonlu olduğunu gösterin. (İpucu: hangi $X$'ler için, bütün mükemmel $P$'ler için $\sum_n \dim \operatorname{Hom}(P, X[n]) < \infty$'dur?)
:::

::: exercise exr:tdrf-broue {level=4 source=broue1990}
$G$, değişmeli bir $P$ Sylow $p$-alt grubu olan sonlu bir grup olsun. Broué'nin sanısı, $G$'nin ve $P$'nin normalleyeninin esas bloklarının, karakteristiği $p$ olan büyük bir cisim üzerinde, türetilmiş kategorilerinin denk olduğunu söyler. $G = A_5$ ve $p = 2$ olsun, dolayısıyla normalleyen $A_4$'tür. İki esas bloğun basit modüllerini sayın ve @exr:tdrf-k0 ile karşılaştırın.
:::

::: exercise exr:tdrf-two-enhancements {level=4 source=rizzardovandenbergh2019}
$K$, $k$ cismini içeren bir cisim olsun ve $F = K[t, t^{-1}]$ olsun; $t$'nin derecesi çift bir $n > 0$ sayısıdır. $\mathcal{T}$, sonlu ranklı dereceli $F$-modüllerin kategorisi olsun. $\mathcal{T}$'deki her modülün serbest olduğunu ve $\mathcal{T}$'nin, alışılmış kaydırmayla yalnız bir üçgenlenmiş yapısı olduğunu gösterin. Anılan makale, bazı $K$'ler için, $\mathcal{T}$'nin $k$ üzerinde doğrusal olan iki farklı zenginleştirmesini bulur. İki zenginleştirmede $F$'nin endomorfizmalarının komplekslerinin ortak yanı nedir?
:::

::: exercise exr:tdrf-dimensions {level=2 compute=true}
$R$ üzerindeki altı modülün ve $R/ke_{13}$ üzerindeki beş modülün bütün çiftleri için $\operatorname{Ext}^i(M, N)$'nin boyutlarını bulmak üzere @alg:tdrf-quiver algoritmasını kullanın. Birinci tablodan $T$'nin 2. koşulu sağladığını kontrol edin.
:::

::: exercise exr:tdrf-lean {level=2 lean=true}
$F$'nin sağdan iki toplam türetilmiş funktörünün izomorf olduğunu Mathlib ile Lean'de ifade edin ve ispatlayın. `Functor.IsRightDerivedFunctor` sınıfını kullanın.
:::

::: lean exr:tdrf-lean
:::
