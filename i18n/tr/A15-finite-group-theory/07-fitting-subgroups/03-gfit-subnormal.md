---
title: "Altnormal alt gruplar"
source: content/A15-finite-group-theory/07-fitting-subgroups/03-gfit-subnormal.md
source_hash: "485cebc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir normal alt grubun bir normal alt grubu normal olmayabilir. $D_4$'te bir $s$ yansıması, $\langle r^2, s \rangle$'de normal olan bir $\langle s \rangle$ grubu üretir. Mertebesi 4 olan bu grup $D_4$'te normaldir, ama $\langle s \rangle$ değildir. Yine de böyle alt gruplar herhangi bir alt gruptan çok daha iyidir. Bu kısımda, “normal” sözcüğü “birkaç adım sonra normal” diye zayıflatıldığında nelerin ayakta kaldığını topluyoruz.

## Normal adımlardan oluşan zincirler

::: definition def:gfit-subnormal (Altnormal alt grup) {lean="none: Mathlib has the notion as Subgroup.IsSubnormal, the tie is planned"}
Şu sonlu zincir varsa bir $G$ grubunun bir $S$ alt grubuna **altnormal alt grup** (subnormal subgroup) denir:
$$
S = S_0 \trianglelefteq S_1 \trianglelefteq \dots \trianglelefteq S_m = G ,
$$ {#eq:gfit-chain}
burada her alt grup bir sonrakinde normaldir.
:::

::: example ex:gfit-d8 ($D_8$'de bir yansıma)
$r$, $D_8$'de mertebesi 8 olan dönme ve $s$ bir yansıma olsun. Grubun mertebesi 16'dır. O zaman
$$
\langle s \rangle \trianglelefteq \langle r^4, s \rangle \trianglelefteq \langle r^2, s \rangle \trianglelefteq D_8
$$ {#eq:gfit-d8}
olur ve mertebeler 2, 4, 8 ve 16'dır. Her grubun bir sonrakindeki indeksi 2'dir, dolayısıyla her adım normaldir. Birinci grup $D_8$'de normal değildir, çünkü $rsr^{-1} = r^2s$'dir. Üç adımın üçü de gereklidir. Bu bölümün programı $D_8$'in 19 alt grubundan geçer. Bunların yedisi normaldir, mertebesi 4 olan dördü iki adım gerektirir ve bir yansımanın ürettiği sekizi üç adım gerektirir, bkz. @fig:gfit-subnormal.
:::

::: figure fig:gfit-subnormal {fig=a15-gfit-subnormal width=0.85}
Alttaki iki sıra, $D_8$'in normal olmayan on iki alt grubunu gösterir. Bunların zincirleri $D_4$'ün iki kopyasından geçerek $D_8$'e çıkar. Her çizgi, alttaki grubun üsttekinde normal olduğu anlamına gelir.
:::

Bu, her sonlu nilpotent grup için geçerlidir. $S < G$ ise @prop:solv-normalizers-grow gereğince $S < N_G(S)$ olur ve $G$'ye ulaşana kadar tırmanabiliriz. Demek ki sonlu bir nilpotent grubun her alt grubu altnormaldir. Karşıtı @exr:gfit-all-subnormal alıştırmasıdır. $S_3$'te $\langle (1\ 2) \rangle$ alt grubu altnormal değildir, çünkü $S_3$'ün has normal alt gruplarının mertebeleri yalnızca 1 ve 3'tür.

Bu son argüman geneldir: $S \ne G$ altnormal ise @eq:gfit-chain içindeki tekrarları atabiliriz. Demek ki $S$, $G$'nin $S_{m-1}$ has normal alt grubunun içindedir. Bunu $|G|$ üzerinde tümevarım için sık sık kullanacağız. Tanımdan doğrudan dört kural daha çıkar. $S$, $G$'de altnormal olsun.

- $S \le H \le G$ ise $S$, $H$'de altnormaldir. Daha genel olarak, her $H$ alt grubu için $S \cap H$, $H$'de altnormaldir. Zinciri $H$ ile kesiştirin.
- $U$, $S$'de altnormalse $U$, $G$'de altnormaldir. İki zinciri birleştirin.
- $T$ de $G$'de altnormalse $S \cap T$ de öyledir. Birinci kural gereğince $T$'de, sonra ikinci kural gereğince $G$'de altnormaldir.
- $N$, $G$'de normalse $SN/N$, $G/N$'de altnormaldir. $G/N$'nin altnormal bir alt grubunun $G$'deki ters görüntüsü $G$'de altnormaldir.

## Minimal normal alt gruplar

İki altnormal alt grubun kesişimi kolaydı. Birlikte ürettikleri alt grup daha zordur, çünkü iki altnormal alt grubun $ST$ çarpımı bir alt grup olmayabilir. Anahtar, minimal normal alt gruplar üzerine beklenmedik bir olgudur.

::: lemma lem:gfit-minimal-normalizes (Minimal normal alt gruplar) {lean="none: not in Mathlib"}
$M$, sonlu bir $G$ grubunun bir minimal normal alt grubu ve $S$, $G$'nin altnormal bir alt grubu olsun. O zaman $M \le N_G(S)$ olur.
:::

::: proof
$|G|$ üzerinde tümevarım kullanıyoruz. $S = G$ için gösterilecek bir şey yoktur. Değilse $S$, $G$'nin bir $N$ has normal alt grubunun içindedir ve $S$, $N$'de altnormaldir. $M \cap N$, $G$'de normal olduğundan $1$ ya da $M$'dir.

*$M \cap N = 1$ durumu.* Kesişimi aşikâr olan iki normal alt grup birbiriyle değişmelidir (@lem:sdp-commute). Demek ki $M$, $N$'yi ve böylece $S$'yi de merkezler.

*$M \le N$ durumu.* Şimdi $M$, $N$'nin bir normal alt grubudur, ama belki minimal değildir. $N$'nin bir minimal normal alt grubunu içerir, dolayısıyla $\operatorname{Soc}(N)$ kaidesiyle yalnızca $1$'de kesişmez. [[socle-of-group|Kaide]] $N$'de karakteristiktir (@def:prim-socle), dolayısıyla $G$'de normaldir. O zaman $M \cap \operatorname{Soc}(N) \ne 1$, $G$'de normaldir ve $M$ minimal olduğundan $M$'dir. Demek ki $M \le \operatorname{Soc}(N)$ olur. Tümevarım varsayımı $N$ için geçerlidir: $N$'nin her minimal normal alt grubu $S$'yi normaller. Kaide bu alt grupların çarpımıdır, dolayısıyla o da $S$'yi normaller ve $M \le N_G(S)$ olur.
:::

$D_8$'de tek minimal normal alt grup $\langle r^4 \rangle$ merkezidir ve merkezî bir alt grup her alt grubu normaller. $S_4$'te lemma $V_4$ hakkında bir şey söyler: $V_4$ kendi alt gruplarının her birini normaller. Lemma, minimal olmayan bir normal alt grup için geçerli olmayabilir. $D_4$'te $\langle r \rangle$ alt grubu normaldir, ama $r$, $\langle s \rangle$'yi normallemez.

::: theorem thm:gfit-join (Altnormal alt grupların birleşimi) {lean="none: Mathlib has the intersection of subnormal subgroups, not the join"}
$S$ ve $T$, sonlu bir $G$ grubunun altnormal alt grupları olsun. O zaman $\langle S, T \rangle$ alt grubu $G$'de altnormaldir.
:::

::: proof
$|G|$ üzerinde tümevarım kullanıyoruz. $G = 1$ durumu açıktır. $G \ne 1$, $M$, $G$'nin bir minimal normal alt grubu ve $J = \langle S, T \rangle$ olsun.

$G/M$'de $S$ ve $T$'nin görüntüleri altnormaldir ve $JM/M$'yi üretirler. Tümevarımla $JM/M$, $G/M$'de altnormaldir. Demek ki $JM$, $G$'de altnormaldir.

@lem:gfit-minimal-normalizes gereğince $M$ grubu $S$'yi ve $T$'yi normaller. Demek ki $J$'yi normaller. $J$ kendisini de normallediğinden $J$, $JM$'de normaldir. Bu adımı $JM$'nin zincirinin alt ucuna ekleriz.
:::

Tümevarımla, teorem sonlu sayıda altnormal alt grup için de geçerlidir. Genel olarak $\langle S, T \rangle$, $ST$ kümesinden büyüktür. $D_8$'in $s$ ve $rs$ yansımaları mertebesi 2 olan altnormal alt gruplar üretir ve birlikte $D_8$'in 16 elemanının hepsini verirler.

## Baer teoremi

$G$'nin hangi $x$ elemanları Fitting alt grubundadır? Tanım, $x$'in normal kapanışını, yani birçok üreteci olan bir alt grubu gerektirir. Baer teoremi, her seferinde iki üretecin yettiğini söyler.

$x \in F(G)$ ise her $gxg^{-1}$ eşleniği de $F(G)$'dedir, dolayısıyla $\langle x, gxg^{-1} \rangle$ nilpotenttir. $S_3$'te $(1\ 2)$ ve $(2\ 3)$ elemanları eşleniktir ve $S_3$'ü üretir. Demek ki $(1\ 2) \notin F(S_3)$'tür ve bunu ispatlamaya tek başına bu ikili yeter.

::: theorem thm:gfit-baer (Baer) {lean="none: not in Mathlib"}
$G$ sonlu bir grup ve $x \in G$ olsun. O zaman ancak ve ancak her $g \in G$ için $\langle x, gxg^{-1} \rangle$ grubu nilpotent ise $x \in F(G)$ olur.
:::

İspat önce tek bir asala geçer. Sonra bir $p$-elemanının eşleniklerinin farklı Sylow $p$-alt gruplarında nasıl yer aldığına bakar. Hepsinde aynı biçimde yer almıyorlarsa birbirine olabildiğince yakın iki Sylow alt grubu alırız. İkililer üzerindeki koşul o zaman ikisine de daha yakın olan bir üçüncüsünü üretir.

::: proof
Koşulun gerekli olduğunu gördük. Şimdi koşulun $x$ için geçerli olduğunu varsayalım.

*Adım 1: tek bir asala indirgeme.* $x_p$, $x$'in $p$-kısmı olmak üzere $x = \prod_p x_p$ yazın. $x_p$, $x$'in bir kuvvetidir ve mertebesi $p$'nin bir kuvvetidir. $p$'yi sabitleyin ve $K$, $x_p$'nin eşlenik sınıfı olsun. $g \in G$ için $x_p$ ve $gx_pg^{-1}$, nilpotent $\langle x, gxg^{-1} \rangle$ grubunun $p$-elemanlarıdır. Demek ki bu grubun tek Sylow $p$-alt grubundadırlar ve bir $p$-grubu üretirler. $a, b \in K$ ve $a = hx_ph^{-1}$ ise $h^{-1}\langle a, b \rangle h$ grubunu $x_p$ ve $x_p$'nin bir eşleniği üretir. Demek ki
$$
\langle a, b \rangle \text{ bir } p\text{-grubudur, şunların hepsi için: } a, b \in K .
$$ {#eq:gfit-pairs}
$K \subseteq O_p(G)$ olduğunu göstereceğiz. Bu bütün $p$'ler için geçerliyse $x$, $O_p(G)$ gruplarının elemanlarının bir çarpımıdır ve @eq:gfit-product gereğince $x \in F(G)$ olur. $x_p = 1$ ise gösterilecek bir şey yoktur, bu yüzden $x_p \ne 1$ olsun.

*Adım 2: birbirine yakın iki Sylow alt grubu.* $P \cap K$ kümesinin, $G$'nin bütün $P$ Sylow $p$-alt grupları için aynı olduğunu varsayalım. $K$'nin her elemanı bir Sylow $p$-alt grubundadır, o zaman hepsindedir. Demek ki @eq:gfit-core gereğince $K \subseteq O_p(G)$ olur ve ispat biter.

Bunun yanlış olduğunu varsayalım. $P \cap K \ne Q \cap K$ olan bütün $P$, $Q$ Sylow $p$-alt grubu ikilileri arasından, $D = P \cap Q \cap K$ kümesi olabildiğince büyük olan birini seçiyoruz. $P$ ve $Q$ grupları eşlenik ve $K$ bir sınıf olduğundan $P \cap K$ ile $Q \cap K$'nin büyüklükleri aynıdır. Farklı olduklarından $D$, ikisinin de bir has alt kümesidir. $A = \langle D \rangle$ olsun. $D$ boşsa $A = 1$'dir. $A \le P \cap Q$ olduğundan $A \cap K = D$ olur.

*Adım 3: $A$'yı normalleyen bir $u \in (P \cap K) \setminus D$ elemanı.* $P$ $p$-grubunun $A$ alt grubu altnormaldir, dolayısıyla bir $A = A_0 \trianglelefteq A_1 \trianglelefteq \dots \trianglelefteq A_m = P$ zinciri vardır. $A_0 \cap K = D$ ve $A_m \cap K \ne D$'dir. $i \ge 1$, $A_i \cap K \ne D$ olan en küçük indis olsun ve $u \in A_i \cap K$ elemanını $D$'nin dışında alın. $u$ elemanı $A_{i-1}$'i normaller. Eşlemeyle $K$'yi kendisine gönderir, dolayısıyla $A_{i-1} \cap K = D$ kümesini normaller. Demek ki $A = \langle D \rangle$'yi normaller.

Aynı biçimde, $A$'yı normalleyen bir $v \in (Q \cap K) \setminus D$ vardır.

*Adım 4: üçüncü bir Sylow alt grubu.* @eq:gfit-pairs gereğince $\langle u, v \rangle$ grubu bir $p$-grubudur. $A$ $p$-grubunu normaller, dolayısıyla $A\langle u, v \rangle$ bir $p$-grubudur. Bu grup $G$'nin bir $R$ Sylow $p$-alt grubunun içindedir. $R \cap P \cap K$ kümesi $D$'yi ve $u$'yu içerir, dolayısıyla $D$'den büyüktür. $P$ ve $Q$'nun seçimi gereğince bu, $R \cap K = P \cap K$ olmasını zorunlu kılar. $R \cap Q \cap K$ kümesi $D$'yi ve $v$'yi içerir, dolayısıyla $R \cap K = Q \cap K$ de olur. Demek ki $P \cap K = Q \cap K$ olur; bu bir çelişkidir.
:::

::: example ex:gfit-baer ($S_4$'te mertebesi 2 olan elemanlar)
$x = (1\ 2)(3\ 4)$ olsun. Eşlenikleri $V_4$'ün $1$'den farklı üç elemanıdır ve bunların herhangi ikisi birbiriyle değişmelidir. Demek ki $x \in F(S_4)$'tür. $x = (1\ 2)$ için $(1\ 2)$, $(2\ 3)$ ikilisi $x \notin F(S_4)$ olduğunu gösterir. Mertebesi 2 olan $x$ için $\langle x, gxg^{-1} \rangle$ grubu dihedraldir ve ancak ve ancak $x \cdot gxg^{-1}$'in mertebesi 2'nin bir kuvveti ise nilpotenttir. Demek ki involüsyonlar için teorem, çarpımların mertebeleri üzerine bir testtir.
:::

::: check chk:gfit-subnormal
1. $\langle (1\ 2)(3\ 4) \rangle$'ten $S_4$'e, @eq:gfit-chain içindeki gibi bir zincir bulun. Kaç adım gerekir?
2. $A_5$'te mertebesi 2 olan hiçbir alt grup neden altnormal değildir?
3. $S_5$'te $x = (1\ 2)$ ve $y = (2\ 3)$ olsun. $xy$'nin mertebesini bulun ve @thm:gfit-baer ile $x$'in $F(S_5)$'te olup olmadığına karar verin.
:::
