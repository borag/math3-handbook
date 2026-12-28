---
title: "Matrislerle permütasyon olarak hesaplama"
source: content/A15-finite-group-theory/08-projective-special-linear/09-pslq-computing.md
source_hash: "d37b530e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar, bir permütasyon grubunu kısa bir sabitleyenler zinciriyle saklayabilir, bkz. @alg:alt-schreier-sims. Bunu $\mathbb{F}_q$ üzerindeki bir matris grubu için kullanmak üzere, matrislerin sonlu bir küme üzerinde etki etmesini sağlıyoruz. Projektif uzayın noktaları iyi bir seçimdir.

::: algorithm alg:pslq-points (Bir matris grubunun mertebesi)
*Girdi:* bir $\mathbb{F}_q$ cismi ve bir $H$ grubunu üreten $g_1, \dots, g_k \in \mathrm{GL}_n(q)$ matrisleri.

*Çıktı:* $H$'nin mertebesi ve $\mathrm{PGL}_n(q)$'daki $\bar{H}$ görüntüsünün mertebesi.

1. $\mathbb{F}_q^n$'nin noktalarını listeleyin. Her noktayı, sıfırdan farklı son koordinatı 1 olan vektörüyle temsil edin.
2. Her $g_i$ ve her $\langle v \rangle$ noktası için $g_iv$'yi hesaplayın ve onu sıfırdan farklı son koordinatına bölün. Bu, noktaların bir $\pi_i$ permütasyonunu verir.
3. $\langle \pi_1, \dots, \pi_k \rangle$ permütasyon grubunun mertebesini @alg:alt-schreier-sims ile hesaplayın. Bu $|\bar{H}|$'dir.
4. 2\. ve 3. adımları noktaların yerine sıfırdan farklı vektörlerle, bölme olmadan yapın. Bu $|H|$'yi verir.
:::

Algoritma doğrudur. Bütün vektörleri sabit bırakan bir matris 1'dir, dolayısıyla $H$ vektörler üzerinde sadık olarak etki eder. @lem:pslq-points gereğince bütün noktaları sabit bırakan bir matris skalerdir, dolayısıyla 3. adımdaki grup $H$'nin $\mathrm{PGL}_n(q)$'daki görüntüsüdür. $|H|/|\bar{H}|$ oranı, $H$'deki skaler matrislerin sayısıdır.

4\. adım daha pahalıdır, çünkü vektörlerin sayısı noktaların sayısının $q - 1$ katıdır. $\mathrm{SL}_3(4)$ için 63 vektör ve 21 nokta vardır ve mertebeler $60\,480$ ve $20\,160$'tır. Go programımızda $\mathbb{F}_q$'nun elemanları $0, \dots, q - 1$ sayılarıdır ve `f.Mul` çarpım tablosudur. 1. ve 2. adımlar aşağıdaki satırlardır.

```go file=examples/A15/linear/points.go region=points
points, at := f.Points(len(ms[0])), map[int]int{}
for i, v := range points {
    at[f.code(v)] = i
}
for _, m := range ms {
    g := make(perm.Perm, len(points))
    for i, v := range points {
        w := f.Apply(m, v)
        last := len(w) - 1
        for w[last] == 0 {
            last--
        }
        c := f.Inv(w[last])
        for k := range w {
            w[k] = f.Mul[c][w[k]]
        }
        g[i] = at[f.code(w)]
    }
    gens = append(gens, g)
}
```

::: example ex:pslq-chain (Bir sabitleyenler zinciri)
Schreier-Sims algoritmasını, 21 nokta üzerindeki $G = \mathrm{PSL}_3(4)$ için izliyoruz. Grup geçişlidir ve $G$, 2 kat geçişli olduğundan $\langle e_1 \rangle$'in sabitleyeni öteki 20 nokta üzerinde geçişlidir.

$c$, $\langle e_1, e_2 \rangle$ düzleminin dışında bir vektör olsun. Uygun bir $s$ için, sütunları $se_1, e_2, c$ olan matrisin determinantı 1'dir. Demek ki $\langle e_1 \rangle$ ve $\langle e_2 \rangle$'nin sabitleyeni, bu iki noktadan geçen doğrunun dışındaki $21 - 5 = 16$ nokta üzerinde geçişlidir. $\langle e_i \rangle$ üç noktasının sabitleyeni, determinantı 1 olan köşegen matrislerden gelir. Bunlar 9 tanedir ve 3'ü skalerdir. Demek ki
$$
|G| = 21 \cdot 20 \cdot 16 \cdot 3 = 20160 .
$$
Bu, @eq:pslq-orders içindeki sayıdır. Son grup $\langle e_1 + e_2 + e_3 \rangle$'ü üç farklı noktaya taşır, dolayısıyla dört noktanın hepsini yalnızca 1 sabit bırakır. $G$'nin bir elemanını bu dört noktanın görüntüleri belirler.
:::

## Üreten rastgele ikililer

Küçük üreteç kümelerini nasıl buluruz? Basit bir grup için rastgele elemanlar deneyebiliriz.

::: example ex:pslq-random (İki eleman grubu ne sıklıkta üretir?)
Bir $p$ asalı için $\pi(p)$, $\mathrm{PSL}_2(p)$'de grubu üreten $(g, h)$ ikililerinin oranı olsun. Bir program bunu tam bir sayımla bulur. Simetri nedeniyle her eşlenik sınıfından yalnızca bir $g$'yi ve $g$'nin merkezleyeninin her yörüngesinden bir $h$'yi test eder.

| $p$ | 2 | 3 | 5 | 7 | 11 | 13 | 17 | 19 | 23 | 29 | 31 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\pi(p)$ | 0.500 | 0.667 | 0.633 | 0.679 | 0.770 | 0.907 | 0.925 | 0.918 | 0.949 | 0.957 | 0.959 |

$p = 5$ için kesin değer $19/30$'dur, yani 3600 ikilinin 2280'idir. $p = 11$ ile $p = 13$ arasında bir sıçrama vardır. $p = 5, 7, 11$ için @thm:pslq-galois gereğince indeksi küçük, yani $p$ olan alt gruplar vardır ve iki eleman kolayca bunlardan birinin içinde olur. Ama $\pi(19) < \pi(17)$'dir, dolayısıyla sayılar her zaman artmaz.
:::

Her deneme $\pi$ olasılığıyla başarılı oluyorsa ortalama $1/\pi$ deneme gerekir. $p = 7$ için bu yaklaşık 1.5'tir. Bir ikiliyi test etmek için, ürettiği grubun mertebesini @alg:pslq-points ile hesaplıyor ve @eq:pslq-orders ile karşılaştırıyoruz.

$p$ büyürken $\pi(p)$ oranı 1'e yaklaşır ve bu çok daha genel olarak geçerlidir. Kantor ve Lubotzky 1990'da bunu, mertebe sonsuza giderken, klasik basit gruplar için ispatladı [@kantorlubotzky1990]. $\mathrm{PSL}_n(q)$ grupları bunların arasındadır. İspatları sonlu basit grupların sınıflandırılmasını kullanır ve sonucu yalnızca ifade ediyoruz. $A_n$ grupları için buna karşılık gelen ifade Dixon'ın bir teoremidir, bkz. [@dixon1969].

::: check chk:pslq-computing
1. @alg:pslq-points, $\mathrm{SL}_4(3)$ için kaç nokta ve sıfırdan farklı kaç vektör kullanır? İki mertebenin oranı nedir?
2. $\mathbb{F}_5$ üzerinde $(1, 2, 0)$ ve $(3, 1, 0)$ vektörleri veriliyor. @alg:pslq-points algoritmasının 1. adımı bunların noktaları için hangi temsilcileri kullanır?
3. Rastgele iki eleman $\mathrm{PSL}_2(13)$'ü $0.907$ olasılıkla üretir. Bağımsız iki denemenin ikisinin de başarısız olma olasılığı nedir?
:::
