---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/05-integral-extensions/exercises.md
source_hash: "ca656c8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:intx-sqrt2-sqrt3 {level=1}
$\sqrt 2 + \sqrt 3$'ün $x^4 - 10x^2 + 1$'in bir kökü olduğunu ve bu polinomun $\mathbb{Q}$ üzerinde indirgenemez olduğunu gösterin. Demek ki bu, minimal polinomdur ve $\sqrt 2 + \sqrt 3$, $\mathbb{Z}$ üzerinde tamdır.
:::

::: exercise exr:intx-half {level=1}
$\tfrac12$'nin $\mathbb{Z}$ üzerinde tam olmadığını doğrudan @def:intx-integral tanımından gösterin. Bir denklemi $2^n$ ile çarpın ve ona $2$ modülünde bakın.
:::

::: exercise exr:intx-sqrt5 {level=1}
$(1 + \sqrt 5)/2$'nin $x^2 - x - 1$'in bir kökü olduğunu ve $\mathbb{Z}[\sqrt 5]$'in içinde olmadığını gösterin. $\mathbb{Z}[\sqrt 5]$'in tam kapalı olmadığını çıkarın.
:::

::: exercise exr:intx-tower {level=2}
@prop:intx-tower ispatının adımlarını tamamlayın.

1. $A \subseteq A' \subseteq A''$ olsun; $A'$, $A$-modülü olarak $x_1, \dots, x_r$ tarafından, $A''$ ise $A'$-modülü olarak $y_1, \dots, y_s$ tarafından üretilsin. $x_i y_j$'lerin $A''$'yü $A$-modülü olarak ürettiğini gösterin.
2. $A$ üzerinde tam olan bir elemanın, $A$ ile $B$ arasındaki her halka üzerinde tam olduğunu gösterin.
3. Önermenin 2. ve 4. maddelerini ispatlamak için 1. ve 2. maddeleri kullanın ve $\mathbb{Z}[\sqrt 2, \sqrt 3]$'ün $\mathbb{Z}$-modülü olarak üreteçlerini bulun.
:::

::: exercise exr:intx-ufd-normal {level=2}
@prop:intx-ufd-normal önermesini adım adım ispatlayın.

1. Bir tek türlü çarpanlama bölgesinde her kesrin, $a$'yı ve $b$'yi birlikte bölen hiçbir asal eleman bulunmamak üzere $a/b$ olarak yazılabileceğini gösterin.
2. Önermeyi ispatlayın ve $k[x, y]$'nin tam kapalı olduğunu çıkarın.
3. $\mathbb{Z}[\sqrt{-3}]$'ün bir tek türlü çarpanlama bölgesi olmadığını @eq:intx-four ile ya da önermeyle gösterin.
:::

::: exercise exr:intx-quadratic {level=2}
@prop:intx-quadratic önermesini $d = -3$ ve $d = -5$ için genel argüman olmadan ispatlayın.

1. $t = 2r$ ve $n = r^2 + 3s^2$ tam sayılar olmak üzere $x = r + s\sqrt{-3}$ olsun. $2r$ ve $2s$'nin aynı pariteye sahip tam sayılar olduğunu gösterin ve $x \in \mathbb{Z}[\omega]$ olduğunu çıkarın.
2. Aynısını $d = -5$ için yapın ve $2r$ ile $2s$'nin çift sayılar olduğunu gösterin.
3. $\mathbb{Z}[\omega]$ içinde normu $1$ ve $3$ olan bütün elemanları bulun.
:::

::: exercise exr:intx-field {level=2}
@prop:intx-field önermesini adım adım ispatlayın.

1. Bir tamlık bölgesinde, derecesi en küçük olan bir tam bağımlılık denkleminin sabit teriminin sıfırdan farklı olduğunu gösterin.
2. Önermenin 1. maddesini ispatlayın ve $B$ bir tamlık bölgesi olmadığında bunun geçersiz olduğunu $k \subseteq k[x]/(x^2)$ ile gösterin.
3. 2\. maddeyi ispatlayın ve $\mathbb{Z}[i]$'nin $\mathfrak{q} = (1 + i)$ maksimal ideali için $(2) = \mathfrak{q} \cap \mathbb{Z}$ olduğunu gösterin.
:::

::: exercise exr:intx-cusp {level=2}
$A = k[x^2, x^3] \subseteq k[x]$, $x$ terimi bulunmayan polinomlar olsun.

1. $A$'nın ve $k[x]$'in kesirler cisminin aynı, $k(x)$ olduğunu gösterin.
2. $k[x]$'in $A$ üzerinde tam olduğunu ve tam kapalı olduğunu gösterin.
3. $A$'nın $k(x)$ içindeki tam kapanışının $k[x]$ olduğunu ve $A$'nın tam kapalı olmadığını çıkarın.
:::

::: exercise exr:intx-discriminant {level=2}
1. $\mathbb{Q}(\sqrt{-5})$'in iz formuna göre $1, \sqrt{-5}$'in dual tabanını bulun ve $\mathbb{Z}[\sqrt{-5}]$'in, dual tabanın gerdiği kafesteki indeksinin $20$ olduğunu kontrol edin.
2. $\mathbb{Q}(\sqrt 2, \sqrt 3)$'ün $1, \sqrt 2, \sqrt 3, \sqrt 6$ tabanının diskriminantının $9216 = 2^{10} \cdot 3^2$ olduğunu gösterin.
3. $(\sqrt 2 + \sqrt 6)/2$'nin $\mathbb{Z}$ üzerinde tam olduğunu gösterin. Demek ki @exr:intx-sqrt2-sqrt3 cismi üreten tam bir eleman bulmuş olsa da $\mathbb{Z}[\sqrt 2, \sqrt 3]$ tam kapalı değildir.
:::

::: exercise exr:intx-integral-criteria {level=3}
@thm:intx-integral-criteria teoremini bütün ayrıntılarıyla ispatlayın.

1. @lem:intx-determinant-trick lemmasını $n = 2$ için, ek matrisi açıkça yazarak, elle ispatlayın.
2. $\sqrt[3]{2} + \sqrt 2$'nin $\mathbb{Z}$ üzerinde tam olduğunu, denklemini bulmadan göstermek için 3. maddeyi kullanın. $\mathbb{R}$'nin, sonlu bir $\mathbb{Z}$-modülü olan bir $C$ alt halkasını belirtin.
3. 4\. madde için modülün sadık olması gerektiğini gösterin. $b$, $A$ üzerinde tam olmamak üzere, $A$ üzerinde sonlu olan bir $M \neq 0$ $A[b]$-modülü bulun.
:::

::: exercise exr:intx-lying-over {level=3}
@thm:intx-lying-over teoremini @prop:intx-field önermesinden ve yerelleştirmeden adım adım ispatlayın.

1. Her $S \subseteq A$ çarpımsal kümesi için $S^{-1}B$'nin $S^{-1}A$ üzerinde tam olduğunu gösterin.
2. Sıfırdan farklı bir halkanın bir maksimal ideali olduğunu ve $B_{\mathfrak{p}} \ne 0$ olduğunu gösterin.
3. İspatı bitirin. Karakteristiği $2$ olmayan $k$ ile $k[x] \subseteq k[x, y]/(y^2 - x)$ için $(x - 4)$'ün ve $(x)$'in üstündeki bütün asalları bulun.
:::

::: exercise exr:intx-normal-local {level=3}
@prop:intx-normal-local önermesini adım adım ispatlayın.

1. $c \in B$, $A$ üzerinde tam olduğunda $c/s$'nin $S^{-1}A$ üzerinde tam olduğunu gösterin.
2. İspatın birinci adımının karşıtını, $u$ elemanına dikkat ederek ispatlayın.
3. $A = k[x^2, x^3]$ olsun. $A_{x^2} = k[x, 1/x]$ olduğunu ve $A$'nın $(x^2, x^3)$'ten başka her maksimal idealinin $x^2$'yi içermediğini gösterin. Böyle her $\mathfrak{m}$ için $A_{\mathfrak{m}}$'nin tam kapalı olduğunu çıkarın.
:::

::: exercise exr:intx-going-down {level=3}
@thm:intx-going-down ispatının adımlarını tamamlayın.

1. $U$'nun $B$'nin çarpımsal bir kümesi olduğunu ve $0 \notin U$ olduğunu gösterin.
2. $a \in K$ sıfırdan farklı olmak üzere $y = as$ olsun. $a^{-r} m_y(ax)$'in, $s = y/a$'nın $K$ üzerindeki minimal polinomu olduğunu gösterin.
3. $B$'nin, $U$ ile kesişmeyen ve $\mathfrak{p}'B$'yi içeren bir asalının $\mathfrak{q}$'nun içinde ve $\mathfrak{p}'$'nün üstünde olduğunu gösterin. $\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$ içinde $\mathfrak{q} = (x, 2 + i)$ ve $\mathfrak{p}' = (5)$ için böyle bir asal bulun.
:::

::: exercise exr:intx-cusp-curve {level=3}
$R = k[x, y]/(y^2 - x^3)$, sivri noktanın halkası olsun.

1. $x \mapsto t^2$ ve $y \mapsto t^3$ olan $\varphi : k[x, y] \to k[t]$'nin çekirdeğinin $(y^2 - x^3)$ olduğunu gösterin. $y^2 - x^3$ modülünde $f = f_0(x) + y f_1(x)$ yazın ve $\varphi(f)$'yi çift ve tek derecelere ayırın.
2. $R \cong k[t^2, t^3]$'ün bir tamlık bölgesi olduğunu ve $t = y/x$ olmak üzere kesirler cisminin $k(t)$ olduğunu çıkarın.
3. $R$'nin $k(t)$ içindeki tam kapanışının $k[t]$ olduğunu gösterin.
:::

::: exercise exr:intx-going-down-fails {level=4 source=eisenbud1995}
$B = k[x, y]$ olsun ve $A$, @fig:intx-counterexample içindeki gibi, $f(0, y) = f(1, y)$ olan $f \in B$'lerin halkası olsun.

1. $B = A[x]$'in $A$ üzerinde tam olduğunu gösterin. $\mathfrak{q} = (x, y)$ ve $\mathfrak{p} = \mathfrak{q} \cap A$ olsun. $\mathfrak{p}' = (x + y - 1)B \cap A$ olsun. $x^2 - x$'i kullanarak $\mathfrak{p}' \subsetneq \mathfrak{p}$ olduğunu gösterin.
2. $\mathfrak{q}' \subseteq \mathfrak{q}$'nun $B$'nin $\mathfrak{p}'$'nün üstündeki bir asalı olduğunu varsayalım. $(x + y - 1)(y - x) \in A$ olduğunu gösterin ve $y - x \in \mathfrak{q}'$ olduğunu çıkarın.
3. $f = x(x - 1)(y - x) \in A$'nın $\mathfrak{q}'$'nün içinde olduğunu ama $(x + y - 1)B$'nin içinde olmadığını gösterin. $A \subseteq B$ için aşağı inmenin geçersiz olduğunu çıkarın.

[@eisenbud1995] gibi değişmeli cebir kitapları, noktaları ya da doğruları yapıştırarak kurulan bu türden örnekler verir.
:::

::: exercise exr:intx-cohen-seidenberg {level=4 source=cohenseidenberg1946}
Cohen ve Seidenberg üstte bulunmayı, yukarı çıkmayı ve aşağı inmeyi 1946'da ispatladı. Bu alıştırma, zincirler için olan biçimleri ve genişletilmiş idealler hakkında üstte bulunmanın arkasındaki olguyu ispatlar.

1. Tek tek adımlar için yukarı çıkmanın, her sonlu $\mathfrak{p}_0 \subseteq \dots \subseteq \mathfrak{p}_n$ zincirinin, $\mathfrak{p}_0$'ın üstündeki herhangi bir $\mathfrak{q}_0$'dan başlayan bir yükseltilmişini verdiğini gösterin. Aynısını aşağı inme için ifade edin ve ispatlayın.
2. $A \subseteq B$ tam ve $\mathfrak{p}$, $A$'nın bir asalı olsun. @lem:intx-ideal-integral lemmasını kullanarak $\mathfrak{p}B \cap A = \mathfrak{p}$ olduğunu gösterin.
3. $\mathfrak{q}$, $B$'nin $\mathfrak{p}B$'yi içeren ve $A \setminus \mathfrak{p}$ ile kesişmeyen idealleri arasında maksimal olsun. $\mathfrak{q}$'nun var olduğunu, asal olduğunu ve $\mathfrak{p}$'nin üstünde bulunduğunu gösterin. Bu, üstte bulunmayı yerelleştirme olmadan ispatlar.
:::

::: exercise exr:intx-compute {level=2 compute=true}
@alg:intx-fibre algoritmasını $30$'dan küçük asallar üzerinde çalıştırın. Bunları dallanan, parçalanan ve atıl olarak sınıflandırın ve parçalanan asalların $\equiv 1 \pmod 4$ olanlar olduğunu kontrol edin. Her parçalanan $p$ asalı için, küçük $r$ kökü için $(p, i - r) = (a + bi)$ olan $a + bi$'yi bulun.
:::

::: exercise exr:intx-lean {level=2 lean=true}
Mathlib'de tam kapalı bir bölge `IsIntegrallyClosed`'dır. Bir tek türlü çarpanlama bölgesinin tam kapalı olduğunu ispatlayın.

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsDomain R] [UniqueFactorizationMonoid R] :
    IsIntegrallyClosed R := by
  sorry
```
:::

::: lean exr:intx-lean
:::
