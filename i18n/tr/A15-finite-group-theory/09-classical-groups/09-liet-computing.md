---
title: Formlarla hesap yapmak
source: content/A15-finite-group-theory/09-classical-groups/09-liet-computing.md
source_hash: "bf53cbe0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathrm{Sp}_6(3)$'ün 9 170 703 360 elemanı vardır; ondan rastgele bir elemanı nasıl elde ederiz? Rastgele bir matris formu neredeyse hiçbir zaman korumaz. Witt teoremi daha iyi bir yol verir.

::: algorithm alg:liet-isometry (Rastgele izometri)
*Girdi:* $V$ üzerinde dejenere olmayan bir form ve $V$'nin bir $b_1, \dots, b_n$ tabanı; bu taban, ortogonal hiperbolik ikililerden ve bunların ardından, onlara ortogonal anizotrop bir uzayın bir tabanından oluşur.

*Çıktı:* $V$'nin bir $g$ izometrisi. Her izometrinin olasılığı aynıdır.

1. $i = 1, \dots, n$ için 2. ve 3. adımları yapın.
2. $j < i$ için $B(gb_j, x) = B(b_j, b_i)$ doğrusal denklemlerini çözün.
3. $x \ne 0$ olana ve $x$'in değeri $b_i$'ninkiyle aynı olana, yani $Q(x) = Q(b_i)$ ya da $B(x, x) = B(b_i, b_i)$ olana kadar rastgele bir $x$ çözümü seçin. $gb_i = x$ alın.
:::

Algoritma hiçbir zaman takılmaz. Gerçekten, her adımdan sonra $gb_1, \dots, gb_i$ bağımsızdır. $L$, önceki görüntülerin gerdiği uzay olsun. $b_i$ bir ikilinin birinci vektörüyse $L$ dejenere değildir ve $x \ne 0$ olmak üzere $x \in L^\perp$'dir. Demek ki $x \notin L$'dir. $b_i$ ikinci vektörse $B(gb_{i-1}, x) = 1$'dir, oysa $gb_{i-1}$, $L$'ye ortogonaldir. Anizotrop kısmın birinci vektörü birinci durumdaki gibidir. İkinci bir vektör yalnızca, $w = b_n$ olmak üzere anizotrop bir $\langle u, w \rangle$ düzlemi olan bir kuadratik form için ortaya çıkar. $x \in L$ ise $x = \lambda gu$'dur. $\lambda^2Q(u) = Q(w)$ ve $2\lambda Q(u) = B(u, w)$'den $Q(w - \lambda u) = 0$ elde ederiz; bu bir çelişkidir.

Demek ki $i$ adımdan sonra elimizde $\langle b_1, \dots, b_i \rangle$'den $V$'ye bir izometri vardır ve @thm:liet-witt gereğince bu, $V$'nin bir izometrisine genişler. $q$ çift ve $n$ tek sayı ise ek koşulu kontrol edelim. $i = n$ için gösterilecek bir şey yoktur. $i < n$ olsun. $\langle b_1, \dots, b_i \rangle$'nin, bütün bu uzaya ortogonal olan bir vektörü 0'dır ya da izotroptur. Aynısı görüntülerin uzayı için de geçerlidir. Ama $V^\perp$'nin sıfırdan farklı bir vektörü izotrop değildir, bu yüzden $V^\perp$ iki uzayla da yalnızca 0'da kesişir.

İzometri grubu bu kısmi izometriler üzerinde geçişlidir. Dolayısıyla $i$. adımda olanaklı $x$'lerin sayısı önceki seçimlere bağlı değildir. Bu, bütün sonuçların eşit olasılıklı olduğunu ve $|G|$'nin seçim sayılarının çarpımı olduğunu ispatlar.

```go file=examples/A15/classical/isometry.go region=isometry
g := linear.Diag(make([]int, f.N)...)
for i := range f.N {
    b := unit(f.N, i)
    x0, kernel := f.solve(g, i) // the solutions of B(gb_j, x) = B(b_j, b_i) for j < i
    for {
        x := append([]int(nil), x0...)
        for _, w := range kernel {
            c := r.IntN(f.Field.Q)
            for k := range x {
                x[k] = f.Add[x[k]][f.Mul[c][w[k]]]
            }
        }
        if !zero(x) && f.Value(x) == f.Value(b) {
            for k := range x {
                g[k][i] = x[k]
            }
            break
        }
    }
}
```

Alterne bir form için her çözümün değeri doğrudur, öbür formlar için ise yaklaşık $q$ çözümden birininki doğrudur. Demek ki her adımda birkaç deneme yeter.

::: example ex:liet-average (Üreteci test etmek)
@thm:act-burnside gereğince $G$'nin elemanlarının sabit bıraktığı vektörlerin ortalama sayısı, $G$'nin $V$ üzerindeki yörüngelerinin sayısıdır. $\mathrm{Sp}_{2m}(q)$ için iki yörünge vardır, $\{0\}$ ve geri kalanı. $\mathrm{O}_6^+(2)$ için üç tane vardır: $0$, 35 izotrop vektör ve öbür 28 vektör. Programımız 20 000 rastgele elemanla $\mathrm{Sp}_6(2)$ için 2.022, $\mathrm{O}_6^+(2)$ için 2.995 ortalamasını buldu.
:::

Paketin testleri @lem:liet-isotropic-count ve @thm:liet-forms sonuçlarını, en çok 729 vektörlü bütün standart formlar için tam listelerle karşılaştırır. Transveksiyonların ve yansımaların ürettiği grupların mertebelerini de Schreier-Sims algoritmasıyla (@alg:alt-schreier-sims) hesaplar.

::: check chk:liet-computing
1. 3\. adım neden $x = 0$'ı dışlamak zorundadır?
2. $\mathrm{Sp}_6(2)$ için altı adımın her birinde kaç seçenek vardır?
3. Algoritmayı, $\mathrm{SU}_n(q)$'nun rastgele bir elemanını verecek biçimde nasıl değiştirirsiniz?
:::
