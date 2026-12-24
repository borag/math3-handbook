---
title: Sonlu indeksli alt gruplar
source: content/G17-geometric-group-theory/01-cayley-graphs/06-wmet-index.md
source_hash: "57b78a6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çok uzaktan bakıldığında çift tam sayılar bütün tam sayılar gibi görünür. Bu kısım, sonlu indeksli bir alt grubun, grubun sonluluk özelliklerini paylaştığını gösterir. İspat, Cayley kompleksinin hücrelerini sayar.

## Üreteçler ve bağıntı sözcükleri

$H$, $G$'nin sonlu $m$ indeksli bir alt grubu olsun. $Hg$ sağ yan kümelerini kullanırız, çünkü Cayley çizgesinin ayrıtları sağdan çarpar: $s$ etiketli ayrıtlar $Hg$'den $Hgs$'ye gider (@fig:wmet-index).

::: figure fig:wmet-index {fig=g17-wmet-index width=0.95}
$F_2$ içinde indeksi $2$ olan $H = \langle a^2, b, aba^{-1} \rangle$ alt grubu, yani $a^{\pm 1}$ harflerinin sayısı çift olan kelimeler. (a) $F_2$'nin Cayley çizgesinde yarıçapı $4$ olan yuvar; ayrıtlar $g$'den sağa doğru $ga$'ya ve yukarı doğru $gb$'ye gider. Dolu noktalar $H$'dedir, içi boş noktalar öbür yan küme olan $Ha$'dadır. (b) Cayley çizgesinin $H$'ye göre bölümünün her yan küme için bir köşesi vardır. $4$ ayrıtından biri bir maksimal ağaçtır (kalın), öbür $3$ ayrıt $H$'nin serbest üreteçlerini verir.
:::

::: theorem thm:wmet-finite-index (Sonlu indeks ve sonlu sunumlar)
$H$, $G$'de sonlu $m$ indeksli bir alt grup olsun.

1. $G$ sonlu üreteçli ise $H$ de sonlu üreteçlidir.
2. $G$ sonlu sunumlu ise $H$ de sonlu sunumludur. $G$'nin $k$ üreteçli ve $l$ bağıntı sözcüklü bir sunumu varsa, $H$'nin $m(k - 1) + 1$ üreteçli ve $ml$ bağıntı sözcüklü bir sunumu vardır.
:::

::: proof
$\langle S \mid R \rangle$, $G$'nin $k$ harfli bir sunumu olsun; burada $k$ sonludur ama $R$ sonsuz olabilir. $X$ de bu sunumun Cayley kompleksi olsun. @thm:wmet-cayley-complex gereğince $X$ basit bağlantılıdır ve $G$ onun üzerinde bir örtü uzayı etkisiyle etki eder. $H$ de öyle etki eder ve @thm:covr-orbit gereğince $X_H = H \backslash X$ bölümü için $\pi_1(X_H) \cong H$ olur.

$X_H$ kompleksinin, her sağ yan küme için bir tane olmak üzere, $m$ köşesi vardır. Aynı şekilde $mk$ ayrıtı ve her $r \in R$ için $m$ diski vardır. Çizgesi bağlantılı ve sonludur, bu yüzden $m - 1$ ayrıtlı bir maksimal ağacı vardır (@lem:svk-maximal-tree). @thm:svk-graph-free gereğince çizgenin grubu, ağacın dışındaki $mk - (m - 1) = m(k - 1) + 1$ ayrıt üzerinde serbesttir. @thm:svk-attach-cell gereğince her disk bir bağıntı sözcüğü ekler. Demek ki $H$, $m(k - 1) + 1$ elemanla üretilir ve $R$'nin $l$ elemanı varsa $ml$ bağıntı sözcüğü yeterlidir.
:::

Üreteçler açık olarak bellidir. Ağacın dışında kalan $s$ etiketli bir ayrıt $t s (t')^{-1} \in H$ elemanını verir; burada $t$ ve $t'$, ağaç boyunca $H$'den ayrıtın iki ucuna giden kelimelerdir. @fig:wmet-index içinde bu, $b$, $aba^{-1}$ ve $a^2$ elemanlarını verir.

Serbest bir grup için bağıntı sözcüğü yoktur ve bu sayım Schreier formülüdür (@prop:pres-schreier-index). $\mathbb{Z}^2$ için $X_H$ bölümü, $m$ kareden yapılmış bir simittir.

Sonsuz indeksli alt gruplar farklıdır: G5, $F_2$'nin komütatör alt grubunun sonsuz ranklı serbest bir grup olduğunu gösterdi.

::: lemma lem:wmet-finitely-many (Sonlu indeksli alt grupları sayma)
$m \ge 1$ olsun.

1. Sonlu üreteçli bir grubun $m$ indeksli yalnız sonlu sayıda alt grubu vardır.
2. Bir $G$ grubunun $m$ indeksli her $H$ alt grubu, $G$'nin $[G : N] \le m!$ koşulunu sağlayan bir $N$ normal alt grubunu içerir.
:::

::: proof
$H$'nin indeksi $m$ olsun. $H$'nin sol yan kümelerini, $H$'ye $1$ vererek, $1$'den $m$'ye kadar numaralayın. Soldan çarpma bunları permüte eder, bu yüzden bir $\varphi \colon G \to S_m$ homomorfizması verir ve $H$, $\varphi(g)(1) = 1$ olan $g$'lerin kümesidir. Demek ki $\varphi$, $H$'yi belirler. $\varphi$'nin $N$ çekirdeği $H$'nin içindedir ve $G/N$, $S_m$'ye gömülür. Bu, madde 2'dir. $G$'yi $k$ eleman üretiyorsa, bir homomorfizma bu elemanların görüntüleriyle belirlenir. Demek ki $S_m$'ye en çok $(m!)^k$ homomorfizma vardır ve $m$ indeksli alt grupların sayısı da en çok bu kadardır.
:::

## Sonlu indeks farkıyla aynı olan gruplar

::: definition def:wmet-commensurable (Ortak ölçülebilir gruplar)
$G_1$ ve $G_2$ iki grup olsun. $H_1 \cong H_2$ olacak şekilde sonlu indeksli $H_1 \le G_1$ ve $H_2 \le G_2$ alt grupları varsa, bu iki gruba **ortak ölçülebilir gruplar** (commensurable groups) denir.
:::

Bu bir denklik bağıntısıdır. Geçişkenlik için, $G_1$ ve $G_2$'nin alt grupları için $H_1 \cong H_2$, $G_2$ ve $G_3$'ün alt grupları için $K_2 \cong K_3$ olsun ve bu alt grupların hepsi sonlu indeksli olsun. O zaman $H_2 \cap K_2$, $G_2$'de sonlu indekslidir. Bunun $H_1$'deki ve $K_3$'teki kopyaları izomorftur ve $G_1$ ile $G_3$'te sonlu indekslidir.

::: example ex:wmet-free-commensurable (Serbest gruplar)
$k \ge 2$ için, $F_2$'de $a$'nın üslerinin toplamı $k - 1$ ile bölünebilen kelimeler $k - 1$ indeksli bir alt grup oluşturur. Bu alt grup serbesttir ve rankı $(k - 1)(2 - 1) + 1 = k$'dir. Demek ki $k \ge 2$ olan bütün $F_k$ serbest grupları ortak ölçülebilirdir. Bunlar $\mathbb{Z}$ ile ortak ölçülebilir değildir. $\mathbb{Z}$'de sonlu indeksli bir alt grup sonsuz devirlidir, $F_k$'de sonlu indeksli bir alt grubun rankı ise en az $k$'dir.
:::

::: definition def:wmet-virtually (Sanal özellikler)
$P$, grupların bir özelliği olsun. Bir grubun $P$ özelliğine sahip sonlu indeksli bir alt grubu varsa, bu grup $P$ özelliğine **sanal olarak** (virtually) sahiptir denir.
:::

Sanal olarak aşikâr gruplar sonlu gruplardır. $\mathbb{R}$'nin $0$ ve $\frac12$ noktalarına göre yansımalarıyla üretilen sonsuz dihedral grup sanal olarak $\mathbb{Z}$'dir, çünkü ötelemeleri $2$ indeksli bir alt gruptur. Bu grup değişmeli değildir ama sanal değişmelidir. Bu kitabın kilometre taşı olan Gromov teoremi, polinom büyümeli sonlu üreteçli bir grubun sanal nilpotent olduğunu söyler.

@thm:wmet-finite-index gereğince “sonlu üreteçli” ve “sonlu sunumlu” özellikleri aşağıya, sonlu indeksli $H$ alt gruplarına geçer. Bu özellikler yukarıya da geçer. $H$'nin üreteçleri ile $H$'nin her yan kümesinden bir eleman birlikte $G$'yi üretir; sunumlar için @exr:wmet-extension alıştırmasına bakın.

::: check chk:wmet-index
1. $H$, $2$ üreteçli ve $1$ bağıntı sözcüklü bir grupta $3$ indeksli olsun. @thm:wmet-finite-index, $H$ için nasıl bir sunum verir?
2. $\mathbb{Z}^2$, $\mathbb{Z}$ ile ortak ölçülebilir midir?
3. $F_2$'nin $2$ indeksli kaç alt grubu vardır?
:::
