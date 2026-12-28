---
title: "Zincirler için merkezî limit teoremi"
source: content/P4-stochastic-processes/07-renewal-theory/08-renw-chain-clt.md
source_hash: "9dd4c433"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Los Angeles'ta bir kışın 90 gününden yaklaşık 18'i yağışlıdır. Bağımsız günler için sayının standart sapması yaklaşık $3.8$ olurdu. Ama yağışlı günler dönemler hâlinde gelir ve bu, sayıyı daha az kararlı yapar. P1, sonlu zincirler için bir merkezî limit teoremini ispatsız ifade etti (@sec:markov-ergodic). Kendini yenileme onu, sayılabilir zincirler için de, ispatlar.

## Teorem

Şimdi $(X_k)$, sayılabilir bir $S$ kümesi üzerinde, indirgenemez, durağan dağılımı $\pi$ olan pozitif kalıcı bir Markov zinciri olsun. $f : S \to \mathbb{R}$ için $\pi(|f|) < \infty$ olsun ve $\bar f = f - \pi(f)$ olsun. @thm:cmc-ergodic gereğince $\bar f(X_k)$'nin ortalaması $0$'a yakınsar. Hata ne kadar büyüktür?

::: theorem thm:renw-chain-clt (Markov zincirleri için merkezî limit teoremi) {lean="none: the proof rests on the fact that the excursions of a chain are independent and identically distributed, which is not in Lean yet"}
Bir $x$ durumu için şunun geçerli olduğunu varsayın:
$$ s^2 = \mathbb{E}_x\Big[ \Big( \sum_{k=0}^{\tau_x^+ - 1} \bar f(X_k) \Big)^2 \Big] < \infty . $$ {#eq:renw-block-variance}
O zaman her başlangıç dağılımı için $n \to \infty$ iken
$$ \frac{1}{\sqrt n} \sum_{k=0}^{n-1} \bar f(X_k) \to N(0, \sigma^2) \quad \text{dağılımda; burada} \quad \sigma^2 = \frac{s^2}{\mathbb{E}_x[\tau_x^+]} . $$ {#eq:renw-chain-clt}
Bu, **Markov zincirleri için merkezî limit teoremi**dir (central limit theorem for Markov chains). $\sigma = 0$ için limit $0$ sabitidir.
:::

::: proof
$m = \mathbb{E}_x[\tau_x^+] < \infty$ ve $T_n = \sum_{k<n} \bar f(X_k)$ olsun. Önce zincir $x$'ten başlasın. $Y_j$, $\bar f$'nin $x$'ten $j$ gezintisi üzerindeki toplamı olsun. @prop:cmc-excursions-iid gereğince $Y_j$'ler bağımsız ve aynı dağılımlıdır, uzunluklar da öyledir. Ortalama, @eq:cmc-excursion-measure ve @eq:cmc-kac gereğince, $\mathbb{E}_x[Y_1] = m \, \pi(\bar f) = 0$'dır, varyans ise $s^2$'dir. $N_n$, $n$ anına kadar $x$'e dönüşlerin sayısı olsun. Yenileme zamanları dönüş zamanlarıdır ve
$$ T_n = \sum_{j=1}^{N_n} Y_j + r_n , \qquad r_n = \sum_{k = n - A_n}^{n-1} \bar f(X_k) , $$ {#eq:renw-clt-split}
burada $A_n$, $x$'e son ziyaretten beri geçen süredir.

*Adım 1: son gezinti.* $h_i = \sum_{k<i} \bar f(X_k)$ ve $\varepsilon > 0$ olsun. Son ziyaretin $n - i$ zamanına göre ayırır ve orada Markov özelliğini kullanırız:
$$ \mathbb{P}_x\big(|r_n| > \varepsilon \sqrt n\big) = \sum_{i=0}^{n} \mathbb{P}_x(X_{n-i} = x) \, \mathbb{P}_x\big(\tau_x^+ > i, \ |h_i| > \varepsilon \sqrt n\big) \le \sum_{i=0}^{\infty} \mathbb{P}_x\big(\tau_x^+ > i, \ |h_i| > \varepsilon \sqrt n\big) . $$
Her $i$ için terim $n \to \infty$ iken $0$'a yakınsar ve en çok $\mathbb{P}_x(\tau_x^+ > i)$'dir. Bu sınırların toplamı $m < \infty$'dur. Baskın yakınsaklık gereğince olasılıkta $r_n / \sqrt n \to 0$'dır.

*Adım 2: rastgele sayı.* $\ell = \lfloor n / m \rfloor$ ve $\Sigma_j = Y_1 + \cdots + Y_j$ olsun. $\Sigma_{N_n}$'yi $\Sigma_\ell$ ile karşılaştırırız. $\varepsilon, \delta > 0$'ı sabitleyin. $|N_n - \ell| \le \delta n$ ise $|\Sigma_{N_n} - \Sigma_\ell|$, $|j - \ell| \le \delta n$ için $|\Sigma_j - \Sigma_\ell|$'lerin en büyüğünü aşmaz. Kolmogorov'un maksimal eşitsizliği (@thm:slaw-maximal), $\ell$'nin iki yanının her birinde, şunu verir:
$$ \mathbb{P}_x\big( |\Sigma_{N_n} - \Sigma_\ell| > \varepsilon \sqrt n \big) \le \mathbb{P}_x\big( |N_n - \ell| > \delta n \big) + 2 \, \frac{\delta n s^2}{\varepsilon^2 n} . $$
@eq:renw-rate gereğince hemen hemen kesin olarak $N_n / n \to 1/m$ olduğundan birinci terim $0$'a yakınsar. İkincisi $2 \delta s^2 / \varepsilon^2$'dir ve $\delta$ serbesttir. Dolayısıyla olasılıkta $(\Sigma_{N_n} - \Sigma_\ell)/\sqrt n \to 0$'dır.

*Adım 3: limit.* $s = 0$ için hemen hemen kesin olarak bütün $Y_j$'ler $0$'dır, dolayısıyla $\Sigma_\ell = 0$'dır. $s > 0$ için merkezî limit teoremi (@thm:clt), dağılımda $\Sigma_\ell / \sqrt \ell \to N(0, s^2)$ verir. Ayrıca $\ell / n \to 1/m$'dir. Dolayısıyla $\Sigma_\ell / \sqrt n \to N(0, s^2 / m)$'dir. Adım 1 ve 2 ve Slutsky teoremi (@thm:wconv-slutsky) gereğince $T_n / \sqrt n$'nin limiti aynıdır.

*Adım 4: başka başlangıçlar.* Zincir herhangi bir başlangıç dağılımından başlasın ve onun olasılığı için $\mathbb{P}$ yazın. $\tau_x$ ulaşma zamanı hemen hemen kesin olarak sonludur (@prop:cmc-recurrent-closed). $\tau_x = i$ verildiğinde, $i$'den sonraki yol $x$'ten başlayan bir zincirdir ve $n > i$ için $T_n$, sonlu $h_i$ toplamı ile $T_{n-i}$'nin $x$'ten başlayan bir kopyasının toplamıdır. Dolayısıyla $\tau_x = i$ verildiğinde, Adım 1-3 gereğince $T_n / \sqrt n$'nin limiti $N(0, \sigma^2)$'dir. Dağılım fonksiyonları, limitinkinin sürekli olduğu her noktada yakınsar. Baskın yakınsaklıkla, $\mathbb{P}(\tau_x = i)$ ağırlıklarıyla $i$ üzerinden ortalama alın.
:::

İspat yakınsama teoremini kullanmaz, dolayısıyla zincir periyodik olabilir. @eq:renw-block-variance koşulu sonlu bir küme üzerindeki her $f$ için geçerlidir, çünkü orada dönüş zamanlarının kuyrukları geometriktir. Sonsuz bir kümede bu koşul bozulabilir (@exr:renw-clt-infinite).

## Bir kıştaki yağışlı günler

Şimdi zincirin, $P(0, 1) = a$ ve $P(1, 0) = b$ ile, 0 ve 1 olmak üzere iki durumu olsun ve $f = \mathbf{1}_{\{1\}}$, 1'e ziyaretleri saysın. $a, b \in (0, 1]$ ve $\lambda = 1 - a - b$ olsun.

::: example ex:renw-two-state (İki durum için varyans)
Burada $\pi_0 = \pi(0) = \frac{b}{a + b}$ ve $\pi_1 = \pi(1) = \frac{a}{a + b}$'dir. $x = 0$ alın. $0$'dan bir gezinti, $1 - a$ olasılıkla yalnız bir kuru gündür. Aksi hâlde kuru günden sonra, parametresi $b$ olan geometrik dağılımlı $H$ sayıda yağışlı gün içerir. Dolayısıyla blok toplamı, $\mathbb{P}(I = 1) = a$ ve $I$, $H$'den bağımsız olmak üzere, $Y = I H - \pi_1 (1 + I H) = \pi_0 \, I H - \pi_1$'dir. Varyansı $s^2 = \pi_0^2 \operatorname{Var}(I H)$'dir. $\mathbb{E}[H] = \frac1b$ ve $\mathbb{E}[H^2] = \frac{2 - b}{b^2}$ ile $\operatorname{Var}(I H) = \frac{a (2 - b) - a^2}{b^2} = \frac{a (1 + \lambda)}{b^2}$ elde ederiz. Ortalama dönüş zamanı $1/\pi_0$'dır, dolayısıyla $\sigma^2 = \pi_0^3 \, a (1 + \lambda) / b^2$'dir. Şimdi $a \pi_0 = b \pi_1$ ve $b = \pi_0 (a + b) = \pi_0 (1 - \lambda)$'dır ve şunu elde ederiz:
$$ \sigma^2 = \pi_0 \pi_1 \, \frac{1 + \lambda}{1 - \lambda} . $$ {#eq:renw-two-state-variance}
Bağımsız günler için $\lambda = 0$'dır ve $\sigma^2 = \pi_0 \pi_1$, tek bir günün varyansıdır.
:::

Yağmur zinciri için (@eq:cmc-rain-chain) $a = \frac{269}{2148}$ ve $b = \frac12$'dir. Dolayısıyla $\pi_1 = 0.2003$ ve $\lambda = 0.3748$'dir ve $\sigma^2 \approx 0.1602 \cdot 2.199 \approx 0.3522$'dir. $90$ günlük bir kışta zincir, ortalaması $18.0$ ve standart sapması $\sqrt{90 \cdot 0.3522} = 5.63$ olan bir sayı öngörür (@fig:renw-clt).

::: figure fig:renw-clt {fig=p4-renw-clt width=1.0 panels=2}
Bir kıştaki yağışlı günlerin sayısı. (a) Yağmur zincirinin simüle edilmiş $20000$ kışı için standartlaştırılmış $(\text{sayı} - 90 \pi_1)/\sqrt{90 \sigma^2}$ sayısının histogramı, normal yoğunlukla. (b) Kaydın $30$ kışının sayıları nokta olarak, zincirin $18.0 \pm 5.63$ ve $18.0 \pm 2 \cdot 5.63$ bantlarıyla.
:::

Kaydın $30$ kışında [@noaaghcnd2026] $5$ ile $32$ arasında yağışlı gün vardır. Ortalamaları $17.9$'dur; bu az şey söyler, çünkü zincir aynı günlere uydurulmuştur. Ama uydurma, kışların toplamlarını kullanmadı. $30$ toplamın standart sapması $7.07$'dir, zincir ise $5.63$ öngörür. Kaydın varyansı öngörülenin $1.6$ katıdır. Zincirin $20000$ kaydının bir simülasyonunda (tohum 5) yalnızca $\%2.5$'inin varyansı bu kadar büyüktü. Demek ki kışlar, bütün kışlar için tek bir zincirin izin verdiğinden daha çok farklı görünür.

::: check chk:renw-chain-clt
1. $a + b = 1$ olsun. O zaman günlerin bağımsız olduğunu gösterin ve @eq:renw-two-state-variance eşitliğini kontrol edin.
2. Bir zincirde $a = b = 0.01$'dir. $\pi_1$ için, 100 bağımsız çekilişle aynı kesinliği yaklaşık kaç adım verir?
3. $a = b = 1$ olsun; o zaman zincir her adımda durum değiştirir. $\sigma^2$ nedir ve $T_n$ ne kadar büyüktür?
:::
