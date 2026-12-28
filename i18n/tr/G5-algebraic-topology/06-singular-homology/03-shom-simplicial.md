---
title: "Simpleksel kompleksler ve Delta kompleksleri"
source: content/G5-algebraic-topology/06-singular-homology/03-shom-simplicial.md
source_hash: "c914e09f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Homolojiyi hesaplamak için bir uzayı simplekslere böleriz: noktalara, doğru parçalarına, üçgenlere, dörtyüzlülere ve bunların daha yüksek boyutlardaki benzerlerine. Simpleksler köşelerinin bir sırasını taşır; bu sıra sınırın işaretlerini verir. Bu kısım böyle bir bölünüşün zincir kompleksini kurar ve simidin, projektif düzlemin ve Klein şişesinin homolojisini hesaplar.

## Simpleksler

::: definition def:shom-standard-simplex (Standart simpleks)
$n$ boyutlu **standart simpleks** (standard simplex) şu kümedir:
$$ \Delta^n = \{ (t_0, \ldots, t_n) \in \mathbb{R}^{n+1} : t_i \ge 0 \text{ şu indislerin her biri için: } i, \ t_0 + \cdots + t_n = 1 \} . $$
Köşeleri $e_0, \ldots, e_n$ birim vektörleridir. $0 \le i \le n$ için $\delta_i \colon \Delta^{n-1} \to \Delta^n$ yüz dönüşümü $i$ yerine bir $0$ koyar:
$$ \delta_i (t_0, \ldots, t_{n-1}) = (t_0, \ldots, t_{i-1}, 0, t_i, \ldots, t_{n-1}) . $$
:::

::: lean def:shom-standard-simplex
:::

Demek ki $\Delta^0$ bir nokta, $\Delta^1$ bir doğru parçası, $\Delta^2$ bir üçgen ve $\Delta^3$ bir dörtyüzlüdür (@fig:shom-simplices). $\Delta^n$ simpleksi dışbükey ve kompakttır. $\delta_i$ yüz dönüşümü, $\Delta^{n-1}$'in $e_0, \ldots, e_{n-1}$ köşelerini, sıralarını koruyarak, $\Delta^n$'nin $e_i$ dışındaki köşelerine gönderen afin dönüşümdür. Görüntüsü, $e_i$'nin karşısındaki yüzdür.

::: figure fig:shom-simplices {fig=g5-shom-simplices width=0.95}
Köşeleri sırasıyla gösterilen $\Delta^0$, $\Delta^1$, $\Delta^2$ ve $\Delta^3$ simpleksleri. Her ayrıtta küçük indisli köşeden büyük indisli köşeye giden bir ok vardır. $\Delta^3$'ün $e_0$'ın karşısındaki yüzü boyalıdır.
:::

Yüz dönüşümleri bir özdeşlik sağlar. $i < j$ için $\delta_j \circ \delta_i \colon \Delta^{n-2} \to \Delta^n$ bileşkesi $i$ ve $j$ yerlerine sıfır koyar. $\delta_i \circ \delta_{j-1}$ bileşkesi önce $j - 1$ yerine bir sıfır, sonra $i \le j - 1$ yerine bir sıfır koyar; bu, birinci sıfırı $j$ yerine taşır. Demek ki
$$ \delta_j \circ \delta_i = \delta_i \circ \delta_{j-1} \qquad \text{şu değerler için: } i < j . $$ {#eq:shom-face-identity}

Daha genel olarak $v_0, \ldots, v_n$, $\mathbb{R}^m$'nin noktaları olsun. $(t_0, \ldots, t_n) \mapsto t_0 v_0 + \cdots + t_n v_n$ afin dönüşümünü $[v_0, \ldots, v_n] \colon \Delta^n \to \mathbb{R}^m$ ile gösteririz. O zaman $[v_0, \ldots, v_n] \circ \delta_i = [v_0, \ldots, \hat{v}_i, \ldots, v_n]$ olur; burada şapka, $v_i$'nin atlandığı anlamına gelir.

## Simpleksel kompleksler

::: definition def:shom-simplicial-complex (Simpleksel kompleks)
Bir $V$ kümesi üzerinde bir $\mathcal{K}$ **simpleksel kompleks**i (simplicial complex), $V$'nin sonlu ve boş olmayan alt kümelerinden, yani simplekslerden oluşan bir kümedir. Her tek noktalı $\{ v \}$ kümesi bir simpleks olmalıdır ve bir simpleksin boş olmayan her alt kümesi bir simpleks olmalıdır. $n + 1$ elemanlı bir simpleksin boyutu $n$'dir. $V$ üzerinde bir tam sıralama varsa kompleks sıralıdır.
:::

::: lean def:shom-simplicial-complex
:::

Sonlu bir $V = \{ 0, 1, \ldots, m \}$ kümesi için $\mathcal{K}$'nin uzayı, $s \in \mathcal{K}$ için $\{ e_v : v \in s \}$ kümelerinin dışbükey örtülerinin $|\mathcal{K}| \subseteq \mathbb{R}^{m+1}$ birleşimidir. Örneğin $\{ 0, 1, 2, 3 \}$'ün en çok üç elemanlı, boş olmayan alt kümeleri bir simpleksel kompleks oluşturur ve uzayı, $\Delta^3$ dörtyüzlüsünün sınırıdır; bu bir küredir. @fig:cw-triangulation içindeki, $7$ modülünde $\{ i, i+1, i+3 \}$ ve $\{ i, i+2, i+3 \}$ olan $14$ üçgen, boş olmayan bütün alt kümeleriyle birlikte, uzayı simit olan bir simpleksel kompleks oluşturur. Uzayı $X$'e homeomorf olan bir simpleksel kompleks, $X$'in bir üçgenlemesidir.

Bir simpleksel kompleks katıdır. Farklı iki ayrıtın uç çiftleri farklıdır, dolayısıyla $V$ köşeli bir kompleksin en çok $V(V-1)/2$ ayrıtı vardır. Simidin bir üçgenlemesinde her ayrıt iki üçgendedir, dolayısıyla $2E = 3F$'dir. $V - E + F = 0$ ile (@prop:shom-euler) bu, $E = 3V$ verir ve o zaman $3V \le V(V-1)/2$ eşitsizliği $V \ge 7$ verir. Sıradaki kavram bir simpleksin kendisine yapıştırılmasına izin verir ve simidi tek köşeyle verir.

## Delta kompleksleri

::: definition def:shom-delta-complex (Delta kompleksi)
Bir $X$ **Delta kompleksi** (Delta complex), $X_0, X_1, X_2, \ldots$ kümelerinden oluşan bir aile ile $n \ge 1$ ve $0 \le i \le n$ için $d_i \colon X_n \to X_{n-1}$ dönüşümlerinden, yani yüz dönüşümlerinden oluşur, öyle ki
$$ d_i \circ d_j = d_{j-1} \circ d_i \qquad \text{şu değerler için: } i < j . $$ {#eq:shom-delta-identity}
$X_n$'nin elemanları $n$-simplekslerdir. $X$'in $|X|$ uzayı, $X_n$ ayrık topolojili olmak üzere $X_n \times \Delta^n$ uzaylarının ayrık birleşiminin, bütün $x \in X_n$ ve $t \in \Delta^{n-1}$ için $(d_i x, t) \sim (x, \delta_i t)$ bağıntısına göre bölüm uzayıdır. $\sigma_x \colon \Delta^n \to |X|$, $t \mapsto [x, t]$ dönüşümü $x$'in karakteristik dönüşümüdür.
:::

::: lean def:shom-delta-complex
:::

Bir $Y$ uzayı üzerinde bir Delta kompleksi yapısı, bir $|X| \cong Y$ homeomorfizmasıyla birlikte bir $X$ Delta kompleksidir. Bütün $X_n$'ler sonlu ise ve büyük $n$ için $X_n$ boş ise kompleks sonludur. Bağıntı, her $x$ $n$-simpleksinin $i$-inci yüzünü $d_i x$ simpleksine yapıştırır. @eq:shom-delta-identity özdeşliği @eq:shom-face-identity özdeşliğine karşılık gelir, dolayısıyla yapıştırmalar yüzlerin yüzleri üzerinde uyuşur: $\sigma_x \circ \delta_j \circ \delta_i = \sigma_x \circ \delta_i \circ \delta_{j-1}$, $d_i d_j x = d_{j-1} d_i x$'in karakteristik dönüşümüdür.

$|X|$ uzayı, her $x \in X_n$ için bir $n$-hücresi olan bir CW kompleksidir. $n$-iskeleti $(n-1)$-iskeletinden, her $x \in X_n$ için $\Delta^n$'nin bir kopyasını, $\sigma_x$'in $\Delta^n$'nin sınırına kısıtlaması boyunca yapıştırarak elde edilir. $\Delta^n$ simpleksi, sınırı küreye karşılık gelecek biçimde $D^n$ diskine homeomorftur, dolayısıyla bu, @def:cw-complex tanımındaki gibi bir hücre yapıştırmadır. Açık hücre, açık simpleksin, yani bütün $t_i > 0$ olan noktaların görüntüsüdür.

Sıralı bir $\mathcal{K}$ simpleksel kompleksi bir Delta kompleksidir. $X_n$, onun $n$ boyutlu simplekslerinin kümesi olsun. Her simpleksi $v_0 < \cdots < v_n$ olmak üzere $[v_0, \ldots, v_n]$ diye yazın ve $d_i$, $v_i$'yi atlasın. $i < j$ için @eq:shom-delta-identity özdeşliğinin iki tarafı da $v_i$ ve $v_j$'yi atlar. $|X|$ uzayı, $v_k$ yerine $e_{v_k}$ okunmak üzere, $[x, t] \mapsto [v_0, \ldots, v_n](t)$ dönüşümüyle $|\mathcal{K}|$'ye homeomorftur.

Çemberin, tek bir $v$ köşesi ve $d_0 e = d_1 e = v$ olan bir $e$ ayrıtıyla bir Delta kompleksi yapısı vardır. Uzayı, iki ucu yapıştırılmış $\Delta^1$'dir ve bu $S^1$'dir. Bir simpleksel kompleksin çember için üç köşeye ihtiyacı vardır.

## Simpleksel homoloji

$X$ bir Delta kompleksi olsun. Simpleksel $n$-zincirlerin $C^\Delta_n(X)$ grubu, tabanı $X_n$ olan serbest Abel grubudur. Elemanları, $m_x$ tam sayılarıyla $\sum_x m_x x$ sonlu toplamlarıdır. Bir $n$-simpleksin sınırı, yüzlerinin alterne toplamıdır,
$$ \partial x = \sum_{i=0}^{n} (-1)^i \, d_i x , $$ {#eq:shom-boundary}
ve $\partial$ zincirlere doğrusal olarak genişletilir. Bir $e$ ayrıtı için $\partial e = d_0 e - d_1 e$, yani bitişi eksi başlangıcı elde ederiz. Bir $[v_0, v_1, v_2]$ üçgeni için $[v_1, v_2] - [v_0, v_2] + [v_0, v_1]$ elde ederiz. $[v_0, v_2]$ ayrıtı üçgenin çevresindeki dolanım yönünün tersine gider, dolayısıyla işareti $-1$'dir (@fig:shom-boundary).

::: figure fig:shom-boundary {fig=g5-shom-boundary width=0.75}
$[v_0, v_1, v_2]$ $2$-simpleksinin sınırı. Solda oklarıyla üçgen. Sağda $[v_1, v_2] - [v_0, v_2] + [v_0, v_1]$ sınırı: $[v_0, v_2]$ ayrıtının işareti $-1$'dir ve bu işaretle üç ayrıt üçgenin çevresinde bir kez dolanır. Bu $1$-zincirin sınırı $(v_2 - v_1) - (v_2 - v_0) + (v_1 - v_0) = 0$'dır.
:::

::: proposition prop:shom-dd (İki sınır sıfır verir)
$X$, @eq:shom-delta-identity özdeşliğini sağlayan $d_i \colon X_n \to X_{n-1}$ dönüşümleriyle bir $X_n$ kümeleri ailesi olsun ve $\partial$, tabanları $X_n$ olan serbest Abel grupları üzerinde @eq:shom-boundary ile verilsin. O zaman $\partial \circ \partial = 0$'dır.
:::

::: proof
$x \in X_n$ için
$$ \partial \partial x = \sum_{j=0}^{n} \sum_{i=0}^{n-1} (-1)^{i+j} \, d_i d_j x . $$
Toplamı, $i < j$ olan terimlere ve $i \ge j$ olan terimlere ayırın. $i < j$ için @eq:shom-delta-identity özdeşliği $d_i d_j x = d_{j-1} d_i x$ verir; bu, indis çifti $(i', j') = (j - 1, i)$ olan terimdir. Bu çift için $i' \ge j'$'dür ve $(-1)^{i + j - 1}$ işareti $(-1)^{i+j}$ işaretinin tersidir. $(i, j) \mapsto (j - 1, i)$ dönüşümü, $i < j$ olan çiftlerden $i' \ge j'$ olan çiftler üzerine birebir örten bir dönüşümdür ve tersi $(i', j') \mapsto (j', i' + 1)$'dir. Demek ki terimler ikişer ikişer birbirini götürür ve $\partial \partial x = 0$ olur.
:::

::: lean prop:shom-dd
:::

Demek ki $C^\Delta_n(X)$ grupları @eq:shom-boundary sınırıyla, @def:shom-chain-complex anlamında bir zincir kompleksi oluşturur.

::: definition def:shom-simplicial-homology (Simpleksel homoloji)
Bir $X$ Delta kompleksinin **simpleksel homoloji**si (simplicial homology), zincir kompleksinin homolojisidir: $H^\Delta_n(X) = H_n(C^\Delta(X))$.
:::

::: lean def:shom-simplicial-homology
:::

$X$ sonlu ise $c_n$, $n$-simplekslerin sayısı olmak üzere $C^\Delta_n(X) \cong \mathbb{Z}^{c_n}$'dir ve @thm:shom-snf-homology $H^\Delta_n(X)$'i hesaplar. İlk bakışta gruplar yalnızca uzaya değil, Delta kompleksine de bağlıdır. Kısım 6.7 bunların yalnızca uzaya bağlı olduğunu ifade eder.

::: example ex:shom-tetrahedron (Bir dörtyüzlünün sınırı)
$X$, $\{ 0, 1, 2, 3 \}$'ün boş olmayan has alt kümelerinin sıralı simpleksel kompleksi olsun. $4$ köşesi, $6$ ayrıtı ve $4$ üçgeni vardır ve uzayı $S^2$ küresidir. Her köşe çiftini bir ayrıt birleştirir, dolayısıyla her $j$ köşesi $0$ köşesine homologdur ve $H^\Delta_0(X) \cong \mathbb{Z}$'dir.

$z$ bir $1$-çevrim olsun. $1 \le i < j \le 3$ için $[0, i, j]$ üçgeninin sınırı $[i, j] - [0, j] + [0, i]$'dir. Demek ki $1 \le i < j$ olan hiçbir $[i, j]$ ayrıtı kalmayana kadar $z$'den bu sınırların katlarını çıkarabiliriz. Geriye kalan, sınırı $\sum_i m_i \, i - (\sum_i m_i) \, 0$ olan bir $\sum_i m_i [0, i]$ çevrimidir. Bu sınır yalnızca bütün $m_i = 0$ ise $0$'dır. Demek ki her çevrim bir sınırdır ve $H^\Delta_1(X) = 0$'dır.

Bir $\sum m_s s$ $2$-çevriminin sınırında her ayrıtın katsayısı $0$'dır. Her ayrıt tam iki üçgendedir, dolayısıyla bu, her üçgenin katsayısını komşusununkiyle belirler ve dört katsayının hepsi bir tanesiyle belirlenir. Şu zincir
$$ [1, 2, 3] - [0, 2, 3] + [0, 1, 3] - [0, 1, 2] = \partial [0, 1, 2, 3] $$
bir çevrimdir ve çevrimleri üretir. $3$-simpleks yoktur, dolayısıyla $H^\Delta_2(X) \cong \mathbb{Z}$'dir.
:::

## Üç yüzey

Aşağıdaki her yüzey, bir köşegenle iki üçgene bölünmüş ve kenarları yapıştırılmış bir karedir. Karenin köşeleri $(0, 0)$, $(1, 0)$, $(1, 1)$ ve $(0, 1)$'dir. $c$ köşegeni $(0, 0)$'dan $(1, 1)$'e gider. Alttaki $\sigma$ üçgeninin ve üstteki $\tau$ üçgeninin köşeleri, bütün oklarla uyuşan bir sıradadır. Demek ki her yüzey, iki $2$-simpleksi ve $a$, $b$, $c$ diye üç $1$-simpleksi olan bir Delta kompleksinin uzayıdır. Her durumda iki üçgen kelimesinin ailesi, @def:cw-polygon-word anlamında bir kelime ailesidir, dolayısıyla @prop:cw-word-surface uzayın kapalı bir yüzey olduğunu verir.

::: proposition prop:shom-torus (Simidin homolojisi) {lean="none: the proof needs the homology by the Smith normal form, which this library has not stated yet"}
@fig:shom-torus-delta içindeki Delta kompleksi için simidin homolojisi $H^\Delta_0 \cong \mathbb{Z}$, $H^\Delta_1 \cong \mathbb{Z}^2$, $H^\Delta_2 \cong \mathbb{Z}$ ve $n \ge 3$ için $H^\Delta_n = 0$'dır.
:::

::: figure fig:shom-torus-delta {fig=g5-shom-torus-delta width=0.45}
Bir Delta kompleksi olarak simit. $a$ ve $b$ kenarları, okları uyuşacak biçimde yapıştırılır, dolayısıyla dört köşenin hepsi tek bir $v$ köşesidir. $c$ köşegeni kareyi alttaki $\sigma$ üçgenine ve üstteki $\tau$ üçgenine böler. Küçük sayılar her üçgenin köşelerinin sırasını verir.
:::

::: proof
$a$ ayrıtı altta ve üstte soldan sağa gider. $b$ ayrıtı sol ve sağ kenarda yukarı doğru gider. Dört köşenin hepsi tek bir $v$ köşesine yapıştırılır, dolayısıyla $\partial a = \partial b = \partial c = v - v = 0$'dır. Alttaki üçgen $\sigma = [(0, 0), (1, 0), (1, 1)]$'dir ve yüzleri $d_0 \sigma = b$, $d_1 \sigma = c$ ve $d_2 \sigma = a$'dır. Üstteki üçgen $\tau = [(0, 0), (0, 1), (1, 1)]$'dir ve $d_0 \tau = a$, $d_1 \tau = c$ ve $d_2 \tau = b$'dir. Demek ki
$$ \partial \sigma = a + b - c , \qquad \partial \tau = a + b - c . $$
$\partial_1 = 0$ olduğundan $H^\Delta_0 = \mathbb{Z} v$ elde ederiz. $1$ derecesindeki çevrimler $\mathbb{Z}^3$'ün tamamıdır ve sınırlar $a + b - c$'nin katlarıdır. $a$, $b$, $a + b - c$ vektörleri $\mathbb{Z}^3$'ün bir tabanını oluşturur, dolayısıyla $H^\Delta_1 \cong \mathbb{Z}^2$'dir ve $a$ ile $b$'nin sınıfları bir tabandır. Bir $m \sigma + n \tau$ $2$-zincirinin sınırı $(m + n)(a + b - c)$'dir ve bu, ancak ve ancak $n = -m$ ise $0$'dır. Demek ki $H^\Delta_2 = \mathbb{Z} (\sigma - \tau) \cong \mathbb{Z}$'dir.
:::

::: proposition prop:shom-rp2 (Projektif düzlemin homolojisi) {lean="none: the proof needs the homology by the Smith normal form, which this library has not stated yet"}
@fig:shom-rp2-delta içindeki Delta kompleksi için projektif düzlemin homolojisi $H^\Delta_0 \cong \mathbb{Z}$, $H^\Delta_1 \cong \mathbb{Z}/2$ ve $n \ge 2$ için $H^\Delta_n = 0$'dır.
:::

::: figure fig:shom-rp2-delta {fig=g5-shom-rp2-delta width=0.45}
Bir Delta kompleksi olarak projektif düzlem. Karenin karşılıklı kenarları, merkezine göre yansımayla yapıştırılır, dolayısıyla köşeler iki köşe oluşturur: $(0, 0)$ ve $(1, 1)$'deki $v$ ile $(1, 0)$ ve $(0, 1)$'deki $w$. $a$ ve $b$ ayrıtlarının her biri $v$'den $w$'ye, $c$ köşegeni $v$'den $v$'ye gider.
:::

::: proof
Her $p$ sınır noktası $(1, 1) - p$ noktasına yapıştırılmış kare, antipodal sınır noktaları yapıştırılmış disktir ve bu $\mathbb{R}P^2$'dir. $a$ ayrıtı $(0, 0)$'dan $(1, 0)$'a ve $(1, 1)$'den $(0, 1)$'e gider. $b$ ayrıtı $(0, 0)$'dan $(0, 1)$'e ve $(1, 1)$'den $(1, 0)$'a gider. Demek ki $\partial a = \partial b = w - v$ ve $\partial c = 0$'dır. Üçgenler $\sigma = [(0, 0), (1, 1), (1, 0)]$ ve $\tau = [(0, 0), (1, 1), (0, 1)]$'dir ve
$$ \partial \sigma = b - a + c , \qquad \partial \tau = a - b + c . $$
$\partial_1$'in görüntüsü $\mathbb{Z} (w - v)$'dir, dolayısıyla $H^\Delta_0 \cong \mathbb{Z}^2 / \mathbb{Z} (w - v) \cong \mathbb{Z}$'dir. $x a + y b + z c$ $1$-çevrimleri, $x + y = 0$ olanlardır. Bunlar, tabanı $a - b$ ve $c$ olan bir serbest grup oluşturur. Bu tabanda $\partial \sigma = -(a - b) + c$ ve $\partial \tau = (a - b) + c$'dir. Sütunları $(-1, 1)$ ve $(1, 1)$ olan matrisin determinantı $-2$, Smith biçimi $\operatorname{diag}(1, 2)$'dir. Demek ki $H^\Delta_1 \cong \mathbb{Z}/2$'dir ve onu $c$'nin sınıfı üretir. Son olarak $\partial (m \sigma + n \tau) = (n - m)(a - b) + (m + n) c$ yalnızca $m = n = 0$ için $0$'dır, dolayısıyla $H^\Delta_2 = 0$'dır.
:::

::: proposition prop:shom-klein (Klein şişesinin homolojisi) {lean="none: the proof needs the homology by the Smith normal form, which this library has not stated yet"}
@fig:shom-klein-delta içindeki Delta kompleksi için Klein şişesinin homolojisi $H^\Delta_0 \cong \mathbb{Z}$, $H^\Delta_1 \cong \mathbb{Z} \oplus \mathbb{Z}/2$ ve $n \ge 2$ için $H^\Delta_n = 0$'dır.
:::

::: figure fig:shom-klein-delta {fig=g5-shom-klein-delta width=0.45}
Bir Delta kompleksi olarak Klein şişesi. Alt ve üst kenar, soldan sağa $a$ ayrıtını taşır. Sol kenar $b$'yi yukarı doğru, sağ kenar $b$'yi aşağı doğru taşır, dolayısıyla yan kenarların yapıştırılmasında bir bükülme vardır. Bütün köşeler tek bir $v$ köşesi oluşturur.
:::

::: proof
Yapıştırma $(s, 0) \sim (s, 1)$ ve $(0, t) \sim (1, 1 - t)$'dir. Sınırı $(0, 0)$'dan başlayarak saat yönünün tersine okumak $a b^{-1} a^{-1} b^{-1}$ kelimesini verir. $b^{-1}$'i $a$ ve $a$'yı $b$ diye yeniden adlandırırsak bu, $a b a b^{-1}$'in devirli bir kaydırması olan $b a b^{-1} a$ olur. Demek ki uzay, @prop:svk-surfaces önermesindeki $K$ Klein şişesidir. Bütün köşeler tek bir köşedir, dolayısıyla $\partial_1 = 0$ ve $H^\Delta_0 \cong \mathbb{Z}$'dir. Üçgenler $\sigma = [(0, 0), (1, 1), (1, 0)]$ ve $\tau = [(0, 0), (0, 1), (1, 1)]$'dir ve
$$ \partial \sigma = b - a + c , \qquad \partial \tau = a - c + b . $$
$a = e_1 - b + c$ olduğundan $e_1 = a + b - c$, $b$ ve $c$ vektörleri $\mathbb{Z}^3$'ün bir tabanını oluşturur. Bu tabanda $\partial \tau = e_1$ ve $\partial \sigma = 2b - e_1$'dir. Demek ki sınırları $e_1$ ve $2b$ gerer ve $H^\Delta_1 \cong \mathbb{Z}/2 \oplus \mathbb{Z}$'dir; $b$'nin mertebesi $2$, $c$'nin mertebesi sonsuzdur. $\partial (m \sigma + n \tau) = (n - m) a + (m + n) b + (m - n) c$ sınırı yalnızca $m = n = 0$ için $0$'dır, dolayısıyla $H^\Delta_2 = 0$'dır.
:::

Üç yüzey $H_2$'de ve $H_1$'in burulmasında farklıdır. Simidin bir $2$-çevrimi vardır: üçgenlerinin, her ayrıt üzerinde birbirini götüren işaretlerle toplamı. Öteki iki yüzeyin böyle bir çevrimi yoktur: onlarda böyle her toplam, katsayısı $\pm 2$ olan bir ayrıt bırakır. Bu, tek taraflı şeritlerinin cebirsel izidir. $\mathbb{R}P^2$'nin burulması $c$ ayrıtından gelir: iki üçgenin birlikte sınırı $2c$'dir, dolayısıyla $2c$ bir sınırdır ama $c$ değildir.

## Makineyle sınır matrisleri

Sonlu bir simpleksel kompleks, maksimal yüzleriyle, yani daha büyük hiçbir simpleksin içinde olmayan simpleksleriyle verilir. Program yüzleri listeler ve matrisleri kurar.

::: algorithm alg:shom-boundary (Maksimal yüzlerden sınır matrisleri)
1. girdi: her biri sıralı bir kümeden alınan köşelerin bir kümesi olan maksimal yüzlerin bir listesi
2. her maksimal yüz için, boş olmayan bütün alt kümelerini bir simpleksler kümesine ekleyin; her simpleksi sıralanmış bir $[v_0, \ldots, v_n]$ listesi olarak yazın
3. her $n$ boyutundaki simpleksleri sıralayın ve $0, 1, \ldots, c_n - 1$ diye numaralayın
4. her $n \ge 1$ için $c_{n-1} \times c_n$ boyutlu $D_n$ sıfır matrisiyle başlayın
5. numarası $k$ olan her $s$ $n$-simpleksi ve $0$'dan $n$'ye kadar her $i$ için, $v_i$ atlanmış $s$'nin $j$ numarasını bulun. $D_n$'nin $(j, k)$ elemanını $(-1)^i$ yapın
6. $c_0, c_1, \ldots$ ve $D_1, D_2, \ldots$ değerlerini döndürün
:::

`examples/G5/homology/homology.go` dosyasındaki `Boundary` fonksiyonu @alg:shom-boundary algoritmasını, sonra `Homology` fonksiyonu @alg:shom-homology algoritmasını yürütür. @fig:cw-triangulation içindeki $7$ köşeli simit için sayılar $c = (7, 21, 14)$'tür. Ranklar $r_1 = 6$ ve $r_2 = 13$'tür ve bütün değişmez çarpanlar $1$'dir. @fig:shom-snf içindeki resim $D_1$'i ve onun Smith normal biçimini gösterir. Demek ki $b_0 = 7 - 6 = 1$, $b_1 = 21 - 6 - 13 = 2$ ve $b_2 = 14 - 13 = 1$'dir; bunlar, tek köşeli Delta kompleksi için bulunanlarla aynı $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$ gruplarıdır (@prop:shom-torus).

::: figure fig:shom-snf {fig=g5-shom-snf width=0.95}
$7$ köşeli simidin, köşeler için $7$ satırı ve ayrıtlar için $21$ sütunu olan $D_1$ sınır matrisi, @alg:shom-snf algoritmasından önce ve sonra. Koyu bir hücre $+1$, açık bir hücre $-1$'dir. $D_1$'in her sütununda bir $-1$ ve bir $+1$ vardır. Smith normal biçiminin köşegeninde altı tane $1$ elemanı vardır, dolayısıyla $r_1 = 6$'dır.
:::

Paketin testleri $6$ köşeli projektif düzlem üzerinde de çalışır. On üçgeni $\{0,1,2\}$, $\{0,2,3\}$, $\{0,3,4\}$, $\{0,4,5\}$, $\{0,1,5\}$, $\{1,2,4\}$, $\{2,3,5\}$, $\{1,3,4\}$, $\{2,4,5\}$, $\{1,3,5\}$'tir. Sayıları $(6, 15, 10)$'dur ve $r_1 = 5$ ve $r_2 = 10$'dur. $D_2$'nin değişmez çarpanları dokuz kez $1$ ve bir kez $2$'dir. Demek ki, iki üçgenli Delta kompleksinde olduğu gibi, $H_0 \cong \mathbb{Z}$, $H_1 \cong \mathbb{Z}/2$ ve $H_2 = 0$'dır.

::: check chk:shom-simplicial
1. $\partial [v_0, v_1, v_2, v_3]$'ü hesaplayın ve sınırının $0$ olduğunu elle kontrol edin.
2. $S^2$ üzerinde iki üçgenli bir Delta kompleksi yapısı verin. Kaç köşeye ve kaç ayrıta ihtiyacı vardır?
3. @prop:shom-rp2 önermesinde $c$'nin bir sınır olmadığını ama $2c$'nin bir sınır olduğunu gösterin.
:::
