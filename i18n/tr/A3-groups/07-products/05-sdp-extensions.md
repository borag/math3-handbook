---
title: Parçalanmayan genişlemeler
source: content/A3-groups/07-products/05-sdp-extensions.md
source_hash: "20390da3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yarı direkt çarpımda bir normal alt grup $N$ ve $H \cong G/N$ olan bir tümleyen $H$ vardır. Bir normal alt grubu $N$ olan her grubun $G/N$ bölüm grubu vardır, ama bölüm grubu bir alt grup olarak geri gelmek zorunda değildir. $\mathbb{Z}/4$ içinde $N = \{0, 2\}$ alt grubuna göre bölüm grubu $\mathbb{Z}/4 / N \cong \mathbb{Z}/2$ olur. Bir tümleyen, $N$ ile yalnızca $0$'da kesişen mertebesi 2 olan bir alt grup olurdu. Mertebesi 2 olan tek eleman $2$'dir ve bu eleman $N$ içindedir, bu yüzden tümleyen yoktur. Bu kısım sorunu adlandırır ve başlıca örnekleri verir.

## Genişlemeler

::: definition def:sdp-split (Genişleme)
$N$ ve $Q$ birer grup olsun. $N' \cong N$ ve $G/N' \cong Q$ olacak biçimde bir $N'$ normal alt grubu olan bir $G$ grubuna $N$'nin $Q$ ile bir **genişleme**si (extension) denir. $N'$'nin $G$ içinde bir tümleyeni varsa genişlemeye **parçalanan genişleme** (split extension) denir.
:::

::: lean def:sdp-split
:::

Bazı kitaplar $N$ ve $Q$'yu ters sırada koyar ve $Q$'nun $N$ ile genişlemesinden söz eder. @thm:sdp-internal-semidirect gereğince, $N$'nin $Q$ ile parçalanan genişlemeleri $N \rtimes_\varphi Q$ yarı direkt çarpımlarıdır. Tersine, @thm:sdp-semidirect-group gereğince her $N \rtimes_\varphi Q$ bir parçalanan genişlemedir. Yani bir parçalanan genişleme, $\varphi \colon Q \to \operatorname{Aut}(N)$ homomorfizmasıyla belirlenir ve iki genişlemenin ne zaman aynı grubu verdiğini @sec:sdp-classify söyler.

::: example ex:sdp-extensions (Küçük grupların genişlemeleri)
1. *$\mathbb{Z}/2$'nin $\mathbb{Z}/2$ ile genişlemeleri.* Mertebesi 4 olan bir grubun mertebesi 2 olan bir alt grubu vardır ve mertebesi 4 olan her grup değişmeli olduğundan bu alt grup normaldir. Yani genişlemeler $\mathbb{Z}/4$ ve $V_4$'tür. $V_4 \cong \mathbb{Z}/2 \times \mathbb{Z}/2$ grubu parçalanır, $\mathbb{Z}/4$ parçalanmaz.
2. *$\mathbb{Z}/4$'ün $\mathbb{Z}/2$ ile genişlemeleri.* Bunlar, mertebesi 4 olan devirli bir alt grubu bulunan, mertebesi 8 olan gruplardır. Bu alt grubun indeksi 2 olduğundan normaldir. $\mathbb{Z}/4 \times \mathbb{Z}/2$ direkt çarpımı ve $D_4 \cong \mathbb{Z}/4 \rtimes \mathbb{Z}/2$ parçalanır. $\mathbb{Z}/8$ içinde $\langle 2 \rangle$ alt grubu mertebesi 4 olan devirli bir gruptur ve mertebesi 2 olan tek eleman $4 \in \langle 2 \rangle$ olduğundan $\mathbb{Z}/8$ bu alt grup üzerinde parçalanmaz. @def:cos-quaternion içindeki kuaterniyon grubu $Q_8$ içinde $\langle i \rangle$ alt grubunun mertebesi 4'tür ve aşağıdaki önermeye göre $Q_8$ onun üzerinde de parçalanmaz.
:::

İkinci örnek, genişleme parçalanmasa bile $N$ ve $Q$'nun genişlemeyi belirlemediğini gösterir. $\mathbb{Z}/8$ ve $Q_8$ ikisi de $\mathbb{Z}/4$'ün $\mathbb{Z}/2$ ile parçalanmayan genişlemeleridir ve yalnızca ilki değişmelidir.

## Kuaterniyon grubu

::: proposition prop:sdp-q8-non-split (Kuaterniyon grubu parçalanmaz)
$Q_8$'in $\{1\}$'den farklı her alt grubu $-1$'i içerir. Bu yüzden $Q_8$, $\{1\}$'den farklı iki alt grubun $N \rtimes H$ yarı direkt çarpımı değildir.
:::

::: proof
$Q_8$ içinde mertebesi 2 olan tek eleman $-1$'dir: $\pm i$, $\pm j$, $\pm k$ elemanlarının karesi $-1$'dir, yani mertebeleri 4'tür. $\{1\}$'den farklı bir alt grubun mertebesi Lagrange teoremine göre çifttir, bu yüzden Cauchy teoremine göre (@thm:act-cauchy) mertebesi 2 olan bir elemanı vardır ve bu eleman $-1$'dir. $N$ ve $H$'nin bir yarı direkt çarpımı için $N \cap H = \{1\}$ gerekir. $N \neq \{1\}$ ve $H \neq \{1\}$ ise $-1 \in N \cap H$ olur, bu da olanaksızdır.
:::

::: lean prop:sdp-q8-non-split
:::

@fig:sdp-q8-lattice, $Q_8$'in alt gruplarını $D_4$'ün alt grupları ile karşılaştırır. $D_4$ içinde $\langle r \rangle$ ve $\langle s \rangle$ alt grupları yalnızca $\{e\}$'de kesişir ve $D_4 = \langle r \rangle \rtimes \langle s \rangle$ olur. $Q_8$ içinde $\{1\}$'den yukarı çıkan her alt grup zinciri $\langle -1 \rangle$'den geçer, bu yüzden hiçbir iki alt grup yalnızca $\{1\}$'de kesişmez.

::: figure fig:sdp-q8-lattice {fig=a3-sdp-q8-lattice width=0.95}
Solda $D_4$'ün, sağda $Q_8$'in alt grupları. Her alt grup, onu içeren daha büyük alt gruplara bağlanmıştır. $D_4$ içinde renkli $\langle r \rangle$ ve $\langle s \rangle$ alt grupları yalnızca $\{e\}$'de kesişir. $Q_8$ içinde $\{1\}$'den farklı her alt grup $\langle -1 \rangle$'in üstündedir.
:::

## Genişleme problemi

Bölüm 9, her sonlu $G$ grubunun
$$ \{e\} = G_0 \trianglelefteq G_1 \trianglelefteq \dots \trianglelefteq G_r = G $$
biçiminde bir alt grup zincirine sahip olduğunu gösterir. Bu zincirde her $G_{i-1}$, $G_i$ içinde normaldir ve her $G_i / G_{i-1}$ bölüm grubu basittir. Her $G_i$, $G_{i-1}$'in bir basit grupla genişlemesidir. Bu yüzden bütün sonlu grupları bilmek için ilkesel olarak sonlu basit grupları bilmek ve genişleme problemini çözmek yeterlidir: $N$ ve $Q$ verilince, $N$'nin $Q$ ile bütün genişlemelerini bulun. Parçalanan genişlemeler yarı direkt çarpımlardır ve $Q \to \operatorname{Aut}(N)$ homomorfizmaları onları betimler. $\mathbb{Z}/4$ ve $Q_8$ gibi parçalanmayan genişlemeler için grup kohomolojisi gibi başka araçlar gerekir ve bu kitap onları işlemez. Problemin tamamı erişilemezdir: mertebesi 16 olan 14 grup, mertebesi 256 olan 56\,092 grup vardır.

Mertebelerle ilgili bir koşul parçalanmayı zorunlu kılar.

::: theorem thm:sdp-schur-zassenhaus (Schur-Zassenhaus teoremi)
$N$, sonlu bir $G$ grubunun $\gcd(|N|, [G : N]) = 1$ olan bir normal alt grubu olsun. O zaman $N$'nin $G$ içinde bir tümleyeni vardır, yani bir $\varphi$ için $G \cong N \rtimes_\varphi G/N$ olur.
:::

::: lean thm:sdp-schur-zassenhaus
:::

Teoremi bu kitapta ispatlamıyoruz. @exr:sdp-schur-zassenhaus-abelian, $N$ değişmeli olduğunda bir ispatın taslağını verir. Yukarıdaki örneklerde koşul sağlanmaz: $\mathbb{Z}/4$ içindeki $\{0, 2\}$ ve $Q_8$ içindeki $\langle -1 \rangle$ alt gruplarının mertebesi 2, indeksi ise 2 ya da 4'tür. @prop:sdp-order-pq ispatı, mertebesi $q$ olan normal alt grubun tümleyenini bir Sylow alt grubuyla buldu. Bu, teoremin ispatı kolay bir hâlidir. Aynı argüman, indeksi bir asal kuvveti olan normal bir Sylow alt grubu için de işler (@exr:sdp-normal-sylow).

::: example ex:sdp-order-12 (Mertebesi 3 olan normal alt grubu bulunan, mertebesi 12 olan gruplar)
$|G| = 12$ olsun ve Sylow 3-alt grubu $N$ normal olsun. Mertebesi 4 olan bir Sylow 2-alt grubu $H$, $N$ ile yalnızca $\{e\}$'de kesişir, yani teoremin öngördüğü gibi bir tümleyendir. Böylece $H \cong \mathbb{Z}/4$ ya da $H \cong V_4$ için $G \cong \mathbb{Z}/3 \rtimes_\varphi H$ olur ve $\varphi \colon H \to \operatorname{Aut}(\mathbb{Z}/3) \cong \{\pm 1\}$ olur.

1. $\varphi$ aşikâr olduğunda $\mathbb{Z}/12$ ve $\mathbb{Z}/3 \times V_4 \cong \mathbb{Z}/6 \times \mathbb{Z}/2$ elde ederiz.
2. $H = V_4$ için aşikâr olmayan üç $\varphi$ homomorfizması vardır ve $V_4$'ün otomorfizmaları bunları permüte eder. Bu yüzden @prop:sdp-isomorphic-twists gereğince bunlar tek bir grup verir. Bu grup $D_6 \cong S_3 \times \mathbb{Z}/2$'dir (@prop:sdp-hexagon), çünkü $D_6$'nın mertebesi 3 olan normal alt grubu $\langle r^2 \rangle$ ve tümleyeni $\{e, r^3, s, r^3 s\} \cong V_4$ vardır.
3. $H = \mathbb{Z}/4$ ve $\varphi_1(x) = -x$ için mertebesi 4 olan altı elemanı bulunan bir grup elde ederiz (@exr:sdp-compute). Bu grup, mertebesi 4 olan elemanı bulunmayan $D_6$ değildir.
Mertebesi 12 olan beşinci grup $A_4$'ün dört Sylow 3-alt grubu vardır, bu yüzden bu listede yer almaz.
:::

::: check chk:sdp-extensions
1. $\mathbb{Z}/9$'un mertebesi 3 olan alt grubu üzerinde parçalanmadığını gösterin.
2. $S_4$, $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ üzerinde parçalanır mı? $H = \{\sigma \in S_4 : \sigma(4) = 4\}$ alt grubunu deneyin.
3. @ex:sdp-extensions içindeki $\mathbb{Z}/4$'ün $\mathbb{Z}/2$ ile dört genişlemesinden hangisini Schur-Zassenhaus teoremi kapsar?
:::
