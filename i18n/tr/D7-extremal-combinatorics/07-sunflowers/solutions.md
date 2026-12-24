---
title: Çözümler
source: content/D7-extremal-combinatorics/07-sunflowers/solutions.md
source_hash: "c4d309b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sunf-opening
1. $12$, $15$, $13$ ayrıtları 1 noktasını paylaşır ve başka ortak noktaları yoktur. Ortak noktası 3 olan $13$, $23$, $34$ ayrıtları başka bir cevaptır.
2. $\{1, 2\}$, $\{1, 3\}$ ve $\{1\}$ kümelerinin ikişerli kesişimleri $\{1\}$ kümesidir. $\{1\}$ kümesi çekirdeğin kendisidir ve taç yaprağı boştur. Boş küme her kümeyle ayrıktır, bu yüzden bir boş taç yaprağa izin verilir.
3. Yeni kümelerden üçünün ikişerli kesişimleri eşit ve $K$ olsaydı, eski üyelerin ikişerli kesişimleri $K \cup \{x\}$ olurdu. Yeni kümeler birbirinden farklıdır ve $w - 1$ noktalıdır, bu yüzden sayıları en çok $f_3(w - 1)$ olur.
:::

::: answer chk:sunf-lower
1. 5'i yazmanın en iyi yolu $2 + 3$ toplamıdır ve $6 \cdot 20 = 120$ üye verir. Diğer yollar en çok $2 \cdot 2 \cdot 20 = 80$ üye verir.
2. Bir kopyanın iki üyesi ayrıksa çekirdek boş olabilir ve ayçiçeğinin diğer üyeleri başka kopyalarda bulunabilir. $r = 3$ ve $\mathcal{F} = \{12, 34\}$ olsun. Bu ailenin yalnızca iki üyesi vardır, bu yüzden üç taç yapraklı bir ayçiçeği içermez. İki kopya, ikişerli ayrık dört ikilidir ve bunların üçü bir ayçiçeğidir.
3. Evet, çünkü birinci üçgendeki kısımlar zaten kesişir. Çarpımın $9$ üyesi, iki kopyasının ise 18 üyesi vardır. Bu, @ex:sunf-thirty-six içindeki 36'dan azdır.
:::

::: answer chk:sunf-spread
1. Bir nokta 45 ikiliden 9'unda bulunur, bu da $\frac 15$ paydır. Bir ikili bir üyede bulunur, bu da $\frac{1}{45} \le \frac{1}{25}$ paydır. Daha büyük kümeler hiçbir üyede bulunmaz. Demek ki aile ancak ve ancak $\tau \ge \frac 15$ ise $\tau$-yayılmıştır.
2. $\kappa = 1$ için $S$ kümesi 9 üyenin hepsinde bulunmalıdır. Hiçbir nokta böyle değildir, bu yüzden $S = \emptyset$. Bağ, ailenin kendisidir ve her aile gibi 1-yayılmıştır.
3. Adım 2'de, $\emptyset \notin \mathcal{U}$ koşulu @eq:sunf-fknp için gereklidir. Adım 4'te ayrık parçalardaki üyeler, boş olmadıkları için birbirinden farklıdır.
:::

::: answer chk:sunf-history
1. $b_3(2047) = 96 \cdot 11 = 1056$ ve $b_3(2048) = 96 \cdot 12 = 1152$. Sınır $1056^{2047}$ değerinden $1152^{2048}$ değerine, $1152 \cdot (\frac{12}{11})^{2047}$ çarpanıyla değişir. Bu çarpan yaklaşık $10^{80}$ kadardır.
2. $(w!)^{1/w}$, $1, \dots, w$ sayılarının geometrik ortalamasıdır. Sonraki sayı olan $w + 1$ bu ortalamadan büyüktür, bu yüzden yeni ortalama daha büyüktür.
3. $w = 100$ için $b_3 = 672 > 2^9$ olur. Bu yüzden yeni sınır $2^{900}$ sayısından büyüktür ve hiçbir şey söylemez. Ama $a_3(100) = 75.99 < 2^7$ olur. Bu yüzden Erdős ve Rado'nun sınırı $2^{700}$ sayısından küçüktür ve bir ayçiçeği verir.
:::

::: answer chk:sunf-delta-systems
1. $S = 3! \cdot 3^3 = 162$, bu yüzden $n_0(3, 2) = 2 + 1 + 1 \cdot 162 = 165$.
2. Örneğin $\{1, 2\}$, $\{1, 3\}$, $\{1, 4\}$ ikilileri, $k + 1 = 3$ taç yapraklı ve çekirdeği $\{1\}$ olan bir ayçiçeğidir. Onların yerine $\{1\}$ kümesini koyarız. Bundan sonra taban, $t = 1$ noktalı bir küme olan $\{1\}$ kümesini içerir, bu yüzden ispat Adım 2 ile biter. (Daha sonraki ayçiçekleri $\{1\}$ kümesini boş taç yapraklı bir üye olarak içerebilir ve o zaman $\{1\}$ çekirdek olarak geri konur.)
3. Adım 1'de @lem:sunf-kernel için $\lvert C \rvert < k + 1$ gerekir. Adım 3'te $j$ üzerinden toplam $k$'de durur.
:::

::: answer chk:sunf-cube
1. $\emptyset$, $\{1\}$, $\{1, 2\}$ ailesinin ikişerli kesişimleri $\emptyset$, $\emptyset$ ve $\{1\}$ kümeleridir. Dört alt kümenin tamamından oluşan aile $\emptyset$, $\{1\}$, $\{2\}$ kümelerini içerir ve bunlar çekirdeği $\emptyset$ olan bir ayçiçeği oluşturur.
2. $c = \frac{1}{60}$, bu yüzden sınır $4 \cdot 2^{59n/60}$ olur. Bu sınır, $\frac{n}{60} > 2$ ise, yani $n > 120$ için $2^n$ sayısından küçüktür.
3. Adım 1. $a - w$ noktalı bir $S$ kümesi için $A \setminus S$ kümelerinin $w$ noktalı olmasının tek nedeni, bütün $A \in \mathcal{F}_a$ kümelerinin $a$ noktalı olmasıdır.
:::

::: answer chk:sunf-entropy
1. $H(X) = \log_2 6 = 2.585$ ve $H(Y) = 1$. $Y$ verildiğinde üç değer aynı olasılığa sahiptir, bu yüzden $H(X \mid Y) = \log_2 3 = 1.585$. Zincir kuralı $(X, Y)$ için geçerlidir, çünkü $X$, $Y$'yi belirler ve $H(X, Y) = H(X)$ olur.
2. Bütün $H(X \mid Y = y)$ entropileri 0 olmalıdır. Kural 1 gereğince bu, olasılığı pozitif olan her $y$ için, $Y = y$ verildiğinde $X$'in sabit olduğu anlamına gelir. Demek ki $X$, 0 olasılık farkıyla, $Y$'nin bir fonksiyonudur.
3. @prop:sunf-entropy-count gereğince $h(p_1) + \dots + h(p_n) \ge \frac n2$. Demek ki en az bir $i$ için $h(p_i) \ge \frac 12$ olur. $h$, $[0, \frac 12]$ üzerinde artan olduğundan ve $h(0.11) < 0.5$ olduğundan $p_i > 0.11$ elde ederiz.
:::

::: answer chk:sunf-union-closed
1. Evet. Farklı iki üyenin birleşimi olarak yalnızca $\{1, 2, 3, 4\}$ ortaya çıkar. Her nokta üç üyenin ikisinde bulunur, bu yüzden bütün sıklıklar $\frac 23$ olur.
2. Yalnızca sonda, $H(U) \le \log_2 \lvert \mathcal{F} \rvert$ için. $U = A \cup B$ değişkeninin bütün değerleri $\mathcal{F}$'nin üyesi olmalıdır.
3. Boş olmayan bir üye varsa $p \ge \psi$ olur ve böylece bütün noktaların sıklığı en az $\psi$ olur. $\mathcal{F} = \{\emptyset\}$ için üyelerde hiç nokta yoktur ve $p = 0$ olur.
:::

::: answer chk:sunf-computing
1. Adım 2, $12$ ikilisini alır. Diğer $13$, $14$ ve $25$ ikilileri onunla kesişir. Demek ki $U = \{1, 2\}$. 1 noktası üç üyede, 2 noktası iki üyede bulunur, bu yüzden $x = 1$. $\{2\}$, $\{3\}$, $\{4\}$ bağının üç ayrık üyesi vardır ve sonuç $12$, $13$, $14$ olur.
2. En büyük ailelerin tamamını da sayar. Sayılar eşitse dal, aynı büyüklükte başka bir aile içerebilir.
3. 8 kümeden bir ya da daha fazlasını seçmenin $2^8 - 1 = 255$ yolu vardır. $p = 0.5$ için bir nokta, kümelerden $j$ tanesinin birleşiminde $2^{-j}$ olasılıkla eksiktir. Bu yüzden çok sayıda kümenin birleşimlerinin büyük bölümü $[12]$'ye eşittir ya da yalnızca bir veya iki noktası eksiktir ve 255 birleşimin birçoğu birbirine eşittir.
:::

## Alıştırmalar

::: solution exr:sunf-eight-triples
2 noktası $124$, $236$, $257$, $237$ üyelerinde bulunur. Bunların diğer noktaları $14$, $36$, $57$, $37$ olur ve ilk üçü ayrıktır. Demek ki $124$, $236$, $257$, çekirdeği $\{2\}$ olan bir ayçiçeğidir.

3 noktası $135$, $236$, $346$, $237$ üyelerinde bulunur ve diğer noktalar $15$, $26$, $46$, $27$ olur. Burada $15$, $46$, $27$ ayrıktır, bu yüzden $135$, $346$, $237$, çekirdeği $\{3\}$ olan bir ayçiçeğidir. Problem yalnızca iki tane olduğunu söylüyor, bu yüzden hepsi bunlardır.
:::

::: solution exr:sunf-two-petals
1. Üst sınır $w! \cdot 1^w = w!$ olur ve blok ailesinin $1^w = 1$ üyesi vardır. Gerçek değer $f_2(w) = 1$ olur, bu yüzden burada alt sınır kesindir.
2. Bir. Herhangi bir büyüklükteki farklı iki kümenin yalnızca bir ikişerli kesişimi vardır, bu yüzden iki taç yapraklı bir ayçiçeği oluştururlar.
3. Çekirdeği $\binom nk$ yolla seçin, sonra her biri $w - k$ noktalı iki ayrık taç yaprağı sıra gözetmeden seçin. Sayı $\frac 12 \binom nk \binom{n-k}{w-k} \binom{n-w}{w-k}$ olur. $n \ge 2w - k$ koşulu, her iki taç yaprak için de yer olduğunu söyler.
:::

::: solution exr:sunf-four-values
Dört değerin hepsi aynı olasılığa sahiptir, bu yüzden $H(A) = \log_2 4 = 2$.

$\mathbb{P}(A_1 = 1) = \frac 34$ olduğundan $H(A_1) = h(\frac 34) = 0.811$ olur. $A_1 = 0$ ise $A_2 = 0$ olur. $A_1 = 1$ ise $\frac 23$ olasılıkla $A_2 = 1$ olur. Demek ki $H(A_2 \mid A_1) = \frac 34 h(\frac 23) = 0.689$. Olasılığı $\frac 12$ olan $A_2 = 1$ durumunda $A_3$ hilesiz bir paradır. $A_2 = 0$ ise $A_3 = 0$ olur. Demek ki $H(A_3 \mid A_1, A_2) = \frac 12$. Toplam $0.811 + 0.689 + 0.5 = 2.000$ olur.

$H(A_2) = h(\frac 12) = 1$ değeri, Kural 3'ün söylediği gibi, $H(A_2 \mid A_1)$ değerinden büyüktür.
:::

::: solution exr:sunf-one-or-two
$A$, 1'i ya da 2'yi içeriyorsa $A \cup B$ de içerir. Demek ki aile birleşime kapalıdır. $[n]$'nin bir alt kümesi, ancak ve ancak ne 1'i ne de 2'yi içeriyorsa üye değildir. Demek ki $2^n - 2^{n-2} = 3 \cdot 2^{n-2}$ üye vardır. 1 noktası $2^{n-1}$ alt kümede bulunur ve bunların hepsi üyedir. Sıklığı $\frac{2^{n-1}}{3 \cdot 2^{n-2}} = \frac 23$ olur ve aynısı 2 için de geçerlidir. Bir $i \ge 3$ noktası her türden alt kümelerin yarısında, yani $3 \cdot 2^{n-3}$ üyede bulunur ve sıklığı $\frac 12$ olur.
:::

::: solution exr:sunf-pairs-four
Dört taç yapraklı ayçiçeği içermeyen bir ikililer ailesi, hiçbir dört ayrıtın bir köşeyi paylaşmadığı ve hiçbir dört ayrıtın ikişerli ayrık olmadığı bir çizgedir.

1. Köşeleri bu sırayla $1, \dots, 7$ olan bir döngü ve ek olarak $15$, $26$, $37$ ayrıtlarını alın. Derecesi 2 olan 4 köşesi dışında dereceler 3'tür. Demek ki $\frac{6 \cdot 3 + 2}{2} = 10$ ayrıt vardır. Dört ayrık ayrıt için 8 köşe gerekirdi. İkinci aile için dört köşeli bir tam çizge alın ve bir ayrıtın ortasına yeni bir köşe koyun. Bu çizgenin 5 köşesi, 7 ayrıtı vardır ve en büyük derecesi 3'tür. Ayrık bir üçgen ekleyin. En çok $2 + 1 = 3$ ayrık ayrıt vardır ve 10 ayrıt vardır.
2. $\nu \le 3$, ikişerli ayrık ayrıtların en büyük sayısı olsun ve $S$, @thm:gmat-tutte-berge içindeki minimuma ulaşılan bir küme olsun. $G - S$'nin bileşenleri $C_1, \dots, C_q$ olsun ve $s_i = \lfloor \frac{\lvert C_i \rvert}{2} \rfloor$ koyalım. Köşe sayısı $\lvert S \rvert + \sum \lvert C_i \rvert$ olur ve $\lvert C_i \rvert = 2s_i$ ya da $2s_i + 1$ olur; $2 s_i + 1$ durumu ancak ve ancak bileşen tek ise ortaya çıkar. Demek ki formül şunu söyler:
$$ \nu = \lvert S \rvert + s_1 + \dots + s_q . $$
En çok $3 \lvert S \rvert$ ayrıt $S$ ile kesişir. $s_i = 0$ olan bir bileşenin ayrıtı yoktur. $s_i = 1$ ise en çok 3 köşesi ve 3 ayrıtı vardır. $s_i = 2$ ise en çok 5 köşesi, bu yüzden en çok $\lfloor \frac{15}{2} \rfloor = 7$ ayrıtı vardır. $s_i = 3$ ise en çok 7 köşesi ve en çok $\lfloor \frac{21}{2} \rfloor = 10$ ayrıtı vardır. Bir $s_i = 3$ ise $S$ boştur, diğer bütün $s_j$ sayıları 0'dır ve en çok 10 ayrıt vardır. Bir $s_i = 2$ ise toplamın geri kalanı en çok 1'dir ve en çok 3 ayrıt verir, bu yüzden en çok $7 + 3 = 10$ ayrıt vardır. Diğer durumlarda en çok $3 \nu \le 9$ ayrıt vardır.
:::

::: solution exr:sunf-disjoint-spread
1. Boş olmayan bir $T$ kümesi en çok bir üyede bulunur ve ancak ve ancak bir üyenin alt kümesi ise bir üyede bulunur. Demek ki koşul, $j = 1, \dots, w$ için $\frac 1m \le \tau^j$ olmasıdır. $\tau \le 1$ ise en güçlü koşul $j = w$ için olandır. Demek ki en küçük $\tau$, $m^{-1/w}$ olur.
2. $\mathcal{H}$'nin ikişerli ayrık üyelerini, mümkün olduğu sürece, birbiri ardına seçin ve bunun $s \le r - 1$ üyeyle bittiğini varsayın. Bunların $U$ birleşiminin en çok $(r-1)w$ noktası vardır ve $\mathcal{H}$'nin her üyesi $U$ ile kesişir. Ama her nokta, üyelerin en çok $\frac 1\kappa$ payında bulunur. Demek ki üyelerin en çok $\frac{(r-1)w}{\kappa} < 1$ payı $U$ ile kesişir ve bu bir çelişkidir.
3. $w$-düzgün bir ailenin $((r-1)w)^w$ sayısından fazla üyesi olduğunu varsayalım. Aileyi sonlu alabiliriz. Eşitsizlik kesin olduğundan, en az bir $\kappa > (r-1)w$ için ailenin $\kappa^w$ sayısından da fazla üyesi vardır. @lem:sunf-spread-link gereğince ailenin, kümeleri $w' = w - \lvert S \rvert \ge 1$ büyüklüğünde olan $\frac 1\kappa$-yayılmış bir $\mathcal{F}_S$ bağı vardır. $\kappa > (r-1)w \ge (r-1)w'$ olduğundan madde 2, bağın $r$ ayrık üyesini verir. Bunlar $S$ ile birlikte bir ayçiçeğidir. $(r-1)^w w^w$ sınırı, $(r-1)^w w!$ sınırından $e^w$ sayısından küçük bir çarpan kadar büyüktür. Bunun nedeni, bir noktanın bağlarının daha küçük kümelerden oluşmasıdır ve Erdős ile Rado'nun ispatı bunu kullanır.
:::

::: solution exr:sunf-threshold-two
1. $r = 2$ için kökler $a_2(w) = (w!)^{1/w} > \frac we$ ve $b_2(w) = 64 (\lfloor \log_2 w \rfloor + 1)$ olur. $1024 \le w \le 2047$ için $b_2(w) = 704$ olur ve $w \ge 1914$ için $\frac we > 704$ olur, çünkü $704 e = 1913.6\ldots$ olur. $2048 \le w \le 4095$ için $b_2(w) = 768$ ve $768 e = 2087.6\ldots$ olur. Demek ki bu aralıkta yeni sınır $w \ge 2088$ için daha küçüktür. $j \ge 12$ olmak üzere $2^j \le w < 2^{j+1}$ için şu geçerlidir:
$$ \frac{a_2(w)}{b_2(w)} > \frac{2^j}{64 \, e \, (j + 1)} \ge \frac{4096}{64 \cdot 13 \, e} > 1.8 , $$
çünkü $\frac{2^j}{j+1}$, $j$ ile artar.
2. `Crossings(2, 4096)` fonksiyonu 1909, 2048 ve 2083 verir. Demek ki yeni sınır $1909 \le w \le 2047$ için ve $w \ge 2083$ için daha küçüktür.
3. Bütün $w$ için $f_2(w) = 1$ olur. Her iki sınır da gerçek değerden uzaktır. Bir üst sınırın başka bir üst sınırdan daha iyi olması, gerçek değere ne kadar yakın olduğu hakkında hiçbir şey söylemez.
:::

::: solution exr:sunf-lower-twelve
1. Bloklar $2^{12} = 4096$ küme verir. 6 ikilili altı çarpan $6^6 = 46656$, 20 üçlülü dört çarpan $20^4 = 160000$ verir. Üst sınır $12! \cdot 2^{12} = 1.96 \cdot 10^{12}$ olur.
2. $s \in \{0, 1, 2\}$ olmak üzere $w = 3q + s$ yazın. @eq:sunf-product gereğince $f_3(w) \ge 20^q f_3(s) = 20^{w/3} \cdot \frac{f_3(s)}{20^{s/3}}$. Son çarpan $s = 0$ için 1, $\frac{2}{2.7144\ldots} = 0.736\ldots$ ($s = 1$ için) ve $\frac{6}{7.368\ldots} = 0.814\ldots$ ($s = 2$ için) olur.
3. Çift $w$ için $f_4(w) \ge 10^{w/2} = (\sqrt{10})^w$ elde ederiz ve $\sqrt{10} = 3.162\ldots > 3$ olur.
:::

::: solution exr:sunf-small-member
1. $A \mapsto A \cup \{a\}$ dönüşümü, $a$'yı içermeyen üyeleri $a$'yı içeren üyelere götürür ve onlar üzerinde birebirdir. Demek ki üyelerin en az yarısı $a$'yı içerir.
2. $N_0$, $N_a$, $N_b$, $N_{ab}$, sırasıyla $A \cap \{a, b\}$ kesişimi $\emptyset$, $\{a\}$, $\{b\}$, $\{a, b\}$ olan $A$ üyelerinin sayıları olsun. $A \mapsto A \cup \{a, b\}$ dönüşümü birinci türden üyeleri birebir olarak son türden üyelere götürür, bu yüzden $N_0 \le N_{ab}$. $a$'yı içeren üyelerin sayısı ile $b$'yi içeren üyelerin sayısının toplamı şudur:
$$ (N_a + N_{ab}) + (N_b + N_{ab}) \ge N_a + N_b + N_{ab} + N_0 = \lvert \mathcal{F} \rvert . $$
Demek ki iki sayıdan biri en az $\frac 12 \lvert \mathcal{F} \rvert$ olur.
:::

::: solution exr:sunf-union-entropy
$A_1, \dots, A_n$ değişkenleri bağımsızdır. Zincir kuralı ve Kural 3'teki eşitlik gereğince $H(A) = n \, h(p)$. Bir nokta $A \cup B$'de $(1-p)^2$ olasılıkla, farklı noktalar için bağımsız olarak, eksiktir. Demek ki $H(A \cup B) = n \, h((1-p)^2)$.

$h$ fonksiyonu $\frac 12$ etrafında simetriktir ve $[0, \frac 12]$ üzerinde artandır. Demek ki $h(u) > h(p)$, ancak ve ancak $u$ kesin olarak $p$ ile $1 - p$ arasında ise geçerlidir. $u = (1-p)^2$ olsun. O zaman $u < 1 - p$ olur. $p \ge \frac 12$ ise $u < 1 - p \le p$ olur ve koşul sağlanmaz. $p < \frac 12$ ise koşul $(1-p)^2 > p$, yani $p^2 - 3p + 1 > 0$ olur. Bu polinomun küçük kökü $\frac{3 - \sqrt 5}{2} = \psi$ olur, büyük kökü ise 1'den büyüktür. Demek ki $0 < p < 1$ için koşul $p < \psi$ olur. $\psi < \frac 12$ olduğundan sonuç her iki durumda da geçerlidir.
:::

::: solution exr:sunf-small-n
Bir $(k-1)$-kümesi $D$'nin yıldızının $n - k + 1$ üyesi vardır. $k + 1$ noktalı sabit bir kümenin bütün $k$-alt kümelerinin ailesinin $k + 1$ üyesi vardır ve bunların herhangi ikisi $k - 1$ nokta paylaşır. Demek ki her iki sayı da ortaya çıkar.

$\mathcal{F}$, bir yıldızın içinde bulunmayan $(k-1)$-kesişen bir aile olsun. O zaman farklı iki $A$ ve $B$ üyesi vardır. $D = A \cap B$, $k - 1$ noktalı bir küme olsun ve $A = D \cup \{a\}$, $B = D \cup \{b\}$ olsun. $C$, $D$'yi içermeyen bir üye olsun. Bir $z \in D$ noktası $C$'de eksiktir. $\lvert C \cap A \rvert \ge k - 1$ olduğundan $C$ kümesi $A$'nın diğer bütün noktalarını ve ayrıca $B$'nin diğer bütün noktalarını içerir. Demek ki $C = (D \setminus \{z\}) \cup \{a, b\}$ olur ve bu, $(k+1)$-kümesi $A \cup B$'nin bir alt kümesidir.

Böyle en az bir $C$ üyesi vardır. Şimdi $E$, $D$'yi içeren bir üye olsun, $E = D \cup \{e\}$. O zaman $E \cap C$'nin en az $k - 1$ noktası vardır. $D \cap C$ kümesinin yalnızca $k - 2$ noktası vardır, bu yüzden $e \in C$ ve $e \in \{a, b\}$ olur. Demek ki $E$, $A$ ya da $B$'dir. Buna göre bütün üyeler $A \cup B$'nin içindedir ve en çok $k + 1$ üye vardır.

Yıldız, ancak ve ancak $n - k + 1 < k + 1$ ise, yani $n < 2k$ için en büyük değildir. Bu, $t = k - 1$ için $(t+1)(k-t+1) = 2k$ sayısıyla uyuşur.
:::

::: solution exr:sunf-intersections
$\mathcal{F} = \{[n] \setminus A : A \in \mathcal{G}\}$, tümleyenlerin ailesi olsun. $A \cap B$'nin tümleyeni, tümleyenlerin birleşimidir. Demek ki $\mathcal{F}$, ancak ve ancak $\mathcal{G}$ kesişimler altında kapalı ise birleşime kapalıdır. Aileler aynı büyüklüktedir ve $\mathcal{F}$'nin, ancak ve ancak $\mathcal{G}$'nin $[n]$'den farklı bir üyesi varsa boş olmayan bir üyesi vardır. $\mathcal{F}$'de sıklığı $p$ olan bir noktanın $\mathcal{G}$'deki sıklığı $1 - p$ olur.

1. @thm:sunf-gilmer gereğince bir noktanın $\mathcal{F}$'deki sıklığı en az $\psi$ olur. Bu noktanın $\mathcal{G}$'deki sıklığı en çok $1 - \psi = 0.61803\ldots < 0.6181$ olur.
2. Sanı: $[n]$'nin alt kümelerinden oluşan, kesişimler altında kapalı olan ve $[n]$'den farklı bir üyesi bulunan her ailede, $[n]$'nin bir noktası üyelerin en çok yarısında bulunur. Birinci paragraf gereğince bu, $[n]$'nin alt kümelerinden oluşan aileler için Frankl'ın sanısıdır. Sonlu kümelerden oluşan her sonlu birleşime kapalı aile, birleşiminin noktalarına $1, \dots, n$ adını verirsek böyle bir aile olur.
:::

::: solution exr:sunf-equality
$x = 0$ ya da $y = 0$ ise her iki taraf 0'dır, bu yüzden eşitlik vardır. $x, y > 0$, $x = e^{-s}$, $y = e^{-t}$ ve $u = \frac{s+t}{2}$ olsun. Lemmanın ispatının iki adımı vardır: $f(2u) \ge \varphi f(u)$ ve $f(u) \ge \frac 12 (f(s) + f(t))$. Lemmada eşitlik, ancak ve ancak her ikisi de eşitlik ise geçerlidir.

Birincisi, @lem:sunf-entropy-inequality gereğince, ancak ve ancak $e^{-u}$, $\lambda$ ya da 1 ise bir eşitliktir. İkincisinde $f$ kesin içbükeydir, çünkü serideki $-\frac 12 e^{-t}$ terimi kesin içbükeydir ve diğerlerinin hepsi içbükeydir. Demek ki eşitlik ancak ve ancak $s = t$ ise, yani $x = y$ ise geçerlidir. O zaman $x = y = e^{-u}$ olur. Demek ki ikililer, $xy = 0$ olan bütün $(x, y)$ ikilileri ile $(\lambda, \lambda)$ ve $(1, 1)$ ikilileridir.
:::

::: solution exr:sunf-log-frequency
$N$, boş olmayan üyelerin sayısı olsun; buna göre $N \ge m - 1 \ge 1$. Bütün üyelerin birleşimi, boş olmayan her üyeyle kesişen sonlu bir kümedir. Demek ki bu özelliği taşıyan en küçük bir $T$ kümesi vardır. $t \in T$ olsun. $T \setminus \{t\}$ boş olmayan en az bir üyeyle kesişmediğinden, $A_t \cap T = \{t\}$ olan bir $A_t$ üyesi vardır. Boş olmayan her $R \subseteq T$ için, $t \in R$ olan $A_t$ kümelerinin birleşimi $\mathcal{F}$'nin bir üyesidir ve $T$ ile kesişimi tam olarak $R$'dir. Demek ki boş olmayan en az $2^{\lvert T \rvert} - 1$ üye vardır ve $\lvert T \rvert \le \log_2(N + 1)$ olur.

Boş olmayan her üye $T$'nin bir noktasını içerir. Demek ki $T$'nin bir noktası en az $\frac{N}{\lvert T \rvert} \ge \frac{N}{\log_2(N+1)}$ üyede bulunur. $\frac{z}{\log_2(z+1)}$ fonksiyonu $z > 0$ için artandır, çünkü $\log_2(z + 1)$ içbükeydir ve $z = 0$'da 0'dır. $N \ge m - 1$ ile $\frac{m-1}{\log_2 m}$ sınırını elde ederiz.
:::

::: solution exr:sunf-kernel-size
Bir $S \subseteq [n]$ kümesi için $d(S)$, $S$'yi içeren üyelerin sayısı olsun. $\lvert S \rvert = i \le l$ ve $d(S) > 0$ olsun. $\mathcal{F}_S$ bağının ikişerli ayrık $r$ üyesi yoktur: $k - i \ge 1$ olduğundan bunlar birbirinden farklı olurdu ve $S$ ile birlikte, çekirdeği en çok $l$ noktalı $S$ olan bir ayçiçeği oluştururlardı. Bağın ikişerli ayrık üyelerini mümkün olduğu sürece seçin. En çok $r - 1$ tane vardır ve bunların $U$ birleşiminin en çok $(r-1)(k-i)$ noktası vardır. Bağın her üyesi $U$ ile kesişir. Demek ki
$$ d(S) \le \sum_{x \in U} d(S \cup \{x\}) \le (r-1)(k-i) \, \max_{x \notin S} d(S \cup \{x\}) . $$
$S = \emptyset$ ile başlayın ve bunu $i = 0, 1, \dots, l$ için kullanın. O zaman
$$ \lvert \mathcal{F} \rvert = d(\emptyset) \le (r-1)^{l+1} \, k(k-1) \cdots (k-l) \, \max_{\lvert S \rvert = l+1} d(S) . $$
$l + 1$ noktalı bir küme, $k$-kümelerinin $\binom{n-l-1}{k-l-1}$ tanesinde bulunur ve $k (k-1) \cdots (k-l) = \frac{k!}{(k-l-1)!}$ olur.

Örnek için, $l + 1$ noktalı sabit bir kümeyi içeren bütün $k$-kümelerini alın. Bütün ikişerli kesişimlerin en az $l + 1$ noktası vardır, bu yüzden hiçbir ayçiçeğinin daha küçük bir çekirdeği yoktur. Ailenin $\binom{n-l-1}{k-l-1}$ üyesi vardır ve bu sayı, sabit $k$ ve $l$ için $n^{k-l-1}$ mertebesindedir.
:::

::: solution exr:sunf-infinite
1. $w$ üzerinde tümevarım kullanırız. Aile ikişerli ayrık sonsuz sayıda üye içeriyorsa, bunlar çekirdeği boş olan sonsuz bir ayçiçeğidir. $w = 1$ için bu her zaman böyledir. Aksi hâlde ikişerli ayrık üyeleri birbiri ardına seçin. Bu, sonlu sayıda adımdan sonra sonlu bir $U$ birleşimiyle durur ve her üye $U$ ile kesişir. (Hiç durmasaydı sonsuz sayıda ayrık üye olurdu.) $U$ sonlu ve aile sonsuz olduğundan, bir $x \in U$ sonsuz sayıda üyede bulunur. $\{x\}$ kümesinin bağı, $(w-1)$-kümelerinden oluşan sonsuz bir ailedir. Tümevarımla bu bağ sonsuz bir ayçiçeği içerir ve onun her üyesine $x$'i ekleriz.
2. $k \ge 1$ için $[k] = \{1, \dots, k\}$ kümelerini alın. $i < j < l$ için $[i] \cap [j] = [i]$ ve $[j] \cap [l] = [j]$ olur ve bunlar farklıdır. Demek ki hiçbir üç üye bir ayçiçeği oluşturmaz.
:::

::: solution exr:sunf-nearly-closed
$\rho = \frac mn$ yazarız. Büyük $n$ için $\psi + n^{-1/3} \le \rho \le \psi + 2n^{-1/3} < \frac 12$ olur.

1. $Z$, parametreleri $n$ ve $\rho$ olan bir binom değişkeni olsun. $\frac{\mathbb{P}(Z = a+1)}{\mathbb{P}(Z = a)} = \frac{(n-a) \rho}{(a+1)(1-\rho)}$ oranı, ancak ve ancak $a + 1 \le (n+1) \rho = m + \rho$ ise, yani $a \le m - 1$ için en az 1'dir. Demek ki $m$, $n + 1$ değerin en olası olanıdır ve
$$ \frac{1}{n+1} \le \mathbb{P}(Z = m) = \binom nm \rho^m (1-\rho)^{n-m} = \binom nm 2^{-h(\rho) n} . $$
2. $\mathcal{F}_2$'nin üyelerinin tümleyenlerinin en çok $\psi n$ noktası vardır. @ex:sunf-binomial-sum gereğince $\lvert \mathcal{F}_2 \rvert \le 2^{h(\psi) n}$. $\gamma$, $\psi < \gamma < \frac 12$ olan bir sayı olsun. $h$ fonksiyonu $[\psi, \gamma]$ üzerinde içbükey ve artandır, bu yüzden yeterince büyük bütün $n$ için $h(\rho) - h(\psi) \ge h'(\gamma) (\rho - \psi) \ge h'(\gamma) \, n^{-1/3}$ olur ve burada $h'(\gamma) > 0$. Madde 1 ile
$$ \frac{\lvert \mathcal{F}_2 \rvert}{\lvert \mathcal{F}_1 \rvert} \le (n+1) \, 2^{-h'(\gamma) \, n^{2/3}} \to 0 . $$
3. Madde 2 gereğince $A$ ve $B$'nin her ikisinin de $\mathcal{F}_1$'de bulunma olasılığı 1'e yakınsar. Bu yüzden $A$ ve $B$ bağımsız düzgün rastgele $m$-kümeleri olsun. O zaman $\lvert A \cap B \rvert$, her nokta için bir tane olmak üzere, her birinin beklenen değeri $\rho^2$ olan $n$ göstergenin toplamıdır. Farklı iki nokta için göstergelerin çarpımının beklenen değeri $\big( \frac{m(m-1)}{n(n-1)} \big)^2 \le \rho^4$ olur, bu yüzden bütün kovaryanslar en çok 0'dır. Demek ki $\lvert A \cap B \rvert$'nin ve $\lvert A \cup B \rvert = 2m - \lvert A \cap B \rvert$ değişkeninin varyansı en çok $n \rho^2 (1 - \rho^2) \le \frac n4$ olur. $\lvert A \cup B \rvert$'nin beklenen değeri $n (2\rho - \rho^2) = n \big( 1 - (1-\rho)^2 \big)$ olur. $\delta = \rho - \psi \ge n^{-1/3}$ olsun. @eq:sunf-golden gereğince $1 - \rho = \lambda - \delta$ ve $1 - \lambda^2 = 1 - \psi$ olur, bu yüzden
$$ 1 - (1-\rho)^2 = 1 - \psi + 2 \lambda \delta - \delta^2 \ge 1 - \psi + \delta , $$
çünkü büyük $n$ için $2\lambda - 1 > 0.2 \ge \delta$. Demek ki beklenen değer en az $(1 - \psi) n + n^{2/3}$ olur. Chebyshev eşitsizliği gereğince $\lvert A \cup B \rvert < (1 - \psi) n$ olayının olasılığı en çok $\frac{n/4}{n^{4/3}} \to 0$ olur. Aksi hâlde $A \cup B \in \mathcal{F}_2$ olur.
4. $[n]$'nin her permütasyonu $\mathcal{F}$'yi kendisine götürür, bu yüzden bütün sıklıklar eşittir. $\mathcal{F}_1$'de bir noktanın sıklığı $\frac mn = \rho \to \psi$ olur. $\mathcal{F} \setminus \mathcal{F}_1$'in üyeleri ailenin en çok $\frac{\lvert \mathcal{F}_2 \rvert}{\lvert \mathcal{F}_1 \rvert} \to 0$ payıdır, bu yüzden $\mathcal{F}$'deki sıklığın limiti aynıdır.
:::

::: solution exr:sunf-six-points
1. Aynı ikiliyi içeren üç üye, çekirdeği bu ikili olan bir ayçiçeğidir. Demek ki 15 ikilinin her biri en çok iki üyede bulunur. Her üye üç ikili içerir. Demek ki $3 \lvert \mathcal{F} \rvert \le 2 \cdot 15$.
2. `Largest(Subsets(6, 3), 3)` çağrısı 10 üyeli bir aile ve böyle ailelerin tamamının sayısı olan 12'yi verir. Bunlardan biri şudur:
$$ 123, \; 124, \; 135, \; 146, \; 156, \; 236, \; 245, \; 256, \; 345, \; 346 . $$
$[6]$'daki iki üçlü, yalnızca birbirinin tümleyeni ise ayrıktır. On üyenin tümleyenleri $456$, $356$, $246$, $235$, $234$, $145$, $136$, $134$, $126$, $125$ olur ve bunların hiçbiri üye değildir.
3. Madde 2 gereğince herhangi iki üye kesişir, bu yüzden ayrık taban kümeleri üzerindeki iki kopya, üç taç yapraklı bir ayçiçeği içermez. Bunların 20 üyesi vardır.
:::

::: solution exr:sunf-lean
Madde 2'de `a` elemanını çıkaran dönüşüm, `a` elemanını içeren üyelerden `a` elemanını içermeyen üyelere birebir örten bir dönüşümdür. Tersi `a` elemanını ekler.

```lean
/-- The family of all subsets of a finite set is closed under unions. -/
theorem union_mem_powerset {α : Type*} [DecidableEq α] (X : Finset α) :
    ∀ s ∈ X.powerset, ∀ t ∈ X.powerset, s ∪ t ∈ X.powerset := by
  intro s hs t ht
  exact Finset.mem_powerset.mpr
    (Finset.union_subset (Finset.mem_powerset.mp hs) (Finset.mem_powerset.mp ht))

/-- Each point lies in exactly half of the subsets. -/
theorem two_mul_card_containing {α : Type*} [DecidableEq α] (X : Finset α) (a : α)
    (ha : a ∈ X) : 2 * (X.powerset.filter (a ∈ ·)).card = X.powerset.card := by
  have h : (X.powerset.filter (a ∈ ·)).card = (X.powerset.filter (a ∉ ·)).card := by
    refine Finset.card_bij' (fun s _ => s.erase a) (fun s _ => insert a s) ?_ ?_ ?_ ?_
    · intro s hs
      rw [Finset.mem_filter, Finset.mem_powerset] at hs ⊢
      exact ⟨(Finset.erase_subset a s).trans hs.1, Finset.notMem_erase a s⟩
    · intro s hs
      rw [Finset.mem_filter, Finset.mem_powerset] at hs ⊢
      exact ⟨Finset.insert_subset ha hs.1, Finset.mem_insert_self a s⟩
    · intro s hs
      exact Finset.insert_erase (Finset.mem_filter.mp hs).2
    · intro s hs
      exact Finset.erase_insert (Finset.mem_filter.mp hs).2
  have := Finset.card_filter_add_card_filter_not (s := X.powerset) (a ∈ ·)
  omega
```
:::
