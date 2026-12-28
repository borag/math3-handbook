---
title: Eşleniklik ve sınıf denklemi
source: content/A3-groups/04-group-actions/05-act-class-equation.md
source_hash: "4d0f98a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S_4$ grubunun 24 elemanını devir yapılarına göre ayırın: birim eleman, 6 transpozisyon, ayrık iki transpozisyonun 3 çarpımı, 8 tane 3-devir ve 6 tane 4-devir (@fig:act-classes-s4). Eşleme bu yapıyı korur, çünkü $\sigma\tau\sigma^{-1}$, $\tau$'nun sayılarının $\sigma$ ile yeniden adlandırılmış hâlidir (@ex:hom-conjugate-permutations). Üstelik $S_4$'te aynı yapıya sahip herhangi iki permütasyon eşleniktir, çünkü bir $\sigma$, birinin sayılarını ötekinin sayılarına yeniden adlandırır. Yani beş kutu, $S_4$'ün kendi üzerinde eşlemeyle etki etmesinin yörüngeleridir ve boyutlarının toplamı 24 eder.

::: figure fig:act-classes-s4 {fig=a3-act-classes-s4 width=0.95}
$S_4$'ün elemanları eşlenik sınıflarında. Her sınıfın boyutu üstte, devir yapısı altta yazılıdır. $1, 6, 3, 8, 6$ boyutları 24'ü böler ve toplamları 24'tür.
:::

## Eşlenik sınıfları, merkezleyenler ve normalleyenler

::: definition def:act-conjugacy-class (Eşlenik sınıfı)
$G$ kendi üzerinde eşleme ile etki etsin: $g \cdot x = gxg^{-1}$. $x$'in yörüngesine $x$'in **eşlenik sınıfı** (conjugacy class) denir:
$$ \operatorname{cl}(x) = \{ gxg^{-1} : g \in G \} . $$
:::

::: lean def:act-conjugacy-class
:::

@prop:act-orbits-partition gereğince eşlenik sınıfları $G$'nin bir bölüntüsünü oluşturur. $x$'in sınıfı, ancak ve ancak $x$ her elemanla değişmeliyse, yani $x$ merkez $Z(G)$ içindeyse $\{x\}$ olur. Değişmeli bir grupta her sınıfın tek elemanı vardır.

::: definition def:act-centralizer (Merkezleyen ve normalleyen)
$G$ bir grup olsun.

1. $x \in G$ elemanının **merkezleyen**i (centralizer), $x$ ile değişmeli olan elemanların kümesi olan $C_G(x) = \{ g \in G : gx = xg \}$ kümesidir. Bu, eşleme altında $x$'in sabitleyenidir.
2. Bir $H$ alt grubunun **normalleyen**i (normalizer), $N_G(H) = \{ g \in G : gHg^{-1} = H \}$ kümesidir. $G$ kendi alt gruplarının kümesi üzerinde eşlemeyle etki ederken bu, $H$'nin sabitleyenidir.
:::

::: lean def:act-centralizer
:::

İkisi de sabitleyen oldukları için alt gruptur (@prop:act-stabilizer-subgroup). Merkez, bütün merkezleyenlerin kesişimidir. $H$'nin normalleyeni $H$'yi içerir ve $H$, $N_G(H)$ içinde normaldir. $H$, ancak ve ancak $N_G(H) = G$ ise $G$ içinde normaldir. Yörünge-sabitleyen teoremi şimdi eşlenikleri sayar.

::: proposition prop:act-class-size (Eşlenikleri saymak)
$G$ sonlu bir grup olsun.

1. $x$'in sınıfı $[G : C_G(x)]$ elemanlıdır. Özellikle boyutu $|G|$'yi böler.
2. $H$ alt grubunun $gHg^{-1}$ biçiminde $[G : N_G(H)]$ eşleniği vardır.
:::

::: proof
@thm:act-orbit-stabilizer teoremini, eşleme ile etki eden $G$'ye uygulayın: 1. madde için $G$ üzerinde, 2. madde için alt grupların kümesi üzerinde.
:::

::: lean prop:act-class-size
:::

::: example ex:act-classes (Eşlenik sınıfları)
1. $D_4$ içinde, $r$ çeyrek dönüş olmak üzere, sınıflar $\{e\}$, $\{r^2\}$, $\{r, r^3\}$, $\{s, r^2 s\}$ ve $\{rs, r^3 s\}$'dir. Boyutlar $1, 1, 2, 2, 2$'dir. Örneğin $C_{D_4}(r) = \langle r \rangle$ indeksi 2 olan bir alt gruptur ve $rsr^{-1} = r^2 s$ olur (@sec:hom-automorphisms).
2. $n$ tek sayı iken $D_n$ içinde sınıflar şunlardır: $\{e\}$, $(n - 1)/2$ tane $\{r^k, r^{-k}\}$ çifti ve $n$ yansımanın hepsinden oluşan tek bir sınıf. $D_5$ için: $10 = 1 + 2 + 2 + 5$.
3. $n$ çift iken $D_n$ içinde sınıflar şunlardır: $\{e\}$, $\{r^{n/2}\}$, $(n - 2)/2$ tane $\{r^k, r^{-k}\}$ çifti ve her biri $n/2$ yansımadan oluşan iki sınıf. $D_6$ için: $12 = 1 + 1 + 2 + 2 + 3 + 3$.
4. $S_4$ içinde sınıflar @fig:act-classes-s4 içindeki resimde görülenlerdir. $(1\ 2\ 3)$'ün merkezleyeni $\langle (1\ 2\ 3) \rangle$'tür. İndeksi $24/3 = 8$ olur ve bu, 3-devirler sınıfının boyutudur.
5. $S_4$ içinde $\langle (1\ 2\ 3\ 4) \rangle$'in normalleyeni, onu içeren $D_4$ kopyasıdır. Dolayısıyla bu devirli alt grubun $24/8 = 3$ eşleniği vardır. Bunların her biri, altı 4-devirden ikisini, yani bir 4-devri ve onun tersini içerir.
:::

Bölüm 6, $S_n$ içinde iki permütasyonun, her $n$ için, ancak ve ancak aynı devir yapısına sahipse eşlenik olduğunu ispatlar.

## Sınıf denklemi

Tek elemanlı sınıflar merkezin elemanlarıdır. Bunları bir araya toplayın ve öbür sınıfların her birinden birer eleman seçin: $x_1, \dots, x_k$. Sınıflar $G$'nin bir bölüntüsünü oluşturduğundan aşağıdaki denklem geçerlidir. Bu denkleme $G$'nin **sınıf denklemi** (class equation) denir.

::: theorem thm:act-class-equation (Sınıf denklemi)
$G$ sonlu bir grup olsun ve $x_1, \dots, x_k$, birden fazla elemanlı her eşlenik sınıfından birer eleman olsun. O zaman
$$ |G| = |Z(G)| + \sum_{i = 1}^{k} [G : C_G(x_i)] , $$ {#eq:act-class-equation}
ve her $[G : C_G(x_i)]$ indeksi 1'den büyüktür ve $|G|$'yi böler.
:::

::: proof
Sınıflar $G$'yi bölüntüler. Tek elemanlı sınıflar, $z \in Z(G)$ için $\{z\}$ sınıflarıdır ve $|Z(G)|$ terimini verir. $x_i$'nin sınıfı @prop:act-class-size gereğince $[G : C_G(x_i)]$ elemanlıdır ve $x_i$'nin seçimi gereğince bu sayı 1'den büyüktür.
:::

::: lean thm:act-class-equation
:::

@fig:act-class-equation-bars içindeki resim iki sınıf denklemi çizer. $S_3$ için denklem $6 = 1 + 2 + 3$ olur: merkez aşikârdır, iki tane 3-devir bir sınıf oluşturur ve üç transpozisyon bir sınıf oluşturur. Denklem, boyutlar üzerinde güçlü bir koşuldur; bunu sonraki sonuçlar ve @exr:act-order-p-cubed gösterir.

::: figure fig:act-class-equation-bars {fig=a3-act-class-equation-bars width=0.85}
$D_6$ ve $S_4$ için sınıf denklemleri çubuklar olarak. Koyu parçalar merkezdir. $D_6$ için: $12 = 2 + 2 + 2 + 3 + 3$. $S_4$ için: $24 = 1 + 3 + 6 + 6 + 8$.
:::

## Asal kuvvet mertebeli gruplar

::: definition def:act-p-group (p-grubu)
$p$ bir asal olsun. Mertebesi $p$'nin bir $p^k$ kuvveti olan sonlu bir gruba **p-grubu** (p-group) denir; burada $k \geq 0$'dır.
:::

::: lean def:act-p-group
:::

$D_4$ ve $Q_8$ mertebesi 8 olan 2-gruplarıdır, $\mathbb{Z}/27$ ise bir 3-grubudur. Bir $p$-grubu bir küme üzerinde etki ettiğinde her yörüngenin boyutu $p^k$'yı böler. Bu yüzden birden fazla noktalı her yörüngenin boyutu $p$ ile bölünür. Bu, bir denkliğe götürür.

::: proposition prop:act-fixed-points-mod-p (Bir p-grubunun sabit noktaları)
Bir $p$-grubu $P$ sonlu bir $X$ kümesi üzerinde etki etsin. O zaman
$$ |X| \equiv |X^P| \pmod p . $$
:::

::: proof
Yörüngeler $X$'i bölüntüler. Tek noktalı yörüngeler $X^P$'nin noktalarıdır. Diğer her yörüngenin boyutu $[P : P_x] > 1$'dir ve bu sayı $|P| = p^k$'yı böler (@cor:act-orbit-divides), dolayısıyla $p$'nin katıdır. Bu nedenle $|X| - |X^P|$ sayısı $p$'nin katıdır.
:::

::: lean prop:act-fixed-points-mod-p
:::

::: proposition prop:act-p-group-center (Bir p-grubunun merkezi)
$|P| > 1$ olan bir $P$ $p$-grubunun merkezi birden fazla elemanlıdır.
:::

::: proof
$P$ kendi üzerinde eşleme ile etki etsin. Sabit noktalar $Z(P)$'nin elemanlarıdır, dolayısıyla @prop:act-fixed-points-mod-p gereğince $|Z(P)| \equiv |P| \equiv 0 \pmod p$ bulunur. $e \in Z(P)$ olduğundan merkez en az $p$ elemanlıdır.
:::

::: lean prop:act-p-group-center
:::

::: corollary cor:act-order-p-squared (Mertebesi p kare olan gruplar)
$p$ asal olmak üzere mertebesi $p^2$ olan her grup değişmelidir.
:::

::: proof
$|G| = p^2$ olsun. @prop:act-p-group-center gereğince $|Z(G)|$, $p$ ya da $p^2$'dir. $p$ olsaydı $G/Z(G)$'nin mertebesi $p$ olurdu, dolayısıyla devirli olurdu (@cor:cos-prime-order). Ama $G/Z(G)$ devirliyse $G$ değişmelidir (@exr:hom-center-cyclic-quotient) ve o zaman $Z(G) = G$ olur, bu bir çelişkidir. Demek ki $Z(G) = G$.
:::

::: lean cor:act-order-p-squared
:::

Yani mertebesi 4, 9, 25 ve 49 olan gruplar değişmelidir. 8, değişmeli olmayan grupları olan ilk asal kuvvettir: $D_4$ ve $Q_8$. Önermenin gerektirdiği gibi, bunların merkezlerinin mertebesi 2'dir.

::: check chk:act-class-equation
1. $Q_8$'in sınıf denklemini yazın.
2. $D_4$ içinde $s$'nin merkezleyenini bulun ve indeksinin $s$'nin sınıfının boyutu olduğunu kontrol edin.
3. Mertebesi 27 olan bir grubun merkezinin mertebesi 9 olabilir mi?
4. $10 = 1 + 1 + 3 + 5$ sınıf denklemi neden olanaksızdır?
:::
