---
title: "Bir daireye değmeyen doğrular"
source: content/N24-integral-equations/04-abel-radon/08-abeq-support.md
source_hash: "6631ff36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Güçlü bir soğurucu, örneğin bir metal parçası, içinden geçen doğruların üzerindeki her şeyi gizler. Çevresindeki yoğunluğu, ona değmeyen doğrulardan yine de bulabilir miyiz? @ex:abeq-interior gereğince ters görev olanaksızdır: bir daireyi kesen doğrular fonksiyonu dairenin içinde belirlemez. Bir daireye değmeyen doğrular için cevap evettir. Fikir, $f$'yi açıya göre bir Fourier serisine açmaktır. O zaman her katsayı Abel türünden kendi denklemini sağlar.

$|x| \ge b$ için $f(x) = 0$ olan sınırlı bir $f$ Borel fonksiyonu ve $l \in \mathbb{Z}$ için şöyle olsun:
$$ f_l(r) = \frac{1}{2\pi} \int_0^{2\pi} f(r \cos \vartheta, r \sin \vartheta) \, e^{-il\vartheta} \, d\vartheta , \qquad g_l(p) = \frac{1}{2\pi} \int_0^{2\pi} Rf(\varphi, p) \, e^{-il\varphi} \, d\varphi . $$ {#eq:abeq-angle-coefficients}
$T_n(\cos \psi) = \cos n\psi$ olan $T_n$ Chebyshev polinomları da gerekir (@def:sw-chebyshev-polynomial). Demek ki $T_0 = 1$, $T_1(x) = x$ ve $T_2(x) = 2x^2 - 1$'dir. $T_{n + 1}(x) = 2x \, T_n(x) - T_{n - 1}(x)$ gereğince her $T_n$ bir polinomdur, dolayısıyla $|x| > 1$ için de değerleri vardır.

::: theorem thm:abeq-cormack (Cormack formülü) {lean="none: Mathlib has no Radon transform"}
$f$, $\mathbb{R}^2$ üzerinde, $|x| \ge b$ için $f(x) = 0$ olan sınırlı bir Borel fonksiyonu olsun. $l \in \mathbb{Z}$ ve $0 \le p < b$ için şu geçerlidir:
$$ g_l(p) = 2 \int_p^b f_l(r) \, T_{|l|} \Big( \frac pr \Big) \frac{r}{\sqrt{r^2 - p^2}} \, dr , $$ {#eq:abeq-cormack}
Ayrıca $g_l(-p) = (-1)^l g_l(p)$'dir. $|p| \ge b$ için $g_l(p) = 0$'dır.
:::

Buna **Cormack formülü** (Cormack's formula) denir. $l = 0$ için bu, $f$'nin çemberler üzerindeki ortalaması için @eq:abeq-radial-transform formülüdür.

::: proof
Düzlemin noktalarını karmaşık sayılar olarak yazarız. Doğrunun $t$ noktası $e^{i\varphi}(p + it)$'dir. $t \ne 0$ için $r = \sqrt{p^2 + t^2}$ ve $|\psi| \le \frac\pi2$ ile $p + it = r e^{i\psi}$ yazın. O zaman $\cos \psi = \frac pr$'dir ve $\psi$, $t$ ile birlikte işaret değiştirir. Sabit $t$ için $\varphi$'nin $f(e^{i\varphi} r e^{i\psi})$ fonksiyonu, $\vartheta = \varphi + \psi$ ile $f(r e^{i\vartheta})$'dır. Demek ki şu geçerlidir:
$$ \frac{1}{2\pi} \int_0^{2\pi} f \big( e^{i\varphi}(p + it) \big) \, e^{-il\varphi} \, d\varphi = e^{il\psi} f_l(r) . $$
$f$ fonksiyonu sınırlıdır ve yalnızca $|t| \le b$ hesaba katılır. Demek ki Fubini teoremi $t$ üzerinden integrali önce ya da sonra almamıza izin verir ve şu geçerlidir:
$$ g_l(p) = \int_{-\infty}^\infty f_l \big( \sqrt{p^2 + t^2} \big) \, e^{il\psi(t)} \, dt = 2 \int_0^\infty f_l \big( \sqrt{p^2 + t^2} \big) \cos(l\psi(t)) \, dt . $$
Burada $\cos(l\psi) = \cos(|l|\psi) = T_{|l|}(\frac pr)$'dir. $r = \sqrt{p^2 + t^2}$ değişken değiştirmesi @eq:abeq-cormack formülünü verir.

@eq:abeq-even gereğince $Rf(\varphi, -p) = Rf(\varphi + \pi, p)$'dir. $g_l(-p)$'nin integralinde $\varphi$'nin yerine $\varphi - \pi$ koyun. $e^{il\pi} = (-1)^l$ çarpanı dışarı çıkar. $|p| \ge b$ olan bir doğru $|x| < b$ olan hiçbir noktadan geçmez.
:::

::: example ex:abeq-off-center (Merkezde olmayan bir daire)
$c = 0.5$ ve $\rho = 0.3$ olmak üzere $f$, merkezi $(c, 0)$ ve yarıçapı $\rho < c$ olan daire üzerinde 1, dışarıda 0 olsun. $|x| = r$ çemberi daireyi $|r - c| < \rho$ ise, $\cos \beta = \frac{r^2 + c^2 - \rho^2}{2rc}$ olmak üzere $|\vartheta| < \beta$ olan noktalarda keser. Demek ki $l \ne 0$ için $f_l(r) = \frac{\sin l\beta}{l\pi}$'dir. Öte yandan merkezin doğruya uzaklığı $|p - c \cos \varphi|$'dir, dolayısıyla kökün içi pozitifse
$$ Rf(\varphi, p) = 2 \sqrt{\rho^2 - (p - c \cos \varphi)^2} $$
ve değilse 0'dır. @eq:abeq-cormack formülünün iki yanı, biri $r$ biri $\varphi$ üzerinden, iki farklı integraldir. Program ikisini de hesaplar ve tablonun bütün basamaklarında uyuşurlar.

| $p$ | 0.1 | 0.3 | 0.5 | 0.7 |
| --- | --- | --- | --- | --- |
| $g_1(p)$ | 0.0442 | 0.1661 | 0.1586 | 0.0696 |
| $g_2(p)$ | -0.1385 | 0.0055 | 0.0810 | 0.0590 |

Dairede $r \ge 0.2$'dir, dolayısıyla $f_1(0.1) = f_2(0.1) = 0$'dır. Ama $g_1(0.1)$ ve $g_2(0.1)$ 0 değildir. 0'a uzaklığı $0.1$ olan doğru daha dışarıdaki noktalardan geçer.
:::

::: theorem thm:abeq-support (Radon dönüşümü için destek teoremi) {lean="none: Mathlib has no Radon transform"}
$f$, $\mathbb{R}^2$ üzerinde kompakt destekli sürekli bir fonksiyon ve $a \ge 0$ olsun. Bütün $\varphi$'ler ve $|p| > a$ olan bütün $p$'ler için $Rf(\varphi, p) = 0$ ise $|x| > a$ olan bütün $x$'ler için $f(x) = 0$'dır.
:::

Buna düzlemde **Radon dönüşümü için destek teoremi** (support theorem for the Radon transform) denir. $|p| > a$ olan doğrular, $|x| \le a$ kapalı dairesine değmeyen doğrulardır (@fig:abeq-hole). Açık daire için $|p| = a$ olan doğrular da vardır. $Rf$ sürekli olduğundan bu bir şey değiştirmez.

::: figure fig:abeq-hole {fig=n24-abeq-hole width=0.62}
Bir daire ve ona değmeyen doğrular. $f$ fonksiyonu açık renkli bölgede 0 değildir ve koyu dairede bilinmez. Daireye değmeyen doğrular $f$'yi dairenin dışında belirler.
:::

::: proof
Planın üç adımı vardır. Birincisi, $p > a$ için her $g_l$ 0'dır, dolayısıyla @eq:abeq-cormack, $f_l$ için sağ yanı 0 olan bir denklemdir. İkincisi, @eq:abeq-outside ifadesindeki değişkenlerle bu, genel çekirdekli Abel denklemidir ve yalnızca 0 çözümü vardır. Üçüncüsü, bir çember üzerinde sürekli bir fonksiyon, bütün Fourier katsayıları 0 ise 0'dır.

*Madde 1.* $|x| \ge b$ için $f(x) = 0$ olsun. $b \le a$ ise gösterilecek bir şey yoktur. Demek ki $b > a$ olsun ve $a < a' < b$ olan bir $a'$ seçin. $a' \le |x| \le b$ için $f(x) = 0$ olduğunu gösteririz. $a'$ keyfî olduğundan teorem budur.

$l \in \mathbb{Z}$ olsun. @eq:abeq-angle-coefficients gereğince $p > a$ için $g_l(p) = 0$'dır. $f$ düzgün sürekli olduğundan $f_l$ fonksiyonu süreklidir.

*Madde 2.* $s = b^2 - r^2$, $t = b^2 - p^2$, $T = b^2 - a'^2$ ve $u(s) = f_l(\sqrt{b^2 - s})$ alın. $a' \le p \le b$ için @eq:abeq-cormack formülü şu olur:
$$ \int_0^t \frac{k(t, s)}{\sqrt{t - s}} \, u(s) \, ds = 0 , \qquad k(t, s) = T_{|l|} \left( \sqrt{\frac{b^2 - t}{b^2 - s}} \right) , \qquad 0 < t < T . $$ {#eq:abeq-support-kernel}
$0 \le s \le t \le T$ için $b^2 - t$ ve $b^2 - s$ sayıları $a'^2$ ile $b^2$ arasındadır. Demek ki kökün altındaki bölüm $\frac{a'^2}{b^2} > 0$ ile 1 arasındadır. Buna göre $k$ ve $\partial_1 k$, kapalı üçgen üzerinde süreklidir. Köşegende $k(t, t) = T_{|l|}(1) = 1$'dir. $\alpha = \frac12$ ile @thm:abeq-general teoreminin 2. maddesi gereğince denklemin $L^1(0, T)$ içinde yalnızca bir çözümü vardır. Bu, $u = 0$'dır. Demek ki hemen her $r \in [a', b]$ için ve $f_l$ sürekli olduğundan böyle her $r$ için $f_l(r) = 0$'dır.

*Madde 3.* $r \in [a', b]$'yi sabitleyin. $\vartheta \mapsto f(r \cos \vartheta, r \sin \vartheta)$ fonksiyonu süreklidir, periyodu $2\pi$'dir ve bütün $f_l(r)$ Fourier katsayıları 0'dır. Demek ki bütün Fejér ortalamaları 0'dır. Bunlar fonksiyona yakınsar (@thm:fejr-fejer), dolayısıyla fonksiyon 0'dır.
:::

@thm:abeq-general teoreminin gerektiği yer burasıdır. Çekirdekte, $l \ne 0$ için sabit olmayan $T_{|l|}(\frac pr)$ çarpanı vardır. Çözüm için hiçbir formül kullanılmadı, yalnızca tek olduğu kullanıldı.

Cormack böyle bir sonucu X ışınları üzerine çalışmasında buldu ve ona delik teoremi adını verdi [@cormack1979]. Bir deliğe değmeyen doğrular deliğin çevresindeki yoğunluğu belirler.

## İki uyarı

Birinci uyarı kompakt destekle ilgilidir.

::: example ex:abeq-power-counterexample ($z^{-k}$ fonksiyonu)
$z = x_1 + i x_2$ ve $k \ge 2$ bir tam sayı olsun. $p \ne 0$ olan bir doğru üzerinde $z^{-k}$ fonksiyonu $e^{-ik\varphi} (p + it)^{-k}$'dir. $t$'ye göre bir ters türevi $e^{-ik\varphi} \frac{i}{k - 1} (p + it)^{1 - k}$'dir ve bu, $t \to \pm\infty$ iken 0'a yakınsar. Demek ki $z^{-k}$'nin, 0'dan geçmeyen her doğru üzerinden integrali 0'dır.

Fonksiyon 0'da tekildir, ama onu orada değiştirebiliriz. $a > 0$ için şöyle olsun:
$$ f(z) = z^{-k} \quad \text{eğer } |z| \ge a , \qquad f(z) = \frac{\bar z^k}{a^{2k}} \quad \text{eğer } |z| < a . $$ {#eq:abeq-power-counterexample}
$|z| = a$ üzerinde $\bar z = \frac{a^2}{z}$'dir, dolayısıyla $f$ süreklidir. $|z| \le a$ kapalı dairesine değmeyen her doğru üzerinden integrali 0'dır, ama bütün $z \ne 0$ için $f(z) \ne 0$'dır. Demek ki @thm:abeq-support, $f$'nin azalması üzerine bir koşul olmadan yanlıştır. $k$ ne kadar büyük olursa olsun $|f(z)| \le |z|^{-k}$ azalması yetmez.

$z^{-2}$'nin integralleri 0'a ne kadar hızlı yakınsar? Bir doğrunun $|t| \le L$ parçası üzerinden integralin büyüklüğü $\frac{2L}{p^2 + L^2}$'dir. Tablo üç doğru için değerleri gösterir.

| $(\varphi, p)$ doğrusu | $(0, 1)$ | $(\frac\pi6, \frac12)$ | $(\frac\pi2, \frac14)$ |
| --- | --- | --- | --- |
| $L = 10$ | 0.1980 | 0.0998 - 0.1728 i | -0.1999 |
| $L = 100$ için büyüklük | 0.0200 | 0.0200 | 0.0200 |
:::

$|x|^k f(x)$ her $k$ için sınırlıysa teorem yine geçerlidir. Bunu 1965'te Sigurdur Helgason ispatladı [@helgason1965]. Burada ispatlamıyoruz.

İkinci uyarı verideki hatalarla ilgilidir. Kompakt destekli pürüzsüz bir $f$ için denklemin çözümü
$$ f_l(r) = - \frac1\pi \int_r^\infty g_l'(p) \, T_{|l|} \Big( \frac pr \Big) \frac{dp}{\sqrt{p^2 - r^2}} , \qquad r > 0 , $$ {#eq:abeq-cormack-inverse}
formülüdür; bunu Cormack 1963'te yayımladı [@cormack1963; @natterer2001]. Formül, $f_l(r)$'nin yalnızca $p \ge r$ olan doğruları gerektirdiğini bir kez daha gösterir. Onu ne kullanıyor ne de ispatlıyoruz. Ama polinoma bakın: @eq:abeq-cormack formülünde argümanı $\frac pr$ en çok 1'dir, burada ise en az 1'dir. $p = 2r$ için $T_{10}(2) = 262087$ ve $T_{20}(2) \approx 1.4 \cdot 10^{11}$'dir. Demek ki dıştaki veride, açıyla hızlı değişen bir hata, içeri doğru giderken çok büyür. Deliğin çevresindeki veri orada fonksiyonu belirler, ama kararlı bir biçimde değil.

::: check chk:abeq-support
1. $f(x) = x_1 e^{-\pi |x|^2}$ olsun. O zaman $f_1(r) = \frac r2 e^{-\pi r^2}$ ve $Rf(\varphi, p) = p \cos \varphi \, e^{-\pi p^2}$'dir. $l = 1$ için @eq:abeq-cormack-inverse formülünü $p^2 = r^2 + q^2$ değişken değiştirmesiyle kontrol edin. Bu fonksiyonun kompakt desteği yoktur, ama formül onun için de geçerlidir.
2. Kompakt destekli ve $|p| \le 1$ ile bütün $\varphi$'ler için $Rf(\varphi, p) = p$ olan sınırlı bir Borel fonksiyonu var mıdır?
3. $z^{-2}$ fonksiyonu için $f_{-2}(r) = r^{-2}$'dir ve öteki bütün $f_l$'ler 0'dır. $l = -2$ için @eq:abeq-cormack içindeki, $\infty$'a kadar alınan integralin 0 olduğunu $r = \frac{p}{\cos \psi}$ değişken değiştirmesiyle gösterin.
:::
