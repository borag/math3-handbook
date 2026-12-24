---
title: Kesten ölçütü
source: content/G17-geometric-group-theory/07-amenability/06-amen-kesten.md
source_hash: "6a44a190"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İzoperimetrik sabit, bütün sonlu kümeler üzerinden alınan bir infimumdur. Şimdi aynı bilgiyi bir operatörde bulacağız. @sec:grow-harmonic kısmında olduğu gibi $\ell^2(G)$, $\sum |f(x)|^2 < \infty$ koşulunu sağlayan $f \colon G \to \mathbb{C}$ fonksiyonlarının Hilbert uzayı olsun ve şunu tanımlayalım:
$$ (Af)(x) = \frac{1}{|S|} \sum_{s \in S} f(xs) . $$ {#eq:amen-average}
Yani $A$, $x$ noktasındaki değerin yerine komşular üzerinden alınan ortalamayı koyar. $S$ simetrik olduğu için $A$ öz-eşleniktir ve $A$ üniter operatörlerin bir ortalaması olduğu için $\|A\| \leq 1$ olur. Norm $1$'e ne kadar yakındır? @prop:sptr-numerical-norm gereğince norm, $|\langle Af, f \rangle|$ sayılarının $\|f\| = 1$ olan bütün $f$'ler üzerinden supremumudur ve süreklilikten dolayı sonlu destekli $f$'ler yeterlidir.

Sonlu ve boş olmayan bir $F$ kümesi için $f = |F|^{-1/2} \, 1_F$ olsun; o hâlde $\|f\| = 1$ olur. Bu durumda $\langle Af, f \rangle$, $x \in F$ ve $xs \in F$ olan $(x, s)$ ikililerinin sayısının $\frac{1}{|S| \, |F|}$ katıdır. $x \in F$ olan $|S| \, |F|$ ikili vardır ve @eq:amen-count eşitliğine göre bunların $|\partial F|$ tanesinde $xs \notin F$ olur. Demek ki
$$ 1 - \langle Af, f \rangle = \frac{|\partial F|}{|S| \, |F|} . $$ {#eq:amen-indicator}
Bu kesin bir eşitliktir. $1 \in S$ elemanından gelen ilmekler ve mertebesi $2$ olan elemanlar iki tarafta da doğru sayılır. Bu eşitlik şu harfi akla getirir:
$$ \kappa = \frac{h(G, S)}{|S|} , \qquad 0 \leq \kappa \leq 1 . $$

::: theorem thm:amen-cheeger (Sınır ve norm)
Her sonlu üreteçli $G$ grubu ve her sonlu simetrik $S$ üreteç kümesi için şu geçerlidir:
$$ \frac{\kappa^2}{2} \leq 1 - \sqrt{1 - \kappa^2} \leq 1 - \|A\| \leq \kappa . $$ {#eq:amen-cheeger}
:::

Üst sınır, sınırı küçük olan bir kümenin $A$'nın neredeyse hiç değiştirmediği bir fonksiyon verdiğini söyler. Alt sınır için bir fonksiyondan bir küme bulmamız gerekir. Kısım 7.3'teki gibi düzey kümelerini alırız.

::: proof
*Üst sınır.* @eq:amen-indicator eşitliğine göre sonlu ve boş olmayan her $F$ için $\|A\| \geq 1 - |\partial F| / (|S| \, |F|)$ olur. Sağ tarafta $F$ üzerinden infimum alın.

*Alt sınır.* $f$ sonlu destekli olsun ve $\|f\| = 1$ olsun. $|\langle Af, f \rangle| \leq \langle A|f|, |f| \rangle$ olduğu için $f \geq 0$ varsayabiliriz. $\theta = \langle Af, f \rangle \geq 0$ diyelim ve şu toplamı ele alalım:
$$ I = \sum_{x \in G} \sum_{s \in S} |f(xs)^2 - f(x)^2| . $$

*$I$ toplamı büyüktür.* $t > 0$ için $F_t = \{ x : f(x)^2 > t \}$ olsun. Bir $(x, s)$ ikilisi için $|f(xs)^2 - f(x)^2|$ sayısı, $x$ ile $xs$ elemanlarından yalnız birinin $F_t$ içinde olduğu $t > 0$ sayılarının kümesinin uzunluğudur. Sabit bir $t$ için böyle $2|\partial F_t|$ ikili vardır, çünkü her ayrıt iki ucundan da görülür. Dolayısıyla
$$ I = 2 \int_0^\infty |\partial F_t| \, dt \geq 2h \int_0^\infty |F_t| \, dt = 2h \sum_x f(x)^2 = 2h , \qquad h = h(G, S) . $$

*$I$ toplamı çok büyük değildir.* $|f(xs)^2 - f(x)^2| = |f(xs) - f(x)| \cdot (f(xs) + f(x))$ eşitliği vardır. Kareleri açın ve her $s$ için $\sum_x f(xs)^2 = 1$ olduğunu kullanın:
$$ \sum_{x, s} (f(xs) - f(x))^2 = 2|S|(1 - \theta) , \qquad \sum_{x, s} (f(xs) + f(x))^2 = 2|S|(1 + \theta) . $$
Cauchy-Schwarz eşitsizliğine göre $I \leq 2|S| \sqrt{(1 - \theta)(1 + \theta)}$ olur.

İki kestirim birlikte $h \leq |S| \sqrt{1 - \theta^2}$ verir, yani $\theta^2 \leq 1 - \kappa^2$ olur. $f$ üzerinden alınan supremum $\|A\| \leq \sqrt{1 - \kappa^2}$ verir. @eq:amen-cheeger içindeki ilk eşitsizlik, $(1 - \frac12\kappa^2)^2 \geq 1 - \kappa^2$ olduğu için geçerlidir.
:::

::: theorem thm:amen-kesten (Kesten ölçütü)
$S$, $G$'nin sonlu simetrik bir üreteç kümesi olsun ve $A$, $\ell^2(G)$ üzerindeki ortalama alma operatörü olsun. Aşağıdakiler denktir:

1. $G$ amenabldır;
2. $\|A\| = 1$;
3. $1$, $A$'nın spektrumundadır.

Buna **Kesten ölçütü** (Kesten's criterion) denir.
:::

::: proof
@thm:amen-cheeger gereğince $\|A\| = 1$ ancak ve ancak $\kappa = 0$ ise, yani $h(G, S) = 0$ ise geçerlidir. $1 \in \sigma(A)$ ise $\|A\| \geq 1$ olur. Şimdi $h(G, S) = 0$ olsun. @eq:amen-indicator eşitliğine göre $\langle Af, f \rangle$ sayılarının birim vektörler üzerinden supremumu en az $1$'dir ve en çok $\|A\| \leq 1$'dir. Bu supremum, öz-eşlenik bir operatörün spektrumunda bulunur (@thm:sptr-self-adjoint), bu yüzden $1 \in \sigma(A)$ olur.
:::

Sonsuz bir amenabl grupta $1$ spektrumdadır ama bir özdeğer değildir: $\ell^2(G)$ uzayının $0$ dışında hiçbir fonksiyonu harmonik değildir (@lem:grow-laplacian). Sonlu bir grupta sabit fonksiyonlar özvektörlerdir.

## Serbest grup için norm

::: proposition prop:amen-free-norm ($F_2$ için norm)
$F_2$ ve $a, b$ tabanı için, $S = \{ a^{\pm 1}, b^{\pm 1} \}$ olmak üzere, $\|A\| = \frac{\sqrt3}{2} = 0.8660\dots$ olur.
:::

::: proof
*Üst sınır.* Burada $h = 2$ ve $|S| = 4$ olduğundan $\kappa = \frac12$ olur. @thm:amen-cheeger gereğince $\|A\| \leq \sqrt{1 - \frac14} = \frac{\sqrt3}{2}$ bulunur.

*Alt sınır.* $n \geq 1$ için $f_n(x) = 3^{-|x|/2}$ değerini $1 \leq |x| \leq n$ olduğunda alalım, diğer bütün $x$'ler için de $f_n(x) = 0$ olsun. Uzunluğu $k$ olan $4 \cdot 3^{k-1}$ kelime vardır. Bu yüzden $1$'den $n$'ye kadar her $k$, $\|f_n\|^2$ sayısına $\frac43$ kadar katkı yapar ve $\|f_n\|^2 = \frac43 n$ olur. $\langle Af_n, f_n \rangle$ için, $1 \leq k < n$ olmak üzere $k$ ve $k + 1$ uzunlukları arasındaki ayrıtlar üzerinden toplarız. Bunlardan $4 \cdot 3^k$ tane vardır ve her biri iki ucundan da görülür:
$$ \langle Af_n, f_n \rangle = \frac14 \cdot 2 \sum_{k=1}^{n-1} 4 \cdot 3^k \cdot 3^{-k/2} \cdot 3^{-(k+1)/2} = \frac{2}{\sqrt3}(n - 1) . $$
Demek ki $\|A\| \geq \frac{2}{\sqrt3}(n - 1) \cdot \frac{3}{4n} = \frac{\sqrt3}{2} \big( 1 - \frac1n \big)$ eşitsizliği her $n$ için geçerlidir.
:::

Serbest grup, $\|A\| \leq \sqrt{1 - \kappa^2}$ sınırının genel olarak daha iyi olamayacağını gösterir. @eq:amen-cheeger içindeki sayılar $0.125 \leq 0.1340 \leq 0.1340 \leq 0.5$ olur.

*Üst sınırın ikinci bir ispatı.* $F_2$'nin tamamı üzerinde $q(x) = 3^{-|x|/2}$ olsun (@fig:amen-radial). Bir $x \neq 1$ köşesinin daha kısa olan bir komşusu ve daha uzun olan üç komşusu vardır, bu yüzden
$$ (Aq)(x) = \tfrac14 \big( \sqrt3 + 3 \cdot \tfrac{1}{\sqrt3} \big) q(x) = \tfrac{\sqrt3}{2} \, q(x) . $$
$1$ köşesinin daha uzun olan dört komşusu vardır ve $(Aq)(1) = \frac{1}{\sqrt3} \leq \frac{\sqrt3}{2}$ olur. Demek ki $q$, her yerde $Aq \leq \frac{\sqrt3}{2} q$ eşitsizliğini sağlayan pozitif bir fonksiyondur. Schur testine göre (@prop:bop-schur) bu, $\|A\| \leq \frac{\sqrt3}{2}$ verir. $q$ fonksiyonu $\ell^2(F_2)$ içinde değildir ve $f_n$ fonksiyonları onun sonlu parçalarıdır.

::: figure fig:amen-radial {fig=g17-amen-radial width=0.8}
Ağaç üzerinde $q(x) = 3^{-|x|/2}$ fonksiyonu. Bir diskin alanı $q(x)^2 = 3^{-|x|}$ ile orantılıdır. Uzunluğu aynı $k \geq 1$ sayısı olan bütün kelimelerin toplam alanı, $1$'deki diskin alanının $\frac43$ katıdır, bu yüzden bütün uzunluklar üzerinden toplam sonsuzdur.
:::

::: check chk:amen-kesten
1. İki elemanlı bir grup için @eq:amen-cheeger içindeki bütün sayıları bir kez $S = \{ s \}$ ile, bir kez de $S = \{ 1, s \}$ ile hesaplayın. Birinci durumda $-1$ spektrumda mıdır?
2. $F_m$'nin $m$ elemanlı bir tabanı olsun. $\kappa$'yı ve $\|A\|$ için teoremin verdiği üst sınırı hesaplayın.
3. Sonsuz bir $G$ için $1_G$'nin bir $f$ fonksiyonu olarak alınmasına neden izin verilmez?
:::
