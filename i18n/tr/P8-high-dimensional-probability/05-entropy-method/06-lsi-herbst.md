---
title: Herbst argümanı
source: content/P8-high-dimensional-probability/05-entropy-method/06-lsi-herbst.md
source_hash: "ad46f58a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F(\lambda) = \mathbb{E} e^{\lambda Z}$, $Z$'nin moment üreten fonksiyonu olsun. $\lambda \ne 0$ için $e^{\lambda Z}$ değişkeninin entropisi yalnızca $F$'yi ve türevini içerir:
$$ \operatorname{Ent}(e^{\lambda Z}) = \lambda F'(\lambda) - F(\lambda) \log F(\lambda) = \lambda^2 F(\lambda) \, \frac{d}{d\lambda} \Big( \frac{\log F(\lambda)}{\lambda} \Big) . $$ {#eq:lsi-herbst-identity}
Demek ki entropi için bir sınır, $\log F$ için bir diferansiyel eşitsizliktir ve onu integralleyebiliriz. Buna **Herbst argümanı** (Herbst argument) denir.

::: lemma lem:lsi-herbst (Entropiden moment üreten fonksiyona) {lean="none: planned"}
$v \ge 0$ olsun, $F(\lambda) = \mathbb{E} e^{\lambda Z}$ bütün $\lambda \in \mathbb{R}$ için sonlu olsun ve şu sağlansın:
$$ \operatorname{Ent}(e^{\lambda Z}) \le \frac{\lambda^2 v}{2} \, \mathbb{E} e^{\lambda Z} \qquad \text{bütün şu değerler için: } \lambda > 0 . $$ {#eq:lsi-herbst-hypothesis}
O zaman $\mathbb{E} e^{\lambda(Z - \mathbb{E}Z)} \le e^{\lambda^2 v/2}$ eşitsizliği $\lambda \ge 0$ için geçerlidir. $v > 0$ ise $\mathbb{P}(Z - \mathbb{E}Z \ge t) \le e^{-t^2/(2v)}$ eşitsizliği $t \ge 0$ için geçerlidir.
:::

::: proof
Yoğunluğu $e^{\lambda Z} / F(\lambda)$ olan dağılım için $Z$'nin moment üreten fonksiyonu $s \mapsto F(\lambda + s)/F(\lambda)$ fonksiyonudur. @thm:mgf-moments gereğince bu fonksiyonun $s = 0$ noktasındaki türevleri $F'(\lambda) = \mathbb{E}[Z e^{\lambda Z}]$ ve $F''(\lambda) = \mathbb{E}[Z^2 e^{\lambda Z}]$ eşitliklerini verir. Demek ki @eq:lsi-herbst-identity doğrudur ve varsayım, $K(\lambda) = \frac1\lambda \log F(\lambda)$ fonksiyonunun $K'(\lambda) \le \frac v2$ eşitsizliğini $\lambda > 0$ için sağladığını söyler. $\lambda \to 0$ iken $K(\lambda)$, $\log F$'nin $0$ noktasındaki türevine yakınsar; bu türev $\mathbb{E}Z$'dir. Bu nedenle $K(\lambda) \le \mathbb{E}Z + \frac{v\lambda}{2}$ olur ve bu, moment üreten fonksiyon için istenen sınırdır. @thm:chernoff-bound gereğince olasılık en çok $e^{\lambda^2v/2 - \lambda t}$ olur. $\lambda = t/v$ alın.
:::

@fig:lsi-herbst, Gauss uzayındaki üç fonksiyon için $K(\lambda)$'yı gösterir; burada $Z$'nin yerinde $Z - \mathbb{E}Z$ vardır.

::: figure fig:lsi-herbst {fig=p8-lsi-herbst width=0.8 panels=1}
Bir Gauss vektörünün üç $1$-Lipschitz fonksiyonu $Z$ için $K(\lambda) = \frac1\lambda \log \mathbb{E} e^{\lambda(Z - \mathbb{E}Z)}$ fonksiyonu. Kesikli çizgi: bir koordinat; bu, $\frac\lambda2$ sınırını kesin olarak verir. Düz çizgi: bir koordinatın mutlak değeri. Noktalı çizgi: $10$ koordinatın en büyüğü.
:::

::: theorem thm:lsi-herbst (En iyi sabitle Gauss yoğunlaşması) {lean="none: rests on thm:lsi-gauss"}
$f : \mathbb{R}^n \to \mathbb{R}$, $L > 0$ olmak üzere $L$-Lipschitz olsun. O zaman $\mathbb{E} e^{\lambda(f(g) - \mathbb{E}f(g))} \le e^{\lambda^2L^2/2}$ eşitsizliği bütün $\lambda \in \mathbb{R}$ için geçerlidir ve $t \ge 0$ için şu sağlanır:
$$ \mathbb{P}\big( f(g) - \mathbb{E} f(g) \ge t \big) \le e^{-t^2/(2L^2)} . $$ {#eq:lsi-herbst}
Aynı sınır $\mathbb{P}(f(g) - \mathbb{E}f(g) \le -t)$ için de geçerlidir.
:::

::: proof
Önce $f$ ayrıca sürekli türevlenebilir olsun; o zaman $\lvert \nabla f \rvert \le L$ olur. $\lvert f(x) \rvert \le \lvert f(0) \rvert + L \lvert x_1 \rvert + \cdots + L \lvert x_n \rvert$ olduğundan $\mathbb{E} e^{\lambda f(g)}$ bütün $\lambda$ için sonludur ve $e^{\lambda f(g)/2}$ karesi integrallenebilirdir. @thm:lsi-gauss teoremini $e^{\lambda f/2}$ fonksiyonu için kullanın. Bu fonksiyonun gradyanı $\frac\lambda2 e^{\lambda f/2} \nabla f$'dir ve böylece şu elde edilir:
$$ \operatorname{Ent}\big( e^{\lambda f(g)} \big) \le 2 \cdot \frac{\lambda^2}{4} \, \mathbb{E}\big[ \lvert \nabla f(g) \rvert^2 e^{\lambda f(g)} \big] \le \frac{\lambda^2 L^2}{2} \, \mathbb{E} e^{\lambda f(g)} . $$
@lem:lsi-herbst, $v = L^2$ ile, her iki sınırı da $\lambda \ge 0$ için verir. $-f$ fonksiyonu öbür işareti verir.

Genel bir $f$ için @lem:cms-smoothing içindeki pürüzsüz $f_\delta$ fonksiyonlarını alın. Bunlar $L$-Lipschitz'dir ve her yerde $\lvert f_\delta - f \rvert \le \delta L \sqrt n$ olur. Demek ki $f_\delta(g)$'nin moment üreten fonksiyonu için olan sınır, $\delta \to 0$ iken $f(g)$ için olanı verir. Kuyruk sınırı @lem:lsi-herbst içindeki gibi elde edilir.
:::

@thm:cms-gauss içindeki üs $\frac{2}{\pi^2} t^2/L^2$ idi ve $\frac{2}{\pi^2} = 0.203$. $\frac12$ sabiti en iyisidir. $f(x) = x_1$ için moment üreten fonksiyonun sınırı bir eşitliktir. Standart normal bir $g_1$'in kuyrukları, bir $a > \frac12$ ile en çok $e^{-at^2}$ olsaydı, $\mathbb{E} e^{g_1^2/2}$ sonlu olurdu; ama sonsuzdur.

## Sınırlı farklar

Kullandığımız yöntemin üç parçası vardır: tek bir koordinat üzerinden entropi için bir eşitsizlik, @thm:lsi-tensorization ve Herbst argümanı. Bu yönteme **entropi yöntemi** (entropy method) denir. Yöntem, türevi olmayan değişkenler için de işe yarar.

::: theorem thm:lsi-bounded-differences (Sınırlı farklar eşitsizliği) {lean="none: rests on thm:lsi-tensorization"}
$f$ ölçülebilir olsun ve yalnızca $i$ koordinatında farklı olan bütün $x$, $y$ için $\lvert f(x) - f(y) \rvert \le c_i$ olsun; burada $\sum c_i^2 > 0$. O zaman $t \ge 0$ için şu sağlanır:
$$ \mathbb{P}\big( f(X) - \mathbb{E} f(X) \ge t \big) \le \exp\Big( - \frac{2t^2}{\sum_{i=1}^n c_i^2} \Big) . $$ {#eq:lsi-bounded-differences}
:::

::: proof
$U$, değerleri uzunluğu $\ell$ olan bir aralıkta bulunan bir rastgele değişken olsun ve $\psi(\lambda) = \log \mathbb{E} e^{\lambda U}$ olsun. @eq:lsi-herbst-identity gereğince şu sağlanır:
$$ \frac{\operatorname{Ent}(e^{\lambda U})}{\mathbb{E} e^{\lambda U}} = \lambda \psi'(\lambda) - \psi(\lambda) = \int_0^\lambda s \, \psi''(s) \, ds . $$
@lem:lsi-herbst ispatındaki $F'$ ve $F''$ formülleri gereğince $\psi''(s)$, yoğunluğu $e^{sU} / \mathbb{E}e^{sU}$ olan dağılım için $U$'nun varyansıdır. Bu varyans en çok $\ell^2/4$ olur, çünkü $U$'nun aralığın orta noktasına uzaklığı en çok $\ell/2$'dir. Demek ki oran, $\lambda > 0$ için en çok $\lambda^2 \ell^2 / 8$ olur.

$f$ fonksiyonu sınırlıdır, çünkü $\lvert f(x) - f(y) \rvert \le \sum c_i$. $Z = f(X)$ olsun. $X_j$, $j \ne i$, değişkenlerini sabit tutunca $Z$'nin değerleri uzunluğu $c_i$ olan bir aralıkta bulunur. Demek ki $\operatorname{Ent}^{(i)}(e^{\lambda Z}) \le \frac18 \lambda^2 c_i^2 \, \mathbb{E}^{(i)} e^{\lambda Z}$ olur. Beklenen değerleri alın ve $i$ üzerinden toplayın. @thm:lsi-tensorization gereğince @lem:lsi-herbst içindeki varsayım $v = \frac14 \sum c_i^2$ ile sağlanır.
:::

@prop:mart-azuma bunu üste $\frac{t^2}{2 \sum c_i^2}$ ile vermişti; bu, buradakinin dörtte biridir. $n$ rastgele işaretin toplamı için $c_i = 2$ ve üs $\frac{t^2}{2n}$ olur. $t = s \sqrt n$ için bu, $\frac{s^2}{2}$'dir, yani normal dağılımın üssüdür. Merkezî limit teoremi gereğince bütün $n$ için geçerli olan daha büyük bir sabit mümkün değildir.

::: check chk:lsi-herbst
1. @thm:lsi-herbst, $n$ standart normal değişkenin en büyüğü için ne verir? Hangi $t$ değerleri için bir kuyruğun sınırı $0.01$'in altındadır?
2. @lem:lsi-herbst içinde, sonlu bir $F$ olmadan @eq:lsi-herbst-hypothesis eşitsizliğini bilmek neden yeterli değildir?
:::
