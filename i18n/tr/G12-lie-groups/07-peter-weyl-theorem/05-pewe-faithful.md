---
title: "Sadık bir temsil"
source: content/G12-lie-groups/07-peter-weyl-theorem/05-pewe-faithful.md
source_hash: "87428af4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her kompakt Lie grubu bir matris grubu mudur? Kompakt olmayan Lie grupları için yanıt hayırdır: $SL(2, \mathbb{R})$'nin evrensel örtüsü bir karşı örnektir (@thm:lcor-not-matrix). Kompakt gruplar için yanıt, @thm:pewe-peter-weyl teoreminin 3. maddesinden çıkar.

::: definition def:pewe-faithful (Sadık temsil)
Kompakt bir $G$ grubunun, yalnızca $e$'nin birim dönüşüm olarak etki ettiği bir temsiline **kompakt grubun sadık temsili** (faithful representation of a compact group) denir.
:::

::: lean def:pewe-faithful
:::

Bir temsilin çekirdeği kapalı bir normal alt gruptur. $K_1$ ve $K_2$, $V_1$ ve $V_2$'nin çekirdekleri ise $K_1 \cap K_2$, $V_1 \oplus V_2$'nin çekirdeğidir. Bu yüzden çekirdek istediğimiz kadar küçük oluncaya kadar temsil ekleriz.

::: lemma lem:pewe-small-kernel (Küçük çekirdekler) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
$U$, kompakt bir $G$ grubunda $e$'nin bir komşuluğu olsun. O zaman $G$'nin, çekirdeği $U$'nun içinde kalan bir temsili vardır.
:::

::: proof
$U$'yu açık alabiliriz. Her $x \in G \setminus U$ için, $x$'in üzerinde birim dönüşüm olarak etki etmediği bir $V_x$ temsili vardır ve aynısı $x$'e yakın bütün noktalar için geçerlidir. $G \setminus U$ kümesi kompakttır, dolayısıyla sonlu sayıda $V_{x_1}, \dots, V_{x_r}$ onun bütün noktalarına yeter. Aşikâr $\mathbb{C}$ temsilini ekleyin. $\mathbb{C} \oplus V_{x_1} \oplus \dots \oplus V_{x_r}$'nin çekirdeği $G \setminus U$'nun hiçbir noktasını içermez.
:::

Bir Lie grubu için $\{e\}$ çekirdeğine ulaşabiliriz, çünkü azalan bir alt grup zinciri durur.

::: lemma lem:pewe-chain (Azalan zincirler) {lean="none: the proof needs the closed subgroup theorem, which this library has not stated yet"}
$H_1 \supseteq H_2 \supseteq H_3 \supseteq \cdots$, kompakt bir Lie grubunun kapalı alt grupları olsun. O zaman bütün büyük $j$'ler için $H_j = H_{j+1}$'dir.
:::

::: proof
Her $H_j$ kompakt bir Lie grubudur (@thm:gsub-closed-subgroup). Bir boyutu ve sonlu sayıda bileşeni vardır. Boyutlar artmaz, dolayısıyla $j \ge j_0$ için sabittir. O zaman @eq:gsub-algebra gereğince bu $H_j$'lerin Lie cebirleri eşittir. Üstellerin ürettiği (@lem:lgp-generated) $e$ bileşenleri de öyledir. $H^\circ$ bu ortak bileşen olsun. $j \ge j_0$ için $H_j$'nin bileşenleri, $H^\circ$'nin $H_j$'deki yan kümeleridir ve sayıları artmaz. Bu sayı sabit olduğunda gruplar eşittir.
:::

::: corollary cor:pewe-faithful (Kompakt Lie grupları matris gruplarıdır) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
Her kompakt $G$ Lie grubunun sadık bir temsili vardır. Demek ki $G$, bir $U(n)$'nin kapalı bir alt grubuna izomorftur.
:::

::: proof
$H_1 = G$ olsun ve aşikâr $V_0 = \mathbb{C}$ temsiliyle başlayın. $H_j \ne \{e\}$ ise, $H_j$'de bir $g \ne e$ ve $g$'nin üzerinde birim dönüşüm olarak etki etmediği bir $V_j$ temsili seçin. $H_{j+1}$, $V_j$'nin $H_j$ üzerindeki çekirdeği olsun. Bu kapalı bir alt gruptur ve $H_j$'den küçüktür. @lem:pewe-chain gereğince süreç durur ve ancak bir $H_{r+1} = \{e\}$'de durabilir. O zaman $V = V_0 \oplus \dots \oplus V_r$ sadıktır.

$V$'nin değişmez bir iç çarpım için bir ortonormal tabanı, birebir ve sürekli bir $\rho \colon G \to U(n)$ homomorfizması verir. Görüntüsü kompakttır, dolayısıyla kapalı bir alt gruptur ve bir Lie grubudur. $\rho \colon G \to \rho(G)$ dönüşümü, kompakt bir uzaydan bir metrik uzaya giden sürekli, birebir örten bir dönüşümdür, dolayısıyla tersi süreklidir. @thm:gexp-continuous-smooth gereğince iki homomorfizma da pürüzsüzdür.
:::

::: example ex:pewe-chain ($U(1) \times U(1)$'de bir zincir)
$U(1) \times U(1)$ grubunun karakterleri, $a, b \in \mathbb{Z}$ olmak üzere $z^aw^b$'dir. $z^2w^{-2}$, $zw^{-1}$, $w^4$ ve $z$ karakterlerini birbiri ardına ekleyin. Çekirdekler şunlardır:
$$ \{z = \pm w\} \supset \{z = w\} \supset \{z = w, \; w^4 = 1\} \supset \{(1, 1)\} . $$ {#eq:pewe-chain}
Boyut ile bileşen sayısından oluşan çiftler, bütün grup için $(2, 1)$, sonra da $(1, 2)$, $(1, 1)$, $(0, 4)$ ve $(0, 1)$'dir (@fig:pewe-chain). Boyut düşerse bileşen sayısı artabilir.
:::

::: figure fig:pewe-chain {fig=g12-pewe-chain width=1.0}
$U(1) \times U(1)$ simidi üzerinde @eq:pewe-chain zinciri; simit, karşılıklı kenarları yapıştırılmış bir kare olarak çizilmiştir: iki kapalı eğri, tek bir kapalı eğri, dört nokta, tek bir nokta. Siyah nokta birim elemandır.
:::

“Lie” sözcüğü olmadan sonuç yanlıştır. $\mathbb{Z}_p$'de her temsilin çekirdeği $\ne \{0\}$'dır (@ex:pewe-p-adic). Sorun, $\mathbb{Z}_p$'nin $0$'ın her komşuluğunda aşikâr olmayan alt gruplarının bulunmasıdır. Bölüm 2'deki gibi, $e$'nin bir komşuluğu $\{e\}$'den başka hiçbir alt grup içermiyorsa $G$'nin küçük alt grubu yoktur deriz.

::: corollary cor:pewe-compact-lie (Küçük alt grubu olmayan kompakt gruplar) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
$G$, küçük alt grubu olmayan kompakt bir grup olsun. O zaman $G$, topolojik grup olarak, bir $U(n)$'nin kapalı bir alt grubuna izomorftur. Demek ki $G$ bir Lie grubudur.
:::

::: proof
$U$, $e$'nin, $\{e\}$'den başka hiçbir alt grup içermeyen bir komşuluğu olsun. @lem:pewe-small-kernel gereğince bir temsilin çekirdeği $U$'nun içindedir. Çekirdek bir alt gruptur, dolayısıyla $\{e\}$'dir. Son ispattaki gibi, bu, $G$'den $U(n)$'nin kapalı bir alt grubu üzerine bir homeomorfizma verir; bu alt grup @thm:gsub-closed-subgroup gereğince bir Lie grubudur.
:::

Tersine, bir Lie grubunun küçük alt grubu yoktur (@prop:gexp-no-small-subgroups). Bu sonuç, Bölüm 2'nin ispatsız ifade ettiği @thm:gexp-gleason-yamabe teoreminin 2. maddesinin kompakt durumudur.

::: check chk:pewe-faithful
1. $SU(2)$'nin hangi $V_m$ temsilleri sadıktır?
2. $U(1) \times U(1)$'in, boyutu en küçük olan sadık bir temsilini verin.
3. Kompakt bir $G$ Lie grubunun sadık ve indirgenemez bir temsili vardır. $G$'nin merkezi hakkında ne bilirsiniz?
:::
