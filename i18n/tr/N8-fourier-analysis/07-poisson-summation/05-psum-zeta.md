---
title: "Zeta fonksiyonu ve Gauss toplamları"
source: content/N8-fourier-analysis/07-poisson-summation/05-psum-zeta.md
source_hash: "a85280c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teta fonksiyonunun yasasından iki sonuç çıkar. Biri yasayı pozitif eksende, öbürü sanal eksenin noktaları yakınında kullanır.

## Fonksiyonel denklemi yeniden okumak

N5, zeta fonksiyonunun $\Lambda(s) = \Lambda(1 - s)$ fonksiyonel denklemini ispatladı (@thm:gz-functional-equation); burada $\Lambda(s) = \pi^{-s/2} \Gamma(\frac s2) \zeta(s)$'dir. İspatı yinelemiyoruz, ama Poisson toplama formülünün girdiği yere bakıyoruz. $\operatorname{Re} s > 1$ için @eq:gz-riemann-integral, $\Lambda(s) = \int_0^\infty \frac{\vartheta(t) - 1}{2} \, t^{s/2 - 1} \, dt$ olduğunu söyler. $t \to \infty$ iken integrand her $s$ için üstel olarak azalır. $t \to 0$ iken büyüklüğü $t^{-1/2 + \operatorname{Re} s/2 - 1}$ mertebesindedir ve bu, yalnızca $\operatorname{Re} s > 1$ için integrallenebilirdir. $\vartheta(t) = t^{-1/2} \vartheta(\frac1t)$ yasası $(0, 1)$ üzerindeki kısmı $(1, \infty)$'a taşır. Sonuç, $s \mapsto 1 - s$ altında simetrik olan @eq:gz-lambda eşitliğidir.

$\Lambda$'nın iki kutbu, Poisson formülünde indisi $0$ olan terimlerden gelir. $n = 0$ terimi $\vartheta$'dan çıkarılan $1$'dir ve $-\frac1s$'yi verir. $k = 0$ terimi $t^{-1/2} = \hat f(0)$'dır ve $\frac{1}{s - 1}$'i verir. Demek ki $\zeta$'nın $1$'deki kutbu Gauss fonksiyonunun integralinden gelir. @exr:psum-zeta-general, fonksiyonel denklemi çift fonksiyon olan herhangi bir Schwartz fonksiyonundan ispatlar.

## Bir Gauss toplamı

$N \ge 1$ bir tam sayı olsun. Karesel Gauss toplamı şudur:
$$ G(N) = \sum_{n=0}^{N-1} e^{2\pi i n^2/N} . $$ {#eq:psum-gauss-def}
$N$ terimi birim çember üzerindedir. $N = 5$ için $5$ modülünde kareler $0, 1, 4, 4, 1$'dir, dolayısıyla $G(5) = 1 + 2 e^{2\pi i/5} + 2 e^{-2\pi i/5} = 1 + 4 \cos 72^\circ = \sqrt5 = 2.2360680$ olur.

Sayılar teorisi üzerine T1 cildi, tek sayı olan bir $p$ asalı için Legendre sembollü $\sum_a \big( \frac ap \big) e^{2\pi i a/p}$ Gauss toplamını tanımlar. Bu, aynı sayıdır: $1 + \big( \frac ap \big)$, $p$ modülünde $n^2 \equiv a$ olan $n$'lerin sayısıdır ve $\sum_a e^{2\pi i a/p} = 0$'dır. T1, karesinin $p$ ya da $-p$ olduğunu cebirle gösterir. Demek ki $G(p)$ iki sayıdan biridir: $\pm\sqrt p$ ya da $\pm i\sqrt p$. İşaret daha zordur ve Gauss'un onu bulması dört yıl sürdü. Poisson toplama formülü, @fig:psum-gauss-sum içindeki gibi, işaretin her zaman artı olduğunu ispatlar.

::: figure fig:psum-gauss-sum {fig=n8-psum-gauss-sum width=0.95}
$G(p)$'nin, $0$'dan başlayarak birim adımlarla birleştirilmiş kısmi toplamları. (a) $p = 5$: yol gerçek eksen üzerinde $\sqrt5 = 2.2361$'de biter. (b) $p = 13$: yol $\sqrt{13} = 3.6056$'da biter. $n$ ve $p - n$'nin adımları eşittir, dolayısıyla yolun ikinci yarısı birinci yarıyı ters sırayla yineler.
:::

::: proposition prop:psum-gauss-sum (Gauss toplamının değeri) {lean="none: Mathlib has the square of a Gauss sum but not the sign of the quadratic Gauss sum"}
Her $N \ge 1$ tam sayısı için şu geçerlidir:
$$ G(N) = \frac{(1 + i)(1 + i^{-N})}{2} \, \sqrt N . $$ {#eq:psum-gauss-sum}
Özel olarak, tek sayı olan bir $p$ asalı için $p \equiv 1 \pmod 4$ ise $G(p) = \sqrt p$, $p \equiv 3 \pmod 4$ ise $G(p) = i\sqrt p$ olur.
:::

::: proof
Plan, $\vartheta(z) = z^{-1/2} \vartheta(\frac1z)$ içinde $z = \varepsilon - \frac{2i}{N}$ koymak ve $\varepsilon$, $0$'a yukarıdan yaklaşırken iki tarafı karşılaştırmaktır. Aşağıdaki kestirim ikisine de yarar. $q \ge 1$ ve $b$ tam sayılar, $\operatorname{Re} w > 0$ olsun. @eq:psum-theta-shift eşitliğinde $x = \frac bq$ ve $z = q^2 w$ koyun:
$$ \sum_{n \equiv b \; (q)} e^{-\pi w n^2} = \frac{1}{q\sqrt w} \, (1 + E), \qquad |E| \le 2 \sum_{k=1}^{\infty} e^{-\pi k^2 \rho/q^2}, \quad \rho = \operatorname{Re} \frac1w . $$ {#eq:psum-gauss-class}
Toplam, $q$ modülünde tek bir sınıftaki bütün $n \in \mathbb{Z}$'ler üzerindendir. $q$ sabitse ve $\rho \to \infty$ ise $E \to 0$ olur.

Sol taraf. $N$ modülünde $n^2$ yalnızca $N$ modülünde $n$'ye bağlı olduğundan, $\vartheta(\varepsilon - \frac{2i}{N}) = \sum_n e^{-\pi\varepsilon n^2} e^{2\pi i n^2/N}$'nin terimlerini $n$'nin $b$ sınıfına göre ayırırız ve @eq:psum-gauss-class eşitliğini $q = N$ ve $w = \varepsilon$ ile kullanırız:
$$ \sqrt\varepsilon \; \vartheta\Big( \varepsilon - \frac{2i}{N} \Big) = \sum_{b=0}^{N-1} e^{2\pi i b^2/N} \, \sqrt\varepsilon \sum_{n \equiv b \; (N)} e^{-\pi\varepsilon n^2} \to \frac{G(N)}{N} . $$

Sağ taraf. $z = -\frac{2i}{N} \big( 1 + \frac{iN\varepsilon}{2} \big)$ olduğundan şu geçerlidir:
$$ \frac1z = \frac{iN}{2} \cdot \frac{1}{1 + iN\varepsilon/2} = \frac{iN}{2} + w, \qquad w = \frac{N^2\varepsilon/4}{1 + iN\varepsilon/2} . $$
Burada $\frac1w = \frac{4}{N^2\varepsilon} + \frac{2i}{N}$'dir, dolayısıyla $\operatorname{Re} w > 0$ ve $\rho = \frac{4}{N^2\varepsilon} \to \infty$ olur. $\vartheta(\frac1z) = \sum_n e^{-\pi i N n^2/2} e^{-\pi w n^2}$ toplamında birinci çarpan yalnızca $n$'nin paritesine bağlıdır. $n$ çift sayıysa $1$'dir. $n$ tek sayıysa $n^2 \equiv 1 \pmod 8$'dir ve çarpan $e^{-\pi i N/2} = i^{-N}$ olur. Demek ki $q = 2$ ve $b = 0, 1$ ile @eq:psum-gauss-class şunu verir:
$$ \vartheta\Big( \frac1z \Big) = \frac{1}{2\sqrt w} \big( (1 + E_0) + i^{-N} (1 + E_1) \big), \qquad E_0, E_1 \to 0 . $$
$w/\varepsilon \to \frac{N^2}{4}$ olduğundan $\sqrt\varepsilon \; \vartheta(\frac1z) \to \frac{1 + i^{-N}}{N}$ olur. Son olarak $\frac1z \to \frac{iN}{2}$'dir ve bu limitin gerçek kısmı pozitif olan karekökü $\sqrt{N/2} \; e^{\pi i/4} = \frac{1 + i}{2} \sqrt N$'dir. Demek ki şu geçerlidir:
$$ \sqrt\varepsilon \; z^{-1/2} \, \vartheta\Big( \frac1z \Big) \to \frac{(1 + i)\sqrt N}{2} \cdot \frac{1 + i^{-N}}{N} . $$
İki limit eşittir ve $N$ ile çarpmak @eq:psum-gauss-sum eşitliğini verir. $p \equiv 1 \pmod 4$ için çarpan $\frac{(1 + i)(1 - i)}{2} = 1$, $p \equiv 3 \pmod 4$ için $\frac{(1 + i)^2}{2} = i$'dir.
:::

Formül çift $N$'leri de kapsar. $N = 4m$ için çarpan $1 + i$, $N = 4m + 2$ için $0$'dır.

::: algorithm alg:psum-gauss-sum (Gauss toplamının kısmi toplamları)
1. girdi: bir $N \ge 1$ tam sayısı.
2. $s = 0$ koyun. $n = 0, 1, \dots, N - 1$ için $r = n^2 \bmod N$ değerini tam sayılarla hesaplayın, $\cos\frac{2\pi r}{N} + i \sin\frac{2\pi r}{N}$ sayısını $s$'ye ekleyin ve $s$'yi saklayın.
3. çıktı: kısmi toplamların listesi. Sonuncusu $G(N)$'dir.
:::

```go file=examples/N8/poisson/poisson.go region=gauss
path := make([]complex128, N)
var s complex128
for n := range N {
    r := n * n % N
    sin, cos := math.Sincos(2 * math.Pi * float64(r) / float64(N))
    s += complex(cos, sin)
    path[n] = s
}
return path
```

$N$ modülünde indirgeme açıyı $[0, 2\pi)$ içinde tutar. Program $G(5) = 2.2360680$, $G(7) = 2.6457513 \, i$ ve $G(13) = 3.6055513$ verir ve her $N \le 200$ için en çok $10^{-11}$ farkla @eq:psum-gauss-sum ile uyuşur.

::: check chk:psum-zeta
1. $G(8)$'i @eq:psum-gauss-sum eşitliğinden bulun ve tanımdan kontrol edin.
2. $\Lambda(s)$ integralinde, toplam $\vartheta(t)$ yerine $\vartheta(t)^2$ ile $\mathbb{Z}^2$ üzerinden olsaydı, $0$ yakınında $t^{-1/2}$'nin yerini $t$'nin hangi kuvveti alırdı?
3. $N$, $4$ modülünde $1$, $0$, $3$ ya da $2$ iken $|G(N)|^2$'nin sırasıyla $N$, $2N$, $N$ ya da $0$ olduğunu gösterin.
:::
