---
title: Çözümler
source: content/D7-extremal-combinatorics/09-polynomial-method/solutions.md
source_hash: "5e8ea780"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:capm-opening
1. İki kartın toplamı 3 modülüne göre $(1, 2, 2, 1)$'dir. Üçüncü kart bunun negatifidir: $(2, 1, 1, 2)$.
2. $\binom{3^n}{2}$ nokta çifti vardır ve her doğru bunların 3 tanesini içerir. Buna göre $\frac{3^n (3^n - 1)}{6}$ doğru vardır. $n = 4$ için bu sayı $\frac{81 \cdot 80}{6} = 1080$'dir.
3. Ortadaki karede $x_1 = x_2 = 0$'dır ve bu karenin büyük noktaları köşelerdir. Üçüncü noktanın $x_1$ ve $x_2$ değerleri aynıdır, bu yüzden aynı karededir. Bir kenar üzerindeki iki köşe için bu nokta o kenarın ortasıdır. Karşılıklı iki köşe için ortadaki 0 noktasıdır.
:::

::: answer chk:capm-nullstellensatz
1. En yüksek derece 3'tür ve hem $x^2 y$ hem $x y^2$ bu derecededir. Buna göre $\lvert S_1 \rvert \ge 3$ ve $\lvert S_2 \rvert \ge 2$ büyüklükleri yeterlidir, $\lvert S_1 \rvert \ge 2$ ve $\lvert S_2 \rvert \ge 3$ de yeterlidir.
2. $w_S(a)$ ağırlıkları her $a - b \ne 0$ farkının tersini gerektirir. İspat ayrıca, derecesi en çok $t$ olan sıfırdan farklı bir polinomun en çok $t$ sıfırı olduğunu kullanır. $\mathbb{Z}_6$ gibi bir halkada her ikisi de geçersiz olabilir.
3. O zaman birinci çarpımın toplam derecesi de $n$'dir ve bu çarpımın $x_1 \cdots x_n$ içeren terimi ikinci çarpımın terimini götürebilir. $x_i = 1$ hiperdüzlemleri için iki çarpım eşittir ve $f = 0$ olur.
:::

::: answer chk:capm-regular-subgraph
1. 7 köşe ve $14 + 1 = 15$ ayrıt vardır. Buna göre 15 değişkenli, 2. dereceden 7 denklemimiz vardır ve $2 \cdot 7 = 14 < 15$'tir.
2. Bir çözümde $x_e = 1$ ve $x_{e'} = 2$ olabilir. O zaman iki ayrıt seçilmiş olduğu hâlde $x_e + x_{e'} = 0$ olur. Kareler, seçilen her ayrıtı 1 olarak sayar.
3. Her köşenin derecesinin 0, 3 ya da 6 olduğu, boş olmayan bir ayrıt kümesi vardır.
:::

::: answer chk:capm-slice-rank
1. Dilim rankı 1'dir. Fonksiyon 0 değildir ve $u = 1$, $g = 1$ ile $u(x) \, g(y, z)$ dilimidir.
2. 0 vektörünün desteği boştur. Sıfırdan farklı bir tek koordinat olması olanaksızdır. $(1, -1, 0)$ vektörünün sıfırdan farklı iki, $(1, 1, -2)$ vektörünün üç koordinatı vardır. Buna göre destekler $\emptyset$, bütün ikililer ve kümenin tamamıdır. Son vektörün sıfırdan farklı $3 > 2 = \dim V$ koordinatı vardır. Demek ki lemma, aşılabilen bir alt sınır verir.
3. $y \ne z$ için bütün $\lambda(x) \, T(x, y, z)$ terimleri 0'dır, bu yüzden $M$ köşegendir. Bu, ikinci olgudur. Birinci olgu $\lambda$'nın desteği üzerinde $M(y, y) = \lambda(y) \, T(y, y, y) \ne 0$ verir, bu yüzden rank büyüktür.
:::

::: answer chk:capm-cap-sets
1. $\lfloor \frac 83 \rfloor = 2$'dir. Buna göre $M(4) = 1 + 4 + 10 = 15$ ve $3M(4) = 45$ olur.
2. Yalnızca birinci eşitsizlikte; orada $T$, $A \times A \times A$'nın köşegeni dışında 0'dır. $A$ bir $x, y, z$ doğrusu içeriyorsa, farklı noktalarla $T(x, y, z) = 1$ olur ve @lem:capm-diagonal uygulanamaz.
3. $3 \cdot 2.7552^{10}$ verir, bu da yaklaşık $75\,600$'dür. Bu sayı $3^{10} = 59\,049$'dan büyüktür, bu yüzden hiçbir şey söylemez. $3M(10) = 15\,579$ sayısı bunun neredeyse beşte biridir.
:::

::: answer chk:capm-sunflowers
1. $\{1\}, \{2\}, \{3\}$ için her nokta bir kümede bulunur, bu yüzden $T = 1 \cdot 1 \cdot 1 = 1$'dir. Bu, çekirdeği boş olan bir ayçiçeğidir. Üç ikili için her nokta tam iki kümede bulunur, bu yüzden $T = 0$'dır ve bunlar bir ayçiçeği değildir.
2. $n + 1$ çarpanı, çünkü yalnızca bir $\mathcal{F}_a$ ailesi vardır.
3. $\mathbb{F}_3$'te $2 - s$ ifadesinin $s = 0, 1, 2, 3$ için değerleri $2, 1, 0, 2$'dir. Yalnızca $s = 2$ değeri 0 verir, bu yüzden $\mathbb{F}_3$ işe yarar. $\mathbb{F}_2$'de $s = 0$ da 0 verir, bu yüzden üç kümenin hepsinin dışında kalan bir nokta $T = 0$ yapar ve ispat geçersiz olur.
:::

::: answer chk:capm-constructions
1. $c(7) \ge c(1) \, c(6) \ge 2 \cdot 112 = 224$. Öteki çarpımlar en çok $9 \cdot 20 = 180$ verir. 10 boyutu için en iyi çarpım $c(4) \, c(6) \ge 20 \cdot 112 = 2240$'tır. $c(5)^2 \ge 45^2 = 2025$ çarpımı daha küçüktür.
2. Bunlar $\mathcal{B}$'nin üçlülerinin tümleyenleridir: $456$, $356$, $246$, $235$, $234$, $145$, $136$, $134$, $126$, $125$.
3. $i = j < k$ durumunda üçüncü kelimenin $i$ yerinde $A_1$'in bir harfi vardır, bu yüzden koşul 1, $A_1$ için kullanılır. $i < j = k$ durumunda birinci kelimenin $j$ yerinde $A_2$'nin bir harfi vardır, bu yüzden koşul $A_2$ için kullanılır. İndislerin her sıralanışı için bunlardan birine ihtiyacımız vardır.
:::

::: answer chk:capm-limits
1. $x_1 + y_1 + z_1$ ve $x_2 + y_2 + z_2$ toplamlarının ikisi de 0'dır. $x_1 + y_1 + z_2$, $x_1 + y_2 + z_1$, $x_2 + y_1 + z_1$, $x_1 + y_2 + z_2$, $x_2 + y_1 + z_2$, $x_2 + y_2 + z_1$ toplamlarının altısı da 0'dan farklıdır. $n = 1$ için $(0, 0, 0)$ ve $(1, 1, 1)$ üçlüleri bir örnektir. Altı karışık toplam 1 ya da 2'dir.
2. $T$ polinomu için $\mathbb{F}_3^n$'nin tamamı üzerinde $r$ dilimlik bir toplam, büyüklüğü $N$ olan her üç renkli toplamsız küme için $N \le r$ verir. @rem:capm-sharp gereğince, büyük $n$ için $2.7^n$'den fazla üçlüsü olan böyle kümeler vardır. Buna göre her gruplama biçimi için $r > 2.7^n$'dir.
3. $c(n)^{1/n} \le 3 \cdot \big( \frac Cn \big)^{1/n}$ verir. $n \to \infty$ iken ikinci çarpan 1'e yakınsar. Buna göre yalnızca 3 limitini elde ederiz.
:::

::: answer chk:capm-computing
1. İki başlangıç noktasından geçen doğruların üçüncü noktaları $(2, 0)$, $(0, 2)$ ve $(2, 2)$'dir. Buna göre $(1, 1)$, $(1, 2)$ ve $(2, 1)$ serbesttir. Bu üç noktanın birinci koordinatları $1, 1, 2$'dir, bu yüzden bir doğru oluşturmazlar. Ama $(1, 1) + (1, 2) + (1, 0) = 0$, $(1, 1) + (2, 1) + (0, 1) = 0$ ve $(1, 2) + (2, 1) + (0, 0) = 0$'dır. Buna göre bunların herhangi ikisi birbirini dışlar ve her biri 4 noktalı bir cap verir.
2. Düzlemin afin grubunun $9 \cdot 48 = 432$ elemanı vardır. Bu grup $(0, e_1, e_2)$ üçlüsünü, bir doğru üzerinde olmayan noktalardan oluşan her sıralı üçlüye tam bir kez gönderir. Böyle her üçlü, 4 noktalı 3 cap içinde bulunur. Bu, bir cap ile içindeki bir sıralı üçlüden oluşan $3 \cdot 432$ ikili verir. Her cap $4 \cdot 3 \cdot 2 = 24$ sıralı üçlü içerir, bu yüzden $\frac{3 \cdot 432}{24} = 54$ cap vardır.
3. Hayır. Sınıfların büyüklükleri $4, 4, 1$ ya da $4, 3, 2$ ya da $3, 3, 3$'tür ve bunlarda sırasıyla $12$, $10$ ya da $9$ çift vardır. $13$ sınıfta $4 \binom 92 = 144$ çifte ihtiyacımız vardır. Sınıf sayıları $9, 0, 4$ alınırsa $108 + 36 = 144$ olur, bu yüzden bir çelişki yoktur.
:::

## Alıştırmalar

::: solution exr:capm-third-card
1. Toplam $(2, 2, 2, 1)$ ve bunun negatifi $(1, 1, 1, 2)$'dir. Koordinatlarda önce $0, 2, 1$, sonra $1, 1, 1$, sonra $2, 0, 1$ ve $1, 0, 2$ okuruz. Her birinde değerlerin ya hepsi eşit ya da hepsi farklıdır.
2. Öteki 80 kartın her biri, verilen kartla birlikte tek bir doğru üzerindedir ve her doğruda iki başka kart vardır. Buna göre 40 doğru vardır.
3. Her koordinatta $0, 1, 2$ değerlerinin her biri 27 kartta görülür. Buna göre 81 noktanın hepsinin toplamı 0'dır. 26 doğrunun toplamı da 0'dır. Dolayısıyla son üç kartın toplamı 0'dır ve bu kartlar farklıdır, bu yüzden bir doğru oluştururlar.
:::

::: solution exr:capm-bowl
Kümenin üç noktasının toplamı 0 olsun; birinci koordinatları $a_1, a_2, a_3$, ikinci koordinatları $b_1, b_2, b_3$ olsun. $\mathbb{F}_3$'ün toplamı 0 olan üç elemanının ya hepsi eşit ya da hepsi farklıdır. Birinci durumda karelerinin toplamı $3a^2 = 0$'dır. İkinci durumda bu toplam $0 + 1 + 1 = 2$'dir. Üçüncü koordinatların toplamı şudur:
$$ (a_1^2 + a_2^2 + a_3^2) + (b_1^2 + b_2^2 + b_3^2) = 0 . $$
Her parantez 0 ya da 2'dir. $0 + 2 = 2$ ve $2 + 2 = 1$ toplamları 0 değildir, bu yüzden her iki parantez de 0'dır. O zaman $a_i$'ler eşittir ve $b_i$'ler eşittir, dolayısıyla üç nokta eşittir. @eq:capm-all-equal gereğince küme bir captir.
:::

::: solution exr:capm-m-three
Derece 0: $1$. Derece 1: $x_1, x_2, x_3$. Derece 2: $x_1^2, x_2^2, x_3^2, x_1 x_2, x_1 x_3, x_2 x_3$. Derece için sınır $\frac{2 \cdot 3}{3} = 2$'dir, bu yüzden $M(3) = 1 + 3 + 6 = 10$ olur.

$\alpha_i \mapsto 2 - \alpha_i$ dönüşümü $k$ derecesini $6 - k$ yapar. Buna göre derecesi en az 4 olan 10 tek terimli de vardır ve derecesi 3 olanların sayısı $27 - 20 = 7$'dir. Bunlar $x_1 x_2 x_3$ ile $i \ne j$ olan altı $x_i^2 x_j$ tek terimlisidir.
:::

::: solution exr:capm-product-rank
$T$, $g(y, z) = v(y) \, w(z)$ ile $u(x) \, g(y, z)$ dilimidir. Buna göre dilim rankı en çok 1'dir ve ancak ve ancak $T = 0$ ise, yani $u, v, w$ fonksiyonlarından biri sıfır fonksiyonu ise 0'dır.

$A = B = C = \{0, 1\}$ olsun ve $T(x, y, z)$, $y = z$ için 1, diğer durumlarda 0 olsun. Bu bir dilimdir. $u(x) \, v(y) \, w(z)$ biçiminde olsaydı, $T(0, 0, 0) = T(0, 1, 1) = 1$ eşitliği $u(0), v(0), w(1) \ne 0$ verirdi, dolayısıyla $T(0, 0, 1) \ne 0$ olurdu. Ama $T(0, 0, 1) = 0$'dır.
:::

::: solution exr:capm-all-functions
1. $e_a(x) = \prod_{i=1}^{n} \big( 1 - (x_i - a_i)^{p-1} \big)$ polinomu. En az bir $i$ için $x_i \ne a_i$ ise bu çarpan $1 - 1 = 0$'dır. $a$ noktasında bütün çarpanlar 1'dir. Her değişkenin üsleri en çok $p - 1$'dir.
2. Bir $g$ fonksiyonu $\sum_a g(a) \, e_a(x)$ ile verilir, bu yüzden en az bir polinom vardır. Üsleri en çok $p - 1$ olan polinomların sayısı $p^{p^n}$'dir, çünkü $p^n$ tek terimli vardır. Fonksiyonların sayısı da $p^{p^n}$'dir. Sonlu bir kümeden aynı büyüklükteki bir kümeye örten bir dönüşüm birebir örtendir. Buna göre her fonksiyon için tek bir polinom vardır.
3. $g$ yalnızca $a$'da 0'dan farklıysa polinomu $g(a) \, e_a(x)$'tir. $-x_i^{p-1}$ terimlerinin çarpımı $\pm g(a) \, x_1^{p-1} \cdots x_n^{p-1}$ tek terimlisini verir. Buna göre toplam derece $n(p-1)$'dir, yani olabilecek en büyük derecedir. Bu, @thm:capm-chevalley ispatındaki ikinci çarpımdır.
:::

::: solution exr:capm-cauchy-davenport
1. $g \in \mathbb{F}_p$ olsun. $A$ ve $\{g - b : b \in B\}$ kümelerinin birlikte $p$'den fazla elemanı vardır. Buna göre ortak bir $a = g - b$ elemanları vardır ve $g = a + b$'dir. Dolayısıyla $\lvert A + B \rvert = p$ olur.
2. $\lvert A \rvert = s + 1$ ve $\lvert B \rvert = t + 1$ olsun; buna göre $s + t = \lvert A \rvert + \lvert B \rvert - 2 \le p - 2$'dir. $\lvert A + B \rvert \le s + t$ olduğunu varsayalım. $A + B \subseteq C$ ve $\lvert C \rvert = s + t$ olan bir $C \subseteq \mathbb{F}_p$ kümesi seçeriz. $f(x, y) = \prod_{c \in C} (x + y - c)$ olsun. Toplam derecesi $s + t$'dir. $x^s y^t$'nin katsayısı $(x + y)^{s+t}$ içindeki katsayıdır, yani $\binom{s+t}{s}$'dir. Bu sayı $(s + t)!$ sayısını böler ve $s + t < p$'dir, bu yüzden $p$ modülüne göre 0 değildir. @thm:capm-nullstellensatz gereğince $f(a, b) \ne 0$ olacak şekilde $a \in A$ ve $b \in B$ vardır. Ama $a + b \in C$ olması $f(a, b) = 0$ verir, bu bir çelişkidir. Buna göre $\lvert A + B \rvert \ge s + t + 1$'dir.

$s + t < p$ olan $\{0, \dots, s\}$ ve $\{0, \dots, t\}$ aralıkları için toplam $\{0, \dots, s + t\}$'dir. Buna göre sınır iyileştirilemez.
:::

::: solution exr:capm-double-cover
Listeden bir hiperdüzlem çıkarırız. 0 dışındaki her köşe hâlâ en az bir kez örtülür ve 0 örtülmez. @thm:capm-cube-cover gereğince kalan $m - 1$ hiperdüzlemin sayısı en az $n$'dir. Teorem yinelenen hiperdüzlemlere izin verir, çünkü ispatı yalnızca çarpımı kullanır. Buna göre $m \ge n + 1$'dir.

$m = n + 1$ için $i = 1, \dots, n$ olmak üzere $x_i = 1$ hiperdüzlemlerini ve $x_1 + \dots + x_n = 1$ hiperdüzlemini alın. İki ya da daha fazla 1'i olan bir köşe, ilk $n$ hiperdüzlemin iki ya da daha fazlasında bulunur. Tek bir 1'i olan bir köşe bunların birinde ve sonuncusunda bulunur. Orijin hiçbirinde bulunmaz. $n = 1$ için liste, iki kez alınan $x_1 = 1$ hiperdüzlemidir.

0 dışındaki her köşenin üç kez örtülmesi gerekiyorsa, aynı argüman yalnızca $m \ge n + 2$ verir. A. Clifton ve H. Huang, $n \ge 2$ için doğru sayının $n + 3$ olduğunu ispatladı [@cliftonhuang2020].
:::

::: solution exr:capm-permutation
1. $S = \{b_1, \dots, b_k\}$ olsun. Bir $s \in S^k$ noktası için $f(s) \ne 0$ olduğunu varsayalım. O zaman $i \ne j$ için $s_i \ne s_j$'dir, bu yüzden bir $\sigma$ permütasyonu için $s_i = b_{\sigma(i)}$ olur. Ayrıca $i \ne j$ için $a_i + s_i \ne a_j + s_j$'dir, bu yüzden toplamlar farklıdır. Buna göre $S^k$'nin $f \ne 0$ olan bir noktasına ihtiyacımız vardır.
2. $\binom k2$ tane $i < j$ ikilisi vardır, bu yüzden $f$'nin toplam derecesi en çok $k(k-1)$'dir. Bu dereceden terimler, $a_i$ ve $a_j$ içermeyen kısımlardan gelir. Buna göre bunlar şu ifadenin terimleridir:
$$ \prod_{i < j} (x_i - x_j)^2 = \Big( \sum_{\pi} \operatorname{sgn}(\pi) \, x_1^{\pi(1)} \cdots x_k^{\pi(k)} \Big)^2 . $$
$x_1^{k-1} \cdots x_k^{k-1}$ terimini, bütün $i$'ler için $\pi'(i) = k - 1 - \pi(i)$ olan $\pi, \pi'$ ikililerinden elde ederiz. Her $\pi$ için böyle tek bir $\pi'$ vardır. Bu, $\pi$'nin ardından $\{0, \dots, k-1\}$ kümesinin sırasını tersine çeviren dönüşümün uygulanmasıdır. Bu dönüşümün $\binom k2$ inversiyonu vardır, bu yüzden $\operatorname{sgn}(\pi') = (-1)^{\binom k2} \operatorname{sgn}(\pi)$ olur. Katsayı $(-1)^{\binom k2} \, k!$'dir ve $k < p$ olduğu için $p$ modülüne göre 0 değildir.

Buna göre $\deg f = k(k-1)$, her üs $t_i = k - 1$ ve $\lvert S \rvert = k > t_i$'dir. @thm:capm-nullstellensatz gereğince nokta vardır.
:::

::: solution exr:capm-line-counts
1. $A$'nın noktalarından oluşan $\binom s2$ çiftin her biri bir doğru üzerindedir ve bu doğrunun üçüncü noktası $A$'da değildir. Buna göre $\binom s2$ doğrunun tam iki noktası vardır. Her nokta $\frac{3^n - 1}{2}$ doğru üzerindedir, bu yüzden $A$'nın bütün doğrulardaki nokta sayılarının toplamı $s \cdot \frac{3^n - 1}{2}$'dir. İki noktalı doğruların katkısı $2 \binom s2 = s(s-1)$'dir. Buna göre $s \cdot \frac{3^n - 1}{2} - s(s-1)$ doğrunun yalnız bir noktası vardır. Öteki doğruların hiç noktası yoktur. Toplam $\frac{3^n(3^n - 1)}{6}$ doğru vardır.
2. 4 boyutunda 1080 doğru vardır ve her noktadan 40 doğru geçer.

| Cap | iki nokta | bir nokta | hiç nokta yok |
| --- | --- | --- | --- |
| çarpım, $s = 16$ | 120 | $640 - 240 = 400$ | 560 |
| 20 nokta | 190 | $800 - 380 = 420$ | 470 |

3. $A$ ve $B$ tam olsun ve $(u, v) \notin A \times B$ olsun. $u \notin A$ ise $a + a' + u = 0$ olan farklı $a, a' \in A$ noktaları vardır, çünkü $A \cup \{u\}$ bir cap değildir. $v \notin B$ ise aynı şekilde $b + b' + v = 0$ olan $b, b' \in B$ vardır. Her ikisi de geçerliyse $(u, v)$, $(a, b)$ ve $(a', b')$ ile bir doğru üzerindedir. $u \in A$ ve $v \notin B$ ise $(u, b)$ ve $(u, b')$ ile bir doğru üzerindedir. $u \notin A$, $v \in B$ durumu aynıdır. Buna göre $A \times B$'ye hiçbir şey eklenemez.

$\{0, 1\} \subseteq \mathbb{F}_3$ kümesi tam bir captir, çünkü $\mathbb{F}_3$ bir doğrudur. Buna göre bütün $\{0, 1\}^n$ kuvvetleri tamdır. $n \ge 3$ için, 3 boyutundaki 9 noktalı bir cap ile $\{0, 1\}^{n-3}$ kümesinin çarpımının $9 \cdot 2^{n-3} > 2^n$ noktası vardır.
:::

::: solution exr:capm-matrix-rank
1. $M$'nin rankı $r$ olsun ve $g_1, \dots, g_r$, $M$'nin satırlarının $B$ üzerindeki fonksiyonlar olarak oluşturduğu uzayın bir tabanı olsun. Her satır bunların bir bileşimidir, bu yüzden $u_i(x)$ katsayılarıyla $M(x, y) = \sum_i u_i(x) \, g_i(y)$ olur. Tersine, $M(x, y) = \sum_{i=1}^{r} u_i(x) \, g_i(y)$ olsun. O zaman her satır $g_1, \dots, g_r$ fonksiyonlarının germesindedir, bu yüzden rank en çok $r$'dir.
2. $M \ne 0$ ise 1, $M = 0$ ise 0'dır. Gerçekten de $T(x, y, z) = 1 \cdot M(x, y)$, $z$'nin sabit 1 fonksiyonuyla üçüncü biçimde bir dilimdir. $M$'nin rankının bir önemi yoktur.
:::

::: solution exr:capm-diagonal-k
@eq:capm-trivial-slices içindeki gibi, dilim rankı en çok $\lvert A \rvert$'dır. Alt sınır için, bütün sonlu $A$ kümeleri için birlikte, $k$ üzerinde tümevarım kullanırız. $k = 2$ için fonksiyon, köşegeninde 0 bulunmayan bir köşegen matristir ve rankı $\lvert A \rvert$'dır.

$k \ge 3$ olsun ve $T$, $r$ dilimin toplamı olsun. Bunların $a$ tanesi $u_i(x_1) \, f_i(x_2, \dots, x_k)$ biçiminde olsun. Öteki $r - a$ dilim $x_2, \dots, x_k$ değişkenlerinden birini ayırır. @lem:capm-support gereğince, bu $a$ tane $u_i$ fonksiyonu için $\sum_x \lambda(x) \, u_i(x) = 0$ olan ve $S$ desteği en az $\lvert A \rvert - a$ elemanlı olan bir $\lambda \in F^A$ vardır. Şöyle tanımlayalım:
$$ T'(x_2, \dots, x_k) = \sum_{x_1 \in A} \lambda(x_1) \, T(x_1, x_2, \dots, x_k) . $$
İlk $a$ dilim 0 verir. Öteki dilimlerin her birinde, örneğin $v(x_2) \, g(x_1, x_3, \dots, x_k)$ diliminde, $x_1$ üzerinden toplam, $v(x_2)$ ile $x_3, \dots, x_k$ değişkenlerinin bir fonksiyonunun çarpımını verir. Bu, $k - 1$ değişken için bir dilimdir. Buna göre $T'$ fonksiyonunun dilim rankı $A^{k-1}$ üzerinde ve $S^{k-1}$ üzerinde de en çok $r - a$'dır. $S^{k-1}$ üzerinde $T'$ fonksiyonu yalnızca ve tam olarak $(y, \dots, y)$ noktalarında 0'dan farklıdır; oradaki değeri $\lambda(y) \, T(y, \dots, y)$'dir. $S$ kümesi için tümevarım hipotezi gereğince dilim rankı $\lvert S \rvert$'dir. Dolayısıyla $\lvert A \rvert - a \le \lvert S \rvert \le r - a$, yani $r \ge \lvert A \rvert$ olur.
:::

::: solution exr:capm-field-five
1. $\mathbb{F}_5$ üzerinde $T(x, y, z) = \prod_{i=1}^{n} \big( 1 - (x_i - 2y_i + z_i)^4 \big)$ olsun. Bu, $x - 2y + z = 0$ ise 1, diğer durumlarda 0'dır. $x = y = z$ için denklem sağlanır. Şimdi $x, y, z \in A$ bir çözüm olsun. Üç noktanın hepsinin birbirinden farklı olduğu doğru değildir. $x = z$ ise $2x = 2y$, dolayısıyla $x = y$'dir. $x = y$ ise $z = 2y - x = x$'tir. $y = z$ ise $x = 2y - z = y$'dir. Buna göre üçü de eşittir ve $T$, $A \times A \times A$ üzerinde yalnızca ve tam olarak köşegende sıfırdan farklıdır. @lem:capm-diagonal gereğince dilim rankı $\lvert A \rvert$'dır. Toplam derece $4n$'dir ve bütün üsler en çok 4'tür. Buna göre @lem:capm-low-degree, $d = 4$ ve $D = 4n$ ile $\lvert A \rvert \le 3 M_5(n)$ verir.
2. $n = 4$ için toplam en çok $\lfloor \frac{16}{3} \rfloor = 5$'tir. Toplamı $k$ olan $\alpha \in \{0, 1, 2, \dots\}^4$ vektörlerinin sayısı $\binom{k+3}{3}$'tür. $k = 0, \dots, 5$ için bu sayılar $1, 4, 10, 20, 35, 56$'dır. $k = 5$ için, bir üssü 5 olan dört vektörü çıkarırız. Buna göre $M_5(4) = 1 + 4 + 10 + 20 + 35 + 52 = 122$ ve $\lvert A \rvert \le 366$'dır. Bu, $5^4 = 625$'ten küçüktür.
:::

::: solution exr:capm-optimum
1. $\log \varphi(u) = \log(1 + u + u^2) - \frac 23 \log u$ fonksiyonunun türevi şudur:
$$ \frac{1 + 2u}{1 + u + u^2} - \frac{2}{3u} = \frac{3u + 6u^2 - 2 - 2u - 2u^2}{3u(1 + u + u^2)} = \frac{4u^2 + u - 2}{3u(1 + u + u^2)} . $$
Pay $u > 0$ için artar. $u = 0$ için $-2$, $u = 1$ için $3$'tür. Buna göre bunların arasında tek bir $u_0$ sıfırı vardır. $\varphi$ fonksiyonu $u_0$'dan önce azalır, ondan sonra artar. Kök $u_0 = \frac{\sqrt{33} - 1}{8} = 0.5930\ldots$ sayısıdır.

2. $u_0^2 = \frac{2 - u_0}{4}$ eşitliğinden $1 + u_0 + u_0^2 = \frac 34 (2 + u_0)$ elde ederiz, bu yüzden şu geçerlidir:
$$ \varphi(u_0)^3 = \frac{(1 + u_0 + u_0^2)^3}{u_0^2} = \frac{27}{64} \cdot \frac{(2 + u_0)^3}{u_0^2} . $$
Sonra $u_0^3 = \frac{2u_0 - u_0^2}{4} = \frac{9u_0 - 2}{16}$'dır. Dolayısıyla şunu buluruz:
$$ (2 + u_0)^3 = 8 + 12 u_0 + 6 u_0^2 + u_0^3 = \frac{174 + 177 u_0}{16} . $$
$w = \frac{1}{u_0}$ olsun. $u_0$ için denklem $2w^2 = w + 4$ hâline gelir, bu yüzden $w = \frac{1 + \sqrt{33}}{4}$'tür. O zaman şu elde edilir:
$$ \frac{(2 + u_0)^3}{u_0^2} = \frac{174 w^2 + 177 w}{16} = \frac{87(w + 4) + 177 w}{16} = \frac{66 w + 87}{4} = \frac{207 + 33 \sqrt{33}}{8} . $$
Buna göre $\varphi(u_0)^3 = \frac{27}{512} \big( 207 + 33 \sqrt{33} \big)$'tür. Küpkök, $2.75510\ldots$ değeriyle, iddia edilen sayıdır.
:::

::: solution exr:capm-other-equations
1. $x_1 = 1$ olan bütün noktaları alın. Bunlar $p^{n-1}$ noktadır. Bunların üçü için toplamın birinci koordinatı 3'tür ve $p \ge 5$ olduğu için bu, $p$ modülüne göre 0 değildir. İspat köşegende geçersiz olur: $x = y = z \ne 0$ için $3x$ toplamı 0 değildir, bu yüzden $T$ fonksiyonu orada 0'dır. Hatta bu $A$ kümesi için $T$, $A \times A \times A$'nın tamamı üzerinde 0'dır ve dilim rankı 0'dır.
2. $x, y, z \in A$ ve $ax + by + cz = 0$ olsun. Noktaların ikisi eşittir. $x = y$ ise $0 = (a + b)x + cz = c(z - x)$, dolayısıyla $z = x$ olur. Öteki iki durum aynıdır. Tersine, $a + b + c = 0$ olduğu için $x = y = z$ bir çözümdür. Buna göre şu fonksiyon
$$ T(x, y, z) = \prod_{i=1}^{n} \big( 1 - (a x_i + b y_i + c z_i)^{p-1} \big) $$
$A \times A \times A$ üzerinde yalnızca ve tam olarak köşegende sıfırdan farklıdır. Toplam derecesi $(p-1)n$'dir ve üsleri en çok $p - 1$'dir. @lem:capm-diagonal ve @lem:capm-low-degree gereğince $\lvert A \rvert \le 3N$'dir; burada $N$, $\lvert \alpha \rvert \le \frac{(p-1)n}{3}$ olan $\alpha \in \{0, \dots, p-1\}^n$ vektörlerinin sayısıdır. @eq:capm-chernoff içindeki gibi, $0 < u \le 1$ için şu geçerlidir:
$$ N \le \psi(u)^n \qquad \text{burada} \qquad \psi(u) = u^{-(p-1)/3} (1 + u + \dots + u^{p-1}) . $$
$\psi(1) = p$'dir. $\log \psi$ fonksiyonunun $u = 1$'deki türevi $-\frac{p-1}{3} + \frac{1 + 2 + \dots + (p-1)}{p} = \frac{p-1}{6} > 0$'dır. Buna göre 1'e yakın en az bir $u < 1$ için $\psi(u) < p$ olur. Yalnızca $p$'ye bağlı olan böyle bir $u$'yu sabit tutalım ve $\theta_p = \psi(u)$ alalım. ($p = 2$ için böyle $a, b, c$ yoktur, çünkü $1 + 1 + 1 \ne 0$'dır.)
:::

::: solution exr:capm-more-values
1. $0, 1, 2$ değerlerini $\mathbb{F}_3$'ün elemanları olarak okuruz. Üç elemanın ya hepsinin eşit ya da hepsinin farklı olması, ancak ve ancak toplamları 0 ise gerçekleşir. Buna göre üç farklı vektör ancak ve ancak bir doğru oluşturuyorsa bir ayçiçeği oluşturur. Dolayısıyla $\mathcal{F}$ bir cap kümesidir ve @thm:capm-ellenberg-gijswijt sınırı verir.
2. Her $i$ koordinatında, $D$ değerin üçünden oluşan bir $R_i$ kümesini düzgün dağılımla ve bağımsız olarak seçin. Sabit bir vektör $\big( \frac 3D \big)^n$ olasılıkla $R_1 \times \dots \times R_n$ içinde bulunur. Buna göre $\mathcal{F}$'nin bu çarpımdaki üyelerinin sayısının beklenen değeri $\lvert \mathcal{F} \rvert \big( \frac 3D \big)^n$'dir ve bir seçimde en az bu kadar üye vardır. Her koordinattaki üç değeri $0, 1, 2$ diye yeniden adlandırırız. Bu, “hepsi eşit” ve “hepsi farklı” özelliklerini korur, bu yüzden çarpımdaki üyeler $D = 3$ için ayçiçeği içermeyen bir aile olur. Madde 1 gereğince bu bir cap kümesidir ve @cor:capm-limit gereğince en çok $2.7552^n$ üyesi vardır. Buna göre $\lvert \mathcal{F} \rvert \big( \frac 3D \big)^n \le 2.7552^n$'dir.
3. $D = 4$ için $\frac 43 \cdot 2.7552 = 3.6736$ elde ederiz, bu yüzden $\lvert \mathcal{F} \rvert \le 3.6736^n$'dir. Aşikâr sınır $D^n$'dir ve ikisinin oranı her $D$ için $\big( \frac{2.7552}{3} \big)^n < 0.9185^n$'dir.
:::

::: solution exr:capm-olson
1. $p$ modülüne göre $(1 + t)^p \equiv 1 + t^p$ denkliğinden, art arda $p$. kuvvet alarak $(1 + t)^q \equiv 1 + t^q$ elde ederiz. $0 \le b < q$ olmak üzere $s - 1 = q\ell + b$ yazın. O zaman $p$ modülüne göre $(1 + t)^{s-1} \equiv (1 + t^q)^{\ell} (1 + t)^b$ olur. $t^q$, $t^{2q}, \dots$ içeren terimlerin $t^{q-1}$'e katkısı yoktur. Buna göre $\binom{s-1}{q-1} \equiv \binom{b}{q-1}$'dir. Bu, $b = q - 1$ için 1 ve $b < q - 1$ için 0'dır. $b = q - 1$ olması da $q$'nun $s$'yi böldüğü anlamına gelir.

2. $x \in \{0, 1\}^m$ için $\prod_j \big( 1 + x_j((1 + t)^{a_j} - 1) \big)$ çarpımı, $s = \sum_j a_j x_j$ olmak üzere $(1 + t)^s$'dir. Bu çarpımda $t^k$'nin katsayısı $E_k(x)$ olsun. Her $(1 + t)^{a_j} - 1$ parantezi $t$ ile bölünür, bu yüzden $t^k$'nin bir teriminde değişkenlerin en çok $k$ tanesi bulunur. Buna göre $E_k$, toplam derecesi en çok $k$ olan bir polinomdur ve $\{0, 1\}^m$ üzerinde $E_k(x) = \binom sk$'dir. Şöyle tanımlayalım:
$$ P(x) = \sum_{k=0}^{q-1} (-1)^{q-1-k} E_k(x) \in \mathbb{F}_p[x_1, \dots, x_m] . $$
Toplam derecesi en çok $q - 1$'dir. Toplam, $(1 + t)^s \cdot (1 + t)^{-1}$ kuvvet serisinde $t^{q-1}$'in katsayısıdır. $s \ge 1$ için bu $\binom{s-1}{q-1}$'dir ve madde 1, istendiği gibi 1 ve 0 değerlerini verir. $s = 0$ olan tek nokta $x = 0$'dır, çünkü bütün $a_j \ge 1$'dir. Orada değer $(-1)^{q-1}$'dir. Bu, tek $q$ için 1'dir. Çift $q$ için $p = 2$ ve $-1 = 1$'dir.

3. Temsilci olarak $a_{ij} \ge 1$ doğal sayılarıyla $g_j = (a_{1j}, \dots, a_{rj})$ yazın. Her $i$ için $P_i$, $q_i$ ve $a_{i1}, \dots, a_{im}$ sayıları için madde 2'deki polinom olsun. O zaman $P = P_1 \cdots P_r$ polinomunun toplam derecesi en çok $\sum_i (q_i - 1) < m$'dir. $\{0, 1\}^m$ üzerinde, $G$'de $\sum_j x_j g_j = 0$ ise 1, diğer durumlarda 0'dır. $g_1, \dots, g_m$ dizisinin boş olmayan hiçbir parçasının toplamının 0 olmadığını varsayalım. O zaman $P$, orijinde 1 ve $\{0, 1\}^m$'nin bütün öteki noktalarında 0'dır. Buna göre şu polinom
$$ f(x) = P(x) - \prod_{j=1}^{m} (1 - x_j) $$
$\{0, 1\}^m$'nin tamamı üzerinde 0'dır. Ama toplam derecesi $m$'dir ve $x_1 \cdots x_m$'nin katsayısı $-(-1)^m \ne 0$'dır. @thm:capm-nullstellensatz gereğince, $t_j = 1$ ve $S_j = \{0, 1\}$ ile, bu olanaksızdır.

4. Çizgenin $n$ köşesi ve $m$ ayrıtı olsun. Ortalama derece $\frac{2m}{n} > 2q - 2$'dir, bu yüzden $m > n(q-1)$'dir. Her köşe için bir koordinat olmak üzere $G = \mathbb{Z}_q^n$ olsun. $v$'den $v'$ köşesine giden $e$ ayrıtı için $g_e$'nin $v$ ve $v'$ yerlerindeki elemanı 1, diğer yerlerdeki elemanı 0 olsun. Madde 3 gereğince $\sum_{e \in H} g_e = 0$ olan, boş olmayan bir $H$ ayrıt kümesi vardır. Buna göre her köşenin $H$ içindeki derecesi $q$ ile bölünür. Bu derece en çok $2q - 1$'dir, bu yüzden 0 ya da $q$'dur. $H$'nin ayrıtları ve bunların uçlarındaki köşeler $q$-düzenli bir alt çizge oluşturur.
:::

::: solution exr:capm-dimension-four
1. Üç paralel $a \cdot x = 0, 1, 2$ hiperdüzleminden oluşan bir sınıf, bir $a, -a \ne 0$ vektör çiftine karşılık gelir. Buna göre $\frac{81 - 1}{2} = 40$ sınıf vardır. $x \ne y$ noktaları, $a \cdot (x - y) = 0$ ise sınıfın ortak bir hiperdüzlemindedir. Bu denklemin $27 - 1 = 26$ tane $a \ne 0$ çözümü vardır, bu yüzden bu durum 13 sınıfta gerçekleşir. Bir capin üç $x, y, z$ noktası bir doğru üzerinde değildir, bu yüzden $y - x$ ve $z - x$ doğrusal bağımsızdır. $a \cdot (y - x) = a \cdot (z - x) = 0$ denklemlerinin $9 - 1 = 8$ tane $a \ne 0$ çözümü vardır, bu yüzden üç nokta 4 sınıfta ortak bir hiperdüzlemdedir. Toplamlar $13 \cdot 210 = 2730$ ve $4 \cdot 1330 = 5320$'dir.

2. Bir hiperdüzlem $\mathbb{F}_3^3$'ün bir kopyasıdır, bu yüzden $A$'nın en çok $c(3) = 9$ noktasını içerir (@prop:capm-small-caps). Her biri en çok 9 olan ve toplamı 21 olan üç sayı tablodadır.

| Noktalar | $P$ | $T$ | $3T - 16P$ |
| --- | --- | --- | --- |
| $9, 9, 3$ | 75 | 169 | $-693$ |
| $9, 8, 4$ | 70 | 144 | $-688$ |
| $9, 7, 5$ | 67 | 129 | $-685$ |
| $9, 6, 6$ | 66 | 124 | $-684$ |
| $8, 8, 5$ | 66 | 122 | $-690$ |
| $8, 7, 6$ | 64 | 111 | $-691$ |
| $7, 7, 7$ | 63 | 105 | $-693$ |

3. Madde 1 gereğince $3T - 16P$'nin 40 sınıfın tamamı üzerinden toplamı $3 \cdot 5320 - 16 \cdot 2730 = -27720 = 40 \cdot (-693)$'tür. Hiçbir sınıfın değeri $-693$'ten küçük değildir. Buna göre her sınıfın değeri tam olarak budur ve sayıları $9, 9, 3$ ya da $7, 7, 7$'dir. $h$ sınıf birinci türden olsun. $P$'nin toplamı şudur:
$$ 75h + 63(40 - h) = 2520 + 12h = 2730 . $$
Buna göre $12h = 210$'dur, ama 210, 12 ile bölünmez. Bu bir çelişkidir. 21'den fazla noktası olan bir cap, 21 noktalı bir cap içerir, bu yüzden $c(4) \le 20$'dir.
:::

::: solution exr:capm-compute-m
@sec:capm-computing kısmındaki program $(1 + t + t^2)^n$'nin katsayılarını verir ve $M(n)$, derecesi en çok $\lfloor \frac{2n}{3} \rfloor$ olanların toplamıdır.

1. $M(100) = 8845969200673059603962232596619425062261020$, 43 basamaklı bir sayıdır. Kökü, tablodaki gibi $2.68823\ldots$ sayısıdır.
2. $n = 4, 7, 10, \dots, 100$ için, yani tam olarak $3k + 1$ biçimindeki $n \ge 4$ sayıları için. $\lfloor \frac{2n}{3} \rfloor$ derece sınırı hem $n = 3k$ hem $n = 3k + 1$ için $2k$'dir. Ortalama derece $n$, 1 artar ama sınır artmaz. Buna göre izin verilen dereceler ortalamanın daha da altında kalır ve kök azalır. Öteki iki adımda sınır 1 artar.
3. Bu sayı $n = 45$'tir; orada $3M(n)$, $3^n$'nin yüzde $1.15$'idir. $46 \le n \le 100$ için program yüzde birin altında paylar bulur. $n > 100$ için payın $3 \cdot \big( \frac{2.7552}{3} \big)^n$ sınırı $0.001$'in altındadır.
:::

::: solution exr:capm-lean
Düzlemin bir alt kümesi, her nokta için bir tane olmak üzere dokuz doğruluk değerinin seçimidir. Birinci teorem `decide +kernel` ile $2^9 = 512$ seçimin hepsini gözden geçirir: 5 noktalı bir seçim 12 doğrudan birini içerir. İkinci teorem $s$'nin büyüklüğünü dokuz nokta üzerinden bir toplam olarak yazar ve doğruyu cevaptan okur. Son teorem, tanım gereği `Fin 3` olan `ZMod 3` tipine geri döner.

```lean
/-- The check of the 512 subsets of the plane, with one variable for each of the 9 points. -/
theorem five_check : ∀ a b c d e f g h i : Bool,
    (a.toNat + b.toNat + c.toNat) + (d.toNat + e.toNat + f.toNat) +
      (g.toNat + h.toNat + i.toNat) = 5 →
    (a && b && c) || (d && e && f) || (g && h && i) ||
    (a && d && g) || (b && e && h) || (c && f && i) ||
    (a && e && i) || (b && f && g) || (c && d && h) ||
    (a && f && h) || (b && d && i) || (c && e && g) := by
  decide +kernel

/-- Five points contain a line. Here the coordinates have the type `Fin 3`. -/
theorem five_points_fin (s : Finset (Fin 3 × Fin 3)) (h : s.card = 5) :
    ∃ x ∈ s, ∃ y ∈ s, ∃ z ∈ s,
      x ≠ y ∧ y ≠ z ∧ x ≠ z ∧ x + y + z = 0 := by
  have hs : ∑ p, (decide (p ∈ s)).toNat = 5 := by
    have e (p : Fin 3 × Fin 3) : (decide (p ∈ s)).toNat = if p ∈ s then 1 else 0 := by
      by_cases hp : p ∈ s <;> simp [hp]
    simp [e, h]
  simp only [Fintype.sum_prod_type, Fin.sum_univ_three] at hs
  have ht := five_check _ _ _ _ _ _ _ _ _ hs
  simp only [Bool.or_eq_true, Bool.and_eq_true, decide_eq_true_eq] at ht
  rcases ht with (((((((((((k | k) | k) | k) | k) | k) | k) | k) | k) | k) | k) | k) <;>
    exact ⟨_, k.1.1, _, k.1.2, _, k.2, by decide⟩

/-- Five points of the plane over the field with 3 elements contain a line. -/
theorem five_points (s : Finset (ZMod 3 × ZMod 3)) (h : s.card = 5) :
    ∃ x ∈ s, ∃ y ∈ s, ∃ z ∈ s,
      x ≠ y ∧ y ≠ z ∧ x ≠ z ∧ x + y + z = 0 :=
  five_points_fin s h
```
:::
