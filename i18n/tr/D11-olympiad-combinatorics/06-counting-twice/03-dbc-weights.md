---
title: Ağırlıklar ve ortalamalar
source: content/D11-olympiad-combinatorics/06-counting-twice/03-dbc-weights.md
source_hash: "44b97a32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

0 ve 1'lerden oluşan bir tablo özel bir durumdur. Satırları $a \in A$, sütunları $b \in B$ olan bir tablonun hücrelerine herhangi $w(a, b)$ sayılarını yazın. Bütün hücrelerin toplamı satır toplamlarının toplamıdır ve aynı zamanda sütun toplamlarının da toplamıdır:
$$ \sum_{a \in A} \sum_{b \in B} w(a, b) = \sum_{b \in B} \sum_{a \in A} w(a, b) . $$ {#eq:dbc-swap}
Bu, sonlu bir toplamın sırasını değiştirmekten başka bir şey değildir. Satırları toplamak zor, sütunları toplamak kolay olduğunda işe yarar. Permütasyonların sabit noktaları bunun standart örneğidir.

## Sabit noktalar

$\{1, \dots, n\}$ kümesinin bir $\sigma$ permütasyonunun sabit noktası, $\sigma(i) = i$ olan bir $i$ sayısıdır. $p_n(k)$, $\{1, \dots, n\}$ kümesinin tam $k$ sabit noktası olan permütasyonlarının sayısı olsun. $n = 3$ için altı permütasyon, $\sigma(1), \sigma(2), \sigma(3)$ listeleri olarak yazılmış hâlde @fig:dbc-fixed-points içindedir. Özdeşlik permütasyonunun 3 sabit noktası vardır, üç transpozisyonun her birinin 1 sabit noktası vardır, uzunluğu 3 olan iki devrin ise hiç sabit noktası yoktur. Yani $p_3(0), p_3(1), p_3(2), p_3(3)$ sayıları $2, 3, 0, 1$'dir.

::: figure fig:dbc-fixed-points {fig=d11-dbc-fixed-points}
$1, 2, 3$'ün altı permütasyonu, her satırda bir tane. $\sigma(i) = i$ olduğunda $i$ sütunundaki hücre gölgelidir. Satır toplamları sabit nokta sayılarıdır: $3, 1, 1, 1, 0, 0$. Her sütun toplamı $2! = 2$'dir, yani $i$'yi sabit bırakan permütasyonların sayısıdır. İki yoldan da $6 = 3!$ gölgeli hücre bulunur.
:::

$p_n(k)$ için basit bir formül yoktur. $k = 0$ durumu, D1 Bölüm 5'teki düzensiz sıralamaların sayısı $D_n$'dir. $k$ sabit noktalı bir permütasyon ise bu $k$ noktanın seçilmesi ve geri kalanların bir düzensiz sıralamasıdır, yani $p_n(k) = \binom{n}{k} D_{n-k}$. Yine de $p_n(k)$ sayılarının ağırlıklı bir toplamının temiz bir değeri vardır.

::: proposition prop:dbc-fixed-points (IMO 1987, Problem 1)
$n \ge 1$ için
$$ \sum_{k=0}^{n} k \, p_n(k) = n! $$
[@imo1987].
:::

::: proof
$\sigma$'nın $\{1, \dots, n\}$ kümesinin bir permütasyonu, $i$'nin de $\sigma$'nın bir sabit noktası olduğu $(\sigma, i)$ ikililerini sayın. Bu ikililer, @fig:dbc-fixed-points gibi bir tablonun gölgeli hücreleridir. Tablonun $n!$ satırı ve $n$ sütunu vardır.

Satırlara göre: $k$ sabit noktalı bir permütasyon $k$ ikili verir ve $p_n(k)$ permütasyonun $k$ sabit noktası vardır. Yani ikililerin sayısı $\sum_k k \, p_n(k)$'dir.

Sütunlara göre: $i$'yi sabit bırakan permütasyonlar, $i$ yerinde kalacak biçimde diğer $n - 1$ sayının permütasyonlarıdır. Bunlardan $(n - 1)!$ tane vardır. Yani ikililerin sayısı $n \cdot (n - 1)! = n!$'dir.
:::

::: lean prop:dbc-fixed-points
:::

$p_n(k) = \binom{n}{k} D_{n-k}$ ile önerme, $\sum_k k \binom{n}{k} D_{n-k} = n!$ özdeşliğidir. $D_n$ için bir formülden yola çıkan bir ispat mümkündür ama daha uzundur ve cevabın neden $n!$ olduğunu gizler.

## Aynı sayım bir beklenen değer olarak

$\{1, \dots, n\}$ kümesinin bir $\sigma$ permütasyonunu, her biri $1/n!$ olasılıkla, rastgele seçin ve $X(\sigma)$ onun sabit nokta sayısı olsun. Önermeyi $n!$'e bölün:
$$ \mathbb{E}[X] = \sum_{k=0}^{n} k \, \frac{p_n(k)}{n!} = 1 . $$
Rastgele bir permütasyonun ortalama sabit nokta sayısı her $n$ için tam 1'dir. $n = 3$ için altı permütasyonun toplam $3 + 1 + 1 + 1 + 0 + 0 = 6$ sabit noktası vardır, yani ortalamada birer tane.

İspat, D1 Bölüm 15'teki beklenen değerin doğrusallığıdır (@thm:linearity-expectation-finite). $I_i$, $\sigma(i) = i$ olayının gösterge değişkeni olsun (@def:indicator-variable). O zaman $X = I_1 + \dots + I_n$ ve
$$ \mathbb{E}[X] = \sum_{i=1}^{n} \mathbb{E}[I_i] = \sum_{i=1}^{n} \frac{(n - 1)!}{n!} = n \cdot \frac{1}{n} = 1 . $$
$\sum_\sigma X(\sigma)$ toplamı tablonun satırlarını, $\sum_i \mathbb{E}[I_i]$ toplamı ise sütunlarını toplar. Yani düzgün bir seçim için beklenen değerin doğrusallığı, satır sayısına bölünmüş hâliyle @eq:dbc-swap eşitliğidir. Bütün permütasyonlar, bütün alt kümeler ya da bütün boyamalar üzerinden bir toplam isteyen birçok olimpiyat problemi, toplamı bir beklenen değer olarak okuyup niceliği göstergelere ayırdığınızda kısalır.

Aynı fikir sabit nokta ikililerini de sayar. $X(X - 1)$ sayısı, farklı sabit noktaların sıralı $(i, j)$ ikililerini sayar ve bir sütun ikilisi, hem $i$'yi hem $j$'yi sabit bırakan permütasyonları verir. @exr:dbc-second-moment bunu uygular ve $X$'in her $n \ge 2$ için varyansının 1 olduğunu bulur.

## Devirler

Ağırlıklar sabit noktalardan daha ilginç olabilir. Bir permütasyon, D1 Bölüm 8'deki [[cycle-decomposition|devir ayrışımı]] ile $\{1, \dots, n\}$ kümesini devirlere ayırır. Örneğin $\{1, \dots, 5\}$ kümesinin $2, 3, 1, 5, 4$ permütasyonunun $(1\,2\,3)$ ve $(4\,5)$ devirleri vardır.

::: example ex:dbc-cycles (Devir sayısının ortalaması)
$c(\sigma)$, $\sigma$'nın devir sayısı olsun. $C$'nin $\sigma$'nın bir devri olduğu $(\sigma, C)$ ikililerini sayarız. $k$ sayıdan oluşan bir $S$ kümesini sabitleyin. $S$'yi tek bir devir olarak içeren permütasyonlar, $S$'nin $(k - 1)!$ biçimde yapılabilen bir devirli sıralaması ile diğer $n - k$ sayının herhangi bir permütasyonudur. Yani $S$, tam $(k - 1)! \, (n - k)!$ permütasyonun bir devridir. Büyüklüğü $k$ olan $\binom{n}{k}$ küme üzerinden, sonra $k$ üzerinden toplayın:
$$ \sum_{\sigma} c(\sigma) = \sum_{k=1}^{n} \binom{n}{k} (k - 1)! \, (n - k)! = \sum_{k=1}^{n} \frac{n!}{k} = n! \Bigl( 1 + \frac12 + \dots + \frac1n \Bigr) . $$
Yani rastgele bir permütasyonun ortalamada $1 + \frac12 + \dots + \frac1n$ devri vardır, bu da yaklaşık $\ln n$'dir. $n = 3$ için devirlerin sayısı $3 + 2 + 2 + 2 + 1 + 1 = 11 = 6 \cdot \frac{11}{6}$'dir.
:::

@eq:dbc-swap terimleriyle, satırlar permütasyonlardır, sütunlar ise boş olmayan $S$ alt kümeleridir. $S$, $\sigma$'nın bir devriyse ağırlık 1'dir. Satırları toplamak zordur, her sütun ise tek bir çarpımdır.

::: check chk:dbc-weights
1. $\{1, 2, 3, 4\}$ kümesinin 24 permütasyonunu sabit nokta sayılarına göre listeleyin ve $p_4(0), \dots, p_4(4)$ sayılarının $9, 8, 6, 0, 1$ olduğunu kontrol edin. Sonra @prop:dbc-fixed-points önermesini $n = 4$ için kontrol edin.
2. $p_4(2)$'yi yeniden hesaplamak için $p_n(k) = \binom{n}{k} D_{n-k}$ formülünü kullanın.
3. $\{1, \dots, 6\}$ kümesinin kaç permütasyonunun devirlerinden biri $\{1, 2, 3\}$ kümesidir?
:::
