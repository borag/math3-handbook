---
title: Çok sayıda alt uzayın direkt toplamı
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/01-inv-direct-sums.md
source_hash: "3edf7361"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, @sec:subspace-sums kısmında $U$ ve $W$ alt uzaylarını $U + W$ toplamında birleştirdi ve bu toplamın her vektörü tek biçimde ayrışıyorsa toplama direkt dedi (@def:direct-sum-two). Sınama $U \cap W = \{0\}$ koşuluydu (@thm:direct-sum-criterion). Üç özdeğerli bir operatör uzayı üç özuzaya ayırır ve bir Jordan biçimi çok daha fazla parça isteyebilir. Bu yüzden herhangi sonlu sayıda alt uzayın direkt toplamına ihtiyacımız var. Bu bölüm boyunca $V$, bir $F$ cismi üzerinde bir vektör uzayıdır.

::: definition def:inv-direct-sum-family (Alt uzayların direkt toplamı)
$V_1, \dots, V_k$, $V$'nin alt uzayları olsun. Bunların $V_1 + \dots + V_k$ toplamı, her $j$ için $v_j$, $V_j$ içinde olmak üzere $v_1 + \dots + v_k$ biçimindeki bütün vektörlerin kümesidir. Toplamın her vektörü, $v_j$ vektörleri $V_j$ içinde olmak üzere, $v_1 + \dots + v_k$ olarak yalnızca tek biçimde yazılabiliyorsa toplama **alt uzayların direkt toplamı** (direct sum of subspaces) denir. O zaman toplamı $V_1 \oplus \dots \oplus V_k$ diye yazarız ve $v_j$'ye vektörün $V_j$ içindeki parçası deriz.
:::

::: lean def:inv-direct-sum-family
:::

Toplam bir alt uzaydır: $0 = 0 + \dots + 0$ vektörünü içerir ve bu biçimdeki vektörlerin toplamları ve katları aynı biçimdedir. $k = 2$ için tanım, A1'deki direkt toplamdır. Sıradaki teorem bir toplamı test etmek için beş yol verir. Üçüncüsü, A1'deki testin her seferinde tek bir alt uzaya uygulanmış hâlidir.

::: theorem thm:inv-direct-sum-many (Direkt toplam için testler) {lean="none: this library has the tests 1 and 2 for a family and the dimension test only for two subspaces, not the third test"}
$V_1, \dots, V_k$, $V$'nin alt uzayları olsun ve $S = V_1 + \dots + V_k$ olsun. Şu ifadeler denktir:

1. toplam direkttir;
2. $v_j$, $V_j$ içinde olmak üzere $v_1 + \dots + v_k = 0$ ise her $j$ için $v_j = 0$ olur;
3. $j = 2, \dots, k$ için $V_j \cap (V_1 + \dots + V_{j-1}) = \{0\}$ olur.

Her $V_j$ sonlu boyutlu olduğunda şunlar da bunlara denktir:

4. $\dim S = \dim V_1 + \dots + \dim V_k$;
5. her $j$ için $\mathcal{B}_j$, $V_j$'nin bir tabanı ise $\mathcal{B}_1, \dots, \mathcal{B}_k$ listelerinin uç uca eklenmesiyle oluşan liste $S$'nin bir tabanıdır.
:::

::: proof
1'den 2 çıkar: sıfır vektörünün $0 + \dots + 0$ ayrışması vardır ve madde 1 gereğince başka ayrışması yoktur. 2'den 1 çıkar: $v_j, w_j$, $V_j$ içinde olmak üzere $v_1 + \dots + v_k = w_1 + \dots + w_k$ ise $(v_1 - w_1) + \dots + (v_k - w_k) = 0$ olur, dolayısıyla her $j$ için $v_j = w_j$ olur.

2'den 3 çıkar: $v$, $V_j$ içinde olsun ve ayrıca $v_i$, $V_i$ içinde olmak üzere $v = v_1 + \dots + v_{j-1}$ olsun. O zaman $v_1 + \dots + v_{j-1} + (-v) + 0 + \dots + 0 = 0$ olur, yani bütün parçalar $0$'dır ve $v = 0$ bulunur. 3'ten 2 çıkar: $v_1 + \dots + v_k = 0$ olsun ve $v_j$ vektörlerinin en az biri $0$'dan farklı olsun. $v_j \neq 0$ olacak en büyük indeks $j$ olsun. O zaman $j \geq 2$ olur, çünkü $j = 1$ iken $v_1 = 0$ olurdu. $v_j = -(v_1 + \dots + v_{j-1})$ vektörü, $V_j \cap (V_1 + \dots + V_{j-1})$ içinde sıfırdan farklı bir vektördür ve bu, madde 3 ile çelişir.

2'den 5 çıkar: uç uca eklenmiş liste $S$'yi gerer, çünkü her $v_j$, $\mathcal{B}_j$'nin bir bileşimidir. Uç uca eklenmiş listenin $0$ olan bir bileşimini alalım ve $w_j$ de bu bileşimin $\mathcal{B}_j$ vektörleriyle oluşan kısmı olsun. O zaman $w_j$, $V_j$ içinde olmak üzere $w_1 + \dots + w_k = 0$ olur, dolayısıyla madde 2 gereğince her $w_j = 0$ olur. $\mathcal{B}_j$ listesi bağımsızdır, bu yüzden $w_j$'nin ağırlıkları $0$'dır. 5'ten 2 çıkar: $v_1 + \dots + v_k = 0$ ise her $v_j$'yi $\mathcal{B}_j$ tabanında yazın. Bu, eklenmiş listenin $0$ olan bir bileşimidir, dolayısıyla bütün ağırlıkları $0$'dır ve her $v_j = 0$ olur.

5 ve 4: eklenmiş liste $S$'yi gerer ve $\dim V_1 + \dots + \dim V_k$ vektör içerir. $S$'yi geren bir liste, ancak ve ancak uzunluğu $\dim S$ ise bir tabandır (A1, @thm:basis-exists ve @cor:n-vectors-basis). Yani 5, ancak ve ancak 4 doğruysa doğrudur.
:::

::: example ex:inv-three-lines-direct (Uzayda üç doğru)
$V_1$, $V_2$ ve $V_3$, $\mathbb{R}^3$ içinde sırasıyla $(1, 0, 0)$, $(1, 1, 0)$ ve $(1, 1, 1)$ noktalarından geçen doğrular olsun. Bu üç vektör, determinantı $1$ olan bir üst üçgen matrisin sütunlarıdır, dolayısıyla bir tabandır. Test 5 gereğince $\mathbb{R}^3 = V_1 \oplus V_2 \oplus V_3$ olur. $v = (2, 3, 5)$ vektörünü ayrıştırmak için $a(1, 0, 0) + b(1, 1, 0) + c(1, 1, 1) = v$ denklemini alttan yukarı çözün: $c = 5$, $b = -2$ ve $a = -1$. Parçalar $(-1, 0, 0)$, $(-2, -2, 0)$ ve $(5, 5, 5)$ olur.
:::

::: pitfall pit:inv-pairwise (İkililer yetmez)
İkiden fazla alt uzay için, her $i \neq j$ ikilisinde $V_i \cap V_j = \{0\}$ olması toplamı direkt yapmaz. $\mathbb{R}^2$ içinde $0$'dan geçen üç farklı doğru ikişer ikişer yalnızca $0$'da kesişir, ama toplamları düzlemdir ve düzlemin boyutu $2 < 1 + 1 + 1$'dir (A1, @pit:three-lines). Test 3 her alt uzayı kendinden önceki bütün alt uzayların toplamıyla karşılaştırır, tek tek her biriyle değil.
:::

@fig:inv-direct-sum-lines içindeki resim düzlemde $k = 2$ durumunu gösteriyor. $0$'dan geçen iki farklı $U$ ve $W$ doğrusu $\mathbb{R}^2 = U \oplus W$ verir ve bir vektörün parçaları bir paralelkenarın kenarlarıdır.

::: figure fig:inv-direct-sum-lines {fig=a2-inv-direct-sum-lines width=0.6}
Düzlem, $U$ ve $W$ doğrularının direkt toplamıdır. $v = (4, 3)$ vektörü, $U$ üzerinde $u = (3, 1)$ ve $W$ üzerinde $w = (1, 2)$ olmak üzere $u + w$ olarak tek biçimde ayrışır.
:::

Şimdiye kadar alt uzaylar tek bir $V$ uzayında duruyordu. Ortak hiçbir şeyi olmayan uzaylarla da başlayıp her birinin bir kopyasını içeren bir uzay kurabiliriz.

::: definition def:inv-external-direct-sum (Dış direkt toplam)
$V_1, \dots, V_k$, $F$ üzerinde vektör uzayları olsun. Bunların **dış direkt toplam**ı (external direct sum) $V_1 \oplus \dots \oplus V_k$, her $j$ için $v_j$, $V_j$ içinde olmak üzere $(v_1, \dots, v_k)$ listelerinin kümesidir; toplam ve katlar eleman eleman alınır.
:::

::: lean def:inv-external-direct-sum
:::

Bir vektör uzayının her kuralı eleman eleman geçerlidir, bu yüzden dış direkt toplam, sıfırı $(0, \dots, 0)$ olan bir vektör uzayıdır. $F^n$ uzayı, $F$'nin $n$ kopyasının dış direkt toplamıdır. $\mathcal{B}_j$, $V_j$'nin bir tabanı ise bir elemanı $\mathcal{B}_j$'den, bütün öteki elemanları $0$ olan listeler bir taban oluşturur. Dolayısıyla boyut $\dim V_1 + \dots + \dim V_k$ olur.

::: proposition prop:inv-internal-external (İç ve dış toplamlar)
$V_1, \dots, V_k$, $V$'nin alt uzayları olsun. Dış direkt toplamdan $V$'ye giden $\sigma(v_1, \dots, v_k) = v_1 + \dots + v_k$ dönüşümü doğrusaldır ve görüntüsü $V_1 + \dots + V_k$'dir. Bu dönüşüm, ancak ve ancak $V_1 + \dots + V_k$ toplamı direkt olduğunda birebirdir.
:::

::: proof
$V$'deki toplama doğrusal olduğu için dönüşüm doğrusaldır. Görüntüsü, bütün $v_1 + \dots + v_k$ toplamlarının kümesidir. Çekirdeği, $v_1 + \dots + v_k = 0$ olan listelerin kümesidir. Bir doğrusal dönüşüm ancak ve ancak çekirdeği $\{0\}$ ise birebirdir ve çekirdek ancak ve ancak test 2 geçerliyse $\{0\}$'dır.
:::

::: lean prop:inv-internal-external
:::

Demek ki alt uzayların direkt toplamı, $\sigma$ dönüşümü aracılığıyla dış direkt toplamın bir kopyasıdır. İkisine de aynı $\oplus$ simgesinin verilmesinin nedeni budur. Kitabın geri kalanında hangisini kastettiğimizi bağlam söyler.

::: example ex:inv-eigenspace-sum (Özuzaylar)
$T$, sonlu boyutlu bir $V$ uzayında bir operatör olsun. Farklı özdeğerleri $\lambda_1, \dots, \lambda_k$ ve özuzayları $E_1, \dots, E_k$ olsun. Özuzayların tabanları uç uca eklenince doğrusal bağımsız bir liste elde edilir (A1, @prop:eig-union-independent; ispat her cisimde işler). Test 5 gereğince $E_1 + \dots + E_k$ toplamı direkttir. A1'deki @thm:diagonalizable-criterion, $T$'nin ancak ve ancak $\dim E_1 + \dots + \dim E_k = \dim V$ olduğunda köşegenleştirilebilir olduğunu söyler. Test 4 gereğince bu şu demektir:
$$ V = E_1 \oplus E_2 \oplus \dots \oplus E_k . $$
:::

::: check chk:inv-direct-sums
$\mathbb{R}^3$, $(1, 0, 0)$, $(0, 1, 0)$ ve $(1, 1, 0)$ noktalarından geçen doğruların direkt toplamı mıdır? @thm:inv-direct-sum-many içindeki hangi test sağlanmaz?
:::
