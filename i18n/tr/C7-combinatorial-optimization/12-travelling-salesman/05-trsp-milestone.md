---
title: Dönüm noktası
source: content/C7-combinatorial-optimization/12-travelling-salesman/05-trsp-milestone.md
source_hash: "878a7618"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 12.3'ün algoritması hiçbir zaman bir doğrusal program çözmez. Bir ağaç ve bir eşleme bulur. Şimdi, turunun alt tur gevşetmesinin $\operatorname{sub}$ değerine yakın olduğunu gösteriyoruz. Bu, $\operatorname{opt}$ ile bir karşılaştırmadan daha güçlüdür, çünkü $\operatorname{sub} \le \operatorname{opt}$'tur. Programın kendisi hakkında da bir şey söyler: değeri hiçbir zaman gerçek değerden uzak değildir.

Kısım 12.3'te bir en iyi turu parçalarına ayırdık. Bize bir ağaç ve iki eşleme verdi. Gevşetmenin bir $x$ çözümü bir tur değildir ve kesirleri olabilir. $x$'i parçalarına ayırmanın iki başka yoluna ihtiyacımız var. İkisi de daha önce ispatladığımız, politoplar hakkındaki teoremlerden gelir.

## Yarımları olan bir nokta

::: example ex:trsp-prism (Prizma)
0, 1, 2 ve 3, 4, 5 üçgenlerini ve aralarındaki 03, 14 ve 25 ayrıtlarını alın. Bu dokuz ayrıtın her birinin maliyeti 1'dir, öbür çiftlerin maliyeti ise en kısa bir yolun uzunluğudur. Üçgenler arasındaki üç ayrıtta $x_e = 1$, üçgenlerin altı ayrıtında $x_e = \frac12$ olsun. Her köşenin toplamı $1 + \frac12 + \frac12 = 2$'dir. Bir köşenin çevresindeki bir kesimin değeri 2, iki köşenin çevresindeki bir kesiminki en az 2 ve üç köşenin çevresindeki bir kesiminki en az 3'tür. Demek ki $x$, gevşetmenin $cx = 3 + 6 \cdot \frac12 = 6$ olan bir çözümüdür.

*Ağaç.* Bir kapsayan ağacın beş ayrıtı vardır, ama $x$'in toplamı 6'dır. Bu yüzden toplamı 5 olan $\frac56 x$'i alırız. @fig:trsp-milestone içinde altı kapsayan ağacın bir karışımı olarak yazılmıştır. Her ağacın maliyeti 5'tir ve $\frac56 cx = 5$'tir.

*Eşleme.* Ayrıtları 02, 14, 25, 34, 45 olan ağacın dereceleri 0, 1, 3 ve 4 köşelerinde tek sayıdır. Onları onarmak için, iki tarafının her birinde bu dört köşeden tek sayıda bulunan her kesimde ayrıtlara ihtiyacımız vardır. Ayrıtlarda $\frac12$ ve $\frac14$ bulunan $\frac12 x$'i alın. $x$'in her kesiminin değeri en az 2'dir, dolayısıyla $\frac12 x$'in her kesiminin değeri en az 1'dir. @thm:mpol-t-join gereğince bu, birleşimlerin bir karışımı için yeter. $\frac12 x$'in maliyeti 3'tür ve aslında iki ayrıt, 03 ve 14, yeter.
:::

::: figure fig:trsp-milestone {fig=c7-trsp-milestone width=0.98}
Prizmanın $x$ noktasını kullanmanın iki yolu. (a) Kalın ayrıtlarda 1, ince ayrıtlarda $\frac12$ olan $x$ noktası. (b) $\frac56 x$ noktası altı kapsayan ağacın bir karışımıdır. Her ağacın altındaki sayı onun ağırlığıdır. (c) $\frac12 x$ noktasının her kesimdeki değeri en az 1'dir. Kareler, ikinci ağacın derecesi tek sayı olan köşeleridir; kesikli eğri ise iç tarafında bunlardan biri olan bir kesimdir.
:::

Karışımı elle kontrol edebilirsiniz. Üçgenler arasındaki üç ayrıtın her birinin toplam ağırlığı $\frac56 = \frac{10}{12}$ olmalıdır. 03 ayrıtı, ağırlığı $\frac{2}{12}$ olan ikincisi dışında bütün ağaçlardadır. Bu doğrudur.

## Teorem

::: theorem thm:trsp-milestone (Wolsey 1980, Shmoys ve Williamson 1990) {lean="none: Mathlib has no spanning tree polytope and no T-joins; the Go tests check the bound for random points"}
$c$, $n \ge 3$ köşeli bir metrik gezgin satıcı problemi örneğinin maliyetleri ve $\operatorname{sub}$ onun alt tur gevşetmesinin değeri olsun. @alg:trsp-christofides algoritmasının turu en çok şuna mal olur:
$$ \Bigl( \frac32 - \frac1n \Bigr) \operatorname{sub} . $$ {#eq:trsp-milestone}
Demek ki $\operatorname{sub} \le \operatorname{opt} \le ( \frac32 - \frac1n ) \operatorname{sub}$'dur.
:::

::: proof
$x$, gevşetmenin bir en iyi çözümü olsun, yani $cx = \operatorname{sub}$ olsun. $G$, $V$ üzerindeki tam çizge olsun. Bir $U$ kümesi için $E[U]$, iki ucu da $U$'da olan ayrıtların kümesi olsun. $x(\delta(v)) = 2$ denklemlerini bütün $v \in U$ üzerinden toplayın. $E[U]$'daki her ayrıt iki kez, $\delta(U)$'daki her ayrıt bir kez sayılır. Demek ki
$$ 2 x(E[U]) + x(\delta(U)) = 2 \lvert U \rvert \qquad \text{her küme için: } U \subseteq V . $$ {#eq:trsp-inside}

*Adım 1: ağaç en çok $\frac{n-1}{n} cx$'e mal olur.* $z = \frac{n-1}{n} x$ olsun. $z$'nin $G$'nin kapsayan ağaç politopunda olduğunu gösteriyoruz. @thm:spst-tree-polytope gereğince üç şeyi kontrol etmemiz gerekir.

- $z \ge 0$'dır.
- $U = V$ için kesim boştur, dolayısıyla @eq:trsp-inside eşitliği $x(E) = n$ ve $z(E) = n - 1$ verir.
- $\emptyset \neq U \subsetneq V$ için $x(\delta(U)) \ge 2$'dir. Demek ki @eq:trsp-inside eşitliği $x(E[U]) \le \lvert U \rvert - 1$ verir. $\frac{n-1}{n}$ çarpanı 1'den küçüktür ve dolayısıyla $z(E[U]) \le \lvert U \rvert - 1$ de geçerlidir.

Demek ki $z$, kapsayan ağaçların geliş vektörlerinin bir dışbükey birleşimidir. @prop:pldy-linear-over-hull gereğince en az bir kapsayan ağacın maliyeti en çok $cz$'dir. Algoritmanın $T$ ağacı bir en ucuz ağaçtır, dolayısıyla $c(T) \le cz = \frac{n-1}{n} \, cx$'tir.

*Adım 2: eşleme en çok $\frac12 cx$'e mal olur.* $S$, $T$'de derecesi tek sayı olan köşelerin kümesi olsun. Hangi küme olduğunu bilmiyoruz ve bilmemiz de gerekmiyor. $\frac12 x$ noktası negatif değildir ve $\emptyset \neq U \subsetneq V$ olan her $U$ için $\frac12 x(\delta(U)) \ge 1$'dir. $\lvert U \cap S \rvert$ tek sayıysa $U$ boş değildir ve $\lvert S \rvert$ çift sayı olduğundan $U \neq V$'dir. Demek ki $\frac12 x$, $T$'nin yerinde $S$ kümesiyle @eq:mpol-join-system sistemini sağlar. Şimdi $c \ge 0$'dır ve @thm:mpol-t-join, $c(J) \le \frac12 cx$ olan bir $J$ $S$-birleşimi verir.

Geriye birleşimi $M$ eşlemesiyle karşılaştırmak kalır. @thm:wmat-t-join gereğince bir en ucuz $S$-birleşimi, $G$'nin $d(s, t)$ uzaklıkları maliyet olarak alındığında, $S$ üzerinde bir en ucuz mükemmel eşleme kadara mal olur. Üçgen eşitsizliği, $G$'de $s$'den $t$'ye hiçbir yolun $st$ ayrıtından ucuz olmadığını söyler, dolayısıyla $d(s, t) = c(st)$'dir. Demek ki $M$ böyle bir eşlemedir ve $c(M) \le c(J) \le \frac12 cx$'tir.

*Adım 3: birlikte.* Euler devresi $c(T) + c(M)$'ye mal olur ve kestirmeler onu daha pahalı yapmaz (@lem:trsp-shortcut). Demek ki tur en çok şuna mal olur:
$$ \frac{n-1}{n} \, cx + \frac12 \, cx = \Bigl( \frac32 - \frac1n \Bigr) \operatorname{sub} . $$
Tur ayrıca en az $\operatorname{opt}$'a mal olur. Bu, son satırı ispatlar.
:::

Bu, cildin dönüm noktasıdır. İspatın ne kullandığına bakın. Kapsayan ağaç politopu Bölüm 3'teki açgözlü algoritmadan geldi. $T$-birleşimi çokyüzlüsünün ispatı, Bölüm 6'daki mükemmel eşlemelerin politopununkiyle aynıdır: bir kesim büzülür. Eşlemenin kendisi Bölüm 5'teki Edmonds algoritmasından, Euler devresi D1'den gelir. Her parça kolay bir problem hakkındadır ve birlikte zor bir problemi ölçerler.

## İspatın yapmadığı

*Karışımları kimse yazmaz.* $z$'nin ağaçların bir karışımı olduğunu ve en az bir birleşimin en çok $\frac12 cx$'e mal olduğunu kullandık. Bunlardan hiçbirini hiçbir zaman hesaplamadık. Politoplar hakkındaki teoremler bunların var olduğunu söyler ve sonra algoritma en az onlar kadar iyi olan bir ağaç ve bir eşleme bulur.

*İki adım birbirini tanımaz.* Adım 2 her $T$ ağacı için geçerlidir, çünkü $\frac12 x$ bütün kesimlerde büyüktür. Bu cömertçedir. İki tarafının her birinde, derecesi tek sayı olan köşelerden çift sayıda bulunan bir kesim, birleşimin hiçbir ayrıtına ihtiyaç duymaz. $x(\delta(U)) = 2$ olan kesimler arasında böyle birçok kesimi olan bir ağaç seçebilseydik $\frac12 x$'ten küçük bir nokta yeterdi. Bu fikir $\frac32$'nin altına götürür ve Kısım 12.9 ne kadar altına götürdüğünü söyler.

*Üçgen eşitsizliği iki yerde kullanılır.* Kestirmeler için ve $d(s, t) = c(st)$ denklemi için kullanılır. Adım 1 ona ihtiyaç duymaz ve bütün maliyetler için, negatif olanlar için de, doğrudur.

*Derece denklemleri Adım 1'de kullanılır.* Kısım 3.6'da kapsayan ağaçlar için yalnızca kesimlerle daha zayıf bir gevşetme vardır. İspat $x(E[U]) \le \lvert U \rvert - 1$ eşitsizliklerini gerektirir ve bunlar derecelerle birlikte kesimlerden çıkar.

## Her çalıştırma için bir sayı

Teorem her örnek için $\operatorname{opt} / \operatorname{sub} \le \frac32 - \frac1n$ verir. Bu oranların en küçük üst sınırı gevşetmenin *tam sayılılık aralığıdır*, dolayısıyla bu aralık en çok $\frac32$'dir. Daha pratik olan ikinci bir kullanım vardır. Bir çalıştırmadan sonra bir $C$ turunuz ve $\operatorname{sub}$ sayısı vardır ve $c(C) / \operatorname{sub}$ bu bir örnek için bir orandır. Haritada $\frac{42}{38} \approx 1.105$'tir, teorem ise $\frac{11}{8} = 1.375$ vaat eder. Kısım 12.9'un 40 rastgele kasabası için program $5469 : 5075.5 \approx 1.078$ bulur.

::: check chk:trsp-milestone
1. Beş köşeli bir $x$ turu için $\frac45 x$'i kapsayan ağaçların bir karışımı olarak yazın.
2. Adım 2, $\lvert S \rvert$'nin çift sayı olmasını nerede kullanır?
3. $n = 4$ ve altı çiftin hepsinde $x_e = \frac23$ olsun. $z = \frac34 x$ ve üç köşeli bir $U$ kümesi için eşitsizliği kontrol edin.
4. Bir çalıştırma, 100 kasaba için 1300 km'lik bir tur ve $\operatorname{sub} = 1250$ döndürüyor. $\operatorname{opt}$ için hangi sınırlarınız vardır? @eq:trsp-milestone buna ne ekler?
:::
