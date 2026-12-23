---
title: "Her metrik için Gauss-Bonnet"
source: content/G8-riemannian-geometry/04-curvature/09-rcur-gauss-bonnet.md
source_hash: "60cfa710"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M$, bağlantılı olsun olmasın, bir Riemann metriği olan kompakt bir yüzey olsun. $dA$ onun alan ölçüsü olsun ve $\chi(M) = V - E + F$, pürüzsüz bir üçgenlemeden (@thm:pou-triangulation) hesaplansın. G4, üçgenlemelerin varlığını ispatsız ifade eder. G3, $\mathbb{R}^3$'teki yüzeyler için $\int K \, dA = 2\pi \chi$ olduğunu ispatladı. Buradaki ispat, yalnızca sürekli olan bir vektör alanı kullanır. Yalıtılmış bir sıfırın indeksi, @def:ggb-index tanımındaki dolanım sayısıdır.

## Bir alanın indeksleri

::: lemma lem:rcur-index-sum ($K$'nin integrali ve indeksler)
$M$ yönlendirilmiş olsun ve $X$, $M$ üzerinde $p_1, \dots, p_k$ sıfırları yalıtılmış olan sürekli bir vektör alanı olsun. O zaman
$$ \int_M K \, dA = 2\pi \sum_{j} \operatorname{ind}_{p_j}(X) . $$ {#eq:rcur-index-sum}
:::

::: proof
$D_1, \dots, D_k$, sıfırların çevresinde pozitif haritalardaki ayrık kapalı diskler olsun ve $M'$, bunların içleri çıkarılmış $M$ olsun. $M'$ kompakt kümesi üzerinde $|X| \ge c > 0$'dır. Birimin bir ayrışımıyla $M'$ üzerinde $|Y - X| < c$ olan pürüzsüz bir $Y$ alanı vardır. Dolayısıyla $M'$ üzerinde $Y \ne 0$'dır ve $X$'ten $Y$'ye doğru parçası $0$'a hiçbir zaman rastlamaz. Demek ki $X$ ile $Y$'nin $\partial D_j$ boyunca dolanım sayısı aynıdır ve $\operatorname{ind}_{p_j}(X)$'tir.

$M'$ üzerinde $e_1 = Y/|Y|$ olsun ve $e_2$, $(e_1, e_2)$'yi pozitif bir ortonormal çatı yapsın. $\alpha = \omega^2_1$ olsun, dolayısıyla $\nabla e_1 = \alpha \, e_2$'dir. @thm:rcur-cartan-second gereğince $d\alpha = \Omega^2_1 = -K \, dA$'dır. Stokes teoremi şunu verir:
$$ \int_{M'} K \, dA = -\int_{\partial M'} \alpha = \sum_j \int_{\partial D_j} \alpha , $$ {#eq:rcur-outside}
burada $\partial D_j$, $D_j$'nin sınırı olarak yönlendirilmiştir.

$D_j$'nin bir komşuluğu üzerinde $(f_1, f_2)$, Gram-Schmidt adımlarının haritanın çatısından yaptığı pozitif ortonormal çatı olsun. $\beta = \langle \nabla f_1, f_2 \rangle$ olsun. $\partial D_j$ boyunca $e_1 = \cos\psi \, f_1 + \sin\psi \, f_2$ yazın. O zaman $\nabla e_1 = (d\psi + \beta) e_2$, dolayısıyla $\alpha = \beta + d\psi$'dir. Bir kez dolanıldığında $\psi$, $2\pi \operatorname{ind}_{p_j}(X)$ kadar artar. İndeks haritanın çatısıyla tanımlanır, ama bu adımlar o çatıyı, çatılar içinden geçerek, $(f_1, f_2)$'ye deforme eder. Ayrıca $\int_{\partial D_j} \beta = \int_{D_j} d\beta = -\int_{D_j} K \, dA$'dır. Dolayısıyla @eq:rcur-outside eşitliğinin sağ tarafı $\sum_j \big( 2\pi \operatorname{ind}_{p_j}(X) - \int_{D_j} K \, dA \big)$'dır. $D_j$ üzerindeki integralleri sol tarafa geçirin.
:::

Sol taraf $X$'i, sağ taraf ise metriği içermez. Demek ki tek bir iyi alan bütün metrikler için değeri verir.

## Bir üçgenleme üzerinde bir alan

::: lemma lem:rcur-triangulation-field ($V + E + F$ sıfırı olan bir alan)
$M$, pürüzsüz bir üçgenlemesi olan, yönlendirilmiş kompakt bir yüzey olsun. $M$ üzerinde, sıfırları köşeler, kenarların orta noktaları ve üçgenlerin merkezleri olan ve bunlardaki indeksleri sırasıyla $1$, $-1$ ve $1$ olan sürekli bir vektör alanı vardır.
:::

::: proof
$\lambda_0, \lambda_1, \lambda_2$, bir $T$ üçgeni üzerindeki barisentrik koordinatlar olsun ve şu alanı alın:
$$ \lambda_i' = \lambda_i \, (s - \lambda_i) , \qquad s = \lambda_0^2 + \lambda_1^2 + \lambda_2^2 . $$ {#eq:rcur-replicator}
$\lambda_0 + \lambda_1 + \lambda_2 = 1$ olduğundan üç sağ tarafın toplamı $0$'dır. $\lambda_0 = 0$ kenarı üzerinde $\lambda_0' = 0$'dır. Dolayısıyla alan orada kenara teğettir ve yalnızca $\lambda_1$ ile $\lambda_2$'ye bağlıdır. Üçgenleme her kapalı üçgen üzerinde pürüzsüz bir $h_T$ gömmesidir ve iki üçgen ortak bir kenar üzerinde aynı dönüşümü verir. Dolayısıyla $dh_T(\lambda')$ alanları ortak kenarlar üzerinde uyuşur ve $M$ üzerinde sürekli bir $X$ alanı oluşturur. Bir sıfırda her $\lambda_i$, $0$ ya da $s$'dir. Dolayısıyla $\lambda_i \ne 0$ olanların hepsi eşittir ve sıfırlar lemmanın noktalarıdır.

Şimdi bir sıfırın çevresinde, sıfırın $0$'da olduğu pozitif bir harita alın ve $r(x)/|x| \to 0$ olan bir $r(x)$ terimi için $o$ yazın.

*Bir köşe.* Köşe $\lambda_0 = 1$ olsun. Yakınında $i = 1, 2$ için $\lambda_i' = \lambda_i + o$'dur. $x = h_T(\lambda)$ ile köşedeki her üçgen üzerinde $X = x + o$ elde ederiz. Dolayısıyla $X$, $x$ alanı gibi döner ve indeks $1$'dir.

*Bir merkez.* $\lambda_i = \frac{1}{3} + \epsilon_i$ için $\sum_i \epsilon_i = 0$, $s = \frac{1}{3} + o$ ve $\epsilon_i' = -\frac{1}{3} \epsilon_i + o$'dur. Dolayısıyla $X = -\frac{1}{3} x + o$'dur ve indeks yine $1$'dir.

*Bir orta nokta.* $t = \lambda_0$ ve $q = \frac{1}{2} (\lambda_1 - \lambda_2)$ olsun. O zaman $s = \frac{1}{2} - t + o$'dur ve
$$ t' = \tfrac{1}{2} t + o , \qquad q' = -\tfrac{1}{2} q + o . $$ {#eq:rcur-saddle}
Haritayı, kenarın $0$'daki yönü $(1, 0)$ olacak ve iki üçgen üzerinde $x = q \, (1, 0) + t \, (a_\pm, b_\pm) + o$ olacak biçimde seçin. Üçgenler kenarın iki yanındadır, dolayısıyla $b_+ > 0 > b_-$ alabiliriz. O zaman
$$ X = \big( {-\tfrac{1}{2}} x_1 + a_\pm t , \; \tfrac{1}{2} x_2 \big) + o , \qquad t = x_2 / b_\pm + o . $$
$a_\pm$ yerine $\tau a_\pm$ koyun ve $\tau$, $1$'den $0$'a gitsin. Ana kısım her $\tau$ için yalnızca $x = 0$'da sıfır olur. Dolayısıyla $X$'in indeksi $(-x_1, x_2)$'nin indeksidir, yani $-1$'dir.
:::

::: theorem thm:rcur-gauss-bonnet (Bir Riemann metriği için Gauss-Bonnet teoremi)
Kompakt bir $M$ yüzeyi üzerindeki her Riemann metriği için
$$ \int_M K \, dA = 2\pi \chi(M) . $$ {#eq:rcur-gauss-bonnet}
:::

::: proof
$M$'nin bir yönlendirmesi varsa iki lemmayı da kullanın: indekslerin toplamı $V - E + F$'dir. Yoksa $\pi \colon \tilde{M} \to M$, $\pi^* g$ metriğiyle yönlendirme çift örtüsü olsun (@prop:stk-double-cover). Kompakt ve yönlendirilmiştir ve $\pi$, ikiye bir olan bir yerel izometridir. Dolayısıyla $\int_{\tilde{M}} K \, dA = 2 \int_M K \, dA$'dır. $M$'nin her üçgeninin, kenarının ve köşesinin tam olarak iki yükseltmesi vardır, dolayısıyla $\chi(\tilde{M}) = 2 \chi(M)$'dir.
:::

Demek ki $V - E + F$ bütün üçgenlemeler için, $\int K \, dA$ da bütün metrikler için aynıdır. Her yerde $K > 0$ olan bir yüzey için $\chi > 0$'dır. Bir simit üzerindeki bir metrik için ya her yerde $K = 0$'dır ya da $K$ iki işareti de alır.

## Uzaya sığmayan bir simit

::: example ex:rcur-torus ($\mathbb{R}^3$'te bir yüzey olmayan bir simit)
$\mathbb{R}^2 / (2\pi \mathbb{Z})^2$ simidi üzerinde $u = \frac{1}{4} \cos x \cos y$ ile $g = e^{2u} (dx^2 + dy^2)$ olsun. @prop:rcur-conformal gereğince, düz metriğin Laplasyeniyle, $K \, dA = -\Delta u \, dx \, dy = \frac{1}{2} \cos x \cos y \, dx \, dy$'dir. $|\cos|$'un bir periyot üzerindeki integrali $4$'tür, dolayısıyla $|K|$'nin integrali $8$'dir. $K > 0$ olan parçalar $+4$, $K < 0$ olan parçalar $-4$ verir (@fig:rcur-gauss-bonnet).

$\mathbb{R}^3$'teki kompakt bağlantılı bir yüzeyin dış birim normali vardır (@thm:stk-jordan-brouwer) ve yüzeyin $K > 0$ olan parçası üzerinde $\int K \, dA \ge 4\pi = 12.566$'dır. Gerçekten de bir $v$ birim vektörü için $\langle x, v \rangle$ en büyük değerini $x$'te alsın. $s > 0$ olan $x + sv$ noktaları dışarıdadır, dolayısıyla $v$, $x$'teki dış normaldir ve orada $K \ge 0$'dır. Demek ki $K \ge 0$ olan noktalardaki normaller $S^2$'yi doldurur. $K$'nin integrali, normal dönüşümü altındaki görüntünün alanından küçük değildir ve $K = 0$ olan noktalar @thm:pou-sard gereğince $0$ alanını verir. Demek ki simidimiz $\mathbb{R}^3$'teki hiçbir pürüzsüz yüzeye izometrik değildir.
:::

::: figure fig:rcur-gauss-bonnet {fig=g8-rcur-gauss-bonnet width=1.0}
@ex:rcur-torus içindeki simit. (a) Kenarı $2\pi$ olan kare üzerinde $K$ eğriliği; koyu parçalarda pozitif, açık parçalarda negatiftir. (b) $K$'nin, $K > 0$ olan parça üzerindeki ve $K < 0$ olan parça üzerindeki integrali ve $0$ olan toplam. Kesikli çizgi $4\pi$'dir; bu, $\mathbb{R}^3$'teki pürüzsüz kompakt bir yüzey için birincisinin alabileceği en küçük değerdir.
:::

::: algorithm alg:rcur-gauss-bonnet ($K$'nin integrali)
Girdi: bir haritanın bir dikdörtgeni üzerinde bir $g$ metriği ve bir $n$ sayısı.

1. Dikdörtgendeki bir ızgaranın $n^2$ orta noktasını alın.
2. Her noktada $K \sqrt{\det g} = R_{1221} / \sqrt{\det g}$ sayısını @alg:rcur-riemann ile hesaplayın.
3. Bu sayıların toplamı çarpı bir hücrenin alanını döndürün.
:::

Bu, paketin `Total` fonksiyonudur. Bir küre için, her stereografik haritadan biri olmak üzere, her birinde kutupsal koordinatlarla iki disk gerekir (`TotalDisc`). Simit üzerindeki on metrik için toplam, en çok $4 \cdot 10^{-16}$ hatayla, $0$'dır. Küre üzerindeki on metrik için $12.566371$'dir; bu, $4\pi$'dir.

::: check chk:rcur-gauss-bonnet
1. $\mathbb{R}P^2$ üzerindeki her metrik için $\int K \, dA$'yı bulun.
2. Teoreme göre hangi kompakt bağlantılı yüzeylerin her yerde $K < 0$ olan bir metriği olabilir?
3. @lem:rcur-triangulation-field lemmasını bir dörtyüzlünün yüzeyi üzerinde kontrol edin: her indeksten kaç sıfır vardır?
:::
