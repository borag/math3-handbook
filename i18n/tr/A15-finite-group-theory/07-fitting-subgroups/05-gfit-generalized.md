---
title: "Genelleştirilmiş Fitting alt grubu"
source: content/A15-finite-group-theory/07-fitting-subgroups/05-gfit-generalized.md
source_hash: "55608976"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$'nin birbiriyle değişmeli olan iki normal alt grubu var: $F(G)$ nilpotent grubu ve $E(G)$ katmanı. $S_4$'te birincisi, $S_5$'te ikincisi yetiyordu. Kısım 7.1'deki mertebesi 240 olan grupta ikisine de gerek vardı. Çarpımları, bölümün aradığı alt gruptur.

::: definition def:gfit-generalized (Genelleştirilmiş Fitting alt grubu) {lean="none: not in Mathlib"}
Sonlu bir $G$ grubu için $F^*(G) = E(G)F(G)$ çarpımına $G$'nin **genelleştirilmiş Fitting alt grubu** (generalized Fitting subgroup) denir.
:::

Bu, $G$'nin karakteristik bir alt grubudur. $G$ çözülebilirse bileşeni yoktur ve $F^*(G) = F(G)$ olur. $E(G) \cap F(G)$ kesişimi $E(G)$'nin nilpotent bir normal alt grubudur ve @eq:gfit-ef gereğince $Z(E(G))$'nin içindedir. $Z(E(G))$, $G$'nin değişmeli bir normal alt grubu olduğundan $F(G)$'nin içindedir. Demek ki $E(G) \cap F(G) = Z(E(G))$'dir.

## Kendi merkezleyenini içerir

::: theorem thm:gfit-bender (Bender) {lean="none: not in Mathlib"}
$G$ sonlu bir grup olsun. O zaman $C_G(F^*(G)) \le F^*(G)$ olur.
:::

İspat, çözülebilir gruplar için @thm:gfit-solvable teoreminin ispatını izler. Orada bir $M/Z$ minimal normal alt grubu değişmeliydi ve bir çelişki veriyordu. Şimdi değişmeli olmayan basit grupların bir çarpımı da olabilir. O zaman yanlış yerde bir bileşen üretir.

::: proof
$F = F(G)$, $C = C_G(F^*(G))$ ve $Z = C \cap F^*(G)$ olsun. Bunların hepsi $G$'nin normal alt gruplarıdır. $C$ grubu $Z \le F^*(G)$'yi merkezler, dolayısıyla $Z \le Z(C)$'dir. $C \ne Z$ olduğunu varsayalım. O zaman $C/Z$, $G/Z$'nin bir $M/Z$ minimal normal alt grubunu içerir.

*$M/Z$'nin değişmeli olduğu durum.* $M \le C$, $Z$'yi merkezlediğinden $1 \le Z \le M$ serisi bir merkezî seridir. Demek ki $M$, $G$'nin nilpotent bir normal alt grubudur ve $M \le F$ olur. O zaman $M \le C \cap F^*(G) = Z$ olur; bu yanlıştır.

*$M/Z$'nin değişmeli olmadığı durum.* @thm:prim-minimal-normal gereğince bu, her biri $M/Z$'de normal olan, değişmeli olmayan basit grupların bir çarpımıdır. $L/Z$ bunlardan biri olsun. @lem:gfit-lift lemmasını $D = M$ ile uyguluyoruz: $K = [L, L]$ grubu $G$'nin bir bileşenidir. Demek ki $K \le E(G) \le F^*(G)$ olur. Ama $K \le M \le C$, $F^*(G)$'yi merkezler, dolayısıyla $K$ kendisini merkezler ve değişmelidir. Bir bileşen değişmeli değildir, dolayısıyla bu bir çelişkidir.
:::

@eq:gfit-bound ile birlikte bu, Kısım 7.1'in sorusunu cevaplar. $N = F^*(G)$ ise $G/Z(N)$, $\operatorname{Aut}(N)$'ye gömülür. Özel olarak, verilen bir $N$ grubu için yalnızca sonlu sayıda sonlu $G$ grubu $F^*(G) \cong N$ koşulunu sağlar. Teorem, $G \ne 1$ için $F^*(G) \ne 1$ olduğunu da gösterir.

::: example ex:gfit-star (Dört genelleştirilmiş Fitting alt grubu)
*$S_5$ grubu.* Burada $F(S_5) = 1$'dir. $A_5$ basit grubu bir bileşendir. Başka bir bileşen $A_5$ ile değişmeli olurdu, ama $C_{S_5}(A_5) = 1$'dir. Demek ki $F^*(S_5) = E(S_5) = A_5$'tir.

*$\mathrm{SL}_2(5)$ grubu.* Kuazi basittir, dolayısıyla $F^*(\mathrm{SL}_2(5)) = \mathrm{SL}_2(5)$'tir. Fitting alt grubu $\{\pm I\}$ merkezidir. $G = \mathrm{SL}_2(5) \cdot \langle 2I \rangle$ grubu için $E(G) = \mathrm{SL}_2(5)$, $F(G) = \langle 2I \rangle$ ve $F^*(G) = G$ elde ederiz.

*$A_5 \times S_4$ grubu.* Katman $A_5 \times 1$'i içerir. Başka bir bileşen onu merkezlerdi ve böylece çözülebilir olan $1 \times S_4$'ün içinde olurdu. Demek ki $E = A_5 \times 1$'dir. Nilpotent bir normal alt grubun $A_5$'e izdüşümü normal ve nilpotenttir, dolayısıyla alt grup $1 \times S_4$'ün içindedir. Demek ki $F = 1 \times V_4$'tür ve $F^*(A_5 \times S_4) = A_5 \times V_4$'ün mertebesi 240'tır, bkz. @fig:gfit-star.

*Mertebesi 7200 olan $W = A_5 \wr \mathbb{Z}/2$ grubu.* $B = A_5 \times A_5$, bunun taban grubu olsun. $W$'nin $B$'yi merkezleyen bir elemanı iki çarpanın yerlerini değiştirmez, dolayısıyla $B$'dedir ve $1$'dir. İki çarpan bileşendir ve başka bir bileşen $C_W(B) = 1$'in içinde olurdu. @eq:gfit-ef gereğince $F(W)$ grubu $B = E(W)$ ile değişmelidir, dolayısıyla o da $1$'dir. Demek ki $F^*(W) = B$'nin mertebesi 3600'dür.
:::

::: figure fig:gfit-star {fig=a15-gfit-star width=0.8}
$E = E(G)$ ve $F = F(G)$ alt grupları $Z(E)$'de kesişir ve $F^* = F^*(G)$'yi üretir. $F^*$'ın merkezleyeni, $F$'nin içindeki $Z(F)$'dir. Sayılar $A_5 \times S_4$ grubu için mertebelerdir.
:::

Teoremdeki merkezleyeni adlandırmak kolaydır. $F^*(G)$'nin $F^*(G)$'yi merkezleyen bir elemanı onda merkezîdir. $F^*(G)$'nin merkezi $G$'nin değişmeli bir normal alt grubudur, dolayısıyla $F(G)$'nin ve $Z(F(G))$'nin içindedir. Öteki yönde $Z(F(G))$, $E(G)$ ile ve $F(G)$ ile değişmelidir. Demek ki
$$
C_G(F^*(G)) = Z(F(G)) .
$$ {#eq:gfit-star-center}

Nilpotent kısım yoksa genelleştirilmiş Fitting alt grubu, Bölüm 1'den bildiğimiz bir alt gruptur.

::: corollary cor:gfit-socle (Fitting alt grubu aşikâr olan gruplar) {lean="none: Mathlib has no Fitting subgroup"}
$G$, $F(G) = 1$ olan sonlu bir grup olsun. O zaman $F^*(G) = E(G) = \operatorname{Soc}(G)$'dir ve bu grup, değişmeli olmayan basit grupların bir direkt çarpımıdır. Bu basit gruplar $G$'nin bileşenleridir.
:::

::: proof
$F^*(G) = E(G)$ ve $Z(E(G)) \le F(G) = 1$'dir. @thm:gfit-layer teoreminin 3. maddesi gereğince $E(G)$ grubu, bileşenlerinin direkt çarpımıdır ve bunlar basittir.

$N$, $G$'nin bir minimal normal alt grubu olsun. $F(G) = 1$ olduğundan $N$ değişmeli değildir. Demek ki basit bileşenlerin bir çarpımıdır ve $N \le E(G)$ olur. Böylece $\operatorname{Soc}(G) \le E(G)$ olur. Öteki yönde $K$ bir bileşen ve $N$, onun bütün eşleniklerinin çarpımı olsun. O zaman $N$, $G$'de normaldir ve $1$ değildir, dolayısıyla $G$'nin bir $N_0$ minimal normal alt grubunu içerir. Yukarıda gördüğümüz gibi $N_0$, $G$'nin bileşenlerinin bir çarpımıdır. Böyle bir $L \le N$ bileşeni değişmeli değildir, dolayısıyla $K$'nin bütün eşlenikleriyle birden değişmeli değildir. @thm:gfit-layer gereğince bunlardan biridir. Demek ki $N_0$, $K$'nin bir eşleniğini, o zaman da hepsini içerir. Böylece $K \le N = N_0 \le \operatorname{Soc}(G)$ olur.
:::

## Ana çarpanlar üzerinde iç otomorfizmalar

@thm:gfit-chief, $F(G)$'yi ana çarpanlar üzerindeki etkiyle betimler: elemanları bunların hepsi üzerinde birim dönüşüm olarak etki eder. $F^*(G)$ için biraz daha fazlasına izin veriyoruz. $H/K$, $G$'nin bir ana çarpanı olsun. Bütün $x \in H$ için $gxg^{-1}K = hxh^{-1}K$ olan bir $h \in H$ varsa bir $g \in G$ elemanı $H/K$ üzerinde bir [[inner-automorphism|iç otomorfizma]] olarak etki eder. Bu, $h^{-1}g$'nin $H/K$'yi merkezlemesi demektir. $C_G(H/K)$, $H/K$'yi merkezleyen elemanların grubu ise koşul şudur:
$$
g \in H \cdot C_G(H/K) .
$$ {#eq:gfit-inner}
Değişmeli bir çarpan için iç otomorfizmalar aşikârdır ve koşul $g \in C_G(H/K)$'dir.

$G = S_5$'i $1 < A_5 < S_5$ ana serisiyle alın. Tek olan bir permütasyon, $A_5$ üzerinde $A_5$'in bir elemanıyla eşleme olarak etki etmez. Çift olanlar eder. Demek ki bütün çarpanlar için koşul $A_5 = F^*(S_5)$ verir.

::: theorem thm:gfit-inner (Bütün ana çarpanlar üzerindeki etki) {lean="none: Mathlib has no chief factors"}
$G$ sonlu bir grup olsun. O zaman $F^*(G)$, $G$'nin her ana çarpanı üzerinde bir iç otomorfizma olarak etki eden $G$ elemanlarının kümesidir.
:::

İspatın ikinci yarısı için böyle bir elemanı, $E(G)$'nin bir elemanı ile $E(G)$'yle değişmeli olan bir $c$ elemanının çarpımı olarak yazıyoruz. Sonra bütün bu $c$ elemanlarının nilpotent bir grup oluşturduğunu gösteriyoruz.

::: proof
$I$, @eq:gfit-inner içindeki $H \cdot C_G(H/K)$ gruplarının, $G$'nin bütün $H/K$ ana çarpanları üzerinden kesişimi olsun. $H$ ve $C_G(H/K)$'nin ikisi de $G$'de normaldir, dolayısıyla $I$, $G$'nin bir normal alt grubudur. $I = F^*(G)$ olduğunu göstermeliyiz. $E = E(G)$ ve $F = F(G)$ olsun.

*Adım 1: $F^*(G) \le I$.* @thm:gfit-chief gereğince $F$ grubu bütün $C_G(H/K)$'lerin içindedir. $L$, $G$'nin bir bileşeni ve $H/K$ bir ana çarpan olsun. $LK/K$ görüntüsü $G/K$'de altnormaldir. @lem:gfit-quasisimple gereğince $1$ ya da kuazi basittir, dolayısıyla $1$ ya da $G/K$'nin bir bileşenidir. @thm:gfit-layer teoreminin 1. maddesini $G/K$'de bu bileşene ve $H/K$ normal alt grubuna uyguluyoruz. Ya $LK/K \le H/K$'dir ve o zaman $L \le H$ olur. Ya da $LK/K$, $H/K$ ile değişmelidir ve o zaman $L \le C_G(H/K)$ olur. İki durumda da $L \le H \cdot C_G(H/K)$'dir.

*Adım 2: $I = E \cdot C_I(E)$.* $g \in I$ olsun. $E/Z(E)$ grubu, değişmeli olmayan basit $T_1, \dots, T_n$ gruplarının bir direkt çarpımıdır ve $G$ bunları permüte eder. $G$'nin bu küme üzerindeki bir yörüngesi için $H_j/Z(E)$, bu yörüngedeki $T_i$'lerin çarpımı olsun. $H_j/Z(E)$'nin bir normal alt grubu, şu argüman gereğince $T_i$'lerin bazılarının bir çarpımıdır. $T_i$'de bir $m_i \ne 1$ parçası olan bir $m$ elemanı içeriyorsa bütün $t \in T_i$ için $[m, t] = [m_i, t]$'yi içerir. $Z(T_i) = 1$ olduğundan bunların en az biri $1$'den farklıdır. Demek ki $T_i$ basit grubuyla yalnızca $1$'de kesişmez ve $T_i$'yi içerir. Alt grup $G/Z(E)$'de de normalse bütün yörüngeyi içerir. Demek ki $H_j/Z(E)$, $G$'nin bir ana çarpanıdır.

Varsayım gereğince $g$, $H_j/Z(E)$ üzerinde bir $h_j \in H_j$ elemanı gibi etki eder. $e$, $h_j$'lerin bütün yörüngeler üzerinden çarpımı olsun. $i \ne j$ için $H_i/Z(E)$ ile $H_j/Z(E)$ birbiriyle değişmeli olduğundan $e \in E$ elemanı $E/Z(E)$'nin tamamı üzerinde $g$ gibi etki eder. Demek ki $c = e^{-1}g$, $E/Z(E)$'yi merkezler. O zaman $x \mapsto cxc^{-1}x^{-1}$, $E$'yi $Z(E)$'ye gönderir. Değerleri merkezî olduğundan bu dönüşüm bir homomorfizmadır:
$$
cxyc^{-1}(xy)^{-1} = cxc^{-1} \cdot (cyc^{-1}y^{-1}) \cdot x^{-1} = cxc^{-1}x^{-1} \cdot cyc^{-1}y^{-1} .
$$ {#eq:gfit-central-map}
$E$ mükemmel grubundan değişmeli bir gruba bir homomorfizma aşikârdır. Demek ki $c$, $E$'yi merkezler. Adım 1 gereğince $e \in I$'dır, dolayısıyla $c \in C_I(E)$ olur.

*Adım 3: $C = C_I(E)$ nilpotenttir.* $C$ grubu $G$'de normaldir. $G$'nin normal alt gruplarından oluşan ve her $C_i/C_{i-1}$'in bir ana çarpan olduğu bir $1 = C_0 < C_1 < \dots < C_r = C$ zinciri alın. Bütün bu çarpanlar değişmeliyse $C \le I$'nın elemanları onlar üzerinde birim dönüşüm olarak etki eder. Demek ki zincir $C$'nin bir merkezî serisidir ve $C$ nilpotenttir.

En az bir çarpanın değişmeli olmadığını varsayalım ve $H/A = C_i/C_{i-1}$ bunların en alttakisi olsun. O zaman $A$ çözülebilirdir ve $H \le I$, $A$'nın altındaki çarpanlar üzerinde birim dönüşüm olarak etki eder. $D$, $H$'nin türetilmiş serisinin son terimi olsun, dolayısıyla $D = [D, D]$'dir. $H/A$ bölüm grubu değişmeli olmayan basit grupların bir çarpımıdır ve mükemmeldir. Demek ki $H$'nin türetilmiş serisinin her teriminin $H/A$'daki görüntüsü $H/A$'nın tamamıdır ve $H = DA$ olur.

$D$'nin $A$ ile değişmeli olduğunu öne sürüyoruz. $j = 0, 1, \dots, i - 1$ için $[D, C_j] = 1$ olduğunu tümevarımla gösteriyoruz. $j = 0$ için bu açıktır. $j - 1$ için doğru olsun ve $x \in C_j$ olsun. $d, d' \in D$ için $[d, x]$ ve $[d', x]$ elemanları $C_{j-1}$'dedir, dolayısıyla $D$ ile değişmelidirler. Demek ki
$$
[dd', x] = d\,[d', x]\,d^{-1} \cdot [d, x] = [d', x]\,[d, x] .
$$ {#eq:gfit-anti}
Böylece $d \mapsto [d, x]^{-1}$, $D$'den çözülebilir $C_{j-1}$ grubuna bir homomorfizmadır. Görüntü mükemmel ve çözülebilirdir, dolayısıyla $1$'dir. Bu, $[D, C_j] = 1$ olduğunu ispatlar.

Şimdi $D \cap A$, $D$'de merkezîdir ve $D/(D \cap A) \cong H/A$, değişmeli olmayan basit grupların bir çarpımıdır. $D$ grubu $H$'de karakteristiktir, dolayısıyla $G$'de normaldir. @lem:gfit-lift gereğince $G$'nin, $L \le D \le C$ olan bir $L$ bileşeni vardır. Ama $L \le E$'dir ve $C$, $E$'yi merkezler. Demek ki $L$ değişmelidir; bu bir çelişkidir.

*Sonuç.* $C$ nilpotent normal alt grubu $F$'nin içindedir. Adım 2 gereğince $I = EC \le EF = F^*(G)$ elde ederiz.
:::

Çözülebilir bir grup için bütün ana çarpanlar değişmelidir ve teorem, @thm:gfit-chief ile aynı şeyi söyler. $F^*(G)$'nin $G/N$'deki görüntüsü her zaman $F^*(G/N)$'nin içindedir, çünkü $G/N$'nin her ana çarpanı $G$'nin bir ana çarpanıdır.

::: check chk:gfit-generalized
1. $F^*(S_5 \times S_3)$'ü ve mertebesini bulun.
2. $G$ sonlu bir grup ve $F^*(G) = \mathbb{Z}/3$ olsun. $G$ hangi iki grup olabilir?
3. $S_6$'nın bir transpozisyonu $A_6$ ana çarpanı üzerinde bir iç otomorfizma olarak etki eder mi?
:::
