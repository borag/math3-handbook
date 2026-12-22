---
title: "Klik sayısının alt kuyruğu"
source: content/D4-probabilistic-method/09-janson/04-jsn-clique.md
source_hash: "69a113f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3, $\omega(G(n, 1/2))$ klik sayısının iki değerini buldu. Oradaki, $\omega < k$ olayı üzerine sınır yalnızca $n$'nin bir kuvvetidir. Genişletilmiş biçimle, büyüklüğü $k_0$'ın biraz altında olan bir kliğin $e^{-n^{2 - o(1)}}$ mertebesinde bir olasılıkla bulunmadığını gösteririz.

## İki değeri hatırlayalım

Bölüm 3'teki gibi $f(k) = \binom{n}{k} 2^{-\binom{k}{2}}$, $G(n, 1/2)$ içindeki $k$ büyüklüğündeki kliklerin beklenen sayısı ve $k_0$, $f(k) \ge 1$ olan en büyük $k$ olsun. @thm:smm-clique-two-point gereğince klik sayısı, yüksek olasılıkla, bir $k \in \{k_0 - 1, k_0\}$ için $\{k, k + 1\}$'dedir. @prop:smm-clique-k0 gereğince $k_0 = 2 \log_2 n - O(\log_2 \log_2 n)$'dir. @fig:jsn-clique, örneklenen çizgelerin klik sayılarını gösteriyor.

::: figure fig:jsn-clique {fig=d4-jsn-clique width=1}
Örneklenen $G(n, 1/2)$ çizgelerinin klik sayıları (tohum 11); $k_0$'daki sütun mavidir. (a) $n = 50$, $1000$ çizge: $2$, $526$, $443$ ve $29$ çizgede $\omega = 6, 7, 8, 9$'dur ve $k_0 = 8$'dir. (b) $n = 100$, $400$ çizge: $4$, $310$ ve $86$ çizgede $\omega = 8, 9, 10$'dur ve $k_0 = 9$'dur. (c) $n = 200$, $100$ çizge: $2$, $94$ ve $4$ çizgede $\omega = 10, 11, 12$'dir ve $k_0 = 11$'dir.
:::

@lem:smm-clique-variance lemmasının ispatı $\mathbb{P}(\omega < k)$'yi $2/f(k) + 4k^4/n$ ile sınırlar. $4k^4/n$ terimi iki ortak köşesi olan klik çiftlerinden gelir ve $k_0$'ın altında küçülmez. Janson eşitsizliği bu çiftlerin bedelini üs içinde öder.

## Kuyruk sınırı

::: theorem thm:jsn-clique-tail (Klik sayısının alt kuyruğu) {lean="none: rests on thm:jsn-extended"}
Bütün büyük $n$'ler için
$$ \mathbb{P}\big( \omega(G(n, 1/2)) < k_0 - 3 \big) \le \exp\Big( -\frac{n^2}{6 (2 \log_2 n + 1)^8} \Big) . $$ {#eq:jsn-clique-tail}
:::

::: proof
$k = k_0 - 3$ olsun. $\Omega$ köşe ikililerinin kümesi, $R$ ayrıtların kümesi olsun ve köşelerden oluşan her $S$ $k$-kümesi için $B_S$, $S$'nin içindeki ikililerin kümesi olsun. O zaman $A_S$, $S$'nin klik olması olayıdır ve $\omega < k$, hiçbir $A_S$'nin gerçekleşmemesi olayıdır. $B_S$ ve $B_T$ kümelerinin kesişimi, $\lvert S \cap T \rvert \ge 2$ olduğunda boş değildir. Dolayısıyla $\mu = f(k)$'dir ve $\Delta$, @lem:smm-clique-variance lemmasının ispatındaki toplamdır:
$$ \frac{\Delta}{\mu^2} = \sum_{i=2}^{k-1} h(i) , \qquad h(i) = \frac{\binom{k}{i} \binom{n - k}{k - i}}{\binom{n}{k}} \, 2^{\binom{i}{2}} . $$
@prop:smm-clique-k0 gereğince büyük $n$ için $\frac32 \log_2 n \le k < 2 \log_2 n + 1$ ve $2^{k} > n^2 / (32 \log_2^2 n)$'dir. $n$'yi, ayrıca $k \ge \log_2 n \ge 8$ olacak ve @lem:smm-clique-variance lemmasının ispatındaki koşullar sağlanacak kadar büyük alın.

Önce $\mu$'yü alttan sınırlarız. $k \le j < k_0$ olsun. O zaman $j + 1 \ge \log_2 n$ ve $2^j \ge 2^k$'dir, dolayısıyla @eq:smm-clique-ratio şunu verir:
$$ \frac{f(j)}{f(j + 1)} = \frac{(j + 1) \, 2^j}{n - j} > \frac{\log_2 n}{n} \cdot \frac{n^2}{32 \log_2^2 n} = \frac{n}{32 \log_2 n} . $$
$f(k_0) \ge 1$ ve böyle üç adımla $\mu = f(k) > n^3 / (32\,768 \log_2^3 n)$ olur.

Sonra $\Delta / \mu^2$'yi sınırlarız. @lem:smm-clique-variance lemmasının ispatı, $2 \le i \le k/2$ için şunu gösterir:
$$ h(i) \le \frac{1}{i!} \Big( \frac{k^2 \, 2^{(i-1)/2}}{n - k} \Big)^i \le \frac{b^i}{i!} , \qquad b = 2 k^2 n^{-1/2} \le \frac12 . $$
$n - k \ge n/2$ ile birinci sınır $h(2) \le 4k^4/n^2$ ve $h(3) \le (64/6) \, k^6/n^3$ verir. İkincisi $\sum_{i \ge 4} b^i / i! \le b^4 e^b / 24 \le b^4/12 = 4k^8 / (3n^2)$ verir. $k^4 \ge 12$ ve $k^2 n \ge 32$ olduğundan küçük örtüşmeler en çok $2k^8/n^2$ ekler. Aynı ispat, büyük örtüşmeleri, yani $k/2 < i \le k - 1$ olanları, $1/f(k)$ ile sınırlar. $k \ge \log_2 n \ge 8$'den $k^8 \ge 2^{15} \log_2^3 n$ elde ederiz, dolayısıyla $1/f(k) < 32\,768 \log_2^3 n / n^3 \le k^8/n^2$ olur. Buradan $\Delta/\mu^2 \le 3k^8/n^2$ çıkar.

Şimdi @eq:jsn-combined, $\mathbb{P}(\omega < k) \le \exp\big( -\frac12 \min(\mu, \mu^2/\Delta) \big)$ verir. Burada $\mu^2/\Delta \ge n^2/(3k^8)$ ve ayrıca $\mu > n^3/(2^{15} \log_2^3 n) \ge n^2/(3k^8)$'dir. Dolayısıyla olasılık en çok $e^{-n^2/(6k^8)}$'dir ve $k < 2 \log_2 n + 1$, @eq:jsn-clique-tail eşitsizliğini verir.
:::

İspat, büyük örtüşmeler için Bölüm 3'ün sınırını korur. Küçük örtüşmelerin ise daha ince bir sayımını gerektirir, çünkü $\Delta / \mu^2$ üsse girer. $k = k_0 - 3$ için $\mu$ beklenen değeri $n^3 / (32 \log_2 n)^3$'ten büyüktür ve iki ortak köşesi olan çiftler, $\mu^2 k^4 / n^2$ mertebesinde bir $\Delta$ verir. Demek ki $\mu^2 / \Delta$, $n^2 / k^4$ mertebesindedir ve ispat, $i \ge 4$ için kullandığı sınırda bir $k^4$ çarpanı daha kaybeder.

@fig:jsn-tail, $k_0 = 11$ olan $n = 200$ için sınırları karşılaştırıyor. $k \le 10$ için $\Delta \ge \mu$'dür, dolayısıyla orada Janson eğrisini genişletilmiş biçim verir. $k = 8 = k_0 - 3$'te $\mathbb{P}(\omega < 8) \le 10^{-2.46}$ verir, ikinci moment ise yalnızca $10^{-1.05}$ verir.

::: figure fig:jsn-tail {fig=d4-jsn-tail width=1}
$k = 5, \dots, 12$ için $\log_{10} \mathbb{P}(\omega(G(200, 1/2)) < k)$ üzerine sınırlar. Janson sınırı (mavi) $k = 12$'deki $-0.009$'dan $k = 5$'teki $-21.25$'e iner ve $k = 8 = k_0 - 3$ kesikli çizgisinde $-2.46$'dır. İkinci momentin $1/\mu + \Delta/\mu^2$ sınırı (turuncu) yalnızca $-1.99$'a iner ve $1/\mu + \Delta/\mu^2 \ge 1$ olan $k \ge 11$ için $0$'dır. İçi boş noktalar Harris'in alt sınırıdır: $k = 11$'de $-4.67$, $k = 12$'de $-0.036$; $k \le 10$ için $-22$'nin altındadır.
:::

## Bağımsızlık sayısı

$G(n, 1/2)$'nin tümleyeni yine $G(n, 1/2)$'dir ve tümleyen alma, bir çizgenin bağımsız kümelerini tümleyeninin kliklerine götürür. Dolayısıyla $\alpha(G(n, 1/2))$ bağımsızlık sayısının dağılımı $\omega(G(n, 1/2))$'ninkiyle aynıdır.

::: corollary cor:jsn-independence-number (G(n, 1/2)'nin bağımsızlık sayısı) {lean="none: rests on thm:jsn-clique-tail"}
Bütün büyük $n$'ler için
$$ \mathbb{P}\big( k_0 - 3 \le \alpha(G(n, 1/2)) \le k_0 + 1 \big) \ge 1 - n^{-1/2} - \exp\Big( -\frac{n^2}{6 (2 \log_2 n + 1)^8} \Big) . $$
Özel olarak, yüksek olasılıkla $\alpha(G(n, 1/2)) < 2 \log_2 n + 2$'dir.
:::

::: proof
Birinci moment gereğince $\mathbb{P}(\alpha \ge k_0 + 2) \le f(k_0 + 2)$'dir. @prop:smm-clique-k0 önermesinin 1. maddesi $k_0 + 1 \ge \frac32 \log_2 n$'de uygulanır, dolayısıyla $f(k_0 + 2) \le n^{-1/2} f(k_0 + 1) < n^{-1/2}$ olur. Alt taraf, tümleyen için @thm:jsn-clique-tail teoremidir. Son iddia $k_0 < 2 \log_2 n + 1$'den çıkar.
:::

Üst tarafın yalnızca polinom mertebesinde bir sınırı vardır. $k_0$'dan büyük bir klik için seyrek bulunan bir küme yeter ve birinci moment onun için keskindir. Bir kliğin bulunmaması için ise yaklaşık $n^3$ kümenin hepsinin başarısız olması gerekir ve Janson eşitsizliği bunun çok daha az olası olduğunu gösterir.

::: check chk:jsn-clique
1. $n = 200$ için @fig:jsn-tail programı, $k = 8$'de $\Delta \ge \mu$ olduğunu bulur. Orada sınırın hangi biçimini kullanır?
2. $G(n, 1/2)$'nin tümleyeninin dağılımının $G(n, 1/2)$'nin dağılımı olduğunu gösterin.
3. @thm:jsn-clique-tail teoreminin ispatında $k = k_0 - 3$ neden $k = k_0$'dan daha büyük bir $\mu$ verir?
:::
