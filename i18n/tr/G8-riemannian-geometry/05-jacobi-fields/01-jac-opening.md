---
title: "Jeodezikler birbirinden ne kadar hızlı uzaklaşır?"
source: content/G8-riemannian-geometry/05-jacobi-fields/01-jac-opening.md
source_hash: "8d39bb45"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birim hızlı iki jeodezik bir $p$ noktasından çıkıyor ve aralarında $\varepsilon$ açısını yapıyor. $r$ uzunluğundan sonra birbirlerinden ne kadar uzaktadırlar?

Birim küre üzerinde bunlar $\cos r \, p + \sin r \, v$ ve $\cos r \, p + \sin r \, v'$'dür; burada $v, v'$ aralarındaki açı $\varepsilon$ olan birim vektörlerdir (@prop:rgeo-model-geodesics). $\mathbb{R}^3$'te iki noktanın uzaklığı $\sin r \, |v - v'| = 2 \sin r \sin\frac{\varepsilon}{2}$'dir. Bu uzunluktaki bir kiriş, $\sin \frac{d}{2} = \sin r \sin \frac{\varepsilon}{2}$ olan $d$ uzunluğundaki bir yaya aittir. Düzlemde $\frac{d}{2} = r \sin\frac{\varepsilon}{2}$'dir. $\mathbb{H}^2$'de $\mathbb{R}^{2,1}$ içindeki aynı hesap $\sinh\frac{d}{2} = \sinh r \sin\frac{\varepsilon}{2}$ verir. Sabit $r$ için ve $\varepsilon \to 0$ iken üç uzaklık, $\varepsilon^3$ mertebesinde bir hatayla,
$$ \varepsilon \sin r , \qquad \varepsilon \, r , \qquad \varepsilon \sinh r , $$ {#eq:jac-three}
olur. @eq:rmet-sn içindeki $dr^2 + \mathrm{sn}_k(r)^2 d\theta^2$ metriği gereğince, $r$ yarıçaplı çemberin iki nokta arasındaki yayının uzunluğu tam olarak budur (@fig:jac-opening).

$f(r) = \sin r, r, \sinh r$ fonksiyonlarının üçü de, $K = 1, 0, -1$ eğriliğiyle, tek bir denklemi çözer:
$$ f'' + K f = 0 , \qquad f(0) = 0 , \quad f'(0) = 1 , $$ {#eq:jac-surface}
@thm:geo-jacobi-polar gereğince bu, her yüzey üzerinde, $r$ uzaklığındaki noktadaki $K$ ile geçerlidir. Denklem, pozitif eğriliğin jeodezikleri birbirine doğru büktüğünü, negatif eğriliğin ise onları birbirinden uzağa büktüğünü söyler.

$n \ge 3$ boyutta yakın jeodeziklerin arasındaki uzaklık bir vektördür, çünkü ikinci jeodezik birinciden farklı yönlerde bulunabilir. Demek ki bir jeodezik boyunca bir vektör alanı için bir denkleme ihtiyacımız vardır ve $K$, $R$'den yapılan bir doğrusal dönüşüm olur.

@eq:jac-three içindeki fonksiyonlar, $\exp_p$ dönüşümünün ışına ortogonal bir vektörü ne kadar gerdiğini de söyler. Demek ki çözümler $\exp_p$'nin türevini ve onunla birlikte normal koordinatlardaki metriği betimler.

::: check chk:jac-opening
1. Birim küre üzerinde iki jeodezik $1^\circ$'lik bir açı yapıyor. $\varepsilon^3$ mertebesindeki terimler dışında, birbirlerinden en çok ne kadar uzaktadırlar ve bu hangi uzunluktan sonra olur?
2. $\mathbb{H}^2$'de $\varepsilon = \frac{1}{100}$ olan dilimin, bir $r$'de uzunluğu $1$ olan bir yayı vardır. $r$'yi hesaplayın.
3. $a$ yarıçaplı bir küre üzerinde hangi $f$, @eq:jac-surface denklemini çözer?
:::
