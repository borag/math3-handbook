---
title: "Hesaplama"
source: content/C7-combinatorial-optimization/05-weighted-matchings/09-wmat-computing.md
source_hash: "24596c93"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

`examples/C7/matching` paketinde bu bölüm için programlar vardır: Macar yöntemi, tablolarıyla çiçek algoritması, Edmonds algoritması, ayrıt örtüleri, T-birleşimleri ve postacı. Çiçekli bir programda çok sayıda durum vardır ve hata yapmak kolaydır. Cevabına nasıl güvenebiliriz? Güvenmemiz gerekmez. Program bir eşleme ve bir dual çözüm verir, ikinci bir program da ikisini kontrol eder.

## Yalnızca tam sayılar

@prop:wmat-half-integral gereğince maliyetler tam sayıysa bütün değişkenler $\frac12$'nin katlarıdır. Bu yüzden program $2 y_v$'yi, $2 y_S$'yi ve her ayrıtın gevşekliğinin iki katını saklar. Bütün bu sayılar tam sayıdır. Sınır 2'de program, iki dış düğüm arasındaki bir ayrıtın iki katı alınmış gevşekliğini 2'ye böler. Önermenin ispatı bu sayının çift olduğunu söyler.

## Bir denetleyici

Denetleyici ağaçlar ve çiçekler hakkında hiçbir şey bilmez. Ona çizge, bir ayrıt listesi ve iki katı alınmış dual çözüm verilir. @prop:wmat-weak-duality önermesinin koşullarını test eder: ayrıtlar bir mükemmel eşleme oluşturur, hiçbir ayrıt maliyetinden fazlasını taşımaz ve iki değer eşittir.

```go file=examples/C7/matching/check.go region=check
hit := make([]int, g.N) // the edges of m at each vertex
cost := 0
for _, e := range m {
    hit[g.Edges[e].U]++
    hit[g.Edges[e].V]++
    cost += g.Edges[e].Cost
}
for v, k := range hit {
    if k != 1 {
        return fmt.Errorf("%d edges of the matching are at the vertex %d", k, v)
    }
}
load := make([]int, len(g.Edges)) // the sum of the variables at each edge
for i, e := range g.Edges {
    load[i] = d.Y[e.U] + d.Y[e.V]
}
for _, s := range d.Sets {
    in := make([]bool, g.N)
    for _, v := range s.V {
        in[v] = true
    }
    if size := count(in); s.Y < 0 || size%2 == 0 || size < 3 {
        return fmt.Errorf("the set %v with the number %d is not allowed", s.V, s.Y)
    }
    for i, e := range g.Edges {
        if in[e.U] != in[e.V] {
            load[i] += s.Y
        }
    }
}
for i, e := range g.Edges {
    if load[i] > 2*e.Cost {
        return fmt.Errorf("the edge %v carries %d halves", e, load[i])
    }
}
if d.Value() != 2*cost {
    return fmt.Errorf("the matching costs %d and the dual value is %d halves", cost, d.Value())
}
return nil
```

Paketin testleri denetleyiciyi en çok sekiz köşeli 4000 rastgele çizgede kullanır ve maliyetleri bütün eşlemeler arasında yapılan bir aramayla karşılaştırır. Mükemmel eşleme yoksa başka bir kısa fonksiyon $A$ kümesini çıkarır ve köşe sayısı tek olan bileşenleri sayar.

::: example ex:wmat-second-proof (Kasabalar için ikinci bir ispat)
Program sekiz kasaba için Kısım 5.1'in çemberlerini bulmaz. AB, CF, DG ve EH çiftlerini, şu yarıçaplarla:
$$ y_A = y_C = y_F = y_G = \tfrac52, \qquad y_B = y_E = y_H = 2, \qquad y_D = \tfrac32 , $$
ve B, E ve H'nin çevresinde genişliği $\frac12$ olan bir hendekle döndürür. Yarıçapların toplamı $\frac{35}{2}$'dir ve hendekle birlikte bu 18 eder. Hendeği geçen bir yolu kontrol edin: AB için $\frac52 + 2 + \frac12 = 5$ km'dir. Çok sayıda optimal dual çözüm vardır ve program bunlardan birini döndürür. Bu yüzden bir test, dual çözümü saklanmış bir çözümle karşılaştırmamalıdır. Onu kontrol etmelidir.
:::

## Bu ne kadar iş?

Aşağıdaki tablo, kenarı 1000 olan bir karedeki rastgele noktalar için yapılan çalıştırmaları gösteriyor. Her nokta çiftinin maliyeti, bir tam sayıya yukarı yuvarlanmış uzaklığıdır. Turlar, dual çözümün bütün değişimleridir. Son iki sütunda, sondaki hendeklerin sayısı ve genişliklerinin toplamı vardır.

| noktalar | maliyet | turlar | büzmeler | açmalar | hendekler | genişlik |
| --- | --- | --- | --- | --- | --- | --- |
| 20 | 1753 | 40 | 10 | 1 | 9 | 132 |
| 40 | 2304 | 66 | 6 | 1 | 5 | 43 |
| 80 | 2819 | 146 | 23 | 1 | 22 | 308 |
| 160 | 3920 | 368 | 33 | 2 | 30 | 377.5 |

Teorem $\frac{n}{2} \cdot \frac{3n}{2}$ tura izin verir ve bu, $n = 160$ için 19 200'dür. Programa 368 tur yetti. Burada açmalar seyrektir, ama Kısım 5.5'teki örneğin bir açmaya ihtiyacı vardır. Hendeklerin dual değerdeki payı küçüktür. Ama onlarsız, eşlemenin bir en ucuz eşleme olduğunun ispatı olmazdı.

## Daha hızlı algoritmalar

Programımız her turda bütün ayrıtlara bakar. Daha önce açılmış çiçeklere de bakar; bu daha basittir, ama Kısım 5.6'daki sayımdan yavaştır. Gabow [@gabow2018], iyi veri yapılarıyla, ağırlığı en büyük olan bir eşlemeyi $O(n(m + n \log n))$ adımda bulur. Mutlak değeri en çok $N$ olan tam sayı ağırlıklar için Duan, Pettie ve Su'nun algoritması [@duanpettiesu2018], ağırlığı en büyük ya da en küçük olan bir mükemmel eşlemeyi $O(m \sqrt{n} \log(nN))$ adımda bulur. Ağırlıksız bir en büyük eşleme için Micali ve Vazirani'nin algoritması [@micali1980] $O(\sqrt{n}\, m)$ adım sürer. Bu sınırları ispatsız veriyoruz.

::: pitfall pit:wmat-rounding (Tam sayı olmayan uzaklıklar)
Düzlemde iki nokta arasındaki uzaklık sık sık bir kareköktür. Program yuvarlanmış ondalık sayılarla çalışırsa sıkı bir ayrıtın gevşekliği $10^{-13}$ olabilir ve algoritma yanlış ağacı büyütür ya da hiç durmaz. Maliyetleri başta bir kez, sabit bir birimin tam katlarına yuvarlayın ve bu yeni problemi kesin olarak çözün. Her maliyet en çok $\delta$ kadar değişirse bulduğunuz eşlemenin maliyeti, gerçek maliyetler için en iyi eşlemeninkinden en çok $n \delta$ kadar fazladır.
:::

::: check chk:wmat-computing
1. Denetleyici neden her kümenin köşe sayısının tek olduğunu test eder?
2. Program en ucuz olmayan bir mükemmel eşleme döndürseydi denetleyici ne derdi?
3. Dikkat kutusundaki $n\delta$ sayısı nereden gelir?
:::
