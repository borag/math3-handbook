---
title: "Euler ve Maclaurin toplaması"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/03-anzf-euler-maclaurin.md
source_hash: "f3a9c2e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\zeta(2)$'yi kalemle bulalım. Birinci terim $1$'dir. Ötekiler $\int_2^\infty x^{-2} \, dx = 0.5$ integraline yakındır. Şimdi $n = 2$'deki terimin yarısını, yani $0.125$'i, sonra da $\frac{2}{12} \cdot 2^{-3} = 0.0208333$'ü ekleyin:
$$ 1 + 0.5 + 0.125 + 0.0208333 = 1.6458333 . $$ {#eq:anzf-by-hand}
Gerçek değer $\frac{\pi^2}{6} = 1.6449341$'dir. Hata $0.0009$'dur ve serinin bunun için binden fazla terime ihtiyacı vardır. İki düzeltme nereden gelir ve gerçek değer olmadan hata nasıl bilinir? Cevap karmaşık $s$ için de geçerlidir.

## Periyodik Bernoulli fonksiyonları

Düzeltmeler kısmi integrasyondan gelir. Bunun için ortalama değeri $0$ olan ve her biri bir sonrakinin türevinin bir katı olan fonksiyonlar gerekir. $k \ge 0$ için $B_k(x) = \sum_{j = 0}^{k} \binom kj B_j \, x^{k - j}$ olsun. İlkleri $B_1(x) = x - \frac12$, $B_2(x) = x^2 - x + \frac16$ ve $B_3(x) = x^3 - \frac32 x^2 + \frac12 x$'tir. Üç olgu kullanırız.

1. $B_k'(x) = k B_{k - 1}(x)$'tir, çünkü $(k - j) \binom kj = k \binom{k - 1}{j}$'dir.
2. $k \ge 2$ için $B_k(0) = B_k(1) = B_k$'dir. $1$'deki değer $\sum_{j \le k} \binom kj B_j$'dir ve $j \le k - 1$ üzerinden toplam @prop:laur-bernoulli gereğince $0$'dır.
3. $k \ge 1$ için $\int_0^1 B_k(x) \, dx = 0$'dır; bu, ilk iki olgunun $k + 1$ için kullanılmasıyla çıkar.

::: definition def:anzf-periodic-bernoulli (Periyodik Bernoulli fonksiyonu)
$k \ge 1$ için, gerçek $x$'lerde $\tilde B_k(x) = B_k(\{x\})$ olan fonksiyona $k$ indisli **periyodik Bernoulli fonksiyonu** (periodic Bernoulli function) denir.
:::

Demek ki $\tilde B_1(x) = \{x\} - \frac12$'dir ve bu fonksiyon tam sayılarda sıçrar. $k \ge 2$ için ikinci olgu, @fig:anzf-bernoulli içinde görüldüğü gibi, $\tilde B_k$'yi sürekli yapar.

::: figure fig:anzf-bernoulli {fig=t3-anzf-bernoulli width=0.95}
$[-1, 2]$ üzerinde ilk dört periyodik Bernoulli fonksiyonu. Birincisi tam sayılarda sıçrar. Ötekiler süreklidir. Her resmin kendi düşey ölçeği vardır.
:::

::: lemma lem:anzf-bernoulli-fourier (Bir Bernoulli fonksiyonundaki dalgalar)
$k \ge 2$ ve bütün gerçek $x$'ler için $\tilde B_k(x) = - \frac{k!}{(2\pi i)^k} \sum_{n \neq 0} \frac{e(nx)}{n^k}$'dir. Demek ki $m \ge 1$ için
$$ \tilde B_{2m}(x) = (-1)^{m + 1} \, \frac{2 \, (2m)!}{(2\pi)^{2m}} \sum_{n = 1}^\infty \frac{\cos 2\pi n x}{n^{2m}} . $$ {#eq:anzf-bernoulli-cos}
Özel olarak $B_{2m}$'nin işareti $(-1)^{m + 1}$'dir ve bütün $x$'ler için $|\tilde B_{2m}(x)| \le |B_{2m}|$'dir.
:::

::: proof
Üçüncü olgu gereğince $\tilde B_k$'nin $c_0$ katsayısı $0$'dır. $n \neq 0$ ve $k \ge 2$ olsun. Kısmi integrasyon yapın. İkinci olgu gereğince sınır terimleri birbirini götürür, dolayısıyla $\int_0^1 B_k(x) e(-nx) \, dx = \frac{k}{2\pi i n} \int_0^1 B_{k - 1}(x) e(-nx) \, dx$'tir. $k = 1$ için sınır terimleri $\int_0^1 (x - \frac12) e(-nx) \, dx = -\frac{1}{2\pi i n}$ verir. Tümevarımla $\tilde B_k$'nin katsayısı $-\frac{k!}{(2\pi i n)^k}$'dir. $k \ge 2$ için bu sayıların toplamı mutlak yakınsar ve @lem:anzf-fourier-sum birinci formülü verir. $k = 2m$ için $n$ ve $-n$ terimleri toplanınca bir kosinüs verir ve $(2\pi i)^{2m} = (-1)^m (2\pi)^{2m}$'dir. @eq:anzf-bernoulli-cos formülündeki toplam mutlak değerce en büyük değerini, bütün kosinüslerin $1$ olduğu $x = 0$'da alır.
:::

## Formül

::: theorem thm:anzf-euler-maclaurin (Euler-Maclaurin formülü)
$M < N$ tam sayılar, $m \ge 1$ ve $f$, $[M, N]$ üzerinde $C^m$ sınıfından olsun. O zaman
$$ \sum_{n = M + 1}^{N} f(n) = \int_M^N f(x) \, dx + \sum_{k = 1}^{m} \frac{(-1)^k B_k}{k!} \big( f^{(k - 1)}(N) - f^{(k - 1)}(M) \big) + \frac{(-1)^{m + 1}}{m!} \int_M^N \tilde B_m(x) \, f^{(m)}(x) \, dx . $$ {#eq:anzf-euler-maclaurin}
:::

::: proof
Önce $m = 1$ olsun. $[n - 1, n]$ üzerinde $\tilde B_1(x) = x - n + \frac12$ ile kısmi integrasyon yapın. $\tilde B_1 f'$'nün integrali $\frac12 (f(n) + f(n - 1)) - \int_{n - 1}^n f(x) \, dx$'tir. Bunu $n = M + 1, \dots, N$ üzerinden toplayın. Birinci terimlerin toplamı $\sum_{n = M + 1}^N f(n) - \frac12 (f(N) - f(M))$'dir ve $-B_1 = \frac12$'dir. Bu, $m = 1$ için formüldür.

Formülün $m$ için doğru olduğunu ve $f$'nin $C^{m + 1}$ sınıfından olduğunu varsayın. İki ardışık tam sayı arasındaki her aralıkta $\frac{1}{m + 1} \tilde B_{m + 1}$'in türevi $\tilde B_m$'dir. Bu fonksiyon süreklidir ve her tam sayıdaki değeri $\frac{B_{m + 1}}{m + 1}$'dir. Demek ki kısmi integrasyon şunu verir:
$$ \int_M^N \tilde B_m \, f^{(m)} = \frac{B_{m + 1}}{m + 1} \big( f^{(m)}(N) - f^{(m)}(M) \big) - \frac{1}{m + 1} \int_M^N \tilde B_{m + 1} \, f^{(m + 1)} . $$
$\frac{(-1)^{m + 1}}{m!}$ ile çarpın ve bunu $m$ için formülde yerine koyun. Sonuç, $m + 1$ için formüldür.
:::

$m = 1$ durumu, katsayıları $1$ olan kısmi toplamadır (@thm:ands-partial-summation). Çoğu fonksiyon için $k$ üzerinden toplam $m \to \infty$ iken yakınsamaz, çünkü $|B_{2k}|$, $(2k)!/(2\pi)^{2k}$ gibi büyür. Sabit tutulan her $m$ için son integral sınırlanabilir.

## Sonlu bir toplam olarak zeta

$f(x) = x^{-s}$ için bütün türevler bilinir: $f^{(j)}(x) = (-1)^j s (s + 1) \cdots (s + j - 1) \, x^{-s - j}$. $k \ge 1$ için şunu koyun:
$$ T_k = T_k(s, N) = \frac{B_{2k}}{(2k)!} \, s (s + 1) \cdots (s + 2k - 2) \, N^{1 - s - 2k} . $$ {#eq:anzf-em-term}

::: theorem thm:anzf-zeta-em (Euler-Maclaurin formülüyle zeta)
$K \ge 0$ ve $N \ge 1$ tam sayılar, $\sigma > -2K - 1$ ve $s \neq 1$ olsun. O zaman
$$ \zeta(s) = \sum_{n = 1}^{N - 1} \frac{1}{n^s} + \frac{N^{1 - s}}{s - 1} + \frac{N^{-s}}{2} + \sum_{k = 1}^{K} T_k(s, N) + R_K , $$ {#eq:anzf-zeta-em}
$$ R_K = \frac{s (s + 1) \cdots (s + 2K + 1)}{(2K + 2)!} \int_N^\infty \big( B_{2K + 2} - \tilde B_{2K + 2}(x) \big) \, x^{-s - 2K - 2} \, dx , $$ {#eq:anzf-em-remainder}
$$ |R_K| \le \frac{|s + 2K + 1|}{\sigma + 2K + 1} \, |T_{K + 1}(s, N)| . $$ {#eq:anzf-em-bound}
@eq:anzf-zeta-em formülünün sağ tarafı $\sigma > -2K - 1$ için meromorftur ve yalnız bir kutbu, $1$'deki kutbu vardır. Demek ki formül, fonksiyonel denklem olmadan $\zeta$'yı bütün düzleme devam ettirir.
:::

Gerçek $s > -2K - 1$ için @eq:anzf-em-bound içindeki kesir $1$'dir: hata en çok, dışarıda bıraktığımız ilk terim kadardır. @eq:anzf-by-hand formülünde bu terim $T_2 = -\frac{1}{720} \cdot 2 \cdot 3 \cdot 4 \cdot 2^{-5} = -0.00104$'tür, gerçek hata ise $-0.0009$'dur.

::: proof
Formülü $\sigma > 1$ için ispatlarız, özdeşlik teoremiyle genişletiriz ve sonra integrali sınırlarız.

*Adım 1: $\sigma > 1$.* @eq:anzf-euler-maclaurin formülünü $[N, M]$ üzerinde $f(x) = x^{-s}$ için $m = 2K + 2$ ile kullanın ve $M \to \infty$ alın. $M$'deki bütün değerler $0$'a yakınsar ve son integral yakınsar. İki tarafa da $N^{-s}$ ekleyin. $f$'nin integrali $\frac{N^{1 - s}}{s - 1}$'dir; $k = 1$ terimi ile yeni $N^{-s}$'nin toplamı $\frac12 N^{-s}$'dir. Öteki tek $k$ sayıları $0$ verir, çünkü onlar için $B_k = 0$'dır. $k = 2j$ için terim $-\frac{B_{2j}}{(2j)!} f^{(2j - 1)}(N) = T_j$'dir. Demek ki @eq:anzf-zeta-em şununla geçerlidir:
$$ R_K = T_{K + 1} - \frac{s (s + 1) \cdots (s + 2K + 1)}{(2K + 2)!} \int_N^\infty \tilde B_{2K + 2}(x) \, x^{-s - 2K - 2} \, dx . $$
$\int_N^\infty x^{-s - 2K - 2} \, dx = \frac{N^{-s - 2K - 1}}{s + 2K + 1}$ olduğundan $T_{K + 1}$ terimi integralin altına girer ve @eq:anzf-em-remainder formülünü verir.

*Adım 2: devam.* @eq:anzf-em-remainder formülündeki integralin $[N, M]$ üzerindeki parçası @prop:cif-integral-holomorphic gereğince $s$'ye göre holomorftur. $\sigma \ge -2K - 1 + \delta$ için integrand en çok $2|B_{2K + 2}| \, x^{-1 - \delta}$'dır, dolayısıyla integraller $M \to \infty$ iken düzgün yakınsar. @thm:cif-weierstrass gereğince $R_K$, $\sigma > -2K - 1$ için holomorftur. @thm:cif-identity gereğince formül bu yarı düzlemde geçerlidir ve $K$ keyfîdir.

*Adım 3: bir işaret.* $g(x) = x^{-\sigma - 2K - 2}$ olsun. $\int_N^\infty \tilde B_{2K + 2}(x) \, g(x) \, dx$'in $0$ olduğunu veya $B_{2K + 2}$ ile aynı işareti taşıdığını ileri sürüyoruz. @eq:anzf-bernoulli-cos serisi düzgün yakınsar ve $g$ integrallenebilirdir, dolayısıyla terim terim integral alabiliriz. $n \ge 1$ için $\int_N^\infty \cos(2\pi n x) \, g(x) \, dx \ge 0$ olması yeter. Kısmi integrasyonla bu integral $\frac{1}{2\pi n} \int_N^\infty \sin(2\pi nx) \, (-g'(x)) \, dx$'tir. Burada $-g'$ pozitif ve azalandır. Her periyotta sinüsün pozitif yarısı önce, $-g'$'nün daha büyük olduğu yerde gelir. Demek ki her periyot $\ge 0$ olan bir sayı verir.

*Adım 4: sınır.* @lem:anzf-bernoulli-fourier gereğince $B_{2K + 2} - \tilde B_{2K + 2}(x)$ farkı her zaman ya $B_{2K + 2}$ ile aynı işarettedir ya da $0$'dır. Demek ki 3. adımla birlikte
$$ \int_N^\infty \big| B_{2K + 2} - \tilde B_{2K + 2}(x) \big| \, g(x) \, dx \le |B_{2K + 2}| \int_N^\infty g(x) \, dx = |B_{2K + 2}| \, \frac{N^{-\sigma - 2K - 1}}{\sigma + 2K + 1} . $$
$\frac{|s (s + 1) \cdots (s + 2K + 1)|}{(2K + 2)!}$ ile çarpın ve bir $|s + 2K + 1|$ çarpanı eksik olan $|T_{K + 1}|$ ile karşılaştırın.
:::

::: example ex:anzf-zero-value (Hatasız değerler)
$K = 0$ ve $N = 1$ olsun. O zaman $T_1 = \frac{s}{12}$'dir ve
$$ \zeta(s) = \frac{1}{s - 1} + \frac12 + \frac{s (s + 1)}{2} \int_1^\infty \big( \{x\} - \{x\}^2 \big) \, x^{-s - 2} \, dx \qquad (\sigma > -1) , $$ {#eq:anzf-zeta-first}
çünkü $B_2 - B_2(x) = x - x^2$'dir. $s = 0$'da son terim $0$'dır ve $\zeta(0) = -1 + \frac12 = -\frac12$'dir. Aynı şekilde $s = -1$'de $R_1 = 0$'dır ve $\zeta(-1) = -\frac12 + \frac12 - \frac{1}{12}$'dir.
:::

::: example ex:anzf-zeta-hundred (100 yüksekliğinde zeta)
Tabloda sonlu toplamın $s = \frac12 + 100i$'deki gerçek hatası ve @eq:anzf-em-bound sınırı vardır.

| $N$ | $K = 5$: hata | sınır | $K = 10$: hata | sınır |
|---|---|---|---|---|
| $20$ | $0.0135$ | $0.0516$ | $0.00133$ | $0.00325$ |
| $40$ | $2.4 \cdot 10^{-6}$ | $1.8 \cdot 10^{-5}$ | $2.7 \cdot 10^{-10}$ | $1.1 \cdot 10^{-9}$ |

$N = 40$ ve $K = 10$ ile $\zeta(\frac12 + 100i) = 2.6926199 - 0.0203860i$ ve altı basamağa kadar $|\zeta(\frac12 + 100i)| = 2.692697$ elde ederiz. Sınır bu basamakları ispatlar.
:::

Küçük $N$ için daha büyük bir $K$ sonucu kötüleştirir (@fig:anzf-em-error). $T_k$'den $T_{k + 1}$'e geçiş çarpanı yaklaşık $\big( \frac{|s| + 2k}{2\pi N} \big)^2$'dir, dolayısıyla terimler ancak $2\pi N$, $|s| + 2K$'dan büyükse küçülür. Kısım 2.9 bunu $N$ ve $K$'yı seçmek için kullanır.

::: figure fig:anzf-em-error {fig=t3-anzf-em-error width=0.85}
$K = 1$ (düz çizgi), $K = 5$ (kesik çizgi) ve $K = 10$ (noktalı) için, $\zeta(\frac12 + 100i)$'yi veren sonlu toplamın $N$'ye göre hatası. İnce düşey doğru olan $N = 100/2\pi = 15.9$'un sağında daha büyük bir $K$ daha küçük bir hata verir.
:::

Aynı formül $\zeta$'nın büyümesi için ilk bir sınır verir.

::: corollary cor:anzf-polynomial-growth (Polinom büyümesi)
Her gerçek $a$ için, yalnızca $a$'ya bağlı öyle $A$ ve $C$ sabitleri vardır ki $\sigma \ge a$ ve $|t| \ge 1$ için $|\zeta(s)| \le C |t|^A$'dır.
:::

::: proof
$\sigma \ge 2$ için $|\zeta(s)| \le \zeta(2)$'dir. $a \le \sigma \le 2$ olsun. $a > -2K - 1$ olacak biçimde $K \ge 0$ seçin ve @eq:anzf-zeta-em formülünde $N = 1$ koyun. Terimler $\frac{1}{s - 1}$, $s$'nin polinomları ve $R_K$'dır. @eq:anzf-em-bound gereğince bunların hepsi $O(|t|^{2K + 2})$'dir.
:::

## Uzunluğu |t| olan bir toplam

Sıradaki lemma bütün düzeltmeleri atar ve yaklaşık $|t|$ terimli bir toplam gerektirir. İşte $s = \frac12 + 100i$'deki sayılar; burada $A(x)$, $n \le x$ için $n^{-s}$'lerin toplamı artı $\frac{x^{1 - s}}{s - 1}$'dir.

| $x$ | $50$ | $100$ | $400$ | $1600$ |
|---|---|---|---|---|
| $\lvert \zeta(s) - A(x) \rvert$ | $0.0749$ | $0.0507$ | $0.0250$ | $0.0125$ |
| aynısı çarpı $\sqrt x$ | $0.530$ | $0.507$ | $0.500$ | $0.500$ |

::: lemma lem:anzf-approximation (Uzunluğu |t| olan bir toplamla zeta)
$\sigma_1 > 0$ olsun. $0 < \sigma \le \sigma_1$, $s \neq 1$, $x \ge 1$ ve $|t| \le 2x$ için,
$$ \zeta(s) = \sum_{n \le x} \frac{1}{n^s} + \frac{x^{1 - s}}{s - 1} + O(x^{-\sigma}) , $$ {#eq:anzf-approximation}
burada sabit yalnızca $\sigma_1$'e bağlıdır.
:::

::: proof
*Bir ilk durum.* $x = N$ bir tam sayı olsun ve yalnızca $|t| \le 4N$ olduğunu varsayın. $K = 0$ ile @eq:anzf-zeta-em gereğince hata $-\frac12 N^{-s} + R_0$'dır ve son ispatın 1. adımı gereğince
$$ R_0 = \frac{s}{12} \, N^{-s - 1} - \frac{s (s + 1)}{2} \int_N^\infty \tilde B_2(u) \, u^{-s - 2} \, du . $$
$|s| \le \sigma_1 + 4N$ olduğundan birinci terim $O(N^{-\sigma})$'dır. İkinci terimde @eq:anzf-bernoulli-cos, $\tilde B_2(u) = \sum_{n \ge 1} \frac{\cos 2\pi nu}{\pi^2 n^2}$ verir. Seri düzgün yakınsar, dolayısıyla $\phi(u) = \pm 2\pi n u - t \log u$ olmak üzere $I = \int_N^\infty u^{-\sigma - 2} \, e^{i\phi(u)} \, du$ için bir sınır gerekir. $\phi'(u) = \pm 2\pi n - \frac tu$ türevi sıfır olmaz, çünkü $2\pi n > 4 \ge \frac{|t|}{u}$'dur. $h(u) = \frac{u^{-\sigma - 2}}{\phi'(u)} = \frac{u^{-\sigma - 1}}{\pm 2\pi nu - t}$ koyun. Bu fonksiyon işaretini korur ve $|h|$ azalarak $0$'a yakınsar. $h \cdot \phi' e^{i\phi}$ için kısmi integrasyon yapın:
$$ |I| = \Big| \int_N^\infty h(u) \, \phi'(u) \, e^{i\phi(u)} \, du \Big| \le |h(N)| + \int_N^\infty |h'(u)| \, du = 2 |h(N)| \le \frac{2 N^{-\sigma - 1}}{2\pi nN - 4N} \le \frac{N^{-\sigma - 2}}{n} , $$
çünkü $2\pi n - 4 \ge 2n$'dir. $n$ ve iki işaret üzerinden, $\frac{1}{2\pi^2 n^2}$ ağırlıklarıyla alınan toplam $O(N^{-\sigma - 2})$'dir. $\frac{|s (s + 1)|}{2}$ çarpanı $O(N^2)$'dir. Demek ki $R_0 = O(N^{-\sigma})$'dır.

*Genel durum.* $N = \lfloor x \rfloor \ge \frac x2$ olsun. O zaman $|t| \le 4N$'dir ve ilk durum $N$'de uygulanır. $n \le x$ ve $n \le N$ üzerinden toplamlar aynıdır. $\frac{N^{1 - s}}{s - 1}$ ile $\frac{x^{1 - s}}{s - 1}$ terimlerinin farkı $\int_N^x u^{-s} \, du$'dur ve büyüklüğü en çok $N^{-\sigma} \le 2^{\sigma_1} x^{-\sigma}$'dır.
:::

::: check chk:anzf-euler-maclaurin
1. $N = 2$ ve $K = 1$ ile @eq:anzf-zeta-em formülünden $\zeta(3)$'ü ve hatanın sınırını bulun.
2. @eq:anzf-zeta-first formülünde $s \to 1$ alın. $\zeta(s) - \frac{1}{s - 1} \to \gamma$ ise Euler sabiti için hangi formülü elde edersiniz?
3. $f$, derecesi $3$ olan bir polinom olsun. Hangi $m$, @eq:anzf-euler-maclaurin formülündeki son integrali $0$'a eşit yapar?
:::
