---
title: Poisson formülü
source: content/C9-cryptography/10-learning-with-errors/09-latw-link-n8.md
source_hash: "6656cf7a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## N8'in Poisson formülü {#sec:latw-link-poisson link=N8}

Bu kısım, bölümü N8'e bağlar ve kitabın geri kalanı bu kısma dayanmaz. Kısım 10.7, @eq:latw-poisson formülünü ispatsız ifade etti. N8, Poisson toplama formülünü önce doğru üzerinde, sonra $\mathbb{R}^n$'deki bir kafes için ispatlar (@thm:psum-lattice). Burada @eq:latw-poisson formülünü ondan türetiyoruz.

N8 bir kafesi $A\mathbb{Z}^n$ olarak, yani bir $A$ matrisinin sütunlarının tam sayı katsayılı bileşimleri olarak, hacmini de $\operatorname{vol}(L) = \lvert \det A \rvert$ olarak yazar. Bu bölüm $B$'nin satırlarını kullanır, bu yüzden $A = B^{\mathsf T}$ ve $\operatorname{vol}(L) = \det L$'dir. @def:psum-lattice-dual ile verilen [[dual-lattice|dual kafes]], @def:latw-dual içindeki $L^*$ ile aynı kümedir ve N8'in onun için verdiği $A^{-\mathsf T}$ tabanının sütunları $d_1, \ldots, d_n$, yani $D = (B^{-1})^{\mathsf T}$'nin satırlarıdır. N8, $\hat f(\xi) = \int f(x)\, e^{-2\pi i \langle x, \xi \rangle}\, dx$ Fourier dönüşümünü kullanır.

::: proof (@prop:latw-poisson önermesinin ispatı)
$f = \rho_s$, yani $\delta = 1/s^2$ ile $f(y) = e^{-\pi \delta \lvert y \rvert^2}$ olsun. @thm:ftr-gaussian teoreminin 2. maddesi gereğince şu geçerlidir:
$$ \hat f(\xi) = \delta^{-n/2} e^{-\pi \lvert \xi \rvert^2/\delta} = s^n e^{-\pi s^2 \lvert \xi \rvert^2} = s^n \rho_{1/s}(\xi) . $$
Gauss fonksiyonu bir Schwartz fonksiyonudur, bu yüzden ona @thm:psum-lattice uygulanır. Teorem $x$ noktasında şunu verir:
$$ \rho_s(L + x) = \sum_{v \in L} f(x + v) = \frac{1}{\det L} \sum_{w \in L^*} s^n \rho_{1/s}(w)\, e^{2\pi i \langle w, x \rangle} , $$
Bu, @eq:latw-poisson formülüdür.
:::

$n = 1$, $L = \mathbb{Z}$ ve $x = 0$ için formül, teta fonksiyonunun yasasıdır (@thm:psum-theta); Kısım 10.7 onu kontrol için kullandı. Genel durum iki şey ekler: $\mathbb{Z}$ yerine, duali ve $1/\det L$ çarpanını getiren bir kafes ve $e^{2\pi i \langle w, x \rangle}$ dalgalarını getiren bir $x$ kayması.

Formül, Kısım 10.7'nin gerek duymadığı, ama ayrık Gauss dağılımları üzerine çalışmaların sık sık kullandığı bir olgu verir: bir yan kümenin Gauss kütlesi hiçbir zaman kafesin kendisininkinden büyük değildir. $x = 0$'da @eq:latw-poisson formülünün sağındaki her terim pozitiftir. Başka herhangi bir $x$'te aynı terimler, mutlak değeri en çok $1$ olan sayılarla çarpılır. Demek ki şu geçerlidir:
$$ \rho_s(L + x) \le \rho_s(L) \qquad \text{şu noktaların her biri için: } x \in \mathbb{R}^n . $$ {#eq:latw-coset-max}

::: example ex:latw-poisson-running (Örnek kafes için iki taraf)
$\det L = 11$ olan $L$ örnek kafesini ve $(1, 0)$, $\frac{1}{11}(-3, 1)$ dual tabanını alın. @eq:latw-poisson formülünün iki tarafını, katsayılarının mutlak değeri en çok $60$ olan noktalar üzerinden topluyoruz.

| $s$ | $x$ | $\rho_s(L + x)$ | $s^2/11$ |
| --- | --- | --- | --- |
| $3$ | $(0, 0)$ | $1.087733$ | $0.818182$ |
| $3$ | $(\frac12, \frac12)$ | $0.981937$ | $0.818182$ |
| $7.5$ | $(0, 0)$ | $5.113641$ | $5.113636$ |
| $7.5$ | $(\frac12, \frac12)$ | $5.113640$ | $5.113636$ |

İki taraf her satırda $15$ basamağa kadar aynıdır. $s = 3$'te dual toplam kendi $w = 0$ teriminden uzaktır ve iki yan kümenin kütleleri farklıdır. @ex:latw-smoothing içindeki $\eta_{2^{-20}}(L) = 7.4908$'in biraz üstünde olan $s = 7.5$'te iki kütlenin de $s^2/11$'e oranı, @lem:latw-smoothing lemmasının (a) maddesinin söylediği gibi, $1 - 2^{-20}$ ile $1 + 2^{-20}$ arasındadır. Her $s$ için $(\frac12, \frac12) + L$ yan kümesinin kütlesi, @eq:latw-coset-max eşitsizliğinin söylediği gibi, $L$'ninkinden küçüktür.
:::

Kısım 10.8'in kuantum adımı aynı Gauss çiftini kullanır. $L^*$ üzerinde genişliği $d$ olan periyodik bir Gauss fonksiyonunun Fourier katsayıları, $L$ ile $L^*$'ın rolleri değiştirilerek @eq:latw-poisson gereğince, $L$ üzerinde genişliği $1/d$ olan bir Gauss fonksiyonu oluşturur. Kuantum Fourier dönüşümü bu katsayıları klasik bir toplamın yerine hesaplar.

::: check chk:latw-link-n8
1. $L = 2\mathbb{Z}$, $s = 1$ ve $x = 0$ için @eq:latw-poisson formülünü yazın. Sağda $\frac12 \mathbb{Z}$ üzerindeki hangi toplam görünür?
2. @eq:latw-coset-max neden @thm:psum-lattice teoreminin geçerli olduğu herhangi bir $f$ fonksiyonunu değil de Gauss fonksiyonunu gerektirir?
3. @ex:latw-poisson-running içinde $\rho_3(L)$'yi dual taraftan bulun: $\sum_{w \in L^*} \rho_{1/3}(w)$ toplamı kaçtır?
:::
