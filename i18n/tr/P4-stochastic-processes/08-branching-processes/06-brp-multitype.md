---
title: "Birkaç tip"
source: content/P4-stochastic-processes/08-branching-processes/06-brp-multitype.md
source_hash: "d2ed4d1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çoğu zaman bütün bireyler birbirine benzemez. Bir çocuk bir yetişkin değildir ve şehirdeki bir kişi, köydeki bir kişiden daha çok insanla karşılaşır. Birkaç tipli bir soyun, $m$ ortalamasının yerine, bir matrisi vardır.

::: definition def:brp-multitype (Çok tipli dallanma süreci)
Tipleri $1, \ldots, d$ olan bir **çok tipli dallanma süreci**nin (multitype branching process), her $i$ tipi için, negatif olmayan tam sayılardan oluşan rastgele bir $\xi^{(i)} = (\xi^{(i)}_1, \ldots, \xi^{(i)}_d)$ vektörünün bir dağılımı vardır. $i$ tipinden bir bireyin, öteki bütün bireylerden bağımsız olarak, $j$ tipinden $\xi^{(i)}_j$ çocuğu vardır. $Z_n \in \{0, 1, \ldots\}^d$ satır vektörü, $n$ kuşağında her tipin üyelerini sayar. $M$ ortalama matrisinin elemanları $M_{ij} = \mathbb{E}[\xi^{(i)}_j]$'dir ve bunların sonlu olduğunu varsayarız.
:::

::: lean def:brp-multitype
:::

$Z_n = z$ verildiğinde $Z_{n+1}$'in ortalaması $zM$'dir, dolayısıyla sabit tutulan bir başlangıç için $\mathbb{E}[Z_n] = Z_0 M^n$'dir. $q_i$, $i$ tipinden tek bir bireyden başlayan soyun tükenme olasılığı olsun ve
$$ f_i(s) = \mathbb{E}\Big[ \prod_{j=1}^d s_j^{\xi^{(i)}_j} \Big] , \qquad s \in [0, 1]^d . $$
Birinci kuşak $\mathbb{P}(Z_{n+1} = 0 \mid Z_0 = e_i) = f_i(s)$ verir; burada $s_j = \mathbb{P}(Z_n = 0 \mid Z_0 = e_j)$'dir ve $e_i$, $i$ tipinden tek bir bireydir. Dolayısıyla $f = (f_1, \ldots, f_d)$ ile $f_n(0)$ yinelemeleri, tek bir tip için olduğu gibi, artarak $q = (q_1, \ldots, q_d)$'ye yakınsar.

İki şey ters gidebilir. Birincisi, bir tip, başka bir tipin soyundan gelenler arasında hiç ortaya çıkmayabilir. Bunu $M$'nin ilkel olması koşuluyla dışlarız: bir $M^k$ kuvvetinin yalnızca pozitif elemanları vardır. İkincisi, her bireyin hemen hemen kesin olarak yalnız bir çocuğu olabilir. O zaman soy hiç tükenmez. Böyle bir sürece tekil deriz.

::: lemma lem:brp-perron (En büyük özdeğer) {lean="none: the Perron-Frobenius theorem is not in Mathlib, which has only the definition Matrix.IsPrimitive"}
$M$, elemanları negatif olmayan ilkel bir matris olsun. $Mu = \rho u$ olacak biçimde bir $\rho > 0$ ve elemanları pozitif olan bir $u$ vektörü vardır. $M$'nin her $\lambda$ özdeğeri için $\lvert \lambda \rvert \le \rho$'dur.
:::

::: proof
Her elemanda geçerliyse $x \ge y$ yazın. $\rho$, elemanlarının toplamı 1 olan bir $x \ge 0$ için $Mx \ge r x$ olan $r$ sayılarının en büyüğü olsun. Kompaktlık gereğince vardır ve pozitiftir: $M$'nin hiçbir satırı sıfır değildir, dolayısıyla $x = (\frac1d, \ldots, \frac1d)$ bir $r > 0$ için işe yarar. Böyle bir $x = u$ için $Mu \ge \rho u$ olsun. $w = Mu - \rho u$ sıfır olmasaydı her elemanda $M^k w > 0$ olurdu. $y = M^k u > 0$ ile bu, her elemanda $My > \rho y$ olduğunu söyler, dolayısıyla $\rho$ en büyük sayı olmazdı. Dolayısıyla $Mu = \rho u$ ve $u = \rho^{-k} M^k u > 0$'dır. Karmaşık bir $z \ne 0$ ile $Mz = \lambda z$ ise üçgen eşitsizliği gereğince $M \lvert z \rvert \ge \lvert \lambda \rvert \lvert z \rvert$'dir, dolayısıyla $\lvert \lambda \rvert \le \rho$'dur.
:::

Bu, Perron ve Frobenius teoreminin bir parçasıdır [@seneta2006, Bölüm 1]. $\rho$ sayısı $m$'nin yerini alır ve $u_i$, $i$ tipinden tek bir bireyin değeridir. Toplam $Z_n \cdot u = \sum_i Z_{n,i} u_i$ değeri ortalama olarak $\rho$ çarpanıyla büyür.

::: proposition prop:brp-multitype (Birkaç tiple tükenme) {lean="none: the proof rests on the Perron-Frobenius theorem, which is not in Lean yet"}
$M$ ilkel olsun ve süreç tekil olmasın. $\rho \le 1$ ise her $i$ tipi için $q_i = 1$'dir. $\rho > 1$ ise her $i$ tipi için $q_i < 1$'dir.
:::

::: proof
*$\rho > 1$ olsun.* $f$'ye $(1, \ldots, 1)$ yakınında bakarız. $\lvert x \rvert$, $x$'in elemanlarının toplamı olsun ve $\lvert \xi^{(i)} \rvert > K$ ise $\xi^{(i)}$'nin yerine $0$ koyun. Monoton yakınsaklık gereğince, yeni $M'$ ortalama matrisi bir $r > 1$ ile $M'u \ge r u$'yu sağlayacak biçimde bir $K$ vardır. $a_l \in [0, 1]$ sayıları $1 - \prod_l (1 - a_l) \ge \sum_l a_l - \frac12 (\sum_l a_l)^2$'yi sağlar. Dolayısıyla küçük $\varepsilon > 0$ ve $s = (1, \ldots, 1) - \varepsilon u$ için
$$ 1 - f_i(s) \ge \varepsilon (M'u)_i - \tfrac12 \varepsilon^2 K^2 \max_j u_j^2 \ge \varepsilon r u_i - \tfrac12 \varepsilon^2 K^2 \max_j u_j^2 \ge \varepsilon u_i . $$
Bu, $f(s) \le s$ demektir. $f$ her değişkende artan ve $0 \le s$ olduğundan tümevarım $f_n(0) \le s$ verir, dolayısıyla $q \le s$ ve $q_i \le 1 - \varepsilon u_i < 1$'dir.

*$\rho \le 1$ olsun.* O zaman $Z_n \cdot u$ negatif olmayan bir üst martingaldir, dolayısıyla hemen hemen kesin yakınsar. Her sınırın altında yalnızca sonlu sayıda olanaklı değeri vardır, dolayısıyla bir andan sonra sabittir. $\rho < 1$ ise $\rho^n \, \mathbb{E}[Z_0 \cdot u]$ ortalaması $0$'a yakınsar ve sabit $0$'dır. $\rho = 1$ olsun ve sabitin pozitif olasılıkla bir $c > 0$ olduğunu varsayın.

Bir $j$ tipi için $\xi^{(j)} \cdot u$ değişkeninin sabit olmadığını iddia ediyoruz. Ortalaması $(Mu)_j = u_j$'dir. Bütün bu değişkenler sabit olsaydı, değeri en küçük olan bir bireyin yalnız bir çocuğu olurdu ve onun değeri de en küçük değer olurdu. $M$ ilkel olduğundan soyundan gelenler her tipe ulaşır, dolayısıyla bütün $u_i$'ler eşit olurdu. O zaman her bireyin yalnız bir çocuğu olurdu ve süreç tekil olurdu.

$z \cdot u = c$ olan $z$'lerin $H$ kümesi sonludur. $M^k > 0$ olduğundan, her $z \in H$'den $k$ kuşak sonra, iddiadaki bir $j$ tipi pozitif olasılıkla ortaya çıkar. Sonraki adımda değer pozitif olasılıkla değişir, çünkü hepsi birden sabit olmayan bağımsız değişkenlerin toplamı sabit değildir. Dolayısıyla her $z \in H$'den değerin $c$'den $k + 1$ adım içinde en az $\varepsilon$ olasılıkla ayrıldığı bir $\varepsilon > 0$ vardır. Markov özelliği gereğince değer $l(k + 1)$ adım boyunca en çok $(1 - \varepsilon)^l$ olasılıkla $c$'de kalır. Dolayısıyla sonsuza kadar $0$ olasılıkla kalır; çelişki.
:::

::: example ex:brp-two-types (Birbirine bulaştıran iki grup)
Çocuk sayıları, ortalamaları şunlar olan bağımsız Poisson değişkenleri olsun:
$$ M = \begin{pmatrix} 0.9 & 0.6 \\ 0.2 & 0.5 \end{pmatrix} . $$
Örneğin 1 tipinden bir kişi, ortalaması $1.5$ olan bir Poisson sayısı kadar kişiye bulaştırır ve bunların her biri, bağımsız olarak, $0.6$ olasılıkla 1 tipindendir (@exr:dl-poisson-thinning). Karakteristik polinom $\lambda^2 - 1.4 \lambda + 0.33$'tür, kökleri $1.1$ ve $0.3$'tür. Dolayısıyla $\rho = 1.1 > 1$ ve $u = (3, 1)$'dir. $0.9 < 1$ ve $0.5 < 1$ olduğundan her tip tek başına tükenirdi, ama birlikte hayatta kalabilirler. 2 tipinden bir bireyin ortalama yalnızca $0.7$ çocuğu vardır ve yine de sonsuz bir soy kurabilir. Yineleme $q_1 = 0.7909$ ve $q_2 = 0.9227$ verir. $(1, 1) M = 1.1 \, (1, 1)$ olduğundan uzun vadede iki tip eşit sıklıktadır.
:::

Son cümle teorinin öteki yarısını kullanır. $\rho > 1$ ve $M$ ilkel ise ve $v > 0$, $vM = \rho v$ ve $v \cdot u = 1$ olan satır vektörü ise, hemen hemen kesin olarak, tek bir rastgele $W \ge 0$ sayısıyla, $Z_n / \rho^n \to W v$'dir. Kesten ve Stigum, $\mathbb{P}(W > 0) > 0$'ın ancak ve ancak bütün $i, j$ için $\mathbb{E}[\xi^{(i)}_j \log^+ \xi^{(i)}_j] < \infty$ ise geçerli olduğunu ispatladı [@kestenstigum1966]. Bunu ispatlamayız.

::: pitfall pit:brp-primitive (İlkel olmayan bir ortalama matrisi)
Çocuk sayıları, ortalamaları $M = \begin{pmatrix} 1.2 & 0.3 \\ 0 & 0.5 \end{pmatrix}$ olan bağımsız Poisson değişkenleri olsun. En büyük özdeğer $1.2 > 1$'dir, ama 2 tipinden bir bireyin yalnızca 2 tipinden çocukları vardır ve ortalamaları $0.5$'tir. Dolayısıyla $q_2 = 1$'dir, oysa $q_1 < 1$'dir. $M$'nin hiçbir kuvvetinin sol alt köşesinde pozitif bir eleman yoktur. $M$ ilkel değilse, tek bir $\rho$ sayısı bütün tipler için belirleyici olmak zorunda değildir.
:::

::: check chk:brp-multitype
1. Tipi 1 olan bir bireyin 2 tipinden tek bir çocuğu vardır ve 2 tipinden bir bireyin 1 tipinden, her biri $\frac12$ olasılıkla, 0 ya da 2 çocuğu vardır. $M$ ilkel midir? Soy tükenir mi?
2. Örnekte hangisi daha büyüktür, $q_1$ mi, $q_2$ mi? Bakmadan önce nedenini verin.
3. $\rho > 1$ için ispat, $u$'nun yalnızca pozitif elemanları olduğunu nerede kullanır?
:::
