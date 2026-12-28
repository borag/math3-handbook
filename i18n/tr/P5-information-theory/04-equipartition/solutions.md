---
title: Çözümler
source: content/P5-information-theory/04-equipartition/solutions.md
source_hash: "b820cb65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:aepr-opening
1. Sıfırlardan oluşan kelime öteki kelimeden $9^{100}$ kat daha olasıdır. Ama $100$ birin olasılığı $0.0420$, $0$ birin olasılığı $1.7 \cdot 10^{-46}$'dır.
2. $2^{1000}$ kelimenin hepsinin olasılığı aynıdır. Demek ki $0.898 \cdot 2^{1000}$ kelime gerekir ve bu $2^{999.8}$'dir. Hiçbir tasarruf yapılamaz.
3. Bu, $2^{464.4} \cdot 2^{-469.0}$'dır, yani $100$ bir içeren kelimelerin sayısı ile her birinin olasılığının çarpımıdır. Demek ki tam olarak $100$ bir gelmesi olasılığıdır, yaklaşık $0.042$.
:::

::: answer chk:aepr-theorem
1. Koşul $\frac{0.6875}{n \cdot 0.01} \le 0.01$'dir, bu yüzden $n \ge 6875$ olur.
2. Bir harfle $p(X^n) = 1$ olur ve bütün $n$'ler için iki taraf da $0$'dır. $6$ harf üzerindeki düzgün dağılımda her kelime için $p(x^n) = 6^{-n}$'dir, bu yüzden oran her $n$ için, hiçbir hata olmadan, $\log 6 = 2.585$'tir.
3. Her kelime için $q(x^n) = 2^{-n}$'dir, bu yüzden limit $1$'dir. $H(p) = 0.469$ ile $D(p \,\Vert\, q) = \log 2 - H(p) = 0.531$'in toplamı da $1$'dir.
:::

::: answer chk:aepr-typical
1. Her kelimenin olasılığı $\lvert \mathcal{X} \rvert^{-n}$'dir, bu yüzden harf başına üssü $\log \lvert \mathcal{X} \rvert = H(p)$'dir. Fark her kelime için $0$'dır.
2. En çok $2^{2n}$ saklanan sayı vardır, bu yüzden en çok $2^{2n}$ kelime hatasız geri gelir. $2 < 2.1$ olduğundan bu, her sabit $\delta < 1$ ve bütün büyük $n$'ler için $N_n(\delta)$'dan azdır. Demek ki hata olasılığı $1$'e yakınsar.
3. İki olay için $\mathbb{P}(A \cap T) \ge \mathbb{P}(A) + \mathbb{P}(T) - 1$ olur. $1 - \delta$ ve $1 - \frac V{n \varepsilon^2}$ değerlerini yerine koyun.
:::

::: answer chk:aepr-speed
1. Düzeltme $\sqrt{687.5} \cdot 2.326 = 61.0$ bittir. Demek ki $1750$ bit yerine yaklaşık $1811$ bit gerekir.
2. $\delta = 0.01$ için $Q^{-1}(\delta) > 0$'dır, bu yüzden varentropisi daha büyük olan kaynağın daha çok bite ihtiyacı vardır. $\delta = 0.99$ için $Q^{-1}(\delta)$ sayısı negatiftir ve bu kaynağın daha az bite ihtiyacı vardır.
3. İspat $\sqrt{nV}$'ye böler ve merkezî limit teoremi pozitif bir varyans gerektirir.
:::

::: answer chk:aepr-types
1. @thm:stars-and-bars gereğince $\binom{n + 2}2$ tip vardır. Sınıfta $\binom42 = 6$ kelime vardır.
2. $P$ tipinin $6$ harfindeki ağırlığı $1$'dir, bu yüzden $H(P) = 0$ ve hilesiz zar için $D(P \,\Vert\, q) = \log 6$ olur. Sınıfta bir kelime vardır ve olasılığı $6^{-n} = 2^{-n \log 6}$'dır. Üs $\log 6 = 2.585$'tir.
3. $a > \frac12$ için $\frac a{1 - a}$ oranı $1$'den büyüktür, bu yüzden $\bigl( \frac a{1-a} \bigr)^k \ge \bigl( \frac a{1-a} \bigr)^{an}$ eşitsizliği $k < an$ için yanlıştır. $2^n$ sınırı her zaman geçerlidir. İyi bir sınırdır, çünkü $a \ge \frac12$ için toplam bütün kelimelerin en az yarısını içerir.
:::

::: answer chk:aepr-rate
1. Bir adımdan sonra blok içindeki yer yine düzgün dağılır, bu yüzden sonraki harflerin dağılımı aynıdır. $1$ olasılığı $\frac23$'tür ve $H(X_1) = h(\frac13) = 0.918$ olur. $0$'dan sonraki harf $1$'dir. $1$'den sonraki harf eşit olasılıkla $1$ ya da $0$'dır. Dolayısıyla $H(X_2 \mid X_1) = \frac23$ olur. İlk iki harften yeri biliriz, bu yüzden $n \ge 3$ için $H(X_n \mid X^{n-1}) = 0$ ve $\overline H = 0$ olur.
2. $0 \le \overline H \le 1.2$. $X^{10}$ bloğunda en çok $1.5 + 9 \cdot 1.2 = 12.3$ bit ve en az $H(X_1) + H(X_2 \mid X_1) = 2.7$ bit vardır.
3. $Y$'nin bir yer kaydırılması $X$'in iki yer kaydırılmasıdır ve dağılımı değiştirmez. Ayrıca $H(Y^n) = H(X^{2n})$'dir, bu yüzden $\frac1n H(Y^n) = 2 \cdot \frac1{2n} H(X^{2n}) \to 2 \overline H$ olur.
:::

::: answer chk:aepr-markov
1. Her satırın entropisi $h(0.25) = 0.811$'dir, bu yüzden her durağan dağılım için oran $0.811$'dir.
2. $\pi(x) > 0$ olan bütün $P(x, \cdot)$ satırlarının entropisi $0$ olmalıdır. Demek ki zincirin, ortaya çıkan her durumdan sonra yalnız bir sonraki durumu vardır. İndirgenemez bir zincir için bu, zincirin tek bir döngü boyunca döndüğü anlamına gelir.
3. O zaman $Y_1$, $X_1$'i verir, bu yüzden iki taraf da $H(Y_2 \mid Y_1) = H(X_2 \mid X_1)$'dir. Sınırlar $n = 2$'de buluşur.
:::

::: answer chk:aepr-ergodic
1. Ergodik değildir: $1$'in sıklığı $0$ ya da $1$'dir, $\frac12$ değildir. Ama $p(X^n) = \frac12$'dir, bu yüzden $\frac1n \log \frac1{p(X^n)} = \frac1n \to 0 = \overline H$ olur. Demek ki ergodik olmayan bir kaynak eşbölüşüm özelliğine sahip olabilir.
2. Dizi $0101\ldots$ ya da $1010\ldots$'dır. $0$'ın sıklığı $\frac12$'ye yakınsar ve bu $\mathbb{P}(X_1 = 0)$'dır. $01$ kelimesi her ikinci yerde başlar, bu yüzden sıklığı $\frac12$'ye yakınsar ve $\mathbb{P}(X_1 X_2 = 01) = \frac12$'dir.
3. İki paranın da entropisi $h(0.1) = 0.469$'dur. Birinci paranın bir kelimesinin ikinci para altındaki üssü çok daha büyüktür, bu yüzden büyük olan terim, seçilen paranınkidir. Kaynak ergodik olmadığı hâlde limit $1$ olasılıkla $0.469$'dur.
:::

## Alıştırmalar

::: solution exr:aepr-four-tosses
Burada $H = h(\frac14) = 0.811$'dir. $k$ tane bir içeren bir kelimenin harf başına üssü $\frac k4 \cdot 2 + (1 - \frac k4) \log \frac43 = 0.415 + 0.396 k$'dir. $k = 0, 1, 2, 3, 4$ için bu $0.415$, $0.811$, $1.208$, $1.604$ ve $2$'dir.

$\varepsilon = 0.1$ için yalnızca $k = 1$'e izin vardır. Kümede $1000$, $0100$, $0010$, $0001$ olmak üzere $4$ kelime vardır ve olasılığı $4 \cdot \frac14 \cdot \frac{27}{64} = 0.422$'dir.

$\varepsilon = 0.4$ için $k = 0, 1, 2$ değerlerine izin vardır, çünkü uzaklıklar $0.396$, $0$ ve $0.396$'dır. Kümede $1 + 4 + 6 = 11$ kelime vardır ve olasılığı $\frac{81 + 108 + 54}{256} = 0.949$'dur.

En olası kelime $0000$'dır. $T_{0.4}^4$ kümesine aittir, $T_{0.1}^4$ kümesine ait değildir.
:::

::: solution exr:aepr-count-types
1. Birlerin sayısı $0, 1, \ldots, n$ olabilir ve tipi belirler. Demek ki $n + 1$ tip vardır.
2. $(\frac12, \frac12)$ için sınıfta $\binom{10}5 = 252$ kelime vardır ve $2^{nH(P)} = 2^{10} = 1024$'tür. $(\frac15, \frac45)$ için $\binom{10}2 = 45$ kelime vardır ve $2^{10 h(0.2)} = 2^{7.219} = 149$'dur. İki durumda da oran, lemmanın $\frac1{121}$ sınırının çok üstündedir.
:::

::: solution exr:aepr-triangle
Geçiş matrisinin sütunlarının toplamı da $1$'dir, bu yüzden düzgün dağılım durağandır. Her satırın entropisi $h(a)$'dır, bu yüzden @thm:aepr-markov-rate gereğince $\overline H = h(a)$ olur. Bu, $a = \frac12$ için en büyüktür ve orada $1$'dir. Yürüyenin tek yönde döndüğü $a = 0$ ve $a = 1$ için $0$'dır.
:::

::: solution exr:aepr-uniform-variance
Düzgün dağılım için her zaman $\log \frac1{p(X)} = \log k$'dir, bu yüzden $V = 0$ olur. $(\frac12, \frac14, \frac14)$ için logaritma, her biri $\frac12$ olasılıkla, $1$ ya da $2$'dir. Dolayısıyla $H = 1.5$ ve $V = \frac14$ olur. $n = 400$ için düzeltme, $nH = 600$'ün yanında $\sqrt{100} \cdot 2.326 = 23.3$ bittir.
:::

::: solution exr:aepr-graph-walk
1. @ex:markov-graph-walk gereğince durağan dağılım $\pi(v) = \frac{\deg v}{2m}$'dir. $v$'nin satırı $\deg(v)$ komşu üzerinde düzgündür, bu yüzden entropisi $\log \deg(v)$'dir. İkisini @eq:aepr-markov-rate içinde yerine koyun.

2. Bir yıldızda merkezin derecesi $m$, her yaprağın derecesi $1$'dir. Dolayısıyla oran $\frac1{2m} m \log m = \frac12 \log m$ olur. Her ikinci adım bir yaprağın serbest seçimidir, ötekiler zorunludur.

$m$ ayrıtlı bir yolda derecesi $2$ olan $m - 1$ iç köşe ve derecesi $1$ olan iki uç vardır. Oran $\frac{2(m - 1)}{2m} = 1 - \frac1m$'dir.
:::

::: solution exr:aepr-mean-falls
$h_1 = H(X_1)$ olmak üzere $h_k = H(X_k \mid X^{k-1})$ olsun. Zincir kuralı gereğince $H(X^n) = h_1 + \cdots + h_n$ olur. @eq:aepr-decrease gereğince $k \le n$ olan her $h_k$ en az $h_{n+1}$'dir, bu yüzden $H(X^n) \ge n h_{n+1}$ olur. Buradan
$$ n H(X^{n+1}) = n H(X^n) + n h_{n+1} \le n H(X^n) + H(X^n) = (n + 1) H(X^n) . $$
$n(n + 1)$'e bölün.

Eşitlik $h_1 + \cdots + h_n = n h_{n+1}$ gerektirir ve bu, $h_1 = h_2 = \cdots = h_{n+1}$ demektir. @thm:aepr-rate-exists içindeki madde 3'te olduğu gibi bu, ancak ve ancak $X_1, \ldots, X_{n+1}$ bağımsız ise geçerlidir.
:::

::: solution exr:aepr-hoeffding
1. $L_i = \log \frac1{p(X_i)}$ olsun. $1$ olasılıkla bu sayılar $\log \frac1{p_{\max}}$'tan $\log \frac1{p_{\min}}$'e kadar olan, uzunluğu $\Delta > 0$ olan aralıktadır. Bağımsızdırlar ve beklenen değerleri $H(p)$'dir. Şimdi $L_1, \ldots, L_n$'nin ortalaması için @thm:hoeffding, $\mathbb{P}(\lvert \frac1n \sum L_i - H(p) \rvert \ge \varepsilon)$ için sınırı verir. $T_\varepsilon^n$'nin dışındaki olasılık bundan büyük değildir.

2. Burada $\Delta = \log 9 = 3.170$'tir ve üs $2n \cdot 0.0025/10.05 = 0.000498 \, n$'dir. Hoeffding sınırları $1.22$, $0.166$ ve $0.014$'tür. Chebyshev sınırları $0.362$, $0.072$ ve $0.036$'dır. $n = 1000$ için Hoeffding sınırı hiçbir şey söylemez. $n = 5000$ ile $n = 10\,000$ arasında daha iyi olur ve sonra çok daha hızlı düşer.
:::

::: solution exr:aepr-random-box
Logaritma çarpımı toplama çevirir: $\ln W_n^{1/n} = \frac1n \sum_{i=1}^n \ln X_i$. $\ln X_i$ değişkenleri bağımsızdır ve aynı dağılıma sahiptir. Beklenen değerleri $\int_0^1 \ln x \, dx = -1$'dir ve $\mathbb{E} (\ln X_i)^4 = \int_0^1 (\ln x)^4 \, dx = 24$ sonludur. Demek ki beklenen değere göre dördüncü moment de sonludur ve @thm:strong-law-fourth-moment, $1$ olasılıkla $\frac1n \sum \ln X_i \to -1$ verir. Üstel fonksiyon süreklidir, bu yüzden $W_n^{1/n} \to e^{-1} = 0.368$ olur.

Bağımsızlık gereğince $\mathbb{E} W_n = 2^{-n}$'dir, bu yüzden bu hacme sahip bir küpün kenarı $\frac12$'dir. Bu daha büyüktür. Hacmin beklenen değeri, olağan kutulardan çok daha büyük olan az sayıda nadir kutudan gelir. Aynısı @sec:aepr-theorem kısmında $p(X^n)$'nin beklenen değerinde olur.
:::

::: solution exr:aepr-function-rate
1. $Y$ kaynağı durağandır, çünkü kelimeleri $X$'in kelimelerinin fonksiyonlarıdır. $Y^n$ kelimesi $X^n$'nin bir fonksiyonudur, bu yüzden @prop:entr-functions gereğince $H(Y^n) \le H(X^n)$ olur. $n$'ye bölün ve $n \to \infty$ alın.

2. $S_1, S_2, \ldots$ bağımsız hilesiz bitler, $X_i = (S_i, S_{i+1})$ ve $f(s, t) = s$ olsun. O zaman $H(X_1) = 2$ ve $H(Y_1) = 1$ olur. $X^n$ kelimesi $S^{n+1}$ ile aynıdır, bu yüzden $H(X^n) = n + 1$'dir ve oran $1$'dir. $Y$ kaynağı $S$'nin kendisidir ve oranı $1$'dir.
:::

::: solution exr:aepr-golden
Durağan dağılım $\pi(1) = a \pi(0)$ eşitliğini sağlar, bu yüzden $\pi(0) = \frac1{1 + a}$ olur. $0$'ın satırının entropisi $h(a)$, $1$'in satırının entropisi $0$'dır. Dolayısıyla oran $\frac{h(a)}{1 + a}$'dır.

$\varphi = \frac{1 + \sqrt5}2$ olsun. O zaman $\varphi^2 = \varphi + 1$ olur, bu yüzden $\frac1\varphi + \frac1{\varphi^2} = 1$'dir ve $(\frac1\varphi, \frac1{\varphi^2})$ bir dağılımdır. $(1 - a, a)$ ve $(\frac1\varphi, \frac1{\varphi^2})$ dağılımları için @lem:entr-gibbs gereğince
$$ h(a) \le (1 - a) \log \varphi + a \log \varphi^2 = (1 + a) \log \varphi . $$
Demek ki oran en çok $\log \varphi = 0.694$'tür. Eşitlik ancak ve ancak $a = \frac1{\varphi^2} = 0.382$ ise geçerlidir.

İçinde $11$ bulunmayan $n$ uzunluğundaki kelimelerin sayısı bir Fibonacci sayısıdır ve $\varphi^n$ gibi büyür. Demek ki en iyi zincir bu kelimelerin hepsini neredeyse eşit kullanır.
:::

::: solution exr:aepr-exact-type
1. Stirling formülü $\ln n! = n \ln n - n + \frac12 \ln(2 \pi n) + o(1)$ der. İkisi de $\infty$'a giden $k = an$ ve $l = (1 - a)n$ ile şunu elde ederiz:
$$ \ln \binom nk = n \ln n - k \ln k - l \ln l + \frac12 \ln \frac{2 \pi n}{2 \pi k \cdot 2 \pi l} + o(1) . $$
İlk üç terim $-n(a \ln a + (1 - a) \ln(1 - a))$'dır ve kesir $\frac1{2 \pi n a (1 - a)}$'dır. İddiayı elde etmek için $\ln 2$'ye bölün. $n = 1000$ ve $a = 0.1$ için formül $468.996 - 4.572 = 464.424$ verir. Kesin değer $464.423$'tür.

2. Birlerin sayısı $\lceil \log(n + 1) \rceil$ bit, listedeki numara $\lceil \log \binom nk \rceil$ bit gerektirir. $k = an$ için toplam $n h(a) + \log n - \frac12 \log n + O(1)$ olur. Demek ki bu yöntemin maliyeti $n h(\frac kn)$'den yaklaşık $\frac12 \log n$ bit fazladır. @lem:aepr-type-class gereğince bütün $k$'ler için $\log \binom nk \le n h(\frac kn)$'dir, bu yüzden maliyet hiçbir zaman $n h(\frac kn) + \log(n + 1) + 2$ biti aşmaz. Yöntemin $1$ olasılığını bilmesi gerekmez. $n = 1000$ ve $k = 100$ için $10 + 465 = 475$ bit tutar.
:::

::: solution exr:aepr-rate-zero
*Durağanlık.* $M = m$'yi sabitleyin. Dizide birler tam olarak $m$ modülüne göre $i \equiv U$ olan $i$ yerlerindedir ve $U$, $m$ modülüne göre düzgün dağılır. Kaydırılmış $X_2, X_3, \ldots$ dizisi, $m$ modülüne göre $U - 1$ ile aynı biçimdedir ve bu da düzgün dağılır. Demek ki her $m$ için kelimelerin iki başlangıçtaki olasılıkları aynıdır. Toplam olasılık, $2^{-m}$ ağırlıklarıyla $m$ üzerinden toplamdır, bu yüzden o da aynıdır.

*Oranın $0$ olması.* $n$ uzunluğundaki bir kelime, varsa birinci ve ikinci $1$'inin yerleriyle belirlenir, çünkü ikisinin uzaklığı $M$'dir. Demek ki en çok $1 + n + \binom n2 \le (n + 1)^2$ kelime ortaya çıkabilir. @thm:entr-bounds gereğince $H(X^n) \le 2 \log(n + 1)$ ve $\frac1n H(X^n) \to 0$ olur.

*Her zaman bir belirsizlik.* $n \ge 1$ olsun. Pozitif bir olasılıkla $M = 2n$ ve $U = n$ olur ve o zaman ilk $n - 1$ harf $0$, $X_n = 1$'dir. Pozitif bir olasılıkla $M = 2n$ ve $U = n + 1$ olur ($n = 1$ için $M = 2$ ve $U = 0$). O zaman ilk $n$ harf $0$'dır. Demek ki $n - 1$ sıfırdan oluşan kelime verildiğinde $X_n$ iki değeri de pozitif olasılıkla alır ve $H(X_n \mid X^{n-1}) > 0$ olur.
:::

::: solution exr:aepr-graph-rate
1. Bütün $Q(x, y)$ değerleri $\ge 0$'dır ve $\sum_y Q(x, y) = \frac{\lambda v(x)}{\lambda v(x)} = 1$ olur. Bu değerler ancak ve ancak ayrıtlarda pozitiftir. Çizgenin her köşeden her köşeye bir yolu vardır, bu yüzden zincir indirgenemezdir. $\pi$ onun durağan dağılımı olsun. Bir ayrıt için $\log \frac1{Q(x, y)} = \log \lambda + \log v(x) - \log v(y)$ olur. Dolayısıyla oran şudur:
$$ \sum_{x, y} \pi(x) Q(x, y) \log \frac1{Q(x, y)} = \log \lambda + \sum_x \pi(x) \log v(x) - \sum_y \pi(y) \log v(y) = \log \lambda , $$
burada son toplam $\sum_x \pi(x) Q(x, y) = \pi(y)$ eşitliğini kullanır.

2. $P$, ayrıtlar boyunca giden bir zincirin matrisi ve $\pi$, $P$'nin bir durağan dağılımı olsun. $P(x, y) > 0$ ise $Q(x, y) > 0$ olur. Her satır için @lem:entr-gibbs gereğince $H(P(x, \cdot)) \le \sum_y P(x, y) \log \frac1{Q(x, y)}$ olur. $\pi(x)$ ile çarpın ve toplayın. Madde 1'deki hesabın aynısı, şimdi $\sum_x \pi(x) P(x, y) = \pi(y)$ ile, oranın $\le \log \lambda$ olduğunu verir.

3. $w \ne 0$ ile $A w = \mu w$ olsun; burada $\mu$ ve $w$ karmaşık olabilir. $c$, $\frac{\lvert w(x) \rvert}{v(x)}$ sayılarının en büyüğü olsun ve bu değer $x$'te alınsın. O zaman $c > 0$ ve
$$ \lvert \mu \rvert \, c \, v(x) = \Bigl\lvert \sum_y A(x, y) w(y) \Bigr\rvert \le \sum_y A(x, y) \, c \, v(y) = c \lambda v(x) . $$
Dolayısıyla $\lvert \mu \rvert \le \lambda$ olur. @exr:aepr-golden alıştırmasında ayrıtlar $0 \to 0$, $0 \to 1$ ve $1 \to 0$'dır. Denklemler $v(0) + v(1) = \lambda v(0)$ ve $v(0) = \lambda v(1)$'dir, bu yüzden $\lambda^2 = \lambda + 1$ ve $\lambda = \varphi$ olur. En iyi oran, bulduğumuz gibi, $\log \varphi$'dir.
:::

::: solution exr:aepr-universal-exponent
@eq:aepr-universal gereğince $-\frac1n \log p^n(A_n^c) \ge E - \frac{\lvert \mathcal{X} \rvert}n \log(n + 1)$ olur. Demek ki her $\eta > 0$ için $p^n(A_n^c)$'nin $E + 2\eta$ üslü bir alt sınırını bulmak yeter.

$R < \log \lvert \mathcal{X} \rvert$ olduğundan $H(P) \ge R$ olan dağılımlar vardır ve $p$ pozitif olduğundan $p$'den bütün ıraksamalar sonludur. $P^*$, $H(P^*) \ge R$ ve $D(P^* \,\Vert\, p) = E$ olan bir dağılım olsun. $r$ düzgün dağılım ve $0 < t < 1$ için $P_t = (1 - t) P^* + t r$ olsun. Entropi içbükeydir (@thm:entr-concave), bu yüzden $H(P_t) \ge (1 - t) R + t \log \lvert \mathcal{X} \rvert > R$ olur. Pozitif bir $p$ için $P \mapsto D(P \,\Vert\, p)$ fonksiyonu süreklidir. Demek ki $D(P_t \,\Vert\, p) < E + \eta$ olacak biçimde $t$ seçebiliriz.

Her $n$ için, bütün $a$'larda $\lvert Q_n(a) - P_t(a) \rvert \le \frac1n$ olan, $n$ uzunluğu için bir $Q_n$ tipi vardır. Onu bulmak için bütün $n P_t(a)$ sayılarını aşağı yuvarlayın. O zaman toplam, $\lvert \mathcal{X} \rvert$'ten küçük bir tam sayı kadar eksiktir ve bu sayıda harfe $1$ ekleriz. Süreklilik gereğince $H(Q_n) \to H(P_t) > R$ ve $D(Q_n \,\Vert\, p) \to D(P_t \,\Vert\, p)$ olur. Demek ki bütün büyük $n$'ler için $T(Q_n)$ sınıfı $A_n^c$'nin içindedir ve $D(Q_n \,\Vert\, p) < E + 2 \eta$ olur. @lem:aepr-type-class içindeki madde 3 gereğince
$$ p^n(A_n^c) \ge p^n(T(Q_n)) \ge (n + 1)^{-\lvert \mathcal{X} \rvert} \, 2^{-n(E + 2\eta)} . $$
Demek ki her $\eta > 0$ için, büyük $n$'de üs $E - \eta$ ile $E + 3 \eta$ arasındadır.
:::

::: solution exr:aepr-zero-variance
1. Gelebilecek her kelimenin olasılığı $k^{-n}$'dir, bu yüzden bir kümenin olasılığı ancak ve ancak içinde bu kelimelerden en az $y = (1 - \delta) k^n$ tane varsa en az $1 - \delta$'dır. Buradan $N_n(\delta) = \lceil y \rceil$ ve $\log y \le \log N_n(\delta) \le \log(y + 1)$ olur. Burada $nH(p) = n \log k$'dir, bu yüzden $\log y = nH(p) + \log(1 - \delta)$ olur. $k \ge 2$ olduğundan $y \to \infty$ ve $\log(y + 1) - \log y = \log(1 + \frac1y) \to 0$ olur.

2. $V(p) > 0$ olduğunu varsayalım. @thm:aepr-second-order gereğince farkın $\sqrt n$'ye oranı $\sqrt V \, Q^{-1}(\delta)$'ya yakınsar. Bu $0$ değildir, çünkü $Q^{-1}(\delta) = 0$ yalnızca $\delta = \frac12$ için olur. Demek ki fark sınırlı değildir. Buradan $V(p) = 0$ olur ve @rem:aepr-zero-variance gereğince $p$, desteği üzerinde düzgündür.

3. $\delta = \frac12$ için teorem yalnızca farkın $\sqrt n$'ye oranının $0$'a yakınsadığını söyler. Farkın sınırlı olup olmadığını söylemez. @exr:aepr-least-table alıştırmasının sayıları, hileli bir para için farkın $\log n$ gibi büyüdüğünü düşündürür, ama bunu ispatlamadık.
:::

::: solution exr:aepr-exponential
1. $X^n = x^n$ ve $Y^{n-1} = y^{n-1}$ olaylarının birlikte olasılığı, bütün $i \le n - 1$ için $f(x_i) = y_i$ ise $\pi(x_1) \prod_{i=1}^{n-1} P(x_i, x_{i+1})$, değilse $0$'dır. $j \le n - 1$ için $\beta_j(x)$, $X_j = x$ verildiğinde $Y_j^{n-1} = y_j^{n-1}$ olasılığı olsun ve $\beta_n(x) = 1$ olsun. Markov özelliği gereğince, $Y^{n-1} = y^{n-1}$ ve $X_i = x$ olan $X_1, \ldots, X_i$ verildiğinde sonraki durum şu olasılıkla $x'$ olur:
$$ K_i(x, x') = \frac{P(x, x') \, \beta_{i+1}(x')}{\sum_z P(x, z) \, \beta_{i+1}(z)} . $$
Bu yalnızca $x$'e bağlıdır, bu yüzden durumlar bu koşul altında bir zincir oluşturur. Paydadaki toplam her $x$ için pozitiftir, çünkü $P$ pozitiftir ve $\beta_{i+1}$ her yerde $0$ değildir: $y^{n-1}$ kelimesinin olasılığı pozitiftir.

2. Pay en az $m \beta_{i+1}(x')$, payda en çok $M \sum_z \beta_{i+1}(z)$'dir. Demek ki bir dağılım olan $\nu_i(x') = \frac{\beta_{i+1}(x')}{\sum_z \beta_{i+1}(z)}$ ile $K_i(x, x') \ge \theta \nu_i(x')$ olur.

3. Buradaki bütün bilgiler $Y^{n-1} = y^{n-1}$ koşulu altındadır. $\theta = 1$ ise $K_i(x, \cdot) = \nu_i$ olur ve $X_{i+1}$, $X_1$'den bağımsızdır. $\theta < 1$ olsun. O zaman $K_i(x, \cdot) = \theta \nu_i + (1 - \theta) K'_i(x, \cdot)$ olur; burada $K'_i(x, \cdot)$ bir dağılımdır. Demek ki $X_{i+1}$'i iki adımda üretebiliriz. Önce $X_i$, onun yerine $\theta$ olasılıkla $e$ koyan bir silinti kanalından geçer. Sonuç $Z$'dir. $Z = e$ ise $X_{i+1}$'i $\nu_i$ dağılımıyla çekeriz. Aksi durumda $K'_i(Z, \cdot)$ dağılımıyla çekeriz. Dolayısıyla $X_1 \to X_i \to Z \to X_{i+1}$ olur ve @thm:mutu-data-processing ile @exr:mutu-erasure gereğince
$$ I(X_1; X_{i+1}) \le I(X_1; Z) = (1 - \theta) \, I(X_1; X_i) . $$
$I(X_1; X_1) = H(X_1 \mid Y^{n-1} = y^{n-1})$ ile başlarız. $n - 1$ adımdan sonra $I(X_1; X_n) \le (1 - \theta)^{n-1} H(X_1 \mid Y^{n-1} = y^{n-1})$ olur.

$Y_n$ harfi $X_n$'nin bir fonksiyonudur, bu yüzden aynı koşul altında $I(X_1; Y_n) \le I(X_1; X_n)$ olur. $y^{n-1}$ kelimeleri üzerinden ortalamayı alın. O zaman
$$ H(Y_n \mid Y^{n-1}) - H(Y_n \mid Y^{n-1}, X_1) = I(X_1; Y_n \mid Y^{n-1}) \le (1 - \theta)^{n-1} H(X_1 \mid Y^{n-1}) \le (1 - \theta)^{n-1} H(X_1) . $$
@sec:aepr-markov kısmındaki gürültülü bakış için $m = 0.01$ ve $M = 0.81$'dir, bu yüzden $\theta = 0.012$ olur. Gerçek hız bu sınırdan çok daha iyidir. Önermenin söylediği, hızın üstel olduğudur.
:::

::: solution exr:aepr-least-table
`examples/P5/typical/` içindeki `LogLeast` fonksiyonu kesin değerleri verir. Tablo bunları ve parantez içinde $nH + \sqrt{nV} \, Q^{-1}(\delta)$'nın kesin değerden ne kadar büyük olduğunu gösterir.

| $n$ | $nH$ | $\delta = 0.01$ | $\delta = 0.1$ | $\delta = 0.5$ |
| --- | --- | --- | --- | --- |
| $100$ | $46.90$ | $62.86$ ($6.17$) | $54.68$ ($4.41$) | $42.95$ ($3.95$) |
| $200$ | $93.80$ | $118.49$ ($6.60$) | $105.49$ ($5.55$) | $89.36$ ($4.44$) |
| $500$ | $234.50$ | $277.01$ ($6.96$) | $256.07$ ($5.68$) | $229.40$ ($5.10$) |
| $1000$ | $469.00$ | $531.54$ ($7.42$) | $501.11$ ($6.42$) | $463.40$ ($5.60$) |
| $2000$ | $937.99$ | $1029.19$ ($7.74$) | $985.51$ ($6.99$) | $931.89$ ($6.10$) |
| $5000$ | $2344.98$ | $2493.00$ ($8.41$) | $2423.51$ ($7.65$) | $2338.22$ ($6.76$) |

$n = 500$'den $n = 5000$'e hata $1.45$, $1.97$ ve $1.66$ bit büyür. $\frac12 \log n$ terimi $1.66$ büyür. Demek ki üçüncü terim için iyi bir tahmin, sınırlı kalan bir hatayla, $-\frac12 \log n$'dir. $\delta = 0.5$ için hata bütün satırlarda, $0.02$ farkla, $\frac12 \log n + 0.62$'dir. Öteki değerler için bu miktarlar biraz sıçrar, çünkü küme genellikle birlerinin sayısı aynı olan kelimelerin bir sınıfının içinde biter.
:::

::: solution exr:aepr-lean-choose
Kesin olarak $0$ ile $1$ arasında olan $p = \frac kn$ sayısını alın. Binom toplamının bir terimi $\binom nk p^k (1 - p)^{n - k} \le 1$ verir. $np = k$ ve $n(1 - p) = n - k$ olduğundan $e^{n h(p)}$, $p^k (1 - p)^{n - k}$'nin tersidir. Aşağıdaki ilk teorem, bir terimle olan adımdır.

```lean
import Mathlib.Analysis.SpecialFunctions.BinaryEntropy
import Mathlib.Data.Nat.Choose.Sum
import Mathlib.Tactic

/-- One term of the binomial sum is at most the whole sum. -/
theorem choose_term_le_one {n k : ℕ} (hkn : k ≤ n) {p q : ℝ} (hp : 0 ≤ p) (hq : 0 ≤ q)
    (hpq : p + q = 1) : p ^ k * q ^ (n - k) * (n.choose k : ℝ) ≤ 1 := by
  have h := add_pow p q n
  rw [hpq, one_pow] at h
  rw [h]
  have hk : k ∈ Finset.range (n + 1) := Finset.mem_range.mpr (by omega)
  refine Finset.single_le_sum (f := fun m => p ^ m * q ^ (n - m) * (n.choose m : ℝ)) ?_ hk
  intro m _
  exact mul_nonneg (mul_nonneg (pow_nonneg hp _) (pow_nonneg hq _)) (Nat.cast_nonneg _)

theorem choose_le_exp_binEntropy {n k : ℕ} (hk : 0 < k) (hkn : k < n) :
    (n.choose k : ℝ) ≤ Real.exp (n * Real.binEntropy (k / n)) := by
  have hn : (0 : ℝ) < n := by exact_mod_cast hk.trans hkn
  have hk' : (0 : ℝ) < k := by exact_mod_cast hk
  have hkn' : (k : ℝ) < n := by exact_mod_cast hkn
  obtain ⟨p, hp⟩ : ∃ p : ℝ, p = k / n := ⟨_, rfl⟩
  have hp0 : 0 < p := hp ▸ div_pos hk' hn
  have hp1 : 0 < 1 - p := by
    rw [hp, sub_pos, div_lt_one hn]
    exact hkn'
  have hnp : (k : ℝ) = n * p := by
    rw [hp]
    field_simp
  have term := choose_term_le_one hkn.le hp0.le hp1.le (add_sub_cancel p 1)
  have e1 : p ^ k = Real.exp (k * Real.log p) := by
    rw [← Real.log_pow, Real.exp_log (pow_pos hp0 k)]
  have e2 : (1 - p) ^ (n - k) = Real.exp (((n - k : ℕ) : ℝ) * Real.log (1 - p)) := by
    rw [← Real.log_pow, Real.exp_log (pow_pos hp1 _)]
  have weight : p ^ k * (1 - p) ^ (n - k) = Real.exp (-(n * Real.binEntropy p)) := by
    rw [e1, e2, ← Real.exp_add, Nat.cast_sub hkn.le, Real.binEntropy, Real.log_inv,
      Real.log_inv, hnp]
    congr 1
    ring
  rw [← hp]
  rw [weight, Real.exp_neg, inv_mul_le_iff₀ (Real.exp_pos _), mul_one] at term
  exact term
```

$k = 0$ ve $k = n$ için iki taraf da $1$'dir, çünkü Mathlib'de $\ln 0 = 0$'dır.
:::
