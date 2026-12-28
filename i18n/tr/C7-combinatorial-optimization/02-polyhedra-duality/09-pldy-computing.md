---
title: Hesaplama
source: content/C7-combinatorial-optimization/02-polyhedra-duality/09-pldy-computing.md
source_hash: "bddab2fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Elipsoit yöntemi ispatlar için bir araçtır. Uygulamada eşitsizlikleri simpleks yöntemine birer birer veririz. Programlar kesin kesirlerle hesaplar.

## Yeni bir satır

@fig:pldy-integer-hull içindeki politop üzerinde $2x_1 + 3x_2$'yi maksimize edelim. İki satırın aylak değişkenleri $s_1 = 3 + x_1 - 2x_2$ ve $s_2 = 7 - 2x_1 - x_2$'dir. Simpleks yöntemi, temel olmayan bilinmeyenler $s_1$ ve $s_2$ iken biter:
$$ x_1 = \tfrac{11}{5} + \tfrac{1}{5} s_1 - \tfrac{2}{5} s_2, \qquad x_2 = \tfrac{13}{5} - \tfrac{2}{5} s_1 - \tfrac{1}{5} s_2, \qquad 2x_1 + 3x_2 = \tfrac{61}{5} - \tfrac{4}{5} s_1 - \tfrac{7}{5} s_2 . $$
Son denklemin katsayıları en çok 0'dır, dolayısıyla $s_1 = s_2 = 0$ optimaldir ve $(11/5, 13/5)$'te $61/5$ değerini verir. Bu nokta, tam sayı zarfının bir faseti olan $x_1 + x_2 \le 4$'ü ihlal eder. Yeni satıra $s_3$ aylak değişkenini verin ve $x_1$ ile $x_2$'nin denklemlerini yerine koyun:
$$ s_3 = 4 - x_1 - x_2 = -\tfrac{4}{5} + \tfrac{1}{5} s_1 + \tfrac{3}{5} s_2 . $$
$-4/5$ değeri negatiftir, dolayısıyla nokta artık olurlu değildir. Ama amaç fonksiyonunun katsayıları değişmedi ve hâlâ en çok 0'dır. Çözüm *dual olurlu*dur. @sec:lpsx-duality kısmındaki dual simpleks yöntemi bu durum içindir. Değeri negatif olan $s_3$ bilinmeyenini temelden çıkarır. Giren bilinmeyen $s_1$ ya da $s_2$'dir. $\frac{4}{5} : \frac{1}{5} = 4$ ile $\frac{7}{5} : \frac{3}{5} = \frac{7}{3}$'ü karşılaştırın. Küçük olan oran bütün katsayıları en çok 0 olarak tutar, dolayısıyla $s_2$ girer. Bir değiştirme, $(5/3, 7/3)$'te yeni optimum $31/3$'ü verir. Baştan başlamadık.

## Döngü

::: algorithm alg:pldy-cutting-loop (İhlal edilen eşitsizliklerle döngü) {lean="none: checked by the Go tests"}
Girdi: bir $c$ satırı, ayırma yordamı olan sonlu bir $\mathcal{A}$ eşitsizlik ailesi ve istenen bütün noktalar için geçerli olan, $\max \{cx : Bx \le d\}$'nin sonlu olduğu bir $Bx \le d$ satır sistemi.
1. $\max \{cx : Bx \le d\}$ programını simpleks yöntemiyle çözün. $x$ optimal çözüm olsun.
2. Yordamdan, $\mathcal{A}$'nın $x$ tarafından ihlal edilen bir eşitsizliğini isteyin. Böyle bir eşitsizlik yoksa $x$'i döndürün.
3. İhlal edilen eşitsizliği sisteme ekleyin.
4. Yeni programı, eski temelden başlayarak dual simpleks yöntemiyle çözün. Olurlu noktası yoksa durun ve ilk satırları ve $\mathcal{A}$'yı sağlayan hiçbir nokta olmadığını söyleyin. Bunu, bir satır negatif olmayan terimlerin bir toplamının negatif olduğunu söylediğinde görürüz. Aksi hâlde $x$ yeni optimal çözüm olsun ve 2. adıma gidin.
:::

::: proposition prop:pldy-loop-correct (Döngü doğrudur) {lean="none: checked by the Go tests"}
$P$, başlangıçtaki $Bx \le d$'yi ve $\mathcal{A}$'nın bütün eşitsizliklerini sağlayan noktaların kümesi olsun. @alg:pldy-cutting-loop en çok $|\mathcal{A}|$ eklemeden sonra durur. $cx = \max \{cx : x \in P\}$ olan bir nokta döndürür ya da $P$'nin boş olduğunu doğru olarak söyler.
:::

::: proof
Bir turun $x$ çözümü, programının bütün satırlarını sağlar. Demek ki ihlal edilen eşitsizlik bunların arasında değildir ve her tur $\mathcal{A}$'nın yeni bir üyesini ekler. Dolayısıyla en çok $|\mathcal{A}|$ ekleme vardır. Bland kuralıyla simpleks yöntemi ve dual simpleks yöntemi durur (@thm:lpsx-bland; dual yöntem, dual program üzerindeki primal yöntemdir).

Döngünün her programının, $P$'yi içeren bir olurlu kümesi vardır. Demek ki bir programın olurlu noktası yoksa $P$ boştur. Aksi hâlde maksimumu en çok birincininkidir, dolayısıyla sonlu kalır. Son $x$ hiçbir şeyi ihlal etmiyorsa $x \in P$'dir. Değeri, $P$'yi içeren bir küme üzerindeki maksimumdur, dolayısıyla $P$ üzerindeki maksimumdur.
:::

Her tur yordamı bir kez çağırır ve bir doğrusal program çözer. Önerme turların sayısını yalnızca $|\mathcal{A}|$ ile sınırlar ve bu üstel olabilir. Elipsoit yönteminin polinom bir sınırı vardır. Uygulamada döngü, sınırdan çok daha az tur gerektirir. Her turun değeri gerçek maksimum için bir üst sınırdır, dolayısıyla doğru bir sınırla erken durabiliriz.

```go file=examples/C7/polyhedra/cutting.go region=cutting-loop
t, err := Solve(c, start)
var rounds []Round
for err == nil {
    x := t.X()
    rounds = append(rounds, Round{X: x, Value: Dot(c, x), Rows: t.M, Pivots: t.Pivots})
    cut, found := violated(x)
    if !found {
        return rounds, t, nil // x satisfies the whole family
    }
    rounds[len(rounds)-1].Cut = &cut
    t.Add(cut)
    err = t.Dual() // the old tableau still has C ≤ 0
}
return rounds, t, err
```

@fig:pldy-cutting içinde $\mathcal{A}$ ailesi, tam sayı zarfının eğik, üst ve sağ dört fasetinden oluşur ve döngü bunların ikisini kullandı.

::: figure fig:pldy-cutting {fig=c7-pldy-cutting width=0.95}
@fig:pldy-integer-hull içindeki politop üzerinde $2x_1 + 3x_2$ için döngü. Kesikli doğrunun eğimi amaç fonksiyonununkidir ve doğru optimal köşeden geçer. Noktalı doğru ihlal edilen satıra aittir. Sol: değer $61/5$'tir ve $x_1 + x_2 \le 4$ ihlal edilir. Orta: değer $31/3$'tür ve $x_2 \le 2$ ihlal edilir. Sağ: $(2, 2)$ tam sayı noktasında değer 10'dur. Tam sayı zarfının öbür iki fasetine hiç gerek kalmadı.
:::

## Bir milyon üyeli bir aile

Şimdi Kısım 2.8'in ailesini $n = 20$ koordinatla ve $c$'de 1'den 50'ye kadar rastgele tam sayı katsayılarla alın. Başlangıç sistemi $0 \le x_j \le n$'dir. Yordam, Kısım 2.8'deki gibi sıralar.

| $n$ | eşitsizlikler | turlar | sondaki satırlar | değiştirmeler | her tur baştan başlarsa değiştirmeler |
| --- | --- | --- | --- | --- | --- |
| 4 | 15 | 4 | 7 | 8 | 25 |
| 8 | 255 | 10 | 17 | 21 | 117 |
| 12 | 4095 | 22 | 33 | 51 | 376 |
| 16 | 65 535 | 35 | 50 | 77 | 1331 |
| 20 | 1 048 575 | 55 | 74 | 173 | 2183 |

$n = 20$ için döngü, 1 048 575 eşitsizliğin 54'ünü ekler. Son sütun, dual simpleks yönteminin ne kazandırdığını gösterir. Cevap elle kontrol edilebilir. En büyük katsayıyı 20 ile, ikinci büyüğü 19 ile eşler ve böyle sürer. Bölüm 9, bu açgözlü kuralın böyle aileler için optimal olduğunu, @ex:pldy-nested içindekine benzer bir dual çözümle ispatlar.

## Kesin sayılar

Cramer kuralı gereğince (@cor:cramer) bir temel çözümün bilinmeyenleri determinantların oranlarıdır. Demek ki küçük tam sayılı veriler için kesirler ölçülü büyüklükte kalır. Kesin kesirler yavaş ve güvenlidir. Kayan noktalı sayılarla çalışan bir program hızlıdır, ama toplamı $1 + 10^{-12}$ olan bir noktada $x_1 + x_2 \le 1$'in ihlal edilip edilmediğine karar vermelidir.

Paketin testleri 400 küçük rastgele program çözer ve her seferinde primal değeri dual değerle karşılaştırır. Bu bölümün tablolarındaki sayıları da kontrol ederler.

::: check chk:pldy-computing
1. Örneği tamamlayın: ilk değiştirmeden sonra $x_1$'i, $x_2$'yi ve amaç fonksiyonunu $s_1$ ve $s_3$ cinsinden yazın.
2. Döngünün ilk programının neden sonlu bir maksimumu olmalıdır? Yoksa program ne döndürebilirdi?
3. Düzlemdeki örnekte, sonda 10 değerini hangi iki dual çarpan ispatlar?
:::
