---
title: "Çözümler"
source: content/C6-signal-processing/05-z-transform/solutions.md
source_hash: "59757b33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ztrf-opening
1. Özyineleme $x[n] = y[n] + \frac12 x[n-1]$'dir. $4, 2, 4, 2, 1$ verir.
2. $x[n] = y[n] - a\, x[n-D] - b\, x[n-E]$. Darbe yanıtı $\sum_k (-a S^D - b S^E)^k \delta$'dır. $k$. terimin $\ell^1$'deki normu en çok $(|a| + |b|)^k$'dir, dolayısıyla $\lVert g \rVert_1 \le \frac{1}{1 - |a| - |b|}$'dir.
3. $|a| \ne 1$ için kararlı bir tersi vardır. Ters, $|a| < 1$ için nedenseldir.
:::

::: answer chk:ztrf-transform
1. İki yarı, $0.5 < |z| < 2$ dairesel halkası üzerinde $\frac{1}{1 - 0.5/z} + \frac{0.5z}{1 - 0.5z} = \frac{0.75}{(1 - 0.5/z)(1 - 0.5z)}$ verir. Kutuplar $0.5$ ve $2$'dir.
2. Bölgeler $|z| > 3$, $0.5 < |z| < 3$ ve $0 < |z| < 0.5$'tir. İkincisi birim çemberi içerir ve onun sinyali $\ell^1$'dedir.
3. $|z| > |a|$ için $-z \frac{d}{dz} \frac{1}{1 - a/z} = \frac{a/z}{(1 - a/z)^2}$.
:::

::: answer chk:ztrf-difference
1. Kutbu $0.9$ ve sıfırı $0.5$ olan $H(z) = \frac{2 - 1/z}{1 - 0.9/z}$.
2. $\frac{2}{1 - 1/z} - \frac{1}{1 - 0.5/z}$ basit kesirleri $h[n] = 2 - 0.5^n$ verir. İlk örnekler $1, 1.5, 1.75, 1.875$'tir. $y[n] = x[n] + 1.5\, y[n-1] - 0.5\, y[n-2]$ özyinelemesi aynısını verir.
3. Kutuplar $\pm 0.9i$'dir. Örnekler $1, 0, -0.81, 0, 0.6561, \dots$'dir ve işaret deseninin periyodu $4$'tür.
:::

::: answer chk:ztrf-stability
1. Kutuplar $z^2 + 0.5$'in kökleri, yani modülü $0.7071$ olan $\pm i\sqrt{0.5}$'tir. Test sayıları $\gamma_2 = 0.5$ ve $\gamma_1 = 0$'dır. Özyineleme kararlıdır.
2. Test sayıları $0.2$, $0.70833$ ve $-0.60976$'dır. Demek ki bütün kökler açık birim disktedir.
3. $P(1) = 1 - \sum_j a_j \le 0$'dır ve gerçek eksende $z \to \infty$ iken $P(z) \to \infty$ olur. Demek ki $P$'nin $\ge 1$ olan gerçek bir kökü vardır.
:::

::: answer chk:ztrf-geometry
1. $w = \frac1z$ ile $1 + w + w^2 + w^3 = \frac{1 - w^4}{1 - w}$. Sıfırlar $-1$, $i$ ve $-i$'dir, dolayısıyla filtre $\pi$ ve $\frac\pi2$ frekanslarını giderir.
2. Bir çarpan farkıyla, $y[n] = x[n] - x[n-2] - 0.81\, y[n-2]$. Kazanç $\frac\pi2$'de en büyüktür ve orada $\frac{2}{0.19} = 10.53$'tür.
3. $p = \frac13$ ile $H_p$ filtresinin $3$ sıfırı ve $\frac13$ kutbu vardır. $\frac{1}{H_p(z)} = \frac{1 - \frac13 z^{-1}}{z^{-1} - \frac13}$ ile çarpın. Bunun kazancı $1$'dir. $3$ kutbu $H$'nin sıfırını sadeleştirir ve yeni sıfır $\frac13$'tür.
:::

::: answer chk:ztrf-factorization
1. $R(\omega) = |1 + e^{-i\omega}|^2$. $-1$ sıfırı çemberin üzerindedir ve $G$'de iki kez bulunur. Demek ki işaret farkıyla, katsayıları $(1, 1)$ olan tek bir çarpan vardır.
2. İkisi için de hayır. Birincisi $\pi$'de $-3$'tür. İkincisi $c = \cos\omega$ ile $c + 2c^2$'dir ve $c = -\frac14$'te $-\frac18$'dir.
3. Sıfırlar $2$ ve $\frac12$'dir. $2$'nin yerine $\frac12$ koyun: $2 \big( 1 - \frac{1}{2z} \big)^2$'nin katsayıları $(2, -2, \frac12)$'dir. Enerji iki durumda da $8.25$'tir.
:::

::: answer chk:ztrf-bilinear
1. Mertebe 1 için $p$ ve $q$ ortaya çıkmaz. $\Omega_c = 1$ ile 4. adımın formülü $H(z) = \frac12 (1 + z^{-1})$, dolayısıyla $y[n] = \frac12(x[n] + x[n-1])$ verir. $\pi$'deki kazanç $0$'dır.
2. $0$'a, $-1$'e ve $\frac{i-1}{i+1} = i$'ye.
3. $1 + 4^N \ge 10^4$, $N \ge 6.64$ gerektirir, dolayısıyla $N = 7$'dir.
:::

::: answer chk:ztrf-realization
1. Burada $N = 2$ ve $k = 2$'dir, dolayısıyla kayma $\frac{0.001}{p - \bar p} = \frac{0.001}{0.18 i} = -0.0056 i$'dir. Kutup gerçek eksene doğru gider.
2. Kökler $\pm\sqrt e$'dir. Hareket $\sqrt e$'dir ve bu, bir sabitle $e$'nin çarpımıyla sınırlı değildir. Çift katlı bir kök için uzaklıkların çarpımı $0$'dır.
3. On bölüm $50$ gerektirir. Mertebesi $20$ olan doğrudan biçim $21 + 20 = 41$ gerektirir.
:::

## Alıştırmalar

::: solution exr:ztrf-taps
$H(z) = 1 + 2z^{-1} + z^{-2} = (1 + z^{-1})^2$. $-1$'de çift katlı bir sıfırı vardır ve $\pi$ frekansını giderir.
:::

::: solution exr:ztrf-growing
$|z| > 2$ için $X(z) = \frac{1}{1 - 2/z}$. Birim çember bölgede değildir. $\sum_n 2^n e^{-in\omega}$ toplamı her $\omega$ için ıraksar, dolayısıyla $\hat x$ yoktur.
:::

::: solution exr:ztrf-is-it-stable
Hayır. Kutuplar $z^2 - 1.5z + 0.5 = (z - 1)(z - 0.5)$'in kökleridir ve $1$ çemberin içinde değildir. Darbe yanıtı, $0$'a yakınsamayan $h[n] = 2 - 0.5^n$'dir. $n \ge 0$ için $x[n] = 1$ girdisinin çıktısı $\sum_{k=0}^{n} (2 - 0.5^k) \ge n + 1$'dir.
:::

::: solution exr:ztrf-shift
$m = n - k$ koyun. O zaman şu geçerlidir:
$$ \sum_n x[n-k]\, z^{-n} = \sum_m x[m]\, z^{-m-k} = z^{-k} \sum_m x[m]\, z^{-m} . $$
$z \ne 0$ için $z^{-k}$ çarpanı sonludur ve $0$ değildir. Demek ki bir taraf, ancak ve ancak öteki taraf mutlak yakınsarsa mutlak yakınsar ve bölge aynıdır.
:::

::: solution exr:ztrf-polynomial-factor
$w = \frac1z$ ve $a = \frac12$ olsun. $-z \frac{d}{dz}$ operatörü $w \frac{d}{dw}$'dir. $\frac{1}{1 - aw}$'ye iki kez uygulandığında önce $\frac{aw}{(1 - aw)^2}$, sonra şunu verir:
$$ H = \frac{aw\, (1 + aw)}{(1 - aw)^3} = \frac{\frac12 w + \frac14 w^2}{1 - \frac32 w + \frac34 w^2 - \frac18 w^3} . $$
Demek ki özyineleme $y[n] = \frac12 x[n-1] + \frac14 x[n-2] + \frac32 y[n-1] - \frac34 y[n-2] + \frac18 y[n-3]$'tür. İlk örnekleri, olmaları gerektiği gibi, $0, \frac12, 1, \frac98$'dir.
:::

::: solution exr:ztrf-triangle
$H = \frac{1}{A}$ oranı en sade biçimdedir, dolayısıyla @thm:ztrf-stability, $P(z) = z^2 - a_1 z - a_2$'nin bütün köklerinin açık diskte olmasını ister. ($a_2 = 0$ ise $P$'nin $0$'da, önemi olmayan fazladan kökleri vardır.) Birinci test sayısı $\gamma_2 = -a_2$, birinci koşul $|a_2| < 1$'dir. Yeni katsayı şudur:
$$ \frac{-a_1 - (-a_2)(-a_1)}{1 - a_2^2} = \frac{-a_1 (1 + a_2)}{1 - a_2^2} = \frac{-a_1}{1 - a_2} . $$
$1 - a_2 > 0$ olduğundan ikinci koşul $|a_1| < 1 - a_2$'dir.
:::

::: solution exr:ztrf-all-pass
(a) Özyineleme $y[n] = -\bar p\, x[n] + x[n-1] + p\, y[n-1]$'dir. $p = 0$ için gecikmedir. $p \ne 0$ için $w = \frac1z$'deki sıfır $\bar p$, paydanın sıfırı $\frac1p$'dir. $|p|^2 \ne 1$ olduğundan bunlar farklıdır, dolayısıyla $H_p$, kutbu $p$ olmak üzere en sade biçimdedir ve @thm:ztrf-stability gereğince kararlıdır. Çember üzerinde $z^{-1} = \bar z$'dir, dolayısıyla $|z^{-1} - \bar p| = |z - p| = |z|\, |1 - p z^{-1}| = |1 - p z^{-1}|$'dir. Kararlı filtrelerin bir çarpımı kararlıdır ve kazançlar çarpılır.

(b) $w = \frac1z$ olsun. Karışık terimler iki karede de $-2\operatorname{Re}(wp)$'dir, dolayısıyla şu geçerlidir:
$$ |w - \bar p|^2 - |1 - pw|^2 = |w|^2 + |p|^2 - 1 - |p|^2 |w|^2 = (|w|^2 - 1)(1 - |p|^2) . $$
Bu, $|z| > 1$ için negatif, $|z| < 1$ için pozitiftir.

(c) $q = p e^{-i\omega}$ ve $u = 1 - q$ ile $e^{-i\omega} - \bar p = e^{-i\omega}(1 - \bar q) = e^{-i\omega}\, \bar u$'dur, dolayısıyla $H_p(e^{i\omega}) = e^{-i\omega}\, \bar u / u$'dur. Fazı $\theta(\omega) = -\omega - 2 \arg u$'dur. $u' = iq$ olduğundan $\arg u$'nun türevi $\operatorname{Im} \frac{u'}{u} = \operatorname{Re} \frac{q}{1 - q}$'dur. Demek ki
$$ \tau = -\theta' = 1 + 2\operatorname{Re} \frac{q}{1 - q} = \operatorname{Re} \frac{1 + q}{1 - q} = \frac{1 - |q|^2}{|1 - q|^2} = \frac{1 - |p|^2}{|e^{i\omega} - p|^2} . $$
:::

::: solution exr:ztrf-notch-60
Burada $\omega_0 = 2\pi \cdot \frac{60}{8000} = 0.047124$ ve $2\cos\omega_0 = 1.997780$'dir. Özyineleme şudur:
$$ y[n] = x[n] - 1.997780\, x[n-1] + x[n-2] + 1.977802\, y[n-1] - 0.9801\, y[n-2] . $$
50 Hz'deki kazanç $0.6178$'dir; bu, 50 Hz çentiğinin 60 Hz'deki kazancıyla neredeyse aynıdır. $r^n$ kuvveti, $r = 0.99$ için $n = 459$'dan, $r = 0.995$ için $n = 919$'dan başlayarak $0.01$'in altındadır. Genişliği yarısı olan çentik iki kat zaman gerektirir.
:::

::: solution exr:ztrf-causal-or-stable
Basit kesirler şunu verir:
$$ \frac{1}{(1 - 0.5/z)(1 - 2/z)} = \frac43 \cdot \frac{1}{1 - 2/z} - \frac13 \cdot \frac{1}{1 - 0.5/z} . $$
$|z| > 2$ üzerinde iki terim de nedenseldir: $n \ge 0$ için $x[n] = \frac43 2^n - \frac13 0.5^n$; ilk örnekler $1, 2.5, 5.25$'tir. $0.5 < |z| < 2$ üzerinde birinci terim, @ex:ztrf-two-sequences gereğince, $n < 0$ için $-\frac43 2^n$'ye aittir. Demek ki $n < 0$ için $x[n] = -\frac43 2^n$, $n \ge 0$ için $x[n] = -\frac13 0.5^n$'dir ve bu sinyal $\ell^1$'dedir. Üçüncü dairesel halka $|z| < 0.5$, geçmişe doğru büyüyen bir sinyal verir. Üç sinyal farklıdır ve hiçbiri iki özelliği birden taşımaz.
:::

::: solution exr:ztrf-three-factors
$33 + 40\cos\omega + 8\cos 2\omega = (5 + 4\cos\omega)^2$. Demek ki $G(z) = (2z^2 + 5z + 2)^2$'nin çift katlı $-\frac12$ ve $-2$ sıfırları vardır. Bir çarpan bu dört sıfırdan ikisini, her çiftten birini alır: iki kez $-\frac12$, her noktayı bir kez ya da iki kez $-2$. Doğru sabitlerle çarpanlar şunlardır:
$$ (2 + z^{-1})^2 , \qquad (2 + z^{-1})(1 + 2z^{-1}) , \qquad (1 + 2z^{-1})^2 , $$
katsayıları da, her biri işaret farkıyla, $(4, 4, 1)$, $(2, 5, 2)$ ve $(1, 4, 4)$'tür. Birincisi minimum fazlıdır.
:::

::: solution exr:ztrf-energy
$f_{-1} = 0$ ile katsayılar $h_n = f_n - \zeta f_{n-1}$ ve $\tilde h_n = f_{n-1} - \bar\zeta f_n$'dir. $|h_n|^2$ ve $|\tilde h_n|^2$'nin karışık terimleri iki durumda da $-2\operatorname{Re}(\zeta f_{n-1} \bar f_n)$'dir. Demek ki
$$ |h_n|^2 - |\tilde h_n|^2 = |f_n|^2 + |\zeta|^2 |f_{n-1}|^2 - |f_{n-1}|^2 - |\zeta|^2 |f_n|^2 = (1 - |\zeta|^2) \big( |f_n|^2 - |f_{n-1}|^2 \big) . $$
$0, \dots, n$ üzerinden toplam teleskopik olarak $(1 - |\zeta|^2)\, |f_n|^2$'ye iner. $F$'nin yalnızca $f_0, \dots, f_{M-1}$ katsayıları olduğundan bu, $n = M$ için $0$'dır.
:::

::: solution exr:ztrf-bilinear
(a) $s(z + 1) = z - 1$ denklemi $z(1 - s) = 1 + s$'dir. $s \ne 1$ için tek bir çözümü, $z = \frac{1+s}{1-s}$ vardır ve $1 + s \ne -(1 - s)$ olduğundan bu $-1$ değildir. $s = 1$ için çözümü yoktur. Demek ki $\beta$, söylendiği gibi birebir örtendir. Ayrıca şu geçerlidir:
$$ \operatorname{Re} \beta(z) = \operatorname{Re} \frac{(z - 1)(\bar z + 1)}{|z + 1|^2} = \frac{|z|^2 - 1}{|z + 1|^2} , $$
çünkü $z - \bar z$ sanaldır. $\operatorname{Re}\beta(z)$'nin işareti $|z| - 1$'inkidir ve bu, üç görüntüyü verir. $1$ değeri sağ yanda dışarıda kalır. $z \to -1$ için pay $-2$'ye, payda $0$'a yakınsar.

(b) $\frac{e^{i\omega} - 1}{e^{i\omega} + 1} = \frac{e^{i\omega/2} - e^{-i\omega/2}}{e^{i\omega/2} + e^{-i\omega/2}} = i\tan\frac\omega2$'dir ve $|\omega| < \pi$ için $\cos\frac\omega2 \ne 0$'dır.

(c) $w = \frac1z$ olsun, dolayısıyla $\beta = \frac{1-w}{1+w}$'dir. $v_N \ne 0$ ile ve ortak kök olmadan $P(s) = \sum_{k \le N} u_k s^k$ ve $Q(s) = \sum_{k \le N} v_k s^k$ yazın. $G(\beta)$'nın payını ve paydasını $(1 + w)^N$ ile çarpın:
$$ H = \frac{\tilde P(w)}{\tilde Q(w)} , \qquad \tilde P(w) = \sum_{k=0}^{N} u_k (1 - w)^k (1 + w)^{N-k} , \qquad \tilde Q(w) = \sum_{k=0}^{N} v_k (1 - w)^k (1 + w)^{N-k} . $$
İkisi de $w$'nin, derecesi en çok $N$ olan polinomlarıdır. $Q$'nun bütün köklerinin gerçek kısmı negatif olduğundan $\tilde Q(0) = Q(1) \ne 0$'dır. $Q(1)$'e böldükten sonra paydanın sabit terimi $1$'dir, dolayısıyla $H$, en çok $N + 1$ filtre katsayısı ve en çok $N$ eski çıktısı olan bir özyinelemenin aktarım fonksiyonudur.

$\tilde Q(w) = 0$ olsun. O zaman $w \ne 0$'dır ve $\tilde Q(-1) = v_N 2^N \ne 0$ olduğundan $w \ne -1$'dir. Demek ki $z = \frac1w$ ile $\tilde Q(w) = (1 + w)^N Q(\beta(z))$'dir ve $\beta(z)$, $Q$'nun bir köküdür. Gerçek kısmı negatiftir, dolayısıyla (a) gereğince $|z| < 1$'dir. Bütün kutuplar açık disktedir ve @thm:ztrf-stability gereğince özyineleme kararlıdır. Frekans yanıtı $H(e^{i\omega}) = G(\beta(e^{i\omega}))$'dır ve (b) formülü verir.
:::

::: solution exr:ztrf-butterworth
(a) $Q$, @def:ztrf-butterworth tanımındaki gibi olsun. Gerçektir, dolayısıyla $\overline{Q(i\Omega)} = Q(-i\Omega)$'dır ve bütün $s = i\Omega$'lar için $Q(s) Q(-s) = 1 + \big( \frac{s}{i\Omega_c} \big)^{2N}$ geçerlidir. Sonsuz sayıda noktada uyuşan iki polinom eşittir, dolayısıyla bu, bütün $s$'ler için geçerlidir. Sağ tarafın kökleri $\big( \frac{s}{i\Omega_c} \big)^{2N} = -1$ ile, yani şununla verilir:
$$ s_k = i\Omega_c\, e^{i\theta_k} = \Omega_c (-\sin\theta_k + i\cos\theta_k) , \qquad \theta_k = \frac{(2k-1)\pi}{2N} , \qquad k = 1, \dots, 2N . $$
Bunlar $2N$ farklı noktadır. $2k - 1$ tek sayı ve $2N$ çift sayı olduğundan hiçbir $\theta_k$, $\pi$'nin bir katı değildir. Demek ki $\operatorname{Re} s_k < 0$ tam olarak $0 < \theta_k < \pi$ için, yani $k \le N$ için geçerlidir. $Q(s)$'nin köklerinin gerçek kısmı negatif, $Q(-s)$'ninkilerin pozitiftir. Demek ki $Q$'nun kökleri $s_1, \dots, s_N$'dir ve $Q(0) = 1$, $Q(s) = \prod_{k=1}^{N} (1 - s/s_k)$ verir. Demek ki böyle en çok bir $G$ vardır.

$Q$'yu bu çarpımla tanımlayın. $\theta_{N+1-k} = \pi - \theta_k$ olduğundan $s_{N+1-k} = \bar s_k$'dir ve $Q$ gerçektir. $Q(s) Q(-s)$ ve $1 + \big( \frac{s}{i\Omega_c} \big)^{2N}$ polinomlarının aynı $2N$ basit kökü, $2N$ derecesi ve $0$'da $1$ değeri vardır. Demek ki eşittirler ve $s = i\Omega$, @eq:ztrf-butterworth eşitliğini verir.

(b) $(\Omega/\Omega_c)^{2N}$, $0$'dan, $\Omega_c$'de $1$'den geçerek $\infty$'a artar. $|\Omega| < \Omega_c$ için geometrik seri $\frac{1}{1 + (\Omega/\Omega_c)^{2N}} = 1 - (\Omega/\Omega_c)^{2N} + \cdots$ verir. Bu kuvvet serisinin $\Omega, \dots, \Omega^{2N-1}$'li terimleri yoktur, dolayısıyla bu türevler $0$'da sıfırdır.
:::

::: solution exr:ztrf-sensitivity
$E(z) = \sum_{k=1}^{N} e_k z^{N-k}$ olsun, dolayısıyla yeni polinom $P + E$'dir. $\rho \le 1$'i, $p$'den öteki köklerin her birine uzaklığın yarısından küçük seçin. $D$, $|z - p| \le \rho$ diski olsun. $D$ üzerinde $K = \sum_{k} (|p| + 1)^{N-k}$ ile $|E(z)| \le K\varepsilon$'dur. $m > 0$, $|P|$'nin $|z - p| = \rho$ çemberi üzerindeki minimumu ve $\varepsilon_0 = \frac{m}{2K}$ olsun. $\varepsilon \le \varepsilon_0$ için çember üzerinde $|E| < |P|$'dir. Rouché teoremi (@thm:argp-rouche) gereğince $P + E$'nin $|z - p| < \rho$'daki köklerinin sayısı $P$'ninkiyle aynıdır, yani tam olarak birdir: $\tilde p$.

$S(z) = \prod_{j \ge 2} (z - p_j)$ ile $P(z) = (z - p)\, S(z)$ yazın. $D$ üzerinde bir $\sigma > 0$ için $|S| \ge \sigma$'dır. $P(\tilde p) = -E(\tilde p)$'den şunu elde ederiz:
$$ \tilde p - p = -\frac{E(\tilde p)}{S(\tilde p)} , \qquad |\tilde p - p| \le \frac{K\varepsilon}{\sigma} . $$
$\frac ES$ fonksiyonu $e_k$ sayılarına göre doğrusaldır. Demek ki türevi $\frac{E'S - ES'}{S^2}$, yalnızca $P$ ve $\rho$'ya bağlı bir $K_1$ sabitiyle, $D$ üzerinde en çok $K_1 \varepsilon$'dur. $p$'den $\tilde p$'ye doğru parçası $D$'dedir. Demek ki
$$ \Big| \tilde p - p + \frac{E(p)}{S(p)} \Big| = \Big| \frac{E(p)}{S(p)} - \frac{E(\tilde p)}{S(\tilde p)} \Big| \le K_1 \varepsilon\, |\tilde p - p| \le \frac{K_1 K}{\sigma}\, \varepsilon^2 . $$
Burada $E(p) = \sum_k e_k p^{N-k}$ ve $S(p) = \prod_{j \ge 2} (p - p_j)$'dir, dolayısıyla bu, @eq:ztrf-sensitivity eşitsizliğidir.
:::

::: hint exr:ztrf-schur-algorithm
1. $u \mapsto \frac{u - \gamma_0}{1 - \bar\gamma_0 u}$ dönüşümü kapalı birim diski kendisine götürür. Demek ki $g = \frac{f - \gamma_0}{1 - \bar\gamma_0 f}$ için $|g| \le 1$ ve $g(0) = 0$'dır. Maksimum modül ilkesini $|z| \le \rho$ diskleri üzerinde $\frac{g(z)}{z}$'ye uygulayın ve $\rho \to 1$ alın.
2. $P^*$ ile çarpın: $\gamma = P(0)$ ile $f_1 = \frac{P - \gamma P^*}{z\, (P^* - \bar\gamma P)}$. Pay $(1 - |\gamma|^2)\, z\, Q$'dur. Paydadaki parantez, payın $N$ derecesiyle ters çevrilmişidir ve bu, $(1 - |\gamma|^2)\, Q^*$'dır.
3. Süreç yalnızca modülü $1$ olan bir değerde bitebilir. Bu özelliği olan $f$ fonksiyonlarını arayın ve 2. maddeyle karşılaştırın.
:::

::: hint exr:ztrf-fejer-bound
1. Bütün $t$'ler için $1 + \lambda \cos t \ge 0$, $|\lambda| \le 1 = 2\cos\frac\pi3$ demektir.
2. $h_0, \dots, h_n$ bir çarpanın gerçek katsayıları olsun. $\cos t$'nin katsayısı $\lambda_1 = 2\sum_k h_k h_{k+1}$'dir ve $\sum_k h_k^2 = 1$'dir. $s_k = \sin\frac{(k+1)\pi}{n+2}$ olsun; o zaman $s_{-1} = s_{n+1} = 0$ ile $s_{k-1} + s_{k+1} = 2\cos\frac{\pi}{n+2}\, s_k$'dir. $2|h_k h_{k+1}| \le \frac{s_{k+1}}{s_k} h_k^2 + \frac{s_k}{s_{k+1}} h_{k+1}^2$'yi kullanın ve toplayın. $s_k$ ile orantılı $h_k$ için eşitlik geçerlidir. $n = 2$ için $h = \frac12 (1, \sqrt2, 1)$ alın; bu, $1 + \sqrt2 \cos t + \frac12 \cos 2t$ verir.
:::

::: solution exr:ztrf-rounding-run
`examples/C6/ztransform/sections.go` içindeki `PoleRadii` programı ikisini de yapar. Kesin filtrenin en büyük modülü $0.9932$'dir.

| Ondalık basamak | doğrudan biçim | bölümler |
| --- | --- | --- |
| 3 | 1.4818 | 0.9930 |
| 4 | 1.1839 | 0.9932 |
| 5 | 1.1676 | 0.9932 |
| 6 | 1.0419 | 0.9932 |

Doğrudan biçim dört durumun hepsinde kararsızdır. Bölümler dördünde de kararlıdır.
:::

::: solution exr:ztrf-lean
Modülün karesi $(\operatorname{Re})^2 + (\operatorname{Im})^2 = (2 + \cos x)^2 + \sin^2 x = 5 + 4\cos x$'tir.

```lean
import Mathlib

theorem ztrf_factor (x : ℝ) :
    5 + 4 * Real.cos x = ‖(2 : ℂ) + Complex.exp (x * Complex.I)‖ ^ 2 := by
  rw [Complex.sq_norm, Complex.normSq_apply]
  simp only [Complex.add_re, Complex.add_im, Complex.exp_ofReal_mul_I_re,
    Complex.exp_ofReal_mul_I_im, Complex.re_ofNat, Complex.im_ofNat]
  nlinarith [Real.sin_sq_add_cos_sq x]
```
:::
