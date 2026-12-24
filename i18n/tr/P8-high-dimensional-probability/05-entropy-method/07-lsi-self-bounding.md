---
title: Kendini sınırlayan fonksiyonlar
source: content/P8-high-dimensional-probability/05-entropy-method/07-lsi-self-bounding.md
source_hash: "2cab19ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En uzun artan zincir için @thm:lsi-bounded-differences, $c_i = 1$ ile $\sqrt n$ mertebesinde bir pencere verir. Ama @eq:lsi-chain gereğince standart sapma en çok $\sqrt{\mathbb{E}L_n}$ olur ve bu çok daha küçüktür.

::: theorem thm:lsi-modified (Değiştirilmiş logaritmik Sobolev eşitsizliği) {lean="none: rests on thm:lsi-tensorization"}
$Z = f(X)$ olsun ve her $i$ için $Z_i$, $j \ne i$ olan $X_j$ koordinatlarının gerçek değerli ölçülebilir bir fonksiyonu olsun. $\phi(u) = e^u - 1 - u$ koyalım. $\lambda \in \mathbb{R}$ ve $\mathbb{E} e^{\lambda Z} < \infty$ ise şu geçerlidir:
$$ \operatorname{Ent}(e^{\lambda Z}) \le \sum_{i=1}^n \mathbb{E}\big[ e^{\lambda Z} \phi\big( -\lambda (Z - Z_i) \big) \big] . $$ {#eq:lsi-modified}
:::

Fikir, @eq:lsi-leave-out eşitsizliğindeki fikirdir: varyans, $(Y - u)^2$ ifadesinin en küçük ortalamasıdır; entropi de benzer bir ifadenin en küçük ortalamasıdır.

::: proof
$Y \ge 0$ değişkeninin ortalaması $m > 0$ olsun ve $u > 0$ olsun. O zaman şu geçerlidir:
$$ \mathbb{E}\Big[ Y \log \frac Yu - Y + u \Big] = \operatorname{Ent}(Y) + m \log \frac mu - m + u \ge \operatorname{Ent}(Y) , $$ {#eq:lsi-entropy-least}
çünkü $\log \frac um \le \frac um - 1$. Bunu $X_i$ üzerinden alınan ortalama için, $Y = e^{\lambda Z}$ ve $u = e^{\lambda Z_i}$ ile kullanın. Soldaki değişken şuna dönüşür:
$$ e^{\lambda Z} \lambda (Z - Z_i) - e^{\lambda Z} + e^{\lambda Z_i} = e^{\lambda Z} \phi\big( -\lambda(Z - Z_i) \big) . $$
Ortalamaları alın ve @thm:lsi-tensorization ile toplayın.
:::

::: definition def:lsi-self-bounding (Kendini sınırlayan fonksiyon)
$S_1 \times \cdots \times S_n$ üzerinde ölçülebilir bir $f \ge 0$ fonksiyonu verilsin. $f_i$, $x_i$'ye bağlı olmamak üzere, aşağıdaki koşulları bütün $x$ için sağlayan ölçülebilir $f_i$ fonksiyonları var olsun:
$$ 0 \le f(x) - f_i(x) \le 1 \quad (i = 1, \ldots, n) , \qquad \sum_{i=1}^n \big( f(x) - f_i(x) \big) \le f(x) . $$ {#eq:lsi-self-bounding}
Bu durumda $f$'ye **kendini sınırlayan fonksiyon** (self-bounding function) denir.
:::

$x$ ve $y$ bir koordinatta farklıysa $f(x) \le f_i(x) + 1 = f_i(y) + 1 \le f(y) + 1$ olur. Demek ki kendini sınırlayan bir fonksiyon sınırlıdır. @eq:lsi-chain gereğince $L_n$ uzunluğu böyle bir fonksiyondur. Bir başkası, $x_1, \ldots, x_n$ arasındaki farklı değerlerin sayısıdır. $x_i$'yi dışarıda bırakırsak, $x_i$ yalnızca bir kez geçiyorsa bu sayı $1$ azalır, aksi hâlde değişmez.

::: theorem thm:lsi-self-bounding (Kendini sınırlayan bir fonksiyonun kuyrukları) {lean="none: rests on thm:lsi-modified"}
$f$ kendini sınırlayan bir fonksiyon, $Z = f(X)$ ve $m = \mathbb{E}Z > 0$ olsun. O zaman bütün $\lambda \in \mathbb{R}$ için şu geçerlidir:
$$ \log \mathbb{E} e^{\lambda(Z - m)} \le m \big( e^\lambda - 1 - \lambda \big) . $$ {#eq:lsi-poisson-mgf}
$h(u) = (1 + u) \log(1 + u) - u$, $u \ge -1$, ile şunlar geçerlidir:
$$ \mathbb{P}(Z \ge m + t) \le e^{-m h(t/m)} \quad (t \ge 0) , \qquad \mathbb{P}(Z \le m - t) \le e^{-m h(-t/m)} \le e^{-t^2/(2m)} \quad (0 \le t \le m) . $$ {#eq:lsi-self-bounding-tails}
:::

@eq:lsi-poisson-mgf eşitsizliğinin sağ tarafı, ortalaması $m$ olan bir Poisson değişkeni için aynı ortalamanın logaritmasıdır.

::: proof
$\phi$ fonksiyonu dışbükeydir ve $\phi(0) = 0$ olur, bu yüzden $\phi(-\lambda u) \le u \, \phi(-\lambda)$ eşitsizliği $0 \le u \le 1$ için geçerlidir. $Z_i = f_i(X)$ ile, @thm:lsi-modified ve @eq:lsi-self-bounding koşullarının ikinci kısmı şunu verir:
$$ \operatorname{Ent}(e^{\lambda Z}) \le \phi(-\lambda) \, \mathbb{E}\Big[ e^{\lambda Z} \sum_{i=1}^n (Z - Z_i) \Big] \le \phi(-\lambda) \, \mathbb{E}[Z e^{\lambda Z}] . $$
$G(\lambda) = \log \mathbb{E} e^{\lambda Z}$ olsun. @eq:lsi-herbst-identity gereğince, $\mathbb{E} e^{\lambda Z}$ ile bölmek $\lambda G' - G \le \phi(-\lambda) G'$ verir. $\lambda - \phi(-\lambda) = 1 - e^{-\lambda}$ olduğundan bu şudur:
$$ (1 - e^{-\lambda}) G'(\lambda) \le G(\lambda) . $$ {#eq:lsi-self-bounding-ode}
Poisson dağılımı için $G(\lambda) = m(e^\lambda - 1)$ olur ve eşitlik geçerlidir. Bu yüzden bu fonksiyonla karşılaştırırız. $\lambda \ne 0$ için şu geçerlidir:
$$ \frac{d}{d\lambda} \, \frac{G(\lambda)}{e^\lambda - 1} = \frac{e^\lambda \big( (1 - e^{-\lambda}) G'(\lambda) - G(\lambda) \big)}{(e^\lambda - 1)^2} \le 0 . $$
Bu oran $G'(0) = m$ değerine $\lambda \to 0$ için yakınsar. Demek ki oran $\lambda > 0$ için en çok $m$, $\lambda < 0$ için en az $m$ olur; ikinci durumda $e^\lambda - 1$ paydası negatiftir. Her iki durumda $G(\lambda) \le m(e^\lambda - 1)$ olur ve bu, @eq:lsi-poisson-mgf eşitsizliğidir.

Şimdi Chernoff sınırını kullanın. Üst kuyruk için $\lambda = \log(1 + \frac tm)$ alın. Alt kuyruk ve $t < m$ için $\lambda = \log(1 - \frac tm)$ alın, $t = m$ için ise $\lambda \to -\infty$ limitine geçin. Üsler $-m h(\pm \frac tm)$ olur. Logaritmanın kuvvet serisinden $h(-u) = \sum_{k \ge 2} \frac{u^k}{k(k-1)} \ge \frac{u^2}2$ eşitsizliği $0 \le u \le 1$ için elde edilir.
:::

@eq:sgv-h-lower gereğince üst kuyruk en çok $\exp\big( -\frac{t^2}{2m + 2t/3} \big)$ olur.

::: example ex:lsi-chain-tails (Yeniden en uzun artan zincir)
$n = 10^4$ için, örneklemlerin ortalaması olan $m = 192.3$ değerini alın. @eq:lsi-self-bounding-tails içindeki sınırlar $m - 36.4$ ve $m + 38.9$ noktalarında $0.025$ olur. Dışbükey uzaklık, ortancanın $58.1$ altından $67.5$ üstüne uzanan bir pencere vermişti (@sec:tcd-limits). $n^{1/4}$ mertebesi aynıdır, gerçek mertebe ise $n^{1/6}$ olur (@thm:tcd-bdj). @fig:lsi-self-bounding, $n = 1000$ durumunu gösterir.
:::

::: figure fig:lsi-self-bounding {fig=p8-lsi-self-bounding width=0.9 panels=1}
$n = 1000$ nokta için $L_n$ uzunluğunun kuyrukları, logaritmik ölçekte. Düz çizgi: $20\,000$ örneklem içinde $L_n \le x$ olanların (ortalamanın solunda) ve $L_n \ge x$ olanların (ortalamanın sağında) oranları. Kesikli çizgi: örneklemlerin ortalaması olan $58.2$ ile @eq:lsi-self-bounding-tails sınırları.
:::

Entropi yöntemi toplamların supremumlarını da ele alır. Sıradaki teoremi ispatsız ifade ediyoruz.

::: theorem thm:lsi-bousquet (Bousquet eşitsizliği) {lean="none: not in Mathlib; the statement is quoted"}
$X_1, \ldots, X_n$ bağımsız ve aynı dağılımlı olsun; $\mathcal{F} \ne \emptyset$ da $\mathbb{E}f(X_1) = 0$ ve $f \le 1$ koşullarını sağlayan ölçülebilir fonksiyonların sayılabilir bir kümesi olsun. $\sigma^2 < \infty$ sayısı, her $f \in \mathcal{F}$ için en az $f(X_1)$ değişkeninin varyansı kadar olsun. $Z = \sup_{f \in \mathcal{F}} \sum_{i=1}^n f(X_i)$ ve $v = n\sigma^2 + 2\mathbb{E}Z$ koyalım, burada $v > 0$ olsun. O zaman $t \ge 0$ için şu geçerlidir:
$$ \mathbb{P}(Z \ge \mathbb{E}Z + t) \le e^{-v h(t/v)} . $$ {#eq:lsi-bousquet}
:::

Bu, [@bousquet2002] çalışmasının ana teoremidir. [@boucheron2013, Bölüm 12] içindeki ispat entropi yöntemini kullanır. Bir tek $f$ fonksiyonu için $\mathbb{E}Z = 0$ olur ve teorem Bennett eşitsizliğidir.

::: check chk:lsi-self-bounding
1. Değerleri $[0, 1]$ içinde olan bağımsız değişkenlerin toplamının kendini sınırlayan bir fonksiyon olduğunu gösterin. Hangi kuyruk sınırını elde edersiniz?
2. $[0, 1]$ içindeki $n$ sayının en büyüğü kendini sınırlayan bir fonksiyon mudur?
:::
