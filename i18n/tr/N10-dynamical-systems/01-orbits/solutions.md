---
title: Çözümler
source: content/N10-dynamical-systems/01-orbits/solutions.md
source_hash: "a5dfacf9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:orb-systems
1. $D(\frac15) = \frac25$, $D^2(\frac15) = \frac45$ ve $D^3(\frac15) = \frac35$. Çadır dönüşümü için $T(\frac15) = \frac25$, $T^2(\frac15) = \frac45$ ve $T^3(\frac15) = 2 - \frac85 = \frac25$.
2. $0$ ve $1 - 1/3.9 = \frac{29}{39} = 0.7436$.
3. $\varphi_t(x) = \operatorname{sign}(x) |x|^{3^t}$ dönüşümleri için $\varphi_0 = \mathrm{id}$ ve $\varphi_{t+s} = \varphi_t \circ \varphi_s$ olur, çünkü $(|x|^{3^s})^{3^t} = |x|^{3^{t+s}}$; ayrıca $\varphi_1(x) = x^3$. $t = 0$ noktasında türev almak $f(0) = 0$ olmak üzere $f(x) = (\ln 3) \, x \ln |x|$ alanını verir.
:::

::: answer chk:orb-orbits
1. $D$ altında yörünge $\frac15, \frac25, \frac45, \frac35, \frac15, \ldots$ biçimindedir; ön periyodu $0$, periyodu $4$'tür. $T$ altında yörünge $\frac15, \frac25, \frac45, \frac25, \ldots$ biçimindedir; ön periyodu $1$, periyodu $2$'dir.
2. $x \mapsto x/2$ için her $x$ değerinde $\omega(x) = \{ 0 \}$ olur. $x \mapsto -x$ için yörünge $x, -x, x, \ldots$ olduğundan $\omega(x) = \{ x, -x \}$ olur.
3. Hayır: $T([0, \frac12]) = [0, 1]$. Evet: iki nokta da sabittir.
:::

::: answer chk:orb-periodic
1. Noktalar $k = 1, \ldots, 6$ için $\frac{k}{7}$ sayılarıdır. Çevrimler $\{ \frac17, \frac27, \frac47 \}$ ve $\{ \frac37, \frac67, \frac57 \}$ kümeleridir.
2. $7$ asal olduğundan $P_7 = 2^7 - 2 = 126$ olur ve $126 / 7 = 18$ çevrim vardır.
3. $T(\frac25) = \frac45$ ve $T(\frac45) = 2 - \frac85 = \frac25$ olur ve noktaların hiçbiri sabit değildir.
:::

::: answer chk:orb-cobweb
1. $\mu = 0.5$ için $[0, 1]$ içindeki tek sabit nokta $0$'dır ve $f'(0) = 0.5$ olduğundan çekendir. $\mu = 2$ için $f'(0) = 2$ olduğundan $0$ iter; $p = \frac12$ noktasında ise $f'(p) = 0$ olduğundan çeker. $\mu = 3.5$ için $0$ iter ve $p = \frac57$ noktasında $f'(p) = -1.5$ olduğundan o da iter.
2. Sabit noktalar $0$ ve $1$'dir. $2 - 2x$ türevi $0$ noktasında $2$'dir, yani iter; $1$ noktasında $0$'dır, yani çeker.
3. $f'(x) = 2x$ ile çarpan $f'(0) f'(-1) = 0$ olur, dolayısıyla çevrim süperçekendir.
:::

::: answer chk:orb-conjugacy
1. $h(0) = 0$ ve $h(\frac23) = \sin^2(\pi/3) = \frac34$. Bunlar $L$'nin sabit noktalarıdır, yani $4x(1 - x) = x$ denkleminin çözümleridir.
2. Hayır. $0$ sabit noktası $x \mapsto 2x$ için iter, $x \mapsto x/2$ için çeker ve bir eşleniklik, @thm:orb-conjugacy-keeps gereğince onu aynı türden bir sabit noktaya götürür.
3. Hayır. @ex:orb-tent-factor örneğindeki $k$ yarı eşlenikliği, çember üzerinde tek sabit noktası $0$ olan $D$'den, iki sabit noktası $0$ ve $\frac23$ olan $T$'ye gider. Bir yarı eşleniklik sabit noktaları sabit noktalara götürür ama hepsine ulaşmayabilir.
:::

::: answer chk:orb-circle
1. $F(x) = 3x$ bir yükseltmedir, dolayısıyla derece $3$'tür. Sabit noktalar $3x - x \in \mathbb{Z}$ koşulunu sağlar, yani $0$ ve $\frac12$'dir.
2. $\frac38$ en sade biçimde olduğundan her nokta asal periyodu $8$ olan periyodik bir noktadır.
3. $n = 5$: $5\sqrt2 = 7.0711$, dolayısıyla $d(R_\alpha^5(0), 0) = 0.0711$.
:::

::: answer chk:orb-flows-maps
1. $r = 1$ çevrimi, $\theta$ açısı $\pi$ zamanında $2\pi$ arttığından $\pi$ periyotludur. Her nokta $\pi$ zamanı sonra yarı doğruya döner.
2. $P(0.5, 0.5) = (0.680, 0.267)$.
3. Bir noktanın birim dönüşümünün süspansiyonu, $1$ zamanında dolaşılan bir çemberdir. $x \mapsto -x$ için $\{ -1 \} \times [0, 1]$ ve $\{ 1 \} \times [0, 1]$ doğru parçaları uç uca yapıştırılarak, periyodu $2$ olan periyodik bir yörünge olan tek bir çember elde edilir.
:::

## Alıştırmalar

::: solution exr:orb-squaring-orbits
$f^n(x) = x^{2^n}$ olur. $0$ ve $1$ noktaları sabittir, $-1$ ise sonunda sabittir, çünkü $f(-1) = 1$. $0 < |x| < 1$ için yörünge ilk adımdan itibaren $0$'a doğru azalır ve ona hiç ulaşmaz, dolayısıyla $x$ sonunda periyodik değildir ve $\omega(x) = \{ 0 \}$ olur. $|x| > 1$ için yörünge artarak sonsuza ıraksar ve $\omega(x)$ boştur. Negatif sayıların ters görüntüsü yoktur, $0$'ın tek ters görüntüsü $0$'dır ve her $y > 0$ için iki ters görüntü $\pm \sqrt y$ vardır.
:::

::: solution exr:orb-quadratic-minus-one
1. $x^2 - 1 = x$ denkleminden $x = (1 \pm \sqrt5)/2$ bulunur, yani $1.618$ ve $-0.618$. $f'(x) = 2x$ olduğundan türevler $3.236$ ve $-1.236$'dır ve iki sabit nokta da iter.
2. $f(0) = -1$ ve $f(-1) = 0$. Çarpan $f'(0) f'(-1) = 0 \cdot (-2) = 0$ olur.
3. $f^2(x) - x = (x^2 - 1)^2 - 1 - x = x^4 - 2x^2 - x = x (x + 1)(x^2 - x - 1)$. Kökler $0$, $-1$ ve iki sabit noktadır, dolayısıyla $\{ 0, -1 \}$ tek $2$-çevrimdir.
:::

::: solution exr:orb-classify
1. $\cos x - x$ fonksiyonunun türevi $-\sin x - 1 \le 0$ olup sıfırları yalıtılmıştır; fonksiyon kesin azalır ve tek sıfırı $p = 0.739085$'tir. Sonra $\cos'(p) = -0.6736$ olur ve $p$ çeker; örümcek ağı içe doğru sarmallanır.
2. $x^3 = x$ denkleminden $-1$, $0$ ve $1$ bulunur. $3x^2$ türevi $\pm 1$ noktalarında $3$'tür, yani iter; $0$ noktasında $0$'dır, yani çeker.
3. $\frac12 x + \frac1x = x$ denkleminden $x = \sqrt2$ bulunur. $\frac12 - 1/x^2$ türevi orada $0$'dır, dolayısıyla $\sqrt2$ çeker. Bu, $x^2 - 2$ için Newton dönüşümüdür.
:::

::: solution exr:orb-doubling-prime
1. $|\operatorname{Per}_n(D)| = 2^n - 1$ ile $P_1 = 1$, $P_2 = 2$, $P_3 = 6$, $P_4 = 12$, $P_5 = 30$, $P_6 = 54$, $P_7 = 126$ ve $P_8 = 255 - 1 - 2 - 12 = 240$ bulunur.
2. $p$'nin bölenleri $1$ ve $p$'dir, dolayısıyla $P_p = (2^p - 1) - P_1 = 2^p - 2$. @lem:orb-prime-period gereğince asal periyodu $p$ olan her çevrim tam $p$ nokta içerir ve farklı çevrimler ayrıktır.
3. Çevrim sayısı $P_p / p$ bir tam sayıdır, dolayısıyla $p$, $2^p - 2$'yi böler.
:::

::: solution exr:orb-floyd
1. $\frac1{10}$ noktasının yörüngesi $\frac1{10}, \frac15, \frac25, \frac45, \frac35, \frac15, \ldots$ biçimindedir. Adım 3'te $(s, r)$ ikilileri $(\frac15, \frac25)$, $(\frac25, \frac35)$, $(\frac45, \frac25)$ ve $(\frac35, \frac35)$ olur, dolayısıyla döngü $k = 4$ ile biter. Adım 4, $s$'yi $\frac1{10}$'den $\frac15$'e ve $r$'yi $\frac35$'ten $\frac15$'e taşır, dolayısıyla $\mu = 1$. Adım 5, $\lambda = 4$ sayar.
2. $e \ge 1$ ise $p$ tek sayıdır ve $2p/q = p / (2^{e-1} q')$ en sade biçimdedir; bir tam sayı çıkarmak paydayı değiştirmez. $q$ tek sayı ise $2p \bmod q$ sayısı $q$ ile aralarında asaldır, dolayısıyla payda $q$ olarak kalır. Böylece $D^j(x)$ sayısının paydası $j \le e$ için $2^{e - j} q'$, ondan sonra $q'$ olur. @prop:orb-doubling-periodic gereğince periyodik noktalar paydası tek sayı olan kesirlerdir, dolayısıyla ön periyot $e$'dir.
3. $y = D^e(x) = r/q'$ olsun ve $r$, $q'$ ile aralarında asal olsun. O zaman $D^\lambda(y) = y$ koşulu $2^\lambda r \equiv r \pmod{q'}$ demektir; $r$, $q'$ modülünde tersinir olduğundan bu, ancak ve ancak $2^\lambda \equiv 1 \pmod{q'}$ ise sağlanır.
:::

::: solution exr:orb-power-conjugacy
1. $h(2x) = 2^\gamma x^\gamma$ ifadesi $2^\gamma = 3$ olduğunda $3 h(x)$'e eşittir, dolayısıyla $\gamma = \log 3 / \log 2 = 1.585$.
2. $(0, \infty)$ üzerinde hem $h$ hem de $h^{-1}(y) = y^{1/\gamma}$ pozitif türevlerle pürüzsüzdür. $1/\gamma < 1$ olduğundan $h^{-1}$'in $0$'daki $y^{1/\gamma}/y$ fark bölümü sonsuza ıraksar.
3. Bir eşleniklik, $f$'nin tek sabit noktası $0$'ı $g$'nin tek sabit noktası $0$'a götürür. $0$'da türevlenebilir olsaydı, orada $h(2x) = 3h(x)$ ifadesinin türevi $2h'(0) = 3h'(0)$ verirdi, yani $h'(0) = 0$ olurdu. O zaman zincir kuralı $h^{-1} \circ h = \mathrm{id}$ üzerine uygulandığında $h^{-1}$, $0$'da türevlenebilir olmaz.
:::

::: solution exr:orb-two-cycle-born
1. $\mu \to 3$ iken $\sqrt{(\mu + 1)(\mu - 3)}$ karekökü $0$'a yakınsar ve $q_{1,2} \to 4/6 = \frac23$ olur.
2. $m(\mu) = 4 + 2\mu - \mu^2$ çarpanı $\mu > 1$ için azalır; $m(3) = 1$ ve $m(1 + \sqrt6) = 4 + 2 + 2\sqrt6 - (7 + 2\sqrt6) = -1$. Dolayısıyla $\mu > 1 + \sqrt6$ için $m(\mu) < -1$ olur ve çevrim, $f^2$'ye uygulanan @prop:orb-repelling gereğince iter.
3. $\mu = 4$ için çevrim $(5 \mp \sqrt5)/8$, yani $0.3455$ ve $0.9045$'tir; çarpan $4 + 8 - 16 = -4$'tür. $\cos(2\pi/5) = (\sqrt5 - 1)/4$ olduğundan $h(\frac25) = \sin^2(\pi/5) = \frac12 (1 - \cos(2\pi/5)) = (5 - \sqrt5)/8$ ve aynı biçimde $h(\frac45) = (5 + \sqrt5)/8$ bulunur. Çadır çevriminin çarpanı da $2 \cdot (-2) = -4$'tür. $h$, $(0, 1)$ aralığının bir difeomorfizması olduğundan bu, @thm:orb-conjugacy-keeps sonrasındaki açıklamayla uyuşur.
:::

::: solution exr:orb-degree-power
1. $z = e^{2\pi i x}$ ile $z^d = e^{2\pi i d x}$ olur, dolayısıyla dönüşüm $x \mapsto dx \bmod 1$ biçimindedir; yükseltmesi $dx$, derecesi $d$'dir.
2. $\bar z = e^{-2\pi i x}$ derece $-1$ verir ve $z^2 \bar z^5 = e^{2\pi i (2 - 5) x}$ derece $-3$ verir.
3. $f$'nin görüntüsü $\pi(c)$ noktasını içermesin ve $F$ bir yükseltme olsun. O zaman $F(\mathbb{R})$, $c + \mathbb{Z}$ kümesinin hiçbir noktasını içermeyen bir aralıktır, dolayısıyla bir $(c + k, c + k + 1)$ aralığında yer alır. O zaman her $n$ için $|F(x + n) - F(x)| = |n \deg f| < 1$ olur, dolayısıyla $\deg f = 0$.
:::

::: solution exr:orb-degree-minus-one
1. $F$ bir yükseltme ve $G(x) = F(x) - x$ olsun. O zaman $G(x + 1) = G(x) - 2$ olur, dolayısıyla $[0, 1)$ üzerinde $G$, $(G(0) - 2, G(0)]$ içindeki her değeri alır. Bu aralık iki tam sayı içerir ve bunlar iki farklı noktada alınır; böyle her nokta sabittir. $x \mapsto -x$ için koşul $2x \in \mathbb{Z}$ olur ve bu $0$ ile $\frac12$'yi verir.
2. $\alpha \notin \mathbb{Z}$ olan bir $R_\alpha$ dönmesinin derecesi $1$'dir ve sabit noktası yoktur. Birim dönüşümün derecesi $1$'dir ve her nokta sabittir.
3. $\deg f^2 = (-1)^2 = 1$ olur ve $f$'nin madde 1'de bulunan iki sabit noktası $f^2$ tarafından da sabitlenir.
:::

::: solution exr:orb-suspension
1. Akış, $\mathbb{Z}^2$ modülünde $\varphi_t(x, y) = (x + t, y + \alpha t)$ biçimindedir. $(0, y)$ noktası $x = 0$ çemberine ilk kez $t = 1$ anında, $(1, y + \alpha) \equiv (0, y + \alpha)$ noktasında döner.
2. $\mathbb{S} \times [0, 1]$ kümesinden simite giden $(y, s) \mapsto (s, y + \alpha s)$ dönüşümü, $(y, 1)$ ve $(R_\alpha(y), 0)$ noktalarını aynı $(0, y + \alpha)$ noktasına gönderir. Dolayısıyla yapıştırılmış uzay üzerinde tanımlıdır ve simit üzerine bir homeomorfizmadır. Küçük $t$ için $\psi_t$'yi $\varphi_t$'ye gönderir, dolayısıyla bu her $t$ için de geçerlidir.
3. $(a, b)$ simit üzerinde bir nokta ve $\varepsilon > 0$ olsun. Bir noktanın yörüngesi $x = 0$ çemberini, @thm:orb-irrational-rotation gereğince $(0, b - \alpha a)$ noktasının $\varepsilon$ yakınına gelen bir $R_\alpha$ ileri yörüngesinde keser. $a$ zamanı kadar akmak iki noktayı da aynı ötelemeyle taşır, dolayısıyla yörünge $(a, b)$ noktasının $\varepsilon$ yakınına gelir.
:::

::: solution exr:orb-count-periodic
1. `iterate` paketi, @sec:orb-periodic kısmında ispatlandığı gibi $|\operatorname{Per}_n(T)| = 2^n$ verir.
2. Çift duyarlıkla çalışan bir program, $n = 1, \ldots, 14$ için işaret değişimi sayıları olarak şunları bulur:

| $n$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $2^n$ | $128$ | $256$ | $512$ | $1024$ | $2048$ | $4096$ | $8192$ | $16384$ |
| $N = 10^5$ | $128$ | $254$ | $502$ | $982$ | $1928$ | $3760$ | $7218$ | $13560$ |
| $N = 10^6$ | $128$ | $254$ | $508$ | $1006$ | $2004$ | $3982$ | $7874$ | $15468$ |

$n \le 6$ için iki ızgara da $2^n$ verir.

3. @prop:orb-tent-logistic gereğince $L^n$'nin monoton parçaları, $T^n$'nin $[j/2^n, (j + 1)/2^n]$ doğrusal parçalarının $h$ altındaki görüntüleridir. Ortaya yakın yerde $h' \approx \pi/2$ olur ve parçaların genişliği yaklaşık $1.6 \cdot 2^{-n}$'dir. Uçlara yakın yerde $h(x) \approx (\pi x/2)^2$ ve $1 - h(1 - x) \approx (\pi x/2)^2$ olur, dolayısıyla parçalar çok daha dardır ve bir köşenin iki yanında bulunan iki kesişim birbirine yaklaşır. Son iki kesişim, yani $1 - 1/(2^n - 1)$ ve $1 - 1/(2^n + 1)$ noktalarının görüntüleri, birbirinden yaklaşık $\pi^2 \, 8^{-n}$ uzaktadır. $n = 8$ için bunlar $0.9999621$ ve $0.9999626$'dır; iki ızgaranın da aynı iki komşu noktası arasında yer alırlar, dolayısıyla işaret değişimleri birbirini götürür. Bir ızgara, aralarındaki uzaklık ızgara aralığından küçük olan iki noktayı kaçırabilir ve noktalardan ikisi arasındaki en küçük uzaklık $8^{-n}$ gibi küçülür.
:::

::: solution exr:orb-lean
Dönüşüm $0$'ı $-1$'e, $-1$'i $0$'a gönderir ve `norm_num`, hedef `f^[2] 0 = 0` biçimine açıldıktan sonra $f^{[2]}(0)$ değerini hesaplar. $f(0) = -1$ olduğundan $0$ noktası sabit değildir. Mathlib'in `Function.minimalPeriod_eq_prime` teoremi şunu söyler: $p$ bir asal sayıysa ve $x$, periyodu $p$ olan sabit olmayan bir periyodik nokta ise $x$'in en küçük periyodu $p$'dir. Dosya Mathlib ile kontrol edildi.

```lean
import Mathlib

open Function

/-- The map x ↦ x² - 1 sends 0 to -1 and -1 back to 0. -/
theorem zero_isPeriodicPt_two :
    IsPeriodicPt (fun x : ℝ => x ^ 2 - 1) 2 0 := by
  show (fun x : ℝ => x ^ 2 - 1)^[2] 0 = 0
  norm_num

theorem zero_not_fixed : ¬ IsFixedPt (fun x : ℝ => x ^ 2 - 1) 0 := by
  unfold IsFixedPt
  norm_num

theorem zero_minimalPeriod :
    minimalPeriod (fun x : ℝ => x ^ 2 - 1) 0 = 2 :=
  minimalPeriod_eq_prime zero_isPeriodicPt_two zero_not_fixed
```
:::

::: solution exr:orb-neutral-cases
1. $0 < |x| < 1$ için $|x - x^3| = |x| (1 - x^2) < |x|$ olur ve $x - x^3$, $x$ ile aynı işaretlidir. Böylece $|x_n|$, $c = c(1 - c^2)$ eşitliğini sağlayan bir $c$ limitine, yani $c = 0$'a azalır ve $0$, $U = (-1, 1)$ ile çeker. @sec:orb-cobweb kısmındaki gibi $1/(x - x^3)^2 = 1/x^2 + 2 + O(x^2)$ olur, dolayısıyla $x_n \sim 1/\sqrt{2n}$. $x + x^3$ için $|f(x)| = |x| (1 + x^2) > |x|$ olur. $(-r, r)$ içinde kalan bir yörünge modülce artarak $0$'dan başka bir sabit noktaya giderdi ve böyle bir nokta yoktur, dolayısıyla $0$ iter.
2. $f(x) = -x + x^3$ için ikinci yineleme $f^2(x) = x - 2x^3 + O(x^5)$ olur ve madde 1'deki akıl yürütme $0$'ın $f^2$ için, dolayısıyla $f$ için çektiğini gösterir. Doğrudan, $|f(x)| = |x| (1 - x^2) < |x|$. $-x - x^3$ için $f^2(x) = x + 2x^3 + O(x^5)$ ve $|f(x)| > |x|$ olur, dolayısıyla $0$ iter.
3. $p$, $|f'(p)| > 1$ olan çeken bir nokta olsun. $f$ yerine, aynı $U$ kümesine ve $p$ noktasında $f'(p)^2$ türevine sahip $f^2$ alınırsa $f'(p) > 1$ varsayabiliriz. $U$ yerine $p$'yi içeren $I$ bileşenini de alabiliriz, çünkü $f(I)$ bağlantılıdır, $p$'yi içerir ve $U$ içinde yer alır. $p < x \le p + r$ için $f(x) > x$ olacak ve $p + r \in I$ olacak biçimde bir $r > 0$ vardır. $z > p$ olan her $z \in I$ için $f(z) > z$ ise $p + r$ noktasının yörüngesi artar ve $p$'ye yakınsamaz. Aksi hâlde $f(z) \le z$ olan bir $z \in I$, $z > p + r$ vardır ve $f(x) - x$ fonksiyonunun $(p + r, z]$ içinde bir sıfırı $q$ vardır. $q \in I$ sabit noktası $p$'ye yakınsamaz. İki durum da imkânsızdır. $p$ iten bir nokta ve $|f'(p)| < 1$ ise @thm:orb-attracting gereğince $p$'ye yakın bütün noktaların yörüngeleri $p$ yakınında kalır ve bu tanımla çelişir.
:::

::: solution exr:orb-conjugacy-keeps
1. $f^{n_k}(x) \to q$ ise $g^{n_k}(h(x)) = h(f^{n_k}(x)) \to h(q)$ olur. Dolayısıyla $h(\omega(x)) \subseteq \omega(h(x))$. $h^{-1}$, $g$'den $f$'ye bir eşleniklik olduğundan aynı akıl yürütme $h^{-1}(\omega(h(x))) \subseteq \omega(x)$ verir.
2. $U$, @def:orb-attracting-point içindeki gibi $p$'nin bir komşuluğu ve $V = h(U)$, $h(p)$'nin bir komşuluğu olsun. O zaman $g(V) = h(f(U)) \subseteq V$ olur ve $x \in U$ için $g^n(h(x)) = h(f^n(x)) \to h(p)$. İten bir $p$ için $y = h(x) \in V$ ve $y \ne h(p)$ olsun. O zaman $x \in U$, $x \ne p$ olur, dolayısıyla bir $n$ için $f^n(x) \notin U$ ve $h$ birebir olduğundan $g^n(y) = h(f^n(x)) \notin h(U) = V$ olur. Karşıtlar $h^{-1}$'den çıkar.
3. Madde 1'deki içerme ispatı yalnızca $h$'nin sürekliliğini kullanır. $X$ kompakt ve $g^{n_k}(h(x)) \to r$ olsun. $f^{n_k}(x)$ dizisinin bir alt dizisi, $\omega(x)$ içindeki bir $q$ noktasına yakınsar ve süreklilikten $h(q) = r$ olur.
:::

::: solution exr:orb-subgroup-rotation
1. $a > 0$ olsun. $a \notin G$ ise $G \cap (a, 2a)$ içinde $g_1 > g_2$ vardır ve $g_1 - g_2 \in G \cap (0, a)$ olur; bu imkânsızdır. Dolayısıyla $a \in G$. $g \in G$ için $G$'nin $g - \lfloor g/a \rfloor a$ elemanı $[0, a)$ içinde yer alır, dolayısıyla $0$'dır ve $G = a\mathbb{Z}$ olur. $a = 0$ ise her $\varepsilon > 0$ için $0 < g < \varepsilon$ olan bir $g \in G$ vardır ve $g$'nin katları uzunluğu $\varepsilon$ olan her aralıkla kesişir.
2. $\mathbb{Z} + \alpha\mathbb{Z} = a\mathbb{Z}$ ise $j$ ve $k$ tam sayıları için $1 = ka$ ve $\alpha = ja$ olur ve $\alpha = j/k$ rasyoneldir.
3. Madde 1 ve 2 gereğince her $\varepsilon > 0$ için $|n\alpha + m| < \varepsilon$ olan $n \ne 0$ ve $m$ tam sayıları vardır. Gerekirse $n$ yerine $-n$ alınırsa $k = |n| \ge 1$ olur ve $R_\alpha^k$ her noktayı $\varepsilon$'dan az ve $0$'dan farklı bir miktarda taşır. @thm:orb-irrational-rotation ispatının sonu, $0$'ın ileri yörüngesinin uzunluğu $\varepsilon$ olan her yayla kesiştiğini gösterir. $x$'in ileri yörüngesi, $0$'ın yörüngesinin $x$ kadar taşınmış hâlidir, dolayısıyla o da yoğundur.
:::

::: solution exr:orb-chebyshev
1. $C(\cos \theta) = 2\cos^2 \theta - 1 = \cos 2\theta$. $x \le \frac12$ için $k(T(x)) = \cos 2\pi x$. $x \ge \frac12$ için $k(T(x)) = \cos(2\pi - 2\pi x) = \cos 2\pi x$. Ayrıca $C(k(x)) = \cos 2\pi x$. $k$ dönüşümü $1$'den $-1$'e azalır, dolayısıyla $[0, 1]$ aralığından $[-1, 1]$ aralığı üzerine bir homeomorfizmadır.
2. $a(x) = (1 - x)/2$ işe yarar: $L(a(x)) = 4 \cdot \frac{1 - x}{2} \cdot \frac{1 + x}{2} = 1 - x^2$ ve $a(C(x)) = (2 - 2x^2)/2 = 1 - x^2$. O zaman $a \circ k$, $T$'den $L$'ye bir eşleniklik olur ve $a(k(x)) = \frac12 (1 - \cos \pi x) = \sin^2(\pi x/2) = h(x)$.
3. $C^3(\cos \theta) = \cos 8\theta$ ve bu, $8\theta = \pm \theta + 2\pi j$ olduğunda $\cos \theta$'ya eşittir. Dolayısıyla periyodu $3$ olan noktalar $j = 0, \ldots, 3$ için $\cos(2\pi j/7)$ ve $j = 0, \ldots, 4$ için $\cos(2\pi j/9)$ noktalarıdır; $j = 0$ bir kez sayılırsa toplam sekiz nokta eder. Sabit noktalar $1$ ve $\cos(2\pi/3) = -\frac12$'dir. İki $3$-çevrim $\{ \cos \frac{2\pi}{7}, \cos \frac{4\pi}{7}, \cos \frac{6\pi}{7} \}$ ve $\{ \cos \frac{2\pi}{9}, \cos \frac{4\pi}{9}, \cos \frac{8\pi}{9} \}$ kümeleridir.
:::

::: solution exr:orb-newton-doubling
1. $\cot(\pi\theta)$ fonksiyonu $(0, 1)$ üzerinde $+\infty$'dan $-\infty$'a azalır, dolayısıyla $h$, $\mathbb{R}$ üzerine bir homeomorfizmadır. İki kat açı formülü $\cot 2\phi = (\cot^2 \phi - 1)/(2\cot \phi)$, $N(\cot \phi) = \cot 2\phi$ verir ve $\cot$ fonksiyonunun periyodu $\pi$'dir.
2. $\theta = 0$ noktasını $\infty$'a gönderin. O zaman $h$, çemberden $\mathbb{R} \cup \{ \infty \}$ üzerine bir homeomorfizmadır ve bu da bir çemberdir. $N \circ h = h \circ D$ eşitliği, $h(\frac12) = 0$ olduğundan iki tarafın da $\infty$ olduğu $\theta = \frac12$ noktasında ve iki tarafın da $\infty$ olduğu $\theta = 0$ noktasında sağlanır.
3. @prop:orb-doubling-periodic ve @sec:orb-circle kısmı gereğince $D$'nin periyodik noktaları yoğundur ve $D$'nin yoğun bir yörüngesi vardır. Bir homeomorfizma iki özelliği de korur. $D$'nin $\{ \frac13, \frac23 \}$ $2$-çevrimi, $N$'nin $\{ 1/\sqrt3, -1/\sqrt3 \}$ $2$-çevrimini verir; gerçekten de $N(1/\sqrt3) = \frac12 (1/\sqrt3 - \sqrt3) = -1/\sqrt3$.
4. Akıl yürütme iki adıma dayanır: kotanjant için iki kat açı formülü ve $h$'yi iki çember arasında bir homeomorfizma yapan sonsuzdaki nokta. Sizin akıl yürütmenizin ve Devaney'nin bu adımları hangi sırayla attığını karşılaştırın.
:::

::: solution exr:orb-poincare-torus
1. Poincaré simidi, integral eğrilerinin ona değmeden kestiği kapalı bir eğri boyunca keser; onun sözleriyle temassız bir çevrim. Eğrinin bir noktasının görüntüsü, yani integral eğrisinin eğriyi bir sonraki kez kestiği yer, onun *conséquent*'idir.
2. Kesit üzerinde dairesel sırada üç nokta alın. Bu noktaların integral eğrilerinin dönüşe kadar taradığı simit şeritleri kesişemez, çünkü iki çözüm birbirini kesmez. Dolayısıyla dönüşler aynı dairesel sırada gelir ve dönüş dönüşümü, derecesi $1$ olan bir çember homeomorfizmasıdır.
3. $R_\alpha$ için dönüş başına ortalama dönme, $1$ modülünde $\alpha$'dır. Poincaré, bu sayı rasyonel olduğunda kapalı integral eğrileri bulur, irrasyonel olduğunda hiç bulmaz. Bu, @thm:orb-irrational-rotation ile uyuşur: rasyonel $\alpha$ için dönüş dönüşümünün her yörüngesi periyodiktir, irrasyonel $\alpha$ için hiçbiri değildir. Bölüm 6 bu sayıyı her çember homeomorfizması için tanımlar.
:::
