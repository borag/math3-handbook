---
title: Düzlem kafesleri ve kristalografik kısıtlama
source: content/G2-classical-geometry/04-wallpaper-groups/03-wpg-lattices.md
source_hash: "0e08d95a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:wpg-chessboard içindeki satranç tahtasının ötelemelerinin vektörleri, $m + n$ çift olan $(m, n)$ noktalarıdır. $(2, 0)$ ve $(0, 2)$ vektörleri bu kümededir ama kümenin tamamını vermezler: $(1, 1)$ onların katlarının toplamı değildir. $(1, 1)$ ve $(1, -1)$ vektörleri ise kümenin tamamını verir. Bu kısımda böyle vektör kümelerini, iyi bir tabanın nasıl seçileceğini ve hangi dönmelerin bu kümeleri kendi üzerine eşleyebileceğini inceleyeceğiz.

::: definition def:wpg-lattice (Düzlem kafesi)
$\mathbf{u}$ ve $\mathbf{v}$ doğrusal bağımsız olmak üzere, $\Lambda = \mathbb{Z}\mathbf{u} + \mathbb{Z}\mathbf{v}$ biçimindeki bir vektör kümesine **düzlem kafesi** (plane lattice) denir. $\mathbf{u}, \mathbf{v}$ ikilisi $\Lambda$'nın bir tabanıdır. $0$, $\mathbf{u}$, $\mathbf{u} + \mathbf{v}$ ve $\mathbf{v}$ köşelerine sahip paralelkenar da $\Lambda$'nın bir [hücre]{.idx}sidir.
:::

::: lean def:wpg-lattice
:::

Böylece $\mathbb{Z}^2$ bir düzlem kafesidir. @lem:wpg-discrete-translations gereğince, iki bağımsız öteleme içeren her ayrık grubun $\Lambda$ kümesi de bir düzlem kafesidir. $\mathbb{Z}(1, 0) + \mathbb{Z}(\sqrt{2}, 0)$ kümesi bir düzlem kafesi değildir: vektörleri tek bir doğru üzerindedir ve $0$'a istendiği kadar yaklaşır. Soyut bir grup olarak düzlem kafesi, rankı $2$ olan serbest Abel grubudur (@def:fab-free-abelian).

$\mathbf{u}', \mathbf{v}'$ başka bir tabansa, $a, b, c, d$ tam sayılar olmak üzere $\mathbf{u}' = a\mathbf{u} + b\mathbf{v}$ ve $\mathbf{v}' = c\mathbf{u} + d\mathbf{v}$ olur; tersi de aynı biçimdedir. Tam sayılardan oluşan bu iki matris birbirinin tersidir. Bu yüzden determinantları çarpımı $1$ olan tam sayılardır, yani $ad - bc = \pm 1$. Dolayısıyla bir hücrenin alanı $|\det(\mathbf{u}, \mathbf{v})|$ tabana bağlı değildir. Bu sayı [kafesin alanı]{.idx}dır.

Bir kafesin grubu $H(\Lambda) = \{A \in O(2) : A\Lambda = \Lambda\}$ kümesidir. Bu grup her zaman $-I$ matrisini içerir. $R_{2\pi k/n}$ dönme matrislerinden oluşan $n$ elemanlı devirli gruba $C_n$ deriz. Bu dönmeleri ve $n$ yansıma matrisini içeren, mertebesi $2n$ olan dihedral gruba da, @thm:ipl-leonardo içindeki gibi, $D_n$ deriz.

::: definition def:wpg-reduced-basis (İndirgenmiş taban)
Bir düzlem kafesinin $\lVert \mathbf{u} \rVert \le \lVert \mathbf{v} \rVert$ ve $2|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert^2$ koşullarını sağlayan bir $\mathbf{u}, \mathbf{v}$ tabanına **indirgenmiş taban** (reduced basis) denir.
:::

::: lean def:wpg-reduced-basis
:::

Satranç tahtası kafesinin $(1, 1)$, $(1, -1)$ tabanı indirgenmiştir. $\mathbb{Z}^2$ için $(1, 0)$, $(1, 1)$ tabanı indirgenmiş değildir, çünkü $2 (1, 0) \cdot (1, 1) = 2 > 1$.

::: proposition prop:wpg-reduced-basis (İndirgenmiş tabanlar) {lean="none: the proof is long and is left to a later pass"}
1. Her düzlem kafesinin bir indirgenmiş tabanı vardır.
2. $\mathbf{u}, \mathbf{v}$ indirgenmiş bir taban olsun. O zaman $\mathbf{u}$, $\Lambda$'nın sıfırdan farklı en kısa vektörlerinden biridir. $\mathbf{v}$ ise $\Lambda$'nın $\mathbb{R}\mathbf{u}$ doğrusu üzerinde olmayan en kısa vektörlerinden biridir. $\Lambda$'nın bu doğrunun dışında kalan ve uzunluğu $\lVert \mathbf{v} \rVert$ olan vektörleri $\pm\mathbf{v}$ vektörleridir. $\varepsilon = \pm 1$ olmak üzere $2\mathbf{u} \cdot \mathbf{v} = \varepsilon \lVert \mathbf{u} \rVert^2$ ise bunlara $\pm(\mathbf{v} - \varepsilon\mathbf{u})$ da eklenir.
:::

::: proof
(1) Herhangi bir tabandan başlayın. $\mathbf{v}$ daha kısaysa $\mathbf{u}$ ile $\mathbf{v}$'nin yerini değiştirin. $k$, $\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2$ sayısına en yakın tam sayı olsun ve $\mathbf{v}$ yerine $\mathbf{v} - k\mathbf{u}$ yazın. Bu yine bir tabandır ve artık $|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert^2 / 2$ olur. $\lVert \mathbf{v} \rVert \ge \lVert \mathbf{u} \rVert$ ise taban indirgenmiştir. Değilse yerlerini değiştirin ve işlemi tekrarlayın. Her yer değiştirme $\mathbf{u}$'yu kesin olarak kısaltır ve bir disk $\Lambda$'nın yalnızca sonlu sayıda vektörünü içerir, bu yüzden işlem durur.

(2) $a$ ve $b$ tam sayı olmak üzere $\mathbf{w} = a\mathbf{u} + b\mathbf{v}$ olsun. $2|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert^2$ koşulundan şunu elde ederiz:
$$\lVert \mathbf{w} \rVert^2 = a^2 \lVert \mathbf{u} \rVert^2 + 2ab\, \mathbf{u} \cdot \mathbf{v} + b^2 \lVert \mathbf{v} \rVert^2 \ge (a^2 - |ab|) \lVert \mathbf{u} \rVert^2 + b^2 \lVert \mathbf{v} \rVert^2.$$
$b \ne 0$ olsun. $|a| \ge |b|$ ise sağ taraf en az $b^2 \lVert \mathbf{v} \rVert^2$ olur. $|a| < |b|$ ise $a^2 - |ab| \ge -b^2/4$ ve $\lVert \mathbf{u} \rVert \le \lVert \mathbf{v} \rVert$ koşulları en az $\frac{3}{4} b^2 \lVert \mathbf{v} \rVert^2$ verir. Her iki durumda $\lVert \mathbf{w} \rVert \ge \lVert \mathbf{v} \rVert$ olur ve eşitlik yalnızca $|b| = 1$ iken sağlanır. $b = \pm 1$ için sınır $\lVert \mathbf{w} \rVert^2 \ge |a|(|a| - 1) \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2$ biçimindedir, bu yüzden eşitlik için $|a| \le 1$ gerekir. $|a| = 1$ için $2ab\, \mathbf{u} \cdot \mathbf{v} = -\lVert \mathbf{u} \rVert^2$ gerekir ve bu, $\mathbf{w} = \pm(\mathbf{v} - \varepsilon\mathbf{u})$ durumudur. $b = 0$ ise $\lVert \mathbf{w} \rVert = |a| \lVert \mathbf{u} \rVert$ olur. Demek ki sıfırdan farklı hiçbir vektör $\mathbf{u}$'dan kısa değildir.
:::

::: example ex:wpg-reduce (Elle indirgenen bir taban)
$\mathbf{u} = (5, 3)$ ve $\mathbf{v} = (8, 5)$ alın. O zaman $\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2 = 55/34$ olur, yani $k = 2$ ve $\mathbf{v} - 2\mathbf{u} = (-2, -1)$ bulunur. Bu vektör $\mathbf{u}$'dan kısadır, bu yüzden yerlerini değiştiririz: $\mathbf{u} = (-2, -1)$, $\mathbf{v} = (5, 3)$. Şimdi oran $-13/5$, $k = -3$ ve $\mathbf{v} + 3\mathbf{u} = (-1, 0)$ olur. Yerlerini yine değiştirin: $\mathbf{u} = (-1, 0)$, $\mathbf{v} = (-2, -1)$. Oran $2$ ve $\mathbf{v} - 2\mathbf{u} = (0, -1)$ olur, bu da $\mathbf{u}$'dan kısa değildir. $(-1, 0)$, $(0, -1)$ indirgenmiş tabanı kafesin $\mathbb{Z}^2$ olduğunu gösterir. Bu, $\det(\mathbf{u}, \mathbf{v}) = 25 - 24 = 1$ ile uyuşur.
:::

İndirgenmiş bir taban bize kafesin grubunu söyler. @fig:wpg-lattices içindeki resim beş durumu gösteriyor.

::: theorem thm:wpg-five-lattices (Düzlem kafeslerinin beş tipi) {lean="none: the proof is long and is left to a later pass"}
$\mathbf{u}, \mathbf{v}$, bir $\Lambda$ düzlem kafesinin indirgenmiş bir tabanı olsun. O zaman $H(\Lambda)$ tabloda verilir.

| Tip | İndirgenmiş taban | $H(\Lambda)$ |
| --- | --- | --- |
| eğik | $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ ve $0 < 2\lvert \mathbf{u} \cdot \mathbf{v} \rvert < \lVert \mathbf{u} \rVert^2$ | $C_2$ |
| dikdörtgen | $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ ve $\mathbf{u} \cdot \mathbf{v} = 0$ | $D_2$ |
| merkezli dikdörtgen | $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ ve $2\lvert \mathbf{u} \cdot \mathbf{v} \rvert = \lVert \mathbf{u} \rVert^2$, ya da $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ ve $0 < 2\lvert \mathbf{u} \cdot \mathbf{v} \rvert < \lVert \mathbf{u} \rVert^2$ | $D_2$ |
| kare | $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ ve $\mathbf{u} \cdot \mathbf{v} = 0$ | $D_4$ |
| altıgen | $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ ve $2\lvert \mathbf{u} \cdot \mathbf{v} \rvert = \lVert \mathbf{u} \rVert^2$ | $D_6$ |

Dikdörtgen durumda $\Lambda$'nın, $H(\Lambda)$'nın aynalarındaki vektörlerden oluşan bir tabanı vardır. Merkezli dikdörtgen durumda $\Lambda$'nın aynalar üzerindeki vektörleri, yalnızca indeksi $2$ olan bir alt grubu gerer.
:::

::: proof
$H(\Lambda)$'nın her $A$ elemanı uzunlukları korur, bu yüzden sıfırdan farklı en kısa vektörleri permüte eder. @prop:wpg-reduced-basis içindeki listeyi kullanırız.

$\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ olsun. En kısa vektörler $\pm\mathbf{u}$ vektörleridir, bu yüzden $H(\Lambda)$'nın her $A$ elemanı $\mathbb{R}\mathbf{u}$ doğrusunu korur. O zaman $A$, $\pm I$ ya da $\pm\sigma$ olur; burada $\sigma$, $\mathbf{u}$'yu sabit bırakan yansıma matrisidir. $\sigma\mathbf{u} = \mathbf{u}$ olur ve $\sigma\mathbf{v}$ şudur:
$$\sigma\mathbf{v} = \frac{2\,\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert^2}\, \mathbf{u} - \mathbf{v},$$
bu yüzden $\sigma$, ancak ve ancak $2\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2$ bir tam sayı, yani $0$ ya da $\pm 1$ ise $H(\Lambda)$ içindedir. Bu, eğik durumda $C_2$, öbür iki durumda $D_2$ verir. Aynalar $\mathbb{R}\mathbf{u}$ ve ona dik doğrudur. $\mathbf{u} \cdot \mathbf{v} = 0$ ise $\mathbf{u}$ ve $\mathbf{v}$ bu aynalar üzerindedir. $2\mathbf{u} \cdot \mathbf{v} = \varepsilon \lVert \mathbf{u} \rVert^2$ ise $a\mathbf{u} + b\mathbf{v}$ yalnızca $a + \varepsilon b/2 = 0$ iken $\mathbf{u}$'ya diktir, yani $b$ çifttir. O zaman aynalar üzerindeki vektörler $\mathbb{Z}\mathbf{u} + 2\mathbb{Z}\mathbf{v}$ içinde kalır.

$\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ olsun. $2\mathbf{u} \cdot \mathbf{v} = \varepsilon \lVert \mathbf{u} \rVert^2$ ise en kısa vektörler $\pm\mathbf{u}$, $\pm\mathbf{v}$ ve $\pm(\mathbf{v} - \varepsilon\mathbf{u})$ vektörleridir: aralarında $60^\circ$ açı bulunan ve düzgün bir altıgenin köşelerini oluşturan altı vektör. $H(\Lambda)$'nın her elemanı altıgenin bir simetrisidir, bu yüzden $H(\Lambda) \subseteq D_6$ olur. Altıgenin her simetrisi $\mathbf{u}$ ve $\mathbf{v}$'yi $\Lambda$ içinde olan köşelere götürür, bu yüzden $H(\Lambda) = D_6$ olur. $\mathbf{u} \cdot \mathbf{v} = 0$ ise en kısa vektörler $\pm\mathbf{u}$, $\pm\mathbf{v}$ bir karenin köşeleridir ve aynı biçimde $H(\Lambda) = D_4$ olur. Aksi hâlde en kısa vektörler $\pm\mathbf{u}$, $\pm\mathbf{v}$, kare olmayan bir eşkenar dörtgenin köşeleridir. Bu dörtgenin simetrileri $\pm I$ ile $\mathbb{R}(\mathbf{u} + \mathbf{v})$ ve $\mathbb{R}(\mathbf{u} - \mathbf{v})$ doğrularına göre yansımalardır ve bunlar $\Lambda$'yı korur, bu yüzden $H(\Lambda) = D_2$ olur. $a\mathbf{u} + b\mathbf{v}$ vektörü bu doğrular üzerinde ancak $a = \pm b$ iken bulunur ve bu vektörler indeksi $2$ olan $\mathbb{Z}(\mathbf{u} + \mathbf{v}) + \mathbb{Z}(\mathbf{u} - \mathbf{v})$ kümesini gerer.
:::

::: figure fig:wpg-lattices {fig=g2-wpg-lattices width=1}
Düzlem kafeslerinin beş tipi. Her panelde iki ok indirgenmiş bir tabanı gösterir ve gölgeli paralelkenar bu tabanın gerdiği hücredir.
:::

::: definition def:wpg-lattice-type (Kafes tipi) {lean="none: the definition uses the group of the symmetries of a lattice, which this library has not defined yet"}
$H(\Lambda) = C_2$ ise $\Lambda$ düzlem kafesi eğiktir, $H(\Lambda) = D_4$ ise karedir, $H(\Lambda) = D_6$ ise altıgendir. $H(\Lambda) = D_2$ ise, $H(\Lambda)$'nın iki aynası üzerindeki vektörlerden oluşan bir tabanı varsa dikdörtgen, böyle bir tabanı yoksa merkezli dikdörtgendir. Bu beş türün her birine bir **kafes tipi** (lattice type) denir.
:::

Tanım yalnızca $\Lambda$'yı kullanır ve @thm:wpg-five-lattices tipi herhangi bir indirgenmiş tabandan okur. @ex:wpg-chessboard içindeki satranç tahtası kafesinin indirgenmiş tabanı $(1, 1)$, $(1, -1)$ olduğundan kafes karedir. $(2, 0)$, $(1, 3)$ tabanlı kafes merkezli dikdörtgendir: taban indirgenmiştir, $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ ve $2\mathbf{u} \cdot \mathbf{v} = 4 = \lVert \mathbf{u} \rVert^2$ olur.

Şimdi asıl kısıtlamaya geliyoruz: **kristalografik kısıtlama** (crystallographic restriction). Düzgün bir beşgenin mertebesi $5$ olan bir dönmesi vardır ama hiçbir kafesin yoktur.

::: theorem thm:wpg-crystallographic (Kristalografik kısıtlama) {lean="none: the proof is long and is left to a later pass"}
Bir $R_\theta$ dönme matrisi bir $\Lambda$ düzlem kafesini kendi üzerine eşliyorsa, $R_\theta$'nın mertebesi $1$, $2$, $3$, $4$ ya da $6$'dır.
:::

::: proof
$\mathbf{u}, \mathbf{v}$, $\Lambda$'nın bir tabanı olsun. $R_\theta\mathbf{u}$ ve $R_\theta\mathbf{v}$ vektörleri $\Lambda$ içindedir, bu yüzden $R_\theta$ doğrusal dönüşümünün $\mathbf{u}, \mathbf{v}$ tabanındaki $M$ matrisinin elemanları tam sayıdır. İz tabana bağlı değildir, bu yüzden $\operatorname{tr} M = \operatorname{tr} R_\theta = 2\cos\theta$ bir tam sayıdır. O zaman $2\cos\theta$ değeri $-2$, $-1$, $0$, $1$ ya da $2$ olur ve $\theta$, $2\pi$'nin bir katıdır ya da $2\pi$'nin bir katı farkıyla $\pm 2\pi/3$, $\pm\pi/2$, $\pm\pi/3$, $\pi$ değerlerinden biridir. Mertebeler $1$, $3$, $4$, $6$ ve $2$'dir.
:::

İkinci bir ispat geometriktir. $\mathbf{u}$, $\Lambda$'nın sıfırdan farklı en kısa vektörlerinden biri olsun ve $\rho = R_\theta$ dönmesi $\Lambda$'yı korusun. $0 < \theta < \pi/3$ ise $\rho\mathbf{u} - \mathbf{u}$, $\Lambda$'nın sıfırdan farklı bir vektörüdür ve uzunluğu $2\sin(\theta/2)\lVert \mathbf{u} \rVert < \lVert \mathbf{u} \rVert$ olur. Demek ki $60^\circ$'den küçük bir açıyla hiçbir dönme $\Lambda$'yı korumaz ve bu, $n \ge 7$ mertebelerini dışarıda bırakır. $n = 5$ için $\mathbf{u} + \rho^2\mathbf{u}$ vektörünün uzunluğu $2|\cos 72^\circ| \lVert \mathbf{u} \rVert < \lVert \mathbf{u} \rVert$ olur. @fig:wpg-crystallographic içindeki resim her iki durumu gösteriyor.

::: figure fig:wpg-crystallographic {fig=g2-wpg-crystallographic width=0.75}
Neden hiçbir kafesin mertebesi $5$ ya da $8$ olan bir dönmesi yoktur? Burada $\mathbf{u}$, kafesin en kısa vektörlerinden biridir. (a) $72^\circ$ dönmesi $\rho$ kafesi koruyor olsaydı, $\mathbf{u} + \rho^2\mathbf{u}$ kafesin daha kısa bir vektörü olurdu. (b) $45^\circ$ dönmesi kafesi koruyor olsaydı, $\rho\mathbf{u} - \mathbf{u}$ kafesin daha kısa bir vektörü olurdu.
:::

::: pitfall pit:wpg-unreduced-basis
Bir kafesin tipini yalnızca indirgenmiş bir tabandan okuyun. $(1, 0)$, $(1, 1)$ tabanı $45^\circ$ açı yapar ve iki farklı uzunluğa sahiptir, bu yüzden eğik görünür. Ama bu taban kare olan $\mathbb{Z}^2$ kafesini gerer. Teorem, indirgenmiş olmayan bir taban hakkında hiçbir bilgi vermez.
:::

::: check chk:wpg-lattices
1. $(3, 0)$, $(1, 2)$ tabanı indirgenmiş midir? Kafesinin tipi nedir?
2. $(2, 1)$, $(1, 3)$ tabanlı kafesin alanı kaçtır?
3. $90^\circ$'lik bir dönme altıgen bir kafesi koruyabilir mi?
:::
