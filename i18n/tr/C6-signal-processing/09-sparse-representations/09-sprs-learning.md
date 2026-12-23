---
title: "Verilerden bir sözlük öğrenmek"
source: content/C6-signal-processing/09-sparse-representations/09-sprs-learning.md
source_hash: "eece2ca9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir türden birçok sinyalimiz, örneğin resimlerin küçük parçaları varsa, onlara uyan bir sözlük isteyebiliriz.

$y_1, \dots, y_n \in \mathbb{R}^m$ veriler, $Y$ de sütunları bunlar olan $m \times n$ matris olsun. Sütunları birim olan, $m \times N$ boyutlu bir $D$ matrisi ve sütunları $k$-seyrek olan, $N \times n$ boyutlu bir $X$ matrisi arıyoruz; $DX$, $Y$'ye yakın olmalıdır. Buna **sözlük öğrenme** (dictionary learning) denir:
$$ \text{minimize edin: } \lVert Y - DX \rVert_F \quad \text{kısıtlar:} \quad \lVert d_j \rVert = 1 , \ \lVert x_i \rVert_0 \le k . $$ {#eq:sprs-learning}
Burada $\lVert \cdot \rVert_F$ Frobenius normudur, yani bütün elemanların karelerinin toplamının kareköküdür. $X$'in $x_i$ sütununa $y_i$'nin *kodu* denir. $D$'nin sütunlarının burada $\mathbb{R}^m$'yi germesi gerekmez. Bu yüzden takip, artık bütün sütunlara ortogonal olduğunda da durur.

$D$ sabit tutulduğunda her kod bir $y_i$ vektörünün seyrek bir yaklaşımıdır. $X$ sabit tutulduğunda en iyi $D$ bir en küçük kareler problemini çözer. Öğrenme yöntemi ikisi arasında gidip gelir.

1. *Seyrek kodlama.* Her $y_i$ üzerinde $k$ adımla dik eşleme takibini çalıştırın. Yeni kodu yalnızca hatası eski kodunkinden küçükse alın.
2. *Sözlüğün güncellenmesi.* $D$'nin yerine, $X$ kodları için $\lVert Y - DX \rVert_F$'yi minimize eden bir matris koyun. $XX^{\mathsf T}$ tersinirse bu matris şudur:
$$ D = Y X^{\mathsf T} (X X^{\mathsf T})^{-1} . $$ {#eq:sprs-update}
3. *Ölçekleme.* Her $d_j \ne 0$ sütununu normuna bölün ve $X$'in $j$ numaralı satırını aynı sayıyla çarpın. $d_j = 0$ ise yerine eski sütunu koyun ve $X$'in $j$ numaralı satırını $0$ yapın.

2\. adımın formülü normal denklemlerden gelir. $Y - DX$'in $i$ numaralı satırı $D$'nin yalnızca $i$ numaralı satırını içerir, dolayısıyla problem $X^{\mathsf T}$ matrisli $m$ en küçük kareler problemine ayrılır. $XX^{\mathsf T}$ tersinir değilse $D$'nin bazı sütunları belirlenmemiştir, örneğin hiçbir kodun kullanmadığı bir sütun. Program bu sütunların eski değerlerini korur ve ötekiler için çözer.

::: proposition prop:sprs-dictionary-learning (Hata hiçbir zaman büyümez) {lean="none: the method of dictionary learning is an algorithm with sparse coding and a least squares update in each round, which the Lean files do not model"}
Yöntemin $t$ numaralı turundan sonra $E_t = \lVert Y - DX \rVert_F$ olsun. O zaman $E_1 \ge E_2 \ge \dots \ge 0$'dır, dolayısıyla $E_t$ dizisi yakınsar.
:::

::: proof
Hatanın karesi $\sum_i \lVert y_i - D x_i \rVert^2$'dir. 1\. adımda her terim aynı kalır ya da küçülür, çünkü yenisi daha iyi olmadıkça eski kod korunur. 2\. adımda eski $D$ adaylardan biridir, dolayısıyla minimum önceki hatadan büyük değildir. 3\. adımda, $x^{(j)}$, $X$'in $j$ numaralı satırı olmak üzere, $DX = \sum_j d_j x^{(j)}$ çarpımı değişmez. Kodlar bütün adımlarda $k$-seyrek kalır. Negatif olmayan sayıların azalan bir dizisi yakınsar.
:::

Önerme limit hakkında hiçbir şey garanti etmez. Hata minimumun üstünde bir değerde durabilir ve sonuç başlangıca bağlıdır. Ayrıca $D$ hiçbir zaman biricik değildir: sütunların bir permütasyonu ya da bir işaret değişikliği, $X$'in satırlarındaki aynı değişiklikle birlikte, aynı çarpımı verir (@exr:sprs-symmetry).

::: algorithm alg:sprs-dictionary-learning (Sözlük öğrenme)
Kodlar `x[i]` elemanlarıdır ve `errs` her turdan sonraki hataları toplar. `leastSquares` fonksiyonu 2. adım için normal denklemleri çözer.

```go file=examples/C6/sparse/learning.go region=learn
x = make([][]complex128, len(y))
for i := range x {
    x[i] = make([]complex128, len(d))
}
for range rounds {
    for i := range y { // sparse coding: a new code must be better than the old
        if z := Pursuit(d, y[i], k, 1e-9); Misfit(d, [][]complex128{z}, y[i:i+1]) < Misfit(d, x[i:i+1], y[i:i+1]) {
            x[i] = z
        }
    }
    for j, col := range leastSquares(x, y, d) { // the columns for fixed codes
        n := complex(Norm(col), 0) // unit columns, with the same product DX
        for i := range x {
            x[i][j] *= n
        }
        if real(n) > 1e-9 {
            for l := range col {
                d[j][l] = col[l] / n
            }
        }
    }
    errs = append(errs, Misfit(d, x, y))
}
return x, errs
```
:::

::: example ex:sprs-bars (Çubukları öğrenmek)
Veriler $4 \times 4$ noktalık $200$ resimdir, dolayısıyla $m = 16$'dır. Her resim $8$ çubuğun $2$'sinin, rastgele işaretler ve $1$ ile $2$ arasındaki ağırlıklarla toplamıdır; çubuklar $4$ satır ve $4$ sütundur. Yönteme resimler, $N = 8$ ve $k = 2$ verilir, ama çubuklar verilmez.

Yöntem, normu $1$ olacak biçimde ölçeklenmiş ilk $8$ resimle başlar. Birinci turdan sonra hata, $Y$'nin normunun $0.512$ katıdır. $4$ turdan sonra $0.044$, $9$ turdan sonra $0.001$'in altındadır. Öğrenilen $8$ sütun, sıra ve işaret farkıyla, $8$ çubuktur.

Başka bir başlangıçtan, $17$'den $24$'e kadar olan resimlerden, hata $0.271$'de durur. Altı sütun çubuklara yakındır, öteki ikisi çubukların karışımlarıdır (@fig:sprs-learning).
:::

::: figure fig:sprs-learning {fig=c6-sprs-learning width=0.95}
Solda: $4 \times 4$ noktalık resimler olarak öğrenilen $8$ sütun, birinci başlangıçtan (üstte) ve ikincisinden (altta). Sağda: her turdan sonra $\lVert Y - DX \rVert_F$ hatasının $\lVert Y \rVert_F$'ye bölümü; birinci başlangıç için düz, ikincisi için kesikli.
:::

Uygulamada birkaç başlangıcın en iyi sonucu tutulur. @eq:sprs-update güncellemesini kullanan yönteme optimal yönler yöntemi denir [@engan1999]. K-SVD yöntemi her seferinde bir sütunu, katsayılarının satırıyla birlikte, bir tekil değer ayrışımıyla günceller [@aharonelad2006]. Bu güncelleme de hatayı artırmaz.

Burada hata $0$'a ulaşabilir, çünkü çubukların eşevreliliği $\frac14$'tür. $2 < \frac12(1 + 4)$ olduğundan, $D$ çubukları içerdiğinde kodlama adımı kesin kodları bulur. Bu, çubukların gerdiği uzayda uygulanan @thm:sprs-pursuit teoremidir.

::: check chk:sprs-learning
1. @eq:sprs-learning probleminde neden birim sütunlar isteriz?
2. $N = n$ ve $k = 1$ ise en iyi $D$ ve $X$ nedir?
3. Her zaman yeni kodu alsaydık yöntemin hangi adımı hatayı artırabilirdi?
:::
