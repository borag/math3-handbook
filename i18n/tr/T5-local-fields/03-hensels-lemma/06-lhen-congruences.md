---
title: "Denklikler ve çözümler"
source: content/T5-local-fields/03-hensels-lemma/06-lhen-congruences.md
source_hash: "624efed7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $K$, yerel üreteci $\pi$ olan ve $k$ kalan sınıfı cisminde $q$ eleman bulunan bir [[local-field|yerel cisimdir]]. Polinomların $\mathcal{O}$'daki sıfırlarını $\pi^m$ kuvvetleri modülündeki sıfırlarıyla karşılaştırıyoruz. $\mathbb{Z}_p$ için bu, $p$-adik çözümlerle denklikler arasındaki bağıntıdır.

::: definition def:lhen-primitive (İlkel sıfırlar)
Bir $a = (a_1, \dots, a_n) \in \mathcal{O}^n$ noktası, $\max \lvert a_i \rvert = 1$ ise, yani bir $a_i$ bir birimse ilkeldir. $f \in \mathcal{O}[x_1, \dots, x_n]$ bir form, yani derecesi en az $1$ olan homojen bir polinom olsun. $f(a) = 0$ olan ilkel bir $a$ noktasına bir **formun ilkel sıfırı** (primitive zero of a form) denir. $\pi^m$ modülünde bir ilkel sıfır, $f(a) \equiv 0 \pmod{\pi^m}$ olan ilkel bir noktadır.
:::

::: lean def:lhen-primitive
:::

Bir formun $K^n$'deki sıfırdan farklı her sıfırı, mutlak değeri en büyük olan bir koordinata bölününce ilkel olur.

::: proposition prop:lhen-compactness (Denklikler belirler) {lean="none: the proof is long and is left to a later pass"}
$K$ bir yerel cisim ve $f_1, f_2, \dots$, $\mathcal{O}[x_1, \dots, x_n]$'de sonlu ya da sonsuz sayıda polinom olsun.

1. Bunların $\mathcal{O}^n$'de ortak bir sıfırı ancak ve ancak her $m \geq 1$ için $\pi^m$ modülünde ortak bir sıfırları varsa vardır.
2. Hepsi formsa $K^n$'de $0$'dan başka ortak bir sıfırları ancak ve ancak her $m \geq 1$ için $\pi^m$ modülünde ortak bir ilkel sıfırları varsa vardır.
:::

::: proof
Her iki maddede de bir yön indirgemeyle sağlanır. Öteki yön için $Z_m$, bütün $i$'ler için $f_i(a) \equiv 0 \pmod{\pi^m}$ olan bütün $a \in \mathcal{O}^n$'lerin kümesi olsun. Her $i$ için koşul yalnızca $\pi^m$ modülünde $a$'ya bağlıdır, dolayısıyla $Z_m$, $\pi^m$ modülündeki sonlu sayıda sınıftan bazılarının birleşimidir. Bu sınıflar kapalıdır, dolayısıyla $Z_m$ kapalıdır. $Z_1 \supseteq Z_2 \supseteq \cdots$'dir ve varsayım gereğince hiçbir $Z_m$ boş değildir. $\mathcal{O}^n$ uzayı @thm:lcmp-locally-compact ve @thm:tcpt-finite-product gereğince kompakttır. Demek ki bütün $Z_m$'lerin kesişimi boş değildir ve onun noktaları ortak sıfırlardır.

Madde 2 için $\mathcal{O}^n$ yerine ilkel noktaların kümesini koyun. Bu küme, açık olan $\mathfrak{m}^n$ kümesinin tümleyenidir, dolayısıyla kapalı ve kompakttır. Akıl yürütme ilkel bir ortak sıfır verir.
:::

Önerme $m$'nin ne kadar büyük olması gerektiğini söylemez. Öteki yönde, $\pi$ modülünde tek bir çözüm, pürüzsüzse, yeterlidir.

::: proposition prop:lhen-smooth (Pürüzsüz sıfırlar yükselir) {lean="none: the proof needs Hensel's lemma in several unknowns, which Mathlib does not have"}
$K$ bir yerel cisim ve $f \in \mathcal{O}[x_1, \dots, x_n]$ olsun. $f$'nin $\pi^m$ modülündeki bir $a$ sıfırına, bir $j$ için $\partial f/\partial x_j(a) \not\equiv 0 \pmod \pi$ ise pürüzsüz diyelim.

1. $\pi$ modülündeki her pürüzsüz sıfır, $\mathcal{O}^n$'deki bir sıfırın indirgemesidir.
2. $\pi^m$ modülündeki her pürüzsüz sıfırın üstünde $\pi^{m + 1}$ modülünde tam olarak $q^{n - 1}$ sıfır vardır ve bunlar pürüzsüzdür. Demek ki $N$, $\pi$ modülündeki pürüzsüz sıfırların sayısıysa $\pi^m$ modülünde $N q^{(n - 1)(m - 1)}$ pürüzsüz sıfır vardır.
:::

::: proof
1. $\pi$ modülünde $0$ olmayan bir türevi olan bir $j$ seçin ve $a$'nın bir yükseltmesinin öteki koordinatlarını sabit tutun. O zaman $f$, $x_j$'nin, $\pi$ modülünde basit bir kökü olan bir polinomudur ve @prop:lhen-newton onu yükseltir.
2. $a \in \mathcal{O}^n$, $\pi^m$ modülündeki sıfırı temsil etsin. Onun üstündeki noktalar, $h$, $\pi$ modülünde $\mathcal{O}^n$'de olmak üzere, $a + \pi^mh$'dir. $2m \geq m + 1$ olduğundan şu geçerlidir:
$$ f(a + \pi^mh) \equiv f(a) + \pi^m\sum_j \frac{\partial f}{\partial x_j}(a)\,h_j \pmod{\pi^{m + 1}} . $$ {#eq:lhen-smooth}
$f(a) = \pi^mr$ yazın. Koşul, $k$ üzerindeki $\sum_j \partial f/\partial x_j(a)\,h_j \equiv -r \pmod \pi$ doğrusal denklemidir. Katsayılarından biri $0$ değildir, dolayısıyla $q^{n - 1}$ çözümü vardır. $\pi$ modülünde türevler değişmez, dolayısıyla yeni sıfırlar pürüzsüzdür.
:::

$m = 1$ için pürüzsüz sıfırlar, $k$ üzerindeki $\bar f = 0$ şemasının geometrideki anlamda pürüzsüz noktalarıdır. $\pi^{m + 1}$ modülündeki sıfırlardan $\pi^m$ modülündekilere giden dönüşüm bunların üstünde her yerde aynı görünür.

::: example ex:lhen-cubic-curve (5, 25 ve 125 modüllerinde bir kübik eğri)
$\mathbb{Z}_5$ üzerinde $f(x, y) = y^2 - x^3 - x - 1$ olsun. $5$ modülünde şu $8$ sıfırı vardır:
$$ (0, \pm1) , \quad (2, \pm1) , \quad (3, \pm1) , \quad (4, \pm2) . $$
Hepsinde $\partial f/\partial y = 2y \neq 0$'dır, dolayısıyla hepsi pürüzsüzdür. @prop:lhen-smooth gereğince $25$ modülünde $40$, $125$ modülünde $200$ sıfır vardır. $(0, 1)$'in üstünde, $25$ modülündeki sıfırlar $(0, 1)$, $(5, 16)$, $(10, 6)$, $(15, 21)$, $(20, 11)$'dir. $(5s, 1 + 5t)$ için denklem $2t \equiv s \pmod 5$'tir; bu, bütün $25$ yükseltmenin karesinde bir doğrudur (@fig:lhen-smooth).
:::

::: figure fig:lhen-smooth {fig=t5-lhen-smooth width=0.95}
Solda: $y^2 = x^3 + x + 1$'in $5$ modülündeki $8$ sıfırı. Sağda: $(0, 1)$'in üstünde bulunan, $25$ modülündeki $25$ nokta. Dolu olan beşi $25$ modülünde sıfırdır ve bunlar bir doğru oluşturur.
:::

::: example ex:lhen-node (Bir tekil nokta)
$y^2 = x^3 + x^2$ ve $y^2 = x^3 + x^2 + 5$ denklemleri $5$ modülünde aynıdır. Orada $4$ sıfırları vardır: pürüzsüz olan $(3, \pm1)$ ve $(4, 0)$ ile tekil olan $(0, 0)$. $(0, 0)$'ın üstünde, birinci denklem için $25$ yükseltmenin hepsi $25$ modülünde sıfırdır ve $125$ modülünde $225$ sıfır vardır. İkinci denklem için $(0, 0)$'ın üstünde hiç sıfır yoktur, çünkü $x = 5s$ ve $y = 5t$ için iki tarafın farkı $25$ modülünde $5$'tir (@fig:lhen-node). Tekil bir sıfırın üstünde yükseltmelerin sayısı, katsayıların sonraki basamaklarına bağlıdır. Orada $\pi$ modülündeki bir sıfırdan hiçbir sonuç çıkmaz.
:::

::: figure fig:lhen-node {fig=t5-lhen-node width=0.95}
İndirgemesi aynı olan iki denklem için, $5$ modülündeki $(0, 0)$ tekil sıfırının üstünde bulunan, $25$ modülündeki $25$ nokta. $y^2 = x^3 + x^2$ için hepsi $25$ modülünde sıfırdır. $y^2 = x^3 + x^2 + 5$ için hiçbir nokta sıfır değildir. @prop:lhen-smooth önermesinin kuralı beş verirdi.
:::

Verilen bir denklemin $\mathcal{O}^n$'de bir sıfırı olup olmadığını nasıl buluruz? Tek bir $f = 0$ denklemi için $\pi, \pi^2, \dots$ modüllerinde arıyoruz. Bir $m$ için hiç sıfır yoksa $\mathcal{O}^n$'de de yoktur. $\lvert f(a) \rvert < \lvert \partial f/\partial x_j(a) \rvert^2$ olan $a$ ve $j$ bulursak bir sıfır vardır. $f$'nin $\mathcal{O}^n$'de hiç sıfırı yoksa ya da bir türevin $0$'dan farklı olduğu bir sıfırı varsa ikisinden biri gerçekleşir. Bölüm 12 bunu, birkaç basamağın yettiği kuadratik formlar için yapar.

::: pitfall pit:lhen-primitive-needed (Bir formun bir kuvvet modülündeki sıfırları)
Derecesi $d$ olan bir form için $\pi^r\mathcal{O}^n$'nin her noktası $\pi^{dr}$ modülünde bir sıfırdır. Demek ki derecesi $d \geq 2$ olan bir formun her $m \geq 2$ için $\pi^m$ modülünde sıfırdan farklı sıfırları vardır: $r = m - 1$ alın. $\mathbb{Z}_3$ üzerindeki $x^2 + y^2$ formunun $9$ modülünde $(3, 3)$ sıfırı vardır, ama ilkel bir sıfırı yoktur ve $\mathbb{Q}_3^2$'de yalnızca $(0, 0)$ sıfırı vardır. @prop:lhen-compactness önermesindeki ilkel sözcüğü gereklidir.
:::

::: check chk:lhen-congruences
1. $x^2 + y^2 - 1$'in $3$, $9$ ve $27$ modüllerinde kaç sıfırı vardır?
2. $x^2 - 2y^2$'nin $4$ modülünde hiçbir ilkel sıfırı olmadığını gösterin. Bundan $\mathbb{Q}_2$'deki $x^2 = 2y^2$ denklemi için ne çıkar?
3. $x^2 = 17$ denkleminin $16$ modülünde $4$ çözümü vardır. @prop:lhen-smooth neden uygulanamaz?
:::
