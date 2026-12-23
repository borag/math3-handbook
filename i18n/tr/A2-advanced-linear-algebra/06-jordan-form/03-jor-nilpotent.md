---
title: Nilpotent operatörler
source: content/A2-advanced-linear-algebra/06-jordan-form/03-jor-nilpotent.md
source_hash: "05209850"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her $G_\lambda$ genelleştirilmiş özuzayında $T - \lambda$ operatörü nilpotenttir. Bu yüzden Jordan biçimi tek bir soruya iner: iyi seçilmiş bir tabanda nilpotent bir operatör nasıl görünür? Bu kısımda $N$, $\dim V = n$ olan $V$ üzerinde nilpotent bir operatördür. Rankları $r_k = \operatorname{rank} N^k$ ile gösterilir; $r_0 = n$ olur.

::: definition def:jor-chain (Jordan zinciri)
$u \neq 0$ olsun ve $k \geq 1$, $N^k u = 0$ olan en küçük sayı olsun. $N$'nin $u$ tarafından üretilen **Jordan zinciri** (Jordan chain) şu listedir:
$$ N^{k-1} u, \; N^{k-2} u, \; \dots, \; N u, \; u $$
Buna kısaca $u$'nun zinciri de denir. Zincirin uzunluğu $k$'dir. İlk vektör $N^{k-1} u$, $N$'nin $0$ özdeğeri için bir özvektörüdür. $V$'nin ayrık zincirlerin birleşimi olan bir tabanına $N$ için bir **zincir tabanı** (chain basis) denir.
:::

::: lean def:jor-chain
:::

$N$ operatörü bir zincirin her vektörünü bir yer sola kaydırır ve ilk vektörü $0$'a gönderir. Bu yüzden bir zincir tabanında $N$'nin matrisi blok köşegendir ve her zincir için bir blok vardır. Uzunluğu $k$ olan bir zincirin bloğu, köşegenin hemen üstünde birler, başka yerlerde sıfırlar bulunan $k \times k$ matristir. Bu matrisin $j$. sütunu $e_{j-1}$'dir, çünkü $N$ zincirin $j$. vektörünü $(j-1)$. vektörüne gönderir. Bunlar @fig:jor-opening içindeki matrislerdir.

::: example ex:jor-chains (Bir zincir tabanı)
@ex:jor-four örneğindeki $N = A - 2I$ matrisini alın. $e_1$ vektörü, $N^3 = 0$ olduğundan uzunluğu $3$ olan şu zinciri üretir:
$$ N^2 e_1 = (1, 0, 1, 2), \qquad N e_1 = (0, -1, 0, -1), \qquad e_1, $$
Burada $N^2 e_1$ özvektörü, $(1, 0, 1, 0)$ ve $e_4$ tarafından gerilen $\ker N$ düzleminde yer alır. $e_4$ vektörü de $\ker N$ içindedir ve $N^2 e_1$'in bir katı değildir. Bu yüzden $e_4$, uzunluğu $1$ olan bir zincir üretir. Bu dört vektör bir zincir tabanı oluşturur. $S = [\, N^2 e_1 \mid N e_1 \mid e_1 \mid e_4 \,]$ için şu eşitlik vardır:
$$ S^{-1} N S = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix}. $$
@fig:jor-chain-basis içindeki resim iki zinciri gösterir.
:::

::: figure fig:jor-chain-basis {fig=a2-jor-chain-basis width=0.85}
@ex:jor-chains örneğindeki zincir tabanı. Her ok, $N = A - 2I$ operatörünün bir adımıdır. $e_1$'in zincirinin uzunluğu $3$, $e_4$'ün zincirinin uzunluğu $1$'dir. İki zincir de $\ker N$ içinde biter ve son oklar $0$'a gider.
:::

::: lemma lem:jor-chain-independent (Bir zincir bağımsızdır) {lean="none: this library proves it only inside the chain basis theorem, and it has not stated it alone yet"}
Bir zincirin vektörleri doğrusal bağımsızdır.
:::

::: proof
$\sum_{j=0}^{k-1} a_j N^j u = 0$ olsun ve bir $a_j \neq 0$ olduğunu varsayalım. $i$, $a_i \neq 0$ olan en küçük sayı olsun. $N^{k-1-i}$ operatörünü uygulayalım. $j > i$ olan her terim $a_j N^{k-1-i+j} u = 0$ olur, çünkü $k - 1 - i + j \geq k$. Geriye $a_i N^{k-1} u = 0$ kalır. Ama $N^{k-1} u \neq 0$ olduğundan $a_i = 0$ bulunur. Bu bir çelişkidir.
:::

@ex:jor-chains örneğinin gösterdiği gibi, tek bir zincir $V$'yi her zaman doldurmaz. Teorem, uygun bir zincir kümesinin her zaman doldurduğunu söyler.

::: theorem thm:jor-nilpotent-structure (Zincir tabanları vardır)
$V \neq \{0\}$ sonlu boyutlu bir uzay olmak üzere, $V$ üzerindeki her nilpotent $N$ operatörünün bir zincir tabanı vardır.
:::

::: proof
$n = \dim V$ üzerinden tümevarım kullanırız. $N = 0$ ise her taban, zincirlerinin uzunluğu $1$ olan bir zincir tabanıdır. Bu, $n = 1$ durumunu da kapsar. $N \neq 0$ olsun. Nilpotent bir operatör birebir değildir, bu yüzden $W = N(V)$ uzayının boyutu $n$'den küçüktür. $W$, $N$ altında değişmezdir ve $N|_W$ nilpotenttir. $W = \{0\}$ olsaydı $N = 0$ olurdu, bu yüzden $W \neq \{0\}$ olur. Tümevarım gereğince $W$'nin, uzunlukları $k_1, \dots, k_s$ olan ve $w_1, \dots, w_s$ tarafından üretilen zincirlerden oluşan bir zincir tabanı vardır.

Her $w_i$, $N(V)$ içindedir, yani bir $u_i$ için $w_i = N u_i$ olur. $u_i$'nin zinciri, $w_i$'nin zincirinin sonuna $u_i$ eklenmiş hâlidir ve uzunluğu $k_i + 1$'dir. İlk vektörü $N^{k_i} u_i = N^{k_i - 1} w_i$, $\ker N$ içindedir. Bu $s$ ilk vektör $W$'nin tabanının bir parçasıdır, bu yüzden bağımsızdır. Bunları $z_1, \dots, z_t$ vektörleriyle $\ker N$'nin bir tabanına tamamlayalım. Her $z_l$ uzunluğu $1$ olan bir zincirdir.

Daha uzun zincirlerin ve $z_l$ vektörlerinin $V$'nin bir tabanını oluşturduğunu iddia ediyoruz. Rank-sıfırlık teoremi gereğince sayıları şudur:
$$ \sum_{i=1}^{s} (k_i + 1) + t = \dim W + (s + t) = \dim N(V) + \dim \ker N = n, $$
Bu yüzden bağımsız olduklarını göstermek yeter. Şunu alalım:
$$ \sum_{i=1}^{s} \sum_{j=0}^{k_i} a_{ij} N^j u_i + \sum_{l=1}^{t} c_l z_l = 0. $$
$N$'yi uygulayalım. $j = k_i$ olan terimler ve $z_l$ vektörleri $0$'a gider ve geriye $\sum_i \sum_{j < k_i} a_{ij} N^j w_i = 0$ kalır. Bunlar $W$'nin zincir tabanının vektörleridir, bu yüzden $j < k_i$ için $a_{ij} = 0$ olur. Geriye $\sum_i a_{i k_i} N^{k_i} u_i + \sum_l c_l z_l = 0$ kalır. Bu, $\ker N$'nin bir tabanının doğrusal bileşimidir. Bu yüzden bütün katsayılar $0$'dır.
:::

::: lean thm:jor-nilpotent-structure
:::

İspat bir algoritmadır, ama zincirlerin uzunluklarını hiç taban kullanmadan bilmenin daha hızlı bir yolu vardır. Zincirleri, en uzunu başta olmak üzere, yan yana nokta sütunları olarak yazın. Her zincirin ilk vektörünü, yani özvektörü, en üst satıra koyun. Bu durumda $N$ her noktayı bir satır yukarı kaydırır ve en üst satırdaki noktaları $0$'a gönderir.

::: definition def:jor-dot-diagram (Nokta diyagramı) {lean="none: the dot diagram is a picture of the lengths of the chains, and this library gives these lengths as numbers, not as a diagram"}
$N$ operatörünün, uzunlukları $k_1 \geq k_2 \geq \dots \geq k_s$ olan zincirlerden oluşan bir zincir tabanı olsun. Bu zincir tabanının **nokta diyagramı** (dot diagram), üstten hizalanmış $s$ nokta sütunundan oluşur ve $i$. sütunda $k_i$ nokta vardır.
:::

Nokta diyagramının sütunları, $n$'nin bir [bölüntü]{.idx}sü olan $k_1 \geq \dots \geq k_s$ uzunluklarını verir. Satırlar $n$'nin ikinci bir bölüntüsünü, yani eşlenik bölüntüyü verir: $j$. satırda, uzunluğu en az $j$ olan her zincir için bir nokta vardır. Sıradaki önerme satırları ranklardan okur.

::: proposition prop:jor-dot-rows (Nokta diyagramının satırları) {lean="none: the statement uses the rows of the dot diagram as sets of vectors, which this library does not have"}
$N$ nilpotent olsun ve rankları $r_k = \operatorname{rank} N^k$ olsun. $N$'nin her zincir tabanının nokta diyagramında:

1. $1$'den $k$'ye kadar olan satırlardaki noktalar $\ker N^k$'nin bir tabanını oluşturur;
2. $k$. satırda $r_{k-1} - r_k$ nokta vardır;
3. uzunluğu tam olarak $k$ olan zincirlerin sayısı $r_{k-1} - 2 r_k + r_{k+1}$'dir.
:::

::: proof
$N^k$ operatörü her noktayı $k$ satır yukarı kaydırır ve bir nokta en üst satırdan çıkacaksa onu $0$'a gönderir. Bu yüzden $N^k$, $1$'den $k$'ye kadar olan satırlardaki noktaları $0$'a gönderir ve diğer noktaları diyagramın birbirinden farklı noktalarına gönderir. $k$. satırın altındaki noktaların görüntüleri birbirinden farklı taban vektörleridir, bu yüzden bağımsızdır ve $N^k$'nin rankı $k$. satırın altındaki nokta sayısıdır. Böylece $1$'den $k$'ye kadar olan satırlardaki noktaların sayısı $n - r_k = \dim \ker N^k$ olur ve bu noktalar $\ker N^k$ içindedir. Bu, madde 1'i ispatlar. $k$. satırda $(n - r_k) - (n - r_{k-1}) = r_{k-1} - r_k$ nokta vardır, bu da madde 2'dir. Bir zincirin uzunluğu ancak ve ancak $k$. satırda noktası olup $(k + 1)$. satırda noktası yoksa tam olarak $k$'dir. Bu da madde 3'ü verir.
:::

Demek ki nokta diyagramı zincir tabanına bağlı değildir: $N$'nin her zincir tabanında her uzunlukta aynı sayıda zincir vardır. @fig:jor-dot-diagram içindeki resim, boyutu $7$ olan bir uzayda zincir uzunlukları $4$, $2$ ve $1$ olan nilpotent bir operatörü gösterir.

::: figure fig:jor-dot-diagram {fig=a2-jor-dot-diagram width=0.8}
Zincir uzunlukları $4$, $2$ ve $1$ olan nilpotent bir $N$ operatörünün nokta diyagramı, yani $n = 7$. Ranklar $r_0, \dots, r_4 = 7, 4, 2, 1, 0$'dır. $k$. satırda $r_{k-1} - r_k$ nokta vardır: $3, 2, 1, 1$. Sütunlar $4 + 2 + 1$ bölüntüsünü, satırlar eşlenik bölüntü olan $3 + 2 + 1 + 1$'i verir.
:::

@ex:jor-four örneğindeki $N = A - 2I$ için $4, 2, 1, 0$ ranklarından $2$, $1$ ve $1$ noktalı satırlar çıkar. Diyagramın $3$ noktalı bir sütunu ve $1$ noktalı bir sütunu vardır, tıpkı @ex:jor-chains örneğindeki gibi. En uzun zincirin uzunluğu satır sayısıdır, yani $N^k = 0$ olan en küçük $k$'dir. Bu yüzden $m_N = x^{k_1}$ olur. Zincirlerin sayısı en üst satırın uzunluğudur, yani $\dim \ker N$.

::: check chk:jor-nilpotent
Nilpotent bir $6 \times 6$ $N$ matrisi için $\operatorname{rank} N = 3$, $\operatorname{rank} N^2 = 1$ ve $N^3 = 0$ olsun. Nokta diyagramını çizin ve zincirlerinin uzunluklarını verin.
:::
