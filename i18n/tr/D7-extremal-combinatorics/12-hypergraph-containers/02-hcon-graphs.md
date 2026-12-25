---
title: Çizgeler için kapsayıcılar
source: content/D7-extremal-combinatorics/12-hypergraph-containers/02-hcon-graphs.md
source_hash: "876bd456"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kleitman ve Winston'ın bir algoritması

En küçük durumla başlıyoruz. Yasak alt kümelerin iki elemanı vardır, dolayısıyla bunlar bir $G$ çizgesinin ayrıtlarıdır ve $G$'nin [[independent-set|bağımsız küme]]lerine bakarız. 1982'de D. Kleitman ve K. Winston, bağımsız bir $I$ kümesini onun küçük bir parçasıyla betimlemenin şu yolunu buldu [@kleitmanwinston1982].

$V = \{v_1, \dots, v_n\}$, $G$'nin sabit bir sırayla verilmiş köşelerinin kümesi olsun ve $R \ge 0$ bir gerçek sayı olsun. Algoritma, *açık* köşelerden oluşan bir $A$ kümesi ve *seçilmiş* köşelerden oluşan bir $S \subseteq I$ kümesi tutar.

::: algorithm alg:hcon-graph-container (Bir çizgede bağımsız bir kümenin parmak izi)
Girdi: sıralı $V$ kümesi üzerinde bir $G$ çizgesi, bir $R \ge 0$ eşiği ve $G$'nin bağımsız bir $I$ kümesi.

1. $A = V$ ve $S = \emptyset$ ile başlayın.
2. $\lvert A \rvert \le R$ ise durun. Çıktı $S$ ve $A$'dır.
3. $v \in A$, $G[A]$ içinde en büyük dereceli bir köşe olsun. Böyle birkaç köşe varsa sırada ilk geleni alın.
4. $v \in I$ ise $v$'yi $S$'ye koyun ve $v$'yi bütün komşularıyla birlikte $A$'dan çıkarın. $v \notin I$ ise $A$'dan yalnızca $v$'yi çıkarın. Adım 2'ye gidin.
:::

Adım 4 her seferinde en az bir köşe çıkarır, bu yüzden algoritma durur. Çıktısı için $S(I)$ ve $A(I)$ yazarız. @fig:hcon-graph-algorithm bir çalışmayı gösteriyor.

::: figure fig:hcon-graph-algorithm {fig=d7-hcon-graph-algorithm width=1}
Köşeleri $1, \dots, 8$ olan 8-döngü üzerinde, $R = 4$ eşiğiyle ve bağımsız $I = \{1, 4, 7\}$ kümesi (kareler) için algoritma. Büyük dolu kareler seçilmiş, çarpılar dışlanmış köşelerdir, öbür köşeler açıktır. Sol: 1 hakkındaki sorudan sonra, cevap “evet”. Orta: 4 hakkındaki sorudan sonra, cevap “evet”. Şimdi iki köşe açıktır ve algoritma durur. Sağ: $\{1, 4\} \cup \{6, 7\}$ kapsayıcısı.
:::

::: lemma lem:hcon-graph-container (Çizgeler için kapsayıcılar)
$G$, köşeleri sabit bir sırada verilmiş, $n \ge 1$ köşeli bir çizge olsun ve $R \ge 0$ olsun.

1. $G$'nin her bağımsız $I$ kümesi için $S(I) \subseteq I \subseteq S(I) \cup A(I)$ olur, $S(I)$ ve $A(I)$ kümeleri ayrıktır ve $\lvert A(I) \rvert \le R$ olur.
2. $I$ ve $I'$, $S(I) = S(I')$ koşulunu sağlayan bağımsız kümelerse $A(I) = A(I')$ olur.
3. $0 < \beta \le 1$ olsun, $R > 0$ olsun ve $q \ge 0$, $n e^{-\beta q} \le R$ koşulunu sağlayan bir doğal sayı olsun. Şunu varsayalım:
$$ e(G[U]) \ge \beta \binom{\lvert U \rvert}{2} \qquad \text{şu her küme için: } U \subseteq V \text{ öyle ki } \lvert U \rvert > R . $$ {#eq:hcon-dense}
O zaman $G$'nin her bağımsız $I$ kümesi için $\lvert S(I) \rvert \le q$ olur.
:::

::: proof
*Madde 1.* Algoritma $S$'ye yalnızca $I$'nın elemanlarını koyar. Bir $u$ köşesini $A$'dan üç durumda çıkarır. Ya $u$, $S$'ye girer, ya $u$ adım 3'teki $v$ köşesidir ve $u \notin I$ olur, ya da $u$ bir $v \in I$ köşesinin komşusudur. Son durumda $u \notin I$ olur, çünkü $I$ bağımsızdır. Demek ki $I$'nın her elemanı sonda ya $S$'dedir ya da hâlâ $A$'dadır. $S$'deki bir köşe artık $A$'da değildir ve $\lvert A \rvert$ için sınırı adım 2 verir.

*Madde 2.* $I$ kümesi yalnızca adım 4'te, “$v \in I$ mı?” sorusunda kullanılır. Cevap “evet” ise $v \in S(I)$ olur. Cevap “hayır” ise $v \notin S(I)$ olur, çünkü $S(I) \subseteq I$. Demek ki adım 3'teki her $v$ köşesi için cevap, “$v \in S(I)$ mı?” sorusunun cevabıdır. Şimdi $S(I) = S(I')$ olsun ve iki çalışmayı karşılaştıralım. Aynı kümelerle başlarlar. $A$ kümeleri aynı olduğu sürece adım 3 her iki çalışmada da aynı köşeyi alır, çünkü eşitlikler sabit sırayla bozulur. O zaman cevaplar aynıdır, dolayısıyla yeni $A$ kümeleri de aynıdır. Buna göre çalışmalar eşittir, sonuçlar da öyle.

*Madde 3.* Adım 3'e bir $A$ kümesiyle gelindiğini varsayalım. O zaman $\lvert A \rvert > R$ olur ve @eq:hcon-dense gereğince $G[A]$'nın ortalama derecesi şunu sağlar:
$$ \frac{2 e(G[A])}{\lvert A \rvert} \ge \beta \big( \lvert A \rvert - 1 \big) . $$
Demek ki $v$'nin $A$ içinde en az $\beta(\lvert A \rvert - 1)$ komşusu vardır. $v \in I$ ise adım 4 en az $1 + \beta(\lvert A \rvert - 1) \ge \beta \lvert A \rvert$ köşe çıkarır. Böylece yeni kümenin en çok $(1 - \beta)\lvert A \rvert \le e^{-\beta} \lvert A \rvert$ elemanı olur. $v \notin I$ olan adımlar da $A$'yı küçültür. $q$ tane “evet” cevabından sonra $\lvert A \rvert \le n e^{-\beta q} \le R$ olur ve algoritma durur. Demek ki başka “evet” cevabı yoktur.
:::

Madde 2 gereğince $f(S(I)) = S(I) \cup A(I)$ yazabiliriz. Bu küme $S(I)$ ile belirlenir ve $I$'yı içerir. $I$'nın kapsayıcısı budur. Madde 3'teki durumda $I$, $m$ elemanlı bağımsız bir küme olsun. O zaman $S(I)$'nın $s \le q$ elemanı vardır ve $I$'nın öbür $m - s$ elemanı $A(I)$'dadır. Bu kümenin en çok $R$ elemanı vardır ve küme yalnızca $S(I)$'ya bağlıdır. Demek ki $G$'nin $m$ elemanlı bağımsız kümelerinin sayısı en çok şudur:
$$ \sum_{s=0}^{\min(q, m)} \binom ns \binom{\lfloor R \rfloor}{m - s} . $$ {#eq:hcon-kw-count}

::: example ex:hcon-cycle (8-döngünün bağımsız kümeleri)
$G$, köşeleri bu sırayla $1, 2, \dots, 8$ olan döngü olsun ve $R = 4$ olsun. $C_8$'in 4'ten fazla köşesi olan bir kümesi iki komşu içerir, dolayısıyla @eq:hcon-dense en az bir $\beta > 0$ ile sağlanır.

İlk adımda bütün dereceler 2'dir, bu yüzden 1'i sorarız. $1 \in I$ ise $1, 2, 8$ çıkarılır ve $3, \dots, 7$ köşeleri açıktır. İki açık komşusu olan ilk köşe 4'tür ve böyle devam eder. Çalışmalar altı ikili verir.

| $S(I)$ | $A(I)$ | bağımsız $I$ kümelerinin sayısı |
| --- | --- | --- |
| $\emptyset$ | $\{2, 4, 6, 8\}$ | 16 |
| $\{1\}$ | $\{3, 5, 6, 7\}$ | 10 |
| $\{3\}$ | $\{5, 6, 7, 8\}$ | 8 |
| $\{5\}$ | $\{2, 7, 8\}$ | 6 |
| $\{7\}$ | $\{2, 4\}$ | 4 |
| $\{1, 4\}$ | $\{6, 7\}$ | 3 |

Örneğin parmak izi $\{3\}$ olan kümeler, $\{3\}$ ile $5, 6, 7, 8$ yolunun bağımsız bir alt kümesinin birleşimleridir ve böyle 8 alt küme vardır. Toplam 47'dir, bu da $C_8$'in bütün bağımsız kümelerinin sayısıdır. Demek ki 47 küme altı kapsayıcının içindedir ve her kapsayıcının en çok 5 elemanı vardır.
:::

::: pitfall pit:hcon-order (Köşe seçimi $S$'den bilinmelidir)
$S$'yi küçük tutmak için adım 3'te, en büyük dereceli köşelerden $I$'da *olmayanları* yeğlediğimizi varsayalım. O zaman madde 2 geçerli olmaz. $G$'nin 1 ve 2 olmak üzere iki köşesi olsun, hiç ayrıtı olmasın ve $R = 1$ olsun. $I = \{1\}$ için 2'yi, $I = \{2\}$ için 1'i sorarız ve her iki cevap da “hayır” olur. Her iki kümenin parmak izi $\emptyset$ olur, ama açık köşe birinci durumda 1, ikincisinde 2'dir.
:::

## 4-döngü içermeyen çizgeler

$[n]$ üzerindeki kaç çizgede 4-döngü yoktur? @thm:tur-c4 gereğince $\operatorname{ex}(n, C_4) = \big( \frac12 + o(1) \big) n^{3/2}$ olur. Bir ekstremal çizgenin alt çizgeleri bunlardan en az $2^{(1/2 + o(1)) n^{3/2}}$ tane verir. Öbür yönde, bunların sayısı en çok şudur:
$$ \sum_{m \le \operatorname{ex}(n, C_4)} \binom{\binom n2}{m} \le 2^{C' n^{3/2} \log n} $$
Burada $C'$ bir sabittir; sınır geçerlidir, çünkü her birinin en çok $\operatorname{ex}(n, C_4)$ ayrıtı vardır. İki üs arasında $\log n$ çarpanı kadar fark vardır. Kleitman ve Winston'ın, algoritmalarını kendisi için buldukları teorem bu çarpanı kaldırır.

::: theorem thm:hcon-c4-free (Kleitman ve Winston)
Öyle bir $C$ sabiti vardır ki her $n \ge 1$ için $[n]$ üzerinde 4-döngü içermeyen en çok $2^{C n^{3/2}}$ çizge vardır.
:::

İspatın planı şöyledir. Çizgeyi köşe köşe kurarız. Yeni köşe, eski köşelerden oluşan bir $I$ kümesine bağlanır ve $I$'nın hiçbir iki elemanının eski köşeler arasında ortak bir komşusu olamaz. Demek ki $I$, belli bir çizgenin bağımsız kümesidir. Köşelerin sırasını, eski köşelerin dereceleri büyük olacak şekilde seçeriz. O zaman bu çizgenin her büyük kümede birçok ayrıtı vardır ve @lem:hcon-graph-container, $I$ kümelerinin sayısını sınırlar.

::: proof
*Sıra.* $F$, $[n]$ üzerinde 4-döngü içermeyen bir çizge olsun. $u_n$, $F$ içinde en küçük dereceli bir köşe olsun, $u_{n-1}$, $F - u_n$ içinde en küçük dereceli bir köşe olsun ve böyle devam edelim. Böylece köşelerin öyle bir $u_1, \dots, u_n$ sırasını elde ederiz ki her $m < n$ için $u_{m+1}$ köşesi $F_{m+1} = F[\{u_1, \dots, u_{m+1}\}]$ içinde en küçük derecelidir. $n!$ sıra vardır. Sıra ve $F_m$ çizgesi verilmişse $F_{m+1}$, $u_{m+1}$'in $F_m$ içindeki komşularının $I$ kümesiyle verilir. $m \ge 1$ için $g(m)$, bir $F_m$ çizgesi için olanaklı $I$ kümelerinin en büyük sayısı olsun. O zaman $F$ çizgelerinin sayısı en çok şudur:
$$ n! \prod_{m=1}^{n-1} g(m) . $$ {#eq:hcon-c4-product}
Bir $c$ sabitiyle bütün $m \ge 1$ için $g(m) \le e^{c \sqrt m}$ olduğunu göstereceğiz. $\sum_{m < n} \sqrt m \le n^{3/2}$ ve $n! \le n^n = e^{n \log n}$ olduğundan bu, teoremi ispatlar.

*$I$ kümeleri bağımsızdır.* $m \ge 1$ olsun, $F_m$ verilmiş olsun ve $d = \lvert I \rvert$ olsun. $u_{m+1}$'in $F_{m+1}$ içindeki derecesi $d$'dir ve bu en küçük derecedir. Demek ki $F_m$'nin her köşesinin derecesi $F_{m+1}$ içinde en az $d$, $F_m$ içinde en az $d - 1$'dir. $G$, $F_m$'nin köşeleri üzerinde, $F_m$ içinde ortak bir komşusu olan herhangi iki köşenin birbirine bağlandığı çizge olsun. $I$'nın iki elemanı $x, y$'nin $F_m$ içinde ortak bir $z$ komşusu olsaydı $u_{m+1}, x, z, y$, $F$ içinde bir 4-döngü olurdu. Demek ki $I$, $G$'nin $d$ elemanlı bağımsız bir kümesidir.

*$d$ derecesi büyük değildir.* $F_m$'nin bir $x$ köşesinin $F_m$ içinde en az $d - 1$ komşusu vardır. $d \ge 2$ ise bunların her birinin $x$ dışında en az $d - 2$ komşusu vardır. Bütün bu köşeler farklıdır, çünkü $x$'in iki komşusunun $x$ dışında ortak komşusu yoktur. Demek ki $m \ge 1 + (d-1)(d-2) \ge (d-2)^2$ ve $d \le \sqrt m + 2 \le 3 \sqrt m$ olur.

*Küçük $d$.* $d \le \sqrt m / \log (m+1)$ ise $d$ elemanlı en çok $(m+1)^d \le e^{\sqrt m}$ tane $I$ kümesi vardır.

*Büyük $d$.* Şimdi $d > \sqrt m / \log(m+1)$ ve $d \ge 4$ olsun. $D = d - 1$ koyalım, böylece $D \ge \frac34 d$ olur. $F_m$'nin köşelerinden oluşan bir $U$ kümesi için $d_U(z)$, $z$'nin $U$ içindeki komşularının sayısı olsun; komşuluk $F_m$ içindedir. $U$'nun iki köşesinin $F_m$ içinde en çok bir ortak komşusu vardır. Demek ki $G[U]$'nun ayrıtları, $U$'daki köşe ikililerinden ortak bir $z$ komşusu olanlara karşılık gelir ve şu geçerlidir:
$$ e(G[U]) = \sum_z \binom{d_U(z)}{2} , \qquad \sum_z d_U(z) = \sum_{u \in U} d_{F_m}(u) \ge D \lvert U \rvert . $$
$\lvert U \rvert > R = 2m/D$ olduğunu varsayalım. O zaman $m$ tane $d_U(z)$ sayısının ortalaması $a$, en az $D \lvert U \rvert / m \ge 2$ olur. $x(x-1)/2$ fonksiyonu dışbükeydir ve $x \ge \frac12$ için artar. Demek ki
$$ e(G[U]) \ge m \cdot \frac{a(a-1)}{2} \ge \frac{m a^2}{4} \ge \frac{D^2 \lvert U \rvert^2}{4m} \ge \frac{D^2}{2m} \binom{\lvert U \rvert}{2} . $$
Böylece @eq:hcon-dense, $R$'den fazla elemanı olan her $U$ için $\beta = D^2/(2m)$ ile sağlanır. $R \ge m$ ise $D \le 2$ olur, ama durum bu değildir. Demek ki $U = V(F_m)$ böyle bir kümedir ve $e(G[U]) \le \binom{\lvert U \rvert}2$ eşitsizliği $\beta \le 1$ verir. $q = \lceil \beta^{-1} \log(m + 1) \rceil$ seçeriz. O zaman $m e^{-\beta q} < 1 < R$ olur, çünkü $D \le m - 1$. @eq:hcon-kw-count sınırı, $d$ elemanlı $I$ kümelerinin sayısının en çok şu olduğunu söyler:
$$ \sum_{s=0}^{q} \binom ms \cdot \max_{x \le d} \binom{\lfloor R \rfloor}{x} \le (m+1)^q \max_{x \le d} \binom{\lfloor R \rfloor}{x} $$
Eşitsizlik geçerlidir, çünkü en çok $q$ elemanlı her küme, her biri $m$ eleman ve “hiçbiri” arasından yapılan $q$ seçimden gelir. İki çarpanı sınırlayalım.

Birincisi, $\beta^{-1} = 2m/D^2 \le 4m/d^2 < 4 \log^2(m+1)$ olur. Demek ki $q \le 1 + 4 \log^3(m+1)$ ve $(m+1)^q \le e^{\log(m+1) + 4\log^4(m+1)}$ olur. Üs, bir $c_1$ sabitiyle en çok $c_1 \sqrt m$'dir.

İkincisi, $R = 2m/D \le 3m/d$ olur. $R \le d$ ise ikinci çarpan en çok $2^R \le 2^d \le e^{3 \sqrt m}$ olur. $R > d$ ise $x \ge 1$ için $\binom{\lfloor R \rfloor}{x} \le (eR/x)^x$ eşitsizliğini kullanırız. $x \mapsto (eR/x)^x$ fonksiyonu $0 < x \le R$ için artar. Demek ki ikinci çarpan en çok şudur:
$$ \Big( \frac{eR}{d} \Big)^d \le \Big( \frac{3em}{d^2} \Big)^d = \exp \Big( 2d \log \frac{\sqrt{3em}}{d} \Big) \le \exp \Big( \frac 2e \sqrt{3em} \Big) \le e^{3 \sqrt m} . $$
Burada $x \log (b/x)$ ifadesinin maksimumunun $b/e$ olduğunu ve buna $x = b/e$ noktasında ulaştığını kullandık.

*Toplam.* Demek ki her $d \ge 4$ için $d$ elemanlı en çok $e^{(c_1 + 3) \sqrt m}$ tane $I$ kümesi vardır ve $d \le 3$ için en çok $(m+1)^3$ tane vardır. $d$'nin en çok $3\sqrt m + 1$ değeri vardır. Böylece bir $c$ sabiti ve bütün $m \ge 1$ için $g(m) \le e^{c \sqrt m}$ olur.
:::

Büyük $d$ ile ilgili adım, logaritmanın neden ortadan kalktığını gösterir. Parmak izinin, bir sabit çarpan farkıyla, yalnızca $\log^3 m$ elemanı vardır, bu yüzden her eleman için bir $\log m$ çarpanına mal olabilir. Öbür $d - s$ eleman, bütün $m$ köşeden değil, $2m/D$ elemanlı bir kümeden seçilir. $\sqrt m$ yakınındaki $d$ için bu kümenin yalnızca yaklaşık $2 \sqrt m$ elemanı vardır.

::: check chk:hcon-graphs
1. @ex:hcon-cycle içinde $I = \{5, 8\}$ kümesine hangi $S(I)$, $A(I)$ ikilisi karşılık gelir? Çalışmayı izleyin.
2. $G$, $n$ köşeli tam çizge olsun ve $R = 1$ olsun. Olanaklı parmak izleri nelerdir?
3. @thm:hcon-c4-free ispatı, yeni köşenin en küçük dereceli olduğunu nerede kullanır?
:::
