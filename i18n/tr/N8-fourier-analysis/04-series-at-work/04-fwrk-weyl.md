---
title: "Weyl'in eşit dağılım teoremi"
source: content/N8-fourier-analysis/04-series-at-work/04-fwrk-weyl.md
source_hash: "0b44c86a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, Kısım 4.1'deki sayımları bir teoreme dönüştürür. Araç, bir diziyi aralıklar yerine $e^{2\pi i k x}$ dalgalarıyla test etmemizi sağlayan Fejér teoremidir. Bu kısımda fonksiyonların periyodu $1$'dir ve $x - \lfloor x \rfloor$, $x$'in kesir kısmıdır.

## Ölçüt

::: definition def:fwrk-uniform-distribution (1 modülünde düzgün dağılım)
Gerçek sayılardan oluşan bir $x_1, x_2, \dots$ dizisi, bütün $0 \le a < b \le 1$ için şu koşulu sağlıyorsa $1$ modülünde düzgün dağılımlıdır:
$$ \lim_{N \to \infty} \frac{1}{N} \, \# \{ 1 \le n \le N : x_n - \lfloor x_n \rfloor \in [a, b) \} = b - a . $$
:::

::: lean def:fwrk-uniform-distribution
:::

Her aralık, terimlerden uzunluğunun öngördüğü payı alır.

::: theorem thm:fwrk-weyl-criterion (Weyl ölçütü) {lean="none: Mathlib has no uniform distribution modulo 1 and no Weyl criterion"}
Gerçek sayılardan oluşan bir $x_1, x_2, \dots$ dizisi için aşağıdakiler denktir.

1. Dizi $1$ modülünde düzgün dağılımlıdır.
2. Periyodu $1$ olan her sürekli $f : \mathbb{R} \to \mathbb{C}$ için $\frac{1}{N} \sum_{n=1}^{N} f(x_n) \to \int_0^1 f(x) \, dx$ olur.
3. Her $k \ne 0$ tam sayısı için $\frac{1}{N} \sum_{n=1}^{N} e^{2\pi i k x_n} \to 0$ olur.
:::

::: proof
$\operatorname{av}_N(f) = \frac{1}{N} \sum_{n \le N} f(x_n)$ ve $I(f) = \int_0^1 f$ yazın. İkisi de $f$'ye göre doğrusaldır, ikisi de gerçek $f$ için monotondur; ayrıca $|\operatorname{av}_N(f)| \le \sup |f|$ ve $|I(f)| \le \sup |f|$ olur.

(1)'den (2) çıkar. Gerçek $f$'yi ele almak yeter. Periyodu $1$ olan ve her $[\frac{j}{m}, \frac{j+1}{m})$ aralığında sabit olan bir $s$ fonksiyonu için, $s(x_n)$ yalnızca $x_n - \lfloor x_n \rfloor$'e bağlı olduğundan, (1) koşulu ve doğrusallık $\operatorname{av}_N(s) \to I(s)$ verir. $\varepsilon > 0$ olsun. $f$ fonksiyonu @thm:heine-cantor gereğince $[0, 1]$ üzerinde, dolayısıyla periyodiklikle $\mathbb{R}$ üzerinde düzgün süreklidir. $|x - y| \le \frac1m$ olduğunda $|f(x) - f(y)| < \varepsilon$ olacak biçimde bir $m$ seçin ve $[\frac jm, \frac{j+1}{m})$ üzerinde $s = f(\frac jm)$ olsun. O zaman her yerde $|f - s| < \varepsilon$ olur, dolayısıyla
$$ |\operatorname{av}_N(f) - I(f)| \le |\operatorname{av}_N(f - s)| + |\operatorname{av}_N(s) - I(s)| + |I(s - f)| < 2\varepsilon + |\operatorname{av}_N(s) - I(s)| . $$
Son terim $0$'a yakınsar ve $\varepsilon$ keyfîydi.

(2)'den (3) çıkar. $k \ne 0$ için $[0, 1]$ üzerindeki integrali $0$ olan $f(x) = e^{2\pi i k x}$ fonksiyonunu alın.

(3)'ten (2) çıkar. Bir $P(x) = \sum_{|k| \le K} a_k e^{2\pi i k x}$ trigonometrik polinomu için (3) koşulu $\operatorname{av}_N(P) \to a_0 = I(P)$ verir. $f$ sürekli ve periyodu $1$ olsun; $\varepsilon > 0$ olsun. $g(\theta) = f(\theta/2\pi)$ fonksiyonu $\mathbb{T}$ üzerinde süreklidir ve @thm:fejr-fejer gereğince Fejér ortalamaları $g$'ye düzgün yakınsar. $g$'nin bir Fejér ortalaması, $\theta$'ya göre bir trigonometrik polinomdur. $\theta = 2\pi x$ koymak, her yerde $|f - P| < \varepsilon$ olan bir $P$ trigonometrik polinomu verir. İlk adımdaki kestirim, $s$ yerine $P$ ile, ispatı bitirir.

(2)'den (1) çıkar. $0 \le a < b \le 1$ ve $\varepsilon > 0$ sabit olsun. $a = 0$, $b = 1$ durumu aşikârdır, dolayısıyla $b - a < 1$ olsun. $E$, $x - \lfloor x \rfloor \in [a, b)$ olan $x$ noktalarının kümesi, $\chi$ da onun gösterge fonksiyonu olsun. $d_+(x)$, $x$'in $E$'ye uzaklığı, $d_-(x)$ ise $x$'in $E$'nin içinin tümleyenine uzaklığı olsun. Şunları koyun:
$$ g_+ = \max\Big(0, 1 - \frac{d_+}{\varepsilon}\Big) , \qquad g_- = \min\Big(1, \frac{d_-}{\varepsilon}\Big) . $$
Uzaklık fonksiyonları süreklidir ve bunların periyodu $1$'dir. O zaman $g_- \le \chi \le g_+$ olur, $E$'ye uzaklığı en az $\varepsilon$ olan yerde $g_+ = 0$'dır ve $[a + \varepsilon, b - \varepsilon]$ üzerinde $g_- = 1$'dir. Demek ki $I(g_+) \le b - a + 2\varepsilon$ ve $I(g_-) \ge b - a - 2\varepsilon$ olur. Monotonluk gereğince $\operatorname{av}_N(g_-) \le \frac1N \# \{ n \le N : x_n \in E \} \le \operatorname{av}_N(g_+)$ olur. $N \to \infty$ alıp $g_\pm$ için (2)'yi kullanınca, ortadaki terimin her yığılma noktası $[b - a - 2\varepsilon, b - a + 2\varepsilon]$ içindedir. $\varepsilon$ keyfî olduğundan oran $b - a$'ya yakınsar.
:::

\(1) ile (3)'ün denkliğine **Weyl ölçütü** (Weyl's criterion) denir [@weyl1916]. Bu ölçüt sonsuz sayıda aralığın yerine sayılabilir çoklukta toplam koyar ve her toplam cebirle kestirilebilir.

## Bir sayının katları

::: theorem thm:fwrk-equidistribution (Katların eşit dağılımı) {lean="none: Mathlib has no uniform distribution modulo 1 of sequences"}
$x_n = n\alpha$ dizisi, ancak ve ancak $\alpha$ irrasyonel ise $1$ modülünde düzgün dağılımlıdır.
:::

::: proof
$\alpha$ irrasyonel ve $k \ne 0$ olsun. O zaman $k\alpha$ bir tam sayı değildir, dolayısıyla $r = e^{2\pi i k \alpha} \ne 1$ olur. Geometrik toplam şunu verir:
$$ \Big| \frac1N \sum_{n=1}^{N} e^{2\pi i k n \alpha} \Big| = \frac{1}{N} \Big| r \, \frac{r^N - 1}{r - 1} \Big| \le \frac{2}{N |r - 1|} = \frac{1}{N |\sin \pi k \alpha|} , $$ {#eq:fwrk-geometric}
ve bu $0$'a yakınsar. @thm:fwrk-weyl-criterion gereğince dizi düzgün dağılımlıdır. Şimdi $p$ ve $q \ge 1$ tam sayılar olmak üzere $\alpha = p/q$ olsun. O zaman her $n\alpha - \lfloor n\alpha \rfloor$ kesir kısmı $0, \frac1q, \dots, \frac{q-1}{q}$ sayılarından biridir. Uzunluğu $\frac{1}{2q}$ olan $[\frac{1}{2q}, \frac1q)$ aralığı bunların hiçbirini içermez.
:::

$\alpha = \sqrt2$, $N = 1000$ ve $k = 1$ için (3)'teki ortalamanın mutlak değeri $0.00064$, @eq:fwrk-geometric sınırı ise $0.00104$'tür. $k\sqrt2$ bir tam sayıya yakınken sınır büyür: $k = 12$ için $12\sqrt2 = 16.97$'dir, ortalama $0.01062$ ve sınır $0.01083$'tür. İlk $10^6$ kesir kısmından tam olarak $500\,002$ tanesi $[0, \frac12)$ içindedir.

Weyl 1916'da çok daha fazlasını ispatladı. Aşağıdaki sonuç ispatsız ifade edilmiştir.

::: proposition prop:fwrk-polynomial-sequences (Polinom dizileri) {lean="none: Mathlib has no uniform distribution modulo 1 and no Weyl differencing"}
$p(x) = a_d x^d + \dots + a_1 x + a_0$ polinomunun katsayıları gerçek olsun ve $a_1, \dots, a_d$'den en az biri irrasyonel olsun. O zaman $p(1), p(2), \dots$ dizisi $1$ modülünde düzgün dağılımlıdır [@weyl1916].
:::

$p(x) = \alpha x^2$ için (3)'teki ortalamalar artık geometrik toplamlar değildir. Modern ispat, van der Corput'un fark teoremini kullanır [@kuipers1974, Bölüm 1]; @exr:fwrk-squares alıştırması bu teoremi uygular.

::: algorithm alg:fwrk-equidistribution (Katların sayımları ve Weyl toplamları)
1. girdi: bir gerçek $\alpha$, bir $[a, b) \subset [0, 1)$ aralığı, bir $N$ uzunluğu ve en büyük frekans $K$
2. $c \leftarrow 0$ ve $1 \le k \le K$ için $S_k \leftarrow 0$
3. $n = 1, \dots, N$ için: $x \leftarrow n\alpha - \lfloor n\alpha \rfloor$; $a \le x < b$ ise $c \leftarrow c + 1$; her $k$ için $S_k \leftarrow S_k + e^{2\pi i k x}$
4. $c$ değerini ve $1 \le k \le K$ için $|S_k|/N$ değerlerini döndürün
:::

```go file=examples/N8/heat/heat.go region=equidistribution
count := 0
sums := make([]complex128, k+1)
for n := 1; n <= length; n++ {
    x := float64(n) * alpha
    x -= math.Floor(x)
    if a <= x && x < b {
        count++
    }
    for j := 1; j <= k; j++ {
        sums[j] += cmplx.Exp(complex(0, 2*math.Pi*float64(j)*x))
    }
}
```

## İkinin kuvvetlerinin ilk basamakları

$2, 4, 8, 16, 32, 64, 128, 256, 512, 1024$ kuvvetlerinin onda üçü $1$ ile başlar. İlk $1000$ kuvvetten $301$ tanesi $1$ ile başlar.

::: corollary cor:fwrk-benford (İkinin kuvvetlerinin ilk basamakları) {lean="none: Mathlib has no uniform distribution modulo 1"}
Her $d \in \{1, \dots, 9\}$ rakamı için, $2^n$'nin $d$ ile başladığı $n \le N$ sayılarının oranı, $N \to \infty$ iken $\log_{10}(1 + \frac1d)$'ye yakınsar.
:::

::: proof
$2^n$ sayısı, ancak ve ancak bir $m \ge 0$ tam sayısı için $d \cdot 10^m \le 2^n < (d + 1) 10^m$ ise $d$ ile başlar. Logaritma alınca bu, $\log_{10} d \le n \log_{10} 2 - m < \log_{10}(d + 1)$ demektir. İki uç da $[0, 1]$ içindedir, dolayısıyla $n \log_{10} 2 - m \in [0, 1)$ olur ve bu, $m = \lfloor n \log_{10} 2 \rfloor$ olmasını zorunlu kılar. Demek ki koşul, $n \log_{10} 2$'nin kesir kısmının $[\log_{10} d, \log_{10}(d + 1))$ içinde olmasıdır. $\log_{10} 2$ sayısı irrasyoneldir. Gerçekten, $p, q \ge 1$ tam sayılarıyla $\log_{10} 2 = p/q$ olması $2^q = 10^p$ verirdi, ama $5$, $10^p$'yi böler ve $2^q$'yu bölmez. @thm:fwrk-equidistribution gereğince oran $\log_{10}(d + 1) - \log_{10} d$'ye yakınsar.
:::

$d = 1$ için limit $\log_{10} 2 = 0.30103$, $d = 9$ için $0.04576$'dır. Benford bu oranları, nehir alanlarından sokak adreslerine kadar yirmi veri tablosunda buldu [@benford1938]. N10 buna Benford yasası der ve aynı sonucu ispatlar. @fig:fwrk-digits içindeki resim düzeneği gösteriyor. $n \log_{10} 2$'nin kesir kısımları $[0, 1)$ üzerine eşit olarak yayılır ve $d$ rakamına, uzunluğu $\log_{10}(1 + \frac1d)$ olan bir aralık düşer.

::: figure fig:fwrk-digits {fig=n8-fwrk-digits panels=2 width=1.0}
(a)~$n = 1, \dots, 60$ için $n \log_{10} 2$'nin, $\log_{10} d$ noktalarında $1$'den $9$'a kadar olan rakamların aralıklarına bölünmüş $[0, 1)$ üzerindeki kesir kısımları. (b)~Logaritmik bir ölçekte $10 \le N \le 1000$ için, $2^n$'nin $1$ ile başladığı $n \le N$ sayılarının oranı ve $0.30103$ limiti. Oran $N = 10$ ve $N = 100$'de $0.3$, $N = 1000$'de $0.301$'dir.
:::

::: check chk:fwrk-weyl
1. $x_n = 0.1 n$ dizisi @def:fwrk-uniform-distribution koşulunu neden sağlamaz? Hiç terim almayan bir aralık bulun.
2. $x_n$, $1$ modülünde düzgün dağılımlı ise her gerçek $c$ için $x_n + c$'nin de öyle olduğunu gösterin.
3. $5 \log_{10} 2$'nin $0.50515$ olan kesir kısmı için $2^n$ hangi rakamla başlar? $2^5$ ile kontrol edin.
:::
