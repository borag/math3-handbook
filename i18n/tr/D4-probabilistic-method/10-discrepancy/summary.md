---
title: "Özet"
source: content/D4-probabilistic-method/10-discrepancy/summary.md
source_hash: "fa608cc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir küme sisteminin diskrepansı, $+1$ ve $-1$ ile yapılan bütün boyamalar üzerinden, mutlak değerce en büyük küme toplamının en küçük değeridir. Rastgele bir boyama, $n$ nokta üzerindeki $m$ küme için $\operatorname{disc}(\mathcal{S}) \le \sqrt{2 n \ln(2m)}$ verir.
- İlk sütunu yalnızca birlerden oluşan, $n$ mertebeli bir Hadamard matrisinin kümelerinin diskrepansı en az $\sqrt{n}/2$'dir. $n \ge 64$ için, $n$ nokta üzerindeki $n$ rastgele kümenin diskrepansı en az $1 - (3/4)^n$ olasılıkla $\sqrt{n}/8$'den büyüktür.
- Küme toplamlarının aynı kutusunda bulunan ve birbirinden uzak olan iki boyama, toplamları küçük olan bir kısmi boyama verir. $m \ge n$ küme için, bütün toplamları $4 \sqrt{n \ln(2m/n)}$'den küçük olan ve en az $n/10$ nokta boyayan bir kısmi boyama vardır.
- Kısmi boyama turları, $m \ge n$ küme için $\operatorname{disc}(\mathcal{S}) < 120 \sqrt{n} + 78 \sqrt{n \ln(m/n)}$ verir. Spencer $n$ küme için $6 \sqrt{n}$'yi ispatladı ve $\sqrt{n}$ mertebesi olabilecek en iyisidir.
- Her nokta en çok $t$ kümedeyse Beck ve Fiala'nın yüzen boyaması $\operatorname{disc}(\mathcal{S}) \le 2t - 1$ verir.
- Doğrusal diskrepans, kalıtsal diskrepansın en çok iki katıdır. $[n]$ içindeki dizilerin diskrepansı en çok $\sqrt{6 n \ln(2n)}$'dir ve gerçek mertebesi $n^{1/4}$'tür.
- Bansal ile Lovett ve Meka, $n$ nokta üzerindeki $n$ küme için $O(\sqrt{n})$'ye ulaşan, polinom zamanlı rastgele algoritmalar buldu.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\chi(S)$ | bir boyama altında, bir $S$ kümesinin noktalarının renklerinin toplamı | @sec:dsc-opening |
| $\operatorname{disc}(\mathcal{S})$ | bir küme sisteminin diskrepansı | @sec:dsc-opening |
| $h(\alpha)$ | ikili entropi fonksiyonu $-\alpha \log_2 \alpha - (1 - \alpha) \log_2 (1 - \alpha)$ | @sec:dsc-partial |
| $\operatorname{herdisc}(\mathcal{S})$ | bir küme sisteminin kalıtsal diskrepansı | @sec:dsc-hereditary |
| $\operatorname{lindisc}(\mathcal{S})$ | bir küme sisteminin doğrusal diskrepansı | @sec:dsc-hereditary |
