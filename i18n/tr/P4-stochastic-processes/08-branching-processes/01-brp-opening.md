---
title: "Soyadları"
source: content/P4-stochastic-processes/08-branching-processes/01-brp-opening.md
source_hash: "768511ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1931'de Alfred Lotka, Amerika Birleşik Devletleri'nde 1920'de yeni doğan erkek çocukların kaç oğlu olacağını hesapladı [@lotka1931]. 1920'de beyazlar arasındaki hayatta kalma ve doğum oranlarını kullandı. Yeni doğan 10 000 erkek çocuktan şu kadarının $k$ oğlu olacaktır:

| oğul $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| erkek çocuk | 4981 | 2103 | 1270 | 730 | 418 | 241 | 132 | 69 | 35 | 15 | 5 |

Basılı sayıların toplamı 9999'dur. Bu toplama böleriz ve sonuca Lotka dağılımı deriz. Erkek çocukların yaklaşık yarısının, $0.4981$ oranının, oğlu olmaz. Bazıları genç ölür. Ortalama $1.1451$ oğuldur.

Şimdi, Galton'ın 1873'te yaptığı gibi, babalardan oğullara geçen bir soyadını izleyin. Her adamın oğul sayısının, öteki bütün adamlardan bağımsız olarak, Lotka dağılımına uyduğunu varsayın. O zaman P1'in [[branching-process|dallanma sürecini]] elde ederiz. Ortalama olarak her kuşak öncekinin $1.1451$ katıdır, dolayısıyla on kuşak ortalama adam sayısını neredeyse dörtle çarpar.

Bu, adı kurtarmaz. Aşağıdaki program kuşakların $Z_0 = 1, Z_1, Z_2, \ldots$ büyüklüklerini izler. 2 tohumuyla ilk on ailesinin büyüklükleri şunlardır:

| aile | $0, 1, 2, \ldots, 15$ kuşaklarının büyüklükleri |
| --- | --- |
| 1 | 1, 1, 4, 8, 5, 1, 3, 4, 5, 6, 11, 24, 16, 7, 7, 2 |
| 2 | 1, 1, 7, 10, 10, 14, 10, 12, 18, 12, 16, 39, 43, 60, 69, 107 |
| 4 | 1, 1, 0 |
| 3 ve 5-10 | 1, 0 |

On addan sekizi iki kuşak sonra yok olmuştur. Öteki ikisinden biri hızlı büyür, birincisi ise 15 kuşaktan sonra zayıf görünür. @fig:brp-opening başka üç aile gösterir.

::: figure fig:brp-opening {fig=p4-brp-opening width=1.0 panels=2}
(a) Lotka dağılımı. Çubuklar, 0'dan 10'a kadar oğlu olan erkek çocukların oranlarıdır. (b) Bu dağılımla simüle edilmiş üç aile, 6. kuşağa kadar. Bir nokta bir adamdır ve bir kenar bir babayı bir oğula bağlar. İki aile tükenir, üçüncüsü hâlâ hayattadır. Üçü seçilmiştir: bütün ailelerin yaklaşık yarısında yalnızca kurucu vardır.
:::

::: algorithm alg:brp-simulate (Kuşakların büyüklükleri)
`draw` fonksiyonu tek bir bireyin çocuk sayısını verir. Sınır, sınırsız büyüyen bir aileyi durdurur: büyük bir ailenin tükenmesi pek olası değildir.

```go file=examples/P4/branching/branching.go region=simulate
// Generations simulates Z_0 = 1, Z_1, ..., Z_n. It stops early when the
// line dies out or when a generation has more than limit members.
func Generations(draw func() int, n, limit int) []int {
    z := []int{1}
    for len(z) <= n && z[len(z)-1] > 0 && z[len(z)-1] <= limit {
        next := 0
        for range z[len(z)-1] {
            next += draw()
        }
        z = append(z, next)
    }
    return z
}
```
:::

::: lean alg:brp-simulate
:::

Tablo ve resim bu bölümün sorularını doğurur. Bir soyun tükenme olasılığı nedir ve bu ne kadar sürer? Hayatta kalan bir soy ne kadar büyüktür ve $1.1451^n$ onun için doğru ölçü müdür? Tükenen bir soyun toplam kaç adamı olur? Bölümün sonunda bireyler enfekte kişilerdir, çocukları onların bulaştırdığı kişilerdir ve tükenme iyi haberdir.

::: check chk:brp-opening
1. Kurucunun en az bir oğlunun soyu hayatta kalırsa soy hayatta kalır. Bir soyun $s$ olasılıkla hayatta kaldığını varsayın. Tam 3 oğlu olan bir kurucunun soyunun hayatta kalma olasılığı nedir?
2. Lotka dağılımının ortalaması $1.1451$'dir. En az bir oğlu olan bir adamın ortalama oğul sayısı nedir?
3. @alg:brp-simulate içindeki sınır 1000'dir. Lotka dağılımlı, tek bir adamdan başlayan bir soy yaklaşık $0.88$ olasılıkla tükenir. 1000'den çok adamı olan bir soyun yine de tükenmesi ne kadar olasıdır?
:::
