---
title: Çözümler
source: content/D14-computational-complexity/06-circuits/solutions.md
source_hash: "b067eab2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ckts-opening
1. $a \oplus b \oplus c$ paritesi, bitlerden biri ya da üçü $1$ ise $1$'dir. Demek ki fonksiyon $(a \oplus b \oplus c) \wedge \neg (a \wedge b)$'dir. Kapıları, iki $\oplus$ kapısı, $a \wedge b$ kapısı ve bir $u \wedge \neg v$ kapısıdır.
2. $0, 1, a, b$ fonksiyonlarına kapı gerekmez. Öbür $12$ fonksiyonun her biri bir kapının tipidir.
3. Hiçbir değişken: $2$ fonksiyon. Tam olarak bir değişken: $3 \cdot 2 = 6$. Tam olarak iki değişken: $3 \cdot 10 = 30$. Demek ki $256 - 38 = 218$ fonksiyon üçüne de bağlıdır.
:::

::: answer chk:ckts-classes
1. Tek bir devre ya da tek bir tavsiye kelimesi, aynı uzunluktaki bütün $x$'ler için işe yaramalıdır. Tavsiye $x$'e bağlı olabilseydi tek bir “$x \in A$” harfi yeterdi ve her küme sınıfın içinde olurdu.
2. $n = 0$ için $1$ sabiti, $n = 1$ için $0$ sabiti ve $n = 2$ için $x_1 \oplus x_2$ kapısı.
3. $x_{j+1}$ harfi $j$ hücresindedir. $t$ adımda kafa yalnızca $j \leq t$ hücrelerini görür, dolayısıyla $x_{t+1}$'den sonraki harflerin etkisi yoktur ve devre bu girdileri kullanmaz.
:::

::: answer chk:ckts-machines
1. $K_1$, $1$ adımından önceki anlık görüntüdür. Başlangıç durumunu, bir boşluğu ve $x_1$'i içerir, dolayısıyla $x_1$'e bağlıdır. $K_2$ anlık görüntüsü $x_2$'ye, $K_3$ ise $x_1$, $x_2$ ve $x_3$'e bağlıdır.
2. $\frac13$ hatasıyla yalnızca $\frac23 - \frac16 = \frac12$ elde ederiz ve bu, yarıdan fazla değildir. $M$'nin hatası önce $\delta$'dan küçük yapılırsa (@thm:bppr-amplification), en çok $\frac12 - \delta$ olan her sabit işe yarar. Demek ki $\frac12$'den küçük her sabit yeter.
3. $2^{3 \cdot 10} = 1024^3 \approx 1.07 \cdot 10^9$ çalıştırma.
:::

::: answer chk:ckts-counting
1. $N(n, S)$ sayısı, çıktı seçimi olmadan kapı listelerini sayar. Çıktı herhangi bir düğüm olabilseydi bir $n + 2 + S$ çarpanı daha olurdu.
2. $5 < 2^k \leq 10$, $k = 3$ verir. O zaman $2^{2^k} = 256$ ve $2^{n-k} = 2^{17} = 131\,072$ olur. Demek ki kapıların neredeyse hepsi seçime aittir.
3. Büyüklüğü $3$'ten büyük ve en çok $6$ olan bir fonksiyon vardır. Tablo, büyüklüğü $4$ olan $24$ fonksiyon olduğunu gösterir.
:::

::: answer chk:ckts-karp-lipton
1. Birleşim sınırı $2^n \cdot \frac13$ verirdi; bu, $n \geq 2$ için en az $1$'dir. Demek ki hiçbir şey söylemez.
2. Önce $u = 1$: evet, çünkü $z = 10$ ve $z = 11$ iyidir. Sonra $u = 11$: evet. Demek ki $z = 11$.
3. O zaman her zaman evet diyen devre her $x$ için kabul edilirdi ve formül bütün $x$'ler için doğru olurdu.
:::

::: answer chk:ckts-kannan
1. Formülde “her $j$ için” niceleyicisi vardır. Tek bir $j$ için test bir elemanı karşılaştırır ve bu eleman $j$'den ve $x$'in en çok bir harfinden hesaplanır.
2. $C'$, $\forall$ olan ikinci bloktadır, $D'$ ise $\exists$ olan üçüncü bloktadır. Demek ki $D'$, $C'$ bilindiğinde seçilir.
3. İkincisi: $\mathrm{NP} = \mathrm{P} \subseteq \mathrm{P/poly}$.
:::

::: answer chk:ckts-depth
1. En çok $2d$ bit: her düzey için yön ve birinci düğümün değeri.
2. $4 \to 5$'i kullanan en çok iki adımlı yolların elemanları: $M_1[4, 5]$, $M_1[3, 5]$ ve $M_1[4, 6]$. Bunlar $0$ olur.
3. Tek bir işlemci bütün kapıları birbiri ardına hesaplamak zorundadır. Zamanı en az büyüklük kadardır ve büyüklük, derecesi yüksek bir polinom olabilir.
:::

::: answer chk:ckts-barrington
1. $x \vee y = \neg (\neg x \wedge \neg y)$. $\beta \alpha \beta^{-1} \alpha^{-1} = \gamma^{-1}$ olduğundan $(x, e, \beta)$, $(y, e, \alpha)$, $(x, e, \beta^{-1})$, $(y, e, \alpha^{-1})$ listesi $\neg x \wedge \neg y$'yi $\gamma^{-1}$ ile hesaplar. Değilleme için son komutu $(y, \gamma, \alpha^{-1} \gamma)$ yapın. Uzunluk $4$'tür.
2. $\alpha \beta \alpha^{-1} \beta^{-1}$'in tersidir, dolayısıyla $\gamma^{-1} = (1\,4\,5\,2\,3)$'tür.
3. Bir kapının düğümleri için $p$, $q$, $p^{-1}$ ve $q^{-1}$ devirleriyle, bir değilleme için ise $\sigma^{-1}$ ile listelere ihtiyacımız vardır. Bunlar $\sigma$'dan başka devirlerdir.
:::

::: answer chk:ckts-small-depth
1. $2^{3-1} = 4$ tümel evetlemeyle $(x_1 \wedge \neg x_2 \wedge \neg x_3) \vee (\neg x_1 \wedge x_2 \wedge \neg x_3) \vee (\neg x_1 \wedge \neg x_2 \wedge x_3) \vee (x_1 \wedge x_2 \wedge x_3)$.
2. Kapılar üzerinden tümevarımla: bir girdi $0$'dan $1$'e değişirse hiçbir düğüm $1$'den $0$'a değişmez, çünkü $\wedge$ ve $\vee$ düğümlerinin her birine göre bu özelliği taşır.
3. $\mathrm{NC} \subseteq \mathrm{P}$, çünkü $\mathrm{CVP} \in \mathrm{P}$.
:::

::: answer chk:ckts-link-solvable
1. $V = \{e, (1\,2)(3\,4), (1\,3)(2\,4), (1\,4)(2\,3)\}$ grubu. Bu grup değişmelidir, dolayısıyla elemanlarının bütün komütatörleri $e$'dir.
2. Evet. Soldan sağa çarpımlarla $p = (1\,2\,3)$ ve $q = (3\,4\,5)$, $p \, q \, p^{-1} q^{-1} = (2\,3\,5)$ verir. Her noktaya yeni bir ad vermek, bütün öbür 3-devirleri verir. Demek ki 3-devirler de işe yarar.
:::

## Alıştırmalar

::: solution exr:ckts-adder
Sayıların basamakları $a_0, \dots, a_{n-1}$ ve $b_0, \dots, b_{n-1}$ olsun; $a_0$ ve $b_0$ en düşük basamaklardır. En düşük basamakta toplamın basamağı $a_0 \oplus b_0$, elde ise $c_1 = a_0 \wedge b_0$'dır. Bunlar $2$ kapıdır. $i \geq 1$ basamağında bir $c_i$ eldesi vardır. $d = a_i \oplus b_i$'yi ve $d \oplus c_i$ basamağını hesaplayın. Sonraki elde $a_i, b_i, c_i$'nin çoğunluğudur. @eq:ckts-majority gereğince bu, $(d \wedge (b_i \oplus c_i)) \oplus b_i$'dir ve $3$ kapı daha ister. Demek ki $i$ basamağının $5$ kapısı vardır. Son elde en yüksek basamaktır. Bunlar birlikte $2 + 5(n - 1) = 5n - 3$ kapıdır.
:::

::: solution exr:ckts-all-variables
$f$ için, kapı sayısı $s$ en az olan bir devre alın. $s = 0$ ise $f$ bir sabit ya da bir girdidir, dolayısıyla $n = 1$'dir ve iddia geçerlidir. $s \geq 1$ olsun. Çıktı bir kapıdır. Çıktı dışındaki her kapı başka bir kapının düğümüdür, yoksa onu silebilirdik. Her girdi en az bir kapının düğümüdür, çünkü $f$ ona bağlıdır. Demek ki düğümler için en az $n + s - 1$ yer kullanılır. $2s$ yer vardır. Böylece $n + s - 1 \leq 2s$ ve $s \geq n - 1$ olur.
:::

::: solution exr:ckts-parity
(a) $x_1 \oplus x_2$, $(x_1 \oplus x_2) \oplus x_3$ ve benzeri kapılar $n - 1$ kapıdır. Parite bütün değişkenlere bağlıdır, dolayısıyla @exr:ckts-all-variables alt sınırı verir.

(b) Bütün girdilerin tümel evetlemesi ve tikel evetlemesi de bütün değişkenlere bağlıdır ve onları $n - 1$ kapı hesaplar.

(c) $d$ üzerinden tümevarımla, derinliği $d$ olan bir düğüm en çok $2^d$ girdiye bağlıdır. Demek ki derinlik en az $\lceil \log n \rceil$'dir. Dengeli bir ağaç bu değere $n - 1$ kapıyla ulaşır.
:::

::: solution exr:ckts-undecidable
(a) Doğal sayılardan oluşan her $M$ kümesi için $\{1^m : m \in M\}$, @prop:ckts-tally gereğince $\mathrm{P/poly}$ içindedir. Sayılamaz çoklukta $M$ kümesi vardır. Bir makine bir kelimeyle verilir, dolayısıyla yalnızca sayılabilir çoklukta makine vardır.

(b) $n \geq 6$ için $f_n$, büyüklüğü $2^n / (2n)$'den büyük olan, $n$ değişkenli bir fonksiyon olsun (@thm:ckts-shannon). $A$, uzunluğu $n \geq 6$ olan ve $f_n(x) = 1$ koşulunu sağlayan $x$ kelimelerinin kümesi olsun. Her $k$ için bütün büyük $n$'lerde $2^n / (2n) > n^k + k$ olur, dolayısıyla polinom büyüklükte hiçbir aile $A$'ya karar vermez.
:::

::: solution exr:ckts-exp-hard
$n \geq 6$, $N = 2^n$ ve $S = \lfloor 2^n / (2n) \rfloor$ olsun. Uzunluğu $N$ olan bir $w$ kelimesini, $n$ değişkenli bir $f_w$ fonksiyonunun tablosu olarak okuruz. En çok $S$ kapılı hiçbir devre $f_w$'yi hesaplamıyorsa $w$'ye *zor* diyelim. @thm:ckts-shannon gereğince zor bir kelime vardır. $w_n$, kelimelerin sırasında bunların ilki olsun.

$T$, $N = 2^n$, $n \geq 6$ ve $|j| = n$ olan ve $w_n$'nin $j$ yerindeki harfi $1$ olan bütün $\langle 1^N, j \rangle$'lerin kümesi olsun. Burada $C$ ve $C'$ en çok $S$ kapılı devrelerdir, $w, w'$ ise uzunluğu $N$ olan kelimelerdir. Koşul şudur: bu harfi taşıyan öyle bir $w$ vardır ki bütün $C$ ve $w'$ için iki özelliği olan bir $C'$ vardır. $C$, $f_w$'yi hesaplamaz; ve $w' \geq w$'dir ya da $C'$, $f_{w'}$'yi hesaplar. Kodların uzunluğu $O(S \log N) = O(N)$'dir. Bir devrenin verilen bir tabloyu hesaplayıp hesaplamadığını test etmek için bir makine, $N$'ye göre polinom zamanda, $N$ noktaya bakar. Böylece $T \in \Sigma_3^p$ olur.

@exr:phie-p-np gereğince $\mathrm{P} = \mathrm{NP}$, $\mathrm{PH} = \mathrm{P}$ verir. Demek ki bir makine $T$'ye $N$'ye göre polinom zamanda karar verir. $A$, $|x| = n \geq 6$ ve $\langle 1^{2^n}, x \rangle \in T$ olan bütün $x$'lerin kümesi olsun. Bir makine $1^{2^n}$'yi yazar ve buna $2^{O(n)}$ zamanda karar verir, dolayısıyla $A \in \mathrm{E}$ olur. $n$ uzunluğu için $A$ kümesi $f_{w_n}$ fonksiyonudur, dolayısıyla her devrenin $S$'den fazla kapısı vardır. Kapı sayısı $S$'den büyük bir tam sayıdır, dolayısıyla $2^n / (2n)$'den büyüktür.
:::

::: solution exr:ckts-formula-depth
*Yapraklar.* Çıktıya götürmeyen kapıları silin. Öbür kapıların düğümler için $2s$ yeri vardır ve bunların $s - 1$'inde kapılar bulunur. Demek ki formül, girdi ya da sabit olan en çok $s + 1$ yapraklı bir ağaçtır. Bir düğümü sabit olan bir kapının yerine bir sabit, öbür düğümünü ya da onun değillemesini koyarız. Bir değilleme sonraki kapının tipine girer. Böylece bundan sonra formülde sabit yoktur, bütün kapıları her iki düğüme de bağlıdır ve belki sonda çıktı değillenir. Fonksiyon sabitse $0$ derinliği yeter.

*İddia.* $L \leq (3/2)^j$ yapraklı, bu türden bir formülün, çıktının bir değillemesi farkıyla, derinliği en çok $2j$ olan bir devresi vardır. $L = 1$ için formül bir değişkendir ve $0$ derinliği yeter. $L \geq 2$ olsun, dolayısıyla $j \geq 1$ olur. Çıktıdan aşağıya, her zaman daha çok yapraklı düğüme giderek, bir $G$ düğümünün en çok $\frac23 L$ yaprağı olana kadar inin. Bir önceki düğümün $\frac23 L$'den fazla yaprağı vardı, dolayısıyla $G$'nin bunun en az yarısı kadar, yani $\frac13 L$'den fazla yaprağı vardır. $F_1$ ve $F_0$, $G$ yerine sırasıyla $1$ ve $0$ konan ve sabitlerden arındırılan formüller olsun. Bunların $\frac23 L$'den az yaprağı vardır. Fonksiyon şudur:
$$ (G \wedge F_1) \vee (\neg G \wedge F_0) . $$
Tümevarım gereğince $G$, $F_1$ ve $F_0$'ın, değillemeler farkıyla, derinliği en çok $2(j - 1)$ olan devreleri vardır ve sonraki kapılar değillemeleri içerir. Demek ki derinlik en çok $2(j-1) + 2 = 2j$'dir.

$L \leq s + 1$ ile $j = \lceil \log_{3/2} (s + 1) \rceil$ alırız ve sondaki bir değilleme en çok $1$ ekler.
:::

::: solution exr:ckts-monotone-cvp
$\mathrm{MCVP} \in \mathrm{P}$'dir, çünkü bir makine devrenin değerini hesaplar. Zorluk için $\mathrm{CVP}$'yi ona indirgeriz (@thm:ckts-cvp, @prop:spcx-log-composition). $\langle C, x \rangle$ verilsin. Yeni devrenin, $C$'nin her $u$ düğümü için, değerleri $u$ ve $\neg u$'nun değerleri olan iki düğümü, $u^+$ ve $u^-$, vardır. $x_i$ girdisi için bunlar iki girdidir ve yeni girdi kelimesi, $x$ ve ardından bütün değillenmiş harflerin kelimesidir. Bir sabit için bunlar iki sabittir.

Bir $u = o(v, w)$ kapısı için $v^1 = v^+$ ve $v^0 = v^-$ yazın. O zaman $u^+$, $o(a, b) = 1$ olan bütün $(a, b)$'ler üzerinden $v^a \wedge w^b$ terimlerinin tikel evetlemesidir ve $u^-$, $o(a, b) = 0$ ile aynısıdır. Her biri için dört $\wedge$ kapısı ve üç $\vee$ kapısı kullanır ve gerekmeyen yerleri $0$ sabitiyle doldururuz. Böylece her kapı $14$ kapılık bir blok olur ve yeni düğümlerin numaraları açıktır. Makineye yalnızca birkaç sayaç gerekir, dolayısıyla indirgeme logaritmik alanda çalışır. Çıktı, $C$'nin $u$ çıktısı için $u^+$'dır. $\langle C, x \rangle$ biçiminde olmayan bütün kelimeler, $\mathrm{MCVP}$'nin dışındaki sabit bir kelimeye gider.
:::

::: solution exr:ckts-bpp-advice
$n$ ve $a = a_n$'yi sabitleyin. $|x| = n$ olan $\langle x, a \rangle$ girdileri için $M$'yi yeni paralarla $k = 18(n + 1)$ kez çalıştırın ve çoğunluğu alın. @thm:bppr-amplification teoreminin ispatındaki gibi, $\frac16$ avantajıyla, sabit bir $x$ için çoğunluk en çok $e^{-2k/36} = e^{-(n + 1)} < 2^{-n}$ olasılıkla yanlıştır. Birleşim sınırı gereğince, $k$ çalıştırmanın bütün paraları için, uzunluğu $n$ olan $2^n$ tane $x$ kelimesinin hepsinde doğru cevap veren bir $r_n$ kelimesi vardır. Tavsiye olarak $\langle a_n, r_n \rangle$ ikilisini alın. Uzunluğu polinomdur ve deterministik bir makine $k$ çalıştırmayı $r_n$ paralarıyla yapar. Böylece @thm:ckts-advice gereğince $A \in \mathrm{P/poly}$ olur. Başka bir $a$ kelimesi içeren $\langle x, a \rangle$ ikililerindeki hatanın bir rolü yoktur.
:::

::: solution exr:ckts-conp-advice
$A \in \Pi_3^p$ olsun; demek ki bir $K \in \mathrm{coNP}$ kümesi için, $u, v$ polinom uzunlukta kelimeler olmak üzere, $x \in A \iff \forall u \, \exists v \; \langle x, uv \rangle \in K$ olur. Varsayım gereğince $s \in K \iff \exists t \; \langle s, \langle a_{|s|}, t \rangle \rangle \in D$ olacak şekilde bir $D \in \mathrm{P}$ kümesi, bir $q$ polinomu ve $a_m$ kelimeleri vardır. Burada $t$'nin $|s|$'ye göre polinom olan sabit bir uzunluğu vardır ve $|a_m| = q(m)$ varsayabiliriz. $m$, verilen $x$ için $\langle x, uv \rangle$ kelimelerinin uzunluğu olsun.

Uzunluğu $q(m)$ olan bir $a$ kelimesine, uzunluğu $m$ olan bütün $s$'ler için $s \in K$ ancak ve ancak $\exists t \; \langle s, \langle a, t \rangle \rangle \in D$ ise doğruysa *doğru* diyelim. Bu şunu söyler: bütün $s$'ler için ($s \notin K$ ya da $\exists t \dots$) ve ($s \in K$ ya da $\neg \exists t \dots$). Birinci ayraç $\exists$ biçiminde, ikincisi $\forall$ biçimindedir. Demek ki “$a$ doğrudur” önermesi $\forall \exists$ biçimindedir. Bu nedenle
$$ x \in A \iff \exists a \, \bigl[ a \text{ doğrudur ve } \forall u \, \exists v \, \exists t \; \langle \langle x, uv \rangle, \langle a, t \rangle \rangle \in D \bigr] . $$
Ayraç içindeki her iki parça $\forall \exists$ biçimindedir, dolayısıyla $A \in \Sigma_3^p$ olur. Böylece $\Pi_3^p \subseteq \Sigma_3^p$ ve @thm:phie-collapse gereğince $\mathrm{PH} = \Sigma_3^p$ olur.
:::

::: solution exr:ckts-pspace
$A \in \mathrm{PSPACE}$ olsun. Tek şeritli bir makine $A$'ya polinom alanda karar verir: bir hücre bütün şeritlerin sembollerini ve kafalar için işaretleri tutar. Demek ki makine, bir $r$ polinomu için $|j| \leq r(n)$ hücrelerinde kalır ve $t = 2^{r(n)}$ adım içinde durur. @thm:ckts-meyer teoreminin ispatını yalnızca bu hücrelerle kullanın. Bütün $R(i, j)$'lerin bitlerinin $B$ kümesi şimdi $\mathrm{PSPACE}$ içindedir, çünkü bir makine $r(n) + 1$ basamaklı bir sayaçla $i$ adım çalıştırır. Varsayım gereğince polinom büyüklükte devreler $B$'ye karar verir. @thm:ckts-meyer teoreminin ispatındaki formül $\exists \forall$ biçimindedir, dolayısıyla $A \in \Sigma_2^p$ olur. $\Sigma_2^p \subseteq \mathrm{PSPACE}$ kapsaması @exr:phie-ph-pspace alıştırmasıdır.
:::

::: solution exr:ckts-nc-closed
$f$ indirgeme olsun ve $|x| = n$ için $|f(x)| \leq r = n^k + k$ olsun. $h \leq r$ olmak üzere, $f(x)$'in $h$ numaralı harfinin var ve $1$ olduğu bütün $x \, 1^h \, 0^{r - h} \, 1$ kelimelerinin kümesi ile $|f(x)| = h$ olanların kümesini ele alın. Bir makine uzunluktan $n$'yi bulur, $f(x)$'i hesaplar ve sayar, dolayısıyla her iki küme $\mathrm{L} \subseteq \mathrm{NC}^2$ içindedir (@thm:ckts-nl-nc). $x$ dışındaki bütün harfleri sabitlersek, her $h \leq r$ için, $f(x)$'in $h$ numaralı harfi ve $|f(x)| = h$ testi için derinliği $O((\log n)^2)$ olan devreler elde ederiz.

$C_h$, $B$ ve $h$ uzunluğu için olan devre olsun. Derinliği $O((\log r)^i) = O((\log n)^i)$'dir. $A$ için olan devre şudur:
$$ \bigvee_{h = 0}^{r} \bigl( |f(x)| = h \, \wedge \, C_h(\text{şu harfler: } 1, \dots, h \text{, kelime: } f(x)) \bigr) , $$
burada tikel evetleme için dengeli bir ağaç kullanılır. Derinlik $O((\log n)^2 + (\log n)^i + \log n)$'dir. Bütün parçalar logaritmik alanda düzgündür, dolayısıyla $A \in \mathrm{NC}^{\max(i, 2)}$ olur.
:::

::: solution exr:ckts-matrix-product
İki matrisin çarpımının bir elemanı $\bigoplus_{k=1}^n a_{ik} b_{kj}$'dir. Bu, $n$ tane $\wedge$ kapısından oluşan bir katman ve $n - 1$ tane $\oplus$ kapısından oluşan dengeli bir ağaçtır; dolayısıyla derinlik $1 + \lceil \log n \rceil$, bir çarpımın büyüklüğü ise $n^2 (2n - 1)$'dir. Matrislerin çarpımı birleşmelidir. Böylece $n - 1$ çarpımlı ve $\lceil \log n \rceil$ katmanlı dengeli bir ağaç $n$ matrisin hepsinin çarpımını hesaplar. Derinlik $\lceil \log n \rceil (1 + \lceil \log n \rceil)$, büyüklük $(n - 1) n^2 (2n - 1)$'dir.
:::

::: solution exr:ckts-a-four
(a) $\{1, 2, 3, 4\}$'ü iki çifte ayırmanın üç yolu vardır: $12|34$, $13|24$ ve $14|23$. Her $p \in A_4$ bu üç nesneyi permüte eder. Bu permütasyona $h(p)$ diyelim. O zaman $h(pq) = h(p) h(q)$ olur. $A_4$ grubu $e$'den, iki ayrık yer değiştirmenin üç çarpımından ve sekiz 3-devirden oluşur. İlk dördü her ayrımı korur, dolayısıyla $h(p) = e$ olur. Bir 3-devir üç ayrımı bir devir hâlinde permüte eder. Demek ki $h$'nin bütün değerleri birim permütasyon ya da üç nesnenin iki döndürmesinden biridir ve bunlar değişmelidir. Böylece $h(p \, q \, p^{-1} q^{-1}) = e$ olur ve $p \, q \, p^{-1} q^{-1}$ ilk dördünden biridir.

(b) $X$ böyle bir küme olsun. $X$'in her elemanı bir komütatördür, dolayısıyla (a) gereğince iki ayrık yer değiştirmenin çarpımıdır. Bu çarpımlar birbirleriyle değişmelidir. Demek ki $X$'in elemanlarının her komütatörü $e$'dir, ama $e \notin X$'tir. Demek ki $X$ boştur.
:::

::: solution exr:ckts-log-advice
$\varphi$, $m$ değişkenli bir formül olsun. $|u| \leq m$ olan bütün $u$'lar için $w_u = \langle \varphi, u \, 1 \, 0^{m - |u|} \rangle$ kelimesinin uzunluğu aynı $N = 2 |\varphi| + m + 3$'tür. Demek ki tek bir $a_N$ tavsiye kelimesi bütün bu sorular için doğrudur.

Bir makine $|a| \leq c \log N + c$ olan bütün $a$ kelimelerini dener. Bunların sayısı $2^{c+1} N^c$'den azdır. Her $a$ için @thm:ckts-karp-lipton teoremindeki aramayı yapar: boş $u$ kelimesiyle başlar ve $m$ kez, $\langle w_{u1}, a \rangle \in D$ ise $1$ harfini, aksi hâlde $0$ harfini ekler. Sonra $m$ uzunluğundaki $u$ kelimesinin $\varphi$'yi sağlayıp sağlamadığını test eder. En az bir $a$ için böyleyse kabul eder.

Makine kabul ederse sağlayan bir atama görmüştür. $\varphi$ sağlanabilirse $a = a_N$ ile yapılan arama böyle bir atama bulur. Zaman polinomdur. Demek ki $\mathrm{SAT} \in \mathrm{P}$ ve $\mathrm{P} = \mathrm{NP}$ olur. Makine hangi $a$'nın doğru olduğunu bilmez, ama yanlış bir $a$ onu aldatamaz.
:::

::: solution exr:ckts-kannan-both
(a) İspatın birinci durumunda $A = \mathrm{SAT} \in \mathrm{NP}$'dir ve @prop:phie-rules içindeki Madde 2 gereğince $\mathrm{NP} = \Sigma_1^p \subseteq \Sigma_2^p \cap \Pi_2^p$ olur. İkinci durumda $\mathrm{PH} = \Sigma_2^p$'dir. $\mathrm{PH}$ sınıfı tümleyenler altında kapalıdır, dolayısıyla $\Pi_2^p = \Sigma_2^p$ de olur ve $L_k$ her ikisinin içindedir.

(b) $\mathrm{P} = \mathrm{NP}$ olduğunu varsayın. O zaman @exr:phie-p-np gereğince $\Sigma_2^p = \mathrm{PH} = \mathrm{P}$ olur. Demek ki @thm:ckts-kannan içindeki, bu $k$ için olan $A$ kümesi $\mathrm{P}$ içindedir. Ama hiçbir $c$ için, en çok $c \, n^k + c$ kapılı devreler ona karar vermez. Bu, varsayımla çelişir.
:::

::: solution exr:ckts-two-ones
$n = 2$ için fonksiyon $x_1 \wedge x_2$'dir ve $1$ kapı ister. $n \geq 3$ olsun ve iddia $n - 1$ için geçerli olsun. $T_n$ için, kapı sayısı en az olan bir devre alın. Her kapı iki düğümünün ikisine de bağlıdır, çıktıya götürür ve düğümü olarak bir sabiti yoktur, çünkü aksi hâlde bir kapıyı kaldırabilirdik. Birinci $g$ kapısında her iki düğüm girdidir: $i \neq j$ olmak üzere $x_i$ ve $x_j$.

*İkisinden biri yeniden kullanılır.* $x_i$ ve $x_j$'nin yalnızca $g$'nin düğümleri olduğunu varsayın. O zaman devre $(x_i, x_j)$'ye yalnızca tek bir $g(x_i, x_j)$ biti üzerinden bağlıdır. Demek ki $(x_i, x_j)$'nin dört seçimi, öbür $n - 2 \geq 1$ değişkenin en çok iki farklı fonksiyonunu bırakır. Ama $T_n$ için üç tane bırakırlar: $00$ ile “en az iki tane bir”, $01$ ile “en az bir tane bir” ve $11$ ile $1$ sabitini elde ederiz. Bu bir çelişkidir. Öyleyse $x_i$, $g$'nin ve başka bir $h$ kapısının düğümü olsun.

*İki kapı kaybolur.* $x_i = 0$ koyun. Devre şimdi öbür değişkenlerin $T_{n-1}$'ini hesaplar. $g$ ve $h$ kapılarının bir düğümü sabittir, dolayısıyla her biri bir sabittir ya da öbür düğümüdür ya da onun değillemesidir. İkisini de kaldırırız. Bir kopyanın yerine düğümün kendisi konur ve bir değilleme, onu kullanan kapıların tiplerine girer. Tek sorun, $h$ çıktı kapısıysa çıktıdaki bir değillemedir. O zaman çıktı, bir $u$ düğümü için $\neg u$'dur. $u$ düğümü bir kapıdır, çünkü $T_{n-1}$ bir değişkenin değillemesi değildir. Çıktıya götüren başka hiçbir kapı $u$'yu kullanmaz, dolayısıyla $u$'nun tipini değillemesiyle değiştirebiliriz.

Demek ki $T_{n-1}$'in iki kapısı eksik bir devresi vardır. Tümevarım varsayımı gereğince $T_n$ için olan devrenin en az $2 + 2(n - 1) - 3 = 2n - 3$ kapısı vardır.
:::

::: solution exr:ckts-compute
(a) Hayır. $16$ tipin hepsiyle `Formulas`, $256$ fonksiyonun her biri için `Least` ile aynı sayıyı verir.

(b) Öbür $14$ tiple sayımlar şöyledir:

| Kapı | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Fonksiyon | $5$ | $27$ | $64$ | $30$ | $80$ | $32$ | $0$ | $16$ | $0$ | $2$ |

$9$ kapı gerektiren iki fonksiyon, parite ve onun değillemesidir. Değerler birden çok kez kullanılabilirse, her $\oplus$ için üç tane olmak üzere, bu tiplerden $6$ kapı yeter.
:::

::: solution exr:ckts-lean
Betimlemesi olan fonksiyonlar `eval` fonksiyonunun görüntüsüdür, dolayısıyla bunlar en çok $|D|$ tanedir. Öbürleriyle birlikte $2^{2^n}$ fonksiyonun hepsini oluştururlar.

```lean
import Mathlib.Data.Fintype.BigOperators

open Finset Classical in
theorem half_hard {n : ℕ} {D : Type*} [Fintype D]
    (eval : D → (Fin n → Bool) → Bool) (h : 2 * Fintype.card D < 2 ^ 2 ^ n) :
    2 ^ 2 ^ n < 2 * #{f : (Fin n → Bool) → Bool | ∀ d, eval d ≠ f} := by
  have hall : Fintype.card ((Fin n → Bool) → Bool) = 2 ^ 2 ^ n := by simp
  have hsplit := card_filter_add_card_filter_not
    (s := (univ : Finset ((Fin n → Bool) → Bool))) (fun f => ∃ d, eval d = f)
  have hle : #{f : (Fin n → Bool) → Bool | ∃ d, eval d = f} ≤ Fintype.card D := by
    have : ({f : (Fin n → Bool) → Bool | ∃ d, eval d = f} : Finset _) = univ.image eval := by
      ext f; simp
    rw [this]
    exact card_image_le
  rw [card_univ, hall] at hsplit
  simp only [not_exists] at hsplit
  simp only [ne_eq]
  omega
```

@thm:ckts-shannon için $D$ olarak, @eq:ckts-count içinde sayılan $S$ kapılık listeleri alın.
:::
