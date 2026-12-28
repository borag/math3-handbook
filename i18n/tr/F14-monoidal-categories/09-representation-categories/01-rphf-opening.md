---
title: Karakter tablosu aynı olan iki grup
source: content/F14-monoidal-categories/09-representation-categories/01-rphf-opening.md
source_hash: "1f451139"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir karenin simetrilerinin $D_4$ grubunu bir $r$ çeyrek dönmesi ve bir $s$ yansıması üretir. $Q_8$ grubu $\pm 1, \pm i, \pm j, \pm k$ kuaterniyonlarından oluşur. @prop:ctab-d4-q8 gereğince izomorf değildirler, ama karakter tabloları aynıdır. Tabloda ne yitirilir?

Gruplardan birini sabitleyin, ona $G$ deyin ve sonlu boyutlu karmaşık vektör uzayları üzerindeki bütün [[group-representation|temsillerine]] bakın. Bunlar, [[intertwining-map|örgüleyen dönüşümlerle]] birlikte $\operatorname{Rep}_{\mathbb{C}}(G)$ kategorisini oluşturur. İki grubu üç adımda karşılaştırırız ve her adımda kategorinin yapısı daha çoktur.

*Kategori.* Her temsil indirgenemez temsillerin bir toplamıdır ve bunlardan, boyutları $1, 1, 1, 1, 2$ olan beş tane vardır. Schur lemması gereğince iki toplam arasındaki bir örgüleyen dönüşüm, her indirgenemez temsil için bir tane olmak üzere, beş karmaşık matrisin bir listesidir. Demek ki kategori olarak $\operatorname{Rep}_{\mathbb{C}}(D_4)$ ve $\operatorname{Rep}_{\mathbb{C}}(Q_8)$ denktir. Grup cebirleri bile izomorftur: @cor:artw-closed gereğince her ikisi de $\mathbb{C}^4 \times M_2(\mathbb{C})$'dir.

*Katlılıklar.* Tensör çarpımlarını hesaba katın. Bir temsil karakteriyle belirlenir ve $V \otimes W$'nin karakteri iki karakterin çarpımıdır (@prop:chor-constructions). Demek ki tablo, her $V \otimes W$'nin indirgenemez parçalara nasıl ayrıldığını söyler. $V$, boyutu 2 olan indirgenemez temsil olsun. Her iki grup için de karakterinin değerleri $2, -2, 0, 0, 0$'dır. Karesinin değerleri $4, 4, 0, 0, 0$'dır. Bu, boyutu 1 olan dört karakterin toplamıdır, dolayısıyla $V \otimes V$ dört doğrunun toplamıdır.

*Takas.* Bu dört doğrudan biri aşikârdır. Demek ki bütün $g \in G$ için $(g \otimes g) t = t$ olan, sıfırdan farklı ve bir çarpan farkıyla tek olan bir $t \in V \otimes V$ tensörü vardır. $v \otimes w \mapsto w \otimes v$ takası $g \otimes g$ ile değişmelidir. Dolayısıyla $t$'yi $t$'ye ya da $-t$'ye gönderir. İşaret gruba bağlıdır.

::: example ex:rphf-invariant-line (Düzlemin değişmez tensörü)
$D_4$ için $r$ ve $s$, $\mathbb{C}^2$ düzlemi üzerinde şöyle etki etsin:
$$ r = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} , \qquad s = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} . $$
$t = e_1 \otimes e_1 + e_2 \otimes e_2$ tensörü değişmezdir. Gerçekten $r$ onu $e_2 \otimes e_2 + (-e_1) \otimes (-e_1)$'e, $s$ ise $e_1 \otimes e_1 + (-e_2) \otimes (-e_2)$'ye gönderir. Takas $t$'yi sabit bırakır.

$Q_8$ için $i$ ve $j$, $\mathrm{i}$ karmaşık sayısıyla, şöyle etki etsin:
$$ i = \begin{pmatrix} \mathrm{i} & 0 \\ 0 & -\mathrm{i} \end{pmatrix} , \qquad j = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} , $$
Bir $A$ matrisi $e_1 \otimes e_2 - e_2 \otimes e_1$'i onun $\det A$ katına gönderir ve her iki determinant da 1'dir. Demek ki $t = e_1 \otimes e_2 - e_2 \otimes e_1$ değişmezdir ve takas onu $-t$'ye gönderir.
:::

Demek ki simetrisiyle birlikte monoidal kategori iki grubu birbirinden ayırır; bunu @sec:rphf-indicators kısmında ispatlarız. Karakter tablosu takası içermez. Yalnızca matrislerin izlerini içerir ve işaret için bir olgu daha, @fig:rphf-d4-q8 içindeki, elemanların kareleri gerekir.

Grup, $V \otimes W$ üzerinde $g \otimes g$ ile etki eder ve $K[G]$ cebiri için bu, $\Delta(g) = g \otimes g$ koçarpımıdır. Demek ki aynı kurulum her $H$ [[hopf-algebra|Hopf cebiri]] için işe yarar. Onunla başlarız ve sonra $H$'nin öbür parçaları için, modüllere ne yaptıklarını sorarız.

::: check chk:rphf-opening
1. Takas neden $g \otimes g$ ile değişmelidir?
2. $D_4$'ün kaç $g$ elemanı, $Q_8$'in kaç $g$ elemanı $g^2 = 1$ eşitliğini sağlar?
3. $S_3$'ün, üzerinde eşkenar bir üçgenin altı simetrisinin etki ettiği düzlemi için $V \otimes V$ içinde bir değişmez tensör bulun.
:::
