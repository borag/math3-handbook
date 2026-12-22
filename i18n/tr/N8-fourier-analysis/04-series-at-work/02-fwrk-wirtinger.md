---
title: "Wirtinger eşitsizliği"
source: content/N8-fourier-analysis/04-series-at-work/02-fwrk-wirtinger.md
source_hash: "c5bbf9b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ortalaması $0$ olan bir fonksiyon işaret değiştirmek zorundadır ve işaret değiştiren bir fonksiyon, türevi bir yerde büyük olmadıkça büyük olamaz. Fourier serileri bunu kesinleştirir. $f$'nin katsayıları $\hat f(n)$ ise $f'$ fonksiyonunun katsayıları $in \hat f(n)$'dir ve $n$ çarpanının mutlak değeri her $n \ne 0$ için en az $1$'dir.

::: theorem thm:fwrk-wirtinger (Wirtinger eşitsizliği) {lean="none: Mathlib has no Wirtinger inequality and no piecewise C1 functions on the circle"}
$f$, $\mathbb{T}$ üzerinde sürekli ve parçalı $C^1$ olsun ve ortalaması $\hat f(0) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) \, d\theta = 0$ olsun. O zaman
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} |f(\theta)|^2 \, d\theta \le \frac{1}{2\pi} \int_{-\pi}^{\pi} |f'(\theta)|^2 \, d\theta , $$ {#eq:fwrk-wirtinger}
yani $\lVert f \rVert_2 \le \lVert f' \rVert_2$ olur. Eşitlik, ancak ve ancak bazı $a, b \in \mathbb{C}$ sabitleri için $f(\theta) = a \cos\theta + b \sin\theta$ ise sağlanır.
:::

::: proof
$f'$ türevi parçalı süreklidir, dolayısıyla $f$ ve $f'$, $L^2(\mathbb{T})$ içindedir. @prop:fser-derivative gereğince her $n$ için $\widehat{f'}(n) = in \hat f(n)$ olur. Parseval özdeşliği (@thm:hilb-trig-complete ile birlikte @thm:hilb-parseval) iki fonksiyona da uygulanır ve $\hat f(0) = 0$'dır, dolayısıyla
$$ \lVert f' \rVert_2^2 - \lVert f \rVert_2^2 = \sum_{n \ne 0} n^2 |\hat f(n)|^2 - \sum_{n \ne 0} |\hat f(n)|^2 = \sum_{|n| \ge 2} (n^2 - 1) |\hat f(n)|^2 . $$ {#eq:fwrk-wirtinger-gap}
Sağdaki her terim en az $0$'dır ve bu @eq:fwrk-wirtinger eşitsizliğini ispatlar. Eşitlik, ancak ve ancak her terim $0$ ise sağlanır. $|n| \ge 2$ için $n^2 - 1 > 0$ olduğundan bu, $|n| \ge 2$ için $\hat f(n) = 0$ demektir. O zaman $f$ ve $g = \hat f(1) e^{i\theta} + \hat f(-1) e^{-i\theta}$, katsayıları aynı olan sürekli fonksiyonlardır, dolayısıyla @thm:fser-uniqueness gereğince $f = g$ olur. $a = \hat f(1) + \hat f(-1)$ ve $b = i(\hat f(1) - \hat f(-1))$ ile $g = a \cos\theta + b \sin\theta$ elde ederiz. Tersine, $f = a \cos\theta + b \sin\theta$ için $|n| \ne 1$ iken $\hat f(n) = 0$'dır ve @eq:fwrk-wirtinger-gap toplamı $0$'dır.
:::

@eq:fwrk-wirtinger eşitsizliğine **Wirtinger eşitsizliği** (Wirtinger's inequality) denir. Ortalama koşulu, $f' = 0$ olan sabitleri dışarıda bırakır. İspat yalnızca $\widehat{f'}(n) = in \hat f(n)$ kuralını kullanır, dolayısıyla türevi $L^2$ içinde olan her $f$ için, yani Bölüm 3'teki $1$ mertebeli Sobolev uzayı için geçerlidir.

Örnek olarak Bölüm 1'deki üçgen dalgadan ortalamasını çıkarın: $[-\pi, \pi]$ üzerinde $f(\theta) = |\theta| - \frac{\pi}{2}$. Bu fonksiyon sürekli ve parçalı $C^1$'dir; $(-\pi, 0)$ üzerinde $f' = -1$, $(0, \pi)$ üzerinde $f' = 1$'dir. Demek ki $\lVert f' \rVert_2 = 1$ ve
$$ \lVert f \rVert_2^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} \Big( |\theta| - \frac{\pi}{2} \Big)^2 d\theta = \frac{\pi^2}{12} , $$
olur, dolayısıyla $\lVert f \rVert_2 = \pi/\sqrt{12} = 0.90690$'dır. Katsayılar, tek sayı olan $n$'ler için $\hat f(n) = -\frac{2}{\pi n^2}$, öbür durumlarda $0$'dır. $n = \pm 1$ olan iki dalga $\lVert f' \rVert_2^2$'nin $8/\pi^2 = 0.81057$'lik kısmını taşır; iki normun birbirine yakın olmasının nedeni budur. @fig:fwrk-wirtinger içindeki resim $f$'yi ve $f'$ türevini çizer.

::: figure fig:fwrk-wirtinger {fig=n8-fwrk-wirtinger width=0.95}
$[-\pi, \pi]$ üzerinde ortalaması $0$ olan $f(\theta) = |\theta| - \frac{\pi}{2}$ fonksiyonu (sürekli çizgi) ve $f' = \pm 1$ türevi (kesikli çizgi). Yatay doğrular $\lVert f \rVert_2 = 0.90690$ ve $\lVert f' \rVert_2 = 1$ normlarını işaretler. Noktalı eğri, $f$'nin $n = \pm 1$ parçası olan $-\frac{4}{\pi} \cos\theta$'dır; onun için eşitlik sağlanır.
:::

## Başka periyotlar ve bir aralık

$f$'nin periyodu $\ell > 0$ ve bir periyot üzerindeki ortalaması $0$ olsun; $f$ sürekli ve parçalı $C^1$ olsun. $g(\theta) = f(\ell\theta/2\pi)$ fonksiyonunun periyodu $2\pi$'dir ve $g'(\theta) = \frac{\ell}{2\pi} f'(\ell\theta/2\pi)$'dir. $g$ için @thm:fwrk-wirtinger, $x = \ell\theta/2\pi$ değişken değiştirmesinden sonra şunu verir:
$$ \int_0^\ell |f(x)|^2 \, dx \le \Big( \frac{\ell}{2\pi} \Big)^2 \int_0^\ell |f'(x)|^2 \, dx . $$ {#eq:fwrk-wirtinger-period}
Bir aralık üzerindeki bir fonksiyon periyodik olmak zorunda değildir, ama uçlardaki sıfır değerleri sıfır ortalama kadar iş görür.

::: proposition prop:fwrk-wirtinger-interval (Uçlarda sıfır olan fonksiyonlar için Wirtinger eşitsizliği) {lean="none: Mathlib has no Wirtinger inequality and no piecewise C1 functions"}
$g$, $[0, \pi]$ üzerinde sürekli ve parçalı $C^1$ olsun ve $g(0) = g(\pi) = 0$ olsun. O zaman
$$ \int_0^\pi |g(x)|^2 \, dx \le \int_0^\pi |g'(x)|^2 \, dx , $$
olur ve eşitlik, ancak ve ancak bir $c$ sabiti için $g(x) = c \sin x$ ise sağlanır. $[0, \ell]$ üzerinde sabit $(\ell/\pi)^2$'dir.
:::

::: proof
$g$'yi $f(-x) = -g(x)$ ile $[-\pi, \pi]$ üzerinde tek olan bir fonksiyona, sonra $2\pi$ periyoduyla genişletin. $g(0) = 0$ olduğundan iki yarı $0$'da uyuşur ve $g(\pi) = 0$ olduğundan $\pm\pi$'deki değerler uyuşur. Demek ki $f$, $\mathbb{T}$ üzerinde sürekli ve parçalı $C^1$'dir. Tek fonksiyon olduğundan ortalaması $0$'dır. $|f|^2$ ve $|f'|^2$'nin $[-\pi, \pi]$ üzerindeki integralleri, $|g|^2$ ve $|g'|^2$'nin $[0, \pi]$ üzerindeki integrallerinin iki katıdır ve @thm:fwrk-wirtinger eşitsizliği verir. Eşitlik durumunda $f = a \cos x + b \sin x$ olur ve $f(0) = 0$, $a = 0$ olmasını zorunlu kılar. $[0, \ell]$ için sonucu $g(\ell x/\pi)$'ye uygulayın.
:::

$(\ell/2\pi)^2$ ve $(\ell/\pi)^2$ sabitleri arasında $4$ çarpanı vardır, çünkü tek fonksiyon olarak genişletme aralığın uzunluğunu iki katına çıkarır.

## İlk özdeğer

Wirtinger eşitsizliği, $-\frac{d^2}{d\theta^2}$'nin [[eigenvalue|özdeğerleri]] üzerine bir önermedir. Periyodu $2\pi$ olan fonksiyonlar üzerinde dalgalar özfonksiyonlardır: $-e_n'' = n^2 e_n$. Demek ki özdeğerler $0, 1, 4, 9, \dots$'dur. $C^2$ sınıfından bir $f$ için, bir periyot üzerinde kısmi integrasyon $\lVert f' \rVert_2^2 = \langle f, -f'' \rangle$ verir. Eşitsizlik o zaman $\langle f, -f'' \rangle / \lVert f \rVert_2^2$ oranının en az, geri kalan özdeğerlerin en küçüğü olan $1$ olduğunu söyler. Bu, Rayleigh teoreminin (@thm:rayleigh) fonksiyonlar için biçimidir ve ispat aynıdır: @eq:fwrk-wirtinger-gap gereğince oran, $n \ne 0$ olan $n^2$ sayılarının $|\hat f(n)|^2$ ağırlıklarıyla bir ortalamasıdır.

Uçlarda sıfır koşuluyla $[0, \pi]$ üzerinde özfonksiyonlar $n \ge 1$ için $\sin nx$, özdeğerler $n^2$'dir ve en küçüğü yine $1$'dir. $[0, \ell]$ üzerinde en küçüğü $(\pi/\ell)^2$'dir; bu, @prop:fwrk-wirtinger-interval önermesindeki sabitin çarpma işlemine göre tersidir.

::: check chk:fwrk-wirtinger
1. @eq:fwrk-wirtinger eşitsizliğini $f(\theta) = \sin 2\theta$ için kontrol edin. $\lVert f \rVert_2 / \lVert f' \rVert_2$ oranı nedir?
2. $f(\theta) = 1 + \cos\theta$ neden @thm:fwrk-wirtinger ile çelişmez?
3. @eq:fwrk-wirtinger-period, periyodu $1$ olan fonksiyonlar için hangi sabiti verir?
:::
