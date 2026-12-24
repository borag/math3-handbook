---
title: Mod 2 derece ve Brouwer teoremi
source: content/G4-manifolds/04-partitions-whitney/07-pou-degree-mod-2.md
source_hash: "3711d9d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çemberin $z \mapsto z^3$ dönüşümü, karmaşık gösterimde, çemberi üç kez örter. Her noktanın üç ters görüntüsü vardır ve yakındaki bir dönüşümün her regüler değerinin tek sayıda ters görüntüsü vardır. Bu kısım, ters görüntü sayısının paritesinin pürüzsüz homotopinin bir değişmezi olduğunu gösterir. Bu değişmezle, bir kürenin birim dönüşümünün sabit bir dönüşüme homotop olmadığını ve kapalı bir yuvarın kendisine giden her sürekli dönüşümünün bir sabit noktası olduğunu ispatlar.

## Bir boyutlu kompakt manifoldlar

Parite argümanı eğriler hakkında bir olguya dayanır: kompakt bir eğrinin uç sayısı çifttir.

::: proposition prop:pou-one-manifolds (Kompakt 1-manifoldlar) {lean="none: the proof is long and is left to a later pass"}
Sınırı olan her kompakt bağlantılı pürüzsüz $1$-manifold, $S^1$ çemberine ya da $[0, 1]$ aralığına difeomorftur. Bu yüzden sınırı olan her kompakt pürüzsüz $1$-manifoldun sınırı çift sayıda noktadan oluşur.
:::

::: proof
Üç adımda bir taslak veriyoruz; ayrıntılar [@milnor1965, Ek] içindedir.

1. @sec:pou-uses içindeki gibi bir birimin ayrışımıyla, her teğet doğru üzerine noktaya pürüzsüz bağlı bir iç çarpım koyun. O zaman her noktanın yay uzunluğuyla bir parametrizasyonu vardır: bir aralıktan, $\lVert \gamma' \rVert = 1$ olan ve açık bir küme üzerine difeomorfizma olan bir $\gamma$ dönüşümü.
2. Görüntüleri kesişen iki yay uzunluğu parametrizasyonu karşılaştırılabilir. Parametrelerde, ikisinin uyuştuğu küme bir ya da iki aralıktır ve her birinde parametreler bir öteleme ya da bir yansımayla farklılaşır. Tek aralık ise iki parametrizasyon daha uzun bir aralıkta birleşir. İki aralık ise görüntülerin birleşimi bir çemberdir.
3. Genişletilemeyen bir yay uzunluğu parametrizasyonu alın. Çember ortaya çıkmıyorsa, kompaktlıktan dolayı uzunluğu sonludur ve iki ucunun her biri manifoldun bir sınır noktasına yakınsar. Yani manifold, iki sınır noktalı bir yaydır.

İkinci ifade şuradan çıkar: kompakt bir manifoldun sonlu sayıda bileşeni vardır ve her birinin $0$ ya da $2$ sınır noktası vardır.
:::

## Ters görüntüleri saymak

Bundan sonra $M$ ve $N$ aynı $n$ boyutlu pürüzsüz manifoldlardır; $M$ kompakttır ve sınırı yoktur, $F \colon M \to N$ pürüzsüzdür.

::: lemma lem:pou-stack (Kayıt yığını) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
$y$, $F$'nin bir regüler değeri olsun. O zaman $F^{-1}(y)$ sonludur, bu küme $\{ p_1, \dots, p_k \}$ olsun; ayrıca $y$'nin öyle bir açık komşuluğu $V$ vardır ki $F^{-1}(V)$, her biri $F$ ile $V$ üzerine difeomorf olarak gönderilen açık $U_1, \dots, U_k$ kümelerinin ayrık birleşimidir. Özellikle $V$'nin her noktası tam olarak $k$ ters görüntüsü olan bir regüler değerdir.
:::

::: proof
Her $p \in F^{-1}(y)$ noktasında $dF_p$ örtendir, dolayısıyla $n$ boyutlu uzaylar arasında bir izomorfizmadır. Ters fonksiyon teoremine (@thm:tgt-inverse-function) göre $F$, $p$'nin açık bir komşuluğunu $y$'nin açık bir komşuluğu üzerine difeomorf olarak gönderir. Özellikle $p$, kendi yakınındaki tek $F^{-1}(y)$ noktasıdır. Yani $F^{-1}(y)$, noktaları yalıtılmış olan ve kompakt $M$ uzayının kapalı bir alt kümesi olan bir kümedir ve sonludur. $p_i$ noktalarının ikişer ikişer ayrık ve $V_i$ üzerine gönderilen $U'_i$ komşuluklarını alın. $F(M \setminus \bigcup_i U'_i)$ kümesi kompakttır ve $y$'yi içermez. $V$, $V_i$ kümelerinin bu kompakt kümenin tümleyeniyle kesişimi olsun ve $U_i = U'_i \cap F^{-1}(V)$ alın.
:::

Yani $\# F^{-1}(y)$ sayısı regüler değerler üzerinde yerel olarak sabittir. Bir kritik değerde değişebilir. $S^1$ çemberinin $(x, y) \mapsto y$ yüksekliği için ters görüntü sayısı, $\pm 1$ kritik değerleri arasında $2$, dışında $0$'dır. Yani her kritik değerde $2$ sıçrar. Parite değişmez ve sonraki lemma nedenini gösterir.

::: lemma lem:pou-homotopy-count (Paritenin homotopi değişmezliği) {lean="none: the proof needs the classification of compact 1-manifolds, which this library has not stated yet"}
$F, G \colon M \to N$ pürüzsüz homotop olsun ve $y$ ikisinin de regüler değeri olsun. O zaman $\# F^{-1}(y) \equiv \# G^{-1}(y) \pmod 2$.
:::

::: proof
@sec:pou-transversality içindeki gibi, $t \le 1/3$ için $F$'ye, $t \ge 2/3$ için $G$'ye eşit olan, $F$'den $G$'ye pürüzsüz bir $H \colon M \times \mathbb{R} \to N$ homotopisi alın. @lem:pou-stack gereğince $y$'nin, $F$ ve $G$'nin regüler değerlerinden oluşan ve her iki sayının da sabit olduğu bir $V$ komşuluğu vardır. @thm:pou-sard gereğince $V$, $H$'nin bir regüler değeri $z$'yi içerir. Böylece $y$ yerine $z$ alabiliriz ve $y$'nin $H$'nin de regüler değeri olduğunu varsayabiliriz.

O zaman $H^{-1}(y)$, $M \times \mathbb{R}$ içinde $1$ boyutlu gömülü bir altmanifolddur (@thm:sie-regular-level-set) ve kapalı bir alt kümedir. $t < 1/3$ için $F^{-1}(y) \times (-\infty, 1/3)$ kümesidir, yani sonlu sayıda düşey doğrunun birleşimidir; $t > 2/3$ için $G^{-1}(y) \times (2/3, \infty)$ kümesidir. Bu yüzden $W = H^{-1}(y) \cap \big( M \times [0, 1] \big)$ parçası sınırı olan kompakt bir $1$-manifolddur ve sınırı şu kümedir:
$$ \partial W = \big( F^{-1}(y) \times \{ 0 \} \big) \cup \big( G^{-1}(y) \times \{ 1 \} \big) . $$
@prop:pou-one-manifolds gereğince bu kümenin nokta sayısı çifttir.
:::

İspat ters görüntüleri eşler: $W$'nin her yayı bunlardan ikisini birleştirir; ikisi de altta, ikisi de üstte ya da biri altta, biri üstte. Geri dönen yaylar, sayının $2$ değiştiği yerlerdir.

Bir dönüşümün iki regüler değerini karşılaştırmak için birini ötekine bir difeomorfizmayla taşırız.

::: lemma lem:pou-homogeneity (Homojenlik) {lean="none: this library has not stated it yet"}
$N$ bağlantılı pürüzsüz bir manifold ve $y, z \in N$ olsun. O zaman birim dönüşüme pürüzsüz homotop, $\phi(y) = z$ olan bir $\phi \colon N \to N$ difeomorfizması vardır.
:::

::: proof
Böyle bir $\phi$ varsa $y$ ile $z$'ye ilişkili deyin. Difeomorfizmaların bileşkesi ve tersleri sayesinde bu bir denklik bağıntısıdır. Her sınıfın açık olduğunu göstereceğiz; o zaman her sınıf, öteki sınıfların tümleyeni olarak aynı zamanda kapalıdır ve $N$ bağlantılı olduğundan tek sınıf vardır.

$y \in N$ olsun ve $y$ merkezli, görüntüsü $B_3$ yuvarını içeren bir harita alın. $\beta = b_{1,2}$, @eq:pou-bump-rn içindeki tümsek fonksiyonu ve $L$, $\lVert \nabla \beta \rVert$ için bir sınır olsun. $\lVert \mathbf{v} \rVert < \min(1, 1/L)$ ve $s \in [0, 1]$ için $\phi_s(\mathbf{x}) = \mathbf{x} + s \beta(\mathbf{x}) \mathbf{v}$ olsun. O zaman $\phi_s$, $B_2$ dışında birim dönüşümdür ve $\phi_1(\mathbf{0}) = \mathbf{v}$ olur.

Her $\phi_s$ birebirdir: $\phi_s(\mathbf{x}) = \phi_s(\mathbf{x}')$ ise $\lVert \mathbf{x} - \mathbf{x}' \rVert = s \lvert \beta(\mathbf{x}) - \beta(\mathbf{x}') \rvert \lVert \mathbf{v} \rVert \le L \lVert \mathbf{v} \rVert \lVert \mathbf{x} - \mathbf{x}' \rVert$ olur ve bu $\mathbf{x} = \mathbf{x}'$ demektir. Jacobi determinantı $1 + s \nabla\beta(\mathbf{x}) \cdot \mathbf{v} > 0$ olduğundan yerel difeomorfizmadır. $\beta(\mathbf{x}) \le L(2 - \lVert \mathbf{x} \rVert)$ olduğundan $B_2$'yi $B_2$ içine gönderir ve $B_2$'nin görüntüsü bağlantılı $B_2$ kümesinde hem açık hem kapalıdır. Yani $\phi_s$, $\mathbb{R}^n$'nin bir difeomorfizmasıdır. Harita ile $N$'ye taşınan ve birim dönüşümle genişletilen $\phi_1$, $y$'yi koordinatları $\mathbf{v}$ olan noktaya götüren, $N$'nin bir difeomorfizmasıdır. @eq:pou-step ile verilen $h$ basamağıyla $(p, t) \mapsto \phi_{h(t)}(p)$ dönüşümü, birim dönüşümden $\phi_1$'e pürüzsüz bir homotopidir. Yani $y$'ye yakın bütün noktalar $y$ ile ilişkilidir.
:::

## Mod 2 derece

::: theorem thm:pou-mod2-degree (Mod 2 derece iyi tanımlıdır) {lean="none: the proof needs Sard's theorem for manifolds, which Mathlib does not have"}
$M$ sınırı olmayan kompakt pürüzsüz bir $n$-manifold, $N$ bağlantılı pürüzsüz bir $n$-manifold ve $F \colon M \to N$ pürüzsüz olsun. O zaman $\# F^{-1}(y)$ sayısının paritesi, $F$'nin bütün regüler değerleri $y$ için aynıdır. $G$, $F$'ye pürüzsüz homotop ise $G$ de aynı pariteyi verir.
:::

::: proof
$y$ ve $z$, $F$'nin regüler değerleri olsun. @lem:pou-homogeneity içindeki gibi $\phi(y) = z$ olan bir $\phi$ alın. $K$, $N$'nin birim dönüşümünden $\phi$'ye pürüzsüz bir homotopi ise $(p, t) \mapsto K\big( F(p), t \big)$, $F$'den $\phi \circ F$'ye pürüzsüz bir homotopidir. $z$'nin $\phi \circ F$ altındaki ters görüntüsü $F^{-1}(y)$'dir ve $\phi$ difeomorfizma olduğundan $z$, $\phi \circ F$'nin bir regüler değeridir. @lem:pou-homotopy-count, $F$ ve $\phi \circ F$ için $z$ değerinde uygulanınca şu bulunur:
$$ \# F^{-1}(z) \equiv \# (\phi \circ F)^{-1}(z) = \# F^{-1}(y) \pmod 2 . $$
İkinci ifade için hem $F$ hem $G$ için regüler olan bir $y$ değeri alın; iki sıfır ölçülü kümenin birleşimi sıfır ölçülü olduğundan @thm:pou-sard gereğince böyle bir değer vardır. O zaman @lem:pou-homotopy-count uygulanır.
:::

::: definition def:pou-mod2-degree (Mod 2 derece) {lean="none: this library has no degree modulo 2 yet"}
@thm:pou-mod2-degree durumunda, $F$'nin her $y$ regüler değeri için $\deg_2 F \equiv \# F^{-1}(y) \pmod 2$ koşulunu sağlayan $\deg_2 F \in \{ 0, 1 \}$ sayısına $F$'nin **mod 2 derece**si (degree modulo 2) denir.
:::

$n \ge 1$ için bazı örnekler:

1. $M$ kompakt ve bağlantılı iken $M$'nin birim dönüşümü için $\deg_2 = 1$ olur: her nokta, tek bir ters görüntüsü olan bir regüler değerdir.
2. Sabit bir $F = c$ dönüşümü için $\deg_2 F = 0$ olur: her $y \ne c$ noktası ters görüntüsü olmayan bir regüler değerdir.
3. $S^1$'in $z \mapsto z^k$ dönüşümü için $\deg_2 = k \bmod 2$ olur: her noktanın $\lvert k \rvert$ ters görüntüsü vardır ve $k \ne 0$ için hepsi regülerdir.
4. $S^2 \to \mathbb{R}P^2$ bölüm dönüşümü için $\deg_2 = 0$ olur: her noktanın iki ters görüntüsü vardır.

Birinci ve ikinci örnekler gereğince pozitif boyutlu kompakt bağlantılı bir manifoldun birim dönüşümü sabit bir dönüşüme pürüzsüz homotop değildir.

$F \colon S^1 \to S^1$ dönüşümü için sayım inceltilebilir. Regüler bir $p$ noktasında $dF_p$ çemberin yönünü ya korur ya tersine çevirir; buna göre $+1$ ya da $-1$ sayın. $F^{-1}(y)$'nin işaretli sayısı $y$ regüler değerine bağlı değildir ve bu sayı, $F$'nin çemberi kendi etrafına kaç kez doladığını veren tam sayı derecesidir. Bölüm 10 bunu her boyuttan yönlendirilmiş manifoldlar arasındaki dönüşümler için tanımlar. @fig:pou-degree, kıvrımları olan $1$ dereceli bir dönüşümü gösteriyor.

::: figure fig:pou-degree {fig=g4-pou-degree width=1.0}
İki kez geri kıvrılan $1$ dereceli bir $F \colon S^1 \to S^1$ dönüşümü; $\theta \in [0, 2\pi]$ üzerinde $F(\theta) = \theta + 1.6 \sin 2\theta$ açısı olarak çizilmiştir. $F$'nin değerleri $[0, 2\pi]$ içinde kalır. (a) $y_1 = 3$ ve $y_2 = 1.5$ regüler değerlerinin yatay doğrularıyla grafik. Ters görüntüler işaretlidir: $F$ artarken dolu, azalırken boş. (b) Aynı ters görüntüler tanım çemberi üzerinde, $F'$ işaretleriyle: $y_1$'in $1$, $y_2$'nin $3$ ters görüntüsü vardır, ikisi de tek sayıdır ve iki işaretli sayı da $1$'dir.
:::

::: algorithm alg:pou-degree (Çember dönüşümünün derecesi)
Girdi: açılar üzerinde verilen pürüzsüz bir $F$ çember dönüşümü, bir $y$ değeri ve örnek noktaların sayısı $m$.

1. $i = 0, \dots, m$ için $\theta_i = 2\pi i/m$ ve $d_i = F(\theta_i) - y$ alın; $d_i$ değerini $(-\pi, \pi]$ aralığına indirin.
2. $d_i$ ve $d_{i+1}$ zıt işaretli ve $\lvert d_{i+1} - d_i \rvert < \pi$ olan her $i < m$ için $[\theta_i, \theta_{i+1}]$ içinde bir ters görüntü sayın; $d_{i+1} > d_i$ ise işareti $+1$, değilse $-1$ olsun.
3. Ters görüntü sayısını ve işaretlerin toplamını bildirin.

Çıktı: $\# F^{-1}(y)$ sayısı, paritesi $\deg_2 F$ ve tam sayı derecesi.
:::

$\lvert d_{i+1} - d_i \rvert < \pi$ koşulu, indirgenmiş farkın $\pi$'den $-\pi$'ye sıçramasını atlar; bu bir ters görüntü değildir. $m$ yeterince büyükse, bir regüler değerin her ters görüntüsü bir kez sayılır. `examples/G4/whitney` paketi algoritmayı @fig:pou-degree içindeki dönüşümde birçok $y$ değeri için çalıştırır ve testi sayıların tek sayı olduğunu, işaretli sayıların hepsinin $1$ olduğunu kontrol eder.

```go file=examples/G4/whitney/degree.go region=degree
// Reduce returns the angle x reduced to the interval (-pi, pi].
func Reduce(x float64) float64 {
    x = math.Mod(x+math.Pi, 2*math.Pi)
    if x <= 0 {
        x += 2 * math.Pi
    }
    return x - math.Pi
}

// Count counts the preimages of the value y under a map f of the circle, given on angles, from m samples. A
// preimage is a sign change of d(t) = f(t) - y reduced to (-pi, pi], with no jump across pi. It returns the number
// of preimages and the sum of their signs, +1 where f increases and -1 where it decreases.
func Count(f func(float64) float64, y float64, m int) (count, signed int) {
    prev := Reduce(f(0) - y)
    for i := 1; i <= m; i++ {
        t := 2 * math.Pi * float64(i) / float64(m)
        d := Reduce(f(t) - y)
        if math.Abs(d-prev) < math.Pi && ((prev < 0 && d >= 0) || (prev >= 0 && d < 0)) {
            count++
            if d > prev {
                signed++
            } else {
                signed--
            }
        }
        prev = d
    }
    return count, signed
}

// Folded is the map of the circle with the lift F(t) = t + 1.6 sin 2t, of degree 1 with two folds.
func Folded(t float64) float64 { return t + 1.6*math.Sin(2*t) }

// Power returns the map z -> z^k of the circle, on angles t -> kt.
func Power(k int) func(float64) float64 {
    return func(t float64) float64 { return float64(k) * t }
}
```

## Retraksiyonlar ve Brouwer teoremi

$\bar{B}^n$, $\mathbb{R}^n$'nin kapalı birim yuvarı olsun; sınırı $S^{n-1}$ olan pürüzsüz bir manifolddur (@ex:smf-closed-ball). $\bar{B}^n$ üzerinde bir dönüşüm, Bölüm 1'deki gibi her noktanın yakınında pürüzsüz bir dönüşüme genişliyorsa pürüzsüzdür.

::: proposition prop:pou-no-retraction (Yuvarın retraksiyonu yoktur) {lean="none: the proof needs the theorem that the degree modulo 2 is well defined, which this library has not stated yet"}
$r(\mathbf{x}) = \mathbf{x}$ eşitliğini $S^{n-1}$ üzerindeki her $\mathbf{x}$ için sağlayan pürüzsüz bir $r \colon \bar{B}^n \to S^{n-1}$ dönüşümü yoktur.
:::

Bir uzayı bir alt kümesi üzerine gönderen ve alt kümenin her noktasını sabit bırakan dönüşüme **retraksiyon** (retraction) denir. Önerme, kürenin yuvarın pürüzsüz bir retraktı olmadığını söyler.

::: proof
$n = 1$ için $[-1, 1]$ yuvarı bağlantılıdır ve $S^0 = \{ \pm 1 \}$ değildir; bu yüzden yuvarın $S^0$ üzerine sürekli bir dönüşümü bile yoktur. $n \ge 2$ olsun ve böyle bir $r$ bulunduğunu varsayın. Şu dönüşümü tanımlayın:
$$ H(\mathbf{x}, t) = r\big( h(t) \mathbf{x} \big) , \qquad \mathbf{x} \in S^{n-1}, \ t \in \mathbb{R} , $$
burada $h$, @eq:pou-step ile verilen basamaktır. $h(t)\mathbf{x}$ yuvarın içinde olduğundan ve $r$ orada pürüzsüz olduğundan $H$ pürüzsüzdür. $H(\mathbf{x}, 0) = r(\mathbf{0})$ sabittir ve $H(\mathbf{x}, 1) = r(\mathbf{x}) = \mathbf{x}$ olur. Yani $S^{n-1}$'in birim dönüşümü sabit bir dönüşüme pürüzsüz homotoptur. Ama $S^{n-1}$ kompakt, bağlantılı ve $n - 1 \ge 1$ boyutlu olduğundan, @thm:pou-mod2-degree gereğince birim dönüşümün $\deg_2$ değeri $1$, sabit dönüşümünkü ise $0$'dır; bu bir çelişkidir.
:::

::: theorem thm:pou-brouwer (Brouwer sabit nokta teoremi) {lean="none: Mathlib has no Brouwer fixed point theorem"}
$\bar{B}^n$'nin kendisine giden her sürekli $f \colon \bar{B}^n \to \bar{B}^n$ dönüşümünün bir sabit noktası vardır.
:::

Bu, **Brouwer sabit nokta teoremi**dir (Brouwer's fixed point theorem) [@brouwer1911]. İspat, @fig:pou-retraction içindeki gibi, sabit noktası olmayan bir dönüşümü bir retraksiyona çevirir.

::: figure fig:pou-retraction {fig=g4-pou-retraction width=0.6}
@thm:pou-brouwer ispatındaki retraksiyon. Her $\mathbf{x}$ için $g(\mathbf{x}) \ne \mathbf{x}$ ise, $g(\mathbf{x})$'ten $\mathbf{x}$ üzerinden geçen ışın çemberi bir $r(\mathbf{x})$ noktasında keser. Üç $\mathbf{x}$ noktası ışınlarıyla çizilmiştir; çember üzerindeki bir $\mathbf{x}$ noktası kendi görüntüsü $r(\mathbf{x})$'tir.
:::

::: proof
Önce $g \colon \bar{B}^n \to \bar{B}^n$ pürüzsüz olsun ve her $\mathbf{x}$ için $g(\mathbf{x}) \ne \mathbf{x}$ olsun. $\mathbf{u} = \mathbf{x} - g(\mathbf{x})$ alın ve $r(\mathbf{x}) = \mathbf{x} + t \mathbf{u}$ olsun; burada $t \ge 0$, $\lVert \mathbf{x} + t\mathbf{u} \rVert^2 = 1$ denkleminin çözümüdür:
$$ t(\mathbf{x}) = \frac{-\mathbf{x} \cdot \mathbf{u} + \sqrt{(\mathbf{x} \cdot \mathbf{u})^2 + \lVert \mathbf{u} \rVert^2 \big( 1 - \lVert \mathbf{x} \rVert^2 \big)}}{\lVert \mathbf{u} \rVert^2} . $$
Kök içindeki terim $\bar{B}^n$ üzerinde pozitiftir. Bu terim yalnızca $\lVert \mathbf{x} \rVert = 1$ ve $\mathbf{x} \cdot \mathbf{u} = 0$ olan yerde, yani $\mathbf{x} \cdot g(\mathbf{x}) = 1$ iken sıfır olabilirdi; $\lVert g(\mathbf{x}) \rVert \le 1$ ile bu, $g(\mathbf{x}) = \mathbf{x}$ demektir. Dolayısıyla formüle göre $r$, $\bar{B}^n$'nin bir komşuluğunda pürüzsüzdür. $\lVert \mathbf{x} \rVert = 1$ için $\mathbf{x} \cdot \mathbf{u} = 1 - \mathbf{x} \cdot g(\mathbf{x}) \ge 0$ olduğundan $t(\mathbf{x}) = 0$ ve $r(\mathbf{x}) = \mathbf{x}$ olur. Bu, @prop:pou-no-retraction ile çelişir. Yani her pürüzsüz $g$'nin bir sabit noktası vardır.

Şimdi $f$ sürekli ve sabit noktasız olsun. $\lVert f(\mathbf{x}) - \mathbf{x} \rVert$ fonksiyonu kompakt $\bar{B}^n$ üzerinde sürekli ve pozitiftir; dolayısıyla belli bir $\varepsilon \in (0, 1)$ değerinden küçük değildir. Stone-Weierstrass teoremine (@thm:sw-stone-weierstrass) göre bileşenleri polinom olan ve $\bar{B}^n$ üzerinde $\lVert P - f \rVert < \varepsilon/3$ sağlayan bir $P$ dönüşümü vardır. O zaman $g = P/(1 + \varepsilon/3)$ pürüzsüzdür, $\bar{B}^n$'yi $\bar{B}^n$ içine gönderir ve $\lVert g - f \rVert < 2\varepsilon/3$ sağlar. Buradan her $\mathbf{x}$ için $\lVert g(\mathbf{x}) - \mathbf{x} \rVert > \varepsilon/3$ çıkar ve bu birinci kısımla çelişir.
:::

Aynı argüman, Whitney yaklaştırma teoremiyle (@prop:pou-approximation) birlikte, @prop:pou-no-retraction önermesinin ve birinci ile ikinci örneklerin sürekli biçimini verir.

::: corollary cor:pou-sphere-identity (Bir kürenin birim dönüşümü) {lean="none: the proof needs the theorem that the degree modulo 2 is well defined, which this library has not stated yet"}
$n \ge 1$ için $S^n$'in birim dönüşümü sabit bir dönüşüme homotop değildir.
:::

::: proof
@prop:pou-approximation önermesinin madde 2'si gereğince, iki pürüzsüz dönüşüm arasındaki bir homotopi pürüzsüz bir homotopi verirdi. O zaman mod $2$ dereceleri aynı olurdu; ama birim dönüşüm için $\deg_2 = 1$, sabit dönüşüm için $\deg_2 = 0$ olur.
:::

::: check chk:pou-degree-mod-2
1. $S^n$'in $\mathbf{x} \mapsto -\mathbf{x}$ antipodal dönüşümünün $\deg_2$ değerini hesaplayın.
2. $S^1$'in $\theta \mapsto 2\theta$ dönüşümü için $\pi$ değerinin bütün ters görüntülerini bulun ve sayılarının çift olduğunu kontrol edin.
3. $\bar{B}^2$'nin $f(\mathbf{x}) = -\mathbf{x}$ dönüşümünün sabit noktası var mıdır? $\bar{B}^2$'nin $\alpha$ açısı kadar döndürülmesinin sabit noktası var mıdır?
:::
