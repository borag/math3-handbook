---
title: "Özet"
source: content/D5-coding-theory/12-expander-codes/summary.md
source_hash: "7249f828"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $m \times n$ boyutlu bir matrisin Tanner çizgesi, eleman 0'dan farklı olduğunda $i$ konumunu $j$ denetimine bağlar. Kodun oranı en az $1 - m/n$'dir, $(c, d)$-düzenli bir çizge için de en az $1 - c/d$'dir.
- Bir $(c, \gamma, \alpha)$ iki parçalı genişleticide, en çok $\gamma n$ konumdan oluşan, boş olmayan her $S$ kümesinin $\alpha c|S|$'den çok komşusu vardır.
- $\alpha \ge 1/2$ için böyle bir kümenin biricik bir komşusu vardır. Demek ki sıfırdan farklı kod kelimelerinin ağırlığı $\gamma n$'den büyüktür.
- Her konumda $c$ ayrıtı olan rastgele çizgeler, $\alpha < 1 - 1/c$ ise, bir $\gamma > 0$ için yüksek olasılıkla genişleticidir.
- $\alpha \ge 3/4$ için bit çevirme algoritması, en çok $\gamma n/2$ hatadan oluşan her örüntüyü düzeltir. Bir kuyrukla $O(n)$ işlem gerektirir.
- $d$-düzenli bir çizgede $S$ ile $T$ arasındaki ayrıtların sayısının $d|S||T|/N$'den farkı en çok $\lambda \sqrt{|S||T|}$'dir.
- Her köşede bir iç kodu olan, ayrıtlar üzerindeki bir kodun oranı en az $2r_0 - 1$, göreli uzaklığı en az $\delta_0(\delta_0 - \lambda/d)$'dir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $C(G)$ | $G$ Tanner çizgesinin ikili kodu | @sec:expc-opening |
| $c$, $d$ | konumların derecesi ve denetimlerin derecesi ya da onun için bir sınır | @sec:expc-ldpc |
| $G_{1000}$ | 1000 konumlu, 1 tohumuyla elde edilen rastgele $(5, 10)$-düzenli çizge | @sec:expc-ldpc |
| $N(S)$ | $S$'nin en az bir konumuna bağlı olan denetimlerin kümesi | @sec:expc-expanders |
| $\gamma$, $\alpha$ | küçük kümelerin, $n$'nin bir kesri olarak, büyüklüğü ve genişlemesi | @sec:expc-expanders |
| $u$, $v$ | sağlanmayan denetimlerin ve yanlış konumların sayıları | @sec:expc-flipping |
| $\lambda$ | ilki olan $d$ dışındaki özdeğerlerin en büyük mutlak değeri | @sec:expc-spectral |
| $e(S, T)$ | bir ayrıtla bağlı olan $(s, t) \in S \times T$ ikililerinin sayısı | @sec:expc-spectral |
| $r_0$, $\delta_0$ | iç kodun oranı ve göreli uzaklığı | @sec:expc-spectral |
