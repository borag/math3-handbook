---
title: Çözümler
source: content/D12-algorithms/06-graph-algorithms/solutions.md
source_hash: "e79ffa80"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gra-digraphs
1. Her köşenin giriş derecesi 1'dir. $1, 2, 3, 4$ köşelerinin çıkış dereceleri 1, 1, 2, 0'dır. 4'ten hiçbir yay çıkmaz, bu yüzden 4 yalnızca kendisine ulaşır.
2. $G^R$ çizgesinin listeleri $1: 3$, $2: 1$, $3: 2$ ve $4: 3$'tür.
3. $G^R$ üzerinde 4'ten yapılan tek bir arama $4, 3, 2, 1$ köşelerini bulur. Yani dört köşenin hepsi 4'e ulaşır.
:::

::: answer chk:gra-dfs
1. Aralıklar $1: [1, 8]$, $2: [2, 5]$, $4: [3, 4]$ ve $3: [6, 7]$'dir.
2. $12$, $24$ ve $13$ yayları ağaç yaylarıdır, $41$ bir geri yaydır, $34$ ise bir çapraz yaydır.
3. Hayır. $\mathrm{visit}(u)$ yayı okuduğunda $v$ beyaz değildir, çünkü aksi hâlde yay bir ağaç yayı olur. $d(u) < d(v)$ ise $v$, $u$'nun aralığı içinde keşfedilmiştir, bu yüzden @lem:gra-parenthesis gereğince $v$, $u$'nun bir torunudur. Bir çapraz yayda her zaman $d(v) < d(u)$ olur.
:::

::: answer chk:gra-topological
1. $a, b, c, d$ ve $a, c, b, d$. Yalnızca bu ikisi vardır, çünkü $a$ ilk, $d$ son sıradadır ve $b$ ile $c$ yer değiştirebilir.
2. Hiçbir köşenin giriş derecesi 0 değildir, bu yüzden kuyruk boş başlar ve hiçbir şey çıktı olarak verilmez. Algoritma bir döngü bildirir; burada bu döngü $a, b, c, a$'dır.
3. Üç tane: $a, b, c, f$ ve $a, d, c, f$ ve $a, d, e, f$.
:::

::: answer chk:gra-strong
1. Bileşenler $\{1, 2, 3\}$ ve $\{4, 5\}$'tir. Bileşen çizgesinin $\{1, 2, 3\}$'ten $\{4, 5\}$'e giden tek bir yayı vardır.
2. Bir tane. Artık 5, 1'e ulaşır ve 1, 5'e ulaşır, bu yüzden beş köşenin hepsi birbirine ulaşır.
3. Yaylar $(\lnot x_1, x_2)$, $(\lnot x_2, x_1)$, $(x_1, x_2)$ ve $(\lnot x_2, \lnot x_1)$'dir. $\lnot x_2, x_1, x_2$ yolu, $x_2$ yanlışsa $x_2$'nin doğru olmak zorunda kaldığını gösterir. Yani $x_2$ doğru olmalıdır ve bu durumda $x_1$'in her iki değeri de işe yarar.
:::

::: answer chk:gra-bellman-ford
1. Geçiş 1, $D(a) = 2$ ve $D(b) = 3$ yapar, sonra $D(a)$'yı $b$ üzerinden $1$'e düşürür. Geçiş 2 hiçbir şeyi değiştirmez, bu yüzden algoritma geçiş 2'de $D(a) = 1$, $D(b) = 3$ ile döner.
2. Burada $n = 2$'dir. Geçiş 1, $D(b) = 1$ ve $D(a) = -1$ verir, geçiş 2 ise $D(b) = 0$ ve $D(a) = -2$ verir. Geçiş $n = 2$ bir kestirimi değiştirdi, bu yüzden algoritma geçiş 2'den sonra bir negatif döngü bildirir.
3. @prop:gra-relaxation gereğince sonlu bir $D(v)$, $s$'den $v$'ye giden bir yürüyüşün ağırlığıdır. Bu yüzden $s$'nin ulaşamadığı bir köşenin kestirimi $\infty$ olarak kalır ve satır 3 onun yaylarını hiç gevşetmez.
:::

::: answer chk:gra-all-pairs
1. Ağırlığı $2 + 0 = 2$ olan $2, 4, 1$ yolu.
2. $h(a) = 0$, $h(b) = -1$ ve $h(c) = \min(0, -3, 4) = -3$. Sonra $w_h(a, b) = -1 + 0 + 1 = 0$, $w_h(b, c) = -2 - 1 + 3 = 0$ ve $w_h(a, c) = 4 + 0 + 3 = 7$.
3. İkili yığınla $n$ çalıştırma $O(n m \log n)$ adım sürer. $m$, $n^2 / \log n$'den çok küçükse bu, $n^3$'ten azdır. Fibonacci yığınıyla $O(nm + n^2 \log n)$ sınırı, $m$'nin $n^2$'den çok küçük olduğu her durumda daha azdır.
:::

::: answer chk:gra-difference-constraints
1. Çizgede ağırlığı 1 olan $(v_1, v_2)$ yayı, ağırlığı 1 olan $(v_2, v_3)$ yayı, ağırlığı $-3$ olan $(v_3, v_1)$ yayı ve $v_0$'dan çıkan üç yay vardır. $v_1, v_2, v_3, v_1$ döngüsünün ağırlığı $-1$'dir, bu yüzden sistemin çözümü yoktur.
2. Her bilinmeyene 10 ekleyin: $x = (7, 10, 8, 7)$.
:::

## Alıştırmalar

::: solution exr:gra-classify-hand
Aralıklar $1: [1, 12]$, $3: [2, 9]$, $2: [3, 8]$, $6: [4, 7]$, $5: [5, 6]$ ve $4: [10, 11]$'dir. Ağaç yayları $13, 32, 26, 65, 14$'tür. $21$ yayı bir geri yaydır, $16$ bir ileri yaydır, $42$ ve $45$ ise çapraz yaylardır. $1, 3, 2, 1$ ve $1, 4, 2, 1$ döngüleri $\{1, 2, 3, 4\}$ bileşenini verir. 6 ve 5 köşeleri bu bileşenin hiçbir köşesine ulaşmaz, bu yüzden $\{6\}$ ve $\{5\}$ de birer bileşendir.
:::

::: solution exr:gra-topo-hand
$a$'dan başlayan arama $g, e, c, a$ köşelerini, $b$'den başlayan arama ise $f, d, b$ köşelerini bu sırayla bitirir. Bitiş zamanlarının azalan sırası $b, d, f, a, c, e, g$'dir. @alg:gra-kahn, $a, b$ kuyruğuyla başlar ve $a, b, c, d, e, f, g$ çıktısını verir.
:::

::: solution exr:gra-bellman-ford-hand
Geçiş 1, $D(a) = 4$, $D(b) = 2$, $D(c) = 6$ verir, sonra $b$ üzerinden $D(a) = -1$ olur. Geçiş 2, $D(c)$'yi $a$ üzerinden 1'e düşürür. Geçiş 3 hiçbir şeyi değiştirmez. Yani $\delta(s, a) = -1$, $\delta(s, b) = 2$ ve $\delta(s, c) = 1$'dir ve ağacın yayları $sb$, $ba$ ve $ac$'dir. Döngüler, ağırlığı $w(c, b) - 1$ olan $a, c, b, a$ ve ağırlığı $5 + w(c, b)$ olan $b, c, b$'dir. Dolayısıyla ancak ve ancak $w(c, b) < 1$ ise bir negatif döngü vardır.
:::

::: solution exr:gra-count-orders
1. Dört. $a$ köşesi ilk gelir ve $d$, $b$ ile $c$'den sonra gelir. Sonra $e$ ve $f$ herhangi bir sırayla gelir ve $b$ ile $c$ yer değiştirebilir.
2. Bir sıra, birinci yolun $k + \ell$ yer arasında aldığı $k$ yerle belirlenir. Yani $\binom{k + \ell}{k}$ sıra vardır.
3. Kaynaklar $a$ ve $b$'dir. $a$ ilk gelirse geri kalanı $b, c, d, e, f, g$ köşelerinin sırası belirler ve bunların sayımı 5 verir. $b$ ilk gelirse sayım 9 verir. Yani 14 sıra vardır. $7!$ sıranın hepsini deneyen bir program bunu doğrular.
:::

::: solution exr:gra-acyclic-induction
$G$ döngüsüz olsun. Herhangi bir köşeden başlayın ve yayları izleyin. Hiçbir köşe kuyu değilse yürüyüş hiç durmaz, bu yüzden bir köşe tekrar eder. Bu köşenin iki ziyareti arasındaki kapalı yürüyüş bir döngü içerir, bu yanlıştır. Yani $G$'nin bir $t$ kuyusu vardır. $G - t$ çizgesi döngüsüzdür, bu yüzden $n$ üzerinden tümevarımla bir topolojik sırası vardır. $t$'yi sona koyun. O zaman $t$'ye giren her yay ileri gider ve $t$'den hiçbir yay çıkmaz.

Tersine, bir topolojik sırada her yay daha sonraki bir yere gider. Bir döngü boyunca yerler baştan sona artardı, bu imkânsızdır.
:::

::: solution exr:gra-one-source
Bileşen çizgesi döngüsüzdür, bu yüzden bir kaynağı, yani giriş derecesi 0 olan bir köşesi vardır. Bir kaynak bileşen $C$'ye yalnızca $C$'nin köşeleri ulaşır, çünkü ona hiçbir yay girmez. İki kaynak varsa hiçbir köşe ikisine birden ulaşmaz, dolayısıyla hiçbir köşe hepsine ulaşmaz. Tek bir $C$ kaynağı varsa herhangi bir $D$ bileşenini alın ve bileşen çizgesinin yaylarını $D$'den geriye doğru izleyin. Yürüyüş bir kaynakta biter ve bu kaynak $C$'dir. Yani $C$, $D$'ye ulaşır ve $C$'nin her köşesi bütün köşelere ulaşır.

Bitiş zamanı en büyük olan $u$ köşesi, $f(C)$'si en büyük olan $C$ bileşenindedir. @prop:gra-component-graph gereğince $C$'ye hiçbir yay girmez, bu yüzden $C$ bir kaynaktır. Test bir arama yapar, $u$'yu alır ve $u$'dan ikinci bir arama yapar. Bütün köşelere ulaşan bir köşe ancak ve ancak ikinci arama $n$ köşe bulursa vardır. İki arama da $O(n + m)$ adım sürer.
:::

::: solution exr:gra-fw-negative
Tablo $D(1, 2) = D(2, 3) = 1$ ve $D(3, 1) = -3$ ile başlar. Aşağıdaki satırlar $1, 2, 3$ içindir.

- $k = 1$'den sonra: $(0, 1, \infty)$, $(\infty, 0, 1)$, $(-3, -2, 0)$.
- $k = 2$'den sonra: $(0, 1, 2)$, $(\infty, 0, 1)$, $(-3, -2, -1)$.
- $k = 3$'ten sonra: $(-1, 0, 1)$, $(-2, -1, 0)$, $(-4, -3, -2)$.

Köşegen negatiftir ve algoritma negatif döngüyü bildirir. Elemanlar yürüyüşlerin ağırlıklarıdır ve bir yürüyüş döngünün etrafında dolanabilir. Örneğin $D(3, 1) = -4$, $3, 1, 2, 3, 1$ yürüyüşünden gelir, oysa 3'ten 1'e giden tek yolun ağırlığı $-3$'tür.

Kapalı bir yürüyüşün ağırlığı negatif olsun ve uzunluğu üzerinden tümevarım kullanın. Uçlar dışında hiçbir köşe tekrar etmiyorsa yürüyüş bir döngüdür. Aksi hâlde tekrar eden bir köşe onu iki daha kısa kapalı yürüyüşe böler. Bunların ağırlıkları toplamda negatif bir sayı verir, bu yüzden biri negatiftir.
:::

::: solution exr:gra-longest-path
Her görev için bir köşe, bir başlangıç $s$ ve bir bitiş $t$ alın. Ağırlığı 0 olan $(s, A)$ ve $(s, B)$ yaylarını; ağırlığı ilk görevin süresi olan $AC$, $BC$, $BD$, $CE$, $DE$ yaylarını; ve ağırlığı 2 olan $(E, t)$ yayını ekleyin. Bir görev, $s$'den ona giden bir yolun en büyük ağırlığında başlayabilir ve proje $L(t)$ gün sürer. Bir topolojik sıra $s, A, B, C, D, E, t$'dir ve @alg:gra-dag-paths $L(C) = 3$, $L(D) = 2$, $L(E) = 7$ ve $L(t) = 9$ verir. En uzun yol $s, A, C, E, t$'dir, bu yüzden proje 9 gün sürer ve $A$, $C$ ya da $E$'nin gecikmesi projeyi geciktirir.
:::

::: solution exr:gra-shortest-cycle
$v$'den geçen bir döngü, $v$'den bir $u$'ya giden bir yol ile onu izleyen bir $(u, v)$ yayından oluşur. $v$'den Dijkstra algoritmasını çalıştırın ve $v$'ye giren yaylar üzerinden en küçük $\delta(v, u) + w(u, v)$ değerini alın. Bu $O((n + m) \log n)$ adım sürer. Çizgenin en kısa döngüsü için bunu her $v$ için $O(n (n + m) \log n)$ adımda yapın. Bütün ağırlıklar 1 olduğunda Dijkstra algoritmasının yerine genişlik öncelikli arama gelir ve sınır $O(n (n + m))$ olur.
:::

::: solution exr:gra-white-path
1. Adımlar üzerinden tümevarım kullanın. $\mathrm{visit}(v)$ çağrısı yalnızca o anki $u$ köşesi için $\mathrm{visit}(u)$ içinden başlar ve o zaman $\mathrm{parent}(v) = u$ olur. Yani yeni gri köşe yolu bir ağaç yayı kadar uzatır. Bir çağrı bittiğinde köşesi siyaha döner ve o anki köşe ebeveynine geri döner. Yeni bir kök, ancak hiçbir köşe gri değilken başlar.
2. $w$'nin listesi $u, v$ olsun. $d(u)$ anında $w$ gri, $v$ beyazdır, bu yüzden $u, w, v$ yolunda siyah köşe yoktur. Ama $\mathrm{visit}(u)$ yalnızca $uw$ yayını okur ve biter. $v$ köşesi daha sonra $w$'den bulunur, bu yüzden $u$'nun torunu değildir.
:::

::: solution exr:gra-kosaraju-variants
1. Tek bir $(a, b)$ yayını alın. İlk geçiş önce $b$'yi, sonra $a$'yı bitirir. $G$ üzerinde $a$'dan yapılan ikinci bir geçiş $\{a, b\}$'yi bulur, ama bunlar iki bileşendir.
2. $a: b, c$ listesiyle $ab$, $ba$, $ac$ yaylarını alın. Aralıklar $a: [1, 6]$, $b: [2, 3]$, $c: [4, 5]$'tir. Bitiş zamanlarının artan sırasında ikinci geçiş $b$'den başlar ve $\{a, b, c\}$'yi bulur. Ama $c$ kendi başına bir bileşendir.
3. $G$ ve $G^R$ çizgelerinin bileşenleri aynıdır. @alg:gra-kosaraju algoritmasını $H = G^R$ üzerine uygulayın. İlk geçişi $H$ üzerinde, ikinci geçişi $H^R = G$ üzerinde çalışır ve @thm:gra-kosaraju-sharir $H$ için geçerlidir.
:::

::: solution exr:gra-tarjan-correct
$u$'nun düşük bağı; $\mathrm{index}(u)$, ağaç çocukları $v$ için $\mathrm{low}(v)$ ve yığıttaki köşelere giden diğer $(u, v)$ yayları için $\mathrm{index}(v)$ değerlerinin en küçüğüdür. Çağrıların bitiş sırası üzerinden tümevarım bunu değişmeze çevirir. Yığıtta $u$'nun altındaki her köşe, $\mathrm{visit}(u)$ bitene kadar orada kalır, çünkü bir çıkarma yalnızca çıkaran köşenin üstündeki köşeleri kaldırır. Yani $\mathrm{low}(u)$, $u$'nun ulaştığı ve yığıtta olan bir $x$ köşesinin numarasıdır. Çıkarmaların tam olarak bileşenler olduğunu, çıkarmalar üzerinden tümevarımla ispatlarız. $r$, $u$'nun bileşeni $C$'nin kökü olsun.

$u \ne r$ olsun. O zaman $r$, $u$'nun öz atasıdır ve $u$'dan $r$'ye giden bir yol, $u$'nun alt ağacından bir $(y, z)$ yayı boyunca çıkar. $z$ köşesi $C$ içindedir ve yay okunduğunda bir numarası vardır. $u$'nun torunu değildir, bu yüzden @lem:gra-parenthesis gereğince $d(z) < d(u)$ olur. Hâlâ yığıttadır, çünkü $C$ ancak $\mathrm{visit}(r)$ bittiğinde çıkarılır. Yani $\mathrm{low}(y) \le \mathrm{index}(z)$ olur ve $u$'dan $y$'ye giden ağaç yolu bunu $\mathrm{low}(u) < \mathrm{index}(u)$'ya taşır. Böylece $u$ yığıtta kalır ve $u$, daha küçük numaralı gri $r$ köşesine ulaşır.

$u = r$ olsun ve $\mathrm{low}(r) = \mathrm{index}(x) < \mathrm{index}(r)$ olduğunu varsayın. $x$ yığıttadır, bu yüzden bileşeninin kökü $r'$ gridir. @exr:gra-white-path gereğince gri köşeler o anki köşeye giden bir yol oluşturur, bu yüzden $r'$, $r$'nin atasıdır. O zaman $r$, $x$'e, $x$, $r'$'ye ve $r'$, $r$'ye ulaşır. Yani $x \in C$ kökten küçük bir numaraya sahiptir, bu yanlıştır. Dolayısıyla $\mathrm{low}(r) = \mathrm{index}(r)$ olur. Daha küçük numaralı bir gri köşe $r$'nin atasıdır ve $r$ ona ulaşsaydı o köşe $C$ içinde olurdu. Yani $r$ hiçbirine ulaşmaz.

$\mathrm{visit}(r)$ bittiğinde, yığıtta $r$'nin üstündeki köşeler $r$'den sonra keşfedilmiştir ve $r$'nin torunlarıdır. Bunlardan $C$ dışındakilerin bileşenlerinin kökleri $r$'nin altındadır ve onlar zaten çıkarılmıştır. $C$'nin tamamı @thm:gra-white-path gereğince $r$'nin altındadır ve hiçbiri çıkarılmamıştır. Yani çıkarma tam olarak $C$'yi verir.
:::

::: solution exr:gra-two-sat
1. $(a \lor b)$ tümcesi $(\lnot a, b)$ ve $(\lnot b, a)$ yaylarını verir. Yani çizgede her $(x, y)$ yayıyla birlikte $(\lnot y, \lnot x)$ yayı da vardır. $a$'dan $b$'ye giden bir yolu ters çevirin ve her literali değilleyin: bu, $\lnot b$'den $\lnot a$'ya giden bir yoldur.
2. Bir çözümde her $(\lnot a, b)$ yayı doğru bir literalden doğru bir literale gider, bu yüzden doğru bir literalin ulaştığı her literal doğrudur. $x_i$ ve $\lnot x_i$ birbirine ulaşırsa, ikisinden doğru olan diğerini doğru yapar, bu imkânsızdır.
3. Bileşenlerin $c$ numaraları topolojik sırada olsun, yani her $(x, y)$ yayı için $c(x) \le c(y)$. Bir $a$ literali, $c(a) > c(\lnot a)$ olduğunda doğrudur ve bu her değişkeni belirler, çünkü $x_i$ ve $\lnot x_i$ farklı bileşenlerdedir. $(a \lor b)$ tümcesi yanlış olsun, yani $c(a) < c(\lnot a)$ ve $c(b) < c(\lnot b)$. $(\lnot a, b)$ ve $(\lnot b, a)$ yayları $c(\lnot a) \le c(b)$ ve $c(\lnot b) \le c(a)$ verir. Yani $c(a) < c(\lnot a) \le c(b) < c(\lnot b) \le c(a)$ olur, bu yanlıştır.
:::

::: solution exr:gra-johnson-potential
Her yay için $h(v) - h(u) \le w(u, v)$ koşulu, $h$ bilinmeyenlerinde bir fark kısıtları sistemidir. Kısıt çizgesi, ek $v_0$ köşesiyle birlikte $G$'dir ve hiçbir döngü $v_0$'dan geçmez. Yani @prop:gra-difference-constraints, ancak ve ancak $G$'nin negatif döngüsü yoksa bir potansiyel verir ve $h(v) = \delta(v_0, v)$ bunlardan biridir. @prop:gra-johnson gereğince $s$'den $v$'ye giden her $p$ yolu için $w_h(p) = w(p) + h(s) - h(v)$ olur. Bu kayma, $s$'den $v$'ye giden bütün yollar için aynıdır. Yani ağacın $w_h$ için en kısa olan bir yolu $w$ için de en kısadır.
:::

::: solution exr:gra-tarjan-paper
$1, 2, 3$ ve $1, 4, 5$ üçgenleri 1 köşesini paylaşsın ve listeler artan sırada olacak şekilde 2'den başlayın. Numaralar $2: 1$, $1: 2$, $3: 3$, $4: 4$, $5: 5$'tir. $(3, 2)$ ayrıtı $\mathrm{LOWPT}(3) = 1$ verir ve $(5, 1)$ ayrıtı $\mathrm{LOWPT}(5) = \mathrm{LOWPT}(4) = 2$ verir. 1'e dönüldüğünde, 4 çocuğunun $\mathrm{LOWPT}(4) \ge 2$ değeri vardır, bu da 1'in numarasıdır. Yani 1 çizgeyi ayırır ve $\{1, 4, 5\}$ bloğu kaldırılır. $\{1, 2, 3\}$ bloğu kökte gelir.

Her iki yöntemde de düşük numara, alt ağacın ağaç ayrıtları ve bir ayrıt daha ile ulaştığı en küçük numaradır. Yönsüz bir çizgede çapraz ayrıt yoktur, bu yüzden LOWPT için yığıt testi gerekmez. Bir güçlü bileşen, $\mathrm{low}(u) = \mathrm{index}(u)$ olduğunda kökü $u$'da biter. Bir blok, $v$ çocuğunun düşük numarası $\mathrm{index}(u)$'dan küçük olmadığında $(u, v)$ yayında biter.
:::

::: solution exr:gra-sharir-paper
Bir program döngüsü, akış çizgesinin bir döngüsüdür. Blokları birbirine ulaşır, bu yüzden bir güçlü bileşende bulunurlar. 1 (giriş), 2 (dış test), 3 (iç test), 4 (iç gövde), 5 (dış gövdenin sonu) ve 6 (çıkış) bloklarını $12, 23, 34, 43, 35, 52, 26$ atlamalarıyla alın. Bileşenler $\{1\}$, $\{2, 3, 4, 5\}$ ve $\{6\}$'dır, bu yüzden iki döngü de tek bir bileşende yer alır. Dış teste geri giden $52$ atlamasını kaldırın ve bileşenleri yeniden bulun. O zaman $\{3, 4\}$ bir bileşendir ve iç döngüdür. @alg:gra-kosaraju gibi, Sharir'in algoritması da ikincisi ters çizge üzerinde olmak üzere iki derinlik öncelikli arama yapar.
:::

::: solution exr:gra-bellman-routing
$f_i^{(0)} = t_{iN}$ ile başlayın ve $f_N^{(k)} = 0$ olmak üzere $f_i^{(k+1)} = \min_{j \ne i} (t_{ij} + f_j^{(k)})$ yazın. $k$ üzerinden tümevarımla $f_i^{(k)}$, $i$'den $N$'ye giden ve en çok $k + 1$ yaydan oluşan yürüyüşlerin en küçük süresidir. Böyle bir yürüyüş ya tek bir yaydan oluşur ve bunu $j = N$ karşılar ya da $j$'ye giden bir ilk yaydan ve ardından en çok $k + 1$ yaylı bir yürüyüşten oluşur. Bu, @alg:gra-bellman-ford algoritmasının ters çizge üzerindeki bir geçişinin adımıdır.

$f$ en küçük süreler, $g$ herhangi bir çözüm olsun. $N$'ye giden herhangi bir yürüyüş boyunca $g_i \le t_{ij} + g_j$ olduğundan, $g_i$ her yürüyüşün süresinden küçük ya da ona eşittir, bu yüzden $g \le f$. Her $i \ne N$ için $g_i = t_{i\,j(i)} + g_{j(i)}$ olacak şekilde bir $j(i)$ seçin ve $i, j(i), j(j(i)), \dots$ dizisini izleyin. Bu dizi $N$'ye ulaşırsa $g_i$ bir yürüyüşün süresidir ve $g_i \ge f_i$ olur. Aksi hâlde bir döngü kapanır ve döngü boyunca denklemlerin toplamı döngünün süresinin 0 olduğunu verir, bu da varsayıma aykırıdır. Yani $g = f$.
:::

::: solution exr:gra-floyd-warshall-paper
Floyd'un dış döngüsü, yürüyüşlerin içinden geçebileceği $i$ köşesi üzerinde, iki iç döngü ise başlangıç $j$ ve bitiş $k$ üzerinde çalışır. Onun $m[j, k]$ değeri bizim $D(i, j)$ değerimizdir, onun $i$'si bizim $k$'mizdir ve onun $m[j, i] < \infty$ testi yalnızca işe yaramaz satırları atlar. Warshall'ın teoremi, $\min$ ve $+$ yerine $\lor$ ve $\land$ ile aynı şemadır.

$k$ en içteyken $D(i, j)$, $k$ üzerinden tek bir geçişten sonra kesinleşir. $12, 24, 43$ yayları için $D(1, 3)$ elemanı $D(1, 4)$'ten önce hesaplanır. O anda $D(1, 2) + D(2, 3) = \infty$ ve $D(1, 4) + D(4, 3) = \infty$'dir. Yani $D(1, 3)$ değeri $\infty$ kalır, oysa $1, 2, 4, 3$ yoluyla $\delta(1, 3) = 3$'tür.
:::

::: solution exr:gra-aspvall-paper
Çıkarım çizgesinin sekiz yayı iki bileşen verir: $\{x_1, x_3, \lnot x_2\}$ ve $\{\lnot x_1, \lnot x_3, x_2\}$. Hiçbir değişken, değillemesiyle aynı bileşende değildir, bu yüzden formülün bir çözümü vardır. İki bileşeni hiçbir yay birleştirmez, bu yüzden her iki sıra da topolojiktir. Bunlar $x = (\text{doğru}, \text{yanlış}, \text{doğru})$ ve $x = (\text{yanlış}, \text{doğru}, \text{yanlış})$ çözümlerini verir ve 8 atamanın hepsinin kontrolü başka çözüm olmadığını gösterir. Her tümcesinde iki literal bulunan niceleyicili formüller için makale, bileşenlere ve evrensel literaller arasındaki yollara koşullar ekler ve test doğrusal kalır.
:::

::: solution exr:gra-giant-compute
Her $c$ için 10 rastgele çizgeyle Tarjan algoritmasının bir Python çalıştırması şu ortalamaları verdi:

| $c$ | en büyük bileşen | $\theta^2 n$ | bileşen sayısı |
| --- | --- | --- | --- |
| 0.5 | 1.3 | | 9999.7 |
| 0.8 | 3.7 | | 9996.0 |
| 1 | 21.5 | | 9973.1 |
| 1.2 | 957.7 | 984 | 9038.7 |
| 1.5 | 3442.0 | 3397 | 6557.6 |
| 2 | 6314.7 | 6349 | 3685.9 |
| 3 | 8863.1 | 8845 | 1137.9 |

$c < 1$ için en büyük bileşen çok küçüktür ve hemen her köşe kendi başına bir bileşendir. $c = 1$'in üzerinde tek bir dev bileşen ortaya çıkar ve büyüklüğü $\theta^2 n$'ye yakındır. Bir köşe, çok sayıda köşeye ulaştığında ve çok sayıda köşe ona ulaştığında bu bileşendedir ve iki olayın her birinin olasılığı yaklaşık $\theta$'dır.
:::
