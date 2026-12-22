---
title: Grup yapısı
source: content/T4-elliptic-curves/06-curves-finite-fields/04-ecff-structure.md
source_hash: "4200ad66"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$E(\mathbb{F}_q)$ grubu sonlu ve değişmeli bir gruptur, bu yüzden @thm:fab-structure gereğince devirli grupların çarpımıdır. Bölüm 2 iki çarpanın yettiğini vaat etmişti. Bu kısım bunu ispatlar, sonra Hasse sınırının yardımıyla noktaların mertebelerini hızlıca bulur.

## İki devirli çarpan

::: theorem thm:ecff-structure (Grubun yapısı)
$E$, $\mathbb{F}_q$ üzerinde bir eliptik eğri olsun. $n_1 \mid n_2$ olacak şekilde $n_1, n_2 \ge 1$ tam sayıları vardır ve
$$ E(\mathbb{F}_q) \cong \mathbb{Z}/n_1 \times \mathbb{Z}/n_2 . $$
Ayrıca $p \nmid n_1$, $E[n_1] \subseteq E(\mathbb{F}_q)$ ve $n_1 \mid q - 1$ olur.
:::

::: proof
@thm:fab-structure gereğince $E(\mathbb{F}_q) \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ ve $d_1 \mid d_2 \mid \dots \mid d_t$, $d_1 \ge 2$. $t \ge 3$ olsun ve $\ell$, $d_1$'i bölen bir asal olsun. O zaman $\ell$ her $d_i$'yi böler ve her çarpanda $\ell$ ile çarpılınca sıfırlanan $\ell$ eleman vardır. Bu yüzden $E(\mathbb{F}_q)$ içinde $\ell P = O$ koşulunu sağlayan en az $\ell^3$ tane $P$ noktası vardır. Bu noktalar $E[\ell]$ içindedir. @prop:ecff-degree (d) gereğince $E[\ell]$ kümesinin $\ell \ne p$ ise $\ell^2$, $\ell = p$ ise en çok $p$ noktası vardır. Bu olanaksızdır, dolayısıyla $t \le 2$. $t \le 1$ olduğunda $n_1 = 1$ alırsak belirtilen biçimi elde ederiz.

$p \mid n_1$ ise $p \mid n_2$ olur ve mertebesi $p$'yi bölen noktalar mertebesi $p^2$ olan bir grup oluşturur. Bu da olanaksızdır. Demek ki $p \nmid n_1$. $n_1 \mid n_2$ olduğundan $\{P \in E(\mathbb{F}_q) : n_1P = O\}$ alt grubunun $n_1^2$ elemanı vardır. Bu alt grup $E[n_1]$ içindedir ve @prop:ecff-degree (d) gereğince $E[n_1]$'in de $n_1^2$ elemanı vardır. Dolayısıyla $E[n_1] \subseteq E(\mathbb{F}_q)$.

Son iddia için Bölüm 9'daki Weil eşleşmesini kullanırız. $p \nmid n$ için bu, $E[n] \times E[n]$ kümesinden 1'in $\overline{\mathbb{F}}_q$ içindeki $n$. dereceden kökleri grubu $\mu_n$'ye giden bir $e_n$ dönüşümüdür ve üç özelliği vardır. Çift doğrusaldır, $\mu_n$ içindeki her değeri alır ve $e_n(\varphi P, \varphi Q) = e_n(P, Q)^q$ eşitliğini sağlar. Bölüm 9, $e_n$'yi tanımlar ve son iki özelliği çift doğrusallıktan, dejenere olmama özelliğinden ve izojenilerle uyumdan türetir. Bu özellikler için [@silverman2009, Kısım III.8] kaynağına başvurur.

$n = n_1$ alın. Her $P, Q \in E[n_1]$ noktası $E(\mathbb{F}_q)$ içindedir, yani $\varphi P = P$ ve $\varphi Q = Q$. O zaman $\zeta = e_{n_1}(P, Q)$ için $\zeta^q = \zeta$ olur, yani $\zeta \in \mathbb{F}_q$. $\zeta$, $\mu_{n_1}$ kümesinin tamamını dolaştığından $\mu_{n_1} \subseteq \mathbb{F}_q^\times$ elde ederiz. $x^{n_1} - 1$ polinomunun türevi $n_1x^{n_1 - 1}$ sıfırdan farklıdır ve polinomla aralarında asaldır, bu yüzden polinomun $n_1$ farklı kökü vardır. Böylece $\mu_{n_1}$, $\mathbb{F}_q^\times$ grubunun mertebesi $n_1$ olan bir alt grubudur ve Lagrange teoremi gereğince $n_1 \mid q - 1$.
:::

$\mathbb{F}_7$ üzerinde $y^2 = x^3 + 2$ eğrisinin 9 noktası vardır: $O$, $(0, 3)$, $(0, 4)$ ve $x = 3, 5, 6$ için $(x, 1)$, $(x, 6)$. Toplama formülleri her afin $P$ noktası için $3P = O$ verir, yani her afin noktanın mertebesi 3'tür. Böylece $E(\mathbb{F}_7) \cong \mathbb{Z}/3 \times \mathbb{Z}/3$ olur ve $n_1 = 3$, $7 - 1$'i böler (@fig:ecff-structure). Buna karşılık $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisi devirli $\mathbb{Z}/9$ grubunu verir (@prop:glaw-f5-cyclic) ve burada $n_1 = 1$.

::: figure fig:ecff-structure {fig=t4-ecff-structure width=0.6}
$\mathbb{F}_7$ üzerinde $y^2 = x^3 + 2$ eğrisinin 9 noktası, 3'e 3'lük bir dikdörtgende $iP + jQ$ olarak dizilmiştir. Satırlar boyunca $P = (0, 3)$, sütunlar boyunca $Q = (3, 1)$ alınmıştır. $i = j = 0$ köşesi $O$'dur.
:::

## Hasse aralığında mertebeler

$P \in E(\mathbb{F}_q)$ noktasının mertebesini bulmak için $MP = O$ olan bir $M$ katına ihtiyacımız var. Lagrange teoremi $M = \#E(\mathbb{F}_q)$ verir, ancak bunu bilmeyebiliriz. Hasse sınırı bunun nerede olduğunu söyler. $W = \lfloor 2\sqrt{q} \rfloor$ alın. *Hasse aralığı* $[q + 1 - W, q + 1 + W]$ aralığıdır ve $2W + 1$ tam sayı içerir. Bebek adımları ve dev adımlar (@alg:ord-bsgs) bu aralığı yaklaşık $2\sqrt{2W} \approx 4q^{1/4}$ adımda tarar.

::: algorithm alg:ecff-order (Hasse aralığında bir noktanın mertebesi)
Girdi: $\mathbb{F}_q$ üzerinde bir $E$ eliptik eğrisi ve bir $P \in E(\mathbb{F}_q)$ noktası.
1. $W \gets \lfloor 2\sqrt{q} \rfloor$, $L \gets q + 1 - W$ olsun ve $m$, $m^2 \ge 2W + 1$ olan en küçük tam sayı olsun
2. $j = 0, \dots, m - 1$ için $jP$ noktalarını $j$ ile birlikte bir tabloda saklayın
3. $Q \gets LP$ ve $G \gets mP$ olsun
4. $k = 0, \dots, m - 1$ için:
5. | $-Q = jP$ tabloda varsa $M \gets L + km + j$ yapın ve 7'ye gidin
6. | $Q \gets Q + G$
7. $M$'yi bölen her $\ell$ asalı için, çokluğuyla sayılarak: $(M/\ell)P = O$ ise $M \gets M/\ell$ yapın
8. $M$ değerini döndürün
:::

::: proposition prop:ecff-bsgs-order (Bebek adımları ve dev adımlarla mertebeler)
$P \in E(\mathbb{F}_q)$ olsun. O zaman @alg:ecff-order, 1. adımdan 6. adıma kadar en çok $2m$ toplama ve iki çarpmadan sonra $P$'nin mertebesini döndürür. Mertebe $4\sqrt{q}$'yu aşarsa 5. adımdaki $M$ değeri $\#E(\mathbb{F}_q)$'ya eşittir.
:::

::: proof
$N = \#E(\mathbb{F}_q)$ alın. @thm:ecff-hasse gereğince $N = L + t$ ve $0 \le t \le 2W$. $t < m^2$ olduğundan $0 \le k, j < m$ olmak üzere $t = km + j$ yazın. $k$. adımda $Q = (L + km)P$ olur ve $NP = O$ olduğundan $-Q = jP$ elde edilir. Dolayısıyla 5. adım en geç bu $k$ değerinde başarılı olur ve $MP = O$ olan bir $M$ verir.

$P$'nin mertebesi $d$, $M$'yi böler. 7. adım $M$'yi bir $\ell$ asalına yalnızca $(M/\ell)P = O$ iken böler, bu yüzden $d$ son değer $M_f$'yi yine böler. $M_f \ne d$ olsun. O zaman bir $\ell$ asalı $M_f/d$'yi böler, yani $d$, $M_f/\ell$'yi böler. 7. adımda $\ell$ için yapılan her kontrol bölme ile sonuçlansaydı $\ell$, $M_f$'yi bölmezdi. Demek ki $\ell$ için bir kontrol başarısız olmuştur ve bu, $M_f$'nin bir katı olan bir $M'$ değerinde olmuştur. Ama $(M'/\ell)P = (M'/M_f) \cdot (M_f/\ell)P = O$ olduğundan o kontrol bölme yapardı. Bu çelişki $M_f = d$ olduğunu gösterir.

Adım 2 ile adım 4-6 en çok $2m$ toplama yapar, adım 3 de iki çarpmayı yapar. Son olarak, Hasse aralığında $d$'nin katı olan iki sayının farkı $d$'nin bir katıdır ve en çok $2W \le 4\sqrt{q}$'dur. $d > 4\sqrt{q}$ ise aralıkta $d$'nin yalnızca bir katı vardır ve hem $M$ hem $N$, $d$'nin aralıktaki katlarıdır. Dolayısıyla $M = N$.
:::

$\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisini ve $P = (6, 18)$ noktasını alın. Burada $W = 20$, $L = 82$ ve $7^2 \ge 41$ olduğundan $m = 7$. Bebek adımları $0, P, \dots, 6P$, dev adımlar $82P$, $89P$, $96P$, $103P$ noktalarıdır. $k = 3$ iken $-103P = 2P$ buluruz, yani $M = 105$ (@fig:ecff-bsgs). 7. adım $35P$, $21P$ ve $15P$ noktalarını kontrol eder, hiçbiri $O$ değildir, bu yüzden $P$'nin mertebesi 105'tir. $105 > 4\sqrt{101} \approx 40.2$ olduğundan grubun tam olarak 105 noktası vardır. $(0, 1)$ noktası daha az işe yarar: mertebesi 21'dir ve aralıkta 21'in katı olan iki sayı vardır: 84 ve 105.

::: figure fig:ecff-bsgs {fig=t4-ecff-bsgs width=0.95}
$p = 101$ için Hasse aralığı $[82, 122]$ ve $y^2 = x^3 + x + 1$ üzerindeki $P = (6, 18)$ noktası. Dev adımlar $82, 89, 96, 103$ noktalarına düşer. $103$'ten sonra çizilen bebek adımları $0, \dots, 6$, $105 = 103 + 2$ noktasına ulaşır ve orada $105P = O$ olur.
:::

```go file=examples/T4/ecfp/order.go region=order
// Multiple finds M in the Hasse interval with MP = O. It stores the baby
// steps jP for 0 <= j < m, with m^2 >= 2W + 1, and walks the giant steps
// Q = (p + 1 - W + km)P for 0 <= k < m until -Q is a baby step jP. Then
// (p + 1 - W + km + j)P = O. It uses about 2m additions and two products.
func Multiple(E *ellcurve.Curve[*big.Int], p int64, P ellcurve.Point[*big.Int]) (int64, error) {
    lo, hi := Hasse(p)
    m := isqrt(hi - lo)
    if m*m < hi-lo+1 {
        m++
    }
    baby := map[string]int64{}
    R := E.O()
    for j := range m {
        if _, ok := baby[key(R)]; !ok {
            baby[key(R)] = j
        }
        var err error
        if R, err = E.Add(R, P); err != nil {
            return 0, err
        }
    }
    Q, err := E.Mul(lo, P)
    if err != nil {
        return 0, err
    }
    G, err := E.Mul(m, P)
    if err != nil {
        return 0, err
    }
    for k := range m {
        if j, ok := baby[key(E.Neg(Q))]; ok {
            return lo + k*m + j, nil
        }
        if Q, err = E.Add(Q, G); err != nil {
            return 0, err
        }
    }
    return 0, ErrNoMultiple
}

// Order is the order of P: it takes a multiple M from Multiple and divides
// out each prime l of M while (M/l)P is still O.
func Order(E *ellcurve.Curve[*big.Int], p int64, P ellcurve.Point[*big.Int]) (int64, error) {
    M, err := Multiple(E, p, P)
    if err != nil {
        return 0, err
    }
    for _, l := range factor.Factor(uint64(M)) {
        R, err := E.Mul(M/int64(l), P)
        if err != nil {
            return 0, err
        }
        if R.Inf {
            M /= int64(l)
        }
    }
    return M, nil
}
```

## İki değişmez

$n_2$ üssü, noktaların mertebelerinin en büyüğüdür. Birkaç rastgele nokta onu yüksek olasılıkla bulur.

::: algorithm alg:ecff-structure (Rastgele noktalardan değişmezler)
Girdi: $\mathbb{F}_p$ üzerinde, $p \ge 5$, bir $y^2 = x^3 + ax + b$ eğrisi ve bir deneme sayısı $t$.
1. $N \gets \#E(\mathbb{F}_p)$, @alg:ecff-count algoritmasıyla
2. $n_2 \gets 1$
3. $t$ kez tekrarlayın: düzgün dağılımlı rastgele bir $P$ noktası seçin, sonra $P$'nin mertebesi $d$ için (@alg:ecff-order) $n_2 \gets \operatorname{lcm}(n_2, d)$ yapın
4. $n_1 = N/n_2$ ve $n_2$ değerlerini döndürün
:::

Go fonksiyonu `Random`, $x \in \mathbb{F}_p$ değerini (ya da $O$ yerine geçen bir simgeyi) ve bir işareti seçer. Bunlar bir nokta vermezse ya da ikinci işaretle $O$ veya $y = 0$ olan bir nokta gelirse yeniden dener.

Bu EKOK her zaman $n_2$ üssünü böler. $\ell \mid n_2$ olan bir asal için, mertebesinde $\ell$'nin kuvveti $n_2$'dekinden küçük olan noktalar, $n_2/\ell$ ile sıfırlananlardır. Bunlar indeksi en az $\ell$ olan bir has alt grup oluşturur. Bu yüzden $t$ noktanın hepsinin $\ell$'nin tam kuvvetini kaçırma olasılığı en çok $\ell^{-t}$'dir ve cevabın yanlış olma olasılığı en çok $\sum_{\ell \mid n_2} \ell^{-t}$'dir. Go fonksiyonu `Structure`, $\mathbb{F}_{1019}$ üzerinde $y^2 = x^3 - x$ için 30 noktayla $\mathbb{Z}/2 \times \mathbb{Z}/510$ grubunu bulur.

::: check chk:ecff-structure
1. $E(\mathbb{F}_5)$ grubu $\mathbb{Z}/3 \times \mathbb{Z}/3$ olabilir mi? $E(\mathbb{F}_7)$ olabilir mi?
2. $q = 10007$ için @alg:ecff-order içindeki $W$ ve $m$ değerlerini bulun.
3. $\#E(\mathbb{F}_q)$ karesiz olduğunda $E(\mathbb{F}_q)$ neden devirlidir?
:::
