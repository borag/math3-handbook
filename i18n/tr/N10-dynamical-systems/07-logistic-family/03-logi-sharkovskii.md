---
title: Sharkovskii teoremi
source: content/N10-dynamical-systems/07-logistic-family/03-logi-sharkovskii.md
source_hash: "61c5c4ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lojistik aile periyotlarıyla ilginç bir sırayla karşılaşır. $1, 2, 4, 8, \ldots$ periyotları çağlayanda önce gelir ve diğer periyotlar ancak $\mu_\infty$ değerinin ötesinde ortaya çıkar. Periyot $3$ en sonda, $1 + \sqrt8$ değerinde görünür. Sharkovskii 1964'te bunun ailenin bir rastlantısı olmadığını keşfetti. Bir aralığın her sürekli dönüşümü için bazı periyotlar başka periyotları zorunlu kılar ve bu zorunluluk, pozitif tam sayıların tek bir sabit sırasını izler [@sharkovskii1964]. İspatın aracı, birbirini örten aralıklara uygulanan ara değer teoremidir.

## Sharkovskii düzeni

::: definition def:logi-sharkovskii-order (Sharkovskii düzeni)
Pozitif tam sayıların **Sharkovskii düzeni** (Sharkovskii order) $\triangleright$, önce $3$'ten başlayarak tek sayıları, sonra bunların iki katlarını, sonra $4$ katlarını ve böyle devam ederek sıralar. En sonda $2$'nin kuvvetlerini azalan sırayla yazar:
$$ 3 \triangleright 5 \triangleright 7 \triangleright \cdots \triangleright 2 \cdot 3 \triangleright 2 \cdot 5 \triangleright \cdots \triangleright 2^2 \cdot 3 \triangleright 2^2 \cdot 5 \triangleright \cdots \triangleright 2^3 \triangleright 2^2 \triangleright 2 \triangleright 1 . $$ {#eq:logi-sharkovskii}
:::

Her pozitif tam sayı, $m$ tek sayı olmak üzere $n = 2^a m$ biçimindedir ve düzende yalnızca bir kez yer alır: $m > 1$ ise $a$ numaralı satırda, $m = 1$ ise $2$'nin kuvvetlerinden oluşan son satırda. Düzende $3$ ilk sayı, $1$ son sayıdır. $2$'nin kuvvetleri arasında ilk olan yoktur: her $2$ kuvvetinden önce daha büyük bir kuvvet gelir. @fig:logi-sharkovskii içindeki resim düzeni gösteriyor.

::: figure fig:logi-sharkovskii {fig=n10-logi-sharkovskii panels=1 width=0.9}
@eq:logi-sharkovskii ile verilen Sharkovskii düzeni, satır satır okunur: $3$'ten başlayan tek sayılar, onların iki katları, tek sayıların $4$ katları ve böyle devam eder, en sonda azalan sırayla $2$'nin kuvvetleri gelir. Bir aralığın sürekli dönüşümünün bir periyodu, ondan sonra gelen her periyodu zorunlu kılar.
:::

::: theorem thm:logi-sharkovskii (Sharkovskii teoremi)
$f$, bir $I$ aralığının kendi içine sürekli bir dönüşümü olsun. $f$'nin asal periyodu $n$ olan bir noktası varsa ve $n \triangleright k$ ise $f$'nin asal periyodu $k$ olan bir noktası da vardır.
:::

Bu nedenle $f$'nin periyotları düzenin bir kuyruğunu oluşturur: her periyotla birlikte sonraki bütün periyotlar da vardır. $2$-çevrimli bir dönüşümün sabit noktası vardır, $4$-çevrimli bir dönüşümün $2$-çevrimi vardır ve $3$-çevrimli bir dönüşümün her periyottan çevrimi vardır. Periyodu $2$'nin kuvveti olmayan bir çevrimi olan bir dönüşümün sonsuz sayıda periyotta çevrimi vardır. $\mu_\infty$ değerinden önceki lojistik dönüşümlerin yalnızca $1, 2, \ldots, 2^n$ periyotları vardır, yani $2^n$'nin kuyruğu.

## Birbirini örten aralıklar

$f$ sürekli olsun. Kapalı ve sınırlı $K$ ve $L$ aralıkları için, $f(K) \supseteq L$ ise $K$ aralığı $L$ aralığını *örter* deriz ve $K \to L$ yazarız. Bir nokta kapalı aralık sayılır.

::: proposition prop:logi-covering (Örten aralıklar)
$f$, bir aralığın kendi içine sürekli bir dönüşümü olsun ve $K$ ile $L$ bu aralıktaki kapalı ve sınırlı aralıklar olsun.

1. $K \to K$ ise $f$'nin $K$ içinde bir sabit noktası vardır.
2. $K \to L$ ise $f(K') = L$ olan kapalı bir $K' \subseteq K$ aralığı vardır.
3. $K_0 \to K_1 \to \cdots \to K_{n-1} \to K_0$ ise $0 \le j < n$ için $f^n(x) = x$ ve $f^j(x) \in K_j$ koşullarını sağlayan bir $x \in K_0$ noktası vardır.
:::

::: proof
1. $K = [a, b]$ olsun. $f(K) \supseteq K$ olduğundan $f(u) = a \le u$ ve $f(v) = b \ge v$ olacak biçimde $u, v \in K$ vardır. $f(x) - x$ fonksiyonu $u$'da $\le 0$, $v$'de $\ge 0$ olduğundan @thm:intermediate-value gereğince bu ikisinin arasında sıfır olur.

2. $L = [c, d]$ ve $c < d$ olsun. Bir nokta için iddia açıktır. $f(u) = c$ ve $f(v) = d$ olacak biçimde $u, v \in K$ seçin ve $u < v$ olsun. $u > v$ durumu bunun ayna görüntüsüdür. $v'$, $[u, v]$ içinde $f(x) = d$ olan en küçük $x$, $u'$ ise $[u, v']$ içinde $f(x) = c$ olan en büyük $x$ olsun. Bu kümeler kapalı olduğundan ve boş olmadığından ikisi de vardır. Eğer bir $x \in (u', v')$ için $f(x) > d$ olsaydı $f$, $u'$ ile $x$ arasında $d$ değerini alırdı ve bu $v'$'den önce olurdu. Eğer bir $x$ için $f(x) < c$ olsaydı $f$, $x$ ile $v'$ arasında $c$ değerini alırdı ve bu $u'$'den sonra olurdu. Demek ki $f([u', v']) \subseteq [c, d]$ olur ve eşitlik @thm:intermediate-value ile sağlanır. $K' = [u', v']$ alın.

3. Geriye doğru çalışın. 2. madde gereğince $f(L_{n-1}) = K_0$ olan kapalı bir $L_{n-1} \subseteq K_{n-1}$ aralığı vardır. $K_{n-2} \to K_{n-1} \supseteq L_{n-1}$ olduğundan $f(L_{n-2}) = L_{n-1}$ olan bir $L_{n-2} \subseteq K_{n-2}$ vardır. Böyle devam edince $j < n - 1$ için $f(L_j) = L_{j+1}$ olan kapalı $L_j \subseteq K_j$ aralıklarını elde ederiz. O zaman $f^j(L_0) = L_j \subseteq K_j$ ve $f^n(L_0) = K_0 \supseteq L_0$ olur. 1. maddeyi $f^n$ ve $L_0$ için uygularsak $x$ noktasını buluruz.
:::

Aralarında $K \to L$ okları bulunan sonlu bir aralıklar kümesi yönlü bir çizge oluşturur. Buna örtme çizgesi denir. 3. madde çizgedeki her kapalı döngüyü bir periyodik noktaya dönüştürür. Asıl iş, bu noktanın asal periyodunun döngünün uzunluğu olduğunu göstermektir.

## Periyot üç bütün periyotları gerektirir

@thm:logi-sharkovskii teoreminin ilk durumu yöntemi en yalın biçimiyle gösterir.

::: theorem thm:logi-period-three (Periyot üç bütün periyotları gerektirir)
$f$, bir aralığın kendi içine, asal periyodu $3$ olan bir noktaya sahip sürekli bir dönüşümü olsun. O zaman her $n \ge 1$ için $f$'nin asal periyodu $n$ olan bir noktası vardır.
:::

::: proof
$a < b < c$, $3$-çevriminin noktaları olsun. Ya $f(a) = b$, $f(b) = c$ ve $f(c) = a$ olur ya da $f(a) = c$, $f(c) = b$ ve $f(b) = a$ olur. İkinci durum $x \mapsto -x$ değişken değişimiyle birinciye dönüşür, bu yüzden birincisini varsayalım. $I = [a, b]$ ve $J = [b, c]$ olsun. @thm:intermediate-value gereğince $f(I)$, $[b, c] = J$ aralığını içerir ve $f(J)$, $[a, c] = I \cup J$ aralığını içerir. Yani şu örtmeler vardır:
$$ I \to J , \qquad J \to I , \qquad J \to J , $$
bu da @fig:logi-covering içindeki örtme çizgesidir. $J \to J$ döngüsü bir sabit nokta verir. $n \ge 2$ alın ve $n - 1$ tane $J$ içeren şu döngüyü düşünün:
$$ I \to J \to J \to \cdots \to J \to I $$
@prop:logi-covering gereğince $f^n(x) = x$ ve $1 \le j \le n - 1$ için $f^j(x) \in J$ olan bir $x \in I$ vardır. $x$ noktasının $k < n$ asal periyoduna sahip olduğunu varsayalım. O zaman $x = f^k(x)$ noktası $J$ içindedir, yani $x \in I \cap J = \{ b \}$ olur ve $b$ noktasının asal periyodu $k = 3$ olur. Bu durumda $n \ge 6$ olur ve $f^2(x) = a$ noktası $J$ içinde olmalıdır, ama değildir. Demek ki $x$ noktasının asal periyodu $n$'dir.
:::

::: figure fig:logi-covering {fig=n10-logi-covering panels=2 width=1.0}
Bir $3$-çevriminin örtme çizgesi. (a) $\mu = 3.8319$ değerinde lojistik dönüşüm. Burada $\frac12$, $f(a) = b$, $f(b) = c$ ve $f(c) = a$ olan $a < b = \frac12 < c$ biçimindeki bir $3$-çevrimi üzerindedir. Köşegen kesikli çizgiyle gösterilmiştir. Küme parantezleri $I = [a, b]$ ve $J = [b, c]$ aralıklarını işaretler. (b) Örtme çizgesi: $I \to J$, $J \to I$ ve $J \to J$. Döngüleri her periyottan nokta verir.
:::

$f_4$ lojistik dönüşümünün bir $3$-çevrimi vardır. Bölüm 1'deki $T$ çadır dönüşümünün $\frac27 \mapsto \frac47 \mapsto \frac67 \mapsto \frac27$ $3$-çevrimi vardır ve @prop:orb-tent-logistic önermesindeki eşleniklik bu çevrimi $f_4$'ün $\sin^2 \frac{\pi}{7} = 0.1883$, $\sin^2 \frac{2\pi}{7} = 0.6113$, $\sin^2 \frac{3\pi}{7} = 0.9505$ $3$-çevrimine taşır. Yani $f_4$'ün her periyottan noktası vardır. Bunu Bölüm 1'den de biliyorduk.

## Sharkovskii teoreminin ispatı

Genel teorem daha çok kayıt tutmayı gerektirir ve biz yalnızca ana hatlarını vereceğiz. İlk adım, $f$'nin yinelemeleriyle yapılan bir hesaptır.

::: lemma lem:logi-iterate-period (Bir yinelemenin periyotları)
$x$ noktasının $f$ altında asal periyodu $r$ olsun ve $s \ge 1$ olsun. O zaman $x$ noktasının $f^s$ altında asal periyodu $r / \gcd(r, s)$'dir.
:::

::: proof
@lem:orb-prime-period gereğince $(f^s)^j(x) = x$ eşitliği ancak ve ancak $r$, $sj$'yi bölüyorsa, yani $r / \gcd(r, s)$, $j$'yi bölüyorsa sağlanır.
:::

Her çevrim bir sabit noktayı zorunlu kılar: $x_1 < \cdots < x_n$ bir çevrim ise $K = [x_1, x_n]$ aralığı $f(K) \supseteq K$ koşulunu sağlar ve @prop:logi-covering uygulanır. İspatın geri kalanı, bir çevrimin ardışık noktaları arasındaki aralıklarla çalışır.

::: proof (@thm:logi-sharkovskii teoreminin ispatının ana hatları)
*Tek sayı durumu.* $m \ge 3$ tek sayı olsun ve $f$'nin asal periyodu $m$ olan bir noktası olsun. $m$'nin, $1$'den büyük asal periyotlar arasında tek sayı olanların en küçüğü olduğunu varsayabiliriz, çünkü daha küçük olan düzende daha önce gelir. $x_1 < \cdots < x_m$ çevrim olsun ve $[x_i, x_{i+1}]$ biçimindeki $m - 1$ aralığın örtme çizgesini düşünün. $f(x_j) > x_j$ olan en büyük indis $j$ olsun. O zaman $f(x_j) \ge x_{j+1}$ ve $f(x_{j+1}) \le x_j$ olur, yani $I_1 = [x_j, x_{j+1}]$ aralığı kendini örter. Çizgenin bütün aralıklardan geçen bir $I_1 \to I_2 \to \cdots \to I_{m-1} \to I_1$ döngüsü içerdiği ve $I_{m-1}$ aralığının $j$ tek sayı olan her $I_j$ aralığını örttüğü gösterilir. Daha kısa bir döngü $m$'den küçük, tek sayı olan bir periyot verirdi. $k > m$ için, $I_1 \to I_1$ döngüsü etrafında $k - m + 1$ kez dönen ve sonra $I_2, \ldots, I_{m-1}$ aralıklarından geçen döngü asal periyot $k$'yi verir. $m$'den küçük çift bir $k$ için $I_{m-1} \to I_{m-k} \to I_{m-k+1} \to \cdots \to I_{m-1}$ döngüsü asal periyot $k$'yi verir. @thm:logi-period-three ispatındaki gibi, önemli olan bir döngünün verdiği periyodik noktanın asal periyodunun döngünün uzunluğu olduğunu göstermektir.

*$2$'nin kuvvetleri.* Örtme çizgesiyle yapılan benzer bir argüman, asal periyodu $n \ge 2$ olan bir çevrimin asal periyodu $2$ olan bir çevrimi zorunlu kıldığını gösterir. $f$'nin asal periyodu $n$ olan bir noktası olsun ve $b \ge 1$ için $n \triangleright 2^b$ olsun. @lem:logi-iterate-period gereğince bu noktanın $g = f^{2^{b-1}}$ altında $1$'den büyük bir asal periyodu vardır, yani $g$'nin asal periyodu $2$ olan bir noktası vardır. @lem:logi-iterate-period bir kez daha uygulanırsa bu noktanın $f$ altında asal periyodu $2^b$ olur.

*Genel durum.* $n = 2^a m$ ve $m > 1$ tek sayı olsun. $k = 2^b m'$ ve $m' > 1$ tek sayı olmak üzere $n \triangleright k$ olsun, yani $b > a$ ya da $b = a$ ve $m' > m$ olsun. Nokta, $f^{2^a}$ altında tek sayı olan $m$ asal periyoduna sahiptir ve tek sayı durumu, $f^{2^a}$ altında asal periyodu $2^{b-a} m'$ olan bir nokta verir. @lem:logi-iterate-period, $b > a$ iken bu noktanın $f$ altındaki asal periyodunun $2^b m'$ olduğunu gösterir. $b = a$ iken $f$ altındaki periyot bir $c \le a$ için $2^c m'$ olur ve $f$'den $f^2$'ye geçen, $a$ üzerinden bir tümevarım bu durumu çözer. @exr:logi-sharkovskii-full ayrıntıları doldurur.
:::

## Her kuyruk ortaya çıkar

Sharkovskii karşıtını da ispatladı: her $n$ için periyotları $n$ ile ondan sonra gelen sayılardan ibaret olan bir dönüşüm vardır. Yapı, verilen bir dönüşümün periyotlarını ikiye katlar. Sürekli bir $g \colon [0, 1] \to [0, 1]$ için $D g$, $[0, 1]$ üzerinde şöyle tanımlanan dönüşüm olsun:
$$ D g(x) = \frac23 + \frac{g(3x)}{3} \quad \left( 0 \le x \le \frac13 \right) , \qquad D g(x) = x - \frac23 \quad \left( \frac23 \le x \le 1 \right) , $$ {#eq:logi-doubling}
ve $D g$, $[\frac13, \frac23]$ üzerinde doğrusal olsun.

::: proposition prop:logi-tails (Periyotları ikiye katlamak)
$g \colon [0, 1] \to [0, 1]$ sürekli olsun ve asal periyotlarının kümesi $S$ olsun. O zaman $D g$ dönüşümünün asal periyotlar kümesi $\{ 1 \} \cup 2S$'dir. Özellikle $D^a(\mathrm{id})$ dönüşümünün asal periyotları $1, 2, \ldots, 2^a$'dır. $g$'nin asal periyotları bir $m$ tek sayısının kuyruğundan ibaretse $D^a g$'nin asal periyotları $2^a m$'nin kuyruğundan ibarettir.
:::

::: proof
$F = D g$ yazalım. $F$, $[0, \frac13]$ aralığını $[\frac23, 1]$ içine, $[\frac23, 1]$ aralığını $[0, \frac13]$ üzerine gönderir ve $x \in [0, \frac13]$ için şu eşitlik geçerlidir:
$$ F^2(x) = \frac{g(3x)}{3} . $$
Yani $h(x) = 3x$ dönüşümü, $[0, \frac13]$ üzerindeki $F^2$ ile $[0, 1]$ üzerindeki $g$ arasında bir eşleniklik kurar. Orta üçte birlik aralıkta $F$, eğimi en çok $-2$ olan doğrusal bir biçimde $F(\frac13) \ge \frac23$ değerinden $F(\frac23) = 0$ değerine azalır. Orada bir $z$ sabit noktası vardır ve orta aralığın diğer her noktası orta aralıktan çıkar, çünkü $z$'ye uzaklık her adımda en az iki katına çıkar. Dış üçte birlere giren bir yörünge onlarda kalır ve ikisi arasında gidip gelir. Bu yüzden $z$ dışındaki her periyodik nokta dış üçte birlerdedir ve çift bir $2k$ asal periyoduna sahiptir. $x \in [0, \frac13]$ noktasının $F$ altındaki asal periyodu ancak ve ancak $3x$ noktasının $g$ altındaki asal periyodu $k$ ise $2k$'dir. $[\frac23, 1]$ içindeki noktalar, $[0, \frac13]$ içindeki noktaların görüntüleridir. Bu, ilk iddiayı ispatlar.

Birim dönüşümün asal periyotları $\{ 1 \}$'dir ve tümevarım, $D^a(\mathrm{id})$ için $1, 2, \ldots, 2^a$ verir. $g$'nin asal periyotları $m$ tek sayısının kuyruğu olsun: $m' \ge m$ olan tek sayılar, $b \ge 1$ ve $m' > 1$ tek sayı olmak üzere bütün $2^b m'$ sayıları ve $2$'nin bütün kuvvetleri. O zaman $D^a g$'nin asal periyotları, $1, 2, \ldots, 2^{a-1}$ ile bunların $2^a$ katlarıdır ve bu, $2^a m$'nin kuyruğudur.
:::

Tek sayı durumu, periyotları $m$'nin kuyruğundan ibaret olan bir dönüşüm ister. $m = 3$ için $3$-çevrimi olan herhangi bir dönüşüm, örneğin $f_4$, işe yarar. Tek sayı olan $m \ge 5$ için, tek sayı durumundaki biçimde bir çevrimden geçen parçalı doğrusal bir dönüşüm işe yarar. @exr:logi-period-five bunu $m = 5$ için kurar. $f_{\mu_\infty}$ lojistik dönüşümünün periyotları $2$'nin kuvvetlerinden ibarettir. Böylece düzenin her kuyruğu ortaya çıkar.

::: check chk:logi-sharkovskii
1. $12$, $10$, $24$, $7$, $1$, $64$ ve $96$ sayılarını Sharkovskii düzenine göre sıralayın.
2. Bir aralığın sürekli bir dönüşümünün asal periyodu $20$ olan bir noktası var. $3$, $5$, $40$, $28$ ve $16$ periyotlarından hangilerine sahip olmak zorundadır?
3. Bir aralığın sürekli bir dönüşümü asal periyodu $6$ olan noktalara sahip olup asal periyodu $10$ olan hiçbir noktaya sahip olmayabilir mi?
:::
