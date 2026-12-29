---
title: Birinci minör ve çözüm
source: content/N24-integral-equations/02-fredholm-determinant/05-fdet-minor.md
source_hash: "574e9744"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cramer kuralı, doğrusal bir sistemin çözümünü iki determinantın bir oranı olarak verir. Fredholm, kendi denklemi için payı, paydayla aynı yolla, bir satırı ve bir sütunu daha olan determinantların integrallerinden bir seri olarak buldu.

::: definition def:fdet-minor (Fredholm'ün birinci minörü)
$k$, $[a, b]^2$ üzerinde sürekli olsun. $k$ için **Fredholm'ün birinci minörü** (first minor) şudur:
$$ D(x, y; \lambda) = \sum_{n=0}^\infty \frac{(-\lambda)^n}{n!} \, c_n(x, y) , \qquad c_n(x, y) = \int_a^b \!\! \cdots \! \int_a^b k\binom{x, s_1, \dots, s_n}{y, s_1, \dots, s_n} \, ds_1 \cdots ds_n , $$
burada $c_0(x, y) = k(x, y)$'dir.
:::

@thm:fdet-hadamard-inequality gereğince $|c_n(x, y)| \le (b - a)^n M^{n+1} (n + 1)^{(n+1)/2}$'dir. Demek ki @thm:fdet-limit teoremindeki gibi, seri $x, y \in [a, b]$ ve sınırlı bir kümedeki $\lambda$ için düzgün yakınsar. Birinci minör $(x, y, \lambda)$'ya göre süreklidir ve $\lambda$'ya göre bir tam fonksiyondur. $\lambda = 0$ için $k(x, y)$ çekirdeğinin kendisidir.

::: theorem thm:fdet-resolvent (Bir oran olarak çözüm) {lean="none: the library has no Fredholm determinants and no resolvent kernels"}
$k$, $[a, b]^2$ üzerinde sürekli olsun.

1. Her $x, y$ ve $\lambda$ için
$$ \begin{aligned} D(x, y; \lambda) &= k(x, y) \, D(\lambda) + \lambda \int_a^b k(x, z) \, D(z, y; \lambda) \, dz \\ &= k(x, y) \, D(\lambda) + \lambda \int_a^b D(x, z; \lambda) \, k(z, y) \, dz . \end{aligned} $$ {#eq:fdet-minor}
2. $D(\lambda) \ne 0$ ise her $g \in C[a, b]$ için $u - \lambda K u = g$'nin tam olarak bir $u \in C[a, b]$ çözümü vardır ve
$$ u(x) = g(x) + \lambda \int_a^b \frac{D(x, y; \lambda)}{D(\lambda)} \, g(y) \, dy . $$ {#eq:fdet-solution}
:::

::: proof
*Madde 1.* $c_n(x, y)$'deki $n + 1$ boyutlu determinantı $k(x, y), k(x, s_1), \dots, k(x, s_n)$ ilk satırı boyunca açın. İlk eleman $k(x, y) \, k\binom{s_1, \dots, s_n}{s_1, \dots, s_n}$ verir. $k(x, s_j)$ elemanının işareti $(-1)^j$'dir. Minörünün satırları $s_1, \dots, s_n$, sütunları ise $s_j$ olmadan $y, s_1, \dots, s_n$'dir. $s_j$ satırını en üste taşıyın; bu, $(-1)^{j-1}$ işaretini verir. Demek ki terim şudur:
$$ - k(x, s_j) \; k\binom{s_j, s_1, \dots, \widehat{s_j}, \dots, s_n}{y, \; s_1, \dots, \widehat{s_j}, \dots, s_n} , $$
burada şapka, dışarıda bırakılan bir noktayı gösterir. $s_1, \dots, s_n$ üzerinden integral alın. $n$ terim aynı sayıyı verir, dolayısıyla
$$ c_n(x, y) = k(x, y) \, c_n - n \int_a^b k(x, z) \, c_{n-1}(z, y) \, dz . $$
$\frac{(-\lambda)^n}{n!}$ ile çarpın ve $n$ üzerinden toplayın. Son terimin çarpanı $-n \frac{(-\lambda)^n}{n!} = \lambda \frac{(-\lambda)^{n-1}}{(n-1)!}$'dir ve bu, birinci denklemdir. İlk sütun boyunca açılım ikincisini verir.

*Madde 2.* $R$, sürekli $\frac{D(x, y; \lambda)}{D(\lambda)}$ çekirdekli operatör olsun. @eq:fdet-minor denklemini $D(\lambda)$'ya bölün. İki satır $R = K + \lambda K R = K + \lambda R K$ der. Demek ki
$$ (I - \lambda K)(I + \lambda R) = I + \lambda (R - K - \lambda K R) = I , \qquad (I + \lambda R)(I - \lambda K) = I . $$
Buradan $I - \lambda K$, $C[a, b]$'nin birebir örten bir dönüşümüdür ve tersi $I + \lambda R$'dir; bu da @eq:fdet-solution formülüdür.
:::

$R$'nin $\frac{D(x, y; \lambda)}{D(\lambda)}$ çekirdeği *rezolvent çekirdeği*dir. Küçük $|\lambda|$ için bu, $\sum_{n \ge 1} \lambda^{n-1} k_n(x, y)$ serisidir; burada $k_n$, $K^n$'nin çekirdeğidir (@prop:fdet-log önermesinin ispatına bakın). Bu, bir Volterra çekirdeği için @def:volt-resolvent tanımının serisidir. Seri büyük bir $|\lambda|$ için ıraksayabilir, ama oran $D(\lambda) \ne 0$ olan her $\lambda$ için tanımlıdır. $\lambda$'nın meromorf bir fonksiyonudur.

::: example ex:fdet-resolvent (Tel)
$k(x, y) = \min(x, y) - xy$ ve $\lambda \ne n^2\pi^2$ olsun. $\omega = \sqrt\lambda$ ile rezolvent çekirdeği şudur:
$$ R(x, y; \lambda) = \frac{\sin(\omega x) \, \sin(\omega (1 - y))}{\omega \sin \omega} \quad (x \le y) , \qquad R(x, y; \lambda) = R(y, x; \lambda) . $$
Bunu kontrol etmek için $y$'yi sabitleyin ve $r(x) = R(x, y; \lambda)$ koyun. O zaman $y$'nin iki yanında $-r'' = \omega^2 r$'dir, $r(0) = r(1) = 0$'dır ve $r'$, $y$'de $\frac{\cos(\omega y) \sin(\omega(1 - y)) + \sin(\omega y) \cos(\omega(1 - y))}{\sin\omega} = 1$ kadar azalır. $x$'in $k(x, y) + \lambda \int k(x, z) \, r(z) \, dz$ fonksiyonunun da, $-(\;)'' = \lambda r$ ile, aynı üç özelliği vardır. Demek ki iki fonksiyonun farkı doğrusaldır ve iki uçta 0'dır, dolayısıyla 0'dır.

$D(\lambda) = \frac{\sin\omega}{\omega}$ ile birinci minör, $x \le y$ için $\frac{1}{\lambda} \sin(\omega x) \sin(\omega(1 - y))$'dir. Olması gerektiği gibi, $\lambda$'nın bir tam fonksiyonudur. $\lambda = n^2\pi^2$'de $\sin(n\pi x) \sin(n\pi y)$'nin bir katıdır. @fig:fdet-resolvent, $\lambda$'nın üç değeri için $R$'yi gösterir.
:::

::: figure fig:fdet-resolvent {fig=n24-fdet-resolvent width=0.82}
$\min(x, y) - xy$ çekirdeği ve $y = 0.3$ için, $x$'in fonksiyonu olarak $R(x, y; \lambda)$ rezolvent çekirdeği. Düz çizgi: $\lambda = 5$, $D$'nin ilk sıfırı olan $\pi^2$'nin altında. Kesikli: $\lambda = 20$, $\pi^2$ ile $4\pi^2$ arasında. Noktalı: $\lambda = 0$, çekirdeğin kendisi. Her eğrinin eğimi $x = 0.3$'te 1 azalır.
:::

Artık $D$'nin sıfırlarının doğru sayılar olduğunu ispatlayabiliriz. İspatta birinci minör homojen denklemin bir çözümünü verir.

::: theorem thm:fdet-zeros (Determinantın sıfırları) {lean="none: the library has no Fredholm determinants"}
$k$, $[a, b]^2$ üzerinde sürekli olsun.

1. Her $\lambda \in \mathbb{C}$ için $D'(\lambda) = - \displaystyle\int_a^b D(x, x; \lambda) \, dx$'tir.
2. Ancak ve ancak $\lambda_0$, $k$'nin bir karakteristik değeriyse $D(\lambda_0) = 0$'dır.
:::

::: proof
*Madde 1.* Tanım gereğince $\int_a^b c_{n-1}(x, x) \, dx = c_n$'dir. Demek ki $D'(\lambda) = - \sum_{n \ge 1} \frac{(-\lambda)^{n-1}}{(n-1)!} c_n = - \int_a^b D(x, x; \lambda) \, dx$'tir. Serinin terim terim integralini alabiliriz, çünkü seri düzgün yakınsar.

*Madde 2.* $D(\lambda_0) \ne 0$ ise @thm:fdet-resolvent gereğince $u = \lambda_0 K u$'nun yalnızca $0$ çözümü vardır. Şimdi $D(\lambda_0) = 0$ olsun. $D(0) = 1$ olduğundan $D$ fonksiyonu özdeş olarak 0 değildir ve $\lambda_0$, sonlu bir $m \ge 1$ mertebesinden bir sıfırdır. Birinci minörü $\lambda - \lambda_0$'ın kuvvetlerine açın:
$$ D(x, y; \lambda) = \sum_{j \ge 0} h_j(x, y) \, (\lambda - \lambda_0)^j . $$
$h_j$ katsayıları süreklidir, çünkü Cauchy formülü onları $D(x, y; \lambda)$'nın bir çember üzerindeki integralleri olarak yazar. En az biri 0 değildir, çünkü aksi hâlde 1. madde gereğince $D' = 0$ olurdu. $p$, $h_j \ne 0$ olan en küçük $j$ olsun. 1\. madde gereğince $D'$ fonksiyonunun $\lambda_0$'da, mertebesi en az $p$ olan bir sıfırı vardır. Mertebesi $m - 1$'dir, dolayısıyla $p \le m - 1$'dir.

@eq:fdet-minor denkleminin ilk satırını $(\lambda - \lambda_0)^p$'ye bölün ve $\lambda \to \lambda_0$ olsun. $p < m$ olduğundan $k(x, y) D(\lambda)$ terimi 0'a yakınsar. Geriye şu kalır:
$$ h_p(x, y) = \lambda_0 \int_a^b k(x, z) \, h_p(z, y) \, dz . $$
$y$'yi, $u(x) = h_p(x, y)$ sıfır fonksiyonu olmayacak biçimde seçin. O zaman $u = \lambda_0 K u$'dur ve $\lambda_0$ bir karakteristik değerdir.
:::

Bu, sürekli çekirdekler için @thm:fdet-alternative teoreminin 3. maddesini, kompakt operatörler üzerine hiçbir teorem kullanmadan, yeniden ispatlar.

::: check chk:fdet-minor
1. $[0, 1]$ üzerinde $k(x, y) = xy$ için $D(x, y; \lambda)$'yı tanımdan hesaplayın. $u - \lambda K u = g$'nin çözümünü onunla yazın.
2. @ex:fdet-resolvent örneğinin çekirdeği için, birinci minörün formülünden $\int_0^1 D(x, x; \lambda) \, dx$'i bulun ve $-D'(\lambda)$ ile karşılaştırın.
3. $k^{\mathsf T}$ devrik çekirdeğinin determinantı $D$, birinci minörü $D(y, x; \lambda)$'dır. Neden?
:::
