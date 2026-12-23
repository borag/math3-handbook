---
title: Alıştırmalar
source: content/F2-logic/11-incompleteness/exercises.md
source_hash: "0176a7a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:inc-code {level=1}
1. $\forall x \, (x = x)$, $0 < S(0)$ ve $(\bot \to \bot)$ formüllerinin resmî dizgilerini ve Gödel numaralarını asal kuvvetlerin çarpımı olarak yazın.
2. $2^3 \cdot 3^{10} \cdot 5^{13} \cdot 7^{13}$ Gödel numarasına sahip formül hangisidir?
:::

::: exercise exr:inc-decode {level=1}
Her sayı için şunlara karar verin: bir dizinin kodu mu, bir sembol dizgisinin Gödel numarası mı, bir formülün Gödel numarası mı? Formül varsa adını söyleyin.

1. $72$
2. $100$
3. $108$
4. $2 \cdot 3$
5. $2^{10} \cdot 3^{18} \cdot 5^{13}$
:::

::: exercise exr:inc-beta-values {level=1}
1. $i = 0, 1, 2, 3$ için $\beta(1000, 3, i)$ değerini hesaplayın.
2. $i = 0, \dots, 4$ için $\beta(763\,101, 6, i)$ değerinin $3, 1, 4, 1, 5$ olduğunu kontrol edin.
3. Her $c$ ve $i$ için $\beta(c, 0, i) = 0$ olduğunu gösterin.
:::

::: exercise exr:inc-injective {level=2}
@def:inc-godel-number tanımını değiştirin ve $a_i + 1$ yerine $a_i$ üssünü kullanın.

1. $(1)$ ve $(1, 0)$ dizilerinin bu durumda aynı koda sahip olduğunu gösterin.
2. Yeni kodun, bütün girdileri en az $1$ olan dizilerde ve dolayısıyla sembol dizgilerinde hâlâ birebir olduğunu gösterin.
3. Son girdisi $0$ olmayan dizilerde birebir olduğunu gösterin. Türetimlerin kodları hâlâ türetimleri belirler mi?
:::

::: exercise exr:inc-find-beta {level=2}
1. @alg:inc-beta algoritmasını $2, 0, 1$ dizisi üzerinde elle çalıştırın. $s$ ve $d$ değerlerini, modülleri ve her adımdan sonra $t$, $c$ ve $M$ değerlerini verin.
2. Sonuç, bu $d$ için $\beta(c, d, i) = 2, 0, 1$ koşulunu sağlayan en küçük $c$ midir?
:::

::: exercise exr:inc-double {level=2}
1. $y = x + x$ formülünün $\mathsf{Q}$ içinde $n \mapsto 2n$ fonksiyonunu temsil ettiğini gösterin.
2. $x_1 < x_2$ formülünün $\mathsf{Q}$ içinde $\{ (n, m) : n < m \}$ kümesini temsil ettiğini gösterin.
3. Fibonacci sayıları $F_0 = 0$, $F_1 = 1$ ve $F_{i + 2} = F_i + F_{i + 1}$ ile verilir. @sec:inc-beta içindeki tarzda, $\mathfrak{N}$ içinde $\{ (x, y) : y = F_x \}$ kümesini tanımlayan bir formül yazın.
:::

::: exercise exr:inc-formula-codes {level=2}
Her kümeye üyeliğe karar veren programları anlatın ve @prop:inc-coding-injective önermesini nerede kullandıklarını söyleyin.

1. Formüllerin Gödel numaralarından oluşan küme.
2. Cümlelerin Gödel numaralarından oluşan küme.
3. $\mathsf{Q}$ aksiyomlarının Gödel numaralarından oluşan küme.
:::

::: exercise exr:inc-con-pa {level=2}
$T = \mathsf{PA} \cup \{\neg \mathrm{Con}_{\mathsf{PA}}\}$ olsun.

1. $T$ teorisinin tutarlı olduğunu gösterin.
2. $T$ teorisinin $\omega$-tutarlı olmadığını gösterin.
3. $T$, $\mathfrak{N}$ içinde doğru mudur? Bu, @thm:inc-first içindeki madde 2 hakkında ne söyler?
:::

::: exercise exr:inc-compute {level=2 compute=true}
examples/F2/godel paketini kullanın.

1. Q1 aksiyomunun, $\forall x \, \neg (S(x) = 0)$, Gödel numarasını hesaplayın. Kaç ondalık basamağı var? Onu yeniden çözün.
2. $n = 0, \dots, 5$ için $\mathrm{num}(n)$ değerini ve her birinin basamak sayısını hesaplayın.
3. @alg:inc-beta algoritmasını $3, 1, 4, 1, 5$ üzerinde çalıştırın ve bulduğu $c$ değerini @fig:inc-beta içindeki $c = 763\,101$ ile karşılaştırın.
:::

::: exercise exr:inc-beta-lcm {level=3}
1. @thm:inc-beta teoreminin ispatının, $s!$ yerine $1, 2, \dots, s$ sayılarının en küçük ortak katı olan $d$ ile de çalıştığını gösterin.
2. $d = s$ seçiminin her zaman işe yaramadığını gösterin: $s = 3$ iken $1, 0, 0, 0$ dizisi için $\beta(c, 3, i) = 1, 0, 0, 0$ koşulunu sağlayan hiçbir $c$ yoktur.
:::

::: exercise exr:inc-diagonal-parameters {level=3}
Köşegen lemmasını parametrelerle ispatlayın: her $\psi(y, z_1, \dots, z_j)$ formülü için öyle bir $\chi(z_1, \dots, z_j)$ formülü vardır ki
$$ \mathsf{Q} \vdash \chi \leftrightarrow \psi(\overline{\ulcorner \chi \urcorner}, z_1, \dots, z_j) . $$
$\mathrm{diag}$ fonksiyonunu serbest değişkenleri $x, z_1, \dots, z_j$ olan formüller için tanımlayın ve @thm:inc-diagonal teoreminin ispatını izleyin.
:::

::: exercise exr:inc-tarski-models {level=3}
1. $\mathfrak{M}$, $\mathsf{Q}$ için bir model olsun. “$\mathfrak{M} \models \mathrm{True}(\overline{\ulcorner \sigma \urcorner})$ ancak ve ancak $\mathfrak{M} \models \sigma$ ise geçerlidir” koşulunu bütün $\sigma$ cümleleri için birden sağlayan bir $\mathrm{True}(y)$ formülünün bulunmadığını gösterin.
2. Her $\sigma$ cümlesi için $\mathsf{Q} \vdash \mathrm{True}(\overline{\ulcorner \sigma \urcorner}) \leftrightarrow \sigma$ koşulunu sağlayan hiçbir $\mathrm{True}(y)$ formülünün olmadığı sonucunu çıkarın.
:::

::: exercise exr:inc-th-not-listable {level=3}
1. $\operatorname{Th}(\mathfrak{N})$ teorisinin cümlelerini listeleyen hiçbir programın olmadığını gösterin. Teorinin tam olduğunu, @prop:inc-representability önermesini ve @thm:inc-tarski teoremini kullanın.
2. $\mathcal{L}_A$ dilinin doğru $\Sigma_1$ cümlelerini listeleyen bir programın var olduğunu gösterin.
:::

::: exercise exr:inc-rosser {level=3}
$z \leq x$, $\exists v \, (v + z = x)$ yerine geçsin.

1. Her $n \in \mathbb{N}$ için $\mathsf{Q} \vdash \forall z \, (z \leq \bar{n} \to z = \bar{0} \vee \dots \vee z = \bar{n})$ ve $\mathsf{Q} \vdash \forall x \, (x = \bar{0} \vee \dots \vee x = \bar{n} \vee \bar{n} \leq x)$ olduğunu $n$ üzerinde tümevarımla gösterin.
2. @cor:inc-rosser sonucunu ispatlayın.
:::

::: exercise exr:inc-godel-paper {level=4 source=godel1931}
[@godel1931] çalışmasındaki Kısım 2'yi okuyun. Sembolleri ve dizileri kodlama biçimini @def:inc-godel-number ile karşılaştırın ve “$x$ ispatlanabilir bir formüldür” bağıntısına bir tanımlar zinciriyle nasıl ulaştığını anlatın.
:::

::: exercise exr:inc-smith {level=4 source=smith2013}
[@smith2013] içindeki türetilebilirlik koşullarının işlenişini okuyun. D1 koşulunun neden $\mathsf{Q}$ için geçerli olduğunu, D3 ispatının ise neden $\mathsf{PA}$ içindeki tümevarım aksiyomlarına ihtiyaç duyduğunu açıklayın.
:::
