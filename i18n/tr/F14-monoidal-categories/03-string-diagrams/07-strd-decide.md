---
title: Eşitliğe karar vermek
source: content/F14-monoidal-categories/03-string-diagrams/07-strd-decide.md
source_hash: "3cb7346b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Katmanlı iki diyagram verildiğinde bir bilgisayar bunların aynı resim olup olmadığını söyleyebilir mi?

::: proposition prop:strd-decidable (Bir diyagramın sınıfı sonludur)
$d \colon p \to q$, bir $\Sigma$ imzası üzerinde $n$ katmanlı bir diyagram olsun.

1. $d$'nin $\sim$ altındaki sınıfı sonludur. Dolayısıyla bir algoritma iki diyagramın denk olup olmadığına karar verir.
2. $d = d_1 \otimes \dots \otimes d_k$ olsun; burada $d_i = f_{i, n_i} \circ \dots \circ f_{i, 1}$, $t(f_{i, j}) = s(f_{i, j + 1})$ olan $n_i \ge 1$ kutudan oluşan bir sütundur. Bu kutuların hiçbir kaynağının ve hiçbir hedefinin boş sözcük olmadığını varsayalım. O zaman $d$'nin sınıfında $\dfrac{(n_1 + \dots + n_k)!}{n_1! \cdots n_k!}$ diyagram vardır.
:::

::: proof
*Madde 1.* Bir hamle kaynak sözcüğünü, katman sayısını ve her kutunun kaç kez geçtiğini korur. Demek ki bir $e \sim d$ diyagramı, aynı kutuların, her birinin solunda bir $u$ sözcüğü olmak üzere, bir sırayla listesidir. $L$, $p$'nin uzunluğu ile $d$'nin $n$ katmanı için bütün $t(f)$'lerin uzunluklarının toplamı olsun. $e$'nin iki katmanı arasındaki her sözcüğün en çok $L$ harfi vardır. Bir katmanın üstündeki sözcüğü, katmanın $f$ kutusunu ve $u$'nun uzunluğunu bilirsek katmanı ve altındaki sözcüğü de biliriz. Demek ki $p$, kutuların sırası ve $n$ uzunluk, $e$'yi belirler. Böyle en çok $n! \, (L + 1)^n$ diyagram vardır. $d$'den başlayarak, hiçbir yeni diyagram çıkmayana kadar, hamlelerin ulaşabildiği bütün diyagramları listeleriz. O zaman ancak ve ancak $e$ listedeyse $e \sim d$ olur.

*Madde 2.* Bir *karma*, bütün $f_{i, j}$ kutularının, her sütunun kutularının kendi sırasını koruduğu bir sıralamasıdır. Bir karma, kaynağı $d$'ninki olan bir diyagram verir. $i$ sütununun sıradaki kutusu geldiğinde, solundaki $u$ sözcüğü $1, \dots, i - 1$ sütunlarının o andaki sözcüklerinden oluşur. Karmaların sayısı iddiadaki sayıdır, çünkü bir karma, bütün yerler arasından her sütunun yerlerinin bir seçimidir.

Farklı karmalar farklı diyagramlar verir. Varsayım gereğince bütün sütunların o andaki sözcükleri boştan farklıdır. Dolayısıyla $1, \dots, k$ sütunları için $u$ sözcüklerinin uzunlukları $i$ ile kesin olarak artar ve $u$'nun uzunluğu sıradaki kutunun sütununu söyler.

Karmaların kümesi hamleler altında kapalıdır. $(u, f, y)$ ve $(x, g, w)$, bir karmanın komşu katmanları olsun. $f$ ve $g$ aynı sütundaysa $u = x$ olur. Bir hamle için $u \, t(f)$'nin $x$'in bir başlangıcı ya da $x \, s(g)$'nin $u$'nun bir başlangıcı olması gerekir. Bu olanaksızdır, çünkü $t(f)$ ve $s(g)$ boş değildir. $f$, $g$'nin sütununun solundaki bir sütundaysa $x$, $u$'dan daha uzundur, dolayısıyla @eq:strd-move içindeki yalnızca birinci biçim uygulanabilir. Hamle iki kutunun yerlerini değiştirir ve yeni sıra bir karmadır. $f$'nin sağda olduğu durum, ikinci biçimle aynıdır.

Son olarak, bütün karmalara ulaşılabilir. Bir karma, önce sütun 1'in, sonra sütun 2'nin bütün kutularının geldiği ve böyle süren liste değilse, komşu olan en az iki kutu yanlış sıradadır. Bunlar farklı sütunlardadır, dolayısıyla bir hamle onların yerlerini değiştirir. Sonlu sayıda hamleden sonra $d$'nin listesine ulaşırız.
:::

Her birinde bir kutu olan dört sütun için bu, @sec:strd-opening kısmındaki 24 formülü verir. 2 ve 3 kutulu sütunlar için $5!/(2! \, 3!) = 10$ verir.

Madde 2'deki varsayım gereklidir. @ex:strd-cup gereğince, $f \colon a \to ()$ ve $g \colon () \to b$ ile $g \circ f$ diyagramı iki kutulu bir sütundur. Formül 1 verir, ama sınıfta 3 diyagram vardır, çünkü bir hamle aynı sütundaki iki kutuya uygulanır.

::: algorithm alg:strd-class (Bir diyagramın sınıfı)
Girdi: bir $d$ diyagramı. Çıktı: $d$'ye denk olan bütün diyagramlar.

1. $d$'yi bir listeye koyun.
2. Listedeki sıradaki diyagramı alın ve bir yer değiştirme hamlesinin verdiği bütün diyagramları oluşturun. Yeni olanları listeye ekleyin.
3. Listenin son diyagramı kullanılana kadar adım 2'yi tekrarlayın.
:::

Go paketi `strings` içinde bir $(u, f, v)$ katmanı, $u$'nun uzunluğu ve $f$ kutusu olarak saklanır. Hamle, her biçim için bir durumla, şudur.

```go file=examples/F14/strings/strings.go region=moves
var out []Diagram
for i := 1; i < len(d.Layers); i++ {
    f, g := d.Layers[i-1], d.Layers[i]
    swap := func(first, second int) {
        ls := slices.Clone(d.Layers)
        ls[i-1], ls[i] = Layer{first, g.Box}, Layer{second, f.Box}
        out = append(out, Diagram{d.Source, ls})
    }
    if f.At+len(f.Box.Target) <= g.At { // f is on the left
        swap(g.At-len(f.Box.Target)+len(f.Box.Source), f.At)
    }
    if g.At+len(g.Box.Source) <= f.At { // f is on the right
        swap(g.At, f.At-len(g.Box.Source)+len(g.Box.Target))
    }
}
return out
```

Paketin testleri yukarıdaki 24, 10 ve 3 sayılarını doğrular.

Liste uzun olabilir. Delpeuch ve Vicary hızlı bir algoritma buldu [@delpeuchvicary2022]. Sonuçlarını ispatsız ifade ediyoruz. Her kutudan öbür her kutuya ipler boyunca gidebiliyorsak bir diyagrama *bağlantılı* diyelim. Bağlantılı bir diyagram için hamleyi yalnızca @eq:strd-move içindeki birinci ikiliden ikinciye doğru kullanın. O zaman sonsuz bir hamle dizisi yoktur ve son diyagram seçimlere bağlı değildir. Demek ki bağlantılı iki diyagram, ancak ve ancak son diyagramları aynı ise denktir. Yazarlar ayrıca bağlantılı diyagramlar için doğrusal zamanda, bütün diyagramlar için ise ikinci dereceden zamanda çalışan birer algoritma verir. İki skaler bağlantılı değildir ve orada tek yöndeki hamleler sonsuza kadar sürer.

::: check chk:strd-decide
1. Üç $a \to a$ kutusu yan yana duruyor ve birincisinin altında dördüncü bir $a \to a$ kutusu duruyor. Bu resme kaç katmanlı diyagram karşılık gelir?
2. Üç skaler $s_1$, $s_2$, $s_3$ veriliyor. $s_1 \otimes s_2 \otimes s_3$'ün sınıfında kaç diyagram vardır? @prop:strd-decidable içindeki madde 2 uygulanabilir mi?
:::
