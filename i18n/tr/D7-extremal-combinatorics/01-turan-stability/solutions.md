---
title: Çözümler
source: content/D7-extremal-combinatorics/01-turan-stability/solutions.md
source_hash: "4315a761"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tstb-opening
1. Mantel teoremi gereğince 9 ayrıtla yalnızca $K_{3,3}$ vardır. 6 köşeli, iki parçalı olmayan üçgensiz bir çizgenin en çok $\lfloor \frac{25}{4} \rfloor + 1 = 7$ ayrıtı vardır. Demek ki 8 ayrıtla çizge iki parçalıdır ve tarafları $k(6 - k) \ge 8$ koşulunu sağlar. Bu çizge $K_{2,4}$ ya da bir ayrıtı eksik $K_{3,3}$ çizgesidir.
2. $a^2 = 9$ silme gerekir. Çizgenin 15 köşesi ve $5 \cdot 9 = 45$ ayrıtı vardır ve $\lfloor \frac{225}{4} \rfloor = 56$.
3. $K_{3,3}$ çizgesini alın, bir $xy$ ayrıtını silin ve yeni bir $w$ köşesini $x$ ve $y$ ile birleştirin. Bu çizgenin $9 - 1 + 2 = 10$ ayrıtı vardır ve üçgeni yoktur. Geri kalan kısımdaki bir $x'y'$ ayrıtıyla $w\,x\,y'\,x'\,y$ bir 5-döngüdür.
:::

::: answer chk:tstb-supersaturation
1. Burada $\lfloor \frac{64}{4} \rfloor + 1 = 17$. Çizgenin bir üçgeni vardır. Bu üçgenin bir ayrıtını sileriz ve 17 ayrıt kalır, bu yüzden en az 4 üçgen kalır. Rademacher teoremi en az $4 + 1 = 5$ verir. Moon ve Moser eşitsizliği $\frac{18}{3} \left( \frac{4 \cdot 18}{8} - 8 \right) = 6$ verir ve bu, burada daha iyidir.
2. $T_3(6)$ için $n = 6$, $m = 12$ ve üçgen sayısı $2 \cdot 2 \cdot 2 = 8$'dir. Sol taraf $\frac{8}{12} = \frac{2}{3}$'dir. Sağ taraf $\frac{1}{3} \left( \frac{4 \cdot 12}{6} - 6 \right) = \frac{2}{3}$'dir.
3. $\frac{1}{2} \left( 1 - \frac{1}{x} \right) = 0.3$ eşitliğinden $\frac{1}{x} = 0.4$, yani $x = 2.5$ buluruz. $r = 2$ ile sınır $\left( \frac{n}{2.5} \right)^3 \cdot \frac{2.5 \cdot 1.5 \cdot 0.5}{6} = 0.02\, n^3$ olur.
:::

::: answer chk:tstb-majorization
1. $N(b) = \{a, c\}$, bu yüzden $V_1 = \{b, d\}$ ve $U_1 = \{a, c\}$. $\{a, c\}$ içinde ayrıt yoktur, bu yüzden $V_2 = \{a, c\}$. $H$ çizgesi $a\,b\,c\,d$ 4-döngüsüdür. Yeni ayrıtı $ad$'dir.
2. $K_2$ içermeyen bir çizgenin ayrıtı yoktur. O zaman $V_1 = V$ olur ve $H$'nin ayrıtı yoktur. Teorem her derece için $0 \ge 0$ der.
3. $x_1$'in $\Delta$ komşusu olduğu için $V_1$'in $n - \Delta$ köşesi vardır. $r = 2$ için $H$ çizgesi $K_{n - \Delta, \Delta}$'dır, bu yüzden $e(G) \le e(H) = \Delta(n - \Delta)$.
:::

::: answer chk:tstb-furedi
1. $t_3(12) = 48$, bu yüzden $t = 3$ ve en çok 3 silme çizgeyi 3-parçalı yapar.
2. Parça sayısında. $x_1, x_2, \dots$ köşeleri ikişer ikişer komşudur, bu yüzden bunlardan en çok $r$ tane vardır. O zaman $H$ $r$-parçalıdır ve en çok $t_r(n)$ ayrıtı vardır.
3. @eq:tstb-inner gereğince $\sum_i e(V_i) \le e(H) - e(G)$. Burada $V_1$'in $n - \Delta$ köşesi, $V_2$'nin $\Delta$ köşesi vardır, ya da $\Delta = 0$ için $V_2$ yoktur. Bu yüzden $e(H) = \Delta(n - \Delta)$ olur ve parçaların içindeki ayrıtları sileriz.
:::

::: answer chk:tstb-stability
1. $T_2(4)$ bir 4-döngüdür. $K_{1,3}$'ün merkezinin 4-döngünün her kopyasındaki derecesi 2'dir, bu yüzden en çok 2 ayrıt ortaktır ve 2 ortak ayrıt mümkündür. Uzaklık $3 + 4 - 2 \cdot 2 = 3$'tür.
2. $\delta = \min \left( \frac{0.02}{6}, \frac{0.0004}{4} \right) = 0.0001$. $n = 1000$ için bu, $0.0001 \cdot 10^6 = 100$ eksik ayrıt demektir.
3. En az $D = 101$ ayrıt silinmelidir. @lem:tstb-far en az $\frac{100}{6}(2450 + 101 - 2500) = \frac{100 \cdot 51}{6} = 850$ üçgen verir.
:::

::: answer chk:tstb-minimum-degree
1. Burada $r = 4$ ve $\frac{3r - 4}{3r - 1}\, n = \frac{8}{11} \cdot 20 = 14.5\ldots < 15$. Demek ki @thm:tstb-aes uygulanabilir.
2. Beşgen $1, 2, 3, 4, 5$ olsun. O zaman $v = 1$, $w_1 = 3$, $w_2 = 4$, $S = \{2\}$ ve $T = \{5\}$ olur. Burada $k = 0$'dır ve @eq:tstb-brandt şunu söyler: $\delta \le \left( 1 - \frac{3}{5} \right) n = \frac{2n}{5}$.
3. İspat $0 \le k \le r - 2$ koşulunu kullanır ve bu, $r = 1$ için imkânsızdır. Önerme $r = 1$ için doğrudur: $K_2$ içermeyen bir çizgenin ayrıtı yoktur, bu yüzden 1-parçalıdır.
:::

::: answer chk:tstb-bipartite-distance
1. $\min \left( 30, 60 - \frac{4 \cdot 3600}{400} \right) = \min(30, 24) = 24$. Sanı $\frac{400}{25} = 16$ der.
2. Beşgen $0, 1, 2, 3, 4$ olsun ve 5, 0'a komşu olsun. $m = 6$ ayrıt vardır ve $0, \dots, 5$ köşelerinin dereceleri $3, 2, 2, 2, 2, 1$'dir. $e(R_v) = 6 - \sum_{u \in N(v)} d(u)$ ile $1, 1, 2, 2, 1, 3$ elde ederiz. Ortalama $\frac{10}{6}$'dur ve teoremin sınırı $6 - \frac{4 \cdot 36}{36} = 2$'dir.
3. Fark $\frac{n^2}{4} - 2m + \frac{4m^2}{n^2} = \left( \frac{n}{2} - \frac{2m}{n} \right)^2 \ge 0$'dır. İki sayı yalnızca $m = \frac{n^2}{4}$ için eşittir. Demek ki iki sınırı da aşağı doğru doğal sayılara yuvarlarsak, $r = 2$ için @thm:tstb-efps en az @thm:tstb-furedi kadar iyidir.
:::

::: answer chk:tstb-computing
1. Beşgen $0, 1, 2, 3, 4$ olsun ve 5, 0'a komşu olsun. O zaman derecesi 3 olan $x_1 = 0$, $V_1 = \{0, 2, 3\}$ ve $U = \{1, 4, 5\}$ olur. $U$ içinde ayrıt yoktur, bu yüzden $V_2 = \{1, 4, 5\}$. Bir ayrıt bir parçanın içindedir: $23$ ayrıtı.
2. Bir tam alt çizge oluştururlar. Bunlardan $k$ tane varsa $G$, $K_k$ içerir. Daha büyük bir tam alt çizge bulunabilir, çünkü seçim açgözlüdür.
3. İki tarafa bir bölüntü, iki taraf yer değiştirdiğinde aynı kalır. Bu yüzden bir köşeyi, burada $n - 1$'i, belirlenmiş bir tarafta tutabiliriz.
:::

## Alıştırmalar

::: solution exr:tstb-turan-plus-edge
$xy$ ayrıtı $K_{4,4}$'ün bir parçasının iki köşesini birleştirsin. Her üçgen $xy$'yi içermelidir, çünkü $K_{4,4}$'ün üçgeni yoktur; üçüncü köşe ise öbür parçanın 4 köşesinden herhangi biridir. Demek ki 4 üçgen vardır. Rademacher'in sınırı $\lfloor 8/2 \rfloor = 4$'tür. Moon ve Moser eşitsizliği $\frac{17}{3} \left( \frac{4 \cdot 17}{8} - 8 \right) = \frac{17}{6} = 2.83\ldots$, yani 3 verir.

$T_3(9)$'da her parçanın 3 köşesi vardır. 4 köşeli bir tam alt çizge yeni ayrıtı ve öbür iki parçanın her birinden bir köşeyi içermelidir. Bunlardan $3 \cdot 3 = 9$ tane vardır.
:::

::: solution exr:tstb-five-vertices
Çizge iki parçalı değilse, üçgen olmadığı için en kısa tek döngüsünün uzunluğu 5'tir. Bu döngü 5 köşenin ve 5 ayrıtın hepsini içerir, bu yüzden çizge beşgendir. Bir silme onu iki parçalı yapar.

Çizge iki parçalıysa taraflarında 1 ve 4 köşe ya da 2 ve 3 köşe vardır. Birinci durumda en çok 4 ayrıt vardır. İkinci durumda çizge, 6 ayrıtından biri eksik $K_{2,3}$ çizgesidir. Bu ayrıtların hepsi aynı görünür, bu yüzden bu bir tek çizgedir. Silme gerektirmez.
:::

::: solution exr:tstb-prism
Her iki çizgenin de 9 ayrıtı vardır. $K_{3,3}$'ün, prizmanın köşeleri üzerindeki bir kopyasının tarafları $A$ ve $B$ olsun. Prizmanın iki üçgeninin her birinin aynı tarafta iki köşesi vardır, bu yüzden her birinin bu kopyada olmayan bir ayrıtı vardır. Demek ki en çok $9 - 2 = 7$ ayrıt ortaktır ve uzaklık en az $9 + 9 - 2 \cdot 7 = 4$'tür.

$A = \{1, 2', 3'\}$ ve $B = \{2, 3, 1'\}$ alın. Prizmanın tarafların içinde kalan ayrıtları $2'3'$ ve $23$'tür. Demek ki 7 ayrıt ortaktır ve uzaklık 4'tür.
:::

::: solution exr:tstb-23-edges
@thm:tstb-furedi $25 - 23 = 2$ silme verir. @thm:tstb-efps $23 - \frac{4 \cdot 529}{100} = 1.84$, yani 1 silme verir. @prop:tstb-nonbipartite gereğince 10 köşeli, iki parçalı olmayan üçgensiz bir çizgenin en çok $\lfloor \frac{81}{4} \rfloor + 1 = 21$ ayrıtı vardır. Demek ki çizge iki parçalıdır ve hiçbir silme gerekmez.
:::

::: solution exr:tstb-dense-conjecture
$c = m/n^2 \ge \frac{1}{5}$ olsun. @thm:tstb-efps gereğince en çok $(c - 4c^2)\, n^2$ silme yeter. $c - 4c^2$ fonksiyonunun türevi bu aralıkta $1 - 8c < 0$'dır, bu yüzden fonksiyon en çok $\frac{1}{5}$'deki değeri kadardır ve bu değer $\frac{1}{5} - \frac{4}{25} = \frac{1}{25}$'dir. Fonksiyon kesin azalandır, bu yüzden $\frac{n^2}{25}$ sayısının tamamı yalnızca $m = \frac{n^2}{5}$ için ortaya çıkar.
:::

::: solution exr:tstb-rademacher-sharp
1. $X$, $T_2(n)$'nin $\lceil n/2 \rceil$ köşeli büyük parçası, $Y$ de öbür parça olsun. Bir $x \in X$ seçin ve onu $X$'in başka $q$ köşesiyle birleştirin. Bu, $q \le \lceil n/2 \rceil - 1$ için mümkündür. Yeni ayrıtlar bir yıldız oluşturur ve $X$ içinde üçgen yoktur. Hiçbir üçgenin $Y$'de iki köşesi yoktur. Demek ki her üçgen yeni bir ayrıttan ve $Y$'nin bir köşesinden oluşur ve bunlardan $q \lfloor n/2 \rfloor$ tane vardır. $n \ge 3$ için $q = 1$ değerine izin vardır ve bu değer $\lfloor n/2 \rfloor$ üçgen verir.
2. Yeni ayrıt büyük parçanın her köşesiyle bir üçgen oluşturur, bu yüzden $\lceil n/2 \rceil = \lfloor n/2 \rfloor + 1$ üçgen vardır. Bu, minimumdan bir fazladır.
3. $K_{2,2,2} = T_3(6)$ çizgesinin 12 ayrıtı ve $2 \cdot 2 \cdot 2 = 8 < 9$ üçgeni vardır.
:::

::: solution exr:tstb-moon-moser-edges
1. $s = 2$ için eşitsizlik $\frac{k_3}{m} \ge \frac{1}{3} \left( \frac{4m}{n} - n \right)$ olur. Demek ki $k_3 \ge \frac{m(4m - n^2)}{3n}$.
2. $s = 2$ için $C$ kümeleri tek köşelerdir ve $a(C)$ derecedir. $P$'nin alt sınırı dereceler için Cauchy ve Schwarz eşitsizliğini kullanır; eşitlik ancak ve ancak bütün dereceler eşitse vardır. Üst sınır, bir $A$ ayrıtının her iki ucuna birden komşu olmayan her köşenin en çok bir eş verdiğini kullanır. Eşitlik ancak ve ancak $A$'nın dışındaki böyle her köşe $A$'nın bir ucuna komşuysa vardır. Son eşitsizlik ancak ve ancak her iki sınır da eşitlikse bir eşitliktir.
3. Parçaları eşit büyüklükte olan bir tam çok parçalı çizgede bütün dereceler eşittir. Bir ayrıtın iki ucu farklı parçalardadır, bu yüzden başka her köşe bunlardan birine komşudur. Şimdi $G$, madde 2'nin iki koşulunu sağlasın. $u$ ile $v$'nin komşu olmadığını, $v$ ile $w$'nin komşu olmadığını ve $u \ne w$ olduğunu varsayalım. $uw$ bir ayrıt olsaydı $v$ onun uçlarından birine komşu olurdu. Demek ki $u$ ile $w$ komşu değildir. Bu yüzden “eşit ya da komşu değil” bağıntısı bir denklik bağıntısıdır ve $G$ tam çok parçalıdır. $p$ köşeli bir parçadaki bir köşenin derecesi $n - p$'dir, bu yüzden bütün parçaların büyüklüğü aynıdır. $m \ge 1$ olduğu için en az 2 parça vardır.
:::

::: solution exr:tstb-majorizing-graphs
1. Bütün dereceler 2'dir, bu yüzden $x_1$ herhangi bir $i$ köşesi olabilir. O zaman 5 modülüne göre alınan $U_1 = \{i - 1, i + 1\}$ kümesinde ayrıt yoktur ve $H$, tarafları $\{i - 1, i + 1\}$ ile öbür üç köşe olan tam iki parçalı çizgedir. $i$'nin beş seçimi iki köşeli beş farklı küme verir, bu yüzden 5 çizge vardır. Hepsi $K_{2,3}$'e izomorftur.
2. $G$'deki bütün dereceler 1'dir. $K_{1,3}$'teki ve $K_{2,2}$'deki bütün dereceler en az 1'dir, bu yüzden her birinin her kopyası $G$'yi majorize eder. Kurulumda $x_1$'in derecesi 1'dir, bu yüzden $V_1$'in 3 köşesi vardır ve $H \cong K_{1,3}$. $K_{2,2}$ çizgesi ortaya çıkmaz.
3. En büyük derece 2'dir. Üçgenin üç köşesinde ve yolun ortadaki köşesinde ortaya çıkar. $x_1$ ortadaki köşeyse $U_1$ yolun iki ucundan oluşur ve ayrıtı yoktur. Demek ki $H = K_{4,2}$'dir ve 8 ayrıtı vardır. $x_1$ üçgendeyse $U_1$ iki komşu köşeden oluşur ve bunlar iki parça verir. Demek ki $H = K_{4,1,1}$'dir ve $4 + 4 + 1 = 9$ ayrıtı vardır.
:::

::: solution exr:tstb-best-nonbipartite
1. $p = \lfloor \frac{n-1}{2} \rfloor$ ve $q = \lceil \frac{n-1}{2} \rceil$ olmak üzere $K_{p,q}$ çizgesini alın. $n \ge 5$ olduğu için her iki sayı da en az 2'dir. Bir $xy$ ayrıtını silin, yeni bir $w$ köşesi ekleyin ve onu $x$ ve $y$ ile birleştirin. $n$ köşe ve $pq - 1 + 2 = \lfloor \frac{(n-1)^2}{4} \rfloor + 1$ ayrıt vardır. Bir üçgen $w$, $x$ ve $y$'yi içerirdi, ama $x$ ile $y$ komşu değildir. $x$'in tarafında bir $x' \ne x$ ve $y$'nin tarafında bir $y' \ne y$ seçin. O zaman $w\,x\,y'\,x'\,y$ bir 5-döngüdür, bu yüzden çizge iki parçalı değildir.
2. Ayrıt sayısı $1 \cdot 2 + 2 \cdot 2 + 2 \cdot 2 + 2 \cdot 1 + 1 \cdot 1 = 13$'tür ve $\lfloor \frac{49}{4} \rfloor + 1 = 13$. Dereceler, komşu iki kümenin büyüklüklerinin toplamlarıdır: $1 + 2 = 3$, $1 + 2 = 3$, $2 + 2 = 4$, $2 + 1 = 3$ ve $2 + 1 = 3$. Demek ki en küçük derece 3'tür. Madde 1'deki çizgede $w$ köşesinin derecesi 2'dir.
:::

::: solution exr:tstb-pentagon-clique
1. Bir tam alt çizgenin 5-döngüde en çok 2, geri kalan kısımda en çok $r - 2$ köşesi vardır, bu yüzden $K_{r+1}$ yoktur. Bir boyama 5-döngüde en az 3 renk, $K_{r-2}$'de ise başka $r - 2$ renk kullanır, bu yüzden $G$ $r$-parçalı değildir. 5-döngünün bir köşesinin derecesi $2 + (r - 2) = r$'dir. $K_{r-2}$'nin bir köşesinin derecesi $n - 1 = r + 2$'dir. Demek ki $\delta(G)/n = \frac{r}{r + 3}$. $r = 2$ için bu, $\frac{2}{5} = \frac{3r - 4}{3r - 1}$'dir. $r \ge 3$ için daha küçüktür, çünkü $(3r - 4)(r + 3) - r(3r - 1) = 6r - 12 > 0$.
2. $\beta = b/a$ olsun. O zaman $n = (5 + (r - 2) \beta)\, a$. İki tür köşenin dereceleri $(2 + (r - 2) \beta)\, a$ ve $(5 + (r - 3) \beta)\, a$'dır. $n$'ye bölününce şunlar elde edilir:
$$ 1 - \frac{3}{5 + (r - 2) \beta} \qquad \text{ve} \qquad 1 - \frac{\beta}{5 + (r - 2) \beta} . $$
Birinci sayı $\beta$ ile artar. İkincisi azalır, çünkü $\frac{\beta}{5 + (r - 2) \beta} = \frac{1}{5/\beta + r - 2}$ artar. $\beta = 3$ için ikisi de $1 - \frac{3}{3r - 1} = \frac{3r - 4}{3r - 1}$'dir. $\beta \ne 3$ için bunlardan biri bu sayıdan küçüktür, dolayısıyla $\delta(G)/n$ de küçüktür.
3. Bağımsız kümelerin yerinde tek köşeler varken $b = 1$'dir ve $b = 3a$ imkânsızdır. O zaman $r \ge 3$ için $\delta(G)/n$ oranı @thm:tstb-aes içindeki sayıdan küçüktür ve büyük $a$ için $\frac{2}{5}$'ye yakındır. $3a$ büyüklüğündeki kümeler tam bu sayıyı verir.
:::

::: solution exr:tstb-large-cut
1. Bir yıldızın bir tane iki parçalı bölüntüsü vardır: merkez bir tarafta, yapraklar öbür taraftadır. Her $W_i$ için hangi tarafın sola, hangisinin sağa gideceğini $\frac{1}{2}$ olasılıkla, bütün $i$'ler için bağımsız olarak seçin. Tek başına bir köşe sola ya da sağa gider. Bir $W_i$ kümesinin içindeki $f$ ayrıtın her biri iki tarafı birleştirir. İki farklı küme arasındaki bir ayrıt, bağımsızlık gereğince, iki tarafı $\frac{1}{2}$ olasılıkla birleştirir. Demek ki sol ile sağ arasındaki ayrıt sayısının beklenen değeri $f + \frac{m - f}{2} = \frac{m + f}{2}$'dir. En az bir seçim en az bu sayıda ayrıt verir (@prop:dp-first-moment).
2. $n$ üzerinde tümevarım kullanırız. $n = 1$ için tek başına bir köşe alın. $n \ge 2$ olsun ve köklü bir kapsayan ağaç ile kökten en büyük uzaklıkta bir $x$ yaprağı alın. $y$, $x$'in ebeveyni olsun. $y$'nin bütün çocukları yapraktır, çünkü $y$'nin bir torunu kökten $x$'ten daha uzak olurdu. $y$'nin iki çocuğu $G$'de komşuysa bunları bir $W_1$ kümesi olarak alırız ve bu, bir ayrıtlı bir yıldızdır. Değilse $W_1$, $y$'den ve bütün çocuklarından oluşsun. O zaman $G[W_1]$, merkezi $y$ olan bir yıldızdır. Her iki durumda da ağacın geri kalanı bağlantılıdır ya da boştur. Boş değilse, geri kalan köşeler üzerindeki çizge için tümevarım hipotezini kullanırız.
3. $w \ge 2$ köşeli bir yıldızın $w - 1 \ge \frac{w}{2}$ ayrıtı vardır. En çok bir köşe bir yıldızda değildir, bu yüzden $f \ge \frac{n - 1}{2}$. Madde 1 ile, en az $\frac{m}{2} + \frac{n - 1}{4}$ ayrıtlı iki parçalı bir alt çizge vardır. $n$ tek iken $K_n$ için bu sayı $\frac{n(n - 1)}{4} + \frac{n - 1}{4} = \frac{(n - 1)(n + 1)}{4}$'tür. Bu, $\frac{n-1}{2}$ ile $\frac{n+1}{2}$'nin çarpımıdır ve $n$ köşeli hiçbir iki parçalı çizgenin daha fazla ayrıtı yoktur.
:::

::: solution exr:tstb-compute-distance
`Table(n)` çağrısını yapın ya da `TriangleFree(n)` çizgelerinin üzerinden geçip her $m$ ayrıt sayısı için `Distance` fonksiyonunun en büyük değerini alın.

| $n$ | en büyük silme sayısı | şu $m$ değerleri için | $\lfloor n^2/25 \rfloor$ |
| --- | --- | --- | --- |
| 1 ile 4 arası | 0 | hepsi | 0 |
| 5 | 1 | 5 | 1 |
| 6 | 1 | 5 ile 7 arası | 1 |
| 7 | 1 | 5 ile 10 arası | 1 |
| 8 | 2 | 10 ile 12 arası | 2 |
| 9 | 2 | 10 ile 16 arası | 3 |

Sanı bütün bu $n$ değerleri için doğrudur. $n = 9$ için $\frac{81}{25} = 3.24$'e izin verir, ama hiçbir çizge 3 silme gerektirmez. Öbür $n$ değerleri için $\frac{n^2}{25}$'in tam kısmına ulaşılır. Değeri pozitif olan en büyük $m$, $n \ge 5$ için, @prop:tstb-nonbipartite ile söylendiği gibi $\lfloor \frac{(n-1)^2}{4} \rfloor + 1$'dir.
:::

::: solution exr:tstb-lean-five
`turanNumber` fonksiyonu, sonlu bir tip üzerindeki bir çizgenin ayrıt sayısıyla tanımlanır, bu yüzden Lean onu `decide` ile hesaplayabilir. Turán teoremi sınırı `Fintype.card V` ile verir ve biz bunun yerine 5 koyarız.

```lean
import Mathlib.Combinatorics.SimpleGraph.Extremal.Turan

open SimpleGraph Finset

/-- The Turán graph `T₂(5)` has 6 edges. -/
example : turanNumber 5 2 = 6 := by decide

/-- A graph on 5 vertices with no triangle has at most 6 edges. -/
example {V : Type*} [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj]
    (hV : Fintype.card V = 5) (h : G.CliqueFree 3) : #G.edgeFinset ≤ 6 := by
  have bound : #G.edgeFinset ≤ turanNumber (Fintype.card V) 2 :=
    CliqueFree.card_edgeFinset_le h
  rw [hV] at bound
  have six : turanNumber 5 2 = 6 := by decide
  omega
```
:::

::: solution exr:tstb-majorization-equality
1. $G$ sıkı olsun ve $H$, @thm:tstb-degree-majorization içindeki çizge olsun. $H$ $r$-parçalıdır ve $G$'yi majorize eder, bu yüzden dereceleri aynıdır ve o zaman $H = G$. Demek ki $G$, en çok $r$ tane boş olmayan parçası olan tam çok parçalı bir çizgedir. Parça sayısının $r$'den az olduğunu varsayalım. Bir parçanın en az 2 köşesi varsa onu boş olmayan iki parçaya ayırırız. Yeni tam çok parçalı çizgenin en çok $r$ parçası vardır, $G$'yi majorize eder ve bazı dereceleri daha büyüktür; bu bir çelişkidir. Demek ki bütün parçaların bir köşesi vardır ve $n < r$ olmak üzere $G = K_n$'dir.
2. $V(v)$, $G$'nin $v$'yi içeren parçası olsun; o zaman $d_G(v) = n - \lvert V(v) \rvert$. $H$ $r$-parçalı olsun ve $G$'yi majorize etsin; $V$'nin, $H$'nin en çok $r$ tane boş olmayan bağımsız kümesine bir bölüntüsünü sabit tutalım. $W(v)$ ipucundaki gibi olmak üzere $d_H(v) \le n - \lvert W(v) \rvert$. Demek ki her $v$ için $\lvert W(v) \rvert \le \lvert V(v) \rvert$. Bir $W$ kümesinin köşeleri ipucundaki toplama $\lvert W \rvert \cdot \frac{1}{\lvert W \rvert} = 1$ katkısını yapar, bu yüzden
$$ r \ge \sum_v \frac{1}{\lvert W(v) \rvert} \ge \sum_v \frac{1}{\lvert V(v) \rvert} = r . $$
Demek ki her $v$ için $\lvert W(v) \rvert = \lvert V(v) \rvert$ ve $d_H(v) \le n - \lvert V(v) \rvert = d_G(v)$. $d_H(v) \ge d_G(v)$ ile birlikte dereceler eşittir.
3. $r = 2$ olsun; $G$ ve $H$ de $1\,2\,3\,4$ ve $1\,3\,2\,4$ 4-döngüleri olsun. İkisi de $K_{2,2}$'nin bütün dereceleri 2 olan kopyalarıdır. Madde 2 gereğince $G$ sıkıdır ve $H \neq G$'dir, çünkü $13$ yalnızca $H$'nin ayrıtıdır.
:::

::: solution exr:tstb-stability-k4
1. $r = 3$ için teorem $\delta = \min \left( \frac{\varepsilon}{6}, \frac{\varepsilon^2}{6} \right)$ değerine izin verir ve bu, $\varepsilon \le 1$ için $\frac{\varepsilon^2}{6}$'dır. $\varepsilon = 0.1$ ve $n = 600$ için $\frac{0.01}{6} \cdot 360\,000 = 600$ eksik ayrıta izin verir ve $t_3(600) = 120\,000$'dir.
2. $H$ çizgesinin $\frac{1}{2}(n^2 - (k + a)^2 - k^2 - (k - a)^2) = \frac{1}{2}(n^2 - 3k^2) - a^2$ ayrıtı vardır ve birinci terim $t_3(n)$'dir. $A_1, A_2, A_3$ bu sırayla $H$'nin parçaları, $B_1, B_2, B_3$ de $T_3(n)$'nin bir kopyasının parçaları olsun ve $x_{ij} = \lvert A_i \cap B_j \rvert$ olsun. Düzenleme uzaklığı, iki çizgenin yalnız birinde ayrıt olmayan ikililerin de sayısıdır. Her iki çizgede de ayrıt olmayan ikililer yalnızca parçaların içindedir, bu yüzden uzaklık şudur:
$$ \sum_i \binom{\lvert A_i \rvert}{2} + 3 \binom{k}{2} - 2 \sum_{i,j} \binom{x_{ij}}{2} = 3k^2 + a^2 - \sum_{i,j} x_{ij}^2 . $$
Derecesi 1 olan terimler birbirini götürür, çünkü $\lvert A_i \rvert$ sayılarının, $\lvert B_j \rvert$ sayılarının ve $x_{ij}$ sayılarının her birinin toplamı $n$'dir. $x_{1j}$ sayılarının toplamı $k + a$'dır ve her biri en çok $k$'dir. Bunlardan ikisi kesin olarak 0 ile $k$ arasındaysa küçük olandan büyük olana 1 aktarabiliriz ve karelerin toplamı büyür. Demek ki $\sum_j x_{1j}^2 \le k^2 + a^2$. Ayrıca $\sum_j x_{2j}^2 \le k^2$ ve $\sum_j x_{3j}^2 \le (k - a)^2$. Bu yüzden düzenleme uzaklığı en az $3k^2 + a^2 - k^2 - a^2 - k^2 - (k - a)^2 = 2ak - a^2$'dir. $a$ köşeyi $A_1$'den $A_3$'e taşıdığımızda eşitlik vardır.
3. $\alpha$, $9 \varepsilon < \alpha < 1$ koşulunu sağlayan bir rasyonel sayı olsun. $a = \alpha k$ bir doğal sayı olacak şekilde $k \ge 1$ seçin. $H$'nin $T_3(n)$'ye uzaklığı $(2 \alpha - \alpha^2) k^2 > \alpha k^2 > 9 \varepsilon k^2 = \varepsilon n^2$'dir. $H$, $K_4$ içermediği ve teorem $\delta$ için geçerli olduğu için $\delta n^2$'den fazla ayrıt eksiktir. Demek ki $\alpha^2 k^2 > 9 \delta k^2$, yani $\delta < \frac{\alpha^2}{9}$. Bu, bu türden her $\alpha > 9 \varepsilon$ için geçerlidir, bu yüzden $\delta \le \frac{81 \varepsilon^2}{9} = 9 \varepsilon^2$.
:::

::: solution exr:tstb-turan-plus-one
1. $r + 1$ köşeli bir tam alt çizgenin bir parçada iki köşesi vardır, bu yüzden yeni ayrıtı içerir. Öbür $r - 1$ parçanın her birinde bir köşesi vardır ve bu parçaların her birinin $\frac{n}{r}$ köşesi vardır.
2. $r$, $n$'yi böldüğü için @prop:tur-edge-count gereğince $t_r(n) = \left( 1 - \frac{1}{r} \right) \frac{n^2}{2}$. Demek ki $\frac{1}{x} \cdot \frac{n^2}{2} = \frac{1}{r} \cdot \frac{n^2}{2} - 1$ ve bu, formülü verir. $n \ge 2r$ koşulundan $\frac{2}{n^2} \le \frac{1}{2r^2} < \frac{1}{r}$ elde ederiz. Demek ki $0 < \frac{1}{x} < \frac{1}{r}$ ve $x > r$.
3. @cor:tstb-many-cliques ile verilen sınır şudur:
$$ \frac{n^{r+1}}{(r+1)!} \prod_{j=1}^{r} \left( 1 - \frac{j}{x} \right) . $$
$j < r$ için çarpan en az $1 - \frac{j}{r} = \frac{r - j}{r}$'dir. $j = r$ için $1 - r \left( \frac{1}{r} - \frac{2}{n^2} \right) = \frac{2r}{n^2}$'dir. Çarpım en az $\frac{(r-1)!}{r^{r-1}} \cdot \frac{2r}{n^2}$'dir. Demek ki
$$ k_{r+1}(G) \ge \frac{n^{r+1}}{(r+1)!} \cdot \frac{(r-1)!}{r^{r-1}} \cdot \frac{2r}{n^2} = \frac{2}{r + 1} \left( \frac{n}{r} \right)^{r-1} . $$
$r = 2$ için bu, $\frac{2}{3} \cdot \frac{n}{2} = \frac{n}{3}$ üçgendir. Rademacher teoremi en iyi sayı olan $\frac{n}{2}$'yi verir. Her $r$ için ve $r$'nin böldüğü bütün büyük $n$ değerleri için madde 1'deki çizge en küçük sayıda $K_{r+1}$ içerir [@lovaszsimonovits1983]. Bunu burada ispatlamıyoruz.
:::

::: solution exr:tstb-pentagon-map
1. $G$'nin iki parçalı olmadığını varsayalım ve $C$, uzunluğu $\ell \ge 5$ olan bir en kısa tek döngü olsun. @prop:tstb-nonbipartite ispatındaki gibi, $G$'nin her köşesinin $C$ üzerinde en çok iki komşusu vardır. Demek ki $C$ üzerindeki derecelerin toplamı en çok $2n$'dir ve $\ell \cdot \frac{3n}{8} < 2n$. Bu, $\ell < \frac{16}{3}$ verir, bu yüzden $\ell = 5$. İki parçalı bir çizgenin 5-döngüye bir homomorfizması vardır: bir tarafı 1'e, öbür tarafı 2'ye gönderin. Bu yüzden $v_1 \dots v_5$, $G$'de bir 5-döngü olsun.
2. $x$, $G$'nin bir köşesi olsun. Döngünün $x$'e komşu olan köşelerinin herhangi ikisi birbirine komşu değildir. Demek ki bunlardan en çok iki tane vardır ve iki tane olduğunda $v_{i-1}, v_{i+1}$ biçimindedirler. Bu yüzden $A_i$ kümeleri ayrıktır ve $B$'nin bir köşesinin döngü üzerinde en çok bir komşusu vardır. $v_1, \dots, v_5$ köşelerinin derecelerinin toplamı en çok $2(n - \lvert B \rvert) + \lvert B \rvert$'dir ve $\frac{15n}{8}$'den fazladır, bu yüzden $\lvert B \rvert < \frac{n}{8}$. $A_i$'nin köşeleri $v_{i+2}$'ye de $v_{i+3}$'e de komşu değildir. Bu iki köşe komşudur, bu yüzden komşulukları ayrıktır ve birlikte $\frac{6n}{8}$'den fazla köşeleri vardır. Demek ki $\lvert A_i \rvert < \frac{n}{4}$. $A_i$'nin iki köşesinin ortak komşusu $v_{i+1}$'dir; $A_i$'nin bir köşesi ile $A_{i+2}$'nin bir köşesi için de aynısı geçerlidir. Ortak komşusu olan köşeler komşu değildir. Demek ki yalnızca $A_i$ ile $A_{i+1}$ arasındaki ayrıtlar kalır.
3. $x$ bir köşe olsun. Listenin $x$'e komşu olan elemanlarının herhangi ikisi birbirine komşu değildir. Bunlardan en çok ikisi $v_1, \dots, v_5$ arasındadır. $b$ köşesi $a_1$ ve $a_2$'ye komşudur. Bu yüzden $x$, $b, a_1, a_2$ köşelerinden birden fazlasına komşuysa $a_1$ ve $a_2$'ye komşudur, $b$'ye komşu değildir. $a_1$ köşesi $v_5$ ve $v_2$'ye, $a_2$ de $v_1$ ve $v_3$'e komşudur. Bu durumda $x$ döngü üzerinde yalnızca $v_4$'e komşu olabilir. Demek ki $x$ her durumda en çok 3 elemana komşudur. Bir köşe listede iki kez geçse de bu doğru kalır. Bu yüzden 8 elemanın derecelerinin toplamı en çok $3n$'dir. Ama bu toplam $8 \cdot \frac{3n}{8} = 3n$'den fazladır; bu bir çelişkidir. Aynısı her $i$ için $A_i$ ve $A_{i+1}$ için geçerlidir.
4. $b \in B$ olsun. $B$'nin dışında $\frac{3n}{8} - \frac{n}{8} = \frac{n}{4}$'ten fazla komşusu vardır, bu yüzden bunların hepsi aynı $A_j$ kümesinde değildir. Madde 3 gereğince, $b$'nin komşularını içeren kümelerin hiçbir ikisi ardışık değildir. Beş indisten üçü arasında her zaman ikisi ardışıktır, bu yüzden böyle tam iki küme vardır: $A_{i-1}$ ve $A_{i+1}$. $f(b) = i$ olsun ve $a \in A_i$ için $f(a) = i$ olsun. O zaman $b$ ile $B$'nin dışındaki bir köşe arasındaki bir ayrıt ardışık sayılara gider; madde 2 gereğince $B$'nin dışındaki bir ayrıt için de böyledir.

   $bb'$, her iki ucu $B$'de olan bir ayrıt olsun ve $f(b)$ ile $f(b')$'nün ardışık olmadığını varsayalım. O zaman bunlar eşittir ya da aralarındaki fark 2'dir ve her iki durumda da hem $b$'nin hem $b'$'nün komşularını içeren bir $A_j$ kümesi vardır. Döngüyü $f(b) = 1$ ve $j = 2$ olacak şekilde numaralandırırız. Demek ki $b$'nin $b_2 \in A_2$ ve $b_5 \in A_5$ komşuları, $b'$'nün de bir $b'_2 \in A_2$ komşusu vardır. $b, b', b'_2, v_1, b_5, b_2, v_3, v_4$ listesini ele alalım. İlk beş eleman $b\,b'\,b'_2\,v_1\,b_5\,b$ kapalı yürüyüşünü oluşturur ve $x$ bunlardan en çok ikisine komşudur, çünkü ardışık hiçbir iki elemanın ikisi birden $x$'e komşu değildir. Son üçü $b_2\,v_3\,v_4$ yolunu oluşturur, bu yüzden $x$ bunlardan en çok ikisine komşudur; ikisine de ancak bunlar $b_2$ ve $v_4$ ise komşudur. Bu durumda $x$; $b$, $v_1$ ve $b_5$ köşelerinin hiçbirine komşu değildir, çünkü $b_2$, $b$ ve $v_1$'e komşudur, $v_4$ de $b_5$'e komşudur. $b'$ ve $b'_2$ elemanları komşudur, bu yüzden $x$ bunlardan en çok birine komşudur. Demek ki $x$ her durumda en çok 3 elemana komşudur. Bu, madde 3'teki çelişkinin aynısıdır.
5. Bütün dereceler $3 = \frac{3 \cdot 8}{8}$'dir. $f$, 5-döngüye bir homomorfizma olsun. $i, i + 1, \dots, i + 4$ köşeleri bir 5-döngü oluşturur. Bunun görüntüsü, 5 modülüne göre $+1$ ya da $-1$ olan 5 adımlık bir kapalı yürüyüştür. Adımların toplamı tektir, $-5$ ile $5$ arasındadır ve 5'e bölünür, bu yüzden bütün adımlar eşittir. Demek ki $f(j + 1) - f(j)$, $j = i, \dots, i + 3$ için aynıdır. Bu her $i$ için geçerlidir, bu yüzden 8 modülüne göre bütün $j$'ler için aynı $\pm 1$ sayısıdır. O zaman dış döngü boyunca 8 adımın toplamı $\pm 8$'dir ve bu, 5'e bölünmez; bu bir çelişkidir.
:::

::: solution exr:tstb-book
1. Her üçgenin 3 ayrıtı vardır, bu yüzden $\sum_e t_e$ içinde 3 kez sayılır. $\sum_{e = uv} t_e(d(u) + d(v))$ toplamı, bir üçgen ile onun bir ayrıtından oluşan bütün ikililer üzerinden alınır. Bir üçgende her köşe iki ayrıtın üzerindedir, bu yüzden her üçgenin katkısı $2(d(x) + d(y) + d(z))$'dir. $d(x) + d(y) + d(z)$'nin bütün üçgenler üzerinden toplamı $\sum_v t(v) d(v) = S$'dir.
2. Bir $w$ köşesi $x, y, z$ köşelerinin $j$ tanesine komşu olsun. Sol tarafa katkısı $j$'dir. Sağ tarafa katkısı $1 + \binom{j}{2}$'dir ve bu, $j = 0, 1, 2, 3$ için $1, 1, 2, 4$'tür. Demek ki sağ taraf daha küçük değildir. Bütün üçgenler üzerinden toplam $S \le nT + \sum_e t_e^2$ verir, çünkü $t_e$, $t_e$ üçgende ortaya çıkar.
3. Birinci çarpan, $b$'nin seçimi gereğince negatif değildir. $e = uv$ için her iki uca da komşu olan köşelerin sayısı tam $t_e$'dir, bu yüzden $d(u) + d(v) - t_e$ köşe en az bir uca komşudur. Bu sayı en çok $n$'dir, bu yüzden ikinci çarpan negatif değildir.
4. $\sum_{e = uv} (d(u) + d(v))$ toplamı $\sum_v d(v)^2$'dir. Madde 1 ile, madde 3'teki toplam şudur:
$$ b \left( nm + 3T - \sum_v d(v)^2 \right) - 3nT - \sum_e t_e^2 + 2S . $$
Madde 2 gereğince bu, en çok $b \left( nm - \sum_v d(v)^2 \right) + 3bT - nT + \sum_e t_e^2$'dir. $t_e \le b$ olduğu için $\sum_e t_e^2 \le 3bT$. Sonuç $b \left( nm - \sum_v d(v)^2 \right) + (6b - n) T$'dir ve bu, en az madde 3'teki toplam kadardır; o toplam da negatif değildir.
5. Cauchy ve Schwarz eşitsizliği gereğince $\sum_v d(v)^2 \ge \frac{4m^2}{n} > nm$, çünkü $4m > n^2$. Çizgenin bir üçgeni vardır, bu yüzden $b \ge 1$ olur ve madde 4'teki birinci terim negatiftir. Demek ki $(6b - n) T > 0$ ve $b > \frac{n}{6}$.
:::
