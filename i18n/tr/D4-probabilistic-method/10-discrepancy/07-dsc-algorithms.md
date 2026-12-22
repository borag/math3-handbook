---
title: "Algoritmalar"
source: content/D4-probabilistic-method/10-discrepancy/07-dsc-algorithms.md
source_hash: "4f3b37ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:dsc-spencer teoreminin ispatı, @alg:dsc-partial-search algoritmasının $n \le 20$ için yaptığı gibi, $2^n$ boyamanın hepsine bakar. Bu yüzden hızlı bir algoritma vermez. 25 yıl boyunca bilinen verimli algoritmalar yalnızca, rastgele bir boyamanın $\sqrt{n \ln n}$ mertebesine ulaştı.

## Bansal'ın algoritması ile Lovett ve Meka'nın algoritması

Bansal, polinom zamanda çalışan ve $n$ nokta üzerindeki $n$ küme için diskrepansı $O(\sqrt{n})$ olan bir boyama bulan rastgele bir algoritma verdi [@bansal2010]. Algoritması, $[-1, 1]^n$'deki bir vektörü küçük rastgele adımlarla hareket ettirir. Her adımın dağılımını bir yarı tanımlı program çözerek seçer ve kısmi boyama lemması programın bir çözümü olduğunu gösterir. Lovett ve Meka, ne yarı tanımlı program ne de boyamaların varlığı üzerine bir teorem gerektiren daha basit bir yürüyüş buldu [@lovettmeka2015]. Ana adımları, bileşenleri gerçek sayı olan bir kısmi boyamadır.

::: proposition prop:dsc-lovett-meka (Lovett ve Meka) {lean="none: a randomized algorithm with Gaussian walks; algorithms are not modeled"}
$v_1, \dots, v_m$, $\mathbb{R}^n$'de vektörler, $x_0 \in [-1, 1]^n$ olsun ve $c_1, \dots, c_m \ge 0$ sayıları şunu sağlasın:
$$ \sum_{i=1}^{m} \exp(-c_i^2/16) \le \frac{n}{16} . $$
$\delta > 0$ olsun. Rastgele bir algoritma, en az $1/10$ olasılıkla, her $i$ için $\lvert (x - x_0) \cdot v_i \rvert \le c_i \lVert v_i \rVert$ ve en az $n/2$ tane $j$ indisi için $\lvert x_j \rvert \ge 1 - \delta$ olan bir $x \in [-1, 1]^n$ noktası bulur. Çalışma süresi $m$, $n$ ve $1/\delta$'nın bir polinomudur.
:::

Bu sonucu ispatsız veriyoruz [@lovettmeka2015, Teorem 4]. Bir küme sistemi için $v_i$, $S_i$'nin sıfırlardan ve birlerden oluşan vektörü olsun; böylece $\lVert v_i \rVert = \sqrt{\lvert S_i \rvert} \le \sqrt{n}$'dir. $m = n$ için koşul, bütün $c_i$'ler $4 \sqrt{\ln 16} = 6.66$'ya eşit olduğunda sağlanır. O zaman ilk adım her toplamı en çok $6.66 \sqrt{n}$ kadar oynatır ve koordinatların en az yarısını $\pm 1$'e yaklaştırır. @thm:dsc-spencer teoreminin ispatındaki gibi, adımı kalan koordinatlar üzerinde tekrarlarız ve en sonda yuvarlarız. $c_i$ sayıları, @thm:dsc-spencer teoreminin ispatındaki $\lambda$ gibi, adımdan adıma yavaş büyür ve adımların sınırlarının toplamı yine $O(\sqrt{n})$ olur.

## Yürüyüş

Lovett ve Meka'nın yürüyüşü, her $i$ için $\lvert (x - x_0) \cdot v_i \rvert \le c_i \lVert v_i \rVert$ olan $x \in [-1, 1]^n$ noktalarının politopunda geçer. $x_0$'da başlar ve küçük Gauss adımları atar. Bir koordinat $\pm 1$'e ulaştığında donar. Bir kümenin kısıtı sınırına ulaştığında küme sıkıdır. Sonraki her adım donmuş koordinatlara ve sıkı kümelere ortogonaldir, dolayısıyla yürüyüş ulaştığı yüzlerin üzerinde kalır. Yürüyüş politopun yüzleri boyunca ilerlediği için ona ayrıt yürüyüşü denir. $c_i$'ler üzerindeki koşul, az sayıda kümenin sıkı hâle gelmesini, dolayısıyla birçok koordinatın donmasını sağlar.

Program, yürüyüşün basit bir biçimini, $x_0 = 0$ ve bütün kümeler için ortak bir $b$ sınırıyla küme sistemleri üzerinde çalıştırır. Tam bir boyama için her koordinatın donması gerekir. Bu yüzden yürüyüş bundan önce politopun bir köşesine ulaştığında program sınırı yükseltir.

::: algorithm alg:dsc-walk (Basit bir ayrıt yürüyüşü)
1. donmuş nokta ve sıkı küme olmadan, $x = 0$ ve $b = \delta$ olsun
2. her nokta donmuşsa $x$ boyamasını ve $b$ sınırını döndürün
3. donmuş koordinatlar ve sıkı kümeler $\mathbb{R}^n$'yi geriyorsa $b \leftarrow b + \delta$ yapın ve hiçbir küme sıkı olmasın
4. bileşenleri bağımsız ve standart normal dağılımlı bir $u$ vektörü çekin, onu donmuş koordinatlara ve sıkı kümelere ortogonal olan uzaya izdüşürün ve $\gamma$ ile çarpın
5. $x$'i $[-1, 1]^n$'de tutan ve her $\lvert x(S_i) \rvert \le b$ eşitsizliğini koruyan en büyük $\tau \le 1$ ile $x \leftarrow x + \tau u$ yapın
6. $x_j = \pm 1$ olan her noktayı dondurun, $\lvert x(S_i) \rvert = b$ olan her kümeyi sıkı yapın ve adım 2'ye gidin
:::

$b$ sınırı yalnızca büyür ve her adım, her küme için $\lvert x(S_i) \rvert \le b$ eşitsizliğini korur. Dolayısıyla yürüyüşün döndürdüğü boyamanın diskrepansı en çok son sınır kadardır. @fig:dsc-walk karede bir yol gösteriyor.

::: figure fig:dsc-walk {fig=d4-dsc-walk width=1}
$n = 2$ nokta ve yalnızca $S = \{1, 2\}$ kümesi için, $\delta = 1/2$ ve $\gamma = 0.1$ büyüklüğünde adımlarla @alg:dsc-walk yürüyüşü (tohum 4). Yürüyüş $\lvert x_1 + x_2 \rvert \le 1/2$ şeridinde 0'da başlar, şeridin kenarına kadar dolaşır, sonra kenar boyunca $x_1 = 1$ kenarına ilerler. Orada bir köşede durur, bu yüzden sınır 1'e yükselir; bu, daha açık renkli şerittir. Sonra karenin bu kenarından aşağıya, $(1, -1)$ köşesine iner. Yolun 92 adımı vardır ve sınır bir kez yükselir.
:::

`examples/D4/discrepancy` içindeki `Walk` fonksiyonu, donmuş koordinatların ve sıkı kümelerin gerdiği uzayın bir ortonormal tabanını tutar. Her yeni kısıtı, doğruluk için iki kez yapılan Gram-Schmidt adımıyla ekler ve bir sınıra uzaklığı en çok $10^{-9}$ olan bir değeri sınırın üzerinde sayar. Bir adım şöyledir.

```go file=examples/D4/discrepancy/discrepancy.go region=walk
u := make([]float64, n)
for k := range u {
    u[k] = rng.NormFloat64()
}
for _, q := range basis {
    d := dot(q, u)
    for k := range u {
        u[k] -= d * q[k]
    }
}
tau := 1.0
for j := range u {
    u[j] *= gamma
    if !frozen[j] && u[j] != 0 {
        tau = min(tau, (math.Copysign(1, u[j])-x[j])/u[j])
    }
}
for i, set := range s.Sets {
    if d := sumF(set, u); !tight[i] && d != 0 {
        tau = min(tau, (math.Copysign(bound, d)-sumF(set, x))/d)
    }
}
for j := range x {
    x[j] += tau * u[j]
}
```

Test, yürüyüşü, $\delta = \sqrt{50}$ ve $\gamma = 0.1$ ile, 50 nokta üzerinde 50 kümeden oluşan on rastgele sistemde çalıştırır. Yürüyüşün tam bir boyamada bittiğini, her küme toplamının en çok son sınır kadar olduğunu ve bu sınırın en az $\delta$ olduğunu kontrol eder. $b$'nin kaç kez yükseldiği üzerine bir sınır ispatlamıyoruz. @exr:dsc-compute-walk yürüyüşü başka boyamalarla karşılaştırır.

## Bölümün ele almadıkları

Geometrik diskrepans, $n$ noktanın birim karede, bütün dikdörtgenlere, disklere ya da başka şekillere göre ne kadar dengeli dağılabileceğini sorar; Matoušek'in kitabı bunu ele alır [@matousek1999]. Komlós sanısı, uzunluğu en çok 1 olan bütün $v_j$ vektörleri için, $\sum_j x_j v_j$'nin bütün bileşenleri mutlak bir sabitle sınırlı olacak biçimde $x_j$ işaretleri ister. Beck ve Fiala sanısı ondan çıkar ve Komlós sanısı henüz çözülmemiştir. Banaszczyk'in teoremi onun için $O(\sqrt{\log n})$ sınırını verir [@banaszczyk1998].

::: check chk:dsc-algorithms
1. $c = 4 \sqrt{\ln 16}$ için $n \exp(-c^2/16) \le n/16$ olduğunu kontrol edin ve $c$'yi hesaplayın.
2. @fig:dsc-walk içinde yürüyüş, şeridin kenarında $x_1 = 1$ kenarına ulaştığında neden bir köşededir?
3. @alg:dsc-walk algoritmasının her adımı sıkı kümelerin toplamlarını neden değiştirmez?
:::
