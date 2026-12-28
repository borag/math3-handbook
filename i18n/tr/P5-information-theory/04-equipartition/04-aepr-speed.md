---
title: Hız
source: content/P5-information-theory/04-equipartition/04-aepr-speed.md
source_hash: "02397115"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Olasılığı $0.1$ olan para ve $n = 1000$ için, olasılığı $0.99$ olan en küçük kelime kümesi $531.5$ bit gerektirir ve $nH = 469.0$'dır. $62.5$ bitlik fark küçük değildir. @thm:aepr-source-coding yalnızca farkın en çok $300.7$ olduğunu söyler. Fark kesin olarak ne kadardır ve $n$'ye ve hataya nasıl bağlıdır?

Bunu merkezî limit teoremi cevaplar. $\log \frac1{p(X^n)}$ üssü, beklenen değeri $H$ ve varyansı $V$ olan $n$ bağımsız terimin toplamıdır. Bu yüzden beklenen değeri $nH$ ve standart sapması $\sqrt{nV}$ olan bir normal değişkene yakındır; standart sapma bu para için $30.1$'dir. Olasılığın $0.99$ kadarlık kısmını yakalamak için, beklenen değerin $2.33$ standart sapma üstüne, yani yaklaşık $70$ bit fazlasına kadar olan üsleri alırız. Bu, yaklaşık $469 + 70 = 539$ bit verir ve gerçeğe çok daha yakındır.

$\Phi$, standart normal dağılımın dağılım fonksiyonu olsun ve
$$ Q(t) = 1 - \Phi(t) = \int_t^\infty \frac1{\sqrt{2\pi}} e^{-u^2/2} \, du $$ {#eq:aepr-q}
standart normal bir değişkenin $t$'yi aşması olasılığı olsun. $Q$ fonksiyonu süreklidir, kesin azalır ve $(0, 1)$'deki her değeri tam olarak bir kez alır. Bu yüzden bir tersi vardır. $0 < \delta < 1$ için $Q^{-1}(\delta)$ sayısı, standart normal bir değişkenin $\delta$ olasılıkla aştığı noktadır. Örneğin $Q^{-1}(0.1) = 1.282$, $Q^{-1}(0.01) = 2.326$, $Q^{-1}(0.5) = 0$ ve $Q^{-1}(0.9) = -1.282$ olur.

::: theorem thm:aepr-second-order (Kaynak kodlama teoreminin ikinci mertebesi) {lean="none: not in Mathlib"}
$p$, $\mathcal{X}$ üzerinde $H = H(p)$ ve $V = V(p) > 0$ olan bir dağılım ve $0 < \delta < 1$ olsun. O zaman
$$ \lim_{n \to \infty} \frac{\log N_n(\delta) - nH}{\sqrt n} = \sqrt V \, Q^{-1}(\delta) . $$ {#eq:aepr-second-order}
Başka bir deyişle, $\frac{r_n}{\sqrt n} \to 0$ olmak üzere $\log N_n(\delta) = nH + \sqrt{nV} \, Q^{-1}(\delta) + r_n$ olur.
:::

::: proof
$L = \log \frac1{p(X^n)}$ ve $Z_n = \frac{L - nH}{\sqrt{nV}}$ olsun. $1$ olasılıkla $L$, aynı dağılımlı, beklenen değeri $H$ ve varyansı $V > 0$ olan $n$ bağımsız sınırlı terimin toplamıdır. Sınırlı bir değişkenin moment üreten fonksiyonu sonludur, bu yüzden merkezî limit teoremi (@thm:clt-mgf) uygulanabilir. Teorem $\mathbb{P}(Z_n \le t) \to \Phi(t)$ olduğunu ve bunun $t$'ye göre düzgün geçerli olduğunu söyler. $\Phi$ sürekli olduğundan $\mathbb{P}(Z_n < t) \to \Phi(t)$ de olur. Bir $\eta > 0$ sayısı sabitleyin ve $t_0 = Q^{-1}(\delta)$ yazın.

*Üst yarı.* $A$, $p(x^n) > 0$ ve $\log \frac1{p(x^n)} \le nH + \sqrt{nV} \, (t_0 + \eta)$ olan kelimelerin kümesi olsun. Olasılığı $\mathbb{P}(Z_n \le t_0 + \eta)$'dır ve $\Phi(t_0 + \eta) = 1 - Q(t_0 + \eta)$'ya yakınsar. Bu limit $1 - Q(t_0) = 1 - \delta$'dan büyüktür. Demek ki bütün büyük $n$'ler için $p^n(A) \ge 1 - \delta$ olur. $A$'nın her kelimesinin olasılığı en az $2^{-nH - \sqrt{nV}(t_0 + \eta)}$'dır. Buradan, büyük $n$ için
$$ \log N_n(\delta) \le \log \lvert A \rvert \le nH + \sqrt{nV} \, (t_0 + \eta) . $$ {#eq:aepr-upper-half}

*Alt yarı.* $B$, $p(x^n) > 0$ ve $\log \frac1{p(x^n)} \ge nH + \sqrt{nV} \, (t_0 - \eta)$ olan kelimelerin kümesi olsun. Olasılığı $1 - \mathbb{P}(Z_n < t_0 - \eta)$'dır ve $Q(t_0 - \eta) > \delta$'ya yakınsar. $\kappa = \frac12 (Q(t_0 - \eta) - \delta) > 0$ olsun. O zaman bütün büyük $n$'ler için $p^n(B) \ge \delta + \kappa$ olur. $p^n(A) \ge 1 - \delta$ olan herhangi bir $A$ kümesi için bu şunu verir:
$$ p^n(A \cap B) \ge p^n(A) + p^n(B) - 1 \ge \kappa . $$
$B$'nin her kelimesinin olasılığı en çok $2^{-nH - \sqrt{nV}(t_0 - \eta)}$'dır. Demek ki $A$'da en az $\kappa \, 2^{nH + \sqrt{nV}(t_0 - \eta)}$ kelime vardır ve büyük $n$ için
$$ \log N_n(\delta) \ge nH + \sqrt{nV} \, (t_0 - \eta) - \log \frac1\kappa . $$ {#eq:aepr-lower-half}

$nH$'yi çıkarın ve $\sqrt n$'ye bölün. $\kappa$ sayısı $n$'ye bağlı değildir. Demek ki büyük $n$ için @eq:aepr-second-order içindeki oran $\sqrt V (t_0 - 2\eta)$ ile $\sqrt V (t_0 + \eta)$ arasındadır. Bu, her $\eta > 0$ için geçerlidir ve limit buradan çıkar.
:::

Sıradaki tablo, olasılığı $0.1$ olan para için kesin sayıları iki yaklaşımla karşılaştırır. Kesin sayılar @sec:aepr-typical kısmındaki programdan gelir.

| $n$ | $nH$ | $\delta = 0.01$: kesin | $nH + \sqrt{nV} \, Q^{-1}$ | $\delta = 0.1$: kesin | $nH + \sqrt{nV} \, Q^{-1}$ |
| --- | --- | --- | --- | --- | --- |
| $100$ | $46.9$ | $62.9$ | $69.0$ | $54.7$ | $59.1$ |
| $500$ | $234.5$ | $277.0$ | $284.0$ | $256.1$ | $261.7$ |
| $1000$ | $469.0$ | $531.5$ | $539.0$ | $501.1$ | $507.5$ |
| $5000$ | $2345.0$ | $2493.0$ | $2501.4$ | $2423.5$ | $2431.2$ |

$\delta = 0.01$ için kalan hata $6.2$, $7.0$, $7.4$ ve $8.4$ bittir. Büyür, ama $\sqrt n$'den çok daha yavaş büyür. @fig:aepr-speed aynı sayıları harf başına gösteriyor. Birinci yaklaşım $H$'deki yatay doğrudur, ikincisi ise kesin eğriyi izler.

::: figure fig:aepr-speed {fig=p5-aepr-speed width=1.0}
Olasılığı $0.1$ olan para ve $50$'den $2000$'e kadar $n$ için harf başına bit sayısı, $\frac1n \log N_n(0.01)$. Noktalar: kesin değerler. Düz eğri: $H + \sqrt{V/n} \, Q^{-1}(0.01)$. Kesikli çizgi: $H = 0.469$ entropisi. Düşey eksen $0.4$'ten başlar.
:::

## Formül ne söyler

Düzeltmenin işareti hataya bağlıdır. $\delta < \frac12$ için $nH$ bitten fazlasına ihtiyacımız vardır. $\delta = \frac12$ için $\sqrt n$ mertebesindeki terim $0$'dır. $\delta > \frac12$ için $nH$ bitten azı yeter. Örneğin $N_{1000}(0.9)$, $2^{424.3}$'tür ve formül $430.5$ verir.

Formül bir bloğun uzunluğunu nasıl seçeceğimizi de söyler. Entropiden $\%5$ fazlasını ve $0.001$ hatayı kabul ettiğimizi varsayalım. Olasılığı $0.1$ olan para için $\sqrt{V/n} \, Q^{-1}(0.001) \le 0.05 \, H$ olması gerekir. $Q^{-1}(0.001) = 3.090$ ile bu şunu söyler:
$$ n \ge \Bigl( \frac{3.090 \cdot 0.951}{0.05 \cdot 0.469} \Bigr)^2 \approx 15{,}700 . $$ {#eq:aepr-blocklength}
Birkaç yüz harflik bloklar yetmez. $10^6$ atışlık bir dosyanın tamamı için düzeltme, $468\,996$ bitin yanında yalnızca $2939$ bittir, yani $\%0.6$'dır. $H$'nin uzun dosyalar için doğru sayı olmasının ve $V$'nin kısa mesajlar için önemli olmasının nedeni budur.

::: remark rem:aepr-zero-variance ($V = 0$ olduğunda)
Varyans ancak ve ancak $\log \frac1{p(x)}$, $p$'nin desteği üzerinde tek bir değer alıyorsa $0$'dır. Demek ki $V(p) = 0$ ancak ve ancak $p$, desteği üzerindeki düzgün dağılım ise geçerlidir. O zaman hiç yayılma yoktur. Desteğin $k$ harfi varsa mümkün olan $k^n$ kelimenin hepsinin olasılığı aynı $k^{-n}$'dir ve $N_n(\delta) = \lceil (1 - \delta) k^n \rceil$ olur. Bu durumda sabit bir $\delta$ için düzeltme sınırlı kalır. @exr:aepr-zero-variance bunu teoremle karşılaştırır.
:::

$V$ sayısı, dağılım desteği üzerinde neredeyse düzgünse küçüktür; bir harf olasılığın neredeyse tamamına sahipse de küçüktür. Madenî paralar için en büyük değerini $0.08$ ve $0.92$ olasılıklarının yakınında alır ve bu değer $0.914$'tür. $V$'si küçük olan bir kaynağı kısa bloklarla sıkıştırmak kolaydır.

::: check chk:aepr-speed
1. $(\frac12, \frac14, \frac18, \frac18)$ dağılımı için formül, $V = 0.6875$, $n = 1000$ ve $\delta = 0.01$ ile hangi düzeltmeyi verir?
2. İki kaynağın entropisi aynıdır, ama ikincisinin varentropisi daha büyüktür. $\delta = 0.01$ ve büyük $n$ için hangisinin daha çok bite ihtiyacı vardır? $\delta = 0.99$ için hangisinin?
3. İspat $V > 0$ olduğunu nerede kullanır?
:::
