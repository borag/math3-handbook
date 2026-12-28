---
title: Hesaplama
source: content/C7-combinatorial-optimization/03-paths-trees/09-spst-computing.md
source_hash: "4199a877"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

“15” yazan bir program yanılıyor olabilir; bir yol ve bir potansiyel yazan bir program ise kontrol edilebilir. Rota için denetleyici, bir dakikada okunacak kadar kısadır. Yolun nasıl bulunduğunu bilmez.

```go file=examples/C7/paths/check.go region=check-path
for _, a := range d.Arcs {
    if pi[a.To]-pi[a.From] > a.Cost {
        return fmt.Errorf("the arc %v is shorter than the difference of the potential", a)
    }
}
at, cost := s, 0
for _, i := range p {
    if d.Arcs[i].From != at {
        return fmt.Errorf("the arc %v does not start at %d", d.Arcs[i], at)
    }
    at, cost = d.Arcs[i].To, cost+d.Arcs[i].Cost
}
if at != t || cost != pi[t]-pi[s] {
    return fmt.Errorf("the path ends at %d with the cost %d, the bound is %d", at, cost, pi[t]-pi[s])
}
return nil
```

@eq:spst-telescope gereğince bu testi geçen bir ikili optimaldir. `examples/C7/paths` paketi bütün bölüm için böyle çalışır. Tablonun son satırı dışında her algoritma bir çözümü bir dual çözümle birlikte döndürür ve ayrı bir fonksiyon ikisini de kontrol eder.

| problem | çözüm | sertifika | zaman |
| --- | --- | --- | --- |
| en kısa yol | yol | potansiyel ya da kesim katmanları | $O(n^2 + m)$ |
| en küçük ortalama | döngü | $c - \mu^*$ için potansiyel | $O(nm)$ |
| en ucuz kapsayan ağaç | ağaç | $z_U$ sayıları | $O(m \log m)$ |
| en ucuz köklü yönlü ağaç | köklü yönlü ağaç | $y_U$ sayıları | $O(nm)$ |
| $k$ köklü yönlü ağaç | yay kümeleri | $k + 1$'den az yayın girdiği bir küme | $km$ akış |

$O(n^2 + m)$ zamanı, negatif olmayan maliyetler ya da onları negatif olmayan hâle getiren bir tahmin içindir. Ağaç için verilen zaman, $O(n^2)$ adım sürebilen bütün kümelerin yazılmasını içermez.

## Yuvarlama yok

Bütün programlar tam sayılar kullanır. Karp formülünde, paydaları pozitif olan $p/q$ ve $p'/q'$ oranları $p q' < p' q$ ile karşılaştırılır. $c - \mu^*$ maliyetlerinin potansiyelinde kesirler vardır, ama $\mu^* = c(C) / \lvert C \rvert$'dir. Bu yüzden denetleyici döngünün uzunluğuyla çarpar ve $\lvert C \rvert \, c(a) - c(C)$ tam sayı maliyetlerini test eder. Bir sertifika yuvarlanmış sayılarla test edilirse yanlış bir çözüm testi geçebilir ve o zaman testin pek değeri kalmaz.

## Eksiksiz aramaya karşı testler

Paketin testleri, algoritmaları küçük rastgele girdilerde eksiksiz bir aramayla ya da dual çözümün sınırıyla karşılaştırır. @thm:spst-karp ve @thm:spst-arborescence teoremlerinde olduğu gibi, teoremin izin verdiği yerlerde maliyetlerin birçoğu negatiftir.

| algoritma | rastgele girdi | köşe | neyle karşılaştırılıyor |
| --- | --- | --- | --- |
| yönlendirilmiş arama | 2000 | 2-6 | bütün yollar |
| kesim katmanları | 1000 | 2-6 | uzaklık |
| Karp formülü | 2000 | 1-6 | bütün döngüler |
| $z$'li Kruskal | 1000 | 2-7 | dual çözümün sınırı |
| $y$'li köklü yönlü ağaç | 3000 | 1-6 | bütün köklü yönlü ağaçlar |
| ayrık köklü yönlü ağaçlar | 300 | 2-5 | en zayıf küme |

Denetleyicilerin testi de bunun bir parçasıdır. Paket her tür denetleyiciye, bir sayısı değiştirilmiş bir potansiyel ya da döngüsü olan bir ağaç gibi yanlış bir sertifika verir ve denetleyici onu reddetmelidir. Her şeyi kabul eden bir denetleyici öbür bütün testleri de geçerdi.

::: example ex:spst-random-guess (Bir tahmin ne kadar kazandırır)
Haritada, hedef G olmak üzere, @eq:spst-guess koşullarını sağlayan 1000 rastgele tahmin ürettik. Arama bunların 24'ünde 4 kasaba, 33'ünde 5 kasaba, 135'inde 6 kasaba, 364'ünde 7 kasaba ve 444'ünde 8 kasabanın hepsini bitirdi. Demek ki rastgele bir tahmin, hepsi izin verilen tahminler olduğu hâlde, pek yardım etmez. İki eksenli tahmin harita hakkında bir şey bilir ve yalnızca en kısa rotanın dört kasabasını bitirir. 1001 aramanın hepsi 15 döndürür.
:::

::: check chk:spst-computing
1. Yol denetleyicisine A, C, D, G yolu ve $0, 4, 6, 11, 8, 10, 15, 4$ potansiyeli veriliyor. Denetleyici kabul eder mi?
2. Denetleyici, $\pi$'nin bir aramadan gelip gelmediğini test etmez. Bu neden bir eksik değildir?
3. İki döngünün maliyetleri 7 ve 12, uzunlukları 5 ve 9'dur. Hangi ortalama daha küçüktür? Bölme yapmadan karşılaştırın.
:::
