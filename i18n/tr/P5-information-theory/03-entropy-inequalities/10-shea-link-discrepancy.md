---
title: D4'te kısmi boyamalar
source: content/P5-information-theory/03-entropy-inequalities/10-shea-link-discrepancy.md
source_hash: "b98a3204"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Entropi ile kısmi boyamalar {#sec:shea-link-partial-coloring link=D4}

D4, $1, \ldots, n$ elemanlarını, birçok kümenin her birinde iki işaretin sayısı neredeyse aynı olacak biçimde $+1$ ve $-1$ ile boyar. Önemli bir adım bir [[partial-coloring|kısmi boyama]] verir: elemanların en az sabit bir oranının bir işareti vardır, ötekilerinki 0'dır. Bu adım, bütün kümelerde toplamları neredeyse aynı olan iki boyama alır ve farklarının yarısı bir kısmi boyamadır. Bu yüzden D4'ün, toplamları aynı küçük kutularda bulunan birçok boyamaya ihtiyacı vardır. D4'teki @prop:dsc-box-count bunları ağırlıklarla ve bir sayımla bulur.

Entropi aynı sayımı verir. $\chi$ düzgün dağılımlı rastgele bir boyama olsun, yani $H(\chi) = n$. $B_j$, $j$ numaralı küme üzerindeki toplamın içinde bulunduğu kutunun numarası ve $B = (B_1, \ldots, B_m)$ olsun. $B$ listesi $\chi$'nin bir fonksiyonudur, bu yüzden $n = H(B) + H(\chi \mid B)$ olur. Alt toplamsallık $H(B) \le H(B_1) + \cdots + H(B_m)$ verir. Sağ taraftaki toplamın bir $c < 1$ için en çok $c n$ olduğunu varsayalım. O zaman $H(\chi \mid B) \ge (1 - c) n$ olur. Bu, $B$'nin $b$ değerleri üzerinden bir ortalamadır. Demek ki bir $b$ değeri için $H(\chi \mid B = b) \ge (1 - c) n$ olur ve @thm:entr-bounds gereğince en az $2^{(1 - c) n}$ boyamanın listesi $b$'dir.

Burada ne kümelerin ne de kutuların bağımsız olması gerekir, çünkü alt toplamsallık bütün değişkenler için geçerlidir. Geriye bir $B_j$ kutu numarasının entropisini sınırlamak kalır. $s$ elemanlı bir kümenin toplamı $\sqrt s$ büyüklüğündedir ve bir kutunun ortası 0'da olmak üzere, $\sqrt s$'den çok daha geniş kutular $H(B_j)$'yi küçük yapar. D4'ün ayrıca bu boyamalardan birçok yerde farklı olan iki tanesine ihtiyacı vardır ve bunu boyamaların sayısının büyüklüğünden ispatlar.
