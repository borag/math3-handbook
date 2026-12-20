---
title: Euler karakteristiği
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/02-ggb-euler-characteristic.md
source_hash: "9edd725d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küpün köşelerini, ayrıtlarını ve yüzlerini sayın: $8$, $12$ ve $6$. O zaman $8 - 12 + 6 = 2$ olur. @sec:ggb-triangulations kısmındaki dörtyüzlü için $4 - 6 + 4 = 2$, sekizyüzlü için $6 - 12 + 8 = 2$ buluruz. Simit üzerindeki ızgara için $mn - 3mn + 2mn = 0$, yedi köşeli simit için $7 - 21 + 14 = 0$ buluruz. $V - E + F$ sayısı, bir yüzeyi nasıl kestiğimizi önemsemiyor gibi görünür. Yalnızca yüzeyi önemsiyor gibi görünür.

## Tanım

::: definition def:ggb-euler-characteristic (Euler karakteristiği)
$\mathcal{T}$, $V$ köşesi, $E$ ayrıtı ve $F$ üçgeni olan bir $R$ regüler bölgesinin üçgenlemesi olsun. $\mathcal{T}$ üçgenlemesinin **Euler karakteristiği** (Euler characteristic) şu tam sayıdır:
$$ \chi(\mathcal{T}) = V - E + F . $$ {#eq:ggb-chi}
:::

$\chi$ ile Yunanca khi harfini yazarız. @sec:ggb-consequences kısmında $R$ bölgesinin bütün üçgenlemelerinin aynı Euler karakteristiğine sahip olduğunu ispatlarız ve o zaman $\chi(R)$ yazarız. O zamana kadar sayı üçgenlemeye aittir. Şimdiye kadar bildiğimiz değerler şunlardır.

::: example ex:ggb-chi-values (İlk değerler)
1. Küre: @sec:ggb-triangulations kısmındaki dörtyüzlü, sekizyüzlü ve yirmiyüzlü $4 - 6 + 4$, $6 - 12 + 8$ ve $12 - 30 + 20$ verir. Hepsi $2$'ye eşittir.
2. Simit: ızgara $mn - 3mn + 2mn = 0$, yedi köşeli simit $7 - 21 + 14 = 0$ verir.
3. Bir üçgen: tek bir üçgen kendisinin üçgenlemesidir ve $\chi = 3 - 3 + 1 = 1$ olur. İçindeki bir noktadan onu üç üçgene kesersek yine $4 - 6 + 3 = 1$ buluruz.
4. $x^2 + y^2 = 1$, $0 \le z \le 1$ silindiri üzerinde bir şerit: iki sınır çemberinin her birine $m \ge 3$ köşe koyun. $k$ köşesi $k'$ köşesinin altında olsun ve $\{k, k + 1, (k + 1)'\}$ ile $\{k, (k + 1)', k'\}$ üçgenlerini alın. O zaman $V = 2m$, $E = 4m$ ve $F = 2m$ olur, yani $\chi = 0$.
:::

Bir karşı örnek, sayımın @def:ggb-triangulation koşullarına ihtiyaç duyduğunu gösterir. $[0, 1]^2$ karesini bir köşegenle iki üçgene kesin. Yanındaki $[1, 2] \times [0, 1]$ karesini, $(1, \frac12)$ noktasından $(2, 0)$ ve $(2, 1)$ köşelerine giden doğru parçalarıyla üç üçgene kesin. Beş parça $[0, 2] \times [0, 1]$ dikdörtgenini örter. Ama sağdaki üçgenlerin $(1, \frac12)$ köşesi, soldaki bir üçgenin ayrıtının ortasında yer alır ve koşul 2 bunu yasaklar. O zaman $V - E + F$ sayımının açık bir anlamı kalmaz. $7$ nokta ve $5$ üçgen vardır, $(1, 0)$ noktasından $(1, 1)$ noktasına giden doğru parçası solda bir ayrıt, sağda iki ayrıttır. $12$ ayrıtla sayım $0$, $11$ ayrıtla $1$ verir.

## İnceltme

$V - E + F$ sayısının değişmemesinin ilk nedeni, bir üçgenlemeyi daha ince kesmenin en basit yollarının onu değiştirmemesidir. @fig:ggb-refinement içindeki resim üç hareketi gösteriyor.

::: figure fig:ggb-refinement {fig=g3-ggb-refinement width=1.0}
Bir üçgenlemeyi incelten üç hareket. Sol: bir üçgenin içinde yeni bir köşe, üç köşesine bağlanır. Orta: iki üçgen arasındaki bir ayrıtın içinde yeni bir köşe, üçgenlerin karşı köşelerine bağlanır. Sağ: $R$ bölgesinin sınırındaki bir ayrıtın içinde yeni bir köşe, karşı köşeye bağlanır. Her panelin altında $V$, $E$ ve $F$ değerlerinin değişimleri vardır. Her durumda $V - E + F$ değişimi $0$'dır.
:::

::: theorem thm:ggb-refinement (İnceltme Euler karakteristiğini değiştirmez)
$\mathcal{T}$, bir $R$ regüler bölgesinin üçgenlemesi olsun. $\mathcal{T}'$ de $R$ bölgesinin, $\mathcal{T}$ üçgenlemesinden şu hareketlerden biriyle elde edilen bir üçgenlemesi olsun:

1. Bir $T$ üçgeninin içinde bir $\mathbf{p}$ noktası seçin ve $T$ üçgenini, her biri $T$ üçgeninin bir ayrıtı ile $\mathbf{p}$ noktasından o ayrıtın uçlarına giden iki yeni ayrıtla sınırlanan üç üçgenle değiştirin;
2. $T_1$ ve $T_2$ üçgenlerinde bulunan bir $e$ ayrıtının içinde bir $\mathbf{p}$ noktası seçin ve her $T_i$ üçgenini, $\mathbf{p}$ noktasından $T_i$ üçgeninin $e$ üzerinde olmayan köşesine giden yeni bir ayrıtla kesilmiş iki üçgenle değiştirin;
3. $R$ bölgesinin sınırındaki, $T$ üçgeninde bulunan bir $e$ ayrıtının içinde bir $\mathbf{p}$ noktası seçin ve $T$ üçgenini, $\mathbf{p}$ noktasından $T$ üçgeninin $e$ üzerinde olmayan köşesine giden yeni bir ayrıtla kesilmiş iki üçgenle değiştirin.

O zaman $\chi(\mathcal{T}') = \chi(\mathcal{T})$ olur. Dolayısıyla $\mathcal{T}$ üçgenlemesinden sonlu sayıda hareketle elde edilen her üçgenleme, $\mathcal{T}$ üçgenlemesinin Euler karakteristiğine sahiptir.
:::

::: proof
Her hareketin neyi eklediğini ve neyi çıkardığını sayarız.

1. Bir yeni köşe $\mathbf{p}$. $\mathbf{p}$ noktasından $T$ üçgeninin köşelerine giden üç yeni ayrıt var ve hiçbir ayrıt kaybolmuyor. Bir üçgen kayboluyor, üç üçgen yeni. Böylece $V$, $E$ ve $F$ sırasıyla $+1$, $+3$ ve $+2$ değişir ve $V - E + F$ değeri $1 - 3 + 2 = 0$ değişir.
2. Bir yeni köşe. $e$ ayrıtı iki ayrıt olur, bu bir ayrıt ekler, iki kesim de iki ayrıt daha ekler. İki üçgen kayboluyor, dört üçgen yeni. Böylece değişimler $+1$, $+3$ ve $+2$ olur ve yine $1 - 3 + 2 = 0$ çıkar.
3. Bir yeni köşe. $e$ ayrıtı iki ayrıt olur, kesim bir ayrıt daha ekler. Bir üçgen kayboluyor, iki üçgen yeni. Böylece değişimler $+1$, $+2$ ve $+1$ olur ve $1 - 2 + 1 = 0$ çıkar.

Son iddia, hareket sayısı üzerinden tümevarımla çıkar.
:::

Teorem, yeni ayrıtların $\mathcal{T}'$ bir üçgenleme olacak biçimde seçilebileceğini varsayar. Üçgenin dışbükey olduğu bir haritada düz doğru parçaları bunu sağlar.

Teorem henüz $R$ bölgesinin bütün üçgenlemelerinin aynı Euler karakteristiğine sahip olduğunu göstermez. Bunun için iki üçgenlemenin bir ortak inceltmesi olduğunu, yani her birinden hareketlerle elde edilen üçüncü bir üçgenleme olduğunu göstermek yeter. Bu doğrudur ama ispatı incedir, çünkü iki üçgenlemenin ayrıtları birbirini sonsuz kez kesebilir. Biz başka bir yol izleriz. @sec:ggb-consequences kısmında Gauss-Bonnet teoremi değişmezliği hemen gösterir.

## Dışbükey çokyüzlüler için Euler formülü

Dışbükey çokyüzlü, sonlu sayıda kapalı yarı uzayın kesişimi olan ve bir iç noktası bulunan, sınırlı bir $P \subseteq \mathbb{R}^3$ kümesidir. Sınırı, yüzler denen ve ayrıtlar boyunca ve köşelerde buluşan dışbükey çokgenlerden oluşur. Euler 1758'de her dışbükey çokyüzlü için $V - E + F = 2$ olduğunu belirtti [@euler1758]. Hepsi için geçerli olan ilk ispat Legendre'a aittir [@legendre1794] ve alan üzerinden yapılan bir ispattır. Onu önceki bölümün diliyle veririz.

::: theorem thm:ggb-euler-polyhedra (Dışbükey çokyüzlüler için Euler formülü)
$P$, $V$ köşesi, $E$ ayrıtı ve $F$ yüzü olan bir dışbükey çokyüzlü olsun. O zaman
$$ V - E + F = 2 . $$ {#eq:ggb-euler-polyhedra}
:::

::: proof
$P$ çokyüzlüsünü, orijin $P$'nin bir iç noktası olacak biçimde kaydırın. $\pi(\mathbf{p}) = \mathbf{p}/\lVert \mathbf{p} \rVert$, birim küre $S^2$ üzerine ışınsal izdüşüm olsun. Orijinden çıkan her ışın $P$ çokyüzlüsünün sınırını tek bir noktada keser: ışın sınırlı $P$ kümesinden bir noktada çıkar ve bir iç noktadan dışbükey bir kümenin bir noktasına giden açık doğru parçasının her noktası bir iç noktadır. Böylece $\pi$, $P$'nin sınırını $S^2$ üzerine bire bir ve örten olarak eşler.

$f$, $n_f$ kenarlı bir yüz olsun. $f$ yüzü $c > 0$ olmak üzere $\mathbf{n} \cdot \mathbf{p} = c$ düzleminde yer alır, çünkü orijin $P$'nin içindedir ve dolayısıyla bu düzlemde değildir. $f$ yüzünün bir ayrıtı orijinden geçen bir düzlemde yer alır, bu yüzden $\pi$ onu bir büyük çember yayına, yani $S^2$ üzerinde bir geodezik yayına eşler. $f$ yüzünü, bir köşesinden çıkan köşegenlerle $n_f - 2$ üçgene kesin. Bu üçgenler $f$ içinde yer alır, çünkü $f$ dışbükeydir. Bu üçgenlerin her birinin görüntüsü $S^2$ üzerinde bir geodezik üçgendir ve $\mathbf{n} \cdot \mathbf{p} > 0$ açık yarım küresinde yer alır. Bu yarım kürede $f$ düzlemine merkezî izdüşüm, görüntünün düz kenarlı bir üçgen olduğu bir haritadır, yani görüntü basit bir bölgedir. Birim kürede $K = 1$ olur ve @thm:lgb-angle-sum, bir geodezik $\Delta$ üçgeninin iç açılarının toplamının $\pi + \iint_{\Delta} K\,dA = \pi + \operatorname{area}(\Delta)$ olduğunu söyler. $n_f - 2$ üçgenin açılarının toplamı $\pi(f)$ görüntüsünün açılarının toplamına eşittir, çünkü ortak köşedeki açılar orada $\pi(f)$ görüntüsünün açısını verir. Böylece
$$ \operatorname{area}(\pi(f)) = (\text{şu bölgenin iç açılarının toplamı: } \pi(f)) - (n_f - 2)\pi . $$
Şimdi bütün yüzler üzerinden toplayın. Yüzlerin görüntüleri $S^2$ kümesini örter ve yalnızca alanı $0$ olan yaylar boyunca çakışır, bu yüzden alanlar $4\pi$ olarak toplanır. $P$'nin her $\mathbf{v}$ köşesinde, $\mathbf{v}$ köşesini içeren yüzler $P$'nin sınırında $\mathbf{v}$ noktasının bir komşuluğunu örter. Dolayısıyla görüntüleri $\pi(\mathbf{v})$ noktasının bir komşuluğunu örter ve $\pi(\mathbf{v})$ noktasındaki açıları $2\pi$ olarak toplanır. Böylece bütün iç açıların toplamı $2\pi V$ olur. Her ayrıt tam iki yüzün kenarıdır, yani $\sum_f n_f = 2E$. Buradan şunu elde ederiz:
$$ 4\pi = 2\pi V - \pi \sum_f n_f + 2\pi F = 2\pi V - 2\pi E + 2\pi F , $$
ve dolayısıyla $V - E + F = 2$ olur.
:::

İspat, sayımda yüzlerin hiçbir üçgenlemesini kullanmaz: $n_f$ kenarlı bir yüz bir kez sayılır. Her yüzü köşegenlerle üçgenlere keserseniz her köşegen bir ayrıt ve bir yüz ekler ve $V - E + F$ yine $2$ kalır. Böylece kesilmiş çokyüzlünün ışınsal izdüşümü, @ex:ggb-chi-values örneğindeki gibi, $\chi = 2$ olan $S^2$ üçgenlemesidir.

::: example ex:ggb-chi-worked (Çalışılmış bir sayım: kesik küp)
Bir küpün her köşesini, köşedeki üç ayrıtı uzunluklarının üçte birinde kesen bir düzlemle kesin. Yeni cismin, her eski köşede bir tane olmak üzere $8$ üçgeni ve her eski yüzde bir tane olmak üzere $6$ sekizgeni vardır, yani $F = 14$. Her üçgenin $3$ köşesi vardır ve yeni cismin her köşesi tek bir üçgen üzerindedir, yani $V = 8 \cdot 3 = 24$. Her köşe $3$ ayrıt üzerindedir ve her ayrıtın $2$ ucu vardır, yani $E = 24 \cdot 3/2 = 36$. O zaman $V - E + F = 24 - 36 + 14 = 2$ olur, @thm:ggb-euler-polyhedra de bunu söyler. Ayrıtların yüzlerden sayımı bunu kontrol eder: yüzlerin $8 \cdot 3 + 6 \cdot 8 = 72$ kenarı vardır ve her ayrıt iki yüzün kenarıdır.
:::

::: pitfall pit:ggb-nonconvex
$V - E + F = 2$ formülü, çokyüzlünün dışbükey olmasını ya da en azından bir küre biçiminde olmasını ister. Dört kare kirişten yapılmış bir resim çerçevesinin bir deliği vardır. Yüzeyini $16$ dışbükey yüze kesin: üstte dört yamuk, altta dört yamuk ve yanlarda sekiz dikdörtgen. $16$ köşe ve $32$ ayrıt vardır. O zaman $V - E + F = 16 - 32 + 16 = 0$ olur, bu simidin değeridir. Gauss-Bonnet teoremi bunu açıklar: karar veren toplam eğriliktir.
:::

## Çift simit

Küre için $2$ ve simit için $0$ değerlerinin üçüncü bir arkadaşı vardır. @sec:ggb-genus iki delikli bir yüzey olan çift simidi kurar ve onun için $\chi = -2$ bulur. Aynı sayım, birim küplerden yapılmış, iki kare delikli bir bloğun yüzeyi için de işe yarar: @sec:ggb-discrete kısmındaki program $48$ köşe, $150$ ayrıt ve $100$ üçgen sayar ve $48 - 150 + 100 = -2$ olur. Her yeni delik $V - E + F$ değerini $2$ düşürür.

::: check chk:ggb-euler-characteristic
1. Bir piramidin tabanı karedir. $V$, $E$ ve $F$ değerlerini bulun ve @eq:ggb-euler-polyhedra formülünü kontrol edin.
2. @thm:ggb-refinement teoreminin 1. maddesindeki hareketi, $S^2$ üzerindeki dörtyüzlünün her üçgenine uygulayın. Yeni $V$, $E$ ve $F$ değerleri nedir?
3. Bir dışbükey çokyüzlünün yalnızca üçgen yüzleri vardır. $3F = 2E$ olduğunu gösterin ve $E$ ile $F$ değerlerini $V$ cinsinden bulun.
:::
