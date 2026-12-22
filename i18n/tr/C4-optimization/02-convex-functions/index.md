---
title: Dışbükey fonksiyonlar
source: content/C4-optimization/02-convex-functions/index.md
source_hash: "9d083706"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç köy düz bir yol üzerinde, 1, 2 ve 6 kilometre işaretlerinde duruyor. Yol üzerine bir kuyu kazmak istiyorlar. Köylerin kuyuya uzaklıklarının toplamı en küçük olsun diye kuyu nereye kazılmalı? Kuyu $x$ noktasındayken toplam şudur:
$$ f(x) = \lvert x - 1 \rvert + \lvert x - 2 \rvert + \lvert x - 6 \rvert . $$ {#eq:cvxf-wells}
@fig:cvxf-opening içindeki grafik, köşeleri 1, 2 ve 6 noktalarında olan kırık bir doğrudur ve dört parçadaki eğimleri $-3$, $-1$, $1$ ve $3$'tür. Eğim soldan sağa doğru yalnızca büyür, bu yüzden grafik yalnızca yukarı doğru bükülür: $f$ dışbükey bir fonksiyondur. Minimum, $x = 2$ köşesindedir, yani ortadaki köydedir ve $f(2) = 5$ olur.

::: figure fig:cvxf-opening {fig=c4-cvxf-opening width=0.8}
@eq:cvxf-wells ile verilen uzaklıklar toplamı. Grafiğinin üstündeki bölge boyalıdır. $(2, 5)$ noktasından geçen ve eğimleri $-1$, $-\frac12$, $0$, $\frac12$ ve $1$ olan beş doğru grafiğin altında kalır. Yatay doğru $f \ge 5$ olduğunu gösterir.
:::

Minimumda $f$'nin türevi yoktur, bu yüzden $f'(x) = 0$ testi uygulanamaz. Onun yerini grafiğin altında kalan doğrular alır. $2$ noktasında iki parçanın eğimleri $-1$ ve $1$'dir. Bu yüzden $(2, 5)$ noktasından geçen ve eğimi $-1$ ile $1$ arasında olan her doğru grafiğin altında kalır. Yatay doğru bunlardan biridir ve her $x$ için $f(x) \ge 5$ olduğunu ispatlar. @sec:cvxf-subgradients kısmının diliyle, $0$ değeri $f$'nin $2$ noktasındaki bir alt gradyanıdır ve bu, $2$'nin bir minimum noktası olduğunu gösterir.

Bu bölüm $\mathbb{R}^n$ üzerindeki dışbükey fonksiyonları inceler. @sec:cvxf-definition, onları Bölüm 1'deki dışbükey kümelere epigraf ile bağlar. Epigraf, grafiğin üstündeki bölgedir. @sec:cvxf-operations ve @sec:cvxf-first-order dışbükeyliği ispatlamanın yollarını verir. @sec:cvxf-strong-smooth, bir fonksiyonun ne kadar büküldüğünü $\mu$ ve $L$ adlı iki sabitle sınırlar. Bu sabitler, Bölüm 6'daki gradyan yöntemlerinin hızını belirler. @sec:cvxf-subgradients köşeli fonksiyonları ele alır. @sec:cvxf-conjugate bir dışbükey fonksiyonu grafiğinin altındaki doğrularla betimler. @sec:cvxf-quasiconvex ise alt düzey kümeleri dışbükey olan fonksiyonları ele alır.

Programlar `examples/C4/convfn/` içindedir. Her resim, sayılarını kontrol eden ve `figs/C4/` içinde bulunan bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun dışbükey olduğunu tanımdan, epigrafından, toplam, maksimum ve bileşke kurallarından ya da Hesse matrisinden ispatlamak;
- kuvvetli dışbükey ve pürüzsüz bir fonksiyonun $\mu$ ve $L$ sabitlerini bulmak ve iniş lemmasını kullanmak;
- alt gradyanları ve alt diferansiyelleri hesaplamak ve bir noktayı minimum için $0 \in \partial f(x)$ ile test etmek;
- standart fonksiyonların eşleniklerini hesaplamak ve Fenchel-Young eşitsizliğini kullanmak;
- bir eşleniği bir ızgara üzerinde doğrusal zamanda hesaplamak;
- bir fonksiyonun yarı dışbükey ya da log-içbükey olup olmadığına karar vermek.

## Ön koşullar

N1'den, bir değişkenli [[convex-function|dışbükey fonksiyonlar]] ile Jensen eşitsizliğini bilmeniz gerekir (@def:convex-function, @prop:jensen-finite). N2'den [[gradient|gradyan]] ile [[hessian-matrix|Hesse matrisi]] (@def:gradient, @def:hessian), ortalama değer eşitsizliği (@thm:mean-value-inequality) ve Fermat kuralı (@thm:fermat-rn) gerekir. Ayrıca testleri ve minimumlarıyla birlikte çok değişkenli [[convex-function-rn|dışbükey fonksiyonlar]] (@def:convex-function-rn, @prop:ext-convex-tangent, @prop:ext-convex-hessian, @thm:convex-critical-global) ve koersif fonksiyonların minimumlarının varlığı (@prop:ext-coercive-min) gerekir. N3'ten [[lipschitz-map|Lipschitz dönüşümleri]] (@def:mcont-lipschitz) gerekir. A1'den [[positive-semidefinite|pozitif yarı tanımlı]] matrisler (@def:positive-semidefinite), Rayleigh bölümü (@thm:rayleigh), tekil değer ayrışımı (@thm:svd) ve [[condition-number|koşul sayısı]] (@def:condition-number) gerekir. A2'den Courant-Fischer teoremi (@thm:man-courant-fischer) gerekir. Bölüm 1'den dışbükey bileşimler ve çokyüzlüler (@lem:cvxs-combinations, @prop:cvxs-intersection-halfspaces), izdüşüm, ayıran hiperdüzlemler ve destek hiperdüzlemleri (@thm:cvxs-projection, @eq:cvxs-obtuse, @thm:cvxs-separation, @thm:cvxs-supporting) gerekir.
