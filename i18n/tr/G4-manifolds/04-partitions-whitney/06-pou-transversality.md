---
title: Homotopi ve transversallik
source: content/G4-manifolds/04-partitions-whitney/06-pou-transversality.md
source_hash: "64cd5767"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemdeki iki eğri bir noktada kesişebilir ya da orada birbirine değebilir. Kesişme, eğrilerden biri biraz itildiğinde sürer. Değme sürmez: küçük bir itme ya ortak noktayı kaldırır ya da onu iki kesişmeye ayırır. Transversallik, kesişmenin genel biçimidir. Bu kısım transversalliği tanımlar, onun altmanifoldlar verdiğini gösterir ve bir dönüşüm ailesinin hemen hemen her üyesinin transversal olduğunu göstermek için Sard teoremini kullanır.

## Pürüzsüz homotopiler

G1, homotopiyi sürekli bir $H \colon X \times [0, 1] \to Y$ dönüşümü olarak tanımladı (@def:fsp-homotopy). Pürüzsüz dönüşümler için pürüzsüz bir homotopi istiyoruz. Sınırı olmayan manifoldlarla kalmak için zamanın bütün $\mathbb{R}$ üzerinde akmasına izin veriyoruz.

::: definition def:pou-smooth-homotopy (Pürüzsüz homotopi)
$F, G \colon M \to N$ pürüzsüz dönüşümler olsun. $F$'den $G$'ye bir **pürüzsüz homotopi** (smooth homotopy), her $p \in M$ için $H(p, 0) = F(p)$ ve $H(p, 1) = G(p)$ olan pürüzsüz bir $H \colon M \times \mathbb{R} \to N$ dönüşümüdür. $F$'den $G$'ye bir pürüzsüz homotopi varsa $F$ ve $G$ **pürüzsüz homotop**tur. $H_t = H(\cdot, t)$ yazarız.
:::

::: lean def:pou-smooth-homotopy
:::

$t$ değeri $[0, 1]$ dışındayken $H$'nin değerlerinin bir rolü yoktur ve onları sabit yapabiliriz. @eq:pou-step ile verilen $h$ basamağıyla, $\tilde{H}(p, t) = H\big( p, h(3t - 1) \big)$ dönüşümü yine $F$'den $G$'ye bir pürüzsüz homotopidir. $t \le 1/3$ için $F$'ye, $t \ge 2/3$ için $G$'ye eşittir. Yani $[0, 1]$'in iki ucunun yakınında durağandır. Bu tür homotopilerle pürüzsüz homotop olmak bir denklik bağıntısıdır (@exr:pou-homotopy-relation): uçlarda durağan olan iki homotopi tek bir pürüzsüz dönüşümde birleştirilebilir.

Herhangi iki $F, G \colon M \to \mathbb{R}^k$ dönüşümü $H(p, t) = (1 - t) F(p) + t G(p)$ ile pürüzsüz homotoptur. Küreye giden dönüşümlerde bu formül küreden çıkabilir ve $S^n$'nin kendisine giden bazı dönüşümleri pürüzsüz homotop değildir. @sec:pou-degree-mod-2, onları birbirinden ayıran bir değişmez bulur.

## Transversal dönüşümler

$Z$, $N$'nin gömülü bir altmanifoldu olsun (@def:sie-embedded-submanifold). $q \in Z$ için $T_qZ$ teğet uzayı, $T_qN$'nin bir alt uzayıdır.

::: definition def:pou-transverse (Transversal dönüşüm)
Pürüzsüz bir $F \colon M \to N$ dönüşümü şu koşulu sağlıyorsa, $F$ dönüşümüne gömülü bir $Z \subseteq N$ altmanifolduna **transversal** (transverse) denir:
$$ dF_p(T_pM) + T_{F(p)}Z = T_{F(p)}N \qquad \text{şu değerlerin her biri için: } p \in F^{-1}(Z) . $$ {#eq:pou-transverse}
Bunu $F \pitchfork Z$ diye yazarız. $N$'nin gömülü iki altmanifoldu $M, Z$, $M$'nin içerme dönüşümü $Z$'ye transversal olduğunda transversaldır, yani her $q \in M \cap Z$ noktasında $T_qM + T_qZ = T_qN$ olur.
:::

::: lean def:pou-transverse
:::

Koşul yalnızca $F^{-1}(Z)$ noktaları hakkındadır. $F(M)$ ile $Z$ kesişmiyorsa $F \pitchfork Z$ olur. Üç örnek tanımın kapsamını gösterir.

1. $Z = \{ q \}$ bir nokta ise $T_qZ = 0$ olur ve $F \pitchfork \{ q \}$, her $p \in F^{-1}(q)$ noktasında $dF_p$'nin örten olması demektir. Yani $F$, ancak ve ancak $q$ noktası $F$'nin bir regüler değeri ise $\{ q \}$ kümesine transversaldır.
2. $\dim M + \dim Z < \dim N$ ise @eq:pou-transverse içindeki toplamın boyutu en çok $\dim M + \dim Z$'dir ve bu çok küçüktür. Bu yüzden $F \pitchfork Z$ ancak $F(M)$ ile $Z$ kesişmediğinde geçerlidir. $\mathbb{R}^3$ içindeki iki eğri ancak ayrık olduklarında transversaldır.
3. $\mathbb{R}^2$ içinde $Z$, $x$ ekseni, $M_c$ ise $y = x^2 - c$ parabolü olsun. $c > 0$ için $(\pm \sqrt{c}, 0)$ noktalarında kesişirler ve orada $M_c$'nin teğet doğrusunun eğimi $\pm 2\sqrt{c} \ne 0$'dır. Böylece iki doğru $\mathbb{R}^2$'yi gerer ve kesişme transversaldır. $c = 0$ için $\mathbf{0}$ noktasında aynı teğet doğruyla birbirlerine değerler ve transversal değildirler. $c < 0$ için ayrıktırlar, bu yüzden transversaldırlar. @fig:pou-transverse üç durumu çizer.

::: figure fig:pou-transverse {fig=g4-pou-transverse width=1.0}
$x$ ekseni $Z$ ve $M_c$ parabolü: $y = x^2 - c$. (a) $c = 0.6$ için iki eğri, teğet doğrular çizilmiş olarak, iki noktada transversal biçimde kesişir. (b) $c = 0$ için $\mathbf{0}$ noktasında tek bir ortak teğet doğruyla birbirlerine değerler: transversal değildir. (c) $c = -0.4$ için ayrıktırlar ve bu yüzden transversaldırlar. $c$'nin küçük bir değişimi (b) durumunu (a) ya da (c) durumuna çevirir, ama (a) ve (c) durumlarını korur.
:::

## Bir altmanifoldun ters görüntüsü

Bölüm 3, bir regüler değerin ters görüntüsünün bir altmanifold olduğunu ispatladı (@thm:sie-regular-level-set). Birinci örnek gereğince regüler değer, dönüşümün transversal olduğu bir noktadır. Teorem noktalardan altmanifoldlara genelleşir.

::: proposition prop:pou-transversality (Transversal dönüşümler altında ters görüntüler) {lean="none: the proof needs the theorem on regular level sets, which this library has not stated yet"}
$F \colon M \to N$ pürüzsüz olsun ve koboyutu $k$ olan gömülü bir $Z \subseteq N$ altmanifolduna transversal olsun. O zaman $F^{-1}(Z)$, $M$'nin koboyutu $k$ olan gömülü bir altmanifoldudur ya da boştur. Onun $p$ noktasındaki teğet uzayı $dF_p^{-1}\big( T_{F(p)}Z \big)$'dir.
:::

::: proof
$p \in F^{-1}(Z)$ ve $q = F(p)$ olsun. Bölüm 3'teki dilim haritalarına göre $Z$, $q$ yakınında bir batırmanın sıfır kümesidir: $q$'yu içeren açık bir $W$ kümesi ve $Z \cap W = \Phi^{-1}(\mathbf{0})$, $\ker d\Phi_q = T_qZ$ olan bir $\Phi \colon W \to \mathbb{R}^k$ batırması vardır. $F^{-1}(W)$ açık kümesi üzerinde şu eşitlik vardır:
$$ F^{-1}(Z) \cap F^{-1}(W) = (\Phi \circ F)^{-1}(\mathbf{0}) . $$
$\mathbf{0}$'ın $\Phi \circ F$ için bir regüler değer olduğunu gösteriyoruz. Bu kümenin bir $p'$ noktasında, $q' = F(p')$ ile, zincir kuralı $d(\Phi \circ F)_{p'} = d\Phi_{q'} \circ dF_{p'}$ verir. $d\Phi_{q'}$ dönüşümü örtendir ve $T_{q'}Z$ üzerinde sıfırdır. @eq:pou-transverse gereğince şu eşitlik geçerlidir:
$$ d\Phi_{q'}\big( dF_{p'}(T_{p'}M) \big) = d\Phi_{q'}\big( dF_{p'}(T_{p'}M) + T_{q'}Z \big) = d\Phi_{q'}(T_{q'}N) = \mathbb{R}^k . $$
Böylece $F^{-1}(Z) \cap F^{-1}(W)$, @thm:sie-regular-level-set gereğince koboyutu $k$ olan gömülü bir altmanifolddur ve teğet uzayı $\ker d(\Phi \circ F)_p = dF_p^{-1}(\ker d\Phi_q) = dF_p^{-1}(T_qZ)$'dir. Gömülü altmanifold olmak yerel bir özelliktir, bu yüzden $F^{-1}(Z)$ de böyledir.
:::

Transversal olan iki $M, Z \subseteq N$ altmanifoldu, boyutu $\dim M + \dim Z - \dim N$ olan bir altmanifoldda kesişir. $\mathbb{R}^3$ içinde transversal olan iki yüzey eğrilerde kesişir ve düzlemde transversal olan iki eğri yalıtılmış noktalarda kesişir.

## Transversallik genel durumdur

Transversallik yalnızca tesadüfen bozulur ve dönüşümün küçük bir değişimi bu tesadüfü kaldırır. Araç, bir dönüşüm ailesine uygulanan Sard teoremidir.

::: proposition prop:pou-parametric (Ailelerde transversallik) {lean="none: the proof needs Sard's theorem for manifolds, which Mathlib does not have"}
$S$, parametre uzayı olarak pürüzsüz bir manifold olsun ve $F \colon M \times S \to N$ pürüzsüz olup gömülü bir $Z \subseteq N$ altmanifolduna transversal olsun. O zaman sıfır ölçülü bir küme dışındaki her $s \in S$ için $F_s = F(\cdot, s) \colon M \to N$ dönüşümü $Z$'ye transversaldır.
:::

::: proof
@prop:pou-transversality gereğince $W = F^{-1}(Z)$, $M \times S$'nin gömülü bir altmanifoldudur. $\pi \colon W \to S$ izdüşüm olsun. @thm:pou-sard gereğince $\pi$'nin regüler değerleri, sıfır ölçülü bir küme dışında $S$'nin tamamıdır. $\pi$'nin her regüler değeri $s$ için $F_s \pitchfork Z$ olduğunu gösteriyoruz.

$p \in F_s^{-1}(Z)$ olsun, yani $(p, s) \in W$, ve $q = F(p, s)$ ile $w \in T_qN$ alalım. $F \pitchfork Z$ olduğundan, $w = dF(v, e) + z$ olacak şekilde $(v, e) \in T_pM \times T_sS$ ve $z \in T_qZ$ vardır. $s$, $\pi$ için regüler olduğundan $(p, s)$ noktasında $W$'ye teğet bir $(u, e)$ vektörü vardır ve o zaman @prop:pou-transversality gereğince $dF(u, e) \in T_qZ$ olur. Böylece
$$ w = dF(v - u, 0) + \big( dF(u, e) + z \big) = d(F_s)_p(v - u) + z' , \qquad z' \in T_qZ . $$
Bu her $w$ için geçerlidir, yani $F_s$, $p$ noktasında $Z$'ye transversaldır.
:::

Önerme $F$ bir batırma olduğunda uygulanır, çünkü bir batırma her altmanifolda transversaldır. Her pürüzsüz $f \colon M \to \mathbb{R}^k$ için $F(p, \mathbf{s}) = f(p) + \mathbf{s}$, $\mathbf{s} \in \mathbb{R}^k$, ailesi bir batırmadır. Bu yüzden $\mathbb{R}^k$'nin her gömülü $Z$ altmanifoldu için $f + \mathbf{s}$ ötelemesi hemen hemen her $\mathbf{s}$ için, özellikle istenildiği kadar küçük $\mathbf{s}$ için $Z$'ye transversaldır. @fig:pou-transverse içindeki parabol için $F(x, c) = (x, x^2 - c)$ bir batırmadır ve tek kötü parametre $c = 0$'dır.

## Yaklaştırma: yalnızca ifade

Sürekli dönüşümler ve sürekli homotopiler pürüzsüz olanlarla değiştirilebilir. Sonucu ifade ediyor, ispat için Lee'nin kitabına gönderme yapıyoruz. O ispat, yerel yaklaştırmaları bir birimin ayrışımı ile yapıştırır.

::: proposition prop:pou-approximation (Whitney yaklaştırması) {lean="none: the proof is long and is left to a later pass"}
$M$ ve $N$ pürüzsüz manifoldlar olsun.

1. Her sürekli $F \colon M \to N$ dönüşümü pürüzsüz bir dönüşüme homotoptur.
2. İki pürüzsüz $M \to N$ dönüşümü homotop ise pürüzsüz homotoptur.
3. Her pürüzsüz $F \colon M \to N$ dönüşümü, verilen gömülü bir $Z \subseteq N$ altmanifolduna transversal olan pürüzsüz bir dönüşüme pürüzsüz homotoptur.
:::

İspatlar [@lee2013, Teorem 6.26, 6.29 ve 6.36] içindedir. $\mathbb{R}^k$'ye giden dönüşümler için madde 3 yukarıdaki öteleme argümanıdır. Genel durumda ise bir $\mathbb{R}^K$ içinde $N$'nin, $N$ üzerine pürüzsüz bir retraksiyonu bulunan bir komşuluğunu kullanır. Böylece sürekli dönüşümlerin homotopi sınıfları, pürüzsüz dönüşümlerin pürüzsüz homotopi sınıflarıyla aynıdır ve pürüzsüz homotopinin bir değişmezi homotopinin de bir değişmezidir.

::: check chk:pou-transversality
1. $\mathbb{R} \to \mathbb{R}^2$, $t \mapsto (t, t^3 - t)$ dönüşümü $x$ eksenine transversal mıdır? $t \mapsto (t, t^2)$ dönüşümü transversal mıdır?
2. $Z$, $\mathbb{R}^3$ içinde $z$ ekseni olsun. Birim küre $S^2$'nin $Z$'ye transversal olduğunu gösterin ve $S^2 \cap Z$ kümesini bulun.
3. $\mathbb{R}^3$ içinde $\mathbf{0}$'dan geçen iki düzlem ne zaman transversaldır?
:::
