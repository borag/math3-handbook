---
title: "Cartier bölenleri"
source: content/G13-schemes/09-line-bundles-and-divisors/05-lbd-cartier.md
source_hash: "cf896a8a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yerel denklemler

Bir Weil böleni kapalı alt kümelerin bir toplamıdır. Bir Cartier böleni ise bir yerel denklemler kümesidir. Normal olsun ya da olmasın, her tamlık şeması üzerinde anlamlıdır. $X$, fonksiyon cismi $K = K(X)$ olan bir tamlık şeması olsun.

::: definition def:lbd-cartier (Cartier böleni) {lean="none: Mathlib has no Cartier divisors"}
$X$ üzerinde bir **Cartier böleni** (Cartier divisor), $U_i$'leri boş olmayan bir $X = \bigcup_i U_i$ açık örtüsü ve bütün $i, j$ için $f_i/f_j \in \mathcal{O}_X(U_i \cap U_j)^\times$ olan $f_i \in K^\times$ elemanlarıyla verilir. $f_i$'ler onun *yerel denklemleridir*. Bütün $i, j$ için $f_i/g_j \in \mathcal{O}_X(U_i \cap V_j)^\times$ ise iki $(U_i, f_i)$ ve $(V_j, g_j)$ ailesi aynı Cartier bölenini verir.
:::

Demek ki bir Cartier böleni, $\mathcal{K}$, değeri $K$ olan sabit demet olmak üzere, $\mathcal{K}^\times/\mathcal{O}_X^\times$ bölüm demetinin bir global kesitidir. $X$ indirgenemez olduğundan boş olmayan her $U$ açık kümesi için $\mathcal{K}(U) = K$'dir. Grubu toplamsal yazarız: $D + E$'nin yerel denklemleri, ortak bir örtü üzerinde, $f_ig_i$'lerdir. $f \in K^\times$ için $\operatorname{div} f$ *esas* Cartier böleninin yerel denklemi, $X$ üzerinde, tek bir $f$'dir. $D - E$ esas ise $D \sim E$ yazarız.

Tamlık şeması olmayan bir şema üzerinde $\mathcal{K}$'nin yerini alan bir demet gerekir. Onun, $\mathcal{O}_X(U)$ halkalarının tam kesirler halkalarıyla yapılan alışılmış betimlemesi, genelde bir ön demet vermez. Kleiman bundan doğan hataları açıklar [@kleiman1979]. Bu demete ihtiyacımız yoktur.

::: definition def:lbd-sheaf-of-divisor (Bir bölenin demeti) {lean="none: the definition uses Cartier divisors, which Mathlib does not have"}
$D$, $X$ üzerinde, $U_i$ üzerindeki yerel denklemleri $f_i$ olan bir Cartier böleni olsun. $D$ için **Cartier böleninin demeti** (sheaf of a Cartier divisor), $\mathcal{K}$'nin, $U_i$ üzerinde $f_i^{-1}$ ile üretilen $\mathcal{O}_X(D)$ alt modülüdür.
:::

İyi tanımlıdır, çünkü $f_i^{-1}$ ve $f_j^{-1}$, $U_i \cap U_j$ üzerinde bir tersinir eleman çarpanıyla ayrılır. Tersinirdir ve $U_i$ üzerindeki tabanı $f_i^{-1}$'dir. Sıfırdan farklı bir $g \in K$, ancak ve ancak $gf_i \in \mathcal{O}_X(U_i)$ ise $\mathcal{O}_X(D)$'nin $U_i$ üzerindeki bir kesitidir. Demek ki kesitler, kutupları en çok $D$'nin izin verdikleri olan fonksiyonlardır.

::: example ex:lbd-hyperplane (Bir hiperdüzlemin katları)
$A$ bir tamlık bölgesi ve $H = V_+(x_0)$, $\mathbb{P}^n_A$'da, $U_i$ üzerindeki yerel denklemi $x_0/x_i$ olan hiperdüzlem olsun. $\mathcal{O}(dH)$ demetinin $U_i$ üzerindeki tabanı $(x_i/x_0)^d$'dir. Demek ki $s \mapsto s/x_0^d$, bir $\mathcal{O}(d) \to \mathcal{O}(dH)$ izomorfizmasıdır. $d \geq 0$ ve $n \geq 1$ için kesitler, derecesi $d$ olan bir $F$ formuyla $F/x_0^d$ kesirleridir.
:::

::: theorem thm:lbd-cartier-pic (Cartier bölenleri ve doğru demetleri) {lean="none: the statement uses Cartier divisors, which Mathlib does not have"}
$X$ bir tamlık şeması olsun.

1. $D \mapsto \mathcal{O}_X(D)$ dönüşümü, Cartier bölenlerinden $\mathcal{K}$'nin tersinir alt modüllerine bir birebir eşlemedir. $\mathcal{O}_X(D) \otimes \mathcal{O}_X(E) \cong \mathcal{O}_X(D + E)$ ve $\mathcal{O}_X(D)^\vee \cong \mathcal{O}_X(-D)$'yi sağlar.
2. Ancak ve ancak $D \sim E$ ise $\mathcal{O}_X(D) \cong \mathcal{O}_X(E)$'dir.
3. $X$ üzerindeki her tersinir demet bir $\mathcal{O}_X(D)$'ye izomorftur.

Demek ki Cartier bölenlerinin esas olanlar modülündeki grubu $\operatorname{Pic}(X)$'e izomorftur.
:::

::: proof
1. $\mathcal{L} \subseteq \mathcal{K}$ tersinir olsun. Bir örtünün kümeleri üzerinde bir $e_i \in K^\times$ tabanı vardır. $f_i = e_i^{-1}$'ler bir Cartier böleninin yerel denklemleridir, çünkü iki taban bir tersinir eleman çarpanıyla ayrılır. Bu, $\mathcal{O}_X(D) = \mathcal{L}$ olan biricik $D$'dir. $K$'deki çarpma bir $\mathcal{O}_X(D) \otimes \mathcal{O}_X(E) \to \mathcal{O}_X(D + E)$ morfizması verir. Bu morfizma $f_i^{-1} \otimes g_i^{-1}$ tabanını $(f_ig_i)^{-1}$ tabanına gönderir, dolayısıyla bir izomorfizmadır. $E = -D$ için duali elde ederiz.
2. 1\. madde gereğince $E = 0$'ı ele almak yeter. $D = \operatorname{div} f$ ise $\mathcal{O}_X(D) = \mathcal{O}_Xf^{-1} \cong \mathcal{O}_X$'tir. Tersine, $\mathcal{O}_X \to \mathcal{O}_X(D)$ bir izomorfizma ve $h \in K^\times$, $1$'in görüntüsü olsun. O zaman $\mathcal{O}_X(D) = \mathcal{O}_Xh = \mathcal{O}_X(\operatorname{div} h^{-1})$'dir. Demek ki 1. madde gereğince $D = \operatorname{div} h^{-1}$'dir.
3. $\mathcal{L}$ tersinir ve $\eta$, $X$'in jenerik noktası olsun. $\mathcal{L}_\eta$ sapı, $\mathcal{O}_{X, \eta} = K$ üzerinde boyutu $1$ olan bir vektör uzayıdır. Bir $\mathcal{L}_\eta \cong K$ izomorfizması seçin. Boş olmayan $U$ açık kümeleri için $\mathcal{L}(U) \to \mathcal{L}_\eta$ dönüşümleri bir $\mathcal{L} \to \mathcal{K}$ morfizması verir. Bu birebirdir: üzerinde $\mathcal{L}$'nin bir tabanı olan bir açık kümede, bir fonksiyonu $\eta$'daki filizine gönderen birebir dönüşüm (@prop:schm-function-field) ve ardından $K^\times$'in bir elemanıyla çarpmadır. Demek ki $\mathcal{L}$, $\mathcal{K}$'nin bir tersinir alt modülüne izomorftur ve 1. madde uygulanır.
:::

$A$ bir tamlık bölgesi olmak üzere $X = \operatorname{Spec} A$ için $\mathcal{K}$'nin tersinir alt modülleri, tersinir kesirli ideallerin demetleridir. Demek ki teorem, @prop:lbd-dedekind önermesinin birinci iddiasını içerir.

## Efektif bölenler

Bütün yerel denklemler regüler fonksiyonlarsa bir kapalı alt şema tanımlarlar. Bu, her şema üzerinde anlamlıdır.

::: definition def:lbd-effective (Efektif Cartier böleni) {lean="none: the definition uses Cartier divisors, which Mathlib does not have"}
Bir $X$ şeması üzerinde bir **efektif Cartier böleni** (effective Cartier divisor), $\mathcal{I}_D$ [[sheaf-of-ideals|ideal demeti]] tersinir olan bir $D$ kapalı alt şemasıdır. Buna denk olarak, $X$'in $\operatorname{Spec} A$ afin açık kümeleriyle öyle bir örtüsü vardır ki bunların üzerinde $D$, $f \in A$ sıfır bölen olmamak üzere, tek bir $f = 0$ denklemiyle verilir.
:::

İki biçim uyuşur, çünkü $A \to fA$, $a \mapsto af$, ancak ve ancak $f$ sıfır bölen değilse birebirdir. Bir tamlık şeması üzerinde efektif Cartier bölenleri, $f_i \in \mathcal{O}_X(U_i)$ olan Cartier bölenleridir. O zaman
$$ \mathcal{I}_D = \mathcal{O}_X(-D) , $$ {#eq:lbd-ideal-sheaf}
olur, çünkü ikisinin de $U_i$ üzerindeki tabanı $f_i$'dir. Bu denklemi, herhangi bir şema üzerinde efektif $D$ için $\mathcal{O}_X(-D)$'nin tanımı olarak kullanır ve $\mathcal{O}_X(D) = \mathcal{I}_D^\vee$ koyarız. $\mathcal{I}_D \to \mathcal{O}_X$ içermesi $\mathcal{I}_D^\vee$'nin bir kesitidir. Ona $\mathcal{O}_X(D)$'nin $1_D$ *kanonik kesiti* deriz. Bir tamlık şeması üzerinde bu, $1 \in K$ fonksiyonudur.

::: example ex:lbd-effective (Hangi denklemlere izin vardır)
1. $\operatorname{Spec}\mathbb{Z}[x]$'te $6 = 0$ denklemi, $2$ ve $3$ üzerindeki liflerin birleşimi olan bir efektif Cartier böleni verir. $x^2 = 0$ denklemi indirgenmiş olmayan bir bölen verir.
2. $X = \operatorname{Spec} k[x, \varepsilon]/(\varepsilon^2)$ olsun. $x = 0$ denklemi bir efektif Cartier böleni, $\operatorname{Spec} k[\varepsilon]/(\varepsilon^2)$ şemasını verir. $\varepsilon = 0$ denklemi vermez, çünkü $\varepsilon \cdot \varepsilon = 0$'dır. Onun kapalı alt şeması, noktaları $X$'inkilerle aynı olan $\operatorname{Spec} k[x]$ doğrusudur.
3. $\mathbb{A}^2_k$'nin orijini bir efektif Cartier böleni değildir. $(x, y)$ ideali için orijinde iki üreteç gerekir.
:::

$\mathcal{L}$, $X$ üzerinde tersinir ve $s \in \Gamma(X, \mathcal{L})$ olsun. $Z(s)$ *sıfır şeması*, ideal demeti, üzerinde $\mathcal{L}$'nin bir $e$ tabanı olan her açık kümede $s/e$ ile üretilen kapalı alt şemadır. Başka bir taban $s/e$'yi bir tersinir eleman çarpanıyla değiştirir. Böyle her $s/e$ yerel halkalarda sıfır bölen değilse $s$ kesiti *düzenlidir*. Bir tamlık şeması üzerinde her $s \neq 0$ kesiti düzenlidir.

::: proposition prop:lbd-zeros (Bölenler kesitlerin sıfırlarıdır) {lean="none: the statement uses Cartier divisors, which Mathlib does not have"}
$X$ bir şema olsun.

1. $s$, $\mathcal{L}$'nin düzenli bir kesiti ise $Z(s)$ bir efektif Cartier bölenidir ve kanonik kesiti $s$'ye gönderen bir $\mathcal{O}_X(Z(s)) \cong \mathcal{L}$ izomorfizması vardır.
2. Her $D$ efektif Cartier böleni için $1_D$ kanonik kesiti düzenlidir ve $Z(1_D) = D$'dir.
:::

::: proof
1. $\mathcal{L}^\vee \to \mathcal{O}_X$, $\lambda \mapsto \lambda(s)$, morfizması $e^\vee$ dual tabanını $s/e$'ye gönderir. Demek ki görüntüsü $Z(s)$'nin ideal demetidir ve $s$ düzenli olduğundan morfizma birebirdir. Demek ki $\mathcal{I}_{Z(s)} \cong \mathcal{L}^\vee$'dir. Dual izomorfizma $\mathcal{L} \cong \mathcal{O}_X(Z(s))$'dir. Onun altında $s$, $\mathcal{L}^\vee$ üzerindeki $\lambda \mapsto \lambda(s)$ dönüşümü olarak, $\mathcal{I}_{Z(s)}$'nin içermesine karşılık gelir.
2. $f$, $D$'nin bir yerel denklemi olsun. O zaman $f$, $\mathcal{I}_D$'nin bir tabanıdır ve $1_D = f \cdot f^\vee$'dir. Demek ki $1_D/f^\vee = f$'dir.
:::

@sec:lbd-opening kısmının $P$ ideali için $\widetilde{P}$'nin $2$ kesitinin sıfır şeması $\operatorname{Spec} A/P$, yani indirgenmiş tek bir noktadır. Demek ki, $P$ bir bölen olarak alınınca, $\widetilde{P} \cong \mathcal{O}_X(P)$'dir. İdeal demeti olarak $\widetilde{P} = \mathcal{O}_X(-P)$'dir. İkisi de doğrudur, çünkü $2P \sim 0$'dır.

::: check chk:lbd-cartier
1. $(1 : 1)$ noktasının Cartier böleninin $\mathbb{P}^1_k$ üzerindeki yerel denklemlerini bulun. Demeti hangi $\mathcal{O}(d)$'dir?
2. $D$, $\mathbb{A}^1_k$ üzerindeki $0$ noktasının böleni olsun. $n \in \mathbb{Z}$ için $\Gamma(\mathbb{A}^1_k, \mathcal{O}(nD))$'yi bulun.
3. $x$, $y$, $x + y$ elemanlarından hangisi $\operatorname{Spec} k[x, y]/(xy)$ üzerinde bir efektif Cartier böleni tanımlar?
4. $\mathbb{P}^2_k$ üzerinde $\mathcal{O}(1)$ demetinin $x_0$, $\mathcal{O}(3)$ demetinin $x_0x_1^2$ kesiti vardır. Sıfır şemalarını bulun ve $Z(x_0x_1^2)$'nin hangi noktalarda indirgenmiş olmadığını söyleyin.
:::
