---
title: Özdeğerler üzerinden toplamlar
source: content/N24-integral-equations/02-fredholm-determinant/07-fdet-traces.md
source_hash: "7d8925da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Özdeğerleri $\mu_j$ olan bir matris için $\operatorname{tr} A^n = \sum_j \mu_j^n$'dir. Bir çekirdek için izin yerini köşegen üzerindeki integral alır. $\min(x, y) - xy$ tel çekirdeği için özdeğerler $\frac{1}{n^2\pi^2}$'dir ve
$$ \sum_{n=1}^\infty \frac{1}{n^2 \pi^2} = \frac16 = \int_0^1 (x - x^2) \, dx . $$ {#eq:fdet-basel}
Bu, Euler'in $\sum \frac{1}{n^2} = \frac{\pi^2}{6}$ toplamıdır, bir köşegenden okunmuştur. Böyle bir formülün ne zaman doğru olduğunu soruyoruz.

$k_n(x, y)$, $K^n$'nin çekirdeği olsun: $k_1 = k$ ve $k_{n+1}(x, y) = \int_a^b k(x, z) \, k_n(z, y) \, dz$. $\int_a^b k_n(x, x) \, dx$ sayıları $k$'nin *izleri*dir.

::: proposition prop:fdet-log (Determinantın logaritması) {lean="none: the library has no Fredholm determinants"}
$k$, $[a, b]^2$ üzerinde $|k| \le M$ ile sürekli olsun ve $|\lambda| < \frac{1}{M(b - a)}$ olsun. O zaman $D(\lambda) \ne 0$'dır ve $D$'nin, $\lambda = 0$'da değeri 0 olan logaritması şudur:
$$ \log D(\lambda) = - \sum_{n=1}^\infty \frac{\lambda^n}{n} \int_a^b k_n(x, x) \, dx . $$
:::

::: proof
$|k_n| \le M^n (b - a)^{n-1}$'dir. Demek ki böyle $\lambda$'lar için $r(x, y; \lambda) = \sum_{n \ge 1} \lambda^{n-1} k_n(x, y)$ serisi $x, y$'ye göre düzgün yakınsar. $R$ onun operatörü olsun. O zaman terim terim $R = K + \lambda K R = K + \lambda R K$'dir. @thm:fdet-resolvent teoreminin ispatındaki gibi $I - \lambda K$ birebir örten bir dönüşümdür ve tersi $I + \lambda R$'dir. Demek ki $\lambda$ bir karakteristik değer değildir ve @thm:fdet-zeros gereğince $D(\lambda) \ne 0$'dır. Ters tektir, dolayısıyla $\lambda \neq 0$ için $R$'nin çekirdeği aynı zamanda $\frac{D(x, y; \lambda)}{D(\lambda)}$'dır. Operatörleri aynı olan iki sürekli çekirdek eşittir, dolayısıyla
$$ \frac{D'(\lambda)}{D(\lambda)} = - \int_a^b \frac{D(x, x; \lambda)}{D(\lambda)} \, dx = - \sum_{n=1}^\infty \lambda^{n-1} \int_a^b k_n(x, x) \, dx $$
Bu, @thm:fdet-zeros teoreminin 1. maddesinden çıkar ve $\lambda = 0$ için de doğrudur. 0'dan $\lambda$'ya integral alın.
:::

Öte yandan @thm:ent-hadamard, $D$'yi sıfırları üzerinden bir çarpım olarak yazar. Sıfırlar $\lambda_j = \frac{1}{\mu_j}$'dir. İki biçimin karşılaştırılması iz formülünü verir.

::: theorem thm:fdet-trace-formula (İz formülü) {lean="none: the library has no trace formula for integral operators"}
$k$, $[a, b]^2$ üzerinde sürekli olsun ve $\mu_1, \mu_2, \dots$, $K$'nin, her biri katlılığı kadar yinelenen, 0'dan farklı özdeğerleri olsun.

1. Her $n \ge 3$ tam sayısı için $\sum_j |\mu_j|^n < \infty$'dur ve
$$ \sum_j \mu_j^n = \int_a^b k_n(x, x) \, dx . $$ {#eq:fdet-trace-formula}
2. Bir $\alpha > \frac12$ ile $|k(x, y) - k(x', y)| \le L|x - x'|^\alpha$ ise ya da $k$ bunu $y$ değişkenine göre sağlarsa $\sum_j |\mu_j| < \infty$'dur, @eq:fdet-trace-formula formülü her $n \ge 1$ için geçerlidir ve
$$ D(\lambda) = \prod_j (1 - \lambda \mu_j) \qquad \text{şunların hepsi için: } \lambda \in \mathbb{C} . $$ {#eq:fdet-product-eigenvalues}
:::

::: proof
@thm:fdet-zeros ve @thm:fdet-multiplicity gereğince $D$'nin mertebeleri kadar yinelenen sıfırları $\lambda_j = \frac{1}{\mu_j}$'dir. $\rho$, $D$'nin mertebesi, $p$ de $p \le \rho < p + 1$ olan tam sayı olsun. @thm:ent-hadamard gereğince $\sum_j |\mu_j|^{p+1} < \infty$'dur ve
$$ D(\lambda) = e^{g(\lambda)} \prod_j E_p(\lambda \mu_j) , \qquad E_p(w) = (1 - w) \exp \Big( w + \frac{w^2}{2} + \dots + \frac{w^p}{p} \Big) , $$
burada $g$, derecesi en çok $p$ olan bir polinomdur ve $D(0) = 1$ olduğundan $g(0) = 0$'dır. $|w| < 1$ için $E_p(w)$'nin $w = 0$'da 0 olan logaritması $- \sum_{n > p} \frac{w^n}{n}$'dir. Demek ki küçük $|\lambda|$ için
$$ \log D(\lambda) = g(\lambda) - \sum_{n > p} \frac{\lambda^n}{n} \sum_j \mu_j^n . $$
Her $j$ için $|\lambda \mu_j| \le \frac12$ ise iki toplamın yerlerini değiştirebiliriz, çünkü $\sum_{n > p} |\lambda \mu_j|^n \le 2 |\lambda \mu_j|^{p+1}$'dir. $n > p$ için $\lambda^n$'nin katsayılarını @prop:fdet-log ile karşılaştırın. $g$ polinomunun katkısı yoktur, dolayısıyla @eq:fdet-trace-formula her $n > p$ için geçerlidir.

@prop:fdet-order gereğince $\rho \le 2$'dir, dolayısıyla $p \le 2$'dir ve bu, bütün $n \ge 3$ değerlerini kapsar. 2\. maddede $\rho \le \frac{2}{1 + 2\alpha} < 1$'dir. Demek ki $p = 0$, $g = 0$ ve $E_0(w) = 1 - w$'dir. Bu, @eq:fdet-product-eigenvalues eşitliğini ve her $n \ge 1$ için formülü verir.
:::

::: example ex:fdet-min-kernel ($\min(x, y)$ çekirdeği)
$[0, 1]$ üzerindeki $k(x, y) = \min(x, y)$ çekirdeği Lipschitz'dir ve @prop:cst-min-kernel gereğince özdeğerleri $\mu_j = \frac{1}{(j - \frac12)^2 \pi^2}$'dir. Her birinin katlılığı 1'dir: o önermedeki özfonksiyonlar tam bir ortonormal sistemdir, $\mu_j$ sayıları birbirinden farklıdır ve öz-eşlenik bir operatör için, gerçek $\lambda$ ile $(I - \lambda K)^2u = 0$, $(I - \lambda K)u = 0$ verir. @eq:fdet-product-eigenvalues gereğince
$$ D(\lambda) = \prod_{j=1}^\infty \Big( 1 - \frac{\lambda}{(j - \frac12)^2 \pi^2} \Big) = \cos \sqrt\lambda . $$
Bu, kosinüsün çarpımıdır, çünkü $\cos z = \frac{\sin 2z}{2 \sin z}$ ve @thm:ent-sine-product, $\frac\pi2$'nin tek sayı katlarını içeren çarpanları bırakır. Demek ki $D(1) = \cos 1 = .5403\ldots$ olur. $n = 1$ için iz formülü $\sum_j \frac{1}{(j - \frac12)^2\pi^2} = \int_0^1 x \, dx = \frac12$'dir.
:::

@ex:fdet-zero-corner örneğinin çekirdeği için 0 dışında özdeğer yoktur. O zaman iz formülü $\int k_n(x, x) \, dx = 0$ der ve bu doğrudur, çünkü $y \ge x$ için $k_n(x, y) = 0$'dır.

## Formül neden $n = 3$ ile başlar

Yalnızca sürekli olan bir çekirdek için $n = 1$ durumu geçerli olmayabilir. Çember üzerinde öyle bir sürekli $e$ fonksiyonu vardır ki $e(x - y)$ çekirdekli operatör için $\sum_j |\mu_j| = \infty$'dur (@exr:fdet-circle-kernel). O zaman $n = 1$ için @eq:fdet-trace-formula eşitliğinin sol tarafının anlamı yoktur, sağ taraf ise $2\pi \, e(0)$'dır.

$n = 2$ için $\sum_j |\mu_j|^2$ toplamı en çok $\iint |k|^2$'dir (@exr:fdet-square-sum), dolayısıyla iki tarafın da anlamı vardır. İspatımız bu duruma ulaşmaz, çünkü $g$, $\lambda^2$'nin katsayısını değiştirebilir. Aşağıda gördüğümüz gibi formül yine de doğrudur.

$n = 1$ için doğru koşul çekirdek üzerinde değil, operatör üzerindedir: tekil değerlerin toplamı sonludur.

::: theorem thm:fdet-lidskii (Lidskii teoremi, yalnızca ifade) {lean="none: the library has neither the trace class nor this theorem"}
$T$, ayrılabilir bir karmaşık Hilbert uzayı üzerinde, $\sum_n s_n(T) < \infty$ olan kompakt bir operatör olsun ve $\mu_j$ onun, her biri katlılığı kadar yinelenen, 0'dan farklı özdeğerleri olsun. O zaman $\sum_j |\mu_j| \le \sum_n s_n(T)$'dir ve her $(e_n)$ ortonormal tabanı için
$$ \sum_n \langle e_n, T e_n \rangle = \sum_j \mu_j . $$
:::

İspat için bkz. [@simon2005, Bölüm 3]. Öz-eşlenik bir $T$ için özvektörlerden oluşan bir ortonormal taban vardır ve bu tabanda iki toplam aynıdır. Genel olarak, @ex:fdet-zero-corner örneğindeki gibi, yeterince özvektör olmayabilir.

Lidskii teoremi, her sürekli çekirdek için @eq:fdet-trace-formula eşitliğinin $n = 2$ durumunu da verir. $K^2$ operatörü iki Hilbert-Schmidt operatörünün çarpımıdır, dolayısıyla tekil değerlerinin toplamı sonludur (@sec:fdet-trace-class). 0'dan farklı özdeğerleri $\mu_j^2$'lerdir. Bu durumu kullanmıyoruz.

::: pitfall pit:fdet-trace-class (Sürekli olmak yetmez)
$\int_a^b k(x, x) \, dx$ integrali her sürekli çekirdek için vardır. Bu onu özdeğerler üzerinden bir toplam yapmaz ve $\sum_n s_n$'yi sonlu yapmaz. $n = 1$ ile @eq:fdet-trace-formula için, bir değişkende $\frac12$'den büyük bir Hölder üssü yeter.
:::

::: check chk:fdet-traces
1. $k(x, y) = xy + x^2y^2$ için $\int_0^1 k_2(x, x) \, dx$'i hesaplayın ve @ex:fdet-two-unknowns örneğindeki sıfırlardan bulunan $\mu_1^2 + \mu_2^2$ ile karşılaştırın.
2. $\sum_j \frac{1}{(j - \frac12)^4 \pi^4}$'ü bulmak için $D(\lambda) = \cos \sqrt\lambda$'yı kullanın.
3. $[0, 1]$ üzerinde $k(x, y) = \sqrt{|x - y|}$ olsun. @thm:fdet-trace-formula hangi $n$'ler için iz formülünü verir?
:::
