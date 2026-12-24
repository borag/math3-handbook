---
title: Çözümler
source: content/P8-high-dimensional-probability/01-sub-gaussian/solutions.md
source_hash: "f70e00fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sgv-opening
1. $e^{-2 \cdot 50^2/1000} = e^{-5} \approx 6.7 \cdot 10^{-3}$. Kesin değer yaklaşık 8 kat daha küçüktür.
2. Yalnızca $\lambda = 0$ için. $\lambda \ne 0$ için $e^{\lambda x}|x|^{-4}$ fonksiyonu bir tarafta sonsuzda integrallenebilir değildir. Dolayısıyla böyle bir sınır geçerli değildir.
:::

::: answer chk:sgv-psi2
1. Burada $K = 1/\sqrt{5}$. Dolayısıyla $\lVert X \rVert_{\psi_2} \le \sqrt{3/5} \approx 0.77$ olur ve ispattaki $p \ge 2$ için olan sabit gereğince $\mathbb{E}[X^4] \le (K\sqrt{4})^4 = \frac{16}{25}$ elde edilir.
2. $|\lambda|K \le 1$ için $\lambda\,\mathbb{E}[X]$ terimi $\lambda$'dır ve sıfır olmaz. $\lambda > 0$ için bu terim birinci mertebedendir, $K^2\lambda^2$ ise ikinci mertebedendir.
:::

::: answer chk:sgv-examples
1. $X$ için denklem $\frac{1}{2} + \frac{1}{2}e^{1/s^2} = 2$'dir, bu yüzden norm $1/\sqrt{\log 3} \approx 0.954$ olur. $X - \frac{1}{2}$ değişkeni rastgele bir işaretin yarısıdır ve normu $\frac{1}{2\sqrt{\log 2}} \approx 0.601$'dir.
2. $X = 3 + 2g$ yazın. Norm en çok $3/\sqrt{\log 2} + 2\sqrt{8/3} \approx 6.87$'dir.
:::

::: answer chk:sgv-sums
1. Toplam, varyansı $n$ olan bir Gauss değişkenidir, bu yüzden normu $\sqrt{8n/3}$'tür. Sınır $\sqrt{\frac{16}{3} \cdot n \cdot \frac{8}{3}}$'tür. Sınır $\frac{4}{\sqrt{3}} \approx 2.3$ çarpanı kadar fazla büyüktür.
2. $X_1 = X_2 = \varepsilon_1$ için toplamın normunun karesi $4\lVert \varepsilon_1 \rVert_{\psi_2}^2$, karelerin toplamı ise $2\lVert \varepsilon_1 \rVert_{\psi_2}^2$'dir.
:::

::: answer chk:sgv-psi1
1. $X/\mu$ değişkeni beklenen değeri 1 olan üstel dağılıma sahiptir, bu yüzden $\lVert X \rVert_{\psi_1} = 2\mu$ olur. @lem:sgv-product gereğince $\lVert \sqrt{X} \rVert_{\psi_2} = \sqrt{2\mu}$.
2. $\lVert gg' \rVert_{\psi_1} \le \frac{8}{3}$, dolayısıyla $\mathbb{P}(|gg'| \ge t) \le 2e^{-3t/8}$.
:::

::: answer chk:sgv-bernstein
1. $V = 16n$ ve $M = 4$, dolayısıyla değişim $t = 2V/M = 8n$ noktasındadır. $t > 8n$ için $\frac{t}{2M} = \frac{t}{8}$ terimi daha küçük olanıdır.
2. Hoeffding eşitsizliği $e^{-2 \cdot 50^2/(4 \cdot 10^4)} = e^{-1/8} \approx 0.88$ verir. Bernstein için $\sigma^2 = 100$ ve $M = 1$'dir ve sınır $e^{-2500/(2 \cdot 116.7)} \approx 2.2 \cdot 10^{-5}$ olur.
:::

::: answer chk:sgv-bennett
1. $e^{-h(4)} = e^{4 - 5\log 5} \approx 0.017$. Önermenin alt sınırı $0.0029$'dur.
2. $d \ge 6 \cdot 100 \cdot \log 10^6 \approx 8290$.
:::

::: answer chk:sgv-maxima
1. Sınır $2\sqrt{2\log 500} \approx 7.05$'tir. Kovaryanslara gerek yoktur.
2. Sınır $N^{1/4}$'tür ve bu, $N = 10^4$ için 10'dur.
:::

::: answer chk:sgv-computing
1. Farkın mutlak yuvarlama hatası yaklaşık $10^{-16}$'dır. $10^{-10}$'a göre yalnızca yaklaşık 6 basamak doğrudur ve $10^{-16}$'nın altındaki bir kuyruk kaybolurdu.
2. @eq:sgv-three-points eşitliğinden, $q = \frac{1}{3}$ ve $a = 1$ ile, norm $1/\sqrt{\log\frac{5}{2}} \approx 1.045$'tir.
:::

## Alıştırmalar

::: solution exr:sgv-constant
$e^{a^2/s^2} \le 2$ eşitsizliği $s \ge |a|/\sqrt{\log 2}$ için geçerlidir, bu yüzden $\lVert X \rVert_{\psi_2} = |a|/\sqrt{\log 2} \approx 1.20\,|a|$ olur. Aynı şekilde $\lVert X \rVert_{\psi_1} = |a|/\log 2 \approx 1.44\,|a|$. Merkezlenmiş değişken 0'dır ve normu 0'dır.
:::

::: solution exr:sgv-sixes
Beklenen değer 100, varyans $600 \cdot \frac{1}{6} \cdot \frac{5}{6} = \frac{250}{3}$ ve $t = 40$'tır.

Chebyshev: $\frac{250}{3 \cdot 1600} \approx 0.052$. Yalnızca varyansı kullanır.

Hoeffding: $e^{-2 \cdot 1600/600} = e^{-16/3} \approx 4.8 \cdot 10^{-3}$. Bağımsızlığı ve $[0, 1]$ aralığını kullanır.

Bernstein: merkezlenmiş göstergeler için $|X_i| \le \frac{5}{6}$ olur. Sınır $\exp(-\frac{1600}{2(83.3 + 11.1)}) = e^{-8.47} \approx 2.1 \cdot 10^{-4}$'tür. Bağımsızlığı, değerler için olan sınırı ve varyansı kullanır.
:::

::: solution exr:sgv-which
$X$ alt Gauss'tur, dolayısıyla aynı zamanda alt üsteldir. $X^2$ alt üsteldir ve normu $\frac{8}{3}$'tür (@lem:sgv-product). Alt Gauss değildir, çünkü moment üreten fonksiyonu $\lambda \ge \frac{1}{2}$ için sonsuzdur, oysa (4) $X^2 - 1$ için sonlu bir moment üreten fonksiyon verirdi. $e^X$ değişkeni ikisi de değildir. Momentleri $\mathbb{E}[e^{pX}] = e^{p^2/2}$'dir, dolayısıyla $\lVert e^X \rVert_{L^p} = e^{p/2}$ olur ve bu, $p$'nin bir katıyla sınırlı değildir.
:::

::: solution exr:sgv-best-lambda
Parabol minimumunu $\lambda_0 = \frac{t}{2V}$ noktasında alır. $\lambda_0 \le \frac{1}{M}$, yani $t \le \frac{2V}{M}$ ise minimum $-\frac{t^2}{4V}$'dir. $\lambda_0 > \frac{1}{M}$ ise fonksiyon bütün aralıkta azalır ve minimum $\frac{V}{M^2} - \frac{t}{M}$'dir. Kesin üssün $-\frac{t}{2M}$'ye oranı $2 - \frac{2V}{Mt}$'dir. Bu oran 2'den küçüktür, dolayısıyla daha basit olan üs en çok 2 çarpanı kadar kaybettirir.
:::

::: solution exr:sgv-tails-moments
Tonelli teoremi gereğince $\mathbb{E}|X|^p = \int_0^\infty pt^{p-1}\,\mathbb{P}(|X| \ge t)\,dt$. Varsayım ve $t = K\sqrt{v}$ değişken değiştirmesi ile şunu buluruz:
$$ \mathbb{E}|X|^p \le 2\int_0^\infty pt^{p-1}e^{-t^2/K^2}\,dt = 2K^p\,\frac{p}{2}\int_0^\infty v^{p/2 - 1}e^{-v}\,dv = 2\,\Gamma\Big(\frac{p}{2} + 1\Big)K^p . $$
$x \ge 1$ için $\Gamma(x + 1) \le x^x$ eşitsizliğine ihtiyacımız var. $1 \le x \le 2$ ve $v > 0$ için $y \mapsto v^y$ fonksiyonunun dışbükeyliği $v^{x - 1} \le (2 - x) + (x - 1)v$ verir. $e^{-v}$ ile çarpın ve integral alın: $\Gamma(x) \le (2 - x) + (x - 1) = 1$. Dolayısıyla $\Gamma(x + 1) = x\,\Gamma(x) \le x \le x^x$. İddia bir $x \ge 1$ için geçerliyse $\Gamma(x + 2) = (x + 1)\Gamma(x + 1) \le (x + 1)x^x \le (x + 1)^{x + 1}$ olur, dolayısıyla iddia $x + 1$ için de geçerlidir.

$p \ge 2$ için $x = \frac{p}{2}$ olsun. O zaman $\mathbb{E}|X|^p \le 2(\frac{p}{2})^{p/2}K^p = 2^{1 - p/2}\,p^{p/2}K^p \le (K\sqrt{p})^p$. $1 \le p < 2$ için $\lVert X \rVert_{L^p} \le \lVert X \rVert_{L^2} \le K\sqrt{2} \le K\sqrt{2p}$ eşitsizliklerini kullanırız.
:::

::: solution exr:sgv-uniform
$z = s^{-2}$ ile üstel serinin terimleri negatif değildir, dolayısıyla $\mathbb{E}[e^{zX^2}] = \sum_{k \ge 0} \frac{z^k}{k!}\int_0^1 x^{2k}\,dx = \sum_{k \ge 0} \frac{z^k}{k!\,(2k + 1)}$. $k = 0$ terimi 1'dir ve toplam 2 olmalıdır. $k \le 6$ olan terimler şunlardır:
$$ \frac{z}{3} + \frac{z^2}{10} + \frac{z^3}{42} + \frac{z^4}{216} + \frac{z^5}{1320} + \frac{z^6}{9360} . $$
$z = 1.67$ için bu $0.9946$'dır ve tam toplam $0.9953$'ten küçüktür, çünkü sonraki terim $0.0005$'ten küçüktür ve ondan sonraki terimler her adımda 4'ten büyük bir çarpanla küçülür. $z = 1.68$ için altı terim $1.0046$ verir. Dolayısıyla $1.67 < z < 1.68$ ve $0.771 < z^{-1/2} < 0.774$ olur, bu da $\lVert X \rVert_{\psi_2} \approx 0.77$ verir. Program $0.7727$ verir. $|X| \le 1$ olan bütün değişkenler için sınır $1/\sqrt{\log 2} \approx 1.20$'dir ve rastgele bir işaret bu sınıra ulaşır.
:::

::: solution exr:sgv-psi1-proof
(3), (1)'i verir. Markov eşitsizliği $\mathbb{P}(|X| \ge t) \le e^{-t/K}\,\mathbb{E}\,e^{|X|/K} \le 2e^{-t/K}$ verir.

(1), (2)'yi verir. @exr:sgv-tails-moments alıştırmasındaki gibi, $\mathbb{E}|X|^p \le 2\int_0^\infty pt^{p-1}e^{-t/K}\,dt = 2\,\Gamma(p + 1)K^p \le 2(Kp)^p$. Dolayısıyla $\lVert X \rVert_{L^p} \le 2^{1/p}Kp \le 2Kp$.

(2), (3)'ü verir. $s = 2eK$ olsun. $k! \ge (k/e)^k$ ile $\mathbb{E}\,e^{|X|/s} \le 1 + \sum_{k \ge 1} (\frac{e}{k})^k(\frac{Kk}{s})^k = 1 + \sum_{k \ge 1} 2^{-k} = 2$ elde ederiz.

(1), (3)'ü verir. $s > K$ için, @thm:sgv-equivalence ispatındaki gibi, $\mathbb{E}\,e^{|X|/s} \le 1 + \frac{2}{s}\int_0^\infty e^{-u(1/K - 1/s)}\,du = 1 + \frac{2K}{s - K}$ olur ve bu, $s = 3K$ için 2'dir.

(4), @thm:sgv-equivalence ispatındaki gibi beklenen değerin 0 olduğunu verir, çünkü $e^{|X|/K} \le e^{X/K} + e^{-X/K}$ olur ve küçük $\lambda$ değerleri yeterlidir.

(4), (1)'i verir. $X$ ve $-X$ için $\lambda = \frac{1}{K}$ ile Chernoff sınırı $\mathbb{P}(|X| \ge t) \le 2e^{1 - t/K}$ verir. $t \ge \frac{5}{3}K$ ise $1 - \frac{t}{K} \le -\frac{2t}{5K}$ olur ve bu, $\frac{5}{2}K$ ile (1)'dir. $t < \frac{5}{3}K$ ise $2e^{-2t/(5K)} > 2e^{-2/3} > 1$ olur, dolayısıyla (1) hiçbir şey söylemez.
:::

::: solution exr:sgv-poisson-lower
$\lambda \ge 0$ için $\mathbb{E}[e^{-\lambda(X - \mu)}] = \exp(\mu(e^{-\lambda} - 1 + \lambda)) \le e^{\mu\lambda^2/2}$ olur, çünkü $e^{-\lambda} \le 1 - \lambda + \frac{\lambda^2}{2}$ eşitsizliği $\lambda \ge 0$ için geçerlidir. $\mu - X$ için $\lambda = \frac{t}{\mu}$ ile Chernoff sınırı $\mathbb{P}(\mu - X \ge t) \le e^{\mu\lambda^2/2 - \lambda t} = e^{-t^2/(2\mu)}$ verir. $\mu = 100$ ve $t = 40$ için sınır $e^{-8} \approx 3.4 \cdot 10^{-4}$'tür, yani kesin değerin yaklaşık 30 katıdır.
:::

::: solution exr:sgv-nonnegative
$x \ge 0$ için $e^{-x} \le 1 - x + \frac{x^2}{2}$ olur. Dolayısıyla $\lambda \ge 0$ için şu geçerlidir:
$$ \mathbb{E}[e^{-\lambda X_i}] \le 1 - \lambda\,\mathbb{E}[X_i] + \frac{\lambda^2}{2}\,\mathbb{E}[X_i^2] \le \exp\Big(-\lambda\,\mathbb{E}[X_i] + \frac{\lambda^2}{2}\,\mathbb{E}[X_i^2]\Big) . $$
Bağımsızlık ve $-\sum_i X_i$ için Chernoff sınırı gereğince olasılık en çok $e^{\lambda^2B/2 - \lambda t}$'dir. $\lambda = t/B$ seçimi $e^{-t^2/(2B)}$ verir.

Üst kuyruk için yalnızca iki moment varsayılır. $[1, \infty)$ üzerinde yoğunluğu $3x^{-4}$ olan bir değişkenin ikinci momenti sonludur ve $\mathbb{P}(X \ge t) = t^{-3}$ olur.
:::

::: solution exr:sgv-median-of-means
1. Bir bloğun ortalamasının beklenen değeri $\mu$, varyansı $\frac{\sigma^2}{m}$'dir. Chebyshev eşitsizliği gereğince bu ortalama bir $q \le \frac{1}{4}$ olasılığıyla kötüdür, yani $\mu$'ye uzaklığı $2\sigma/\sqrt{m}$'den büyüktür. $\hat\mu > \mu + 2\sigma/\sqrt{m}$ ise blok ortalamalarının en az yarısı $\mu + 2\sigma/\sqrt{m}$'den büyüktür ve bunların hepsi kötüdür. Aynısı öbür tarafta da geçerlidir. Dolayısıyla kötü blokların $Z$ sayısı en az $\frac{k}{2}$'dir. Bloklar bağımsızdır, dolayısıyla $Z$, $k$ bağımsız göstergenin toplamıdır ve beklenen değeri en çok $\frac{k}{4}$'tür. $t = \frac{k}{4}$ ile Hoeffding eşitsizliği (@thm:hoeffding) $\mathbb{P}(Z \ge \frac{k}{2}) \le e^{-2(k/4)^2/k} = e^{-k/8}$ verir.
2. Şimdi $e^{-k/8} \le \delta$ olur ve $m = \frac{n}{k}$, $2\sigma/\sqrt{m} = 2\sigma\sqrt{k/n}$ verir. Bu, bir Gauss ortalamasında olduğu gibi $\sigma\sqrt{\log(1/\delta)/n}$ mertebesindedir. Sıradan ortalama için Chebyshev eşitsizliği $\sigma/\sqrt{n\delta}$ hatasını verir. $\delta = 10^{-6}$ için çarpan birinci durumda $2\sqrt{111} \approx 21$, ikinci durumda 1000'dir.
:::

::: solution exr:sgv-gaussian-max
$L = \sqrt{2\log N}$, $Z_N = \max_{i \le N} g_i$ ve $0 < \eta < 1$ olsun. @prop:sgv-maximum gereğince $\mathbb{E}[Z_N] \le L$. Alt sınır için $u = (1 - \eta)L$ olsun. $g$'nin yoğunluğu $[u, u + 1]$ üzerinde azalır, dolayısıyla $\mathbb{P}(g \ge u) \ge \frac{1}{\sqrt{2\pi}}e^{-(u + 1)^2/2}$. $N = e^{L^2/2}$ olduğundan şunu buluruz:
$$ N\,\mathbb{P}(g \ge u) \ge \frac{1}{\sqrt{2\pi}}\exp\Big(\frac{L^2}{2}\big(1 - (1 - \eta)^2\big) - (1 - \eta)L - \frac{1}{2}\Big) \to \infty . $$
Bağımsızlık gereğince $\mathbb{P}(Z_N < u) = (1 - \mathbb{P}(g \ge u))^N \le e^{-N\,\mathbb{P}(g \ge u)} \to 0$. $Z_N < u$ olayı üzerinde $Z_N \ge g_1 \ge -|g_1|$ eşitsizliğini kullanırız. Dolayısıyla şu geçerlidir:
$$ \mathbb{E}[Z_N] \ge u\,\mathbb{P}(Z_N \ge u) - \mathbb{E}|g_1| . $$
$L$'ye bölün. $\mathbb{E}[Z_N]/L$'nin alt limiti en az $1 - \eta$'dır ve bu her $\eta$ için geçerlidir.
:::

::: solution exr:sgv-khinchin-l1
1. $S^4$'ü açın. $\varepsilon_i\varepsilon_j\varepsilon_k\varepsilon_l$'nin beklenen değeri, indisler ikişer ikişer eşit olmadıkça 0'dır. $a_i^4$ terimlerinde dördü de eşittir ve iki farklı çift oluşturmanın üç yolu vardır. Dolayısıyla $\mathbb{E}[S^4] = \sum_i a_i^4 + 3\sum_{i \ne j} a_i^2a_j^2 = 3|a|^4 - 2\sum_i a_i^4 \le 3|a|^4$. $\frac{3}{2}$ ve 3 üsleriyle Hölder eşitsizliği, $S^2 = |S|^{2/3}\,|S|^{4/3}$ için $|a|^2 \le (\mathbb{E}|S|)^{2/3}(\mathbb{E}[S^4])^{1/3} \le (\mathbb{E}|S|)^{2/3}\,3^{1/3}|a|^{4/3}$ verir. Dolayısıyla $\mathbb{E}|S| \ge |a|/\sqrt{3}$.
2. $n = 1$ ve $a_1 = 1$ olsun. $X$, $\pm\delta^{-1/2}$ değerlerinin her birini $\frac{\delta}{2}$ olasılıkla, diğer durumda 0 değerini alsın. O zaman $\mathbb{E}[X^2] = 1$ ve $\mathbb{E}|X| = \sqrt{\delta}$ olur. @eq:sgv-three-points eşitliğinden norm $K_\delta = \big(\delta\log(1 + \frac{1}{\delta})\big)^{-1/2}$'dir ve bu, $\delta \to 0$ iken sonsuza ıraksar. Dolayısıyla $c(K_\delta) \le \sqrt{\delta} \to 0$. $c$ fonksiyonu azalır, çünkü daha büyük bir $K$ daha büyük bir değişken sınıfına izin verir, dolayısıyla $c(K) \to 0$.
:::

::: solution exr:sgv-boosting
1. $S$ doğru cevapların sayısı olsun. $S \le \frac{N}{2}$ ise, yani $S$ beklenen değerinin en az $\delta N$ kadar altındaysa çoğunluk yanlıştır. Hoeffding eşitsizliği $e^{-2(\delta N)^2/N} = e^{-2\delta^2N}$ verir. Bu, $N \ge \frac{1}{2\delta^2}\log\frac{1}{\eta}$ için en çok $\eta$'dır. $\delta = 0.1$ ve $\eta = 10^{-6}$ için bu $N = 691$'dir. O zaman kesin hata $5.4 \cdot 10^{-8}$'dir.
2. $N = 2m + 1$ olsun ve bir cevap $x$ olasılıkla doğruysa çoğunluğun doğru olma olasılığı $f(x)$ olsun. O zaman $f(x) = \sum_{k > m} \binom{N}{k}x^k(1 - x)^{N - k}$. Türevde biri dışında bütün terimler ikişer ikişer sadeleşir ve $f'(x) = N\binom{2m}{m}\big(x(1 - x)\big)^m \le N\binom{2m}{m}4^{-m}$ olur. $w_m = \binom{2m}{m}4^{-m} = \prod_{k=1}^m \frac{2k - 1}{2k}$ olsun. O zaman şu geçerlidir:
$$ (2m + 1)\,w_m^2 = \prod_{k=1}^m \frac{(2k - 1)(2k + 1)}{(2k)^2} \le 1 , $$
dolayısıyla $f'(x) \le N/\sqrt{N} = \sqrt{N}$. Simetri gereğince $f(\frac{1}{2}) = \frac{1}{2}$ olur ve ortalama değer teoremi $f(\frac{1}{2} + \delta) \le \frac{1}{2} + \delta\sqrt{N}$ verir. Çoğunluğun $\frac{3}{4}$ olasılıkla doğru olması için $N \ge \frac{1}{16\delta^2}$ gerekir.
:::

::: solution exr:sgv-sparse-degrees
$\pi_n = \mathbb{P}(D_1 = k)$ olsun. $D_1$'in dağılımı, beklenen değeri $\mu$ olan $\operatorname{Bin}(n - 1, p)$'dir, dolayısıyla şu geçerlidir:
$$ \pi_n = \binom{n - 1}{k}p^k(1 - p)^{n - 1 - k} \to \pi = \frac{\mu^k}{k!}\,e^{-\mu} > 0 . $$
$A$, 1 ile 2'nin bağlı olması olayı olsun. $A$ ya da tümleyeni verildiğinde 1'deki ve 2'deki diğer ayrıtlar farklı ayrıtlardır, dolayısıyla diğer ayrıtların iki sayısı bağımsızdır ve her birinin dağılımı $\operatorname{Bin}(n - 2, p)$'dir. $\alpha_n$ ve $\beta_n$, bu dağılım altında $k$'nin ve $k - 1$'in olasılıkları olsun. O zaman şu geçerlidir:
$$ \mathbb{P}(D_1 = D_2 = k) = (1 - p)\,\alpha_n^2 + p\,\beta_n^2 \to \pi^2 , $$
çünkü $p \to 0$ ve yukarıdaki gibi $\alpha_n \to \pi$. Dolayısıyla $\mathbb{E}[Y] = n\pi_n$ ve $\mathbb{E}[Y^2] = n\pi_n + n(n - 1)\,\mathbb{P}(D_1 = D_2 = k)$. Chebyshev eşitsizliği şunu verir:
$$ \mathbb{P}(Y = 0) \le \frac{\operatorname{Var}(Y)}{\mathbb{E}[Y]^2} \le \frac{1}{n\pi_n} + \frac{\mathbb{P}(D_1 = D_2 = k)}{\pi_n^2} - 1 \to 0 . $$
:::

::: solution exr:sgv-kearns-saul
$\ell = \log\frac{1 - p}{p} \ne 0$ olsun. O zaman $1 - 2p = \tanh\frac{\ell}{2}$, dolayısıyla $c = c(p) = \frac{1}{4\ell}\tanh\frac{\ell}{2} > 0$. $s = \lambda - \ell$ yazın. $1 - p + pe^\lambda = (1 - p)(1 + e^s)$ olduğundan, $1 + e^s = 2e^{s/2}\cosh\frac{s}{2}$ ve $1 - p = \frac{e^{\ell/2}}{2\cosh(\ell/2)}$ ile şunu elde ederiz:
$$ \log\mathbb{E}[e^{\lambda(\xi - p)}] = -\lambda p + \frac{\ell}{2} + \frac{s}{2} + \log\frac{\cosh(s/2)}{\cosh(\ell/2)} = \frac{\lambda}{2}\tanh\frac{\ell}{2} + \log\frac{\cosh(s/2)}{\cosh(\ell/2)} . $$
$c$'nin seçimi gereğince $\frac{\lambda}{2}\tanh\frac{\ell}{2} = 2c\ell\lambda$ ve $c\lambda^2 - 2c\ell\lambda = cs^2 - c\ell^2$ olur. Dolayısıyla iddia, $G(s) \ge G(\ell)$ olduğunu söyler; burada $G(s) = cs^2 - \log\cosh\frac{s}{2}$ çift fonksiyondur. $s > 0$ için şu geçerlidir:
$$ G'(s) = \frac{s}{2}\Big(4c - \frac{\tanh(s/2)}{s}\Big) . $$
$\tanh$ fonksiyonu $[0, \infty)$ üzerinde kesin içbükeydir ve $\tanh 0 = 0$'dır, dolayısıyla $\frac{\tanh(s/2)}{s}$ kesin azalır. $s = |\ell|$ noktasında $4c$'ye eşittir. Dolayısıyla $G$, $[0, |\ell|]$ üzerinde azalır ve ondan sonra artar ve minimumu $G(|\ell|) = G(\ell)$'dir. $s = \ell$ noktasında, yani $\lambda = 2\ell$ için eşitlik vardır, dolayısıyla daha küçük hiçbir sabit yetmez.

Dağılımı $\operatorname{Bin}(n, p)$ olan $S$ için bu, $\mathbb{P}(S - np \ge t) \le \exp(-\frac{t^2}{4c(p)n})$ verir. $p = 0.01$ için $c = 0.0533$'tür, dolayısıyla Hoeffding eşitsizliğinin üssü $\frac{0.125}{0.0533} \approx 2.3$ ile çarpılır.
:::

::: solution exr:sgv-best-constant
$\mathbb{E}[f]$, $f(\varepsilon_1, \ldots, \varepsilon_n)$'nin beklenen değeri olsun. $A \subseteq \{1, \ldots, n\}$ için $w_A$ çarpımları ortonormaldir: $A = B$ ise $\mathbb{E}[w_Aw_B] = 1$, diğer durumda 0'dır. Bunlardan $2^n$ tane vardır, dolayısıyla $\{-1, 1\}^n$ üzerindeki fonksiyonlar uzayının bir tabanıdırlar. $f = \sum_A \hat f(A)\,w_A$ yazın. $i \in A$ ise $w_A(x^{(i)}) = -w_A(x)$ olur, diğer durumda ikisi eşittir. Dolayısıyla $Lw_A = |A|\,w_A$ olur, burada $|A|$ eleman sayısıdır, ve şu geçerlidir:
$$ \mathbb{E}[f\,Lf] = \sum_A |A|\,\hat f(A)^2 . $$
$f(x) = |\sum_i a_ix_i|$ fonksiyonu çifttir, dolayısıyla $|A|$ tek ise $\hat f(A) = 0$ olur. Diğer $A \ne \emptyset$ kümeleri için $|A| \ge 2$ olur. $\hat f(\emptyset) = \mathbb{E}[f]$ olduğundan şunu buluruz:
$$ \mathbb{E}[f\,Lf] \ge 2\sum_{A \ne \emptyset} \hat f(A)^2 = 2\big(\mathbb{E}[f^2] - \mathbb{E}[f]^2\big) . $$
Şimdi $Lf$'yi üstten sınırlayalım. $s = \sum_i a_ix_i$ ile üçgen eşitsizliği şunu verir:
$$ \sum_{i=1}^n f(x^{(i)}) = \sum_{i=1}^n |s - 2a_ix_i| \ge |ns - 2s| \ge (n - 2)f(x) , $$
dolayısıyla $Lf \le \frac{1}{2}(nf - (n - 2)f) = f$. $f \ge 0$ olduğundan bu, $\mathbb{E}[f\,Lf] \le \mathbb{E}[f^2]$ verir. İkisi birlikte $\mathbb{E}[f^2] \ge 2\,\mathbb{E}[f^2] - 2\,\mathbb{E}[f]^2$, yani $\mathbb{E}[f]^2 \ge \frac{1}{2}\,\mathbb{E}[f^2] = \frac{1}{2}|a|^2$ verir.

$a = (1, 1)$ için $\mathbb{E}|\varepsilon_1 + \varepsilon_2| = 1$ ve $|a| = \sqrt{2}$ olur, dolayısıyla eşitlik vardır. İspat [@latalaoleszkiewicz1994] kaynağındandır.
:::

::: solution exr:sgv-ratio
`LogBinomialTail` ve `Bennett` fonksiyonları $v = np(1 - p)$, $m = 1 - p$ ve $t = k - np$ ile şunları verir:

| $p$ | $z$ | $n = 100$ | $n = 1000$ | $n = 10000$ | $\frac{1}{z\sqrt{2\pi}}$ |
| --- | --- | --- | --- | --- | --- |
| $0.5$ | $2$ | $0.186$ | $0.172$ | $0.170$ | $0.199$ |
| $0.5$ | $4$ | $0.048$ | $0.075$ | $0.089$ | $0.100$ |
| $0.1$ | $2$ | $0.216$ | $0.184$ | $0.173$ | $0.199$ |
| $0.1$ | $4$ | $0.119$ | $0.103$ | $0.097$ | $0.100$ |
| $0.01$ | $2$ | $0.294$ | $0.203$ | $0.184$ | $0.199$ |
| $0.01$ | $4$ | $0.205$ | $0.137$ | $0.110$ | $0.100$ |

Büyük $n$ için her iki sayı da bir Gauss değişkeninin sayılarına yakındır. Orada Bennett sınırı $e^{-z^2/2}$'ye yakındır, kesin kuyruk ise $\mathbb{P}(g \ge z) \approx \frac{1}{z\sqrt{2\pi}}e^{-z^2/2}$ değerine yakın, onun biraz altındadır. Dolayısıyla üs doğrudur ve sınır $z$ mertebesinde bir çarpan kaybettirir. $p = 0.5$, $z = 4$ ve $n = 100$ için üssün kendisi kaybettirir, çünkü hilesiz bir madenî paranın kuyruğu aynı varyanslı bir Poisson değişkeninin kuyruğundan daha hafiftir.
:::

::: solution exr:sgv-lean-sign
Fonksiyon her iki ölçü için de integrallenebilirse, iki ölçünün toplamı üzerinden integral, integrallerin toplamıdır. Bir nokta kütlesinin bir katı için integral, değer ile çarpanın çarpımıdır.

```lean
open MeasureTheory

example (l : ℝ) :
    ∫ x, Real.exp (l * x)
        ∂((1 / 2 : ENNReal) • Measure.dirac 1 + (1 / 2 : ENNReal) • Measure.dirac (-1))
      = Real.cosh l ∧ Real.cosh l ≤ Real.exp (l ^ 2 / 2) := by
  refine ⟨?_, Real.cosh_le_exp_half_sq l⟩
  have h : ∀ a : ℝ, Integrable (fun x : ℝ => Real.exp (l * x))
      ((1 / 2 : ENNReal) • Measure.dirac a) := fun a =>
    (integrable_dirac (by simp)).smul_measure (by simp)
  rw [integral_add_measure (h 1) (h (-1)), integral_smul_measure,
    integral_smul_measure, integral_dirac, integral_dirac, Real.cosh_eq]
  simp
  ring
```
:::
