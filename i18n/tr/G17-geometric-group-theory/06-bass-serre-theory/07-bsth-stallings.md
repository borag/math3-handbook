---
title: "Stallings teoremi"
source: content/G17-geometric-group-theory/06-bass-serre-theory/07-bsth-stallings.md
source_hash: "a4e2c613"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 5, bir Cayley çizgesinin dar kesimlerinden bir ağaç kurdu. Şimdi yapı teoremiyle grubu bu ağaçtan okuyoruz.

Bir $G$ grubunun bir $C$ grubu üzerinde *parçalandığını* iki durumdan birinde söyleriz. Ya $C \neq A$ ve $C \neq B$ olmak üzere $G = A *_C B$ olur ya da $G$, $\varphi \colon C \to D$ olmak üzere bir $A *_\varphi$ HNN genişlemesidir. Koşullar gereklidir, çünkü her $C$ alt grubu için $G = G *_C C$ olur.

::: theorem thm:bsth-stallings (Uçlar üzerine Stallings teoremi) {lean="none: Mathlib has the ends of a graph and no theorem of this kind; the statement is new"}
Sonlu üreteçli bir grubun, ancak ve ancak sonlu bir grup üzerinde parçalanıyorsa birden fazla ucu vardır.
:::

::: proof
*Uçlardan bir parçalanmaya.* @thm:gend-structure-tree gereğince $G$, bir $T$ ağacı üzerinde ters çevirme olmadan, tek bir ayrıt yörüngesiyle, sonlu ayrıt sabitleyenleriyle ve $G$ tarafından sabit bırakılan hiçbir köşe olmadan etki eder. Demek ki bölüm çizgesinin tek bir $e$ ayrıtı vardır ve bu çizge bağlantılıdır. Bu ayrıt bir ilmekse $G$, bir köşe grubunun sonlu alt gruplar arasındaki bir izomorfizma ile elde edilen bir HNN genişlemesidir (@thm:bsth-structure). Aksi hâlde $G = A *_C B$ olur; burada $A$ ve $B$, $T$'nin bir ayrıtının uç noktalarının sabitleyenleri, $C$ ise bu ayrıtın sonlu sabitleyenidir. $C = A$ olsaydı $G = B$ bir köşeyi sabit bırakırdı, bu ise yanlıştır. Aynı şekilde $C \neq B$ olur.

*Bir parçalanmadan uçlara.* $G$, sonlu $C$ grubu üzerinde parçalansın ve $T$ bu parçalanmanın ağacı olsun. $A$ köşesinden başlayan ve aşikâr yan kümeye ait olan ayrıt $o$ olsun. $o$ olmadan ağaç iki parçaya ayrılır: $A$ köşesini içeren $T_-$ ve $T_+$. $gA$, $T_+$'nın bir köşesi olacak şekildeki bütün $g \in G$ elemanlarının kümesi $M$ olsun. $M$'nin, sonlu bir $S$ üreteç kümesi için Cayley çizgesinin bir kesimi olduğunu gösterelim.

$s \in S$ olmak üzere $g \in M$ ve $gs \notin M$ olsun ya da bunun tersi geçerli olsun. O zaman $o$, $[gA, gsA] = g[A, sA]$ yolu üzerindedir, dolayısıyla $g^{-1}o$, $[A, sA]$ üzerindedir. Böyle ayrıtlardan sonlu sayıda vardır ve her biri için olanaklı $g$'ler sonlu bir sabitleyenin bir yan kümesini oluşturur. Demek ki $\partial M$ sonludur.

Birleştirilmiş serbest çarpım için $a \in A \setminus C$ ve $b \in B \setminus C$ seçin. $n \geq 1$ için $A$ köşesinden $(ba)^nA$ köşesine giden yol $o$ ile başlar, $(ab)^nA$ köşesine giden yol ise $aC \neq o$ ile başlar. Demek ki bütün $(ba)^n$ elemanları $M$'de, bütün $(ab)^n$ elemanları $M^*$ içindedir. HNN genişlemesi için $A$'dan $t^nA$ köşesine giden yol $n \geq 1$ iken $o$ ile, $n \leq -1$ iken başka bir ayrıtla başlar. Normal biçimler gereğince bu elemanların hepsi birbirinden farklıdır. Demek ki $M$ ve $M^*$ sonsuzdur. @prop:gend-cuts-ends gereğince $G$'nin birden fazla ucu vardır.
:::

Bu teoreme **uçlar üzerine Stallings teoremi** (Stallings' theorem on ends) denir. Grubun iki ucunun olması da buna dâhildir: $\mathbb{Z}$, aşikâr grubun bir HNN genişlemesidir ve $D_\infty = \mathbb{Z}/2 * \mathbb{Z}/2$ olur. Sonsuz sayıda uç olduğunda köşe grupları yeniden parçalanabilir.

::: remark rem:bsth-accessible (Erişilebilir gruplar)
Bir köşe grubunun birden fazla ucu olduğu sürece sonlu gruplar üzerinde parçalamayı tekrarlayın. Bu işlem durursa ayrıt grupları sonlu olan ve köşe gruplarının en çok bir ucu bulunan sonlu bir gruplar çizgesi elde ederiz. Bir grup, ancak ve ancak @def:gend-accessible ile tanımlanan anlamda erişilebilirse bu biçimdedir [@thomassenwoess1993]. @thm:gend-dunwoody gereğince sonlu sunumlu grupların hepsi erişilebilirdir, ama erişilebilir olmayan sonlu üreteçli gruplar da vardır.
:::

## Sonlu indeksli serbest bir alt grubu olan gruplar

::: lemma lem:bsth-pieces (Parçalar sonlu üreteçlidir) {lean="none: no Mathlib theorem of this kind"}
$G$ sonlu üreteçli olsun ve sonlu bir $C$ grubuyla $G = A *_C B$ ya da $G = A *_\varphi$ olsun. O zaman $A$ sonlu üreteçlidir, $B$ de öyledir.
:::

::: proof
$G$'nin sonlu sayıda üretecini $A$ ve $B$'nin elemanlarının ya da $A$'nın elemanlarının ve $t^{\pm 1}$'in çarpımları olarak yazın. $A_0 \leq A$, $A$'dan gelen çarpanlar ve $C$ tarafından, ikinci durumda ayrıca $\varphi(C)$ tarafından üretilsin. $B_0$'ı aynı şekilde tanımlayın. $a \in A$ olsun ve $a$'yı $A_0$ ve $B_0$'dan gelen çarpanların bir çarpımı olarak ya da bütün $g_k \in A_0$ olmak üzere @eq:bsth-word içindeki gibi bir kelime olarak yazın. Böyle çarpımlardan çarpan sayısı ya da kararlı harf sayısı en az olan birini alırız. O zaman bu çarpım indirgenmiştir, çünkü $C \leq A_0 \cap B_0$ ve $C, \varphi(C) \leq A_0$ olur. @cor:bsth-amalgam-reduced ya da @thm:bsth-britton gereğince çarpım, $A_0$'ın tek bir elemanından oluşur. Demek ki $A = A_0$ ve aynı şekilde $B = B_0$ olur.
:::

::: theorem thm:bsth-virtually-free-torsion (Burulmasız sanal serbest gruplar) {lean="none: no Mathlib theorem of this kind; the statement is new"}
Sonlu indeksli serbest bir alt grubu olan sonlu üreteçli burulmasız bir grup serbesttir.
:::

::: proof
Sonlu indeksli serbest bir alt grup, sonlu indeksli bir normal alt grup içerir (@lem:wmet-finitely-many) ve bu normal alt grup sonlu ranklı bir serbest gruptur (@thm:wmet-finite-index). Sonlu üreteçli sanal serbest bir $G$ grubu için $r(G)$, sonlu indeksli serbest normal alt grupların ranklarının en küçüğü olsun. $r(G)$ üzerinden tümevarım kullanırız. $F$, rankı $r = r(G)$ olan böyle bir alt grup olsun.

*$r = 0$.* $G$ sonlu ve burulmasızdır, dolayısıyla $G = 1$ olur.

*$r = 1$.* @thm:gend-two gereğince $G$'nin öyle bir sonlu $N$ normal alt grubu vardır ki $G/N$, $\mathbb{Z}$ ya da $\mathbb{Z}/2 * \mathbb{Z}/2$ olur. $G$ burulmasızdır, dolayısıyla $N = 1$ ve $G \cong \mathbb{Z}$ olur.

*$r \geq 2$.* $F$'nin sonsuz sayıda ucu vardır, $G$'nin de sonsuz sayıda ucu vardır (@thm:gend-invariant). @thm:bsth-stallings gereğince $G$ sonlu bir grup üzerinde parçalanır ve bu grup aşikârdır. Demek ki $G_1, G_2 \neq 1$ olmak üzere $G = G_1 * G_2$ ya da $G = G_1 * \mathbb{Z}$ olur. İkinci durumda $G_1 \neq 1$ olur, çünkü $r(\mathbb{Z}) = 1$'dir; $G_2 = \mathbb{Z}$ alırız. @lem:bsth-pieces gereğince her iki grup da sonlu üreteçlidir ve burulmasız oldukları için sonsuzdur. $F \cap G_i$ grubu $G_i$ içinde sonlu indeksli ve normaldir, dolayısıyla serbesttir ve aşikâr değildir. @thm:bsth-kurosh gereğince $F$, çarpanlarından ikisi $F \cap G_1$ ve $F \cap G_2$ olan bir serbest çarpımdır. Çarpanların ranklarının toplamı $r$'dir, dolayısıyla $r(G_i) \leq \operatorname{rank}(F \cap G_i) < r$ olur. Tümevarımla $G_1$ ve $G_2$ serbesttir, $G$ de öyledir.
:::

Swan aynı sonucu grubun sonlu üreteçli olması koşulu olmadan ispatladı [@swan1969]. Burulma olduğunda sonlu grupların çizgelerini elde ederiz.

::: proposition prop:bsth-virtually-free (Sonlu grupların sonlu çizgeleri) {lean="none: Mathlib has no graphs of groups"}
$(\mathcal{G}, Y)$, köşe grupları sonlu olan sonlu bir gruplar çizgesi olsun. O zaman $\pi_1(\mathcal{G})$ sanal serbesttir.
:::

::: proof
$X$, eleman sayısı $|G_v|$ mertebelerinin bir ortak katı olan sonlu bir küme olsun. Her $G_v$'yi $X$ üzerinde serbest olarak etki ettiririz, yani $X$, $G_v$'nin kopyalarının ayrık bir birleşimidir. Bir $e$ ayrıtı için $G_e$ grubu $X$ üzerinde iki yolla, $\alpha_e$ ile ve $\omega_e$ ile etki eder. Her iki etki de serbesttir ve yörünge sayıları aynıdır. Demek ki $X$'in, $\theta_e \, \omega_e(c) \, \theta_e^{-1} = \alpha_e(c)$ eşitliğini $c \in G_e$ için sağlayan bir $\theta_e$ permütasyonu vardır. $Y_0$'ın ayrıtları için $\theta_e = 1$ olmasını istiyoruz. Bunun için bir köşeden başlayarak $Y_0$'ı dolaşırız ve her yeni köşede etkinin yerine bir eşleniğini koyarız.

Şimdi $t_e \mapsto \theta_e$ ve $G_v$'lerin etkileri, $\pi_1(\mathcal{G}, Y_0)$'dan $X$'in permütasyonlarının sonlu grubuna bir homomorfizma verir. Bu homomorfizma her $G_v$ üzerinde birebirdir. Demek ki çekirdeği, $G_v$'lerin bütün eşlenikleriyle yalnızca $1$'de kesişir. @cor:bsth-subgroups gereğince çekirdek serbesttir ve indeksi sonludur.
:::

Tersine, sonlu üreteçli her sanal serbest grup, sonlu grupların sonlu bir çizgesinin temel grubudur. Karrass, Pietrowski ve Solitar'ın bu teoremini ispatlamıyoruz [@karrass1973].

::: check chk:bsth-stallings
1. $SL(2, \mathbb{Z})$ hangi sonlu grup üzerinde parçalanır ve kaç ucu vardır?
2. $\mathbb{Z}^2$'nin sonlu bir grup üzerinde parçalanmadığını gösterin. Hangi grup üzerinde parçalanır?
3. @thm:bsth-virtually-free-torsion için verilen ispat, $SL(2, \mathbb{Z})$ için nerede başarısız olur?
:::
