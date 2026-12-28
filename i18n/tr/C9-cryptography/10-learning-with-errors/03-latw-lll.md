---
title: Kafes indirgeme
source: content/C9-cryptography/10-learning-with-errors/03-latw-lll.md
source_hash: "6e0b9d90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayara örnek kafesin kötü tabanı $(23, 14)$, $(37, 23)$'ü verin. İyi taban $(1, 3)$, $(3, -2)$'yi bulabilir mi? Düzlemde cevap, Lagrange ve Gauss'un bildiği bir yöntemdir: uzun vektörden kısa vektörün bir katını çıkarın, sıra değişince yerlerini değiştirin ve bunu yineleyin. 1982'de A. K. Lenstra, H. W. Lenstra ve L. Lovász bu yöntemi, $2^{(n-1)/2}$ çarpanı pahasına, her boyutta ve polinom zamanda çalışır hâle getirdi [@lenstralenstralovasz1982]. Bu kısım onların teoremini ispatlar, en yakın vektör problemini aynı çarpanla çözer ve ikisini de nonce'ları fazla kısa olan oyuncak bir imza şemasını kırmak için kullanır.

## Gram-Schmidt vektörleri

$b_1, \ldots, b_n$, $\mathbb{R}^n$'de tam ranklı bir $L$ kafesinin bir tabanı olsun. @alg:gram-schmidt ile verilen Gram-Schmidt yöntemi, sondaki uzunluğa bölme olmadan, şu vektörleri verir:
$$ b_1^* = b_1, \qquad b_i^* = b_i - \sum_{j < i} \mu_{ij} b_j^*, \qquad \mu_{ij} = \frac{\langle b_i, b_j^* \rangle}{\langle b_j^*, b_j^* \rangle} \quad (j < i). $$ {#eq:latw-gram-schmidt}
@thm:gram-schmidt gereğince $b_1^*, \ldots, b_n^*$ vektörleri birbirine diktir ve her $i$ için $b_1^*, \ldots, b_i^*$ vektörleri $b_1, \ldots, b_i$ ile aynı uzayı gerer. $b_i^*$ vektörü, $b_i$'nin $b_1, \ldots, b_{i-1}$'e dik olan parçasıdır. Genellikle $L$'nin bir vektörü değildir.

$\mu_{ii} = 1$ ve $j > i$ için $\mu_{ij} = 0$ koyun. O zaman $b_i = \sum_j \mu_{ij} b_j^*$, yani $B = M B^*$ olur; burada $M = (\mu_{ij})$, köşegeninde birler olan bir alt üçgensel matristir ve $B^*$'ın satırları $b_i^*$'lardır. Üç olgu çıkar.

1. $\det L = \lvert b_1^* \rvert \lvert b_2^* \rvert \cdots \lvert b_n^* \rvert$. Gerçekten de $\det M = 1$'dir, bu yüzden $\lvert \det B \rvert = \lvert \det B^* \rvert$ olur; $B^*$'ın satırları birbirine diktir, bu yüzden $(\det B^*)^2 = \det (B^* B^{*T}) = \prod_i \lvert b_i^* \rvert^2$ olur.
2. $\lambda_1(L) \ge \min_i \lvert b_i^* \rvert$. $v = \sum_i a_i b_i$, $L$'nin sıfırdan farklı bir vektörü, $k$ de $a_k \ne 0$ olan en büyük indis olsun. $i < k$ olan $b_i$ vektörleri $b_1^*, \ldots, b_{k-1}^*$'ın gerdiği uzaydadır, bu yüzden $b_k^*$'a diktir; ayrıca $\langle b_k, b_k^* \rangle = \lvert b_k^* \rvert^2$'dir. Dolayısıyla $\langle v, b_k^* \rangle = a_k \lvert b_k^* \rvert^2$ olur. Cauchy-Schwarz eşitsizliği gereğince $\lvert v \rvert \lvert b_k^* \rvert \ge \lvert a_k \rvert \lvert b_k^* \rvert^2 \ge \lvert b_k^* \rvert^2$, yani $\lvert v \rvert \ge \lvert b_k^* \rvert$ olur.
3. $j < k$ ve $c$ bir tam sayı ise $b_k$'nin yerine $b_k - c b_j$ koymak hiçbir $b_i^*$'ı değiştirmez. Yalnızca $l \le j$ için $\mu_{kl}$'yi değiştirir ve $\mu_{kl} - c \mu_{jl}$ yapar.

Örnek kafesin iyi tabanı için $b_1^* = (1, 3)$, $\mu_{21} = -\frac{3}{10}$ ve $b_2^* = (3, -2) + \frac{3}{10}(1, 3) = (\frac{33}{10}, -\frac{11}{10})$'dur. Uzunluklar $\sqrt{10}$ ve $\sqrt{12.1}$'dir ve çarpımları $11 = \det L$'dir. Kötü taban için $b_1^* = (23, 14)$, $\mu_{21} = \frac{1173}{725}$ ve $b_2^* = \frac{1}{725}(-154, 253)$'tür. Uzunlukları $26.93$ ve $0.4085$'tir, çarpımları yine $11$'dir. O zaman olgu 2 yalnızca $\lambda_1 \ge 0.4085$ der. Bir taban, Gram-Schmidt uzunlukları hızlı azalmadığında iyidir; indirgeme onların yavaş azalmasını sağlar.

## LLL algoritması

Şu iki koşul sağlandığında bir tabana, $\delta = \frac34$ parametresiyle, LLL-indirgenmiş denir.

- Büyüklük koşulu: her $j < i$ için $\lvert \mu_{ij} \rvert \le \frac12$.
- Lovász koşulu: $k = 2, \ldots, n$ için $\lvert b_k^* \rvert^2 \ge (\delta - \mu_{k,k-1}^2) \lvert b_{k-1}^* \rvert^2$.

Lovász koşulu, $b_k$'nin $b_1, \ldots, b_{k-2}$'ye dik olan parçası $b_k^* + \mu_{k,k-1} b_{k-1}^*$'ın, $b_{k-1}^*$'dan çok daha kısa olmadığını söyler. Çok daha kısa olsaydı, $b_{k-1}$ ile $b_k$'nin yerlerini değiştirmek daha kısa bir vektörü öne alırdı. **LLL algoritması** (LLL algorithm), büyüklük koşulunu çıkarmalarla, Lovász koşulunu ise yer değiştirmelerle sağlar.

::: algorithm alg:latw-lll (LLL indirgemesi)
1. girdi: tam sayı vektörlerinden oluşan bir $b_1, \ldots, b_n$ tabanı ve $\delta = \frac34$
2. $b_i^*$'ları ve $\mu_{ij}$'leri @eq:latw-gram-schmidt ile hesaplayın ve $k := 2$ koyun
3. $k \le n$ olduğu sürece:
4. $\quad$ $j = k - 1, k - 2, \ldots, 1$ için: $\lvert \mu_{kj} \rvert > \frac12$ ise $c := \lfloor \mu_{kj} \rceil$ koyun, $b_k$'nin yerine $b_k - c b_j$ ve $l \le j$ için $\mu_{kl}$'nin yerine $\mu_{kl} - c \mu_{jl}$ yazın
5. $\quad$ $\lvert b_k^* \rvert^2 \ge (\delta - \mu_{k,k-1}^2) \lvert b_{k-1}^* \rvert^2$ ise $k := k + 1$ koyun
6. $\quad$ değilse $b_{k-1}$ ile $b_k$'nin yerlerini değiştirin, $b_i^*$'ları ve $\mu_{ij}$'leri yeniden hesaplayın ve $k := \max(k - 1, 2)$ koyun
7. $b_1, \ldots, b_n$'yi döndürün
:::

Burada $\lfloor x \rceil = \lfloor x + \frac12 \rfloor$ en yakın tam sayıdır. Adım 4, $j = k - 1$'den aşağı doğru gider, çünkü $j$ için yapılan adım $\mu_{kl}$'yi yalnızca $l \le j$ için değiştirir. Adım 4 bittiğinde her $j < k$ için $\lvert \mu_{kj} \rvert \le \frac12$'dir. $k$, $n$'yi geçtiğinde her $k$, büyüklük adımından sonra adım 5'in testini geçmiştir ve daha önceki hiçbir şey o zamandan beri değişmemiştir, bu yüzden çıktı LLL-indirgenmiştir. Go kodu `math/big` ile kesin kesirler tutar.

```go file=examples/C9/lattices/lattice.go region=lll
// LLL reduces the basis b, whose rows are linearly independent vectors of
// integers, with the parameter delta, which the text takes to be 3/4. It
// returns the reduced basis and the number of swaps.
func LLL(b [][]int64, delta *big.Rat) ([][]int64, int) {
    b = clone(b)
    n := len(b)
    _, mu, bb := GramSchmidt(b)
    half := big.NewRat(1, 2)
    swaps := 0
    for k := 1; k < n; {
        // Size reduction: make |mu[k][j]| <= 1/2 for j = k-1, ..., 0.
        for j := k - 1; j >= 0; j-- {
            if new(big.Rat).Abs(mu[k][j]).Cmp(half) <= 0 {
                continue
            }
            c := round(mu[k][j])
            for l := range b[k] {
                b[k][l] -= c * b[j][l]
            }
            mu[k][j].Sub(mu[k][j], rat(c))
            for l := 0; l < j; l++ {
                mu[k][l].Sub(mu[k][l], new(big.Rat).Mul(rat(c), mu[j][l]))
            }
        }
        // The Lovasz condition: bb[k] >= (delta - mu[k][k-1]^2) bb[k-1].
        bound := new(big.Rat).Mul(mu[k][k-1], mu[k][k-1])
        bound.Sub(delta, bound)
        bound.Mul(bound, bb[k-1])
        if bb[k].Cmp(bound) >= 0 {
            k++
            continue
        }
        b[k], b[k-1] = b[k-1], b[k]
        swaps++
        _, mu, bb = GramSchmidt(b)
        k = max(k-1, 1)
    }
    return b, swaps
}
```

Go'daki indisler $0$'dan başlar, bu yüzden `k`, $1$'den $n - 1$'e kadar gider. Bir yer değiştirmeden sonra bütün Gram-Schmidt hesabını yeniden yapmak yavaş ama yalındır. Bir yer değiştirme yalnızca $b_{k-1}^*$, $b_k^*$ ve birkaç $\mu_{ij}$'yi değiştirir ve hızlı programlar yalnızca bunları günceller.

::: example ex:latw-lll-plane (Kötü taban üzerinde LLL)
$b_1 = (23, 14)$, $b_2 = (37, 23)$ ile başlayın. Burada $\mu_{21} = \frac{1173}{725} = 1.618$, bu yüzden $c = 2$ ve $b_2 = (37, 23) - 2(23, 14) = (-9, -5)$ olur. Şimdi $\mu_{21} = -\frac{277}{725}$'tir ve $\lvert b_2^* \rvert^2 = \frac{121}{725}$, $(\frac34 - \mu_{21}^2) \cdot 725$'in çok altındadır, bu yüzden yer değiştiririz.

$b_1 = (-9, -5)$, $b_2 = (23, 14)$ ile $\mu_{21} = -\frac{277}{106} = -2.613$ elde ederiz, bu yüzden $c = -3$ ve $b_2 = (-4, -1)$ olur. Yeniden yer değiştirin. $b_1 = (-4, -1)$, $b_2 = (-9, -5)$ ile $\mu_{21} = \frac{41}{17} = 2.412$ elde ederiz, bu yüzden $c = 2$ ve $b_2 = (-1, -3)$ olur. Şimdi $\mu_{21} = \frac{7}{17}$'dir ve $\lvert b_2^* \rvert^2 = \frac{121}{17} = 7.12$, $(\frac34 - \frac{49}{289}) \cdot 17 = 9.87$'nin altındadır. Üçüncü kez yer değiştirin.

$b_1 = (-1, -3)$, $b_2 = (-4, -1)$ ile $\mu_{21} = \frac{7}{10}$ elde ederiz, bu yüzden $c = 1$ ve $b_2 = (-3, 2)$ olur ve $\mu_{21} = -\frac{3}{10}$'dur. $\frac{121}{10} \ge (\frac34 - \frac{9}{100}) \cdot 10 = \frac{33}{5}$ testi geçilir ve algoritma $(-1, -3)$, $(-3, 2)$ ile durur. İşaretler farkıyla bu, iyi tabandır. 3 yer değiştirme oldu ve $b_1$'in uzunluğunun karesi $725, 106, 17, 10$ diye ilerledi.
:::

Düzlemde, $\frac34$ yerine $\delta = 1$ ile, algoritma Lagrange ve Gauss'un yöntemidir ve çıktısı $\lambda_1$ ve $\lambda_2$'ye ulaşır. $\delta = \frac34$ ile ve daha yüksek boyutlarda çıktı en kısa vektörü kaçırabilir. Sıradaki örnek $3$ boyutta her adımı gösterir.

::: example ex:latw-lll-three (3 boyutta LLL)
Determinantı $3$ olan bir kafesin tabanı olan $b_1 = (1, 1, 1)$, $b_2 = (-1, 0, 2)$, $b_3 = (3, 5, 6)$'yı alın. $\beta_i = \lvert b_i^* \rvert^2$ yazın.

1. $k = 2$: $\mu_{21} = \frac13$ büyüklük adımı gerektirmez ve $\beta_2 = \frac{14}{3} \ge (\frac34 - \frac19) \cdot 3 = \frac{23}{12}$'dir. $k = 3$ koyun.
2. $k = 3$: $\mu_{32} = \frac{13}{14}$'tür, bu yüzden $c = 1$ ve $b_3 = (4, 5, 4)$ olur. O zaman $\mu_{31}$, $\frac{14}{3} - \frac13 = \frac{13}{3}$ olur, bu yüzden $c = 4$ ve $b_3 = (0, 1, 0)$ olur ve $\mu_{32} = -\frac{1}{14}$'tür. Şimdi $\beta_3 = \frac{9}{14}$, $(\frac34 - \frac{1}{196}) \cdot \frac{14}{3} = \frac{73}{21}$'in altındadır. $b_2$ ile $b_3$'ün yerlerini değiştirin; bu, $\beta = 3, \frac23, \frac92$ ile $(1, 1, 1)$, $(0, 1, 0)$, $(-1, 0, 2)$'yi verir. $k = 2$ koyun.
3. $k = 2$: $\mu_{21} = \frac13$ ve $\frac23 < \frac{23}{12}$'dir. Yer değiştirin; bu, $\beta = 1, 2, \frac92$ ile $(0, 1, 0)$, $(1, 1, 1)$, $(-1, 0, 2)$'yi verir. $k = \max(1, 2) = 2$ koyun.
4. $k = 2$: $\mu_{21} = 1$'dir, bu yüzden $c = 1$ ve $b_2 = (1, 0, 1)$ olur. $2 \ge \frac34 \cdot 1$ testi geçilir. $k = 3$ koyun.
5. $k = 3$: $\mu_{32} = \frac12$ ve $\mu_{31} = 0$ büyüklük adımı gerektirmez ve $\frac92 \ge (\frac34 - \frac14) \cdot 2 = 1$'dir. Durun.

Çıktı, 2 yer değiştirmeden sonra, $(0, 1, 0)$, $(1, 0, 1)$, $(-1, 0, 2)$'dir. İlk vektörünün uzunluğu $1$'dir ve bütün vektörler tam sayı vektörleri olduğundan bu $\lambda_1$'dir.
:::

@fig:latw-lll, LLL'nin rankı 10 olan daha büyük bir tabana ne yaptığını gösterir. LLL'den önce Gram-Schmidt uzunluklarının kareleri $i$ ile birlikte dik biçimde azalır, LLL'den sonra ise bir büyüklük mertebesi içinde kalır.

::: figure fig:latw-lll {fig=c9-latw-lll width=0.86}
Rankı 10 olan kötü bir taban için, LLL'den önce (siyah) ve sonra (vurgu rengi), $\lvert b_i^* \rvert^2$ Gram-Schmidt uzunluk kareleri logaritmik ölçekte: elemanları $\{-3, \dots, 3\}$ içinde olan rastgele bir taban, 60 rastgele satır işlemiyle bozulmuştur. Önce, uzunluklar $i = 1$'den $i = 10$'a birçok büyüklük mertebesi azalır. Sonra, @eq:latw-lll-decay formülünün söylediği gibi, her biri kendinden öncekinin en az yarısıdır ve çarpım $(\det L)^2$ olarak kalır.
:::

## LLL ne sağlar

::: theorem thm:latw-lll (LLL teoremi)
$b_1, \ldots, b_n$, uzunlukları en çok $X \ge 2$ olan tam sayı vektörlerinden oluşan bir taban, $L$ de onun kafesi olsun.

(a) @alg:latw-lll en çok $n(n+1) \log_{4/3} X$ yer değiştirmeden sonra durur ve çıktısı $L$'nin LLL-indirgenmiş bir tabanıdır.

(b) $L$'nin LLL-indirgenmiş her tabanı $\lvert b_1 \rvert \le 2^{(n-1)/2} \lambda_1(L)$ ve $\lvert b_1 \rvert \le 2^{(n-1)/4} (\det L)^{1/n}$ eşitsizliklerini sağlar.
:::

::: proof
(a) Algoritma tabanı yalnızca bir vektörden bir başkasının tam sayı katını çıkararak ve iki vektörün yerini değiştirerek değiştirir. İki adım da unimodülerdir, bu yüzden @prop:latw-bases gereğince çıktı $L$'nin bir tabanıdır. Algoritma duruyorsa çıktının indirgenmiş olduğunu yukarıda gösterdik.

$i = 1, \ldots, n$ için $L_i$, $b_1, \ldots, b_i$'nin gerdiği kafes olsun ve $d_i = \prod_{j \le i} \lvert b_j^* \rvert^2$ olsun. $b_1, \ldots, b_i$'nin gerdiği uzayda uygulanan olgu 1 gereğince $d_i$ sayısı $(\det L_i)^2$'dir, yani $(\langle b_j, b_l \rangle)_{j, l \le i}$ Gram matrisinin determinantıdır. Bu matrisin elemanları tam sayıdır ve matris pozitif tanımlıdır, bu yüzden $d_i$ pozitif bir tam sayıdır. $D = d_1 d_2 \cdots d_n \ge 1$ koyun.

Bir büyüklük adımı, olgu 3 gereğince $b_j^*$'ları değiştirmez, bu yüzden $D$'yi olduğu gibi bırakır. $b_{k-1}$ ile $b_k$'nin yer değiştirmesi, her $i \ne k - 1$ için $\{b_1, \ldots, b_i\}$ kümesini olduğu gibi bırakır, bu yüzden yalnızca $d_{k-1}$'i değiştirir. Yeni $(k-1)$ indisli Gram-Schmidt vektörü, $b_k$'nin $b_1, \ldots, b_{k-2}$'ye dik olan parçası, yani $b_k^* + \mu_{k,k-1} b_{k-1}^*$'dır. Uzunluğunun karesi $\lvert b_k^* \rvert^2 + \mu_{k,k-1}^2 \lvert b_{k-1}^* \rvert^2$'dir ve Lovász testi geçilmediği için $\delta \lvert b_{k-1}^* \rvert^2$'den küçüktür. Demek ki yer değiştirme $d_{k-1}$'i, dolayısıyla $D$'yi, $\delta = \frac34$'ten küçük bir çarpanla çarpar.

Başlangıçta $\lvert b_j^* \rvert \le \lvert b_j \rvert \le X$'tir, bu yüzden $d_i \le X^{2i}$ ve $D \le X^{2(1 + 2 + \cdots + n)} = X^{n(n+1)}$ olur. $s$ yer değiştirmeden sonra $1 \le D < (\frac34)^s X^{n(n+1)}$'dir, bu yüzden $s < n(n+1) \log_{4/3} X$ olur. Döngünün her geçişi ya yer değiştirir ve $k$'yi en çok $1$ azaltır ya da $k$'yi $1$ artırır. Demek ki geçişlerin sayısı en çok $n - 1 + 2s$'dir ve algoritma durur.

(b) Büyüklük koşulu $\mu_{k,k-1}^2 \le \frac14$ verir, bu yüzden Lovász koşulu $\lvert b_k^* \rvert^2 \ge (\frac34 - \frac14) \lvert b_{k-1}^* \rvert^2 = \frac12 \lvert b_{k-1}^* \rvert^2$ verir. Tümevarımla şu elde edilir:
$$ \lvert b_j^* \rvert^2 \le 2^{i - j} \lvert b_i^* \rvert^2 \qquad \text{şu durumda: } j \le i . $$ {#eq:latw-lll-decay}
$j = 1$ ve $b_1^* = b_1$ ile bu, her $i$ için $\lvert b_1 \rvert^2 \le 2^{i-1} \lvert b_i^* \rvert^2 \le 2^{n-1} \lvert b_i^* \rvert^2$ verir. Demek ki olgu 2 gereğince $\lvert b_1 \rvert^2 \le 2^{n-1} \min_i \lvert b_i^* \rvert^2 \le 2^{n-1} \lambda_1(L)^2$ olur. İkinci sınır için $n$ tane $\lvert b_1 \rvert^2 \le 2^{i-1} \lvert b_i^* \rvert^2$ eşitsizliğini çarpın; olgu 1 gereğince şu çıkar:
$$ \lvert b_1 \rvert^{2n} \le 2^{0 + 1 + \cdots + (n-1)} \prod_i \lvert b_i^* \rvert^2 = 2^{n(n-1)/2} (\det L)^2 $$
Bunun $2n$ dereceden kökünü alın.
:::

Teorem bit işlemlerini değil, yer değiştirmeleri sayar. Döngünün her geçişi, $n$ cinsinden polinom sayıda aritmetik işlem kullanır. Lenstra, Lenstra ve Lovász ayrıca bütün $\mu_{ij}$ ve $\lvert b_i^* \rvert^2$ sayılarının polinom boyutta rasyonel sayılar olarak kaldığını ispatladılar, bu yüzden algoritmanın tamamı $n$ ve $\log X$ cinsinden polinom zamanda çalışır [@lenstralenstralovasz1982]. İspatın bu parçasını yinelemiyoruz.

Örnek kafes için $X = \sqrt{37^2 + 23^2} = 43.57$'dir ve (a)'daki sınır $6 \log_{4/3} 43.57 = 78.7$ yer değiştirmedir. Gerçek sayı 3'tü. Sınır keskin olmaktan uzaktır ve deneylerde LLL'nin çıktısı da (b)'nin vaat ettiğinden çok daha kısadır. Ama en kısa vektöre oranı yine de $n$ ile üstel olarak büyür ve bu bölümdeki şemaların boyutlarında onları kırmak için fazlasıyla büyüktür.

## En yakın düzlem algoritması

Babai, indirgenmiş bir tabanı en yakın vektör problemi için bir algoritmaya dönüştürdü [@babai1986]. Düşünce, son Gram-Schmidt yönünden ilkine doğru inerek her defasında bir koordinatı yuvarlamaktır.

::: algorithm alg:latw-babai (En yakın düzlem)
1. girdi: $L$'nin bir $b_1, \ldots, b_n$ tabanı ve bir $t \in \mathbb{R}^n$ hedefi
2. $b_i^*$'ları @eq:latw-gram-schmidt ile hesaplayın ve $u := t$ koyun
3. $i = n, n - 1, \ldots, 1$ için:
4. $\quad$ $c_i := \lfloor \langle u, b_i^* \rangle / \lvert b_i^* \rvert^2 \rceil$ ve $u := u - c_i b_i$ koyun
5. $w = c_1 b_1 + \cdots + c_n b_n = t - u$'yu döndürün
:::

Ad, düzlemlerden gelir. Kafes, aralarındaki uzaklık $\lvert b_n^* \rvert$ olan paralel $c\, b_n + \operatorname{span}(b_1, \ldots, b_{n-1})$, $c \in \mathbb{Z}$ hiperdüzlemlerinin içindedir. İlk adım $t$'ye en yakın düzlemi seçer ve algoritmanın geri kalanı aynı problemi o düzlemde, bir boyut aşağıda çözer. **En yakın düzlem algoritması**nın (nearest plane algorithm) iki tür güvencesi vardır.

::: proposition prop:latw-babai (Babai'nin güvencesi)
$w$, @alg:latw-babai algoritmasının çıktısı olsun.

(a) Her $i$ için $\lvert \theta_i \rvert \le \frac12$ olmak üzere $t - w = \sum_i \theta_i b_i^*$'dır. Demek ki $\lvert t - w \rvert^2 \le \frac14 \sum_i \lvert b_i^* \rvert^2$ olur.

(b) Bir $v \in L$ için $\lvert t - v \rvert < \frac12 \min_i \lvert b_i^* \rvert$ ise $w = v$'dir.
:::

::: proof
(a) $i$ için yapılan adımdan sonra $u$'nun değerini $u_i$ ile gösterin. $\langle b_i, b_i^* \rangle = \lvert b_i^* \rvert^2$ olduğundan bu adım $\langle u_i, b_i^* \rangle = \langle u_{i+1}, b_i^* \rangle - c_i \lvert b_i^* \rvert^2$ verir. Demek ki $\theta_i = \langle u_i, b_i^* \rangle / \lvert b_i^* \rvert^2$, bir sayı ile ona en yakın tam sayının farkıdır ve $\lvert \theta_i \rvert \le \frac12$'dir. Sonraki adımlar, $j < i$ olan $b_j$ vektörlerini çıkarır ve bunlar $b_i^*$'a diktir, bu yüzden son $u = t - w$ için de $\langle u, b_i^* \rangle = \theta_i \lvert b_i^* \rvert^2$ olur. $b_i^*$'lar $\mathbb{R}^n$'nin ortogonal bir tabanını oluşturur, bu yüzden $u = \sum_i \theta_i b_i^*$ ve $\lvert u \rvert^2 = \sum_i \theta_i^2 \lvert b_i^* \rvert^2$ olur.

(b) $w \ne v$ olduğunu varsayalım, $w - v = \sum_i a_i b_i$ yazalım ve $k$, $a_k \ne 0$ olan en büyük indis olsun. Olgu 2'deki gibi $\langle w - v, b_k^* \rangle = a_k \lvert b_k^* \rvert^2$'dir ve $\lvert a_k \rvert \ge 1$'dir. Öte yandan $w - v = (t - v) - (t - w)$'dir, bu yüzden (a) gereğince şu geçerlidir:
$$ \lvert a_k \rvert \lvert b_k^* \rvert^2 \le \lvert \langle t - v, b_k^* \rangle \rvert + \lvert \theta_k \rvert \lvert b_k^* \rvert^2 < \tfrac12 \lvert b_k^* \rvert^2 + \tfrac12 \lvert b_k^* \rvert^2 , $$
Burada $\lvert \langle t - v, b_k^* \rangle \rvert \le \lvert t - v \rvert \lvert b_k^* \rvert$ eşitsizliğini kullandık. Demek ki $\lvert a_k \rvert < 1$'dir, bu bir çelişkidir.
:::

(a) maddesi, $t - w$'nin, kenar uzunlukları $\lvert b_i^* \rvert$ olan $\{\sum \theta_i b_i^* : \lvert \theta_i \rvert \le \frac12\}$ kutusunda olduğunu söyler. Kutunun hacmi $\det L$'dir ve kafes noktaları çevresindeki kopyaları uzayı döşer. LLL-indirgenmiş bir tabanla, @eq:latw-lll-decay azalması $\lvert t - w \rvert \le 2^{n/2} \operatorname{dist}(t, L)$ verir; bu, @exr:latw-babai alıştırmasıdır. (b) maddesi, algoritmanın $d < \frac12 \min_i \lvert b_i^* \rvert$ için $\mathrm{BDD}_d$'yi çözdüğünü söyler; Kısım 10.8 onu bu amaçla kullanır.

```go file=examples/C9/lattices/lattice.go region=babai
// NearestPlane runs Babai's nearest plane algorithm on the basis b and the
// target t. It returns the coefficients c and the lattice point
// w = c[0] b[0] + ... + c[n-1] b[n-1].
func NearestPlane(b [][]int64, t []*big.Rat) ([]int64, []*big.Rat) {
    star, _, bb := GramSchmidt(b)
    u := make([]*big.Rat, len(t))
    for l := range t {
        u[l] = new(big.Rat).Set(t[l])
    }
    c := make([]int64, len(b))
    for i := len(b) - 1; i >= 0; i-- {
        c[i] = round(new(big.Rat).Quo(dot(u, star[i]), bb[i]))
        for l := range u {
            u[l].Sub(u[l], rat(c[i]*b[i][l]))
        }
    }
    w := make([]*big.Rat, len(t))
    for l := range t {
        w[l] = new(big.Rat).Sub(t[l], u[l])
    }
    return c, w
}
```

::: example ex:latw-babai (İyi ve kötü bir tabanla en yakın düzlem)
Örnek kafeste $t = (6, 4)$ hedefini alın.

İyi tabanla $b_2^* = (\frac{33}{10}, -\frac{11}{10})$ ve $\lvert b_2^* \rvert^2 = \frac{121}{10}$'dur. $i = 2$ adımı $\langle t, b_2^* \rangle / \lvert b_2^* \rvert^2 = \frac{154}{121} = 1.27$ verir, bu yüzden $c_2 = 1$ ve $u = (6, 4) - (3, -2) = (3, 6)$ olur. $i = 1$ adımı $\frac{21}{10}$ verir, bu yüzden $c_1 = 2$ ve $u = (1, 0)$ olur. Çıktı, $1$ uzaklığındaki $w = 2(1, 3) + (3, -2) = (5, 4)$'tür. $1 < \frac12 \sqrt{10}$ olduğundan (b) maddesi $(5, 4)$'ün en yakın nokta olduğunu söyler.

Kötü tabanla $b_2^* = \frac{1}{725}(-154, 253)$ ve $\lvert b_2^* \rvert^2 = \frac{121}{725}$'tir. $i = 2$ adımı $\frac{88}{121} = 0.73$ verir, bu yüzden $c_2 = 1$ ve $u = (-31, -19)$ olur. $i = 1$ adımı $-\frac{979}{725} = -1.35$ verir, bu yüzden $c_1 = -1$ olur. Çıktı, uzaklığının karesi $89$ olan $w = -(23, 14) + (37, 23) = (14, 9)$'dur. İyi tabanın kutusu yaklaşık $3.16 \times 3.48$, kötü tabanınki ise $26.9 \times 0.41$'dir. @fig:latw-babai ikisini de gösterir.
:::

::: figure fig:latw-babai {fig=c9-latw-babai width=0.86}
Örnek kafeste, $t = (6, 4)$ hedefiyle (çarpı işareti) en yakın düzlem algoritması. Solda: iyi taban, kenarları $3.16$ ve $3.48$ olan ve $(5, 4)$ çıktısının çevresinde duran kutusu ve $c\, b_2 + \mathbb{R} b_1$ doğruları. Sağda: kenarları $26.9$ ve $0.41$ olan kutusu uzun ve ince olan kötü taban ve $t$'den uzaktaki $(14, 9)$ çıktısı.
:::

## Kısa nonce'lu imzaları kırmak

ECDSA (@def:eccr-ecdsa), bir $h$ özetini yeni bir $k$ nonce'uyla imzalar: $r = x(kG) \bmod N$ ve $s = k^{-1}(h + rd) \bmod N$. @prop:eccr-nonce-reuse gereğince yinelenen bir nonce $d$ anahtarını ele verir. Burada nonce'lar hiç yinelenmez, ama imzalayan onları fazla küçük bir aralıktan çeker: $0 \le k < K$ ve $K$, $N$'den çok küçüktür. O zaman her imza $d$'nin yaklaşık $\log_2(N/K)$ bitini sızdırır ve bir kafes bunları toplar [@howgravegraham2001].

İmzalama denklemini $k$ için çözün: $t_i = r_i s_i^{-1} \bmod N$ olmak üzere $k_i \equiv t_i d + h_i s_i^{-1}$. Saldırgan $t_i$'yi ve $h_i s_i^{-1}$'i bilir ve $k_i$'nin küçük olduğunu bilir. İki bilinmeyeni de merkezlemek işe yarar. $c = (N - 1)/2$ ve şunu koyun:
$$ u_i = h_i s_i^{-1} + c\, t_i - \tfrac{K}{2} \bmod N, \qquad\text{böylece}\qquad k_i - \tfrac{K}{2} \equiv t_i (d - c) + u_i \pmod N . $$ {#eq:latw-nonce}
Şimdi $\lvert k_i - \frac{K}{2} \rvert \le \frac{K}{2}$ ve $\lvert d - c \rvert \le \frac{N-1}{2}$'dir. $W = 2 \lceil N/K \rceil$ ağırlığını seçin ve $M = WK/2$ koyun; böylece aşağıdaki ilk $m$ bileşen, son ikisiyle yaklaşık aynı büyüklükte olur. $L$, şu $m + 2$ satırın gerdiği kafes olsun:
$$ W N e_1, \ \ldots, \ W N e_m, \qquad (W t_1, \ldots, W t_m, 1, 0), \qquad (W u_1, \ldots, W u_m, 0, M) , $$
Burada $e_i$, uzunluğu $m + 2$ olan $i$ indisli standart vektördür.

::: proposition prop:latw-nonce-attack (Gizli kısa vektör)
$(r_i, s_i)$, $i = 1, \ldots, m$ için, $d$ anahtarı altında $h_i$ üzerindeki, nonce'ları $0 \le k_i < K$ olan imzalar olsun. O zaman şu vektör $L$'dedir:
$$ z = \bigl( W(k_1 - \tfrac{K}{2}), \ldots, W(k_m - \tfrac{K}{2}),\ d - c,\ M \bigr) $$
Ayrıca $\lvert z \rvert^2 \le (m + 1) M^2 + (\frac{N-1}{2})^2 < (m + 2) M^2$ olur. $L$'nin determinantı $(WN)^m M$'dir.
:::

::: proof
@eq:latw-nonce gereğince $k_i - \frac{K}{2} = t_i(d - c) + u_i - \ell_i N$ olan $\ell_i$ tam sayıları vardır. Bu yüzden şu geçerlidir:
$$ z = (d - c)(W t_1, \ldots, W t_m, 1, 0) + (W u_1, \ldots, W u_m, 0, M) - \sum_i \ell_i\, W N e_i \in L . $$
İlk $m$ bileşenin her birinin mutlak değeri en çok $WK/2 = M$'dir; bu, sınırı verir. Son parça, $M = K \lceil N/K \rceil \ge N > \frac{N-1}{2}$ olduğu için geçerlidir. Satırların matrisi alt üçgenseldir ve köşegeni $WN, \ldots, WN, 1, M$'dir, bu yüzden determinantı $(WN)^m M$'dir.
:::

::: algorithm alg:latw-nonce-attack (Kısa nonce'lar)
1. girdi: asal $N$ mertebeli $G$, $Q$ açık anahtarı, $i = 1, \ldots, m$ için $h_i$ üzerindeki $(r_i, s_i)$ imzaları ve nonce'ların $K$ sınırı
2. $W$, $M$, $c$'yi, $t_i$'leri, $u_i$'leri ve $L$'nin tabanını hesaplayın
3. taban üzerinde @alg:latw-lll algoritmasını çalıştırın
4. her $y$ çıktı vektörü için:
5. $\quad$ $y_{m+2} = \pm M$ ise $d' := \pm y_{m+1} + c \bmod N$ koyun ve $d' G = Q$ ise $d'$'nü döndürün
6. başarısızlık döndürün
:::

Adım 5'teki $Q$ ile yapılan kontrol yanlış bir cevabı olanaksız kılar. Algoritma yalnızca başarısız olabilir. Neden yalnızca $b_1$'e değil de her çıktı vektörüne bakılır? Çünkü $L$, $z$'den bile kısa bir vektör içerir: $N (W t_1, \ldots, W t_m, 1, 0) - \sum_i t_i\, W N e_i = (0, \ldots, 0, N, 0)$ bileşiminin uzunluğu $N$'dir ve $\lvert z \rvert$ daha büyüktür. Bu vektör hiçbir bilgi taşımaz ve LLL çoğu zaman önce onu döndürür.

```go file=examples/C9/lattices/nonce.go region=nonce
// NonceLattice returns the basis of the lattice of the attack, for
// signatures whose nonces satisfy 0 <= k < K. Row i < m is W N e_i, row m is
// (W t_1, ..., W t_m, 1, 0) and row m+1 is (W u_1, ..., W u_m, 0, M), where
// t_i = r_i/s_i, u_i = h_i/s_i + c t_i - K/2 mod N and c = (N-1)/2. The
// vector (W(k_1 - K/2), ..., W(k_m - K/2), d - c, M) lies in the lattice.
func (c Curve) NonceLattice(sigs []Signature, K int64) (basis [][]int64, M int64) {
    m := len(sigs)
    w := 2 * ((c.N + K - 1) / K) // W = 2 ceil(N/K), so that W K/2 is about N
    M = w * K / 2
    half := (c.N - 1) / 2
    rowT := make([]int64, m+2)
    rowU := make([]int64, m+2)
    for i, sg := range sigs {
        e := make([]int64, m+2)
        e[i] = w * c.N
        basis = append(basis, e)
        t := mod(inv(sg.S, c.N)*sg.R, c.N)
        u := mod(inv(sg.S, c.N)*sg.H+half*t-K/2, c.N)
        rowT[i], rowU[i] = w*t, w*u
    }
    rowT[m], rowU[m+1] = 1, M
    return append(basis, rowT, rowU), M
}
```

::: example ex:latw-nonce (8 bitlik nonce'larla oyuncak bir eğri)
Go paketi, $\mathbb{F}_{1019}$ üzerindeki $y^2 = x^3 - 3x + 41$ eğrisini kullanır. Eğrinin, bir asal sayı olan $1021$ noktası vardır, bu yüzden $G = (2, 166)$ noktasının mertebesi $N = 1021$'dir. İmzalayan $0 < k < K = 256$ olan nonce'lar çeker, bu yüzden $k$'nin on bitinin en üstteki ikisi her zaman sıfırdır. O zaman $W = 8$ ve $M = 1024$'tür. Her deneme yeni bir $d$ anahtarı çeker, $m$ rastgele özeti imzalar ve @alg:latw-nonce-attack algoritmasını çalıştırır. Her $m$ için 1000 denemede (tohum 1021) anahtarın kaç kez bulunduğu şöyledir:

| imzalar $m$ | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|
| bulunan anahtarlar | 340 | 698 | 909 | 973 | 991 | 999 | 1000 |
:::

Tablo bir bilgi sayımına uyar. Her imza yaklaşık $\log_2(1021/256) = 2.0$ bit sızdırır ve anahtarda $\log_2 1021 = 10.0$ bit vardır, bu yüzden yaklaşık $5$ imzaya ihtiyacımız vardır. Daha keskin bir sayım: yanlış bir $d'$ anahtarı, $m$ nonce'un hepsini yaklaşık $(K/N)^m$ olasılıkla $K$'nin altına düşürür, bu yüzden verilere yaklaşık $1020 (256/1021)^m$ yanlış anahtar uyar. Bu, $m = 4$ için $4.0$, $m = 5$ için $1.0$ ve $m = 6$ için $0.25$'tir. Birkaç anahtar uyduğunda en kısa vektörün gerçek anahtara ait olması gerekmez ve saldırı sık sık başarısız olur. @eq:latw-nonce formülündeki merkezleme olmadan saldırı çok daha zayıftır: Python'da $m = 10$ ile yapılan bir testte 100 anahtardan yalnızca 56'sını buldu.

Bu boyutta $1020$ anahtarın hepsi üzerinde yapılan bir arama her kafesten daha hızlıdır. Kafes yöntemi, ölçeklendiği için önemlidir. $256$ bitlik bir eğri için arama umutsuzdur. Ama Howgrave-Graham ve Smart'ın DSA için gösterdiği gibi, her nonce birkaç bit sızdırıyorsa, boyutu yaklaşık imza sayısı kadar olan bir kafes anahtarı yine de bulur [@howgravegraham2001]. İmzalayan için çıkan ders, @prop:eccr-nonce-reuse ile verilen dersin güçlendirilmiş hâlidir: nonce'un her biti düzgün dağılımlı ve gizli olmalıdır.

::: pitfall pit:latw-lll-exact (LLL kısa bir vektör bulur, en kısasını değil)
@thm:latw-lll, en kısa vektörün en çok $2^{(n-1)/2}$ katı uzunlukta bir vektör vaat eder. Yukarıdaki saldırıda bu yeter, çünkü gizli vektör $L$'nin geri kalanına göre olağandışı kısadır. $\mathrm{SVP}$'yi ya da $n$ cinsinden polinom olan bir $\gamma$ çarpanı için $\mathrm{SVP}_\gamma$'yı çözmeye yetmez. Sonraki kısımların şemaları, parametrelerini hiçbir vektör bu anlamda olağandışı kısa olmayacak biçimde seçer.
:::

::: check chk:latw-lll
1. $(2, 0)$, $(1, 3)$ tabanının Gram-Schmidt vektörlerini bulun ve uzunluklarının çarpımının determinant olduğunu kontrol edin.
2. $(1, 0)$, $(0, 1)$ tabanı LLL-indirgenmiş midir? $(1, 0)$, $(1, 1)$ tabanı LLL-indirgenmiş midir?
3. @alg:latw-babai algoritmasını, $\mathbb{Z}^2$'nin $(1, 0)$, $(0, 1)$ tabanı üzerinde $(2.4, -0.7)$ hedefiyle çalıştırın. Hangi noktayı döndürür?
:::
