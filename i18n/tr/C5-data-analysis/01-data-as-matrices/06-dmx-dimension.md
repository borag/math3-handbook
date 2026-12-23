---
title: "Boyut laneti"
source: content/C5-data-analysis/01-data-as-matrices/06-dmx-dimension.md
source_hash: "3274ce01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Penguenler $\mathbb{R}^4$ içinde, bir rakam görüntüsü $\mathbb{R}^{64}$ içinde, bir gen ifadesi profili ise $\mathbb{R}^{20000}$ içinde yaşar. Düzlemdeki resimler uzaklıklar hakkındaki düşüncemize yol gösterir, ama yüksek boyutlarda bu resimlerin birkaçı yanlıştır. R. Bellman bu soruna **boyut laneti** (curse of dimensionality) adını verdi [@bellman1961]. Kastettiği şuydu: her eksen boyunca 10 noktası olan bir ızgaranın $10^d$ noktası vardır, bu yüzden bir uzayı veriyle doldurmak, sayısı $d$ ile üstel olarak büyüyen nesneler ister. Bu kısım lanetin iki yüzünü daha gösterir.

## Bir küpün çoğu köşelerindedir

$V_d$, $\mathbb{R}^d$'deki birim yuvarın hacmi olsun. Yuvar, hacmi $2^d$ olan $[-1, 1]^d$ küpünün içine sığar.

::: proposition prop:dmx-ball-volume (Küpün içindeki yuvar)
$\mathbb{R}^d$'deki birim yuvarın hacmi şudur:
$$ V_d = \frac{\pi^{d/2}}{\Gamma(d/2 + 1)} , $$
burada $\Gamma$ [[gamma-function|gama fonksiyonu]]dur. $[-1, 1]^d$ küpünün yuvarın içinde kalan $V_d / 2^d$ kesri, $d \to \infty$ iken azalarak 0'a yakınsar ve $V_d \to 0$ da doğrudur.
:::

::: lean prop:dmx-ball-volume
:::

@exr:dmx-ball-volume formülü $d$ üzerinden tümevarımla, limitleri de Stirling formülüyle ispatlar. Kesirler düzlemde 0.785, uzayda 0.524, $d = 5$ için 0.164, $d = 10$ için 0.0025 ve $d = 20$ için $2.5 \times 10^{-8}$'dir. $\mathbb{R}^{20}$'deki küpten düzgün dağılımla çekilen bir nokta neredeyse hiçbir zaman yuvarın içine düşmez. Sınırın yakınında ve bir köşeye doğru bulunur; bir köşenin merkeze uzaklığı $\sqrt{d}$, yüzlerin uzaklığı ise 1'dir.

## Uzaklıklar yoğunlaşır

İkinci yüz, rastgele noktalar arasındaki uzaklıklarla ilgilidir. Yüksek boyutlarda bunların hepsi neredeyse eşittir.

::: theorem thm:dmx-distance-concentration (Uzaklıkların yoğunlaşması) {lean="none: Mathlib has the laws of large numbers for one sequence, but not the limit in the dimension of the ratio of the largest and the smallest of n distances, with new coordinates for each d"}
$\xi$, varyansı $\sigma^2 > 0$ olan ve $\operatorname{E} \xi^4 < \infty$ koşulunu sağlayan bir rastgele değişken olsun. Her $d$ için $q$ ve $x_1, \ldots, x_n$, $\mathbb{R}^d$ içinde bağımsız rastgele vektörler olsun ve bunların $(n + 1)d$ koordinatı $\xi$'nin bağımsız kopyaları olsun. $D_{\max}$ ve $D_{\min}$, $\lVert x_i - q \rVert_2$ uzaklıklarının en büyüğü ve en küçüğü olsun. O zaman sabit $n$ ve her $\varepsilon > 0$ için
$$ \lim_{d \to \infty} P\Big( \frac{D_{\max}}{D_{\min}} > 1 + \varepsilon \Big) = 0 . $$
:::

::: proof
Plan: her uzaklığın karesinin $d$'ye bölümü $d$ bağımsız terimin ortalamasıdır, bu yüzden Chebyshev eşitsizliği gereğince beklenen değerine yakındır; bir birleşim sınırı da $n$ uzaklığın hepsini birden ele alır.

$i$'yi sabitleyin ve $y_k = (x_{ik} - q_k)^2$ ile $\lVert x_i - q \rVert_2^2 = \sum_{k = 1}^{d} y_k$ yazın. $y_k$'ler bağımsızdır ve dağılımları, $\xi$'nin bağımsız bir $\xi'$ kopyası için $(\xi - \xi')^2$'nin dağılımıdır. Beklenen değerleri $\operatorname{E}(\xi - \xi')^2 = 2\sigma^2$'dir. $(a - b)^4 \le 8(a^4 + b^4)$ olduğundan, $\tau^2$ varyansları en çok $\operatorname{E}(\xi - \xi')^4 \le 16 \operatorname{E} \xi^4 < \infty$'dur. $\frac1d \sum_k y_k$ ortalamasının beklenen değeri $2\sigma^2$, varyansı $\tau^2/d$'dir. $\delta > 0$ olsun. Chebyshev eşitsizliği (@thm:chebyshev-inequality) gereğince
$$ P\Big( \Big\lvert \frac{\lVert x_i - q \rVert_2^2}{d} - 2\sigma^2 \Big\rvert \ge \delta \Big) \le \frac{\tau^2}{d \delta^2} . $$
Bunun $n$ noktanın en az biri için gerçekleşme olasılığı en çok $n \tau^2/(d \delta^2)$'dir. $\delta < 2\sigma^2$ iken, bu olayın dışında bütün uzaklıkların kareleri $d(2\sigma^2 - \delta)$ ile $d(2\sigma^2 + \delta)$ arasındadır, dolayısıyla
$$ \frac{D_{\max}}{D_{\min}} \le \sqrt{\frac{2\sigma^2 + \delta}{2\sigma^2 - \delta}} . $$
$\varepsilon$ verildiğinde, $\delta$'yı sağ taraf en çok $1 + \varepsilon$ olacak kadar küçük seçin. O zaman $P(D_{\max}/D_{\min} > 1 + \varepsilon) \le n \tau^2/(d \delta^2)$ olur ve bu, $d \to \infty$ iken 0'a yakınsar.
:::

İspat limitten fazlasını verir. $[0, 1]$ üzerinde düzgün dağılımlı koordinatlar için $2\sigma^2 = \frac16$ ve $\tau^2 = \frac{7}{180}$'dir, dolayısıyla uzaklık karelerinin $d$'ye bölümlerinin bağıl yayılımı $\sqrt{7/180}/(1/6)/\sqrt{d} \approx 1.18/\sqrt{d}$'dir. Oran 1'e $1/\sqrt{d}$ hızıyla yaklaşır. Sınır, $n/d \to 0$ olduğu sürece $n$'nin büyümesine de izin verir ve @exr:dmx-distance-concentration bunu iyileştirir. @fig:dmx-concentration bir simülasyon gösterir.

::: figure fig:dmx-concentration {fig=c5-dmx-concentration width=0.85}
Rastgele bir noktanın, bütün koordinatlar $[0, 1]$ üzerinde düzgün dağılımlı olmak üzere, başka 100 rastgele noktaya olan uzaklıklarının en büyüğünün en küçüğüne oranı, $d$ boyutuna göre. Eğri 50 denemenin ortancasıdır ve şerit 10. yüzdelikten 90. yüzdeliğe uzanır. İki eksen de logaritmiktir.
:::

Ortanca oran $d = 2$ için 16.5, $d = 10$ için 2.56, $d = 100$ için 1.34 ve $d = 1000$ için 1.09'dur.

## Bunun en yakın komşular için anlamı

Bir en yakın komşu yöntemi, yeni bir nesnenin etiketini ona en yakın nesnelerden öngörür. Bütün uzaklıklar neredeyse eşitse, en yakın nesneler yenisine ötekilerden pek de daha benzer değildir ve yöntem yalnızca tahmin yürütür. Teorem, dağılımları aynı olan bağımsız koordinatlar varsayar ve gerçek veri bunu sağlamaz. Bir rakam görüntüsünün pikselleri birbirine güçlü biçimde bağımlıdır ve görüntüler, boyutu 64'ten çok daha düşük bir kümenin yakınındadır.

Rakamlar bu farkı gösterir. 1797 görüntünün her biri için, öteki 1796 görüntüye olan uzaklıkların en büyüğünün en küçüğüne oranını alın. Bu oranın ortancası 4.12'dir ve görüntülerin $\%80$'inde oran 3.03 ile 5.57 arasındadır. 64 bağımsız ve düzgün dağılımlı koordinatı olan 1797 nokta için ortanca yaklaşık 1.61'dir. Demek ki rakamlar çok daha düşük boyutlu veri gibi davranır ve en yakın komşular onlarda iyi çalışır. Bölüm 5 bunu kullanır; cildin Kesim IV'ü ise boyutu yüksek, yapısı düşük boyutlu olan veriye geri döner.

::: check chk:dmx-dimension
1. $[-1, 1]^2$ karesinin ne kadarlık kesri birim diskin içindedir?
2. İspatta $(\xi - \xi')^2$'nin beklenen değeri neden $2\sigma^2$'ye eşittir?
3. $\mathbb{R}^{100}$'deki bir noktanın koordinatları tek bir rastgele sayının 100 kopyasıdır. Teorem uygulanabilir mi?
:::
