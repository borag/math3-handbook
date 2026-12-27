---
title: "Basit kompakt gruplar"
source: content/G12-lie-groups/10-compact-classification/07-ccls-table.md
source_hash: "76bc4a1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yarı basit bir grubun kök sistemi indirgenemez parçaların bir birleşimidir. Demek ki sınıflandırmanın iki adımı vardır: basit parçaları listelemek ve sonra onların çarpımlarını sonlu merkezî alt gruplara bölmek. Bu kısım listeyi yapar.

::: definition def:ccls-simple (Basit kompakt Lie grubu)
Lie cebiri değişmeli olmayan ve $0$ ile kendisi dışında ideali olmayan bir kompakt bağlantılı Lie grubuna **basit kompakt Lie grubu** (simple compact Lie group) denir.
:::

::: lean def:ccls-simple
:::

Böyle bir grubun normal alt grupları olabilir. Örneğin $SU(n)$'nin merkezi $\mathbb{Z}/n$'dir. Ama bunların hepsi küçüktür.

::: proposition prop:ccls-simple (Basit gruplar ve kökleri) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
Bir $G \ne \{e\}$ kompakt bağlantılı Lie grubu için şunlar denktir:

1. $G$ bir basit kompakt Lie grubudur;
2. $G$ yarı basittir ve $\Phi$ indirgenemezdir;
3. $G$ değişmeli değildir ve her kapalı $N \ne G$ normal alt grubu sonludur.

Bu durumda böyle her $N$, $Z(G)$'nin içindedir.
:::

::: proof
*2'den 1'e.* $\Phi$ indirgenemez ise $\mathfrak{g}_{\mathbb{C}}$ basittir (@thm:rsys-simple-irreducible). $\mathfrak{g}$'nin bir $\mathfrak{a}$ ideali $\mathfrak{a}_{\mathbb{C}}$ idealini verir, dolayısıyla $\mathfrak{a}$, $0$ ya da $\mathfrak{g}$'dir.

*1'den 3'e.* $N$'nin Lie cebiri $\mathfrak{g}$'nin bir idealidir (@cor:gsub-quotient-group). $\mathfrak{g}$ ise $N$ açıktır ve $N = G$'dir. $0$ ise $N$ ayrık ve kompakttır, dolayısıyla sonludur; @prop:gliea-components gereğince de merkezîdir.

*3'ten 2'ye.* $G$'nin merkezi sonludur, dolayısıyla $G$ @cor:ccls-semisimple gereğince yarı basittir. $\Phi$'nin indirgenemez olmadığını varsayalım. O zaman $\mathfrak{g}_{\mathbb{C}}$, sıfırdan farklı iki idealin toplamıdır; bunların her biri $\Phi$'nin bir parçası için $\alpha^\vee$'lerle ve $\mathfrak{g}_\alpha$'larla gerilir. $\sigma\mathfrak{g}_\alpha = \mathfrak{g}_{-\alpha}$ olduğundan bunlar, $\mathfrak{g} = \mathfrak{a} \oplus \mathfrak{b}$ olan iki $\mathfrak{a}$ ve $\mathfrak{b}$ idealinin karmaşıklaştırmalarıdır. Cebiri $\mathfrak{a}$ olan basit bağlantılı grup kompakttır. $G$'deki görüntüsü, ne sonlu ne de $G$ olan kapalı bir normal alt gruptur. Bu bir çelişkidir.
:::

::: proposition prop:ccls-table (Basit kompakt grupların tablosu) {lean="none: the proof needs the classification by root data, which this library has not stated yet"}
Her basit kompakt Lie grubu $\widetilde S/\Gamma$'ya izomorftur; burada $\widetilde S$, aşağıdaki tablonun tam olarak bir grubudur ve $\Gamma$, $Z(\widetilde S)$'nin bir alt grubudur. Son sütun bu bölüm gruplarının izomorfizma farkıyla sayısını verir.

| Tip | $\widetilde S$ | $\dim$ | $\lvert W\rvert$ | $Z(\widetilde S)$ | Bölüm grupları |
|---|---|---|---|---|---|
| $A_n$, $n \ge 1$ | $SU(n + 1)$ | $n(n + 2)$ | $(n + 1)!$ | $\mathbb{Z}/(n + 1)$ | $n + 1$'in her böleni için bir tane |
| $B_n$, $n \ge 2$ | $\mathrm{Spin}(2n + 1)$ | $n(2n + 1)$ | $2^nn!$ | $\mathbb{Z}/2$ | $2$ |
| $C_n$, $n \ge 3$ | $Sp(n)$ | $n(2n + 1)$ | $2^nn!$ | $\mathbb{Z}/2$ | $2$ |
| $D_n$, $n \ge 5$ tek sayı | $\mathrm{Spin}(2n)$ | $n(2n - 1)$ | $2^{n-1}n!$ | $\mathbb{Z}/4$ | $3$ |
| $D_n$, $n \ge 4$ çift sayı | $\mathrm{Spin}(2n)$ | $n(2n - 1)$ | $2^{n-1}n!$ | $(\mathbb{Z}/2)^2$ | $n = 4$ için $3$, $n \ge 6$ için $4$ |
| $G_2$ | $G_2$ | $14$ | $12$ | $0$ | $1$ |
| $F_4$ | $F_4$ | $52$ | $1152$ | $0$ | $1$ |
| $E_6$ | $E_6$ | $78$ | $51840$ | $\mathbb{Z}/3$ | $2$ |
| $E_7$ | $E_7$ | $133$ | $2903040$ | $\mathbb{Z}/2$ | $2$ |
| $E_8$ | $E_8$ | $248$ | $696729600$ | $0$ | $1$ |

İstisnai bir tip için tipin adı basit bağlantılı grubu da gösterir.
:::

::: proof
@prop:ccls-simple ve @thm:ccls-classification gereğince basit bağlantılı basit gruplar indirgenemez kök sistemlerine karşılık gelir ve bunlar @thm:dynk-root-systems teoreminin tipleridir. $SU(n + 1)$ ve $Sp(n)$ grupları basit bağlantılıdır (@thm:gsub-pi1-classical), $\mathrm{Spin}(m)$ ise tanım gereği öyledir. Kök sistemleri @prop:mtor-classical içindedir. Boyut, rank artı $|\Phi|$'dir; istisnai tipler için @thm:dynk-classification içindedir. Weyl gruplarının mertebeleri @prop:wgrp-classical ve @sec:wgrp-orders içindekilerdir. Merkezler @prop:ccls-centers içindedir.

*Bölüm gruplarının sayısı.* İki $\widetilde S/\Gamma$ ve $\widetilde S/\Gamma'$ bölüm grubu ancak ve ancak $\widetilde S$'nin bir otomorfizması $\Gamma$'yı $\Gamma'$'ye götürüyorsa izomorftur (@cor:lcor-equivalence). İç otomorfizmalar merkezi sabit bırakır. Devirli bir grubun, mertebesinin her böleni için yalnız bir alt grubu vardır ve her otomorfizma onu korur. Bu, $n$'nin çift sayı olduğu $D_n$ dışında bütün tipleri halleder. Orada merkezin beş alt grubu vardır ve bunların üçünün mertebesi $2$'dir. Merkez $\operatorname{Hom}(P/\mathbb{Z}\Phi, U(1))$'dir (@thm:ccls-center). Demek ki mertebesi $2$ olan bir alt grup, $P/\mathbb{Z}\Phi$'nin, üzerinde aşikâr olduğu sıfırdan farklı sınıfına aittir ve bir otomorfizma ikisini de aynı biçimde taşır. $P/\mathbb{Z}\Phi$'nin sıfırdan farklı sınıfları, @prop:ccls-centers önermesinin ispatındaki $\mathbf{e}_1$, $\mathbf{s}$ ve $\mathbf{s} + \mathbf{e}_1$'dir. @cor:ccls-automorphisms gereğince dış otomorfizmalar Dynkin diyagramının simetrilerinden gelir.

$n \ge 6$ için diyagramın aşikâr olmayan yalnız bir simetrisi vardır; bu simetri iki kısa ucun yerlerini değiştirir. Bu, son koordinatın işaretinin değiştirilmesidir. $\mathbf{e}_1$'in sınıfını sabit bırakır ve öteki ikisinin yerlerini değiştirir. Demek ki alt grupların dört sınıfı vardır. $n = 4$ için diyagramın, uçlarında $\mathbf{e}_1$, $\mathbf{s}$ ve $\mathbf{s} - \mathbf{e}_4$ temel ağırlıkları olan üç eşit kolu vardır. Mertebesi $3$ olan bir simetri bunları, dolayısıyla sıfırdan farklı üç sınıfı permüte eder. Demek ki alt grupların üç sınıfı vardır.
:::

Boyutlar @fig:ccls-table içindedir.

::: figure fig:ccls-table {fig=g12-ccls-table width=1.0}
Rankı en çok $8$ olan basit tipler, ranka ve boyuta göre; boyut için logaritmik bir ölçekle. Dört klasik aile $n(n + 2)$, $n(2n + 1)$ ve $n(2n - 1)$ eğrileri üzerindedir. $B_n$ ve $C_n$ tiplerinin boyutu aynıdır. Beş istisnai tip karelerle işaretlidir.
:::

$n$ için sınırlar çifte kayıtları önler. Düşük rankta @thm:lcor-low-rank teoreminin izomorfizmaları vardır: $\mathrm{Spin}(3) \cong SU(2) = Sp(1)$, $\mathrm{Spin}(4) \cong SU(2) \times SU(2)$, $\mathrm{Spin}(5) \cong Sp(2)$ ve $\mathrm{Spin}(6) \cong SU(4)$. Demek ki $B_2 = C_2$ ve $D_3 = A_3$'tür, $SO(4)$ de basit değildir.

::: example ex:ccls-so8 ($\mathfrak{so}(8)$'in üç grubu)
$\mathrm{Spin}(8)$'in merkezinin beş alt grubu vardır, ama yalnızca üç grup vardır: $\mathrm{Spin}(8)$, $SO(8)$ ve $PSO(8) = SO(8)/\{\pm I\}$. $\mathrm{Spin}(8)$'in, mertebesi $2$ olan üç alt grupla bölüm gruplarının hepsi $SO(8)$'e izomorftur. $\mathfrak{so}(12)$ için bu geçersizdir. Orada $\mathbf{s}$'ye ait olan, mertebesi $2$ olan bir alt grupla bölüm grubu dördüncü bir gruptur. Ona yarı spin grubu denir ve $SO(12)$'ye izomorf değildir.
:::

Genel bir kompakt bağlantılı grup artık bir çarpımın bölüm grubudur.

::: corollary cor:ccls-product (Bütün kompakt bağlantılı gruplar) {lean="none: the proof needs the classification by root data, which this library has not stated yet"}
Her kompakt bağlantılı Lie grubu, bir $A$ simidi, tablodan alınan $S_j$ grupları ve sonlu bir merkezî $\Gamma$ alt grubuyla $(A \times S_1 \times \dots \times S_m)/\Gamma$'ya izomorftur.
:::

::: proof
$\Phi_1, \dots, \Phi_m$, $\Phi$'nin indirgenemez parçaları olsun ve $S_j$, kök sistemi $\Phi_j$ olan basit bağlantılı grup olsun. $S_j$'lerin çarpımı, kök sistemi $\Phi$ olan basit bağlantılı bir gruptur. Demek ki @cor:ccls-isomorphic gereğince @thm:ccls-structure teoreminin $\widetilde S$ grubuna izomorftur, çünkü basit bağlantılı bir grubun verisini $\Phi$ belirler.
:::

::: check chk:ccls-table
1. Kaç basit kompakt grubun Lie cebiri $\mathfrak{su}(12)$'dir?
2. Hangi tiplerin boyutu $78$'dir? Bölüm gruplarının sayılarını karşılaştırın.
3. $SO(4)$ bir basit kompakt Lie grubu mudur? $SO(3)$ öyle midir?
4. Tabloda neden $B_1$ ve $D_2$ için satır yoktur?
:::
