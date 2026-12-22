---
title: Olasılıksal yöntem
source: content/D1-discrete-mathematics/15-probability/07-probabilistic-method.md
source_hash: "08941700"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Olasılık, bir nesnenin var olduğunu onu kurmadan ispatlayabilir. Rastgele bir nesne seçin. Bu nesne istediğiniz özelliğe pozitif bir olasılıkla sahipse, o özelliğe sahip bir nesne vardır. Bu, P. Erdős'ün kombinatoriğin merkezî bir aracı hâline getirdiği **olasılıksal yöntem**dir (probabilistic method). Yöntemin en basit biçimi yalnızca beklenen değerin doğrusallığını gerektirir.

## İki ilke

::: proposition prop:dp-first-moment (Yöntemin iki ilkesi)
$X$ sonlu bir uzay üzerinde bir rastgele değişken olsun.

1. $X(\omega) \ge \mathbb{E}[X]$ olan bir $\omega$ sonucu vardır, $X(\omega) \le \mathbb{E}[X]$ olan bir sonuç da vardır.
2. $X$, $\{0, 1, 2, \dots\}$ içinde değerler alıyorsa ve $\mathbb{E}[X] < 1$ ise $\mathbb{P}(X = 0) > 0$'dır; yani $X(\omega) = 0$ olan bir sonuç vardır.
:::

::: proof
Madde 1: her sonuç için $X(\omega) < \mathbb{E}[X]$ olsaydı $\mathbb{E}[X] = \sum_\omega p(\omega) X(\omega) < \sum_\omega p(\omega) \, \mathbb{E}[X] = \mathbb{E}[X]$ olurdu; bu imkânsızdır. Öbür yarısı, eşitsizlikler ters çevrilerek aynı biçimde gösterilir. Madde 2: $a = 1$ ile @prop:dp-markov gereğince $\mathbb{P}(X \ge 1) \le \mathbb{E}[X] < 1$'dir ve $X \ne 0$ olan her yerde $X \ge 1$'dir.
:::

::: lean prop:dp-first-moment
:::

Madde 1, bir rastgele değişkenin her zaman ortalamasının altında kalamayacağını söyler. Madde 2, kötü olayların beklenen sayısı 1'den küçükse pozitif bir olasılıkla hiçbirinin gerçekleşmediğini söyler.

## Büyük bir kesim

::: definition def:dp-cut (Kesim)
$G$, köşe kümesi $V$ olan bir çizge olsun. Bir $S \subseteq V$ alt kümesi için, bir ucu $S$ içinde, öteki ucu $V \setminus S$ içinde olan ayrıtların kümesine $(S, V \setminus S)$ **kesim**i (cut) denir. Kesimin büyüklüğü bu ayrıtların sayısıdır.
:::

::: lean def:dp-cut
:::

Bir çizgenin ne kadar büyük bir kesimi olmak zorundadır? İki parçalı bir çizgenin bütün ayrıtlarını içeren bir kesimi vardır. $K_3$ tam çizgesinin 3 ayrıtından 2'sinden fazlasını içeren bir kesimi yoktur. Rastgele bir $S$ kümesi genel bir sınır verir.

::: proposition prop:large-cut (Her çizgenin büyük bir kesimi vardır)
$m$ ayrıtlı her çizgenin en az $m/2$ ayrıtlı bir kesimi vardır.
:::

::: proof
Her köşeyi bağımsız olarak $1/2$ olasılıkla $S$'ye koyun: uzay, bütün $S \subseteq V$ alt kümeleri üzerindeki düzgün uzaydır. $X$, $(S, V \setminus S)$ kesiminin büyüklüğü olsun. Bir $uv$ ayrıtı için $A_{uv}$, $u$ ve $v$'nin farklı taraflarda olması olayı olsun. $u$ ve $v$'nin taraflarının eş olasılıklı dört seçeneğinden ikisi onları ayırır; dolayısıyla $\mathbb{P}(A_{uv}) = 1/2$'dir. $X$ gerçekleşen $A_{uv}$ olaylarını sayar; bu yüzden @eq:dp-count-mean gereğince $\mathbb{E}[X] = m/2$'dir. @prop:dp-first-moment önermesinin 1. maddesi gereğince $X \ge m/2$ olan bir $S$ kümesi vardır.
:::

::: lean prop:large-cut
:::

@fig:large-cut içindeki resim Petersen çizgesinin rastgele bir kesimini gösteriyor. İspat $S$'yi bulmak için bir kural vermez, ama beklenen değer bunda da yardımcı olur. `examples/D1/simulate` içindeki `RandomCut` birkaç kez çalıştırılırsa ayrıtların yarısı tipik bir sonuçtur ve birkaç deneme en az bu büyüklükte bir kesim bulur. @exr:dp-cut-greedy alıştırması, hiç rastgelelik kullanmadan böyle bir kesim bulan bir yöntem verir.

::: figure fig:large-cut {fig=d1-large-cut width=0.95}
15 ayrıtı olan Petersen çizgesinin rastgele bir kesimi. (a) Hilesiz bir para her köşeyi açık ya da koyu tarafa koydu; 9 kalın ayrıt iki tarafı birleştirir. (b) Tarafların bütün $2^{10}$ seçimi üzerinden kesim büyüklüğünün dağılımı. Ortalaması kesikli çizgiyle işaretlenen $15/2$'dir; dolayısıyla en az 8 ayrıtlı bir kesim vardır. En büyük kesimin 12 ayrıtı vardır.
:::

## Büyük kliği ve büyük bağımsız kümesi olmayan çizgeler

Bir çizgede $k$ büyüklüğünde bir klik, ikişer ikişer komşu $k$ köşeden oluşan bir kümedir. $k$ büyüklüğünde bir bağımsız küme, aralarında hiç ayrıt olmayan $k$ köşeden oluşan bir kümedir. Bölüm 14'teki Ramsey teoremi, yeterince köşesi olan her çizgede bu ikisinden birinin bulunduğunu söyler. Kaç köşe yeterlidir? Erdős 1947'de cevabın $k$ ile üstel olarak büyüdüğünü gösterdi. Onun argümanı olasılıksal yöntemin ilk uygulamasıdır.

::: proposition prop:dp-random-graph (İkisi de olmayan bir çizge)
$k \ge 3$ ve $n \le 2^{k/2}$ olsun. O zaman $n$ köşeli, $k$ büyüklüğünde ne kliği ne de bağımsız kümesi olan bir çizge vardır.
:::

::: proof
$1, \dots, n$ köşelerini alın ve $\binom{n}{2}$ ikilinin her birini bağımsız olarak $1/2$ olasılıkla ayrıt yapın. Böylece bu köşeler üzerindeki $2^{\binom{n}{2}}$ çizgenin her birinin ağırlığı aynıdır. $k$ köşeli bir $K$ kümesi için $A_K$, $K$'nin bir klik ya da bir bağımsız küme olması olayı olsun. $K$ içindeki $\binom{k}{2}$ ikilinin ya hepsi ayrıt olmalı ya da hiçbiri ayrıt olmamalıdır; dolayısıyla $\mathbb{P}(A_K) = 2 \cdot 2^{-\binom{k}{2}}$'dir.

$X$ gerçekleşen $A_K$ olaylarını saysın. @eq:dp-count-mean gereğince şu bulunur:
$$ \mathbb{E}[X] = \binom{n}{k} 2^{1 - \binom{k}{2}} < \frac{n^k}{k!} \cdot 2^{1 - k(k-1)/2} \le \frac{2^{k^2/2}}{k!} \cdot 2^{1 - k^2/2 + k/2} = \frac{2^{1 + k/2}}{k!} . $$
Burada $\binom{n}{k} \le n^k / k!$ ve $n^k \le 2^{k^2/2}$ eşitsizliklerini kullandık. $k \ge 3$ için sağ taraf 1'den küçüktür, çünkü $k! \ge 2^{1 + k/2}$ eşitsizliği $k = 3$ için sağlanır ve sol taraf daha hızlı büyür. @prop:dp-first-moment önermesinin 2. maddesi gereğince $X = 0$ olan bir çizge vardır.
:::

::: lean prop:dp-random-graph
:::

Bölüm 14'ün diliyle bu, @thm:erdos-lower-bound teoremindeki $R(k, k) > 2^{k/2}$ eşitsizliğini ispatlar. $k = 20$ için 1024 köşeli, 20 büyüklüğünde ne kliği ne de bağımsız kümesi olan bir çizge verir. Büyük $k$ için böyle bir çizgenin nasıl kurulacağını kimse bilmiyor: bilinen en iyi açık kurgular rastgele olandan çok daha zayıftır.

::: remark rem:dp-method-limits (Yöntemin verdikleri)
Yöntem varlığı ispatlar ve çoğu zaman daha fazlasını verir: @prop:large-cut önermesinde rastgele bir küme küçük olmayan bir olasılıkla iyidir; bu yüzden birkaç rastgele deneme iyi bir küme bulur. @prop:dp-random-graph önermesinde beklenen değer büyük $k$ için 1'den çok küçüktür; bu yüzden hemen hemen her çizge işe yarar. Yine de 1024 köşeli belirli bir çizgede 20 büyüklüğünde klik olup olmadığını kontrol etmek için yaklaşık $\binom{1024}{20}$ kümeye bakmanız gerekirdi.
:::

::: check chk:dp-method
1. @prop:large-cut önermesi $K_4$ tam çizgesi için ne verir? $K_4$'ün bu büyüklükte bir kesimini bulun.
2. @prop:dp-random-graph önermesinin ispatında $k = 4$ ve $n = 4$ için $\mathbb{E}[X]$'i hesaplayın.
3. Tam sayı değerli bir rastgele değişkenin ortalaması $2.5$'tir. Bu değişkenin bir sonuçta en az 3 olan bir değer aldığını gösterin.
:::
