---
title: Eşlenik gradyanlar
source: content/C1-numerical-analysis/08-iterative-methods/06-itm-cg.md
source_hash: "0d0e688c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ boyutta eşlenik gradyanlar kesin aritmetikte en çok $n$ adım gerektirir ve Hestenes ile Stiefel yöntemi 1952'de doğrudan bir yöntem olarak sundu [@hestenes1952]. Büyük seyrek sistemlerde önemli olan, hatanın çoğu zaman $n$. adımdan çok önce küçülmesidir.

## Yöntem

A2 cildi [[conjugate-gradient|eşlenik gradyan yöntemini]] tanıttı (@eq:nla-cg). Yöntem $x_0 = 0$, $r_0 = p_0 = b$ ile başlar ve A-ortogonal olan $p_k$ yönleri boyunca ilerler: $j \ne k$ için $p_j^{\mathsf T} A p_k = 0$. Her adım, $p_k$ boyunca yapılan bir doğru araması @eq:itm-line-search adımıdır ve yeni yön, yeni artık ile eski yönün bir katının toplamıdır. Bir fonksiyon olarak verilen $A$ operatörü için Go kodu:

```go file=examples/C1/iterative/iterative.go region=cg
for k := 1; k <= maxSteps && res[k-1] > tol; k++ {
    A(p, ap)
    alpha := rr / dot(p, ap)
    for i := range x {
        x[i] += alpha * p[i]
        r[i] -= alpha * ap[i]
    }
    rrNew := dot(r, r)
    beta := rrNew / rr
    for i := range p {
        p[i] = r[i] + beta*p[i] // the next direction, A-orthogonal to the earlier ones
    }
    rr = rrNew
    res = append(res, math.Sqrt(rr)/nb)
}
```

Bir adımın maliyeti $A$ ile bir çarpım, iki iç çarpım ve $y \leftarrow y + \alpha x$ biçiminde üç güncellemedir. Model problem için bu yaklaşık $6n + 4n + 6n = 16n$ flop eder, yani bir SOR adımının iki katıdır ve yöntem dört vektör saklar.

A2 cildindeki ana sonuç @thm:nla-cg-optimal teoremidir: $x_k$, $\mathcal{K}_k(A, b) = \operatorname{span}\{b, Ab, \dots, A^{k - 1} b\}$ [[krylov-subspace|Krylov alt uzayının]] A-normunda hatası en küçük olan noktasıdır. $\mathcal{K}_k$ içindeki bir nokta, derecesi $k$'dan küçük bir $q$ polinomu için $q(A) b$ biçimindedir ve hatası şudur:
$$ x^{*} - q(A) b = x^{*} - q(A) A x^{*} = p(A) x^{*} , \qquad p(t) = 1 - t q(t) . $$
Bu yolla ortaya çıkan $p$ polinomları, tam olarak derecesi en çok $k$ olan ve $p(0) = 1$ koşulunu sağlayan polinomlardır. Bu kümeye $\mathcal{P}_k$ diyelim.

::: proposition prop:itm-cg-polynomial (Eşlenik gradyanlar ve polinomlar) {lean="none: the proof needs the optimality of conjugate gradients in the Krylov space, and it is long"}
$A$, özdeğerleri $\lambda_1, \dots, \lambda_n$ olan simetrik pozitif tanımlı bir matris olsun ve $e_k = x^{*} - x_k$ eşlenik gradyanların hatası olsun, $e_0 = x^{*}$. O zaman
$$ \lVert e_k \rVert_A = \min_{p \in \mathcal{P}_k} \lVert p(A) e_0 \rVert_A \le \Bigl( \min_{p \in \mathcal{P}_k} \max_{i} \lvert p(\lambda_i) \rvert \Bigr) \lVert e_0 \rVert_A . $$ {#eq:itm-cg-minmax}
:::

::: proof
Eşitlik, yukarıdaki hata tanımıyla birlikte @thm:nla-cg-optimal teoremidir. Eşitsizlik için $e_0 = \sum_i c_i q_i$ yazın, burada $q_i$ ortonormal özvektörlerdir. O zaman $p(A) e_0 = \sum_i c_i p(\lambda_i) q_i$ ve
$$ \lVert p(A) e_0 \rVert_A^{2} = \sum_i \lambda_i c_i^{2} p(\lambda_i)^{2} \le \max_i p(\lambda_i)^{2} \sum_i \lambda_i c_i^{2} = \max_i p(\lambda_i)^{2} \, \lVert e_0 \rVert_A^{2} . $$
:::

Demek ki eşlenik gradyanlar, özdeğerler üzerinde küçük olan ve $p(0) = 1$ koşulunu sağlayan en iyi polinom kadar iyidir. İlk sonuç, sonlu bitiştir.

::: corollary cor:itm-cg-distinct (Az sayıda farklı özdeğer) {lean="none: the proof needs the polynomial bound of conjugate gradients, which this library has not stated yet"}
$A$ yalnızca $d$ farklı özdeğere $\mu_1, \dots, \mu_d$ sahipse, eşlenik gradyanlar kesin aritmetikte $x_d = x^{*}$ verir.
:::

::: proof
$p(t) = \prod_{j = 1}^{d} (1 - t/\mu_j)$ polinomunun derecesi $d$'dir, $p(0) = 1$ ve her $j$ için $p(\mu_j) = 0$. @eq:itm-cg-minmax gereğince $\lVert e_d \rVert_A = 0$ olur.
:::

Örnek: birim matris artı rankı $r$ olan bir matris, yani $B$ rankı $r$ olan simetrik pozitif yarı tanımlı bir matris olmak üzere $A = I + B$, en çok $r + 1$ farklı özdeğere sahiptir. Eşlenik gradyanlar böyle bir sistemi, $n$ ne olursa olsun, en çok $r + 1$ adımda çözer.

Karşı örnek: eşlenik gradyanlar, pozitif tanımlı olmayan simetrik matrisler için bir yöntem değildir. $A = \operatorname{diag}(1, -1)$ ve $b = (1, 1)$ için ilk adımın paydasında $p_0^{\mathsf T} A p_0 = 1 - 1 = 0$ gerekir ve yöntem çöker. Böyle sistemlerde artığı en küçülten MINRES gibi yöntemler kullanılır [@saad2003].

## Chebyshev sınırı

Yalnızca en küçük ve en büyük özdeğerleri biliyorsak @eq:itm-cg-minmax içindeki en iyi seçim, kaydırılmış bir Chebyshev polinomudur, yani Bölüm 4'teki, bir aralıkta en küçük olan polinomdur.

::: theorem thm:itm-cg-chebyshev (Eşlenik gradyan hata sınırı) {lean="none: the proof needs the polynomial bound of conjugate gradients and the size of the Chebyshev polynomials outside the interval, and it is long"}
$A$, koşul sayısı $\kappa = \lambda_n/\lambda_1 > 1$ olan simetrik pozitif tanımlı bir matris olsun. O zaman
$$ \lVert e_k \rVert_A \le 2 \left( \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} \right)^{k} \lVert e_0 \rVert_A . $$ {#eq:itm-cg-bound}
:::

::: proof
$T_k$, $k$. dereceden Chebyshev polinomu olsun (@def:bap-chebyshev-t). $t \mapsto s(t) = (\lambda_n + \lambda_1 - 2t)/(\lambda_n - \lambda_1)$ dönüşümü $[\lambda_1, \lambda_n]$ aralığını $[-1, 1]$ üzerine götürür ve $0$'ı şu noktaya götürür:
$$ \sigma = \frac{\lambda_n + \lambda_1}{\lambda_n - \lambda_1} = \frac{\kappa + 1}{\kappa - 1} > 1 . $$
Böylece $p(t) = T_k(s(t)) / T_k(\sigma)$ polinomu $\mathcal{P}_k$ içindedir ve $[-1, 1]$ üzerinde $\lvert T_k \rvert \le 1$ olduğundan her $i$ için $\lvert p(\lambda_i) \rvert \le 1/T_k(\sigma)$ olur. @eq:bap-chebyshev-outside gereğince $T_k(\sigma) \ge \frac{1}{2} (\sigma + \sqrt{\sigma^{2} - 1})^{k}$ olur. Şimdi
$$ \sigma^{2} - 1 = \frac{4\kappa}{(\kappa - 1)^{2}} , \qquad \sigma + \sqrt{\sigma^{2} - 1} = \frac{\kappa + 1 + 2\sqrt{\kappa}}{\kappa - 1} = \frac{(\sqrt{\kappa} + 1)^{2}}{(\sqrt{\kappa} + 1)(\sqrt{\kappa} - 1)} = \frac{\sqrt{\kappa} + 1}{\sqrt{\kappa} - 1} . $$
Böylece $\max_i \lvert p(\lambda_i) \rvert \le 2 \bigl( (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1) \bigr)^{k}$ olur ve @eq:itm-cg-minmax sınırı verir.
:::

En dik inişle karşılaştırın. Orada adım başına çarpan $(\kappa - 1)/(\kappa + 1) \approx 1 - 2/\kappa$ değerindedir. Burada ise $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1) \approx 1 - 2/\sqrt{\kappa}$ olur. A-norm hatasını $\varepsilon$ katına indirmek için sınır yaklaşık
$$ k \approx \frac{\sqrt{\kappa}}{2} \ln \frac{2}{\varepsilon} $$ {#eq:itm-cg-steps}
adım ister. $\kappa = 10^{4}$ ve $\varepsilon = 10^{-8}$ için bu yaklaşık 960 adımdır, en dik inişte ise yaklaşık $10^{5}$ adım gerekir.

Model problemde $\kappa \approx 4/(\pi^{2} h^{2})$ olduğundan $\sqrt{\kappa} \approx 2/(\pi h)$ ve $k \approx \ln(2/\varepsilon) / (\pi h)$ olur. Adım sayısı, en iyi $\omega$ ile SOR'daki gibi $h^{-1}$ ile büyür, ama hiçbir parametre gerekmez. $m = 16, 32, 64, 128$ için Go kodu, artığı $10^{8}$'de birine indirmek için 28, 59, 119 ve 239 adım ister. $h$ yarıya indiğinde sayı, sınırın dediği gibi ikiye katlanır, ama sınırın verdiği sayının yaklaşık üçte biridir.

Sınır yalnızca $\lambda_1$ ve $\lambda_n$ değerlerini kullanır ve $[\lambda_1, \lambda_n]$ içindeki bütün spektrumlar üzerinden en kötü durumdur. @fig:itm-cg-bound, $\kappa = 1000$ olan iki spektrumu gösterir. Özdeğerler aralığın uçlarında Chebyshev noktaları gibi yığıldığında hata, sınırı yakından izler. Eşit aralıklı dağıldıklarında hata önce sınırı izler, sonra daha hızlı düşer. Yöntem, sonuçta uçtaki özdeğerleri ortadan kaldırmıştır ve geri kalanın koşul sayısı daha küçüktür. Buna [süperlineer yakınsama]{.idx} denir.

::: figure fig:itm-cg-bound {fig=c1-itm-cg-bound width=0.85}
Mertebesi 500 ve $\kappa = 1000$ olan iki köşegen matris için, $b$ birlerden oluşan vektörken eşlenik gradyanların bağıl A-norm hatası; kesikli çizgi @eq:itm-cg-bound sınırıdır. Özdeğerleri $[1, 1000]$ aralığının iki ucunda Chebyshev noktaları gibi yığıldığında (vurgulu) hata sınıra yakın kalır. Eşit aralıklı özdeğerlerde (siyah) hata, $10^{-8}$ değerine sınırdan 30'dan fazla adım önce ulaşır.
:::

## Kümeler ve aykırı değerler

Polinom bakışı, sınırdan daha fazlasını söyler. Özdeğerlerin çoğunun küçük bir $[a, b]$ aralığında yattığını ve $\mu_1, \dots, \mu_r$ gibi birkaç büyük özdeğerin dışarıda kaldığını varsayın. Aykırı değerlerde sıfır olan ve $[a, b]$ üzerinde bir Chebyshev polinomu olan bir polinom alın:
$$ p(t) = \prod_{j = 1}^{r} \Bigl( 1 - \frac{t}{\mu_j} \Bigr) \cdot \frac{T_{k - r}(s(t))}{T_{k - r}(s(0))} , $$
burada $s$, $[a, b]$ aralığını $[-1, 1]$ üzerine götüren dönüşümdür. $[a, b]$ üzerinde birinci çarpanın mutlak değeri en çok 1'dir, çünkü $0 < t < \mu_j$. Böylece $r$ adım sonra sınır, sanki koşul sayısı $b/a$ imiş gibi davranır (@exr:itm-cg-cluster). Birkaç aykırı değer, her biri için birkaç adıma mal olur. @fig:itm-clusters bunu gösterir. İki matrisin de koşul sayısı $\kappa = 100$'dür. Spektrum $[1, 100]$ üzerine dağılmışken eşlenik gradyanlar sekiz basamak için yaklaşık 80 adım ister. $[1, 1.2]$ içinde 390 özdeğer ve 100'e kadar on aykırı değer olduğunda 20'den az adım yeter.

::: figure fig:itm-clusters {fig=c1-itm-clusters width=0.85}
$\kappa = 100$ olan, mertebesi 400 iki köşegen matris üzerinde eşlenik gradyanlar. Siyah: özdeğerler $[1, 100]$ üzerine eşit dağılmış. Vurgulu: $[1, 1.2]$ içinde 390 özdeğer ve 5 ile 100 arasında 10 aykırı değer. Kümelenmiş matris, aykırı değerlerle uğraşmak için yaklaşık on adım ister ve sonra sanki $\kappa$ 1.2 imiş gibi yakınsar.
:::

Bir sonraki kısmın nedeni budur. Sistemi, özdeğerleri kümelenecek biçimde değiştirebilirsek eşlenik gradyanlar hızlanır.

::: pitfall pit:itm-cg-rounding
Kayan noktalı aritmetikte artıklar birkaç adım sonra ortogonalliklerini yitirir ve yöntem $n$. adımda bitmez. $\kappa$ büyük ve büyük özdeğerleri iyi ayrılmış matrislerde, hesaplanan yöntem kesin yöntemden çok daha fazla adım isteyebilir, çünkü aynı uç özdeğeri birkaç kez bulur. Dikkatli bir çözümleme, hesaplanan yöntemin, özdeğerleri $A$'nın özdeğerleri çevresinde minik kümeler oluşturan daha büyük bir matris üzerinde kesin yöntem gibi davrandığını gösterir [@greenbaum1997; @meurantstrakos2006]. Yani @eq:itm-cg-bound sınırı pratikte bir gecikmeyle hâlâ geçerlidir, ama @cor:itm-cg-distinct sonucu geçerli değildir.
:::

::: pitfall pit:itm-cg-stopping
Teorinin denetlediği A-norm hatası, çalışma sırasında elde değildir. Kod, $\lVert r_k \rVert_2 / \lVert b \rVert_2$ küçük olduğunda durur. $\lVert e_k \rVert_2 \le \lVert A^{-1} \rVert_2 \lVert r_k \rVert_2$ olduğundan küçük bir bağıl artık, kendisinin $\kappa$ katına varan bir bağıl hata verebilir. Ayrıca A-norm hatası düşerken artığın normu bazı adımlarda yükselebilir.
:::

::: check chk:itm-cg
1. Simetrik pozitif tanımlı bir matrisin özdeğerleri 1, 1, 2, 2, 2 ve 5'tir. Eşlenik gradyanlar kesin aritmetikte kaç adımda biter?
2. @eq:itm-cg-steps kullanarak $\kappa = 100$ ve $\varepsilon = 10^{-6}$ için adım sayısını kestirin.
3. $\kappa = 10^{12}$ olan ama yalnızca üç farklı özdeğeri bulunan bir matris için @eq:itm-cg-bound sınırı neden işe yaramaz?
:::
