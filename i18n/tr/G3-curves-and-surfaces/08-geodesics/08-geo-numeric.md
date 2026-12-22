---
title: Bilgisayarla jeodezikler
source: content/G3-curves-and-surfaces/08-geodesics/08-geo-numeric.md
source_hash: "3cf8e163"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En basit yüzeyler dışında, jeodezik denklemlerinin kapalı biçimde bir çözümü yoktur. Bir bilgisayar bunları adım adım çözer ve aynı yöntem vektörleri paralel taşıma ile taşır. Daha zor problem, verilen iki nokta arasında bir jeodezik bulmaktır. Bunu atış yöntemiyle çözeriz: hedefe varana kadar başlangıç hızını değiştiririz.

## Denklemleri integre etmek

$\mathbf{y} = (u, v, u', v') \in \mathbb{R}^4$ durumuyla, @eq:geo-equations sistemi $\mathbf{y}' = \mathbf{f}(\mathbf{y})$ biçimindedir; burada $\mathbf{f}$ şöyle tanımlıdır:
$$ \mathbf{f}(u, v, u', v') = \Big( u', \ v', \ -\sum_{i, j} \Gamma^1_{ij}\,(x^i)'(x^j)', \ -\sum_{i, j} \Gamma^2_{ij}\,(x^i)'(x^j)' \Big) . $$ {#eq:geo-first-order}
Toplamlar $i, j = 1, 2$ üzerinden alınır, bu yüzden karışık sembol iki kez görünür: @eq:geo-equations içinde $2\Gamma^k_{12}$ olarak. Programın Christoffel sembollerine $(u, v)$ fonksiyonu olarak ihtiyacı vardır. Bir dönel yüzey için semboller @eq:geo-revolution-symbols ile gelir. Genel bir harita için semboller, Bölüm 7'deki @alg:egr-christoffel algoritmasının farklarıyla metrikten elde edilir.

```go file=examples/G3/geodesic/geodesic.go region=equations
// Rate is the right side of the geodesic equations written as a system of order one: the second derivative of
// the k-th coordinate is -Gamma^k_ij d^i d^j, summed over i and j, where d = (u', v') is the velocity.
func Rate(g Symbols, y State) State {
    gam := g(y[0], y[1])
    d := [2]float64{y[2], y[3]}
    var acc [2]float64
    for k := 0; k < 2; k++ {
        for i := 0; i < 2; i++ {
            for j := 0; j < 2; j++ {
                acc[k] -= gam[k][i][j] * d[i] * d[j]
            }
        }
    }
    return State{y[2], y[3], acc[0], acc[1]}
}
```

$\mathbf{y}' = \mathbf{f}(\mathbf{y})$ sistemini, @sec:scv-numeric içindeki gibi, klasik Runge-Kutta yöntemiyle çözeriz. Bu yöntem $h$ adımı ile $h^4$ mertebesinde hata yapar. Programda `Integrate`, @alg:geo-integrate adımlarını herhangi bir $\mathbf{f}$ için yapar ve `Geodesic` bunu `Rate` üzerine uygular.

::: algorithm alg:geo-integrate (Runge-Kutta yöntemiyle bir jeodezik)
Girdi: semboller, bir başlangıç durumu $\mathbf{y}_0 = (u_0, v_0, u_0', v_0')$, bir $T$ süresi ve $n$ adım sayısı.

1. $h = T/n$ olsun.
2. $i = 0, 1, \dots, n - 1$ için $\mathbf{k}_1 = \mathbf{f}(\mathbf{y}_i)$, $\mathbf{k}_2 = \mathbf{f}(\mathbf{y}_i + h\mathbf{k}_1/2)$, $\mathbf{k}_3 = \mathbf{f}(\mathbf{y}_i + h\mathbf{k}_2/2)$ ve $\mathbf{k}_4 = \mathbf{f}(\mathbf{y}_i + h\mathbf{k}_3)$ değerlerini hesaplayın ve $\mathbf{y}_{i+1} = \mathbf{y}_i + h(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4)/6$ alın.
3. $\mathbf{y}_0, \dots, \mathbf{y}_n$ değerlerini döndürün.
:::

::: lean alg:geo-integrate
:::

Testler programı bildiğimiz cevaplarla karşılaştırır. Birim kürede, $(u, v) = (0, 0)$ noktasından $(\cos 0.7, \sin 0.7)$ birim hızıyla çıkan jeodezik, @prop:geo-sphere gereğince bir büyük çemberdir. $0 \le t \le 2.5$ aralığında $2500$ adımla uzaydaki en büyük hata $2.9 \times 10^{-14}$ olur. $A = 2$ ve $R = 0.8$ olan simit üzerinde, üç jeodeziğin Clairaut sabitleri $40$ süresi boyunca yaklaşık $10^{-14}$ hassasiyetle sabit kalır; @thm:geo-clairaut de bunu söyler. Metriğin farklarından elde edilen sembollerle, $5$ süresinden sonra bir jeodezik, tam sembollerle bulunandan $9.3 \times 10^{-7}$ uzakta biter.

## Atış

$\mathbf{p} = \mathbf{x}(p_1, p_2)$ noktasından $\mathbf{q} = \mathbf{x}(q_1, q_2)$ noktasına bir jeodezik bulmak için, $\mathbf{e}(\mathbf{w})$ ile, $\mathbf{p}$ noktasından $\mathbf{w} = (u_0', v_0')$ başlangıç hızıyla çıkan jeodeziğin $1$ anındaki noktasını, harita içinde, gösterelim. İki bilinmeyenli $\mathbf{F}(\mathbf{w}) = \mathbf{e}(\mathbf{w}) - (q_1, q_2) = \mathbf{0}$ denklemlerini [[newton-method|Newton yöntemi]] ile çözeriz. $\mathbf{q}$, $\mathbf{p}$ noktasına yakınsa $\mathbf{w} = (q_1 - p_1, q_2 - p_2)$ tahmini iyidir, çünkü @thm:geo-exp-diffeo gereğince $\exp_{\mathbf{p}}$, $\mathbf{0}$ yakınında birim dönüşüme yakındır.

::: algorithm alg:geo-shooting (Atışla iki nokta arasında bir jeodezik)
Girdi: semboller, haritada $(p_1, p_2)$ ve $(q_1, q_2)$ noktaları, bir ilk tahmin $\mathbf{w}$, $n$ adım sayısı, farklar için bir $\delta$ adımı, bir tolerans ve en büyük yineleme sayısı.

1. $\mathbf{F}(\mathbf{w})$ değerini, $(p_1, p_2, w_1, w_2)$ durumundan $1$ anına kadar @alg:geo-integrate ile hesaplayın.
2. $\lVert \mathbf{F}(\mathbf{w}) \rVert$ toleransın altındaysa ya da yinelemeler bittiyse $\mathbf{w}$ ve $\lVert \mathbf{F}(\mathbf{w}) \rVert$ değerlerini döndürün.
3. $j = 1, 2$ için, $\mathbf{F}'(\mathbf{w})$ matrisi $J$'nin $j$-inci sütununu $(\mathbf{F}(\mathbf{w} + \delta\mathbf{e}_j) - \mathbf{F}(\mathbf{w} - \delta\mathbf{e}_j))/(2\delta)$ olarak oluşturun.
4. $\mathbf{w}$ yerine $\mathbf{w} - J^{-1}\mathbf{F}(\mathbf{w})$ yazın ve adım 1'e gidin.
:::

::: lean alg:geo-shooting
:::

Programın `Shoot` fonksiyonu bu adımları yapar. Test, $A = 2$ ve $R = 0.8$ olan simit üzerinde $\mathbf{p} = \mathbf{x}(0, 0.3)$ noktasından $\mathbf{q} = \mathbf{x}(1.5, 2.0)$ noktasına, $400$ adım ve $\delta = 10^{-6}$ ile atış yapar. $\mathbf{w} = (1.5, 1.7)$ tahmini kötüdür ve ilk Newton adımı $(0.0147, 14.32)$ noktasına fırlar, ama yedi adımdan sonra $\mathbf{w} = (0.687829470, 3.442596155)$ değerinde durur ve jeodezik haritada $\mathbf{q}$ noktasını $6.7 \times 10^{-15}$ ile ıskalar. Uzunluğu, $\sqrt{E u_0'^2 + G v_0'^2} = 3.346648$ hızına eşittir. @fig:geo-shooting içindeki resim denemeleri ve ıskayı gösterir. Son adımlarda doğru basamak sayısı her adımda yaklaşık iki katına çıkar; Newton yöntemi basit bir kökün yakınında bunu vaat eder.

::: figure fig:geo-shooting {fig=g3-geo-shooting width=1.0}
$A = 2$ ve $R = 0.8$ olan simit üzerinde $\mathbf{p} = \mathbf{x}(0, 0.3)$ noktasından $\mathbf{q} = \mathbf{x}(1.5, 2.0)$ noktasına atış. Solda: Newton yönteminin denediği başlangıç hızlarıyla $[0, 1]$ üzerindeki jeodezikler; ilk tahmin haritada $\mathbf{w} = \mathbf{q} - \mathbf{p}$ değeridir. Sonuncusu $\mathbf{q}$ noktasına varır. Sağda: haritadaki ıska, $10$ kuvvetleri ölçeğinde, Newton yönteminin adımına karşı. Bilgisayar, yöntemin Go programının değerinde $10^{-8}$ hassasiyetle bittiğini ve ıskanın $10^{-12}$ altında olduğunu kontrol etti.
:::

Atış bir jeodezik bulur, en kısa olanı değil. Simidin noktalarını sonsuz sayıda jeodezik birleştirir; bunlar tüpün ya da eksenin etrafına farklı biçimlerde dolanır ve Newton yönteminin hangisini bulacağına ilk tahmin karar verir. Tahmin kötüyse yöntem hiç yakınsamayabilir (@exr:geo-shooting-compute).

## Paralel taşıma

Verilen bir $(u(t), v(t))$ eğrisi boyunca bir paralel alan için @eq:geo-transport-system sistemi $(a, b)$ cinsinden doğrusaldır ve aynı Runge-Kutta yöntemi onu çözer. Zamanı duruma koyarız, böylece `Integrate` değişmeden uygulanır. Programın `Transport` fonksiyonu bunu yapar.

::: algorithm alg:geo-transport (Bir eğri boyunca paralel taşıma)
Girdi: semboller, türeviyle birlikte bir $c(t) = (u(t), v(t))$ eğrisi, $c(0)$ noktasında bir teğet vektörün $\mathbf{x}_u$, $\mathbf{x}_v$ tabanındaki bileşenleri $(a_0, b_0)$, bir $T$ süresi ve $n$ adım sayısı.

1. $\mathbf{f}(t, 0, a, b) = (1, 0, r_1, r_2)$ olsun. Burada $r_k = -\sum_{i, j} \Gamma^k_{ij}(c(t))\,c_i'(t)\,w_j$ ve $w = (a, b)$.
2. $\mathbf{y}' = \mathbf{f}(\mathbf{y})$ sistemini $(0, 0, a_0, b_0)$ noktasından @alg:geo-integrate ile $T$ süresi ve $n$ adımla çözün.
3. $\mathbf{y}_n$'nin son iki bileşenini döndürün.
:::

::: lean alg:geo-transport
:::

Test, $\mathbf{x}_u/\lVert \mathbf{x}_u \rVert$ birim vektörünü birim kürenin enlem çemberleri etrafında $4000$ adımla taşır ve sonucu @eq:geo-latitude-rotation ile karşılaştırır. $v_0 = 0.3$, $\pi/6$ ve $1.2$ için hata en çok $2.2 \times 10^{-13}$ olur. $v_0 = \pi/6$ için vektör kendisinin negatifi olarak geri gelir.

Bölüm 9'un programı vektörleri uzayda, Christoffel sembolleri olmadan, $\mathbf{w}' = -\langle \mathbf{w}, \mathbf{N}' \rangle\,\mathbf{N}$ ile taşır. Bir test iki programı karşılaştırır. İkisi de $\mathbf{x}_u/\lVert \mathbf{x}_u \rVert$ vektörünü simit haritasında $(0.4, 0.7)$ merkezli $0.5$ yarıçaplı çemberin etrafında bir kez taşır. Vektörü aynı $0.582128125$ açısı kadar, $3.8 \times 10^{-12}$ hassasiyetle döndürürler. Bölüm 9'daki yerel Gauss-Bonnet teoremi bu açıyı açıklar: açı, eğrinin içindeki bölge üzerinde $K$'nin integralidir.

::: check chk:geo-numeric
1. @alg:geo-integrate algoritmasının bir adımı sembollerin kaç kez hesaplanmasını ister? Jeodezik başına $n$ adımla, @alg:geo-shooting algoritmasının bir yinelemesi kaç hesap ister?
2. Hesaplanmış bir jeodeziğin $\sqrt{E u'^2 + 2F u'v' + G v'^2}$ hızı neden programın iyi bir testidir?
3. $\mathbf{p}$ noktasından $\mathbf{q} = \mathbf{p}$ noktasına, $\mathbf{w} = \mathbf{0}$ tahminiyle atış yapın: Newton yöntemi ne döndürür ve bu hangi jeodeziktir?
:::
