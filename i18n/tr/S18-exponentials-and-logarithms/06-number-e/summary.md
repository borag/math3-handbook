---
title: Özet
source: content/S18-exponentials-and-logarithms/06-number-e/summary.md
source_hash: "5e7ffa4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Yıllık $\%100$ faizle yatırılan 1 lira, faiz yılda $n$ kez eklenirse bir yılda $a_n = \left(1 + \frac1n\right)^n$ lira olur. Tutarlar $n$ ile artar ama yavaş artar: $n = 1, 2, 4, 12$ için 2, 2.25, 2.441, 2.613.
2. Bernoulli'nin kesin eşitsizliği, yani $r \ge -1$, $r \ne 0$ ve $n \ge 2$ için $(1 + r)^n > 1 + nr$, $(a_n)$ dizisinin arttığını ve $b_n = \left(1 + \frac1n\right)^{n+1}$ dizisinin azaldığını ispatlar.
3. Her $a_m$ her $b_n$'den küçüktür. Böylece $2 \le a_n < 3$ olur ve $[a_n, b_n]$ aralıkları iç içedir. Uzunlukları $b_n - a_n < \frac3n$'dir.
4. $e = 2.718\,281\,828\,4\dots$ sayısı, bütün $[a_n, b_n]$ aralıklarında bulunan tek sayıdır. Rasyonel sayı değildir.
5. Yıllık $r$ oranında $\left(1 + \frac{r}{n}\right)^n$ tutarları $e^r$ değerine doğru artar. Sürekli bileşik faizle $P$ tutarı $t$ yılda $A = P e^{rt}$ olur ve bir yıldaki efektif büyümesi $e^r - 1$'dir.
6. Doğal üstel fonksiyon $x \mapsto e^x$ fonksiyonudur ve $\exp x$ diye de yazılır. $2 < e < 3$ olduğu için grafiği $y = 2^x$ ile $y = 3^x$ grafiklerinin arasında kalır.
7. $h = \frac1k$ için $1 + h < e^h < \frac{1}{1-h}$ olur. Böylece $y = e^x$ grafiğinin $(0, 1)$ noktasından çıkan kirişlerinin eğimleri 1'e yaklaşır: $y = e^x$ grafiğinin $(0, 1)$ noktasındaki eğimi 1'dir ve orada teğet $y = 1 + x$ doğrusudur.
8. $a_n$ ifadesinin parantezlerini açınca, her biri $\frac{1}{k!}$ değerinden küçük ya da ona eşit olan terimlerin toplamı bulunur. $s_j = 1 + 1 + \frac{1}{2!} + \dots + \frac{1}{j!}$ toplamı $s_j < e \le s_j + \frac{1}{j! \, j}$ eşitsizliğini sağlar, bu yüzden seri az terimle $e$ sayısının birçok ondalık basamağını verir.
