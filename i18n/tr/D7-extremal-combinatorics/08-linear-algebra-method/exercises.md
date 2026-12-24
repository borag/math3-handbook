---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/08-linear-algebra-method/exercises.md
source_hash: "8f1390c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ldim-four-clubs {level=1}
Dört kişi, tek sayı kuralına uyan dört kulüp istiyor: her kulübün büyüklüğü tektir ve herhangi iki kulübün ortak üyelerinin sayısı çifttir. Dört kulüpten oluşan bütün listeleri bulun. Kulüplerin sırası önemli değilse kaç liste vardır?
:::

::: exercise exr:ldim-size-one {level=1}
1. $\{1\}, \dots, \{n\}$ ailesi neden tek sayı kuralı için en büyük ailelerden biridir?
2. Hangi $n$ değerleri için bu aile, en büyük olan biricik ailedir?
:::

::: exercise exr:ldim-k5-bicliques {level=1}
1. $K_5$ çizgesinin dört bikliğe, üyelerinden biri $K_{2,2}$ olan bir ayrışımını bulun.
2. $K_5$ çizgesinin dört bikliğe her ayrışımında en az üç yıldız bulunduğunu gösterin. Burada yıldız, bir tarafında tek bir köşe olan bir bikliktir.
:::

::: exercise exr:ldim-pair-points {level=1}
@ex:ldim-pairs içindeki 10 noktayı, yani $e_i + e_j$ noktalarını $n = 4$ için alın.

1. Verilen bir noktaya diğer noktalardan kaçının uzaklığı $\sqrt 2$, kaçının uzaklığı 2'dir?
2. Uzaklığı 2 olan her iki noktayı birleştirin. Hangi iyi bilinen çizgeyi elde edersiniz?
3. Şimdi bir Fano düzleminin yedi doğrusu $\{i, j, k\}$ için $e_i + e_j + e_k$ noktalarını $\mathbb{R}^7$ içinde alın. Hangi uzaklıklar ortaya çıkar?
:::

::: exercise exr:ldim-odd-odd {level=2}
$\mathcal{F}$, $[n]$ kümesinin farklı alt kümelerinden oluşan bir aile olsun; burada $n \ge 1$ olsun, bütün büyüklükler tek olsun ve iki üyenin bütün kesişimleri tek büyüklükte olsun. $\lvert \mathcal{F} \rvert \le 2^{\lfloor (n-1)/2 \rfloor}$ olduğunu ve bu sınıra ulaşıldığını gösterin.

*İpucu.* $v_1, \dots, v_m$, $\mathbb{F}_2$ üzerindeki geliş vektörleri olsun. $v_i + v_1$ vektörlerine bakın, sonra bunların germesine $v_1$ vektörünü ekleyin.
:::

::: exercise exr:ldim-fano {level=2}
1. $\{i, i + 1, i + 3\}$ kümeleri, $i = 1, \dots, 7$ için ve sayılar modulo 7 olarak $[7]$ içinde alındığında, bir Fano düzleminin doğrularıdır. Bunların @thm:ldim-fisher içinde eşitlik verdiğini kontrol edin. Bu kümelerin $7 \times 7$ tablosu $A$ olsun; $\det(A A^{\mathsf T})$ ve $\lvert \det A \rvert$ değerlerini bulun.
2. $[n]$ kümesinin $n$ farklı alt kümesinin aynı $k$ büyüklüğünde olduğunu ve herhangi ikisinin tam $\lambda$ ortak elemanı olduğunu varsayalım; burada $1 \le \lambda < k$ olsun. $[n]$ kümesinin her elemanının bu kümelerden tam $k$ tanesinde bulunduğunu gösterin.
:::

::: exercise exr:ldim-one-distance {level=2}
$\mathbb{R}^n$ içinde, herhangi iki farklı noktasının uzaklığı aynı olan bir nokta kümesinin en çok $n + 1$ noktası olduğunu gösterin. $n + 1$ sayısının mümkün olduğunu gösterin.

*İpucu.* Bir noktayı 0'a taşıyın ve diğerlerinin skaler çarpımlarını hesaplayın.
:::

::: exercise exr:ldim-lines {level=2}
1. Düzlemin, hepsi birden aynı doğru üzerinde bulunmayan $n \ge 3$ noktası verilsin. Bu noktalardan en az ikisini içeren bütün doğruları çizin. En az $n$ doğru bulunduğunu göstermek için @thm:ldim-fisher sonucunu kullanın.
2. Her $n \ge 3$ için tam $n$ doğru veren bir nokta kümesi bulun.
3. Doğruların hangi özelliklerini kullandınız? Sonlu bir kümenin alt kümelerinden oluşan aileler hakkında, ispatı aynı olan bir teorem ifade edin.
:::

::: exercise exr:ldim-two-sizes {level=2}
$f(n, k, L)$, $[n]$ kümesinin $k$ elemanlı alt kümelerinden oluşan ve herhangi iki üyesinin kesişiminin büyüklüğü $L$ içinde olan bir ailenin en büyük büyüklüğü olsun.

1. $n \ge 2$ olmak üzere $f(n, 2, \{0, 1\}) = \binom{n}{2}$ olduğunu, dolayısıyla @thm:ldim-ray-chaudhuri-wilson sonucunun burada kesin olduğunu gösterin.
2. $n \ge k \ge 3$ olsun. $f(n, k, \{k - 2, k - 1\}) \ge \binom{n-k+2}{2}$ olduğunu gösterin.
3. $f(n, 3, \{1, 2\})$ değerini bütün $n \ge 6$ için bulun.
4. $f(7, 3, \{0, 1\}) = 7$ olduğunu gösterin. Teorem ne verir?
:::

::: exercise exr:ldim-sphere {level=2}
1. $X$, $\mathbb{R}^n$ içinde, bütün noktaları ortak bir küre üzerinde olan iki uzaklıklı bir küme olsun. $\lvert X \rvert \le \frac12 n (n + 3)$ olduğunu gösterin.
2. $n = 2$ için eşitliğin sağlandığı bir örnek verin.
3. @ex:ldim-pairs içindeki kümenin bir küre üzerinde olduğunu gösterin. Bu küme sınırdan ne kadar uzaktır?
:::

::: exercise exr:ldim-weak-triangles {level=2}
$n \ge 3$ olsun.

1. $n$ köşeli bir çizgenin ancak ve ancak bağlantılı ise zayıf $K_3$-doygun olduğunu gösterin.
2. Her adım bir ayrıt ekliyorsa, bir ağaçtan $K_n$ çizgesine kaç adımda varılır?
3. Şimdi her turda, turun başında izin verilen bütün ayrıtları ekleyin. $n$ köşeli yol için kaç tur gerekir?
:::

::: exercise exr:ldim-plane {level=2}
1. $P, Q, R, S$, düzlemin noktaları olsun; $PQR$ ve $QRS$ kenarı 1 olan iki eşkenar üçgen olsun ve $P \ne S$ olsun. $PS$ uzaklığı kaçtır? Uzaklığı 1 olan aynı renkte iki noktanın bulunmadığı 3 renkli bir boyamada $P$ ve $S$ noktalarının renkleri nasıldır?
2. Şekli $P$ etrafında, $S$ noktası $S$'ye uzaklığı 1 olan bir $S'$ noktasına gidecek biçimde döndürün. Buradan $\chi(\mathbb{R}^2) \ge 4$ sonucunu çıkarın.
3. @eq:ldim-chi-prime eşitsizliğinin $p = 2$ ile 4'ten büyük bir değer verdiği en küçük $n$ kaçtır?
:::

::: exercise exr:ldim-cube {level=2 compute=true}
1. $\{0, 1\}^5$ küpünün, aralarında yalnızca iki uzaklık ortaya çıkacak biçimde seçilebilecek köşelerinin en büyük sayısını bulan bir program yazın. Bunlar hangi iki uzaklıktır?
2. Bu büyüklükte bir kümeyi sözcüklerle betimleyin ve bu iki uzaklık için daha büyük bir küme bulunmadığını ispatlayın.
3. Bulduğunuz sayıyı @thm:ldim-two-distance ile karşılaştırın. $\{0, 1\}^4$ ve $\{0, 1\}^6$ için ne elde edersiniz?
:::

::: exercise exr:ldim-lean {level=2 lean=true}
1. Lean'de ispatlayın: $\mathbb{F}_2^n$ içindeki herhangi $n + 1$ vektörün, toplamı 0 olan boştan farklı bir alt ailesi vardır. Mathlib'deki `LinearIndependent.fintype_card_le_finrank` sonucunu kullanın.
2. Buradan kulüpler hakkında bir önerme çıkarın: $n$ kişi için $n + 1$ kulüp arasında, her kişi bunların çift sayıda olanında bulunacak biçimde, en az bir tane olmak üzere bazı kulüpler vardır.
:::

::: exercise exr:ldim-nonuniform {level=3}
$L$, en az 0 olan $s$ tam sayıdan oluşan bir küme olsun. $\mathcal{F} = \{A_1, \dots, A_m\}$ de $[n]$ kümesinin herhangi büyüklükteki farklı alt kümelerinden oluşan ve bütün $i \ne j$ için $\lvert A_i \cap A_j \rvert \in L$ koşulunu sağlayan bir aile olsun. Bu alıştırma $m \le \sum_{i=0}^{s} \binom{n}{i}$ olduğunu gösterir.

1. Kümeleri $\lvert A_1 \rvert \le \dots \le \lvert A_m \rvert$ olacak biçimde sıralayın ve $v_i \in \mathbb{R}^n$ geliş vektörleri olsun. $f_i(x) = \prod_l (v_i \cdot x - l)$ tanımını yapın; burada $l$, $L$ kümesinin $l < \lvert A_i \rvert$ koşulunu sağlayan elemanlarını dolaşır. $f_i(v_i) \ne 0$ olduğunu ve $f_i(v_j) = 0$ eşitliğinin $j < i$ için sağlandığını gösterin.
2. $f_1, \dots, f_m$ fonksiyonlarının $\{0, 1\}^n$ üzerindeki fonksiyonlar olarak doğrusal bağımsız olduğunu gösterin.
3. Bütün $f_i$ fonksiyonlarının, $\{0, 1\}^n$ üzerindeki fonksiyonların boyutu en çok $\sum_{i=0}^{s} \binom{n}{i}$ olan bir uzayında bulunduğunu gösterin. (Bu küme üzerinde $x_i^2 = x_i$ olur.)
4. Bütün $n \ge s \ge 0$ için sınıra ulaşıldığını gösterin.
:::

::: exercise exr:ldim-raigorodskii {level=3}
$a > b \ge 0$ ve $n \ge a + b$ olsun. $V$, $\{-1, 0, 1\}^n$ içinde tam $a$ elemanı 1 ve tam $b$ elemanı $-1$ olan bütün vektörlerin kümesi olsun. $p$, $\frac12 (a + 3b) < p \le a + b$ koşulunu sağlayan bir asal olsun.

1. $x \ne y$ koşulunu sağlayan $V$ elemanları için $x \cdot y$ sayısının $a + b$ sayısına modulo $p$ denk olmasının yalnızca $x \cdot y = a + b - p$ ise mümkün olduğunu gösterin. Bu durumda $x$ ile $y$ arasındaki uzaklık nedir?
2. $X \subseteq V$ kümesinde aralarındaki uzaklık bu olan iki vektör bulunmasın. $\lvert X \rvert \le D$ olduğunu gösterin; burada $D$, bütün üsleri $c_i \in \{0, 1, 2\}$ olan ve $\sum_i c_i \le p - 1$ koşulunu sağlayan $y_1^{c_1} \cdots y_n^{c_n}$ tek terimlilerinin sayısıdır. @exr:ldim-nonuniform alıştırmasındaki gibi, $\mathbb{F}_p$ üzerindeki polinomları kullanın.
3. $D \le q^{-(p-1)} (1 + q + q^2)^n$ eşitsizliğinin, $0 < q < 1$ koşulunu sağlayan her gerçek $q$ için doğru olduğunu gösterin.
4. $a \approx 0.3 n$, $b \approx 0.06 n$, $p \approx 0.24 n$ ve $q = 0.23$ alın. $\chi(\mathbb{R}^n) \ge 1.238^n$ eşitsizliğinin bütün büyük $n$ için sağlandığını gösterin.
:::

::: exercise exr:ldim-parts {level=3}
Taban kümesi, sonlu $X_1, \dots, X_q$ kümelerinin ayrık birleşimi olsun; $a_1, \dots, a_q$ ve $b_1, \dots, b_q$ en az 0 olan tam sayılar olsun. $A_i, B_i$ kümeleri, $i = 1, \dots, m$ olmak üzere, $\lvert A_i \cap X_k \rvert = a_k$ ve $\lvert B_i \cap X_k \rvert = b_k$ eşitliklerini bütün $i$ ve $k$ için sağlasın. $A_i \cap B_i = \emptyset$ eşitliğinin bütün $i$ için, $A_i \cap B_j \ne \emptyset$ koşulunun da bütün $i < j$ için sağlandığını varsayalım.

1. $m \le \prod_{k=1}^{q} \binom{a_k + b_k}{a_k}$ olduğunu gösterin. (Her $X_k$ için bir determinant oluşturun ve bunları çarpın.)
2. $M$ ve $N$, $K_{\mu,\nu}$ çizgesinin sırasıyla $\mu$ ve $\nu$ köşeli tarafları olsun; $1 \le s \le \mu$ ve $1 \le t \le \nu$ olsun. Bütün bu köşeler üzerindeki bir $G$ alt çizgesiyle başlayın. Bir adım, $M$ ile $N$ arasında eksik olan ve $K_{s,t}$ çizgesinin $s$ köşesi $M$ içinde, $t$ köşesi $N$ içinde olan bir kopyasını tamamlayan bir ayrıt ekler. Böyle adımların $K_{\mu,\nu}$ çizgesine götürdüğünü varsayalım. $G$ çizgesinde en çok $(\mu - s + 1)(\nu - t + 1)$ ayrıtın eksik olduğunu ve bunun mümkün olduğunu gösterin.
:::

::: exercise exr:ldim-odd-cover {level=3}
$n \ge 2$ olsun ve $(X_1, Y_1), \dots, (X_m, Y_m)$, $K_n$ çizgesinin biklikleri olsun; öyle ki $K_n$ çizgesinin her ayrıtı bunların tek sayıda olanında bulunsun.

1. $J - I$ matrisinin $\mathbb{F}_2$ üzerindeki rankını bulun ve $m \ge \lfloor n/2 \rfloor$ olduğunu gösterin.
2. Şu dört bikliğin $K_8$ çizgesinin her ayrıtını tek sayıda kez örttüğünü kontrol edin: $\{3,4,5\}$ ve $\{6,7,8\}$; $\{1,4,7\}$ ve $\{2,5,8\}$; $\{1,3,8\}$ ve $\{2,4,6\}$; $\{1,5,6\}$ ve $\{2,3,7\}$. Hangi ayrıtlar üç kez örtülür?
3. Madde 1'deki sınıra $n = 3$ için ulaşılmadığını gösterin.
:::

::: exercise exr:ldim-mod-six {level=4 source=grolmusz2000}
@thm:ldim-frankl-wilson, 6 modülü için yanlıştır. Bu yönlendirmeli okuma, $k \equiv 0 \pmod 6$ olmak üzere $k$ elemanlı kümelerden oluşan ve iki üyesinin hiçbir kesişiminin büyüklüğü 6'ya bölünmeyen aileler kurar. $h$ elemanlı bir taban kümesi üzerinde bu ailelerin $\binom{h}{5}$ sayısından fazla üyesi vardır.

1. @thm:ldim-frankl-wilson için verilen ispat, $p = 6$ ve $L = \{1, 2, 3, 4, 5\}$ için nerede başarısız olur?
2. $j \ge 0$ için şunları gösterin: ancak ve ancak $\binom j1$, $\binom j2$, $\binom j4$ sayılarının hepsi çift ise $8 \mid j$ olur; ancak ve ancak $\binom j1$ ve $\binom j3$ sayılarının her ikisi 3'e bölünüyorsa $9 \mid j$ olur.
3. Buradan, 71 değişkenli, tam sayı katsayılı ve derecesi en çok 8 olan öyle bir $Q$ polinomu bulunduğu sonucunu çıkarın ki $x \in \{0, 1\}^{71}$ için $Q(x)$ yalnızca $x = 0$ olduğunda 6'ya bölünsün.
4. $q \ge 2$ için $[q]^{71}$, harfleri $[q]$ kümesinden alınan 71 harfli $w$ kelimelerinin kümesi olsun. $Q(1 - z_1, \dots, 1 - z_{71})$ ifadesini, modulo 6, farklı $z_i$ değişkenlerinin çarpımlarının $\{0, \dots, 5\}$ içindeki katsayılarla bir toplamı olarak yazın. Terimleri kullanarak her $w$ kelimesi için bir $S_w$ kümesi tanımlayın; öyle ki $\lvert S_w \cap S_{w'} \rvert$ bu toplamın değeri olsun; burada $w_i = w'_i$ ise $z_i = 1$, değilse $z_i = 0$ alınır.
5. Büyük $q$ için bunun istediğimiz aile olduğunu gösterin. Sonra daha da büyük aileler elde etmek için değişken sayısının nasıl seçildiğini kaynaktan okuyun.
:::

## Konuşalım

1. Tek sayı kuralı altında 100 kişinin neden en çok 100 kulübü olabileceğini, vektör ve boyut sözcüklerini kullanmadan bir arkadaşınıza açıklayın. Nereye kadar ilerleyebiliyorsunuz?
2. Tek sayı kuralı ile çift sayı kuralı bir sözcükte ayrılır. @thm:ldim-oddtown için verilen ispatın hangi adımı çift sayı kuralında bozulur ve onun yerini ne alır?
3. $\mathbb{R}^{1325}$ içinde bulunan bir küme, çapı daha küçük olan 1326'dan fazla parça gerektiriyor. Bu, uzayı gözünüzde canlandırma biçiminiz hakkında ne söylüyor? Düzlem hakkındaki hangi olgulara yüksek boyutlarda hâlâ güveniyorsunuz?
4. Küçük proje: büyüklükler ve kesişimler için modulo 3 bir kural seçin. $n \le 6$ için en büyük aileleri bir programla bulun, bir formül tahmin edin ve $\mathbb{F}_3$ üzerindeki vektörlerle bir ispat arayın.
