---
title: "Çözümler"
source: content/T3-analytic-number-theory/07-explicit-formula/solutions.md
source_hash: "8d9099a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:anxf-opening
1. Periyot $\frac{2\pi}{100} = 0.0628$'dir. Genlik $\frac{2}{|\rho|} = 0.0200$, çarpı $\sqrt x$'tir.
2. Bir periyot $e^{0.4445} = 1.56$ çarpanıdır ve $20.05 \cdot 1.56 = 31.3$'tür.
3. $x^{0.9}$ gibi: büyüklüğü $\frac{2 x^{0.9}}{|\rho|}$'dur.
:::

::: answer chk:anxf-perron
1. Sınır $\frac{2}{80 \pi \log 2} = 0.0115$'tir. Tablodaki gerçek fark $0.0052$'dir.
2. Burada $a_n = 1$'dir, dolayısıyla toplam $1, \dots, 6$ sayılarını ve $7$'nin yarısını sayar. Değeri $6\frac12$'dir.
3. $u = xv$ koyun. O zaman $\int_0^\infty w(\frac ux) \, u^{s - 1} \, du = x^s \, W(s)$'dir.
:::

::: answer chk:anxf-counting
1. $S(30)$, $3 - 3.5647 = -0.5647$'ye yakındır.
2. Pürüzsüz kısmın $\gamma_1$ ile $\gamma_2$ arasındaki büyümesi kadar azalır. $\gamma_2$'de sıfırın mertebesi kadar yukarı sıçrar.
3. Ana terim $\frac{10}{\pi} \log \frac{1009 \cdot 10}{2\pi e} = 20.3$'tür. Demek ki $O(\log 10090)$ hatasıyla, yaklaşık $20$ sıfır vardır.
:::

::: answer chk:anxf-local
1. Teorem gereğince $N(T + 1) - N(T)$, pürüzsüz kısmın büyümesi artı $S(T + 1) - S(T) + O(\frac1T)$'dir. Pürüzsüz kısmın türevi $\frac{1}{2\pi} \log \frac{T}{2\pi}$'dir, dolayısıyla her parça $O(\log T)$'dir.
2. $\sum_\rho \frac{1}{s - \rho}$ toplamı mutlak yakınsamaz, çünkü $\sum \frac{1}{|\rho|}$ ıraksar. İkinci kesir, terimleri $\frac{1}{|\rho|^2}$ kadar küçük yapar.
3. Kotanjantın $-4$'te bir kutbu vardır. Bu, aşikâr sıfırdır ve orada $\frac{\zeta'}{\zeta}$'nın kendisinin bir kutbu vardır.
:::

::: answer chk:anxf-explicit
1. $6$ sayısı bir asal kuvveti değildir, dolayısıyla sol taraf $\psi(6) = \log 60$'tır. $7$'de sıçramanın ortasıdır: $\log 60 + \frac12 \log 7$.
2. $T = 5000$ kullanan okur: burada $\frac xT = 0.02$, $0.5$ uzaklığından küçüktür. $T = 50$ için $2$'dir.
3. @prop:anxf-mellin-inversion önermesinin $|W(s)| \le \frac{C_w}{|s(s + 1)|}$ sınırında. Sıfırlar üzerinden toplamın ve doğrular üzerindeki integrallerin mutlak yakınsamasını bu sağlar.
:::

::: answer chk:anxf-error
1. $O\big( x \exp(-c' (\log x)^{2/3}) \big)$.
2. $\eta = 0.1$ ve $T = x^{0.1}$ ya da daha büyük herhangi bir $T \le x$ alın. Hata $O(x^{0.9} \log^2 x)$'tir.
3. O zaman $\eta$ yaklaşık $\frac{c}{\log x}$'tir ve $x^{-\eta} = e^{-c}$ bir sabittir. Sınır $O(x \log^2 x)$'tir ve bu, aşikâr sınırdan daha kötüdür.
:::

::: answer chk:anxf-characters
1. $2, 4, 8, 3, 9$ asal kuvvetlerini kaybederiz. Demek ki fark $-(3 \log 2 + 2 \log 3) = -\log 72 = -4.28$'dir.
2. $\sum_{|\gamma_\rho| \le 1} \frac1\rho$ toplamı ve hata teriminin bir parçası. İkisi de $-\frac{L'}{L}(0, \chi)$'den gelir. $\log x$'li bir terim yoktur, çünkü $a = 1$'dir.
3. Bu sıfırlardan biri $1$'e yakın bir $\beta_1$ istisnai sıfırı olabilir. Onun teriminin büyüklüğü $x^{\beta_1}$'dir ve bu $\sqrt x$'ten çok daha büyük olabilir.
:::

::: answer chk:anxf-riemann
1. @eq:anxf-difference-integral içindeki integral $\sigma > 0.6$ için yakınsar. Demek ki $\sigma > 0.6$ olan sıfır yoktur, simetri gereğince $\sigma < 0.4$ olan aşikâr olmayan sıfır da yoktur.
2. Adım 1'de: $(\frac12, 1)$ üzerinde bir sıfır gerçek bir tekillik olurdu ve Landau lemması orada dururdu. Adım 2'de: $\frac12$'deki bir sıfır, $c$ rezidüsüne bir katkı eklerdi.
3. İlginç bir şey söylemez. Ana terim $\frac{x}{\varphi(x)}$'tir ve hata terimi daha büyüktür. Sınıf en çok bir $n \le x$ sayısı içerir, dolayısıyla sol taraf en çok $\log x$'tir.
:::

::: answer chk:anxf-computing
1. $\zeta$'nın argümanı, $|\zeta|$'nın küçük olduğu yerde hızlı değişebilir. $|\zeta|$ ile orantılı bir adım $\frac wv$'yi, $1$ çevresindeki $\frac12$ yarıçaplı diskte tutar.
2. Sayım $N(100) = 29$ verir, dolayısıyla iki sıfır eksiktir. Bunlar doğru üzerinde, ızgaranın iki noktası arasında birbirine yakın bir çift ya da doğrunun dışında bir çift olabilir. Daha ince bir ızgara buna karar verir.
3. @eq:anxf-truncated içindeki hata teriminin açıkça verilmiş bir sabiti yoktur. Demek ki çıktının $\psi_0(x)$'e uzaklığı için ispatlanmış bir şey yoktur.
:::

## Alıştırmalar

::: solution exr:anxf-kernel-one
Doğru parçası üzerinde $s = b + it$ ve $ds = i \, dt$'dir. Demek ki değer şudur:
$$ \frac{1}{2\pi} \int_{-T}^T \frac{b - it}{b^2 + t^2} \, dt = \frac1\pi \arctan \frac Tb , $$
çünkü tek fonksiyon olan kısım götürülür. $T \to \infty$ için arktanjant $\frac\pi2$'ye, değer ise $\frac12$'ye yakınsar. $b = 1$ ve $T = 5$ için, tablodaki gibi, $\frac{1.3734}{\pi} = 0.4372$ elde ederiz.
:::

::: solution exr:anxf-residues
$0$'da $\frac{x^s}{s}$ fonksiyonunun rezidüsü $1$'dir ve $-\frac{\zeta'}{\zeta}$ holomorftur. Rezidü $-\frac{\zeta'}{\zeta}(0) = -\log 2\pi$'dir. $-2k$'de zeta fonksiyonunun basit bir sıfırı vardır, dolayısıyla $-\frac{\zeta'}{\zeta}$'nın rezidüsü $-1$'dir. Çarpımın rezidüsü $-\frac{x^{-2k}}{-2k} = \frac{x^{-2k}}{2k}$'dir.

$x = 2$ için ilk üçü $\frac18 + \frac1{64} + \frac1{384} = 0.143229$'dur. Hepsinin toplamı $-\frac12 \log \frac34 = 0.143841$'dir.
:::

::: solution exr:anxf-amplitudes
Genlik $\frac{2}{|\rho|} = \frac{2}{\sqrt{1/4 + \gamma_\rho^2}}$, periyot ise $\frac{2\pi}{\gamma_\rho}$'dur.

| sıfır | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| genlik | $0.0657$ | $0.0607$ | $0.0532$ | $0.0489$ | $0.0462$ | $0.0417$ | $0.0402$ |
| periyot | $0.2065$ | $0.1908$ | $0.1672$ | $0.1536$ | $0.1450$ | $0.1309$ | $0.1262$ |
:::

::: solution exr:anxf-unbounded
Bütün $T \ge 0$ için $N(T + 1) - N(T) \le C$ olduğunu varsayın. Bu eşitsizlikleri $T = 0, 1, \dots, n - 1$ için toplayın. O zaman her $n$ için $N(n) \le Cn$'dir. Ama @thm:anxf-riemann-von-mangoldt ve @prop:anxf-s-bound gereğince $\frac{N(n)}{n}$, $\frac{1}{2\pi} \log \frac{n}{2\pi e} + O\big( \frac{\log n}{n} \big)$'dir ve bu sonsuza ıraksar.
:::

::: solution exr:anxf-perron-mobius
Burada $F(s) = \frac{1}{\zeta(s)}$, $|a_n| \le 1$, $b < 3$ ve $x^b = ex$'tir. @eq:anxf-perron-clean formülünün üç parçasını kestiriyoruz.

- İlk toplam en çok $\zeta(b) \le 1 + \frac{1}{b - 1} = 1 + \log x$'tir. Bu parça $O\big( \frac{x \log x}{T} \big)$'dir.
- İkinci toplamda $x$'in her yanındaki en yakın tam sayı en çok $1$ verir. Her yandaki ötekilerin $x$'e uzaklıkları en az $1, 2, 3, \dots$'tür. Bunlar en çok $\frac xT \sum_{j \le x} \frac1j = O\big( \frac{x \log x}{T} \big)$ verir.
- Son parça en çok $\frac1T$'dir.

Ayrıca $|M(x) - A_0(x)| \le \frac12$'dir. Buradan şu çıkar:
$$ M(x) = \frac{1}{2\pi i} \int_{b - iT}^{b + iT} \frac{x^s}{s \, \zeta(s)} \, ds + O\Big( \frac{x \log x}{T} + 1 \Big) . $$
:::

::: solution exr:anxf-log-mean
$a_n = \frac{\Lambda(n)}{n}$ katsayılarının serisi, $\sigma > 0$ için mutlak yakınsayan $-\frac{\zeta'}{\zeta}(s + 1)$'dir. $b = 1$ ile @eq:anxf-perron-limit gereğince sol taraf $\frac{1}{2\pi i} \int -\frac{\zeta'}{\zeta}(s + 1) \frac{x^s}{s} \, ds$'dir. Rezidüler şunlardır.

- $0$ yakınında $-\frac{\zeta'}{\zeta}(s + 1) = \frac1s - \gamma + O(|s|)$ ve $\frac{x^s}{s} = \frac1s + \log x + O_x(|s|)$'dir. Çarpımın rezidüsü $\log x - \gamma$'dır.
- $s = \rho - 1$'de, $\rho$'nun her kopyası için $-\frac{x^{\rho - 1}}{\rho - 1}$'dir.
- $s = -2k - 1$'de $-\frac{x^{-2k - 1}}{-2k - 1} = \frac{x^{-2k - 1}}{2k + 1}$'dir.

İntegral @thm:anxf-explicit ispatındaki gibi sola kayar. $\pm T_1$ iyi yüksekliklerinde yatay kenarlar $O_x\big( \frac{\log^2 T_1}{T_1} \big)$ verir. $U$ çift sayı olmak üzere $\sigma = -U$'daki sol kenarın katkısı $U \to \infty$ için $0$'a yakınsar. $T < |\gamma_\rho| \le T_1$ olan $O(\log T)$ sıfır, büyüklüğü en çok $\frac1T$ olan terimler verir. $T \to \infty$ için bütün bu hatalar yok olur. Bir kontrol olarak, $x = 20.5$ için sol taraf $2.4749$'dur ve $10$ sıfır çifti $2.4942$ verir.
:::

::: solution exr:anxf-psi-integral
Sol taraf $\sum_{n \le x} \Lambda(n)(x - n)$'dir, çünkü her $n$, $t = n$'den $t = x$'e kadar sayılır.

*Çekirdek.* $\frac{1}{s(s + 1)} = \frac1s - \frac{1}{s + 1}$ olduğundan @lem:anxf-perron-kernel, $y > 0$ için şunu verir:
$$ \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} \frac{y^s}{s(s + 1)} \, ds = \delta(y) - \frac{\delta(y)}{y} = \max\Big( 0, 1 - \frac1y \Big) . $$
Bu integral mutlak yakınsar. $y = \frac xn$ koyun, $x \Lambda(n)$ ile çarpın ve $n$ üzerinden toplayın:
$$ \int_1^x \psi(t) \, dt = \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} -\frac{\zeta'}{\zeta}(s) \, \frac{x^{s + 1}}{s(s + 1)} \, ds . $$

*Rezidüler.* $1$'de $\frac{x^2}{2}$, $\rho$'da $-\frac{x^{\rho + 1}}{\rho(\rho + 1)}$, $0$'da ise $-x \log 2\pi$'dir. $-1$'de $\frac{1}{s(s + 1)}$ çarpanının rezidüsü $-1$'dir, dolayısıyla $\frac{\zeta'}{\zeta}(-1)$ elde ederiz. $-2k$'de $-\frac{x^{1 - 2k}}{(-2k)(1 - 2k)} = -\frac{x^{1 - 2k}}{2k(2k - 1)}$ elde ederiz.

*Öteki kenarlar.* İyi yüksekliklerdeki yatay kenarlar $O_x\big( \frac{\log^2 T_1}{T_1^2} \big)$ verir. $U \ge 3$ tek sayı olmak üzere $\sigma = -U$ üzerinde integrand $O\big( x^{1 - U} \frac{\log 2|s|}{|s|^2} \big)$'dir ve integrali $U \to \infty$ için $0$'a yakınsar. Sıfırlar üzerinden toplam mutlak yakınsar, çünkü $\sum |\rho|^{-2} < \infty$'dur.

Bir kontrol olarak $x = 20.5$ alın. Sol taraf $175.4695$'tir. $10$ sıfır çiftiyle sağ taraf $175.5991$'dir; burada $\frac{\zeta'}{\zeta}(-1) = 1.985054$'tür.
:::

::: solution exr:anxf-square-sum
1. @eq:anzf-b-sum ve @eq:anzf-b-value gereğince $2 \sum_\rho \operatorname{Re} \frac1\rho = -2B = 2 + \gamma - \log 4\pi$'dir. $\beta_\rho = \frac12$ ise $2 \operatorname{Re} \frac1\rho = \frac{2\beta_\rho}{|\rho|^2} = \frac{1}{|\rho|^2}$'dir.
2. $R = \sum_{|\gamma_\rho| > T} 2 \operatorname{Re} \frac1\rho$ olsun. Madde 1 ve varsayım gereğince $R = a - \sum_{|\gamma_\rho| \le T} \frac{1}{|\rho|^2}$'dir. $1 - \bar\rho$ sıfırının yüksekliği ve mertebesi $\rho$'nunkilerle aynıdır. Bu yüzden $2 \operatorname{Re} \frac1\rho$ yerine iki gerçek kısmın toplamını koyabiliriz:
$$ R = \sum_{|\gamma_\rho| > T} \Big( \frac{\beta_\rho}{\beta_\rho^2 + \gamma_\rho^2} + \frac{1 - \beta_\rho}{(1 - \beta_\rho)^2 + \gamma_\rho^2} \Big) \ge \sum_{|\gamma_\rho| > T} \frac{1}{1 + \gamma_\rho^2} . $$
$|\gamma_\rho| > T$ için son terim en az $\frac{1}{\gamma_\rho^2} \big( 1 + \frac{1}{T^2} \big)^{-1}$'dir.
3. $(1 + 10^{-6})(0.0461914 - 0.0442601) = 0.0019313$. Sınır, $1000$'e kadar olan bütün sıfırların doğru üzerinde olmasını gerektirir; bunu Kısım 7.9 kontrol eder.
:::

::: solution exr:anxf-mobius-error
$c$, @prop:anzr-bounds önermesinin sabiti, $2 \le T$, $\sigma_1 = 1 - \frac{c}{2 \log(T + 2)}$ ve $b = 1 + \frac{1}{\log x}$ olsun. $\sigma_1 \le \sigma \le b$ ve $|t| \le T$ olan dikdörtgeni alın. $|t| \ge 2$ için önerme gereğince içinde $\zeta(s)$'nin sıfırı yoktur, $|t| \le 2$ için ise @prop:anzf-no-low-zero gereğince yoktur. $s = 1$'de $\frac{1}{\zeta(s)}$ fonksiyonunun bir kutbu değil, bir sıfırı vardır. Demek ki $\frac{x^s}{s \, \zeta(s)}$ dikdörtgende holomorftur ve sağ kenar üzerindeki integral, öteki üç kenar üzerindeki integraldir.

- Yatay kenarlarda $\frac{1}{\zeta(s)} = O(\log T)$ ve $|x^s| \le ex$'tir. Bunlar $O\big( \frac{x \log T}{T} \big)$ verir.
- Sol kenarda $\frac{1}{\zeta(s)}$, $|t| \le 2$ için sınırlıdır, çünkü bu $s$'ler sıfır içermeyen kompakt bir kümededir. $|t| \ge 2$ için $O(\log|t|)$'dir. Bu kenar $O\big( x^{\sigma_1} \big( 1 + \int_2^T \frac{\log t}{t} \, dt \big) \big) = O(x^{\sigma_1} \log^2 T)$ verir.

@exr:anxf-perron-mobius ile şu çıkar:
$$ M(x) = O\Big( x^{\sigma_1} \log^2 T + \frac{x \log x + x \log T}{T} + 1 \Big) . $$
Şimdi $T = e^{\sqrt{\log x}}$ olsun. $x \ge 2$ için bu $2$'den büyüktür ve $\log(T + 2) \le 2 \log T = 2 \sqrt{\log x}$'tir. Demek ki $x^{\sigma_1} \le x \exp\big( -\frac c4 \sqrt{\log x} \big)$ ve $\frac xT = x \exp( -\sqrt{\log x} )$'tir. $\log x$ çarpanları üstel fonksiyonun içine girer ve iddiayı $\frac c4$'ün altındaki her sabit için elde ederiz.
:::

::: solution exr:anxf-jump
@eq:anxf-explicit gereğince $x > 1$ için $f(x) = x - \log 2\pi - \frac12 \log(1 - x^{-2}) - \psi_0(x)$'tir. İlk üç terim süreklidir. $g$, bunların $p^k$'deki değeri olsun. $\psi_0$ fonksiyonunun soldan limiti $\psi(p^k) - \log p$, sağdan limiti $\psi(p^k)$ ve $p^k$'deki değeri bu ikisinin ortalamasıdır. Demek ki $f$, $p^k$'de $g - \psi(p^k) + \log p$'den $g - \psi(p^k)$'ye düşer ve oradaki değeri bu iki sayının ortalamasıdır.

Her kısmi toplam, sürekli fonksiyonların sonlu bir toplamıdır. Yakınsama $p^k$ çevresindeki bir aralıkta düzgün olsaydı $f$ orada sürekli olurdu. Sürekli değildir.
:::

::: solution exr:anxf-landau-sum
$T_1 \in [T, T + 1]$ iyi bir yükseklik olsun. Bütün sıfırlar için $|\gamma_\rho| > 14$'tür, dolayısıyla rezidü teoremi gereğince $\frac{1}{2\pi i} \frac{\zeta'}{\zeta}(s) x^s$'nin dikdörtgenin çevresindeki integrali $\sum_{0 < \gamma_\rho \le T_1} x^\rho$'dur.

*Sağ kenar.* $\sigma = 2$ üzerinde $\frac{\zeta'}{\zeta}$'nın serisi düzgün yakınsar ve şunu elde ederiz:
$$ - \frac{1}{2\pi} \sum_{n = 1}^\infty \Lambda(n) \Big( \frac xn \Big)^2 \int_1^{T_1} \Big( \frac xn \Big)^{it} dt . $$
$n = x$ olan terim, varsa, $-\frac{T_1 - 1}{2\pi} \Lambda(x)$'tir. $n \neq x$ için integral en çok $\frac{2}{|\log(x/n)|}$'dir. Bu sayılar sabit tutulan $x$ için sınırlıdır, dolayısıyla öteki terimlerin toplamı $O_x(1)$'dir.

*Üst ve alt kenar.* İyi yükseklikte $\frac{\zeta'}{\zeta} = O(\log^2 T)$'dir, dolayısıyla üst kenar $O_x(\log^2 T)$ verir. Alt kenar $T$'ye bağlı değildir.

*Sol kenar.* $s = -1 + it$ üzerinde @eq:anxf-left formülünü kullanırız. Her terimin $x^{it}$ ile çarpımının $[1, T_1]$ üzerindeki integralini almamız gerekir.

- Kotanjant, bir sabit artı $O(e^{-\pi t})$'dir. $\log 2\pi$ ile birlikte bu $O_x(1)$ verir, çünkü $\int x^{it} dt$ sınırlıdır.
- $-\frac{\zeta'}{\zeta}(2 - it) = \sum \Lambda(n) n^{-2} n^{it}$'dir ve $\int (xn)^{it} dt$ en çok $\frac{2}{\log x}$'tir. Toplam $O_x(1)$'dir.
- @eq:anzf-digamma gereğince $\frac{\Gamma'}{\Gamma}(2 - it) = \log(2 - it) + O(\frac1t)$'dir. Kalan $O(\log T)$ verir. $\log(2 - it) \, x^{it}$'nin integralini kısmi integrasyonla alırız. Sınır terimleri $O_x(\log T)$'dir ve yeni integral en çok $\frac{1}{\log x} \int_1^{T_1} \frac{dt}{t}$'dir.

Demek ki sol kenar $O_x(\log T)$'dir. $T_1$'den $T$'ye geri dönmek, büyüklüğü en çok $x$ olan $O(\log T)$ terime mal olur ve $\frac{T_1 - T - 1}{2\pi} \Lambda(x) = O_x(1)$'dir. Bu, formülü ispatlar. $T = 1000$ ve $x = 5$ için toplamın gerçek kısmı $-252.1$'dir ve $-\frac{1000}{2\pi} \log 5 = -256.1$'dir. $x = 6$ için $4.8$'dir.
:::

::: solution exr:anxf-half-plane
1. $\psi(x) - x = O(x^\theta)$ ise @eq:anxf-difference-integral içindeki integral, her $\varepsilon > 0$ için $\sigma \ge \theta + \varepsilon$ üzerinde mutlak ve düzgün yakınsar. Demek ki değeri $\sigma > \theta$ için holomorftur. Sol tarafın, $\zeta(s)$'nin her sıfırında bir kutbu vardır. Bu yüzden $\sigma > \theta$ olan sıfır yoktur ve $\Theta \le \theta$'dır.
2. @prop:anxf-region-to-error önermesinin 1. maddesinde $T = x$ ve $\eta = 1 - \Theta$ alın. Hata $O\big( (x^\Theta + 1) \log^2 x \big)$'tir.
3. Madde 1 gereğince yalnızca $\theta \ge \Theta$ olanaklıdır, 2. madde gereğince ise her $\theta > \Theta$ olanaklıdır. $\frac12 \le \Theta \le 1$ olduğunu biliyoruz. Ama $\Theta < 1$ olduğunun hakem değerlendirmesinden geçmiş bir ispatı Aralık 2026 itibarıyla bilinmemektedir. Demek ki olanaklı olduğu ispatlanmış hiçbir $\theta < 1$ sayısı yoktur. (@sec:anzr-general, $\Theta \le \frac78$ olduğunu öne süren bir ön baskıyı anar. Bu cevap onu kullanmaz.)
:::

::: solution exr:anxf-region-from-error
$u \ge 2$ için $|E(u)| \le K u e^{-c\sqrt{\log u}}$ olmak üzere $\psi(u) = u + E(u)$ olsun. Aşağıdaki sabitler yalnızca $c$'ye ve $K$'ye bağlıdır. $\tau = |t| + 2$ olsun.

1. $n \le X$ olan terimler, @eq:ands-mertens-first gereğince en çok $\sum_{n \le X} \frac{\Lambda(n)}{n} = O(\log X)$ verir. Geri kalanı için kısmi toplama şunu verir:
$$ \sum_{n > X} \frac{\Lambda(n)}{n^s} = \frac{X^{1 - s}}{s - 1} - \frac{E(X)}{X^s} + s \int_X^\infty \frac{E(u)}{u^{s + 1}} \, du . $$
İlk terim en çok $\frac{1}{|t|}$, ikincisi en çok $K$'dir. Sonuncusunda $v = \log u$ koyun. En çok şudur:
$$ |s| \, K \int_{\log X}^\infty e^{-c \sqrt v} \, dv = \frac{2 |s| K}{c} \Big( \sqrt{\log X} + \frac1c \Big) e^{-c \sqrt{\log X}} . $$
$\sqrt{\log X} = \frac2c \log \tau$ ile üstel çarpan $\tau^{-2}$'dir ve $|s| \le \tau$'dur. Demek ki son terim $O\big( \frac{\log \tau}{\tau} \big) = O(1)$'dir. Hepsi birlikte $O(\log X) = O(\log^2 \tau) = O(\log^2|t|)$ elde ederiz.
2. $\rho = \beta_\rho + i\gamma_\rho$ bir sıfır ve $1 < \sigma \le 2$ olmak üzere $s = \sigma + i\gamma_\rho$ olsun. @eq:anxf-local-sum içinde gerçek kısımları alın. Her $\operatorname{Re} \frac{1}{s - \rho'}$ terimi pozitiftir ve $\rho$'nun terimi $\frac{1}{\sigma - \beta_\rho}$'dur. Buradan şu çıkar:
$$ \frac{1}{\sigma - \beta_\rho} \le \operatorname{Re} \frac{\zeta'}{\zeta}(s) + O(\log|\gamma_\rho|) \le C \log^2|\gamma_\rho| . $$
$\sigma \to 1$ olsun. O zaman $1 - \beta_\rho \ge \frac{1}{C \log^2|\gamma_\rho|}$'dur.
3. Bu hatayı veren bölgenin genişliği $\frac{c_0}{\log|\gamma_\rho|}$'dur. Geriye yalnızca, daha dar olan $\frac{c'}{\log^2|\gamma_\rho|}$'yu elde ederiz. Bu bölgeyi @prop:anxf-region-to-error önermesine koyarsak $\alpha = 2$, $\frac12$ üssünü değil $\frac13$ üssünü verir. Demek ki bu geri dönüş yolu bir şey kaybeder.
:::

::: solution exr:anxf-short-gaps
$m(T) = \frac{T}{2\pi} \log \frac{T}{2\pi e}$ olsun. @thm:anxf-riemann-von-mangoldt ve @prop:anxf-s-bound gereğince öyle bir $K$ vardır ki $T \ge 2$ için $|N(T) - m(T)| \le K \log T$'dir. $m'(T) = \frac{1}{2\pi} \log \frac{T}{2\pi}$ türevi artar ve $T \ge 40$ için en az $\frac{1}{4\pi} \log T$'dir, çünkü $40 > 4\pi^2$'dir. $C \ge 2$ olsun. O zaman $\log(T + C) \le \log T + \log C$'dir ve $T \ge 40$ için şu geçerlidir:
$$ N(T + C) - N(T) \ge \frac{C}{4\pi} \log T - K \log T - K \log(T + C) \ge \Big( \frac{C}{4\pi} - 2K \Big) \log T - K \log C . $$
$C \ge 41$'i, $\frac{C}{4\pi} - 2K \ge K \log C + 1$ olacak kadar büyük seçeriz. O zaman sağ taraf en az $1$'dir, çünkü $\log T > 1$'dir. Demek ki $(T, T + C]$ bir yükseklik içerir. $0 \le T < 40$ için $[T, T + C]$ aralığı $40.9187$ yüksekliğini içerir.
:::

::: solution exr:anxf-mean-square
$U = \log X$ ve $g(u) = (\psi(e^u) - e^u) e^{-u/2}$ olsun. $\frac1U \int_{\log 2}^U g(u)^2 \, du$ gerekir.

*Formül.* $\log 2 \le u \le U$ için, $T = X^2$ ile @eq:anxf-truncated, $g(u) = -s(u) + E(u)$ verir; burada
$$ s(u) = \sum_{|\gamma_\rho| \le X^2} \frac{e^{i\gamma_\rho u}}{\rho} , \qquad E(u) = O\Big( u e^{-u/2} + X^{-3/2} \log^2 X \Big) . $$
$E$'nin ilk kısmı sabitleri, son logaritmayı, $\langle x \rangle$'li terimi ve $\psi$ ile $\psi_0$ arasındaki farkı içerir. Demek ki $\int_{\log 2}^U |E(u)|^2 \, du = O(1)$'dir.

*Toplamın karesi.* $s(u)$ fonksiyonu gerçektir. Onu birbirinden farklı sıfırlar üzerinden, $m_\rho$ çarpanlarıyla bir toplam olarak yazarız ve $s \bar s$ çarpımını açarız. Eşit sıfırların çiftleri şunu verir:
$$ (U - \log 2) \sum_{|\gamma_\rho| \le X^2} \frac{m_\rho^2}{|\rho|^2} . $$
Bütün sıfırlar üzerinden seri yakınsar, çünkü @lem:anxf-unit-interval gereğince $m_\rho = O(\log|\gamma_\rho|)$'dur. Farklı iki sıfır için $\big| \int_{\log 2}^U e^{i(\gamma_\rho - \gamma_{\rho'})u} \, du \big| \le \min\big( U, \frac{2}{|\gamma_\rho - \gamma_{\rho'}|} \big)$'dir. Demek ki $U$'ya bölündükten sonra öteki çiftler en çok şunu verir:
$$ \sum_{\rho \neq \rho'} \frac{m_\rho m_{\rho'}}{|\rho \rho'|} \min\Big( 1, \frac{2}{U |\gamma_\rho - \gamma_{\rho'}|} \Big) . $$

*Bu, $0$'a yakınsar.* $U \ge 1$ için her terim en çok $U = 1$'deki değeridir. $U = 1$'deki serinin yakınsadığını gösteriyoruz. $\gamma_\rho$ yükseklikli $\rho$'yu sabit tutun. $n \le |\gamma_{\rho'}| < n + 1$ olan $O(\log n)$ sıfır vardır. $|\gamma_{\rho'} - \gamma_\rho| \le \frac12 |\gamma_\rho|$ olanların toplamı $O\big( \frac{\log|\gamma_\rho|}{|\gamma_\rho|} \sum_{j \le |\gamma_\rho|} \frac1j \big)$'dir. Daha küçük olanların ve ters işaretli olanların toplamı en çok bu büyüklüktedir, daha büyük olanların toplamı ise $O\big( \sum_{n > |\gamma_\rho|} \frac{\log n}{n^2} \big)$'dir. Demek ki $\rho'$ üzerinden toplam $O\big( \frac{\log^2|\gamma_\rho|}{|\gamma_\rho|} \big)$'dur ve $\sum_\rho \frac{\log^2|\gamma_\rho|}{|\gamma_\rho|^2}$ yakınsar.

Şimdi $\varepsilon > 0$ olsun. $U = 1$'deki serinin öyle sonlu sayıda terimi vardır ki toplamlarının serinin tamamından farkı $\varepsilon$'dan küçüktür. $U$'lu toplamda bu sonlu sayıdaki terimin her biri $U \to \infty$ için $0$'a yakınsar. Demek ki toplamın tamamı büyük $U$ için $2\varepsilon$'dan küçüktür.

*Son.* Demek ki $\frac1U \int |s|^2 \, du$, $\sum \frac{m_\rho^2}{|\rho|^2}$'ye yakınsar. Cauchy-Schwarz eşitsizliği gereğince $\frac2U \int |s E| \, du$ karma terimi $O\big( \frac{1}{\sqrt U} \big)$'dur. Bütün sıfırlar basitse limit, @exr:anxf-square-sum gereğince $0.0462$'dir. Yakınsama yavaştır: $X = 10^6$ için ortalama hâlâ $0.156$'dır, çünkü küçük $x$'ler integrale sınırlı bir miktar ekler.
:::

::: solution exr:anxf-von-mangoldt
Okuma için notlar. İngilizce bir anlatım [@edwards1974, Bölüm 3] içindedir.

1. Hadamard'ın 1893 tarihli makalesinden, $\xi(s)$'nin sıfırlar üzerinden çarpımını ve onunla birlikte $\sum |\rho|^{-2}$'nin yakınsaklığını alır. $T \le \gamma_\rho \le T + 1$ olan sıfırların sayısının $O(\log T)$ olduğunu ispatlar. Bu, aynı fikirle, bizim @lem:anxf-unit-interval lemmamızdır: $\sigma = 2$'de sıfırlar üzerinden toplamın gerçek kısmı.
2. Bir doğruyu sıfırları geçerek sola kaydırmaz. $\frac{\zeta'}{\zeta}(s)$ için sıfırlar üzerinden toplamı integrale koyar ve terim terim integral alır. $\frac{1}{s - \rho} + \frac1\rho = \frac{s}{\rho(s - \rho)}$ terimi, $s$ yerine $s - \rho$ ile @lem:anxf-perron-kernel lemmasındaki integral gereğince $\frac{x^\rho}{\rho}$ verir. Zor kısım, toplam ile $T \to \infty$ limitinin yer değiştirmesidir ve orada kısa aralıklardaki sıfırların sayısına gerek duyar. Bizim ispatımız aynı sayıya iyi yükseklikler için gerek duyar. Her $T$ için hemen bir hata terimi verir.
3. Aynı yol, bir $r \ge 0$, $r \neq 1$ parametresiyle $\sum_{n \le x} \Lambda(n) n^{-r}$ için bir formül verir. Terimler $\frac{x^{1 - r}}{1 - r}$, $-\frac{x^{\rho - r}}{\rho - r}$, $\frac{x^{-2k - r}}{2k + r}$ ve $-\frac{\zeta'}{\zeta}(r)$'dir. Şimdi $\int_0^\infty n^{-r} \, dr = \frac{1}{\log n}$'dir. Demek ki $r$ üzerinden integral, sol tarafı, bir $p^k$ asal kuvvetini $\frac1k$ ağırlığıyla sayan $\sum_{n \le x} \frac{\Lambda(n)}{\log n}$'ye dönüştürür. Sağdaki terimler Riemann'ın logaritmik integralleri olur. Asalların sayısı sonra Möbius ters çevirmesiyle elde edilir.
:::

::: solution exr:anxf-compute
`examples/T3/explicit/psi.go` içindeki `PsiFromZeros` fonksiyonu toplamı hesaplar, `zeros.go` içindeki `Heights` ise sıfırları bulur. İlk $300$ sıfırın yükseklikleri $541.8$'e kadardır. `examples` klasöründe şunu çalıştırın:

```sh
go test -count=1 -timeout 30m -v -run TestExerciseCompute ./T3/explicit -args -long
```

En büyük hata, $x = 823.1$'de, $4.945$'tir. Bu nokta $823$ asalının $0.1$ sağındadır ve $\frac12 \log 823 = 3.36$ zaten sıçramanın yarısıdır. Bütün asal kuvvetlerine en az $\frac12$ uzaklıkta en büyük hata, $x = 823.5$'te, $4.017$'dir. Orada $\frac xT = 1.52$'dir. Demek ki $\frac xT$ keskinliği $\frac12$'den büyüktür ve $300$ çiftle toplam, $823$'teki sıçramayı hâlâ bir eğim olarak görür. $\frac xT < 0.19$ olan $x \le 100$ için bu uzaklıkta en büyük hata $0.486$'dır.
:::

::: solution exr:anxf-lean
Dikdörtgen iki kapalı aralığın çarpımıdır, dolayısıyla kompakttır. İçindeki sıfırların kümesi, `riemannZetaZeros` ile kesişimdir. $N(T)$ sayısı bu sonlu kümenin bir kısmını, sonlu mertebelerle sayar.

```lean
import Mathlib

open Complex

theorem finite_zeros_in_rectangle (T : ℝ) :
    {s : ℂ | riemannZeta s = 0 ∧ 0 ≤ s.re ∧ s.re ≤ 1 ∧ |s.im| ≤ T}.Finite := by
  have hK : IsCompact (Set.Icc (0 : ℝ) 1 ×ℂ Set.Icc (-T) T) :=
    isCompact_Icc.reProdIm isCompact_Icc
  refine hK.inter_riemannZetaZeros_finite.subset ?_
  rintro s ⟨hs, h0, h1, ht⟩
  exact ⟨⟨⟨h0, h1⟩, abs_le.mp ht⟩, hs⟩
```
:::
