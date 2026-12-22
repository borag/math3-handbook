---
title: Çözümler
source: content/A1-linear-algebra/09-markov-graphs-odes/solutions.md
source_hash: "5b3fab36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mk-chains
1. İlk matris stokastik değildir: ikinci sütununun toplamı $0.8$'dir. İkincisi stokastiktir. Durağan durumu, $q_1 + q_2 = 1$ ile birlikte $-0.4q_1 + 0.3q_2 = 0$ denklemini sağlar, yani $\mathbf{q} = (3/7, 4/7)$.
2. @eq:mk-expansion gereğince hata $0.9^k$ gibi azalır. $0.9^k \le 10^{-6}$ koşulundan $k \ge \ln 10^{-6}/\ln 0.9 \approx 131$ bulunur, yani yaklaşık 131 adım gerekir. Başlangıca göre bu sayı biraz az ya da çok olabilir.
3. @thm:stochastic-eigenvalue gereğince her özdeğer için $|\lambda| \le 1$ olur.
:::

::: answer chk:mk-pagerank
1. Her sütunda, diğer iki sayfanın yerlerinde $\tfrac12$, köşegende 0 vardır: $M = \tfrac12(J - I)$. Simetri nedeniyle $\mathbf{r} = (\tfrac13, \tfrac13, \tfrac13)$, $M$'nin bir durağan durumudur. $J\mathbf{r} = \mathbf{1}$ olduğundan her $\alpha$ için $G$'nin de durağan durumudur.
2. $\alpha = 0$ için $G = J/n$ olur, yani bütün elemanları $1/n$ olan matris. Durağan durumu $\mathbf{1}/n$'dir ve zincir her başlangıçtan ona tek adımda ulaşır.
3. $\alpha = 1$ için $G = M$ olur ve @ex:mk-four-pages içindeki gibi $M$'nin bütün kuvvetlerinde sıfır elemanlar olabilir. O zaman @thm:perron-positive uygulanmaz. Durağan durum tek olmayabilir, zincir de yakınsamayabilir.
:::

::: answer chk:lap-laplacian
1. $L = \begin{bmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{bmatrix}$. $(1, 1, 1)$, $(1, 0, -1)$ ve $(1, -2, 1)$ vektörleri sırasıyla 0, 1 ve 3 için özvektördür. Yani özdeğerler 0, 1 ve 3'tür.
2. Sıfırlık $10 - 7 = 3$ olduğundan, @thm:laplacian-components gereğince çizgenin 3 bileşeni vardır.
3. $\ell_{ii}$ köşegen elemanı $i$ köşesinin derecesidir. Her ayrıt, iki ucunun derecesine 1 ekler. Bu yüzden derecelerin toplamı ayrıt sayısının iki katıdır.
:::

::: answer chk:dyn-odes
1. Denklemler ayrıdır: $x_1' = 2x_1$ ve $x_2' = -x_2$. Buradan $\mathbf{x}(t) = (3e^{2t}, 4e^{-t})$ olur.
2. İki özdeğer de gerçek ve negatiftir, bu yüzden faz portresi kararlı bir düğümdür. $e^{-5t}$ içeren terim önce söner. Bu yüzden çözümler, yavaş olan $-2$ özdeğerinin özdoğrusu boyunca gelir.
3. $\mathbf{x} = (y, y')$ ile $A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$ bulunur ve özdeğerleri $\pm i$'dir. Faz portresi bir merkezdir: çözümler çemberler boyunca dolanır.
:::

::: answer chk:dyn-exp
1. $e^{tA} = \begin{bmatrix} e^{2t} & 0 \\ 0 & e^{-3t} \end{bmatrix}$. İkinci matris için $A^2 = 0$ olduğundan $e^{tA} = I + tA = \begin{bmatrix} 1 & 0 \\ t & 1 \end{bmatrix}$ olur.
2. Sıfır matris için serinin yalnızca ilk terimi kalır, yani $e^0 = I$. $(tI)^k = t^kI$ olduğundan seri $e^{tI} = e^tI$ verir.
3. @thm:exp-diagonal gereğince $e^{tA} = Se^{tD}S^{-1}$ olur, dolayısıyla $\det e^{tA} = \det e^{tD} = e^{t\lambda_1} \cdots e^{t\lambda_n} = e^{t(\lambda_1 + \dots + \lambda_n)} = e^{t\operatorname{tr} A}$.
:::

::: answer chk:dyn-stability
1. İz $-5$, determinant $6 - 2 = 4$'tür. Bu yüzden özdeğerler $-1$ ve $-4$'tür. İkisi de negatif olduğundan sistem kararlıdır. $|-4| > 1$ olduğundan yineleme kararlı değildir.
2. Euler adımı $1 - 4h$ ile çarpar ve $|1 - 4h| < 1$ koşulu ancak ve ancak $0 < h < 0.5$ ise sağlanır.
3. Determinant negatiftir, yani özdeğerler gerçek ve ters işaretlidir: faz portresi bir eyerdir. Burada özdeğerler 2 ve $-3$'tür.
:::

## Alıştırmalar

::: solution exr:mk-steady-two
1. Özdeğerler 1 ve $0.8 + 0.7 - 1 = 0.5$'tir. Durağan durum $-0.2q_1 + 0.3q_2 = 0$ denklemini sağlar, yani $\mathbf{q} = (0.6, 0.4)$.
2. Özdeğerler 1 ve $0.25$'tir ve $-0.5q_1 + 0.25q_2 = 0$ denkleminden $\mathbf{q} = (\tfrac13, \tfrac23)$ çıkar.
3. Özdeğerler 1 ve $0.6$'dır ve durağan durum $(1, 0)$'dır: 1. durum bütün kütlesini korur, 2. durum her adımda $\%40$'ını ona kaptırır.

Üç zincir de her başlangıçtan yakınsar, çünkü her durumda ikinci özdeğerin büyüklüğü 1'den küçüktür ve @eq:mk-expansion uygulanır. İlk ikisi düzenlidir. Üçüncüsü düzenli değildir, çünkü her kuvvetinde 2. satır, 1. sütun elemanı 0'dır. Yine de yakınsar.
:::

::: solution exr:mk-weather-days
$\mathbf{x}_0 = (0, 0, 1)$ için $\mathbf{x}_1 = P\mathbf{x}_0 = (0.3, 0.2, 0.5)$ bulunur, bu $P$'nin üçüncü sütunudur. Sonra $\mathbf{x}_2 = P\mathbf{x}_1 = (0.42, 0.28, 0.30)$ olur. Formülle, $\mathbf{x}_0 - \mathbf{q} = (-\tfrac12, -\tfrac13, \tfrac56)$ olur. Buradan $\mathbf{q} + 0.4(\mathbf{x}_0 - \mathbf{q}) = (0.3, 0.2, 0.5)$ ve $\mathbf{q} + 0.16(\mathbf{x}_0 - \mathbf{q}) = (0.42, 0.28, 0.30)$ bulunur. Öbür gün havanın güneşli olma olasılığı $0.42$'dir.
:::

::: solution exr:dyn-solve-two
1. Özdeğerler 3 ve 1'dir, özvektörler $(1, 1)$ ve $(1, -1)$'dir. $(2, 0) = (1, 1) + (1, -1)$ olduğundan çözüm $\mathbf{x}(t) = e^{3t}(1, 1) + e^t(1, -1) = (e^{3t} + e^t,\ e^{3t} - e^t)$ olur. Kontrol: $\mathbf{x}' = (3e^{3t} + e^t,\ 3e^{3t} - e^t)$ ve $A\mathbf{x}$ aynısını verir.
2. İz $-7$, determinant 10'dur, bu yüzden özdeğerler $-2$ ve $-5$'tir. $A + 2I = \begin{bmatrix} -2 & 2 \\ 1 & -1 \end{bmatrix}$ matrisi $(1, 1)$'i, $A + 5I = \begin{bmatrix} 1 & 2 \\ 1 & 2 \end{bmatrix}$ matrisi $(2, -1)$'i verir. $c_1(1, 1) + c_2(2, -1) = (0, 3)$ denkleminden $c_1 = 2$ ve $c_2 = -1$ bulunur. Böylece $\mathbf{x}(t) = 2e^{-2t}(1, 1) - e^{-5t}(2, -1) = (2e^{-2t} - 2e^{-5t},\ 2e^{-2t} + e^{-5t})$ olur ve $t = 0$'da $(0, 3)$'tür.
:::

::: solution exr:lap-star
$1 \to 2$, $1 \to 3$ ve $1 \to 4$ ayrıtlarıyla,
$$ B = \begin{bmatrix} -1 & 1 & 0 & 0 \\ -1 & 0 & 1 & 0 \\ -1 & 0 & 0 & 1 \end{bmatrix}, \qquad L = \begin{bmatrix} 3 & -1 & -1 & -1 \\ -1 & 1 & 0 & 0 \\ -1 & 0 & 1 & 0 \\ -1 & 0 & 0 & 1 \end{bmatrix} . $$
$B$'nin 1. sütununun kendisiyle iç çarpımı 3, 2. sütunla iç çarpımı $-1$'dir. 2. sütunun kendisiyle iç çarpımı 1, 3. sütunla iç çarpımı 0'dır. Öbür ikililer de benzerdir, bu yüzden $B^{\mathsf T}B = L$ olur. Çizge bağlantılıdır, bu yüzden $N(L)$, $\mathbf{1}$ vektörünün doğrusudur. Ayrıca $L(0, 1, -1, 0) = (0, 1, -1, 0)$ ve $L(3, -1, -1, -1) = (12, -4, -4, -4)$ olduğundan bunlar 1 ve 4 için özvektörlerdir. $(0, 1, 0, -1)$ vektörü 1 için ikinci bir özvektördür. Özdeğerler 0, 1, 1 ve 4'tür ve toplamları $\operatorname{tr} L = 6$'dır.
:::

::: solution exr:dyn-exp-compute
1. @ex:dyn-exp-examples gereğince $\begin{bmatrix} e^{2t} & 0 \\ 0 & e^{-t} \end{bmatrix}$.
2. Matrisin karesi 0'dır, bu yüzden $e^{tA} = I + tA = \begin{bmatrix} 1 & 2t \\ 0 & 1 \end{bmatrix}$.
3. Matris $3J$'dir, bu yüzden $e^{tA} = e^{(3t)J} = \begin{bmatrix} \cos 3t & -\sin 3t \\ \sin 3t & \cos 3t \end{bmatrix}$ olur, yani $3t$ açısıyla dönme.
4. Matris, $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ile $3I + N$'dir. Bu yüzden @ex:dyn-exp-examples gereğince $e^{tA} = e^{3t}\begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$ olur.
:::

::: solution exr:mk-population
$P$'nin $j$. sütunu, $j$ şirketinin müşterilerinin nereye gittiğini listeler:
$$ P = \begin{bmatrix} 0.8 & 0.1 & 0.1 \\ 0.1 & 0.8 & 0.4 \\ 0.1 & 0.1 & 0.5 \end{bmatrix} . $$
$(P - I)\mathbf{q} = \mathbf{0}$ denkleminin ilk iki satırı $-0.2q_1 + 0.1q_2 + 0.1q_3 = 0$ ve $0.1q_1 - 0.2q_2 + 0.4q_3 = 0$ olur. İlki $q_2 + q_3 = 2q_1$ verir. $q_2 = 2q_1 - q_3$ değerini ikinciye koyun: $-3q_1 + 6q_3 = 0$, yani $q_3 = q_1/2$ ve $q_2 = 3q_1/2$. Toplam 1 olacak şekilde $\mathbf{q} = (\tfrac13, \tfrac12, \tfrac16)$ bulunur. $P$'nin bütün elemanları pozitiftir, bu yüzden @thm:perron-positive gereğince bugünkü paylar ne olursa olsun paylar $\mathbf{q}$'ya yaklaşır. Öbür özdeğerler $0.7$ ve $0.4$'tür, bu yüzden hata her yıl yaklaşık $\%30$ küçülür.
:::

::: solution exr:lap-path-cycle
1. $L = \begin{bmatrix} 1 & -1 & 0 & 0 \\ -1 & 2 & -1 & 0 \\ 0 & -1 & 2 & -1 \\ 0 & 0 & -1 & 1 \end{bmatrix}$ ve $L(1, -1, -1, 1) = (2, -2, -2, 2)$. Özdeğerler 0 ($\mathbf{1}$ için), 2 ve $2 - \sqrt2$'dir ve toplamları $\operatorname{tr} L = 6$ olmalıdır, bu yüzden dördüncüsü $2 + \sqrt2$'dir.
2. Burada $L = 2I - A$ olur, $A$ döngünün komşuluk matrisidir. $(1, 1, 1, 1)$, $(1, 0, -1, 0)$, $(0, 1, 0, -1)$ ve $(1, -1, 1, -1)$ vektörleri $L$'nin 0, 2, 2 ve 4 için özvektörleridir. Birbirine ortogonaldirler, bu yüzden bir taban oluştururlar.
3. Döngüde $\lambda_2 = 2$, yolda $\lambda_2 = 2 - \sqrt2 \approx 0.59$ olur. Döngü daha iyi bağlantılıdır: onu kesmek için iki ayrıt çıkarmanız gerekir, yolu ise bir ayrıt keser.
:::

::: solution exr:dyn-classify
1. $\operatorname{tr} A = 1$ ve $\det A = -6 < 0$: özdeğerleri 3 ve $-2$ olan bir eyer. Kararlı değil.
2. $\operatorname{tr} A = -2$ ve $\det A = 10 > (\operatorname{tr} A)^2/4 = 1$: özdeğerleri $-1 \pm 3i$ olan bir spiral. Kararlı.
3. $\operatorname{tr} A = 4$ ve $\det A = 3 < 4$: özdeğerleri 3 ve 1 olan bir düğüm. Kararlı değil: $\mathbf{0}$ dışındaki bütün çözümler büyür.
4. $\operatorname{tr} A = 0$ ve $\det A = 2$: özdeğerleri $\pm i\sqrt2$ olan bir merkez. Kararlı değil: çözümler kapalı eğriler boyunca dolanır ve $\mathbf{0}$'a yaklaşmaz.
5. $\operatorname{tr} A = -4$ ve $\det A = 4 = (\operatorname{tr} A)^2/4$, bu yüzden $A$ parabolün üzerindedir ve çift katlı $-2$ özdeğerine sahiptir. $N = A + 2I = \begin{bmatrix} -1 & 1 \\ -1 & 1 \end{bmatrix}$ matrisinin rankı 1'dir, bu yüzden $A$ köşegenleştirilemez. Ama $N^2 = 0$ ve @ex:dyn-exp-examples örneğindeki gibi $e^{tA} = e^{-2t}(I + tN)$ olur. Her eleman, $e^{-2t}$ ile $t$'de derecesi en çok 1 olan bir polinomun çarpımıdır, bu yüzden 0'a yaklaşır ve sistem kararlıdır. Bu, @cor:dyn-trace-det ile uyumludur.
:::

::: solution exr:mk-pagerank-three
1. $M = \begin{bmatrix} 0 & \tfrac12 & 1 \\ 1 & 0 & 0 \\ 0 & \tfrac12 & 0 \end{bmatrix}$. $M\mathbf{r} = \mathbf{r}$ denklemleri $r_2 = r_1$ ve $r_3 = r_2/2$ verir, yani $\mathbf{r} = (0.4, 0.4, 0.2)$.
2. Denklemler $r_1 = \tfrac14 r_2 + \tfrac12 r_3 + \tfrac16$, $r_2 = \tfrac12 r_1 + \tfrac16$ ve $r_3 = \tfrac14 r_2 + \tfrac16$'dır. İkinciyi üçüncüye, ikisini de birinciye koyun: $r_1 = \tfrac{5}{13}$. Sonra $r_2 = \tfrac{14}{39}$ ve $r_3 = \tfrac{10}{39}$ olur. Kontrol: toplam $\tfrac{15 + 14 + 10}{39} = 1$.
3. 3\. sayfa kazanır, $0.2$'den yaklaşık $0.256$'ya çıkar. Sıçramalar her sırayı $\tfrac13$ ortalamasına doğru çeker, bu yüzden sırası en düşük olan sayfa en çok kazanır.
:::

::: solution exr:dyn-second-order
$\mathbf{x} = (y, y')$ ile denklem, $A = \begin{bmatrix} 0 & 1 \\ 2 & 1 \end{bmatrix}$ olmak üzere $\mathbf{x}' = A\mathbf{x}$ biçimini alır. Buradan $\operatorname{tr} A = 1$ ve $\det A = -2$ olur, yani özdeğerler 2 ve $-1$'dir, özvektörler $(1, 2)$ ve $(1, -1)$'dir. Böylece $y = c_1e^{2t} + c_2e^{-t}$ olur. $c_1 + c_2 = 1$ ve $2c_1 - c_2 = 0$ koşulları $c_1 = \tfrac13$ ve $c_2 = \tfrac23$ verir, yani $y = (e^{2t} + 2e^{-t})/3$. Determinant negatiftir, bu yüzden faz portresi bir eyerdir.
:::

::: solution exr:dyn-euler-step
1. $-1$ ve $-100$ özdeğerleri negatiftir, bu yüzden sistem kararlıdır.
2. $I + hA$ Euler matrisinin özdeğerleri $1 - h$ ve $1 - 100h$'dir. İkisinin de büyüklüğü ancak ve ancak $0 < h < 0.02$ ise 1'den küçüktür.
3. $h = 0.03$ için çarpanlar $0.97$ ve $-2$'dir, bu yüzden $\mathbf{x}_k = (0.97^k, (-2)^k)$ olur. 10 adım sonra ikinci eleman 1024'tür. Kesin örnekler $(e^{-0.03k}, e^{-3k})$'dir ve 10 adım sonra ikinci eleman $e^{-30} \approx 10^{-13}$'tür. Çözümün kısa bir süre sonra etkisi kalmayan hızlı kısmı, adımın küçük olmasını zorunlu kılar. Bu, katı bir sistemdir.
:::

::: solution exr:mk-stochastic-proof
$P^{\mathsf T}\mathbf{1}$'in $j$. elemanı, $P$'nin $j$. sütununun toplamıdır ve bu 1'dir. Şimdi $\mathbf{w} \ne \mathbf{0}$ için $P^{\mathsf T}\mathbf{w} = \lambda\mathbf{w}$ olsun ve $|w_i|$ en büyük olacak şekilde $i$'yi seçin, yani $|w_i| > 0$. $i$. eleman $\lambda w_i = \sum_j p_{ji}w_j$ olur. Buradan şu çıkar:
$$ |\lambda|\,|w_i| \le \sum_j p_{ji}|w_j| \le |w_i|\sum_j p_{ji} = |w_i| , $$
çünkü $p_{ji}$ elemanları en az 0'dır ve $P$'nin $i$. sütununun toplamı 1'dir. $|w_i|$'ye bölünce $|\lambda| \le 1$ bulunur. Bu akıl yürütme, $|\cdot|$ karmaşık sayının büyüklüğü olmak üzere, karmaşık $\lambda$ ve $\mathbf{w}$ için de geçerlidir. Son olarak $\det(P^{\mathsf T} - \lambda I) = \det((P - \lambda I)^{\mathsf T}) = \det(P - \lambda I)$ olduğundan $P$ ve $P^{\mathsf T}$ aynı karakteristik polinoma ve aynı özdeğerlere sahiptir.
:::

::: solution exr:lap-cycle-fourier
1. $j$ köşesinin komşuları $j - 1$ ve $j + 1$'dir, bu yüzden $(L\mathbf{c}_k)_j = 2\cos j\theta - \cos(j - 1)\theta - \cos(j + 1)\theta$ olur. $\cos(a - b) + \cos(a + b) = 2\cos a\cos b$ toplam formülü bunu $(2 - 2\cos\theta)\cos j\theta$ biçimine getirir. Aynısı $\mathbf{s}_k$ için $\sin(a - b) + \sin(a + b) = 2\sin a\cos b$ ile de geçerlidir. $n$ modülüne göre indisler sorun çıkarmaz, çünkü $n\theta = 2\pi k$ olduğundan $j = n$ elemanı $j = 0$ elemanına eşittir.
2. $k$ ve $n - k$ değerleri aynı özdeğeri ve işaret farkıyla aynı vektörleri verir. $n = 5$ için özdeğerler 0, sonra iki kez $2 - 2\cos 72^\circ \approx 1.382$ ve iki kez $2 - 2\cos 144^\circ \approx 3.618$'dir. $n = 6$ için 0, iki kez 1, iki kez 3 ve bir kez 4'tür. İki durumda da toplamları $\operatorname{tr} L = 2n$'dir, bu yüzden liste eksiksizdir. $n = 6$ için 4 özdeğerinin özvektörü $(1, -1, 1, -1, 1, -1)$'dir ve $\mathbf{s}_3 = \mathbf{0}$ olur.
3. $n$ büyüdükçe $2\pi/n \to 0$ ve $\cos(2\pi/n) \to 1$ olur, bu yüzden $\lambda_2 \to 0$. Uzun bir döngü zayıf bağlantılıdır: iki ayrıt çıkarmak onu iki uzun yola böler ve $\lambda_2$ böyle bir kesimin ne kadar kolay olduğunu ölçer.
:::

::: solution exr:dyn-exp-sum
1. $A^2 = B^2 = 0$, bu yüzden $e^A = I + A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ ve $e^B = I + B = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$ olur. Çarpımları $e^Ae^B = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$'dir.
2. $A + B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ iki elemanın yerini değiştirir, bu yüzden $(A + B)^2 = I$ olur. Seride çift kuvvetler $I(1 + \tfrac1{2!} + \tfrac1{4!} + \dots) = (\cosh 1)I$, tek kuvvetler $(\sinh 1)(A + B)$ verir. Böylece $e^{A+B} = \begin{bmatrix} \cosh 1 & \sinh 1 \\ \sinh 1 & \cosh 1 \end{bmatrix} \approx \begin{bmatrix} 1.543 & 1.175 \\ 1.175 & 1.543 \end{bmatrix}$ olur.
3. $(1, 1)$ elemanları $2$ ve $1.543$'tür, bu yüzden $e^{A+B} \ne e^Ae^B$. Şimdi $AB = BA$ olsun. O zaman $B$, $A$'nın her kuvvetiyle, $e^{tA}$ serisinin her kısmi toplamıyla ve dolayısıyla $e^{tA}$ ile değişmelidir. $X(t) = e^{tA}e^{tB}$ olsun. Çarpım kuralı ve @thm:linear-ode gereğince
$$ X'(t) = Ae^{tA}e^{tB} + e^{tA}Be^{tB} = (A + B)X(t), $$
ve $X(0) = I$ olur. Yani $X$'in $j$. sütunu, $\mathbf{x}(0) = \mathbf{e}_j$ ile $\mathbf{x}' = (A + B)\mathbf{x}$ problemini çözer. $e^{t(A+B)}$'nin $j$. sütunu da aynı problemi çözer ve @thm:linear-ode içindeki teklik gereğince ikisi eşittir.
:::

::: solution exr:mk-mixing
1. Program, şehir zinciri için 62 adımda, hava zinciri için 27 adımda durur.
2. Şehir zinciri için $\mathbf{x}_k - \mathbf{x}_{k+1} = 0.7^k(I - P)(\mathbf{x}_0 - \mathbf{q})$ olur ve büyüklüğü $0.2 \cdot 0.7^k$'dir. Döngü, $0.2 \cdot 0.7^k \le 10^{-10}$ olduğunda $k + 1$. adımda durur, yani $k \ge 60.04$ ve 62 döndürür. Hava zinciri için büyüklük $0.4^k$'dir ve $k \ge 25.1$ olur, bu yüzden 27 döndürür. $|\lambda_2|$ ne kadar küçükse zincir o kadar hızlıdır.
3. Burada $P^2 = \begin{bmatrix} 0.75 & 0.5 \\ 0.25 & 0.5 \end{bmatrix}$ pozitif elemanlara sahiptir, bu yüzden zincir düzenlidir. Özdeğerler 1 ve $-0.5$'tir. Farkların büyüklüğü $0.5^k$'dir, bu yüzden sayı 35 olur. $\lambda_2$ negatif olduğundan durumlar $\mathbf{q} = (\tfrac23, \tfrac13)$'ün bir yanından öbür yanına sıçrar.
:::

::: hint exr:lap-matrix-tree
1. Üçgenin 3 kapsayan ağacı vardır ve $\det\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix} = 3$'tür. 4 köşeli döngünün 4 kapsayan ağacı vardır, dışarıda bıraktığınız her ayrıt için bir tane, ve indirgenmiş Laplace matrisinin determinantı 4'tür. Köşegenli karenin 8 kapsayan ağacı vardır: 3 ayrıtlı 10 kümeden yalnızca iki üçgen başarısız olur.
2. $S$'nin $n - 1$ ayrıtı bir kapsayan ağaç oluşturmuyorsa, $i$ köşesini içermeyen bir bileşen kalır. Bu bileşenin köşeleri için $B_S$'nin sütunlarının toplamı $\mathbf{0}$'dır. Bir ağaç oluşturuyorlarsa, $v \ne i$ olan bir yaprağın sütununda tek bir $\pm 1$ elemanı vardır. Açılımı bu eleman boyunca yapın ve yaprağı çıkarın.
3. Tam çizge için $L_0 = nI - J$ matrisi $n - 1$ boyutludur ve $n$ ($n - 2$ kez) ile 1 (bir kez) özdeğerlerine sahiptir.
:::

::: hint exr:mk-random-surfer
1. `math/rand/v2` gibi bir rastgele sayı üreteci kullanın. Payların hatası, $N$ adım için $1/\sqrt{N}$ gibi azalır, bu yüzden $10^6$ adım yaklaşık üç doğru basamak verir. Bu, kuvvet yönteminden çok daha azdır.
2. $\alpha = 0.99$ ile gezgin, bir sıçramadan önce 5 ile 8 arasındaki sayfa grubunda uzun süre kalır. Kısa bir koşunun ziyaretleri nereden başladığına bağlıdır ve çok daha fazla adıma ihtiyacınız olur.
3. $i$ sayfasına yapılan ziyaretleri sayın ve adım sayısına bölün. $N$ adım sonra beklenen pay, $\mathbf{x}_0, G\mathbf{x}_0, \dots, G^{N-1}\mathbf{x}_0$ vektörlerinin $i$. elemanlarının ortalamasıdır ve bu durumlar $\mathbf{r}$'ye yaklaşır. Tek bir uzun yürüyüşün payının da $r_i$'ye yaklaşması, Markov zincirleri için büyük sayılar yasasıdır ve olasılık teorisinin bir sonucudur.
:::
