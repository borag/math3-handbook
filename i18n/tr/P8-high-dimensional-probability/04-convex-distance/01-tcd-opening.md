---
title: Yoğunlaşmayan Lipschitz fonksiyonları da vardır
source: content/P8-high-dimensional-probability/04-convex-distance/01-tcd-opening.md
source_hash: "a744d2cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gauss uzayında her $1$-Lipschitz fonksiyonunun dalgalanmaları her boyutta sınırlıdır (@thm:cms-gauss). Bu, küpün köşeleri için de doğru mudur?

$n$ çift olmak üzere $X$, $\{0, 1\}^n$ üzerinde düzgün dağılımlı olsun ve $A$, en çok $\frac n2$ tane 1 içeren noktaların kümesi olsun. O hâlde simetri gereğince $\mathbb{P}(A) \ge \frac12$ olur. Bu küpte $\lvert x - y \rvert = \sqrt{d_H(x, y)}$ eşitliği geçerlidir, çünkü farklı olan her koordinat $\lvert x - y \rvert^2$ değerine $1$ ekler. $\frac n2 + k$ tane 1 içeren bir nokta, $A$'nın her noktasından en az $k$ koordinatta, $A$'nın bir noktasından ise $k$ koordinatta farklıdır. Bu yüzden $A$'ya Öklid uzaklığı $\sqrt k$'dir.

$n = 10^4$ ve $k = \sqrt n = 100$ alalım. En az $5100$ tane 1 içeren noktaların $A$'ya uzaklığı en az $10$'dur ve $\mathbb{P}(X \text{ içinde en az } 5100 \text{ tane 1 var}) = 0.023$ olur. Her $n$ için, en az $\frac n2 + \sqrt n$ tane 1 içeren noktaların uzaklığı en az $n^{1/4}$'tür ve bu noktaların olasılığı $1 - \Phi(2) = 0.023$ değerine yakınsar (@thm:clt). $f(x) = d(x, A)$ fonksiyonu $1$-Lipschitz'dir ve ortancası $0$'dır. Dalgalanmaları $n^{1/4}$ mertebesindedir ve sınırlı değildir.

Bu küp üzerindeki hiçbir $1$-Lipschitz $f$ fonksiyonunun dalgalanmaları daha büyük bir mertebede değildir. $D = \{ f \le Mf \}$ olsun. $f(x) \ge Mf + t$ ise bütün $y \in D$ için $\lvert x - y \rvert \ge t$ olur, dolayısıyla $d_H(x, D) \ge t^2$ olur. @eq:cms-cube-sets gereğince, $t^2$ sayısı $\sqrt n$'ye göre büyükse bunun olasılığı düşüktür. Demek ki @eq:cms-cube-sets, genel Lipschitz fonksiyonları için doğru mertebeyi verir.

$A$ kümesinin özelliği nedir? Bu kümede yalnızca köşeler vardır ve köşelerin arasındaki bütün noktalar eksiktir. $K$, $A$'nın $y_j$ noktalarının, $\lambda_j \ge 0$ ve $\sum_j \lambda_j = 1$ olmak üzere, bütün $\sum_j \lambda_j y_j$ ortalamalarının kümesi olsun. Bu, $A$'yı içeren en küçük dışbükey kümedir. $x$ noktasında $m = \frac n2 + k$ tane 1 bulunsun. 1'lerin $k$ tanesini $0$ yapın ve bütün $\binom mk$ seçim üzerinden ortalama alın. Sonuç, $K$'nin bir $z$ noktasıdır ve bu noktada $x$'in her $1$'inin yerinde $1 - \frac km$ değeri vardır. Dolayısıyla şu eşitlik geçerlidir:
$$ \lvert x - z \rvert = \sqrt{m \cdot \frac{k^2}{m^2}} = \frac{k}{\sqrt{n/2 + k}} . $$ {#eq:tcd-hull-distance}
$n = 10^4$ ve $k = 100$ için bu değer $1.40$'tır. Her $n$ ve $k = \sqrt n$ için $\sqrt2$'nin altındadır. @fig:tcd-opening iki uzaklığı karşılaştırır.

::: figure fig:tcd-opening {fig=p8-tcd-opening width=1.0 panels=2}
$n = 10^4$ için $\{0, 1\}^n$ küpü. Solda: 1'lerin sayısının dağılımı; $5100$ ve sonrasına karşılık gelen kısım boyalıdır ve olasılığı $0.023$'tür. Sağda: bu sayıda 1 içeren bir noktanın $A$ kümesine uzaklığı (düz çizgi) ve $A$'yı içeren en küçük dışbükey küme olan $K$'ye uzaklığı (kesikli çizgi). 1'lerin sayısı $5100$ olduğunda (ince çizgi, noktalar) bu uzaklıklar $10$ ve $1.40$'tır.
:::

$x$'in $K$'ye uzaklığı ancak $k \ge t \sqrt{n/2}$ ise en az $t > 0$ olabilir. Bunun olasılığı her boyutta en çok $e^{-t^2}$'dir (@thm:hoeffding). Demek ki küpün bazı noktaları $A$'dan uzak olduğu hâlde, noktaların $\%1$'inden azı $K$ dışbükey kümesine $2.2$'den daha uzaktır. Bu, dışbükey kümelerin ve dışbükey fonksiyonların boyuttan bağımsız bir yoğunlaşmaya sahip olduğunu düşündürür.

::: check chk:tcd-opening
1. $\{0, 1\}^n$ kümesinin bir noktasının $A$ kümesine en büyük Öklid uzaklığı $n = 10^4$ için kaçtır ve aynı noktanın $K$'ye uzaklığı kaçtır?
2. $K$'nin hiçbir noktasının $x$'e, @eq:tcd-hull-distance eşitliğindeki $z$ noktasından daha yakın olmadığını gösterin.
:::
