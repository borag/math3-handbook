---
title: Doğru üzerinde dağılımlar
source: content/P3-probability-theory/01-measure-foundations/05-pspace-line.md
source_hash: "4fda5f90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç parçadan oluşan bir dağılım kuralım. Olasılıkları $0.3$, $0.4$ ve $0.3$ olan üç yüzlü bir madenî para atın. Birinci yüz gelirse $1$ değerini verin. İkinci yüz gelirse $[0, 2]$ aralığından düzgün bir nokta verin. Üçüncü yüz gelirse $2 + C$ değerini verin. Burada $C$, bu kısımdaki Cantor dağılımına sahiptir. Bir program, Kısım 1.6'daki yöntemle, tohum $5$ kullanarak $n = 20\,000$ değer çeker.

::: example ex:pspace-mixed-simulation (Karışık dağılımdan bir örneklem)
Kesin ortalama $0.3 \cdot 1 + 0.4 \cdot 1 + 0.3 \cdot 2.5 = 1.45$, kesin varyans ise $0.64333\ldots$ değerindedir (@exr:pspace-mixture-cdf). Örneklem şunu verir:

| nicelik | örneklem | kesin |
| --- | --- | --- |
| ortalama | $1.4504$ | $1.45$ |
| varyans | $0.6454$ | $0.6433$ |
| $1$'e eşit değerlerin oranı | $0.2972$ | $0.3$ |

Değerlerin yaklaşık $\%30$'u tam olarak $1$'dir. Başka hiçbir değer iki kez görülmez. $2$'nin üzerindeki değerler $[2, 3]$ aralığının yalnızca küçük bir bölümünü doldurur: hiçbiri, bu aralığın üçte biri olan $(2 + 1/3, 2 + 2/3)$ içine düşmez. Üç parça üç farklı türden dağılımdır ve bu kısım, $\mathbb{R}$ üzerindeki her dağılımın bu üç türden oluştuğunu gösterir.
:::

## Dağılım fonksiyonları

P1, $F(x) = \mathbb{P}(X \le x)$ dağılım fonksiyonunun bir rastgele değişkenin dağılımını belirlediğini gösterdi (P1, @thm:cdf-determines-distribution) ve @thm:pspace-law-unique bunun nedenini π-λ teoremiyle verdi. N6 bunun tersini verir ve bu, fonksiyonlardan dağılım kurmamızı sağlar.

Hatırlayalım (N6, @thm:omeas-stieltjes). $F \colon \mathbb{R} \to [0, 1]$ azalmayan ve sağdan sürekli olsun; $x \to -\infty$ için $F(x) \to 0$ ve $x \to \infty$ için $F(x) \to 1$ olsun. O zaman $\mathbb{R}$'nin Borel kümeleri üzerinde, her $x$ için $\mu((-\infty, x]) = F(x)$ olacak şekilde tek bir $\mu$ olasılığı vardır.

Demek ki $\mathbb{R}$ üzerindeki bir dağılım ile bir dağılım fonksiyonu aynı veridir. $F$'nin sıçramaları dağılımın atomlarıdır: olasılığın sürekliliğine göre (P1, @thm:continuity-of-probability) $\mu(\{x\}) = F(x) - F(x-)$ olur. Kütlesi $1/n$'den büyük en çok $n$ atom vardır, dolayısıyla atomlar sayılabilir bir küme oluşturur.

::: definition def:pspace-singular-law (Üç tür dağılım)
$\mu$, $\mathbb{R}$'nin Borel kümeleri üzerinde sonlu bir ölçü olsun ve $\lambda$ Lebesgue ölçüsü olsun.

1. Sayılabilir bir $A$ kümesi için $\mu(\mathbb{R} \setminus A) = 0$ ise $\mu$ ölçüsü *kesikli*dir.
2. $\lambda(B) = 0$ olan her Borel kümesi $B$ için $\mu(B) = 0$ ise $\mu$ ölçüsü *mutlak sürekli*dir.
3. Her $x$ için $\mu(\{x\}) = 0$ ise ve $\lambda(N) = 0$ olan bir Borel kümesi $N$ için $\mu(\mathbb{R} \setminus N) = 0$ ise $\mu$ ölçüsü *tekil sürekli*dir.

Üçüncü türden bir olasılığa **tekil sürekli dağılım** (singular continuous law) denir.
:::

Radon-Nikodym teoremi (N6, @thm:radn-radon-nikodym) gereğince $\mu$, ancak ve ancak bir yoğunluğu varsa mutlak süreklidir; yoğunluk, her Borel $B$ için $\mu(B) = \int_B f \, d\lambda$ olan bir $f \ge 0$ Borel fonksiyonudur. İlk iki tür, P1'deki kesikli ve sürekli dağılımlardır. Üçüncü tür yenidir. Dağılım fonksiyonu süreklidir ama yoğunluğu yoktur.

## Cantor dağılımı

Hilesiz bir madenî parayı tekrar tekrar atın; atışlar $\{0, 1\}$ içinde $b_1, b_2, \ldots$ olsun ve şu sayıyı tanımlayın:
$$ C = \sum_{j=1}^{\infty} \frac{2 b_j}{3^j} . $$ {#eq:pspace-cantor-sum}
$C$'nin üçlü tabandaki basamakları $2 b_1, 2 b_2, \ldots$ olduğundan hepsi $0$ ya da $2$'dir. $C$'nin dağılımı *Cantor dağılımı*dır. @fig:pspace-cantor içindeki resim onun dağılım fonksiyonunu ve bir örneklemin histogramını gösterir.

::: figure fig:pspace-cantor {fig=p3-pspace-cantor width=1.0 panels=2}
Cantor dağılımı. (a) Dağılım fonksiyonu [[cantor-function|Cantor fonksiyonu]]dur: süreklidir, $0$'dan $1$'e yükselir ve çıkarılan her orta üçte birlik aralıkta sabittir. (b) @alg:pspace-cantor algoritmasıyla tohum $4$ kullanılarak çekilen $10\,000$ değerin, genişliği $1/81$ olan $81$ kutuluk histogramı. Bütün değerler, [[cantor-set|Cantor kümesi]]nin dördüncü aşamasıyla kesişen $16$ kutuya düşer ve her kutuda yaklaşık $625$ değer vardır.
:::

::: algorithm alg:pspace-cantor (Cantor dağılımından örneklem çekin ve dağılım fonksiyonunu hesaplayın)
1. Bir değer çekmek için $b_1, \ldots, b_k$ olmak üzere $k$ hilesiz madenî para atın ve $\sum_{j \le k} 2 b_j 3^{-j}$ değerini verin.
2. $[0, 1)$ içindeki bir $x$ için $F(x)$'i hesaplamak üzere $x$'in üçlü tabandaki $a_1, a_2, \ldots$ basamaklarını sırayla okuyun; başlangıçta ağırlık $w = 1/2$, toplam $f = 0$ olsun.
3. Basamak $0$ ise hiçbir şey eklemeyin. Basamak $2$ ise $f$'ye $w$ ekleyin. Her iki durumda da $w$'yi ikiye bölün ve devam edin.
4. İlk $1$ basamağında durun ve $f + w$ değerini verin. $1$ olmayan $n$ basamaktan sonra $f$ değerini verin.
:::

Adım 1'deki çıktı, @eq:pspace-cantor-sum ifadesinden en çok $3^{-k}$ kadar farklıdır. Adım 4, bir $1$ basamağında durur, çünkü $x$ o zaman çıkarılmış bir orta üçte birlik aralıktadır ve $F$ orada sabittir. Aksi durumda hata en çok $2^{-n}$'dir. İki adım Go ile şöyledir.

```go file=examples/P3/laws/laws.go region=cantor
x, w := 0.0, 1.0
for range k {
    w /= 3
    if rng.Uint64()>>63 == 1 {
        x += 2 * w
    }
}
return x
```

```go file=examples/P3/laws/laws.go region=cantorcdf
f, w := 0.0, 0.5
for range n {
    x *= 3
    d := math.Floor(x)
    x -= d
    switch d {
    case 1:
        return f + w
    case 2:
        f += w
    }
    w /= 2
}
return f
```

$x = 1/4$ için üçlü tabanda $0.020202\ldots$ olur. Adım 3, $1/4 + 1/16 + 1/64 + \cdots = 1/3$ ekler, yani $F(1/4) = 1/3$. Program $F(1/4) = 0.333333$, $F(3/4) = 0.666667$ ve $F(1/10) = 0.2$ verir. $k = 30$ ve tohum $4$ ile $n$ değerlik bir örneklem şu sayıları verir. Burada $D_n$, örneklemin $(-\infty, x]$ içindeki oranı ile $F(x)$ arasındaki en büyük farktır:

| $n$ | ortalama | varyans | $D_n$ | $\sqrt{n} \, D_n$ |
| --- | --- | --- | --- | --- |
| $100$ | $0.4894$ | $0.1251$ | $0.0605$ | $0.605$ |
| $1000$ | $0.4889$ | $0.1234$ | $0.0228$ | $0.721$ |
| $10\,000$ | $0.5011$ | $0.1256$ | $0.0073$ | $0.728$ |
| $100\,000$ | $0.5018$ | $0.1252$ | $0.0034$ | $1.063$ |

Ortalama $1/2$'ye, varyans $1/8$'e yakındır. $\sqrt{n} \, D_n$ değeri $1$ civarında kaldığı için $D_n$ farkı $1/\sqrt{n}$ gibi küçülür. Bölüm 4, her dağılım için $D_n \to 0$ olduğunu ispatlar.

::: proposition prop:pspace-cantor-law (Cantor dağılımı)
$C$, @eq:pspace-cantor-sum ifadesindeki gibi olsun ve $K$ Cantor kümesi olsun.

1. $\mathbb{P}(C \in K) = 1$ ve $\lambda(K) = 0$.
2. Her gerçek $x$ için $\mathbb{P}(C = x) = 0$.
3. $C$'nin dağılım fonksiyonu, Cantor fonksiyonu $G$'dir.
4. $\mathbb{E}[C] = 1/2$ ve $\operatorname{Var}(C) = 1/8$.

Demek ki Cantor dağılımı tekil sürekli bir dağılımdır.
:::

::: proof
*Madde 1.* $C$'nin her değerinin üçlü açılımında yalnızca $0$ ve $2$ basamakları vardır, dolayısıyla değer $K$ içindedir. $K$ kümesi, her $k$ için uzunluğu $3^{-k}$ olan $2^k$ aralığın birleşiminin içindedir. Bu yüzden her $k$ için $\lambda(K) \le (2/3)^k$ olur ve $\lambda(K) = 0$ çıkar.

*Madde 2.* $K$'nin bir noktasının yalnızca $0$ ve $2$ basamaklarından oluşan tek bir üçlü açılımı vardır. Bu yüzden $C = x$ olması ilk $k$ atışın belirli değerler almasını gerektirir ve her $k$ için $\mathbb{P}(C = x) \le 2^{-k}$ olur. $K$ dışındaki bir noktanın olasılığı, madde 1 gereğince $0$'dır.

*Madde 3.* $C = (2 b_1 + C')/3$ yazın; burada $C' = \sum_{j \ge 1} 2 b_{j+1} 3^{-j}$. $C'$ değişkeni $C$ ile aynı dağılıma sahiptir ve P1, @prop:jd-functions-independent gereğince $b_1$'den bağımsızdır. $F$, $C$'nin dağılım fonksiyonu olsun. $b_1 = 0$ ise $C \le 1/3$ olur. $b_1 = 1$ ise $C \ge 2/3$ olur. Madde 2 ve bağımsızlık gereğince şu eşitlikler elde edilir:
$$ F(x) = \begin{cases} \tfrac12 F(3x) & \text{eğer } 0 \le x \le \tfrac13, \\ \tfrac12 & \text{eğer } \tfrac13 \le x \le \tfrac23, \\ \tfrac12 + \tfrac12 F(3x - 2) & \text{eğer } \tfrac23 \le x \le 1. \end{cases} $$ {#eq:pspace-cantor-self}
Cantor fonksiyonu $G$ aynı üç denklemi sağlar ve bu denklemler @alg:pspace-cantor algoritmasının kuralıdır. $D = \sup_{[0, 1]} |F - G|$ olsun. Denklemler $[0, 1]$ içindeki her $x$ için $|F(x) - G(x)| \le D/2$ verir, dolayısıyla $D \le D/2$ ve $D = 0$ olur. İki fonksiyon da $x < 0$ için $0$, $x \ge 1$ için $1$'dir.

*Madde 4.* $C_k$, @eq:pspace-cantor-sum ifadesinin ilk $k$ teriminin toplamı olsun; yani $|C - C_k| \le 3^{-k}$. Terimler bağımsızdır, beklenen değerleri $3^{-j}$ ve varyansları $4 \cdot \tfrac14 \cdot 9^{-j} = 9^{-j}$'dir. P1, @thm:variance-of-sum gereğince $\mathbb{E}[C_k] = \sum_{j \le k} 3^{-j}$ ve $\operatorname{Var}(C_k) = \sum_{j \le k} 9^{-j}$ olur. $C_k \to C$ düzgün olarak yakınsadığı ve bütün değerler $[0, 1]$ içinde kaldığı için beklenen değerler ve varyanslar yakınsar. Limitler $\sum_j 3^{-j} = 1/2$ ve $\sum_j 9^{-j} = 1/8$'dir.

Madde 1 ve 2 gereğince Cantor dağılımının atomu yoktur ve sıfır ölçülü $K$ kümesi üzerinde yaşar, dolayısıyla tekil süreklidir.
:::

::: pitfall pit:pspace-continuous-not-density (Sürekli bir dağılım fonksiyonunun yoğunluğu olmak zorunda değildir)
P1, bir dağılımın yoğunluğu olduğunda ona sürekli dedi. Bunun için sürekli bir dağılım fonksiyonu yetmez. Cantor fonksiyonu süreklidir ve türevi $K$ dışındaki her noktada, yani hemen hemen her yerde $0$'dır. Cantor dağılımının bir $f$ yoğunluğu olsaydı, $\lambda(K) = 0$ olduğundan $\mathbb{P}(C \in K) = \int_K f \, d\lambda = 0$ olurdu. Bu, madde 1 gereğince yanlıştır. Demek ki burada dağılımı $F$'nin türevinden geri elde edemezsiniz: $F'$ fonksiyonunun integrali $F$ değil, $0$'dır.
:::

## Lebesgue ayrışımı

@def:pspace-singular-law içindeki üç türden başka tür yoktur. @fig:pspace-three-laws içindeki resim, @ex:pspace-mixed-simulation örneğindeki karışık dağılımın parçalarını gösterir.

::: figure fig:pspace-three-laws {fig=p3-pspace-three-laws width=1.0 panels=4}
Karışık dağılım ve üç parçası. (a) Kesikli parça: $x = 1$ noktasında $0.3$'lük bir sıçrama. (b) Mutlak sürekli parça: $[0, 2]$ üzerinde eğimi $0.2$ olan bir rampa. (c) Tekil sürekli parça: $[2, 3]$ aralığına taşınmış, $0.3$ ile çarpılmış Cantor fonksiyonu. (d) Toplamları $F$; $F(1-) = 0.2$, $F(1) = 0.5$, $F(2) = 0.7$ ve $F(2.25) = 0.8$.
:::

::: theorem thm:pspace-lebesgue-decomposition-law (Bir dağılımın Lebesgue ayrışımı)
$\mathbb{R}$'nin Borel kümeleri üzerindeki her $\mu$ olasılığı üç ölçünün bir toplamıdır:
$$ \mu = \mu_d + \mu_{ac} + \mu_{sc} $$ {#eq:pspace-decomposition}
Burada $\mu_d$ kesikli, $\mu_{ac}$ mutlak sürekli ve $\mu_{sc}$ tekil süreklidir. Bu üç ölçü tektir.
:::

::: proof
Parçaların var olduğunu ispatlıyoruz. Teklik @exr:pspace-decomposition-unique alıştırmasında istenir.

*Kesikli parça.* $A$, $\mu$'nün atomlarının sayılabilir kümesi olsun. $\mu_d(B) = \mu(B \cap A)$ ve $\nu = \mu - \mu_d$ alın; yani $\nu(B) = \mu(B \setminus A)$. O zaman $\mu_d$ kesiklidir ve $\nu$ atomu olmayan sonlu bir ölçüdür.

*Daha büyük bir ölçüye göre yoğunluk.* $\gamma$, yoğunluğu $e^{-x^2/2} / \sqrt{2 \pi} > 0$ olan standart normal dağılım olsun. Bir $B$ Borel kümesi için ancak ve ancak $\lambda(B) = 0$ ise $\gamma(B) = 0$ olur. $\rho = \nu + \gamma$ alın; bu sonlu bir ölçüdür. $\rho(B) = 0$ ise $\nu(B) = 0$ olur. Bu yüzden Radon-Nikodym teoremi (N6, @thm:radn-radon-nikodym), her $B$ için $\nu(B) = \int_B h \, d\rho$ olacak şekilde bir Borel $h \ge 0$ verir. Her $B$ için $\nu(B) \le \rho(B)$ olduğundan $0 \le h \le 1$ alabiliriz.

*Tekil parça.* $S = \{ h = 1 \}$ olsun. O zaman $\nu(S) = \int_S h \, d\rho = \rho(S) = \nu(S) + \gamma(S)$, dolayısıyla $\gamma(S) = 0$ ve $\lambda(S) = 0$. $\mu_{sc}(B) = \nu(B \cap S)$ alın. $\nu$'nün atomu olmadığından bunun da atomu yoktur ve sıfır ölçülü $S$ kümesi üzerinde yaşar.

*Mutlak sürekli parça.* $\mu_{ac}(B) = \nu(B \setminus S)$ alın. $\lambda(B) = 0$ olsun ve $B' = B \setminus S$ alın. O zaman $\gamma(B') = 0$ olur ve şu eşitlik elde edilir:
$$ \nu(B') = \int_{B'} h \, d\nu + \int_{B'} h \, d\gamma = \int_{B'} h \, d\nu . $$
Böylece $\int_{B'} (1 - h) \, d\nu = 0$ olur. $B'$ üzerinde $1 - h > 0$ olduğundan $\nu(B') = 0$ çıkar. Demek ki $\mu_{ac}$ mutlak süreklidir ve $\mu = \mu_d + \mu_{ac} + \mu_{sc}$.
:::

$\nu$'ye $\gamma$ ekleme fikri, von Neumann'ın Radon-Nikodym teoremi ispatından gelir. İki ölçü hakkındaki bir soruyu tek bir Radon-Nikodym türevine çevirir. Aynı ispat, $\gamma$ olarak $\mathbb{R}^n$'nin standart normal dağılımı alınarak $\mathbb{R}^n$ üzerindeki dağılımlar için de çalışır.

::: example ex:pspace-mixed-parts (Karışık dağılımın parçaları)
Karışık dağılım için $\mu_d$, $1$ noktasındaki $0.3$ kütledir. $\mu_{ac}$ parçasının $[0, 2]$ üzerinde yoğunluğu $0.2$'dir. $\mu_{sc}$ parçası, $[2, 3]$ aralığına taşınmış Cantor dağılımının $0.3$ katıdır ve sıfır ölçülü $2 + K$ kümesi üzerinde yaşar. Parçaları $F$'den okuyabilirsiniz. $F(1) - F(1-) = 0.5 - 0.2 = 0.3$ sıçraması atomdur. $(0, 2)$ üzerindeki $0.2$ eğimi yoğunluktur. $F(3) - F(2) = 0.3$ artışı $F$'nin eğimi olmayan $2 + K$ üzerinde gerçekleşir.
:::

::: check chk:pspace-line
1. Karışık dağılım için $\mathbb{P}(X < 1)$, $\mathbb{P}(X \le 1)$ ve $\mathbb{P}(2 \le X \le 2.25)$ değerlerini bulun.
2. $3/4$ noktası üçlü tabanda $0.202020\ldots$ biçimindedir. @alg:pspace-cantor algoritmasını kullanarak Cantor fonksiyonunun $3/4$'teki değerini bulun.
3. $C$ Cantor dağılımına sahip olsun. $C/2$'nin dağılımı üç türden hangisidir? $1 - C$'nin dağılımı hangisidir?
:::
