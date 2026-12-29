---
title: Yaylar ve uçlar
source: content/N24-integral-equations/06-cauchy-plemelj/08-plem-arcs.md
source_hash: "0f8a5b41"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:plem-opening kısmındaki doğru parçası kapalı değildir. Bu kısımda $\Gamma$ bir yaydır: $C^2$ sınıfından, birebir olan ve $\gamma' \ne 0$ olan bir $\gamma \colon [0, \ell] \to \mathbb{C}$ fonksiyonunun izi. Uçları $a = \gamma(0)$ ve $b = \gamma(\ell)$'dir. Önceki gibi, sol taraf $i\gamma'(s)$'nin tarafıdır, $C^\alpha(\Gamma)$'yı @def:plem-hoelder verir ve
$$ \Phi(z) = \frac{1}{2\pi i} \int_\Gamma \frac{\varphi(\tau)}{\tau - z} \, d\tau , \qquad (S\varphi)(t) = \frac{1}{\pi i} \operatorname{PV} \int_\Gamma \frac{\varphi(\tau)}{\tau - t} \, d\tau \quad (t \in \Gamma, \; t \ne a, b) . $$
Aşağıdaki ispatta gösterdiğimiz gibi, şimdi $\Gamma$'nın tümleyeni bağlantılıdır ve $\Phi$ orada bir bütün olarak holomorf bir fonksiyondur. Yayın bir iç noktasında ne olur ve uçlarda ne olur?

::: proposition prop:plem-ends (Bir yay üzerinde Cauchy integralleri) {lean="none: new; Mathlib has no boundary values of Cauchy integrals"}
$\Gamma$, $a$'dan $b$'ye giden, $C^2$ sınıfından bir yay olsun ve $0 < \alpha \le 1$ olsun.

1. $\varphi \in C^\alpha(\Gamma)$ olsun. $\Gamma$'nın $a$ ve $b$ dışındaki her noktasında $\Phi$ fonksiyonunun soldan ve sağdan sürekli limitleri vardır ve $\Phi^\pm = \pm \frac12 \varphi + \frac12 S\varphi$'dir.
2. $\varphi \in C^\alpha(\Gamma)$ olsun. $a$'nın yakınında $\Phi(z) + \frac{\varphi(a)}{2\pi i} \log(z - a)$ fonksiyonunun $z \to a$ iken bir limiti, $b$'nin yakınında $\Phi(z) - \frac{\varphi(b)}{2\pi i} \log(z - b)$ fonksiyonunun $z \to b$ iken bir limiti vardır. Burada logaritmalar, $a$ çevresindeki küçük bir diskte ve $b$ çevresindeki küçük bir diskte, $\Gamma$ üzerinde olmayan noktalarda sürekli dallardır. Her logaritmaya, kendi diskinin dışında herhangi sınırlı değerler veririz. Demek ki $\Gamma$'nın yakınındaki bütün $z$'ler için
$$ \Phi(z) = -\frac{\varphi(a)}{2\pi i} \log(z - a) + \frac{\varphi(b)}{2\pi i} \log(z - b) + \text{sınırlı bir fonksiyon} . $$ {#eq:plem-end-log}
3. $\psi \in C^\alpha(\Gamma)$, $\psi(b) = 0$, $0 < \gamma < 1$ ve kuvvetin $\Gamma \setminus \{a\}$ üzerinde sürekli bir dalı ile $\varphi(t) = \psi(t) \, (t - a)^{-\gamma}$ olsun. $a$'nın yakınında $(z - a)^{-\gamma}$, $\Gamma$ üzerinde olmayan noktalarda, soldan limiti $(t - a)^{-\gamma}$ olan sürekli dal olsun. $\alpha < \gamma$ ise $a$'nın yakınında
$$ \Phi(z) = \frac{\psi(a)}{2} \, (1 - i \cot \pi\gamma) \, (z - a)^{-\gamma} + O \big( |z - a|^{\alpha - \gamma} \big) . $$ {#eq:plem-end-power}
:::

Yanında bir değişken olmayan $\gamma$ harfi üstür, $\gamma(s)$ ise eğridir. $\alpha < \gamma$ varsayımı bir kayıp değildir, çünkü $\alpha$'yı küçültebiliriz. $\psi(b) = 0$ koşulu yalnızca $b$'deki logaritmayı uzak tutar. $a$'nın yakınındaki formül ona gereksinim duymaz. Şuna dikkat edin:
$$ \frac12 (1 - i \cot \pi\gamma) = \frac{1}{1 - e^{-2\pi i\gamma}} = \frac{e^{\pi i\gamma}}{2i \sin \pi\gamma} . $$ {#eq:plem-end-factor}

::: proof
$\gamma$ fonksiyonunun biraz daha büyük bir aralığa, $C^2$ sınıfından bir genişlemesi vardır. @lem:plem-chord-arc lemmasının ispatındaki $q$ fonksiyonu kompakt bir küme üzerinde 0 değildir, dolayısıyla onun yakınında da 0 değildir. Demek ki büyük aralık yeterince küçük alınırsa $\gamma$ hâlâ birebirdir ve $\gamma' \ne 0$'dır. Buradan @lem:plem-chord-arc içindeki madde 1 ve 2 ile @lem:plem-comparison, yay ve daha uzun yay için, aynı ispatlarla doğrudur.

*$\Gamma$'nın tümleyeni bağlantılıdır.* $\Gamma$'nın yakınındaki bir $z$ noktasının daha uzun yay üzerinde bir en yakın noktası vardır ve bu, uzun yayın uçlarından biri değildir. @lem:plem-chord-arc içindeki madde 3'teki gibi, küçük bir $|\rho|$ ve büyük aralığın içindeki bir $s$ ile $z = z_\rho(s)$ olduğu çıkar. $R$, $|\rho| < \rho_0$ olan bütün bu $(s, \rho)$ çiftlerinin kümesi olsun. Bu, açık bir dikdörtgendir. @lem:plem-chord-arc içindeki madde 2 gereğince $z_\rho(s)$, yalnızca $\rho = 0$ ve $0 \le s \le \ell$ ise $\Gamma$ üzerindedir. $R$ dikdörtgeninden bu doğru parçası çıkarılınca kalan küme bağlantılıdır, dolayısıyla onun $E$ görüntüsü de bağlantılıdır. $E$, $\Gamma$ ile kesişmez ve $\Gamma$'nın yakınındaki, $\Gamma$ üzerinde olmayan bütün noktaları içerir. Şimdi $V$, $\Gamma$'nın tümleyeninin bir bağlantılı bileşeni olsun. Bir sınır noktası vardır ve bu nokta $\Gamma$ üzerindedir. Demek ki $V$, $E$'nin noktalarını, dolayısıyla $E$'nin tamamını içerir. Bu her bileşen için doğrudur, demek ki yalnızca bir bileşen vardır.

*Madde 1.* $\Gamma$'nın bir iç noktasına yakın bir $z$ noktasının $\Gamma$ üzerindeki en yakın noktası bir iç noktadır, dolayısıyla $0 < s < \ell$ ile $z = z_\rho(s)$'dir. $s$, $(0, \ell)$'nin kompakt bir parçasında olsun. $b_\rho(u)$, $\sigma = s + u$ için @eq:plem-comparison içindeki fark olsun. O zaman @lem:plem-comparison gereğince $|b_\rho| \le M$'dir ve
$$ \frac{1}{2\pi i} \int_\Gamma \frac{d\tau}{\tau - z} = \frac{1}{2\pi i} \int_{-s}^{\ell - s} \frac{du}{u - i\rho} + \frac{1}{2\pi i} \int_{-s}^{\ell - s} b_\rho(u) \, du . $$
$\int_{-s}^{\ell - s} \frac{u + i\rho}{u^2 + \rho^2} \, du$ integrali $\rho \to 0\pm$ için, bu $s$'ler için düzgün olarak, $\log \frac{\ell - s}{s} \pm \pi i$'ye yakınsar. $b_\rho$'nun integrali $b_0$'ın integraline, yine düzgün olarak, yakınsar: her $\eta > 0$ için $|u| \ge \eta$ iken düzgün olarak $b_\rho \to b_0$'dır ve $|u| < \eta$ olan parça en çok $2 \eta M$'dir. $z = t$ için esas değer, @prop:plem-principal-value içindeki madde 2'nin akıl yürütmesiyle, $\log \frac{\ell - s}{s}$'yi ve $b_0$'ın integralini verir. Demek ki 1 yoğunluğunun limitleri $\pm \frac12 + \frac12 S1$'dir. Genel bir yoğunluk için @eq:plem-nearest içindeki gibi $\varphi(t)$'yi dışarı alırız. Kalan integralin yoğunluğu $t$'de 0'dır ve @eq:plem-rate-integral değişmeden geçerlidir. @thm:plem-sokhotski-plemelj teoreminin ispatının kalanı aynıdır.

*Madde 2.* $L(z) = \int_\Gamma \frac{d\tau}{\tau - z}$ integralinin türevi $\int_\Gamma \frac{d\tau}{(\tau - z)^2} = \frac{1}{z - b} - \frac{1}{z - a}$'dır. $\log(z - b)$, $a$ çevresindeki, $b$'yi içermeyen bir diskte holomorf bir dal olsun. Bu diskte, $\Gamma$ üzerinde olmayan noktalarda, $\log(z - b) - L(z)$ fonksiyonunun türevi $\frac{1}{z - a}$'dır, dolayısıyla bu fonksiyon, $\log(z - a)$'nın bir dalı artı bir sabittir. $\varphi(a)$ yoğunluğu için bu, $a$'nın yakınındaki iddiayı verir.

Geriye $\varphi_0 = \varphi - \varphi(a)$ yoğunluğuna bakmak kalır. Yayı $a$'nın biraz ötesine uzatır ve yeni parça üzerinde $\varphi_0 = 0$ koyarız. $\varphi_0(a) = 0$ olduğundan yeni fonksiyon, uzun yayın $C^\alpha$'sındadır ve onun $\Phi_0$ Cauchy integrali aynıdır. Ama şimdi $a$ bir iç noktadır. Madde 1 gereğince $\Phi_0$'ın $a$'da iki taraftan limitleri vardır ve sıçrama $\varphi_0(a) = 0$ olduğundan bunlar eşittir. Demek ki $z \to a$ iken $\Phi_0(z)$'nin bir limiti vardır.

$b$ için yayı öteki yönde geçeriz. Bu, $\Phi$'nin işaretini değiştirir. İki diskin dışında $\Phi$, $\Gamma$'nın yakınında sınırlıdır, çünkü 1. maddedeki limitler yayın kompakt parçaları üzerinde düzgündür. Bu, @eq:plem-end-log eşitliğini verir.

*Madde 3, salt kuvvet.* $\eta$, $\Gamma$ üzerinde, parametreye göre sürekli bir türevi olan, $a$'nın yakınında 1 ve $b$'nin yakınında 0 olan bir fonksiyon olsun. Önce $\psi = \eta$ olsun ve $\lambda = \frac{1}{1 - e^{-2\pi i\gamma}}$ koyun. $\Gamma$'nın sol tarafından $a$'nın çevresini dolaşarak sağ tarafına gidersek $z - a$'nın argümanı $2\pi$ kadar artar. Demek ki $(z - a)^{-\gamma}$'nın sağdan limiti $e^{-2\pi i\gamma} (t - a)^{-\gamma}$'dır. Buradan $\lambda (z - a)^{-\gamma}$ fonksiyonunun sıçraması $\lambda (1 - e^{-2\pi i\gamma})(t - a)^{-\gamma} = (t - a)^{-\gamma}$'dır. $\Gamma$'nın $a$'yı içermeyen parçalarında kullanılan madde 1 gereğince $\Phi$'nin $a$'nın yakınındaki sıçraması aynıdır. Demek ki $G(z) = \Phi(z) - \lambda (z - a)^{-\gamma}$'nın, $a$ çevresindeki küçük bir diskten $a$ noktası çıkarılınca kalan kümeye sürekli bir genişlemesi vardır ve @lem:plem-glue gereğince orada holomorftur. $a$'nın kaldırılabilir bir tekil nokta olduğunu gösterelim. $\frac{z - a}{\tau - z} = \frac{\tau - a}{\tau - z} - 1$ olduğundan
$$ (z - a) \, \Phi(z) = \frac{1}{2\pi i} \int_\Gamma \frac{\eta(\tau) (\tau - a)^{1 - \gamma}}{\tau - z} \, d\tau - \frac{1}{2\pi i} \int_\Gamma \eta(\tau) (\tau - a)^{-\gamma} \, d\tau . $$ {#eq:plem-end-multiply}
Parametreyle, $q \ne 0$ olmak üzere $\tau - a = \gamma(\sigma) - \gamma(0) = \sigma \, q(0, \sigma)$'dır, dolayısıyla $\eta(\tau)(\tau - a)^{1 - \gamma}$ yoğunluğu $1 - \gamma$ üssüyle bir Hölder koşulunu sağlar. $a$'da 0'dır. 2. maddenin ispatı gereğince birinci integralin $z \to a$ iken bir limiti vardır ve bu limit, integralin $z = a$ için değeridir. Demek ki $(z - a) \Phi(z) \to 0$'dır; $(z - a)^{1 - \gamma} \to 0$ da doğrudur. Buradan $(z - a) G(z) \to 0$ çıkar ve @thm:laur-riemann-removable gereğince $G$, $a$'nın yakınında sınırlıdır.

*Madde 3, kalanı.* Genel olarak $\psi = \psi(a) \eta + \chi$ yazın. O zaman $\chi \in C^\alpha(\Gamma)$ ve $\chi(a) = 0$'dır, dolayısıyla $|\chi(\tau)| \le B|\tau - a|^\alpha$'dır; burada $B$ her yerde başka bir sayı olabilir. $\omega(\tau) = \chi(\tau) (\tau - a)^{-\gamma}$ yoğunluğu için $\frac{\omega(\tau)}{\tau - z}$'nin integralinin $O(d^{\alpha - \gamma})$ olduğunu gösterelim; burada $d = |z - a|$ küçüktür. $\Gamma$'yı üç bölgeye ayırırız.

- $|\tau - a| < \frac d2$ için $|\tau - z| \ge \frac d2$'dir. İntegral en çok $\frac Bd \int_{|\tau - a| < d/2} |\tau - a|^{\alpha - \gamma} \, |d\tau| \le B d^{\alpha - \gamma}$'dır.
- $|\tau - a| > 2d$ için $|\tau - z| \ge \frac12 |\tau - a|$'dır. $\alpha < \gamma$ olduğundan integral en çok $B \int_{|\tau - a| > 2d} |\tau - a|^{\alpha - \gamma - 1} \, |d\tau| \le B d^{\alpha - \gamma}$'dır.
- $\Gamma_d$, $\frac d2 \le |\tau - a| \le 2d$ bölgesi olsun. Orada $|\omega| \le B d^{\alpha - \gamma}$'dır ve farklar için çarpım kuralı gereğince $|\omega(\tau) - \omega(\tau')| \le B d^{-\gamma} |\tau - \tau'|^\alpha$'dır. $t$, $\Gamma$'nın $z$'ye en yakın bir noktası olsun. O zaman $|t - a| \le 2d$'dir. $|t - a| < \frac d2$ ise bütün $\tau \in \Gamma$ için $|\tau - z| \ge |t - z| \ge \frac d2$'dir ve integral en çok $B d^{\alpha - \gamma}$'dır. Değilse $t \in \Gamma_d$'dir ve
$$ \int_{\Gamma_d} \frac{\omega(\tau)}{\tau - z} \, d\tau = \omega(t) \int_{\Gamma_d} \frac{d\tau}{\tau - z} + \int_{\Gamma_d} \frac{\omega(\tau) - \omega(t)}{\tau - z} \, d\tau . $$
Burada $|\tau - t| \le |\tau - z| + |z - t| \le 2|\tau - z|$'dir. Demek ki son integral en çok $B d^{-\gamma} \int_{\Gamma_d} |\tau - t|^{\alpha - 1} \, |d\tau| \le B d^{\alpha - \gamma}$'dır. $\frac{d\tau}{\tau - z}$'nin $\Gamma_d$ üzerindeki integrali sınırlıdır. Gerçek kısmı, $z$'den iki uzaklığın bölümünün logaritmasıdır ve bu uzaklıklar $\frac d2$ ile $3d$ arasındadır. Sanal kısmının, $\int \frac{du}{u - i\rho}$'nun bir aralık üzerindeki sanal kısmından farkı, @lem:plem-comparison gereğince sınırlı bir sayıdır ve bu sonuncusu en çok $\pi$'dir.

Hepsi birlikte $\Phi(z) = \psi(a) \lambda (z - a)^{-\gamma} + O(1) + O(d^{\alpha - \gamma})$'dır ve $O(1)$ son terimin içindedir.
:::

Demek ki yoğunluğun 0 olmadığı bir uçta $\Phi$ sınırlı değildir. @fig:plem-ends iki tür büyümeyi gösteriyor.

::: figure fig:plem-ends {fig=n24-plem-ends width=0.72}
$[-1, 1]$ doğru parçasının 1 ucunun yakınında $\Phi(1 + iy)$'nin modülü, 1 ve $\frac{1}{\sqrt{1 - t^2}}$ yoğunlukları için, uca olan $y$ uzaklığının fonksiyonu olarak. İki ölçek de logaritmiktir. Birincisi bir logaritma gibi, ikincisi $y^{-1/2}$ gibi büyür.
:::

## Bir uçtaki çarpanlar

@eq:plem-end-power ifadesinden, $a$'nın yakınında yayın iki tarafındaki limitleri okuyabiliriz. Solda $\psi(a) \, (t - a)^{-\gamma}$'nın çarpanı @eq:plem-end-factor içindeki sayıdır. Sağda onu $e^{-2\pi i\gamma}$ ile çarpar ve $\lambda - 1$ elde ederiz. İkisinin toplamı $S\varphi$ için çarpandır. $b$ ucunda $\varphi(t) = \psi(t) \, (t - b)^{-\gamma}$ olsun. Yayı öteki yönde geçersek $\Phi$ ve $S\varphi$ işaret değiştirir, sol ile sağ yer değiştirir.

| uca yakın yoğunluk | $\Phi^+$ (sol) | $\Phi^-$ (sağ) | yay üzerinde $S\varphi$ |
| --- | --- | --- | --- |
| ilk uç $a$'da $(t - a)^{-\gamma}$ | $\frac12 (1 - i \cot \pi\gamma)$ | $\frac12 (-1 - i \cot \pi\gamma)$ | $-i \cot \pi\gamma$ |
| son uç $b$'de $(t - b)^{-\gamma}$ | $\frac12 (1 + i \cot \pi\gamma)$ | $\frac12 (-1 + i \cot \pi\gamma)$ | $i \cot \pi\gamma$ |

$\gamma = \frac14$ için $a$'daki üç çarpan $\frac12 - \frac i2$, $-\frac12 - \frac i2$ ve $-i$'dir. $\gamma = \frac12$ için $\frac12$, $-\frac12$ ve 0'dır. Demek ki $\gamma = \frac12$ için $S\varphi$ fonksiyonu uçta $\varphi$'den daha az tekildir. Bölüm 7 ve 8 için en önemli durum budur.

::: example ex:plem-root (Köklü yoğunluk)
$\Gamma = [-1, 1]$ ve $\varphi(t) = \sqrt{1 - t^2}$ olsun. $\sqrt{z^2 - 1}$, $[-1, 1]$ üzerinde olmayan noktalarda, sonsuzda $z$ gibi olan dal olsun. O zaman
$$ \Phi(z) = \frac i2 \big( z - \sqrt{z^2 - 1} \big) , \qquad (S\varphi)(x) = ix . $$ {#eq:plem-root}
Bunu ispatlamak için sağ tarafa $F(z)$ deyin. Soldan, yani yukarıdan, kökün $x \in (-1, 1)$'deki limiti $i\sqrt{1 - x^2}$, aşağıdan limiti $-i\sqrt{1 - x^2}$'dir. Demek ki $F^+ - F^- = \frac i2 \cdot (-2i) \sqrt{1 - x^2} = \varphi(x)$'tir. @prop:plem-ends içindeki madde 1 gereğince $F - \Phi$'nin, düzlemden $\pm 1$ çıkarılınca kalan kümeye sürekli bir genişlemesi vardır ve @lem:plem-glue gereğince orada holomorftur. $\pm 1$'in yakınında sınırlıdır, çünkü $F$ orada sınırlıdır ve madde 2'de $\varphi(\pm 1) = 0$'dır. Demek ki tekil noktalar kaldırılabilirdir. Sonsuzda $F(z) = \frac i2 \cdot \frac{1}{z + \sqrt{z^2 - 1}} \to 0$'dır. @thm:cif-liouville gereğince $F - \Phi = 0$'dır. $F^+ + F^-$ toplamı $ix$'tir.

$S\varphi$ için formül $\operatorname{PV} \int_{-1}^1 \frac{\sqrt{1 - t^2}}{t - x} \, dt = -\pi x$ olduğunu söyler. İntegrali hesaplayan bir program, @eq:plem-root gibi, $\Phi(0.5 \pm 0.1i) = \pm 0.38683 + 0.22138 i$, $\Phi(2) = 0.13397 i$ ve $\Phi(-2) = -0.13397 i$ verir.
:::

::: example ex:plem-inverse-root (Kökün tersi olan yoğunluk)
$(-1, 1)$ üzerinde $\varphi(t) = \frac{1}{\sqrt{1 - t^2}}$ olsun. Aynı kökle
$$ \Phi(z) = \frac{i}{2 \sqrt{z^2 - 1}} , \qquad S\varphi = 0 . $$ {#eq:plem-inverse-root}
İspat aynıdır: sağ tarafın sıçraması $\frac i2 \cdot \frac{2}{i \sqrt{1 - x^2}} = \varphi(x)$'tir. Her ucun yakınında iki tarafın farkı, ispatındaki gibi bir $\eta$ fonksiyonuyla $\varphi\eta$ için kullanılan @prop:plem-ends içindeki madde 3 gereğince, en çok $|z \mp 1|^{-1/2}$ gibi büyür. Demek ki tekil noktalar kaldırılabilirdir. Bir kapalı eğri üzerinde $S\varphi = 0$, $\varphi = S^2 \varphi = 0$ verir. Bir yay üzerinde ise, uçlarda sınırsız olmasına izin verirsek, $S\varphi = 0$ denkleminin $\varphi$ çözümü vardır.
:::

::: check chk:plem-arcs
1. $\Gamma = [0, 1]$ ve $\varphi(t) = t$ olsun. $\Phi$, 0'ın yakınında ve 1'in yakınında nasıl davranır?
2. Yalnızca baş terimi alırsak, hangi $\gamma \in (0, 1)$ için $\Phi^+$ ve $\Phi^-$'nin $a$ ucunun yakınındaki modülleri aynıdır?
3. $\varphi \in C^\alpha(\Gamma)$, yayın bütün iç noktalarında $S\varphi = \varphi$'yi sağlasın. $\varphi = 0$ olduğunu gösterin.
:::
