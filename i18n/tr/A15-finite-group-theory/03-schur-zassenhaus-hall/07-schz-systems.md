---
title: Sylow sistemleri ve Carter alt grupları
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/07-schz-systems.md
source_hash: "9f27b395"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Nilpotent bir grup, Sylow alt gruplarının direkt çarpımıdır. Çözülebilir bir grupta Sylow alt gruplarının normal olması gerekmez, ama yine de birbirlerine uyarlar. Her asal için bir tane, bütün çarpımları alt grup olacak biçimde seçilebilir.

## Sylow sistemleri

::: definition def:schz-sylow-system (Sylow sistemi) {lean="none: not in Mathlib"}
$p_1, \dots, p_k$, $|G|$'yi bölen asallar olsun. $P_i$ bir Sylow $p_i$-alt grubu ve her $i$ ile $j$ için $P_iP_j = P_jP_i$ olacak biçimdeki bir $P_1, \dots, P_k$ alt gruplar ailesine $G$'nin bir **Sylow sistemi** (Sylow system) denir.
:::

$H$ ve $K$, $HK = KH$ olan alt gruplar ise $HK$ bir alt gruptur; karşıtı da doğrudur. Demek ki bir Sylow sisteminde herhangi üyelerin çarpımı bir alt gruptur ve çarpanların sırası önemli değildir. @lem:schz-coprime-index gereğince bunun mertebesi, üyelerin mertebelerinin çarpımıdır. Bu, her asallar kümesi için bir Hall alt grubu verir.

::: theorem thm:schz-sylow-system (Sylow sistemleri) {lean="none: not in Mathlib"}
$G$ sonlu bir çözülebilir grup olsun. O zaman $G$'nin bir Sylow sistemi vardır. $P_1, \dots, P_k$ ve $Q_1, \dots, Q_k$ bunlardan ikisi ise her $i$ için $Q_i = gP_ig^{-1}$ olacak biçimde ortak bir $g \in G$ elemanı vardır.
:::

::: proof
Plan, Sylow alt gruplarının yerine tümleyenleri koymaktır. $p_i^{a_i}$, $p_i$'nin $|G|$'deki tam kuvveti ve $\mathcal{X}_i$, $G$'nin $p_i$-tümleyenlerinin kümesi olsun. @thm:schz-hall gereğince $\mathcal{X}_i \ne \varnothing$'dir ve $G$, bu kümenin üyelerini eşlemeyle geçişli olarak permüte eder.

*Tümleyenlerden bir sisteme.* Her $i$ için bir $H_i \in \mathcal{X}_i$ seçin. Bir $I$ indeks kümesi için $H_I$, $i \notin I$ olan $H_i$'lerin kesişimi olsun. $|G : H_i| = p_i^{a_i}$ indeksleri ikişer ikişer aralarında asaldır. Birkaç kez kullanılan @lem:schz-coprime-index gereğince $|G : H_I|$, $i \notin I$ olan $p_i^{a_i}$'lerin çarpımıdır. Demek ki $H_I$'nın mertebesi $\prod_{i \in I} p_i^{a_i}$'dir. Özel olarak $P_i = H_{\{i\}}$ bir Sylow $p_i$-alt grubudur. $i \ne j$ için $P_iP_j$ kümesi $H_{\{i, j\}}$'nin içindedir ve $p_i^{a_i}p_j^{a_j}$ elemanı vardır. Demek ki $P_iP_j = H_{\{i, j\}} = P_jP_i$ olur. Böylece $P_1, \dots, P_k$ bir Sylow sistemidir.

*Bir sistemden tümleyenlere.* $P_1, \dots, P_k$ bir Sylow sistemi olsun. $j \ne i$ olan bütün $P_j$'lerin $H_i$ çarpımı bir alt gruptur ve bir $p_i$-tümleyenidir. $j \ne i$ olan $H_j$'lerin kesişimi $P_i$'yi içerir ve mertebesi onunkiyle aynıdır, dolayısıyla $P_i$'dir. Böylece her Sylow sistemi $\mathcal{X}_1 \times \dots \times \mathcal{X}_k$'nin bir elemanından gelir.

*Eşleniklik.* Geriye $G$'nin $\mathcal{X}_1 \times \dots \times \mathcal{X}_k$ üzerinde geçişli olduğunu göstermek kalır. $|\mathcal{X}_i|$ sayısı $H_i$'nin normalleyeninin indeksidir ve $|G : H_i| = p_i^{a_i}$'yi böler. Demek ki $|\mathcal{X}_i|$ sayıları ikişer ikişer aralarında asaldır. $\mathcal{O}$ bir sıralı $k$'linin yörüngesi olsun. $\mathcal{O} \to \mathcal{X}_i$ izdüşümü etkiyle uyumludur ve $G$, $\mathcal{X}_i$ üzerinde geçişlidir, dolayısıyla bütün liflerinin büyüklüğü aynıdır. Böylece her $i$ için $|\mathcal{X}_i|$, $|\mathcal{O}|$'yu böler; bütün bu sayıların çarpımı da böler. Demek ki $\mathcal{O}$ çarpımın tamamıdır.
:::

::: example ex:schz-system (Üç Sylow alt grubundan oluşan bir sistem)
$G = S_3 \times D_5$'te $P_2 = \langle t \rangle \times \langle s \rangle$, $P_3 = \mathbb{Z}/3$ ve $P_5 = \mathbb{Z}/5$ alın. Çarpımlar $P_2P_3 = S_3 \times \langle s \rangle$, $P_2P_5 = \langle t \rangle \times D_5$ ve $P_3P_5 = \mathbb{Z}/15$'tir. 1 ve $G$ ile birlikte bunlar sekiz alt grup eder; bunlar @fig:schz-system içindeki küpün köşeleridir. $P_3$ ve $P_5$ normal olduğundan, her $P_2$ için bir tane olmak üzere 15 Sylow sistemi vardır.
:::

::: figure fig:schz-system {fig=a15-schz-system width=0.8}
$S_3 \times D_5$'in bir Sylow sisteminin üyelerinin sekiz çarpımı, mertebeleriyle birlikte. Bir çizgi, bir çarpımdan bir çarpanı fazla olan çarpıma yukarı doğru gider. Aynı yöndeki çizgilerin indeksi aynıdır.
:::

## Carter alt grupları

Bir $P$ Sylow $p$-alt grubu, @prop:syl-normalizer-self gereğince $N_G(N_G(P)) = N_G(P)$ eşitliğini sağlar. Demek ki her grubun, kendi normalleyeni olan alt grupları vardır. Çözülebilir bir grupta bunların nilpotent olanları tek bir sınıf oluşturur.

::: definition def:schz-carter (Carter alt grubu) {lean="none: not in Mathlib"}
Sonlu bir $G$ grubunun, $N_G(C) = C$ olan [[nilpotent-group|nilpotent]] bir $C$ alt grubuna $G$'nin bir **Carter alt grubu** (Carter subgroup) denir.
:::

::: theorem thm:schz-carter (Carter) {lean="none: not in Mathlib"}
Her sonlu çözülebilir grubun bir Carter alt grubu vardır ve grubun bütün Carter alt grupları eşleniktir.
:::

::: proof
$|G|$ üzerinde tümevarım kullanıyoruz. Bu yüzden teoremin, mertebesi daha küçük olan bütün çözülebilir gruplar için geçerli olduğunu varsayın. Nilpotent bir $G$ grubu kendisinin tek Carter alt grubudur, çünkü @prop:solv-normalizers-grow gereğince bir has alt grup normalleyeninden küçüktür. Plan, önce Carter alt gruplarının bölüm gruplarına geçtiğini göstermek, sonra bir $M$ minimal normal alt grubu için $G$'yi $G/M$ ile karşılaştırmaktır.

*Adım 1: görüntüler.* $C$, $G$'nin bir Carter alt grubu ve $1 \ne N \trianglelefteq G$ olsun. $CN/N$'nin $G/N$'nin bir Carter alt grubu olduğunu öne sürüyoruz. Bu grup nilpotenttir ve $CN = G$ için bu yeter. $CN \ne G$ olsun ve $gN$, $CN/N$'yi normallesin. O zaman $C$ ve $gCg^{-1}$, $CN$'nin içindedir ve ikisi de $CN$'nin Carter alt grubudur. Tümevarımla $x \in CN$ olmak üzere $gCg^{-1} = xCx^{-1}$ olur. Demek ki $x^{-1}g \in N_G(C) = C$ ve $g \in CN$ olur.

Şimdi $G$ nilpotent olmasın ve $M$, $G$'nin bir minimal normal alt grubu olsun. $M$ elemanter değişmeli bir $p$-grubudur.

*Adım 2: $G/M$ nilpotent değilken varlık.* Tümevarımla $G/M$'nin bir $K/M$ Carter alt grubu vardır ve $K \ne G$'dir. Tümevarımla $K$'nin bir $C$ Carter alt grubu vardır. $K$'ye uygulanan Adım 1 gereğince $CM/M$ grubu $K/M$'nin bir Carter alt grubudur. $K/M$ nilpotent olduğundan $CM = K$ olur. $g \in N_G(C)$ olsun. O zaman $g$, $CM = K$'yi normaller, dolayısıyla $gM \in N_{G/M}(K/M) = K/M$ ve $g \in K$ olur. Böylece $g \in N_K(C) = C$ olur ve $C$, $G$'nin bir Carter alt grubudur.

*Adım 3: $G/M$ nilpotentken varlık.* $P$, $G$'nin bir Sylow $p$-alt grubu ve $H$, $G$'nin bir $p$-tümleyeni olsun. O zaman $M \le P$'dir. Nilpotent $G/M$ grubunda bütün Hall alt grupları normaldir. Demek ki $P$ ve $HM$, $G$'de normaldir ve $H \cong HM/M$ nilpotenttir. $C = N_G(H)$ olsun. $C$'nin bir Carter alt grubu olduğunu gösteriyoruz.

$G = PH$ ve $H \le C$ olduğundan @lem:schz-dedekind $C = (P \cap C)H$ verir. $P \cap C$ ve $H$'nin ikisi de $C$'de normaldir ve 1'de kesişirler. Demek ki $C = (P \cap C) \times H$, nilpotent grupların bir çarpımıdır ve nilpotenttir. $H$ grubu, $C$'nin, mertebesi $p$ ile aralarında asal olan elemanlarından oluşur. Demek ki $H$, $C$'de karakteristiktir ve $N_G(C) \le N_G(H) = C$ olur.

*Adım 4: eşleniklik.* $C_1$ ve $C_2$, $G$'nin Carter alt grupları olsun. Adım 1 gereğince ve tümevarımla $C_1M/M$ ile $C_2M/M$, $G/M$'de eşleniktir. $C_2$'yi bir eşleniğiyle değiştiririz ve $C_1M = C_2M = L$ olduğunu varsayabiliriz. $L \ne G$ ise $C_1$ ve $C_2$, $L$'nin Carter alt gruplarıdır ve tümevarımla eşleniktir.

$L = G$ olsun. O zaman $G/M$ nilpotenttir ve $|G : C_i|$, $p$'nin bir kuvvetidir. Nilpotent $C_i$ grubunun normal bir $H_i$ $p$-tümleyeni vardır ve bu, $G$'nin de bir $p$-tümleyenidir. @thm:schz-hall gereğince $C_2$'yi bir kez daha bir eşleniğiyle değiştirebilir ve $H_1 = H_2 = H$ olduğunu varsayabiliriz. Demek ki $C_1$ ve $C_2$, $N_G(H)$'nin içindedir. Bu $G$ değilse $C_1$ ile $C_2$, tümevarımla onun içinde eşleniktir. $N_G(H) = G$ ise $H$, $G$'de normaldir. Adım 3'teki gibi $P$ Sylow alt grubu da normaldir, dolayısıyla $G = P \times H$ olur. O zaman $G$ nilpotenttir; bu, varsayımımıza aykırıdır.
:::

::: example ex:schz-carter (Küçük grupların Carter alt grupları)
$S_4$'te bir $D_4$ Sylow 2-alt grubu nilpotenttir. Kendi normalleyenidir, çünkü bunlardan üç tane vardır ve $24/3 = 8$'dir. Demek ki $S_4$'ün Carter alt grupları Sylow 2-alt gruplarıdır. $A_4$'te mertebesi 3 olan bir alt grubun normalleyeni o alt grubun kendisidir. Demek ki $A_4$'ün Carter alt grupları Sylow 3-alt gruplarıdır. Bir alt grubun bir Carter alt grubu, grubun bir Carter alt grubunun içinde olmak zorunda değildir.

$A_5$ grubunun Carter alt grubu yoktur. Nilpotent alt gruplarının mertebeleri 1, 2, 3, 4 ve 5'tir. Bunların normalleyenlerinin mertebeleri 60, 4, 6, 12 ve 10'dur.
:::

::: check chk:schz-systems
1. $S_4$'ün kaç Sylow sistemi vardır?
2. $S_3 \times D_5$'in Carter alt gruplarını bulun.
3. $C$, sonlu bir çözülebilir $G$ grubunun bir Carter alt grubu ve $C \le H \le G$ olsun. $N_G(H) = H$ olduğunu gösterin.
:::
