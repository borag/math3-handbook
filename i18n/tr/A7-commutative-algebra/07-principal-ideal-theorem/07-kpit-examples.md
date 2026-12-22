---
title: "Örnekler"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/07-kpit-examples.md
source_hash: "8651aa2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Burulmuş kübik

@sec:kpit-opening kısmındaki eğriye dönüyoruz. $k$ bir cisim, $R = k[x, y, z, w]$ ve $\varphi : R \to k[s, t]$ şu homomorfizma olsun:
$$ \varphi(x) = s^3 , \quad \varphi(y) = s^2 t , \quad \varphi(z) = s t^2 , \quad \varphi(w) = t^3 . $$
$\mathfrak{P}$ onun çekirdeği olsun. Sonsuz bir $k$ cismi için $\mathfrak{P}$, burulmuş kübik üzerindeki koni üzerinde sıfır olan polinomlardan oluşur.

::: proposition prop:kpit-twisted-cubic (Burulmuş kübik)
1. $\mathfrak{P} = (xz - y^2, xw - yz, yw - z^2)$'dir ve $\mathfrak{P}$ asaldır.
2. $\operatorname{ht}(\mathfrak{P}) = 2$'dir.
3. $\mathfrak{P}$ iki elemanla üretilemez.
:::

::: proof
1. $I$, @eq:kpit-minors içindeki üç minörün ideali olsun. Her biri $\mathfrak{P}$ içindedir. $I$ modülünde $y^2$ yerine $xz$, $yz$ yerine $xw$ ve $z^2$ yerine $yw$ koyabiliriz. Her adım, bir tek terimlinin $y$ ile $z$'ye göre toplam derecesini düşürür, dolayısıyla her polinom $I$ modülünde şu tek terimlilerin bir bileşimine kongrüenttir:
$$ x^i w^j , \qquad x^i y w^j , \qquad x^i z w^j . $$
Bunların $s^{3i} t^{3j}$, $s^{3i + 2} t^{3j + 1}$ ve $s^{3i + 1} t^{3j + 2}$ görüntüleri birbirinden farklı tek terimlilerdir, çünkü $s$'nin üssünün $3$ modülündeki değeri türü söyler ve o zaman $i$ ile $j$ belirlenir. Demek ki $\mathfrak{P}$ içindeki bir bileşim sıfırdır ve $\mathfrak{P} = I$ olur. $R/\mathfrak{P}$ halkası, bir tamlık bölgesi olan $k[s, t]$'nin bir alt halkasına izomorftur, dolayısıyla $\mathfrak{P}$ asaldır.
2. $B = k[s^3, s^2 t, s t^2, t^3] \cong R/\mathfrak{P}$ halkası, iki değişkenli bir polinom halkası olan $k[s^3, t^3]$'ü içerir ve $s$ ile $t$ onun üzerinde tamdır. Demek ki $B$, $k[s^3, t^3]$ üzerinde tamdır ve @cor:intx-dimension ile @cor:nlst-polynomial-dimension gereğince $\dim B = 2$'dir. @eq:nlst-height-dim gereğince $\operatorname{ht}(\mathfrak{P}) = 4 - 2 = 2$ olur.
3. $\mathfrak{m} = (x, y, z, w)$ olsun. $\mathfrak{P}$ ideali, derecesi $2$'den küçük sıfırdan farklı bir form içermez ve derecesi $2$ olan formları, doğrusal bağımsız olan üç minörün bileşimleridir. $\mathfrak{m}\mathfrak{P}$'nin her elemanında yalnızca derecesi $3$ ve daha büyük olan terimler vardır. Demek ki derecesi $2$ olan kısmı almak, $\mathfrak{P}/\mathfrak{m}\mathfrak{P}$'yi, boyutu $3$ olan bir uzayın üzerine gönderir. $\mathfrak{P} = (g_1, g_2)$ olsaydı $g_1$ ile $g_2$'nin sınıfları $\mathfrak{P}/\mathfrak{m}\mathfrak{P}$'yi gererdi; bu olanaksızdır.
:::

::: lean prop:kpit-twisted-cubic
:::

Doğrusal formlardan oluşan bir $2 \times n$ matrisin minörleri kuadriktir ve kısa bir program bunları listeler.

::: algorithm alg:kpit-minors (Bir $2 \times n$ matrisin $2 \times 2$ minörleri)
Girdi: katsayı vektörleriyle verilen doğrusal formlardan oluşan iki satır, $a_1, \dots, a_n$ ve $b_1, \dots, b_n$. Çıktı: $p < q$ için $a_p b_q - a_q b_p$ kuadrikleri.

1. Her $p < q$ çifti için $a_p b_q$'yu çarparak açın ve $a_q b_p$'yi çıkarın; $i \le j$ olmak üzere her $x_i x_j$ çarpımının katsayısını toplayın.
:::

```go file=examples/A7/height/height.go region=minors
mul := func(f, g []int64, sign int64, out Quadric) { // add sign * f * g to out
    for i, c := range f {
        for j, d := range g {
            key := [2]int{min(i, j), max(i, j)}
            out[key] += sign * c * d
        }
    }
}
var minors []Quadric
for p := range a {
    for q := p + 1; q < len(a); q++ {
        m := Quadric{}
        mul(a[p], b[q], 1, m)
        mul(a[q], b[p], -1, m)
        minors = append(minors, m)
    }
}
```

`examples/A7/height/height_test.go` içindeki testler, @eq:kpit-minors içindeki üç minörü $xz - y^2$, $xw - yz$, $yw - z^2$ sırasıyla yeniden bulur.

Demek ki yükseklik teoremi $\mathfrak{P}$'nin kendisi için keskin değildir: yükseklik $2$, üreteçlerin en az sayısı ise $3$'tür. Radikal farkıyla iki denklem yeter. $k$ cebirsel kapalı olsun. $y^2 - xz$ ve $z^3 - 2yzw + xw^2$ polinomları, $\varphi$'nin gösterdiği gibi, $\mathfrak{P}$ içindedir. Tersine, $(x, y, z, w)$ bir ortak sıfır olsun. İkisi de homojendir, dolayısıyla $w \neq 0$ ise ölçekleyerek $w = 1$ yapabiliriz. O zaman ikincisi $x = 2yz - z^3$, birincisi $(y - z^2)^2 = 0$ verir. Demek ki nokta, üç minörün bir sıfırı olan $(z^3, z^2, z, 1)$'dir. $w = 0$ için $z = y = 0$ elde ederiz; bu da minörlerin bir sıfırıdır. @thm:nlst-strong gereğince
$$ \operatorname{rad}(y^2 - xz, \ z^3 - 2yzw + xw^2) = \mathfrak{P} . $$
@fig:kpit-opening içindeki iki kuadrik daha azını yapar: aynı teorem ve @sec:kpit-opening kısmındaki hesap gereğince $(xz - y^2, yw - z^2)$'nin minimal asalları $\mathfrak{P}$ ve $(y, z)$'dir.

::: example ex:kpit-converse-cubic (Burulmuş kübik için karşıt)
Herhangi bir cisim üzerinde, @sec:kpit-converse kısmındaki karşıtın ispatı iki asalın da minimal olduğunu gösterir. $xz - y^2$ polinomu indirgenemezdir, çünkü $x$'e göre derecesi $1$'dir ve $z$ ile $-y^2$ katsayıları aralarında asaldır. Demek ki $(xz - y^2)$, yüksekliği $1$ olan bir asaldır. Bu asalın içinde derecesi $2$ olan formlar, $xz - y^2$'nin sabit katlarıdır, dolayısıyla $yw - z^2$ onun içinde değildir. O ispat gereğince $(xz - y^2, yw - z^2)$ üzerinde minimal olan her asalın yüksekliği $2$'dir. $\mathfrak{P}$ asalı bu ideali içerir ve yüksekliği $2$'dir, dolayısıyla onun üzerinde minimaldir. Aynısı $(y, z)$ için de geçerlidir. Demek ki $\mathfrak{P}$ iki eleman üzerinde minimaldir, ama bunların ürettiği idealin radikali değildir.
:::

## Boyutu sonsuz olan bir Noether halkası

@cor:kpit-local-finite gereğince bir Noether halkasının her yerel halkasının boyutu sonludur. Halkanın kendisininki sonlu olmayabilir. Nagata aşağıdaki örneği verdi [@nagata1962].

$k$ bir cisim ve $A = k[x_1, x_2, x_3, \dots]$ olsun; değişkenler sayılabilir çokluktadır. Değişkenleri büyüklükleri $1, 2, 3, \dots$ olan bloklara ayırın ve $\mathfrak{p}_i$, $i$'inci bloğun ürettiği ideal olsun:
$$ \mathfrak{p}_1 = (x_1) , \quad \mathfrak{p}_2 = (x_2, x_3) , \quad \mathfrak{p}_3 = (x_4, x_5, x_6) , \quad \dots $$
Her $\mathfrak{p}_i$ asaldır ve $S = A \setminus \bigcup_i \mathfrak{p}_i$ çarpma altında kapalıdır. $S^{-1}A$ halkası Noether halkasıdır. Maksimal idealleri $\mathfrak{p}_i S^{-1}A$ idealleridir ve $\mathfrak{p}_i S^{-1}A$'nın yüksekliği $i$'dir. Demek ki $\dim S^{-1}A = \infty$ olur (@fig:kpit-nagata). @exr:kpit-nagata bu olguları ispatlar.

::: figure fig:kpit-nagata {fig=a7-kpit-nagata width=0.9}
Nagata'nın örneği. Değişkenler, büyüklükleri $1, 2, 3, 4$ olan ve böyle süren bloklara ayrılır. $i$'inci bloğun üstünde, uzunluğu $i$ olan ve bloğun ürettiği maksimal idealde biten bir asallar zinciri durur. Her zincir sonludur ve uzunlukları sınırsızdır.
:::

::: check chk:kpit-examples
1. $x y^2 w$ tek terimlisini, ispattaki gibi, minörler modülünde indirgeyin ve $\varphi$ altındaki görüntüleri karşılaştırın.
2. Nagata'nın halkasında $\mathfrak{p}_3 S^{-1}A$'da biten, uzunluğu $3$ olan bir asallar zinciri verin.
:::
