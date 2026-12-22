---
title: Kırmızı-siyah ağaçlar ve B-ağaçları
source: content/D12-algorithms/04-data-structures/05-dst-red-black.md
source_hash: "b45526f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir AVL ağacı her düğümde bir yükseklik saklar. Bir kırmızı-siyah ağaç ise tek bir bit, yani bir renk saklar ve daha gevşek bir dengeye izin verir. Birçok program kütüphanesinin dengeli ağacı budur. Kuralları, düğümleri en çok üç anahtar tutan bir ağaç olarak okunduğunda anlam kazanır ve bu bakış açısı veri tabanlarının B-ağaçlarına götürür.

## Renkler

Bu kısımda bir ikili arama ağacının eksik çocukları yaprak sayılır. Bunlara nil yaprakları diyoruz ve bunlar anahtar tutmaz. Öbür düğümler iç düğümlerdir ve $n$ onları sayar.

::: definition def:dst-red-black (Kırmızı-siyah ağaç)
Her iç düğümü kırmızı ya da siyah olan, nil yaprakları siyah olan ve aşağıdaki koşulları sağlayan bir ikili arama ağacına **kırmızı-siyah ağaç** (red-black tree) denir:

1. kök siyahtır;
2. kırmızı bir düğümün kırmızı çocuğu yoktur;
3. her $x$ düğümü için, $x$'ten bir nil yaprağına inen bütün yollar aynı sayıda siyah düğüme uğrar.

$x$ sayılmadan ve nil yaprağı sayılarak bulunan bu sayıya [siyah yükseklik]{.idx} $\mathrm{bh}(x)$ denir.
:::

::: lean def:dst-red-black
:::

@fig:dst-red-black, 10 iç düğümlü bir kırmızı-siyah ağacı gösteriyor. Kökten bir nil yaprağına inen her yol, kök ve nil yaprağı sayılarak 3 siyah düğüme uğrar, yani $\mathrm{bh}(\text{kök}) = 2$. 2. kural kırmızı düğümlerin bazı yolları uzatmasına izin verir, ama 3. kurala göre en uzun yol en kısa yolun en çok iki katıdır.

::: theorem thm:dst-red-black-height (Kırmızı-siyah ağacın yüksekliği)
$n$ iç düğümlü bir kırmızı-siyah ağacın yüksekliği en çok $2 \log_2(n + 1)$'dir.
:::

::: proof
Her $x$ düğümünün altındaki alt ağaç, $x$'in yüksekliği üzerinden tümevarımla, en az $2^{\mathrm{bh}(x)} - 1$ iç düğüm içerir (@exr:dst-red-black-height). Yükseklik $H$ olsun. Kökten $H$ ayrıt boyunca bir iç düğüme inen ve oradan onun nil yapraklarından birine giden bir yol alalım. Kökün altında bu yol $H + 1$ düğüm içerir ve sonuncusu siyahtır. 2. kurala göre iki kırmızı düğüm yan yana olamaz, bu yüzden bu $H + 1$ düğümün en az yarısı siyahtır. Böylece $\mathrm{bh}(\text{kök}) \ge H/2$ ve $n \ge 2^{H/2} - 1$ olur. O zaman $H \le 2 \log_2(n + 1)$ bulunur.
:::

::: lean thm:dst-red-black-height
:::

Bir ekleme, 3. kuralı koruyan kırmızı bir düğüm ekler. Ebeveyni kırmızıysa 2. kural bozulur. Onarım, köke kadar yoldaki düğümleri yeniden renklendirir ve en çok iki döndürme yapar. Bir silme en çok üç döndürme yapar [@cormen2022, Bölüm 13]. @thm:dst-red-black-height gereğince ikisi de $O(\log n)$ adım tutar. Yani bir kırmızı-siyah ağaç, bir silmede her düzeyde döndürebilen AVL ağacına göre her güncellemede daha az bağlantı değiştirir. $2 \log_2(n + 1)$ yükseklik sınırı, @thm:dst-avl-height içindeki $1.45 \log_2(n + 2)$ sınırından daha zayıftır, bu yüzden aramalar biraz daha uzun sürebilir.

## 2-3-4 ağaçları olarak kırmızı-siyah ağaçlar

1\. ve 2. kurallara göre kırmızı bir düğümün ebeveyni siyahtır. Her kırmızı düğümü siyah ebeveyniyle birleştirin. Her siyah düğüm ve onun sıfır, bir ya da iki kırmızı çocuğu, 1, 2 ya da 3 anahtarlı ve 2, 3 ya da 4 çocuklu tek bir düğüm olur. 3. kurala göre kökten çıkan her yol aynı sayıda siyah düğüme uğradığı için bütün nil yaprakları aynı $\mathrm{bh}(\text{kök})$ derinliğindedir. Bu türden bir arama ağacına [2-3-4 ağacı]{.idx} denir. @fig:dst-red-black örneğin 2-3-4 ağacını gösteriyor. Bu bakış açısında kırmızı-siyah kurallar yalnızca şunu söyler: 2-3-4 ağacının bütün yaprakları aynı derinliktedir. Eklemedeki bir yeniden renklendirme adımı, 4 anahtarlı bir düğümün bölünmesine karşılık gelir.

::: figure fig:dst-red-black {fig=d12-dst-red-black width=0.95}
Solda bir kırmızı-siyah ağaç. Siyah düğümler koyu, kırmızı düğümler açık renklidir ve nil yaprakları çizilmemiştir. Sağda onun kodladığı 2-3-4 ağacı: her siyah düğüm kırmızı çocuklarıyla birleştirilmiştir. Kök 10 ve 20'yi tutar, üç yaprak ise 3 ve 6'yı, 13 ve 16'yı, 24, 27 ve 30'u tutar.
:::

## B-ağaçları

Diskteki veriler birkaç bin baytlık bloklar hâlinde okunur ve bir bloğun okunması işlemcinin birçok adımı kadar maliyetlidir. Bu yüzden diskteki bir arama ağacının az düzeyi olmalı ve her düğüm bir bloğu doldurmalıdır. Bayer ve McCreight bu amaçla 2-3-4 ağacını genelleştirdi [@bayer1972]. En küçük derece denen bir $t \ge 2$ sayısı seçin. Şu koşulları sağlayan arama ağacına **B-ağacı** (B-tree) denir:

- her düğüm artan sırada en az $t - 1$, en çok $2t - 1$ anahtar tutar, kök ise en az 1, en çok $2t - 1$ anahtar tutar;
- $j$ anahtarlı bir iç düğümün $j + 1$ çocuğu vardır ve $i$. çocuğun anahtarları, düğümün $(i-1)$. ve $i$. anahtarı arasında yer alır;
- bütün yapraklar aynı derinliktedir.

2-3-4 ağacı, $t = 2$ olan bir B-ağacıdır. Yüksekliği $h$ olan bir B-ağacı $n$ anahtar tutsun. Kökün en az 2 çocuğu vardır ve öbür her iç düğümün en az $t$ çocuğu vardır. Bu yüzden $d \ge 1$ derinliğinde en az $2t^{d-1}$ düğüm vardır ve her birinde en az $t - 1$ anahtar bulunur:
$$
n \ge 1 + (t - 1) \sum_{d=1}^{h} 2t^{d-1} = 2t^h - 1 , \quad \text{yani} \quad h \le \log_t \frac{n + 1}{2} .
$$
$t = 500$ ve $n = 10^9$ anahtar için bu, $h \le 3$ verir, yani bir arama en çok 4 blok okur. $2t - 1$ anahtarlı dolu bir düğümle karşılaşan bir ekleme, onu $t - 1$ anahtarlı iki düğüme böler ve ortadaki anahtarı ebeveyne taşır. Kökte yapılan bir bölme ağacı bir düzey yükseltir ve yüksekliğin artmasının tek yolu budur. Böylece bütün yapraklar aynı derinlikte kalır [@cormen2022, Bölüm 18].

::: check chk:dst-red-black
1. Üç iç düğümlü bir yol, kırmızı-siyah ağaç olacak biçimde renklendirilebilir mi?
2. Bir kırmızı-siyah ağacın kökünde siyah yükseklik 3'tür. Ağacın sahip olabileceği en az iç düğüm sayısı kaçtır?
3. $t = 3$ olan bir B-ağacının yüksekliği 2'dir. Ağacın tutabileceği en az ve en çok anahtar sayısı kaçtır?
:::
