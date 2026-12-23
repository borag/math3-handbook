---
title: "Açık formül"
source: content/T3-analytic-number-theory/07-explicit-formula/05-anxf-explicit.md
source_hash: "8185e05f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bütün parçalar elimizde. İntegrali alınacak fonksiyon şudur:
$$ G(s) = -\frac{\zeta'}{\zeta}(s) \, \frac{x^s}{s} . $$
Kutuplarını arıyoruz. $s = 1$'de $-\frac{\zeta'}{\zeta}$ fonksiyonunun rezidüsü $1$'dir, dolayısıyla $G$'nin rezidüsü $x$'tir. Mertebesi $m$ olan bir $\rho$ sıfırında $-\frac{\zeta'}{\zeta}$ fonksiyonunun rezidüsü $-m$'dir. Demek ki $G$'nin rezidüsü $-m \frac{x^\rho}{\rho}$'dur, yani $\rho$'nun $m$ kopyasının her biri için $-\frac{x^\rho}{\rho}$'dur. $s = 0$'da rezidü, @prop:anzf-zeta-prime-zero gereğince $-\frac{\zeta'}{\zeta}(0) = -\log 2\pi$'dir. $-2k$ aşikâr sıfırı $\frac{x^{-2k}}{2k}$ verir ve
$$ \sum_{k = 1}^\infty \frac{x^{-2k}}{2k} = -\tfrac12 \log\Big( 1 - \frac{1}{x^2} \Big) \qquad (x > 1) . $$
Bütün rezidülerin toplamı formüldür. @fig:anxf-rectangle içinde kontur, kutupları geçerek sola kayar.

::: figure fig:anxf-rectangle {fig=t3-anxf-rectangle width=0.72}
İspatın konturu. Perron integrali, $\sigma = b$'deki sağ kenar boyuncadır. Dikdörtgen $1$'deki kutbu, $0$ noktasını, ilk aşikâr sıfırları ve $T_1$ yüksekliğinin altındaki aşikâr olmayan sıfırları (noktalar) içerir. Sol kenarı sola kayar.
:::

::: theorem thm:anxf-explicit (Açık formül)
1. $x > 1$ için şu geçerlidir:
$$ \psi_0(x) = x - \lim_{T \to \infty} \sum_{|\gamma_\rho| \le T} \frac{x^\rho}{\rho} - \log 2\pi - \tfrac12 \log\Big( 1 - \frac{1}{x^2} \Big) . $$ {#eq:anxf-explicit}
2. $x \ge 2$ ve $T \ge 2$ için, mutlak bir sabitle, şu geçerlidir:
$$ \psi_0(x) = x - \sum_{|\gamma_\rho| \le T} \frac{x^\rho}{\rho} - \log 2\pi - \tfrac12 \log\Big( 1 - \frac{1}{x^2} \Big) + O\Big( \frac{x \log^2 (xT)}{T} + \log x \, \min\Big( 1, \frac{x}{T \langle x \rangle} \Big) \Big) . $$ {#eq:anxf-truncated}

Burada $\langle x \rangle$, $x$'in, $x$'ten farklı en yakın asal kuvvetine uzaklığıdır ve toplamlar her sıfırı mertebesiyle sayar.
:::

::: proof
Önce 2. maddeyi ispatlıyoruz. Plan, $T$'nin yakınında iyi bir $T_1$ yüksekliği almak, Perron formülünün integralini sola kaydırmak ve sonunda $T_1$'den $T$'ye geri dönmektir.

*Adım 1: Perron formülü.* $T_1 \in [T, T + 1]$ iyi bir yükseklik (@lem:anxf-good-heights) ve $b = 1 + \frac{1}{\log x}$ olsun. @ex:anxf-psi-perron gereğince $\psi_0(x)$, $G(s)$'nin $b - iT_1$'den $b + iT_1$'e integralinin $\frac{1}{2\pi i}$ katıdır, hata ise @eq:anxf-psi-perron içindekidir. $T_1$ ile bu hata, $T$ ile olandan daha büyük değildir.

*Adım 2: dikdörtgen.* $U$, tek sayı olan pozitif bir tam sayı olsun. $-U \le \sigma \le b$ ve $|t| \le T_1$ olan dikdörtgenin sınırında kutup yoktur. Rezidü teoremi gereğince integral, içerideki rezidülerin toplamı artı öteki üç kenar üzerindeki integrallerdir.

*Adım 3: sol kenar.* $\sigma = -U$ üzerinde @lem:anxf-good-heights lemmasının 2. maddesi $G(s) = O\big( x^{-U} \, \frac{\log(U + T_1)}{U} \big)$ verir. Kenarın uzunluğu $2T_1$'dir, dolayısıyla üzerindeki integral $U \to \infty$ için $0$'a yakınsar.

*Adım 4: yatay kenarlar.* $-1 \le \sigma \le b$ için $\frac{\zeta'}{\zeta} = O(\log^2 T)$ ve $|s| \ge T$'dir. Bu kısım şunu verir:
$$ O\Big( \frac{\log^2 T}{T} \int_{-\infty}^b x^\sigma \, d\sigma \Big) = O\Big( \frac{x \log^2 T}{T \log x} \Big) . $$
$\sigma \le -1$ için $\frac{\zeta'}{\zeta}(s) \cdot \frac1s = O\big( \frac{\log 2|s|}{|s|} \big) = O\big( \frac{\log 2T}{T} \big)$'dir ve $x^\sigma$'nın bu kısım üzerindeki integrali en çok $\frac{1}{x \log x}$'tir. İkisi de $O\big( \frac{x \log^2 (xT)}{T} \big)$'dir.

*Adım 5: $T_1$'den $T$'ye.* Şimdiye kadar toplam $|\gamma_\rho| \le T_1$ olanları dolaşır. @lem:anxf-unit-interval gereğince $T < |\gamma_\rho| \le T_1$ olan $O(\log T)$ sıfır vardır. Bunların her biri için $|\frac{x^\rho}{\rho}| \le \frac xT$'dir. $O\big( \frac{x \log T}{T} \big)$ karşılığında onları dışarıda bırakırız. Bu, 2. maddeyi ispatlar.

*Madde 1.* $x \ge 2$ için 2. maddede $T \to \infty$ alın. $1 < x < 2$ için aynı adımları $b = 2$ ile kullanın. Perron formülündeki hata, sabit tutulan bu $x$ için @eq:anxf-perron-limit gereğince $0$'a yakınsar. Öteki hatalar, $x$'e bağlı sabitlerle $O_x\big( \frac{\log^2 T}{T} \big)$'dir ve onlar da $0$'a yakınsar.
:::

@eq:anxf-explicit formülü, $\psi$ için **Riemann açık formülü**dür (Riemann's explicit formula). Sıfırlar üzerinden toplam yalnızca $|\gamma_\rho| \le T$ üzerinden bir limit olarak yakınsar, çünkü $\sum \frac{1}{|\rho|}$ ıraksar. $x \ge 2$ için son logaritma küçüktür. Ama $x \to 1$ için sonsuza ıraksar, oysa $\psi_0(x) = 0$'dır. Demek ki $1$'in yakınında sıfırlar üzerinden toplam, yakınsamasına karşın büyüktür.

Kullanımların çoğu için daha kısa bir biçim yeter. $2 \le T \le x$ ise $\log^2(xT) \le 4 \log^2 x$ ve $\log x = O\big( \frac{x \log^2 x}{T} \big)$'dir. Demek ki son üç terim ve $\psi$ ile $\psi_0$ arasındaki fark hataya girer:
$$ \psi(x) = x - \sum_{|\gamma_\rho| \le T} \frac{x^\rho}{\rho} + O\Big( \frac{x \log^2 x}{T} \Big) \qquad (2 \le T \le x) . $$ {#eq:anxf-short}

::: example ex:anxf-table (Sıfırlardan asallar)
Tablo $\psi_0(x)$'i @eq:anxf-explicit formülünün sağ tarafıyla karşılaştırır; buradaki toplamda $0$, $10$, $50$, $100$ ya da $300$ sıfır çifti vardır.

| $x$ | $\psi_0(x)$ | $0$ | $10$ | $50$ | $100$ | $300$ |
| --- | --- | --- | --- | --- | --- | --- |
| $20.5$ | $19.2657$ | $18.6633$ | $19.6556$ | $19.2796$ | $19.2207$ | $19.3076$ |
| $50.5$ | $49.4854$ | $48.6623$ | $49.4732$ | $49.6667$ | $49.5254$ | $49.4545$ |
| $97$ | $91.7580$ | $95.1622$ | $91.6581$ | $91.8562$ | $91.4911$ | $91.7902$ |
| $100.5$ | $94.0453$ | $98.6622$ | $95.7762$ | $94.9050$ | $95.0093$ | $93.7825$ |
| $1000.5$ | $996.6809$ | $998.6621$ | $997.7695$ | $994.7328$ | $994.3099$ | $996.7927$ |

$97$ sayısı bir asaldır ve formül orada sıçramanın ortasını, $\psi(97) - \frac12 \log 97$'yi verir. Hata düzenli biçimde azalmaz, çünkü yakınsama mutlak değildir. $100.5$'te $97$'dekinden daha büyüktür: $101$ asalı $0.5$ uzaklıktadır ve $\frac xT$, $300$ çift için ($T = 542$) $0.19$'dur.
:::

## Bir sıçramanın yakınında

Her kısmi toplam $x$'in sürekli bir fonksiyonudur, limitin ise sıçramaları vardır. Bu yüzden yakınsama bir asal kuvvetinin yakınında düzgün olamaz. @fig:anxf-gibbs içinde kısmi toplamlar $x = 23$ yakınında hedefi aşar. Bölge $\frac xT$ gibi daralır, ama aşma yok olmaz. $x_1 \ge 2$ olan ve asal kuvveti içermeyen bir $[x_1, x_2]$ aralığında yakınsama @eq:anxf-truncated gereğince düzgündür.

::: figure fig:anxf-gibbs {fig=t3-anxf-gibbs width=0.95}
@eq:anxf-explicit formülünün sağ tarafı, $23$ asalının yakınında, $30$ çiftle (noktalı), $100$ çiftle (kesikli) ve $300$ çiftle (düz). İnce siyah çizgi $\psi(x)$'tir. Bütün eğriler, sıçramanın bir noktayla işaretlenmiş ortasının yakınından geçer.
:::

## Pürüzsüz biçim

Pürüzsüz bir ağırlıkla yakınsaklık üzerine her soru ortadan kalkar.

::: theorem thm:anxf-smooth (Pürüzsüz açık formül)
$w$, $0 < A < B$ olmak üzere, desteği $[A, B]$'de olan $C^2$ sınıfından bir ağırlık, $W$ ise onun @eq:anxf-mellin ile verilen Mellin dönüşümü olsun.

1. $\sum_\rho W(\rho)$ toplamı mutlak yakınsar ve
$$ \sum_{n = 1}^\infty \Lambda(n) \, w(n) = W(1) - \sum_\rho W(\rho) - \frac{1}{2\pi i} \int_{-1 - i\infty}^{-1 + i\infty} \frac{\zeta'}{\zeta}(s) \, W(s) \, ds . $$ {#eq:anxf-smooth}
2. $A > 1$ ise son terim, işaretiyle birlikte, şudur:
$$ - \sum_{k = 1}^\infty W(-2k) = - \int_A^B \frac{w(u)}{u (u^2 - 1)} \, du . $$ {#eq:anxf-smooth-trivial}
:::

::: proof
@prop:anxf-mellin-inversion gereğince öyle bir $C_w$ sabiti vardır ki $-1 \le \sigma \le 2$ için $|W(s)| \le \frac{C_w}{|s(s + 1)|}$'dir. $0 < \sigma < 1$ için bu en çok $\frac{C_w}{|s|^2}$'dir. $\sum |\rho|^{-2} < \infty$ olduğundan (@thm:anzf-product) sıfırlar üzerinden toplam mutlak yakınsar.

*Madde 1.* $c = 2$ ile @eq:anxf-smooth-perron gereğince sol taraf, $\sigma = 2$ doğrusu üzerinde $\frac{1}{2\pi i} \int -\frac{\zeta'}{\zeta}(s) W(s) \, ds$'dir. Doğruyu, $\pm T_1$ iyi yüksekliklerindeki yatay doğru parçaları boyunca $\sigma = -1$'e kaydırırız. Bu doğru parçaları, $0$'a yakınsayan $O\big( \frac{\log^2 T_1}{T_1^2} \big)$ verir. Rezidüler $s = 1$'de $W(1)$ ve sıfırlarda $-W(\rho)$'dur. $s = 0$'da kutup yoktur, çünkü $W$ bir tam fonksiyondur. $\sigma = -1$ üzerinde @lem:anxf-good-heights gereğince $\frac{\zeta'}{\zeta}(s) = O(\log 2|s|)$'dir, dolayısıyla oradaki integral mutlak yakınsar.

*Madde 2.* Şimdi doğruyu, $U$ tek sayı olmak üzere, $\sigma = -U$'ya kadar kaydırın. $-\frac{\zeta'}{\zeta} W$'nin $-2k$'deki rezidüsü $-W(-2k)$'dir. @eq:anxf-mellin gereğince $C(-U)$ sabiti en çok $A^{-U} \int |w''(u)| \, u \, du$'dur. Demek ki $A > 1$ için $\sigma = -U$ üzerindeki integral $0$'a yakınsar. Son olarak $\sum_k W(-2k) = \int w(u) \sum_k u^{-2k - 1} \, du$'dur ve geometrik seri $\frac{1}{u (u^2 - 1)}$'dir.
:::

::: example ex:anxf-bump (Asal kuvvetlerinin pürüzsüz bir sayımı)
$w(u)$, $[50, 150]$ üzerinde $\big( \frac{4 (u - 50)(150 - u)}{100^2} \big)^3$ ve bunun dışında $0$ olsun. Bu ağırlık $C^2$ sınıfındandır, $u = 100$'de $1$'dir ve $W(1) = \int w = \frac{320}{7} = 45.7143$'tür. Aşikâr sıfırlar yalnızca $-0.0001$ verir.

| sıfır çiftleri | $0$ | $1$ | $2$ | $3$ | $10$ | $30$ |
| --- | --- | --- | --- | --- | --- | --- |
| @eq:anxf-smooth formülünün sağ tarafı | $45.7142$ | $46.2573$ | $46.1183$ | $46.0630$ | $46.1066$ | $46.1137$ |

$53$'ten $149$'a kadar olan asal kuvvetleri üzerinden bir toplam olan sol taraf $46.1143$'tür. Noktadan sonra bir basamak için üç çift, üç basamak için ise $30$ çift yeter. Ağırlık bunun bedelini ödemiştir: artık tek tek asalları göremeyiz.
:::

::: check chk:anxf-explicit
1. @eq:anxf-explicit formülünü $x = 6$'da ve $x = 7$'de yazın. Sol taraf nedir?
2. İki okur formülü $x = 100.5$'te, biri $T = 50$ ile, öteki $T = 5000$ ile kullanıyor. $101$'in $100.5$'ten büyük olduğunu hangisi görebilir?
3. @thm:anxf-smooth ispatı, $w$'nin iki türevinin olduğunu nerede kullanır?
:::
