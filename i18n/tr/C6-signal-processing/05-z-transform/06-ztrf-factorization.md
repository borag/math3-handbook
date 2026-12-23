---
title: "Bir güç spektrumunu çarpanlarına ayırmak"
source: content/C6-signal-processing/05-z-transform/06-ztrf-factorization.md
source_hash: "34ee6c92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kazancının karesi $R(\omega) = 5 + 4\cos\omega$ olan sonlu bir filtre istiyoruz. İki katsayıyı, gerçek sayılarla $H(z) = h_0 + h_1/z$'yi deneyin. O zaman $|H(e^{i\omega})|^2 = h_0^2 + h_1^2 + 2h_0h_1\cos\omega$'dır, dolayısıyla $h_0^2 + h_1^2 = 5$ ve $h_0h_1 = 2$ gerekir. Çözümler $(2, 1)$ ve $(1, 2)$ ile her ikisinin zıt işaretlisidir. Her zaman bir çözüm var mıdır? Çözümlerden hangisi en iyisidir?

## Fejér ve Riesz teoremi

::: theorem thm:ztrf-fejer-riesz (Fejér-Riesz teoremi) {lean="none: Mathlib has no Fejer-Riesz theorem for nonnegative trigonometric polynomials"}
$R(\omega) = \sum_{k=-M}^{M} r_k e^{-ik\omega}$, bütün gerçek $\omega$'lar için $R(\omega) \ge 0$ ve $r_M \ne 0$ olan bir [[trigonometric-polynomial|trigonometrik polinom]] olsun.

(a) $\frac1z$'nin, $h_0 \ne 0$ ve $h_M \ne 0$ olan öyle bir $H(z) = \sum_{k=0}^{M} h_k z^{-k}$ polinomu vardır ki bütün $\omega$'lar için $R(\omega) = |H(e^{i\omega})|^2$'dir.

(b) $H$, bütün sıfırları $|z| \le 1$ kapalı birim diskinde olacak biçimde seçilebilir. Bu $H$, modülü $1$ olan bir sabit çarpan farkıyla biriciktir.

(c) Bütün $r_k$'ler gerçekse, (b)'deki $H$ gerçek katsayılarla seçilebilir ve o zaman işaret farkıyla biriciktir.
:::

$r_M = 0$ iken **Fejér-Riesz teoremi**ni (Fejér-Riesz theorem) uygulamak için $M$, $r_M \ne 0$ olan en büyük indis olsun. $R = 0$ için çarpan $H = 0$'dır.

::: proof
$R$'ye $z = e^{i\omega}$'nın bir polinomu olarak bakıyor, sıfırlarının çiftler hâlinde geldiğini gösteriyor ve her çiftin sıfırlarından birini $H$'ye veriyoruz.

*Çiftler.* $R$ gerçek olduğundan $r_{-k} = \bar r_k$'dir. $G(z) = \sum_{k=-M}^{M} r_k z^{M-k}$ polinomunun derecesi $2M$'dir ve $G(0) = r_M \ne 0$'dır. Birim çember üzerinde $G(e^{i\omega}) = e^{iM\omega} R(\omega)$'dır. $r_{-k} = \bar r_k$ bağıntısı $z^{2M}\, \overline{G(1/\bar z)} = G(z)$ verir. Demek ki her $\zeta$ sıfırıyla birlikte $1/\bar\zeta$ noktası da aynı mertebeden bir sıfırdır. $|\zeta| \ne 1$ için bunlar, biri çemberin içinde, biri dışında olan iki noktadır.

*Çember üzerindeki sıfırların mertebesi çift sayıdır.* $\zeta = e^{i\omega_1}$, mertebesi $m$ olan bir sıfır olsun. O zaman, $\frac{e^{i\omega} - e^{i\omega_1}}{\omega - \omega_1}$'in limiti $i\zeta \ne 0$ olduğundan, sürekli bir $g$ ve $g(\omega_1) \ne 0$ ile $R(\omega) = (\omega - \omega_1)^m g(\omega)$'dır. $m$ tek sayıysa $g(\omega) = R(\omega) (\omega - \omega_1)^{-m}$, $\omega_1$'in sağında $\ge 0$, solunda $\le 0$'dır. Demek ki $g(\omega_1) = 0$'dır, bu bir çelişkidir.

*Çarpan.* $G$'nin açık diskteki bütün sıfırlarını mertebeleriyle, çember üzerindeki her sıfırı mertebesinin yarısıyla alın. Bunlar $M$ sayıdır, $\zeta_1, \dots, \zeta_M$, ve hiçbiri $0$ değildir. $G$'nin bütün sıfırları $\zeta_i$'ler ve $1/\bar\zeta_i$'lerdir ve başkatsayı $r_{-M} = \bar r_M$'dir. $|z| = 1$ için $|z - 1/\bar\zeta| = |\bar\zeta z - 1| / |\zeta| = |z - \zeta| / |\zeta|$'dır. Demek ki
$$ R(\omega) = |G(e^{i\omega})| = c^2 \prod_{i=1}^{M} |e^{i\omega} - \zeta_i|^2 , \qquad c^2 = \frac{|r_M|}{\prod_i |\zeta_i|} , $$
olur ve $H(z) = c \prod_i (1 - \zeta_i/z)$, (a) ve (b)'nin çarpanıdır.

*Biriciklik.* $H$, (a)'daki gibi herhangi bir çarpan olsun. $z^{-M} G(z) = H(z)\, \overline{H(1/\bar z)}$ özdeşliği birim çember üzerinde geçerlidir. İki taraf da $z \ne 0$ için holomorftur, dolayısıyla özdeşlik her yerde geçerlidir. Demek ki $H$'nin sıfırları ve onların ayna görüntüleri $G$'nin sıfırlarıdır. $H$'nin bütün sıfırları kapalı diskteyse bunlar $\zeta_i$'lerdir. Sabit, modülü $1$ olan bir çarpan farkıyla $R$ tarafından belirlenir.

(c) Gerçek $r_k$'ler için $\zeta_i$'lerin mertebeleriyle birlikte kümesi eşlenik almakla değişmez. Demek ki çarpımın katsayıları gerçektir.
:::

Çemberin üzerinde olmayan her çiftten iki noktadan birini ya da ötekini alabiliriz. $2M$ sıfır birbirinden farklıysa ve çemberin üzerinde değilse, modülü $1$ olan sabitler farkıyla, $2^M$ çarpan vardır (@fig:ztrf-factor).

::: figure fig:ztrf-factor {fig=c6-ztrf-factor width=1}
$H(z) = (1 - 0.5/z)(1 - 0.8/z + 0.64/z^2)$ için $R(\omega) = |H(e^{i\omega})|^2$'nin çarpanı. (a) $G$'nin altı sıfırı. Doğru parçaları her sıfırı ayna görüntüsüyle birleştirir ve çarpan, içerideki sıfırları (dolu) alır. (b) $R(\omega)$. (c) Kazancı bu olan dört gerçek filtrenin ilk katsayılarındaki enerji. Düz çizgi: bütün sıfırlar içeride. Öteki üç eğri son katsayıya kadar onun altındadır.
:::

::: example ex:ztrf-factor ($5 + 4\cos\omega$'nın çarpanı)
Burada $r_0 = 5$ ve $r_1 = r_{-1} = 2$'dir, dolayısıyla $G(z) = 2z^2 + 5z + 2 = 2(z + \frac12)(z + 2)$'dir. $-\frac12$ ve $-2$ sıfırları bir çifttir. $\zeta_1 = -\frac12$ seçimi $c^2 = 4$ ve $H(z) = 2(1 + \frac{1}{2z}) = 2 + \frac1z$ verir. $-2$ seçimi $1 + \frac2z$ verir.
:::

::: algorithm alg:ztrf-spectral-factor (Pozitif bir güç spektrumunun çarpanı)
1. girdi: $r_M \ne 0$ ve bütün $\omega$'lar için $r_0 + 2\sum_{k \ge 1} r_k \cos k\omega > 0$ olan $r_0, \dots, r_M$ gerçek sayıları.
2. $G(z) = \sum_{k=-M}^{M} r_{|k|} z^{M-k}$'nin $2M$ kökünü hesaplayın.
3. $\prod_i (1 - \zeta_i/z)$'yi, $|\zeta_i| < 1$ olan $M$ kök üzerinden çarparak açın.
4. Katsayıları, $\sum_k h_k^2 = r_0$ olacak biçimde tek bir sabitle çarpın.
5. çıktı: $h_0, \dots, h_M$ filtre katsayıları.
:::

4\. adım, $R$'nin bir periyot üzerindeki ortalamasının $r_0$ ve $|H(e^{i\omega})|^2$'ninkinin $\sum_k |h_k|^2$ olmasını kullanır. 3\. adım $R > 0$ gerektirir. Yuvarlama, çember üzerindeki çift katlı bir kökü, aralarındaki uzaklık yaklaşık $10^{-8}$ olan iki köke ayırır ve o zaman bir yarının seçimi artık güvenli değildir.

## Enerjisi en erken olan filtre

::: definition def:ztrf-minimum-phase (Minimum faz)
$h_0 \ne 0$ olan sonlu bir $H(z) = \sum_{k=0}^{M} h_k z^{-k}$ filtresi, bütün sıfırları $|z| \le 1$ kapalı birim diskindeyse **minimum faz**lıdır (minimum phase).
:::

::: lean def:ztrf-minimum-phase
:::

Teorem gereğince sonlu bir filtrenin her kazancı, modülü $1$ olan bir sabit farkıyla, tam olarak bir minimum fazlı filtreye aittir. Çemberin üzerinde hiçbir sıfır yoksa $\frac1H$'nin kutupları içeridedir, dolayısıyla $H$'nin nedensel ve kararlı bir tersi vardır. $1 + az^{-D}$ yankısı $|a| \le 1$ için minimum fazlıdır.

::: proposition prop:ztrf-energy-delay (En erken enerji) {lean="none: the partial energies of a minimum-phase filter need the all-pass factors of the zeros outside the disc and their effect on partial sums, which have no short proof from Mathlib"}
$H$ minimum fazlı ve katsayıları $h_0, \dots, h_M$ olsun. $g_0, \dots, g_M$, kazancı aynı olan bir filtrenin katsayıları olsun, yani bütün $\omega$'lar için $|\hat g(\omega)| = |\hat h(\omega)|$ olsun. O zaman
$$ \sum_{k=0}^{n} |g_k|^2 \le \sum_{k=0}^{n} |h_k|^2 \qquad (0 \le n \le M) , $$ {#eq:ztrf-energy}
ve $n = M$ için eşitlik geçerlidir. Özel olarak $|g_0| \le |h_0|$'dır.
:::

::: proof
$n = M$ için iki taraf da kazancın karesinin ortalamasıdır. Geri kalanı tek bir adımdan, @exr:ztrf-energy alıştırmasından çıkar: diskin içindeki tek bir $\zeta$ sıfırının yerine ayna görüntüsü, yani $H = (1 - \zeta/z) F$'nin yerine $\tilde H = (z^{-1} - \bar\zeta) F$ konduğunda
$$ \sum_{k=0}^{n} |h_k|^2 - \sum_{k=0}^{n} |\tilde h_k|^2 = (1 - |\zeta|^2)\, |f_n|^2 \ge 0 , $$ {#eq:ztrf-energy-step}
olur; burada $f_n$, $F$'nin katsayılarıdır. Öteki sıfırlar herhangi bir yerde olabilir.

Şimdi $G$, kazancı aynı olan bir filtre olsun. $G_1$'in ilk katsayısı $0$ olmamak üzere, $G(z) = z^{-l} G_1(z)$ yazın. $z^{-l}$ çarpanı kısmi toplamları yalnızca küçültür, dolayısıyla $G = G_1$ alabiliriz. @thm:ztrf-fejer-riesz teoreminin biriciklik iddiası gereğince $G$'nin sıfırları, diskin içindeki bazı sıfırların yerine ayna görüntüleri konmuş olarak, $H$'ninkilerdir. Demek ki kazancı koruyan sonlu sayıda @eq:ztrf-energy-step adımı, modülü $1$ olan bir sabit farkıyla, $H$'den $G$'ye götürür.
:::

$5 + 4\cos\omega$ için kısmi toplamlar $(2, 1)$ için $4, 5$ ve $(1, 2)$ için $1, 5$'tir. Resimde $(1, -1.3, 1.04, -0.32)$ katsayıları enerjinin $\%69$'unu ilk ikisinde tutar. Bütün sıfırlar aynalandığında katsayılar ters sırada gelir ve ilk ikisi $\%31$ tutar. Gecikme, @prop:ztrf-all-pass[(c)] önermesindeki tüm geçiren çarpan yüzünden, aynalanan her sıfırla büyür ve bu, adı açıklar.

Bölüm 7, kazancının karesi önceden verilen ve $-1$'de birkaç sıfırı olan filtreler gerektirir ve @thm:ztrf-fejer-riesz bunları gerçek katsayılarla sağlar.

::: check chk:ztrf-factorization
1. $R(\omega) = 2 + 2\cos\omega$'yı çarpanlarına ayırın. Sıfır nerededir ve işaret farkıyla kaç çarpan vardır?
2. Kazancının karesi $1 + 4\cos\omega$ olan sonlu bir filtre var mıdır? $1 + \cos\omega + \cos 2\omega$ olan?
3. $(1, -2.5, 1)$ katsayıları minimum fazlı değildir. Kazancı aynı olan minimum fazlı katsayıları bulun.
:::
