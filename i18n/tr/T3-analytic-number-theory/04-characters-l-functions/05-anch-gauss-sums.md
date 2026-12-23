---
title: "Gauss toplamları ve karakter toplamları"
source: content/T3-analytic-number-theory/04-characters-l-functions/05-anch-gauss-sums.md
source_hash: "a3442453"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\chi(n)$'yi $e(\frac nq)$ ile çarpın ve $q$ modülünde $n$ üzerinden toplayın. $5$ modülünde $\chi(2) = i$ olan karakter için toplam $-1.1756 + 1.9021 i$'dir ve mutlak değeri $2.2361 = \sqrt5$'tir. $4$ modülündeki karakter için $i - (-i) = 2i$'dir. $\sqrt q$ büyüklüğü bir rastlantı değildir.

## Bir Gauss toplamının büyüklüğü

$q$ modülündeki $\chi$ için **karakterin Gauss toplamı** (Gauss sum of a character) şudur:
$$ g(\chi) = \sum_{n \bmod q} \chi(n) \, e\Big( \frac nq \Big) . $$ {#eq:anch-gauss-sum-definition}
Legendre sembolü için bu, T1'deki [[gauss-sum|Gauss toplamıdır]].

::: theorem thm:anch-gauss-sum (İlkel bir karakterin Gauss toplamı)
$\chi$, $q \ge 1$ modülünde ilkel bir karakter olsun. O zaman her $a$ tam sayısı için
$$ \sum_{n \bmod q} \chi(n) \, e\Big( \frac{an}{q} \Big) = \overline{\chi(a)} \, g(\chi) , $$ {#eq:anch-gauss-shift}
ve
$$ |g(\chi)| = \sqrt q , \qquad g(\bar\chi) = \chi(-1) \, \overline{g(\chi)} , \qquad g(\chi) \, g(\bar\chi) = \chi(-1) \, q . $$ {#eq:anch-gauss-size}
:::

::: proof
$S(a)$, @eq:anch-gauss-shift eşitliğinin sol tarafı olsun. $\gcd(a, q) = 1$ ise $n' = an$ olsun. O zaman $\chi(n) = \overline{\chi(a)} \chi(n')$'dür ve $n$ gibi $n'$ de $q$ modülünde dolaşır. Demek ki her karakter için $S(a) = \overline{\chi(a)} \, g(\chi)$ olur.

$\gcd(a, q) = d > 1$ olsun. Sağ taraf $0$'dır. $r = \frac qd$ alın. $e(\frac{an}{q})$ sayısı yalnızca $n$'nin $r$ modülündeki sınıfına bağlıdır. $\chi$ ilkel olduğundan $r$'den indüklenmiş değildir. @lem:anch-induced gereğince $\gcd(m, q) = 1$, $m \equiv 1 \pmod r$ ve $\chi(m) \neq 1$ olan bir $m$ vardır. $n$'nin yerine $mn$ koyun. $e(\frac{an}{q})$ sayısı değişmez, dolayısıyla $S(a) = \chi(m) S(a)$ ve $S(a) = 0$ olur.

Büyüklük için, $q$ modülündeki bütün $a$'lar üzerinden $|S(a)|^2$'yi iki yolla toplayın. @eq:anch-gauss-shift gereğince toplam $\varphi(q) |g(\chi)|^2$'dir. Öte yandan toplam şudur:
$$ \sum_{m, n \bmod q} \chi(m) \overline{\chi(n)} \sum_{a \bmod q} e\Big( \frac{a(m - n)}{q} \Big) = q \sum_{n \bmod q} |\chi(n)|^2 = q \, \varphi(q) , $$
çünkü $a$ üzerinden toplam $m = n$ için $q$, $m \neq n$ için $0$'dır. Demek ki $|g(\chi)|^2 = q$'dur. Son olarak $g(\chi)$'nin eşleniği $\sum_n \bar\chi(n) e(\frac{-n}{q}) = \chi(-1) g(\bar\chi)$'dir. Son formülü elde etmek için $g(\chi)$ ile çarpın.
:::

$q = 13$ için teorem, on iki adımlı bir yolun nerede bittiğini söyler (@fig:anch-gauss-sum).

::: figure fig:anch-gauss-sum {fig=t3-anch-gauss-sum width=0.6}
$13$ modülünde $\chi(2) = i$ olan karakterin Gauss toplamı. Uzunluğu $1$ olan on iki $\chi(n) e(\frac{n}{13})$ terimi, $n = 1, \dots, 12$ için, uç uca konmuştur. Yol, merkezi $0$ ve yarıçapı $\sqrt{13}$ olan çemberin (kesikli) üzerinde biter.
:::

İlkel olmayan bir karakter için teorem geçersiz olabilir. $8$ modülünde $\chi_{-4}$'ten indüklenmiş karakterin Gauss toplamı $0$'dır (@exr:anch-gauss-induced alıştırmasına bakın).

@eq:anch-gauss-shift eşitliğini $\bar\chi$ için kullanın ve $g(\bar\chi) \neq 0$'a bölün:
$$ \chi(n) = \frac{1}{g(\bar\chi)} \sum_{a \bmod q} \bar\chi(a) \, e\Big( \frac{an}{q} \Big) \qquad (n \in \mathbb{Z}) . $$ {#eq:anch-chi-expansion}

::: lemma lem:anch-gauss-product (Bir çarpımın Gauss toplamı)
$\gcd(q_1, q_2) = 1$ olsun ve $\chi_1$ ve $\chi_2$, $q_1$ ve $q_2$ modüllerinde karakterler olsun. O zaman $g(\chi_1 \chi_2) = \chi_1(q_2) \, \chi_2(q_1) \, g(\chi_1) \, g(\chi_2)$'dir.
:::

::: proof
$q_1 q_2$ modülündeki her $n$ sınıfı, $q_1$ modülünde bir $n_1$ ve $q_2$ modülünde bir $n_2$ sınıfından oluşan tam olarak bir ikili için $q_2 n_1 + q_1 n_2$'dir. O zaman $\chi_1(n) = \chi_1(q_2 n_1)$, $\chi_2(n) = \chi_2(q_1 n_2)$ ve $e(\frac{n}{q_1 q_2}) = e(\frac{n_1}{q_1}) e(\frac{n_2}{q_2})$'dir. Çarpın ve toplayın.
:::

## Gerçek bir Gauss toplamının işareti

Gerçek bir ilkel karakter için @eq:anch-gauss-size, $g(\chi)^2 = \chi(-1) q$ verir. Bu, $g(\chi)$'yi işareti dışında belirler ve T1, Legendre sembolü için bundan fazlasını ispatlamaz. İşareti bulmak için Dirichlet'yi izliyor ve içinde karakter olmayan bir toplamı hesaplıyoruz.

::: theorem thm:anch-quadratic-gauss (Kuadratik Gauss toplamı)
Her $N \ge 1$ tam sayısı için
$$ \sum_{n = 0}^{N - 1} e\Big( \frac{n^2}{N} \Big) = \frac{1 + i^{-N}}{1 - i} \sqrt N . $$ {#eq:anch-quadratic-gauss}
Bu, $N \equiv 0$, $1$, $2$ ya da $3 \pmod 4$ olmasına göre sırasıyla $(1 + i) \sqrt N$, $\sqrt N$, $0$ ya da $i \sqrt N$'dir.
:::

::: proof
*Adım 1: periyodik bir fonksiyon.* $0 \le x \le 1$ için $f(x) = \sum_{n = 0}^{N - 1} e\big( \frac{(n + x)^2}{N} \big)$ olsun. Teoremdeki toplam $f(0)$'dır. $f(1) - f(0) = e(N) - e(0) = 0$'dır. Demek ki $f$, $\mathbb{R}$ üzerinde periyodu $1$ olan sürekli bir fonksiyona genişler. $c_k = \int_0^1 f(x) e(-kx) \, dx$ olsun. $k \neq 0$ için iki kez kısmi integrasyon yapın. $f(0) = f(1)$ olduğundan ilk sınır terimi $0$'dır ve dolayısıyla $|c_k| \le \frac{C_N}{k^2}$ olur. @lem:anzf-fourier-sum gereğince $f(0) = \sum_{k \in \mathbb{Z}} c_k$'dir.

*Adım 2: katsayılar.* $e(-kx) = e(-k(n + x))$ olduğundan $[0, 1]$ üzerindeki $N$ integral $[0, N]$ üzerinde bir integralde birleşir. $u = y + \frac{kN}{2}$ alın:
$$ c_k = \int_0^N e\Big( \frac{u^2}{N} - ku \Big) du = e\Big( - \frac{k^2 N}{4} \Big) \int_{-kN/2}^{N - kN/2} e\Big( \frac{y^2}{N} \Big) dy . $$ {#eq:anch-gauss-coefficient}
Çift sayı olan $k$ için integralin önündeki çarpan $1$'dir. Tek sayı olan $k$ için, $k^2 \equiv 1 \pmod 4$ olduğundan, $i^{-N}$'dir.

*Adım 3: toplam.* $k$ çift tam sayıları dolaşırken @eq:anch-gauss-coefficient içindeki aralıklar doğruyu bir kez örter; tek tam sayılar için de öyledir. $J = \int_{-\infty}^\infty e(u^2) \, du$ integrali yakınsar, çünkü $0 < A < B$ için bir kısmi integrasyon, mutlak bir sabitle $\int_A^B e(u^2) \, du = O(\frac1A)$ verir. $y = \sqrt N \, u$ ile $f(0) = (1 + i^{-N}) \sqrt N \, J$ elde ederiz. $N = 1$ için sol taraf $e(0) = 1$'dir. Demek ki $J = \frac{1}{1 - i}$'dir.
:::

::: corollary cor:anch-real-gauss (Gerçek bir karakterin Gauss toplamı)
Her $D$ temel diskriminantı için, $D > 0$ ise $g(\chi_D) = \sqrt D$, $D < 0$ ise $g(\chi_D) = i \sqrt{|D|}$'dir.
:::

::: proof
Önce $D$ bir asal diskriminant olsun. $2$'den farklı bir $p$ asalı için $n^2 \equiv r \pmod p$ denkliğinin $1 + \big( \frac rp \big)$ çözümü vardır. Demek ki
$$ \sum_{n = 0}^{p - 1} e\Big( \frac{n^2}{p} \Big) = \sum_{r = 0}^{p - 1} \Big( 1 + \Big( \frac rp \Big) \Big) e\Big( \frac rp \Big) = g(\chi_{p^*}) , $$
ve @thm:anch-quadratic-gauss, $p^* > 0$ için $\sqrt p$, $p^* < 0$ için $i \sqrt p$ verir. $-4$, $8$ ve $-8$ için toplamlar $2i$, $4 \cos \frac\pi4 = 2 \sqrt2$ ve $4i \sin \frac\pi4 = 2 \sqrt2 \, i$'dir. Şimdi formül $D_1$ için geçerli olsun ve $p \nmid D_1$ ile $D = D_1 p^*$ olsun. @lem:anch-gauss-product ve @thm:anch-real-characters gereğince $g(\chi_D)$, $g(\chi_{D_1}) g(\chi_{p^*})$ ile $\big( \frac{D_1}{p} \big) \big( \frac{|D_1|}{p} \big)$'nin çarpımıdır. Bu çarpan $D_1 > 0$ ise $1$'dir. $D_1 < 0$ ise $\big( \frac{-1}{p} \big)$'dir, yani $p^*$'ın işaretidir. Demek ki ancak ve ancak $D_1$ ve $p^*$'ın ikisi de negatifken $-1$'dir ve o zaman $i^2 = -1$'i götürür. Her $D$, çift olan asal diskriminant varsa ondan başlarsak, tek bir asal diskriminanttan böyle adımlarla elde edilir.
:::

## Bir aralık üzerinden toplamlar

Bir aralık üzerinden $\sum \chi(n)$ ne kadar büyüktür? @eq:anch-trivial-sum sınırı $q$'dur. Tabloda bazı $p$ asalları için en büyük $\big| \sum_{n \le x} \big( \frac np \big) \big|$ vardır.

| $p$ | $101$ | $1009$ | $10007$ | $100003$ | $1000003$ |
|---|---|---|---|---|---|
| en büyük toplam | $7$ | $18$ | $130$ | $263$ | $756$ |
| $\sqrt p$ | $10.0$ | $31.8$ | $100.0$ | $316.2$ | $1000.0$ |

Toplamlar yaklaşık $\sqrt p$ büyüklüğündedir (@fig:anch-polya-vinogradov). **Pólya-Vinogradov eşitsizliği** (Pólya-Vinogradov inequality) neredeyse bunu ispatlar.

::: theorem thm:anch-polya-vinogradov (Pólya-Vinogradov eşitsizliği)
$\chi$, $q$ modülünde $\chi \neq \chi_0$ olan bir karakter olsun. O zaman bütün $M$ ve $N \ge 0$ tam sayıları için
$$ \Big| \sum_{M < n \le M + N} \chi(n) \Big| < 2 \sqrt q \, \log q . $$ {#eq:anch-polya-vinogradov}
$\chi$ ilkelse $2$ çarpanı atılabilir.
:::

::: proof
*Adım 1: geometrik seriler.* $\chi$ ilkel, $S$ de toplam olsun. @eq:anch-chi-expansion ve $|g(\bar\chi)| = \sqrt q$ gereğince
$$ |S| \le \frac{1}{\sqrt q} \sum_{a = 1}^{q - 1} \Big| \sum_{M < n \le M + N} e\Big( \frac{an}{q} \Big) \Big| \le \frac{1}{\sqrt q} \sum_{a = 1}^{q - 1} \frac{1}{\sin(\pi a/q)} , $$ {#eq:anch-pv-first}
çünkü $n$ üzerinden toplamın mutlak değeri en çok $\frac{2}{|1 - e(a/q)|} = \frac{1}{\sin(\pi a/q)}$'dur.

*Adım 2: bir integral.* $\frac{1}{\sin \pi x}$ fonksiyonu $(0, 1)$ üzerinde dışbükeydir. Demek ki $\frac aq$'daki değeri, uzunluğu $\frac1q$ ve orta noktası bu olan aralık üzerindeki ortalamasından büyük değildir. Fonksiyonun integrali $\frac1\pi \log \tan \frac{\pi x}{2}$'dir ve dolayısıyla
$$ \sum_{a = 1}^{q - 1} \frac{1}{\sin(\pi a/q)} \le q \int_{1/2q}^{1 - 1/2q} \frac{dx}{\sin \pi x} = \frac{2q}{\pi} \log \cot \frac{\pi}{4q} < \frac{2q}{\pi} \log \frac{4q}{\pi} , $$
çünkü $0 < y < \frac\pi2$ için $\cot y < \frac1y$'dir. Demek ki
$$ |S| < \frac{2}{\pi} \sqrt q \, \log \frac{4q}{\pi} . $$ {#eq:anch-pv-sharp}
Bu, $\sqrt q \, \log q$'dan küçüktür, çünkü $q \ge 2$ için $\frac2\pi \log \frac4\pi < 0.154$ ve $(1 - \frac2\pi) \log q > 0.25$'tir.

*Adım 3: öteki karakterler.* $\chi$'yi $f$ modülündeki $\chi^*$ ilkel karakteri indüklesin. $\chi \neq \chi_0$ olduğundan $f > 1$'dir. $r$, $q$'yu bölen ama $f$'yi bölmeyen asalların çarpımı olsun. O zaman $\gcd(n, r) = 1$ ise $\chi(n) = \chi^*(n)$, değilse $\chi(n) = 0$'dır. @prop:arf-mobius-sum gereğince
$$ \sum_{M < n \le M + N} \chi(n) = \sum_{e \mid r} \mu(e) \chi^*(e) \sum_{M/e < m \le (M + N)/e} \chi^*(m) . $$
$\omega(r)$, $r$'deki asalların sayısı olmak üzere $2^{\omega(r)}$ tane $e$ böleni vardır ve Adım 2 içteki her toplamı sınırlar. Ayrıca $\frac{2^{\omega(r)}}{\sqrt r} = \prod_{p \mid r} \frac{2}{\sqrt p} \le \frac{2}{\sqrt2} \cdot \frac{2}{\sqrt3} < 2$'dir, çünkü $p \ge 5$ olan çarpanlar $1$'den küçüktür. Demek ki toplam $2 \sqrt r \sqrt f \log f \le 2 \sqrt q \log q$'dan küçüktür, çünkü $rf$, $q$'yu böler.
:::

::: figure fig:anch-polya-vinogradov {fig=t3-anch-polya-vinogradov width=0.95}
$0 \le x \le 1009$ için $\sum_{n \le x} \big( \frac{n}{1009} \big)$ toplamları, iki ölçekte. Solda: kesikli çizgiler $\pm\sqrt{1009} = \pm 31.8$'dedir ve en büyük mutlak değer $18$'dir. Sağda: noktalı çizgiler $\pm\sqrt q \log q = \pm 219.7$'dedir.
:::

Sınır, uzunluğu $N$ olan bir aralık için ancak $N > \sqrt q \log q$ ise bir şey söyler. $q = 100003$ için sınır $3640.8$, gerçek değer $263$'tür. $\log q$ çarpanı büyük olasılıkla fazla büyüktür, ama ilkel $\chi$ için bir kısmi toplam $\frac{\sqrt q}{2\pi}$'ye ulaşır (@exr:anch-lower-sum).

::: check chk:anch-gauss-sums
1. $\chi$, $12$ modülündeki ilkel karakter olsun. Dört karmaşık sayıyı toplamadan $g(\chi)$'yi bulun.
2. $\chi$, $q$ modülünde ilkel ve $\chi(-1) = -1$ olsun. $\sum_a \chi(a) \cos \frac{2\pi a}{q} = 0$ olduğunu gösterin.
:::
