---
title: Bir örnek nedir
source: content/C7-combinatorial-optimization/01-graph-problems/02-gopt-instance.md
source_hash: "12fbca18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dört kasaba

Yalnızca A, B, C ve H kasabalarını alın ve en iyi çiftleri sorun. Aralarında altı uzaklık vardır.
$$
AB\ 5, \quad AC\ 6, \quad AH\ 5, \quad BC\ 5, \quad BH\ 4, \quad CH\ 9.
$$
Uzaklıklardan oluşan üç küme eşleştirmedir: $\{AB, CH\}$, $\{AC, BH\}$ ve $\{AH, BC\}$. Toplamları 14, 10 ve 10'dur. Demek ki en küçük toplam 10'dur ve iki kümenin toplamı budur.

Bu küçük sorunun üç parçası vardır. Sonlu bir küme vardır, burada altı kasaba çiftinden oluşur. Alt kümelerinden bazılarına izin verilir, burada 64 alt kümenin üçüne. Her elemanın bir maliyeti vardır ve bir alt kümenin maliyeti, elemanlarının maliyetlerinin toplamıdır.

## Tanım

::: definition def:gopt-problem (Kombinatoryal optimizasyon problemi) {lean="none: Mathlib has no optimization problems over families of finite sets"}
Bir *örneğin* üç parçası vardır: sonlu bir $E$ kümesi, yani *temel küme*; $E$'nin alt kümelerinden oluşan bir $\mathcal{F}$ ailesi, yani *olurlu kümeler*; ve her $e \in E$ için bir $c(e)$ sayısı, yani $e$'nin *maliyeti*. Bir $F \subseteq E$ kümesinin maliyeti şudur:
$$
c(F) = \sum_{e \in F} c(e) .
$$
Görev, maliyeti en küçük olan bir olurlu $F$ kümesi bulmak ya da $\mathcal{F}$'nin boş olduğunu söylemektir. Böyle bir küme bir *optimal çözüm*dür. Maliyeti *optimal değer*dir ve $\operatorname{opt}$ ile gösterilir. Bir en büyükleme probleminde görev, maliyeti en büyük olan bir olurlu küme bulmaktır.

Aynı kuralın $\mathcal{F}$'yi örneğin verilerinden belirlediği bir örnekler topluluğuna **kombinatoryal optimizasyon problemi** (combinatorial optimization problem) denir.
:::

Tanım, haritanın gerektirdiğinden fazlasına izin verir. Bir maliyet negatif ya da sıfır olabilir. Dört kasabada olduğu gibi birkaç küme optimal olabilir. Bir olurlu küme başka bir olurlu kümeyi içerebilir. Boş küme olurlu olabilir ve o zaman maliyeti 0'dır. En az bir küme olurluysa optimal bir çözüm vardır, çünkü $E$'nin yalnızca sonlu sayıda alt kümesi vardır. Hiçbir küme olurlu değilse optimal değer yoktur.

$c$ maliyetleri için bir maksimum, $-c$ maliyetleri için bir minimumdur: aynı kümeler optimaldir ve iki değer yalnızca işaret bakımından farklıdır. Bu yüzden negatif olanlar dâhil bütün maliyetler hakkındaki bir teorem, iki yönden de aynı anda söz eder. Negatif olmayan maliyetler hakkındaki bir teorem ise bunu yapmaz.

## Beş soru birer örnek olarak

| Soru | Temel küme $E$ | $F$ kümesi ne zaman olurludur | Amaç |
| --- | --- | --- | --- |
| A'dan G'ye rota | 12 yol | $F$, A'dan G'ye giden bir yolun ayrıtlarının kümesiyse | minimum |
| ağ | 12 yol | $F$'nin yolları bütün kasabaları bağlıyorsa | minimum |
| çiftler | 28 kasaba çifti | her kasaba $F$'nin tam olarak bir çiftindeyse | minimum |
| tur | 28 kasaba çifti | $F$, bir turun $n$ çiftinin kümesiyse | minimum |
| bölme | 12 yol | bir $U$ kasabalar kümesi için $F = \delta(U)$ ise | maksimum |

Burada $\delta(U)$, tam olarak bir ucu $U$'da olan ayrıtların kümesi, yani $U$'nun [[graph-cut|kesim]]idir. Üçüncü ve dördüncü satırda bir çiftin maliyeti, iki kasabasının uzaklığıdır.

Her satır, maliyetli her çizge için anlamlıdır. Çizge bağlantılı değilse hiçbir ayrıt kümesi bütün köşeleri bağlamaz ve ikinci satırın ailesi boştur. Köşe sayısı tek sayı olan bir çizgenin mükemmel eşlemesi yoktur, dolayısıyla üçüncü aile boştur. Son satırda aile hiçbir zaman boş değildir, çünkü $U = \emptyset$ olurlu $\emptyset$ kümesini verir.

Birinci satıra yeniden bakın. Çizgede bir yol hiçbir köşeyi iki kez ziyaret etmez. Negatif maliyetlerde bu koşulun bir etkisi vardır. Bir yürüyüş, negatif maliyetli bir döngüyü tekrar tekrar dolaşabilirdi ve o zaman en kısa bir yürüyüş olmazdı. Yollar sonlu sayıdadır, dolayısıyla en ucuz bir yol her zaman vardır. Ama negatif maliyetler için onu bulan hızlı bir algoritma bilinmiyor. D12'nin alıştırmalarında, bütün köşelerden geçen bir yol bulmanın zor olduğunu gösterirsiniz (@exr:ckl-ham-path). Her ayrıtın maliyeti $-1$ olduğunda en ucuz bir yol, en çok ayrıtı olan bir yoldur. Demek ki en ucuz yollar için hızlı bir algoritma, bütün uç çiftleri için kullanıldığında, böyle bir yol bulurdu.

$E$'nin elemanları ayrıt olmak zorunda değildir. Sırt çantası probleminde (@def:dyp-knapsack) $E$ bir öğeler kümesidir, bir küme ağırlığı sınırı aşmıyorsa olurludur ve değerler bir en büyüklemenin maliyetleridir. @sec:gopt-ratio kısmında temel küme, köşelerin kümesidir.

## Girdi olan liste değil, kuraldır

Program, sekiz kasabanın 105 eşleştirmesini listeleyebilir. $29 \cdot 27 \cdots 3 \cdot 1 > 6 \cdot 10^{15}$ eşleştirmenin bulunduğu otuz kasaba için kimse böyle bir liste yazmaz. Bir algoritmaya verdiğiniz şey, maliyetleriyle birlikte çizgedir. “Her köşe tam olarak bir çifttedir” kuralı ise probleme aittir.

Bir algoritma, girdisinin büyüklüğüne göre hızlı ya da yavaştır. Bilgisayar girdiyi bitlerle yazar, bu yüzden bitleri sayarız. Bir $a$ tam sayısı, işaret için bir bit ve ikili basamakları için en çok $\log_2 (\lvert a \rvert + 1) + 1$ bit alır. $a$'nın *büyüklüğü*, bu bitlerin sayısıdır. En sade biçimdeki bir rasyonel sayının büyüklüğü, payının büyüklüğü ile paydasının büyüklüğünün toplamıdır. Bir matrisin ya da bir listenin büyüklüğü, elemanlarının büyüklüklerinin toplamıdır. $n$ köşeli ve $m$ ayrıtlı bir çizge, 1'den $n$'ye kadar sayıların listesi ve bu sayılardan oluşan $m$ çiftin bir listesidir.

Bir *örneğin büyüklüğü*, kuralın gerektirdiği verilerin büyüklüğü ile maliyetlerin büyüklüğünün toplamıdır. Harita için bunlar 8 kasaba, 12 kasaba çifti ve 12 küçük sayıdır. Üç bit bir kasabayı adlandırır ve üç bit 7'ye kadar bir uzunluğu yazar, dolayısıyla yaklaşık $8 \cdot 3 + 12 \cdot (3 + 3 + 3) = 132$ bit bütün haritayı betimler.

::: example ex:gopt-sizes (Otuz kasaba)
Otuz kasabanın $30 \cdot 29 / 2 = 435$ uzaklığı vardır. Her uzaklık 1000'den küçükse en çok 10 ikili basamağı vardır ve tur sorusunun girdisi yaklaşık 4350 basamaktır. Ailede $10^{30}$'dan fazla küme vardır. $n^3$ adımlı bir algoritma $n = 30$ için 27 000 adım yapar.
:::

Bazı ailelerin kısa bir betimlemesi yoktur. O zaman kural, *kâhin* denen bir yordamdır: ona bir küme verirsiniz, o da kümenin olurlu olup olmadığını söyler. Bölüm 8 ve 9 kâhinler kullanır; orada büyüklük, $E$'nin elemanlarını ve maliyetlerin bitlerini sayar ve kâhinin her çağrısı bir adımdır.

::: pitfall pit:gopt-size-of-numbers (Bir sayının değeri, büyüklüğü değildir)
1 000 000 sayısının büyüklüğü bir milyon değil, 21'dir. Bir maliyetin her birimi için bir adım yapan bir algoritma, kısa girdilerde yavaştır. Sırt çantası probleminin $W$'ye kadar bütün ağırlıklar üzerindeki tablosu bu nedenle polinom zamanlı bir algoritma değildir (@def:dyp-pseudo-polynomial). Kısım 1.8 buna geri döner.
:::

::: check chk:gopt-instance
1. “Bir çizgede toplam ağırlığı en büyük olan bir eşleme bulun” problemini bir örnek olarak yazın. Boş küme olurlu mudur?
2. Tablonun ağ satırında uzunlukların yerine, bazıları negatif olan maliyetler koyun. En ucuz bir ağ bir döngü içerebilir mi?
3. İşaret sayılmadan, 57'nin ikili yazılışında kaç bit vardır? $2^{57}$'ninkinde kaç bit vardır?
:::
