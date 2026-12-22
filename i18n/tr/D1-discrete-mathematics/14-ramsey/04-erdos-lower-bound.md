---
title: Sayarak bir alt sınır
source: content/D1-discrete-mathematics/14-ramsey/04-erdos-lower-bound.md
source_hash: "4e0bc333"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 2, $R(k, k) < 4^{k-1}$ üst sınırını verdi. Bir alt sınır için büyük bir tam çizgenin, kırmızı $K_k$ ve mavi $K_k$ içermeyen bir boyamasına ihtiyaç vardır. Böyle bir boyamayı elle kurmak bir yoldur.

::: example ex:ram-blocks (Bloklarla bir boyama)
$k \ge 2$ olsun ve $n = (k - 1)^2$ alın. $K_n$ çizgesinin köşelerini her biri $k - 1$ köşeli $k - 1$ bloğa ayırın. Uçları aynı blokta olan ayrıtı kırmızıya, diğer ayrıtları maviye boyayın. Kırmızı bir $K_k$ tek bir bloğun içinde kalırdı, oysa bir blokta yalnızca $k - 1$ köşe vardır. Mavi bir $K_k$'nın $k$ köşesi farklı bloklarda olurdu, oysa yalnızca $k - 1$ blok vardır. Demek ki $R(k, k) > (k - 1)^2$.
:::

Bu sınır $k^2$ gibi büyür, üst sınır ise $4^k$ gibi büyür. Onlarca yıl boyunca kimse çok daha iyi boyamalar kuramadı. 1947'de P. Erdős, bunların hiçbirini kurmayan bir argümanla üstel büyüklükte iyi boyamaların var olduğunu ispatladı [@erdos1947].

## Çoğu boyama iyidir

::: theorem thm:erdos-lower-bound (Erdős alt sınırı)
Her $k \ge 3$ için $R(k, k) > 2^{k/2}$.
:::

::: proof
$n = \lfloor 2^{k/2} \rfloor$ olsun. Köşeleri $1, \dots, n$ olan $K_n$ çizgesinin ayrıtlarının kırmızı ve mavi ile boyamalarını sayarız. $\binom{n}{2}$ ayrıt vardır, bu yüzden çarpma ilkesine (@thm:product-rule) göre $2^{\binom{n}{2}}$ boyama vardır. Kırmızı bir $K_k$ ya da mavi bir $K_k$ içeren boyamaya kötü deyin.

$k$ köşeli bir $S$ kümesi seçin. $S$'nin tek renkli olduğu boyamalarda $S$ içindeki $\binom{k}{2}$ ayrıt kırmızı ya da mavi ortak bir renk alır, diğer ayrıtlar ise herhangi bir rengi alır. Bu yüzden bunların sayısı $2 \cdot 2^{\binom{n}{2} - \binom{k}{2}}$'dir. Her kötü boyama, $\binom{n}{k}$ tane $S$ kümesinden en az birini tek renkli yapar. Dolayısıyla kötü boyamaların sayısı en çok şudur:
$$ \binom{n}{k} \cdot 2 \cdot 2^{\binom{n}{2} - \binom{k}{2}} = 2^{\binom{n}{2}} \cdot \binom{n}{k} \, 2^{1 - \binom{k}{2}} . $$
$\binom{n}{k} 2^{1 - \binom{k}{2}}$ çarpanının 1'den küçük olduğunu gösteririz. $\binom{n}{k} \le n^k / k!$ ve $n \le 2^{k/2}$ olduğundan
$$ \binom{n}{k} \, 2^{1 - \binom{k}{2}} \le \frac{2^{k^2/2}}{k!} \cdot 2^{1 - k^2/2 + k/2} = \frac{2^{1 + k/2}}{k!} . $$ {#eq:ram-erdos-factor}
$k = 3$ için sağ taraf $2^{2.5}/6 < 5.7/6 < 1$ olur. $k$ 1 artınca pay $\sqrt{2}$ katına, payda $k + 1 \ge 4$ katına çıkar. Bu yüzden sağ taraf her $k \ge 3$ için 1'den küçüktür.

Demek ki kötü boyamaların sayısı $2^{\binom{n}{2}}$'den azdır ve $K_n$'nin iyi bir boyaması vardır. O zaman $R(k, k) > n$ olur. $R(k, k)$ bir tam sayı ve $n = \lfloor 2^{k/2} \rfloor$ olduğundan bu, $R(k, k) \ge n + 1 > 2^{k/2}$ verir.
:::

::: lean thm:erdos-lower-bound
:::

@eq:ram-four-k ile birlikte,
$$ \sqrt{2}^{\,k} < R(k, k) < 4^{k} \quad \text{şu değerler için: } k \ge 3 . $$ {#eq:ram-diagonal}
İki sınır da $k$'ye göre üsteldir, ama tabanları farklıdır. $k = 10$ için $32 < R(10, 10) < 4^9 = 262\,144$ elde ederiz. Bu aralığı kapatmak, kombinatoriğin başlıca açık problemlerinden biridir. 2023'te M. Campos, S. Griffiths, R. Morris ve J. Sahasrabudhe, üst sınırın 4 tabanını, küçük sabit bir $\varepsilon > 0$ için $4 - \varepsilon$'a indirdi [@campos2026]. Alt sınırın $\sqrt{2}$ tabanını 1947'den beri kimse yükseltemedi.

## Olasılıksal bakış

İspat, varlıktan fazlasını gösterir. $k = 20$ ve $n = 1024$ için @eq:ram-erdos-factor çarpanı en çok $2^{11}/20! < 10^{-15}$ olur. Yani $10^{15}$ boyamadan birinden azı kötüdür: $K_{1024}$'ün hemen her boyamasında tek renkli $K_{20}$ yoktur. Yine de böyle bir boyamayı yazmayı kimse bilmiyor. Bugün bilinen her açık inşa çok daha zayıftır.

::: remark rem:ram-random (Olasılık olarak sayma)
Her ayrıtın rengini bağımsız olarak hilesiz bir parayla seçin. O zaman her boyamanın olasılığı $2^{-\binom{n}{2}}$ olur ve ispat, rastgele bir boyamanın kötü olma olasılığının 1'den az olduğunu söyler. Bu, Bölüm 15'in geliştirdiği olasılıksal yöntemin başlangıcıdır: @prop:dp-random-graph aynı ispatı beklenen değer diliyle verir.
:::

İspat üstel bir sınır verir, çünkü iyi bir boyamanın nasıl göründüğünü hiç sormaz. İki sayıyı karşılaştırır. İyi boyamalar kötülerden çoktur, bu yüzden iyi bir boyama vardır.

::: pitfall pit:ram-not-a-construction (Varlık ispatı bir algoritma değildir)
Sayma ispatı, iyi bir boyamayı nasıl bulacağınızı söylemez. Rastgele bir boyama seçebilirsiniz ve bu yüksek olasılıkla iyidir. Ama iyi olduğunu kontrol etmek için $k$ köşeli $\binom{n}{k}$ kümenin hepsini test etmeniz gerekir. $n = 1024$ ve $k = 20$ için bu sayının 40'tan fazla basamağı vardır.
:::

::: check chk:ram-erdos
1. $k = 4, 10, 20$ için @ex:ram-blocks sınırını ve @thm:erdos-lower-bound sınırını hesaplayın. Hangi $k$'den itibaren sayma sınırı daha büyüktür?
2. $k = 4$, $n = 4$ ile yapılan ispatta: $K_4$'ün kaç boyaması vardır ve bunların kaçı dört köşenin hepsinin kümesini tek renkli yapar?
3. İspat neden $n \le 2^{k}$ değil de $n \le 2^{k/2}$ ister?
:::
