---
title: Baire kategorisi
source: content/F9-forcing/04-forcing-posets/05-fpos-baire.md
source_hash: "16c7c913"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Baire kategori teoremi, bir tam metrik uzayda sayılabilir sayıda yoğun açık kümenin kesişiminin yoğun olduğunu söyler. Rasiowa ve Sikorski'nin lemması, bir filtrenin sayılabilir sayıda yoğun kümeyle kesiştiğini söyler. Belli bir kısmi sıralı küme için bunlar aynı teoremdir. İlk okumada bu kısmı atlayabilirsiniz.

## Düğümler ve dallar

$D$, $2^{<\omega}$ içindeki, bir 0 ve onun hemen ardından gelen bir 1 içeren bütün dizilerin kümesi olsun. Bu, @fig:fpos-dense içinde solda duran yoğun kümedir. Hangi sonsuz $x \in 2^\omega$ dizileri $D$'nin bir düğümünden geçer? Bir 0'dan sonra hiçbir 1'in gelmediği diziler dışında hepsi. Bu istisnalar $000\dots$, $1000\dots$, $11000\dots$ ve bu biçimde devam eden diziler ile $1111\dots$ dizisidir. Demek ki yoğun düğüm kümesi büyük bir dal kümesi verir (@fig:fpos-baire) ve yalnızca sayılabilir sayıda dal ondan kaçınır.

::: figure fig:fpos-baire {fig=f9-fpos-baire width=0.95}
$2^{<\omega}$ ağacında renkli çizilmiş yoğun bir düğüm kümesi ve bu düğümlerden geçen dalların kümesi. En altta dallar bir doğrunun noktalarıdır ve renkli aralıklar, kümenin ilk düğümleri için $N_s$ kümeleridir. Bütün düğümlerin aralıkları birlikte yoğun bir açık küme oluşturur.
:::

$2^\omega$ uzayı, bütün $x: \omega \to 2$ fonksiyonlarının kümesidir. Bu uzay [[cantor-cube]] topolojisini taşır (@def:tych-cantor-cube). $p \in \operatorname{Fn}(\omega, 2)$ için $N_p = \{x \in 2^\omega : p \subseteq x\}$ olsun. $N_p$ kümeleri topolojinin bir tabanını oluşturur. $q \le p$ ise $N_q \subseteq N_p$ olur. Ayrıca $N_p \cap N_q \ne \emptyset$ olması, ancak ve ancak $p$ ile $q$ bağdaşıyorsa doğrudur ve bu durumda $N_p \cap N_q = N_{p \cup q}$ olur.

## Sözlük

::: theorem thm:fpos-baire (Yoğun kümeler ve yoğun açık kümeler)
$\mathbb{P} = \operatorname{Fn}(\omega, 2)$ olsun. $D \subseteq \mathbb{P}$ için $U_D = \bigcup_{p \in D} N_p$ olsun. $U \subseteq 2^\omega$ için $D_U = \{p \in \mathbb{P} : N_p \subseteq U\}$ olsun. $x \in 2^\omega$ için $G_x = \{p \in \mathbb{P} : p \subseteq x\}$ olsun.

1. $U_D$ kümesi açıktır. Bu küme $2^\omega$ içinde ancak ve ancak $D$ ön yoğun ise yoğundur. Özel olarak $U_D$, her yoğun $D$ kümesi için yoğun ve açıktır.
2. $U$ açık olsun. O zaman $U = U_{D_U}$ olur ve $D_U$ açık bir koşul kümesidir. $U$, $2^\omega$ içinde ancak ve ancak $D_U$, $\mathbb{P}$ içinde yoğun ise yoğundur.
3. $G_x$, bütün $\{p : n \in \operatorname{dom}(p)\}$ kümeleriyle kesişen bir filtredir ve $G_x \cap D \ne \emptyset$ olması ancak ve ancak $x \in U_D$ ise doğrudur.
:::

::: proof
*Madde 1.* $U_D$ açık kümelerin bir birleşimidir. Ancak ve ancak her $N_q$ taban kümesiyle kesişiyorsa yoğundur. Bu, her $q$ için $N_p \cap N_q \ne \emptyset$ olan, yani $p$ ile $q$ bağdaşacak biçimde bir $p \in D$ bulunduğunu söyler. Demek ki bu, $D$'nin ön yoğun olduğunu söyler.

*Madde 2.* $q \le p$ ve $N_p \subseteq U$ ise $N_q \subseteq U$ olur. Demek ki $D_U$ açıktır. Açık bir küme, içerdiği taban kümelerinin birleşimidir, bu yüzden $U = U_{D_U}$ olur. $D_U$ yoğun ise madde 1 gereğince $U$ yoğundur. Şimdi $U$ yoğun olsun ve $p \in \mathbb{P}$ olsun. $N_p \cap U$ açık kümesi boş değildir. Demek ki bir $x$ noktasını ve $x \in N_q$ olan bir $N_q$ taban kümesini içerir. $p$ ve $q$ koşullarının her ikisi de $x$'in parçalarıdır, bu yüzden $p \cup q$ bir koşuldur. Bu koşul $p$'yi genişletir ve $N_{p \cup q} \subseteq N_q \subseteq U$ olur, dolayısıyla $p \cup q \in D_U$ olur.

*Madde 3.* Bir filtrenin üç özelliği Kısım 4.3'teki gibi sağlanır. Bir $p$ koşulu ancak ve ancak $p \in D$ ve $x \in N_p$ ise $G_x \cap D$ içindedir.
:::

Şimdi iki teoremi karşılaştırabiliriz. $2^\omega$ uzayının bir tam metriği vardır: $n$, $x(n) \ne y(n)$ olan ilk yer ise $d(x, y) = 2^{-n}$. Demek ki @thm:baire-category bu uzaya uygulanır. $U_0, U_1, \dots$ yoğun açık kümeler ve $N_p$ bir taban kümesi olsun. Madde 2 gereğince $D_{U_n}$ kümeleri yoğundur. Listeye $\{p : n \in \operatorname{dom}(p)\}$ yoğun kümelerini ekleriz. @lem:fpos-rasiowa-sikorski gereğince $p \in G$ olan bir $G$ filtresi bunların hepsiyle kesişir. O zaman $x = \bigcup G$, $\omega$'dan $2$'ye bir fonksiyondur; $x \in N_p$ ve her $n$ için $x \in U_n$ olur. Bu, $2^\omega$ için Baire kategori teoremini ispatlar. Öbür yönde, madde 1 yoğun $D_n$ kümelerini yoğun açık $U_{D_n}$ kümelerine dönüştürür. Bunların kesişimindeki bir $x \in N_p$ noktası, lemmanın istediği $G_x$ filtresini verir.

Sayılabilir bir model için, jenerik bir filtrenin varlığından daha fazlasını elde ederiz.

::: corollary cor:fpos-generic-residual (Gerçek sayıların çoğu jeneriktir)
$M$, ZFC'nin sayılabilir geçişken bir modeli olsun. $G_x$, $\operatorname{Fn}(\omega, 2)$ üzerinde $M$'ye göre jenerik olacak biçimdeki bütün $x \in 2^\omega$ noktalarının kümesi, $2^\omega$ içinde bir [[residual-set]] olur.
:::

::: proof
Madde 3 gereğince bu küme, bütün yoğun $D \in M$ kümeleri için $U_D$ kümelerinin kesişimidir. Bunların sayısı sayılabilirdir ve her biri yoğun ve açıktır. Demek ki kesişim rezidüeldir (@prop:baire-residual-dense-open).
:::

Buradaki “çoğu” sözcüğü kategori anlamındadır. Kısım 4.1'de jenerik bir gerçek sayının yazı tura atışlarının sonucuna benzemediğini gördük. Olasılık anlamında hemen hemen hiçbir gerçek sayı jenerik değildir. Gerçekten, $p_0, p_1, \dots$, $M$ içindeki koşulların bir listesi ve $k \in \omega$ olsun. $M$ içinde, en az $n + k + 1$ elemanı olan $q_n \le p_n$ koşullarını seçin. $\{q_0, q_1, \dots\}$ kümesi yoğundur ve $M$ içindedir, bu yüzden her jenerik gerçek sayı en az bir $N_{q_n}$ içinde bulunur. Bir yazı tura atışları dizisi, her $k$ için, bu kümelerden birinde en çok $\sum_n 2^{-(n + k + 1)} = 2^{-k}$ olasılıkla bulunur.

## Kısmi sıralı kümeyle Cantor'un teoremi

Adım adım yapılan başka inşalar da aynı biçimde okunabilir. Bir [[dense-linear-order]] herhangi iki elemanının arasında üçüncü bir eleman içerir; ilk elemanı ve son elemanı yoksa uç noktası yoktur. Cantor, böyle iki sıralamanın sayılabilir olmaları ve boş olmamaları durumunda izomorf olduğunu ispatladı. F3'te bu, @exr:wo-embed-in-q alıştırmasıdır.

$\mathbb{Q}$ ve $\mathbb{Q} \setminus \{0\}$ sıralamaları buna bir örnektir. $1$'i $5$'e ve $2$'yi $6$'ya gönderdiğimizi varsayalım. $3/2$ nereye gidebilir? 5 ile 6 arasındaki herhangi bir sayı olabilir. Peki hangi sayı $-7$'ye gidebilir? 1'den küçük herhangi bir sayı. Her sonlu parça genişletilebilir.

::: theorem thm:fpos-back-and-forth (Bir izomorfizmanın sonlu parçaları)
$A$ ve $B$, boş olmayan, sayılabilir, uç noktası olmayan yoğun doğrusal sıralamalar olsun. $\mathbb{P}$, $\operatorname{dom}(p) \subseteq A$ olan, değerleri $B$ içinde bulunan ve $a < a'$ olduğunda $p(a) < p(a')$ veren bütün sonlu $p$ fonksiyonlarının kümesi olsun. Sıralama $p \le q \iff p \supseteq q$ ile verilir.

1. Her $a \in A$ için $D_a = \{p : a \in \operatorname{dom}(p)\}$ kümesi yoğundur. Her $b \in B$ için $E_b = \{p : b \in \operatorname{ran}(p)\}$ kümesi yoğundur.
2. $\mathbb{P}$ üzerindeki bir $G$ filtresi her $D_a$ ve her $E_b$ ile kesişiyorsa $\bigcup G$, $A$'dan $B$'ye bir izomorfizmadır.
3. Her $p \in \mathbb{P}$ için $p \subseteq f$ olan bir $f: A \to B$ izomorfizması vardır.
:::

::: proof
*Madde 1.* $p = \{(a_1, b_1), \dots, (a_n, b_n)\}$ ve $a_1 < \dots < a_n$ olsun, dolayısıyla $b_1 < \dots < b_n$ olur. $a \notin \operatorname{dom}(p)$ olsun. $a_i < a < a_{i + 1}$ ise $b_i < b < b_{i + 1}$ olan bir $b$ seçin. $a < a_1$ ya da $a_n < a$ ise $b < b_1$ ya da $b > b_n$ olan bir $b$ seçin. $n = 0$ ise herhangi bir $b \in B$ alın. Bu elemanlar vardır, çünkü $B$ yoğundur, uç noktası yoktur ve boş değildir. O zaman $p \cup \{(a, b)\} \in D_a$ olur. $A$ ile $B$'nin yerleri değiştirilince aynı akıl yürütme $E_b$'nin yoğun olduğunu gösterir.

*Madde 2.* $f = \bigcup G$ olsun. İki $(a, b), (a', b') \in f$ ikilisi $G$'nin iki elemanında bulunur, dolayısıyla ortak bir $r \in G$ genişlemesinde bulunur. $r$ kesin artan bir fonksiyon olduğu için $a = a'$ eşitliği $b = b'$ verir ve $a < a'$ eşitsizliği $b < b'$ verir. Demek ki $f$ kesin artan bir fonksiyondur. $G$ her $D_a$ ile kesiştiği için tanım kümesi $A$'dır ve $G$ her $E_b$ ile kesiştiği için görüntü kümesi $B$'dir.

*Madde 3.* $D_a$ ve $E_b$ kümelerinin sayısı sayılabilirdir. @lem:fpos-rasiowa-sikorski gereğince $p \in G$ olan bir $G$ filtresi bunların hepsiyle kesişir.
:::

F3'teki ispatta $A$ ve $B$'nin elemanları sırayla ele alınır. Şimdi adımların sırasının önemli olmadığını görüyoruz. Ayrıca yoğun ve sayılabilir sayıda oldukları sürece, yeni bir ispat yapmadan başka istekler de ekleyebiliriz. @exr:fpos-two-colors bunu yapar.

“Sayılabilir” sözcüğü atılamaz. $A = \mathbb{R}$ ve $B = \mathbb{R} \setminus \{0\}$ olsun. Madde 1 ve ispatı doğru kalır, bu yüzden bütün $D_a$ ve $E_b$ kümeleri yoğundur. Ama hiçbir filtre bunların hepsiyle birden kesişmez. Böyle bir filtre bir izomorfizma verirdi. Oysa $\mathbb{R}$ içinde boş olmayan her sınırlı kümenin bir en küçük üst sınırı vardır, $\mathbb{R} \setminus \{0\}$ içinde ise negatif sayıların en küçük üst sınırı yoktur. Hangi kısmi sıralı kümeler sayılabilirden daha çok sayıda yoğun kümeye izin verir? Bu, Kısım 9.2'nin sorusudur.

::: pitfall
Bu $\mathbb{P}$ kısmi sıralı kümesi üzerinde $M$'ye göre jenerik bir filtre, $M$ içinde olmayan bir izomorfizma verir, çünkü $\mathbb{P}$ atomsuzdur. Ama $A$ ve $B$, $M$ içinde sayılabilir ise $M$ bunların izomorf olduğunu zaten bilir.
:::

::: check chk:fpos-baire
1. $D = \{p \in \operatorname{Fn}(\omega, 2) : p(k) = 1 \text{ en az bir sayı için: } k\}$ olsun. $U_D$ nedir? Yoğun mudur?
2. $a \in 2^\omega$ olsun. Hangi $D$ koşul kümesi $U_D = 2^\omega \setminus \{a\}$ verir?
3. $\mathbb{Q}$ sıralamasının kendisiyle, 0'ı 1'e, 1'i 5'e ve 2'yi 6'ya gönderen bir izomorfizması var mıdır? 0'ı 1'e ve 1'i 0'a gönderen bir izomorfizması var mıdır?
:::
