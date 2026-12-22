---
title: "Weyl grubu"
source: content/A9-lie-algebras/08-weyl-group/index.md
source_hash: "49fb9d6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A_2$ kök sisteminin üç aynası vardır ve bunlar düzlemi altı odaya ayırır. @fig:wgrp-opening içindeki gölgeli odadan başlayın ve üç aynaya göre yansımaları birbiri ardına, istediğiniz kadar kullanın. Hangi odalara, kaç farklı yoldan ulaşabilirsiniz? Altısına da ulaşırsınız. Yansımaların çarpımları, her oda için yalnız bir tane olmak üzere, düzlemin yalnızca altı farklı dönüşümüdür.

::: figure fig:wgrp-opening {fig=a9-wgrp-opening width=0.62}
$A_2$'nin köklerinin altıgeni ve kesikli çizgilerle üç aynası. Gölgeli $C$ odasının etiketi $e$'dir. Öteki her oda, üç harfin tek bir $w$ permütasyonu için $wC$'dir ve etiketi bu $w$'dir.
:::

Bölüm 7, $B_2$'nin $8$, $G_2$'nin $12$ ve $A_3$'ün $24$ odası olduğunu buldu. Bu bölümde bir kök sisteminin yansımalarının ürettiği grubu inceleriz. Bu grubun her oda için tam olarak bir elemanı olduğunu ispatlarız. Mertebesini, elemanlarının uzunluğunu ölçmenin bir yolunu ve onu belirleyen bağıntıların bir listesini buluruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kök sisteminin Weyl grubunda hesap yapmak ve bu grubu $A_n$, $B_n$, $C_n$ ve $D_n$ tipleri için betimlemek;
- elemanları basit yansımaların çarpımı olarak yazmak ve bir elemanın uzunluğunu kökleri sayarak bulmak;
- uzunluğu en küçük olmayan bir kelimeyi kısaltmak;
- Weyl grubunun odalar üzerinde serbest ve geçişli etki ettiğini ispatlamak;
- bir yörüngenin kapalı temel odadaki noktasını ve bu noktanın sabitleyenini bulmak;
- en uzun elemanı bulmak ve $-1$ olup olmadığına karar vermek;
- Weyl grubunun bir sunumunu yazmak ve bunun bir sunum olduğunu ispatlamak;
- Weyl grubunun mertebesini ve Coxeter sayısını, $F_4$, $E_6$, $E_7$ ve $E_8$ için de, hesaplamak.

## Ön koşullar

Bölüm 7'den [[root-system|kök sistemi]] aksiyomları, tabanlar, [[weyl-chamber|Weyl odaları]] ve @prop:rsys-add-simple gerekir. A3'ten [[dihedral-group|dihedral gruplar]] ve permütasyonlar (Bölüm 1 ve 4) ile yörünge-sabitleyen teoremiyle birlikte [[group-action|grup etkileri]] (Bölüm 6) gerekir. İşaretli permütasyonlar (Bölüm 7) ve [[group-presentation|sunumlar]] (Bölüm 11) da gerekir. İspatlarda hiçbir Lie cebiri geçmez.

## Gösterim kuralları

$\Phi$, $E \neq 0$ Öklid uzayında bir kök sistemidir. Pozitif kökleri $\Phi^+$ olan bir $\Delta = \{\alpha_1, \dots, \alpha_\ell\}$ tabanını sabitleriz. $\ell$ harfi ranktır ve $N = \lvert\Phi^+\rvert$'dır. Temel oda $C = C(\Delta)$'dır. Bölüm 7'deki gibi $\langle v, \alpha\rangle = 2(v, \alpha)/(\alpha, \alpha)$, $v$'ye göre doğrusaldır ve $\alpha_1$, $G_2$'nin kısa basit köküdür.

Dönüşümler soldan etki eder. Demek ki bir $s_1s_2$ çarpımında önce $s_2$ yansıması etki eder ve $s_1s_2v = s_1(s_2v)$'dir. Permütasyonları da aynı biçimde çarparız. Birim dönüşüm $e$'dir ve $-1$, $v \mapsto -v$ dönüşümüdür.
