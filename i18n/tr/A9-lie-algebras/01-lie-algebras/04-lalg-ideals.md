---
title: "Alt cebirler ve idealler"
source: content/A9-lie-algebras/01-lie-algebras/04-lalg-ideals.md
source_hash: "9aca46b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Alt cebirler, idealler ve bölüm cebirleri

::: definition def:lalg-subalgebra (Lie alt cebiri)
Bir $L$ Lie cebirinin, bütün $x, y \in K$ için $[x, y] \in K$ olan bir $K$ alt uzayına $L$'nin bir **Lie alt cebiri** (Lie subalgebra) denir.
:::

::: lean def:lalg-subalgebra
:::

Kısım 1.3'ün cebirleri $\mathfrak{gl}_n$'nin ya da $\mathfrak{gl}_{2n}$'nin Lie alt cebirleridir ve her $kx$ doğrusu bir Lie alt cebiridir. $L$'nin $I$ ve $J$ alt uzayları için, $x \in I$ ve $y \in J$ olan $[x, y]$ parantezlerinin germesine $[I, J]$ yazarız.

::: definition def:lalg-ideal (Lie ideali)
Bir $L$ Lie cebirinin, bütün $x \in L$ ve $y \in I$ için $[x, y] \in I$ olan, yani $[L, I] \subseteq I$ olan bir $I$ alt uzayına $L$'nin bir **Lie ideali** (Lie ideal) denir.
:::

::: lean def:lalg-ideal
:::

Kısaca ideal deriz. $[y, x] = -[x, y]$ olduğundan sol ve sağ idealler aynıdır. $\mathfrak{gl}_n$'deki her parantezin izi $0$'dır, dolayısıyla $\mathfrak{sl}_n$, $\mathfrak{gl}_n$'nin bir idealidir. Kısım 1.3 $[\mathfrak{b}_n, \mathfrak{b}_n] \subseteq \mathfrak{n}_n$ olduğunu gösterdi, dolayısıyla $\mathfrak{n}_n$, $\mathfrak{b}_n$'nin bir idealidir. Ama $\mathfrak{b}_n$, $n \ge 2$ için $\mathfrak{gl}_n$'nin bir ideali değildir, çünkü $[E_{21}, E_{11}] = E_{21}$'dir.

İdeallerin toplamları ve kesişimleri idealdir; $I$ ve $J$ idealleri için $[I, J]$ de öyledir. $x \in L$, $a \in I$ ve $b \in J$ için Jacobi özdeşliğinin @eq:lalg-jacobi-leibniz biçimi $[x, [a, b]] = [[x, a], b] + [a, [x, b]]$ verir ve $[x, a] \in I$ ve $[x, b] \in J$ olduğundan her iki terim de $[I, J]$ içindedir.

::: definition def:lalg-quotient (Bölüm Lie cebiri)
$I$, bir $L$ Lie cebirinin bir ideali olsun. @def:quo-quotient-space tanımındaki bölüm uzayı olan $L/I$'ya, $[x + I, y + I] = [x, y] + I$ paranteziyle birlikte **bölüm Lie cebiri** (quotient Lie algebra) denir.
:::

::: lean def:lalg-quotient
:::

Parantez iyi tanımlıdır: $a, b \in I$ olmak üzere $x' = x + a$ ve $y' = y + b$ için $[x', y'] = [x, y] + [x, b] + [a, y] + [a, b]$ olur ve son üç terim $I$ içindedir. @def:lalg-lie-algebra tanımındaki kurallar $L$'de geçerli olduğu için $L/I$'da da geçerlidir ve bölüm dönüşümü parantezleri korur. Bir alt cebir yetmez. $[x, y] = y$ olan cebirde $K = kx$ için $0$ ve $x$ elemanlarının sınıfı aynıdır, ama $[0, y] = 0$ ve $[x, y] = y$'nin sınıfları aynı değildir.

## Merkez ve türetilmiş cebir

::: definition def:lalg-center (Bir Lie cebirinin merkezi)
$Z(L) = \{ z \in L : [z, x] = 0 \text{ şu elemanların her biri için: } x \in L \}$ kümesine $L$ **Lie cebirinin merkezi** (center of a Lie algebra) denir.
:::

::: lean def:lalg-center
:::

::: definition def:lalg-derived-algebra (Türetilmiş cebir)
Bir $L$ Lie cebirinin $[L, L]$ alt uzayına, yani bütün $[x, y]$ parantezlerinin germesine, $L$'nin **türetilmiş cebir**i (derived algebra) denir.
:::

::: lean def:lalg-derived-algebra
:::

İkisi de idealdir, çünkü $[x, z] = 0 \in Z(L)$'dir ve her parantez $[L, L]$ içindedir. $L$ ancak ve ancak $Z(L) = L$ ise değişmelidir; ancak ve ancak $[L, L] = 0$ ise de değişmelidir. Bir $I$ ideali için $L/I$ bölüm cebiri ancak ve ancak $[L, L] \subseteq I$ ise değişmelidir. Demek ki $[L, L]$, bölüm cebiri değişmeli olan en küçük idealdir; gruplar için komütatör alt grubu da böyledir.

$[x, y] = y$ olan cebirde türetilmiş cebir $ky$'dir. $\mathfrak{sl}_2$'de $2e$, $-2f$ ve $h$ parantezleri, karakteristik $2$ dışında türetilmiş cebirin $\mathfrak{sl}_2$ olduğunu gösterir.

::: proposition prop:lalg-derived-gl ($\mathfrak{gl}_n$'nin türetilmiş cebiri ve merkezi) {lean="none: a computation with matrix units; Mathlib does not state the derived algebra or the center of gl n"}
$n \ge 1$ ve her $k$ cismi için $[\mathfrak{gl}_n, \mathfrak{gl}_n] = \mathfrak{sl}_n$'dir ve $Z(\mathfrak{gl}_n)$, skaler matrislerin $kI$ doğrusudur.
:::

::: proof
Her parantezin izi $0$'dır, dolayısıyla $[\mathfrak{gl}_n, \mathfrak{gl}_n] \subseteq \mathfrak{sl}_n$'dir. Öteki kapsama için $i \ne j$ olsun. @eq:lalg-matrix-units gereğince $[E_{ii}, E_{ij}] = E_{ij}$ ve $[E_{ij}, E_{ji}] = E_{ii} - E_{jj}$'dir. $i \ne j$ olan $E_{ij}$ birimleri ve $E_{ii} - E_{i+1, i+1}$ farkları, izi $0$ olan $n^2 - 1$ bağımsız matristir, dolayısıyla $\mathfrak{sl}_n$'yi gererler.

Skaler matrisler merkezîdir. Tersine, $x$, $i \ne j$ olan her $E_{ij}$ ile değişmeli olsun. $x E_{ij}$ çarpımının $j$ sütununda $x$'in $i$ sütunu, $E_{ij} x$'in $i$ satırında $x$'in $j$ satırı vardır; başka yerlerde sıfırlar vardır. Demek ki $x$'in $i$ sütunu $i$ satırının dışında $0$'dır ve $x_{ii} = x_{jj}$'dir. Demek ki $x$ köşegendir ve köşegen elemanları eşittir.
:::

$k$'nin karakteristiği $n$'yi bölmediğinde $\mathfrak{gl}_n = \mathfrak{sl}_n \oplus kI$, ideallerin bir toplamıdır (@exr:lalg-gl-split).

## Basit Lie cebirleri

::: definition def:lalg-simple (Basit Lie cebiri)
Değişmeli olmayan ve idealleri yalnızca $0$ ve $L$ olan bir $L$ Lie cebirine **basit Lie cebiri** (simple Lie algebra) denir.
:::

::: lean def:lalg-simple
:::

Basit bir cebir için $Z(L) = 0$ ve $[L, L] = L$'dir, çünkü ikisi de idealdir ve öteki seçenek $L$'yi değişmeli yapardı. “Değişmeli olmayan” koşulu, boyutu $1$ olan cebiri dışarıda bırakır.

::: theorem thm:lalg-sl2-simple ($\mathfrak{sl}_2$ basittir) {lean="none: Mathlib does not prove that sl2 over a field is simple; the proof is a computation in the standard basis"}
$k$'nin karakteristiği $2$ değilse $\mathfrak{sl}_2$ basit bir Lie cebiridir. Karakteristik $2$'de $kh$ doğrusu $\mathfrak{sl}_2$'nin bir idealidir.
:::

::: proof
Karakteristiğin $2$ olmadığını varsayalım. Cebir değişmeli değildir, çünkü $[e, f] = h \ne 0$'dır. $I$ sıfırdan farklı bir ideal ve $x = ae + bh + cf$, $I$'nın sıfırdan farklı bir elemanı olsun. @eq:lalg-sl2-table gereğince, $[e, h] = -2e$ ve $[f, h] = 2f$ ile,
$$ [e, x] = -2b e + c h, \qquad [e, [e, x]] = -2c e, \qquad [f, x] = -a h + 2b f, \qquad [f, [f, x]] = -2a f . $$
Dördü de $I$ içindedir.

$c \ne 0$ ise $e \in I$'dır, dolayısıyla $h = [e, f] \in I$ ve $-2f = [h, f] \in I$ olur. $a \ne 0$ ise $f \in I$'dır, dolayısıyla $h \in I$ ve $2e = [h, e] \in I$ olur. $a = c = 0$ ise $h \in I$'dır, dolayısıyla $2e$ ve $-2f$, $I$ içindedir. Her durumda $I = \mathfrak{sl}_2$'dir.

Karakteristik $2$'de @eq:lalg-sl2-table tablosu $[h, e] = 0$ ve $[h, f] = 0$ biçimini alır. Demek ki $h$ merkezdedir ve $kh$ doğrusu bir idealdir.
:::

Karakteristik $2$'de $h = \operatorname{diag}(1, -1)$ birim matristir. @exr:lalg-sl2-simple, $y \mapsto [h, y]$ dönüşümünün özvektörleriyle ikinci bir ispat verir ve karakteristik $2$'de $\mathfrak{sl}_2$'nin Heisenberg cebirinin bir kopyası olduğunu gösterir.

## İki küçük cebirin idealleri

::: example ex:lalg-ideals-b2-gl2 ($\mathfrak{b}_2$ ve $\mathfrak{gl}_2$'nin idealleri)
$\mathfrak{b}_2$'de $a = E_{11}$, $n = E_{12}$, $d = E_{22}$ tabanını alın ve $z = a + d = I$ koyun. Parantezler $[a, n] = n$, $[d, n] = -n$ ve $[a, d] = 0$'dır. $K$ bir ideal ve $u = \alpha a + \beta n + \gamma d \in K$ olsun. O zaman $[a, u] = \beta n$ ve $[n, u] = (\gamma - \alpha) n$, $K$ içindedir. Demek ki $u \in kz$ olmadıkça $n \in K$'dir. O hâlde ya $K \subseteq kz$'dir ya da $n \in K$'dir ve o zaman $n$'yi içeren her alt uzay bir idealdir, çünkü her parantez $kn$ içindedir. Demek ki $\mathfrak{b}_2$'nin idealleri $0$, $kz$, $kn$, $n$'yi içeren her düzlem ve $\mathfrak{b}_2$'dir.

Şimdi $k$'nin karakteristiği $2$'den farklı ve $K$, $\mathfrak{gl}_2$'nin bir ideali olsun. $K \cap \mathfrak{sl}_2$ kesişimi $\mathfrak{sl}_2$'nin bir idealidir, dolayısıyla @thm:lalg-sl2-simple gereğince $\mathfrak{sl}_2$ ya da $0$'dır. Birinci durumda $K$, $\mathfrak{sl}_2$ ya da $\mathfrak{gl}_2$'dir. İkinci durumda $[\mathfrak{gl}_2, K] \subseteq K \cap \mathfrak{sl}_2 = 0$ olur, dolayısıyla @prop:lalg-derived-gl gereğince $K \subseteq Z(\mathfrak{gl}_2) = kI$'dır. $\mathfrak{gl}_2$'nin idealleri $0$, $kI$, $\mathfrak{sl}_2$ ve $\mathfrak{gl}_2$'dir (@fig:lalg-ideal-lattice).
:::

::: figure fig:lalg-ideal-lattice {fig=a9-lalg-ideal-lattice width=0.95}
$\mathfrak{b}_2$'nin (solda) ve $\mathfrak{gl}_2$'nin (sağda) kapsamaya göre sıralanmış idealleri. $\mathfrak{b}_2$'de $n = E_{12}$'yi içeren düzlemler, $\mathfrak{b}_2 / kn$'nin her doğrusu için bir tane olmak üzere, bir aile oluşturur.
:::

::: check chk:lalg-ideals
1. $n = 2$ için $\mathfrak{so}_n$, $\mathfrak{gl}_n$'nin bir ideali midir? $[E_{11}, E_{12} - E_{21}]$'i kullanın.
2. $[x, y] = y$ olan cebirde, $[x, z] = 0$ olan her $z$'nin $x$'in bir katı olduğunu gösterin. Merkezin $0$ olduğunu sonuçlandırın.
3. $\mathfrak{b}_2$'de $a$ ve $n$'nin gerdiği düzlem bir ideal midir?
:::
