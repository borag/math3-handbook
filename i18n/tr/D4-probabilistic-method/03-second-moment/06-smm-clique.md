---
title: "Rastgele bir çizgenin klik sayısı"
source: content/D4-probabilistic-method/03-second-moment/06-smm-clique.md
source_hash: "b93aa2e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $G$ çizgesinin [[clique|klik sayısı]] $\omega(G)$, $G$ içindeki en büyük kliğin büyüklüğüdür (@def:col-clique-independent). Erdős'ün Ramsey sayıları için alt sınırı (@thm:erdos-lower-bound), $G(n, 1/2)$'de pozitif olasılıkla $2 \log_2 n$ büyüklüğünde bir klik bulunmadığını söyler. İkinci moment, $G(n, 1/2)$'nin klik sayısının yüksek olasılıkla iki değerden birini aldığını gösterir.

## Kliklerin beklenen sayısı

$G = G(n, 1/2)$ olsun ve $X_k$, $G$ içindeki $k$ büyüklüğündeki kliklerin sayısı olsun. Bir $k$-küme $2^{-\binom{k}{2}}$ olasılıkla bir kliktir, dolayısıyla
$$ f(k) = \mathbb{E} X_k = \binom{n}{k} \, 2^{-\binom{k}{2}} . $$ {#eq:smm-clique-f}
$k_0 = k_0(n)$, $f(k) \ge 1$ olan en büyük $k$ olsun. @fig:smm-clique-f, $n = 1000$ için $\log_2 f(k)$'yi gösteriyor. $k_0 = 15$'teki değer $f(15) = 16.96$, bir sonraki değer $f(16) = 0.032$'dir.

::: figure fig:smm-clique-f {fig=d4-smm-clique-f width=1}
$G(1000, 1/2)$ içindeki $k$ büyüklüğündeki kliklerin beklenen sayısı $f(k)$, $\log_2$ ölçeğinde, $k = 1, \dots, 21$ için. En büyük değer $k = 7$'dedir. $f(k) \ge 1$ olan son $k$, $k_0 = 15$'tir. Kesikli çizgi $2 \log_2 1000 = 19.93$'ü gösterir.
:::

::: proposition prop:smm-clique-k0 (Beklenen değerin 1'in altına indiği nokta) {lean="none: real estimates of `f(k)` near `2 log_2 n`; the proof is long"}
1. $1 \le k < n$ için
$$ \frac{f(k + 1)}{f(k)} = \frac{n - k}{(k + 1) \, 2^k} . $$ {#eq:smm-clique-ratio}
$k \ge \frac32 \log_2 n$ ise bu oran en çok $n^{-1/2}$'dir.
2. $n \ge 16$ için
$$ 2 \log_2 n - 2 \log_2 \log_2 n - 2 < k_0 < 2 \log_2 n + 1 . $$
:::

::: proof
1. $\binom{n}{k + 1} / \binom{n}{k} = (n - k)/(k + 1)$ ve $\binom{k + 1}{2} - \binom{k}{2} = k$'dir. $2^k \ge n^{3/2}$ ise oran en çok $n / n^{3/2} = n^{-1/2}$ olur.

2. Üst sınır için, $\binom{n}{k} \le n^k / k!$ eşitsizliği $f(k) \le (n \, 2^{-(k - 1)/2})^k / k!$ verir. $k \ge 2 \log_2 n + 1$ ise $n \, 2^{-(k - 1)/2} \le 1$ ve $f(k) \le 1/k! < 1$ olur. Dolayısıyla $k_0 < 2 \log_2 n + 1$.

Alt sınır için $k = \lfloor 2 \log_2 n - 2 \log_2 \log_2 n - 1 \rfloor$ olsun; bu, $n \ge 16$ için en az 3'tür. O zaman $\binom{n}{k} \ge (n/k)^k$ eşitsizliği $f(k) \ge (n / (k \, 2^{(k - 1)/2}))^k$ verir. Burada, $k \le 2 \log_2 n$ olduğundan $\log_2 k \le 1 + \log_2 \log_2 n$'dir ve $(k - 1)/2 \le \log_2 n - \log_2 \log_2 n - 1$'dir. Dolayısıyla $\log_2 (k \, 2^{(k - 1)/2}) \le \log_2 n$ ve $f(k) \ge 1$ olur. Buradan $k_0 \ge k > 2 \log_2 n - 2 \log_2 \log_2 n - 2$ çıkar.
:::

Daha ince bir hesap $k_0 = 2 \log_2 n - 2 \log_2 \log_2 n + O(1)$ verir (@exr:smm-clique-k0). $n = 100$, 200 ve 1000 için $k_0 = 9$, 11 ve 15 elde ederiz, $2 \log_2 n$ ise $13.3$, $15.3$ ve $19.9$'dur.

Birinci moment gereğince $\mathbb{P}(\omega(G) \ge k) = \mathbb{P}(X_k > 0) \le f(k)$ olur. Önermenin 1. maddesi, $k_0$ yakınındaki her adımda $f$'nin, en az $\sqrt{n}$ olan bir sayıya bölünerek indiğini söyler. Dolayısıyla $f(k_0 + 2) \le n^{-1/2}$'dir ve yüksek olasılıkla $\omega(G) \le k_0 + 1$ olur. Alt sınır ikinci momenti gerektirir.

## Klik sayımının ikinci momenti

::: lemma lem:smm-clique-variance (Klik sayımının varyansı) {lean="none: the variance of the clique count in `G(n, 1/2)`; the proof is long"}
Yeterince büyük her $n$ için ve $\frac32 \log_2 n \le k \le 2 \log_2 n + 1$ olan her $k$ için
$$ \mathbb{P}(\omega(G) < k) = \mathbb{P}(X_k = 0) \le \frac{2}{f(k)} + \frac{4 k^4}{n} . $$ {#eq:smm-clique-lemma}
:::

::: proof
@prop:smm-variance-indicators önermesini kullanırız. $S \ne T$ ve $\lvert S \cap T \rvert \ge 2$ olduğunda $S \sim T$ olsun. $i$ ortak köşesi olan iki $k$-küme $2 \binom{k}{2} - \binom{i}{2}$ ayrıt kaplar. $\lvert S \cap T \rvert = i$ olan $\binom{n}{k} \binom{k}{i} \binom{n - k}{k - i}$ sıralı ikili vardır. $\mu = f(k)$ ve $\mu^2 = \binom{n}{k}^2 2^{-2\binom{k}{2}}$ ile şunu elde ederiz:
$$ \frac{\Delta}{\mu^2} = \sum_{i = 2}^{k - 1} h(i) , \qquad h(i) = \frac{\binom{k}{i} \binom{n - k}{k - i}}{\binom{n}{k}} \, 2^{\binom{i}{2}} . $$
$n$'yi, her $k \le 2 \log_2 n + 1$ için $n - k \ge n/2$, $2 k^2 n^{-1/2} \le 1/2$ ve $\sqrt{2} \, k \, n^{-1/8} \le 1/2$ olacak kadar büyük alın.

Küçük örtüşmeler, $2 \le i \le k/2$. $\binom{k}{i} \le k^i / i!$ ve $\binom{n - k}{k - i} / \binom{n}{k} \le \binom{n}{k - i} / \binom{n}{k} \le (k/(n - k))^i$'dir. $i \le k/2 \le \log_2 n + \frac12$ olduğundan $2^{(i - 1)/2} \le n^{1/2}$'dir. Dolayısıyla
$$ h(i) \le \frac{1}{i!} \Bigl( \frac{k^2 \, 2^{(i - 1)/2}}{n - k} \Bigr)^i \le \frac{b^i}{i!} , \qquad b = 2 k^2 n^{-1/2} \le \frac12 . $$
$i \ge 2$ üzerinden toplam en çok $b^2 e^b / 2 \le b^2 = 4k^4 / n$'dir.

Büyük örtüşmeler, $k/2 < i \le k - 1$. $j = k - i$ koyun, dolayısıyla $1 \le j < k/2$'dir. Burada $\binom{k}{i} = \binom{k}{j}$ ve $\binom{k}{2} - \binom{k - j}{2} = j (2k - j - 1)/2$'dir. $\binom{n}{k} 2^{-\binom{k}{2}} = f(k)$ olduğundan
$$ h(i) = \frac{\binom{k}{j} \binom{n - k}{j}}{f(k)} \, 2^{-j (2k - j - 1)/2} \le \frac{1}{j! \, f(k)} \bigl( k n \, 2^{-(2k - j - 1)/2} \bigr)^j . $$
$j < k/2$'den $2k - j - 1 > \frac32 k - 1$, $k \ge \frac32 \log_2 n$'den de $2^{-3k/4} \le n^{-9/8}$ elde ederiz. Dolayısıyla taban en çok $\sqrt{2} \, k \, n \cdot n^{-9/8} = \sqrt{2} \, k \, n^{-1/8} = c \le \frac12$'dir. $j \ge 1$ üzerinden toplam en çok $(e^c - 1)/f(k) \le 1/f(k)$'dir.

İkisi birlikte $\Delta / \mu^2 \le 1/f(k) + 4k^4/n$ verir. $1/\mu = 1/f(k)$ ile @prop:smm-variance-indicators, @eq:smm-clique-lemma eşitsizliğini verir.
:::

Örtüşmesi küçük olan ikililer neredeyse bağımsızdır ve bedelleri $O(k^4/n)$'dir. Örtüşmesi büyük olan ikililer güçlü biçimde bağımlıdır, ama sayıları azdır.

## İki değer

::: theorem thm:smm-clique-two-point (Klik sayısının iki noktada yoğunlaşması) {lean="none: rests on lem:smm-clique-variance"}
Yeterince büyük her $n$ için, şu koşulu sağlayan bir $k \in \{k_0 - 1, k_0\}$ tam sayısı vardır:
$$ \mathbb{P}\bigl( \omega(G(n, 1/2)) \in \{k, k + 1\} \bigr) \ge 1 - 3 n^{-1/4} - \frac{4 (2 \log_2 n + 1)^4}{n} . $$
Özel olarak, olasılıkta $\omega(G(n, 1/2)) / (2 \log_2 n) \to 1$ olur.
:::

::: proof
@prop:smm-clique-k0 gereğince, büyük $n$ için $k_0 - 1 \ge \frac32 \log_2 n$ ve $k_0 \le 2 \log_2 n + 1$'dir. Bu yüzden @lem:smm-clique-variance hem $k_0 - 1$'e hem de $k_0$'a uygulanır; @prop:smm-clique-k0 önermesinin 1. maddesi de $k_0 - 1$, $k_0$ ve $k_0 + 1$'de uygulanır. Her $m$ için $\mathbb{P}(\omega \ge m) \le f(m)$ eşitsizliğini kullanırız. İki durum vardır.

$f(k_0 + 1) \le n^{-1/4}$ ise $k = k_0 - 1$ alın. O zaman $\mathbb{P}(\omega \ge k_0 + 1) \le n^{-1/4}$ olur. Ayrıca $f(k_0 - 1) \ge n^{1/2} f(k_0) \ge n^{1/2}$'dir, dolayısıyla lemma $\mathbb{P}(\omega < k_0 - 1) \le 2 n^{-1/2} + 4 (k_0 - 1)^4 / n$ verir.

$f(k_0 + 1) > n^{-1/4}$ ise $k = k_0$ alın. O zaman $f(k_0) \ge n^{1/2} f(k_0 + 1) > n^{1/4}$'tür, dolayısıyla lemma $\mathbb{P}(\omega < k_0) \le 2 n^{-1/4} + 4 k_0^4 / n$ verir. Ayrıca $f(k_0 + 1) < 1$ olduğundan $f(k_0 + 2) \le n^{-1/2} f(k_0 + 1) < n^{-1/2}$'dir. Dolayısıyla $\mathbb{P}(\omega \ge k_0 + 2) < n^{-1/2}$ olur.

Her iki durumda da iki hatanın toplamı en çok $3 n^{-1/4} + 4 (2 \log_2 n + 1)^4 / n$'dir. Son iddia $k_0 = 2 \log_2 n - O(\log \log n)$'den çıkar.
:::

Yüksek olasılıkla iki değerden birini alan bir rastgele değişkenin gösterdiği davranışa **iki noktada yoğunlaşma** (two-point concentration) denir. Klik sayısının beklenen değeri $2 \log_2 n$ gibi büyüdüğü hâlde klik sayısı bu özelliğe sahiptir.

$n$'lerin çoğu için iki değer bire iner. $f(k_0) \ge \ln n$ ve $f(k_0 + 1) \le 1 / \ln n$ olduğunda $n$'ye iyi deyin.

::: corollary cor:smm-clique-one-value ($n$'lerin çoğu için bir değer) {lean="none: rests on thm:smm-clique-two-point"}
Yeterince büyük her iyi $n$ için
$$ \mathbb{P}\bigl( \omega(G(n, 1/2)) = k_0 \bigr) \ge 1 - \frac{3}{\ln n} - \frac{4 (2 \log_2 n + 1)^4}{n} . $$
İyi olmayan $n \le N$ sayılarının sayısı $O(N \ln \ln N / \ln N)$'dir.
:::

::: proof
İyi bir $n$ için birinci moment $\mathbb{P}(\omega \ge k_0 + 1) \le f(k_0 + 1) \le 1/\ln n$, @lem:smm-clique-variance ise $\mathbb{P}(\omega < k_0) \le 2/\ln n + 4 k_0^4 / n$ verir.

Sayım için $f$ yerine $f_n$ yazın, $L = \ln N$ olsun ve $\sqrt{N} \le n \le N$ aralığını ele alın. @prop:smm-clique-k0 gereğince, $N$ büyük olduğunda bu $n$'ler için $k_0(n) \ge \frac12 \log_2 N$'dir, dolayısıyla aşağıdaki bütün $k$'ler $k \ge 2 \ln L$ ve $k \ge \log_2 L$ koşullarını sağlar. $n$ iyi değilse $k = k_0(n)$ ya da $k = k_0(n) + 1$ için $1/L \le f_n(k) \le L$ olur. $k$'yi sabitleyin ve $I_k$, $1/L \le f_n(k) \le L$ olan $n$'lerin kümesi olsun. $f_{n+1}(k)/f_n(k) = (n + 1)/(n + 1 - k)$ olduğundan $f_n(k)$ değeri $n$ ile büyür, dolayısıyla $I_k$ bir $\{a, \dots, a + m\}$ aralığıdır. Logaritması her adımda $-\ln(1 - k/(n + 1)) \ge k/(n + 1)$ kadar, toplamda ise en çok $2 \ln L$ kadar büyür. Dolayısıyla $k \ln((a + m + 1)/(a + 1)) \le 2 \ln L$ olur ve $0 \le x \le 1$ için $e^x - 1 \le 2x$ olduğundan $m \le (a + 1)(e^{2 \ln L / k} - 1) \le 4 (a + 1) \ln L / k$ olur.

Şimdi $a$'yı sınırlarız. $f_a(k) \le L$ ve $\binom{a}{k} \ge (a/k)^k$'den $a \le k \, 2^{(k - 1)/2} L^{1/k} \le 2 k \, 2^{(k - 1)/2}$ elde ederiz. Dolayısıyla $\lvert I_k \rvert = m + 1 \le 12 \cdot 2^{(k - 1)/2} \ln L + 1 \le 12 \cdot 2^{k/2} \ln L$ olur. İlgili $k$'ler en çok $k_1 = k_0(N) + 1$'dir, çünkü @prop:smm-clique-k0 önermesinin 1. maddesi gereğince $k \ge k_0(N) + 2$ için $f_N(k) < N^{-1/2} < 1/L$'dir. Ayrıca $\binom{N}{k} \le (eN/k)^k$ ile $f_N(k_0(N)) \ge 1$, $2^{(k_0(N) - 1)/2} \le e N / k_0(N)$ verir. $12 \cdot 2^{k/2} \ln L$'nin $k \le k_1$ üzerinden toplamı bir geometrik toplamdır ve en çok $4 \cdot 12 \cdot 2^{k_1/2} \ln L \le 96 e N \ln L / k_0(N)$'dir. Büyük $N$ için $k_0(N) \ge \log_2 N$ olduğundan ve $n < \sqrt{N}$ en çok $\sqrt{N}$ eklediğinden sayı $O(N \ln \ln N / \ln N)$'dir.
:::

@fig:smm-clique-f içindeki sayılar sonucun nasıl işlediğini gösterir. $n = 1000$ için $f(15) = 16.96 \ge \ln 1000$ ve $f(16) = 0.032 \le 1/\ln 1000$'dir, dolayısıyla $n = 1000$ iyidir. İspatın sınırları bu büyüklükte zayıftır, ama kesin ikinci moment $\mathbb{P}(X_{15} = 0) \le \operatorname{Var} X_{15} / f(15)^2 = 0.178$ verir. $\mathbb{P}(\omega \ge 16) \le 0.032$ ile $\mathbb{P}(\omega(G(1000, 1/2)) = 15) \ge 0.79$ elde ederiz.

## Klik sayısını hesaplama

Bir dal ve sınır araması, birkaç yüz köşeli çizgelerin klik sayısını kesin olarak bulur.

::: algorithm alg:smm-clique-number (Dal ve sınır yöntemiyle klik sayısı)
1. $R$ boş olsun, $P$ bütün köşeler olsun ve en iyi büyüklük 0 olsun
2. $P$'yi, her renk sınıfı bir bağımsız küme olacak biçimde açgözlü olarak boyayın ve $P$'yi renge göre sıralayın
3. $P$'nin $v$ köşelerini son renkten geriye doğru alın; $\lvert R \rvert$ ile $v$'nin renginin toplamı en iyi büyüklüğü aşmıyorsa bu dalı durdurun
4. değilse $R \cup \{v\}$ ve $v$'nin $P$ içindeki komşularıyla arayın, sonra $v$'yi $P$'den çıkarın
5. $P$ boş olduğunda $\lvert R \rvert$'yi en iyi büyüklükle karşılaştırın
:::

Bir klik her renk sınıfıyla en çok bir köşede kesişir, dolayısıyla renkler bir dalın ulaşabileceği klik büyüklüğünü sınırlar. `CliqueNumber` programı bu adımları bit kümeleriyle izler.

```go file=examples/D4/secondmoment/secondmoment.go region=clique-number
order, colors := colorSort(g, p)
for i := len(order) - 1; i >= 0; i-- {
    if size+colors[i] <= best {
        return
    }
    v := order[i]
    q := and(p, g.adj[v])
    if count(q) == 0 {
        best = max(best, size+1)
    } else {
        grow(size+1, q)
    }
    p[v/64] &^= 1 << (v % 64)
}
```

Test, programı 30 küçük rastgele çizgede bütün alt kümeler üzerindeki bir aramayla karşılaştırarak kontrol eder. Ayrıca klik sayısı 3 olan 13 ve 17 köşeli [[paley-graph|Paley çizgelerini]] (@def:srg-paley-graph) kontrol eder. @fig:smm-clique, $G(200, 1/2)$'nin 6 tohumlu bir Python programıyla çekilen 100 örneğinin klik sayılarını gösteriyor. Burada $k_0 = 11$, $f(11) = 10.76$ ve $f(12) = 0.083$'tür, dolayısıyla $n = 200$ iyidir ve 100 çizgeden 94'ünde $\omega = 11$'dir.

::: figure fig:smm-clique {fig=d4-smm-clique width=0.6}
Örneklenen 100 $G(200, 1/2)$ çizgesinin klik sayıları: 4 tanesinde $\omega = 10$, 94 tanesinde $\omega = 11$ ve 2 tanesinde $\omega = 12$'dir (tohum 6).
:::

::: check chk:smm-clique
1. $n = 100$ için $f(9) = 27.68$'den $f(10)$'u @eq:smm-clique-ratio ile hesaplayın.
2. @lem:smm-clique-variance lemmasının ispatında $\lvert S \cap T \rvert \le 1$ olan ikililer neden $\Delta$'nın dışında bırakılır?
3. @thm:smm-clique-two-point neden $\alpha(G(n, 1/2))$'nin iki değerini de verir?
:::
