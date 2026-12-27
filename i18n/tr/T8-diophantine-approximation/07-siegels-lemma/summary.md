---
title: Özet
source: content/T8-diophantine-approximation/07-siegels-lemma/summary.md
source_hash: "88af79f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Derecesi $n$ olan cebirsel bir $\alpha$ için Liouville, Thue, Siegel, Dyson ve Roth üsleri sırasıyla $n$, $\frac n2 + 1$, $\min_s(\frac n{s+1} + s)$, $\sqrt{2n}$ ve $2$'dir (@prop:dsie-liouville, @thm:dsie-thue, @thm:dsie-dyson).
- $Ax = 0$ denkleminin tam sayı çözümleri, eş hacmi $\sqrt{\det(AA^{\mathsf T})}/D$ olan bir kafes oluşturur (@prop:dsie-kernel-lattice). Uzunluklarının çarpımı bu eş hacmin en çok $c(N)$ katı olan $N - M$ bağımsız çözüm vardır (@thm:dsie-siegel). Bombieri ve Vaaler $c(N)$ yerine $1$ koyar (@thm:dsie-bombieri-vaaler).
- İndeks, $x$ ve $y$ değişkenlerindeki mertebeleri farklı ağırlıklarla sayar. Çarpımlar için toplamsaldır (@prop:dsie-index-rules).
- Thue'nun $P_0(x) - yP_1(x)$ polinomunun derecesi yaklaşık $\frac n2m$, katsayıları en çok $c^m$'dir ve $P(x, \alpha)$ polinomunun $\alpha$ noktasında $m$ mertebeli bir sıfırı vardır (@prop:dsie-thue-polynomial).
- $P_0P_1' - P_0'P_1$ determinantı sıfır değildir, bu yüzden Gauss lemması gereğince $P$'nin düşük mertebeli bir türevi iki kesirde sıfır değildir (@lem:dsie-nonvanishing).
- Büyük bir çözüm, kendisinden çok daha büyük olanları dışlar (@prop:dsie-two-solutions). Bu yüzden çözümlerin sayısının etkin bir sınırı vardır, ama ispat çözümlerin büyüklüğü için hiçbir etkin sınır vermez (@cor:dsie-count, @lem:dsie-gap).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H(P)$ | tam sayı katsayılı bir $P$ polinomunun katsayılarının mutlak değerlerinin en büyüğü | @sec:dsie-opening |
| $c(\alpha)$ | bir $\alpha$ cebirsel sayısı için Liouville sınırındaki sabit | @sec:dsie-opening |
| $\lvert x\rvert_2$ | bir $x$ vektörünün Öklid uzunluğu | @sec:dsie-siegel |
| $c(N)$ | ardışık minimumlarla verilen Siegel lemmasındaki sabit | @sec:dsie-siegel |
| $V_r$ | $\mathbb{R}^r$ içindeki birim yuvarın hacmi | @sec:dsie-siegel |
| $d_K$ | $K$ sayı cisminin diskriminantı | @sec:dsie-siegel |
| $\partial_{ij}P$ | bir $P$ polinomunun $(i, j)$ mertebeli bölünmüş türevi | @sec:dsie-index |
| $i_{(d;\beta)}(P)$ | bir $P$ polinomunun $\beta$ noktasında $1/d_1$ ve $1/d_2$ ağırlıklarıyla indeksi | @sec:dsie-index |
| $\operatorname{ind}P$ | değişkenlerin verilen ağırlıkları için bir $P$ polinomunun bir noktadaki indeksi | @sec:dsie-index |
| $W$ | $P_0P_1' - P_0'P_1$ determinantı | @sec:dsie-wronskian |
| $V_m(t)$ | $[0, 1]^m$ kümesinin, koordinatlar toplamının en çok $t$ olduğu parçasının hacmi | @sec:dsie-more |
