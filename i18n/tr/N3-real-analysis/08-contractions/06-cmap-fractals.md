---
title: Yinelenen fonksiyon sistemleri
source: content/N3-real-analysis/08-contractions/06-cmap-fractals.md
source_hash: "832e4973"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4'teki Cantor kümesi, her biri üçte bir büyüklüğünde kendisinin iki kopyasından oluşur. Başka birçok küme de kendisinin daha küçük kopyalarının birleşimidir ve büzülme ilkesi bunların hepsini kurar. Uzayın noktaları artık kümelerdir, bu yüzden önce kümeler arasında bir uzaklığa ihtiyacımız var.

## Hausdorff uzaklığı

$(X, d)$ bir metrik uzay olsun ve $\mathcal{K}(X)$, $X$'in boş olmayan kompakt alt kümelerinin kümesi olsun. $A \subseteq X$ ve $\varepsilon \ge 0$ için $A_\varepsilon = \{ x \in X : d(x, A) \le \varepsilon \}$ kümesi, $A$'ya uzaklığı en çok $\varepsilon$ olan noktaların kümesidir. Burada $d(x, A)$, bir noktanın bir kümeye uzaklığıdır (@def:ms-distance-to-set).

::: definition def:cmap-hausdorff-distance (Hausdorff uzaklığı)
$A, B \in \mathcal{K}(X)$ kümelerinin **Hausdorff uzaklığı** (Hausdorff distance) şu sayıdır:
$$ d_H(A, B) = \max \Big( \sup_{a \in A} d(a, B), \ \sup_{b \in B} d(b, A) \Big) . $$
:::

::: lean def:cmap-hausdorff-distance
:::

Yani $d_H(A, B) \le \varepsilon$ eşitsizliği ancak ve ancak $A \subseteq B_\varepsilon$ ve $B \subseteq A_\varepsilon$ ise geçerlidir. Her küme ötekine yakın durmalıdır, tek bir kapsama yetmez. @fig:cmap-hausdorff-distance içinde daire doğru parçasına yakındır, ama doğru parçasının bir ucu daireden uzaktır.

::: figure fig:cmap-hausdorff-distance {fig=n3-cmap-hausdorff-distance width=0.7}
Birim daire $A$ ve $(-0.8, 0)$ noktasından $(2.8, 0)$ noktasına giden doğru parçası $B$, $\varepsilon = 1.1$ için $A_\varepsilon$ ve $B_\varepsilon$ komşulukları ile birlikte. $B_\varepsilon$ kümesi $A$'yı içerir, $A_\varepsilon$ ise $B$'nin sağ kısmını içermez, bu yüzden $d_H(A, B) > 1.1$ olur. Uzaklık $1.8$'dir: bu, $B$'nin sağ ucundan $A$'nın ona en yakın noktasına çizilen kesikli doğru parçasının uzunluğudur.
:::

::: proposition prop:cmap-hausdorff-metric (Hausdorff uzaklığı bir metriktir)
Hausdorff uzaklığı, $\mathcal{K}(X)$ üzerinde bir metriktir.
:::

::: proof
Kompakt kümeler sınırlıdır (@prop:cpt-closed-bounded), bu yüzden $d_H(A, B)$ sonludur. Biçimi gereğince simetriktir. $d_H(A, B) = 0$ ise her $a \in A$ için $d(a, B) = 0$ olur. Yani $a$, $B$'nin kapanışında, yani $B$'de yer alır. Aynı biçimde $B \subseteq A$ olur, dolayısıyla $A = B$ bulunur.

Üçgen eşitsizliği için $A, B, C \in \mathcal{K}(X)$ ve $a \in A$ alalım. @cor:mcont-nearest-point gereğince $d(a, b) = d(a, B)$ olan bir $b \in B$ vardır. O zaman şu olur:
$$ d(a, C) \le d(a, b) + d(b, C) \le d_H(A, B) + d_H(B, C) . $$
$c \in C$ için $d(c, A)$ sınırı, $A$ ile $C$'nin rolleri değiştirilerek aynı biçimde elde edilir.
:::

::: lean prop:cmap-hausdorff-metric
:::

::: example ex:cmap-hausdorff-cantor (Cantor kümesinin aşamaları)
$C_n$, Cantor kümesi $C$'nin aşamaları olsun (@def:cpt-cantor-set). $C_n$'nin her noktası, $C_n$'nin uzunluğu $3^{-n}$ olan ve uç noktaları $C$'de bulunan bir aralığında yer alır, bu yüzden $d(x, C) \le \tfrac12 3^{-n}$ olur. $C \subseteq C_n$ olduğundan $d_H(C_n, C) \le \tfrac12 3^{-n}$ çıkar ve $\mathcal{K}(\mathbb{R})$ içinde $C_n \to C$ olur. Öte yandan her $n \ge 1$ için $d_H(C_n, [0, 1]) = \tfrac16$'dir: $\tfrac12$ noktasının $C_n$'ye uzaklığı $\tfrac16$'dir ve $[0, 1]$'in hiçbir noktası $C_n$'den bundan daha uzak değildir.
:::

Hausdorff bu uzaklığı 1914 tarihli kitabında tanımladı [@hausdorff1914]. Ana özelliği, büzülme ilkesi için bize gereken özelliktir.

::: theorem thm:cmap-hausdorff-complete (Kompakt kümeler tam bir uzay oluşturur)
$X$ tam ise Hausdorff uzaklığıyla birlikte $\mathcal{K}(X)$ tamdır.
:::

::: proof
$(A_n)$, $\mathcal{K}(X)$ içinde bir Cauchy dizisi olsun. Yakınsak bir alt dizisi olan bir Cauchy dizisi, üçgen eşitsizliği gereğince aynı limite yakınsar. Bu yüzden bir alt diziye geçip her $k$ için $d_H(A_k, A_{k+1}) < 2^{-k}$ varsayabiliriz. O zaman $j > k$ için $d_H(A_k, A_j) < 2^{1-k}$ olur. Şunu tanımlayalım:
$$ A = \{ x \in X : d(x, A_k) \to 0 \text{ şu durumda: } k \to \infty \} . $$

*Adım 1: $A_k$'nin her noktası $A$'ya yakındır.* $x_k \in A_k$ olsun. $d(x_k, A_{k+1}) < 2^{-k}$ olduğundan $d(x_k, x_{k+1}) < 2^{-k}$ olan bir $x_{k+1} \in A_{k+1}$ vardır. Aynı biçimde devam edin. @prop:cmpl-geometric-steps gereğince $(x_j)_{j \ge k}$ bir Cauchy dizisidir ve $d(x_k, x) \le 2^{1-k}$ olan bir $x$ limiti vardır. $d(x, A_j) \le d(x, x_j) \to 0$ olduğundan $x$ noktası $A$'dadır. Yani $A$ boş değildir ve her $y \in A_k$ için $d(y, A) \le 2^{1-k}$ olur.

*Adım 2: $A$'nın her noktası $A_k$'ye yakındır.* $x \in A$ ve $j > k$ olsun. $x$'e en yakın $z \in A_j$ noktası için $d(z, A_k) \le d_H(A_j, A_k) < 2^{1-k}$ olduğundan $d(x, A_k) \le d(x, A_j) + 2^{1-k}$ olur. $j \to \infty$ alın: $d(x, A_k) \le 2^{1-k}$. Adım 1 ile birlikte, $A$'nın kompakt olduğunu bildiğimiz anda $d_H(A_k, A) \le 2^{1-k}$ olur.

*Adım 3: $A$ kompakttır.* $x \mapsto d(x, A_k)$ fonksiyonu, sabiti $1$ olan bir Lipschitz fonksiyonudur (@prop:ms-distance-to-set-lipschitz). $y_m \in A$ ve $y_m \to y$ olsun. Adım 2 gereğince $d(y, A_k) \le d(y, y_m) + d(y_m, A_k) \le d(y, y_m) + 2^{1-k}$ olur, dolayısıyla $d(y, A_k) \to 0$ ve $y \in A$ bulunur. Yani $A$ kapalıdır ve @thm:cmpl-closed-subspace gereğince tamdır. $\varepsilon > 0$ verilsin. $2^{1-k} < \varepsilon$ olan bir $k$ ve kompakt $A_k$ kümesinin sonlu bir $\varepsilon$-ağı $N$ alın. Adım 2 gereğince $A$'nın her noktasının $A_k$'ye uzaklığı en çok $2^{1-k}$'dir, dolayısıyla $N$'ye uzaklığı en çok $2\varepsilon$'dur. Yani $A$ tümüyle sınırlıdır ve @cor:cpt-closed-totally-bounded gereğince kompakttır. Adım 1 ve 2 gereğince $d_H(A_k, A) \le 2^{1-k} \to 0$ olur.
:::

::: lean thm:cmap-hausdorff-complete
:::

## Yinelenen fonksiyon sistemleri

::: definition def:cmap-ifs (Yinelenen fonksiyon sistemi)
$X$ tam bir metrik uzay olsun. $X$ üzerinde bir **yinelenen fonksiyon sistemi** (iterated function system), $X$'in $f_1, \dots, f_m$ büzülmelerinden oluşan sonlu bir listedir. Hutchinson operatörü, bir $A \subseteq X$ kümesini şu kümeye götürür:
$$ H(A) = f_1(A) \cup f_2(A) \cup \cdots \cup f_m(A) . $$
:::

::: lean def:cmap-ifs
:::

::: theorem thm:cmap-hutchinson (Hutchinson teoremi)
$f_1, \dots, f_m$, tam bir $X$ metrik uzayı üzerinde, büzülme sabitleri $L_1, \dots, L_m$ olan bir yinelenen fonksiyon sistemi olsun ve $L = \max_i L_i$ olsun. O zaman $H$, $\mathcal{K}(X)$'i kendi içine götürür ve şu eşitsizlik geçerlidir:
$$ d_H(H(A), H(B)) \le L \, d_H(A, B) \qquad (A, B \in \mathcal{K}(X)) . $$
Dolayısıyla $H(F) = F$ olan tek bir boş olmayan kompakt $F$ kümesi vardır ve her $B \in \mathcal{K}(X)$ için Hausdorff uzaklığında $H^n(B) \to F$ olur.
:::

::: proof
@thm:mcont-compact-image gereğince her $f_i(A)$ kompakttır ve kompakt kümelerin sonlu birleşimi kompakttır. Yani $H(A) \in \mathcal{K}(X)$. $d_H(A, B) = r$ olsun ve $y \in H(A)$ alalım, örneğin $a \in A$ için $y = f_i(a)$ olsun. $d(a, b) \le r$ olan bir $b \in B$ vardır, o zaman $f_i(b) \in H(B)$ için $d(y, f_i(b)) \le L_i r \le Lr$ olur. Yani $d(y, H(B)) \le Lr$. $A$ ile $B$ yer değiştirince de aynısı geçerlidir ve bu, sınırı ispatlar. Gerisi @thm:cmap-banach ve @thm:cmap-hausdorff-complete teoremlerinden çıkar.
:::

::: definition def:cmap-attractor (Çekici)
@thm:cmap-hutchinson içindeki $F$ kümesine yinelenen fonksiyon sisteminin **çekici**si (attractor) denir.
:::

$\mathbb{R}$ üzerinde $x/3$ ve $x/3 + \tfrac23$ dönüşümlerinin çekicisi Cantor kümesidir (@exr:cmap-cantor-ifs). Bir üçgenin $v_1, v_2, v_3$ köşeleri için düzlemin $f_i(x) = \tfrac12 (x + v_i)$ biçimindeki üç dönüşümünün çekicisi Sierpiński üçgenidir. Teorem, yinelemeye boş olmayan herhangi bir kompakt kümeden başlamamıza izin verir. @fig:cmap-sierpinski, üçgenin içinde bile olmayan bir kareden başlıyor.

::: figure fig:cmap-sierpinski {fig=n3-cmap-sierpinski width=1}
Bir üçgenin $v_i$ köşeleri için $x \mapsto \tfrac12 (x + v_i)$ biçimindeki üç dönüşümle, $B$ karesinden başlayarak elde edilen $B$, $H(B)$, $H^2(B)$, $H^3(B)$ ve $H^5(B)$ kümeleri. Her adım, her kopyayı yarı büyüklükte üç kopyayla değiştirir. Başlangıç ne olursa olsun, kümeler Hausdorff uzaklığında Sierpiński üçgenine yakınsar.
:::

Düzlemin $x \mapsto Ax + b$ biçimindeki afin dönüşümleri birçok şekil verir. Böyle bir dönüşümün sabiti, Öklid normuna göre $A$ matrisinin $\lVert A \rVert$ normudur. Sabitleri $0.16$, $0.85$, $0.34$ ve $0.38$ olan dört afin dönüşüm, @fig:cmap-fern içindeki Barnsley eğrelti otunu verir [@barnsley1993]. En büyük dönüşüm, bütün eğrelti otunu en alttaki yaprak çifti çıkarılmış eğrelti otunun üzerine götürür. Büyüklüğü yaklaşık $0.35$ olan iki dönüşüm eğrelti otunu bu iki yaprağın üzerine götürür, sonuncusu ise onu sapın üzerine yassılaştırır.

::: figure fig:cmap-fern {fig=n3-cmap-fern width=0.45}
Barnsley'nin dört afin dönüşümünün çekicisi. Her biri küçük bir kareyi işaretleyen $50\,000$ noktayla kaos oyunu kullanılarak çizilmiştir. Bütün eğrelti otu, her yaprak ve bir yaprağın her küçük yaprağı birbirinin kopyasıdır.
:::

## Bir çekiciyi çizmek

Bir çekiciyi iki algoritma çizer. Birincisi tek bir noktayı izler ve her adımda rastgele seçilen bir dönüşümü uygular.

::: algorithm alg:cmap-chaos-game (Kaos oyunu)
1. girdi: $p_1, \dots, p_m > 0$ olasılıklarıyla $f_1, \dots, f_m$ büzülmeleri, bir $x_0$ noktası ve $N$ ile $s$ sayıları
2. $k = 1, \dots, N + s$ için:
3. | $p_i$ olasılığıyla rastgele bir $i$ indeksi seçin
4. | $x_k = f_i(x_{k-1})$ olsun
5. $x_{s+1}, \dots, x_{s+N}$ noktalarını döndürün
:::

```go file=examples/N3/ifs/ifs.go region=chaos
i := s.pick(rng)
x = s.Maps[i].Apply(x)
if k > skip {
    out = append(out, x)
}
```

Her nokta $F$ çekicisine yaklaşır. $f_i(F) \subseteq F$ olduğundan şu eşitsizlik geçerlidir:
$$ d(f_i(x), F) \le d \big( f_i(x), f_i(F) \big) \le L \, d(x, F) , $$
Bunun nedeni, $F$'nin $x$'e en yakın noktasının görüntüsünün $f_i(F)$ içinde olmasıdır. Yani $d(x_k, F) \le L^k d(x_0, F)$ olur ve ilk $s$ adımdan sonra noktaların $F$'ye uzaklığı bir pikselden azdır. Noktaların $F$'yi doldurması bir olasılık teoremidir: $1$ olasılıkla noktalar $F$'nin her noktasına yaklaşır. @fig:cmap-chaos-game, Sierpiński üçgeni için ilk bin noktayı gösteriyor. Bu rastgele yinelemeyi Barnsley ve Demko ortaya koydu [@barnsleydemko1985].

::: figure fig:cmap-chaos-game {fig=n3-cmap-chaos-game width=0.55}
Üçgenin dışındaki bir başlangıç noktasından Sierpiński üçgeni için kaos oyununun ilk $1000$ noktası. Kesikli çizgiyle birleştirilen ilk birkaç nokta üçgene yaklaşır ve ona olan uzaklığını her adımda yarıya indirir. Sonraki noktalar bütün üçgene yayılır.
:::

İkinci algoritma, Hutchinson operatörünü bir piksel kümesi üzerinde yineler.

::: algorithm alg:cmap-set-iteration (Kümelerin yinelenmesi)
1. girdi: $f_1, \dots, f_m$ büzülmeleri, piksellere bölünmüş bir pencere ve bir $S_0$ piksel kümesi
2. $n = 0, 1, 2, \dots$ için:
3. | $S_{n+1}$, bir $i$ indeksi ve $S_n$'nin bir pikselinin $c$ merkezi için $f_i(c)$ noktasını içeren piksellerin kümesi olsun
4. | $S_{n+1} = S_n$ ise durun ve $S_{n+1}$'i döndürün
:::

```go file=examples/N3/ifs/ifs.go region=sets
for j := 0; j < g.NY; j++ {
    for i := 0; i < g.NX; i++ {
        if !g.On[j*g.NX+i] {
            continue
        }
        c := g.Centre(i, j)
        for _, f := range s.Maps {
            next.Mark(f.Apply(c))
        }
    }
}
```

$\delta$, bir pikselin köşegeninin yarısı olsun ve bir piksel kümesini merkezlerinin kümesiyle özdeşleştirelim. Adım 3, $H(S_n)$ kümesini hesaplar ve her noktayı en çok $\delta$ kadar kaydırır, bu yüzden $d_H(S_{n+1}, H(S_n)) \le \delta$ olur. Üçgen eşitsizliği ve @thm:cmap-hutchinson gereğince şu olur:
$$ d_H(S_{n+1}, F) \le \delta + L \, d_H(S_n, F) , \qquad \text{yani} \qquad d_H(S_n, F) \le L^n d_H(S_0, F) + \frac{\delta}{1 - L} . $$
Kümelerin yinelenmesi, her adımda $\delta$ hatayla hesaplanan bir büzülmedir ve hatalar en çok $\delta/(1 - L)$ kadar toplanır. Testler, $(0, 0)$, $(1, 0)$ ve $(0, 1)$ köşeli Sierpiński üçgenini $2^k \times 2^k$ piksellik bir ızgara üzerinde kullanır. Yinelemenin, $i$ ve $j$ sayılarının ikili yazılışında ortak $1$ basamağı bulunmayan $3^k$ adet $(i, j)$ pikselinde durduğunu kontrol ederler. $k = 8$ için yineleme $9$ adım sonra durur.

::: check chk:cmap-fractals
1. $\mathbb{R}$ içinde $d_H(\{ 0 \}, [0, 1])$ ve $d_H([0, 1], [0, 2])$ değerlerini bulun.
2. $\mathbb{R}$ üzerinde $f_1(x) = x/2$, $f_2(x) = x/2 + \tfrac12$ sisteminin çekicisini bulun.
3. Sierpiński üçgeninin üç dönüşümünün sabit noktalarını bulun ve bunların çekicide yer aldığını gösterin.
:::
