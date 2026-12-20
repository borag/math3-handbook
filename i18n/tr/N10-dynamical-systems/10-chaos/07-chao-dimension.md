---
title: Çekicilerin boyutları
source: content/N10-dynamical-systems/10-chaos/07-chao-dimension.md
source_hash: "e1a94299"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hénon çekicisinin alanı $0$'dır, ama yine de bir eğriden fazlasıdır. Onu $1$ ile $2$ arasında bir boyut betimler. Fikir, kümenin kaç tane $\varepsilon$ kenarlı kutuya ihtiyaç duyduğunu saymaktır. Bir doğru parçası yaklaşık $\varepsilon^{-1}$, bir kare yaklaşık $\varepsilon^{-2}$, boyutu $D$ olan bir küme de yaklaşık $\varepsilon^{-D}$ kutu ister.

::: definition def:chao-box-dimension (Kutu sayma boyutu)
$X \subseteq \mathbb{R}^d$ sınırlı ve boş olmayan bir küme olsun. $N(\varepsilon)$, $X$'i örten $\varepsilon$ kenarlı küplerin en küçük sayısı olsun. Şu limit varsa
$$ \dim_B X = \lim_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{\log (1/\varepsilon)} $$
bu limite $X$'in **kutu sayma boyutu** (box-counting dimension) denir.
:::

İki not tanımı kullanışlı kılar. Birincisi, $\varepsilon$ büyüdükçe $N$ azalır. Bu yüzden $\varepsilon$'un $0 < r < 1$ için $r^k$ dizisinden geçmesine izin vermek yeterlidir. $r^{k+1} < \varepsilon \le r^k$ için oran, $k/(k+1)$ ve $(k+1)/k$ çarpanları farkıyla, iki uçtaki değerleri arasında kalır. İkincisi, $\varepsilon$ kenarlı bir küp, $\varepsilon \mathbb{Z}^d$ ızgarasının en çok $2^d$ küpüyle kesişir. Bu yüzden $X$ ile kesişen ızgara küplerinin sayısı $N(\varepsilon)$ ile $2^d N(\varepsilon)$ arasında kalır ve aynı limiti verir.

::: proposition prop:chao-box-cantor (Cantor kümesi)
@def:cpt-cantor-set ile verilen ortadaki üçte birler Cantor kümesi $C$ için $\dim_B C = \log 2 / \log 3 = 0.6309$ olur.
:::

::: proof
$C$ kümesi, yapının $k$-inci aşamasındaki uzunluğu $3^{-k}$ olan $2^k$ aralığın içinde kalır, bu yüzden $N(3^{-k}) \le 2^k$ olur. Bu aralıklardan herhangi ikisi, uzunluğu en az $3^{-k}$ olan bir boşlukla ayrılır. Dolayısıyla uzunluğu $3^{-k-1}$ olan bir aralık bunlardan en çok biriyle kesişir ve her birinde $C$'nin noktaları vardır. Buradan $N(3^{-k-1}) \ge 2^k$ çıkar ve şu eşitsizlikler geçerlidir:
$$ \frac{k \log 2}{(k + 1) \log 3} \le \frac{\log N(3^{-k-1})}{\log 3^{k+1}} \le \frac{(k + 1) \log 2}{(k + 1) \log 3} . $$
Her iki sınır da $\log 2 / \log 3$'e yakınsar ve birinci not ispatı tamamlar.
:::

Hesaplanan bir küme için limit yerine, bir kutu boyu aralığı üzerinde bir doğru uydurulur.

::: algorithm alg:chao-box (Bir nokta kümesinin kutu sayma boyutu)
1. girdi: düzlemde sonlu bir $P$ nokta kümesi ve $\varepsilon_1 > \cdots > \varepsilon_m$ kutu boyları
2. her $j$ için: $N_j \leftarrow$ $(x, y) \in P$ olmak üzere $(\lfloor x/\varepsilon_j \rfloor, \lfloor y/\varepsilon_j \rfloor)$ çiftlerinin farklı olanlarının sayısı
3. $(\log(1/\varepsilon_j), \log N_j)$ noktalarından geçen en küçük kareler doğrusunun eğimini döndürün
:::

`chaos` paketinin `BoxDimension` fonksiyonu, adım 2 için `BoxCount` kullanarak bu algoritmayı izler.

```go file=examples/N10/chaos/chaos.go region=box
var sx, sy, sxx, sxy float64
for _, eps := range sizes {
    x := math.Log(1 / eps)
    y := math.Log(float64(BoxCount(pts, eps)))
    sx, sy, sxx, sxy = sx+x, sy+y, sxx+x*x, sxy+x*y
}
m := float64(len(sizes))
return (m*sxy - sx*sy) / (m*sxx - sx*sx)
```

@fig:chao-box-counting her iki küme için uydurmayı gösteriyor. Hénon çekicisi için $10^6$ nokta ve kenarı $2^{-3}$'ten $2^{-10}$'a kadar olan kutular $63, 148, 349, 833, 1930, 4548, 10551, 25457$ sayılarını ve $1.23$ eğimini verir.

::: figure fig:chao-box-counting {fig=n10-chao-box-counting panels=1 width=0.8}
$\log(1/\varepsilon)$'a karşı $\log N(\varepsilon)$. Alt doğru: Cantor kümesi; $14$-üncü aşamasındaki $2^{14}$ aralığın sol uçlarından ve $k = 1, \ldots, 8$ için kenarı $3^{-k}$ olan üçlü kutulardan elde edilir. Sayılar $2^k$'dır ve eğimi $0.6309$ olan bir doğru üzerindedir. Üst doğru: Hénon çekicisi; $10^6$ noktadan ve $k = 3, \ldots, 10$ için kenarı $2^{-k}$ olan kutulardan elde edilir. Uydurulan eğim $1.23$'tür.
:::

::: pitfall pit:chao-box-range
Sonlu bir nokta kümesinin kutu sayma boyutu $0$'dır. Uydurma, yalnızca kutuların nokta aralıklarına göre büyük, kümeye göre küçük olduğu bir kutu boyu aralığında bir anlam taşır. $10^6$ noktayla, kenar $2^{-12}$'den $2^{-13}$'e ve oradan $2^{-14}$'e giderken sayılar $2^{1.23} = 2.3$ çarpanıyla değil, $2.1$ ve $1.7$ çarpanlarıyla büyür. Yörünge, çekicinin kesiştiği birçok hücreyi henüz ziyaret etmemiştir ve eğim düşer.
:::

Kaplan ve Yorke, Lyapunov üslerinden hesaplanan bir boyut önerdi [@kaplan1979]. $\lambda_1 \ge \cdots \ge \lambda_d$ olsun ve $j$, $\lambda_1 + \cdots + \lambda_j \ge 0$ koşulunu sağlayan en büyük indis olsun. $j = d$ ise $D_{KY} = d$ olur. Aksi hâlde $D_{KY}$ şudur:
$$ D_{KY} = j + \frac{\lambda_1 + \cdots + \lambda_j}{|\lambda_{j+1}|} . $$ {#eq:chao-kaplan-yorke}
Düzlemdeki gerekçe şöyledir. Çekici üzerindeki $\varepsilon$ kenarlı küçük bir kare, $n$ adım sonra uzunluğu $e^{n\lambda_1} \varepsilon$ ve genişliği $e^{n\lambda_2} \varepsilon$ olan ince bir şeride dönüşür. Çekici değişmezdir, bu yüzden onun $N(\varepsilon)$ kareyle örtüsü şeritlerle bir örtüye, yani kenarı $e^{n\lambda_2} \varepsilon$ olan $N(\varepsilon) e^{n(\lambda_1 - \lambda_2)}$ kutuyla bir örtüye dönüşür. $N(\varepsilon) \approx \varepsilon^{-D}$ ise sayıları karşılaştırmak $D = 1 + \lambda_1/|\lambda_2|$ verir. Hénon çekicisi için $D_{KY} = 1 + 0.4195/1.6235 = 1.258$ olur ve bu, kutu sayımına yakındır. Lorenz çekicisi için $D_{KY} = 2 + 0.908/14.57 = 2.06$ olur: çekici hemen hemen bir yüzeydir. `KaplanYorke` fonksiyonu @eq:chao-kaplan-yorke ile verilen değeri hesaplar.

N3'ün çekicileri de aynı resme uyar. $f_1, \ldots, f_m$, Hutchinson operatörü $H$ olan yinelenen bir fonksiyon sistemi olsun (@def:cmap-ifs). @thm:cmap-hutchinson gereğince $H$, boş olmayan kompakt kümelerin Hausdorff uzaklığıyla donatılmış uzayının bir büzülme dönüşümüdür ve çekicisi $F$ her kompakt kümeyi çeker: $H^n(B) \to F$. Yani $F$, noktalardan bir düzey yukarıda, $H$ dönüşümünün çeken bir sabit noktasıdır. Cantor kümesi, $f_1(x) = x/3$ ve $f_2(x) = x/3 + \frac23$ sisteminin çekicisidir. Aynı biçimde, oranı $r$ olan ve görüntüleri ayrık olan $m$ benzerliğin çekicisinin kutu sayma boyutu $\log m / \log(1/r)$ olur.

::: check chk:chao-dimension
1. Bir doğru parçasının ve bir karenin $\dim_B$ değerini bulun. $\{ 0, 1, \frac12, \frac13, \ldots \}$ kümesi ve $\varepsilon = 1/(k(k+1))$ için $N(\varepsilon)$ değerini tahmin edin.
2. $(0.5, 0, -2)$ üsleri için ve kedi dönüşümünün üsleri için $D_{KY}$ değerini bulun.
3. $[0, 1]$ aralığının $f_i(x) = x/4 + i/4$, $i = 0, 1, 2, 3$, dört dönüşümünün çekicisinin boyutu nedir?
:::
