---
title: Çözümler
source: content/F3-set-theory/07-axiom-of-choice/solutions.md
source_hash: "6bb75ee0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cho-choice-functions
1. $f(X)$, $X$ kümesinin mutlak değeri en küçük olan elemanı olsun. İki eleman varsa pozitif olanı seçin.
2. $f((a, b)) = (a + b)/2$ olsun, yani orta nokta.
3. Bu ispat, madde 1'deki gibi bir ailenin her kümesinden bir nokta seçer. Aksiyom gerekli değildir: “$\sqrt{y} \ge 0$ kökünü alın” kuralı fonksiyonu verir.
:::

::: answer chk:cho-well-ordering
1. $a_0 = 3$, $a_1 = 2$, $a_2 = 1$ ve $a_3 = A$. Böylece $\theta = 3$ olur ve iyi sıralama $3, 2, 1$'dir.
2. $\emptyset$ kümesi $A$'nın bir elemanı olabilir ve o zaman sonu işaretleyemezdi. Temel aksiyomu gereğince hiçbir küme kendisinin elemanı değildir, bu yüzden $A \notin A$.
3. Her $n$ için $a_n = n$ ve $a_\omega = A$. Böylece $\theta = \omega$.
:::

::: answer chk:cho-zorn
1. Maksimal elemanlar $5$, $6$, $7$, $8$ ve $9$'dur. $\{2, 4, 8\}$ kümesi bir zincirdir.
2. Sonlu zincirlerin üst sınırı vardır, sonsuz zincirlerin yoktur. Zorn lemması her zincir için bir üst sınır ister ve $\omega$'nın maksimal elemanı yoktur.
3. $\{0, 1, \dots, n\}$ kümelerinin oluşturduğu zincirin $P$ içinde üst sınırı yoktur, çünkü bir üst sınır $\omega$'yı içerir.
:::

::: answer chk:cho-equivalence
1. Zincirin herhangi iki elemanından biri ötekini içerir, bu yüzden ikisinin de tanımlı olduğu yerde aynı değeri alırlar. Ortak tanım kümelerinde aynı değeri alan fonksiyonlardan oluşan bir kümenin birleşimi bir fonksiyondur.
2. İki kümede de bir iyi sıralama gerekir, bu yüzden iyi sıralama teoremi, yani önerme 2 gerekir.
3. $f(X)$, $X$'in iyi sıralamadaki en küçük elemanı olsun.
:::

::: answer chk:cho-uses
1. Minimal noktalar $a$ ve $b$'dir. Algoritma $a$, $b$, $c$, $d$ listesini verir. $5$ doğrusal genişleme vardır: $a b c d$, $a b d c$, $b a c d$, $b a d c$ ve $b d a c$.
2. $\omega$'nın sonlu alt kümeleri sonlu karakterli bir aile oluşturmaz: $\omega$'nın her sonlu alt kümesi ailenin içindedir ama $\omega$ ailede değildir. En çok $3$ elemanlı kümeler ise oluşturur.
3. $\emptyset \subseteq \{1\} \subseteq \{1, 2\} \subseteq \{1, 2, 3\}$ ve $\emptyset \subseteq \{1\} \subseteq \{1, 3\} \subseteq \{1, 2, 3\}$ zincirleri.
:::

::: answer chk:cho-weak-forms
1. Birincisi $n$ üzerinde tümevarımla hiçbir aksiyom gerektirmez. İkincisi sayılabilir seçim gerektirir. Üçüncüsü bağımlı seçim gerektirir, çünkü her terim kendinden öncekine bağlıdır.
2. Hayır. $k < 2$ için $k \mapsto 2n + k$ dönüşümü her $n$ için $A_n$'yi bir kuralla listeler, bu yüzden seçim gerekmez.
3. $f(A_n) = \sqrt{n + 2}$ olsun, yani pozitif kök.
:::

## Alıştırmalar

::: solution exr:cho-finite-families
1. $\{(\{1, 2\}, 1), (\{3\}, 3), (\{2, 5, 7\}, 2)\}$.
2. $2 \cdot 1 \cdot 3 = 6$ seçim fonksiyonu vardır.
3. $k_1 k_2 \cdots k_n$ seçim fonksiyonu vardır. Kümeler ayrıktır, bu yüzden bir seçim fonksiyonunun görüntü kümesi bir transversaldir ve her transversal tek bir seçim fonksiyonunun görüntü kümesidir. Dolayısıyla $k_1 k_2 \cdots k_n$ transversal da vardır.
:::

::: solution exr:cho-maximal-small
1. Maksimal elemanlar $6$, $7$, $8$, $9$ ve $10$'dur. En büyük eleman yoktur.
2. Maksimal elemanlar $\{1, 2\}$, $\{1, 3\}$ ve $\{2, 3\}$'tür. En büyük eleman yoktur.
3. Maksimal eleman yoktur ve en büyük eleman da yoktur.
:::

::: solution exr:cho-chains-bounds
1. Bir üst sınır her $n$'yi içerir, yani $\omega$'dır. Böylece $\omega$ tek üst sınırdır ve en küçüğüdür.
2. $\tfrac{1}{2} \le x < 1$ olan her $x$, $(0, \tfrac{1}{2})$ için bir üst sınırdır. $(0, 1)$ zincirinin $(0, 1)$ içinde üst sınırı yoktur.
3. $x \in (0, 1)$ için $(x + 1)/2$ noktası daha büyüktür ve $(0, 1)$ içindedir. Sağlanmayan hipotez, her zincirin bir üst sınırının olmasıdır: $(0, 1)$ zincirinin üst sınırı yoktur.
:::

::: solution exr:cho-forms-proof
Madde 2, madde 1'i gerektirir. $\mathcal{F}$ boş olmayan kümelerden oluşan bir küme olsun ve onu kendisiyle indisleyin: $X \in \mathcal{F}$ için $A_X = X$. $\prod_{X \in \mathcal{F}} X$ çarpımının bir elemanı, $f(X) \in X$ koşulunu sağlayan, $\mathcal{F}$ üzerinde bir $f$ fonksiyonudur, yani bir seçim fonksiyonudur.

Madde 3, madde 2'yi gerektirir. $A = \{(i, a) : i \in I, a \in A_i\}$ olsun ve $p(i, a) = i$ alın. Her $A_i$ boş olmadığı için $p$, $I$ üzerine örten bir fonksiyondur. $g$ bir sağ ters olsun. O zaman bir $a_i \in A_i$ için $g(i) = (i, a_i)$ olur ve $i \mapsto a_i$ çarpımın içindedir.
:::

::: solution exr:cho-independent-graph
1. $P$, bağımsız kümelerin kümesi olsun ve kapsama ile sıralansın. $\emptyset$ onun içindedir. $C$ boş olmayan bir zincir olsun ve $U = \bigcup C$ alın. $U$'nun iki köşesi $C$'nin $X$ ve $Y$ elemanlarında yer alır ve bunlardan biri ötekini içerir. Böylece ikisi de aynı bir bağımsız kümede yer alır ve komşu değildirler. Dolayısıyla $U \in P$, $C$'nin bir üst sınırıdır. Zorn lemması bir maksimal eleman verir.
2. Hiçbir iki çift sayı komşu değildir. Tek sayı olan her $n$, çift sayı olan $n - 1$ ile komşudur, bu yüzden tek sayıların hiçbiri eklenemez. $\{1, 4, 6, 8, 10, \dots\}$ kümesi bağımsızdır ve maksimaldir: $0$ ve $2$, $1$ ile komşudur, $3$ ve $5$, $4$ ile komşudur ve $n \ge 7$ olan her $n$ tek sayısı, $n - 1$ ile komşudur.
:::

::: solution exr:cho-finite-extension
$(A, \le)$ sonlu olsun. $A$ boşsa boş liste işe yarar. Değilse $A$'nın bir minimal elemanı $m$ vardır: herhangi bir noktadan başlayın ve inebildiğiniz sürece inin, $A$ sonlu olduğu için bu durur. Tümevarımla $A \setminus \{m\}$ kümesinin bir $L$ doğrusal genişlemesi vardır. $m$'yi $L$'nin önüne koyun. $x < y$ ise $m$ minimal olduğu için $y \ne m$'dir. $x = m$ ise $x$ önce gelir. Değilse $x$, $L$ içinde $y$'den önce gelir.

$\le$ tam sıralama değilse, karşılaştırılamayan $a$ ve $b$ alın. @thm:cho-szpilrajn içindeki, $a$'yı $b$'den önce koyan $M'$ sıralaması bir kısmi sıralamadır (@exr:cho-szpilrajn-step) ve $a$'nın $b$'den önce geldiği bir doğrusal genişlemesi vardır. Aynı biçimde $b$'nin $a$'dan önce geldiği bir doğrusal genişleme de vardır. Demek ki iki doğrusal genişleme vardır.
:::

::: solution exr:cho-count-extensions
1. $1$, $2$, $6$, $24$, $120$. Noktaların her sıralaması bir genişlemedir, bu yüzden $n!$ tane vardır.
2. $2$. $(0, 0)$ noktası ilk, $(1, 1)$ noktası son gelir ve $(0, 1)$ ile $(1, 0)$ iki sırayla da gelebilir.
3. $48$.
4. $5$, @fig:cho-szpilrajn içindeki ve paketin testindeki gibi.
:::

::: solution exr:cho-szpilrajn-step
$M'$, $M$'yi içerir, bu yüzden yansıyandır.

Ters simetri. $(x, y)$ ve $(y, x)$, $M'$ içinde olsun. İkisi de $M$ içindeyse $x = y$ olur. $(x, y)$ yeniyse ve $(y, x) \in M$ ise $b \mathrel{M} y \mathrel{M} x \mathrel{M} a$ olur, yani $b \mathrel{M} a$ çıkar, bu yanlıştır. İkisi de yeniyse $b \mathrel{M} x$ ve $x \mathrel{M} a$ olur, yani yine $b \mathrel{M} a$ çıkar.

Geçişkenlik. $(x, y)$ ve $(y, z)$, $M'$ içinde olsun. İkisi de $M$ içindeyse $(x, z)$ de oradadır. $(x, y)$ yeniyse ve $(y, z) \in M$ ise $x \mathrel{M} a$ ve $b \mathrel{M} y \mathrel{M} z$ olur, bu yüzden $(x, z)$ yenidir. $(x, y) \in M$ ve $(y, z)$ yeniyse $x \mathrel{M} y \mathrel{M} a$ ve $b \mathrel{M} z$ olur, bu yüzden $(x, z)$ yenidir. İkisinin de yeni olması $b \mathrel{M} y$ ve $y \mathrel{M} a$ verirdi, bu yanlıştır.
:::

::: solution exr:cho-zorn-from-hausdorff
$P$, her zincirinin bir üst sınırı olan bir kısmi sıralı küme olsun. Hausdorff maksimallik ilkesi gereğince $\emptyset$ zinciri, maksimal bir $C$ zincirinin alt kümesidir. $u$, $C$'nin bir üst sınırı olsun. Bir $v \in P$ için $u < v$ olsaydı, her $c \in C$ için $c \le u < v$ olurdu, bu yüzden $v \notin C$ olurdu ve $C \cup \{v\}$ daha büyük bir zincir olurdu. Bu yanlıştır, dolayısıyla $u$ maksimaldir.
:::

::: solution exr:cho-comparability-choice
$i \colon A \to \alpha$, bir ordinale giden bir birebir fonksiyon olsun. O zaman ancak ve ancak $i(a) < i(b)$ ise $a \prec b$ diye tanımlanan bağıntı, $A$ üzerinde bir iyi sıralamadır ve $\alpha$'nın bir alt kümesinin kopyasıdır. Böylece her kümenin bir iyi sıralaması vardır ve @thm:cho-equivalence içindeki 2. önermenin 1. önermeyi gerektirdiğinin ispatı bir seçim fonksiyonu verir. @prop:cho-comparability, $A$'yı $h(A)$ ordinaliyle karşılaştırır ve $h(A)$'dan $A$'ya birebir fonksiyon yoktur, bu yüzden $A$'dan $h(A)$'ya birebir bir fonksiyon vardır. @thm:crd-hartogs ispatı, $A$'nın iyi sıralı alt kümelerinin sıra tiplerini $h(A)$ kümesinde toplamak için değiştirme aksiyomunu kullanır.
:::

::: solution exr:cho-tukey-choice
$\Phi$, $\mathcal{F}$'nin kısmi seçim fonksiyonlarının kümesi olsun. Bir $g$ kümesi, ancak ve ancak iki koşul sağlanırsa $\Phi$ içindedir. $g$'nin her elemanı, $X \in \mathcal{F}$ ve $x \in X$ olan bir $(X, x)$ ikilisidir. $g$'nin hiçbir iki ikilisinin birinci bileşeni aynı, ikinci bileşeni farklı değildir. Her koşul $g$'nin bir ya da iki elemanıyla ilgilidir, bu yüzden ancak ve ancak $g$'nin her sonlu alt kümesi $\Phi$ içindeyse $g \in \Phi$ olur. Ayrıca $\emptyset \in \Phi$. Tukey lemması gereğince $\Phi$'nin maksimal bir $g$ elemanı vardır. @thm:cho-equivalence içindeki 3'ün 1'i gerektirdiğinin ispatındaki gibi $\operatorname{dom} g = \mathcal{F}$ olur.
:::

::: solution exr:cho-dc-cc
$S$, $a_i \in A_i$ olan $(a_0, \dots, a_{n-1})$ sonlu dizilerinin kümesi olsun; boş dizi de buna dahildir. $t$, $s$'yi bir terimle genişletiyorsa $s \mathrel{R} t$ olsun. $n$ uzunluğundaki bir dizinin bir genişlemesi vardır, çünkü $A_n$ boş değildir ve bu tek bir seçimdir. $\mathsf{DC}$ gereğince $s_0 \mathrel{R} s_1 \mathrel{R} \cdots$ dizisi vardır. Her $s_{k+1}$, $s_k$'yı genişletir, bu yüzden $s_k$'ların birleşimi, $f(n) \in A_n$ olan, $\omega$ üzerinde bir $f$ fonksiyonudur. $\{A_n : n \in \omega\}$ kümesi için, $A_n = X$ olan en küçük $n$ için $c(X) = f(n)$ olsun. O zaman $c$ bir seçim fonksiyonudur.
:::

::: solution exr:cho-total-order
1. $A$ üzerindeki eşitlik bağıntısı bir kısmi sıralamadır. @thm:cho-szpilrajn gereğince bir doğrusal genişlemesi vardır, yani $A$ üzerinde bir tam sıralama.
2. Boş olmayan her alt kümesinin bir en küçük elemanı olduğu bir tam sıralama, @def:wo-well-order gereğince bir iyi sıralamadır. Fonksiyon yalnızca bu en küçük elemanları adlandırır.
3. Madde 1'deki tam sıralamanın en küçük elemanları olması gerekmez. $\mathbb{R}$ üzerinde bu sıralama, $(0, 1)$'in en küçük elemanı olmadığı olağan sıralama olabilir. @thm:cho-szpilrajn ispatı en küçük elemanlar üzerinde hiçbir kontrol sağlamaz.
:::

::: solution exr:cho-zermelo-proofs
Bu bir okuma alıştırmasıdır. Her ispatın seçim fonksiyonunu nerede getirdiğini, fonksiyonu hangi kümelere uyguladığını ve kümenin her elemanının bir yer aldığı sonucuna nasıl vardığını karşılaştırın. Sonra Hartogs sayısının listeyi durdurduğu @thm:cho-well-ordering özyinelemesiyle karşılaştırın.
:::

::: solution exr:cho-zorn-paper
Bu bir okuma alıştırmasıdır. İlkeyi, Kısım 7.3'teki zincir, üst sınır ve maksimal eleman sözcükleriyle yazın. Her uygulama için küme ailesini, zinciri ve üst sınır olarak kullanılan birleşimi bulun. Kısım 7.5'in vektör uzaylarının tabanları için kullandığı Tukey lemmasının ispatı (@prop:cho-tukey) örnek alınacak modeldir.
:::

::: solution exr:cho-kuratowski-paper
Bu bir okuma alıştırmasıdır. İlkenin hipotezini, Zorn lemmasındaki “her zincirin bir üst sınırı vardır” ile ve Tukey lemmasındaki sonlu karakterle karşılaştırın. Makalenin ispat için daha önceki hangi ilkeyi kullandığını not edin ve bunu @thm:cho-zorn ispatıyla karşılaştırın.
:::

::: solution exr:cho-szpilrajn-paper
Bu bir okuma alıştırmasıdır. Makalenin sıralamaya karşılaştırılamayan iki noktadan oluşan bir ikiliyi eklediği adımı bulun ve kurduğu sıralamayı @thm:cho-szpilrajn ve @exr:cho-szpilrajn-step içindeki $M'$ ile karşılaştırın.
:::
