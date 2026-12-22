---
title: Optimallik koşulları ve KKT teoremi
source: content/C4-optimization/03-optimality-kkt/index.md
source_hash: "ae1b5d49"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu bölgede
$$ x^2 + y^2 \le 5 , \qquad y \le 1 $$ {#eq:kkt-running}
$f(x, y) = -x - 2y$ fonksiyonunun en küçük olduğu noktayı bulun. Bölge, yarıçapı $\sqrt5$ olan ve üst kısmı $y = 1$ doğrusuyla kesilmiş bir disktir. $f$ fonksiyonunun $x + 2y = c$ düzey eğrileri paralel doğrulardır ve $c$ büyüdükçe $f$ azalır. @fig:kkt-opening içindeki resimde bir düzey doğrusunu, bölgeden çıkana kadar yukarı ve sağa kaydırın. Doğrunun değdiği son nokta, çemberin doğruyla kesiştiği $(2, 1)$ köşesidir. Demek ki minimum $f(2, 1) = -4$ değeridir.

::: figure fig:kkt-opening {fig=c4-kkt-opening width=0.75}
@eq:kkt-running ile verilen bölge (renkli) ve amaç fonksiyonunun $c = 0, 2, 4$ ve $5$ için $x + 2y = c$ düzey doğruları. $c = 4$ doğrusu bölgeye yalnızca $(2, 1)$ köşesinde değer. $c = 5$ doğrusu tam diske $(1, 2)$ noktasında değer, ama bu nokta kesilip atılmıştır.
:::

Kesme olmasaydı minimum $(1, 2)$ noktasında olurdu; orada $-\nabla f = (1, 2)$ vektörü çemberin dış normali yönündedir. Bu, N2, Bölüm 9'daki Lagrange kuralıdır. Köşede iki kısıt eşitlikle sağlanır ve kural değişir. $-\nabla f(2, 1) = (1, 2)$ vektörü tek bir normalin katı değil, iki normalin negatif olmayan ağırlıklarla bir bileşimidir:
$$ (1, 2) = \tfrac14 \, (4, 2) + \tfrac32 \, (0, 1) . $$
Burada $(4, 2)$, $x^2 + y^2$ fonksiyonunun $(2, 1)$ noktasındaki gradyanı, $(0, 1)$ ise $y$ fonksiyonunun gradyanıdır. $\frac14$ ve $\frac32$ ağırlıkları iki kısıtın çarpanlarıdır. Bunlar aynı zamanda fiyatları ölçer. Kesme $y \le 1 + \varepsilon$ konumuna yükselirse yeni köşe $(2 - \frac{\varepsilon}{2}, 1 + \varepsilon)$ noktasına yakındır ve minimum yaklaşık $\frac32 \varepsilon$ kadar düşer.

Bu bölüm resmi teoremlere dönüştürür. @sec:kkt-problems kısmında problemler ve minimumun varlığına ilişkin olgular kurulur. @sec:kkt-unconstrained kısmında N2'deki kısıtsız testler hatırlatılır. @sec:kkt-convex-set kısmında dışbükey bir olurlu küme, teğet koni ve normal koni ile ele alınır. @sec:kkt-theorem kısmında N2, Kısım 9.5'in yalnızca bir ispat taslağıyla ifade ettiği Karush, Kuhn ve Tucker teoremi ispatlanır; @sec:kkt-second-order kısmında ikinci mertebeden koşullar eklenir. @sec:kkt-convex kısmında, dışbükey problemlerde koşulların yeter koşul da olduğu ve Slater koşulunun onları gerekli kıldığı gösterilir. @sec:kkt-worked kısmında dört problem bu koşullarla çözülür.

Programlar `examples/C4/kkt/` içindedir. Her resim, `figs/C4/` içindeki ve resmin sayılarını kontrol eden bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir problemi standart biçimde yazmak, bir minimum noktasının var olup olmadığına ve problemin dışbükey olup olmadığına karar vermek;
- kısıtsız durumda bir noktanın minimum noktası olup olmadığını gradyan ve Hesse matrisinin özdeğerleriyle test etmek;
- dışbükey bir küme üzerinde birinci mertebeden koşulu normal koni ile ve izdüşümün bir sabit noktası olarak yazmak;
- bir kısıt nitelemesini kontrol etmek, KKT koşullarını yazmak ve bunları aktif kümenin durumlarına ayırarak çözmek;
- bir KKT noktasının kesin yerel minimum noktası olup olmadığına kritik koni ile karar vermek;
- Slater koşulunu ve dışbükey problemlerde KKT koşullarının yeterliliğini kullanmak;
- Markowitz portföy problemini ve su doldurma problemini çözmek.

## Ön koşullar

N2'den [[gradient|gradyan]] ve [[hessian-matrix|Hesse matrisi]] (@def:gradient, @def:hessian), uç değer teoremi (@thm:extreme-value-rn) ve [[coercive-function|koersif fonksiyonlar]] (@prop:ext-coercive-min) gerekir. Ayrıca Fermat kuralı ve ikinci türev testi (@thm:fermat-rn, @thm:second-derivative-test-rn) ile [[lagrange-multiplier|Lagrange çarpanları]], [[lagrange-function|Lagrange fonksiyonu]], hızı verilen eğriler ve bir değişim hızı olarak çarpan (@thm:lagrange-several-constraints, @def:lagrange-multiplier, @lem:lag-tangent-curves, @prop:lag-multiplier-rate, @rem:lag-kkt) gerekir. A1'den [[positive-definite|pozitif tanımlı]] ve [[positive-semidefinite|pozitif yarı tanımlı]] matrisler (@def:positive-definite, @def:positive-semidefinite), spektral teorem (@thm:spectral-real) ve [[sample-covariance|kovaryans matrisi]] gerekir. A2'den Sylvester'ın eylemsizlik yasası (@thm:form-sylvester) gerekir. Bölüm 1'den kapalı dışbükey bir kümeye [[convex-projection|izdüşüm]] (@thm:cvxs-projection, @eq:cvxs-obtuse), [[dual-cone|dual koni]] (@def:cvxs-dual-cone), Farkas lemması ve Gordan teoremi (@thm:cvxs-farkas, @cor:cvxs-gordan) ve ayrık dışbükey kümelerin ayrılması (@prop:cvxs-disjoint-separation) gerekir. Bölüm 2'den dışbükey fonksiyonlar için birinci mertebeden koşul (@thm:cvxf-first-order) ve bir alt diferansiyel olarak normal koni (@eq:cvxf-normal-cone) gerekir.
