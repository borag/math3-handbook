---
title: "Tauber'in teoremleri"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/02-taub-tauber.md
source_hash: "e452afce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Birinci teorem

Abel teoremi $s_n$ değerlerinden $f(x) = \sum a_n x^n$ ortalamasına gider. Geri dönen, yani bir fonksiyonun ya da bir dizinin bir ortalamasının limitinden, bir koşulla birlikte, fonksiyonun ya da dizinin kendisinin bu limite sahip olduğu sonucunu çıkaran bir teoreme **Tauber teoremi** (Tauberian theorem) denir; demek ki bu, bir teorem türünün adıdır. Koşula *Tauber koşulu* denir. Ad, Alfred Tauber'in 1897'de ispatladığı, bu kısımdaki teoremden gelir [@tauber1897].

İlk adım, $s_N$'nin $f$'nin bir değeriyle doğrudan karşılaştırılmasıdır. $x = 1 - \frac1N$ noktasını alırız, çünkü $x^n$ kuvvetleri, $N$'den çok küçük $n$ için 1'e, $N$'den çok büyük $n$ için 0'a yakındır. $a_n$'ler karmaşık olsun, $\sum a_n x^n$, $0 \le x < 1$ için yakınsasın ve $N \ge 1$ olsun. O zaman şu geçerlidir:
$$ \Big| s_N - f \Big( 1 - \frac1N \Big) \Big| \le \frac1N \sum_{n=1}^{N} n |a_n| + \sup_{n > N} n |a_n| . $$ {#eq:taub-difference}
Bunu görmek için $x = 1 - \frac1N$ olsun ve şunu yazın:
$$ s_N - f(x) = \sum_{n=1}^{N} a_n (1 - x^n) - \sum_{n > N} a_n x^n . $$
Birinci toplamda $0 \le 1 - x^n \le n (1 - x) = \frac nN$'dir. İkinci toplamda $S$, @eq:taub-difference içindeki supremum olsun ve sonlu olduğunu varsayın. O zaman $n > N$ için $|a_n| \le \frac Sn \le \frac SN$'dir, dolayısıyla toplam en çok $\frac SN \sum_{n \ge 0} x^n = \frac{S}{N (1 - x)} = S$'dir.

::: theorem thm:taub-tauber-first (Tauber'in birinci teoremi) {lean="none: Mathlib has Abel's theorem on power series and no converse of it"}
$a_0, a_1, \dots$ karmaşık sayılar olsun; $f(x) = \sum_{n \ge 0} a_n x^n$, $0 \le x < 1$ için yakınsasın ve $x \to 1-$ iken $f(x) \to s$ olsun. $n \to \infty$ iken $n a_n \to 0$ ise $\sum_{n \ge 0} a_n$ yakınsar ve toplamı $s$'dir.
:::

::: proof
@eq:taub-difference eşitsizliğinde $N \to \infty$ yapın. Supremum 0'a yakınsar, çünkü $n |a_n| \to 0$'dır. Birinci terim, $n |a_n|$ dizisinin ilk $N$ sayısının aritmetik ortalamasıdır ve limiti 0 olan bir dizinin ortalamaları 0'a yakınsar. Demek ki $s_N - f(1 - \frac1N) \to 0$ ve $f(1 - \frac1N) \to s$ olur.
:::

Aynı eşitsizlik, @sec:taub-littlewood kısmında gereken bir olgu daha verir. Bütün $n \ge 1$'ler için $n |a_n| \le C$ ise
$$ \Big| s_N - f \Big( 1 - \frac1N \Big) \Big| \le 2C \qquad \text{şunlar için: bütün } N \ge 1 . $$ {#eq:taub-bounded-sums}
Demek ki sınırlı Abel ortalamaları, hiçbir şey yakınsamasa bile, sınırlı kısmi toplamlar verir.

## İkinci teorem

$n a_n \to 0$ koşulu güçlüdür. İspat $n a_n$ sayılarının aritmetik ortalamasını kullanır ve önemli olanın bu ortalama olduğu ortaya çıkar. Kesin koşulu Tauber'in kendisi buldu.

::: theorem thm:taub-tauber-second (Tauber'in ikinci teoremi) {lean="none: Mathlib has Abel's theorem on power series and no converse of it"}
$a_0, a_1, \dots$ karmaşık sayılar olsun; $f(x) = \sum_{n \ge 0} a_n x^n$, $0 \le x < 1$ için yakınsasın ve $x \to 1-$ iken $f(x) \to s$ olsun. O zaman $\sum_{n \ge 0} a_n = s$ eşitliği ancak ve ancak şu koşul sağlanıyorsa geçerlidir:
$$ \frac1n \sum_{k=1}^{n} k a_k \to 0 \qquad (n \to \infty) . $$ {#eq:taub-tauber-mean}
:::

::: proof
$w_0 = 0$ ve $w_n = \sum_{k=1}^{n} k a_k$ olsun. Hem $s_n$'yi hem $f(x)$'i $w_k$ sayılarıyla yazar, ardından birinci teoremi terimleri $\frac{w_k}{k (k + 1)}$ olan bir seriye uygularız.

*İki formül.* $k \ge 1$ için $a_k = \frac{w_k - w_{k-1}}{k}$'dir. Kısmi toplama şunu verir:
$$ s_n - a_0 = \sum_{k=1}^{n} \frac{w_k - w_{k-1}}{k} = \frac{w_n}{n + 1} + \sum_{k=1}^{n} \frac{w_k}{k (k + 1)} . $$ {#eq:taub-parts-sum}
$0 < x < 1$ olsun. $\sum k |a_k| r^k$ serisi her $r < 1$ için yakınsar ve $|w_k| r^k \le \sum_{j \le k} j |a_j| r^j$'dir. Demek ki $w_k r^k$ her $r < 1$ için sınırlıdır ve aşağıdaki bütün seriler mutlak yakınsar. Yine kısmi toplamayla, $\frac{x^k}{k} - \frac{x^{k+1}}{k + 1} = x^k \big( \frac{1}{k (k + 1)} + \frac{1 - x}{k + 1} \big)$ eşitliğini kullanarak şunu elde ederiz:
$$ f(x) - a_0 = \sum_{k=1}^{\infty} \frac{w_k}{k (k + 1)} \, x^k + (1 - x) \sum_{k=1}^{\infty} \frac{w_k}{k + 1} \, x^k . $$ {#eq:taub-parts-power}

*Koşul yeterlidir.* $\frac{w_k}{k} \to 0$ olsun. Verilen bir $\varepsilon > 0$ için, $k > K$ iken $|w_k| \le \varepsilon (k + 1)$ olan bir $K$ vardır. Demek ki @eq:taub-parts-power eşitliğinin son terimi mutlak değerce en çok $(1 - x) \sum_{k \le K} |w_k| + \varepsilon$'dur ve $x \to 1-$ iken 0'a yakınsar. Bu yüzden $b_k = \frac{w_k}{k (k + 1)}$ sayıları $\sum b_k x^k \to s - a_0$'ı sağlar. Ayrıca $k b_k = \frac{w_k}{k + 1} \to 0$'dır. @thm:taub-tauber-first gereğince $\sum b_k = s - a_0$'dır. Şimdi @eq:taub-parts-sum eşitliğinde $n \to \infty$ yapmak $s_n - a_0 \to 0 + s - a_0$ verir.

*Koşul gereklidir.* $s_n \to s$ olsun. O zaman
$$ \frac{w_n}{n} = \frac1n \sum_{k=1}^{n} k (s_k - s_{k-1}) = s_n - \frac1n \sum_{k=0}^{n-1} s_k , $$
ve sağdaki iki parça da $s$'ye yakınsar.
:::

::: example ex:taub-powers-of-two (2'nin kuvvetlerindeki terimler)
$k \ge 1$ olan $n = 2^k$ için $a_n = \frac1k$, bütün öbür $n$'ler için $a_n = 0$ olsun. O zaman $n = 2^k$'da $n a_n = \frac{2^k}{k}$'dir, dolayısıyla $n a_n$ sınırlı bile değildir. Ama @eq:taub-tauber-mean içindeki ortalamalar 0'a yakınsar. $2^K \le n < 2^{K+1}$ için ortalama en çok $n = 2^K$'deki değeri, yani $m_K = 2^{-K} \sum_{k=1}^{K} \frac{2^k}{k}$'dir. $k \le \frac K2$ olan parça en çok $2 \cdot 2^{-K/2}$, $k > \frac K2$ olan parça en çok $\frac2K \cdot 2 = \frac4K$'dir.

| $K$ | $m_K$ ortalaması | $n = 2^K$'de $s_n$ toplamı |
| --- | --- | --- |
| $10$ | $0.2317$ | $2.929$ |
| $20$ | $0.1060$ | $3.598$ |
| $100$ | $0.0202$ | $5.187$ |

Kısmi toplamlar harmonik serininkilerdir ve sonsuza ıraksar. Bu, @thm:taub-tauber-second ile çelişmez, çünkü aynı zamanda $f(x) \to \infty$'dur. @eq:taub-tauber-mean koşulu tek başına bir seriyi yakınsak yapmaz. Yalnızca kısmi toplamları Abel ortalamalarına bağlar.

Şimdi $n = 2^k$'da işaretli $a_n = \frac{(-1)^k}{k}$ alın. Seri $-\ln 2$'ye yakınsar. Ortalamalar, olması gerektiği gibi, yine 0'a yakınsar, ama $n a_n$ sınırlı değildir. Demek ki birinci teorem bu seriye uygulanamaz, ikincisi uygulanır.
:::

## Yavaş azalan fonksiyonlar

İkinci teoremin koşulu kesindir, ama kontrol edilmesi zordur: bütün $\sum_{k \le n} k a_k$ toplamlarını bilmemiz gerekir. Tek tek terimlerin büyüklüğünden okuyabileceğimiz bir koşul istiyoruz. Onu fonksiyonlar için ifade etmek en iyisidir. Değişken, @sec:taub-opening kısmındaki gibi $u = \ln t$'dir.

::: definition def:taub-slowly-decreasing (Yavaş azalan fonksiyon) {lean="none: Mathlib has no slowly decreasing functions"}
$h \colon \mathbb{R} \to \mathbb{R}$ fonksiyonuna, her $\varepsilon > 0$ için aşağıdaki koşulu sağlayan $\delta > 0$ ve $X$ varsa, $+\infty$'da **yavaş azalan fonksiyon** (slowly decreasing function) denir:
$$ h(y) - h(x) \ge -\varepsilon \qquad \text{şu durumda: } X \le x \le y \le x + \delta . $$
:::

Eşitsizlik tek taraflıdır. Fonksiyon yukarıya doğru istediği kadar sıçrayabilir, ama $\delta$ sürede $\varepsilon$'dan fazla düşemez. Azalmayan her fonksiyon yavaş azalandır; bir $[X, \infty)$ üzerinde düzgün sürekli olan her fonksiyon da öyledir. @fig:taub-slowly, sonsuz çoklukta sıçraması olan ve limiti olmayan bir fonksiyon gösterir.

::: figure fig:taub-slowly {fig=n23-taub-slowly width=0.8}
$h(x) = 1 - (x - \lfloor x \rfloor)$ fonksiyonu $-1$ eğimiyle düşer ve her tam sayıda yukarıya doğru 1 sıçrar. $\delta = \varepsilon$ ile yavaş azalandır. Boyalı kutunun genişliği $\delta = 0.4$, başlangıç noktasının altındaki yüksekliği $\varepsilon = 0.4$'tür. Başlangıç noktasından sonra grafik kutudan alt kenarı geçerek çıkmaz.
:::

::: pitfall pit:taub-delta (Bütün x'ler için aynı δ)
$\delta$ sayısı $\varepsilon$'a bağlıdır, $x$'e bağlı değildir. $h(x) = \sin(x^2)$ fonksiyonu sürekli ve sınırlıdır, dolayısıyla her $x$ için bir $\delta$ vardır. Ama $x = \sqrt{2\pi n}$ yakınında, uzunluğu yaklaşık $\frac{\pi}{2x}$ olan bir aralıkta $1$'den $-1$'e iner. Hiçbir $\delta$ bütün büyük $x$'ler için işe yaramaz ve $h$ yavaş azalan değildir.
:::

$C > 0$ olmak üzere, bütün $n \ge 1$'ler için $n a_n \ge -C$ olan gerçek $a_n$'ler alın ve $t > 0$ için $s(t) = \sum_{0 \le n \le t} a_n$ olsun. $0 < t \le t'$ için
$$ s(t') - s(t) = \sum_{t < n \le t'} a_n \ge -C \sum_{t < n \le t'} \frac1n \ge -C \Big( \frac1t + \ln \frac{t'}{t} \Big) . $$ {#eq:taub-slowly-sums}
Son adımda toplamın ilk terimi $\frac1t$'den küçüktür ve sonraki her $\frac1n$ terimi en çok $\int_{n-1}^{n} \frac{dy}{y}$'dir. Demek ki $h(u) = s(e^u)$, $u \le u'$ için $h(u') - h(u) \ge -C (e^{-u} + u' - u)$'yu sağlar. Yavaş azalandır: verilen $\varepsilon$ için $\delta = \frac{\varepsilon}{2C}$ ve $X = \ln \frac{2C}{\varepsilon}$ alırız. $t$ değişkeninde bu, bütün büyük $t$'ler için, $t$ sabit bir $e^\delta$ çarpanıyla büyüdüğünde $s$'nin en çok $\varepsilon$ kadar düştüğü anlamına gelir.

::: check chk:taub-tauber
1. $\sum a_n$, $s$'ye Abel toplanabilir ve $a_n = o(\frac1n)$ olsun. Bütün $n \ge 1$'ler için $n |a_n| \le 0.01$ ise @eq:taub-difference, $|s_{100} - f(0.99)|$ için hangi sınırı verir?
2. $\sum (-1)^n$'nin, Abel toplanabilir olduğu hâlde yakınsamadığını @thm:taub-tauber-second ve @eq:taub-tauber-mean ile gösterin.
3. $-x$, $-x^2$, $\lfloor x \rfloor$ ve $-\lfloor x \rfloor$ fonksiyonlarından hangileri $+\infty$'da yavaş azalandır?
:::
