---
title: "Özet"
source: content/D5-coding-theory/11-assmus-mattson/summary.md
source_hash: "e2d9de31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $t$-$(v, k, \lambda)$ tasarımı, $v$ noktanın $k$ elemanlı alt kümelerinden oluşan ve $t$ elemanlı her alt kümenin $\lambda \ge 1$ blokta bulunduğu bir kümedir. O zaman $s \le t$ olan $s$ elemanlı her alt küme $\lambda_s = \lambda \binom{v-s}{t-s} / \binom{k-s}{t-s}$ blokta bulunur.
- Fisher eşitsizliği: $2 \le k < v$ olan bir $2$-$(v, k, \lambda)$ tasarımının en az $v$ bloğu vardır.
- Bir kodun simetrilerinden oluşan bir grup, konumların $t$ elemanlı her alt kümesini başka her birinin üzerine gönderebiliyorsa, her $w \ge t$ ağırlığının kelimelerinin destekleri bir $t$-tasarımı oluşturur.
- Assmus-Mattson teoremi: $1 \le t < d$ olsun ve $C^{\perp}$'in sıfırdan farklı ve en çok $n - t$ olan en çok $d - t$ farklı ağırlığı olsun. O zaman $q = 2$ için $C$'nin sıfırdan farklı her ağırlığının destekleri bir $t$-tasarımı oluşturur. $q > 2$ için bu, $v_0$'a kadar olan ağırlıklar için geçerlidir.
- $\mathcal{G}_{24}$, 759 bloklu $S(5, 8, 24)$'ü; $\mathcal{G}_{23}$, 253 bloklu $S(4, 7, 23)$'ü; $\mathcal{G}_{12}$, 132 bloklu $S(5, 6, 12)$'yi; $\mathcal{G}_{11}$, 66 bloklu $S(4, 5, 11)$'i verir.
- Bölünebilme koşulları sağlandığı hâlde mertebesi 10 olan bir projektif düzlem yoktur. İspat bir kod ve uzun bir hesap kullanır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{supp}(c)$ | $c$ kod kelimesinin desteği | @sec:asm-opening |
| $t\text{-}(v, k, \lambda)$ | bir tasarımın parametreleri | @sec:asm-designs |
| $\lambda_s$ | verilen $s$ noktadan geçen blokların sayısı | @sec:asm-designs |
| $S(t, k, v)$ | bir Steiner sistemi | @sec:asm-designs |
| $C^T$, $D_T$ | $T$ üzerinde delinmiş $C$ kodu ve duali | @sec:asm-theorem |
| $v_0$ | destekleri aynı olan kelimelerin birbirinin katı olmasını sağlayan en büyük ağırlık | @sec:asm-theorem |
