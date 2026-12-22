---
title: Alıştırmalar
source: content/A6-modules/03-projective-modules/exercises.md
source_hash: "9832885e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:proj-z2-z4 {level=1}
$R = \mathbb{Z}/4$ olsun ve $p: R \to \mathbb{Z}/2$, $n \mapsto n \bmod 2$ indirgemesi olsun. Bu, $R$-modüllerinin $\mathbb{Z}/2$ üzerine bir homomorfizmasıdır.

1. $\ker p = 2R = \{0, 2\}$ olduğunu ve $R$-modülleri olarak $2R \cong \mathbb{Z}/2$ olduğunu gösterin.
2. $p$'nin kesiti olmadığını gösterin: $ps = \mathrm{id}$ olacak biçimde bir $s: \mathbb{Z}/2 \to R$ homomorfizması yoktur. (İpucu: $s(1)$, $2s(1) = 0$ eşitliğini sağlamalıdır.)
3. $\mathbb{Z}/2$'nin, serbest $R$ modülünün bir alt modülü olduğu hâlde $\mathbb{Z}/4$ üzerinde projektif olmadığını çıkarın.
:::

::: exercise exr:proj-z2-z6 {level=1}
1. $R = \mathbb{Z}/6$ üzerinde $R \to \mathbb{Z}/2$ indirgemesinin bir kesitini bulun ve $\mathbb{Z}/2$'nin projektif bir $R$-modülü olduğunu gösterin.
2. $R = \mathbb{Z}/12$ üzerinde $9$'un idempotent olduğunu ve $9R \cong \mathbb{Z}/4$ olduğunu gösterin. $\mathbb{Z}/4$, $\mathbb{Z}/12$ üzerinde projektif midir?
3. $\mathbb{Z}/2$, $\mathbb{Z}/12$ üzerinde projektif midir?
:::

::: exercise exr:proj-zn-not-projective {level=1}
$n \geq 2$ olsun. $\mathbb{Z}/n$'nin projektif bir $\mathbb{Z}$-modülü olmadığını üç yolla gösterin.

1. @thm:proj-equivalent içindeki biçim 2 ile, $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ dizisini kullanarak.
2. @thm:proj-pid-free ile.
3. Tanımla: $\mathbb{Z}/n$ üzerindeki birim dönüşümün $\mathbb{Z} \to \mathbb{Z}/n$ üzerinden kaldırılamadığını gösterin, çünkü her $\mathbb{Z}/n \to \mathbb{Z}$ homomorfizması $0$'dır.
:::

::: exercise exr:proj-trace-rank {level=1}
$e = \begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & 3 \\ 0 & 0 & 0 \end{pmatrix}$ olsun ve $\mathbb{Q}^3$ sütunları üzerinde etki etsin.

1. $e^2 = e$ olduğunu kontrol edin ve $e$'nin izini ve rankını bulun.
2. $e$'nin görüntüsünü ve çekirdeğini bulun.
3. $g^{-1}eg = \operatorname{diag}(1, 1, 0)$ olacak biçimde tersinir bir $g$ bulun.
4. $e$'nin elemanlarını $2$ modülünde indirgeyin. Sonuç $\mathbb{F}_2$ üzerinde idempotent midir ve orada izi ile rankı nedir?
:::

::: exercise exr:proj-sum-projective {level=1}
1. $R = \mathbb{Z}/6$ üzerinde, iki toplam terimi de serbest olmadığı hâlde $3R \oplus 4R$'nin serbest olduğunu gösterin.
2. $\mathbb{Z}$ üzerinde $\mathbb{Z} \oplus \mathbb{Z}/2$'nin projektif olmadığını gösterin.
3. $S = M_2(k)$ üzerinde, $V = k^2$ sütunlar modülü olmak üzere $V \oplus V$'nin rankı $1$ olan serbest modül olduğunu gösterin.
:::

::: exercise exr:proj-rank-one-q {level=2}
$e = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in M_2(\mathbb{Q})$ olsun.

1. $e$'nin ancak ve ancak $d = 1 - a$ ve $a(1 - a) = bc$ ise rankı $1$ olan bir idempotent olduğunu gösterin. (İpucu: @prop:proj-trace-rank önermesini ve $e^2 - (\operatorname{tr} e)e + (\det e)I = 0$ özdeşliğini kullanın.)
2. Rankı $1$ olan ve $a = 0$ koşulunu sağlayan idempotentleri listeleyin.
3. $M_2(\mathbb{Q})$ içinde rankı $1$ olan herhangi iki idempotentin eşlenik olduğunu gösterin ve $g^{-1}\begin{pmatrix} 0 & 1 \\ 0 & 1 \end{pmatrix}g = \operatorname{diag}(1, 0)$ olacak biçimde bir $g$ bulun.
:::

::: exercise exr:proj-q-not-projective {level=2}
$\mathbb{Q}$'nun projektif bir $\mathbb{Z}$-modülü olmadığını gösterin. (İpucu: $\mathbb{Q}$, tabanı $(b_j)$ olan bir $F$ serbest modülünün direkt toplam terimi ise, $x = 1$'in $F$ içindeki görüntüsünü $\sum c_j b_j$ olarak yazın. Her $t \geq 1$ için $x = 2^t y_t$ olacak biçimde bir $y_t \in \mathbb{Q}$ elemanı olduğunu kullanın.)
:::

::: exercise exr:proj-triangular {level=2}
$R = T_2(k)$, bir $k$ cismi üzerindeki üst üçgen $2 \times 2$ matrislerin halkası olsun.

1. $R = Re_{11} \oplus Re_{22}$ olduğunu gösterin ve iki toplam teriminin $k$ üzerindeki boyutlarını bulun.
2. İki toplam teriminin de serbest olmadığını ve birbirine izomorf olmadığını gösterin.
3. $S_2 = k$ olsun ve $\begin{pmatrix} a & b \\ 0 & d \end{pmatrix}$ matrisi $d$ ile çarpma olarak etki etsin. $S_2$'nin $Re_{22}$'nin bir bölüm modülü olduğunu ve projektif olmadığını gösterin. (İpucu: bir kesit $1$'i $Re_{22}$ içinde $kv$ bir alt modül olacak biçimde bir $v$ elemanına götürürdü.)
:::

::: exercise exr:proj-length-two {level=2}
$R$ değişmeli olsun ve $(a_1, a_2)$, $a_1b_1 + a_2b_2 = 1$ olan bir unimodüler satır olsun.

1. $(a_1\ a_2): R^2 \to R$ dönüşümünün çekirdeğinin $(-a_2, a_1)$ tabanıyla serbest olduğunu gösterin. (İpucu: çekirdekteki $(u, v)$ için $t = b_1v - b_2u$ alın.)
2. $\begin{pmatrix} a_1 & a_2 \\ -b_2 & b_1 \end{pmatrix}$ matrisinin tersinir olduğunu, yani satırın tersinir bir matrisin ilk satırı olduğunu gösterin.
3. Madde 1 ve madde 2'yi $\mathbb{Q}[x]$ üzerindeki $(1 + x, x)$ satırına uygulayın.
:::

::: exercise exr:proj-resolve-z4 {level=2}
$R = \mathbb{Z}/4$ olsun.

1. İndirgemeden sonraki her dönüşüm $2$ ile çarpma olmak üzere $\cdots \xrightarrow{2} R \xrightarrow{2} R \xrightarrow{2} R \to \mathbb{Z}/2 \to 0$ dizisinin $\mathbb{Z}/2$'nin bir serbest çözülümü olduğunu gösterin.
2. $\mathbb{Z}/2$'nin, sonlu üreteçli serbest $R$-modüllerinden oluşan sonlu uzunlukta bir serbest çözülümü olmadığını gösterin. (İpucu: @lem:exsq-alternating-product.)
:::

::: exercise exr:proj-compute-ideal {level=2 compute=true}
$R = \mathbb{Z}[\sqrt{-5}]$ ve $Q = (3, 1 + \sqrt{-5})$ olsun.

1. $Q = \{a + b\sqrt{-5} : a \equiv b \pmod 3\}$ olduğunu gösterin.
2. $\psi(r, s) = 3r + (1 + \sqrt{-5})s$ ve $\varphi(x) = \bigl(x, \tfrac{-1 + \sqrt{-5}}{3}x\bigr)$ olsun. $\varphi$'nin $Q$'yu $R^2$ içine götürdüğünü ve $\psi\varphi = \mathrm{id}_Q$ olduğunu gösterin.
3. $\varphi\psi$ dönüşümünün $e$ matrisini bulun ve `examples/A6/projective` ile ya da kendi programınızla $e^2 = e$, $\operatorname{tr} e = 1$ olduğunu ve $e$'nin rankının $1$ olduğunu kontrol edin.
4. $e$'yi @eq:proj-ideal-idempotent içindeki idempotentle karşılaştırın.
:::

::: exercise exr:proj-lean-projective {level=2 lean=true}
Mathlib'de `Module.Projective R P`, $P$'nin projektif bir $R$-modülü olduğunu söyler ve `Module.Projective.of_free` örneği her serbest modülü projektif yapar. $\mathbb{Z}^2$'nin projektif bir $\mathbb{Z}$-modülü olduğunu ispatlayın.

```lean
example : Module.Projective ℤ (ℤ × ℤ) := by
  sorry
```
:::

::: exercise exr:proj-dual-basis {level=3}
Bir sol $R$-modülü $P$'nin ancak ve ancak şu koşul sağlanırsa projektif olduğunu gösterin: bir $J$ kümesindeki her $j$ için öyle $x_j \in P$ elemanları ve $f_j: P \to R$ homomorfizmaları vardır ki her $x \in P$ için yalnızca sonlu sayıda $f_j(x)$ sıfırdan farklıdır ve $x = \sum_j f_j(x)x_j$ olur. @sec:proj-ideal içindeki $I$ ideali için böyle $x_1$, $x_2$, $f_1$, $f_2$ bulun.
:::

::: exercise exr:proj-ideal-three {level=3}
$R = \mathbb{Z}[\sqrt{-5}]$, $I = (2, 1 + \sqrt{-5})$ ve $Q = (3, 1 + \sqrt{-5})$ olsun.

1. $Q$'nun esas olmadığını gösterin.
2. $x \mapsto \frac{1 + \sqrt{-5}}{2}x$ dönüşümünün $I$'yı $Q$ üzerine götürdüğünü gösterin ve $R$-modülleri olarak $I \cong Q$ olduğunu çıkarın.
3. $Q$'nun projektif olduğunu ve serbest olmadığını çıkarın.
:::

::: exercise exr:proj-not-projective-m {level=3}
$k$ bir cisim, $R = k[x, y]$ olsun ve $\mathfrak{m} = (x, y)$ olsun. Bir $R$-modülü $M$ için $M/\mathfrak{m}M$ bölüm modülü, $k = R/\mathfrak{m}$ üzerinde bir vektör uzayıdır.

1. $\dim_k R^n/\mathfrak{m}R^n = n$ ve $\dim_k \mathfrak{m}/\mathfrak{m}^2 = 2$ olduğunu gösterin.
2. $(M \oplus N)/\mathfrak{m}(M \oplus N) \cong M/\mathfrak{m}M \oplus N/\mathfrak{m}N$ olduğunu gösterin.
3. @thm:proj-koszul teoremini kullanarak, $\mathfrak{m}$ projektif olsaydı $R^2 \cong \mathfrak{m} \oplus R$ olacağını gösterin. $\mathfrak{m}$'nin, $R$'nin bir alt modülü olduğu hâlde projektif olmadığını çıkarın.
:::

::: exercise exr:proj-conjugate {level=3}
$e, f \in M_n(R)$ idempotent olsun ve $R^n e \cong R^n f$ ile $R^n(1 - e) \cong R^n(1 - f)$ olsun.

1. İki izomorfizmayı birleştirerek birebir örten bir $\theta: R^n \to R^n$ homomorfizması elde edin ve tersinir bir $g \in M_n(R)$ için $\theta(u) = ug$ olduğunu gösterin.
2. $eg = gf$ olduğunu, yani $f = g^{-1}eg$ olduğunu gösterin.
3. @prop:proj-trace-rank önermesinin son cümlesini çıkarın.
:::

::: exercise exr:proj-kaplansky {level=4 source=kaplansky1958}
Bir $R$ değişmeli halkasında tersinir olmayan elemanlar bir $\mathfrak{m}$ ideali oluşturuyorsa $R$'ye yerel denir. $R$ yerel olsun ve $k = R/\mathfrak{m}$ olsun.

1. $R$ için Nakayama lemmasını ispatlayın: $M$ sonlu üreteçli bir $R$-modülü ve $M = \mathfrak{m}M$ ise $M = 0$'dır. (İpucu: en kısa bir $m_1, \dots, m_n$ üreteç listesi alın ve $r_i \in \mathfrak{m}$ olmak üzere $m_1 = r_1m_1 + \cdots + r_nm_n$ yazın; o zaman $1 - r_1$ tersinirdir.)
2. $P$ sonlu üreteçli ve projektif olsun ve $x_1, \dots, x_n \in P$ elemanları $P/\mathfrak{m}P$'nin $k$ üzerindeki bir tabanına gitsin. $x_1, \dots, x_n$'nin $P$'yi ürettiğini gösterin.
3. $p: R^n \to P$, $e_i$'yi $x_i$'ye göndersin. $R^n \cong P \oplus \ker p$ olduğunu gösterin ve madde 1 ile $k$ üzerindeki boyutları kullanarak $\ker p = 0$ olduğunu gösterin. Yani $P$ serbesttir.
4. $\mathbb{Z}/4$ ve $k[x]/(x^2)$'nin yerel olduğunu gösterin ve @exr:proj-z2-z4 içindeki madde 3'ü bir kez daha çıkarın.
:::

::: exercise exr:proj-unimodular-completion {level=4 source=suslin1976}
$R$ değişmeli olsun ve $a = (a_1, \dots, a_n)$ unimodüler bir satır olsun.

1. $a$'nın, tersinir bir $g \in M_n(R)$ matrisinin ilk satırı olduğunu varsayın. $a: R^n \to R$ dönüşümünün çekirdeğinin $g^{-1}e_2, \dots, g^{-1}e_n$ tabanıyla serbest olduğunu gösterin.
2. @prop:proj-sphere içindeki halka üzerinde $(x, y, z)$ satırının tersinir bir $3 \times 3$ matrisin ilk satırı olmadığını çıkarın.
3. $a_1b_1 + a_2b_2 = 1$ olsun. $\begin{pmatrix} a_1 & a_2 & a_3 \\ -b_2 & b_1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$ matrisinin determinantının $1$ olduğunu gösterin.
4. @thm:proj-quillen-suslin teoremini kullanarak $k[x_1, \dots, x_m]$ üzerindeki her unimodüler satırın tersinir bir matrisin ilk satırı olduğunu gösterin.
:::
