---
title: Bölüntüler arasındaki eşlemeler
source: content/D2-combinatorics/05-partition-identities/02-ptid-bijections.md
source_hash: "410e9131"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üreteç fonksiyonları aynı olan iki bölüntü sınıfında, her büyüklükte aynı sayıda üye vardır. Seri hesabı bunu ispatlar ama bir sınıftan ötekine giden bir dönüşüm vermez. Bir eşleme daha fazlasını verir. Eşitliği açıklar, çoğu zaman başka istatistikleri de korur ve bir program onu çalıştırabilir. Bu kısım üç eşleme verir: eşlenik alma, her $k \ge 2$ için Glaisher dönüşümü ve tek sayı olan parçalar ile birbirinden farklı parçalar için Sylvester dönüşümü.

## Eşlenik alma

Eşlenik alma, bölüntüler arasındaki ilk eşlemedir. Ferrers diyagramını köşegeninde yansıtır ve parça sayısı ile en büyük parçanın rollerini değiş tokuş eder (@thm:conjugate-partition). Onu @prop:ptid-at-most-k-parts içinde kullandık ve @def:ptid-durfee-square içindeki Durfee karesi bu dönüşüm altında simetriktir. $\lambda' = \lambda$ olan bir bölüntü kendine eşleniktir (@ex:ptn-self-conjugate). Durfee karesi, kendine eşlenik bir bölüntüyü kareye ve birbirinin eşleniği olan iki parçaya ayırır. @exr:ptid-self-conjugate bu bölüntüleri iki yolla sayar.

## Her k için Glaisher eşlemesi

@thm:odd-equals-distinct, bir sayının bütün parçaları tek sayı olan bölüntülerinin sayısının, parçaları birbirinden farklı olan bölüntülerinin sayısına eşit olduğunu söyler. İspatı iki çarpımı karşılaştırdı ve D1 Bölüm 7 içindeki Glaisher dönüşümü bir eşleme verdi (@fig:gf-glaisher). İkisinin de her $k \ge 2$ için bir biçimi vardır. Bir parça $k$'ye bölünür ya da bölünmez, ve $k$ defadan az geçer ya da geçmez. $k = 2$ için çift parçası olmayan bölüntüler, bütün parçaları tek sayı olan bölüntülerdir; hiçbir parçası iki kez geçmeyen bölüntüler de parçaları birbirinden farklı olan bölüntülerdir.

::: proposition prop:ptid-k-regular (k'ye bölünmeyen parçalar)
$k \ge 2$ olsun. O zaman
$$ \prod_{j \ge 1} \frac{1 - q^{kj}}{1 - q^j} = \prod_{k \nmid j} \frac{1}{1 - q^j} . $$ {#eq:ptid-k-regular}
Yani her $n$ için, $n$'nin hiçbir parçası $k$ ya da daha çok kez geçmeyen bölüntüleri, $n$'nin $k$'ye bölünen parçası olmayan bölüntüleri kadardır.
:::

::: proof
Pay olan $(q^k; q^k)_\infty$, $k$'nin katları $m$ üzerinden $1 - q^m$ çarpanlarının çarpımıdır. Bunlar $(q; q)_\infty$ içindeki $k \mid j$ olan çarpanları sadeleştirir ve $k \nmid j$ olan çarpanlar kalır. Solda her çarpan $(1 - q^{kj})/(1 - q^j) = 1 + q^j + \dots + q^{(k-1)j}$ olur ve $j$ parçasının $0, 1, \dots, k - 1$ kez geçmesine izin verir. Sağda parçalar $k$'ye bölünmeyen sayılardır ve sayıları üzerinde bir sınır yoktur.
:::

::: lean prop:ptid-k-regular
:::

Glaisher dönüşümü, bir parçanın kopya sayısını $k$ tabanında yazar. Her pozitif $b$ tam sayısı, $k \nmid a$ olan tek bir $a$ ve tek bir $i \ge 0$ için $a k^i$ biçimindedir: bölüm tam sayı olduğu sürece $b$'yi $k$'ye bölün. Her $c \ge 0$ sayısının, $0 \le c_i < k$ basamaklarıyla, tek bir $c = c_0 + c_1 k + c_2 k^2 + \dots$ açılımı vardır.

::: theorem thm:ptid-glaisher (Glaisher eşlemesi) {lean="none: Mathlib has the count, already tied as prop:ptid-k-regular. The map `G_k`, with base-`k` digits of the multiplicities, is long"}
$k \ge 2$ olsun. $\lambda$, $n$'nin $k$'ye bölünen parçası olmayan bir bölüntüsü olsun ve $a$ parçası $0 \le c_i < k$ basamaklarıyla $c = c_0 + c_1 k + c_2 k^2 + \dots$ kez geçsin. Bu $c$ parçayı, her $i$ için $c_i$ tane $a k^i$ parçasıyla değiştirin. Bu, $n$'nin $k$'ye bölünen parçası olmayan bölüntülerinden $n$'nin hiçbir parçası $k$ ya da daha çok kez geçmeyen bölüntülerine bir $G_k$ eşlemesi verir.
:::

::: proof
Parçaların toplamı değişmez, çünkü $\sum_i c_i \, a k^i = a c$. Görüntünün bir $b$ parçası, $b = a k^i$ ve $k \nmid a$ olacak biçimde $a$ ve $i$'yi belirler. Dolayısıyla $b$ görüntüde tam olarak $c_i$ kez geçer ve $c_i < k$ olur. Ters dönüşüm için, bir $\mu$ bölüntüsünün $k \nmid a$ olan her $b = a k^i$ parçasını $k^i$ tane $a$ parçasıyla değiştirin. $a k^i$ parçası $\mu$ içinde $c_i < k$ kez geçiyorsa, $a$ sonuçta $c = \sum_i c_i k^i$ kez geçer ve $c$'nin $k$ tabanındaki basamakları $c_i$'dir. Böylece iki dönüşüm birbirini geri alır.
:::

@fig:ptid-glaisher, 25'in $5 + 5 + 3 + 3 + 3 + 1 + 1 + 1 + 1 + 1 + 1$ bölüntüsü üzerinde $G_2$'yi gösteriyor. 5 parçası $2 = 2^1$ kez, 3 parçası $3 = 2^0 + 2^1$ kez ve 1 parçası $6 = 2^1 + 2^2$ kez geçer. Görüntü $10 + 6 + 4 + 3 + 2$ olur.

::: figure fig:ptid-glaisher {fig=d2-ptid-glaisher width=0.9}
25'in, bütün parçaları tek sayı olan bir bölüntüsü olan $5 + 5 + 3 + 3 + 3 + 1 + 1 + 1 + 1 + 1 + 1$ üzerinde Glaisher dönüşümü $G_2$. Eşit parçalar, büyüklükleri sayılarındaki 2'nin kuvvetleri olan gruplar hâlinde birleştirilir. $10 + 6 + 4 + 3 + 2$ görüntüsünün her parçası, geldiği parçalar olarak çizilir ve tek sayı olan parçaya göre renklendirilir.
:::

`examples/D2/partitions` içindeki `Glaisher` fonksiyonu her parçanın kopya sayısını sayar ve sayıları $k$ tabanında yazar:

```go file=examples/D2/partitions/partitions.go region=glaisher
mult := map[int]int{}
for _, a := range lam {
    mult[a]++
}
var out []int
for a, c := range mult {
    for b := a; c > 0; b, c = b*k, c/k {
        for range c % k {
            out = append(out, b)
        }
    }
}
```

Testler, $k = 2, 3, 4$ için $n \le 30$ sayılarının $k$'ye bölünen parçası olmayan bütün bölüntülerinde $G_k$'yi ve tersini çalıştırır. Her görüntüde hiçbir parçanın $k$ kez geçmediğini, ters dönüşümün bölüntüyü geri verdiğini ve iki sınıfın aynı büyüklükte olduğunu kontrol ederler.

## Sylvester eşlemesi

Glaisher dönüşümü bölüntünün biçimini kaybeder: $2^j$ parçalı $1 + 1 + \dots + 1$ bölüntüsünün görüntüsü tek bir $2^j$ parçasıdır. J. J. Sylvester, bütün parçaları tek sayı olan bölüntülerden parçaları birbirinden farklı olan bölüntülere giden ve daha çok bilgiyi koruyan ikinci bir eşleme buldu [@sylvester1882]. Onu @fig:ptid-sylvester içindeki çizimle anlatıyoruz. Tek sayı olan her $2m + 1$ parçasını, bir sütunda ortalanmış, merkezin her iki yanında $m$ hücre olan bir hücre satırı olarak çizin.

::: figure fig:ptid-sylvester {fig=d2-ptid-sylvester width=0.9}
22'nin, bütün parçaları tek sayı olan bir bölüntüsü olan $7 + 5 + 5 + 3 + 1 + 1$ üzerinde Sylvester dönüşümü. Her parça bir sütunda ortalanmış bir satırdır. Hücreler, her biri renkli olan gamalara bölünür: gama, bir satırdan aşağı inen bir sütun ile o satırın bir yanındaki hücrelerden oluşur. Gamalar $9, 6, 4, 2, 1$ hücre içerir ve $9 + 6 + 4 + 2 + 1$ görüntüdür.
:::

Hücreler, merkezin iki yanı arasında dönüşümlü olan gamalara bölünür. İlk gama, merkez sütun ile üst satırın sağ yarısıdır. İkinci gama, merkezin solundaki sütunun ikinci satırdan aşağı olan kısmı ile üst satırın sol yarısıdır. $2, 3, \dots$ satırlarından geriye kalan, yine tek sayı olan parçaların ortalanmış bir çizimidir. Böyle her satır iki hücre kaybetmiştir: merkez sütundaki ve onun solundaki hücre. Bir hücreli satır da yok olmuştur. Kalanla aynı işlemi tekrarlayın.

Sayılarla anlatalım: $\lambda = (\lambda_1, \dots, \lambda_\ell)$ bölüntüsünün bütün parçaları tek sayı olsun, $\lambda_1 = 2m_1 + 1$ olsun ve $\ell_3$, en az 3 olan parçaların sayısı olsun. İlk gama $d_1 = \ell + m_1$ hücre içerir. $\lambda_1 = 1$ ise ikinci gama yoktur ve dönüşüm durur. Aksi hâlde ikinci gama $d_2 = (\ell_3 - 1) + m_1$ hücre içerir ve kalan, bütün parçaları tek sayı olan şu bölüntüdür:
$$ \lambda^- = (\lambda_2 - 2, \lambda_3 - 2, \dots, \lambda_{\ell_3} - 2) $$ {#eq:ptid-sylvester-rest}
$S$ dönüşümü $\lambda$'yı, $d_1, d_2$ ve ardından $S(\lambda^-)$ parçalarından oluşan bölüntüye gönderir. $7 + 5 + 5 + 3 + 1 + 1$ için ilk iki gama $6 + 3 = 9$ ve $3 + 3 = 6$ hücre içerir ve kalan $3 + 3 + 1$'dir. Bu $4$ ve $2$ verir, kalan $1$'dir ve bu $1$ verir. Yani $S(\lambda) = 9 + 6 + 4 + 2 + 1$.

Parçaları birbirinden farklı olan bir bölüntünün parçaları arasında ardışık tam sayılardan oluşan, genişletilemeyen bir bloğa o bölüntünün bir öbeği deyin. $9 + 6 + 4 + 2 + 1$ görüntüsünün $9$, $6$, $4$ ve $2 + 1$ olmak üzere dört öbeği vardır ve $7 + 5 + 5 + 3 + 1 + 1$ bölüntüsünün $7, 5, 3, 1$ olmak üzere dört farklı parçası vardır. Bu bir rastlantı değildir.

::: theorem thm:ptid-sylvester (Sylvester eşlemesi) {lean="none: this library has only the equality of the two counts, not the bijection of Sylvester"}
$S$ dönüşümü, $n$'nin bütün parçaları tek sayı olan bölüntülerinden $n$'nin parçaları birbirinden farklı olan bölüntülerine bir eşlemedir. $\lambda$'nın farklı parçalarının sayısı, $S(\lambda)$'nın öbeklerinin sayısına eşittir.
:::

::: proof
Her hücre tek bir gamada bulunur, bu yüzden $S(\lambda)$, $n$'nin bir bölüntüsüdür. Parçalarının kesin olarak azaldığını gösteriyoruz. Önce, $d_1 - d_2 = \ell - \ell_3 + 1 \ge 1$. $\lambda^-$ boşsa $d_2 = m_1 \ge 1$ son parçadır. Aksi hâlde $\lambda^-$'nin $\ell_3 - 1$ parçası ve $\lambda_2 = 2m_2 + 1$ olmak üzere en büyük parçası $\lambda_2 - 2 = 2(m_2 - 1) + 1$'dir. Yani ilk gaması $d_3 = (\ell_3 - 1) + (m_2 - 1)$ hücre içerir ve $d_2 - d_3 = m_1 - m_2 + 1 \ge 1$ olur. $n$ üzerinden tümevarımla $S(\lambda^-)$'nın parçaları kesin olarak azalır, $S(\lambda)$'nın parçaları da öyle.

Sonra, $S$ birebirdir. $S(\lambda)$'nın tek bir $d_1$ parçası varsa $\lambda$, $d_1$ parçalı $1 + \dots + 1$'dir. Aksi hâlde $(d_3, d_4, \dots) = S(\lambda^-)$, tümevarımla $\lambda^-$'yi belirler. O zaman $m_1 = d_2 - (\ell_3 - 1)$ olur, burada $\ell_3 - 1$, $\lambda^-$'nin parça sayısıdır ve $\lambda$'nın 1'e eşit $d_1 - d_2 - 1 = \ell - \ell_3$ parçası vardır. Bu sayılar $\lambda$'yı belirler. @thm:odd-equals-distinct gereğince iki sınıf aynı büyüklükte sonlu kümelerdir, bu yüzden birebir $S$ dönüşümü bir eşlemedir.

Öbekler için şuna dikkat edin: $d_1 - d_2 - 1$, $\lambda$'nın 1 parçalarının sayısıdır ve $d_2 - d_3 - 1 = m_1 - m_2 = (\lambda_1 - \lambda_2)/2$. Yani $d_1$'den sonra ancak ve ancak 1 bir parça ise, $d_2$'den sonra da ancak ve ancak $\lambda_1 > \lambda_2$ ise bir boşluk vardır. Öbek sayısı, boşluk sayısının 1 fazlasıdır. Tümevarımla $S(\lambda^-)$'nın öbek sayısı $\lambda^-$'nin farklı parça sayısıdır ve $\lambda^-$'nin farklı parçaları, $\lambda_2, \dots, \lambda_{\ell_3}$ farklı parçalarının 2 eksiğidir. İki boşluğu eklemek 1 parçasını ve $\lambda_2$'den farklı olduğunda $\lambda_1$ parçasını sayar. $\ell_3 \le 1$ olan durumlarda görüntüde en çok iki parça vardır ve aynı biçimde çıkar.
:::

Birebirlik ispatı, bir eşleme elde etmek için @thm:odd-equals-distinct içindeki sayımı kullandı. @exr:ptid-sylvester-bijection ters dönüşümü doğrudan kurar, böylece teorem o sayımın ikinci bir ispatını verir. `Sylvester` fonksiyonu özyinelemeli anlatımı izler:

```go file=examples/D2/partitions/partitions.go region=sylvester
var out []int
for len(lam) > 0 {
    m := (lam[0] - 1) / 2 // the right half of the top row
    l3 := 0               // the number of parts >= 3
    for l3 < len(lam) && lam[l3] >= 3 {
        l3++
    }
    out = append(out, len(lam)+m)
    if m == 0 {
        break
    }
    out = append(out, l3+m-1)
    rest := make([]int, 0, l3)
    for _, a := range lam[1:l3] {
        rest = append(rest, a-2)
    }
    lam = rest
}
```

Testler `Sylvester`'ı ve tersini, $n \le 40$ sayılarının, bütün parçaları tek sayı olan bölüntülerinin hepsine uygular. Görüntünün parçalarının birbirinden farklı olduğunu, gidiş dönüşün bölüntüyü geri verdiğini ve öbeklerin farklı parçalarla eşleştiğini kontrol ederler.

::: check chk:ptid-bijections
1. $G_2$'yi $3 + 3 + 3 + 3 + 1$ bölüntüsüne ve $G_3$'ü $2 + 2 + 2 + 2$ bölüntüsüne uygulayın.
2. Sylvester dönüşümünü $3 + 3 + 3$ bölüntüsüne uygulayın ve görüntünün öbeklerini sayın.
3. Sylvester dönüşümü, bütün parçaları tek sayı olan hangi bölüntüyü $5 + 4 + 3$'e gönderir?
:::
