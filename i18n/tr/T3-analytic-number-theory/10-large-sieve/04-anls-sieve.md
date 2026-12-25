---
title: "Elek"
source: content/T3-analytic-number-theory/10-large-sieve/04-anls-sieve.md
source_hash: "7f4cb612"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S(\frac aq)$ toplamlarının hepsi birden büyük olamaz. Şimdi, $a_n \ne 0$ olan $n$ tam sayıları bazı sınıflardan kaçınıyorsa bu toplamların büyük olduğunu gösteriyoruz.

## Bir asal

$a_n \ne 0$ olan hiçbir $n$'nin 3 ile bölünmediğini varsayın. $A_1$ ve $A_2$, $a_n$'lerin 3 modülünde 1 ve 2 sınıfları üzerinden toplamları olsun. O zaman $|S(\frac13)|^2 + |S(\frac23)|^2 = 3(|A_1|^2 + |A_2|^2) - |A_1 + A_2|^2$ olur. Bu en az $\frac12 |A_1 + A_2|^2 = \frac12 |S(0)|^2$'dir. Genel olarak şu geçerlidir.

::: lemma lem:anls-classes
$q$ karesiz bir tam sayı olsun. Her $p \mid q$ asalı için $\nu(p)$, $0 \le \nu(p) < p$ olan ve $p$ modülünde en az $\nu(p)$ sınıftaki bütün $n$'ler için $a_n = 0$ olmasını sağlayan bir sayı olsun. O zaman
$$ {\sum_{a \bmod q}}^{\!\!*} \, \Big| S\Big(\frac aq\Big) \Big|^2 \ge h(q) \, |S(0)|^2 , \qquad h(q) = \prod_{p \mid q} \frac{\nu(p)}{p - \nu(p)} . $$ {#eq:anls-classes}
:::

::: proof
Sınırı, her $\beta$ gerçek sayısı için $S(\beta + \frac aq)$ ve $S(\beta)$ ile ispatlarız. Bu, $a_n e(n\beta)$ katsayıları için aynı ifadedir.

$q = p$ bir asal olsun ve $A_b$, $a_n e(n\beta)$'nın $n \equiv b \pmod p$ üzerinden toplamı olsun. $e(\frac{a(b - c)}p)$'nin $p$ modülünde bütün $a$'lar üzerinden toplamı $b = c$ için $p$, aksi hâlde 0'dır. Demek ki $\sum_{a \bmod p} |S(\beta + \frac ap)|^2 = p \sum_b |A_b|^2$ olur. $A_b$'lerden en çok $p - \nu(p)$ tanesi 0'dan farklıdır ve Cauchy-Schwarz eşitsizliği $|S(\beta)|^2 = |\sum_b A_b|^2 \le (p - \nu(p)) \sum_b |A_b|^2$ verir. Demek ki bütün $a$'lar üzerinden toplam en az $\frac p{p - \nu(p)} |S(\beta)|^2$'dir. $a = 0$ olan terimi çıkarın.

$\gcd(q_1, q_2) = 1$ olmak üzere $q = q_1 q_2$ olsun ve iddia $q_1$ ve $q_2$ için geçerli olsun. Çin kalan teoremine göre $\frac{a_1}{q_1} + \frac{a_2}{q_2}$ toplamları, 1 modülünde, $\gcd(a, q) = 1$ olan $\frac aq$ kesirlerini her birini bir kez olmak üzere dolaşır. $q_2$ için iddiayı $\beta + \frac{a_1}{q_1}$ noktasında, sonra $q_1$ için iddiayı $\beta$'da kullanırız. Sonuç $h(q_1) h(q_2) |S(\beta)|^2$'dir. Demek ki iddia her karesiz $q$ için geçerlidir. $q = 1$ için bu bir eşitliktir.
:::

## Teorem

::: theorem thm:anls-sieve (Bir elek olarak büyük elek)
$\mathcal Z$, bir $(M, M + N]$ aralığındaki $Z$ tam sayıdan oluşan bir küme ve $Q \ge 1$ bir tam sayı olsun. Her $p \le Q$ asalı için $\nu(p)$, $0 \le \nu(p) < p$ olan ve $\mathcal Z$'nin $p$ modülünde en az $\nu(p)$ sınıfa hiç uğramadığı bir tam sayı olsun. O zaman
$$ Z \le \frac{N + Q^2}L , \qquad L = \sum_{q \le Q} \mu(q)^2 \prod_{p \mid q} \frac{\nu(p)}{p - \nu(p)} . $$ {#eq:anls-sieve}
:::

::: proof
$n \in \mathcal Z$ için $a_n = 1$, aksi hâlde $a_n = 0$ olsun. O zaman $S(0) = Z = \sum |a_n|^2$'dir. @eq:anls-classes eşitsizliğini karesiz $q \le Q$'lar üzerinden toplayın ve @cor:anls-farey sonucunu kullanın:
$$ Z^2 L \le \sum_{q \le Q} {\sum_{a \bmod q}}^{\!\!*} \, \Big| S\Big(\frac aq\Big) \Big|^2 \le (N + Q^2) Z . $$
$Z > 0$ için $ZL$'ye bölün. $q = 1$ terimi $L \ge 1$ olduğunu gösterir.
:::

Yalnız uğranmayan sınıfların sayısı önemlidir. Daha büyük bir $Q$, hem $L$'yi hem $Q^2$'yi büyütür. En iyi $Q$, uğranmayan tek bir sınıf varsa $\sqrt N$'nin epeyce altındadır, sınıfların yarısına uğranmıyorsa $\sqrt N$'ye yakındır. @fig:anls-sieve küçük bir durumu gösterir. 105 tam sayıdan 3, 5 ve 7 modülünde 0 sınıfını eleriz ve geriye 48'i kalır. $Q = 7$ ile $L = 1 + \frac12 + \frac14 + \frac16 = \frac{23}{12}$'dir ve sınır $154 \cdot \frac{12}{23} = 80.3$'tür.

::: figure fig:anls-sieve {fig=t3-anls-sieve width=0.9}
15'lik satırlar hâlinde 1'den 105'e kadar tam sayılar. İşaretli bir hücre elenmiştir: 3'ün bir katı için çizgi, 5'in başka bir katı için çarpı, 7'nin başka bir katı için halka. Dolu 48 hücre kalır.
:::

::: example ex:anls-squares (Sınıfların yarısı)
$\mathcal Z$'nin, tek sayı olan her $p \le \sqrt N$ asalı modülünde en az $\frac{p - 1}2$ sınıfa hiç uğramadığını varsayın. Karelerin bu özelliği vardır. Burada $\frac{\nu(p)}{p - \nu(p)} = \frac{p - 1}{p + 1}$, büyük $p$ için 1'e yakındır, dolayısıyla $L$ yaklaşık $Q$ kadar büyüktür. Ayrıntılı olarak: $q$ tek sayı ve karesizse $f(q)$, $\frac{p - 1}{p + 1}$'in $p \mid q$ üzerinden çarpımı, aksi hâlde $f(q) = 0$ olsun. O zaman $g$ çarpımsal olmak üzere $f = 1 * g$'dir. Tek sayı olan $p$ için $g(p) = -\frac2{p + 1}$, $g(p^2) = -\frac{p - 1}{p + 1}$ ve sonrasında yalnız sıfırlar vardır. Ayrıca $g(2) = -1$ ve $k \ge 2$ için $g(2^k) = 0$'dır. Demek ki $\sum \frac{|g(n)|}n$ yakınsar ve @thm:ands-mean-value $L \sim cQ$ verir; burada $c = \frac12 \prod_{p > 2} \big(1 - \frac1p\big) \big(1 + \frac{p - 1}{p(p + 1)}\big) = 0.307\dots$'dir. $Q = \lfloor \sqrt N \rfloor$ ile teorem $Z = O(\sqrt N)$ verir. Kareler, $\sqrt N$ mertebesinin doğru olduğunu gösterir. $10^4$'e kadar kareler için en iyi $Q$ 113'tür ve sınır 627.6'dır. Karelerin gerçekteki sayısı 100'dür.
:::

## Bir aralıktaki asallar

$x \ge 0$ ve $y > 0$ olsun. $(x, x + y]$ içinde kaç asal olabilir? $y$'den çok daha büyük $x$ için asal sayı teoremi buna cevap vermez. Bir $p' > Q$ asalı, her $p \le Q$ modülünde 0 sınıfına uğramaz, dolayısıyla $\nu(p) = 1$'dir ve
$$ L = \sum_{q \le Q} \frac{\mu(q)^2}{\varphi(q)} . $$
$p \equiv a \pmod q$ olan $p \le x$ asallarının sayısı için $\pi(x; q, a)$ yazarız.

::: theorem thm:anls-brun-titchmarsh (Brun-Titchmarsh eşitsizliği)
Öyle bir $C$ mutlak sabiti vardır ki $\gcd(a, q) = 1$ olan bütün $q \ge 1$ ve $a$ tam sayıları, bütün $x \ge 0$ gerçek sayıları ve bütün $y \ge 3q$ için
$$ \pi(x + y; q, a) - \pi(x; q, a) \le \frac{2y}{\varphi(q) \log(y/q)} \Big(1 + C \, \frac{\log\log(y/q)}{\log(y/q)}\Big) . $$ {#eq:anls-brun-titchmarsh}
Bütün $y > q$ için sol taraf, mutlak bir sabitle, $O\big(\frac y{\varphi(q) \log(y/q)}\big)$'dir.
:::

Bu, **Brun-Titchmarsh eşitsizliği**dir (Brun-Titchmarsh inequality). Parantez içindeki çarpan, $\frac yq \to \infty$ için, $x$, $a$, $q$'ya göre düzgün olarak $1 + o(1)$'dir.

::: proof
$w = \frac yq$ koyun. $(x, x + y]$ içindeki $n \equiv a \pmod q$ tam sayıları, $m$ en çok $w + 1$ tam sayı içeren bir aralıkta olmak üzere, $n = a + qm$'lerdir. $Q \ge 2$ bir tam sayı olsun ve $\mathcal Z$, bu $m$'lerden, $a + qm$'yi $Q$'dan büyük bir asal yapanların kümesi olsun. $p \le Q$, $p \nmid q$ olan bir asalsa $\mathcal Z$, $a + qm \equiv 0 \pmod p$ olan $m$ sınıfına hiç uğramaz. Bu $p$'ler için $\nu(p) = 1$, $p \mid q$ için $\nu(p) = 0$ alırız. $Q$'ya kadar en çok $Q$ asal vardır, dolayısıyla @thm:anls-sieve şunu verir:
$$ \pi(x + y; q, a) - \pi(x; q, a) \le \frac{w + 1 + Q^2}{L_q} + Q , \qquad L_q = \sum_{\substack{k \le Q \\ \gcd(k, q) = 1}} \frac{\mu(k)^2}{\varphi(k)} . $$ {#eq:anls-bt-raw}

*$L_1$ toplamı.* $\frac1{p - 1} = \frac1p + \frac1{p^2} + \cdots$'dır. Demek ki karesiz $k$ için $\frac1{\varphi(k)}$ sayısı, asal çarpanları $k$'ninkilerle aynı olan bütün $n$'ler üzerinden $\frac1n$'nin toplamıdır. Her $n \le Q$ bir $k \le Q$'ya aittir ve bu nedenle $L_1 \ge \sum_{n \le Q} \frac1n \ge \log Q$'dur.

*$L_q$ toplamı.* Her karesiz $k \le Q$'yu, $d = \gcd(k, q)$ olmak üzere $k = dm$ olarak yazın. O zaman $\gcd(m, q) = 1$ ve $m \le Q$'dur, dolayısıyla
$$ L_1 \le \sum_{d \mid q} \frac{\mu(d)^2}{\varphi(d)} \, L_q = \prod_{p \mid q} \Big(1 + \frac1{p - 1}\Big) L_q = \frac q{\varphi(q)} L_q . $$
Buradan $L_q \ge \frac{\varphi(q)}q \log Q$ elde edilir.

*$Q$'nun seçimi.* Mutlak bir sınırın üstündeki $w$ için $Q = \lfloor \sqrt{w/\log w} \rfloor \ge 2$ koyun. O zaman $Q^2 \le \frac w{\log w}$ ve $\log Q = \frac12 \log w + O(\log\log w)$ olur. @eq:anls-bt-raw eşitsizliğinin ilk terimi en çok şudur:
$$ \frac q{\varphi(q)} \cdot \frac{w + 1 + w/\log w}{\log Q} = \frac q{\varphi(q)} \cdot \frac{2w}{\log w} \Big(1 + O\Big(\frac{\log\log w}{\log w}\Big)\Big) , $$
$Q \le \sqrt w$ ise hata terimine girer. $qw = y$ olduğundan bu, iddiadır. $w$ sınırlı bir bölgedeyken sol taraf en çok $w + 1 \le 2w$'dir. $\varphi(q) \le q$ ve $\log\log w \ge \log\log 3 > 0$ olduğundan, $3 \le w$ için iddia o zaman büyük bir $C$ ile geçerlidir. $1 < w \le 3$ için $\frac y{\varphi(q) \log w} \ge \frac w{\log 3}$'tür ve bu, son iddiayı verir.
:::

Montgomery ve Vaughan hata terimini kaldırdı: sol taraf bütün $y > q$ için $\frac{2y}{\varphi(q) \log(y/q)}$'dan küçüktür [@montgomeryvaughan1973]. Bunu aktarıyoruz ve kullanmıyoruz. Teorem, önceki bölümlerin bir sınıftaki asallar hakkında hiçbir şey söylemediği $q = y^{0.9}$ için bile geçerlidir.

Tablo $q = 1$ alır. İkinci sütun, $\frac{y + Q^2}L$'nin $Q$ üzerinden en küçük değeridir ve bütün $x \ge Q$ için $(x, x + y]$ içindeki asalları sınırlar. Son sütun, $10^6 \le x \le 1.1 \cdot 10^6$ için gerçekte görülen en büyük sayıdır.

| $y$ | Elek sınırı | hangi $Q$ ile | $2y/\log y$ | $10^6$ yakınında asalların en büyük sayısı |
| --- | --- | --- | --- | --- |
| $10^2$ | 41.8 | 6 | 43.4 | 15 |
| $10^3$ | 295.8 | 15 | 289.5 | 92 |
| $10^4$ | 2281.5 | 35 | 2171.5 | 753 |
| $10^5$ | 18474.5 | 87 | 17371.8 | 7252 |

$(10^6, 10^6 + 1000]$ aralığında 75 asal vardır. Sınır bunun dört katıdır. 2 çarpanlarından biri $x$'in büyüklüğünden gelir, çünkü $\log 10^6 = 2 \log 1000$'dir. Öbürü eleğin kaybıdır. @fig:anls-brun-titchmarsh, 2000'e kadar bütün uzunlukları gösterir.

::: figure fig:anls-brun-titchmarsh {fig=t3-anls-brun-titchmarsh width=0.85}
$y$ uzunluğundaki aralıklarda asallar. Düz çizgi: $2y/\log y$. Kesikli: $10^6 \le x \le 1.1 \cdot 10^6$ için $(x, x + y]$ içindeki asalların en büyük sayısı. Noktalı: $y$'ye kadar asalların sayısı, yani $x = 0$ durumu.
:::

## İkiz asallar

::: corollary cor:anls-twin (İkiz asallar için Brun sınırı)
$p + 2$'nin asal olduğu $p \le x$ asallarının sayısı, $x \ge 2$ için, mutlak bir sabitle $O\big(\frac x{\log^2 x}\big)$'tir.
:::

::: proof
$x \ge 16$ olduğunu varsayabiliriz. $Q = \lfloor \sqrt x \rfloor$ olsun. $n > Q$ ve $n + 2$'nin ikisi de asalsa $n$, her $p \le Q$ asalı modülünde 0 ve $-2$ sınıflarına uğramaz. Demek ki $\nu(2) = 1$ ve $p > 2$ için $\nu(p) = 2$'dir. $L$'de $p > 2$'nin çarpanı şudur:
$$ \frac2{p - 2} \ge \frac{2p - 1}{(p - 1)^2} = \Big(1 - \frac1p\Big)^{-2} - 1 = \sum_{k \ge 1} \frac{\tau(p^k)}{p^k} , $$
çünkü $2(p - 1)^2 - (2p - 1)(p - 2) = p \ge 0$'dır. Son ispattaki gibi, asal çarpanları aynı olan bütün $n$'ler üzerinden toplar ve tek sayı olan $n \le Q$'lar üzerinden $L \ge \sum \frac{\tau(n)}n$ elde ederiz. Çift sayı olan $n$'ler mertebeyi değiştirmez: $n = 2^j m$ ile
$$ \sum_{n \le Q} \frac{\tau(n)}n \le \sum_{j \ge 0} \frac{j + 1}{2^j} \sum_{\substack{m \le Q \\ m \text{ tek sayı}}} \frac{\tau(m)}m \le 4L . $$
Sol taraf $\sum_{ab \le Q} \frac1{ab} \ge \big(\sum_{a \le \sqrt Q} \frac1a\big)^2 \ge \frac14 \log^2 Q$'dur. Demek ki $L \ge \frac1{16} \log^2 Q$ olur. $x \ge 16$ olduğundan $Q \ge \frac12 \sqrt x \ge x^{1/4}$ ve $L \ge \frac1{256} \log^2 x$'tir. @thm:anls-sieve gereğince ikiz asalların sayısı en çok $\sqrt x + \frac{2x}L = O\big(\frac x{\log^2 x}\big)$'tir.
:::

Kısmi toplamayla, $\frac1p$'nin $p + 2$'si asal olan bütün $p$'ler üzerinden toplamı yakınsar. Sonsuz sayıda ikiz asal olup olmadığını bilmiyoruz.

::: check chk:anls-sieve
1. $N$ uzunluğunda bir aralıktaki tam sayılardan oluşan bir küme 2, 3 ve 5 modüllerinin her birinde bir sınıfa hiç uğramıyor. @thm:anls-sieve, $Q = 6$ için ne verir?
2. @thm:anls-brun-titchmarsh ispatında, $p \mid q$ için neden $\nu(p) = 0$'dır?
:::
