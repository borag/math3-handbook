---
title: Wedderburn teoremi
source: content/A6-modules/11-artin-wedderburn/03-artw-wedderburn.md
source_hash: "aff4008f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Basit bir Artin halkası bir matris halkasıdır

$M_n(D)$ matris halkaları basittir ve sol Artin halkasıdır. Wedderburn 1908'de sonlu boyutlu cebirler için başka halka olmadığını ispatladı [@wedderburn1908]. Artin bunu 1927'de sol ideallerde iki zincir koşulunu da sağlayan halkalara genişletti [@artin1927]. Hopkins sonradan azalan zincir koşulunun yeterli olduğunu gösterdi [@hopkins1939]. Bunu Bölüm 12 açıklar. Aşağıdaki ispat yalnızca bu koşulu kullanır.

::: theorem thm:artw-wedderburn (Wedderburn teoremi)
$R$, sol Artin olan bir basit halka olsun. O zaman bir bölme halkası $D$ ve bir $n \geq 1$ tam sayısı için $R \cong M_n(D)$ olur. $n$ tam sayısı tek türlü belirlidir ve $D$ izomorfizma farkıyla tektir.
:::

::: lean thm:artw-wedderburn
:::

İspat dört adımdan oluşur (@fig:artw-wedderburn-plan). $R$ halkasının bir minimal sol ideali $L$ vardır. Sonra ${}_R R$, $L$'nin kopyalarının toplamıdır. ${}_R R$'nin endomorfizmaları $R^{\mathrm{op}}$ halkasıdır ve $L^n$'nin endomorfizmaları matrislerdir.

::: figure fig:artw-wedderburn-plan {fig=a6-artw-wedderburn-plan width=1.0}
@thm:artw-wedderburn ispatının dört adımı, $E = \operatorname{End}_R(L)$ ile. Artin koşulu $L$'yi verir, @lem:artw-minimal-semisimple $R \cong L^n$ izomorfizmasını verir, @thm:lmod-end-of-r $\operatorname{End}_R({}_R R) \cong R^{\mathrm{op}}$ izomorfizmasını verir ve @thm:ssm-end-isotypic matrisleri verir.
:::

::: proof
Adım 1. $R \neq 0$ sol Artin olduğundan, sıfırdan farklı sol ideallerin kümesinin minimal bir elemanı $L$ vardır (@def:flen-artinian-module). Bu bir minimal sol idealdir.

Adım 2. @lem:artw-minimal-semisimple gereğince bir $n \geq 1$ için ${}_R R \cong L^n$ olur.

Adım 3. @thm:lmod-end-of-r gereğince $R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R)$ olur.

Adım 4. $E = \operatorname{End}_R(L)$ olsun. Schur lemması (@thm:ssm-schur) gereğince $E$ bir bölme halkasıdır. @thm:ssm-end-isotypic teoreminin tek tipli durumu gereğince $\operatorname{End}_R(L^n) \cong M_n(E)$ olur. Birlikte,
$$ R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R) \cong \operatorname{End}_R(L^n) \cong M_n(E) . $$
Her iki tarafın karşıt halkasını alın. $A \mapsto A^{\mathsf{T}}$ devriği bir $M_n(E)^{\mathrm{op}} \cong M_n(E^{\mathrm{op}})$ izomorfizmasıdır, çünkü $E$'de hesaplanan $(AB)^{\mathsf{T}}$, $E^{\mathrm{op}}$'de hesaplanan $B^{\mathsf{T}} A^{\mathsf{T}}$'dir. Böylece $D = E^{\mathrm{op}}$ bir bölme halkası olmak üzere $R \cong M_n(D)$ olur.

Teklik. $R \cong M_n(D) \cong M_m(D')$ olsun. @thm:artw-matrix-simple gereğince $R$'nin izomorfizma farkıyla tek bir basit modülü $S$ vardır ve $S \cong D^n$ olur. Bu modülün endomorfizma halkası $D^{\mathrm{op}}$'dir ve aynı zamanda $D'^{\mathrm{op}}$'dir, yani $D \cong D'$ olur. Sütunlar ${}_R R \cong S^n$ ve ${}_R R \cong S^m$ izomorfizmalarını verir. Jordan-Hölder teoremi (@thm:flen-jordan-holder) gereğince ${}_R R$'nin uzunluğu tek türlü belirlidir, yani $n = m$ olur.
:::

$R = M_2(\mathbb{Q})$ için ispat bildiğimiz şeyi geri verir. İlk sütun $L = C_1$ bir minimal sol idealdir, ${}_R R = C_1 \oplus C_2 \cong L^2$ olur ve $E = \operatorname{End}_R(L) \cong \mathbb{Q}$ olur. Böylece $n = 2$ ile $R \cong M_2(\mathbb{Q})$ bulunur.

Bölüm 9, @def:flen-left-artinian tanımından sonra sol ve sağ zincir koşullarının farklı olabileceğini belirtti (@prop:flen-left-not-right). Basit halkalarda bu koşullar örtüşür: sol Artin olan bir basit halka aynı zamanda sağ Artin'dir, çünkü $M_n(D)$ öyledir. Weyl cebiri gibi Artin olmayan bir basit halka, bir bölme halkası üzerinde matris halkası değildir (@prop:artw-weyl-simple).

::: pitfall pit:artw-artinian-needed
Artin koşulu atılamaz, basitlik de atılamaz. Weyl cebiri basittir ama Artin değildir. $\mathbb{Z}/4$ halkası Artin'dir ama basit değildir ve $M_n(D)$ biçiminde değildir. Bu halka değişmelidir, değişmeli bir $M_n(D)$ cisimdir ve $\mathbb{Z}/4$'ün sıfırdan farklı nilpotent elemanı $2$ vardır. Ayrıca $2\mathbb{Z}/4$ sıfırdan farklı nilpotent bir idealdir (@sec:artw-nilpotent). Teoremin iki yanlı ideallerdeki koşulu değil, sol Artin koşulunu kullandığına dikkat edin: bir basit halkanın yalnızca iki tane iki yanlı ideali vardır, bu yüzden iki yanlı ideallerdeki koşul her basit halkada sağlanır.
:::

## Başka halkalar üzerinde kuaterniyonlar

Wedderburn teoremi, sayarak bir matris halkasını bir bölme halkasından ayırmayı da sağlar. $R$, merkezinde bir $k$ cismi bulunduran ve $\dim_k R = 4$ olan bir basit halka olsun. Sol idealleri alt uzaylardır, dolayısıyla $R$ sol Artin'dir ve @thm:artw-wedderburn gereğince $R \cong M_n(D)$ olur. İzomorfizma $k$-doğrusaldır, çünkü $k$ merkezdedir ve $Z(D)$'nin skaler matrislerine gider. Böylece $4 = n^2 \dim_k D$ olur ve $R$ ya bir bölme halkasıdır ($n = 1$) ya da $R \cong M_2(k)$ olur. Sıfırdan farklı bir sıfır bölen birinci durumu dışlar.

$\mathbb{H}_{\mathbb{Z}} = \{ a + bi + cj + dk : a, b, c, d \in \mathbb{Z} \}$ olsun. Bu, $\mathbb{H}$'nin bir alt halkasıdır. $\mathbb{H}_m = \mathbb{H}_{\mathbb{Z}} / m \mathbb{H}_{\mathbb{Z}}$ olsun. $p$, $2$'den farklı bir asal ise $\mathbb{H}_p$ halkası basittir. $J \neq 0$ bir ideal ve $x = a + bi + cj + dk \in J$, $x \neq 0$ olsun. $i$ ile eşleme $1$'i ve $i$'yi sabit tutar, $j$ ile $k$'nin işaretlerini değiştirir. Böylece $x + ixi^{-1} = 2(a + bi)$ elemanı $J$'dedir ve sonra $j$ ile eşleme $4a, 4bi \in J$ verir. Aynı biçimde $4cj, 4dk \in J$ olur. Katsayılardan biri sıfırdan farklıdır ve $4$, $i$, $j$, $k$ tersinirdir, yani $J$ bir tersinir eleman içerir.

$p = 3$ için $\mathbb{H}_3$ halkası $\mathbb{F}_3$ üzerinde $4$ boyutlu bir basit halkadır ve $\mathbb{F}_3$ merkezindedir. Bir sıfır böleni vardır:
$$ (1 + i + j)(1 - i - j) = 1 - (i + j)^2 = 1 - (i^2 + ij + ji + j^2) = 1 + 2 = 3 = 0 . $$
Böylece $\mathbb{H}_3 \cong M_2(\mathbb{F}_3)$ olur. Aynısı $2$'den farklı her $p$ asalı için geçerlidir, çünkü sonlu bir bölme halkası değişmelidir (@exr:rng-wedderburn) ve $\mathbb{H}_p$'de $ij \neq ji$ olur. $\mathbb{Q}$ üzerinde rasyonel kuaterniyonlar bir bölme halkasıdır, çünkü $(a + bi + cj + dk)(a - bi - cj - dk) = a^2 + b^2 + c^2 + d^2$ olur.

## Rieffel'in ispatı

Rieffel 1965'te yarı basit modülleri kullanmayan, tek sayfalık bir ispat verdi [@rieffel1965]. $L$, bir $R$ halkasının sıfırdan farklı bir sol ideali olsun ve $E = \operatorname{End}_R(L)$ olsun. O zaman $L$, $f \cdot x = f(x)$ ile bir sol $E$-modüldür. Her $r \in R$ elemanı $\lambda(r) : L \to L$, $x \mapsto rx$ dönüşümünü verir. Bu dönüşüm her $f \in E$ ile değişmelidir, dolayısıyla $\lambda(r) \in \operatorname{End}_E(L)$ olur ve $\lambda : R \to \operatorname{End}_E(L)$ bir halka homomorfizmasıdır.

::: proposition prop:artw-rieffel (Rieffel teoremi) {lean="none: Rieffel's proof needs a chain of steps with a two-sided ideal, a long argument that is not in Lean yet"}
$R$ bir basit halka, $L$ sıfırdan farklı bir sol ideal ve $E = \operatorname{End}_R(L)$ olsun. O zaman $\lambda : R \to \operatorname{End}_E(L)$ bir halka izomorfizmasıdır.
:::

::: proof
$\lambda$'nın çekirdeği iki yanlı bir idealdir. $1$'i içermez, çünkü $\lambda(1)$, $L \neq 0$ üzerinde birim dönüşümdür. Dolayısıyla çekirdek $0$'dır ve $\lambda$ birebirdir.

$x \in L$ için sağdan çarpma $\rho_x : L \to L$, $y \mapsto yx$, sol $R$-modüllerin bir dönüşümüdür, yani $\rho_x \in E$ olur. $\varphi \in \operatorname{End}_E(L)$ ve $l \in L$ olsun. $\varphi$, $\rho_x$ ile değişmeli olduğu için her $x \in L$ için $\varphi(lx) = \varphi(l)x$ olur, yani
$$ \varphi \circ \lambda(l) = \lambda(\varphi(l)) . $$ {#eq:artw-rieffel}
Böylece $\lambda(L)$, $\operatorname{End}_E(L)$'nin bir sol idealidir. Şimdi $LR$, $R$'nin sıfırdan farklı iki yanlı bir idealidir, dolayısıyla $LR = R$ olur ve $l_i \in L$, $r_i \in R$ için $1 = \sum_i l_i r_i$ yazılır. @eq:artw-rieffel eşitliğinden,
$$ \varphi = \varphi \circ \lambda(1) = \sum_i \varphi \circ \lambda(l_i) \circ \lambda(r_i) = \lambda\Bigl( \sum_i \varphi(l_i) r_i \Bigr) . $$
Böylece $\lambda$ örtendir.
:::

Rieffel teoremi @thm:artw-wedderburn için ikinci bir ispat verir. $L$'yi minimal alın. Schur lemması gereğince $E$ bir bölme halkasıdır ve $L$, $E$ üzerinde bir vektör uzayıdır. $x_1, x_2, \dots$ elemanlarının $E$ üzerinde doğrusal bağımsız olduğunu varsayın. $I_m$, $r x_1 = \dots = r x_m = 0$ olan $r \in R$ elemanlarının kümesi olsun. Bu sol idealler azalır. $x_1, \dots, x_{m+1}$ elemanlarını $L$'nin bir tabanına tamamlayın. $x_1, \dots, x_m$ elemanlarını sıfıra götüren ve öbür taban vektörlerini sabit tutan $E$-doğrusal dönüşüm $x_{m+1}$'i sıfıra götürmez. Rieffel teoremi gereğince bu dönüşüm bir $r$ için $\lambda(r)$'dir, yani $r \in I_m$ ve $r \notin I_{m+1}$ olur. Bu, Artin koşuluyla çelişir. Böylece bir $n$ için $L \cong E^n$ olur ve @thm:lmod-end-free gereğince
$$ R \cong \operatorname{End}_E(E^n) \cong M_n(E^{\mathrm{op}}) . $$

::: check chk:artw-wedderburn
1. $R = M_3(\mathbb{H})$ için @thm:artw-wedderburn içindeki $n$ ve $D$ nedir?
2. $R$ basit ve sol Artin olsun. Merkezindeki bir $k$ cismi üzerinde $6$ boyutlu bir basit modülü olsun. $\dim_k R = 36$ ise $R \cong M_n(D)$ için $n$ ve $\dim_k D$ değerlerini bulun.
3. $R = M_2(\mathbb{Q})$ ve $L = R$ için Rieffel teoreminde $E$ nedir?
:::
