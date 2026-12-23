---
title: "Liflerin boyutu"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/05-vdim-fibres.md
source_hash: "ed66942a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir doğruyu ezen bir dönüşüm

::: example ex:vdim-crush ((x, y)'yi (x, xy)'ye götüren dönüşüm)
$\varphi : \mathbb{A}^2 \to \mathbb{A}^2$, $\varphi(x, y) = (x, xy)$ olsun (@fig:vdim-fibres). Lifler nelerdir?

- $a \ne 0$ ise $(a, b)$ üzerindeki lif tek bir $(a, b/a)$ noktasıdır.
- $(0, 0)$ üzerinde lif $x = 0$ doğrusunun tamamıdır.
- $b \ne 0$ olmak üzere $(0, b)$ üzerinde boştur.

Demek ki görüntü $\{ a \ne 0 \} \cup \{ (0, 0) \}$'dır. Bu yoğundur. Açık değildir. Orijini içeren bir açık küme, $a = 0$ doğrusunun sonlu sayıda noktası dışındaki bütün noktalarını, dolayısıyla $b \ne 0$ olan $(0, b)$ noktalarını da içerir. Demek ki görüntü ne açıktır ne de kapalıdır.
:::

::: figure fig:vdim-fibres {fig=g7-vdim-fibres width=0.95}
$(x, y) \mapsto (u, v) = (x, xy)$ dönüşümü. Yatay $y = c$ doğruları orijinden geçen, eğimi $c$ olan doğrulara gider. Düşey $x = 0$ doğrusu orijine gider. Sağdaki düşey eksenin geri kalanı görüntünün içinde değildir.
:::

Liflerin çoğunun boyutu $0 = 2 - 2$'dir. Bazı özel lifler daha büyüktür. Boş olmayan hiçbir lif daha küçük değildir, çünkü bu negatif bir boyut gerektirirdi. Bu ifadeler genel olarak geçerlidir.

::: theorem thm:vdim-fibres (Liflerin boyutu teoremi) {lean="none: Mathlib has no morphisms of quasi-projective varieties as maps with the Zariski topology, so the dimension of fibres has no statement there"}
$\varphi : X \to Y$, indirgenemez kuazi projektif varyetelerin baskın bir morfizması ve $r = \dim X$, $s = \dim Y$ olsun. O zaman $s \le r$ olur.

1. Her $q \in \varphi(X)$ için $\varphi^{-1}(q)$'nun her bileşeninin boyutu en az $r - s$'dir.
2. $V \subseteq \varphi(X)$ olan ve bütün $q \in V$ için $\varphi^{-1}(q)$'nun saf boyutunun $r - s$ olduğu, boş olmayan bir $V \subseteq Y$ açık kümesi vardır.
:::

Bu teoreme **liflerin boyutu teoremi** (theorem on the dimension of fibres) deriz. 1\. madde denklemleri sayar. $s$ boyutlu bir varyetenin bir noktası, bu noktanın yakınında $s$ denklemle verilir ve bunların geri çekmeleri lif için $s$ denklemdir. 2\. maddede $X$, bir açık küme üzerinde, sonlu bir morfizma farkıyla, bir afin uzayla çarpım olur.

::: proof
$\varphi^* : k(Y) \to k(X)$ homomorfizması birebirdir (@thm:mrat-function-fields), dolayısıyla @thm:vdim-trdeg gereğince $s \le r$ olur.

*1\. madde.* $Y$'nin yerine $q$'nun bir afin açık komşuluğunu, $X$'in yerine de bunun ters görüntüsünü koyun. Boyutlar değişmez. Noether normalleştirmesi gereğince sonlu ve örten bir $(g_1, \dots, g_s) : Y \to \mathbb{A}^s$ morfizması vardır. $g_i - g_i(q)$ fonksiyonlarının $Y$ içindeki ortak sıfırları sonlu sayıda $q = q_1, q_2, \dots, q_t$ noktasıdır. Demek ki $s$ tane $\varphi^*(g_i - g_i(q))$ fonksiyonunun $X$ içindeki ortak sıfırları, kapalı $\varphi^{-1}(q_1), \dots, \varphi^{-1}(q_t)$ kümelerinin ayrık birleşimini oluşturur. Bu nedenle $\varphi^{-1}(q)$'nun bir bileşeni, $X$ üzerindeki $s$ fonksiyonun sıfır kümesinin bir bileşenidir. @cor:vdim-many-equations gereğince boyutu en az $r - s$'dir.

*Afin $X$ ve $Y$ için 2. madde.* $e = r - s$ koyun. $\varphi$ baskın olduğundan $\varphi^*$ birebirdir ve $A = k[Y]$'yi $B = k[X]$'in bir alt halkası olarak görürüz. $K = k(Y)$ olsun ve $B_K \subseteq k(X)$, $b \in B$ ve $a \in A \setminus \{ 0 \}$ olmak üzere $b/a$ kesirlerinin halkası olsun. Bu, kesirler cismi $k(X)$ olan sonlu üreteçli bir $K$-cebiridir ve aşkınlık dereceleri kulelerde toplandığından (A5, @exr:aclo-tower-additive) $\operatorname{trdeg}_K k(X) = r - s = e$'dir. $K$ cismi üzerinde Noether normalleştirmesi gereğince (A7, @prop:nlst-finite-field-normalization), $K$ üzerinde cebirsel bağımsız olan ve $B_K$'nin $K[t_1, \dots, t_e]$ üzerinde sonlu olmasını sağlayan $t_1, \dots, t_e \in B_K$ vardır. $t_i$'leri $A$'daki bir ortak paydayla çarparız ve o zaman $t_i \in B$ olur.

$b_1, \dots, b_l$, $B$ $k$-cebirini üretsin. Her $b_j$, katsayıları $K[t_1, \dots, t_e]$ içinde olan monik bir denklemi sağlar. Burada $K$'nin sonlu sayıda elemanı geçer, dolayısıyla bunların bir $f \in A$, $f \ne 0$ ortak paydası vardır. Şimdi $A$'da ve $B$'de $f$ paydasına izin verin. $B_f$ halkası, alt halkası olan $A_f[t_1, \dots, t_e]$ polinom halkası üzerinde sonlu bir cebirdir. Geometride bu, sonlu bir morfizmadır:
$$ \psi = (\varphi, t_1, \dots, t_e) : \ D(\varphi^*f) \longrightarrow D(f) \times \mathbb{A}^e , $$ {#eq:vdim-generic-fibre}
ve bu morfizma baskın ve kapalıdır, dolayısıyla örtendir. Bu nedenle $D(f) \subseteq \varphi(X)$ olur. $q \in D(f)$ için $\psi$ dönüşümü sonlu ve örten bir $\varphi^{-1}(q) \to \{ q \} \times \mathbb{A}^e$ morfizmasına kısıtlanır. Demek ki @prop:vdim-finite gereğince $\dim \varphi^{-1}(q) = e$ olur. 1\. madde gereğince hiçbir bileşen daha küçük değildir.

*Genel olarak 2. madde.* $Y' \subseteq Y$ boş olmayan bir afin açık küme olsun ve $\varphi^{-1}(Y')$'yü boş olmayan $X_1, \dots, X_l$ afin açık kümeleriyle örtün. Her $X_i$, $X$ içinde yoğundur, dolayısıyla $X_i \to Y'$ baskındır ve yukarıdaki gibi bir $V_i \subseteq Y'$ kümesi vardır. $V = V_1 \cap \dots \cap V_l$ olsun. $q \in V$ için $X_i \cap \varphi^{-1}(q)$ kümeleri lifin bir açık örtüsüdür ve her birinin saf boyutu $e$'dir.
:::

2\. maddeyi $(x, y) \mapsto (x, xy)$ dönüşümü için izleyin. Burada $A = k[u, v]$, $B = k[x, y]$ ve $u = x$, $v = xy$'dir, dolayısıyla $e = 0$'dır. $x = u$ ve $y = v/u$ olduğundan $B_K = K$'dir. Ortak payda $f = u$'dur ve $D(u)$ üzerinde her lif tek bir noktadır.

## Bir görüntünün biçimi

::: definition def:vdim-constructible (İnşa edilebilir küme)
Kuazi projektif bir $X$ varyetesinin bir $C$ alt kümesi, $U$ açık ve $Z$ kapalı olmak üzere, $X$ içindeki $U \cap Z$ kümelerinin sonlu bir birleşimiyse $C$'ye **inşa edilebilir küme** (constructible set) denir.
:::

::: lean def:vdim-constructible
:::

@ex:vdim-crush içindeki görüntü inşa edilebilirdir: $a \ne 0$ açık kümesi ile $\{ (0, 0) \}$ kapalı kümesinin birleşimidir. Sonraki sonuç, hiçbir görüntünün bundan kötü olamayacağını söyler.

::: proposition prop:vdim-image (Görüntüler inşa edilebilirdir) {lean="none: Mathlib has Chevalley's theorem for finitely presented morphisms of schemes, not for morphisms of quasi-projective varieties as sets of points"}
$\varphi : X \to Y$, kuazi projektif varyetelerin bir morfizması olsun. $C \subseteq X$ inşa edilebilir ise $\varphi(C)$, $Y$ içinde inşa edilebilirdir. $X$ ve $Y$ indirgenemez ve $\varphi$ baskın ise $\varphi(X)$, $Y$'nin boş olmayan bir açık alt kümesini içerir.
:::

::: proof
İkinci iddia @thm:vdim-fibres teoreminin bir parçasıdır. Birincisi için, $C$ kuazi projektif $U \cap Z$ varyetelerinin sonlu bir birleşimidir ve bunların sonlu sayıda bileşeni vardır. Demek ki indirgenemez $X$ için $\varphi(X)$'in inşa edilebilir olduğunu göstermek yeter. Kendisi de indirgenemez olan $Y' = \overline{\varphi(X)}$'in boyutu üzerinde tümevarım kullanırız. $Y'$'nün, $V \subseteq \varphi(X)$ olan, boş olmayan bir $V$ açık alt kümesi vardır ve şu geçerlidir:
$$ \varphi(X) = V \cup \varphi(\varphi^{-1}(Y' \setminus V)) . $$
Kapalı $\varphi^{-1}(Y' \setminus V)$ kümesinin her bileşeninin görüntüsü, boyutu $\dim Y'$'den küçük olan $Y' \setminus V$'nin içindedir. Demek ki bu sonlu sayıdaki görüntü tümevarımla inşa edilebilirdir ve $V$, $Y$ içinde inşa edilebilirdir.
:::

## Lifler yalnızca yukarı sıçrayabilir

::: corollary cor:vdim-semicontinuous (Lif boyutunun sıçramaları) {lean="none: Mathlib has no theorem on the dimension of fibres of morphisms of varieties, so the semicontinuity of the fibre dimension has no statement there"}
$\varphi : X \to Y$, kuazi projektif varyetelerin bir morfizması olsun. $p \in X$ için $e(p)$, $\varphi^{-1}(\varphi(p))$ lifinin $p$'yi içeren bileşenlerinin boyutlarının en büyüğü olsun. $m \ge 0$ olsun.

1. $\{ p \in X : e(p) \ge m \}$ kümesi $X$ içinde kapalıdır.
2. $\varphi$ kapalı kümeleri kapalı kümelere götürüyorsa, örneğin $X$ projektif ise (@cor:mrat-image), $\{ q \in Y : \dim \varphi^{-1}(q) \ge m \}$ kümesi $Y$ içinde kapalıdır.
:::

İspat @exr:vdim-semicontinuous alıştırmasıdır. $(x, y) \mapsto (x, xy)$ dönüşümü için $x = 0$ doğrusu üzerinde $e(p) = 1$, dışında $e(p) = 0$'dır, dolayısıyla 1. madde @fig:vdim-fibres içinde görülür. Görüntüsü kapalı olmadığından bu dönüşüm için 2. madde $m = 0$ iken yanlıştır.

::: check chk:vdim-fibres
1. $\varphi : \mathbb{A}^3 \to \mathbb{A}^2$, $\varphi(x, y, z) = (xy, z)$ olsun. Bütün liflerin ve bileşenlerinin boyutlarını bulun.
2. Baskın bir morfizma indirgenemez bir yüzeyden indirgenemez bir eğriye gider. Sonlu bir küme olan bir lifi olabilir mi? Boş bir lifi olabilir mi?
3. $\mathbb{A}^2 \to \mathbb{A}^2$, $(x, y) \mapsto (x, xy)$'nin görüntüsü kuazi projektif bir varyete, yani kapalı bir kümenin açık bir alt kümesi midir?
:::
