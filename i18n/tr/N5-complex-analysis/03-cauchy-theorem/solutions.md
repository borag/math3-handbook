---
title: Çözümler
source: content/N5-complex-analysis/03-cauchy-theorem/solutions.md
source_hash: "beb55b7b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cint-curves
1. Doğru parçası $0 \le t \le 1$ için $z(t) = 1 + t(i - 1)$ ve $z'(t) = i - 1$ ile verilir. Çember $0 \le t \le 2\pi$ için $z(t) = -1 + 2e^{it}$ ve $z'(t) = 2i e^{it}$ ile verilir.
2. $-C(0, 1)$ eğrisinin, $t \mapsto 2\pi - t$ değişken değiştirmesiyle.
3. Kenarların uzunlukları $3$, $4$ ve $5$'tir, bu yüzden uzunluk $12$'dir.
:::

::: answer chk:cint-contour-integral
1. $z = t(1 + i)$ ve $dz = (1 + i) \, dt$ ile integral $(1 + i)^3 \int_0^1 t^2 \, dt = \frac{(1 + i)^3}{3} = \frac{-2 + 2i}{3}$ olur.
2. Doğru parçası üzerinde $z^2 = 2i t^2$ olduğundan gerçek kısmı $0$'dır, yani $|e^{z^2}| = 1$. Uzunluk $\sqrt2$'dir ve sınır $\sqrt2$'dir.
3. @prop:cint-circle-powers gereğince birinci integral $0$, ikinci integral $3 \cdot 2\pi i = 6\pi i$'dir.
:::

::: answer chk:cint-primitives
1. Bir ilkel $z^3 - z^2$'dir. $2i$'deki değeri $-8i + 4$, $1$'deki değeri $0$'dır. Demek ki integral $4 - 8i$'dir.
2. Evet, $-1/z$, $1/z^2$ fonksiyonunun bir ilkelidir. @ex:cint-no-log gereğince $1/z$ fonksiyonunun ilkeli yoktur.
3. $F$'nin tanımında. Her $z$ noktası, sabit noktaya $U$ içindeki bir çokgenle bağlanmalıdır ve bir bölge bağlantılı olduğu için bu özelliğe sahiptir.
:::

::: answer chk:cint-goursat
1. $z_0$ noktası her $T_n$ içindedir, $z \in \partial T_n$ noktası da öyle. Bir kümenin iki noktası arasındaki uzaklık en çok kümenin çapı kadardır.
2. İntegral her iki yolda da $0$'dır. Bir ilkel $z^3/3$'tür ve kapalı bir eğri aynı noktada başlayıp biter.
3. Bütün $T_n$'lerin ortak $z_0$ noktası $T$ içindedir ve $f$ orada türevlenebilir olmalıdır.
:::

::: answer chk:cint-disc
1. Evet, her gerçek $c \in (-2, 1)$ noktası etrafında; başka hiçbir nokta etrafında değil. Böyle bir $c$'den çıkan doğru parçası gerçek eksenle yalnızca $c$'de kesişir ya da $1$'in solunda eksenin üzerinde yatar.
2. İki integral de $0$'dır. Birinci integrand tam fonksiyondur. İkincisi $D(3, 2)$ diskinde holomorftur, çünkü $|3 \mp i| = \sqrt{10} > 2$.
3. Burada $\partial f/\partial \bar z = 2 z \bar z = 2|z|^2$ olduğundan integral $2i \int_0^{2\pi} \int_0^1 2r^2 \, r \, dr \, d\theta = 2i \cdot 2\pi \cdot \frac12 = 2\pi i$ olur.
:::

::: answer chk:cint-index
1. Eğri $0$ etrafında saat yönünde üç kez dolanır, bu yüzden $n(\gamma, 0) = -3$.
2. @ex:cint-index-circle gereğince, $\frac12$ çemberin içinde olduğu için birinci integral $2\pi i$'dir. $2$ sınırsız bileşende olduğu için ikinci integral $0$'dır.
3. Her açı $\operatorname{Arg}(i) = \frac{\pi}{2}$'dir. Toplam $2\pi$'dir ve indis $1$'dir.
:::

::: answer chk:cint-homotopy
1. $H(s, t) = e^{2\pi i s} + 3t$ dönüşümü $\mathbb{C}$ içinde bir homotopidir. $0$'dan kaçınan hiçbir homotopi yoktur: $\mathbb{C} \setminus \{0\}$ içinde $1/z$ integralleri eşit olurdu, oysa bunlar $2\pi i$ ve $0$'dır.
2. Evet. $(r, \theta) \mapsto r e^{i\theta}$ dönüşümü dışbükey $(1, 2) \times (-\pi, \pi)$ dikdörtgenini, sürekli tersi $z \mapsto (|z|, \operatorname{Arg} z)$ olan yarıklı dairesel halkaya örter.
3. Hayır. $C(0, 1)$ boyunca $1/z$ integrali $2\pi i \ne 0$'dır, bu yüzden @thm:cint-simply-connected orada geçerli değildir.
:::

::: answer chk:cint-general
1. İndis $|a| < 1$ için $2$, $1 < |a| < 2$ için $1$ ve $|a| > 2$ için $0$'dır.
2. $0 < \rho_1 < \rho_2 < 1$ için $C(0, \rho_2) - C(0, \rho_1)$ çevrimi $0$'da $1 - 1 = 0$ indisine sahiptir ve $|a| \ge 1$ olan her $a$'da $0$ indisine sahiptir. Böylece @thm:cint-general eşit integraller verir.
3. $\frac{z}{z^2 - 1} = \frac12 \big( \frac{1}{z - 1} + \frac{1}{z + 1} \big)$ olduğundan her küçük çember $\pi i$ verir ve integral $2\pi i$'dir.
:::

## Çözümler

::: solution exr:cint-compute-integrals
1. $z^2 + 1$ fonksiyonunun bir ilkeli $\frac{z^3}{3} + z$'dir. $(2 + i)^3 = 2 + 11i$ olduğundan birinci integral $\frac{2 + 11i}{3} + 2 + i = \frac{8 + 14i}{3}$'tür. İkinci için $z = 1 + t(i - 1)$, $\bar z = 1 - t(1 + i)$ ve $dz = (i - 1) \, dt$ alınır. Böylece integral $(i - 1) \int_0^1 (1 - t(1 + i)) \, dt = (i - 1) \frac{1 - i}{2} = i$ olur.
2. Polinomun bir ilkeli vardır, bu yüzden birinci integral $0$'dır. İkincisi @prop:cint-circle-powers gereğince $2\pi i$'dir.
3. Sağ kenarda,
$$ \int_{-1}^{1} \frac{i \, dy}{1 + iy} = i \int_{-1}^{1} \frac{1 - iy}{1 + y^2} \, dy = i \int_{-1}^{1} \frac{dy}{1 + y^2} = \frac{\pi i}{2} , $$
çünkü tek fonksiyon olan kısmın integrali $0$'dır. $z \mapsto iz$ dönüşümü her kenarı bir sonrakine götürür ve $\frac{d(iz)}{iz} = \frac{dz}{z}$'dir. Böylece her kenar $\frac{\pi i}{2}$ verir ve bütün integral $2\pi i$'dir. Bu, karenin $0$ noktasına göre $1$ olan indisiyle uyuşur.
:::

::: solution exr:cint-length-estimates
1. $|z| = 2$ üzerinde $|e^z| = e^{\operatorname{Re} z} \le e^2$ ve $|z^2 + 1| \ge 4 - 1 = 3$'tür. Uzunluk $4\pi$'dir, bu yüzden sınır $\frac{4\pi e^2}{3}$'tür.
2. Doğru parçasının her noktasında $\operatorname{Im} z = 1$'dir, yani $|z| \ge 1$ ve $|z^{-4}| \le 1$'dir. Uzunluk $2$'dir.
3. $R > 2$ için $S_R$ üzerinde $|z^2 + 4| \ge R^2 - 4$'tür ve $S_R$'nin uzunluğu $\pi R$'dir. İntegral en çok $\frac{\pi R}{R^2 - 4}$'tür ve bu $\frac{\pi}{R}$ gibi davranır.
:::

::: solution exr:cint-indices-picture
1. Burada $\gamma(t) = \frac32 \cos t + \frac{i}{2} \sin t$ saat yönünün tersine dolanılan bir elipstir. Böylece $n(\gamma, 0) = 1$ ve, $2$ dışarıda kaldığı için, $n(\gamma, 2) = 0$'dır.
2. $t \in (\frac{2\pi}{3}, \frac{4\pi}{3})$ için $1 + 2\cos t$ çarpanı negatiftir ve eğri, gerçek eksenle $0$ ve $1$'de kesişen küçük bir iç ilmekten geçer. Dış ilmek gerçek eksenle $0$ ve $3$'te kesişir. $0.5$'ten sağa giden ışın eğriyi $1$ ve $3$'te keser, her ikisinde de yukarı doğru, bu yüzden indis $2$'dir. $2$'den sağa giden ışın yalnızca $3$'te keser ve indis $1$'dir. $-1$'den sola giden ışın eğriyi kesmez, bu yüzden indis $0$'dır.
3. Çemberler kesişmez, çünkü $|2 - 0| = 2 > 1 + \frac12$'dir. İndis $|a| < 1$ için $2$, $|a - 2| < \frac12$ için $-1$ ve izin dışındaki bütün öbür noktalarda $0$'dır.
:::

::: solution exr:cint-reverse-join
1. Her iki eğri de $0$'dan $1 + i$'ye gider. $f(z) = z$ için iki integral de $\frac{(1 + i)^2}{2} = i$'dir. $\bar z$ için $\gamma_1$ doğru parçası $\int_0^1 t \, dt = \frac12$ verir, $z = 1 + it$ ile $\gamma_2$ ise $\int_0^1 (1 - it) i \, dt = i + \frac12$ verir, böylece $\gamma_1 + \gamma_2$ için $1 + i$ bulunur. $-\gamma_3$ boyunca $z = t(1 + i)$ ve $\int_0^1 t(1 - i)(1 + i) \, dt = 1$'dir.
2. $z$ fonksiyonunun ilkeli $z^2/2$'dir, bu yüzden integrali yalnızca uç noktalara bağlıdır. $\bar z$ fonksiyonunun ilkeli yoktur. $i$ farkı, kapalı üçgen boyunca integraldir ve @exr:cint-conjugate-area alıştırmasındaki gibi alanı $\frac12$ ile $2i$'nin çarpımıdır.
3. Uzunluk $1 + 1 + \sqrt2 = 2 + \sqrt2$'dir.
:::

::: solution exr:cint-conjugate-area
1. $z = c + re^{it}$ ile $\bar z \, dz = (\bar c + re^{-it}) \, ire^{it} \, dt = (i r \bar c e^{it} + ir^2) \, dt$ buluruz. Birinci terimin integrali $0$'dır, ikincisi $2\pi i r^2$ verir.
2. $f(z) = \bar z$ fonksiyonu pürüzsüzdür ve $\partial f/\partial \bar z = 1$'dir. @eq:cint-green gereğince $\oint_\gamma \bar z \, dz = 2i \iint_D 1 \, dx \, dy = 2i \operatorname{Area}(D)$.
3. Üçgenin alanı $\frac12$'dir, bu yüzden integral $i$'dir; @sec:cint-goursat kısmında bulunduğu gibi.
:::

::: solution exr:cint-primitive-gauss
1. Bir ilkel $F(z) = \frac12 e^{z^2}$'dir. İntegral $F(-1) - F(1) = \frac12 (e - e) = 0$'dır.
2. Eğri $\gamma(0) = 0$'dan $\gamma(1) = 1$'e gider, bu yüzden integral $\frac12 (e - 1)$'dir.
3. $e^{z^2}$ bir tam fonksiyondur ve $\mathbb{C}$ yıldız biçimlidir, bu yüzden @thm:cint-cauchy-disc bir ilkel verir. $(p e^{z^2})' = e^{z^2}$ ise $p' + 2zp = 1$'dir. Derecesi $d$ olan $p \ne 0$ için sol tarafın derecesi $d + 1 \ge 1$'dir, $p = 0$ için ise $0$'dır. İkisi de $1$ sabitine eşit değildir.
:::

::: solution exr:cint-two-paths
1. Sağ yarı düzlemde esas logaritma bir ilkeldir, bu yüzden sağ yarı $\log i - \log(-i) = \pi i$ verir. Sol yarı, $t$'nin $-\frac{\pi}{2}$'den $-\frac{3\pi}{2}$'ye inmesiyle $e^{it}$'dir ve $\int i \, dt = -\pi i$ verir.
2. $z = |z| e^{i\theta}$ ve $0 < \theta < 2\pi$ için $L(z) = \log |z| + i\theta$ olsun. Bu fonksiyon $[0, \infty)$ boyunca yarıklı düzlemde holomorftur, $L' = 1/z$ ve $L(-1) = \pi i$'dir. Çemberin sol yarısı bu düzlemdedir. Böylece integral $L(i) - L(-i) = \frac{\pi i}{2} - \frac{3\pi i}{2} = -\pi i$ olur.
3. İntegral $\int_{-\pi/2}^{5\pi/2} i \, dt = 3\pi i$'dir. $\gamma_1$ ve $\gamma_2$ eğrileri $-i$'den $i$'ye gidiyorsa $\gamma_1 - \gamma_2$ kapalıdır ve integrali, $0$ noktasına göre indisinin $2\pi i$ katıdır. Böylece bütün değerler $\pi i + 2\pi i \mathbb{Z}$ içindedir. Her $\pi i + 2\pi i k$ değeri elde edilir: sağ yarıyı, $-i$'den başlayarak $C(0, 1)$ etrafında $k$ tur attıktan sonra ekleyin; $k < 0$ ise geriye doğru dolanın.
:::

::: solution exr:cint-index-components
1. $a$'dan $\gamma^*$'a olan uzaklığı $\delta$ olsun ve $|h| < \delta/2$ alalım:
$$ \frac{1}{z - a - h} - \frac{1}{z - a} = \frac{h}{(z - a - h)(z - a)} . $$
$2\pi i h$'ye bölün ve integral alın. $h \to 0$ iken integrand, $\gamma^*$ üzerinde düzgün olarak $(z - a)^{-2}$'ye yakınsar, çünkü paydalar $\delta^2/2$'nin üstünde kalır. Her $h_n \to 0$ dizisine @prop:cint-uniform-limit uygulayın.
2. $(z - a)^{-2}$ fonksiyonunun $\mathbb{C} \setminus \{a\}$ üzerinde ilkeli $-(z - a)^{-1}$'dir, bu yüzden kapalı $\gamma$ eğrisi boyunca integrali $0$'dır.
3. $\mathbb{C} \setminus \gamma^*$ açık kümesinin bir bileşeni açık ve bağlantılıdır, yani bir bölgedir ve bir bölgede türevi $0$ olan fonksiyon sabittir (@thm:hol-zero-derivative). @alg:cint-index algoritmasının programı, salyangoz eğrisi $400$ köşeli bir çokgen olarak alındığında $0.5$, $2$ ve $-1$ noktalarında $2$, $1$ ve $0$ verir.
:::

::: solution exr:cint-exp-series
1. $e^z / z = \sum_{n \ge 0} z^{n - 1}/n!$ serisi çember üzerinde düzgün yakınsar. Yalnızca $n = 0$ terimi kalır ve integral $2\pi i$'dir.
2. $z = e^{it}$ ile $\frac{e^z}{z} \, dz = i e^{e^{it}} \, dt$ ve $e^{e^{it}} = e^{\cos t} (\cos(\sin t) + i \sin(\sin t))$ olur. Böylece $i \int_0^{2\pi} e^{e^{it}} \, dt = 2\pi i$ olur. $\int_0^{2\pi} e^{e^{it}} \, dt = 2\pi$ ifadesinin gerçek ve sanal kısımları iki integrali verir.
3. Şimdi yalnızca $n = 1$ terimi kalır ve $\oint \frac{e^z}{z^2} \, dz = 2\pi i$'dir. $z = e^{it}$ ile integrand $i e^{\cos t} e^{i(\sin t - t)} \, dt$ olur. Böylece $\int_0^{2\pi} e^{\cos t} \cos(t - \sin t) \, dt = 2\pi$.
:::

::: solution exr:cint-trapezoid-compute
1. $|T_N| = 2\pi/(2^N - 1)$ hataları $N = 5$, $10$, $20$ ve $40$ için yaklaşık $0.2027$, $6.142 \cdot 10^{-3}$, $5.992 \cdot 10^{-6}$ ve $5.715 \cdot 10^{-12}$'dir. Program bu değerleri $10^{-16}$ çevresindeki yuvarlama hataları farkıyla verir.
2. Toplam $\frac{1}{N} \sum_k e^{z_k} z_k^{-k}$'dir ve $\omega$'nın kuvvetlerinin toplamı, $N$'nin $m - k$'yi böldüğü $z^m/m!$ terimlerini korur. Böylece $\frac{1}{2\pi i} T_N = \sum_{j \ge 0} \frac{1}{(k + jN)!}$ olur ve hata en çok yaklaşık $1/32! \approx 3.8 \cdot 10^{-36}$'dır. Program $1/k!$ değerini son basamağa kadar verir.
3. Şimdi $a_m = -1.1^{-m - 1}$'dir ve @eq:cint-trapezoid-error hatayı $2\pi/(1.1^N - 1)$ verir; yaklaşık $10.3$, $3.94$, $1.10$ ve $0.142$. $q = r/\rho = 1/1.1$ oranı $1$'e yakındır, çünkü $1.1$'deki kutup çembere yakındır.
:::

::: solution exr:cint-lean
Üs bir tam sayı olarak yazıldığında iki lemma iki ifadeyi verir.

```lean
import Mathlib

open Complex

example (c : ℂ) : (∮ z in C(c, 1), (z - c)⁻¹) = 2 * Real.pi * I :=
  circleIntegral.integral_sub_center_inv c one_ne_zero

example (c : ℂ) (R : ℝ) : (∮ z in C(c, R), (z - c) ^ (2 : ℤ)) = 0 :=
  circleIntegral.integral_sub_zpow_of_ne (by norm_num) c c R
```

Birinci lemma, @prop:cint-circle-powers önermesindeki gibi $R \ne 0$ ister, çünkü yarıçapı $0$ olan çember $0$ verir. İkinci lemma her $w$ merkezi ve her $R$ için geçerlidir. $n \ne -1$ için fonksiyonun çember üzerinde bir ilkeli varsa değer $0$'dır. Mathlib, integrallenebilir olmayan bir fonksiyonun integralini $0$ olarak tanımlar, bu yüzden $w$'nin çember üzerinde olduğu durumlar için bir varsayım gerekmez.
:::

::: solution exr:cint-goursat-rectangle
1. Dört sınır birlikte $\partial Q$ boyunca bir kez, her iç doğru parçası boyunca ise zıt yönlerde iki kez dolanır. Bu integraller birbirini götürür.
2. $d$, $Q$'nun köşegeni ve $\ell$ çevre uzunluğu olsun. Dört parçadan birinde, $Q_1$ için, $|\oint_{\partial Q_1} f| \ge \frac14 |\oint_{\partial Q} f|$ olur. Tekrarlamak, köşegeni $d/2^n$, çevre uzunluğu $\ell/2^n$ ve $|\oint_{\partial Q} f| \le 4^n |\oint_{\partial Q_n} f|$ olan iç içe $Q_n$ dikdörtgenlerini verir. Ortak $z_0$ noktaları $U$ içindedir. $f(z) = f(z_0) + f'(z_0)(z - z_0) + \eta(z)(z - z_0)$ yazın; burada $\eta(z) \to 0$'dır. Doğrusal kısmın ilkeli vardır, bu yüzden $|\oint_{\partial Q_n} f| \le \max_{Q_n} |\eta| \cdot \frac{d}{2^n} \cdot \frac{\ell}{2^n}$ olur. Dolayısıyla $|\oint_{\partial Q} f| \le d \ell \max_{Q_n} |\eta| \to 0$. $Q$'nun köşegeni ve çevre uzunluğu, $T$'nin çapının ve çevre uzunluğunun yerini alır.
3. $U$ içindeki bir diskte @exr:cint-primitive-rectangles bir ilkel verir, bu yüzden diskteki her üçgen için $\partial T$ boyunca integral $0$'dır. $T \subseteq U$ üçgeni için, $U$ içindeki diskler kompakt $T$ kümesini örter. Bu örtünün bir Lebesgue sayısı $\lambda$ olsun (@thm:cpt-lebesgue-number). Her küçük üçgenin çapı $\lambda$'dan küçük olana kadar $T$'yi orta nokta bölmesiyle kesin. Her biri bir diskin içindedir ve sınır integrallerinin toplamı, @eq:cint-four-triangles içindeki gibi, $\oint_{\partial T} f$ olur.
:::

::: solution exr:cint-primitive-rectangles
1. $w = \operatorname{Re} z + i \operatorname{Im} c$ köşesi için $|w - c| = |\operatorname{Re}(z - c)| \le |z - c|$'dir. İki doğru parçasının her noktasının $c$'ye uzaklığı en çok $|z - c| < R$'dir. Böylece $\sigma_z$, $D$ içindedir.
2. Gerçek $h$ için $\sigma_{z + h}$ ve $\sigma_z$ yolları $[z, z + h]$ ile birlikte, kenarları eksenlere paralel, belki genişliği $0$ olan bir dikdörtgeni sınırlar. Sınır integrali $0$'dır, bu yüzden $F(z + h) - F(z) = \int_{[z, z + h]} f$ olur. Sanal $h$ için $\sigma_{z + h}$, $\sigma_z$ ve ardından $[z, z + h]$'dir.
3. @lem:cint-derivative-integral lemmasındaki gibi $\int_{[z, z + h]} f = h f(z) + o(|h|)$'dir. Böylece $\partial F/\partial x = f$ ve $h = ik$ ile $\partial F/\partial y = i f$ olur. Her iki kısmi türev de süreklidir ve $\partial F/\partial y = i \, \partial F/\partial x$'tir. Böylece @thm:hol-cr-sufficient gereğince $F$ holomorftur ve $F' = \partial F/\partial x = f$.
:::

::: solution exr:cint-close-curves
1. Maksimum vardır ve $\delta$'dan küçüktür, bu yüzden $\eta > 0$'dır. İki eğri de düzgün süreklidir, bu da $n$'yi verir. $t_j = \frac{j}{n}$ olsun. $s \in [t_j, t_{j + 1}]$ için $|\gamma_0(s) - \gamma_0(t_j)| < \eta/2$ ve
$$ |\gamma_1(s) - \gamma_0(t_j)| \le |\gamma_1(s) - \gamma_1(t_j)| + |\gamma_1(t_j) - \gamma_0(t_j)| < \frac{\eta}{2} + \delta - \eta < \delta . $$
2. $F_j$, $f$'nin $D_j = D(\gamma_0(t_j), \delta)$ üzerinde bir ilkeli ve $\sigma_j = [\gamma_0(t_j), \gamma_1(t_j)]$ olsun. $\sigma_j$ doğru parçası, hem $D_j$ hem $D_{j - 1}$ içindedir; bu diskler dışbükeydir ve doğru parçasının iki ucunu da içerir. @thm:cint-primitive-integral gereğince $f$'nin sırasıyla $[t_j, t_{j + 1}]$ üzerinde $\gamma_0$ boyunca, sonra $\sigma_{j + 1}$ boyunca, sonra $[t_j, t_{j + 1}]$ üzerinde $\gamma_1$ boyunca geriye doğru, sonra $\sigma_j$ boyunca geriye doğru integrali $0$'dır. $j$ üzerinden toplayın. Kapalı eğriler için $\sigma_n = \sigma_0$ olduğundan $\sigma_j$ doğru parçaları birbirini götürür. Böylece $\oint_{\gamma_0} f - \oint_{\gamma_1} f = 0$.
3. $U = \mathbb{C} \setminus \{a\}$ ve $f(z) = 1/(z - a)$ alın. O zaman her $s$ için $D(\gamma_0(s), \delta) \subseteq U$'dur. Her $[t_j, t_{j + 1}]$ üzerinde doğrusal parametrelenmiş, $\gamma_0(t_j)$ noktalarından geçen bir çokgen için, $\gamma_0$'ın düzgün sürekliliği $N$ yeterince büyük olunca $|\gamma_0(s) - P(s)| < \delta$ verir.
:::

::: solution exr:cint-square-root
1. @cor:cint-log-simply-connected gereğince $e^g = f$ olan bir $g$ vardır ve $h = e^{g/2}$ için $h^2 = f$'dir. O zaman $-h$ ikinci bir kareköktür. $h_1^2 = h_2^2 = f$ ise $h_1/h_2$ bölümü $\{1, -1\}$ değerlerini alan sürekli bir fonksiyondur, bu yüzden @prop:mcon-constant gereğince $U$ bölgesinde sabittir.
2. $1 - 1/z^2 = -s$ ve $s \ge 0$ ise $z^2 = 1/(1 + s) \in (0, 1]$ ve $z \in [-1, 1]$'dir. Demek ki $z \notin [-1, 1]$ için $1 - 1/z^2$ değeri, esas karekökün holomorf olduğu yarıklı düzlemdedir. $h(z) = z \sqrt{1 - 1/z^2}$ fonksiyonu orada holomorftur ve $h(z)^2 = z^2 - 1$'dir. Dolayısıyla @cor:cint-log-simply-connected gerekli bir koşul değil, yeterli bir koşul verir.
3. $h^2 = z$ olduğundan $2 h h' = 1$'dir, yani $h$'nin sıfırı yoktur ve $h'/h = \frac{1}{2z}$'dir. Böylece $\oint_{C(0, 1)} \frac{h'}{h} \, dz = \pi i$. $w = h(z)$ ile aynı integral $\oint_{h \circ C(0, 1)} \frac{dw}{w}$ olur ve bu, @thm:cint-index-integer gereğince $2\pi i$'nin bir tam sayı katıdır. $\pi i$ değeri bu biçimde değildir.
:::

::: solution exr:cint-fresnel
1. $z = Re^{i\theta}$ yayı üzerinde $|e^{-z^2}| = e^{-R^2 \cos 2\theta}$'dir. $\cos 2\theta$ fonksiyonu $[0, \frac{\pi}{4}]$ üzerinde içbükeydir, bu yüzden $1 - \frac{4\theta}{\pi}$ kirişinin üstündedir. Böylece yay boyunca integral en çok şu değerdir:
$$ R \int_0^{\pi/4} e^{-R^2 (1 - 4\theta/\pi)} \, d\theta = \frac{\pi}{4R} \big( 1 - e^{-R^2} \big) \to 0 . $$
Uzunluk kestirimi burada yalnızca $\frac{\pi R}{4}$ sınırını verir, çünkü $\theta = \frac{\pi}{4}$'te $\cos 2\theta = 0$'dır.
2. $z = t e^{i\pi/4}$ ışını üzerinde $z^2 = it^2$ ve $dz = e^{i\pi/4} \, dt$'dir. @thm:cint-cauchy-disc gereğince $\int_0^R e^{-x^2} \, dx + \int_{\text{yay}} e^{-z^2} \, dz - e^{i\pi/4} \int_0^R e^{-it^2} \, dt = 0$. $R \to \infty$ iken @thm:gaussian-integral, $e^{i\pi/4} \int_0^\infty e^{-it^2} \, dt = \frac{\sqrt{\pi}}{2}$ verir.
3. $e^{-i\pi/4} = \frac{1 - i}{\sqrt2}$ ve $e^{-it^2} = \cos t^2 - i \sin t^2$ olduğundan gerçek ve sanal kısımlar $\int_0^\infty \cos t^2 \, dt = \int_0^\infty \sin t^2 \, dt = \frac{\sqrt{\pi}}{2\sqrt2}$ verir.
:::

::: solution exr:cint-dixon
1. Köşegen dışında $g$ süreklidir. $(w_0, w_0)$ noktasının yakınında, $w_0$ etrafında $U$ içinde bir $D$ diski alın. $z, w \in D$ için $f$, $f'$ fonksiyonunun bir ilkelidir, yani $f(z) - f(w) = \int_{[w, z]} f'$ ve
$$ g(z, w) = \int_0^1 f'(w + s(z - w)) \, ds , $$
Bu eşitlik $z = w$ için de geçerlidir. $f'$ sürekli olduğundan bu, $(z, w)$'ye göre süreklidir.
2. $w \in U \cap V$ için $h(w) = \oint_\Gamma \frac{f(z)}{z - w} \, dz - 2\pi i \, n(\Gamma, w) f(w)$'dir ve son terim $0$'dır. $U$ dışındaki bir nokta $\Gamma^*$ üzerinde değildir ve indisi $0$'dır, bu yüzden $V$ içindedir. @thm:cint-index-integer gereğince $V$ kümesi açıktır.
3. $U$ üzerinde $h$ süreklidir ve her üçgenin sınırı boyunca integrali, Fubini teoremi ve $g(\cdot, w)$ için Goursat teoremi gereğince $0$'dır. Bölüm 4'teki Morera teoremi gereğince holomorftur. $V$ üzerinde Cauchy türünden bir integraldir ve Bölüm 4 gereğince holomorftur. $V$ kümesi $|w|$ büyük olan bütün $w$'leri içerir ve orada $|h(w)| \le L(\Gamma) \max |f| / \operatorname{dist}(w, \Gamma^*) \to 0$'dır. Böylece $h$, limiti $0$ olan sınırlı bir tam fonksiyondur ve Liouville teoremi gereğince $h = 0$'dır. $w \in U \setminus \Gamma^*$ için bu, integral formülüdür. $F(z) = (z - w) f(z)$'ye uygulanınca $0 = n(\Gamma, w) F(w) = \frac{1}{2\pi i} \oint_\Gamma f(z) \, dz$ verir.
:::

::: solution exr:cint-pringsheim
1. Böyle bir bölmesi olan kareye iyi diyelim. Bir karenin dört çeyreği iyiyse kare iyidir. $Q$ iyi olmasın. O zaman bir çeyrek iyi değildir ve tekrar, iyi olmayan, ortak noktası $z_0 \in U$ olan iç içe $Q_n$ kareleri verir. $f$, $z_0$'da türevlenebilir olduğundan, $|z - z_0| < r$ için $|f(z) - f(z_0) - f'(z_0)(z - z_0)| < \varepsilon |z - z_0|$ olan bir $r > 0$ vardır. Büyük $n$ için $Q_n \subseteq D(z_0, r)$'dir ve $Q_n$, $z_0$ noktasıyla kendi iyi bölmesidir; bu bir çelişkidir.
2. İç kenarlar zıt yönlerde iki kez dolanıldığından $Q_j$'lerin sınır integrallerinin toplamı $\oint_{\partial Q} f$ olur. $Q_j$ üzerinde, ilkeli olan $f(z_j) + f'(z_j)(z - z_j)$ doğrusal fonksiyonunu çıkarın. Geriye kalan, $\partial Q_j$ üzerinde en çok $\varepsilon \operatorname{diam}(Q_j)$'dir, bu yüzden $|\oint_{\partial Q_j} f| \le 4\varepsilon \sqrt2 \, s_j^2$. Toplam en çok $4\sqrt2 \, \varepsilon \operatorname{Area}(Q)$'dur ve $\varepsilon$ keyfîdir.
3. Üçgen ispatı her adımda integrali en büyük olan parçayı seçer, bu yüzden tek bir iç içe diziyi izler ve $T$'nin sonlu bir örtüsüne ihtiyaç duymaz. Bir köşesi $c$'de olan üçgenler, yıldız biçimli bir kümede @cor:cint-primitive-star sonucunun gerektirdiği şeydir. Dikdörtgenler bir ilkeli yalnızca eksenlere paralel yollarla verir, @exr:cint-primitive-rectangles alıştırmasındaki gibi; bu bir diskte işe yarar ama her yıldız biçimli kümede yaramaz.
:::
