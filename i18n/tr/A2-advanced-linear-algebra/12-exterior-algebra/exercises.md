---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/12-exterior-algebra/exercises.md
source_hash: "d41f7959"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:wedge-compute {level=1}
$\Lambda F^4$ içinde $e_S$ tabanıyla çalışın.

1. $(e_1 + e_2) \wedge (e_3 - e_4)$'ü $\Lambda^2 F^4$'ün tabanında yazın.
2. $(e_1 + 2e_3) \wedge (e_2 + e_3) \wedge (e_1 - e_4)$'ü $\Lambda^3 F^4$'ün tabanında yazın.
3. $(e_1 + e_2) \wedge (e_1 \wedge e_2 + e_3 \wedge e_4)$'ü bulun.
:::

::: exercise exr:wedge-alternating-check {level=1}
Aşağıdaki dönüşümlerden hangileri çok doğrusaldır ve çok doğrusal olanlardan hangileri alternedir? Alterne olmayan bir dönüşüm için bunu gösteren argümanlar verin.

1. $F^2 \times F^2$ üzerinde $(u, v) \mapsto u_1 v_2 - u_2 v_1$.
2. $F = \mathbb{R}$ olmak üzere $F^2 \times F^2$ üzerinde $(u, v) \mapsto u_1 v_2 + u_2 v_1$.
3. $n \times n$ matris ikilileri üzerinde $(A, B) \mapsto AB - BA$.
4. $(\mathbb{R}^3)^3$ üzerinde $(u, v, w) \mapsto u \times (v \times w)$.
5. Gerçek polinom ikilileri üzerinde $(p, q) \mapsto p\, q' - p'\, q$; burada $p'$ türevdir.
:::

::: exercise exr:wedge-dims {level=1}
$\dim V = 6$ olsun.

1. $k = 0, \dots, 6$ için $\dim \Lambda^k V$'yi ve $\dim \Lambda V$'yi bulun. $\Lambda^k V$ hangi $k$ için en büyüktür?
2. $\dim S^2 V$'yi ve $\dim S^3 V$'yi bulun.
3. $\dim V \otimes V = \dim S^2 V + \dim \Lambda^2 V$ olduğunu kontrol edin.
:::

::: exercise exr:wedge-independence-test {level=1}
$\mathbb{R}^4$ içinde $v_1 = (1, 0, 1, 0)$ ve $v_2 = (0, 1, 0, 1)$ olsun.

1. $\omega = v_1 \wedge v_2$'yi hesaplayın.
2. @cor:wedge-span sonucunu kullanarak $(1, 1, 1, 1)$'in ve $(1, 1, 0, 0)$'ın $v_1$ ile $v_2$'nin germesinde olup olmadığına karar verin.
:::

::: exercise exr:wedge-cauchy-binet-compute {level=1}
$A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \end{bmatrix}$ ve $B = \begin{bmatrix} 2 & 1 \\ 0 & 1 \\ 1 & 3 \end{bmatrix}$ olsun. $\det(AB)$'yi doğrudan ve @eq:wedge-cauchy-binet eşitliğiyle hesaplayın. Formül $\det(BA)$ için ne verir?
:::

::: exercise exr:wedge-planes-meet {level=2}
$U$ ve $W$, $V$'nin boyutları $k$ ve $l$ olan alt uzayları, $\omega_U$ ve $\omega_W$ de $U$'nun ve $W$'nin birer tabanının kama çarpımları olsun.

1. $U \cap W = 0$ eşitliğinin ancak ve ancak $\omega_U \wedge \omega_W \ne 0$ ise sağlandığını ispatlayın.
2. $F^4$ içinde $e_1 + e_2$ ve $e_3 + e_4$'ün gerdiği $U$ düzleminin, $e_1 + e_3$ ve $e_2 + e_4$'ün gerdiği düzlemle sıfırdan farklı bir vektörde kesişip kesişmediğine karar verin; aynısını $e_1$ ve $e_3$'ün gerdiği düzlem için de yapın.
3. $F^4$ içinde $U$ ile sıfırdan farklı bir vektörde kesişen düzlemlerin Plücker koordinatlarının tek bir doğrusal denklemi sağladığını gösterin ve bu denklemi bulun.
:::

::: exercise exr:wedge-lagrange {level=2}
1. $u, v \in \mathbb{R}^n$ için @eq:wedge-lagrange Lagrange özdeşliğini iki tarafı açarak ispatlayın.
2. Buradan $|\langle u, v \rangle| \le |u|\, |v|$ Cauchy-Schwarz eşitsizliğini ve eşitliğin ancak ve ancak $u$ ile $v$ bağımlı ise sağlandığını çıkarın.
3. $n = 3$ için $|u \times v|^2 = |u|^2 |v|^2 - \langle u, v \rangle^2$ olduğunu çıkarın.
:::

::: exercise exr:wedge-hodge-r4 {level=2}
$V = \mathbb{R}^4$ standart iç çarpım ve standart yönelimle verilsin.

1. İki elemanlı altı $S$ kümesi için $\star e_S$'yi bulun.
2. $\Lambda^2 \mathbb{R}^4$ üzerinde $\star \star = \mathrm{id}$ olduğunu gösterin ve $\star$'ın $1$ ve $-1$ özdeğerlerine ait iki özuzayının birer tabanını bulun.
3. $\omega \in \Lambda^2 \mathbb{R}^4$ için $\omega \wedge \omega = \langle \omega, \star \omega \rangle \, \mathrm{vol}$ olduğunu gösterin. Buradan $\star \omega = \omega$ olan sıfırdan farklı bir $\omega$'nın ayrışabilir olmadığını çıkarın.
:::

::: exercise exr:wedge-symmetric-construction {level=2}
$B_k$, $V^{\otimes k}$'nın, birbirinden iki çarpanın yer değiştirmesiyle ayrılan iki saf tensörün farklarının gerdiği alt uzayı olsun.

1. $v_1 \cdots v_k$, $v_1 \otimes \dots \otimes v_k$'nın sınıfı olarak alındığında $V^{\otimes k} / B_k$'nın $V$'nin bir simetrik kuvveti olduğunu ispatlayın.
2. $V = F^2$ ve $k = 2$ için $B_2$'nin bir tabanını bulun ve $\dim V^{\otimes 2} / B_2 = 3$ olduğunu kontrol edin.
:::

::: exercise exr:wedge-plucker-proof {level=2}
@thm:wedge-decomposable teoreminin ispatını tamamlayın. Katsayıları $p_{ji} = -p_{ij}$ ve $p_{ii} = 0$ ile genişletin ve $R(a, b, c, d) = p_{ab}\, p_{cd} - p_{ac}\, p_{bd} + p_{ad}\, p_{bc}$ olarak tanımlayın.

1. $\omega = u \wedge v$ için $R(a, b, c, d)$'nin on iki teriminin ikişer ikişer birbirini götürdüğünü gösterin.
2. $R$'nin dört indisi permüte edildiğinde $R$'nin permütasyonun işaretiyle çarpıldığını gösterin.
3. Bütün bağıntılar sağlansın, $p_{ab} = 1$ olsun ve $u$ ile $v$ ispattaki gibi olsun. $u \wedge v = \omega$ olduğunu gösterin.
4. $a < b < c < d$ için $\omega \wedge \omega$ içinde $e_a \wedge e_b \wedge e_c \wedge e_d$'nin katsayısının $2 R(a, b, c, d)$ olduğunu gösterin.
:::

::: exercise exr:wedge-inner-proof {level=2}
@prop:wedge-inner önermesinin ispatını ayrıntılı yazın. $B$ formunun simetrik olduğunu, $B(e_S, e_T)$'nin $S = T$ için 1, diğer durumlarda 0 olduğunu gösterin ve $B$'nin pozitif tanımlı olduğu sonucuna varın.
:::

::: exercise exr:wedge-hodge-unique {level=2}
$\gamma \in \Lambda^{n-k} V$ ve her $\alpha \in \Lambda^k V$ için $\alpha \wedge \gamma = 0$ olsun. $\gamma = 0$ olduğunu ispatlayın ve buradan @prop:wedge-hodge-exists önermesinin teklik iddiasını çıkarın.
:::

::: exercise exr:wedge-lean-finrank {level=2 lean=true}
Mathlib'de dış kuvvet `⋀[R]^n M` ile gösterilir ve `exteriorPower.finrank_eq`, bunun `finrank` değerinin `(finrank R M).choose n` olduğunu söyler.

1. Lean'de `Module.finrank ℚ (⋀[ℚ]^2 (Fin 4 → ℚ)) = 6` önermesini ifade edin ve ispatlayın.
2. Bu, @thm:wedge-basis teoreminin hangi iddiasını kontrol eder?
:::

::: lean exr:wedge-lean-finrank
:::

::: exercise exr:wedge-lean-dependent {level=2 lean=true}
Mathlib'de $v : \iota \to M$ vektörlerinin alterne bir dönüşümü, `M [⋀^ι]→ₗ[R] N` tipinin bir terimidir. `AlternatingMap.map_linearDependent` lemmasını bulun ve şunu ispatlamak için kullanın: `f : M [⋀^Fin 3]→ₗ[ℚ] N` ve `¬ LinearIndependent ℚ v` ise `f v = 0` olur. Bu, @prop:wedge-alternating-rules önermesinin hangi maddesidir?
:::

::: lean exr:wedge-lean-dependent
:::

::: exercise exr:wedge-go-volume {level=2 compute=true}
`examples/A2/exterior` paketini kullanın.

1. $\mathbb{R}^5$'ten rastgele üç vektör seçen ve `Norm(WedgeVectors(u, v, w))` ile `GramVolume(u, v, w)`'yi karşılaştıran bir test yazın. Elemanları 1 büyüklüğünde olan vektörler için ve elemanları $10^6$ büyüklüğünde olan vektörler için fark ne kadar büyüktür?
2. $\mathbb{R}^4$'ten rastgele iki vektör seçin ve `PluckerRelation`'ı bunların Plücker koordinatlarında hesaplayın. Sonuç 0 olmalıdır; 0'dan ne kadar uzaktır?
:::

::: exercise exr:wedge-n-minus-one {level=3}
$\dim V = n$ olsun. $\Lambda^{n-1} V$'nin her elemanının ayrışabilir olduğunu ispatlayın. ($n = 3$ için bu, uzaydaki her 2-vektörün iki vektörün kama çarpımı, dolayısıyla bir paralelkenar olduğunu söyler.) İpucu: $\omega \in \Lambda^{n-1} V$ için $\varphi_\omega$, $v \wedge \omega = \varphi_\omega(v)\, e_1 \wedge \dots \wedge e_n$ olan doğrusal form olsun. $\omega \mapsto \varphi_\omega$'nın bir $\Lambda^{n-1} V \to V^*$ izomorfizması olduğunu gösterin.
:::

::: exercise exr:wedge-charpoly {level=3}
$A$, $n \times n$ bir matris olsun.

1. $C_k(A)$'nın köşegen elemanlarının $\det A[S, S]$ esas minörleri olduğunu, dolayısıyla $\operatorname{tr} C_k(A)$'nın bunların toplamı olduğunu gösterin.
2. $C_0(A) = [1]$ olmak üzere $\det(tI - A) = \sum_{k=0}^{n} (-1)^k \operatorname{tr} C_k(A) \; t^{n-k}$ olduğunu ispatlayın.
3. $A$, köşegeni $\lambda_1, \dots, \lambda_n$ olan üçgen bir matris ise $\operatorname{tr} C_k(A)$'nın, $k$ elemanlı $S$ kümeleri üzerinden alınan $\lambda_{s_1} \cdots \lambda_{s_k}$ çarpımlarının toplamı olduğunu gösterin.
:::

::: exercise exr:wedge-compound-det {level=3}
$A$, karmaşık $n \times n$ bir matris ve $1 \le k \le n$ olsun. $\det C_k(A) = (\det A)^{\binom{n-1}{k-1}}$ olduğunu ispatlayın. Bunu @fig:wedge-compound içindeki resim üzerinde kontrol edin. İpucu: @thm:inv-triangularization gereğince $T$ üst üçgen olmak üzere $A = P T P^{-1}$ yazılabilir ve $C_k$ çarpımlara uyar. $S$ kümeleri sözlük sırasına dizildiğinde $C_k(T)$'nin üst üçgen olduğunu gösterin.
:::

::: exercise exr:wedge-forms-r3 {level=4 source=flanders1963}
$\mathbb{R}^3$ üzerinde $k$. dereceden bir diferansiyel form, katsayıları pürüzsüz fonksiyonlar olan, $\Lambda^k (\mathbb{R}^3)^*$ elemanlarından oluşan bir $\omega(x) = \sum_S f_S(x)\, dx_S$ alanıdır; dış türev de $d\omega = \sum_S \sum_i \partial_i f_S \, dx_i \wedge dx_S$'dir. Flanders'ın kitabının ilk bölümlerini okuyun ve şunları gösterin:

1. $f\, dx_1 + g\, dx_2 + h\, dx_3 \leftrightarrow (f, g, h)$ eşlemesi ve Hodge yıldızı altında, 0, 1 ve 2. dereceden formlar üzerinde $d$ sırasıyla gradyan, rotasyonel ve diverjans olur.
2. Her form için $d(d\omega) = 0$'dır ve bu, $\operatorname{curl} \operatorname{grad} = 0$ ve $\operatorname{div} \operatorname{curl} = 0$ eşitliklerini verir.
:::

## Konuşalım

- $\mathbb{R}^3$ içinde $u \wedge v$'nin neden $u \times v$ vektörel çarpımıyla aynı bilgiyi taşıdığını ve $\mathbb{R}^4$ içinde neden yalnızca kama çarpımının anlamlı olduğunu bir arkadaşınıza açıklayın. @fig:wedge-hodge içindeki resmi ve @pit:wedge-cross-only-3 uyarısını kullanın.
- A1 determinantı üç kuralla tanımladı ve çarpım kuralını elemanter matrislerle ispatladı. Bu bölüm onu $\Lambda^n V$ üzerindeki etkisiyle tanımladı. Hangi tanımı önce öğreteceğinizi ve her birinin neyi kolaylaştırdığını tartışın.
- Küçük proje: @fig:wedge-projections içindeki gibi, uzaydaki bir paralelkenarın ve üç gölgesinin kâğıttan bir modelini yapın ve $|u \wedge v|^2 = \sum_{i<j} p_{ij}^2$ eşitliğini bir cetvelle kontrol edin.
