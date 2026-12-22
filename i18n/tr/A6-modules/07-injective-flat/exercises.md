---
title: Alıştırmalar
source: content/A6-modules/07-injective-flat/exercises.md
source_hash: "d6349703"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:injf-q-mod-z {level=1}
1. $\mathbb{Q}/\mathbb{Z}$ grubunun bölünebilir olduğunu doğrudan gösterin: $x = a/b$ ve $n \geq 1$ için $ny = x$ olacak şekilde bir $y$ verin.
2. $\mathbb{Q}/\mathbb{Z}$ içinde $10y = 1/3$ denkleminin bütün çözümlerini bulun.
3. $\mathbb{Z}(3^\infty)$ içinde $10y = 1/3$ denkleminin bütün çözümlerini bulun ve @alg:injf-prufer ile karşılaştırın.
:::

::: exercise exr:injf-z-not-divisible {level=1}
1. $f: 2\mathbb{Z} \to \mathbb{Z}/2$, $f(2) = 1$ olan dönüşüm olsun. $f$'nin $\mathbb{Z}$'ye genişlemediğini gösterin.
2. $n \geq 2$ olsun. $\mathbb{Z}/n \oplus \mathbb{Q}$ grubunun bölünebilir olmadığını gösterin.
3. $ny = x$ denkleminin $\mathbb{Z}[1/2]$ içinde çözümü olmayacak şekilde bir $n \geq 1$ ve $x \in \mathbb{Z}[1/2]$ bulun.
:::

::: exercise exr:injf-zp-tensor {level=1}
1. $\mathbb{Z}_{(p)} \otimes \mathbb{Z}/p^k$ grubunu ve $q \neq p$ asal sayısı için $\mathbb{Z}_{(p)} \otimes \mathbb{Z}/q^k$ grubunu bulun.
2. $\mathbb{Z}_{(3)} \otimes (\mathbb{Z}/12 \oplus \mathbb{Z})$ grubunu bulun.
3. $\lambda: \mathbb{Z}/12 \oplus \mathbb{Z} \to (\mathbb{Z}/12 \oplus \mathbb{Z})_{(3)}$ dönüşümünün çekirdeğini bulun.
:::

::: exercise exr:injf-quotient-divisible {level=2}
1. Bölünebilir bir grubun bölüm grubunun bölünebilir olduğunu, bölünebilir grupların direkt toplamlarının ve çarpımlarının da bölünebilir olduğunu gösterin.
2. $\mathbb{R}/\mathbb{Z}$ grubunun ve çarpımsal $\mathbb{C}^\times$ grubunun bölünebilir olduğunu gösterin.
3. Bölünebilir olmayan bir alt grubu bulunan bölünebilir bir grup bulun.
:::

::: exercise exr:injf-prufer-index {level=2}
1. $\mathbb{Z}(p^\infty)$ grubunun, kendisinden başka sonlu indeksli alt grubu olmadığını gösterin.
2. Her $k$ için $\mathbb{Z}(p^\infty)/H_k \cong \mathbb{Z}(p^\infty)$ olduğunu gösterin.
3. $\mathbb{Q}$ grubunun, kendisinden başka sonlu indeksli alt grubu olmadığını gösterin ve sonsuz indeksli, sıfırdan farklı bir alt grup verin.
:::

::: exercise exr:injf-z6 {level=2}
1. $(\mathbb{Z}/6)_{(2)}$, $(\mathbb{Z}/6)_{(3)}$ ve $(\mathbb{Z}/6)_{(5)}$ gruplarını ve her durumda $\lambda$'nın çekirdeğini bulun.
2. $S = \{1, 3, 9, 27, \dots\}$ olsun. $S^{-1}(\mathbb{Z}/6)$ grubunu ve $\lambda$'nın çekirdeğini bulun.
3. $S = \{1, 6, 36, \dots\}$ olsun. $S^{-1}(\mathbb{Z}/6) = 0$ olduğunu gösterin ve $S^{-1}(\mathbb{Z}/6 \oplus \mathbb{Z})$ grubunu bulun.
:::

::: exercise exr:injf-products {level=2}
$R$ bir halka olsun.

1. İnjektif $R$-modüllerin $\prod_i E_i$ çarpımının injektif olduğunu gösterin.
2. İnjektif bir $R$-modülün bir toplam teriminin injektif olduğunu gösterin.
3. $(\mathbb{Q}/\mathbb{Z})^{\mathbb{N}}$ grubunun injektif bir $\mathbb{Z}$-modül olduğunu ve $\mathbb{Q} \oplus \mathbb{Z}$ grubunun injektif olmadığını gösterin.
:::

::: exercise exr:injf-z6-ring {level=2}
$R = \mathbb{Z}/6$ olsun.

1. $R$'nin ideallerini listeleyin ve her $I$ ideali için $R = I \oplus J$ olacak şekilde bir $J$ ideali bulunduğunu gösterin.
2. @thm:injf-baer teoremini kullanarak her $R$-modülün injektif olduğunu gösterin.
3. $\mathbb{Z}/2$ injektif bir $\mathbb{Z}/6$-modül müdür? İnjektif bir $\mathbb{Z}$-modül müdür?
:::

::: exercise exr:injf-local-groups {level=2}
$p$ bir asal sayı olsun.

1. $\lambda: \mathbb{Q} \to \mathbb{Q}_{(p)}$ dönüşümü birebir ve örten olduğu anlamında $\mathbb{Q}_{(p)} = \mathbb{Q}$ olduğunu ve her $q \neq p$ asal sayısı için $\mathbb{Z}(q^\infty)_{(p)} = 0$ olduğunu gösterin.
2. $(\mathbb{Q}/\mathbb{Z})_{(p)} \cong \mathbb{Z}(p^\infty)$ olduğunu gösterin.
3. @prop:injf-localization-exact önermesini kullanarak $\mathbb{Q}/(\mathbb{Z}_{(p)}) \cong \mathbb{Z}(p^\infty)$ olduğunu gösterin. Burada $\mathbb{Z}_{(p)}$, $\mathbb{Q}$'nun bir alt grubudur.
:::

::: exercise exr:injf-zp-not-projective {level=2}
1. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}_{(p)}, \mathbb{Z}) = 0$ ve $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}[1/2], \mathbb{Z}) = 0$ olduğunu gösterin.
2. $\mathbb{Z}_{(p)}$ ve $\mathbb{Z}[1/2]$ gruplarının projektif olmayan düz $\mathbb{Z}$-modüller olduğunu gösterin.
3. $\mathbb{Z}_{(p)}$ grubunun injektif bir $\mathbb{Z}$-modül olmadığını gösterin.
:::

::: exercise exr:injf-compute {level=2 compute=true}
`examples/A6/injflat` içindeki `Divide` ve `Localize` fonksiyonlarını ya da @alg:injf-prufer ile @alg:injf-localize algoritmalarını izleyen kendi programınızı kullanın.

1. $\mathbb{Z}/360$ grubunun her asal sayıdaki yerelleştirmesini bulun ve mertebelerinin çarpımının $360$ olduğunu kontrol edin.
2. $A = \mathbb{Z}/12 \oplus \mathbb{Z}/360 \oplus \mathbb{Z}/2520$ olsun. Her $A_{(p)}$ grubunu bulun ve mertebelerinin çarpımının $A$'nın mertebesi olduğunu kontrol edin.
3. $\mathbb{Z}(2^\infty)$ içinde $12y = 1/8$ denklemini ve $\mathbb{Z}(3^\infty)$ içinde $12y = 1/9$ denklemini çözün.
:::

::: exercise exr:injf-lean {level=2 lean=true}
Mathlib'de `n • r`, $r$'nin $n$ kopyasının toplamıdır ve `nsmul_eq_mul`, bir halkada `n • r = n * r` olduğunu söyler. $\mathbb{Q}$'nun bölünebilir olduğunu ispatlayın: $n \neq 0$ olmak üzere her $ny = q$ denkleminin bir çözümü vardır.

```lean
example : ∀ (q : ℚ) (n : ℕ), n ≠ 0 → ∃ r : ℚ, n • r = q := by
  sorry
```
:::

::: exercise exr:injf-reduced {level=3}
$A$ bir değişmeli grup olsun ve $dA$, $A$'nın bütün bölünebilir alt gruplarının ürettiği alt grup olsun.

1. $dA$'nın bölünebilir olduğunu gösterin. Yani $dA$, $A$'nın en büyük bölünebilir alt grubudur.
2. Bölünebilir tek alt grubu $0$ olan bir $C$ alt grubu için $A = dA \oplus C$ olduğunu gösterin.
3. $A = \mathbb{Q} \oplus \mathbb{Z}/4$ ve $A = \mathbb{Z}(2^\infty) \oplus \mathbb{Z}$ için $dA$ ve $C$ gruplarını bulun.
:::

::: exercise exr:injf-hom-local {level=3}
$R$ değişmeli bir halka, $S$ bir çarpımsal küme, $M$ ve $N$ iki $R$-modül olsun.

1. $f/s \mapsto (m/t \mapsto f(m)/(st))$ kuralının iyi tanımlı bir $\theta: S^{-1}\operatorname{Hom}_R(M, N) \to \operatorname{Hom}_{S^{-1}R}(S^{-1}M, S^{-1}N)$ dönüşümü verdiğini gösterin.
2. $M = R^n$ için $\theta$'nın bir izomorfizma olduğunu gösterin.
3. $R = \mathbb{Z}$, $S = \mathbb{Z} \setminus \{0\}$, $M = \mathbb{Q}$ ve $N = \mathbb{Z}$ için $\theta$'nın örten olmadığını gösterin.
:::

::: exercise exr:injf-flat-local {level=3}
$N$ bir değişmeli grup olsun.

1. $N$'nin ancak ve ancak her $p$ asal sayısı için $N_{(p)}$ burulmasız ise burulmasız olduğunu gösterin.
2. $N$'nin ancak ve ancak her $N_{(p)}$ düz bir $\mathbb{Z}$-modül ise düz bir $\mathbb{Z}$-modül olduğunu sonuç olarak çıkarın.
3. Her $p$ asal sayısı için $(\mathbb{Q}/\mathbb{Z})_{(p)}$'nin düz olmadığını gösterin. Yerelleştirmesi $N_{(p)}$ bir $p$ dışında bütün $p$ için düz olan, düz olmayan bir $N$ grubu bulun.
:::

::: exercise exr:injf-eckmannschopf1953 {level=4 source=eckmannschopf1953}
$E$'nin bir $M$ alt modülü, $E$'nin sıfırdan farklı her alt modülü $M$ ile sıfırdan farklı bir elemanda kesiştiğinde esaslı (essential) alt modüldür. $M$'yi esaslı alt modül olarak içeren injektif bir $E$ modülü, $M$'nin injektif zarfıdır. Eckmann ve Schopf her modülün bir injektif zarfı olduğunu göstermiştir [@eckmannschopf1953].

1. $\mathbb{Q}$'nun $\mathbb{Z}$'nin bir injektif zarfı olduğunu ve $\mathbb{Z}(p^\infty)$'nin, $1 \mapsto 1/p^n$ ile, $\mathbb{Z}/p^n$'nin bir injektif zarfı olduğunu gösterin.
2. $\mathbb{Z}/6$'nın bir injektif zarfını bulun ve $1 \mapsto 1/6$ ile $\mathbb{Q}/\mathbb{Z}$'nin bir injektif zarf olmadığını gösterin.
3. $E$ injektif olmak üzere $M \subseteq E$ olsun. Zorn lemmasını kullanarak $E$'nin $M$'nin bir injektif zarfını içerdiğini gösterin. İpucu: $E$ içinde $M \subseteq K$ olan ve $M$'nin $K$ içinde esaslı olduğu maksimal bir $K$ alın ve $K$'nin $E$'nin bir toplam terimi olduğunu gösterin.
:::

::: exercise exr:injf-baer1940 {level=4 source=baer1940}
Baer, kendilerini içeren her grubun bir toplam terimi olan değişmeli grupların bölünebilir gruplar olduğunu göstermiştir [@baer1940]. Bu alıştırma, bu grupların yapısını bulur. $D$ bölünebilir olsun ve $T$ onun burulma alt grubu olsun.

1. $T$'nin bölünebilir olduğunu ve $V$ bir $\mathbb{Q}$-vektör uzayı olmak üzere $D = T \oplus V$ olduğunu gösterin.
2. $T_p$, mertebesi $p$'nin bir kuvveti olan elemanların alt grubu olmak üzere $T = \bigoplus_p T_p$ olduğunu ve her $T_p$'nin bölünebilir olduğunu gösterin.
3. $T_p[p] = \{x \in T_p : px = 0\}$, $\mathbb{Z}/p$ üzerinde bir vektör uzayı olsun ve $B$ bir tabanı olsun. $T_p \cong \bigoplus_{B} \mathbb{Z}(p^\infty)$ olduğunu gösterin.
4. $D$'nin $\mathbb{Q}$ kopyalarının ve Prüfer gruplarının bir toplamı olduğunu ve her birinin kopya sayısının $D$ tarafından belirlendiğini sonuç olarak çıkarın.
:::

::: exercise exr:injf-lambek1964 {level=4 source=lambek1964}
1. $R$ değişmeli ve $N$ bir $R$-modül olsun. $N$'nin ancak ve ancak her injektif $R$-modül $E$ için $\operatorname{Hom}_R(N, E)$ injektif ise düz olduğunu gösterin.
2. $R$ herhangi bir halka ve $N$ bir sol $R$-modül olsun. $N$'nin ancak ve ancak $N^+$ injektif bir sağ $R$-modül ise düz olduğunu gösterin. Bu, Lambek teoremidir [@lambek1964].
3. $R = \mathbb{Z}/4$ üzerinde $(\mathbb{Z}/2)^+ \cong \mathbb{Z}/2$'nin injektif olmadığını gösterin ve @chk:injf-flat ile karşılaştırın.
:::
