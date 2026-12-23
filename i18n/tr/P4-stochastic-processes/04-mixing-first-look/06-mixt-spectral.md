---
title: "Spektral aralık"
source: content/P4-stochastic-processes/04-mixing-first-look/06-mixt-spectral.md
source_hash: "5ab2ef83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bağlaşımlar her zincir için bir fikre ihtiyaç duyar. [[reversible-chain|Tersinir zincirler]] için yalnızca $P$'nin özdeğerlerine ihtiyaç duyan bir yöntem vardır. Bu kısımda ve sonrakinin teoreminde $P$ ayrıntılı dengeyi sağlar (@def:reversible-chain): bütün $x, y \in S$ için $\pi(x) P(x, y) = \pi(y) P(y, x)$'tir.

## Simetrik bir matris

$N = |S|$ olsun. $f, g : S \to \mathbb{R}$ fonksiyonları için şunları yazarız:
$$ \langle f, g \rangle_\pi = \sum_{x \in S} \pi(x) f(x) g(x) , \qquad \pi(f) = \langle f, 1 \rangle_\pi = \sum_x \pi(x) f(x) . $$
Ayrıntılı denge $\langle Pf, g \rangle_\pi = \langle f, Pg \rangle_\pi$ olduğunu söyler. Matris diliyle, $\sqrt{\pi(x)/\pi(y)} \, P(x, y) = \sqrt{\pi(y)/\pi(x)} \, P(y, x)$ olduğundan
$$ A(x, y) = \sqrt{\pi(x)} \, P(x, y) \, \frac{1}{\sqrt{\pi(y)}} $$ {#eq:mixt-symmetrized}
matrisi simetriktir. A1'deki spektral teorem (@thm:spectral-real) gereğince $A$'nın gerçek özdeğerleri ve özvektörlerden oluşan ortonormal bir $\mathbf{q}_1, \ldots, \mathbf{q}_N$ tabanı vardır. O zaman $f_j(x) = \mathbf{q}_j(x)/\sqrt{\pi(x)}$ fonksiyonları şunları sağlar:
$$ P f_j = \lambda_j f_j , \qquad \langle f_i, f_j \rangle_\pi = \mathbf{1}_{\{i = j\}} . $$ {#eq:mixt-eigenbasis}

::: lemma lem:mixt-eigenvalues-range (Özdeğerler nerededir) {lean="none: the proof needs the spectral theorem for the inner product weighted by the stationary law, which is not in Lean yet"}
$P$ indirgenemez ve tersinir olsun. O zaman bütün özdeğerleri gerçektir ve $[-1, 1]$ aralığındadır. 1 özdeğeri basittir ve özfonksiyonları sabit fonksiyonlardır. $P$ aperiyodik ise $-1$ bir özdeğer değildir. $P$ tembel ise hiçbir özdeğer negatif değildir.
:::

::: proof
$f \ne 0$ ile $Pf = \lambda f$ olsun ve $|f(x)|$, $|f|$'nin maksimumu olsun. O zaman $|\lambda| |f(x)| = |\sum_y P(x, y) f(y)| \le |f(x)|$'tir, dolayısıyla $|\lambda| \le 1$'dir.

$\lambda = 1$ ve $f(x)$, $f$'nin maksimumu ise $f(x)$, en çok $f(x)$ olan değerlerin bir ortalamasıdır. Demek ki $P(x, y) > 0$ olduğunda $f(y) = f(x)$'tir ve indirgenemezlik gereğince $f$ sabittir.

$P$ aperiyodik ve $Pf = -f$ olsun. @prop:markov-positive-power gereğince $P^m$'nin bütün elemanlarının pozitif olduğu, çift sayı olan bir $m$ vardır. O zaman $P^m f = f$'dir ve $P^m$ indirgenemezdir, dolayısıyla son adım gereğince $f$ sabittir. Sabit bir $f$ için $Pf = f$'dir, dolayısıyla $f = 0$'dır.

$P$ tembel ise $2P - I$, özdeğerleri $2 \lambda_j - 1$ olan bir geçiş matrisidir ve ayrıntılı dengeyi sağlar. Demek ki $2 \lambda_j - 1 \ge -1$'dir.
:::

Özdeğerleri $1 = \lambda_1 > \lambda_2 \ge \cdots \ge \lambda_N \ge -1$ biçiminde numaralarız.

::: definition def:mixt-spectral-gap (Bir zincirin spektral aralığı)
$P$ indirgenemez ve tersinir olsun. Bu zincir için **spektral aralık** (spectral gap) $\gamma = 1 - \lambda_2$'dir. Mutlak spektral aralığı şudur:
$$ \gamma_* = 1 - \lambda_* , \qquad \lambda_* = \max \{ |\lambda_j| : 2 \le j \le N \} . $$
:::

::: lean def:mixt-spectral-gap
:::

Demek ki $0 \le \gamma_* \le \gamma$'dır. Tembel bir zincir için bütün özdeğerler negatif değildir ve $\gamma_* = \gamma$'dır. Tembel olmayan bir zincir için $-1$'e yakın bir özdeğer, $\gamma$ büyük olduğu hâlde $\gamma_*$'ı küçük yapabilir. Uzunluğu çift sayı olan bir döngü üzerinde her zaman hareket eden yürüyüşün $-1$ özdeğeri vardır ve $\gamma_* = 0$'dır. Karışma $P$'nin kuvvetleriyle ilgilidir, dolayısıyla onun için önemli olan aralık $\gamma_*$'dır. Sonraki kısmın iletkenliği $\gamma$ ile ilgilidir.

::: definition def:mixt-relaxation-time (Gevşeme zamanı)
İndirgenemez, aperiyodik ve tersinir bir zincirin **gevşeme zamanı** (relaxation time) $t_{\mathrm{rel}} = 1/\gamma_*$'dır.
:::

::: lean def:mixt-relaxation-time
:::

Ad, bir ortalamanın sönmesinden gelir. $\pi(f) = 0$ ise @eq:mixt-eigenbasis, $\langle P^t f, P^t f \rangle_\pi \le \lambda_*^{2t} \langle f, f \rangle_\pi$ verir ve $\lambda_*^t \le e^{-t/t_{\mathrm{rel}}}$'dir. Demek ki $t_{\mathrm{rel}}$ adım, $\langle \cdot , \cdot \rangle_\pi$'nin normunda, $P^t f$'nin ortalamasından sapmasını en az $e$ çarpanıyla küçültür. Karışma zamanı daha fazlasını ister, çünkü tek bir başlangıçtan dağılımı ister.

## Karışma zamanı için sınırlar

$y \mapsto \mathbf{1}_{\{y = z\}}/\pi(z)$ fonksiyonunu $f_1, \ldots, f_N$ tabanında açın. Katsayıları $f_j(z)$'dir. $P^t$ uygulayın ve $x$'teki değeri alın:
$$ \frac{P^t(x, z)}{\pi(z)} = \sum_{j = 1}^N \lambda_j^t f_j(x) f_j(z) = 1 + \sum_{j = 2}^N \lambda_j^t f_j(x) f_j(z) . $$ {#eq:mixt-expansion}
Burada $f_1 = 1$'dir. $t = 0$ ve $x = z$ için $\sum_j f_j(x)^2 = \frac{1}{\pi(x)}$ elde ederiz.

::: theorem thm:mixt-spectral-bounds (Gevşeme zamanı ve karışma zamanı) {lean="none: the proof needs the expansion in eigenvectors for the weighted inner product, which is not in Lean yet"}
$P$ indirgenemez, aperiyodik ve tersinir olsun, $\pi_{\min} = \min_x \pi(x)$ ve $0 < \varepsilon < \frac12$ olsun. O zaman
$$ (t_{\mathrm{rel}} - 1) \log \frac{1}{2 \varepsilon} \le t_{\mathrm{mix}}(\varepsilon) \le \Big\lceil t_{\mathrm{rel}} \log \frac{1}{\varepsilon \, \pi_{\min}} \Big\rceil . $$
:::

::: proof
*Üst sınır.* @eq:mixt-expansion ve Cauchy-Schwarz eşitsizliği gereğince
$$ \Big| \frac{P^t(x, z)}{\pi(z)} - 1 \Big| \le \lambda_*^t \Big( \sum_j f_j(x)^2 \Big)^{1/2} \Big( \sum_j f_j(z)^2 \Big)^{1/2} = \frac{\lambda_*^t}{\sqrt{\pi(x) \pi(z)}} \le \frac{\lambda_*^t}{\pi_{\min}} . $$
$\lambda_* = 1 - \gamma_* \le e^{-\gamma_*}$ olduğundan $d(t) \le s(t) \le \lambda_*^t / \pi_{\min} \le e^{-t/t_{\mathrm{rel}}}/\pi_{\min}$'dir. Bu, $t \ge t_{\mathrm{rel}} \log \frac{1}{\varepsilon \pi_{\min}}$ için en çok $\varepsilon$'dur.

*Alt sınır.* $\lambda_* = 0$ ise $t_{\mathrm{rel}} = 1$'dir ve sınır $0$'dır. Aksi hâlde $\lambda \ne 1$, $|\lambda| = \lambda_*$ olan bir özdeğer, $f$ bir özfonksiyon ve $|f(x)|$, $|f|$'nin maksimumu olsun. $f$ sabitlere dik olduğundan $\pi(f) = 0$'dır. Demek ki
$$ \lambda_*^t |f(x)| = |P^t f(x) - \pi(f)| \le \sum_y |P^t(x, y) - \pi(y)| \, |f(y)| \le 2 d(t) \, |f(x)| . $$
Dolayısıyla $\lambda_*^t \le 2 d(t)$'dir. $t = t_{\mathrm{mix}}(\varepsilon)$ için bu, $t \log \frac{1}{\lambda_*} \ge \log \frac{1}{2 \varepsilon}$ verir. Son olarak $\log \frac{1}{\lambda_*} \le \frac{1}{\lambda_*} - 1 = \frac{\gamma_*}{1 - \gamma_*} = \frac{1}{t_{\mathrm{rel}} - 1}$'dir.
:::

İki sınırın oranı, sabitler dışında, $\log(1/\pi_{\min})$ çarpanıdır. $N$ durum üzerinde düzgün bir dağılım için bu $\log N$'dir: döngü için küçüktür, ama hiperküp için $n \log 2$'dir. Alt sınır her seferinde bir özfonksiyon için geçerlidir, üst sınır ise hepsini birden hesaba katar.

## Özdeğerleri bilinen iki zincir

Kısım 4.3'teki iki yürüyüşün özdeğerleri kapalı biçimdedir (@fig:mixt-spectrum).

::: proposition prop:mixt-eigenvalues (Döngünün ve hiperküpün özdeğerleri) {lean="none: the spectrum of the cycle and of the hypercube needs the characters of the group, which are not in Lean yet"}

1. $n \ge 3$ için $\mathbb{Z}_n$ üzerindeki tembel yürüyüşün özdeğerleri, $k = 0, \ldots, n - 1$ için $\frac12 (1 + \cos \frac{2 \pi k}{n})$'dir. Demek ki $\gamma = \gamma_* = \frac12 (1 - \cos \frac{2 \pi}{n})$'dir ve
$$ \frac{n^2}{\pi^2} \le t_{\mathrm{rel}} \le \frac{n^2}{4} . $$
2. $\{0, 1\}^n$ üzerindeki tembel yürüyüşün özdeğerleri, $k = 0, \ldots, n$ için, katlılığı $\binom nk$ olan $1 - \frac kn$'dir. Demek ki $\gamma = \gamma_* = \frac1n$ ve $t_{\mathrm{rel}} = n$'dir.
:::

::: proof
1. $\mathbb{Z}_n$ üzerindeki $e_k(x) = e^{2 \pi i k x/n}$ fonksiyonu şunu sağlar:
$$ P e_k(x) = \tfrac12 e_k(x) + \tfrac14 e_k(x + 1) + \tfrac14 e_k(x - 1) = \tfrac12 \big( 1 + \cos \tfrac{2 \pi k}{n} \big) e_k(x) . $$
Bu $n$ fonksiyon doğrusal bağımsızdır, çünkü geometrik bir toplam onların dik olduğunu gösterir. Demek ki $n$ özdeğerin hepsini verirler. $u = \frac{2 \pi}{n}$ ile $\gamma = \frac12 (1 - \cos u) = \sin^2 \frac u2$'dir. $0 \le \frac u2 \le \frac \pi2$ için $\frac u2$'nin sinüsü $\frac2\pi \cdot \frac u2 = \frac 2n$ ile $\frac u2 = \frac \pi n$ arasındadır. Demek ki $\frac{4}{n^2} \le \gamma \le \frac{\pi^2}{n^2}$'dir.

2. $A \subseteq \{1, \ldots, n\}$ için $\chi_A(x) = \prod_{i \in A} (-1)^{x_i}$ olsun. Bir $i$ koordinatı seçin ve oraya hilesiz bir bit koyun. $i \notin A$ ise $\chi_A$ değişmez. $i \in A$ ise yeni değeri, her biri $\frac12$ olasılıkla, $+1$ ya da $-1$'dir ve ortalaması $0$'dır. Demek ki $P \chi_A = (1 - \frac{|A|}{n}) \chi_A$'dır. $A \ne B$ için $\chi_A \chi_B$ çarpımı, bunların yalnız birinde olan elemanların boş olmayan $C$ kümesi için $\chi_C$'dir ve ortalaması $0$'dır. Demek ki $2^n$ fonksiyon diktir ve bütün özdeğerleri verirler.
:::

::: figure fig:mixt-spectrum {fig=p4-mixt-spectrum width=1.0 panels=2}
İki tembel yürüyüşün özdeğerleri, katlılıklarıyla. Döngünün 1'e yakın özdeğerleri vardır ve $0.0245$ olan aralığını görmek zordur. Hiperküpün $2^8 = 256$ durumu vardır ve aralığı $\frac18$'dir.
:::

::: example ex:mixt-compare (İki zincir için üç sınır)
$\varepsilon = \frac14$ alın ve 20 durumlu döngü ile $\{0, 1\}^{20}$ üzerindeki tembel yürüyüşleri alın. Döngü için $t_{\mathrm{rel}} \approx 40.86$ ve $\pi_{\min} = \frac1{20}$'dir. Hiperküp için $t_{\mathrm{rel}} = 20$ ve $\pi_{\min} = 2^{-20}$'dir.

| | döngü, $n = 20$ | hiperküp, $n = 20$ |
| --- | --- | --- |
| $t_{\mathrm{rel}}$ ile alt sınır | 28 | 14 |
| kesin $t_{\mathrm{mix}}(\frac14)$ | 38 | 39 |
| $t_{\mathrm{rel}}$ ile üst sınır | 180 | 305 |
| bir bağlaşımla üst sınır | 400 | 88 |

Döngü için alt sınır gerçeğe yakındır, çünkü az sayıda özdeğer 1'e yakındır. Hiperküp için $20$ özdeğer $\lambda_2$'ye eşittir ve bağlaşım kazanır. $\lambda_*$ yerine bütün özdeğerleri kullanan bir sınır 45 verir (@exr:mixt-l2).
:::

::: algorithm alg:mixt-gap (Kuvvet yöntemiyle spektral aralık) {lean="none: the proof that the power method is correct needs the expansion in eigenvectors, which is not in Lean yet"}
Fonksiyon, @eq:mixt-symmetrized ile verilen $A$ ile $\frac12 (I + A)$ matrisini rastgele bir vektöre tekrar tekrar uygular ve 1 özdeğerinin $\sqrt \pi$ özvektörü boyunca olan kısmı çıkarır. $\frac12 (I + A)$'nın özdeğerleri negatif değildir, dolayısıyla vektör $\lambda_N$'ninkine değil, $\lambda_2$'nin özvektörüne döner. $\lambda_2$'nin kestirimi, $A$'nın $\sqrt \pi$'nin tümleyeni üzerindeki bir [[rayleigh-quotient|Rayleigh bölümü]]dür, dolayısıyla hiçbir zaman $\lambda_2$'nin üstünde değildir.

```go file=examples/P4/mixing/mixing.go region=gap
// Gap estimates the spectral gap 1 - lambda_2 of an irreducible reversible chain P with the stationary law pi and
// lambda_2 > -1. It runs the power method on (I + A)/2, where A(x, y) = sqrt(pi(x)/pi(y)) P(x, y) is symmetric, and
// keeps the vector orthogonal to the eigenvector sqrt(pi) of the eigenvalue 1. The estimate is never below the gap,
// up to rounding. Only the chain that always jumps between two states has lambda_2 = -1.
func Gap(P Matrix, pi []float64, steps int, rng *rand.Rand) float64 {
    n := len(P)
    v, w := make([]float64, n), make([]float64, n)
    for x := range v {
        v[x] = rng.NormFloat64()
    }
    lambda := 0.0
    for range steps {
        dot, norm := 0.0, 0.0
        for x := range v {
            dot += v[x] * math.Sqrt(pi[x])
        }
        for x := range v {
            v[x] -= dot * math.Sqrt(pi[x])
            norm += v[x] * v[x]
        }
        lambda = 0
        for x := range v {
            w[x] = 0
            for y := range v {
                w[x] += math.Sqrt(pi[x]/pi[y]) * P[x][y] * v[y]
            }
            lambda += v[x] * w[x] / norm
        }
        for x := range v {
            v[x] = (v[x] + w[x]) / 2 / math.Sqrt(norm)
        }
    }
    return 1 - lambda
}
```
:::

$\lambda_3$ sonraki farklı özdeğer olmak üzere, hata her adımda $\big( \frac{1 + \lambda_3}{1 + \lambda_2} \big)^2$ ile çarpılarak düşer. Küçük bir aralık, zincirin kendisi gibi, çok adım gerektirir.

::: check chk:mixt-spectral
1. $P(0, 1) = a$ ve $P(1, 0) = b$ olan, iki durum üzerindeki zincirin özdeğerleri 1 ve $1 - a - b$'dir. $a = b = 0.9$ için $\gamma$ ve $\gamma_*$'ı bulun.
2. Tersinir bir zincirin tembel biçiminin özdeğerleri nelerdir?
3. 1000 durum üzerinde, dağılımı düzgün olan tembel ve tersinir bir zincirin aralığı $\gamma = 0.01$'dir. $t_{\mathrm{mix}}(\frac14)$'ü iki yandan sınırlayın.
:::
