---
title: Lie tipi gruplar olarak klasik gruplar
source: content/A15-finite-group-theory/09-classical-groups/index.md
source_hash: "d69c7ddf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Altı harfin 15 çifti vardır, örneğin $\{1, 2\}$. Harfler üç çifte 15 yolla bölünebilir, örneğin $\{1,2\}, \{3,4\}, \{5,6\}$. Şimdi $\mathbb{F}_2^4$'ün sıfırdan farklı 15 vektörünü ve $B(x, y) = x_1y_2 + x_2y_1 + x_3y_4 + x_4y_3$ formunu alın. Bu form 15 düzlem üzerinde 0'dır. İki resim aynıdır ve bu resim @fig:liet-opening içindedir. Simetri grubunun $720 = 6!$ elemanı vardır. Bir matris grubu altı harfi nereden bilir?

::: figure fig:liet-opening {fig=a15-liet-opening width=0.72}
Noktalar olarak $\mathbb{F}_2^4$'ün sıfırdan farklı 15 vektörü ve doğrular olarak, üzerinde $B$ formunun 0 olduğu 15 düzlem: beş kenar, bir köşeden geçen beş doğru parçası ve beş yay. Her doğruda üç nokta vardır ve her nokta üç doğru üzerindedir. İşaretli doğru $1000$, $0010$ ve $1010$ noktalarından oluşur.
:::

Resmin arkasındaki matrisler bir formu korur. Alterne bir form simplektik grupları, Hermitsel bir form üniter grupları, kuadratik bir form da ortogonal grupları verir. $\mathrm{PSL}_n(q)$ ile birlikte bunlar klasik gruplardır. Hepsini tek bir yöntem ele alır: üzerinde formun 0 olduğu vektörleri sayın, onları hareket ettirin ve grubu basit elemanlarla üretin.

Kısım 9.2-9.4 sonlu cisimler üzerindeki dejenere olmayan bütün formları bulur, Witt'in genişletme teoremini ispatlar ve grupları sayar. Kısım 9.5-9.7 simplektik, üniter ve ortogonal grupları ele alır ve $6!$ sayısını açıklar. Kısım 9.8 Lie tipindeki bütün basit grupları listeler ve Kısım 9.9'da bir bilgisayar rastgele elemanlar seçer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu bir cisim üzerindeki bir formu birkaç sayıdan tanımak ve izotrop vektörlerini saymak;
- alt uzaylar arasındaki bir izometriyi bütün uzaya genişletmek;
- simplektik, üniter ve ortogonal grupların mertebelerini hesaplamak;
- $\mathrm{PSp}_{2m}(q)$ ve $\mathrm{PSU}_n(q)$'nun basit olduğunu ispatlamak ve istisnaları söylemek;
- $\mathrm{SL}_4(2) \cong A_8$ ve $\mathrm{Sp}_4(2) \cong S_6$ izomorfizmalarını açıklamak;
- Lie tipindeki sonlu bir basit grubu, mertebesiyle birlikte ailelerin listesinde bulmak.

## Ön koşullar

A2'den bir cisim üzerindeki çift doğrusal, alterne ve kuadratik formlar gerekir (@def:form-nondegenerate, @def:form-alternating, @def:form-quadratic-field, @thm:form-orthogonal-basis, @thm:form-symplectic-basis). Kısım 9.7, 4 boyutlu bir uzayın dış karesini kullanır (@thm:wedge-basis, @prop:wedge-induced, @thm:wedge-det-top, @prop:wedge-subspace, @thm:wedge-decomposable). A3'ten yörüngelerin sayılması (@thm:act-orbit-stabilizer, @thm:act-burnside), Sylow teoremleri (@thm:syl-second), $\mathbb{F}_q^\times$ devirli grubu (@prop:fab-field-cyclic), $S_n$ ve $A_n$ grupları (@prop:alt-transpositions-generate, @thm:alt-an-simple, @thm:solv-sn) ve alıştırmalar için çözülebilir gruplar (@thm:solv-closure) gerekir. Kısım 9.9 Schreier-Sims algoritmasının (@alg:alt-schreier-sims) adını anar.

Bölüm 1'den bloklar ve ilkel etkiler (@def:prim-block, @def:prim-primitive, @prop:prim-two-transitive) gerekir. Bölüm 8'den sonlu cisimler (@prop:pslq-finite-field), $\mathrm{SL}_n(q)$'nun mertebeleri ve transveksiyonları (@lem:pslq-points, @thm:pslq-orders, @def:pslq-transvection, @thm:pslq-generate, @thm:pslq-perfect), $\mathrm{PSL}_n(q)$ basit grupları (@lem:pslq-iwasawa, @thm:pslq-simple, @thm:pslq-isomorphisms, @thm:pslq-168) ve bayraklar (@def:pslq-flag, @cor:pslq-flag-count) gerekir.
