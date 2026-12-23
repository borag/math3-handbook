---
title: Ayrık izometri grupları
source: content/G2-classical-geometry/04-wallpaper-groups/01-wpg-discrete.md
source_hash: "50957a0d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kenarı $1$ olan kare karolardan oluşan bir zemin alın ve onu bir satranç tahtası gibi siyah ve beyaza boyayın. Zemini renkleriyle birlikte kendi üzerine götüren izometriler bir grup oluşturur. $(1, 0)$ vektörüyle öteleme bu grupta yoktur, çünkü her siyah karoyu bir beyaz karoya götürür. $(1, 1)$ vektörüyle öteleme gruptadır, bir karonun merkezi etrafındaki çeyrek dönüş de gruptadır. Grup büyüktür ama çok büyük değildir: zeminin bir noktası, her diskin içinde yalnızca sonlu sayıda noktaya gider. Bu kısım, böyle bir grubun parçalarını adlandırır.

@thm:ipl-affine gereğince her izometriyi, $A$ matrisi $O(2)$ içinde olmak üzere $g(x) = Ax + b$ biçiminde yazarız. $A$ matrisi, $g$'nin [doğrusal kısmı]{.idx} olur. İki izometri için şu kural
$$g g'(x) = A(A'x + b') + b = AA'x + (Ab' + b)$$
$gg'$ izometrisinin doğrusal kısmının $AA'$ olduğunu gösterir.

::: definition def:wpg-discrete (Ayrık izometri grubu)
$E(2)$'nin bir $G$ alt grubu, her $P$ noktası ve her $D$ diski için $g \in G$ olmak üzere $g(P)$ noktalarından yalnızca sonlu sayıda tanesi $D$ içinde kalıyorsa bir **ayrık izometri grubu** (discrete group of isometries) olur.
:::

::: lean def:wpg-discrete
:::

@thm:ipl-leonardo içindeki sonlu gruplar ayrıktır. Satranç tahtasının grubu da ayrıktır. $X$, $P$'yi içeren bir karo olsun. Grubun her $g$ elemanı $X$'i bir karoya götürür ve bir $D$ diskiyle kesişen karoların sayısı sonludur. $X$'i verilen bir karoya götüren izometri en çok sekiz tanedir: karenin bir simetrisi, sonra iki karo arasındaki belli bir dönüşüm. Bu yüzden $D$ içinde yalnızca sonlu sayıda $g(P)$ noktası bulunur. Ayrık olmayan bir örnek, $O$ etrafındaki tüm dönmelerin grubudur. $(1, 0)$ noktasının görüntüleri birim çemberi doldurur. Ayrık olmayan başka bir örnek, $\tau_{(1, 0)}$ ve $\tau_{(\sqrt{2}, 0)}$ tarafından üretilen gruptur: $m, n \in \mathbb{Z}$ için $m + n\sqrt{2}$ sayıları $0$'a istendiği kadar yaklaşır. Bu yüzden $O$ merkezli $1$ yarıçaplı disk, $O$'nun sonsuz sayıda görüntüsünü içerir.

::: definition def:wpg-translation-subgroup (Öteleme alt grubu)
$G$, $E(2)$'nin bir alt grubu olsun. $G$'nin **öteleme alt grubu** (translation subgroup), $G$ içindeki ötelemelerin $T$ kümesidir. Bu ötelemelerin vektörleri $\Lambda = \{\mathbf{v} : \tau_{\mathbf{v}} \in G\}$ kümesini oluşturur.
:::

::: lean def:wpg-translation-subgroup
:::

$\tau_{\mathbf{v}} \tau_{\mathbf{w}} = \tau_{\mathbf{v} + \mathbf{w}}$ olduğundan, $\mathbf{v} \mapsto \tau_{\mathbf{v}}$ dönüşümü toplamsal $\Lambda$ grubundan $T$ üzerine bir izomorfizmadır. Satranç tahtasında $\Lambda$, $m + n$ çift olacak biçimde $\mathbb{Z}^2$ içindeki $(m, n)$ çiftlerinin kümesidir.

::: definition def:wpg-point-group (Nokta grubu)
$G$, $E(2)$'nin bir alt grubu olsun. $G$'nin **nokta grubu** (point group), $G$'nin elemanlarının doğrusal kısımlarından oluşan $G_0$ kümesidir.
:::

::: lean def:wpg-point-group
:::

::: proposition prop:wpg-exact-sequence (Nokta grubu bir bölüm grubudur)
$G$, $E(2)$'nin bir alt grubu olsun. Her elemanı doğrusal kısmına götüren $p \colon G \to O(2)$ dönüşümü bir homomorfizmadır. Görüntüsü $G_0$, çekirdeği $T$'dir. Bu yüzden $T$, $G$'nin bir normal alt grubudur, $G_0$, $O(2)$'nin bir alt grubudur ve $G/T \cong G_0$ olur.
:::

::: proof
Yukarıdaki $p(gg') = AA' = p(g)p(g')$ kuralı, $p$'nin bir homomorfizma olduğunu söyler. Görüntüsü tanım gereği $G_0$'dır. $x \mapsto Ax + b$ izometrisinin doğrusal kısmı, ancak ve ancak izometri bir öteleme ise $I$'dır, bu yüzden çekirdek $T$'dir. Bir homomorfizmanın çekirdeği normal alt gruptur, görüntü bir alt gruptur ve birinci izomorfizma teoremi (@thm:hom-first-isomorphism) $G/T \cong G_0$ sonucunu verir.
:::

::: lean prop:wpg-exact-sequence
:::

Böylece $G$, $G_0$ içindeki her $A$ matrisi için bir tane olmak üzere $gT$ yan kümelerinin birleşimidir. Her yan küme, sabit bir $b$ için $\mathbf{v} \in \Lambda$ olmak üzere tüm $x \mapsto Ax + b + \mathbf{v}$ dönüşümlerinin kümesidir. $G_0$ sonluysa, $G$ grubu $T$ ve $G_0$'ın her matrisine karşılık gelen bir elemanla üretilir.

::: proposition prop:wpg-point-group-acts (Nokta grubu ötelemeleri korur)
$G$, $E(2)$'nin bir alt grubu olsun. $A \in G_0$ ve $\mathbf{v} \in \Lambda$ ise $A\mathbf{v} \in \Lambda$ olur. Yani $G_0$'ın her matrisi $\Lambda$'yı $\Lambda$ üzerine götürür.
:::

::: proof
$G$ içindeki $g$ elemanının doğrusal kısmı $A$ olsun. @prop:ipl-conjugation gereğince $g \tau_{\mathbf{v}} g^{-1} = \tau_{A\mathbf{v}}$ olur ve bu eleman $G$ içindedir. Demek ki $A\mathbf{v} \in \Lambda$. Böylece $A \Lambda \subseteq \Lambda$ olur. $A^{-1}$ de $G_0$ içinde olduğundan $A^{-1}\Lambda \subseteq \Lambda$ olur, dolayısıyla $A\Lambda = \Lambda$.
:::

::: lean prop:wpg-point-group-acts
:::

Şimdi @def:wpg-discrete koşulunu kullanırız. $O$'nun $T$ altındaki görüntüleri $\Lambda$'nın noktalarıdır, bu yüzden ayrık bir $G$ için her disk, $\Lambda$'nın yalnızca sonlu sayıda vektörünü içerir.

::: lemma lem:wpg-discrete-translations (Vektörlerin ayrık grupları) {lean="none: the proof is long and is left to a later pass"}
$\Lambda$, $\mathbb{R}^2$'nin her diskin yalnızca sonlu sayıda noktasını içerdiği bir alt grubu olsun. O zaman şunlardan tek biri doğrudur:

1. $\Lambda = \{0\}$;
2. $\mathbf{u} \ne 0$ bir vektör olmak üzere $\Lambda = \mathbb{Z}\mathbf{u}$;
3. $\mathbf{u}$ ve $\mathbf{v}$ doğrusal bağımsız iki vektör olmak üzere $\Lambda = \mathbb{Z}\mathbf{u} + \mathbb{Z}\mathbf{v}$.
:::

::: proof
$\Lambda \ne \{0\}$ olsun. $O$ merkezli ve $\Lambda$'nın sıfırdan farklı bir vektörünü içeren bir disk, $\Lambda$'nın yalnızca sonlu sayıda vektörünü içerir. Bu yüzden $\Lambda$'nın sıfırdan farklı vektörleri arasında en kısa olan bir $\mathbf{u}$ vektörü vardır.

Önce $\Lambda$'nın $\mathbb{R}\mathbf{u}$ doğrusu üzerinde olduğunu varsayalım. $\mathbf{w} = t\mathbf{u}$, $\Lambda$ içinde olsun ve $k \in \mathbb{Z}$, $0 \le r < 1$ olmak üzere $t = k + r$ yazalım. O zaman $r\mathbf{u} = \mathbf{w} - k\mathbf{u}$ vektörü $\Lambda$ içindedir ve $\mathbf{u}$'dan kısadır, bu yüzden $r = 0$ olur. Bu, ikinci durumu verir.

Aksi halde, $\Lambda$'nın $\mathbb{R}\mathbf{u}$ üzerinde olmayan vektörleri arasından en kısa olanı $\mathbf{v}$ olsun. O zaman $\lVert \mathbf{u} \rVert \le \lVert \mathbf{v} \rVert$ olur. $\mathbf{w}$, $\Lambda$ içinde olsun ve $\mathbf{w} = s\mathbf{u} + t\mathbf{v}$ yazalım. $m$ ve $n$, $s$ ve $t$'ye en yakın tam sayılar olsun; böylece $a = s - m$ ve $b = t - n$ için $|a|, |b| \le 1/2$ olur. $\mathbf{w}' = a\mathbf{u} + b\mathbf{v} = \mathbf{w} - m\mathbf{u} - n\mathbf{v}$ vektörü $\Lambda$ içindedir. $b \ne 0$ ise $\mathbf{w}'$, $\mathbb{R}\mathbf{u}$ üzerinde değildir ve şu eşitsizlik sağlanır:
$$\lVert \mathbf{w}' \rVert \le |a| \lVert \mathbf{u} \rVert + |b| \lVert \mathbf{v} \rVert \le \lVert \mathbf{v} \rVert.$$
İki adımda da eşitlik için $|a| = |b| = 1/2$ olması ve $a\mathbf{u}$ ile $b\mathbf{v}$'nin aynı yönde olması gerekir. Bu, bağımsız $\mathbf{u}$ ve $\mathbf{v}$ için yanlıştır. Bu yüzden $\mathbf{w}'$, $\mathbf{v}$'den kısadır ve bu $\mathbf{v}$'nin seçimiyle çelişir. Dolayısıyla $b = 0$ olur, sonra $\lVert \mathbf{w}' \rVert \le \lVert \mathbf{u} \rVert / 2$ eşitsizliği $a = 0$ verir. Böylece $\mathbf{w} = m\mathbf{u} + n\mathbf{v}$ olur ve bu üçüncü durumdur. Üç durum birbirini dışlar, çünkü $0$, $1$ ve $2$ boyutlu alt uzayları gererler.
:::

Lemma, ayrık grupları üç türe ayırır. $\Lambda = \{0\}$ olan gruplar, @thm:ipl-leonardo içindeki sonlu grupları içerir. Aslında hepsi sonludur ama buna ihtiyacımız yok. $\Lambda = \mathbb{Z}\mathbf{u}$ olan gruplar, @sec:wpg-frieze kısmında ele alınan kenar süslerinin simetri gruplarıdır. İki bağımsız ötelemesi olan gruplar, @sec:wpg-lattices kısmından itibaren incelenen duvar kâğıtlarının simetri gruplarıdır.

::: example ex:wpg-chessboard (Satranç tahtası)
Satranç tahtası için $\Lambda$ ve $G_0$'ı buluruz. Karolar $[m, m + 1] \times [n, n + 1]$ olsun ve $m + n$ çift olduğunda siyah olsun. $(a, b)$ ile öteleme, karoları ancak ve ancak $a$ ve $b$ tam sayı ise karolara götürür ve renkleri ancak ve ancak $a + b$ çift ise korur. Demek ki $\Lambda = \mathbb{Z}(1, 1) + \mathbb{Z}(1, -1)$. Bir karonun $(1/2, 1/2)$ merkezi etrafındaki çeyrek dönüş ve $x = 1/2$ doğrusuna göre yansıma, zemini ve renkleri korur. Bunların doğrusal kısımları $R_{\pi/2}$ ve $S_{\pi/2}$, karenin $D_4$ dihedral grubunu üretir. Başka hiçbir matris olamaz, çünkü $G_0$'ın bir matrisi $\Lambda$'nın en kısa vektörleri olan $(\pm 1, \pm 1)$ vektörlerini kendi aralarında eşler. Dolayısıyla $G_0 = D_4$.
:::

::: pitfall pit:wpg-point-group-not-subgroup
Nokta grubu bir matrisler grubudur ve genel olarak $G$'nin bir alt grubu değildir. @fig:wpg-friezes içindeki ikinci kenar süsünün bir kayan yansıması vardır, bu yüzden nokta grubu bir yansıma matrisi içerir. Ama hiçbir yansıma deseni kendi üzerine götürmez. Nokta grubu, aynaların ve kayma eksenlerinin doğrultularını kaydeder, yerlerini değil.
:::

::: check chk:wpg-discrete
1. $t$ gerçek olmak üzere tüm $\tau_{(t, 0)}$ ötelemelerinin grubu ayrık mıdır?
2. Bir $G$ grubu $g(x) = -x + (1, 0)$ ve $\tau_{(2, 0)}$ elemanlarını içeriyor. $g \tau_{(2, 0)} g^{-1}$ elemanını bulun.
3. Satranç tahtası için $(0, 0)$ köşesi etrafındaki yarım dönüş $G$ içinde midir? $\tau_{(2, 0)}$ ötelemesi $G$ içinde midir?
:::
