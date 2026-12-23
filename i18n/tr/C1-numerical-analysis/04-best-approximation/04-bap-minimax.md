---
title: Minimax yaklaşımı
source: content/C1-numerical-analysis/04-best-approximation/04-bap-minimax.md
source_hash: "923898d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:bap-opening içindeki hata eğrisinin eşit büyüklükte ve dönüşümlü işaretli altı ekstrem noktası vardır. İşte elle kontrol edebileceğimiz daha küçük bir durum. $[-1, 1]$ aralığında $f(x) = x^2$ için en iyi sabit $\frac{1}{2}$'dir: $x^2 - \frac{1}{2}$ hatası $\pm 1$ noktalarında $\frac{1}{2}$, $0$ noktasında $-\frac{1}{2}$ olur ve başka her sabit bu değerlerden birini büyütür. Aynı hata bu değerleri üç noktada dönüşümlü işaretlerle alır ve bunun $\frac{1}{2}$'yi aynı zamanda en iyi doğru yaptığını göreceğiz. Bu kısım, böyle bir işaret değişiminin maksimum normunda en iyi yaklaşımın belirtisi olduğunu ispatlar.

## Tanım ve işaret değişimi koşulu

::: definition def:bap-minimax (Minimax yaklaşımı)
$f \in C[a, b]$ ve $n \ge 0$ olsun. $\lVert f - p^* \rVert_\infty = E_n(f)$ koşulunu sağlayan bir $p^* \in \mathcal{P}_n$ polinomuna, $f$ için $n$. dereceden bir **minimax yaklaşımı** (minimax approximation) denir. Ad, $E_n(f) = \min_{p} \max_{x} \lvert f(x) - p(x) \rvert$ eşitliğinden gelir.
:::

::: lean def:bap-minimax
:::

@thm:bap-existence gereğince bir minimax yaklaşımı vardır. $a \le x_1 < x_2 < \dots < x_m \le b$ noktaları ve bir $\sigma = \pm 1$ işareti için şu eşitlikler sağlanıyorsa, $e = f - p$ hatasının $m$ noktada eşit salınım yaptığını söyleriz:
$$ e(x_i) = \sigma \, (-1)^{i} \, \lVert e \rVert_\infty \qquad (i = 1, \dots, m) . $$ {#eq:bap-alternation}

::: theorem thm:bap-equioscillation (Eşit salınım teoremi) {lean="none: Mathlib has no theory of best uniform approximation by polynomials, and the proof is long"}
$f \in C[a, b]$ ve $p \in \mathcal{P}_n$ olsun. O zaman $p$ polinomu, $f$ için $n$. dereceden bir minimax yaklaşımıdır ancak ve ancak $f - p$ hatası $[a, b]$ içinde $n + 2$ noktada eşit salınım yapıyorsa. Minimax yaklaşımı tektir.
:::

Bu, Chebyshev'in alternans teoremi olarak da bilinen **eşit salınım teoremi**dir (equioscillation theorem).

::: proof
$e = f - p$ ve $E = \lVert e \rVert_\infty$ olsun. $E = 0$ ise $f = p \in \mathcal{P}_n$ olur ve üç iddia da doğrudur, o hâlde $E > 0$ olsun.

*Yeterlilik.* $e$ hatası $x_1 < \dots < x_{n + 2}$ noktalarında eşit salınım yapsın ve bir $q \in \mathcal{P}_n$ için $\lVert f - q \rVert_\infty < E$ olduğunu varsayalım. Her $x_i$ noktasında şu eşitlik vardır:
$$ (q - p)(x_i) = e(x_i) - (f - q)(x_i) , $$
ve $\lvert (f - q)(x_i) \rvert < E = \lvert e(x_i) \rvert$ olduğundan $(q - p)(x_i)$ değerinin işareti $e(x_i)$ değerinin işaretiyle aynıdır. Bu işaretler $n + 2$ noktada dönüşümlüdür, bu yüzden $q - p \in \mathcal{P}_n$ polinomunun $n + 1$ sıfırı vardır ve $q = p$ olur. Bu bir çelişkidir.

*Gereklilik.* $p$ bir minimax yaklaşımı olsun. $e$ düzgün sürekli olduğundan $[a, b]$ aralığını, her birinde $e$'nin değişiminin $E/2$'den az olduğu, sıralı kapalı $I_1, \dots, I_N$ aralıklarına bölebiliriz. $\lvert e \rvert$ fonksiyonu $I_j$ üzerinde $E$ değerine ulaşıyorsa $I_j$ aralığına işaretli diyelim. İşaretli bir aralıkta $\lvert e \rvert > E/2$ olur, yani $e$ orada tek bir işaret taşır ve zıt işaretli iki işaretli aralık birbirine değemez. İşaretli aralıkları işaretin değişmediği en büyük öbeklere ayıralım ve öbek sayısına $k$ diyelim. $k \ge n + 2$ ise her öbekten alınan $\lvert e \rvert = E$ olan bir nokta işaret değişimini verir, o hâlde $k \le n + 1$ olsun. Birbirini izleyen iki öbek arasında işaretsiz bir aralık vardır ve onun içinde bir $z_i$ noktası seçeriz, $i = 1, \dots, k - 1$. Şu polinomu ele alalım:
$$ q(x) = \pm (z_1 - x)(z_2 - x) \cdots (z_{k - 1} - x) $$
Bu polinomun derecesi $k - 1 \le n$ olur ve doğru işaretle her işaretli aralıkta $e$ ile aynı işareti taşır. İşaretli aralıkların birleşiminde $\lvert q \rvert \ge \mu > 0$, işaretsiz aralıklarda ise $\lvert e \rvert \le E' < E$ olur; ikisi de uç değer teoremindendir. $0 < \varepsilon < E/(2 \lVert q \rVert_\infty)$ için $p + \varepsilon q$ polinomunu ele alalım. İşaretli bir aralıkta $\varepsilon \lvert q \rvert < E/2 < \lvert e \rvert$ ve işaretler aynıdır, bu yüzden $\lvert e - \varepsilon q \rvert = \lvert e \rvert - \varepsilon \lvert q \rvert \le E - \varepsilon \mu$ olur. İşaretsiz bir aralıkta $\lvert e - \varepsilon q \rvert \le E' + \varepsilon \lVert q \rVert_\infty$ olur ve bu, küçük $\varepsilon$ için $E$'den küçüktür. Böylece $\lVert f - (p + \varepsilon q) \rVert_\infty < E$ olur ve bu, $p$'nin seçimiyle çelişir.

*Teklik.* $p$ ve $q$ minimax yaklaşımları olsun. O zaman $r = (p + q)/2$ de bir minimax yaklaşımıdır, çünkü $\lVert f - r \rVert_\infty \le \frac{1}{2} \lVert f - p \rVert_\infty + \frac{1}{2} \lVert f - q \rVert_\infty = E$. Gerekliliğe göre $f - r$ hatası $n + 2$ tane $x_i$ noktasında eşit salınım yapar. Her birinde $\frac{1}{2} \bigl( (f - p)(x_i) + (f - q)(x_i) \bigr) = \pm E$ olur ve iki terimin büyüklüğü en fazla $E$ olduğundan ikisi de $\pm E$'ye eşittir, yani $p(x_i) = q(x_i)$ olur. Böylece $p - q \in \mathcal{P}_n$ polinomunun $n + 2$ sıfırı vardır ve $p = q$ olur.
:::

Bir karşı örnek: daha az noktada eşit salınım yeterli değildir. $[0, 1]$ aralığında $f = x^2$ için $p = x$ doğrusunun hatası $x^2 - x$ olur ve bu hata uç değeri olan $-\frac{1}{4}$'ü yalnızca bir noktada alır. $x - \frac{1}{8}$ doğrusu $x^2 - x + \frac{1}{8}$ hatasını verir; bu hata $0, \frac{1}{2}, 1$ noktalarında $\frac{1}{8}, -\frac{1}{8}, \frac{1}{8}$ değerlerine eşittir. Dolayısıyla minimax doğrusu budur ve $[0, 1]$ üzerinde $E_1(x^2) = \frac{1}{8}$ olur.

## Bir alt sınır

Yeterlilik argümanı daha fazlasını ispatlar: büyüklükleri eşit olmasa bile her işaret değişimi $E_n(f)$ için bir alt sınır verir.

::: proposition prop:bap-de-la-vallee-poussin (de la Vallée Poussin alt sınırı) {lean="none: the proof needs the best uniform approximation E_n of f, which Mathlib does not have"}
$p \in \mathcal{P}_n$ olsun ve $a \le x_1 < \dots < x_{n + 2} \le b$ noktalarında $f - p$ sıfırdan farklı ve dönüşümlü işaretli değerler alsın. O zaman şu eşitsizlikler geçerlidir:
$$ \min_{i} \lvert f(x_i) - p(x_i) \rvert \le E_n(f) \le \lVert f - p \rVert_\infty . $$
:::

::: proof
Sağdaki eşitsizlik $E_n(f)$ tanımıdır. Bir $q \in \mathcal{P}_n$ için $\lVert f - q \rVert_\infty < \min_i \lvert (f - p)(x_i) \rvert$ olsaydı, yeterlilik argümanı yine $q - p$ polinomunun $n + 2$ noktada dönüşümlü işaretler aldığını verirdi, yani $q = p$ olurdu. Bu bir çelişkidir.
:::

$[-1, 1]$ üzerinde $e^{x}$ ve $n = 1$ için, $x_0, x_1, x_2 = -1, 0, 1$ noktalarında $e^{x_i} - (a + b x_i) = (-1)^{i} h$ olan doğruyu seçin. O zaman $b = \sinh 1$ ve $h = (e + e^{-1} - 2)/4 = 0.2715$ olur ve bu doğrunun en büyük hatası $x = \log \sinh 1$ noktasında $0.2861$'dir. Böylece $0.2715 \le E_1(e^{x}) \le 0.2861$ olur. Gerçek değer $0.2788$'dir ve işaret değişim noktaları @fig:bap-norms içindeki $-1$, $0.1614$ ve $1$'dir.

## Örnekler

*Kuvvetler.* $p \in \mathcal{P}_n$ için $x^{n + 1} - p$ hatası $n + 1$. dereceden monik bir polinomdur, bu yüzden @thm:bap-chebyshev-minimal gereğince en iyi $p$ polinomu $x^{n + 1} - 2^{-n} T_{n + 1}$ olur ve $[-1, 1]$ üzerinde $E_n(x^{n + 1}) = 2^{-n}$ bulunur. $2^{-n} T_{n + 1}$ hatası, $T_{n + 1}$'in $n + 2$ ekstrem noktasında eşit salınım yapar ve @thm:bap-equioscillation içindeki teklik, $2^{-n} T_{n + 1}$ polinomunun normu en küçük olan tek monik polinom olduğunu gösterir.

*Çift fonksiyonlar.* $f$, $[-1, 1]$ üzerinde çift ve $p$ onun minimax yaklaşımı ise $p(-x)$ de bir minimax yaklaşımıdır, çünkü $\lvert f(x) - p(-x) \rvert = \lvert f(-x) - p(-x) \rvert$. Tekliğe göre $p$ çifttir.

*Mutlak değer.* $f = \lvert x \rvert$ ve $n = 2$ için $x^2 + \frac{1}{8}$ adayının hatası $\lvert x \rvert - x^2 - \frac{1}{8}$ olur. Bu hata $-1, -\frac{1}{2}, 0, \frac{1}{2}, 1$ noktalarında $-\frac{1}{8}, \frac{1}{8}, -\frac{1}{8}, \frac{1}{8}, -\frac{1}{8}$ değerlerine eşittir ve bu değerlerin arasında kalır. Bu beş noktadır, bu yüzden $x^2 + \frac{1}{8}$, $E_2 = E_3 = \frac{1}{8}$ ile hem 2. hem 3. dereceden minimax yaklaşımıdır. 6. derece için @fig:bap-equioscillation içindeki resim, aşağıdaki algoritmayla hesaplanan minimax yaklaşımının hatasını gösterir.

::: figure fig:bap-equioscillation {fig=c1-bap-equioscillation width=0.9}
$[-1, 1]$ üzerinde $\lvert x \rvert$ için 6. dereceden minimax yaklaşımının $\lvert x \rvert - p^*(x)$ hatası. Hata dokuz noktada (noktalar) eşit salınım yapar: $0$, $\pm 0.1954$, $\pm 0.5726$, $\pm 0.8831$ ve $\pm 1$. Bu, @thm:bap-equioscillation teoreminin istediği $n + 2 = 8$ noktadan fazladır ve $E_6 = 0.045929$ olur.
:::

$n = 2, 4, 6, 8, 10$ için $n E_n(\lvert x \rvert)$ çarpımları $0.250$, $0.270$, $0.276$, $0.278$ ve $0.278$'dir. Yani $E_n(\lvert x \rvert)$ yalnızca $1/n$ gibi, yavaşça azalır; nedeni $0$ noktasındaki köşedir.

## Remez algoritması

Eşit salınım teoremi, $p^*$ arayışını $n + 2$ nokta arayışına çevirir. Noktalarla polinom arasında gidip gelen yönteme **Remez algoritması** (Remez algorithm) denir [@remez1934].

1. Bir referans seçin: $a \le x_0 < x_1 < \dots < x_{n + 1} \le b$. Örneğin $T_{n + 1}$'in $[a, b]$ aralığına taşınmış $n + 2$ ekstrem noktasını alın.
2. $p(x_i) + (-1)^{i} E = f(x_i)$, $i = 0, \dots, n + 1$ doğrusal sistemini $p$'nin $n + 1$ katsayısı ve seviyelenmiş $E$ hatası için çözün.
3. Ardışık referans noktaları arasında $f - p$ hatasının sıfırlarını bulun ve bunların belirlediği $n + 2$ aralığın her birinde $\lvert f - p \rvert$ değerinin en büyük olduğu bir nokta bulun. Bu noktalar yeni referansı oluşturur.
4. $\lVert f - p \rVert_\infty - \lvert E \rvert$ farkı $\lVert f - p \rVert_\infty$ yanında küçük olunca durun; aksi hâlde 2. adıma dönün.

2\. adımdaki sistem tekil değildir: $E \ne 0$ iken tüm $i$ için $p(x_i) + (-1)^{i} E = 0$ olsaydı, $p$ polinomu $n + 2$ noktada dönüşümlü işaretler alır ve bu yüzden $n + 1$ sıfıra sahip olurdu, yani $p = 0$ ve sonra $E = 0$ olurdu. 2. adımdan sonra $f - p$ hatası referansta dönüşümlü işaretli $(-1)^{i} E$ değerlerini alır, bu yüzden @prop:bap-de-la-vallee-poussin her adımda şunu verir:
$$ \lvert E \rvert \le E_n(f) \le \lVert f - p \rVert_\infty $$ {#eq:bap-remez-bracket}
Algoritma kendi doğruluğunu kendisi belgeler. $f$ iki kez türevlenebilirse, referans en iyi referansa yaklaştığında algoritma karesel olarak yakınsar [@trefethen2019, Bölüm 10].

Go fonksiyonu bu adımları izler. $p$ için $[a, b]$ üzerinde Chebyshev tabanını kullanır, sıfırları ikiye bölme ile, ekstrem noktaları ise örnekleme ve altın oran araması ile bulur:

```go file=examples/C1/approx/remez.go region=remez
for it := 0; it < steps; it++ {
    // solve p(x_i) + (-1)^i E = f(x_i), i = 0, ..., n+1, for p and E
    A := make([][]float64, m)
    r := make([]float64, m)
    for i, x := range ref {
        A[i] = append(ChebyshevT(n, s(x)), float64(1-2*(i%2)))
        r[i] = f(x)
    }
    sol := solve(A, r)
    c, lev = sol[:n+1], sol[n+1]
    e := func(x float64) float64 { return f(x) - Clenshaw(c, s(x)) }
    // e changes sign between neighbouring points of the reference: one zero in each gap
    z := []float64{a}
    for i := 0; i+1 < m; i++ {
        z = append(z, bisect(e, ref[i], ref[i+1]))
    }
    z = append(z, b)
    // the new reference: the point of largest |e| between neighbouring zeros
    maxErr = 0
    for i := range ref {
        ref[i] = argmaxAbs(e, z[i], z[i+1])
        maxErr = math.Max(maxErr, math.Abs(e(ref[i])))
    }
    if maxErr-math.Abs(lev) <= rel*maxErr {
        break
    }
}
```

@fig:bap-remez içindeki resim, $[-1, 1]$ üzerinde $f(x) = \sqrt{x + 1}$ ve $n = 4$ için üç adımı gösterir. Karekökün $-1$ noktasında eğimi sonsuzdur, bu yüzden ilk hata orada seviyeli olmaktan uzaktır. @eq:bap-remez-bracket aralıkları $[0.0224, 0.0798]$, $[0.04808, 0.05407]$ ve $[0.04904, 0.04907]$ olur ve çalışma $E_4 = 0.049059$ ile biter.

::: figure fig:bap-remez {fig=c1-bap-remez width=0.95}
$[-1, 1]$ üzerinde $\sqrt{x + 1}$ için 4. dereceden Remez algoritmasının üç adımı; başlangıç $T_5$'in ekstrem noktalarıdır. Her panel $f - p$ hatasını (vurgulu), seviyelenmiş $\pm \lvert E \rvert$ hatasını (kesikli çizgi) ve referansı (noktalar) gösterir. (a) $\lvert E \rvert = 0.0224$, en büyük hata $0.0798$. (b) $0.04808$ ve $0.05407$. (c) $0.04904$ ve $0.04907$.
:::

::: pitfall pit:bap-levelled
Bir adımın seviyelenmiş $E$ hatası, $E_n(f)$ için bir alt sınırdır; adımın polinomunun hatası değildir. @eq:bap-remez-bracket aralığını bildirin ve üst ucun, 3. adımdaki en büyük hata aramasının iyiliği kadar iyi olduğunu unutmayın. Bir tepeyi kaçıran kaba bir arama yanlış bir aralık verir.
:::

::: check chk:bap-minimax
1. $f \in C[a, b]$ için en iyi sabit yaklaşımın $(\max f + \min f)/2$ olduğunu gösterin.
2. $[0, 1]$ üzerinde $f$ için bir doğrunun hatası $0$, $0.5$, $1$ noktalarında $0.1$, $-0.12$, $0.09$ değerlerini alıyor. Bu, $E_1(f)$ hakkında ne söyler?
3. Remez algoritması neden $n + 1$ değil, $n + 2$ referans noktasına ihtiyaç duyar?
:::
