---
title: Çözümler
source: content/G17-geometric-group-theory/11-cube-complexes/solutions.md
source_hash: "1e878fdb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:spcc-opening
1. Hayır. $x, y$ üzerindeki $F_2$ serbest grubunda $b \mapsto x$, $d \mapsto y$ ve $a, c \mapsto 1$ gönderin. Üç bağıntı $1$'e gider, kelime ise $[x, y] \neq 1$ elemanına gider.
2. $a, b$ harfleri $\mathbb{Z}^2$'yi üretir. Bu harfler değişmelidir, bu yüzden alt grubun her elemanı $a^ib^j$ biçimindedir. $a \mapsto (1, 0)$, $b \mapsto (0, 1)$, $c, d \mapsto 0$ dönüşümü $A \to \mathbb{Z}^2$ homomorfizmasına genişler ve $a^ib^j$ elemanını $(i, j)$'ye gönderir. $a, d$ harfleri rankı $2$ olan bir serbest grup üretir; bunu @ex:spcc-two-words içindeki $F_2$'ye giden dönüşüm gösterir.
:::

::: answer chk:spcc-cubes
1. Bir köşenin linkinin iki köşesi ve bunlar arasında iki ayrıtı vardır. Bu link bir simpleksel kompleks değildir. Uzay bir küredir ve pozitif olmayan eğrilikli değildir.
2. Link bir sekizyüzlüdür. Her yönlendirilmiş ayrıt için bir tane olmak üzere $6$ köşesi vardır. Bunların ikisi, karşılıklı değilse birbirine bağlıdır; bu da $12$ ayrıt verir. Her küp için bir tane olmak üzere $8$ üçgen vardır.
:::

::: answer chk:spcc-hyperplanes
1. Bunlar, $k \in \mathbb{Z}$ olmak üzere $x = k + \frac12$ ve $y = k + \frac12$ doğrularıdır. Birinci türden üç doğru ve ikinci türden iki doğru $(0, 0)$ noktasını $(3, -2)$ noktasından ayırır. En kısa bir ayrıt yolunun $5$ ayrıtı vardır.
2. Karenin birinci ve üçüncü kenarı karşılıklıdır ve sınır boyunca yönleri birbirine terstir. Bu yüzden $a$, $\bar a$'ya paraleldir ve $a$'ya dual hiperdüzlemin yalnızca bir tarafı vardır. Bu hiperdüzlem şeridin orta çemberidir. İkinci ve dördüncü kenar, $b$ ve $c$'ye dual olan iki taraflı bir hiperdüzlem verir; bu bir doğru parçasıdır.
:::

::: answer chk:spcc-raag
1. Birinci ve üçüncü kelime indirgenmiştir. $a\,c\,a^{-1}$ kelimesinde $a$ ve $c$ harfleri birbirine bağlı değildir. $a\,d\,b\,a^{-1}$ kelimesinde $a$ ile $a^{-1}$ arasındaki $d$ harfi $a$'ya bağlı değildir. İkinci kelimede $b$, $a$ ve $c$'ye bağlıdır, bu yüzden kelime $a\,c$'ye eşittir.
2. Kliklerin köşe sayısının $0$, $1$, $2$, $3$ olduğu durumların sayısı sırasıyla $1$, $4$, $4$, $1$'dir. Buna göre $\chi(S_\Gamma) = 1 - 4 + 4 - 1 = 0$. En büyük $m$ değeri $3$'tür.
:::

::: answer chk:spcc-special
1. Evet. Bu, birbirine bağlı iki köşenin Salvetti kompleksidir ve $\Gamma$ bu çizgedir. Simitte $a$ ve $b$'nin hiperdüzlemleri kesişir.
2. Hiçbiri. Hiç kare yoktur, bu yüzden her yönlendirilmiş ayrıt yalnızca kendisine paraleldir. Her ayrıt kendi hiperdüzlemidir ve hiçbir hiperdüzlem çifti kesişmez. Bu yüzden $A_\Gamma$, her ayrıt için bir üreteci olan bir serbest gruptur.
:::

::: answer chk:spcc-completion
1. $\tau_a = (0\ 1)(4\ 5)$, $\tau_b = (0\ 5)(1\ 4)(2\ 3)$ ve $\tau_c = (1\ 2)(3\ 4)$. $\tau_a\tau_b = \tau_b\tau_a = (0\ 4)(1\ 5)(2\ 3)$ olur. $\tau_a$ ve $\tau_c$ permütasyonları değişmeli değildir: $\tau_c\tau_a(0) = 2$ ve $\tau_a\tau_c(0) = 1$. $a$ ve $c$ harfleri birbirine bağlı değildir.
2. İki köşesi ve iki ayrıtı olan bir çember. Bu, $S_\Gamma$ çemberinin iki yapraklı örtüsüdür.
:::

::: answer chk:spcc-agol
1. İlk ikisi. Kahn ve Markovic $\mathbb{H}^3$'ün geometrisini kullanır; ikinci adım ise bir yüzeyin $\mathbb{H}^3$'ü iki parçaya ayırdığını kullanır. Üçüncü ve dördüncü adım, adını andıkları türden bütün hiperbolik gruplar için geçerlidir.
2. @thm:spcc-agol gereğince sonlu indeksli bir $F$ alt grubu, kompakt bir özel küp kompleksinin grubudur. @cor:spcc-separable gereğince $F$ rezidüel sonludur. $F$ içinde sonlu indeksli olan alt gruplar $G$ içinde de sonlu indekslidir ve kesişimleri $1$'dir.
:::

::: answer chk:spcc-computing
1. Kelimeler önce $c$, sonra $ca$, $cab$, $cb$, $b$ ve boş kelimedir. $a^{-1}$ harfi $b$'nin üzerinden geriye gider ve $a$'yı bulur. $c^{-1}$ harfi $b$'nin üzerinden geriye gider ve $c$'yi bulur.
2. $v$'nin hiçbir oku bu köşede bitmez, bu yüzden program oradan başlayarak okları izler. Hiç ok yoktur, bu yüzden son köşe ilk köşedir ve yeni ok bir ilmektir.
:::

## Alıştırmalar

::: solution exr:spcc-triangle
Üçgen için $A_\Gamma = \mathbb{Z}^3$ olur ve $S_\Gamma$, bir $3$-küpten yapılan $(\mathbb{R}/\mathbb{Z})^3$ simididir. Buna göre $\chi(S_\Gamma) = 1 - 3 + 3 - 1 = 0$. Ayrıtsız üç köşe için $A_\Gamma = F_3$ olur ve $S_\Gamma$, bir ortak noktası olan üç çemberden oluşur. Buna göre $\chi(S_\Gamma) = 1 - 3 = -2$.
:::

::: solution exr:spcc-euler
$5$ köşe ve $5$ ayrıt vardır, üçgen yoktur. Buna göre $\chi(S_\Gamma) = 1 - 5 + 5 = 1$. En büyük kliğin iki köşesi vardır, bu yüzden @prop:spcc-salvetti gereğince en büyük $m$ değeri $2$'dir.
:::

::: solution exr:spcc-reduce
$b$ harfi $a$ ve $c$'ye bağlıdır, bu yüzden birinci kelime $a\,c\,a^{-1}c^{-1}$ olur. Bu kelime indirgenmiştir.

İkinci kelimede $a$ ve $a^{-1}$ harflerinin arasında $a$'ya bağlı olmayan $d$ harfi vardır. $c$ ve $c^{-1}$ harflerinin arasında $a$ harfi vardır. Bu yüzden kelime indirgenmiştir.

Üçüncü kelimede $c\,b\,c^{-1} = b$ ve $a\,b\,a^{-1} = b$ olur. Bu yüzden kelime $d\,b\,d^{-1}$ olur ve bu indirgenmiştir.

Üçüncü kelime $b$'ye eşleniktir. $\mathbb{Z}^4$ değişmelileştirmesinde birinci kelime $0$, ikincisi $b + d$ olur. Bir harfin görüntüsü $\pm a$, $\pm b$, $\pm c$ veya $\pm d$'dir. Bu yüzden ilk ikisi bir harfe eşlenik değildir.
:::

::: solution exr:spcc-corner
Köşede üç ayrıt buluşur, bu yüzden her linkin üç köşesi vardır. Dolu küpte link, içiyle birlikte bir üçgendir. Bu bir bayrak kompleksidir. Yüzeyde her ayrıt çifti bir kareyi sınırlar, bu yüzden link, içi olmayan bir üçgendir. Üç ayrıt ikişer ikişer bağlıdır ama bir $2$-simpleksin köşeleri değildir. Bu yüzden bu link bir bayrak kompleksi değildir. Köşedeki üç yüzün birleşiminin orada linki aynıdır.
:::

::: solution exr:spcc-abelian
Herhangi iki köşe birbirine bağlıysa üreteçler değişmelidir, bu yüzden $A_\Gamma$ değişmelidir. $u \neq v$ birbirine bağlı olmayan köşeler olsun. $u\,v\,u^{-1}v^{-1}$ kelimesi indirgenmiştir, çünkü hiçbir yer değiştirme mümkün değildir. Bu yüzden @thm:spcc-normal-form gereğince kelime $1$ değildir ve $A_\Gamma$ değişmeli değildir.
:::

::: solution exr:spcc-abelianization
$A_\Gamma$'dan değişmeli bir $B$ grubuna giden bir homomorfizma, herhangi bir $V \to B$ dönüşümüyle verilir, çünkü $[u, v]$ bağıntıları $B$'de sağlanır (@thm:pres-dyck). Aynısı, standart taban üzerinde verilen $\mathbb{Z}^{|V|} \to B$ homomorfizmaları için de doğrudur. Bu tabana giden $V \to \mathbb{Z}^{|V|}$ dönüşümünü alın. Bu dönüşüm $A_\Gamma$'dan örten bir $\pi$ homomorfizması verir ve bunun $N$ çekirdeği komütatör alt grubunu içerir. Tersine, tabandan değişmelileştirmenin üreteçlerine giden dönüşüm bir ters verir. Bu yüzden değişmelileştirme $\mathbb{Z}^{|V|}$'dir.

$|V|$ sayısı bu grubun rankıdır, bu yüzden yalnızca $A_\Gamma$ grubuna bağlıdır. $A_\Gamma \neq 1$ ise bir $v$ köşesi vardır. $v$'yi $1$'e, diğerlerini $0$'a gönderin.
:::

::: solution exr:spcc-centre
Diğer bütün köşelere bağlı olan bir köşe, bütün üreteçlerle değişmelidir. Bu yüzden bu köşeler merkezin bir alt grubunu üretir.

$g \neq 1$ merkezde olsun ve uzunluğu $n$ olan indirgenmiş bir $w$ kelimesiyle verilsin; $x$, $w$'nin köşesi $v$ olan bir harfi olsun ve $u \neq v$, $v$'ye bağlı olmayan bir köşe olsun. Bir çelişki arıyoruz. Köşesi $u$ olan bütün harfler yer değiştirmelerde sıralarını korur, bu yüzden $w$ hem $u$ ile hem de $u^{-1}$ ile başlayamaz. $w$, $u^{-1}$ ile başlamıyorsa $y = u$, aksi hâlde $y = u^{-1}$ olsun. O zaman $y^nw$ indirgenmiştir. Değilse @lem:spcc-cancel içindeki iki harfi alın. $w$ ve $y^n$ indirgenmiş olduğundan birinci harf $y^n$'dedir, ikincisi ise $w$'deki bir $y^{-1}$'dir. $y$ kendisine bağlı olmadığından birinci harf $y^n$'nin son harfidir. Bu yüzden $y^{-1}$, $w$'nin başına taşınabilir ve $w$, $y^{-1}$ ile başlar. Bu durum dışlanmıştı.

$g$ merkezde olduğundan $w\,y^n$, aynı elemanın aynı $2n$ uzunluğundaki bir kelimesidir. Bu yüzden indirgenmiştir ve @thm:spcc-normal-form gereğince $y^nw \sim w\,y^n$ olur. Hiçbir yer değiştirme, köşeleri $u$ ve $v$ olan harfleri birbiriyle değiştirmez. Bu yüzden köşesi $v$ olan ilk harfin önündeki, köşesi $u$ olan harflerin sayısı iki kelimede de aynıdır. $y^nw$ kelimesinde bu sayı en az $n$'dir. $w\,y^n$ kelimesinde ise en çok $n - 1$'dir, çünkü bu harfler $w$'dedir. Bu bir çelişkidir. Bu yüzden $w$'nin her harfi, diğer bütün köşelere bağlı olan bir köşeye aittir.
:::

::: solution exr:spcc-tree
Bir ağaçta kare yoktur. Bu yüzden her ayrıt yalnızca kendisine paraleldir ve hiperdüzlemi bu ayrıtın orta küplerinden oluşur. $[0, 1]$ aralığının orta küpü $\frac12$ noktasıdır.

$X$'in her hiperdüzlemi bir nokta olsun. $X$'in $n \geq 2$ boyutlu bir küpü olsaydı bir karesi olurdu. Bir karenin orta küpü bir doğru parçasıdır ve belki iki uç dışında, noktaları $X$'te birbirinden farklıdır. Bu yüzden bir hiperdüzlem birden fazla nokta içerirdi. Dolayısıyla $X$'in boyutu en çok $1$'dir ve $X$ bir çizgedir. Ağaç yapısı olmayan bağlantılı bir çizge, temel grupta aşikâr olmayan bir döngü içerir. Bu yüzden basit bağlantılı $X$ çizgesi bir ağaçtır.
:::

::: solution exr:spcc-powers
$X$, $m$ ayrıtlı bir çember ile $n$ ayrıtlı bir çemberden oluşan ve bunların bir ortak $x$ köşesi olan çizge olsun. Birinci çemberin ayrıtlarına bir yön boyunca $u$ harfini, ikinci çemberin ayrıtlarına $v$ harfini verin. Her köşede yönlendirilmiş ayrıtların harfleri farklıdır: $x$'te bunlar $u, u^{-1}, v, v^{-1}$'dir, diğer köşelerde ise yalnızca bunların ikisidir. Harfler yalnızca $u^{\pm1}$ ve $v^{\pm1}$'dir ve bunlar birbirine bağlı değildir. Bu yüzden bir yerel izometrinin ikinci özelliği boştur ve $X \to S_\Gamma$ bir yerel izometridir.

$\pi_1(X, x)$ grubu rankı $2$ olan bir serbest gruptur ve üreteçleri $u^m$ ve $v^n$'ye gider. @cor:spcc-embedding gereğince dönüşüm birebirdir. Bu yüzden $u^m$ ve $v^n$, rankı $2$ olan bir $H$ serbest grubu üretir. @cor:spcc-separable gereğince bu grup ayrılabilirdir.

$m = n = 1$ ise $H = \langle u, v \rangle$ olur. $m \geq 2$ olsun. $k \neq 0$ olmak üzere $u\,v^k\,u^{-1}$ kelimesinin ilk harfinden sonra $x$'ten başlayan yol, birinci çemberin $x$ olmayan bir köşesindedir ve orada hiçbir ayrıtın harfi $v^{\pm1}$ değildir. Bu yüzden indirgenmiş $u\,v^k\,u^{-1}$ kelimesi kapalı bir yolun kelimesi değildir ve $H$'de değildir. Dolayısıyla $Huv^k$, $k \in \mathbb{Z}$, yan kümeleri birbirinden farklıdır ve $H$'nin $\langle u, v \rangle$ içindeki indeksi sonsuzdur. $n \geq 2$ için $u$ ile $v$'nin yerlerini değiştirin. Bu yüzden indeks yalnızca $m = n = 1$ için sonludur.
:::

::: solution exr:spcc-free-product
*Bağlantılı olmayan bir çizge.* $\Gamma$, boş olmayan $\Gamma_1, \Gamma_2$ çizgelerinin, aralarında ayrıt olmadan birleşimi olsun. $A_\Gamma$'nın sunumu iki sunumun birleşimidir. Bu yüzden $A_\Gamma = A_{\Gamma_1} * A_{\Gamma_2}$ olur ve her iki çarpan da aşikâr değildir.

*Bağlantılı bir çizge.* $\Gamma$ boşsa veya bir köşesi varsa $A_\Gamma$, $1$ veya $\mathbb{Z}$'dir. Değişmelidir, bu yüzden aşikâr olmayan iki grubun serbest çarpımı değildir. $\Gamma$ en az iki köşesi olan bağlantılı bir çizge olsun. $A_\Gamma$'nın tek bir ucu olduğunu gösteriyoruz. Bunu şimdilik kabul edelim ve $G_1, G_2$ aşikâr olmayan çarpanlar olmak üzere $A_\Gamma = G_1 * G_2$ olsun. Her çarpan $A_\Gamma$'nın bir bölüm grubudur, bu yüzden sonlu üreteçlidir. Burulması yoktur, bu yüzden mertebesi $2$ değildir. @exr:gend-free-product gereğince $A_\Gamma$ grubunun sonsuz sayıda ucu vardır; bu bir çelişkidir.

*Tek bir uç.* $C$, $A_\Gamma$'nın $V$ üreteçleri için Cayley çizgesi olsun ve $K$ sonlu bir köşe kümesi olsun. $g \in A_\Gamma$ ve $\Gamma$'nın bir $uv$ ayrıtı için $P = g\langle u, v \rangle$ olsun. @cor:spcc-subgroups gereğince $P$'nin köşeleri ve bunların arasındaki $u, v$ harfli ayrıtlar bir $\mathbb{Z}^2$ ızgarası oluşturur. $P$'nin sonlu sayıda köşesi dışında bütün köşeleri $P \setminus K$'nin bağlantılı bir parçasında bulunur, çünkü büyük bir karenin dışında ızgara bağlantılıdır. Bu yüzden $C \setminus K$'nin, $P$'nin sonlu sayıda köşesi dışında bütün köşelerini içeren tek bir $E(P)$ bileşeni vardır.

$uv$ ve $vz$, $\Gamma$'nın ayrıtları olsun. $g\langle u, v \rangle$ ve $g\langle v, z \rangle$ kümelerinin ortak olarak sonsuz $g\langle v \rangle$ kümesi vardır. Bu yüzden bileşenleri aynıdır. $\Gamma$ çizgesi bağlantılıdır, bu yüzden $g$ sabit tutulduğunda bütün ayrıtlar aynı $E(g)$ bileşenini verir. Her $u$ köşesi bir $uv$ ayrıtında bulunur ve $g\langle u, v \rangle = gu\langle u, v \rangle$ olur. Bu yüzden $E(g) = E(gu)$ olur ve dolayısıyla $E(g) = E$ bütün $g$'ler için aynıdır.

$D$, $C \setminus K$'nin sonsuz bir bileşeni olsun ve bir $uv$ ayrıtını sabit tutalım. Bir $g \in D$ için $g\langle u, v \rangle \cap K = \emptyset$ ise $g\langle u, v \rangle$ ızgarasının bütünü bir bileşende bulunur, bu yüzden $g \in E$ ve $D = E$ olur. Aksi hâlde her $g \in D$, $k \in K$ olmak üzere sonlu sayıdaki $k\langle u, v \rangle$ kümelerinden birinde bulunur. Bunlardan biri $D$'nin sonsuz sayıda köşesini içerir ve sonlu sayıda köşesi dışında bütün köşeleri $E$'de bulunur. Bu yüzden yine $D = E$ olur. Dolayısıyla her $K$ için $C \setminus K$'nin tek bir sonsuz bileşeni vardır ve $A_\Gamma$'nın tek bir ucu vardır.
:::

::: solution exr:spcc-retract
$g \notin H$ olsun. $\rho(g) \in H$ olduğundan $\rho(g) \neq g$ olur. Bu yüzden $g^{-1}\rho(g) \neq 1$ olur ve $G$'den sonlu bir $Q$ grubuna giden, $q(g) \neq q(\rho(g))$ olan bir $q$ homomorfizması vardır. Şu dönüşümü alalım:
$$ \varphi \colon G \to Q \times Q , \qquad \varphi(x) = (q(x), q(\rho(x))) . $$
$h \in H$ için iki bileşen eşittir. $g$ için ise farklıdır, bu yüzden $\varphi(g) \notin \varphi(H)$ olur. $\varphi(H)$'nin ters görüntüsü, $H$'yi içeren ve $g$'yi içermeyen sonlu indeksli bir alt gruptur.

Dolu bir $\Delta$ alt çizgesi için, $\Delta$'nın $v$ köşelerinde $\rho(v) = v$, diğerlerinde $\rho(v) = 1$ olsun. $\Delta$ dolu olduğundan her $[u, v]$ bağıntısı $1$'e veya $A_\Delta$'nın bir bağıntısına gider. Bu yüzden $\rho$, $A_\Delta$'yı sabit bırakan bir $A_\Gamma \to A_\Delta \leq A_\Gamma$ homomorfizmasına genişler. @cor:spcc-separable gereğince $A_\Gamma$ grubu rezidüel sonludur. Bu yüzden $A_\Delta$ ayrılabilirdir.
:::

::: solution exr:spcc-coxeter
*Daha büyük grup.* $v \in V$ için $\alpha_v$, $\alpha_v(v) = v^{-1}$ ve $u \neq v$ için $\alpha_v(u) = u$ olan $V \to A_\Gamma$ dönüşümü olsun. $v$ ve $u$ değişmeliyse $v^{-1}$ ve $u$ da değişmelidir. Bu yüzden $\alpha_v$ bir $A_\Gamma \to A_\Gamma$ homomorfizmasına genişler. Üreteçler üzerinde kontrol edilebileceği gibi $\alpha_v^2 = \operatorname{id}$ ve $\alpha_u\alpha_v = \alpha_v\alpha_u$ olur. Bu yüzden üreteçleri $\varepsilon_v$ olan $E = (\mathbb{Z}/2)^V$ grubu $A_\Gamma$ üzerinde etki eder ve $\varepsilon_vg\varepsilon_v^{-1} = \alpha_v(g)$ olmak üzere $G = A_\Gamma \rtimes E$ yarı direkt çarpımını elde ederiz. $A_\Gamma$ alt grubunun $G$ içindeki indeksi $2^{|V|}$'dir. $G$'nin dik açılı bir Coxeter grubu olduğunu gösteriyoruz.

*Coxeter grubu.* $W$'nin üreteçleri $v \in V$ için $r_v, s_v$ olsun; $r_v^2 = s_v^2 = 1$ olsun ve değişmeli çiftler şunlar olsun:

- bütün $u \neq v$ için $r_u$ ve $r_v$;
- bütün $u \neq v$ için $r_u$ ve $s_v$;
- $u$ ve $v$ birbirine bağlıysa $s_u$ ve $s_v$.

*Bir $f \colon W \to G$ dönüşümü.* $f(r_v) = \varepsilon_v$ ve $f(s_v) = \varepsilon_vv$ olsun. Bağıntıları kontrol ediyoruz. Önce $(\varepsilon_vv)^2 = \varepsilon_vv\varepsilon_v \cdot v = v^{-1}v = 1$ olur. $u \neq v$ için $\varepsilon_u$ elemanı $\varepsilon_v$ ile ve $v$ ile değişmelidir, bu yüzden $\varepsilon_vv$ ile de değişmelidir. $u$ ve $v$ birbirine bağlıysa $\varepsilon_uu\,\varepsilon_vv = \varepsilon_u\varepsilon_v\,uv = \varepsilon_v\varepsilon_u\,vu = \varepsilon_vv\,\varepsilon_uu$ olur.

*Bir $h \colon G \to W$ dönüşümü.* $h(\varepsilon_v) = r_v$ ve $h(v) = r_vs_v$ olsun. $r_v$'lerin mertebesi $2$'dir ve bunlar değişmelidir. $u$ ve $v$ birbirine bağlıysa $r_u, s_u$ elemanlarının her biri $r_v, s_v$ elemanlarının her biriyle değişmelidir, bu yüzden $r_us_u$ ve $r_vs_v$ değişmelidir. Etki de korunur: $r_v(r_vs_v)r_v = s_vr_v = (r_vs_v)^{-1}$ olur ve $u \neq v$ için $r_u$, $r_vs_v$ ile değişmelidir. Bu yüzden $h$ bir homomorfizmadır.

*Birbirlerinin tersidirler.* $f(h(\varepsilon_v)) = \varepsilon_v$ ve $f(h(v)) = \varepsilon_v\varepsilon_vv = v$ olur. Ayrıca $h(f(r_v)) = r_v$ ve $h(f(s_v)) = r_vr_vs_v = s_v$ olur. Bu yüzden $G \cong W$ olur ve $A_\Gamma$, $W$'nin $r_vs_v$ elemanlarıyla üretilen alt grubudur. İndeksi $2^{|V|}$'dir.

Davis ve Januszkiewicz aynı $W$ grubunu ve aynı $r_vs_v$ elemanlarını kullanır. İddiayı her iki grubun küp kompleksleriyle ispatlarlar.
:::

::: solution exr:spcc-least-index
İndeksi $n$ olan bir alt grup, $n$ nokta üzerindeki bir etkide bir noktanın sabitleyenidir. Bu yüzden program $n = 2, 3, 4$ noktanın bütün $\tau_a, \tau_b$ permütasyon çiftlerini dolaşır ve $\tau_a^2(0) = 0$ ve $\tau_b(0) = 0$ olan, $w$'nin de $0$'ı hareket ettirdiği bir çift arar. Bu, `examples/G17/cubes/complete.go` içindeki `LeastIndex` fonksiyonudur ve sonuçları `TestLeastIndex` sayar.

$1$ ile $5$ arasında harfi olan $4 + 12 + 36 + 108 + 324 = 484$ indirgenmiş kelime vardır ve bunların $78$ tanesi $H$'dedir.

| En küçük indeks | Kelime sayısı | Örnekler |
|---|---|---|
| $2$ | $238$ | $a$, $ab$, $a^3$ |
| $3$ | $128$ | $aba^{-1}$, $abab$ |
| $4$ | $40$ | $ab^2a$, $ab^2a^{-1}$ |

İndeks, ancak ve ancak kelimedeki $a^{\pm1}$ harflerinin sayısı tek ise $2$'dir. Çünkü indeksi $2$ olan bir alt grup normaldir, bu yüzden $\mathbb{Z}/2$'ye giden ve $b \mapsto 0$ olan bir dönüşümün çekirdeğidir; o zaman da $a \mapsto 1$ olur. $ab^2a^{-1}$ için, $0, 1, 2$ gibi üç nokta ve $\tau_b(0) = 0$ ile $\tau_b$'nin karesi özdeşliktir. Bu yüzden $w$, $0$'ı sabit bırakır ve dört noktaya ihtiyacımız vardır.
:::

::: solution exr:spcc-lean-extend
$f$ dönüşümü, parçadan görüntüsüne birebir örten bir dönüşüm verir. İkisinin eleman sayısı aynıdır, bu yüzden tümleyenlerinin eleman sayısı da aynıdır ve `Equiv.extendSubtype` tümleyenler arasında birebir örten bir dönüşüm seçer.

```lean
import Mathlib

example {α : Type*} [Finite α] (p : α → Prop) (f : {x // p x} → α)
    (hf : Function.Injective f) : ∃ σ : Equiv.Perm α, ∀ x : {x // p x}, σ x = f x := by
  classical
  have := Fintype.ofFinite α
  let e : {x // p x} ≃ {y // y ∈ Set.range f} := Equiv.ofInjective f hf
  exact ⟨e.extendSubtype, fun x => e.extendSubtype_apply_of_mem x x.2⟩
```
:::
