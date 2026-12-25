---
title: Simons özdeşliği
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/03-scon-simons-identity.md
source_hash: "671fbff0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kararlılık eşitsizliği her test fonksiyonu için geçerlidir. En iyi seçim $M$'nin kendi eğriliğini kullanır ve bunun için $\lvert A \rvert$ için bir denkleme ihtiyacımız vardır. Simons bu denklemi 1968'de buldu [@simons1968]. Bu kısımda $M$, $\mathbb{R}^n$ içinde birim normal alanı $\nu$ olan *minimal* bir hiperyüzeydir.

## Uzayın koordinatlarında türevler

$\mathbb{R}^n$'nin koordinatlarında yapılan bir hesap, hareketli çatılardan kaçınır. $M$ üzerindeki bir $f$ fonksiyonu için

$$ \delta_i f = e_i \cdot \nabla f , \qquad i = 1, \dots, n , $$

olsun; bu, fonksiyonun $M$ boyunca gradyanının $i$'inci bileşenidir. Tekrarlanan bir indis, $1$'den $n$'ye kadar bir toplam demektir. O zaman $\nu_i \delta_i f = 0$ ve $\Delta f = \delta_i \delta_i f$ olur. Şu tanımı yapalım:

$$ A_{ij} = \delta_i \nu_j . $$

$P$ teğet uzay üzerine ortogonal izdüşüm ise $A_{ij} = D_{Pe_i} \nu \cdot e_j = A(Pe_i, Pe_j)$ olur. Demek ki $(A_{ij})$ matrisi simetriktir, teğet yönlerde ikinci temel formdur ve normali sıfırlar: $A_{ij} \nu_j = 0$. Ayrıca $A_{ii} = H = 0$ ve $A_{ij} A_{ij} = \lvert A \rvert^2$ olur.

::: lemma lem:scon-commutator (İki türevin yer değiştirmesi) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
$f \in C^2(M)$ ve bütün $i$, $j$ için

$$ \delta_i \delta_j f - \delta_j \delta_i f = (\nu_i A_{jl} - \nu_j A_{il}) \, \delta_l f . $$ {#eq:scon-commutator}

Ayrıca $\Delta \nu_j = - \lvert A \rvert^2 \nu_j$ ve

$$ \delta_l A_{ij} - \delta_i A_{lj} = \nu_l (A^2)_{ij} - \nu_i (A^2)_{lj} . $$ {#eq:scon-codazzi}
:::

::: proof
$f$ ve $\nu$'yü, normal doğrular üzerinde sabit olacak şekilde $M$'nin bir parçasının bir komşuluğuna genişletelim. O zaman $M$ üzerinde $\delta_j f = \partial_j f$, komşuluğun tamamında da $\nu_l \partial_l f = 0$ olur. Son denklemin türevini alırız ve $M$ üzerinde $\nu_l \partial_j \partial_l f = - \partial_j \nu_l \, \partial_l f = - A_{jl} \delta_l f$ buluruz. $\partial_j f$ fonksiyonunun normal doğrular üzerinde sabit olması gerekmez, bu yüzden

$$ \delta_i \delta_j f = \partial_i \partial_j f - \nu_i \nu_l \partial_l \partial_j f = \partial_i \partial_j f + \nu_i A_{jl} \delta_l f . $$

İlk terim $i$ ve $j$'ye göre simetriktir ve bu, @eq:scon-commutator eşitliğini verir.

$f = \nu_i$ ve $\delta_i \nu_j = \delta_j \nu_i$ ile şunu buluruz:

$$ \Delta \nu_j = \delta_i \delta_i \nu_j = \delta_i \delta_j \nu_i = \delta_j \delta_i \nu_i + \nu_i A_{jl} A_{li} - \nu_j A_{il} A_{li} . $$

Burada $\delta_i \nu_i = H = 0$ ve $\nu_i A_{li} = 0$'dır, bu yüzden sağ taraf $- \lvert A \rvert^2 \nu_j$ olur. Son iddia için $f = \nu_j$ alıp @eq:scon-commutator eşitliğini $l$ ve $i$ indisleriyle kullanalım.
:::

Bir noktada eksenleri $\nu = e_n$ olacak şekilde seçelim. Teğet $a, b, c < n$ indisleri için @eq:scon-codazzi eşitliğinin sağ tarafı $0$'dır. Demek ki $a$, $b$ ve $c$'nin yerlerini değiştirirsek $\delta_c A_{ab}$ değişmez. Bu, Codazzi denklemidir. Şu tanımı yaparız:

$$ \lvert \nabla A \rvert^2 = \sum_{a, b, c < n} (\delta_c A_{ab})^2 \qquad \text{böyle eksenlerde.} $$

Bu, $A$'nın $M$ boyunca türevinin uzunluğunun karesidir.

$\Delta \nu_j = - \lvert A \rvert^2 \nu_j$ denkleminin kendine ait bir anlamı vardır. Sabit bir $e$ vektörü için $w = \nu \cdot e$ fonksiyonu, $e$ yönündeki ötelemenin normal hızıdır ve

$$ \Delta w + \lvert A \rvert^2 w = 0 . $$ {#eq:scon-translation}

Kısım 12.7 bu denklemi kullanır.

## Özdeşlik

::: theorem thm:scon-simons-identity (Simons) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
$\mathbb{R}^n$ içindeki minimal bir hiperyüzey üzerinde

$$ \frac12 \Delta \lvert A \rvert^2 = \lvert \nabla A \rvert^2 - \lvert A \rvert^4 . $$ {#eq:scon-simons}
:::

İspat $A_{ij} \Delta A_{ij}$ ifadesini hesaplar ve türevlerin yerini @lem:scon-commutator yardımıyla değiştirir. $\operatorname{tr} A^4 = (A^2)_{ij} (A^2)_{ij}$ yazarız.

::: proof
*Adım 1.* $A_{ij} \, \Delta A_{ij} = - \lvert A \rvert^4 - 2 \operatorname{tr} A^4$ olduğunu gösterelim. @eq:scon-codazzi gereğince

$$ A_{ij} \Delta A_{ij} = A_{ij} \, \delta_l \delta_l A_{ij} = A_{ij} \, \delta_l \bigl( \delta_i A_{lj} + \nu_l (A^2)_{ij} - \nu_i (A^2)_{lj} \bigr) . $$ {#eq:scon-three-terms}

İkinci terim $0$'dır, çünkü $\delta_l \nu_l = H = 0$ ve $\nu_l \delta_l = 0$'dır. Üçüncü terimde $A_{ij} \nu_i = 0$'dır, bu yüzden yalnızca $\nu_i$'nin türevi kalır. Bu türev $-A_{ij} A_{li} (A^2)_{lj} = - \operatorname{tr} A^4$ verir. İlk terim için @eq:scon-commutator eşitliği $f = A_{lj}$ ile şunu verir:

$$ A_{ij} \, \delta_l \delta_i A_{lj} = A_{ij} \, \delta_i \delta_l A_{lj} + A_{ij} (\nu_l A_{im} - \nu_i A_{lm}) \, \delta_m A_{lj} . $$

Burada $\delta_l A_{lj} = \delta_l \delta_l \nu_j = - \lvert A \rvert^2 \nu_j$'dir, bu yüzden ilk kısım $- A_{ij} \lvert A \rvert^2 A_{ij} = - \lvert A \rvert^4$ olur, çünkü $A_{ij} \nu_j = 0$'dır. İkinci kısımda $\nu_i$'li terim $0$'dır. $\nu_l A_{lj} = 0$ eşitliğinin türevi $\nu_l \, \delta_m A_{lj} = - A_{ml} A_{lj}$ verir. Demek ki ikinci kısım $- A_{ij} A_{im} A_{ml} A_{lj} = - \operatorname{tr} A^4$ olur.

*Adım 2.* $(\delta_l A_{ij}) (\delta_l A_{ij}) = \lvert \nabla A \rvert^2 + 2 \operatorname{tr} A^4$ olduğunu gösterelim. Bir noktada $\nu = e_n$ olan eksenler alalım. O zaman $\delta_n = 0$ olur. $A_{ij} \nu_j = 0$ eşitliğinin türevi, $a, c < n$ için $\delta_c A_{an} = - A_{cj} A_{aj} = - (A^2)_{ac}$ verir. $A_{ij} \nu_i \nu_j = 0$ eşitliğinin türevi $\delta_c A_{nn} = 0$ verir. Demek ki bir indisi $n$ olan elemanların katkısı $2 \sum_{a, c} (A^2)_{ac}^2 = 2 \operatorname{tr} A^4$ olur.

*Adım 3.* Şimdi $\frac12 \Delta \lvert A \rvert^2 = (\delta_l A_{ij}) (\delta_l A_{ij}) + A_{ij} \Delta A_{ij}$ olur ve $\operatorname{tr} A^4$ içeren iki terim birbirini götürür.
:::

Bu eşitliğe **Simons özdeşliği** (Simons' identity) denir. $\mathbb{R}^3$ içindeki bir yüzey için özdeşlik katenoit üzerinde denenebilir (@exr:scon-catenoid-identity).

$\lvert A \rvert^4$ terimi olmasaydı $\lvert A \rvert^2$ fonksiyonu alt harmonik olurdu. Bu terim buna karşı çalışır ve sonucu $\lvert \nabla A \rvert$'nın büyüklüğü belirler. Bir koni üzerinde $\nabla A$'nın bir kısmını biliriz.

::: lemma lem:scon-cone-gradient (Koni üzerinde gradyan) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
$M \subset \mathbb{R}^n \setminus \{0\}$, bütün $\lambda > 0$ için $\lambda M = M$ olan minimal bir hiperyüzey olsun ve $r = \lvert x \rvert$ olsun. O zaman $M$ üzerinde

$$ \lvert A \rvert^2 \, \lvert \nabla A \rvert^2 \ge \frac14 \bigl\lvert \nabla \lvert A \rvert^2 \bigr\rvert^2 + \frac{2}{r^2} \lvert A \rvert^4 . $$ {#eq:scon-cone-gradient}

$A \ne 0$ olan yerlerde bu, $\lvert \nabla A \rvert^2 \ge \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2 + \frac{2}{r^2} \lvert A \rvert^2$ olduğunu söyler.
:::

::: proof
Normal alan her ışın üzerinde sabittir. Demek ki $A(\lambda x) = \lambda^{-1} A(x)$ olur ve $A$'nın radyal yöndeki türevi $- \frac1r A$'dır. Bir $x \in M$ noktasında eksenleri $\nu = e_n$ ve $e_1 = x / r$ olacak şekilde seçelim. Bu ikincisi bir teğet yöndür ve bütün $b$ için $A_{1b} = 0$'dır, çünkü $\nu$ ışın boyunca değişmez.

$a, b, c < n$ olan $\delta_c A_{ab}$ elemanlarını $1$ indislerinin sayısına göre ayıralım. Codazzi denklemi gereğince bir indisi $1$ olan bir eleman, bir radyal türeve eşittir: $\delta_1 A_{bc} = - \frac1r A_{bc}$. İki indis $1$ ise bu $0$'dır. Bir tane $1$ indisi için üç konum vardır, bu yüzden

$$ \lvert \nabla A \rvert^2 = T + \frac{3}{r^2} \lvert A \rvert^2 , \qquad T = \sum_{a, b, c = 2}^{n-1} (\delta_c A_{ab})^2 . $$

Şimdi $\frac12 \delta_c \lvert A \rvert^2 = \sum_{a,b} A_{ab} \, \delta_c A_{ab}$ olur ve burada yalnızca $a, b \ge 2$ katkı verir. $c = 1$ için bu $- \frac1r \lvert A \rvert^2$'dir. $c \ge 2$ için Cauchy-Schwarz eşitsizliği, karelerin $c$ üzerinden toplamını üstten $\lvert A \rvert^2 \, T$ ile sınırlar. Demek ki

$$ \frac14 \bigl\lvert \nabla \lvert A \rvert^2 \bigr\rvert^2 \le \frac{1}{r^2} \lvert A \rvert^4 + \lvert A \rvert^2 \, T = \lvert A \rvert^2 \Bigl( \lvert \nabla A \rvert^2 - \frac{2}{r^2} \lvert A \rvert^2 \Bigr) . $$

$A \ne 0$ olan yerlerde $\nabla \lvert A \rvert^2 = 2 \lvert A \rvert \, \nabla \lvert A \rvert$ olur ve $\lvert A \rvert^2$ ile böleriz.
:::

Sağdaki $2$ sayısı $3 - 1$'dir. Radyal yön $\nabla A$'da üç kez, $\nabla \lvert A \rvert$'da bir kez görünür. Kazanç, Codazzi denklemindeki simetriden gelir.

::: example ex:scon-identity-cone ($S^k \times S^k$ üzerindeki konide özdeşlik)
Burada $c = 2k$ olmak üzere $\lvert A \rvert^2 = \frac{c}{r^2}$'dir ve $M$'nin boyutu $m = 2k + 1$'dir. Bir koninin Laplace operatörü, $r$'nin bir fonksiyonu üzerinde $f'' + \frac{m-1}{r} f'$ olarak etki eder. Demek ki $\frac12 \Delta \lvert A \rvert^2 = \frac{c}{2} \, (6 - 2(m-1)) \, r^{-4} = c \, (4 - m) \, r^{-4}$ olur. Özdeşlik $\lvert \nabla A \rvert^2 = \bigl( c (4 - m) + c^2 \bigr) r^{-4} = 3 c \, r^{-4}$ verir, çünkü $4 - m + c = 3$'tür. Lemmada bu, eşitliğin sağlandığı $T = 0$ durumudur.
:::

::: check chk:scon-simons-identity
1. Birim küre üzerinde $H \ne 0$ olduğu hâlde @eq:scon-translation eşitliğinin orada geçerli olduğunu gösterin. İspat, genel bir $H$ için hangi terimi verir?
2. Bir koni üzerinde neden $\delta_1 A_{1b} = 0$'dır?
3. Bir minimal hiperyüzeyin $\lvert A \rvert$ değeri sabit olsun. @eq:scon-simons eşitliği $\lvert \nabla A \rvert^2$ için ne verir?
:::
