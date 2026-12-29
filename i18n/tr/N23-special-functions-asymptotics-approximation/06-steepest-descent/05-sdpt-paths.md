---
title: En dik iniş yolları
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/05-sdpt-paths.md
source_hash: "0477d85f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Eyer noktaları

$f$ ve $g$ holomorf olsun ve $x > 0$ büyük olsun. Düzlemdeki bir $\Gamma$ yolu üzerinde $\int_\Gamma g \, e^{xf} \, dz$ ne kadar büyüktür? $e^{xf}$'nin modülü $e^{x \operatorname{Re} f}$'dir, dolayısıyla $\operatorname{Re} f$'nin yol üzerindeki en yüksek noktası gerekir. Cauchy teoremi gereğince yolu kaydırabiliriz ve bu en yüksek noktanın olabildiğince alçak olmasını isteriz. Yol bir sıradağı aşmak zorundaysa bir geçitten geçer.

::: definition def:sdpt-saddle (Holomorf fonksiyonun eyer noktası) {lean="none: Mathlib has no name for a zero of the derivative of a holomorphic function"}
$f$, bir $D$ bölgesinde holomorf olsun ve sabit olmasın. Bir **holomorf fonksiyonun eyer noktası** (saddle point of a holomorphic function), $f$ için, $f'(z_0) = 0$ olan bir $z_0 \in D$ noktasıdır. $f''(z_0) \ne 0$ ise bu nokta basittir.
:::

Maksimum ilkesi gereğince $\operatorname{Re} f$'nin $D$'de yerel maksimumu da yerel minimumu da yoktur. Demek ki $\operatorname{Re} f$'nin düzlem üzerindeki yüzeyinin doruğu da çukuru da yoktur ve yatay noktaları geçitlerdir. Gerçek terimlerle söylersek, $f$'nin basit bir eyer noktası, iki gerçek değişkenli $\operatorname{Re} f$ fonksiyonunun bir [[saddle-point|eyer noktasıdır]].

::: proposition prop:sdpt-saddle-shape (Bir eyerin biçimi) {lean="none: Mathlib has no local form of a holomorphic function at a zero of the derivative"}
$z_0$, $f$'nin basit bir eyer noktası olsun. $z_0$'ın bir $V$ komşuluğu ve $V$'yi, $w(z_0) = 0$ olacak şekilde, bir $|w| < \rho$ diskinin üzerine götüren bir $w$ konform dönüşümü vardır ve
$$ f(z) = f(z_0) - w(z)^2 \quad (z \in V) , \qquad w'(z_0)^2 = -\tfrac12 f''(z_0) . $$ {#eq:sdpt-square}
Demek ki $V$'nin içinde şunlar geçerlidir.

1. $\operatorname{Re} f = \operatorname{Re} f(z_0)$ kümesi, $z_0$'da dik açıyla kesişen bir pürüzsüz eğri çiftidir.
2. $\operatorname{Im} f = \operatorname{Im} f(z_0)$ kümesi böyle ikinci bir çifttir. Eğrileri, birinci çiftin eğrileri arasındaki açıları ortalar.
3. İkinci çiftin bir eğrisi üzerinde $\operatorname{Re} f$, $z_0$'ın iki yanında kesin azalır. $z_0$'daki $\omega$ yönleri $f''(z_0) \, \omega^2 < 0$'ı sağlar. Öteki eğri üzerinde $\operatorname{Re} f$ kesin artar ve $f''(z_0) \, \omega^2 > 0$'dır.
:::

::: proof
$f(z_0) - f$ fonksiyonunun $z_0$'da 2 katlı bir sıfırı vardır. @thm:argp-local-form gereğince, $z_0$ yakınında $w(z_0) = 0$ ve $w'(z_0) \ne 0$ olan holomorf bir $w$ ile $w^2$'dir. $m = 1$ ile @thm:argp-local-form gereğince $w$, $z_0$ yakınında birebirdir. Demek ki @thm:argp-inverse gereğince $z_0$'ın bir $V$ komşuluğunu bir $|w| < \rho$ diskinin üzerine konform olarak götürür. @eq:sdpt-square eşitliğinin $z_0$'da iki kez türevini alırsak $f''(z_0) = -2w'(z_0)^2$ elde ederiz.

$w$ düzleminde $\operatorname{Re} f - \operatorname{Re} f(z_0) = -\operatorname{Re} w^2$ ve $\operatorname{Im} f - \operatorname{Im} f(z_0) = -\operatorname{Im} w^2$'dir. $w = u + iv$ ile birincisi $v = \pm u$ doğruları üzerinde 0'dır. İkincisi eksenler üzerinde 0'dır. $w$'nin tersi bu doğruları pürüzsüz eğrilere götürür ve açıları korur (@thm:conf-holomorphic-conformal). Gerçek eksen üzerinde $-\operatorname{Re} w^2 = -u^2$, 0'ın iki yanında azalır ve sanal eksen üzerinde $v^2$'dir. $z_0$'daki bir $\omega$ yönü, $w'(z_0) \, \omega$ gerçekse gerçek eksene aittir ve o zaman $f''(z_0) \, \omega^2 = -2 (w'(z_0) \omega)^2 < 0$'dır. Sanal eksen üzerinde $w'(z_0) \, \omega$ sanaldır ve işaret değişir.
:::

Birinci maddenin eğrileri $V$'yi dört sektöre böler. Bunların ikisinde, vadilerde, $\operatorname{Re} f < \operatorname{Re} f(z_0)$'dır. Öteki ikisinde, tepelerde, $\operatorname{Re} f$ daha büyüktür. @fig:sdpt-landscape bir örnek gösteriyor. $z_0$'dan bir **en dik iniş yolu** (path of steepest descent), $z_0$'da başlayan ve üzerinde $\operatorname{Im} f$ sabit kalan, $\operatorname{Re} f$ ise kesin azalan bir eğridir. Adın bir nedeni vardır. $f' \ne 0$ olan yerde $\operatorname{Im} f = \text{sabit}$ eğrisi $\operatorname{Re} f$'nin düzey eğrisine diktir (@cor:hol-orthogonal-levels), dolayısıyla yönü $\operatorname{Re} f$'nin gradyanının yönüdür. Böyle bir yol üzerinde $e^{xf} = e^{x f(z_0)} e^{-xu^2}$'nin argümanı sabittir. Demek ki hiçbir şey birbirini götürmez ve integral Laplace türündendir. @exr:sdpt-constant-phase konuya öteki yönden bakar.

::: figure fig:sdpt-landscape {fig=n23-sdpt-landscape width=0.72}
$\operatorname{Re}(e^z - z)$'nin 0 eyer noktası yakınındaki düzey eğrileri. 0'dan geçen iki kalın eğrinin düzeyi 1'dir. Vadiler boyalıdır; eyer noktasının üstünde ve altında yer alırlar. En dik iniş yolu (oklarla) 0'dan $i$ ve $-i$ yönlerinde ayrılır.
:::

::: example ex:sdpt-exp-paths ($e^z - z$ için yollar)
$f(z) = e^z - z$ olsun. O zaman $f'(z) = e^z - 1$, 0'da 0'dır ve $f(0) = 1$, $f''(0) = 1$'dir. Demek ki $\omega = \pm i$ için $f''(0) \, \omega^2 < 0$'dır. $z = a + ib$ ile $\operatorname{Im} f = e^a \sin b - b$'dir. $|b| < \pi$ şeridinde $\operatorname{Im} f = 0$ kümesi, gerçek eksenden ve şu eğriden oluşur:
$$ a = \ln \frac{b}{\sin b} \qquad (|b| < \pi) , $$ {#eq:sdpt-exp-curve}
Burada $b = 0$'da $a = 0$'dır. Eğri üzerinde $\operatorname{Re} f = e^a \cos b - a = b \cot b - \ln \frac{b}{\sin b}$'dir. $0 < b < \pi$ için $b \cot b$ fonksiyonu azalır, çünkü türevi $\frac{\sin b \cos b - b}{\sin^2 b} < 0$'dır, ve $\frac{b}{\sin b}$ artar. Demek ki $b \to \pm\pi$ iken $\operatorname{Re} f$, 1'den $-\infty$'a iner. Eğri, iki yanda da en dik iniş yoludur. $\infty - i\pi$'den gelir, gerçek ekseni 0'da keser ve $\infty + i\pi$'ye gider. Gerçek eksen üzerinde $\operatorname{Re} f$, 0'ın iki yanında artar.
:::

## Yöntem

Yolun bir en dik iniş yolu olması gerekmez. Eyer noktasından geçerek bir vadiden ötekine gitmesi ve başka her yerde daha alçakta kalması yeterlidir.

::: theorem thm:sdpt-saddle (En dik iniş yöntemi) {lean="none: rests on cor:sdpt-interior and prop:sdpt-saddle-shape"}
$f$ ve $g$, $\Gamma$ yolunu içeren açık bir kümede holomorf olsun. $\Gamma$ parçalı pürüzsüz olsun; bir ucu ya da iki ucu sonsuzda olabilir. $z_0$, $\Gamma$'nın $f'(z_0) = 0$ ve $f''(z_0) \ne 0$ olan bir iç noktası olsun. Şunları varsayalım:

1. $z_0$ yakınında yol pürüzsüzdür, $z_0$'daki birim yönü $\omega$'dır ve $\operatorname{Re} (f''(z_0) \, \omega^2) < 0$'dır.
2. En az bir $x_0 \ge 0$ için $\int_\Gamma |g \, e^{x_0 f}| \, |dz| < \infty$'dur.
3. $\Gamma$'nın, $z_0$'ı iç nokta olarak içeren her yayı için, $\operatorname{Re} f$'nin $\Gamma$'nın geri kalanı üzerindeki supremumu $\operatorname{Re} f(z_0)$'dan küçüktür. Burada bir yay, parametrenin bir aralığıyla verilir, dolayısıyla $z_0$'dan iki kez geçen bir yol dışarıda kalır.

O zaman $x \to \infty$ iken
$$ \int_\Gamma g \, e^{xf} \, dz = e^{x f(z_0)} \sqrt{\frac{2\pi}{-x f''(z_0)}} \; \Big( g(z_0) + O \Big( \frac1x \Big) \Big) . $$ {#eq:sdpt-saddle}
Burada kök, argümanının $\arg \omega$'dan farkı $\frac\pi4$'ten küçük olan değerdir. Parantezin $\frac1x$'in kuvvetlerine göre tam bir açılımı vardır.
:::

Bu, **integraller için en dik iniş yöntemi**dir (method of steepest descent for integrals). İspatta yolun $z_0$ yakınındaki parçasının yerine, en dik iniş yolunun bir parçası ve iki kısa bağlantı konur.

::: proof
*$w$'nin işareti.* $V$ ve $w$, @prop:sdpt-saddle-shape içindeki gibi olsun. $\operatorname{Re} (f''(z_0) \omega^2) < 0$ olduğundan $(w'(z_0) \omega)^2 = -\frac12 f''(z_0) \omega^2$ sayısının gerçek kısmı pozitiftir. $w$ yerine $-w$ koyabiliriz. Demek ki şunu varsayabiliriz:
$$ | \arg (w'(z_0) \, \omega) | < \tfrac\pi4 . $$ {#eq:sdpt-sign}

*Kısa bir yay.* $\Gamma$'nın $w$ altındaki görüntüsü 0'dan $w'(z_0) \, \omega$ yönünde geçer. Demek ki $\Gamma$'nın, $V$'nin içinde olan ve $z_0$'ı iç nokta olarak içeren öyle bir $\Gamma_0$ yayı vardır ki görüntüsü, şunları sağlayan bir $w_1$ noktasından bir $w_2$ noktasına gider:
$$ \operatorname{Re} w_1 < 0 < \operatorname{Re} w_2 , \qquad |\operatorname{Im} w_j| < |\operatorname{Re} w_j| \quad (j = 1, 2) . $$
$m > 0$, $\operatorname{Re} f(z_0)$ ile $\operatorname{Re} f$'nin $\Gamma \setminus \Gamma_0$ üzerindeki supremumunun farkı olsun. Bu parça üzerinde $x \ge x_0$ için $|g \, e^{xf}| \le e^{(x - x_0)(\operatorname{Re} f(z_0) - m)} |g \, e^{x_0 f}|$'dir. Demek ki katkısı $O(e^{x \operatorname{Re} f(z_0)} e^{-xm})$'dir.

*Yay.* $G(w) = g(z) \, \frac{dz}{dw}$ olsun; bu, $|w| < \rho$ diskinde holomorf bir fonksiyondur. O zaman
$$ \int_{\Gamma_0} g \, e^{xf} \, dz = e^{x f(z_0)} \int_{w(\Gamma_0)} G(w) \, e^{-xw^2} \, dw . $$
$r_j = \operatorname{Re} w_j$ olsun. Diskte Cauchy teoremi gereğince $w_1$'den doğruca $r_1$'e, gerçek eksen boyunca $r_2$'ye ve doğruca $w_2$'ye gidebiliriz. İlk ve son doğru parçası üzerinde $\operatorname{Re} w^2 \ge \operatorname{Re} w_j^2 > 0$'dır, dolayısıyla bunların katkısı bir $\varepsilon > 0$ ile $O(e^{-x\varepsilon})$'dur. Gerçek doğru parçası üzerinde, ikinci türevi 2 olan $u^2$ fonksiyonu için @cor:sdpt-interior şunu verir:
$$ \int_{r_1}^{r_2} G(u) \, e^{-xu^2} \, du = \sqrt{\frac{\pi}{x}} \; \Big( G(0) + O \Big( \frac1x \Big) \Big) , \qquad G(0) = \frac{g(z_0)}{w'(z_0)} , $$
Parantezin tam bir açılımı vardır.

*Kök.* $\sqrt{\frac\pi x} \, \frac{1}{w'(z_0)}$ sayısının karesi $\frac{2\pi}{-xf''(z_0)}$'dır. Argümanı $\arg \omega - \arg (w'(z_0) \, \omega)$'dır ve @eq:sdpt-sign gereğince $\arg \omega$'dan farkı $\frac\pi4$'ten küçüktür.
:::

$\Gamma$ ters yönde giderse $\omega$, $-\omega$ olur ve kök, olması gerektiği gibi, işaret değiştirir. İlk düzeltme, $c = z_0$'da $\varphi = -f$ için @eq:sdpt-correction içindeki $A$ sayısıyla $\frac Ax$'tir. Gerçekten de gerçek bir $\varphi$ için bu formül, $c$'deki Taylor katsayıları arasında bir özdeşliktir: @eq:sdpt-h içindeki $h$ fonksiyonuyla $A = \frac12 \sqrt{\varphi_2} \, h''(0)$. $\sqrt{\varphi_2}$'nin bir kuvveti farkıyla iki taraf da katsayıların polinomudur, dolayısıyla özdeşlik karmaşık katsayılar için de geçerlidir.

Teoremi kullanmak için dört adım gerekir.

1. $f'(z) = 0$'ı çözün.
2. Eyer noktalarının $\operatorname{Re} f$ düzeylerini inceleyin ve yolun bittiği vadileri bulun.
3. Yolu, bir ya da daha çok eyer noktasından geçerek vadiden vadiye gidecek biçimde kaydırın. Buna izin olduğunu Cauchy teoremiyle gösterin.
4. Yeni yolun geri kalanında $\operatorname{Re} f$'nin daha küçük olduğunu ispatlayın.

En çok iş çoğu zaman 4. adımdadır. $\operatorname{Re} f$ için sınır, bir düşey doğru, bir çember ya da bir çokgen üzerinde çoğu zaman daha kolaydır.

::: remark rem:sdpt-double (Daha yüksek mertebe)
$f'$'nün $z_0$'da $m - 1 \ge 2$ katlı bir sıfırı varsa, $z_0$ yakınında konform bir $w$ ile $f = f(z_0) - w^m$'dir. Şimdi $m$ vadi vardır. Bir vadiden ötekine giden bir yol, $w$ düzleminde iki ışından oluşur ve her birine $\mu = m$ ile @thm:sdpt-laplace uygulanır. $g(z_0) \ne 0$ ise iki baş terim birbirini götürmez, çünkü yönleri farklıdır. @prop:sdpt-cauchy-bessel, $m = 3$ olan bir durumdur.
:::

::: check chk:sdpt-paths
1. $f(z) = z^2 - 2z$ ve $f(z) = \cos z$'nin eyer noktalarını bulun. Orada $\operatorname{Re} f$ hangi yönlerde en hızlı azalır?
2. $e^z - z$'nin $2\pi i$ eyer noktasındaki hangi vadisi, küçük $s > 0$ ile $2\pi i + is$ noktalarını içerir?
3. $\operatorname{Re} (f''(z_0) \omega^2) < 0$ koşulu neden “$\Gamma$ bir en dik iniş yoludur” koşulundan daha zayıftır?
:::
