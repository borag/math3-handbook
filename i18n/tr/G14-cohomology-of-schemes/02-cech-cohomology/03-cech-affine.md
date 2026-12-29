---
title: "Afin şemaların yüksek kohomolojisi yoktur"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/03-cech-affine.md
source_hash: "ff968588"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Standart kompleks

$\operatorname{Spec} A$ üzerinde $D(f)$ temel açık kümeleri bir açık örtünün doğal parçalarıdır. $D(f_1), \dots, D(f_n)$ kümeleri, ancak ve ancak $f_1, \dots, f_n$, $A$ idealini üretiyorsa $\operatorname{Spec} A$'yı örter. Bir $M$ $A$-modülü için $\widetilde{M}$ demetinin $D(f_{i_0}) \cap \dots \cap D(f_{i_p})$ üzerindeki kesitleri $M_{f_{i_0} \cdots f_{i_p}}$'dir. Demek ki Čech kompleksi, yerelleştirmelerin bir kompleksidir.

$A = M = \mathbb{Z}$, $f_1 = 2$ ve $f_2 = 3$ alın. Dizi şudur:
$$ 0 \to \mathbb{Z} \to \mathbb{Z}[\tfrac{1}{2}] \times \mathbb{Z}[\tfrac{1}{3}] \to \mathbb{Z}[\tfrac{1}{6}] \to 0 , \qquad (c_1, c_2) \mapsto c_2 - c_1 . $$ {#eq:cech-two-three}
Bu dizi tamdır. Paydasında hem yalnızca $2$'nin kuvvetleri hem de yalnızca $3$'ün kuvvetleri bulunan bir sayı bir tam sayıdır. Her $a/6^n$ kesri ayrışır, çünkü $2^n$ ve $3^n$, $\mathbb{Z}$ idealini üretir: örneğin $\frac{1}{6} = \frac{1}{2} - \frac{1}{3}$. $A = k[x, y]$, $f_1 = x$ ve $f_2 = y$ için elemanlar $A$'yı üretmez ve $\frac{1}{xy}$ ayrışmaz.

::: lemma lem:cech-standard (Standart kompleks tamdır) {lean="none: the statement is left to a later pass, with the results that use it"}
$A$ bir halka, $f_1, \dots, f_n \in A$, $A$ idealini üreten elemanlar ve $M$ bir $A$-modülü olsun. O zaman Čech diferansiyelleriyle
$$ 0 \to M \to \prod_i M_{f_i} \to \prod_{i<j} M_{f_i f_j} \to \cdots \to M_{f_1 \cdots f_n} \to 0 $$ {#eq:cech-standard}
dizisi tamdır. Demek ki $\operatorname{Spec} A$'nın $D(f_i)$ kümelerinden oluşan açık örtüsü ve $\widetilde{M}$ demeti için $\check{H}^0 = M$ ve $p > 0$ iken $\check{H}^p = 0$'dır.
:::

::: proof
$N$, dizinin herhangi bir yerdeki kohomoloji modülü olsun. Bütün $j$'ler için $N_{f_j} = 0$ ise $N = 0$'dır. Gerçekten de $x \in N$ için, bütün $j$'ler iken, bir $f_j^m$ kuvveti $x$'i sıfırlar ve $f_1^m, \dots, f_n^m$ kuvvetleri de $A$'yı üretir. Yerelleştirme iki yandan tamdır. Demek ki $N_{f_j}$, $f_j$'yi tersinir yaparak elde ettiğimiz dizinin kohomolojisidir. Bu, $D(f_j)$'nin $D(f_j) \cap D(f_i)$'lerden oluşan açık örtüsünün, başında $M_{f_j}$ bulunan dizisidir. Bu açık örtünün bir kümesi $D(f_j)$'dir. $V = D(f_j)$ ile @lem:cech-resolution gereğince dizi $0$'a homotoptur. Buradan $N_{f_j} = 0$ çıkar.
:::

@fig:cech-homotopy, $n = 3$ ve $j = 1$ için homotopiyi gösterir. $f_1$ tersinir yapıldıktan sonra, $D(f_2) \cap D(f_3)$ üzerindeki bir kozincir ile $D(f_1) \cap D(f_2) \cap D(f_3)$ üzerindeki bir kozincir aynı değerleri alır. Homotopi, değerleri $1$ indisini içeren terimlerden içermeyen terimlere taşır.

::: figure fig:cech-homotopy {fig=g14-cech-homotopy width=0.95}
$f_1$ tersinir yapıldıktan sonra $f_1, f_2, f_3$ için standart kompleks. Her terim, indislerin bir $S \subseteq \{1, 2, 3\}$ kümesine aittir. Terimler, biri $1 \in S$ ve öteki $1 \notin S$ olan eşit çiftlere ayrılır. $h$ homotopisi $1 \in S$ olan terimden eşine geri gider, dolayısıyla geriye hiçbir şey kalmaz.
:::

## Sıfırlanma teoremi

::: theorem thm:cech-affine (Afin şemaların yüksek kohomolojisi yoktur) {lean="none: Mathlib does not have the vanishing of the cohomology of quasi-coherent sheaves on affine schemes"}
$X = \operatorname{Spec} A$ bir afin şema ve $\mathcal{F}$, $X$ üzerinde bir kuazi koherent demet olsun. O zaman her $i > 0$ için $H^i(X, \mathcal{F}) = 0$'dır.
:::

$A$ halkası herhangi bir değişmeli halkadır ve Noether halkası olmak zorunda değildir.

::: proof
Planın dört adımı vardır ve $i$ üzerinde, bütün $A$ ve $\mathcal{F}$'ler için birden tümevarım kullanırız.

1. Bir $\alpha \in H^i(X, \mathcal{F})$ sınıfı, temel açık kümelerden oluşan sonlu bir açık örtünün kümeleri üzerinde $0$ hâline gelir.
2. Bütün kesişimlerin daha düşük dereceli kohomolojisi tümevarımla $0$'dır.
3. Demek ki @lem:cech-low gereğince $\alpha$, bu açık örtünün bir Čech sınıfından gelir.
4. @lem:cech-standard gereğince böyle Čech sınıfları yoktur.

*Adım 1.* $i \geq 1$ olsun ve teoremin $0 < q < i$ olan $q$ derecelerinde geçerli olduğunu varsayın. @prop:drvf-locally-zero gereğince $X$'in her noktasının, üzerinde $\alpha$'nın $0$ olduğu bir açık komşuluğu vardır. Onu $D(f)$ biçiminde alabiliriz. $X$ kuazi kompakt olduğundan bu kümelerin sonlu sayıda olanı, $D(f_1), \dots, D(f_n)$, $X$'i örter.

*Adım 2.* $U_{i_0 \dots i_p}$ kesişimi, $g = f_{i_0} \cdots f_{i_p}$ olmak üzere $D(g)$'dir. Bu, $\operatorname{Spec} A_g$ afin şemasıdır ve $\mathcal{F}|_{D(g)}$ kuazi koherenttir. Demek ki $0 < q < i$ için $H^q(D(g), \mathcal{F}) = 0$'dır. $i = 1$ için burada gösterilecek bir şey yoktur.

*Adım 3.* @lem:cech-low gereğince, $\mathfrak{U} = (D(f_j))_j$ için, $H^i(X, \mathcal{F}) \to \prod_j H^i(D(f_j), \mathcal{F})$'nin çekirdeği $\check{H}^i(\mathfrak{U}, \mathcal{F})$'dir. $\alpha$ sınıfı bu çekirdektedir.

*Adım 4.* @thm:qcoh-affine gereğince, $M = \Gamma(X, \mathcal{F})$ olmak üzere $\mathcal{F} = \widetilde{M}$'dir. Demek ki @lem:cech-standard gereğince $\check{H}^i(\mathfrak{U}, \mathcal{F}) = 0$'dır ve $\alpha = 0$'dır.
:::

İki hipotez de gereklidir. Orijini çıkarılmış düzlem afin değildir ve onda $\frac{1}{xy}$'nin sınıfı vardır. Bir cisim üzerindeki afin doğru üzerinde $H^1 \cong \mathbb{Z}$ olan bir değişmeli grup demeti vardır (@ex:shfc-sharp). Bu demet kuazi koherent değildir.

::: pitfall pit:cech-affine-all
Teorem, bir afin şemanın kohomolojisi olmadığını söylemez. Topolojik uzayının, başka değişmeli grup demetleri için sıfırdan farklı $H^i$ grupları olabilir ve $\mathcal{O}_X^\times$ tersinir elemanlar demeti böyle bir demettir: @cor:shfc-picard gereğince $H^1(X, \mathcal{O}_X^\times) = \operatorname{Pic}(X)$'tir. $A = \mathbb{Z}[\sqrt{-5}]$ için bu grup $0$ değildir.
:::

::: check chk:cech-affine

1. $\frac{1}{30}$'u, $a \in \mathbb{Z}[\frac{1}{6}]$, $b \in \mathbb{Z}[\frac{1}{10}]$ ve $c \in \mathbb{Z}[\frac{1}{15}]$ olmak üzere $a + b + c$ olarak yazın. Bu, $\mathbb{Z}$ ve $2, 3, 5$ için @eq:cech-standard dizisinin hangi kısmını gösterir?
2. @thm:cech-affine teoreminin ispatı, $X$'in kuazi kompakt olduğunu nerede kullanır?
3. $f \in A$ olsun ve @lem:cech-standard lemmasında $n = 1$ alın. Lemma ne söyler?
:::
