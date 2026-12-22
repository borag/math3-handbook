---
title: "Altıgenin simetrileri"
source: content/A9-lie-algebras/08-weyl-group/01-wgrp-opening.md
source_hash: "3c66f209"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemin, basit kökleri birbirine ortogonal olmayan üç kök sistemiyle başlar ve yansımalarını çarparız.

## Üç ayna

$A_2$, $v_1 + v_2 + v_3 = 0$ düzlemindeki $\varepsilon_i - \varepsilon_j$ vektörlerinden oluşsun. Taban $\alpha_1 = \varepsilon_1 - \varepsilon_2$ ve $\alpha_2 = \varepsilon_2 - \varepsilon_3$'tür. $\alpha = \varepsilon_i - \varepsilon_j$ için $(\alpha, \alpha) = 2$'dir, dolayısıyla
$$ s_\alpha(v) = v - (v_i - v_j)(\varepsilon_i - \varepsilon_j) . $$ {#eq:wgrp-swap}
Bu, $v_i$ ve $v_j$ koordinatlarının yerlerini değiştirir. Demek ki üç yansıma, koordinatların üç transpozisyonudur ve bunların çarpımları koordinatların permütasyonlarıdır. $3! = 6$ permütasyonun her biri transpozisyonların bir çarpımıdır. Demek ki $A_2$'nin yansımaları mertebesi $6$ olan bir grup üretir ve bu, $S_3$ simetrik grubudur.

Bir $w$ permütasyonunun etkisi $w\varepsilon_i = \varepsilon_{w(i)}$ olsun. Tablo, $s_1 = s_{\alpha_1}$ ve $s_2 = s_{\alpha_2}$ ile altı dönüşümü listeler.

| Çarpım | Permütasyon | Düzlemin dönüşümü |
| --- | --- | --- |
| $e$ | $e$ | birim dönüşüm |
| $s_1$ | $(1\ 2)$ | yansıma |
| $s_2$ | $(2\ 3)$ | yansıma |
| $s_1s_2$ | $(1\ 2\ 3)$ | $120^\circ$ açılı dönme |
| $s_2s_1$ | $(1\ 3\ 2)$ | $240^\circ$ açılı dönme |
| $s_1s_2s_1 = s_2s_1s_2$ | $(1\ 3)$ | yansıma |

İki yansıma yeter: üçüncüsü $s_1s_2s_1$'dir. Altı dönüşüm, @fig:wgrp-opening içindeki altıgenin köşelerini permüte eder. Ama altıgenin bütün simetrileri bunlar değildir; altıgenin $12$ simetrisi vardır. $60^\circ$ açılı dönme grupta değildir, $-1$ de değildir.

## Kare ve $G_2$

$B_2$'nin yansımaları, köşeleri $\pm\varepsilon_1 \pm \varepsilon_2$ olan kareyi kendisine götürür. Bir karenin simetri grubu, @def:grp-dihedral tanımındaki $8$ elemanlı dihedral gruptur: dört dönme ve dört yansıma (@thm:grp-dihedral-elements). $B_2$'nin aynaları, $0$'dan geçen ve yönleri $0^\circ$, $45^\circ$, $90^\circ$ ve $135^\circ$ olan dört doğrudur, dolayısıyla karenin dört yansımasının hepsi köklere aittir. Aralarındaki açı $45^\circ$ olan doğrulara göre iki yansımanın çarpımı $90^\circ$ açılı bir dönmedir. Demek ki $B_2$'nin yansımaları, mertebesi $8$ olan grubun tamamını üretir.

$G_2$'de aynalar, $30^\circ$'nin katlarındaki altı doğrudur. Altı kısa kök düzgün bir altıgenin köşeleridir ve bu altıgenin altı yansımasının hepsi köklere aittir. Komşu iki yansımanın çarpımı $60^\circ$ açılı bir dönmedir. Demek ki mertebesi $12$ olan dihedral grubu, yani altıgenin tam simetri grubunu elde ederiz.

$A_2$ için grup, köşeleri aynaların üzerinde olan bir düzgün üçgenin simetri grubudur. Sonraki tablo üç durumu karşılaştırır.

| Kök sistemi | Ayna sayısı | Komşu aynalar arasındaki açı | Grubun mertebesi | Oda sayısı |
| --- | --- | --- | --- | --- |
| $A_2$ | $3$ | $60^\circ$ | $6$ | $6$ |
| $B_2$ | $4$ | $45^\circ$ | $8$ | $8$ |
| $G_2$ | $6$ | $30^\circ$ | $12$ | $12$ |

Son iki sütun aynıdır. Bundan üç soru doğar.

- Rankı herhangi bir sayı olan bir kök sisteminde yansımaların grubu nedir ve ne kadar büyüktür?
- Neden oda sayısı kadar elemanı vardır?
- Her resimde iki yansıma grubu üretir. Genel olarak kaç yansıma gerekir ve aralarında hangi bağıntılar geçerlidir?

::: check chk:wgrp-opening
1. Önce sağdaki çarpanın etki ettiği kuralıyla $s_1s_2$ ve $s_2s_1$'i permütasyon olarak hesaplayın. Tabloyla karşılaştırın.
2. Üç gruptan hangileri $-1$'i içerir?
3. Altıgenin, $A_2$'nin grubunda olmayan altı simetrisini söyleyin.
:::
