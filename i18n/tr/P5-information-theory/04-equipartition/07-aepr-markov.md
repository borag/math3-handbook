---
title: Markov kaynakları
source: content/P5-information-theory/04-equipartition/07-aepr-markov.md
source_hash: "df80d11e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Markov zinciri, belleği olan en basit kaynaktır: sonraki harf geçmişe yalnızca şimdiki harf yoluyla bağlıdır. P1, bir zincirin zamanlarını $0$'dan başlayarak numaralandırır. Burada zamanlar $1$'den başlar, yani bir zincir $X_1, X_2, \ldots$ biçimindedir ve $x$'ten $y$'ye gitme olasılığı için $P(x, y)$ yazarız. $X_1$'in dağılımı $\mu$ ise @prop:markov-path gereğince
$$ p(x^n) = \mu(x_1) \, P(x_1, x_2) \, P(x_2, x_3) \cdots P(x_{n-1}, x_n) . $$ {#eq:aepr-chain-word}
$\pi$, zincirin bir durağan dağılımı olsun (@def:stationary-distribution). $X_1$'in dağılımı $\pi$ ise $X_2$'ninki de odur. Demek ki @eq:aepr-chain-word gereğince her kelimenin $2$ yerinden başlayarak gelme olasılığı, $1$ yerinden başlayarak gelme olasılığıyla aynıdır ve zincir durağan bir kaynaktır.

::: theorem thm:aepr-markov-rate (Bir Markov zincirinin entropi oranı) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$, sonlu $\mathcal{X}$ kümesi üzerinde geçiş matrisi $P$ olan bir Markov zinciri olsun ve $X_1$'in dağılımı bir $\pi$ durağan dağılımı olsun. O zaman
$$ \overline H = H(X_2 \mid X_1) = \sum_{x \in \mathcal{X}} \pi(x) \, H(P(x, \cdot)) , $$ {#eq:aepr-markov-rate}
burada $P(x, \cdot)$, $x$'in satırıdır ve $\mathcal{X}$ üzerinde bir dağılımdır. Zincir indirgenemez ise tam olarak bir durağan dağılım vardır ve $\overline H$ yalnızca $P$'ye bağlıdır.
:::

::: proof
$n \ge 2$ olsun. Olasılığı pozitif olan bir $x^{n-1}$ kelimesi için $X^{n-1} = x^{n-1}$ verildiğinde $X_n$ harfinin dağılımı $P(x_{n-1}, \cdot)$'dir. Bu yalnızca son $x_{n-1}$ harfine bağlıdır. Koşullu entropinin tanımı (@def:entr-conditional) gereğince $H(X_n \mid X^{n-1})$, $H(P(X_{n-1}, \cdot))$'nin beklenen değeridir. $X_{n-1}$'in dağılımı $\pi$ olduğundan bu, her $n \ge 2$ için @eq:aepr-markov-rate içindeki toplamdır. Demek ki @thm:aepr-rate-exists gereğince limit de bu sayıdır. Son iddia @thm:stationary-exists-unique teoremidir.
:::

::: example ex:aepr-chain (İki durum)
$P$'nin satırları $(0.9, 0.1)$ ve $(0.4, 0.6)$ olsun. Durağan dağılım $\pi(0) \cdot 0.1 = \pi(1) \cdot 0.4$ eşitliğini sağlar, bu yüzden $\pi = (0.8, 0.2)$ olur. Oran şudur:
$$ \overline H = 0.8 \cdot h(0.1) + 0.2 \cdot h(0.4) = 0.8 \cdot 0.4690 + 0.2 \cdot 0.9710 = 0.569 . $$
Aynı $0.8$ ve $0.2$ olasılıklarına sahip bağımsız harflerin bir kaynağının entropisi $h(0.2) = 0.722$'dir. Demek ki bellek harf başına $0.153$ bit tasarruf ettirir. $n$ harfli bir blok için $H(X^n) = 0.722 + (n - 1) \cdot 0.569$ olur ve harf başına ortalama, oranı $\frac{0.153}n$ kadar aşar.
:::

## Zincirler için özellik

Şimdi bir yolu izleyelim. @eq:aepr-chain-word gereğince olasılığının logaritması yine bir toplamdır, ama terimleri harf çiftlerine aittir:
$$ \log \frac1{p(X^n)} = \log \frac1{\mu(X_1)} + \sum_{i=1}^{n-1} \log \frac1{P(X_i, X_{i+1})} . $$ {#eq:aepr-pair-sum}
Demek ki çiftler için bir büyük sayılar yasasına ihtiyacımız vardır. Çiftlerin kendileri de bir zincir oluşturur. @fig:aepr-chain bunu iki durum için gösteriyor: $01$ çiftinden sonraki çift $10$ ya da $11$'dir, çünkü ortadaki harf ortaktır.

::: figure fig:aepr-chain {fig=p5-aepr-chain width=1.0 panels=2}
Solda: @ex:aepr-chain içindeki zincir ve geçiş olasılıkları. Sağda: $(X_i, X_{i+1})$ çiftlerinin zinciri. Bir ok $xy$'den $yz$'ye gider ve olasılığı $P(y, z)$'dir.
:::

::: theorem thm:aepr-markov-aep (Markov zincirleri için eşbölüşüm) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$, sonlu $\mathcal{X}$ kümesi üzerinde, geçiş matrisi $P$ olan indirgenemez bir Markov zinciri olsun ve $X_1$'in dağılımı herhangi bir $\mu$ olsun; örneğin ilk harf sabit olabilir. $\overline H$, @eq:aepr-markov-rate içindeki, $\pi$ durağan dağılımıyla alınan sayı olsun. O zaman $1$ olasılıkla
$$ \frac1n \log \frac1{p(X^n)} \to \overline H \qquad (n \to \infty) . $$ {#eq:aepr-markov-aep}
Zincirin bir periyodu olabilir.
:::

::: proof
$E$, $P(x, y) > 0$ olan $(x, y)$ çiftlerinin kümesi olsun. $1$ olasılıkla bütün $Z_i = (X_i, X_{i+1})$ çiftleri $E$'dedir ve $\mu(X_1) > 0$ olur.

*Çiftler $E$ üzerinde indirgenemez bir zincir oluşturur.* @eq:aepr-chain-word gereğince $Z_1 = (x_1, x_2), \ldots, Z_n = (x_n, x_{n+1})$ olasılığı, $\mu(x_1) P(x_1, x_2)$ ile $\prod_{i=2}^n P(x_i, x_{i+1})$'in çarpımıdır. Bu, $(x, y)$'den $(y, z)$'ye $P(y, z)$ olasılıkla, bütün öteki çiftlere $0$ olasılıkla giden bir Markov zincirinin biçimidir. $(x, y)$ ve $(u, v)$, $E$'de olsun. $X$ zinciri indirgenemezdir, bu yüzden olasılıkları pozitif olan adımlardan oluşan bir $y \to \cdots \to u$ yolu vardır. $y = u$ ise bu yolun hiç adımı yoktur. Yolu $u \to v$ adımıyla sürdürün. $x \to y \to \cdots \to u \to v$ boyunca çiftler, $(x, y)$'den $(u, v)$'ye pozitif bir olasılıkla götürür.

*Durağan dağılımı.* $(x, y) \in E$ için $\pi_2(x, y) = \pi(x) P(x, y)$ olsun. Bu, $E$ üzerinde bir dağılımdır. Bir adım sonra $(y, z)$'de olma olasılığı $\sum_x \pi(x) P(x, y) P(y, z) = \pi(y) P(y, z)$'dir. Demek ki $\pi_2$ durağandır ve @thm:stationary-exists-unique gereğince tek durağan dağılımdır.

*Limit.* $f(x, y) = \log \frac1{P(x, y)}$ fonksiyonu $E$ üzerinde sonludur. Markov zincirleri için ergodik teorem (@thm:markov-ergodic) gereğince $1$ olasılıkla
$$ \frac1{n - 1} \sum_{i=1}^{n-1} f(X_i, X_{i+1}) \to \sum_{(x, y) \in E} \pi(x) P(x, y) \log \frac1{P(x, y)} = \sum_x \pi(x) H(P(x, \cdot)) = \overline H . $$
@eq:aepr-pair-sum içindeki ilk terim sabit bir sonlu sayıdır, bu yüzden $n$'ye bölününce $0$'a yakınsar. Ayrıca $\frac{n-1}n \to 1$ olur.
:::

@thm:markov-ergodic teoreminin P1'deki ispatı bir adımda, P1'in ispatsız ifade ettiği genel güçlü büyük sayılar yasasını kullanır. Sonlu bir zincir için bu yasaya gerek yoktur: gezilerin uzunlukları aynı dağılımlı ve bağımsızdır ve @lem:markov-geometric-tail gereğince dördüncü momentleri sonludur, bu yüzden @thm:strong-law-fourth-moment yeter.

$1$ olasılıkla yakınsama, olasılıkta yakınsamayı gerektirir. Bu yüzden @rem:aepr-transfer zincire uygulanır. Yaklaşık $2^{n \overline H}$ tipik kelime vardır ve $(0, 1)$ içindeki her $\delta$ için $\frac1n \log N_n(\delta) \to \overline H$ olur. @ex:aepr-chain içindeki zincir ve $n = 1000$ için bu, yaklaşık $2^{569}$ kelime demektir; aynı olasılıklara sahip bağımsız harfler ise yaklaşık $2^{722}$ kelime gerektirir.

## Bir zincire gürültülü bakış

Çoğu zaman zincirin durumunu görmeyiz. Yalnızca onun bir $Y_i = f(X_i)$ fonksiyonunu görürüz. Bir örnek, gürültülü bir kanaldan okuduğumuz iki durumlu bir zincirdir. $S_i$ durumu @ex:aepr-chain örneğini izler ve $Y_i$, $S_i$'nin $0.1$ olasılıkla çevrildikten sonraki hâlidir. Çevirmeler birbirinden ve durumlardan bağımsızdır. $N_i$, çevirmenin olup olmadığını söyleyen bit olsun. O zaman $X_i = (S_i, N_i)$ dört durumlu bir zincirdir ve $2$ modülüne göre $Y_i = S_i + N_i$, $X_i$'nin bir fonksiyonudur.

$Y_1, Y_2, \ldots$ harfleri genel olarak bir Markov zinciri değildir ve @eq:aepr-markov-rate formülü onlara uygulanamaz. Ama iki taraftan sınırlar vardır ve bunlar buluşur. Üst sınır, sonraki harfin belirsizliğidir. Alt sınır için ise biri bize başlangıçtaki durumu söyler.

::: proposition prop:aepr-hidden (Bir zincirin fonksiyonunun entropi oranı) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$ sonlu bir $\mathcal{X}$ kümesi üzerinde durağan bir Markov zinciri, $f : \mathcal{X} \to \mathcal{Y}$ bir fonksiyon ve $Y_i = f(X_i)$ olsun. $Y_1, Y_2, \ldots$ kaynağı durağandır. $\overline H$ onun entropi oranı olsun. Bütün $n \ge 1$ için
$$ H(Y_n \mid Y^{n-1}, X_1) \le \overline H \le H(Y_n \mid Y^{n-1}) . $$ {#eq:aepr-hidden}
Sol taraf $n$ ile azalmaz, sağ taraf artmaz ve farkları en çok $\frac1n H(X_1)$'dir.
:::

::: proof
$Y$'nin kelimeleri $X$'in kelimelerinin fonksiyonlarıdır, bu yüzden $Y$ durağandır. Üst sınır, @thm:aepr-rate-exists içindeki madde 2'dir. Sağ taraf için $u_n$, sol taraf için $l_n$ yazın.

*Sol taraf azalmaz.* Markov özelliği gereğince, $X_2$ verildiğinde $(X_1, Y_1)$ çifti $X_3, X_4, \ldots$'ten ve dolayısıyla $Y_3, \ldots, Y_{n+1}$'den bağımsızdır. $X_2$ verildiğinde $Y_2$ harfi bilinir. Demek ki $n \ge 2$ için $X_1$ ve $Y_1$'i koşula ekleyebilir ya da dışarıda bırakabiliriz:
$$ l_n = H(Y_{n+1} \mid Y_2^n, X_2) = H(Y_{n+1} \mid Y_1^n, X_1, X_2) \le H(Y_{n+1} \mid Y_1^n, X_1) = l_{n+1} . $$ {#eq:aepr-lower-grows}
İlk adım bir yer kaydırmadır ve eşitsizlik @thm:entr-conditioning teoremidir. $n = 1$ için $l_1 = H(f(X_1) \mid X_1) = 0 \le l_2$ olur.

*Sol taraf bir alt sınırdır.* $m \ge 1$ olsun. Aynı biçimde, $m$ yer kaydırarak,
$$ l_n = H(Y_{m+n} \mid Y_{m+1}^{m+n-1}, X_{m+1}) = H(Y_{m+n} \mid Y_1^{m+n-1}, X_1^{m+1}) \le H(Y_{m+n} \mid Y_1^{m+n-1}) = u_{m+n} . $$
$m \to \infty$ iken sağ taraf $\overline H$'ye yakınsar.

*Fark.* Zincir kuralı gereğince, bir kez $X_1$ koşulu olmadan, bir kez de onunla,
$$ \sum_{k=1}^n (u_k - l_k) = H(Y^n) - H(Y^n \mid X_1) = H(X_1) - H(X_1 \mid Y^n) \le H(X_1) . $$ {#eq:aepr-gap}
$u_k - l_k$ terimleri en az $0$'dır ve $k$ ile artmaz. Dolayısıyla $n(u_n - l_n) \le H(X_1)$ olur.
:::

İki duruma gürültülü bakış için program bütün $y^n$ kelimeleri üzerinden toplar ve şu tabloyu verir.

| $n$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $H(Y_n \mid Y^{n-1})$ | $0.8267$ | $0.7789$ | $0.7750$ | $0.7748$ | $0.7748$ | $0.7748$ |
| $H(Y_n \mid Y^{n-1}, X_1)$ | $0.0000$ | $0.7404$ | $0.7725$ | $0.7746$ | $0.7748$ | $0.7748$ |
| fark | $0.8267$ | $0.0386$ | $0.0025$ | $0.0002$ | $1.2 \cdot 10^{-5}$ | $7.6 \cdot 10^{-7}$ |

Demek ki dört basamağa kadar $\overline H = 0.7748$'dir. Gürültü kaynağı daha az öngörülebilir yapar: gürültüsüz zincirin oranı $0.569$'dur. Fark, @eq:aepr-gap ile elde edilen $\frac{1.191}n$ sınırından çok daha hızlı düşer: her adımda $14$ ile $22$ arasında bir sayıya bölünür. @exr:aepr-exponential, geçiş olasılıkları pozitif olan her zincir için böyle bir hızı ispatlar.

::: check chk:aepr-markov
1. Üç durumlu bir zincir her adımda $0.75$ olasılıkla $1 \to 2 \to 3 \to 1$ biçiminde döner, $0.25$ olasılıkla yerinde kalır. Entropi oranını bulun.
2. Hangi zincirler için $\overline H = 0$ olur?
3. @prop:aepr-hidden içinde $f$ birebir olsun. $n = 2$ için @eq:aepr-hidden eşitsizliğinin iki tarafı nedir?
:::
