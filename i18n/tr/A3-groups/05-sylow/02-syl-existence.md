---
title: Varlık
source: content/A3-groups/05-sylow/02-syl-existence.md
source_hash: "6de5f5ee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$p^k$ mertebeli bir alt grup bulmak için $G$'yi, $G$'nin $p^k$ elemanlı alt kümeleri üzerinde soldan çarpmayla etki ettiririz. $p^k$ mertebeli bir $H$ alt grubu bu alt kümelerden biridir ve onun sabitleyeni $H$'nin kendisidir. İspat tersi yönde ilerler: sabitleyeninin mertebesi $p^k$ olan bir alt küme bulur. Bu sayım, $p$ modülünde binom katsayıları hakkında bir olguya ihtiyaç duyar.

## p modülünde bir binom katsayısı

$p = 3$ alın ve Pascal üçgenine 3 modülünde bakın (@fig:syl-pascal-mod-p). Birçok sayı 3'ün katıdır. Ama $3 \nmid m$ olmak üzere $n = 3^k m$ satırında $\binom{n}{3^k}$ sayısı hiçbir zaman 3'ün katı değildir. Örneğin $\binom{6}{3} = 20 \equiv 2$, $\binom{12}{3} = 220 \equiv 1$, $\binom{15}{3} = 455 \equiv 2$ ve $\binom{18}{9} = 48620 \equiv 2 \pmod 3$. Her seferinde kalan, $m$'nin kalanıdır.

::: figure fig:syl-pascal-mod-p {fig=a3-syl-pascal-mod-p width=0.75}
Pascal üçgeninin 0 ile 26 arasındaki satırları. Her sayı 3 modülündeki kalanına göre gölgelenmiştir: 0 için beyaz, 1 için açık, 2 için koyu. $3 \nmid m$ olmak üzere $n = 3^k m$ satırında $\binom{n}{3^k}$ sayısı halka içine alınmıştır. Bu sayı 3 modülünde $m$'ye denktir, bu yüzden hiçbir zaman beyaz değildir.
:::

İspat için tam sayı katsayılı $x$ polinomlarını kullanırız. $f - g$ polinomunun her katsayısı $p$'nin katı olduğunda $f \equiv g \pmod p$ yazarız. $f \equiv g$ ise böyle her $h$ polinomu için $fh \equiv gh$ olur, çünkü $(f - g)h$ polinomunun her katsayısı, bir çarpanı $f - g$'den gelen çarpımların toplamıdır. Yani polinomların denklikleri, tam sayıların denklikleri gibi çarpılabilir.

::: lemma lem:syl-binomial-mod-p (p modülünde bir binom katsayısı)
$p$ bir asal olsun, $k \geq 0$ ve $m \geq 1$ olsun. O zaman
$$ \binom{p^k m}{p^k} \equiv m \pmod p . $$ {#eq:syl-binomial}
:::

::: proof
Önce, $0 < i < p$ için $p$, $\binom{p}{i}$'yi böler. Gerçekten, $\binom{p}{i} \, i! \, (p - i)! = p!$ ve $p$ sağ tarafı böler. $i!$ ile $(p - i)!$'in çarpanları $p$'den küçüktür, bu yüzden Öklid lemması (@thm:euclid-lemma) gereğince $p$, $i! \, (p - i)!$'i bölmez. Demek ki $p$, $\binom{p}{i}$'yi böler. Binom teoremi (@thm:binomial-theorem) ile bundan şu çıkar:
$$ (1 + x)^p \equiv 1 + x^p \pmod p . $$
$x$ yerine $x^{p^{j}}$ alan aynı argüman $(1 + x^{p^j})^p \equiv 1 + x^{p^{j+1}}$ verir. $j$ üzerinden tümevarımla her $j$ için $(1 + x)^{p^j} \equiv 1 + x^{p^j}$ elde ederiz: $j$ için denkliğin $p$. kuvvetini alın ve yukarıdaki denkliği kullanın. Şimdi $j = k$ için denkliğin $m$. kuvvetini alın:
$$ (1 + x)^{p^k m} \equiv (1 + x^{p^k})^m \pmod p . $$
$x^{p^k}$ teriminin katsayılarını karşılaştırın. Solda bu katsayı $\binom{p^k m}{p^k}$'dir. Sağda $x^{p^k}$ yalnızca $m \, x^{p^k}$ teriminde görünür, bu yüzden katsayı $m$'dir.
:::

::: lean lem:syl-binomial-mod-p
:::

$p \nmid m$ olduğunda lemma, $p$'nin $\binom{p^k m}{p^k}$'yi bölmediğini söyler. Varlık ispatının sayılar hakkında ihtiyaç duyduğu tek olgu budur.

## Birinci teorem

::: theorem thm:syl-first (Birinci Sylow teoremi)
$G$ sonlu bir grup ve $p$ bir asal olsun, $|G| = p^k m$ ve $p \nmid m$ olsun. O zaman $G$'nin $p^k$ mertebeli bir alt grubu vardır.
:::

::: proof
$X$, $G$'nin $p^k$ elemanlı alt kümelerinin kümesi olsun. $g \in G$ ve $A \in X$ için $gA = \{ga : a \in A\}$ kümesi $p^k$ elemanlıdır, çünkü $a \mapsto ga$ birebirdir. $g \cdot A = gA$ kuralı $G$'nin $X$ üzerinde bir etkisidir: $eA = A$ ve $g(hA) = (gh)A$.

@lem:syl-binomial-mod-p ile $|X| = \binom{p^k m}{p^k} \equiv m \not\equiv 0 \pmod p$. Yörüngeler $X$'i bölüntüler, bu yüzden yörüngelerin büyüklükleri toplamı $|X|$ eder. Dolayısıyla büyüklüğü $p$'nin katı olmayan bir yörünge vardır. Böyle bir yörüngeden bir $A$ seçin ve $H = G_A = \{g \in G : gA = A\}$ onun sabitleyeni olsun. Bu bir alt gruptur (@prop:act-stabilizer-subgroup).

Yörünge-sabitleyen teoremi (@thm:act-orbit-stabilizer) ile $|G| = |G \cdot A| \cdot |H|$. Burada $p^k$, $|G|$'yi böler ve $p$, $|G \cdot A|$'yı bölmez, bu yüzden Öklid lemması gereğince $p^k$, $|H|$'yi böler. Özellikle $|H| \geq p^k$.

Öbür yandan $a \in A$ seçin. $h \in H$ için $ha \in hA = A$ ve $h \mapsto ha$ birebirdir. Yani $|H| \leq |A| = p^k$. Dolayısıyla $|H| = p^k$.
:::

::: lean thm:syl-first
:::

::: example ex:syl-first-s3 (S3 ve p = 2 için ispat)
$G = S_3$ ve $p = 2$ olsun, yani $p^k = 2$ ve $m = 3$. $S_3$'ün 2 elemanlı alt kümelerinin $X$ kümesi $\binom{6}{2} = 15$ elemanlıdır ve $15 \equiv 1 \equiv 3 \pmod 2$. $A = \{e, (1\ 2)\}$ alın. Sabitleyeni $(1\ 2)$'yi içerir, çünkü $(1\ 2)A = A$. Bu yüzden sabitleyen $\{e, (1\ 2)\}$'dir ve $A$'nın yörüngesi $6/2 = 3$ elemanlıdır: $\{e, (1\ 2)\}$'nin üç sol yan kümesi. Bu yörüngenin büyüklüğü, ispatın istediği gibi tek sayıdır. Aynı biçimde $\{e, (1\ 3)\}$ ve $\{e, (2\ 3)\}$ büyüklüğü 3 olan iki yörünge daha verir. $\{e, r\}$ kümesi büyüklüğü 6 olan bir yörüngededir, çünkü onu yalnızca $e$ sabitler. Böylece $15 = 3 + 3 + 3 + 6$ olur ve dört yörüngeden üçünün büyüklüğü tek sayıdır.
:::

İspattaki bir $A$ kümesinin $H$ sabitleyeni $HA = A$ sağlar, bu yüzden $A$, $Ha$ sağ yan kümelerinin bir birleşimidir. $|H| = |A|$ olduğunda $A$ tek bir $Ha$ sağ yan kümesidir ve o zaman $gA = (gHg^{-1})(ga)$, eşlenik $gHg^{-1}$'in bir sağ yan kümesidir. Yani büyüklüğü $p$ ile aralarında asal olan bir yörünge, örnekteki gibi Sylow $p$-alt gruplarının sağ yan kümelerinden oluşur. İspat [Helmut Wielandt]{.idx} tarafından verilmiştir [@wielandt1959]. $|G|$'yi bölen herhangi bir $p^j$ için büyüklüğü $p^j$ olan alt kümelerle yapılan aynı argüman, @exr:syl-wielandt-general ile gösterildiği gibi $p^j$ mertebeli bir alt grup verir.

Birinci teorem Cauchy teoremini içerir. $P$, $k \geq 1$ olan bir Sylow $p$-alt grubuysa $P$'den $x \neq e$ seçin. Mertebesi $j \geq 1$ olmak üzere $p^j$'dir, bu yüzden $x^{p^{j-1}}$ elemanının mertebesi $p$'dir.

::: check chk:syl-existence
1. @lem:syl-binomial-mod-p ile $\binom{20}{4}$'ü 2 modülünde ve $\binom{10}{5}$'i 5 modülünde bulun.
2. $G = S_3$ ve $p = 3$ için yapılan ispatta $X$ kümesinde kaç alt küme vardır ve $A_3$'ün sabitleyeni nedir?
3. $A$'nın sabitleyeni neden yalnızca bir alt küme değil, bir alt gruptur?
:::
