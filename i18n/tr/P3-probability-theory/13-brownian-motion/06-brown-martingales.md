---
title: Martingaller, çıkışlar ve maksimum
source: content/P3-probability-theory/13-brownian-motion/06-brown-martingales.md
source_hash: "6b955205"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yolu $0$'da başlatın ve $(-1, 2)$ aralığından çıktığı anda durdurun. Go fonksiyonu `ExitLeft`, $8$ tohumuyla inceliği $1/1000$ olan $20\,000$ ızgara yolu çalıştırır. Bunların $0.6663$ oranındaki kısmı $-1$'den çıkar ve ortalama çıkış zamanı $2.0573$'tür. Tam sayılar üzerindeki basit yürüyüş için kumarbazın iflası, $-1$'den çıkma olasılığını $\frac{2}{1 + 2} = \frac23$ ve ortalama zamanı $1 \cdot 2 = 2$ olarak verir (@prop:mart-gambler-ruin önermesinin 1. maddesi). @fig:brown-exit içindeki resim, Brown hareketinin aynı kurallara uyduğunu gösterir.

::: figure fig:brown-exit {fig=p3-brown-exit width=1.0 panels=2}
Bir aralıktan çıkan Brown yolları, numpy tohumu $9$ ile. (a) İnceliği $1/2000$ olan sekiz ızgara yolu, $(-1, 2)$'den çıkana kadar çalıştırılmıştır. $2$'den çıkanlar bir renkle, $-1$'den çıkanlar başka bir renkle çizilmiştir. (b) $a = 1$ ve $b = 0.5, 1, \ldots, 4$ için, inceliği $1/400$ olan $4000$ ızgara yolundan $(-a, b)$ aralığını $-a$ ucundan terk edenlerin oranı noktalarla, $b/(a + b)$ ile karşılaştırmalı olarak gösterilmiştir.
:::

Bir ızgara yolu yalnızca ızgara zamanlarında kontrol edilir. İki ızgara zamanı arasında aralıktan çıkıp geri dönebilir, bu yüzden ızgara çıkışı geç görür. $2.0573$ değerinin $2$'nin biraz üstünde olmasının nedeni budur.

## Üç martingal

$\mathcal{F}_t = \sigma(B_u : u \le t)$ olsun. Bölüm 10'daki gibi, $(\mathcal{F}_t)$'ye uyarlanmış ve her $X_t$'si integrallenebilir olan bir $(X_t)$ süreci, $s \le t$ için $\mathbb{E}[X_t \mid \mathcal{F}_s] = X_s$ ise bir martingaldir. Her $t$ için $\{\tau \le t\} \in \mathcal{F}_t$ ise $\tau$ rastgele zamanına durma zamanı denir.

::: proposition prop:brown-martingales (Brown hareketinin martingalleri)
$B_t$, $B_t^2 - t$ ve her $\theta \in \mathbb{R}$ için $\exp(\theta B_t - \theta^2 t / 2)$ süreçleri $(\mathcal{F}_t)$ için martingaldir.
:::

::: proof
Normal değişkenlerin bütün momentleri sonludur, bu yüzden her değişken integrallenebilirdir. $s < t$ olsun ve $D = B_t - B_s$ alalım. @thm:brown-invariance teoreminin 3. maddesi gereğince $D \sim N(0, t - s)$ değişkeni $\mathcal{F}_s$'den bağımsızdır. @prop:cexp-independent gereğince $\mathbb{E}[D \mid \mathcal{F}_s] = 0$ ve $\mathbb{E}[D^2 \mid \mathcal{F}_s] = t - s$ olur. Demek ki $\mathbb{E}[B_t \mid \mathcal{F}_s] = B_s$ olur. Sonra $B_t^2 = B_s^2 + 2 B_s D + D^2$ yazılır. Bilineni dışarı çıkarmak (@thm:cexp-properties teoreminin 4. maddesi) $\mathbb{E}[B_s D \mid \mathcal{F}_s] = B_s \, \mathbb{E}[D \mid \mathcal{F}_s] = 0$ eşitliğini verir, dolayısıyla $\mathbb{E}[B_t^2 \mid \mathcal{F}_s] = B_s^2 + t - s$ olur. Son olarak $e^{\theta B_t} = e^{\theta B_s} e^{\theta D}$ ve $\mathbb{E} e^{\theta D} = e^{\theta^2 (t - s)/2}$ olduğundan $\mathbb{E}[e^{\theta B_t} \mid \mathcal{F}_s] = e^{\theta B_s} e^{\theta^2 (t - s)/2}$ elde edilir.
:::

## Bir aralıktan çıkış

::: proposition prop:brown-exit (Bir aralıktan çıkış)
$a, b > 0$ olsun ve $\tau = \inf\{t \ge 0 : B_t \notin (-a, b)\}$ alalım. O zaman hemen hemen kesin olarak $\tau < \infty$ olur ve
$$ \mathbb{P}(B_\tau = -a) = \frac{b}{a + b} , \qquad \mathbb{E}[\tau] = ab . $$
:::

::: proof
$\tau$ bir durma zamanıdır, çünkü süreklilik nedeniyle $\tau \le t$ eşitsizliği, ancak ve ancak $B_q$'nun $(-a, b)$ aralığının tümleyenine uzaklığının $q \le t$ rasyonelleri ve $q = t$ üzerinden alınan infimumu $0$ ise sağlanır. Bir $k \le n$ için $\lvert B_k - B_{k-1} \rvert \ge a + b$ ise yol $n$ zamanına kadar $(-a, b)$ aralığından çıkmıştır. Bu artımlar bağımsız $N(0, 1)$ değişkenleridir, bu yüzden $p = \mathbb{P}(\lvert Z \rvert \ge a + b) > 0$ için $\mathbb{P}(\tau > n) \le (1 - p)^n$ olur. Böylece hemen hemen kesin olarak $\tau < \infty$ olur.

$n$ ve $N$'yi sabitleyin ve $\sigma_n = \lceil 2^n \tau \rceil / 2^n$ alın; bu, $2^{-n}$ inceliğindeki ızgarada $\tau$ anında ya da sonrasındaki ilk ızgara zamanıdır. $X_k = B_{k 2^{-n}}$ değerleri $\mathcal{G}_k = \mathcal{F}_{k 2^{-n}}$ için bir martingal oluşturur, @prop:brown-martingales gereğince $X_k^2 - k 2^{-n}$ de öyledir. $\{\sigma_n \le k 2^{-n}\} = \{\tau \le k 2^{-n}\}$ olduğundan $2^n \sigma_n$ zamanı $(\mathcal{G}_k)$ için bir durma zamanıdır. $2^n (\sigma_n \wedge N)$ sınırlı zamanında uygulanan isteğe bağlı durdurma (@thm:mart-optional-stopping teoreminin 1. maddesi) şu eşitlikleri verir:
$$ \mathbb{E}\big[B_{\sigma_n \wedge N}\big] = 0 , \qquad \mathbb{E}\big[B_{\sigma_n \wedge N}^2\big] = \mathbb{E}[\sigma_n \wedge N] . $$
$n \to \infty$ iken $\sigma_n \downarrow \tau$ olur, bu yüzden süreklilik gereğince $B_{\sigma_n \wedge N} \to B_{\tau \wedge N}$ olur. Değişkenler $\sup_{s \le N} \lvert B_s \rvert$ ile sınırlıdır ve bu, @eq:brown-doob gereğince kare integrallenebilirdir. Baskın yakınsaklık teoremi $\mathbb{E}[B_{\tau \wedge N}] = 0$ ve $\mathbb{E}[B_{\tau \wedge N}^2] = \mathbb{E}[\tau \wedge N]$ sonuçlarını verir.

Şimdi $N \to \infty$ olsun. $\lvert B_{\tau \wedge N} \rvert \le \max(a, b)$ ve $\tau < \infty$ olduğundan, solda baskın yakınsaklık teoremi, sağda monoton yakınsaklık teoremi $\mathbb{E}[B_\tau] = 0$ ve $\mathbb{E}[B_\tau^2] = \mathbb{E}[\tau]$ sonuçlarını verir. $q = \mathbb{P}(B_\tau = -a)$ olsun. O zaman $-aq + b(1 - q) = 0$, yani $q = b/(a + b)$ olur ve $\mathbb{E}[\tau] = a^2 q + b^2 (1 - q) = ab$ bulunur.
:::

İspat bir örüntü gösterir: bir ızgarada durdurun, Bölüm 10'daki ayrık teoremi kullanın ve süreklilikten yararlanarak ızgara inceliğini $0$'a götürün. Adımları $c$ ile sınırlı bir yürüyüş için @prop:mart-exit-time ortalama çıkış zamanı için yalnızca sınırlar verir, çünkü yürüyüş uçları aşabilir. Sürekli bir yol uçları aşmaz, bu yüzden sınırlar bir eşitliğe dönüşür.

## Bir yürüyüşün maksimumu

Bölümün girişi $\mathbb{P}(\max_{t \le 1} B_t \ge 1)$ olasılığını sormuştu. Basit yürüyüş için D1, Bölüm 3'teki yansıma ilkesi, $M_n = \max_{k \le n} S_k$ maksimumunun dağılımını kesin olarak verir. @fig:brown-reflection içindeki resim fikri gösterir.

::: figure fig:brown-reflection {fig=p3-brown-reflection width=0.9}
Yansıma ilkesi, numpy tohumu $7$ ile. $30$ adımlık bir yürüyüş $T$ zamanında $a = 4$ düzeyine ulaşır ve $a$'nın altında biter. $T$'den sonra, kesikli çizilen yansıtılmış yürüyüş $a$ düzeyine göre ayna görüntüsünü izler ve $2a - S_{30}$ değerinde biter.
:::

::: theorem thm:brown-walk-reflection (Yürüyüş için yansıma ilkesi)
$a \ge 0$ ve $b \le a$ tam sayılar olsun. O zaman
$$ \mathbb{P}(M_n \ge a, \, S_n = b) = \mathbb{P}(S_n = 2a - b) . $$
Dolayısıyla $\mathbb{P}(M_n \ge a) = \mathbb{P}(S_n \ge a) + \mathbb{P}(S_n > a)$ ve $\mathbb{P}(M_n = a) = \mathbb{P}(S_n = a) + \mathbb{P}(S_n = a + 1)$ olur.
:::

::: proof
$\max_k s_k \ge a$ olan bir $(s_0, \ldots, s_n)$ yolu için $T$, $s_k = a$ olan ilk $k$ olsun. $k \le T$ için $s'_k = s_k$ ve $k > T$ için $s'_k = 2a - s_k$ alın. Yeni yolun da $a$'ya ilk uğrayışı $T$ anındadır, bu yüzden bu dönüşüm kendisinin tersidir. Maksimumu en az $a$ olan yollar üzerinde birebir örtendir ve $b$ bitiş noktasını $2a - b$ noktasına gönderir. $2^n$ yolun her birinin olasılığı $2^{-n}$'dir. Bu yüzden $M_n \ge a$ ve $S_n = b$ olan yollar, $M_n \ge a$ ve $S_n = 2a - b$ olan yollar kadar olasıdır. $2a - b \ge a$ olduğundan ikinci koşul birincisini gerektirir ve formül elde edilir. $b < a$ üzerinden toplayınca $\mathbb{P}(M_n \ge a, S_n < a) = \mathbb{P}(S_n > a)$ bulunur; bu da ikinci formülü verir. Üçüncü formül, ikinci formülün $a$ ve $a + 1$ için farkıdır.
:::

Bu, D1'deki @thm:reflection-principle teoreminin yürüyüş diliyle ifadesidir. $n = 10$ için Go fonksiyonu `WalkMaxCount` $1024$ yolun hepsini tarar. $M_{10} = 0, 1, \ldots, 10$ olan yolların sayıları $252, 210, 210, 120, 120, 45, 45, 10, 10, 1, 1$'dir; üçüncü formülün öngördüğü gibi: önce $\binom{10}{5}$, sonra iki kez $\binom{10}{6}$ ve böyle devam eder.

::: algorithm alg:brown-walk-max (Bir yürüyüşün maksimumunun dağılımı)
```go file=examples/P3/brownian/brownian.go region=walkmax
// WalkMaxLaw returns P(M_n = a) for a = 0, ..., n, where M_n is the maximum
// of S_0 = 0, S_1, ..., S_n. By the reflection principle P(M_n >= a) equals
// P(S_n >= a) + P(S_n > a), so P(M_n = a) = P(S_n = a) + P(S_n = a + 1).
func WalkMaxLaw(n int) []float64 {
    s := WalkLaw(n)
    at := func(x int) float64 {
        if x > n {
            return 0
        }
        return s[x+n]
    }
    m := make([]float64, n+1)
    for a := 0; a <= n; a++ {
        m[a] = at(a) + at(a+1)
    }
    return m
}

```
:::

$\sqrt{n}$'ye bölün. Merkezî limit teoremi (@thm:chf-clt) gereğince $\mathbb{P}(S_n > x\sqrt{n}) \to 1 - \Phi(x)$ olur. Her bir değer için $\mathbb{P}(S_n = k) \le \binom{n}{\lfloor n/2 \rfloor} 2^{-n} \to 0$ olur. Böylece
$$ \mathbb{P}\big(M_n \ge x \sqrt{n}\big) \to 2\big(1 - \Phi(x)\big) = \mathbb{P}(\lvert Z \rvert \ge x) , $$ {#eq:brown-walk-max-limit}
ve $M_n / \sqrt{n} \Rightarrow \lvert Z \rvert$ olur. $x = 1$ için `WalkMaxLaw` ile bulunan kesin değerler $n = 100$ için $0.3197$, $n = 10^4$ ve $n = 10^6$ için $0.3173$'tür. Limit $2(1 - \Phi(1)) = 0.3173$'tür. @fig:brown-maximum içindeki resim, $M_n / \sqrt{n}$ dağılımını $\lvert Z \rvert$ dağılımıyla karşılaştırır.

::: figure fig:brown-maximum {fig=p3-brown-maximum width=1.0 panels=2}
Bir yürüyüşün maksimumu, numpy tohumu $8$ ile. (a) $n = 900$ adımlık $20\,000$ yürüyüş için $M_n / \sqrt{n}$ histogramı. Sütun genişliği $0.2$'dir ve her sütun $M_n$'nin altı değerini içerir. Histogram, $\lvert Z \rvert$'nin $2\varphi(x)$ yoğunluğuyla karşılaştırılmıştır. (b) $n = 100$ için kesin kuyruk $\mathbb{P}(M_n \ge x\sqrt{n})$, @thm:brown-walk-reflection teoreminden nokta olarak, $2(1 - \Phi(x))$ ile karşılaştırılmıştır.
:::

Aynı yasa, Bachelier'in biçiminde, Brown hareketi için de geçerlidir.

::: proposition prop:brown-maximum (Brown hareketinin maksimumu)
$a > 0$ ve $t > 0$ için
$$ \mathbb{P}\Big(\max_{s \le t} B_s \ge a\Big) = 2 \, \mathbb{P}(B_t \ge a) = \mathbb{P}(\lvert B_t \rvert \ge a) . $$
:::

Bunu ispatsız veriyoruz. Bir ispat, Brown yolunu $a$'ya ilk uğradığı anda yansıtır ve P4'ün güçlü Markov özelliğini gerektirir. Bir başkası, @sec:brown-next kısmındaki Donsker teoremiyle yürüyüşten Brown hareketine geçer. @eq:brown-max-scaling gereğince $t = 1$ almak yeter ve o zaman formül, @eq:brown-walk-max-limit içindeki limittir.

::: check chk:brown-martingales
1. $(-1, 3)$ aralığından çıkış için $\mathbb{P}(B_\tau = 3)$ ve $\mathbb{E}[\tau]$ değerlerini bulun.
2. @thm:brown-walk-reflection teoreminin üçüncü formülünü kullanarak $\mathbb{P}(M_4 = 1)$ değerini bulun ve $16$ yolu listeleyerek kontrol edin.
3. @prop:brown-maximum önermesini kullanarak $\mathbb{P}(\max_{s \le 4} B_s \ge 2)$ değerini $\Phi$ cinsinden bulun.
:::
