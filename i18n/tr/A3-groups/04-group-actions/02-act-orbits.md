---
title: Yörüngeler ve sabitleyenler
source: content/A3-groups/04-group-actions/02-act-orbits.md
source_hash: "e9171b41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemi orijin etrafında çeyrek dönüşlerle döndürün ve bir ızgaranın noktalarını izleyin. $(2, 1)$ noktası $(-1, 2)$ noktasına, sonra $(-2, -1)$ noktasına, sonra $(1, -2)$ noktasına gider ve başa döner. Bu dört nokta $(2, 1)$ noktasının varabileceği yerlerdir ve ızgaranın 25 noktası böyle gruplara ayrılır (@fig:act-grid-orbits).

::: figure fig:act-grid-orbits {fig=a3-act-grid-orbits width=0.5}
Dört çeyrek dönüşten oluşan grubun, $|x|, |y| \leq 2$ olan 25 $(x, y)$ noktası üzerindeki etkisi. Aynı renkteki noktalar bir yörünge oluşturur. Orijin tek noktalı bir yörüngedir, diğer 24 nokta dörderli altı yörünge oluşturur. Kesikli kare, $(2, 1)$ noktasının yörüngesini birleştirir.
:::

## Yörüngeler

::: definition def:act-orbit (Yörünge)
$G$, $X$ üzerinde etki etsin ve $x \in X$ olsun. $x$'in **yörünge**si (orbit) şu kümedir:
$$ G \cdot x = \{ g \cdot x : g \in G \} $$
Bu küme, $G$'nin bir elemanının $x$'i götürdüğü noktalardan oluşur.
:::

::: lean def:act-orbit
:::

::: proposition prop:act-orbits-partition (Yörüngeler bir bölüntü oluşturur)
$G$, $X$ üzerinde etki etsin. Bir $g \in G$ için $y = g \cdot x$ olduğunda $x \sim y$ diyen bağıntı bir [[equivalence-relation|denklik bağıntısı]]dır ve sınıfları yörüngelerdir. Böylece yörüngeler $X$'in bir [[partition|bölüntü]]sünü oluşturur: her nokta tek bir yörüngede yer alır.
:::

::: proof
Bağıntı yansıyandır, çünkü $x = e \cdot x$. Simetriktir: $y = g \cdot x$ ise $x = g^{-1} \cdot y$. Geçişkendir: $y = g \cdot x$ ve $z = h \cdot y$ ise $z = (hg) \cdot x$. $x$'in sınıfı, bütün $g \cdot x$ noktalarının kümesidir, yani $G \cdot x$ yörüngesidir. Bir denklik bağıntısının sınıfları bir bölüntü oluşturur (@thm:equivalence-partition).
:::

::: lean prop:act-orbits-partition
:::

İspat, bir grubun her kuralını bir kez kullanır: yansıyan olması için birim eleman, simetrik olması için ters elemanlar, geçişken olması için çarpımlar. Bir alt grubun yan kümeleri özel bir durumdur. $H$ alt grubu $G$ üzerinde $h \cdot x = xh^{-1}$ ile etki eder (@pit:act-right-multiplication) ve $x$'in yörüngesi $xH$ sol yan kümesidir. Böylece @prop:act-orbits-partition, @prop:cos-cosets-partition önermesini yeniden ispatlar.

## Sabitleyenler ve sabit noktalar

::: definition def:act-stabilizer (Sabitleyen)
$G$, $X$ üzerinde etki etsin ve $x \in X$ olsun. $x$'in **sabitleyen**i (stabilizer) şu kümedir:
$$ G_x = \{ g \in G : g \cdot x = x \} $$
Bu küme, $x$'i sabit bırakan elemanlardan oluşur.
:::

::: lean def:act-stabilizer
:::

::: proposition prop:act-stabilizer-subgroup (Sabitleyenler alt gruptur)
$G$, $X$ üzerinde etki etsin. O zaman:

1. her $G_x$ sabitleyeni $G$'nin bir alt grubudur;
2. $g \in G$ için $g \cdot x$ noktasının sabitleyeni $g G_x g^{-1}$'dir.
:::

::: proof
1. $e \cdot x = x$ olduğundan $e \in G_x$. $g, h \in G_x$ ise $(gh) \cdot x = g \cdot (h \cdot x) = g \cdot x = x$ ve $g^{-1} \cdot x = g^{-1} \cdot (g \cdot x) = x$. Böylece @prop:cos-subgroup-test gereğince $G_x$ bir alt gruptur.
2. Bu maddenin ispatı @exr:act-stabilizer-conjugate alıştırmasına bırakılmıştır.
:::

::: lean prop:act-stabilizer-subgroup
:::

Demek ki aynı yörüngedeki noktaların sabitleyenleri eşleniktir. Farklı yörüngelerdeki noktaların sabitleyenleri, sonraki örneklerin gösterdiği gibi, farklı gruplar olabilir.

::: definition def:act-fixed-points (Sabit noktalar ve geçişli etkiler)
$G$, $X$ üzerinde etki etsin.

1. $g \in G$ için $g$'nin **sabit noktalar kümesi** (fixed-point set) $X^g = \{ x \in X : g \cdot x = x \}$ kümesidir. $G$'nin her elemanının sabit bıraktığı noktaların kümesi $X^G$'dir.
2. Yalnızca bir yörünge varsa, yani her $x, y \in X$ için $g \cdot x = y$ olan bir $g \in G$ varsa, etkiye **geçişli** (transitive) denir.
:::

::: lean def:act-fixed-points
:::

Bir $x$ noktası, ancak ve ancak yörüngesi $\{x\}$ ise, yani $G_x = G$ ise $X^G$ içinde yer alır. Etkinin çekirdeği, bütün sabitleyenlerin kesişimidir.

::: example ex:act-orbit-examples (Yörüngeler ve sabitleyenler)
1. Izgara üzerindeki çeyrek dönüşler (@fig:act-grid-orbits): yörüngelerin 1 ya da 4 noktası vardır. Orijinin sabitleyeni bütün gruptur, diğer her noktanın sabitleyeni $\{e\}$'dir. Yarım dönüşün sabit noktalar kümesi orijindir.
2. $S_n$'nin $\{1, \dots, n\}$ üzerindeki etkisi geçişlidir. $n$'in sabitleyeni, $n$'i sabit bırakan permütasyonların kümesidir, yani $S_{n - 1}$'in bir kopyasıdır.
3. $S_5$'in $\langle (1\ 2), (3\ 4\ 5) \rangle$ alt grubunun $\{1, \dots, 5\}$ üzerinde $\{1, 2\}$ ve $\{3, 4, 5\}$ olmak üzere iki yörüngesi vardır.
4. $\mathrm{GL}_n(\mathbb{R})$'nin $\mathbb{R}^n$ üzerindeki etkisinin iki yörüngesi vardır: $\{\mathbf{0}\}$ ve sıfırdan farklı bütün vektörlerin kümesi. Çünkü sıfırdan farklı her vektör, tersinir bir matrisin ilk sütunudur. $\mathbf{e}_1$'in sabitleyeni, ilk sütunu $\mathbf{e}_1$ olan tersinir matrislerin kümesidir.
5. $G$'nin kendi üzerinde soldan çarpmayla etkisi geçişlidir, çünkü $(yx^{-1}) \cdot x = y$. Her sabitleyen $\{e\}$'dir, çünkü $gx = x$ eşitliği $g = e$ verir.
6. $G$'nin $H$'nin sol yan kümeleri üzerindeki etkisi geçişlidir, çünkü $(ba^{-1}) \cdot aH = bH$. $H$ yan kümesinin sabitleyeni $H$'nin kendisidir, $aH$ yan kümesinin sabitleyeni $aHa^{-1}$'dir.
7. $G$'nin kendi üzerinde eşlemeyle etkisi: $x$'in yörüngesi eşleniklerinin kümesidir, $x$'in sabitleyeni $gx = xg$ olan $g$'lerin kümesidir. Sabit noktalar merkezin elemanlarıdır. @sec:act-class-equation bu etkiyi inceler.
:::

## Yörüngeler için bir program

Bazı permütasyonların ürettiği grup altında $x$'in yörüngesini bulmak için grubu listelememiz gerekmez. $x$'ten başlarız ve yeni nokta çıkmayana kadar üreteçleri uygularız. Grubun her elemanı, üreteçlerden ve onların terslerinden oluşan bir kelimedir (@prop:cos-words). Sonlu bir grupta $s$'nin tersi, $m$, $s$'nin mertebesi olmak üzere $s^{m - 1}$ kuvvetidir. Bu yüzden üreteçlerle yazılan kelimeler her $g \cdot x$ noktasına ulaşır ve arama bütün yörüngeyi bulur. Yol boyunca her yeni nokta için ona ulaşan üreteci ve geldiği noktayı kaydederiz. Bu kayıt Schreier vektörüdür.

::: algorithm alg:act-orbit (Yörünge ve Schreier vektörü)
Girdi: $X$'in bir permütasyon grubunun $s_1, \dots, s_k$ üreteçleri ve bir $x$ noktası. Çıktı: $G \cdot x$ yörüngesi ve bu yörüngenin $x$'ten farklı her $y$ noktası için, $s_{\mathrm{gen}(y)}(\mathrm{from}(y)) = y$ olacak biçimde bir $\mathrm{gen}(y)$ üreteç indeksi ve bir $\mathrm{from}(y)$ noktası.

1. $x$'i $O$ listesine koyun ve görüldü diye işaretleyin.
2. $O$'nun noktalarını sırayla alın. Her $s_j$ üreteci için:
   | $z = s_j(y)$ görülmediyse, onu görüldü diye işaretleyin, $\mathrm{gen}(z) = j$ ve $\mathrm{from}(z) = y$ yazın ve $z$'yi $O$'nun sonuna ekleyin.
3. $O$'nun her noktası alındığında durun. $O$'yu döndürün.
:::

```go file=examples/A3/orbit/orbit.go region=orbit
seen := make([]bool, n)
seen[x] = true
orbit = []int{x}
for next := 0; next < len(orbit); next++ {
    y := orbit[next]
    for k, s := range gens {
        z := s[y] // the generator s moves y to z
        if !seen[z] {
            seen[z] = true
            gen[z], from[z] = k, y
            orbit = append(orbit, z)
        }
    }
}
```

Program, grup ne kadar büyük olursa olsun en çok $k|X|$ adım yapar. Schreier vektörü, yörüngenin her $y$ noktası için $u_y \cdot x = y$ olan bir $u_y$ grup elemanı verir: $y$'den $x$'e kadar $\mathrm{from}$ zincirini geri izleyin ve yoldaki üreteçleri çarpın. Paketin `Transversal` fonksiyonu bunu yapar. Bölüm 6, sabitleyenin üreteçlerini bulmak için bu elemanları kullanır. Bu, bir permütasyon grubunun mertebesini bulan Schreier-Sims yönteminin ilk adımıdır.

::: check chk:act-orbits
1. $\langle (1\ 3)(2\ 4\ 5) \rangle$ grubunun $\{1, \dots, 6\}$ üzerindeki yörüngelerini bulun.
2. $D_4$'ün bir karenin köşeleri üzerindeki etkisinde 1. köşenin ve 2. köşenin sabitleyenini bulun ve @prop:act-stabilizer-subgroup önermesinin 2. maddesini $g = r$ ile kontrol edin.
3. $D_4$'ün köşeler üzerindeki etkisi geçişli mi? $\langle r^2 \rangle$'nin etkisi geçişli mi?
:::
