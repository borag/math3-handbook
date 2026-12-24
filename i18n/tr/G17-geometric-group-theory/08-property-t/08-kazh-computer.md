---
title: Bilgisayarla (T) özelliği
source: content/G17-geometric-group-theory/08-property-t/08-kazh-computer.md
source_hash: "bcd51c9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Grup halkasındaki bir denklem (T) özelliğini ispatlar ve bir bilgisayar bu denklemin çözümünü arayabilir.

## Grup halkasında bir denklem

$S$, $G$'nin sonlu simetrik bir üreteç kümesi ve $1 \notin S$ olsun. $\mathbb{R}[G]$ grup halkası, gerçek katsayılı sonlu $\xi = \sum_g \xi_g\,g$ toplamlarından oluşur. $\xi^* = \sum_g \xi_g\,g^{-1}$ olsun. O zaman $(\xi\eta)^* = \eta^*\xi^*$ olur. $\xi_1^*\xi_1 + \dots + \xi_n^*\xi_n$ biçimindeki bir elemana *kareler toplamı* denir. $S$'nin *Laplace elemanı* şudur:
$$ \Delta = |S| - \sum_{s \in S} s = \frac12 \sum_{s \in S} (1 - s)^*(1 - s) , $$ {#eq:kazh-laplace}
çünkü $(1 - s)^*(1 - s) = 2 - s - s^{-1}$ eşitliği geçerlidir. Bu kısımda $|S|$ ile bölmüyoruz, bu yüzden $\Delta$, Bölüm 3'teki operatörün $|S|$ katıdır.

Bir $\pi$ üniter temsili, her $\xi$ için bir $\pi(\xi) = \sum_g \xi_g\,\pi(g)$ operatörü verir. O zaman $\pi(\xi^*)$, $\pi(\xi)$'nin eşlenik operatörüdür ve $\langle \pi(\xi^*\xi)v, v \rangle = \|\pi(\xi)v\|^2 \geq 0$ olur. Demek ki bir kareler toplamı pozitif bir operatör verir.

::: proposition prop:kazh-ozawa (Bir kareler toplamından (T) özelliği)
$\varepsilon > 0$ olsun. $\Delta^2 - \varepsilon\Delta$, $\mathbb{R}[G]$ içinde bir kareler toplamı ise $\big( S, \sqrt{2\varepsilon/|S|} \big)$, $G$'nin bir Kazhdan çiftidir.
:::

::: proof
$\pi$ bir üniter temsil ve $T = \pi(\Delta)$ olsun. @eq:kazh-laplace gereğince şu geçerlidir:
$$ \langle Tv, v \rangle = \frac12 \sum_{s \in S} \|\pi(s)v - v\|^2 . $$
Demek ki $T$ pozitif bir operatördür ve çekirdeği sabit vektörlerin uzayıdır. Varsayım, bütün $v$'ler için $\|Tv\|^2 - \varepsilon\langle Tv, v \rangle \geq 0$ verir. Hiçbir $\neq 0$ vektörü sabit değilse $\ker T = 0$ olur ve @lem:kazh-gap şunu söyler:
$$ \varepsilon\|v\|^2 \leq \langle Tv, v \rangle \leq \frac{|S|}{2} \max_{s \in S} \|\pi(s)v - v\|^2 \qquad \text{bütün vektörler için: } v . $$
Demek ki bir $s \in S$, $v$'yi en az $\sqrt{2\varepsilon/|S|}\,\|v\|$ kadar hareket ettirir.
:::

Ozawa karşıtını ispatladı: (T) özelliği olan her grup için böyle bir denklem vardır. $\varepsilon$ rasyonelse ve $\Delta$'nın bütün temsillerdeki boşluğundan küçükse, $r_i > 0$ rasyonel sayılarıyla ve $\xi_i$'lerde rasyonel katsayılarla bir $\sum r_i\,\xi_i^*\xi_i$ toplamı bile vardır [@ozawa2016]. Demek ki (T) özelliğinin her zaman sonlu sayıda sayıdan oluşan bir ispatı vardır.

::: example ex:kazh-integers-squares (Tam sayılar için denklem yoktur)
$G = \mathbb{Z}$ ve $S = \{ 1, -1 \}$ olsun. $k \mapsto e^{ik\theta}$ karakterinde $\Delta$ elemanı $x = 2 - 2\cos\theta$ sayısıdır ve $\Delta^2 - \varepsilon\Delta$, $x^2 - \varepsilon x$ olur. $0 < x < \varepsilon$ için bu negatiftir (@fig:kazh-squares), ama bir kareler toplamı her karakterde $\geq 0$ olur. Demek ki hiçbir $\varepsilon > 0$ için denklem yoktur.
:::

::: figure fig:kazh-squares {fig=g17-kazh-squares width=0.85}
$\Delta^2 - \varepsilon\Delta$ elemanının $\mathbb{Z}$'nin karakterlerindeki değeri, $\varepsilon = 1$ için. Bu değer $0 < |\theta| < \frac\pi3$ için negatiftir. Daha küçük bir $\varepsilon$ için negatif kısım küçülür ama yok olmaz.
:::

@ex:kazh-seven içindeki grup için @thm:kazh-zuk teoreminin ispatındaki hesap, arama yapmadan grup halkasında yapılabilir. $\lambda_1$ yerine $\lambda = \frac{28}{53} < \lambda_1$ alınınca bu hesap, $\Delta^2 - \frac32\Delta$ elemanının kesin kesirlerle bir kareler toplamı olduğunu gösterir.

## Yaklaşık sayılardan bir ispata

Böyle bir denklemi nasıl buluruz? Sonlu bir $E \subseteq G$ kümesi seçin, örneğin $B(2)$ yuvarını. Katsayıları yalnızca $E$ üzerinde olan $\xi_i$ elemanlarının kareler toplamları şu elemanlardır:
$$ \sum_{g, h \in E} P_{gh}\,g^{-1}h \qquad \text{pozitif yarı tanımlı bir matrisle: } P . $$
Demek ki öyle bir $P \geq 0$ matrisi ve büyük bir $\varepsilon$ arıyoruz ki her $x \in G$ için, $g^{-1}h = x$ olan $P_{gh}$'lerin toplamı $x$'in $\Delta^2 - \varepsilon\Delta$ içindeki katsayısı olsun. Doğrusal denklemler ve $P \geq 0$ koşulu altında doğrusal bir fonksiyonu büyütmek bir *yarı tanımlı program*dır. Bunun için yazılmış yazılımlar kayan noktalı sayılar verir ve denklemler yalnızca küçük bir hata farkıyla sağlanır. Sıradaki sonuç bu hatayı $\varepsilon$'da küçük bir kayba dönüştürür.

::: proposition prop:kazh-rounding (Hataya izin vardır)
$b \in \mathbb{R}[G]$ için $b = b^*$ ve $\sum_g b_g = 0$ olsun, ayrıca $R = \sum_g |b_g|\,|g|_S^2$ olsun. O zaman $b + R\Delta$ bir kareler toplamıdır.

Demek ki $\Delta^2 - \varepsilon\Delta = \sum_i \xi_i^*\xi_i + b$ ise $\Delta^2 - (\varepsilon - R)\Delta$ bir kareler toplamıdır.
:::

::: proof
*Bir eleman.* $g = s_1 \cdots s_n$, $n = |g|_S$ ve $s_j \in S$ olsun. $a_j = s_1 \cdots s_{j-1}(1 - s_j)$ alalım. $a_j$'lerin toplamı $1 - g$ olur ve $a_j^*a_j = (1 - s_j)^*(1 - s_j)$ eşitliği geçerlidir. Şu özdeşlik
$$ n \sum_j a_j^*a_j - \Big( \sum_j a_j \Big)^* \Big( \sum_j a_j \Big) = \sum_{i < j} (a_i - a_j)^*(a_i - a_j) $$
$n \sum_j (1 - s_j)^*(1 - s_j) - (1 - g)^*(1 - g)$ elemanının bir kareler toplamı olduğunu gösterir. Her $s \in S$ için $2\Delta - (1 - s)^*(1 - s)$ elemanı @eq:kazh-laplace gereğince bir kareler toplamıdır. Demek ki $2n^2\Delta - (1 - g)^*(1 - g)$ de bir kareler toplamıdır.

*Bütün elemanlar.* $b = b^*$ olduğundan ve $b_g$'lerin toplamı $0$ olduğundan şu geçerlidir:
$$ b = \frac12 \sum_g b_g(g + g^{-1} - 2) = -\frac12 \sum_g b_g(1 - g)^*(1 - g) . $$
Buna $\frac12\sum_g |b_g|(1 - g)^*(1 - g)$ ekleriz ve bir kareler toplamı elde ederiz. İlk adım gereğince $R\Delta$ eksi bu son toplam da bir kareler toplamıdır. İkinci iddia hemen çıkar.
:::

Demek ki bir bilgisayar ispatının iki parçası vardır. Arama kesin olmayabilir ve kimsenin ona güvenmesi gerekmez. Kontrol, kesirlerle yapılan sonlu bir hesaptır: $\xi_i$'leri yuvarlayın, $b$ ile $R$'yi kesin olarak hesaplayın. $\varepsilon - R > 0$ ise grubun (T) özelliği vardır. Sonlu bir grup için yarı tanımlı program gerekmez, çünkü orada $\varepsilon$ en çok $\Delta$'nın en küçük pozitif özdeğeri kadarsa $\Delta^2 - \varepsilon\Delta$ elemanının grup halkasında bir karekökü vardır.

::: algorithm alg:kazh-squares (Yuvarlamayla bir kareler toplamı)
Girdi: $S$ ile birlikte sonlu bir grup, $\Delta$'nın en küçük pozitif özdeğerinden küçük bir rasyonel $\varepsilon$, bir $D$ paydası. Çıktı: rasyonel katsayılı bir $\xi = \xi^*$ elemanı ve öyle bir $\varepsilon'$ sayısı ki $\Delta^2 - \varepsilon'\Delta$, $\xi^*\xi$ artı bir kareler toplamıdır.

1. $\Delta^2 - \varepsilon\Delta$ ile çarpmanın matrisinin özdeğerlerini ve özvektörlerini kayan noktalı sayılarla hesaplayın. Özdeğerlerin karekökleri, grup halkasında yaklaşık bir $q$ karekökü verir.
2. $\frac12(q_g + q_{g^{-1}})$ sayısını $\frac1D$'nin bir katı olan $\xi_g$'ye yuvarlayın. $\xi_1$'i, $\xi_g$'lerin toplamı $0$ olacak şekilde değiştirin.
3. $b = \Delta^2 - \varepsilon\Delta - \xi^2$ ve $R = \sum_g |b_g||g|_S^2$ değerlerini kesin kesirlerle hesaplayın.
4. $\xi$'yi ve $\varepsilon' = \varepsilon - R$ sayısını döndürün.
:::

Adım 3'te $b_g$'lerin toplamı $0$'dır, çünkü $\Delta$'nın ve $\xi$'nin katsayılarının toplamı $0$'dır. @exr:kazh-frobenius alıştırmasında algoritmayı $21$ elemanlı bir grup için kullanırsınız.

```go file=examples/G17/property_t/squares.go region=squares
// Certificate takes a floating point candidate q for the square root of
// D^2 - eps D, where D is the Laplacian. It rounds q to an element r with
// denominator d, and returns r and a number e such that D^2 - e D is a sum of
// squares. All steps after the rounding are exact.
func (g *Group) Certificate(eps *big.Rat, q []float64, d int64) (Element, *big.Rat) {
    r, sum := g.zero(), new(big.Rat)
    for x, y := range g.Inv {
        r[x] = big.NewRat(int64(math.Round((q[x]+q[y])/2*float64(d))), d)
        sum.Add(sum, r[x])
    }
    r[0].Sub(r[0], sum) // now the sum of the coefficients is 0

    lap, minus := g.Laplacian(), big.NewRat(-1, 1)
    c := Combine(g.Product(lap, lap), new(big.Rat).Neg(eps), lap)
    b := Combine(c, minus, g.Product(r, r)) // the residual
    loss := new(big.Rat)
    for x := range b {
        n := big.NewRat(int64(g.Len[x]*g.Len[x]), 1)
        loss.Add(loss, n.Mul(n, new(big.Rat).Abs(b[x])))
    }
    return r, new(big.Rat).Sub(eps, loss)
}
```

## Bilgisayarların buldukları

Yöntemi ilk kullananlar Netzer ve Thom oldu. $SL(3, \mathbb{Z})$ için, $\varepsilon = \frac16$ ile, $12$ elemanter matris ve tersleri için bir denklem buldular [@netzerthom2015]. Kaluba ve Nowak bunu $\varepsilon = 0.5405$ değerine iyileştirdi [@kalubanowak2018].

Sonra başka hiçbir ispatın bilinmediği gruplar geldi: serbest grupların otomorfizmalarının $\operatorname{Aut}(F_n)$ grupları.

- $n = 5$ için Kaluba, Nowak ve Ozawa, $\operatorname{Aut}(F_5)$ grubunun (T) özelliği olduğunu bir bilgisayarla ispatladı [@kalubanowakozawa2019].
- $n \geq 6$ için bunu Kaluba, Kielak ve Nowak ispatladı [@kalubakielaknowak2021]. Bir bilgisayarın bulduğu bir denklem, bütün bu $n$'ler için denklemler verir.
- $n = 4$ için Nitsche'nin bilgisayar ispatı içeren bir ön baskısı vardır [@nitsche2020]. Bütün büyük $n$'ler için daha sonra bilgisayarsız bir ispat verdi [@nitsche2026].
- $n = 2$ ve $n = 3$ için grubun bu özelliği yoktur. $n = 2$ için grubun $GL(2, \mathbb{Z})$ bölümü vardır ve bu bölüm $SL(2, \mathbb{Z})$ grubunu $2$ indeksiyle içerir. $n = 3$ için grubun, $\mathbb{Z}$'ye örten bir homomorfizması olan sonlu indeksli bir alt grubu vardır [@grunewaldlubotzky2009].

Son satır, (T) özelliğinin sonlu indeksli alt gruplara geçtiğini kullanır (@exr:kazh-index).

::: check chk:kazh-computer
1. $G = \mathbb{Z}/2$ ve $S = \{ s \}$ için $\Delta^2$'yi hesaplayın. Hangi $\varepsilon$ için $\Delta^2 - \varepsilon\Delta$ bir kareler toplamıdır?
2. @prop:kazh-rounding içinde $b$ hatasının katsayılarının toplamı neden $0$ olmalıdır?
3. Bir hata için $|b_g| \leq 10^{-6}$ geçerlidir ve hata, $10\,000$ elemanı olan $B(4)$ yuvarının dışında $0$'dır. $\varepsilon$'un en çok ne kadarı kaybolur?
:::
