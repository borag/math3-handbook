---
title: Sistemler ve yüksek mertebeden denklemler
source: content/N4-ordinary-differential-equations/02-linear-systems/01-lsys-systems.md
source_hash: "01fa88ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birinci mertebeden bir diferansiyel denklem sisteminde bir $t$ değişkenine bağlı birkaç bilinmeyen $x_1, \dots, x_n$ fonksiyonu vardır ve sistem her birinin türevini $t$'nin ve bütün bilinmeyenlerin bir fonksiyonu olarak verir. Bilinmeyenleri bir $\mathbf{x}(t) \in \mathbb{R}^n$ vektöründe toplarız ve sistemi $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ biçiminde yazarız. Bir vektör fonksiyonunun türevi eleman eleman alınır. Bu bölüm, $\mathbf{f}$'nin $\mathbf{x}$'e göre sabit bir matrisle afin olduğu sistemleri ele alır.

::: definition def:lsys-linear-system (Sabit katsayılı doğrusal sistem)
$A$ gerçek bir $n \times n$ matrisi olsun ve $\mathbf{b}$, bir $J$ aralığından $\mathbb{R}^n$'ye giden sürekli bir fonksiyon olsun.
$$ \mathbf{x}'(t) = A\mathbf{x}(t) + \mathbf{b}(t) \qquad (t \in J) $$ {#eq:lsys-system}
sistemine **sabit katsayılı doğrusal sistem** (linear system with constant coefficients) denir. Çözüm, her $t \in J$ için @eq:lsys-system denklemini sağlayan, türevlenebilir bir $\mathbf{x} \colon J \to \mathbb{R}^n$ fonksiyonudur. $\mathbf{b} = \mathbf{0}$ ise sistem homojendir ve $\mathbf{b}$ zorlama terimidir.
:::

::: lean def:lsys-linear-system
:::

Doğrusallıktan iki sonuç çıkar. $\mathbf{x}' = A\mathbf{x}$ homojen sisteminin çözümleri bir vektör uzayı oluşturur, çünkü çözümlerin bir $c\mathbf{x} + d\mathbf{y}$ bileşimi yine bir çözümdür. $\mathbf{x}_p$, @eq:lsys-system denkleminin bir çözümüyse, @eq:lsys-system denkleminin çözümleri tam olarak, $\mathbf{y}$ homojen sistemin bir çözümü olmak üzere $\mathbf{x}_p + \mathbf{y}$ fonksiyonlarıdır: @eq:lsys-system denkleminin iki çözümünün farkı $\mathbf{y}' = A\mathbf{y}$ denklemini çözer. Böylece iş iki parçaya ayrılır: homojen sistem ve bir özel çözüm. Bu, N1'de bir doğrusal denklem için yapılan ayrımın aynısıdır.

## Yüksek mertebeden denklemler

$n$. mertebeden bir denklem, bilinmeyen tek bir fonksiyonun $n$. türevini verir:
$$ y^{(n)} = F(t, y, y', \dots, y^{(n-1)}) . $$ {#eq:lsys-order-n}
$y$'nin türevlerini yeni bilinmeyenler olarak alırsak denklem birinci mertebeden bir sisteme dönüşür. $x_1 = y$, $x_2 = y'$, ..., $x_n = y^{(n-1)}$ alın. O zaman
$$ x_1' = x_2, \quad x_2' = x_3, \quad \dots, \quad x_{n-1}' = x_n, \quad x_n' = F(t, x_1, \dots, x_n) . $$ {#eq:lsys-reduction}
$y$, @eq:lsys-order-n denklemini çözerse $\mathbf{x} = (y, y', \dots, y^{(n-1)})$ vektörü @eq:lsys-reduction sistemini çözer. $\mathbf{x}$, @eq:lsys-reduction sistemini çözerse ilk $n - 1$ denklem $x_k = x_1^{(k-1)}$ olduğunu söyler ve son denklem $y = x_1$ fonksiyonunun @eq:lsys-order-n denklemini çözdüğünü söyler. Yani iki problemin çözümleri aynıdır. Denklemin $y(t_0), y'(t_0), \dots, y^{(n-1)}(t_0)$ başlangıç değerleri, sistemin $\mathbf{x}(t_0)$ başlangıç vektörüdür.

Sabit katsayılı bir doğrusal denklem için,
$$ y^{(n)} + a_{n-1} y^{(n-1)} + \dots + a_1 y' + a_0 y = g(t) , $$ {#eq:lsys-linear-order-n}
sistem doğrusaldır: $\mathbf{x}' = C\mathbf{x} + g(t)\mathbf{e}_n$. Buradaki [eşlik matrisi]{.idx} şudur:
$$ C = \begin{bmatrix} 0 & 1 & 0 & \cdots & 0 \\ 0 & 0 & 1 & \cdots & 0 \\ \vdots & & & \ddots & \vdots \\ 0 & 0 & 0 & \cdots & 1 \\ -a_0 & -a_1 & -a_2 & \cdots & -a_{n-1} \end{bmatrix} . $$ {#eq:lsys-companion}
Böylece doğrusal sistemlere ilişkin her sonuç, $n$. mertebeden doğrusal denklemlere ilişkin bir sonuç verir. @sec:lsys-order-n bunu ayrıntılı olarak kullanır.

## Yaylar, devreler ve bağlı kütleler

::: example ex:lsys-spring (Yaya asılı kütle)
$m$ kütlesi, sabiti $k > 0$ olan bir yaya asılıdır. Sürtünme, hızın $c \ge 0$ katıdır ve kütleye dışarıdan bir $f(t)$ kuvveti etki eder. $y$, denge konumundan uzaklık olsun. Newton yasası şunu verir:
$$ m y'' + c y' + k y = f(t) . $$ {#eq:lsys-spring}
$\mathbf{x} = (y, y')$ ile bu, şu sistemdir:
$$ \mathbf{x}' = \begin{bmatrix} 0 & 1 \\ -k/m & -c/m \end{bmatrix} \mathbf{x} + \begin{bmatrix} 0 \\ f(t)/m \end{bmatrix} . $$
Matrisin izi $-c/m$, determinantı $k/m$'dir. A1, her sürtünmenin serbest yayı durdurduğunu göstermek için bu sistemi @ex:dyn-spring içinde kullandı.
:::

::: example ex:lsys-rlc (RLC devresi)
Bir $R$ direnci, bir $L$ bobini ve bir $C$ kondansatörü, $E(t)$ gerilimli bir kaynakla birlikte kapalı bir devrede bulunur. $q$ kondansatördeki yük olsun, böylece $i = q'$ akımdır. Üç elemanın uçlarındaki gerilimler $Ri$, $Li'$ ve $q/C$'dir ve Kirchhoff yasasına göre toplamları $E(t)$'dir:
$$ L q'' + R q' + \frac{1}{C} q = E(t) . $$ {#eq:lsys-rlc}
Bu, @eq:lsys-spring denkleminin başka adlarla yazılmış hâlidir. Bobin kütlenin, direnç sürtünmenin, $1/C$ yay sabitinin, gerilim de kuvvetin yerini alır. Bu bölümde yaylar hakkında söylenen her şey devreler hakkında da geçerlidir.
:::

::: example ex:lsys-coupled (İki bağlı kütle)
İki $m$ kütlesi, sabiti $k$ olan yaylara asılıdır ve sabiti $\kappa$ olan üçüncü bir yay onları birbirine bağlar. $x_1$ ve $x_2$, denge konumlarından uzaklıkları olsun. Bağlayıcı yay $x_2 - x_1$ kadar gerilir ve birinci kütleyi $\kappa(x_2 - x_1)$ kuvvetiyle, ikinci kütleyi ters yönlü kuvvetle çeker. Böylece
$$ m x_1'' = -k x_1 + \kappa (x_2 - x_1), \qquad m x_2'' = -k x_2 - \kappa (x_2 - x_1) . $$ {#eq:lsys-coupled}
Birinci mertebeden bir sistem olarak bunun dört bilinmeyeni vardır: $(x_1, x_2, x_1', x_2')$. $u = x_1 + x_2$ toplamı ve $v = x_1 - x_2$ farkı sistemi ayırır:
$$ m u'' = -k u, \qquad m v'' = -(k + 2\kappa) v . $$
Bunlar, açısal frekansları $\omega_1 = \sqrt{k/m}$ ve $\omega_2 = \sqrt{(k + 2\kappa)/m}$ olan, bağlantısız iki yaydır. Kütlelerin birlikte hareket ettiği $v = 0$ çözümleri ve birbirine ters yönde hareket ettiği $u = 0$ çözümleri, sistemin iki [normal mod]{.idx}udur. Her çözüm, iki normal modun toplamıdır.
:::

@fig:lsys-opening içinde $m = k = 1$ ve $\kappa = 0.1$ alınmıştır, yani $\omega_1 = 1$ ve $\omega_2 = \sqrt{1.2}$. $x_1(0) = 1$, $x_2(0) = 0$ başlangıç değerleri ve sıfır hızlar $u = \cos t$ ve $v = \cos \omega_2 t$ verir. $\delta = (\omega_2 - 1)/2$ ve $\sigma = (\omega_2 + 1)/2$ ile kosinüsün toplam ve fark formülleri şunu verir:
$$ x_1 = \frac{\cos t + \cos \omega_2 t}{2} = \cos(\delta t) \cos(\sigma t), \qquad x_2 = \frac{\cos t - \cos \omega_2 t}{2} = \sin(\delta t) \sin(\sigma t) . $$
Her kütle, yavaş bir zarfın içinde $\sigma \approx 1.05$ açısal frekansıyla salınır. Birinci kütle $\delta t = \pi/2$ olduğunda, yani $t \approx 33$ anında durur. Bağlantı ne kadar zayıfsa aktarım o kadar yavaştır.

$u$ ve $v$ ile ayırma, sistemin matrisini köşegen yapan bir taban değişimidir. Sonraki kısımlar bunu her matris için yapar ve köşegen yapılamayan matrisleri de ele alır.

::: pitfall pit:lsys-order-n-initial
$n$. mertebeden bir denklem $n$ başlangıç değeri ister. $y(t_0)$ değeri, $y'' = -y$ denkleminin bir çözümünü belirlemez: hem $\cos t$ hem $\cos t + \sin t$ $1$'den başlar. Sistem diliyle başlangıç değeri, bir sayı değil, düzlemin bir noktası olan $(y(t_0), y'(t_0))$ vektörüdür.
:::

::: check chk:lsys-systems
1. $y'' + t y' - y = \sin t$ denklemini birinci mertebeden bir sistem olarak yazın. Sistem doğrusal mı? Sabit katsayılı mı?
2. $y''' - 2y'' + y = 0$ denkleminin eşlik matrisi nedir?
3. @ex:lsys-coupled içinde hangi başlangıç değerleri, kütlelerin birbirine ters yönde hareket ettiği saf bir normal mod verir?
:::
