---
title: Çözümü güvence altında olan arama problemleri
source: content/D14-computational-complexity/02-np-revisited/08-npcr-tfnp.md
source_hash: "eef5d542"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her $N \geq 2$ asalların bir çarpımıdır, bu yüzden çarpanların aranmasının her zaman bir çözümü vardır. Bu kısım, böyle problemlerin büyük olasılıkla NP-zor olmadığını gösterir. Önce bir sayının asal olduğunun kısa ispatlarına ihtiyacımız var.

## Bir asal için sertifika

Fermat'nın küçük teoremine göre her $p$ asalı ve $p$'nin bölmediği her $b$ için $b^{p-1} \equiv 1 \pmod p$ olur (@thm:fermat-little). É. Lucas on dokuzuncu yüzyılda, bir tek $g$'nin ve $p - 1$'in asal çarpanlarının $p$'nin asal olduğunu ispatladığını biliyordu. V. R. Pratt 1975'te, her asal çarpan aynı türden bir ispat alırsa böyle bir ispatın kısa kaldığını fark etti [@pratt1975]. Köklerin sayılması, uygun bir $g$'nin her zaman var olduğunu gösterir.

::: lemma lem:npcr-generator (Bir asal modülüne göre üreteç) {lean="none: reverse_lucas_primality is Part 2"}
$p$ bir asal olsun.

1. Katsayıları tam sayı olan, derecesi $d$ olan ve baş katsayısı $p$ ile bölünmeyen bir polinomun, $p$ modülüne göre kalanlar arasında en çok $d$ kökü vardır.
2. Öyle bir $g$ vardır ki $g^{p-1} \equiv 1$ olur ve $p - 1$'i bölen her $q$ asalı için $g^{(p-1)/q} \not\equiv 1 \pmod p$ olur.
:::

::: proof
1. $d$ üzerinde tümevarım yaparız. $d = 0$ için kök yoktur. $d \geq 1$ olsun ve $r$, $F$'nin $p$ modülüne göre bir kökü olsun. $X^i - r^i$ farkı her $i$ için $X - r$'nin bir katıdır. Bu yüzden $F(X) - F(r) = (X - r) \, G(X)$ olur; burada $G$'nin katsayıları tam sayıdır, derecesi $d - 1$'dir ve baş katsayısı aynıdır. $s$ başka bir kök ise $p$, $(s - r) \, G(s)$'yi böler ama $s - r$'yi bölmez. Öklid lemması (@thm:euclid-lemma) gereğince $s$, $G$'nin bir köküdür. Bu yüzden $F$'nin en çok $1 + (d - 1)$ kökü vardır.

2. $p = 2$ için $g = 1$ alın. Aksi hâlde $q$, $p - 1$'in bir asal böleni olsun ve $q^e$, $q$'nun $p - 1$'i bölen en yüksek kuvveti olsun. Madde 1 gereğince en çok $\frac{p-1}q < p - 1$ kalan $X^{(p-1)/q} - 1$'in köküdür. Bu yüzden $p$'nin bölmediği ve $b_q^{(p-1)/q} \not\equiv 1$ olan bir $b_q$ vardır. $c_q = b_q^{(p-1)/q^e}$ olsun. O zaman şu geçerlidir:
$$ c_q^{\,q^e} \equiv 1 \quad \text{ve} \quad c_q^{\,q^{e-1}} \not\equiv 1 \pmod p . $$ {#eq:npcr-prime-power-order}
$g$, $p - 1$'in bütün $q$ asal bölenleri için $c_q$'ların çarpımı olsun. O zaman $g^{p-1} \equiv 1$ olur. Şimdi $q$'yu sabit tutalım. Diğer her $q'$ asal böleni için $\frac{p-1}q$ üssü hâlâ $q'$'nun tam kuvvetinin bir katıdır, bu yüzden $c_{q'}^{(p-1)/q} \equiv 1$ olur. Demek ki $g^{(p-1)/q} \equiv c_q^{(p-1)/q} = a^s$ olur; burada $a = c_q^{\,q^{e-1}}$ ve $s = \frac{p-1}{q^e}$'dir. Bu $1$ olsaydı $a^s \equiv 1$ ve $a^q \equiv 1$ olurdu. $q$, $s$'yi bölmediği için $is + jq = 1$ olan $i, j$ tam sayıları vardır ve böylece $a \equiv (a^s)^i (a^q)^j \equiv 1$ olur; bu, @eq:npcr-prime-power-order ile çelişir.
:::

::: proposition prop:npcr-pratt (Pratt sertifikaları) {lean="none: in Mathlib as lucas_primality"}
$M \geq 2$ olsun ve $g$, $g^{M-1} \equiv 1$ olan ve $M - 1$'i bölen her $q$ asalı için $g^{(M-1)/q} \not\equiv 1 \pmod M$ olan bir tam sayı olsun. O zaman $M$ bir asaldır.
:::

::: proof
$k \geq 1$, $g^k \equiv 1 \pmod M$ olan en küçük üs olsun. Kalanlı bölme, $k$'nin $M - 1$'i böldüğünü gösterir. $k < M - 1$ ise bir $q$ asalı $\frac{M-1}k$'yi böler, bu yüzden $k$, $\frac{M-1}q$'yu böler ve $g^{(M-1)/q} \equiv 1$ olur; bu bir çelişkidir. Demek ki $k = M - 1$'dir ve $g^0, g^1, \dots, g^{M-2}$ kuvvetleri $M$ modülüne göre birbirinden farklıdır. Bunlar $M - 1$ kalandır ve hiçbiri $0$ değildir. Bu yüzden $0$ dışındaki her kalan $g$'nin bir kuvvetidir ve bir tersi vardır. $M$'nin $1 < d < M$ olan bir $d$ böleninin $M$ modülüne göre tersi yoktur. Demek ki $M$ bir asaldır.
:::

$q$ çarpanları asal olmalıdır. Bu yüzden her tek $q$ sayısı kendi sertifikasını alır ve bu böyle sürer. Bu, bir asallar ağacı verir. $\nu(p)$ bu ağacın düğümlerinin sayısı olsun; burada $2$ asalı için düğüm gerekmez. Her tek $p$ asal sayısı için $\nu(p) \leq \log p$ olduğunu iddia ediyoruz. $p - 1$'in tek sayı olan asal çarpanları, tekrarlarıyla birlikte, $q_1, \dots, q_k$ ise $2 q_1 \cdots q_k \leq p - 1$ olur. Tümevarımla $\nu(p) \leq 1 + \sum_i \log q_i \leq 1 + \log \frac{p-1}2 < \log p$ elde edilir. Her düğüm $p$'yi, $g$'yi ve $p - 1$'in çarpanlarını tutar; bunlar $O(\log p)$ basamaktır. Bu yüzden bütün sertifikanın $O(\log^2 p)$ basamağı vardır. Kuvvetler ardışık kare almayla hesaplanır, bu yüzden kontrol $\log p$'ye göre polinom zaman alır.

## Çarpanlara ayırma

$\mathrm{FACTOR}$, $N \geq 1$ olan ve $N$'nin $1 < e \leq d$ olan bir $e$ böleninin bulunduğu bütün $\langle N, d \rangle$ ikililerinin kümesi olsun. Sayılar ikilik tabanda yazılır.

::: proposition prop:npcr-factoring (Çarpanlara ayırmanın her iki cevap için de kısa ispatları vardır) {lean="none: not in Mathlib"}
$\mathrm{FACTOR} \in \mathrm{NP} \cap \mathrm{coNP}$. $\mathrm{FACTOR}$ NP-tam ise $\mathrm{NP} = \mathrm{coNP}$ olur.
:::

::: proof
*Cevap evet.* Sertifika $e$'dir. Doğrulayıcı bölme yapar.

*Cevap hayır.* Sertifika, $N = p_1 \cdots p_k$ olan $p_1, \dots, p_k$ asallarından ve her biri için bir Pratt sertifikasından oluşur. Doğrulayıcı çarpar, sertifikaları kontrol eder ve bütün $p_i > d$ olduğunu kontrol eder. $k \leq \log N$ olduğundan bütün bunlar polinom zaman alır. Her $N \geq 2$ için bir sertifika @lem:npcr-generator gereğince vardır. Bu sertifika hayır cevabını ispatlar: $N$'nin her $e > 1$ böleninin bir asal çarpanı vardır ve bu çarpan, asal çarpanlara ayırmanın biricikliği (@thm:fundamental-theorem-arithmetic) gereğince $p_i$'lerden biridir. Bu yüzden $e \geq p_i > d$ olur. $N = 1$ için cevap her zaman hayırdır.

*NP-tamlık.* Her $A \in \mathrm{NP}$'nin bir $f$ ile $\mathrm{FACTOR}$'a indirgendiğini varsayalım. Aynı $f$, $A$'nın tümleyenini $\mathrm{FACTOR}$'ın tümleyenine indirger ve bu tümleyen $\mathrm{NP}$'dedir. Bu yüzden $\mathrm{coNP} \subseteq \mathrm{NP}$ olur ve tümleyenlere geçince $\mathrm{NP} \subseteq \mathrm{coNP}$ elde edilir.
:::

::: example ex:npcr-10403 (100'e kadar bölen yok)
$\langle 10\,403, 100 \rangle \notin \mathrm{FACTOR}$ olduğunu ispatlıyoruz. Sertifika $10\,403 = 101 \cdot 103$ ile başlar ve her iki çarpan da $100$'den büyüktür.

| Asal $p$ | $p - 1$ | $g$ | $g^{(p-1)/q}$ kuvvetleri, $p$ modülüne göre |
| --- | --- | --- | --- |
| $101$ | $2^2 \cdot 5^2$ | $2$ | $2^{50} \equiv 100$, $2^{20} \equiv 95$ |
| $5$ | $2^2$ | $2$ | $2^2 \equiv 4$ |
| $103$ | $2 \cdot 3 \cdot 17$ | $5$ | $5^{51} \equiv 102$, $5^{34} \equiv 56$, $5^6 \equiv 72$ |
| $3$ | $2$ | $2$ | $2^1 \equiv 2$ |
| $17$ | $2^4$ | $3$ | $3^8 \equiv 16$ |

Her satırda $g^{p-1} \equiv 1$ olduğu da kontrol edilir; `examples/D14/npsets/pratt.go` bunu yapar. Sertifikanın $O(\log^2 N)$ basamağı vardır, ama deneme bölmesi $\sqrt N$ adım gerektirebilir.
:::

## TFNP sınıfı

::: definition def:npcr-tfnp (TFNP sınıfı) {lean="none: not in Mathlib"}
$R$, polinom zamanda karar verilebilen bir kelime ikilileri kümesi olsun ve $p$ bir polinom olsun. Her $x$ için $|y| \leq p(|x|)$ ve $(x, y) \in R$ olan bir $y$ bulunduğunu varsayalım. Böyle bütün $R$'ler için arama problemlerinden oluşan sınıfa [[tfnp-class|**TFNP sınıfı**]] (class TFNP) denir: $x$ verildiğinde, $|y| \leq p(|x|)$ ve $(x, y) \in R$ olan bir $y$ bulun.

$R$ için bir *çözücü*, her $x$'i böyle bir $y$'ye gönderen bir fonksiyondur. $R$'nin herhangi bir $s$ çözücüsünün yardımıyla $\mathrm{SAT}$'a polinom zamanda, bütün çözücüler için aynı olan bir sınırla karar veren bir $M$ makinesi varsa $R$ arama problemine *NP-zor* denir. Bu makine $x$ kelimeleri yazabilir ve $s(x)$ cevabını bir adımda alır.
:::

Çarpanlara ayırma $\mathrm{TFNP}$'dedir: bir sayı ile onun sertifikalı asal çarpanlar listesinden oluşan ikilileri alın. Genel olarak çözümün güvencesi bir teoremden gelir.

::: example ex:npcr-odd-vertex (Tek dereceli başka bir köşe)
Sonlu bir çizgede derecesi tek sayı olan köşelerin sayısı çifttir. Bu yüzden tek dereceli bir köşe biliyorsak bir başkası daha vardır. Köşeler $n$ harfli kelimeler olsun. Girdi, bir köşenin komşularının listesini hesaplayan küçük bir makine ve çizgilerle yazılmış bir zaman sınırı içerir. Listenin yalnızca ilk iki kelimesi sayılır ve bir ayrıt ancak uçlarının her biri diğerinin adını veriyorsa sayılır. O zaman çizge yollardan ve döngülerden oluşur ve tek dereceli bir köşe bir yolun ucudur. @fig:npcr-tfnp içindeki gibi, bilinen uçtan diğer uca yürüyebiliriz. Ama yolun neredeyse $2^n$ köşesi olabilir ve polinom zamanlı hiçbir yöntem bilinmemektedir. Bir girdi bu biçimde değilse ya da verilen köşenin derecesi tek değilse her kelime çözüm sayılır. Bu yüzden problem $\mathrm{TFNP}$'dedir.
:::

::: figure fig:npcr-tfnp {fig=d14-npcr-tfnp width=0.8}
Uzunluğu $4$ olan $16$ kelime üzerinde, her köşenin en çok iki komşusunun olduğu bir çizge. Bilinen $0000$ köşesinin derecesi $1$'dir ve yolunun diğer ucu $1101$ bir çözümdür. İkinci yolun iki ucu da çözümdür, ama $0000$'dan başlayan bir yürüyüş onları hiçbir zaman bulmaz.
:::

::: proposition prop:npcr-tfnp (TFNP'deki problemler büyük olasılıkla NP-zor değildir) {lean="none: not in Mathlib"}
$\mathrm{TFNP}$'deki bir problem NP-zor ise $\mathrm{NP} = \mathrm{coNP}$ olur.
:::

::: proof
$R$, $p$ polinomuyla birlikte bu problem olsun ve $M$, $R$'nin herhangi bir çözücüsüyle $\mathrm{SAT}$'a karar versin. Sağlanabilir olmayan formüller için sertifikalar veriyoruz. $\varphi$ için bir sertifika, cevapların bir $y_1, \dots, y_k$ listesidir. Doğrulayıcı $M$'yi $\varphi$ üzerinde çalıştırır. $M$, $i$ numaralı sorusu olan $x_i$'yi sorduğunda doğrulayıcı $|y_i| \leq p(|x_i|)$ ve $(x_i, y_i) \in R$ olduğunu, ayrıca daha önce $x_i = x_l$ sorulmuşsa $y_i = y_l$ olduğunu kontrol eder. Sonra $y_i$ cevabıyla devam eder. Bütün kontroller başarılı olursa ve $M$, $\varphi$'nin sağlanabilir olmadığını söylerse kabul eder. Bu, polinom zaman alır.

$\varphi$ sağlanabilir değilse herhangi bir $s$ çözücüsü alın. Onun cevaplarının listesi bir sertifikadır. Tersine, doğrulayıcı bir listeyi kabul etsin. Listedeki cevaplar bir çözücünün parçasıdır, çünkü diğer her kelimenin bir çözümü vardır. Bu çözücüyle $M$ doğru cevabı verir. Demek ki $\varphi$ sağlanabilir değildir.

Bu yüzden $\mathrm{SAT}$'ın tümleyeni $\mathrm{NP}$'dedir ve önceki gibi $\mathrm{NP} = \mathrm{coNP}$ olur.
:::

Bu önerme ve $\mathrm{TFNP}$ sınıfı N. Megiddo ile C. H. Papadimitriou'ya aittir [@megiddopapadimitriou1991].

Arama problemleri arasındaki bir *indirgeme*, bir girdiyi bir girdiye ve bir çözümü geriye doğru bir çözüme gönderir; ikisini de polinom zamanda yapar. Papadimitriou'nun $\mathrm{PPAD}$ sınıfı [@papadimitriou1994a], @ex:npcr-odd-vertex örneğinin yönlü ayrıtlı bir biçimine indirgenen arama problemlerini içerir. Her köşenin en çok bir giren ayrıtı ve en çok bir çıkan ayrıtı vardır, giren ayrıtı olmayan bir başlangıç bilinir ve başka bir uç istenir.

J. F. Nash her sonlu oyunun bir dengesi olduğunu ispatladı: bu, yalnızca bir oyuncu stratejisini değiştirirse o oyuncunun kazanç sağlamadığı bir rastgele stratejiler seçimidir. C. Daskalakis, P. W. Goldberg ve C. H. Papadimitriou [@daskalakis2009] ile iki oyunculu oyunlar için X. Chen, X. Deng ve S.-H. Teng [@chendengteng2009], bir denge aramanın $\mathrm{PPAD}$ için tam olduğunu ispatladı. Üç ya da daha fazla oyuncu için iyi bir yaklaşım istenir, çünkü sayılar irrasyonel olabilir. Burada ispat verilmiyor. 24 Aralık 2026 tarihinde böyle problemlerin polinom zamanlı algoritmalarının olup olmadığı çözülmemiş bir sorudur.

@prop:npcr-tfnp ispatı görelileşir: doğrulayıcı $M$'yi çalıştırır ve ikilileri test eder; her ikisi de bir kâhin kullanabilir.

::: check chk:npcr-tfnp
1. $g = 3$'ün, @prop:npcr-pratt ile $13$'ün asal olduğunu ispatlamadığını kontrol edin. $g = 2$ bunu yapar mı?
2. @prop:npcr-tfnp ispatındaki doğrulayıcı, eşit soruların eşit cevapları olduğunu neden test etmelidir?
3. @ex:npcr-odd-vertex örneğindeki gibi bir çizgede, “bilinen köşede başlayan yolun diğer ucunu bulun” problemi aynı akıl yürütmeyle $\mathrm{TFNP}$'de midir?
:::
