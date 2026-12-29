---
title: Sıfırlar
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/05-bsfn-zeros.md
source_hash: "de6d838a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılışta $J_n$'nin sıfırları davulun tonları ve bir yıldızın karanlık halkalarıydı. N4, $\nu \ge 0$ için $J_\nu$'nün, aralarındaki uzaklık $\pi$'ye giden sonsuz sayıda pozitif sıfırı olduğunu gösterdi. Şimdi bütün sıfırları, karmaşık olanları da, arıyoruz ve $k$ numaralı sıfırın nerede olduğunu söylüyoruz. Bu kısımda $\nu$ gerçektir ve $\nu > -1$'dir.

## Gerçek ve basit

@eq:bsfn-series gereğince $z^{-\nu} J_\nu(z) = 2^{-\nu} G_\nu(z^2)$'dir ve $G_\nu$, $G_\nu(0) = 1/\Gamma(\nu + 1) \ne 0$ olan bir tam fonksiyondur. Demek ki $J_\nu$'nün sıfırları, $G_\nu$'nün sıfırlarının karekökleridir.

::: theorem thm:bsfn-zeros ($J_\nu$'nün sıfırları) {lean="none: Mathlib has no theorem on the zeros of Complex.besselJ"}
$\nu > -1$ olsun. $z^{-\nu} J_\nu(z)$ tam fonksiyonunun bütün sıfırları gerçek ve basittir ve sonsuz sayıdadır. Bunlar $\pm j_{\nu,k}$ sayılarıdır; burada
$$ 0 < j_{\nu,1} < j_{\nu,2} < \cdots , \qquad j_{\nu,k} \to \infty . $$
:::

Plan şöyledir: $a$ bir sıfırsa $J_\nu(ar)$ fonksiyonu $0 < r < 1$ üzerinde, özdeğeri $a^2$ olan bir özfonksiyondur. Simetrik bir matristeki gibi, iki özfonksiyon için bir özdeşlik özdeğerlerin gerçek olduğunu gösterir.

::: proof
*Bir özdeşlik.* $a \in \mathbb{C}$ ve $r > 0$ için $u_a(r) = \big( \frac r2 \big)^\nu G_\nu(a^2 r^2)$ olsun. $a > 0$ için bu, $a^{-\nu} J_\nu(ar)$'dir. Bessel denkleminden ya da seriden
$$ (r u_a')' + \Big( a^2 r - \frac{\nu^2}{r} \Big) u_a = 0 . $$
$b \in \mathbb{C}$ de olsun. Bu denklemi $u_b$ ile çarpar ve $a$ ile $b$'nin yer değiştirdiği aynı denklemi çıkarırız:
$$ \big( r (u_a' u_b - u_a u_b') \big)' = (b^2 - a^2) \, r \, u_a u_b . $$
$r \to 0$ iken $c = 2^{-\nu} G_\nu(0)$ ile $u_a = c r^\nu + O(r^{\nu + 2})$ ve $u_a' = c \nu r^{\nu-1} + O(r^{\nu + 1})$'dir ve $c$, $a$'ya bağlı değildir. Demek ki $r(u_a' u_b - u_a u_b')$ içinde $r^{2\nu}$'lü terimler birbirini götürür ve geri kalan $O(r^{2\nu+2})$'dir. Bu 0'a gider, çünkü $\nu > -1$'dir. Aynı nedenle $r u_a u_b = O(r^{2\nu + 1})$ integrallenebilirdir. Demek ki
$$ (b^2 - a^2) \int_0^1 r \, u_a(r) \, u_b(r) \, dr = u_a'(1) \, u_b(1) - u_a(1) \, u_b'(1) . $$ {#eq:bsfn-lommel}

*$G_\nu$'nün sıfırları pozitiftir.* $G_\nu(a^2) = 0$ olsun. $G_\nu$'nün katsayıları gerçektir. $a^2$ gerçek değilse $b = \bar a$ koyun. O zaman $u_b = \overline{u_a}$ ve $u_a(1) = u_b(1) = 0$'dır. Demek ki @eq:bsfn-lommel, $\int_0^1 r |u_a|^2 dr = 0$ verir, ama $u_a$, 0'ın yakınında 0 değildir. Bu bir çelişkidir. $a^2 \le 0$ ise $G_\nu(a^2)$'nin serisinin bütün terimleri $\ge 0$'dır ve birincisi pozitiftir. Demek ki $G_\nu(a^2) > 0$'dır ve bu yine bir çelişkidir.

*Sıfırlar basittir.* $a > 0$ ve $u_a(1) = 0$ olsun. @eq:bsfn-lommel eşitliğini $b^2 - a^2$'ye böler ve $b \to a$ alırız. $u_b(1) = 2^{-\nu} G_\nu(b^2)$ olduğundan
$$ \int_0^1 r \, u_a(r)^2 \, dr = u_a'(1) \; 2^{-\nu} G_\nu'(a^2) . $$ {#eq:bsfn-simple}
Sol taraf pozitiftir, dolayısıyla $G_\nu'(a^2) \ne 0$'dır. $z \ne 0$ için $G_\nu(z^2)$'nin türevi $2z G_\nu'(z^2)$'dir, dolayısıyla $z^{-\nu} J_\nu$'nün sıfırları da basittir.

*Sonsuz sayıda sıfır vardır.* $\omega = k\pi$ olan $x$ noktalarında @eq:bsfn-leading içindeki kosinüs $(-1)^k$'dir. Demek ki $J_\nu$, yeterince büyük olan böyle iki komşu nokta arasında işaret değiştirir. 0 olmayan bir tam fonksiyonun sıfırlarının yığılma noktası yoktur, dolayısıyla onları numaralayabiliriz ve $j_{\nu,k} \to \infty$'dur.
:::

$\nu > -1$ koşulu gereklidir. $-2 < \nu < -1$ için sıfırlardan ikisi gerçek değildir ve @exr:bsfn-hurwitz bunun nedenini sorar.

::: proposition prop:bsfn-interlacing (İç içe geçme) {lean="none: Mathlib has no theorem on the zeros of Complex.besselJ"}
$\nu > -1$ ve $k \ge 1$ için
$$ j_{\nu,k} < j_{\nu+1,k} < j_{\nu,k+1} . $$
:::

::: proof
$\nu \ge 0$ için bu, @ex:frob-interlace örneğidir ve akıl yürütme $\nu > -1$ için de geçerlidir. @eq:bsfn-derivative gereğince
$$ (x^{-\nu} J_\nu)' = -x^{-\nu} J_{\nu+1} , \qquad (x^{\nu+1} J_{\nu+1})' = x^{\nu+1} J_\nu . $$ {#eq:bsfn-two-derivatives}
$J_\nu$'nün sıfırları basit olduğundan, birinci formül gereğince $J_\nu$ ve $J_{\nu+1}$'in ortak pozitif sıfırı yoktur. Rolle teoremi gereğince $J_\nu$'nün ardışık iki sıfırı arasında $J_{\nu+1}$'in bir sıfırı vardır. $x^{\nu+1} J_{\nu+1}(x)$ fonksiyonu, $x^{2\nu+2}$ çarpı sürekli bir fonksiyondur, dolayısıyla $\nu > -1$ için 0'da 0'dır. İkinci formül gereğince $J_\nu$'nün 0 ile $j_{\nu+1,1}$ arasında bir sıfırı ve $J_{\nu+1}$'in ardışık iki sıfırı arasında bir sıfırı vardır. Demek ki sıfırlar dönüşümlü olarak sıralanır ve ilki $j_{\nu,1}$'dir.
:::

## $k$ numaralı sıfır nerededir?

@eq:bsfn-leading içindeki baş terim $\omega = k\pi - \frac\pi2$ için, yani şunun için 0'dır:
$$ x = \beta_{\nu,k} = \Big( k + \frac\nu2 - \frac14 \Big) \pi . $$ {#eq:bsfn-beta-k}
Demek ki büyük $k$ için $\beta_{\nu,k}$'nin yakınında $J_\nu$'nün bir sıfırı vardır. Ama bu, $k$ numaralı sıfır mıdır? Asimptotik formül yalnızca büyük $x$'i görür ve ondan önce kaç sıfır olduğunu bilmez. Saymamız gerekir ve sayıyı bir deformasyonla elde ederiz: $\nu$'yü, bütün sıfırların bilindiği $\frac12$ değerine götürürüz. @fig:bsfn-zeros sıfırları $\nu$'nün fonksiyonları olarak gösteriyor.

::: figure fig:bsfn-zeros {fig=n23-bsfn-zeros width=0.85}
$-1 < \nu \le 5$ üzerinde $\nu$'nün fonksiyonları olarak ilk dört $j_{\nu,k}$ sıfırı. Hepsi artar. $\nu > 0$ için bu, @prop:bsfn-zero-derivative önermesidir, geri kalanı için bkz. [@watson1922, Kısım 15.6]. $\nu \to -1$ iken birincisi 0'a, ötekiler $j_{1,1}, j_{1,2}, j_{1,3}$'e gider. Noktalar, $\nu = -\frac12$'deki $(k - \frac12)\pi$ sıfırları ve $\nu = \frac12$'deki $k\pi$ sıfırlarıdır.
:::

::: theorem thm:bsfn-mcmahon (McMahon açılımı) {lean="none: Mathlib has no theorem on the zeros of Complex.besselJ"}
$\nu > -1$ ve $\beta = \beta_{\nu,k}$ olsun. $k \to \infty$ iken
$$ j_{\nu,k} = \beta - \frac{4\nu^2 - 1}{8\beta} + O(k^{-3}) , $$ {#eq:bsfn-mcmahon}
burada sabit yalnızca $\nu$'ye bağlıdır.
:::

Plan şöyledir: önce $J_\nu$ için $\nu$'ye göre düzgün bir kestirim buluruz. Bu, bir $k$'den başlayarak her $(\beta_{\nu,k} - \frac\pi2, \beta_{\nu,k} + \frac\pi2)$ aralığında tam olarak bir sıfır verir. Sonra böyle bir aralıktan önceki sıfırları Hurwitz teoremiyle sayarız. Sonunda sıfır için çözeriz.

::: proof
*Adım 1: düzgün bir kestirim.* $N \subset (-1, \infty)$, $\nu$'yü ve $\frac12$'yi içeren kompakt bir aralık olsun. Öyle bir $C$ sabiti vardır ki bütün $\mu \in N$ ve $x \ge 1$ için, $\omega = \omega_\mu(x)$ ile,
$$ \Big| \sqrt{\tfrac{\pi x}{2}} \, J_\mu(x) - \cos \omega \Big| \le \frac Cx , \qquad \Big| \sqrt{\tfrac{\pi x}{2}} \, J_\mu'(x) + \sin \omega \Big| \le \frac Cx . $$ {#eq:bsfn-uniform}
Birincisi için, bütün $\mu \in N$'ler için $\ell \ge |\mu| - \frac12$ olan bir $\ell \ge 1$ alın ve @prop:bsfn-hankel-bound önermesini kullanın. $1 \le k \le \ell$ olan $a_k(\mu)$ sayıları $N$ üzerinde sınırlıdır. Aynısı $\mu + 1$ mertebeleri için de geçerlidir. Şimdi @eq:bsfn-two-derivatives gereğince $J_\mu' = \frac\mu x J_\mu - J_{\mu+1}$'dir ve $\omega_{\mu+1} = \omega_\mu - \frac\pi2$, dolayısıyla $\cos \omega_{\mu+1} = \sin \omega_\mu$'dür. Bu, ikincisini verir.

*Adım 2: her aralıkta bir sıfır.* $I_k(\mu) = (\beta_{\mu,k} - \frac\pi2, \beta_{\mu,k} + \frac\pi2)$ olsun. $x \in I_k(\mu)$ için $\omega$ sayısı $(k - 1)\pi$'den $k\pi$'ye gider. $K$'yi, bütün $k \ge K$ ve $\mu \in N$ için $I_k(\mu)$ üzerinde $x \ge 1$ ve $\frac Cx < \frac12$ olacak biçimde seçin. İki uçta, zıt işaretlerle $\cos \omega = \pm 1$'dir, dolayısıyla $J_\mu$ orada 0 değildir ve $I_k(\mu)$ içinde bir sıfırı vardır. Her sıfırda $|\cos \omega| < \frac12$, dolayısıyla $|\sin \omega| > \frac12$'dir ve @eq:bsfn-uniform gereğince $J_\mu'$'nün işareti $-\sin \omega$'nın işaretidir. Bu işaret bütün aralıkta aynıdır. Ama ardışık iki sıfırda türevlerin işaretleri zıttır. Demek ki $I_k(\mu)$ içinde tam olarak bir sıfır vardır.

*Adım 3: sıfırın numarası.* $k \ge K$ ve $\rho_\mu = \beta_{\mu,k} + \frac\pi2$ olsun ve $n(\mu)$, $J_\mu$'nün $(0, \rho_\mu)$ içindeki sıfırlarının sayısı olsun. Bu, $w \mapsto G_\mu(\rho_\mu^2 w)$ fonksiyonunun birim disk içindeki sıfırlarının sayısıdır. $J_\mu(\rho_\mu) \ne 0$ olduğundan ve $G_\mu$'nün bütün sıfırları pozitif olduğundan bu fonksiyonun birim çember üzerinde sıfırı yoktur. $N$ içinde $\mu_i \to \mu$ ise bu fonksiyonlar $\mathbb{C}$ üzerinde yerel düzgün yakınsar ve @thm:argp-hurwitz gereğince büyük $i$ için $n(\mu_i) = n(\mu)$'dür. Demek ki $n$, $N$ aralığı üzerinde yerel sabittir, dolayısıyla sabittir. $\mu = \frac12$ için sıfırlar @eq:bsfn-half gereğince $\pi, 2\pi, \dots$'dir ve $\rho_{1/2} = (k + \frac12)\pi$'dir. Bu yüzden bütün $\mu \in N$ için $n(\mu) = k$'dir. $I_k(\nu)$ aralığında bir sıfır vardır ve bu, $\rho_\nu$'den önceki son sıfırdır. Demek ki bu $j_{\nu,k}$'dir.

*Adım 4: açılım.* $k \ge K$ ile $x = j_{\nu,k}$ ve $|\varepsilon| < \frac\pi2$ ile $x = \beta + \varepsilon$ olsun. O zaman $\omega = k\pi - \frac\pi2 + \varepsilon$'dur, dolayısıyla $\cos \omega = (-1)^k \sin \varepsilon$ ve $\sin \omega = -(-1)^k \cos \varepsilon$'dur. Adım 1 gereğince $\sin \varepsilon = O(\frac1x)$, dolayısıyla $\varepsilon = O(\frac1x)$'tir. Bunu $\ell = 3$ ile @eq:bsfn-j-expansion içine koyarız. Orada $P_3 = 1 + O(x^{-2})$ ve $Q_3 = \frac{a_1(\nu)}{x}$'tir, dolayısıyla
$$ 0 = P_3 \sin \varepsilon + Q_3 \cos \varepsilon + O(x^{-3}) , \qquad \tan \varepsilon = - \frac{a_1(\nu)}{x} + O(x^{-3}) . $$
Demek ki $\varepsilon = -\frac{a_1(\nu)}{x} + O(x^{-3})$'tür. Son olarak $\frac1x = \frac1\beta + O(\beta^{-3})$ ve $a_1(\nu) = \frac{4\nu^2 - 1}{8}$'dir.
:::

$P$ ve $Q$'nun daha çok terimiyle aynı hesap, istediğimiz kadar terimi, $\frac1\beta$'nın üssü tek sayı olan kuvvetleriyle verir. Bu seriye **McMahon açılımı** (McMahon expansion) denir [@mcmahon1894]. Sonraki terimi $-\frac{4 (4\nu^2 - 1)(28\nu^2 - 31)}{3 \, (8\beta)^3}$'tür [@olver2026, Kısım 10.21(vi)].

::: example ex:bsfn-mcmahon ($J_0$'ın sıfırları)
$\nu = 0$ için $\beta = (k - \frac14)\pi$'dir ve ilk iki terim $\beta + \frac{1}{8\beta}$'dır.

| $k$ | $j_{0,k}$ | $\beta + \frac{1}{8\beta}$ | hata |
|---|---|---|---|
| 1 | 2.4048256 | 2.4092461 | $4.4 \cdot 10^{-3}$ |
| 2 | 5.5200781 | 5.5205236 | $4.5 \cdot 10^{-4}$ |
| 3 | 8.6537279 | 8.6538484 | $1.2 \cdot 10^{-4}$ |
| 1000 | 3140.8072952251 | 3140.8072952251 | $2.6 \cdot 10^{-12}$ |

Hata, yaklaşım eksi sıfırdır. Bu, @sec:bsfn-opening kısmındaki soruyu cevaplar: $j_{0,1000}$ için sıfırların listesi gerekmez ve iki terim 14 doğru basamak verir.
:::

## Çarpım ve kuvvet toplamları

::: theorem thm:bsfn-product ($J_\nu$ için çarpım) {lean="none: rests on the factorization theorem of Hadamard, which is not in Mathlib"}
$\nu > -1$ olsun. Yarıklı düzlemdeki $z$ için
$$ J_\nu(z) = \frac{(z/2)^\nu}{\Gamma(\nu + 1)} \prod_{k=1}^{\infty} \Big( 1 - \frac{z^2}{j_{\nu,k}^2} \Big) . $$ {#eq:bsfn-product}
$\sum_k j_{\nu,k}^{-2}$ toplamı sonludur ve çarpım $\mathbb{C}$ üzerinde mutlak ve yerel düzgün yakınsar.
:::

::: proof
$G_\nu$'nün mertebesini buluruz. @eq:bsfn-gamma-bound gereğince serisinin terimleri, $y = \frac{|w|}{2}$ ile, en çok $C \, y^m/(m!)^2$'dir. Demek ki
$$ |G_\nu(w)| \le C \sum_{m=0}^{\infty} \frac{y^m}{(m!)^2} \le C \Big( \sum_{m=0}^{\infty} \frac{y^{m/2}}{m!} \Big)^2 = C e^{2\sqrt{y}} = C e^{\sqrt{2|w|}} . $$
Demek ki $G_\nu$'nün mertebesi en çok $\frac12$'dir. $G_\nu$'nün sıfırları, hepsi basit olan $j_{\nu,k}^2$ sayılarıdır ve $G_\nu(0) \ne 0$'dır. $p = 0$ ile @thm:ent-hadamard teoremini uygularız. Teorem $\sum j_{\nu,k}^{-2} < \infty$ olduğunu, üsteki polinomun sabit olduğunu ve çarpanların $E_0(\frac{w}{a}) = 1 - \frac wa$ olduğunu söyler. Sabit çarpan $G_\nu(0) = \frac{1}{\Gamma(\nu + 1)}$'dir. $w = z^2$ ile bu, teoremin iddiasıdır.
:::

$\nu = \frac12$ için bu, sinüs için Euler çarpımıdır. $z$ değişkeninde mertebe 1'dir ve bir $e^{cz}$ çarpanı olabilirdi. $z^2$ değişkeninde mertebe 1'den küçüktür ve bu, o çarpanı dışlar.

::: corollary cor:bsfn-rayleigh (Rayleigh toplamları) {lean="none: rests on the product of the section, which is not in Mathlib"}
$\nu > -1$ için
$$ \sum_{k=1}^{\infty} \frac{1}{j_{\nu,k}^2} = \frac{1}{4(\nu + 1)} , \qquad \sum_{k=1}^{\infty} \frac{1}{j_{\nu,k}^4} = \frac{1}{16 (\nu + 1)^2 (\nu + 2)} . $$ {#eq:bsfn-rayleigh}
:::

::: proof
$\lambda_k = j_{\nu,k}^{-2}$ olsun. $\prod (1 - \lambda_k w)$'nin kısmi çarpımları $\Gamma(\nu + 1) \, G_\nu(w)$'ye yerel düzgün yakınsar. Demek ki katsayıları bu fonksiyonun katsayılarına yakınsar (@thm:cif-weierstrass):
$$ \prod_{k=1}^{\infty} (1 - \lambda_k w) = 1 - e_1 w + e_2 w^2 - \cdots , \qquad e_1 = \sum_k \lambda_k , \quad e_2 = \sum_{i < k} \lambda_i \lambda_k . $$
$G_\nu$'nün serisinden $e_1 = \frac{1}{4(\nu + 1)}$ ve $e_2 = \frac{1}{32 (\nu + 1)(\nu + 2)}$ okuruz. Birincisi ilk toplamdır. Bütün terimler pozitif ve $e_1$ sonludur, dolayısıyla $e_1^2 = \sum_k \lambda_k^2 + 2 e_2$ ve
$$ \sum_k \lambda_k^2 = \frac{1}{16 (\nu + 1)^2} - \frac{1}{16 (\nu + 1)(\nu + 2)} = \frac{1}{16 (\nu + 1)^2 (\nu + 2)} . $$
:::

::: example ex:bsfn-rayleigh (Bilgisayarsız en düşük ton)
Toplamlar ilk sıfırı iki yandan sınırlar. $\nu = 0$ için $\frac14$ ve $\frac{1}{32}$'dirler. İkinci toplamın ilk terimi toplamdan küçüktür, dolayısıyla $j_{0,1}^4 > 32$'dir. Ayrıca $\sum \lambda_k^2 \le \lambda_1 \sum \lambda_k$'dir, dolayısıyla $\lambda_1 > \frac18$ ve $j_{0,1}^2 < 8$'dir. Birlikte
$$ 2.3784 < j_{0,1} < 2.8285 . $$
Alt sınır $2.4048$'e yakındır, çünkü ikinci toplamda ilk terim baskındır.
:::

## Sıfırlar mertebeyle nasıl hareket eder?

::: proposition prop:bsfn-zero-derivative (Mertebeye göre türev) {lean="none: Mathlib has no theorem on the zeros of Complex.besselJ"}
Her $k$ için $\nu \mapsto j_{\nu,k}$ fonksiyonu $(-1, \infty)$ üzerinde $C^1$ sınıfındandır. $\nu > 0$ ve $j = j_{\nu,k}$ için
$$ \frac{dj}{d\nu} = \frac{2\nu}{j \, J_\nu'(j)^2} \int_0^j J_\nu(x)^2 \, \frac{dx}{x} > 0 . $$ {#eq:bsfn-zero-derivative}
:::

::: proof
*Türevlenebilirlik.* $F(\nu, x) = J_\nu(x)$ fonksiyonu $(-1, \infty) \times (0, \infty)$ üzerinde $C^1$ sınıfındandır: serisi karmaşık $\nu$ ve $x$ için yerel düzgün yakınsar, dolayısıyla kısmi türevler terim terim alınabilir. $\nu_0$ ve $k$ sabit olsun. $(\nu_0, j_{\nu_0,k})$ basit sıfırında $F_x \ne 0$ olduğundan @thm:implicit-function-two-variables, $\nu_0$ yakınında $\varphi(\nu_0) = j_{\nu_0,k}$ ve $J_\nu(\varphi(\nu)) = 0$ olan, $C^1$ sınıfından bir $\varphi$ fonksiyonu verir ve noktanın yakınında başka sıfır yoktur. $\varphi(\nu)$'nün yine $k$ numaralı sıfır olduğunu göstermeliyiz. Sıfıra yakın $c < j_{\nu_0,k} < c'$ alın. $G_\nu$'ye ve yarıçapları $c^2$ ve $c'^2$ olan disklere uygulanan @thm:argp-hurwitz gereğince, $\nu_0$'a yakın $\nu$ için $(0, c)$ içinde $k - 1$ ve $(0, c')$ içinde $k$ sıfır vardır. Demek ki $\varphi(\nu) = j_{\nu,k}$'dir.

*Formül.* $\mu, \nu > 0$ olsun. @eq:bsfn-lommel için olduğu gibi, $J_\nu$ ve $J_\mu$'nün Bessel denklemleri şunu verir:
$$ \big( x (J_\nu' J_\mu - J_\nu J_\mu') \big)' = \frac{\nu^2 - \mu^2}{x} \, J_\nu J_\mu . $$
Parantezdeki ifade 0'da $O(x^{\nu + \mu})$'dür. $J_\nu(j) = 0$ olan $j$'ye kadar 0'dan integral alır ve $\mu - \nu$'ye böleriz:
$$ j \, J_\nu'(j) \, \frac{J_\mu(j) - J_\nu(j)}{\mu - \nu} = - (\nu + \mu) \int_0^j J_\nu(x) \, J_\mu(x) \, \frac{dx}{x} . $$
$\mu \to \nu$ olsun. $\mu \ge \frac\nu2$ için integrand @eq:bsfn-bound gereğince $(0, j)$ üzerinde en çok $C x^{3\nu/2 - 1}$'dir, dolayısıyla limit integralin içine girer (@thm:mct-dominated). Demek ki $j J_\nu'(j) \, F_\nu(\nu, j) = -2\nu \int_0^j J_\nu(x)^2 \frac{dx}{x}$'tir ve $F_x = J_\nu'(j)$ ile $\frac{dj}{d\nu} = -\frac{F_\nu}{F_x}$'tir.
:::

$\nu = 1$ ve $k = 1$ için formül $\frac{dj}{d\nu} = 1.347873$ verir. Demek ki $j_{1.1,1} \approx 3.831706 + 0.134787 = 3.966493$ bekleriz ve gerçek değer $3.965953$'tür. Davul için bu, çemberlerin sayısı aynıysa düğüm çapı daha çok olan bir modun tonunun daha yüksek olduğu anlamına gelir.

::: check chk:bsfn-zeros
1. $J_{-1/2}(x) = 0$ neden ancak ve ancak $x = (k - \frac12)\pi$ ise doğrudur ve $\nu = \pm \frac12$ için @eq:bsfn-mcmahon neden hatasızdır?
2. $\sum_k j_{1,k}^{-2}$'yi bulun ve onu kullanarak $j_{1,1} > 2.8$ olduğunu gösterin.
3. @thm:bsfn-mcmahon ispatının 3. adımında, bütün $\mu \in N$'ler için $J_\mu(\rho_\mu) \ne 0$ olduğunu nerede kullanırız?
:::
