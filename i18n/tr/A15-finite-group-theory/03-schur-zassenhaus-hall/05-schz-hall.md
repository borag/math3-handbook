---
title: Hall alt grupları
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/05-schz-hall.md
source_hash: "287e768b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Sylow $p$-alt grubunun mertebesi $p$'nin tam kuvvetidir. Birkaç asalın tam kuvvetlerini aynı anda istersek ne olur? $A_5$'te mertebesi 15 olan bir alt grup yoktu. Çözülebilir gruplarda cevap Sylow teoremi kadar iyidir.

::: definition def:schz-hall (Hall alt grubu) {lean="none: Mathlib has no Hall subgroups"}
$\pi$ bir asallar kümesi olsun. Sonlu bir $G$ grubunun, $|H|$ bir $\pi$-sayısı ve $|G : H|$ bir $\pi'$-sayısı olan bir $H$ alt grubuna $\pi$ için bir **Hall alt grubu** (Hall subgroup) ya da *Hall $\pi$-alt grubu* denir.
:::

Demek ki $|H|$, $p \in \pi$ asalları için $|G|$'deki tam $p^a$ kuvvetlerinin çarpımıdır. Hall $p$-alt grupları Sylow $p$-alt gruplarıdır. Bir $H$ alt grubu ancak ve ancak $|H|$ ile $|G : H|$ aralarında asal ise bir $\pi$ için bir Hall alt grubudur. Bir Hall $p'$-alt grubuna *$p$-tümleyeni* denir, çünkü bir $P$ Sylow $p$-alt grubu ile bir $H$ $p$-tümleyeni, @lem:schz-coprime-index gereğince $P \cap H = 1$ ve $PH = G$ koşullarını sağlar. Burada iki gruptan hiçbirinin normal olması gerekmez.

::: lemma lem:schz-hall-quotient (Bölüm gruplarının Hall alt grupları) {lean="none: not in Mathlib"}
$H$, $G$'nin bir Hall $\pi$-alt grubu ve $N \trianglelefteq G$ olsun. O zaman $HN/N$, $G/N$'nin bir Hall $\pi$-alt grubudur ve $H \cap N$, $N$'nin bir Hall $\pi$-alt grubudur.
:::

::: proof
$HN/N \cong H/(H \cap N)$ grubunun mertebesi $|H|$'yi böler. $G/N$'deki indeksi $|G : HN|$'dir ve bu, $|G : H|$'nin bir bölenidir. $H \cap N$'nin mertebesi $|H|$'yi böler. $N$'deki indeksi $|N : H \cap N| = |HN : H|$'dir ve bu da $|G : H|$'yi böler.
:::

## Hall teoremi

::: theorem thm:schz-hall (Hall teoremi) {lean="none: not in Mathlib"}
$G$ sonlu bir çözülebilir grup ve $\pi$ bir asallar kümesi olsun.

1. $G$'nin bir Hall $\pi$-alt grubu vardır.
2. $H$, $G$'nin bir Hall $\pi$-alt grubu ve $U$, $G$'nin bir $\pi$-alt grubu ise bir $g \in G$ için $U \le gHg^{-1}$ olur.
3. $G$'nin bütün Hall $\pi$-alt grupları eşleniktir.
:::

::: proof
Madde 3, 2. maddeden çıkar, çünkü iki Hall $\pi$-alt grubunun mertebesi aynıdır. Madde 1 ve 2'yi $|G|$ üzerinde tümevarımla ispatlıyoruz. $G = 1$ için bunlar açıktır. $G \ne 1$ olsun ve $M$, $G$'nin bir minimal normal alt grubu olsun. @thm:schz-conjugacy teoreminin ispatındaki gibi, $G$ çözülebilir olduğundan $M$, bir $p$ asalı için elemanter değişmeli bir $p$-grubudur. Plan, problemi $G/M$'de çözmek ve $p \notin \pi$ ise Schur-Zassenhaus teoremini kullanmaktır.

*Varlık.* Tümevarımla $G/M$'nin bir $K/M$ Hall $\pi$-alt grubu vardır. $|G : K|$ indeksi bir $\pi'$-sayısıdır. $p \in \pi$ ise $|K|$ bir $\pi$-sayısıdır ve $K$, $G$'nin bir Hall $\pi$-alt grubudur. $p \notin \pi$ ise $|M|$ ile $|K : M|$ aralarında asaldır. @thm:schz-abelian gereğince $M$'nin $K$'de bir $H$ tümleyeni vardır. Mertebesi olan $|K : M|$ bir $\pi$-sayısı, indeksi olan $|G : K|\,|M|$ ise bir $\pi'$-sayısıdır.

*Alt gruplar.* $H$ ve $U$, 2. maddedeki gibi olsun. @lem:schz-hall-quotient gereğince $HM/M$, $G/M$'nin bir Hall $\pi$-alt grubudur. $UM/M$ $\pi$-grubu, tümevarımla onun bir eşleniğinin içindedir. $H$'yi bir eşleniğiyle değiştiririz ve $U \le HM$ olduğunu varsayabiliriz. $p \in \pi$ ise $HM$ bir $\pi$-grubudur. $H$'nin $HM$'deki indeksi bir $\pi$-sayısıdır ve $|G : H|$ $\pi'$-sayısını böler. Demek ki $HM = H$ ve $U \le H$ olur. $p \notin \pi$ ise $H$, değişmeli $M$ grubunun $HM$'de bir tümleyenidir ve $|M|$, hem $|H|$ ile hem $|U|$ ile aralarında asaldır. $HM$'de uygulanan @cor:schz-into-complement gereğince $U$, $H$'nin bir eşleniğinin içindedir.
:::

Demek ki çözülebilir bir grupta maksimal $\pi$-alt grupları, her $\pi$ asallar kümesi için tek bir eşlenik sınıfı oluşturur.

::: example ex:schz-hall-s4 (Mertebesi 60 olan bir grup)
@sec:schz-opening kısmındaki gibi $G = S_3 \times D_5$ olsun ve $\pi$ bir asallar kümesi olsun. @lem:schz-hall-quotient gereğince bir $G_1 \times G_2$ çarpımının bir Hall $\pi$-alt grubu, çarpanların Hall $\pi$-alt gruplarının bir çarpımıdır. Demek ki onları doğrudan okuyabiliriz:

| $\pi$ | mertebe | Hall $\pi$-alt grupları | kaç tane |
| --- | --- | --- | --- |
| $\{2\}$ | 4 | $\langle t \rangle \times \langle s \rangle$ | 15 |
| $\{3\}$ | 3 | $\mathbb{Z}/3 \times 1$ | 1 |
| $\{5\}$ | 5 | $1 \times \mathbb{Z}/5$ | 1 |
| $\{2, 3\}$ | 12 | $S_3 \times \langle s \rangle$ | 5 |
| $\{2, 5\}$ | 20 | $\langle t \rangle \times D_5$ | 3 |
| $\{3, 5\}$ | 15 | $\mathbb{Z}/3 \times \mathbb{Z}/5$ | 1 |

Burada $t$, $S_3 = D_3$'ün üç yansımasından biri, $s$ de $D_5$'in beş yansımasından biridir. @fig:schz-hall, 15 Sylow 2-alt grubunun öbürlerinin içinde nasıl yer aldığını gösterir. $S_4$ grubu daha az ilginçtir. Hall alt grupları 1, dört Sylow 3-alt grubu, üç Sylow 2-alt grubu ve $S_4$'tür.
:::

::: figure fig:schz-hall {fig=a15-schz-hall width=0.85}
$S_3 \times D_5$'in $\langle t \rangle \times \langle s \rangle$ Sylow 2-alt grupları 15 nokta olarak; her $t$ için bir satır, her $s$ için bir sütun vardır. Bir sütun, mertebesi 12 olan bir Hall alt grubuna, bir satır ise mertebesi 20 olan bir Hall alt grubuna aittir. Her nokta bir satırda ve bir sütundadır, çünkü her Sylow 2-alt grubu, onu içeren ve mertebeleri 12 ile 20 olan iki Hall alt grubunun kesişimidir.
:::

## Başka gruplarda ne geçerli değildir?

Çözülebilirlik olmadan teoremin her maddesi geçerliliğini yitirebilir. $A_5$'in $\{2, 5\}$ için de $\{3, 5\}$ için de Hall alt grubu olmadığını gördük. Demek ki 1. madde geçerli değildir.

Hall alt grupları var olduğu hâlde 2. madde geçerli olmayabilir. $\{2, 3\}$ için $A_5$ grubunun $A_4$ Hall alt grubu, yani 5 noktasının sabitleyeni vardır. $U = \langle (1\ 2\ 3), (1\ 2)(4\ 5) \rangle$ grubu $S_3$'e izomorftur ve mertebesi 6'dır. $A_4$'ün hiçbir eşleniğinin içinde değildir, çünkü hiçbir noktayı sabit bırakmaz.

Madde 3 de geçerli olmayabilir.

::: example ex:schz-two-classes (İzomorf ama eşlenik değil)
$G = \mathrm{GL}_3(2)$ grubunun mertebesi $7 \cdot 6 \cdot 4 = 168 = 24 \cdot 7$'dir. Bu grup, 0'dan farklı yedi vektörü ve 0'dan geçen yedi düzlemi olan $V = \mathbb{F}_2^3$ uzayı üzerinde etki eder. Bunlar, @fig:schz-two-classes içindeki Fano düzleminin noktaları ve doğrularıdır. $G$ her iki küme üzerinde de geçişlidir. Demek ki bir noktanın $H$ sabitleyeninin ve bir doğrunun $K$ sabitleyeninin indeksi 7, mertebesi 24'tür. Bunlar $\{2, 3\}$ için Hall alt gruplarıdır.

Bu iki grup izomorftur. $g \mapsto (g^{\mathsf{T}})^{-1}$ dönüşümü $G$'nin bir otomorfizmasıdır. $g$, $v$ vektörünü sabit bırakıyorsa $(g^{\mathsf{T}})^{-1}$, $\{w : v^{\mathsf{T}}w = 0\}$ düzlemini kendisine gönderir. Demek ki otomorfizma, bir noktanın sabitleyenini bir doğrunun sabitleyenine gönderir.

Bunlar eşlenik değildir. $H$'nin her eşleniği bir noktayı sabit bırakır. $K$, $W$ düzleminin sabitleyeni olsun. $W$'nin her tersinir doğrusal dönüşümü $V$'ye, $W$'nin dışındaki verilmiş bir vektörü yine dışarıdaki verilmiş başka bir vektöre gönderecek biçimde genişler. Demek ki $K$, doğrusunun üç noktasını geçişli olarak, öbür dört noktayı da geçişli olarak permüte eder. Böylece $K$ hiçbir noktayı sabit bırakmaz.
:::

::: figure fig:schz-two-classes {fig=a15-schz-two-classes width=0.95}
Yedi noktası ve yedi doğrusuyla Fano düzlemi; doğrulardan biri bir çember olarak çizilmiştir. Sol: dolu noktanın sabitleyeninin yörüngeleri 1 ve 6 noktalıdır. Sağ: kalın doğrunun sabitleyeninin yörüngeleri 3 ve 4 noktalıdır. Demek ki mertebesi 24 olan iki alt grup eşlenik değildir.
:::

::: check chk:schz-hall
1. $A_4 \times \mathbb{Z}/5$'te $\{2, 3\}$, $\{2, 5\}$ ve $\{3, 5\}$ için Hall alt gruplarının sayısını bulun.
2. $H$, çözülebilir bir $G$ grubunun bir Hall $\pi$-alt grubu olsun. $N_G(N_G(H)) = N_G(H)$ olduğunu gösterin.
3. Yukarıdaki $U$ alt grubunun, $A_5$'in maksimal bir $\{2, 3\}$-alt grubu olduğunu gösterin.
:::
