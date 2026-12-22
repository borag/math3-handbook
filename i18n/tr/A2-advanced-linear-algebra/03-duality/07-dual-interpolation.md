---
title: Hiperdüzlemler ve interpolasyon
source: content/A2-advanced-linear-algebra/03-duality/07-dual-interpolation.md
source_hash: "b97c2487"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda dualiteyi iki somut iş için kullanırız. Birincisi, bir doğrusal denklem sisteminin çözüm kümesini fonksiyonellerin çekirdeklerinin kesişimi olarak betimlemektir. İkincisi, verilen değerlerden geçen bir polinomu bulmak ve onun integralini almaktır. İkisi de tek bir olguya dayanır: $V^{*}$'nin bir tabanının $V$ içinde bir dual tabanı vardır.

## Hiperdüzlemler

N2, $\mathbb{R}^n$'nin orijininden geçen bir [[hyperplane>|hiperdüzlem]]i, $a \neq 0$ olmak üzere tek bir $a \cdot x = 0$ denkleminin çözümlerinin kümesi olarak tanımlar. Bu bölümün diliyle bu küme, sıfırdan farklı bir fonksiyonelin çekirdeğidir. Bu betimleme her vektör uzayında işe yarar.

::: proposition prop:dual-hyperplane (Hiperdüzlemler fonksiyonellerin çekirdekleridir)
$H$, $V$'nin bir alt uzayı olsun. O zaman $H$, ancak ve ancak koboyutu 1 ise sıfırdan farklı bir fonksiyonelin çekirdeğidir. Sıfırdan farklı iki fonksiyonelin çekirdekleri, ancak ve ancak her biri ötekinin sıfırdan farklı bir katıysa aynıdır.
:::

::: proof
$\varphi \neq 0$ ise @sec:dual-functionals kısmında gösterildiği gibi $V / \ker \varphi \cong F$ olur, dolayısıyla $\ker \varphi$'nin koboyutu 1'dir. Tersine, $V/H$'nin boyutu 1 ise bir $\lambda \colon V/H \to F$ izomorfizması seçin. $q \colon V \to V/H$ bölüm dönüşümüyle $\varphi = \lambda \circ q$ fonksiyoneli sıfırdan farklıdır ve çekirdeği $H$'dir.

$\varphi$ ve $\psi$, çekirdekleri aynı $H$ olan, sıfırdan farklı iki fonksiyonel olsun ve $\varphi(v) \neq 0$ olacak biçimde bir $v$ seçin. O zaman $v \notin H$ olur ve $H$'nin koboyutu 1 olduğundan $V = H + Fv$ olur. $\psi - \frac{\psi(v)}{\varphi(v)} \varphi$ fonksiyoneli $H$ üzerinde ve $v$'de sıfırdır, dolayısıyla sıfırdır. Burada $\psi(v) \neq 0$'dır, çünkü $v \notin \ker \psi$.
:::

::: lean prop:dual-hyperplane
:::

Şimdi $n$ boyutlu bir $V$ uzayı üzerinde $m$ tane $\varphi_1, \dots, \varphi_m$ fonksiyoneli alın. Şu homojen sistemin çözüm kümesi
$$ \varphi_1(v) = 0, \quad \dots, \quad \varphi_m(v) = 0 $$
çekirdeklerin kesişimidir, yani $\varphi_i$'lerin gerdiği $U$ uzayının $Z(U)$ ortak sıfır kümesidir. @prop:dual-annihilator-match ispatı gereğince boyutu $n - \dim U$'dur. Sözle: öncekilerden bağımsız olan her denklem boyutu 1 azaltır. Öncekilerin bileşimi olan denklemler boyutu hiç azaltmaz. Bu yine rank-sıfırlık teoremidir, bu kez denklemler tarafından bakılmıştır.

::: example ex:dual-two-planes (İki düzlem bir doğruda kesişir)
$\mathbb{R}^3$ içinde $\varphi_1 = x - z$ ve $\varphi_2 = y - z$ alın. Bunlar bağımsızdır, bu yüzden $\varphi_1 = \varphi_2 = 0$ sisteminin çözüm kümesinin boyutu $3 - 2 = 1$'dir. Bu küme, iki çekirdeğin de içinde yer alan, $(1, 1, 1)$'in gerdiği doğrudur. $x - y = 0$ denklemini eklemek hiçbir şeyi değiştirmez, çünkü $x - y = \varphi_1 - \varphi_2$'dir. @fig:dual-hyperplanes-meet içindeki resim iki düzlemi ve kesişim doğrularını gösteriyor.
:::

::: figure fig:dual-hyperplanes-meet {fig=a2-dual-hyperplanes-meet width=0.55}
$\varphi_1 = x - z$ ve $\varphi_2 = y - z$ fonksiyonellerinin çekirdekleri, $\mathbb{R}^3$'ün orijininden geçen iki düzlemdir. Bu düzlemler, iki denklemin çözüm kümesi olan, $(1, 1, 1)$'in gerdiği doğruda kesişir.
:::

Bu doğru, $\varphi_1$ ve $\varphi_2$'nin gerdiği $U$ fonksiyoneller düzlemi için $Z(U)$'dur. $x - z = (x - y) + (y - z)$ olduğundan bu $U$, @ex:dual-annihilator-line örneğindeki $L^0$ sıfırlayanıdır ve gerçekten $Z(L^0) = L$ olur.

## Dual taban olarak Lagrange interpolasyonu

$\mathcal{P}_n$, $F$ üzerinde derecesi en çok $n$ olan polinomların uzayı olsun. Boyutu $n + 1$'dir. $F$ içinde $n + 1$ tane farklı $t_0, \dots, t_n$ düğümü seçin. $\operatorname{ev}_{t_0}, \dots, \operatorname{ev}_{t_n}$ değerlendirme fonksiyonelleri $\mathcal{P}_n$ üzerinde $n + 1$ fonksiyoneldir. Bunlar $\mathcal{P}_n^{*}$'nin bir tabanını oluşturuyorsa, @thm:dual-double-dual gereğince $\mathcal{P}_n$'nin tek bir tabanının dual tabanıdırlar: $l_i(t_j) = \delta_{ij}$ koşulunu sağlayan $l_0, \dots, l_n$ polinomlarının. Bu polinomları yazmak kolaydır:
$$ l_i(x) = \prod_{k \neq i} \frac{x - t_k}{t_i - t_k} . $$ {#eq:dual-lagrange}
Çarpımda derecesi 1 olan $n$ çarpan vardır, bu yüzden $l_i$, $\mathcal{P}_n$ içindedir. $x = t_i$ noktasında her çarpan 1'dir. Başka bir $t_j$ düğümünde $k = j$ olan çarpan 0'dır.

::: definition def:dual-lagrange-basis (Lagrange tabanı)
@eq:dual-lagrange ile verilen $l_0, \dots, l_n$ polinomlarına, $t_0, \dots, t_n$ düğümleri için $\mathcal{P}_n$'nin **Lagrange tabanı** (Lagrange basis) denir.
:::

::: lean def:dual-lagrange-basis
:::

::: proposition prop:dual-lagrange (Lagrange interpolasyonu)
$t_0, \dots, t_n$, $F$'nin farklı elemanları olsun. $l_0, \dots, l_n$ polinomları $\mathcal{P}_n$'nin bir tabanını oluşturur ve $\operatorname{ev}_{t_0}, \dots, \operatorname{ev}_{t_n}$ fonksiyonelleri bu tabanın dual tabanıdır. Dolayısıyla $\mathcal{P}_n$ içindeki her $p$ ve $\mathcal{P}_n$ üzerindeki her $\Lambda$ fonksiyoneli için şu eşitlikler geçerlidir:
$$ p = \sum_{i=0}^{n} p(t_i) \, l_i , \qquad \Lambda = \sum_{i=0}^{n} \Lambda(l_i) \, \operatorname{ev}_{t_i} . $$ {#eq:dual-lagrange-expansions}
:::

::: proof
$l_i$ polinomları bağımsızdır: $\sum_i c_i l_i = 0$ ise $t_j$ noktasında değerlendirilince $c_j = 0$ bulunur. Bunlar $n + 1$ boyutlu bir uzayda $n + 1$ bağımsız vektördür, dolayısıyla bir taban oluştururlar. $\operatorname{ev}_{t_j}(l_i) = l_i(t_j) = \delta_{ij}$ eşitlikleri, değerlendirme fonksiyonellerinin dual taban olduğunu söyler. İki formül, bu taban çifti için yazılmış @eq:dual-expansions eşitlikleridir.
:::

::: lean prop:dual-lagrange
:::

@eq:dual-lagrange-expansions içindeki birinci formül, S17'deki interpolasyon teoremidir (@thm:rft-interpolation), ama artık herhangi bir cisim üzerinde. $y_0, \dots, y_n$ değerleri verildiğinde $\sum_i y_i l_i$ polinomu, $\mathcal{P}_n$ içinde düğümlerde bu değerleri alan tek polinomdur. Buradaki ispat köklerle bir teklik argümanı gerektirmez: teklik, değerlendirme fonksiyonellerinin bağımsızlığıdır. @fig:dual-lagrange-basis içindeki resim, 0, 1, 2, 3 düğümleri için Lagrange tabanını gösteriyor.

::: figure fig:dual-lagrange-basis {fig=a2-dual-lagrange-basis width=0.85}
0, 1, 2, 3 düğümleri için $\mathcal{P}_3$'ün Lagrange tabanı. Üçüncü derece $l_i$ polinomu $i$ düğümünde 1 değerini, diğer üç düğümde 0 değerini alır. Örneğin $l_0 = 1 - \frac{11}{6} x + x^2 - \frac{1}{6} x^3$.
:::

Program, her $l_i$'nin katsayılarını @eq:dual-lagrange çarpımını açarak, Bölüm 1'deki herhangi bir cisim üzerinde hesaplar. Her $l_i$ yaklaşık $n^2$ cisim işlemi gerektirir.

::: algorithm alg:dual-lagrange (Lagrange tabanı ve kuadratür ağırlıkları)
1. $i = 0, \dots, n$ için
2. | $p = 1$ ve $d = 1$ olsun
3. | her $k \neq i$ için
4. | | $p$ yerine $p \cdot (x - t_k)$, $d$ yerine $d \cdot (t_i - t_k)$ koyun
5. | $l_i = p / d$ olsun
6. | değerlendirme fonksiyonelleri cinsinden yazılacak $\Lambda$ fonksiyoneli için $w_i = \Lambda(l_i)$ ağırlığı olsun
7. $l_0, \dots, l_n$ ve $w_0, \dots, w_n$ değerlerini döndürün
:::

```go file=examples/A2/dual/dual.go region=lagrange
for i := 0; i < n; i++ {
    p := []E{f.One()} // the product of (x - t_k) over k != i
    den := f.One()    // the product of (t_i - t_k) over k != i
    for k := 0; k < n; k++ {
        if k == i {
            continue
        }
        q := make([]E, len(p)+1)
        for j := range q {
            q[j] = f.Zero()
        }
        for j, c := range p { // q = p * (x - t_k)
            q[j+1] = f.Add(q[j+1], c)
            q[j] = f.Add(q[j], f.Neg(f.Mul(t[k], c)))
        }
        p = q
        den = f.Mul(den, f.Add(t[i], f.Neg(t[k])))
    }
    inv := f.Inv(den) // nonzero, since the nodes are distinct
    for j := range p {
        p[j] = f.Mul(inv, p[j])
    }
    l[i] = p
}
```

## Kuadratür kuralları

@eq:dual-lagrange-expansions içindeki ikinci formül, $\mathcal{P}_n$ üzerindeki her fonksiyonelin düğümlerdeki değerlendirme fonksiyonellerinin bir bileşimi olduğunu söyler. $\Lambda$ olarak, gerçek polinomlar üzerinde $[a, b]$ aralığındaki integrali alın. O zaman
$$ \int_a^b p(x) \, dx = \sum_{i=0}^{n} w_i \, p(t_i) , \qquad w_i = \int_a^b l_i(x) \, dx , $$ {#eq:dual-quadrature}
eşitliği derecesi en çok $n$ olan her $p$ için geçerlidir. Bu biçimdeki bir formüle kuadratür kuralı denir. $w_i$ ağırlıkları, integralin değerlendirme fonksiyonellerinden oluşan dual tabandaki koordinatlarıdır, dolayısıyla vardırlar ve tektirler.

::: example ex:dual-simpson (Simpson kuralı)
$[a, b] = [0, 1]$ aralığını ve $0, \frac12, 1$ düğümlerini alın. O zaman $l_0 = 2(x - \frac12)(x - 1)$, $l_1 = -4x(x - 1)$ ve $l_2 = 2x(x - \frac12)$ olur. Bunların integralleri şunlardır:
$$ w_0 = 2 \Big( \frac13 - \frac34 + \frac12 \Big) = \frac16 , \qquad w_1 = -4 \Big( \frac13 - \frac12 \Big) = \frac23 , \qquad w_2 = \frac16 , $$
sonuncusu simetriden gelir. Böylece
$$ \int_0^1 p(x) \, dx = \frac{p(0) + 4p(\frac12) + p(1)}{6} $$
eşitliği derecesi en çok 2 olan her $p$ için geçerlidir. Bu, N1'deki [[simpson-rule>|Simpson kuralı]]dır. @fig:dual-simpson içindeki resim, kuralın bir üçüncü derece polinomda da kesin sonuç verdiğini gösteriyor.
:::

Kural üçüncü derece polinomlarda da kesin sonuç verir ve dualite bunun nedenini açıkça gösterir. $c(x) = x(x - \frac12)(x - 1)$ üçüncü derece polinomu üç düğümün hepsinde 0'dır, bu yüzden kural onun için 0 verir. İntegrali de $\frac14 - \frac12 + \frac14 = 0$'dır. Derecesi en çok 2 olan polinomlar $c$ ile birlikte $\mathcal{P}_3$'ü gerer ve kuralın iki tarafı da doğrusaldır. Böylece kural $\mathcal{P}_3$ üzerinde kesindir. $x^4$ için kesin değildir: kural $\frac{0 + 4/16 + 1}{6} = \frac{5}{24}$ verir, integral ise $\frac15$'tir.

::: figure fig:dual-simpson {fig=a2-dual-simpson width=0.8}
Üçüncü derece bir $g = \frac12 + 3x - 6x^2 + \frac72 x^3$ polinomu ve $0$, $\frac12$, $1$ noktalarında $g$ ile aynı değerleri alan $p$ parabolü. $g - p$ farkı $x(x - \frac12)(x - 1)$'in bir katıdır ve bu polinomun $[0, 1]$ üzerindeki integrali 0'dır. Bu yüzden $g$'nin altındaki gölgeli alan $p$'nin altındaki alana eşittir ve Simpson kuralı ikisini de verir.
:::

Resim bunu tek bir üçüncü derece polinom için gösteriyor. Go paketinin testleri $\frac16, \frac23, \frac16$ ağırlıklarını, $1, x, x^2, x^3$ üzerindeki kesinliği ve $x^4$ için $\frac{5}{24}$ değerini, hepsini kesin rasyonel aritmetikle kontrol eder.

::: pitfall pit:dual-equal-nodes (Daha çok düğüm her zaman daha iyi sonuç vermez)
@eq:dual-quadrature, herhangi $n + 1$ farklı düğüm için $\mathcal{P}_n$ üzerinde kesindir. Eşit aralıklı çok sayıda düğüm almak cazip görünür. Büyük $n$ için bazı ağırlıklar negatif ve büyük olur ve bu durumda $p(t_i)$ değerlerindeki yuvarlama hataları büyük sayılarla çarpılır. Pratikte kullanılan kurallar çok sayıda kısa aralık üzerinde az düğüm kullanır ya da düğümleri, düzeyi 3 olan bir alıştırmadaki Gauss kurallarında olduğu gibi, özenle yerleştirir.
:::

::: check chk:dual-interpolation
1. 0 ve 1 düğümleri için $\mathcal{P}_1$'in Lagrange tabanını bulun ve $p(x) = 3 + 5x$ polinomunu bu tabanda yazın.
2. $\mathcal{P}_1$ üzerindeki $p \mapsto p(2)$ fonksiyonelini $\operatorname{ev}_0$ ile $\operatorname{ev}_1$'in bir bileşimi olarak yazın.
3. $\mathcal{P}_1$ üzerinde kesin olan $\int_0^1 p = w_0 p(0) + w_1 p(1)$ kuralının ağırlıklarını bulun. Bu, N1'deki hangi kuraldır?
:::
