---
title: Hankel açılımı
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/04-bsfn-hankel.md
source_hash: "6f0827cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Büyük $x$ için $J_0$'ın grafiği, yüksekliği $x^{-1/2}$ gibi azalan bir dalgaya benzer. Bu kısımda bu dalgayı, sonra da sonraki terimleri buluruz. Yöntem, $J_\nu$'yü modülleri salınmayan iki parçaya, biri $e^{ix}$ gibi, biri $e^{-ix}$ gibi olan parçalara ayırmak ve her parçayı kendi integraliyle ele almaktır.

## $e^{\pm iz}$ gibi davranan iki çözüm

::: definition def:bsfn-hankel-function (Hankel fonksiyonları) {lean="none: Mathlib has no Hankel function"}
$\nu \in \mathbb{C}$ ve yarıklı düzlemdeki $z$ için birinci tür **Hankel fonksiyonu** (Hankel function) ve ikinci tür olanı şunlardır:
$$ H_\nu^{(1)}(z) = J_\nu(z) + i \, Y_\nu(z) , \qquad H_\nu^{(2)}(z) = J_\nu(z) - i \, Y_\nu(z) . $$ {#eq:bsfn-hankel-function}
:::

$e^{\pm ix}$, $\cos x$ ve $\sin x$ için neyse, bunlar da $J_\nu$ ve $Y_\nu$ için odur. @thm:bsfn-second-solution gereğince Bessel denkleminin çözümleridir ve $\nu$'ye göre tam fonksiyondurlar. $\nu$ tam sayı değilse @eq:bsfn-second ifadesini tanıma koyar ve şunu elde ederiz:
$$ H_\nu^{(1)} = \frac{J_{-\nu} - e^{-i\nu\pi} J_\nu}{i \sin \nu\pi} , \qquad H_\nu^{(2)} = - \frac{J_{-\nu} - e^{i\nu\pi} J_\nu}{i \sin \nu\pi} . $$ {#eq:bsfn-hankel-quotient}
Birinci formülde $\nu$ yerine $-\nu$ yazar, payı ve paydayı $-e^{-i\nu\pi}$ ile çarparız. Tam sayılar için limitle birlikte bu, bütün $\nu$'ler için şunu verir:
$$ H_{-\nu}^{(1)} = e^{i\nu\pi} H_\nu^{(1)} , \qquad H_{-\nu}^{(2)} = e^{-i\nu\pi} H_\nu^{(2)} . $$ {#eq:bsfn-hankel-reflection}
@eq:bsfn-series serisinin katsayıları gerçek $\nu$ için gerçektir. Demek ki $\overline{J_{\nu}(z)} = J_{\bar\nu}(\bar z)$'dir, aynısı $Y_\nu$ için de geçerlidir ve
$$ H_\nu^{(2)}(z) = \overline{ H_{\bar\nu}^{(1)}(\bar z) } . $$ {#eq:bsfn-hankel-conjugate}
$H^{(1)}$ üzerine her sonuç bu yolla $H^{(2)}$ üzerine bir sonuç verir.

## İntegral

Bu kısımda ve sonrasında şöyle yazarız:
$$ \omega = \omega_\nu(z) = z - \frac{\nu\pi}{2} - \frac\pi4 . $$ {#eq:bsfn-omega}

::: theorem thm:bsfn-hankel-integral (Hankel integrali) {lean="none: Mathlib has no Hankel function"}
$\operatorname{Re} \nu > -\frac12$ olsun. $-\frac\pi2 < \operatorname{Arg} z < \pi$ için
$$ H_\nu^{(1)}(z) = \sqrt{\frac{2}{\pi z}} \, \frac{e^{i\omega}}{\Gamma(\nu + \frac12)} \int_0^\infty e^{-u} u^{\nu - 1/2} \Big( 1 + \frac{iu}{2z} \Big)^{\nu - 1/2} du , $$ {#eq:bsfn-hankel-integral}
burada kuvvetler esas dallarıyla alınır. $-\pi < \operatorname{Arg} z < \frac\pi2$ için $H_\nu^{(2)}(z)$ fonksiyonu, $i$ yerine $-i$ ile aynı formülle verilir.
:::

$u > 0$ için $\frac{iu}{2z}$ sayısının argümanı $\frac\pi2 - \operatorname{Arg} z$'dir. Teoremin sektöründe bu, $-\frac\pi2$ ile $\pi$ arasındadır. Demek ki $1 + \frac{iu}{2z}$, $(-\infty, 0]$'da değildir ve esas kuvvet tanımlıdır. $\operatorname{Arg} z = -\frac\pi2$'de integrand, $u = 2iz > 0$'da dal noktasına rastlar.

Plan şöyledir: $z = x > 0$ için @eq:bsfn-poisson-line içindeki doğru parçasını yukarı, sonsuza kaydırırız. Geriye yalnızca $-1$ ve $1$'deki iki düşey yarı doğru kalır ve bunlar, teoremin iki fonksiyonuyla $J_\nu = \frac12 (h_1 + h_2)$ verir. Bu henüz $h_1$'in $H_\nu^{(1)}$ olduğunu göstermez. Bunun için $h_1$'i $\nu$ ve $-\nu$ için karşılaştırırız.

::: proof
*Adım 1: kontur.* $z = x > 0$ olsun. $\operatorname{Im} t > 0$ için $1 - t$ ve $1 + t$ sayıları gerçek değildir, dolayısıyla esas kuvvetlerle $(1 - t)^{\nu - 1/2} (1 + t)^{\nu - 1/2}$ orada holomorftur. $(-1, 1)$ üzerinde bu, $(1 - t^2)^{\nu - 1/2}$'dir. Cauchy teoremini (@thm:cint-simply-connected) $e^{ixt} (1 - t)^{\nu - 1/2} (1 + t)^{\nu - 1/2}$'ye ve köşeleri $\pm 1$ ve $\pm 1 + iT$ olan, $\pm 1$'de yarıçapı $\varepsilon$ olan küçük çeyrek çemberlerle kesilmiş dikdörtgene uygularız. Çeyrek çemberler üzerindeki integraller $O(\varepsilon^{\operatorname{Re} \nu + 1/2}) \to 0$'dır. Üst kenar üzerindeki integral en çok $T$'nin bir kuvveti çarpı $e^{-xT}$'dir, dolayısıyla o da 0'a gider. Demek ki
$$ \int_{-1}^1 e^{ixt} (1 - t^2)^{\nu - 1/2} dt = \int_{-1}^{-1 + i\infty} - \int_{1}^{1 + i\infty} . $$
1'deki yarı doğru üzerinde $t = 1 + \frac{iu}{x}$ koyun. Orada $e^{ixt} = e^{ix} e^{-u}$, $1 - t = \frac ux e^{-i\pi/2}$ ve $1 + t = 2 \big( 1 + \frac{iu}{2x} \big)$'dir. Demek ki son terim, işaretiyle birlikte, şudur:
$$ - \frac ix \, e^{ix} \, e^{-i\pi(\nu - 1/2)/2} \Big( \frac2x \Big)^{\nu - 1/2} \int_0^\infty e^{-u} u^{\nu - 1/2} \Big( 1 + \frac{iu}{2x} \Big)^{\nu - 1/2} du . $$
Burada $-i \, e^{-i\pi(\nu - 1/2)/2} = e^{-i\nu\pi/2 - i\pi/4}$'tür. @eq:bsfn-poisson-line içindeki $\frac{(x/2)^\nu}{\sqrt\pi \, \Gamma(\nu + 1/2)}$ çarpanıyla çarparız ve $\frac{1}{\sqrt\pi \, x} \big( \frac x2 \big)^{1/2} = \frac12 \sqrt{\frac{2}{\pi x}}$'tir. Sonuç $\frac12 h_1$'dir; burada $h_1 = h_{1,\nu}(x)$, @eq:bsfn-hankel-integral formülünün sağ tarafıdır. Aynı yolla $-1$'deki yarı doğru $\frac12 h_2$ verir; burada $h_2$, $-i$'li formüldür. Demek ki
$$ J_\nu(x) = \tfrac12 \big( h_{1,\nu}(x) + h_{2,\nu}(x) \big) \qquad (\operatorname{Re} \nu > -\tfrac12) . $$ {#eq:bsfn-hankel-halves}

*Adım 2: $-\nu$ mertebesi.* $|\operatorname{Re} \nu| < \frac12$ olsun. $\operatorname{Re} w > 0$ ve $\operatorname{Re} b > 0$ için $\Gamma(b) \, w^{-b} = \int_0^\infty e^{-sw} s^{b-1} ds$'dir: $w > 0$ için bu Euler integralidir ve iki taraf da $w$'ye göre holomorftur (@lem:gmfn-parameter). $w = 1 + \frac{iu}{2x}$ ve $b = \frac12 - \nu$ ile, $h_{1,\nu}$'deki integral bölü $\Gamma(\nu + \frac12)$ şuna dönüşür:
$$ \frac{1}{\Gamma(\frac12 + \nu) \, \Gamma(\frac12 - \nu)} \int_0^\infty \int_0^\infty e^{-u - s - ius/(2x)} \, u^{\nu - 1/2} \, s^{-\nu - 1/2} \, ds \, du . $$
Çift katlı integral mutlak yakınsar, dolayısıyla integrasyon sırası serbesttir (@thm:fub-fubini). $u$ ve $s$ adlarının yerini değiştirirsek, $\nu$ yerine $-\nu$ ile aynı ifadeyi elde ederiz. Demek ki ifade $\nu$'nün çift bir fonksiyonudur. $h_{1,\nu}$'de geriye $e^{i\omega}$ çarpanı kalır ve $\omega_{-\nu} = \omega_\nu + \nu\pi$'dir. Demek ki
$$ h_{1,-\nu} = e^{i\nu\pi} h_{1,\nu} , \qquad h_{2,-\nu} = e^{-i\nu\pi} h_{2,\nu} . $$

*Adım 3: özdeşleştirme.* $|\operatorname{Re} \nu| < \frac12$ ve $\nu \ne 0$ olsun. Adım 2'yi, $-\nu$ için @eq:bsfn-hankel-halves içine koyarız:
$$ J_{-\nu} - e^{-i\nu\pi} J_\nu = \tfrac12 \big( e^{i\nu\pi} h_{1,\nu} + e^{-i\nu\pi} h_{2,\nu} \big) - \tfrac12 e^{-i\nu\pi} \big( h_{1,\nu} + h_{2,\nu} \big) = i \sin \nu\pi \; h_{1,\nu} . $$
@eq:bsfn-hankel-quotient gereğince $h_{1,\nu}(x) = H_\nu^{(1)}(x)$'tir.

*Adım 4: bütün $\nu$'ler ve $z$'ler.* $x$ sabit olsun. @eq:bsfn-hankel-integral formülünün iki tarafı da $\operatorname{Re} \nu > -\frac12$ için $\nu$'ye göre holomorftur, sağ taraf @lem:gmfn-parameter gereğince. $0 < |\nu| < \frac12$ için uyuşurlar, dolayısıyla bütün bu $\nu$'ler için uyuşurlar (@thm:cif-identity). Şimdi $\nu$ sabit olsun. $-\frac\pi2 < \operatorname{Arg} z < \pi$ sektörünün kompakt bir parçasında, pozitif sabitlerle $c \le |1 + \frac{iu}{2z}| \le C(1 + u)$'dur. Demek ki orada integrandın integrallenebilir bir sınırı vardır ve sağ taraf $z$'ye göre holomorftur. İki taraf $z > 0$ için, dolayısıyla sektörde uyuşur. $H_\nu^{(2)}$ için formül @eq:bsfn-hankel-conjugate eşitliğinden çıkar.
:::

## Açılım

$a_0(\nu) = 1$ ve $k \ge 1$ için şöyle olsun:
$$ a_k(\nu) = \frac{(4\nu^2 - 1^2)(4\nu^2 - 3^2) \cdots (4\nu^2 - (2k - 1)^2)}{k! \; 8^k} . $$ {#eq:bsfn-ak}
Bu sayılar $\nu$'nün çift fonksiyonlarıdır. $\nu = 0$ için $1, -\frac18, \frac{9}{128}, -\frac{75}{1024}, \dots$ sayılarıdır.

::: theorem thm:bsfn-hankel-expansion (Hankel açılımı) {lean="none: Mathlib has no Hankel function"}
$\nu \in \mathbb{C}$, $0 < \delta < \pi$ ve $\ell \ge 1$ olsun. Yalnızca $\nu$, $\delta$ ve $\ell$'ye bağlı öyle bir $C$ sabiti vardır ki $|z| \ge 1$ ve $|\operatorname{Arg} z| \le \pi - \delta$ için
$$ H_\nu^{(1)}(z) = \sqrt{\frac{2}{\pi z}} \, e^{i\omega} \bigg( \sum_{k=0}^{\ell-1} \frac{i^k a_k(\nu)}{z^k} + R_\ell(z) \bigg) , \qquad |R_\ell(z)| \le \frac{C}{|z|^\ell} . $$ {#eq:bsfn-hankel-expansion}
Aynısı, $i$ yerine $-i$ ile $H_\nu^{(2)}$ için de geçerlidir.
:::

Plan şöyledir: $(1 + w)^{\nu - 1/2}$ için Taylor formülünü Hankel integraline koyarız. $w$'nin kuvvetleri toplamın terimlerini verir. $\operatorname{Arg} z$, $-\frac\pi2$'ye ya da $\pi$'ye yakınsa yol dal noktasına fazla yaklaşır ve onu önce döndürürüz.

::: proof
*Adım 1: döndürülmüş yol.* $\operatorname{Re} \nu > -\frac12$ ve $\theta = \operatorname{Arg} z \in (-\pi, \pi)$ olsun. @eq:bsfn-hankel-integral içindeki yolun $\operatorname{arg} u = \frac\theta2$ ışını olabileceğini ve bunun bütün yarıklı düzlemde geçerli olduğunu öne sürüyoruz.

Önce $\varphi \in (-\frac\pi2, \frac\pi2)$ sabit olsun. $\operatorname{arg} u = \varphi$ ışını üzerinde $\frac{iu}{2z}$ sayısının argümanı $\frac\pi2 + \varphi - \theta$'dır. Demek ki $\varphi - \frac\pi2 < \theta < \pi$ için, son ispatın 4. adımındaki gibi, bu ışın üzerindeki integral vardır ve $z$'ye göre holomorftur. Hem $(-\frac\pi2, \pi)$ aralığında hem de bu aralıkta olan $\theta$ için, iki ışının arasındaki hiçbir $u$, argümanı $\theta + \frac\pi2$ olan dal noktasına rastlamaz. Cauchy teoremi gereğince iki ışın üzerindeki integraller eşittir: aralarındaki $|u| = \rho$ yayı en çok $\rho$'nun bir kuvveti çarpı $e^{-\rho \cos \varphi}$ verir ve küçük bir $|u| = \varepsilon$ yayı $O(\varepsilon^{\operatorname{Re} \nu + 1/2})$ verir. @thm:cif-identity gereğince $\varphi$ ışını üzerindeki integral, bütün $\theta \in (\varphi - \frac\pi2, \pi)$ için $H_\nu^{(1)}(z)$'yi verir. $\theta > \frac\theta2 - \frac\pi2$ olduğundan, her $\theta \in (-\pi, \pi)$ için $\varphi = \frac\theta2$ değerine izin vardır.

*Adım 2: Taylor formülü.* $p \in \mathbb{C}$ ve $1 + w \notin (-\infty, 0]$ olsun. Yinelenen kısmi integrasyon şunu verir:
$$ (1 + w)^p = \sum_{k=0}^{\ell-1} \binom pk w^k + \ell \binom p\ell w^\ell \int_0^1 (1 - s)^{\ell-1} (1 + sw)^{p - \ell} \, ds . $$ {#eq:bsfn-taylor}
$p = \nu - \frac12$ ve $w = \frac{iu}{2z}$ alırız. $e^{-u} u^{\nu - 1/2 + k}$'nin ışın üzerindeki integrali, yine Cauchy teoremi gereğince, $\Gamma(\nu + \frac12 + k)$'dir. $\Gamma(\nu + \frac12)$'ye bölündüğünde $(\nu + \frac12)_k$'dir. Demek ki $k$'li terim, $i^k z^{-k}$ çarpı şudur:
$$ \binom{\nu - \frac12}{k} \frac{(\nu + \frac12)_k}{2^k} = \frac{1}{k! \, 2^k} \prod_{j=1}^{k} \big( \nu - j + \tfrac12 \big) \big( \nu + j - \tfrac12 \big) = \frac{1}{k! \, 8^k} \prod_{j=1}^{k} \big( 4\nu^2 - (2j - 1)^2 \big) = a_k(\nu) . $$

*Adım 3: $\operatorname{Re} \nu > -\frac12$ için hata.* Önce $\ell \ge \operatorname{Re} \nu - \frac12$ olduğunu varsayalım. $\operatorname{arg} u = \frac\theta2$ ışını üzerinde $w$'nin argümanı $\frac\pi2 - \frac\theta2$'dir ve $[\frac\delta2, \pi - \frac\delta2]$'dedir. $1 + sw$ noktası, 1'den bu yönde çıkan bir ışın üzerindedir, dolayısıyla $|1 + sw| \ge \sin \frac\delta2$'dir ve argümanı $[0, \pi)$'dedir. $p - \ell$ üssünün gerçek kısmı $\le 0$'dır, dolayısıyla $|(1 + sw)^{p - \ell}| \le C$'dir. Ayrıca $\cos \frac\theta2 \ge \sin \frac\delta2$ ile $|e^{-u}| = e^{-|u| \cos(\theta/2)}$'dir. Demek ki
$$ |R_\ell(z)| \le \frac{C}{|z|^\ell} \int_0^\infty e^{-r \sin(\delta/2)} \, r^{\operatorname{Re} \nu - 1/2 + \ell} \, dr = \frac{C'}{|z|^\ell} . $$
Daha küçük bir $\ell$ için bir $\ell' \ge \operatorname{Re} \nu - \frac12$ alın. İki toplamın farkının, $k \ge \ell$ olan $a_k(\nu) z^{-k}$ terimleri vardır ve $|z| \ge 1$ için $|z|^{-k} \le |z|^{-\ell}$'dir.

*Adım 4: öteki durumlar.* $\operatorname{Re} \nu \le -\frac12$ ise $-\nu$ için açılımı kullanın. @eq:bsfn-hankel-reflection gereğince $H_\nu^{(1)} = e^{-i\nu\pi} H_{-\nu}^{(1)}$ ve $e^{-i\nu\pi} e^{i\omega_{-\nu}} = e^{i\omega_\nu}$'dür. $a_k$ sayıları $\nu$'nün çift fonksiyonlarıdır. Demek ki $-\nu$ için formül, $\nu$ için formüldür. Sektör simetrik olduğundan $H_\nu^{(2)}$ durumu @eq:bsfn-hankel-conjugate eşitliğinden çıkar.
:::

Bölüm 5'in dilinde, parantezin [[asymptotic-expansion|asimptotik açılımı]] $\sum i^k a_k(\nu) z^{-k}$'dir. Hiçbir $a_k(\nu)$ 0 değilse $|a_{k+1}/a_k|$, $\frac k2$ gibi büyür, dolayısıyla seri bütün $z$'ler için ıraksar. Toplayarak $J_\nu$ ve $Y_\nu$'nün açılımlarını elde ederiz. Şöyle olsun:
$$ P_\ell(z) = \sum_{2k < \ell} \frac{(-1)^k a_{2k}(\nu)}{z^{2k}} , \qquad Q_\ell(z) = \sum_{2k + 1 < \ell} \frac{(-1)^k a_{2k+1}(\nu)}{z^{2k+1}} . $$ {#eq:bsfn-pq}
O zaman $|z| \ge 1$ ve $|\operatorname{Arg} z| \le \pi - \delta$ için
$$ J_\nu(z) = \sqrt{\frac{2}{\pi z}} \, \Big( P_\ell(z) \cos \omega - Q_\ell(z) \sin \omega + e^{|\operatorname{Im} z|} \, O \big( |z|^{-\ell} \big) \Big) , $$ {#eq:bsfn-j-expansion}
$$ Y_\nu(z) = \sqrt{\frac{2}{\pi z}} \, \Big( P_\ell(z) \sin \omega + Q_\ell(z) \cos \omega + e^{|\operatorname{Im} z|} \, O \big( |z|^{-\ell} \big) \Big) , $$ {#eq:bsfn-y-expansion}
burada sabitler yalnızca $\nu$, $\delta$ ve $\ell$'ye bağlıdır. $\ell = 1$ ve $z = x \ge 1$ ile bu şudur:
$$ J_\nu(x) = \sqrt{\frac{2}{\pi x}} \, \Big( \cos \Big( x - \frac{\nu\pi}{2} - \frac\pi4 \Big) + O \Big( \frac1x \Big) \Big) . $$ {#eq:bsfn-leading}
N4 bunu @eq:frob-bessel-asymptotic olarak ispatsız ifade etti ve şimdi ispatlanmıştır.

::: pitfall pit:bsfn-tilde (Hata kosinüsün yanında durur)
$J_\nu(x) \sim \sqrt{2/(\pi x)} \cos \omega$ yazmayın. $\sim$ işareti oranın 1'e gittiğini söyler. Ama kosinüsün sıfırları vardır ve $J_\nu$ orada genel olarak 0 değildir. @eq:bsfn-leading içindeki $O(1/x)$ hatası, parantezin içinde, kosinüsün yanında bir hatadır. $H_\nu^{(1)}$ için böyle bir sorun yoktur, çünkü $e^{i\omega}$'nın sıfırı yoktur.
:::

## Kullanabileceğiniz bir sınır

::: proposition prop:bsfn-hankel-bound (Hata en çok sonraki terim kadardır) {lean="none: Mathlib has no Hankel function"}
$\nu$ gerçek ve $x > 0$ olsun ve $\ell \ge 1$, $\ell \ge |\nu| - \frac12$ olan bir tam sayı olsun. O zaman @eq:bsfn-hankel-expansion içindeki hata $z = x$'te şunu sağlar:
$$ |R_\ell(x)| \le \frac{|a_\ell(\nu)|}{x^\ell} , $$ {#eq:bsfn-hankel-bound}
ve aynısı $H_\nu^{(2)}$ için de geçerlidir. @eq:bsfn-j-expansion ve @eq:bsfn-y-expansion açılımlarının parantezlerindeki hataların da sınırı aynıdır.
:::

::: proof
Son ispatın 4. adımı gereğince $\nu$ ve $-\nu$ için hatalar eşittir, dolayısıyla $\nu \ge 0$ olsun. $z = x$ için yol $u > 0$ ve $w = \frac{iu}{2x}$'tir. O zaman $|1 + sw| \ge 1$'dir ve $1 + sw$'nin üssü $\nu - \frac12 - \ell \le 0$ gerçek sayısıdır. $\ell$ üzerindeki koşulu burada kullanırız. Demek ki @eq:bsfn-taylor içindeki son çarpanın modülü en çok 1'dir ve $\ell \int_0^1 (1 - s)^{\ell-1} ds = 1$'dir. Demek ki
$$ |R_\ell(x)| \le \bigg| \binom{\nu - \frac12}{\ell} \bigg| \, \frac{1}{(2x)^\ell} \, \frac{1}{\Gamma(\nu + \frac12)} \int_0^\infty e^{-u} u^{\nu - 1/2 + \ell} \, du = \frac{|a_\ell(\nu)|}{x^\ell} . $$
$J_\nu$ ve $Y_\nu$ için parantezler, modülü 1 olan çarpanlar farkıyla, iki parantezin toplamının yarısı ve farkının yarısıdır.
:::

$\nu = \pm \frac12, \pm \frac32, \dots$ ise $\ell \ge |\nu| + \frac12$ için $a_\ell(\nu) = 0$'dır. Sınır 0'dır ve sonlu toplam kesindir. $\nu = \frac12$ için bu, @eq:bsfn-half eşitliğidir. $\nu = \frac32$ için $a_1 = 1$ ve $a_2 = 0$'dır, dolayısıyla
$$ J_{3/2}(x) = \sqrt{\frac{2}{\pi x}} \, \Big( \cos (x - \pi) - \frac1x \sin(x - \pi) \Big) = \sqrt{\frac{2}{\pi x}} \, \Big( \frac{\sin x}{x} - \cos x \Big) . $$

@fig:bsfn-hankel, $J_0$'ı ilk terimle ve ilk iki terimle karşılaştırır.

::: figure fig:bsfn-hankel {fig=n23-bsfn-hankel width=0.85}
$0 \le x \le 7$ üzerinde $J_0$ fonksiyonu (sürekli çizgi), baş terimi $\sqrt{2/(\pi x)} \cos(x - \frac\pi4)$ (kesikli) ve bir terim daha içeren $\sqrt{2/(\pi x)} \big( \cos(x - \frac\pi4) + \frac{1}{8x} \sin(x - \frac\pi4) \big)$ biçimi (noktalı). 0'ın yakınında iki biçim de işe yaramaz. $x \ge 3$ için noktalı eğri sürekli eğrinin üzerindedir.
:::

::: example ex:bsfn-hankel (1, 5 ve 10'da $J_0$)
Baş terim küçük $x$ için bile iyidir.

| $x$ | $J_0(x)$ | baş terim | fark |
|---|---|---|---|
| 1 | 0.76519769 | 0.77958210 | 0.0144 |
| 5 | -0.17759677 | -0.17037757 | 0.0072 |
| 10 | -0.24593576 | -0.24676089 | -0.0008 |

Fark, baş terim eksi $J_0(x)$'tir. Şimdi $x = 5$ alın ve $H_0^{(1)}(5)$'in parantezini $\ell$ terimle ele alın. Hata ve onun $|a_\ell(0)| \, 5^{-\ell}$ sınırı şunlardır:

| $\ell$ | $\lvert R_\ell(5) \rvert$ | sınır |
|---|---|---|
| 1 | 0.0246 | 0.0250 |
| 2 | 0.00271 | 0.00281 |
| 5 | 0.0000637 | 0.0000727 |

Sınırlar gerçek hatalara yakındır.
:::

$|a_\ell(0)| x^{-\ell}$ terimleri, $\ell$ yaklaşık $2x$'ten küçük olduğu sürece azalır, sonra büyür. $x = 5$'te en küçük sınır yaklaşık $10^{-5}$'tir ve daha çok terim sınırı küçültmez. $x = 10$'da yaklaşık $4 \cdot 10^{-10}$, $x = 20$'de yaklaşık $5 \cdot 10^{-19}$'dur. Bu, @sec:asxp-stokes kısmındaki en uygun kesmedir. Onu @sec:bsfn-computing kısmında kullanırız.

::: check chk:bsfn-hankel
1. $H_{1/2}^{(1)}(z)$'yi kapalı biçimde yazın.
2. @prop:bsfn-hankel-bound, $\nu = 4$ için açılımın en az kaç terimini gerektirir ve ispatımız onu daha az terim için neden vermez?
3. $H_0^{(1)}(iy)$ ve $H_0^{(2)}(iy)$ fonksiyonlarından hangisi $y \to \infty$ iken 0'a gider?
:::
