---
title: Alıştırmalar
source: content/F2-logic/10-peano-arithmetic/exercises.md
source_hash: "d78f0b47"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pa-numerals {level=1}
$\mathsf{Q}$ içinde çalışın ve her adımda aksiyomun adını söyleyin.

1. $\bar{2} + \bar{2} = \bar{4}$ ve $\bar{2} \cdot \bar{2} = \bar{4}$ eşitliklerini türetin.
2. $\bar{1} \neq \bar{3}$ eşitsizliğini türetin.
3. $\bar{1} < \bar{3}$ önermesini, Q8 için bir $z$ tanığıyla türetin.
:::

::: exercise exr:pa-bounded {level=1}
1. Bu formüllerden hangileri sınırlıdır? $\exists y < x \; (y \cdot y = x)$; $\forall y \, (y < x \to y + y < x + x)$; $\exists y < y \; (x = y)$; $\exists y \, (x < y)$.
2. Şunları söyleyen sınırlı formüller yazın: $x$, $y$'yi böler; $x$ bir kare sayıdır; $z$, $x$ ile $y$'nin en büyük ortak bölenidir.
3. @prop:pa-delta-zero-absolute önermesini kullanarak $\mathsf{Q} \vdash \exists y < \bar{5} \; (y \cdot y = \bar{9})$ olduğunu gösterin.
:::

::: exercise exr:pa-periodic {level=1}
$\mathbb{N}$'nin bu alt kümelerinden hangileri belli bir noktadan sonra periyodiktir? Hangileri $\mathfrak{N}_+$ içinde tanımlanabilir?

1. $3$'ün katları.
2. Son ondalık basamağı $7$ olan sayılar.
3. Asal sayılar.
4. $\{0, 1, 5\} \cup \{ n : n \geq 10 \}$.
5. $2$'nin kuvvetleri.
:::

::: exercise exr:pa-successor {level=2}
1. $x$ üzerinde tümevarımla $\mathsf{PA} \vdash S(x) \neq x$ olduğunu ispatlayın.
2. $\mathsf{PA} \vdash x + y = x \to y = 0$ ve $\mathsf{PA} \vdash x + y = 0 \to (x = 0 \wedge y = 0)$ olduğunu ispatlayın.
3. $\mathsf{Q}$'nun $x + y = x \to y = 0$ önermesini ispatlamadığını gösterin.
:::

::: exercise exr:pa-q-model {level=2}
$\mathfrak{M}$, @prop:pa-q-not-commutative içindeki $\mathsf{Q}$ modeli olsun.

1. Q7'yi $x = a$ ve $y = 3$ için, ayrıca $x = 2$ ve $y = b$ için kontrol edin.
2. $\mathfrak{M}$, $\forall x \, (0 + x = x)$ formülünü sağlar mı? $\forall x \, \forall y \, (x \cdot y = y \cdot x)$ formülünü sağlar mı?
3. $\mathfrak{M}$'nin $\mathrm{I}_\varphi$'yi sağlamadığı bir $\varphi(x, y)$ formülü bulun.
:::

::: exercise exr:pa-sigma-one {level=2}
1. $\sigma$, $\Sigma_1$ cümlesi $\exists x \, (x \cdot x = \bar{2} \cdot x + \bar{8})$ olsun. $\mathsf{Q} \vdash \sigma$ olduğunu gösterin ve tanığı verin.
2. $\exists x \, (S(x) = x)$ cümlesi $\Sigma_1$'dir ve $\mathfrak{N}$ içinde yanlıştır. $\mathsf{Q}$'nun bu cümlenin değillemesini ispatlamadığını gösterin.
3. $\mathsf{PA}$ bu değillemeyi ispatlar mı?
:::

::: exercise exr:pa-no-sup {level=2}
$\mathfrak{M}$, $\mathsf{PA}$'nın standart olmayan bir modeli olsun.

1. Standart kısmın $M$ içinde en küçük üst sınırının olmadığını gösterin: standart olmayan her $c$ üst sınırından daha küçük bir üst sınır vardır.
2. Standart olmayan elemanlar kümesinin en küçük elemanının olmadığını gösterin.
3. Madde 2 neden @prop:pa-least-number ile çelişmez?
:::

::: exercise exr:pa-descending {level=2}
$c$, $\mathsf{PA}$'nın bir modelinde standart olmayan bir eleman olsun.

1. Her biri öncekinden daha alçak bir blokta olan, standart olmayan elemanlardan oluşan $c = c_0 > c_1 > c_2 > \dots$ dizisini kurun.
2. Her biri öncekinden daha yüksek bir blokta olan elemanlardan oluşan $c < c_1' < c_2' < \dots$ dizisini kurun.
3. $\mathbb{N}$ içinde kesin azalan her dizi sonludur. Bu olgunun ispatının hangi kısmı $\mathfrak{M}$ içinde başarısız olur?
:::

::: exercise exr:pa-goodstein-hand {level=2}
1. $35$ ve $100$ sayılarını kalıtsal 2 tabanında yazın.
2. $5$'ten başlayan Goodstein dizisinin ilk dört terimini hesaplayın.
3. $m \geq 4$ olan her $m$ için $m$'den başlayan dizinin $g_1 > g_0$ koşulunu sağladığını gösterin.
:::

::: exercise exr:pa-compute {level=2 compute=true}
examples/F2/arith içindeki `Goodstein`, `Hereditary` ve `Sat` fonksiyonlarını kullanın.

1. $1$, $2$ ve $3$'ten başlayan dizileri sonuna kadar, $4$'ten başlayan dizinin ilk $20$ terimini ise her terimin geçerli tabandaki kalıtsal gösterimiyle birlikte yazdırın.
2. $4$'ten başlayan dizinin $10^4$'ün üstünde bir terimi hangi adımdan itibaren vardır? $10^5$'in üstünde?
3. `Sat` ile $\forall y < x \; \forall z < x \; \neg (y \cdot z = x)$ formülünü sağlayan $x < 100$ sayılarını listeleyin. Liste neden $0$ ve $1$'i içerir?
:::

::: exercise exr:pa-arith-laws {level=3}
@prop:pa-add-commutative ve @prop:pa-order içinde kalan maddeleri $\mathsf{PA}$ içinde ispatlayın.

1. Sadeleştirme: $x + z = y + z \to x = y$.
2. Çarpma özellikleri: $x \cdot (y + z) = x \cdot y + x \cdot z$, $0 \cdot x = 0$, $S(x) \cdot y = x \cdot y + y$, $x \cdot y = y \cdot x$ ve $(x \cdot y) \cdot z = x \cdot (y \cdot z)$. Her adımın öncekileri kullandığı bir sırayla ilerleyin.
3. @prop:pa-order içindeki madde 5.
:::

::: exercise exr:pa-underspill {level=3}
$\mathfrak{M}$, $\mathsf{PA}$'nın standart olmayan bir modeli ve $\varphi(x, \bar{b})$ parametreli bir formül olsun.

1. *Alttan taşmayı* ispatlayın: $\varphi$ standart olmayan her elemanda geçerliyse, $\varphi$'nin her $a \geq \bar{n}$ için geçerli olduğu bir $n \in \mathbb{N}$ vardır.
2. $\varphi$ istenildiği kadar büyük standart elemanlarda geçerliyse, standart olmayan bir elemanda da geçerli olduğunu gösterin. İpucu: taşmayı $\exists y \, (x \leq y \wedge \varphi(y, \bar{b}))$ formülüne uygulayın.
:::

::: exercise exr:pa-nonstandard-prime {level=3}
$\mathfrak{M}$, $\mathsf{PA}$'nın standart olmayan bir modeli olsun ve $\pi(x)$, @sec:pa-proves içindeki “$x$ asaldır” için sınırlı formül olsun.

1. Her $n \in \mathbb{N}$ için $\mathfrak{M} \models \exists p \, (\bar{n} < p \wedge \pi(p))$ olduğunu gösterin.
2. @thm:pa-overspill teoremini kullanarak $\mathfrak{M} \models \pi[p]$ olan standart olmayan bir $p$ bulun.
3. $p$'nin $\mathfrak{M}$ içinde $1$ ve $p$ dışında böleni olmadığını ve $p$'nin $n \geq 2$ olan hiçbir standart $\bar{n}$ ile bölünmediğini gösterin.
:::

::: exercise exr:pa-divisible-induction {level=3}
1. $\mathsf{PA}$ içinde $x$ üzerinde tümevarımla $\forall x \, \exists y \, (y \neq 0 \wedge \forall z \, ((z \neq 0 \wedge z \leq x) \to \exists w \, (z \cdot w = y)))$ olduğunu ispatlayın.
2. Madde 1'i standart olmayan bir $x$ ile kullanarak @prop:pa-divisible-element için taşmasız ikinci bir ispat verin.
3. $d$, @prop:pa-divisible-element içindeki gibi olsun. $d + \bar{1}$, $2d + \bar{1}$, $3d + \bar{1}$ elemanlarının $\bar{1}$ dışında standart böleni olmadığını gösterin.
:::

::: exercise exr:pa-order-only {level=3}
$\operatorname{Th}(\mathbb{N}, <)$'nin standart olmayan bir modelinin sıralaması, @thm:pa-order-type içindeki tipte olmak zorunda değildir.

1. @exr:dfn-ehrenfeucht alıştırmasını kullanarak $\mathbb{N} + \mathbb{Z}$'nin, tek bir standart olmayan bloğu olan bir $\operatorname{Th}(\mathbb{N}, <)$ modeli olduğunu gösterin.
2. @thm:pa-order-type ispatında toplamayı kullanan adımları söyleyin ve bunlardan hangisinin $\mathbb{N} + \mathbb{Z}$ için başarısız olduğunu belirtin.
3. $\mathbb{N} + \mathbb{Z} + \mathbb{Z}$ de bir $\operatorname{Th}(\mathbb{N}, <)$ modeli midir? Bir gerekçe verin.
:::

::: exercise exr:pa-paris-harrington {level=4 source=paris1977}
[@paris1977], @sec:pa-independent içindeki güçlendirilmiş sonlu Ramsey teoreminin $\mathsf{PA}$ içinde ispatlanamayacağını ispatlar. Kolay yarısını ispatlayın: güçlendirilmiş teoremi sonsuz Ramsey teoreminden kompaktlıkla türetin. Bir $n$, $k$ ve $m$ için hiçbir $N$'nin işe yaramadığını varsayın ve her $N$ için kötü bir boyama alın. @thm:lsk-compactness teoremini ya da [[konig-lemma|König lemması]]nı kullanarak, $\mathbb{N}$'nin $n$ elemanlı alt kümelerinin, tek renkli büyük bir küme içermeyen bir boyamasını kurun.
:::

::: exercise exr:pa-kirby-paris {level=4 source=kirby1982}
[@kirby1982], @thm:pa-goodstein içindeki madde 2'yi ispatlar. Madde 1'in ispatını, $\omega^{\alpha} = \alpha$ olan en küçük ordinal $\alpha$ olan $\varepsilon_0$'ın altındaki ordinallerle okuyun. $4$'ten başlayan dizinin ilk beş terimi için her terimin ordinalini yazın ve ordinallerin azaldığını gösterin. Sonra makaleyi izleyerek ispatın neden $\mathsf{PA}$ içinde yapılamayacağını açıklayın.
:::

::: exercise exr:pa-tennenbaum {level=4 source=kaye1991}
[@kaye1991], @thm:pa-tennenbaum teoremini ispatlar. Toplama için ispatını izleyin. Ortak elemanı olmayan iki doğal sayı kümesi $A$ ve $B$, hiçbir karar verilebilir küme $A$'yı içerip $B$ ile kesişmiyorsa *hesaplanabilir biçimde ayrılamaz* olarak adlandırılır. Böyle kümeler alın ve $n$-inci asalın $c$'yi böldüğü $n$'lerin kümesi $C$, $A$'yı içerecek ve $B$ ile kesişmeyecek biçimde bir $c$ elemanı bulmak için taşmayı kullanın. $+^{\mathfrak{M}}$ için bir programın $C$'ye karar vereceğini gösterin.
:::
