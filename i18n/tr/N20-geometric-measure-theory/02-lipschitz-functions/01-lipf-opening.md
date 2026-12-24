---
title: Yönlü türevler yeterli değildir
source: content/N20-geometric-measure-theory/02-lipschitz-functions/01-lipf-opening.md
source_hash: "8e2da095"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çok değişkenli bir fonksiyonun, bir noktadan geçen her doğru boyunca türevi olduğunu varsayalım. Fonksiyon o noktada türevlenebilir midir?

::: example ex:lipf-slopes (Doğrusal olmayan eğimler)
$g(x, y) = \frac{x^2 y}{x^2 + y^2}$ ve $g(0, 0) = 0$ olsun. Her gerçek $t$ ve her $v$ vektörü için $g(tv) = t \, g(v)$ olur. Bu yüzden $g$'nin $0$'dan geçen her doğruya kısıtlaması doğrusaldır ve $0$ noktasında $v$ yönündeki türev vardır ve $g(v)$'ye eşittir.

Bu sayılar $v$'ye göre doğrusal değildir. Eğim $(1, 0)$ ve $(0, 1)$ yönlerinde $0$'dır, bu yüzden $0$ noktasındaki bir türev sıfır dönüşümü olmak zorunda kalırdı. Ama $g(1, 1) = \frac12$. Fonksiyon $0$ noktasında türevlenebilir değildir.

$g$, kalkülüs için fazla mı düzensizdir? $0$ dışında kısmi türevleri şunlardır:
$$ \partial_x g = \frac{2xy^3}{(x^2 + y^2)^2} , \qquad \partial_y g = \frac{x^2 (x^2 - y^2)}{(x^2 + y^2)^2} . $$ {#eq:lipf-slopes-gradient}
$2|xy| \le x^2 + y^2$ olduğundan, ikisinin de mutlak değeri $1$'den büyük değildir. Bu yüzden $0$ dışında $|\nabla g| \le \sqrt2$ olur. Ortalama değer teoremi gereğince, $p$'den $q$'ya giden doğru parçası $0$'ı içermiyorsa $|g(p) - g(q)| \le \sqrt2 \, |p - q|$ olur. Diğer ikililer böyle ikililerin limitleridir ve $g$ süreklidir. Bu yüzden sınır bütün $p$ ve $q$ için geçerlidir.
:::

$\sqrt2$ sayısı olanaklı en küçük sabit değildir. @exr:lipf-opening-constant gereğince en küçük sabit $1$'dir. @fig:lipf-opening fonksiyonu ve eğimlerini gösteriyor.

::: definition def:lipf-constant (Lipschitz sabiti)
$A$, uzaklığı $d$ olan bir metrik uzayın alt kümesi olsun. Bir $f \colon A \to \mathbb{R}^N$ dönüşümüne, şu koşulu sağlayan bir $L \ge 0$ sayısı varsa *Lipschitz* denir:
$$ |f(a) - f(b)| \le L \, d(a, b) \qquad \text{her eleman çifti için: } a, b \in A . $$ {#eq:lipf-constant}
Bu durumda $f$'nin $L$ sabitine sahip olduğunu söyleriz. Böyle $L$ sayılarının en küçüğü $\operatorname{Lip}(f)$'dir; bu, $\frac{|f(a) - f(b)|}{d(a, b)}$ oranlarının $a \ne b$ üzerinden supremumudur. $A$'nın en çok bir noktası varsa $\operatorname{Lip}(f) = 0$ olur.
:::

N3, metrik uzaylar arasındaki [[lipschitz-map|Lipschitz dönüşümleri]]ni inceledi. Burada bunların doğrusal dönüşümlere ne kadar yakın olduğunu soruyoruz.

Bir kötü nokta bir integrale zarar vermez. Ama kötü noktalar yoğun da olabilir.

::: example ex:lipf-sum (Yoğun bir köşe kümesi)
$q_1, q_2, \dots$, $[0, 1]$ aralığının rasyonel sayıları olsun, her biri bir kez yazılsın ve $f$ şöyle verilsin:
$$ f(x) = \sum_{j=1}^{\infty} 2^{-j} |x - q_j| . $$ {#eq:lipf-sum}
Her terim $2^{-j}$ sabitine sahiptir, bu yüzden $f$, $\sum_j 2^{-j} = 1$ sabitine sahiptir. $x > 1$ için eğim $1$'dir, bu yüzden $\operatorname{Lip}(f) = 1$ olur.

$\frac{f(x+h) - f(x)}{h}$ oranı, büyüklükleri en çok $2^{-j}$ olan terimlerin toplamıdır, bu yüzden her terimde limite geçebiliriz (sayma ölçüsü için @thm:mct-dominated). $x$, $q_j$ sayılarından biri değilse $f$, $x$ noktasında türevlenebilirdir ve $f'(x) = \sum_{j=1}^{\infty} 2^{-j} \operatorname{sign}(x - q_j)$ olur. $x = q_k$ noktasında $k$ indisli terimin eğimi sağda $2^{-k}$, solda $-2^{-k}$'dir. Bu yüzden $f$'nin iki yandan türevleri arasındaki fark $2 \cdot 2^{-k}$'dir ve $f$'nin $[0, 1]$ aralığının her rasyonel sayısında bir köşesi vardır. @fig:lipf-sum bunu gösteriyor.
:::

::: figure fig:lipf-sum {fig=n20-lipf-sum width=0.95}
Rasyonel sayıların $0, 1, \frac12, \frac13, \frac23, \frac14, \frac34, \frac15, \dots$ sırasıyla @ex:lipf-sum içindeki fonksiyon. (a) İlk $1$, $3$ ve $11$ terimin toplamları; son eğrinin $f$'den farkı $[0, 1]$ üzerinde en çok $2^{-11}$'dir. (b) $11$ terimin toplamının türevi $11$ noktanın her birinde sıçrar; $q_k$ noktasındaki sıçrama $2 \cdot 2^{-k}$'dir.
:::

$f$'nin köşeleri yoğundur ama sayılabilir bir küme oluşturur. Bir Lipschitz fonksiyonunun daha çok kötü noktası olabilir mi? @sec:lipf-rademacher kısmındaki Rademacher teoremi gereğince kötü kümenin ölçüsü $0$'dır. Doğru üzerinde her sıfır ölçülü küme böyle bir kümenin içinde kalır (@sec:lipf-null-sets).

::: check chk:lipf-opening
1. $g$'nin $0$ noktasında türevi olsaydı, bu türev hangi doğrusal dönüşüm olurdu? Türevin bu dönüşüm olmadığını hangi nokta gösterir?
2. $x \mapsto \sqrt{|x|}$ dönüşümü $[-1, 1]$ üzerinde Lipschitz midir? $[1, \infty)$ üzerinde Lipschitz midir?
3. @ex:lipf-sum içinde $x < 0$ için $f'(x)$ nedir?
:::
