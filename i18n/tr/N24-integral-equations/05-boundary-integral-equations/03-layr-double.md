---
title: Çift tabaka
source: content/N24-integral-equations/05-boundary-integral-equations/03-layr-double.md
source_hash: "b859c86b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:layr-opening kısmında çözüm, dipollerin kenar üzerindeki bir integraliydi. Şimdi bu fonksiyona bir ad veriyor ve eğrideki limitlerini hesaplıyoruz.

$\varphi \in C(\Gamma)$ olsun. Aşağıdaki fonksiyona $\varphi$'nin **çift tabaka potansiyeli** (double layer potential) denir:
$$ D\varphi(x) = \int_\Gamma \frac{\partial \Phi(x - y)}{\partial n(y)} \, \varphi(y) \, ds(y) = \int_\Gamma \frac{(x - y) \cdot n(y)}{2\pi |x - y|^2} \, \varphi(y) \, ds(y) , \qquad x \notin \Gamma . $$ {#eq:layr-double}
$\varphi$'ye bunun yoğunluğu deriz. Ad, birbirinden küçük bir uzaklıkta duran, zıt yüklü iki tabakadan gelir.

Sabit $y$ için çekirdek $x \ne y$ iken $x$'e göre harmoniktir. $\Gamma$'ya uzaklığı pozitif olan bir disk üzerinde, $x$'e göre bütün türevleri, $y \in \Gamma$ için düzgün olarak sınırlıdır. Demek ki integral altında türev alabiliriz (@thm:mct-parameter-derivative) ve $D\varphi$, $\Omega$'da ve $\Omega'$'da harmoniktir. Uzakta küçüktür. Çekirdek en çok $\frac{1}{2\pi |x - y|}$'dir ve $x$'e göre türevleri $|x - y|^{-2}$ mertebesindendir, dolayısıyla $\varphi$'ye bağlı bir $A$ sayısıyla
$$ |D\varphi(x)| \le \frac{A}{|x|} , \qquad |\nabla D\varphi(x)| \le \frac{A}{|x|^2} \qquad \text{şu büyük olduğunda: } |x| , $$ {#eq:layr-double-decay}
olur.

## Eğri üzerindeki çekirdek

$x$, $\Gamma$ üzerindeyse, $y \to x$ iken çekirdeğin hem payı hem paydası 0'a gider. $C^2$ sınıfından bir eğri için oranın bir limiti vardır.

::: lemma lem:layr-kernel (Çekirdek süreklidir) {lean="none: the library has no closed curves of class C^2 with their normals and no layer potentials"}
$x, y \in \Gamma$ için
$$ k(x, y) = \frac{(x - y) \cdot n(y)}{2\pi |x - y|^2} \quad (x \ne y) , \qquad k(x, x) = - \frac{\kappa(x)}{4\pi} . $$ {#eq:layr-kernel}
olsun. O zaman $k$, $\Gamma \times \Gamma$ üzerinde süreklidir.
:::

::: proof
$\Gamma$'nın her nokta çiftinin, $|t - \tau| \le \pi$ olan $t$ ve $\tau$ parametreleri vardır. Kalanı bir integral olan Taylor formülü şunu söyler:
$$ \gamma(t) = \gamma(\tau) + (t - \tau) \, \gamma'(\tau) + (t - \tau)^2 R(t, \tau) , \qquad R(t, \tau) = \int_0^1 (1 - \sigma) \, \gamma''(\tau + \sigma (t - \tau)) \, d\sigma . $$
Ayrıca $B(t, \tau) = \int_0^1 \gamma'(\tau + \sigma(t - \tau)) \, d\sigma$ ile $\gamma(t) - \gamma(\tau) = (t - \tau) \, B(t, \tau)$ yazarız. $\gamma''$ ve $\gamma'$ düzgün sürekli olduğundan $R$ ve $B$ fonksiyonları iki değişkende birlikte süreklidir. @lem:layr-tube içindeki madde 1 gereğince $|t - \tau| \le \pi$ için $B(t, \tau) \ne 0$'dır.

$\gamma'(\tau)$'nun $n(\tau)$ ile iç çarpımı 0'dır. Demek ki $0 < |t - \tau| \le \pi$ için $(t - \tau)^2$ çarpanı sadeleşir ve
$$ k(\gamma(t), \gamma(\tau)) = \frac{R(t, \tau) \cdot n(\tau)}{2\pi \, |B(t, \tau)|^2} . $$ {#eq:layr-kernel-smooth}
olur. Sağ taraf $|t - \tau| \le \pi$ için, $t = \tau$'da da, süreklidir. Orada $R = \frac12 \gamma''(t)$ ve $B = \gamma'(t)$'dir, dolayısıyla @eq:layr-curvature gereğince değeri şudur:
$$ \frac{\gamma''(t) \cdot n(t)}{4\pi |\gamma'(t)|^2} = - \frac{\kappa(t)}{4\pi} . $$
:::

İspat, $\gamma$'nın ikinci türevini gerektirir, üçüncü türevini gerektirmez. Köşegen boyunca bir limitten fazlasını da gösterir: $x$ ve $y$ aynı anda hareket edebilir. Programda matrisin köşegeni, komşu bir yerden alınan bir değer değil, $-\frac{\kappa}{4\pi}$ değeridir.

$K$, çekirdeği bu olan operatör olsun:
$$ (K\varphi)(x) = \int_\Gamma k(x, y) \, \varphi(y) \, ds(y) , \qquad x \in \Gamma . $$ {#eq:layr-operator}
@lem:layr-tube içindeki madde 1 gereğince $\Gamma$'nın $x$'e uzaklığı $\rho$'dan küçük olan noktaları, uzunluğu en çok bir sabit çarpı $\rho$ olan bir küme oluşturur. Demek ki $ds$ uzunluğuyla $\Gamma$, @eq:fdet-balls içinde $d = 1$ ile, @sec:fdet-alternative kısmındaki uzaylardan biridir. @thm:fdet-weak-compact gereğince $K$, $C(\Gamma)$ ve $L^2(\Gamma)$ üzerinde kompakt bir operatördür. @lem:layr-gauss içindeki orta durum şudur:
$$ K 1 = - \tfrac12 . $$ {#eq:layr-operator-one}

## Sıçrama

Gauss lemmasındaki üç sayı, $-1$, $-\frac12$ ve $0$, ne beklememiz gerektiğini gösterir. $D1$ potansiyeli $\Gamma$'da sıçrar ve $\Gamma$ üzerindeki değer iki limitin ortalamasıdır. Sonraki teorem aynısını her sürekli yoğunluk için söyler. Fikri, $\varphi$'den onun $\Gamma$'nın en yakın noktasındaki değerini çıkarmaktır. Yoğunluğun kalanı, çekirdeğin büyük olduğu yerde küçüktür.

::: theorem thm:layr-double-jump (Çift tabaka potansiyelinin sıçraması) {lean="none: the library has no layer potentials and no jump relations"}
$\varphi \in C(\Gamma)$ olsun. $\Omega$ üzerindeki $D\varphi$ fonksiyonu $\Omega \cup \Gamma$ üzerinde sürekli bir fonksiyona, $\Omega'$ üzerindeki $D\varphi$ ise $\Omega' \cup \Gamma$ üzerinde sürekli bir fonksiyona genişler. İçeriden ve dışarıdan sınır değerleri şunlardır:
$$ (D\varphi)^{\mathrm{in}} = K\varphi - \tfrac12 \varphi , \qquad (D\varphi)^{\mathrm{ex}} = K\varphi + \tfrac12 \varphi . $$ {#eq:layr-double-jump}
:::

::: proof
Plan: çekirdeğin mutlak değerinin integralini, $\Gamma$'nın yakınındaki bütün $x$'ler için ortak bir sayıyla sınırlarız. Sonra $\varphi - \varphi(x_0)$ yoğunluğu için $x$ noktasını $\Gamma$'nın en yakın $x_0$ noktasıyla karşılaştırırız. Sonunda Gauss lemması, $\varphi(x_0)$ sabitine ait parçayı verir.

*Adım 1: düzgün bir sınır.* $x \notin \Gamma$ olsun, $x_0 \in \Gamma$, $x$'e en yakın bir nokta olsun ve $\delta = |x - x_0|$ olsun. $y \in \Gamma$ için $r = |x_0 - y|$ olsun. @lem:layr-tube içindeki madde 2 gereğince
$$ |(x - y) \cdot n(y)| \le |x - x_0| + |(x_0 - y) \cdot n(y)| \le \delta + C r^2 . $$
$|x - y| \ge \delta$'dır ve @eq:layr-near gereğince $|x - y| \ge \frac r2$'dir. Demek ki $5 |x - y|^2 \ge \delta^2 + r^2$'dir ve $5 < 2\pi$ olduğundan
$$ \Big| \frac{\partial \Phi(x - y)}{\partial n(y)} \Big| \le \frac{\delta + C r^2}{\delta^2 + r^2} \le \frac{\delta}{\delta^2 + r^2} + C . $$ {#eq:layr-kernel-bound}
olur. $t_0$ ve $\tau$, $x_0$ ve $y$'nin $|\tau - t_0| \le \pi$ olan parametreleri olsun. @lem:layr-tube içindeki madde 1 gereğince $r \ge \frac1C |\tau - t_0|$ ve $|\gamma'| \le C$'dir. Buradan
$$ \int_\Gamma \frac{\delta}{\delta^2 + r^2} \, ds(y) \le C \int_{-\infty}^\infty \frac{\delta}{\delta^2 + \tau^2/C^2} \, d\tau = \pi C^2 . $$
çıkar. $M = \pi C^2 + C |\Gamma|$ ile bu şunu verir:
$$ \int_\Gamma \Big| \frac{\partial \Phi(x - y)}{\partial n(y)} \Big| \, ds(y) \le M \qquad \text{şunların hepsi için: } x \in \mathbb{R}^2 . $$ {#eq:layr-kernel-integral}
$x \in \Gamma$ için bu doğrudur, çünkü o zaman çekirdek en çok $C$'dir.

*Adım 2: karşılaştırma.* $x \notin \Gamma$ için, 1. adımdaki $x_0$ ve $\delta$ ile
$$ w(x) = \int_\Gamma \frac{\partial \Phi(x - y)}{\partial n(y)} \, \big( \varphi(y) - \varphi(x_0) \big) \, ds(y) , \qquad w_0(x_0) = \int_\Gamma k(x_0, y) \, \big( \varphi(y) - \varphi(x_0) \big) \, ds(y) . $$
olsun. $\delta \to 0$ iken $w(x) - w_0(x_0)$'ın, $x$'e göre düzgün olarak, 0'a yakınsadığını gösterelim. $\varepsilon > 0$ olsun. $\varphi$ düzgün sürekli olduğundan, $|y - x_0| < \eta$ için $|\varphi(y) - \varphi(x_0)| \le \varepsilon$ olan bir $\eta > 0$ vardır. @eq:layr-kernel-integral gereğince $\Gamma$'nın bu parçası iki integralin her birine en çok $M \varepsilon$ verir. Şimdi $|y - x_0| \ge \eta$ olsun. O zaman @eq:layr-near gereğince $|x - y| \ge \frac\eta2$'dir. $\frac{(x - y) \cdot n(y)}{2\pi |x - y|^2}$ fonksiyonu, $y \in \Gamma$, $|x - y| \ge \frac\eta2$ ve $x$'in sabit büyük bir diskte olduğu bütün $(x, y)$'lerin kümesi üzerinde düzgün süreklidir. Demek ki $\delta$ küçükse $(x, y)$ ve $(x_0, y)$ için değerleri arasındaki fark en çok $\varepsilon$'dur. Bu parça farka en çok $2 \max |\varphi| \, |\Gamma| \, \varepsilon$ verir. Birlikte, $\delta$'sı küçük olan bütün $x$'ler için $|w(x) - w_0(x_0)| \le (2M + 2 \max|\varphi| \, |\Gamma|) \, \varepsilon$ olur.

*Adım 3: sabit.* @eq:layr-operator-one gereğince $w_0(x_0) = (K\varphi)(x_0) + \frac12 \varphi(x_0)$'dır. $x \in \Omega$ için çekirdeğin integrali $-1$'dir, dolayısıyla $D\varphi(x) = w(x) - \varphi(x_0)$'dır. $x \in \Omega'$ için 0'dır, dolayısıyla $D\varphi(x) = w(x)$'tir. Buradan, $\delta \to 0$ iken düzgün olarak,
$$ D\varphi(x) - \big( K\varphi - \tfrac12 \varphi \big)(x_0) \to 0 \quad (x \in \Omega) , \qquad D\varphi(x) - \big( K\varphi + \tfrac12 \varphi \big)(x_0) \to 0 \quad (x \in \Omega') . $$
$x$, bir $z \in \Gamma$ noktasına herhangi bir yolla yakınsasın. O zaman $\delta \to 0$ ve $x_0 \to z$ olur. $K\varphi \pm \frac12 \varphi$ fonksiyonları $\Gamma$ üzerinde süreklidir. Demek ki $D\varphi(x)$ onların $z$'deki değerine yakınsar ve genişletilmiş fonksiyonlar süreklidir.
:::

Demek ki dışarıdan limit eksi içeriden limit $\varphi$'dir ve ikisinin ortalaması $K\varphi$'dir (@fig:layr-double). Limitler, $x$'in eğriye yakınsadığı her yol için vardır. $D\varphi$'nin normal türevi üzerine bir şey söylemiyoruz. Yalnızca daha iyi yoğunluklar için vardır ve ona gereksinimimiz yok.

::: figure fig:layr-double {fig=n24-layr-double width=0.8}
@sec:layr-opening kısmındaki elips üzerinde $\varphi(x) = 1 + \frac14 x_1$ yoğunluğunun çift tabaka potansiyeli, $x_2 = 0$ doğrusu üzerinde. Fonksiyon $x_1 = -2$'de $\varphi = \frac12$ kadar, $x_1 = 2$'de $\varphi = \frac32$ kadar sıçrar. Limitler arasındaki iki nokta $K\varphi$'nin değerleridir.
:::

::: example ex:layr-disc-kernel (Disk)
$\Gamma$, 0 çevresindeki $r$ yarıçaplı çember olsun, dolayısıyla $n(y) = \frac yr$'dir. $x, y \in \Gamma$ için $(x - y) \cdot y = x \cdot y - r^2$ ve $|x - y|^2 = 2(r^2 - x \cdot y)$'dir. Demek ki çekirdek şu sabittir:
$$ k(x, y) = - \frac{1}{4\pi r} , $$ {#eq:layr-disc-kernel}
bu, köşegen üzerindeki $\kappa = \frac1r$ ile uyuşur. Operatör, yoğunluğun ortalamasını alır: $\bar\varphi = \frac{1}{2\pi r} \int_\Gamma \varphi \, ds$ ile $K\varphi = - \frac12 \bar\varphi$'dir. Teorem gereğince $D\varphi$'nin çemberdeki değerleri içeriden $-\frac12 (\varphi + \bar\varphi)$, dışarıdan $\frac12 (\varphi - \bar\varphi)$'dir. $\varphi = 1$ için bunlar Gauss lemmasındaki $-1$ ve 0 sayılarıdır.
:::

::: check chk:layr-double
1. $\Gamma$'nın bir noktasında $D\varphi$ potansiyelinin içeriden limiti 1, dışarıdan limiti 3'tür. Orada $\varphi$ ve $K\varphi$ nedir?
2. $\Gamma$'nın bir parçası bir doğru parçasıdır. $x$ ve $y$'nin ikisi de bu parçanın üzerindeyse $k(x, y)$ nedir?
3. İspatın 2. adımında neden $\varphi(x_0)$'ı çıkarıyoruz da sabit bir $y_0$ noktası için $\varphi(y_0)$'ı çıkarmıyoruz?
:::
