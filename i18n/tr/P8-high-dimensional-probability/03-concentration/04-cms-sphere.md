---
title: Küre
source: content/P8-high-dimensional-probability/03-concentration/04-cms-sphere.md
source_hash: "cd8b67ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Gauss vektörünün yönü küre üzerinde düzgün dağılır (@lem:rvd-direction). Öyleyse Gauss uzayındaki yoğunlaşma, küredeki yoğunlaşmayı vermelidir. Ölçek değişir: $g$ vektörünün uzunluğu $\sqrt n$ yakınındadır, $\theta = g/\lvert g \rvert$ noktasının uzunluğu ise $1$'dir. Gauss uzayında $1$ mertebesinde olan bir dalgalanma, kürede $1/\sqrt n$ mertebesinde bir dalgalanmaya dönüşür.

::: theorem thm:cms-sphere (Kürede yoğunlaşma) {lean="none: Mathlib has the surface measure but no concentration on the sphere"}
Şu özelliği taşıyan evrensel bir $c > 0$ sabiti vardır. $n \ge 1$ ve $f : S^{n-1} \to \mathbb{R}$ fonksiyonu $1$-Lipschitz olsun. O zaman bütün $t \ge 0$ için şu geçerlidir:
$$ \mathbb{P}\big( \lvert f(\theta) - \mathbb{E} f(\theta) \rvert \ge t \big) \le 2 e^{-c n t^2} , $$ {#eq:cms-sphere}
ve $c = \frac1{9\pi^2}$ yeterlidir. İki kuyruğun her biri için $e^{-cnt^2}$ sınırı geçerlidir.
:::

$f(x/\lvert x \rvert)$ fonksiyonu orijinin yakınında hızlı değişir ve $f$ sabit değilse Lipschitz değildir. $\lvert x \rvert$ çarpanı bunu düzeltir. Şu fonksiyon,
$$ F(x) = \lvert x \rvert \, f\Big( \frac{x}{\lvert x \rvert} \Big) \quad (x \ne 0) , \qquad F(0) = 0 $$ {#eq:cms-extension}
$f$'yi $\mathbb{R}^n$ üzerinde homojen bir fonksiyona genişletir. @fig:cms-extension düzlemde bir örnek gösteriyor.

::: figure fig:cms-extension {fig=p8-cms-extension width=1.0 panels=2}
(a) Çember üzerindeki $f(\xi) = \xi_1 \xi_2$ fonksiyonu, derece cinsinden açının fonksiyonu olarak. (b) Bu fonksiyonun düzleme $F(x) = x_1 x_2/\lvert x \rvert$ genişlemesi. Eğriler, $F$'nin $\pm 0.2$, $\pm 0.4$ ve $\pm 0.6$ değerleri için düzey kümeleridir (negatif değerler için kesikli) ve orijinden $2$ uzaklığında kesilmiştir. Gri doğrular eksenlerdir, çemberin yarıçapı ise $1$'dir.
:::

::: proof
$f$'den bir sabit çıkarabilir ve $\mathbb{E} f(\theta) = 0$ olduğunu varsayabiliriz.

*Genişleme Lipschitz'dir.* $f$'nin ortalaması $0$ olduğundan, her $\xi$ için $\lvert f(\xi) \rvert = \lvert \mathbb{E}[f(\xi) - f(\theta)] \rvert \le \mathbb{E} \lvert \xi - \theta \rvert \le 2$ olur. $\lvert x \rvert \ge \lvert y \rvert > 0$ olsun. O zaman şu geçerlidir:
$$ F(x) - F(y) = \big( \lvert x \rvert - \lvert y \rvert \big) f\Big( \frac{x}{\lvert x \rvert} \Big) + \lvert y \rvert \Big( f\Big( \frac{x}{\lvert x \rvert} \Big) - f\Big( \frac{y}{\lvert y \rvert} \Big) \Big) . $$
Birinci terim mutlak değerce en çok $2 \lvert x - y \rvert$ olur. İkincisi en çok $\lvert y \rvert \, \big\lvert \frac{x}{\lvert x \rvert} - \frac{y}{\lvert y \rvert} \big\rvert$ olur, bu da @exr:cms-extension-constant gereğince en çok $\lvert x - y \rvert$ kadardır. $y = 0$ için $\lvert F(x) \rvert \le 2 \lvert x \rvert$ olur. Demek ki $F$, $3$-Lipschitz'dir.

*$g$'den $\theta$'ya.* $\theta = g/\lvert g \rvert$ olsun. Bu, $1$ olasılıkla tanımlıdır ve @lem:rvd-direction gereğince küre üzerinde düzgün dağılır ve $\lvert g \rvert$'den bağımsızdır. Dolayısıyla $\mathbb{E} F(g) = \mathbb{E} \lvert g \rvert \cdot \mathbb{E} f(\theta) = 0$ olur ve @eq:cms-gauss-mgf eşitsizliği $L = 3$ ile şunu verir:
$$ \mathbb{E} \exp\big( \lambda \lvert g \rvert f(\theta) \big) \le e^{9\pi^2\lambda^2/8} \qquad (\lambda \in \mathbb{R}) . $$
$m = \mathbb{E} \lvert g \rvert$ olsun. $\theta$'nın sabit tutulan her $\xi$ değeri için Jensen eşitsizliği (@prop:lsp-jensen) $\mathbb{E} \exp(\lambda \lvert g \rvert f(\xi)) \ge \exp(\lambda m f(\xi))$ verir. Bağımsızlık ve Tonelli teoremi gereğince şu geçerlidir:
$$ \mathbb{E} \exp\big( \lambda m f(\theta) \big) \le e^{9\pi^2\lambda^2/8} . $$ {#eq:cms-sphere-mgf}

*Kuyruk.* Chernoff sınırı gereğince $\lambda \ge 0$ için $\mathbb{P}(f(\theta) \ge t) \le \exp(-\lambda m t + 9\pi^2\lambda^2/8)$ olur. $\lambda = 4mt/(9\pi^2)$ seçimi $\exp(-2m^2t^2/(9\pi^2))$ verir. $n \ge 2$ için @exr:rvd-variance-half gereğince $m^2 \ge n - 1 \ge \frac n2$ olur, $n = 1$ için ise $m^2 = \frac2\pi > \frac12$ olur. Demek ki $\mathbb{P}(f(\theta) \ge t) \le e^{-nt^2/(9\pi^2)}$ geçerlidir. $-f$ için aynı sınır @eq:cms-sphere eşitsizliğini verir.
:::

$n$ üssü doğru üstür. $f(\xi) = \xi_1$ fonksiyonunun varyansı $\frac1n$'dir, bu yüzden ortalamadan sapmaları $1/\sqrt n$ mertebesinden küçük olamaz (@exr:cms-exponent). $\frac1{9\pi^2} = 0.0113$ sabiti en iyi sabitten uzaktır. İzoperimetri, ortanca etrafında $\frac14$ verir (@prop:cms-half-measure).

::: example ex:cms-subspace (Bir alt uzaya uzaklık)
$V \subseteq \mathbb{R}^n$, boyutu $k$ olan bir alt uzay ve $1 \le k < n$ olsun. $d(\theta, V)$ uzaklığı, $\theta$'nın $V^\perp$ üzerine izdüşümünün uzunluğudur ve $1$-Lipschitz'dir. @prop:rvd-gallery gereğince $V^\perp$ uzayının her ortonormal tabanı $\mathbb{E} \, d(\theta, V)^2 = \frac{n-k}n$ verir.

Ortalamayı hesaplayabiliriz. $g$'nin $V^\perp$ üzerine izdüşümü, $V^\perp$ uzayının standart bir Gauss vektörüdür ve uzunluğu, çarpanları bağımsız olan $\lvert g \rvert \, d(\theta, V)$ çarpımıdır. Dolayısıyla şu geçerlidir:
$$ \mathbb{E} \, d(\theta, V) = \frac{\mathbb{E} \lvert g^{(n-k)} \rvert}{\mathbb{E} \lvert g^{(n)} \rvert} , $$ {#eq:cms-subspace-mean}
burada $g^{(j)}$, $\mathbb{R}^j$ içinde standart bir Gauss vektörüdür. $n = 1000$ ve $k = 900$ için bu değer $0.3155$'tir, yani $\sqrt{0.1} = 0.3162$ değerine yakındır, standart sapma ise $0.021$'dir.
:::

::: check chk:cms-sphere
1. İspatın hangi kısmı $\mathbb{E} f(\theta) = 0$ eşitliğini kullanır?
2. $c = \frac1{9\pi^2}$ ile @eq:cms-sphere eşitsizliği, $n = 1$ için hangi $t$ değerlerinde bir şey söyler?
3. $f$, $\mathbb{R}^n$ içindeki $\sqrt n$ yarıçaplı küre üzerinde $1$-Lipschitz olsun. $f(\sqrt n \, \theta)$ için hangi sınır elde edilir?
:::
