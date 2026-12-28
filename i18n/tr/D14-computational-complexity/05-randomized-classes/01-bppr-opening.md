---
title: Bir çarpımı kontrol etmek
source: content/D14-computational-complexity/05-randomized-classes/01-bppr-opening.md
source_hash: "414d3eca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir program, $n$ satırlı ve $n$ sütunlu iki matrisi, $A$ ile $B$'yi, çarptı. Çarpımın $C$ olduğunu söylüyor. Bunu nasıl kontrol edebilirsiniz? Yeniden çarpabilirsiniz. Alışılmış yöntem $n^3$ sayı çarpması gerektirir; bu, $n = 1000$ için $10^9$'dur.

1979'da R. Freivalds para atan bir test verdi [@freivalds1979]. Elemanları $0$ ve $1$ olan bir $r$ vektörü elde etmek için $n$ para atın. $Br$'yi, sonra $A(Br)$'yi, sonra da $Cr$'yi hesaplayın. $A(Br) = Cr$ ise “evet”, değilse “hayır” deyin. Test $AB$'yi hiçbir zaman hesaplamaz.

::: proposition prop:bppr-freivalds (Freivalds testi) {lean="none: Mathlib has no model of the cost; the bound for the error is not in Mathlib"}
$A$, $B$, $C$ tam sayılardan oluşan $n \times n$ matrisler olsun ve $r \in \{0, 1\}^n$ düzgün dağılımla seçilsin.

1. $AB = C$ ise her $r$ için $A(Br) = Cr$ olur.
2. $AB \neq C$ ise $\Pr[A(Br) \neq Cr] \geq \frac12$ olur.
3. Test en çok $3n^2$ sayı çarpması yapar.
:::

::: proof
Madde 1, $A(Br) = (AB)r$ olduğundan geçerlidir. Madde 3 için: bir matris ile bir vektörün üç çarpımından her biri $n^2$ çarpma alır.

Madde 2 için $D = AB - C$ ve $D_{ij} \neq 0$ olsun. $A(Br) - Cr = Dr$ vektörünün $i$ numaralı elemanı şudur:
$$ (Dr)_i = D_{ij} r_j + \sum_{l \neq j} D_{il} r_l . $$
$r_j$ parasını en son atın. Öbür paralar düştüğünde sağdaki toplam sabittir. $r_j$'nin iki değeri, $(Dr)_i$'nin iki farklı değerini verir, bu yüzden bunlardan en çok biri $0$'dır. Demek ki en az $\frac12$ olasılıkla $(Dr)_i \neq 0$ olur.
:::

$n = 1000$ için bu, $10^9$ yerine üç milyon çarpmadır. Madde 2 her yanlış $C$ için geçerlidir, bir rakibin seçtiği için de; çünkü paralar $C$ sabitlendikten sonra düşer.

::: example ex:bppr-freivalds (Bir yanlış eleman)
Şu matrisleri alalım:
$$ A = \begin{pmatrix} 1 & 2 & 0 \\ 0 & 1 & 3 \\ 2 & 0 & 1 \end{pmatrix}, \quad B = \begin{pmatrix} 1 & 0 & 2 \\ 3 & 1 & 0 \\ 0 & 4 & 1 \end{pmatrix}, \quad AB = \begin{pmatrix} 7 & 2 & 2 \\ 3 & 13 & 3 \\ 2 & 4 & 5 \end{pmatrix} . $$
$C$, son satırdaki $4$'ün yerine $5$ konmuş $AB$ matrisi olsun. O zaman $D = AB - C$'nin $0$ olmayan tek bir elemanı vardır: $3$. satırın $2$. sütunundaki $-1$. Buna göre $Dr = (0, 0, -r_2)$ olur. Test hatayı tam olarak $r_2 = 1$ olan dört vektör için bulur (@fig:bppr-freivalds). Önermedeki $\frac12$ sınırı iyileştirilemez.
:::

::: figure fig:bppr-freivalds {fig=d14-bppr-freivalds width=0.95}
Bir küpün köşeleri olarak sekiz $r \in \{0, 1\}^3$ vektörü. Solda, @ex:bppr-freivalds içindeki $C$ matrisi: dolu dört köşe hatayı bulur, boş dört köşe bulmaz. Sağda, hataları $3$. satırın $1$. ve $2$. sütunlarındaki $1$'ler olan bir matris: burada hatayı altı köşe bulur.
:::

İkinci resim, daha çok hatanın her zaman çok yardımcı olmadığını gösterir. Hatalar $D_{31} = 1$ ve $D_{32} = 1$ ise $r$ vektörü bunları $r_1 + r_2 \neq 0$ olduğunda bulur. Bu, sekiz vektörün altısı için doğrudur.

Test, program olarak aşağıdadır. `Agree` fonksiyonu bir vektör için testtir, `Freivalds` de onu tekrarlar.

```go file=examples/D14/random/random.go region=freivalds
// Agree says if A(Br) = Cr. If AB = C, then it is true for each vector r.
func Agree(a, b, c Matrix, r []int64) bool {
    left, right := a.Apply(b.Apply(r)), c.Apply(r)
    for i := range left {
        if left[i] != right[i] {
            return false
        }
    }
    return true
}

// Freivalds makes k tests with random vectors of zeros and ones.
func Freivalds(a, b, c Matrix, k int, rng *rand.Rand) bool {
    r := make([]int64, len(a))
    for range k {
        for j := range r {
            r[j] = rng.Int64N(2)
        }
        if !Agree(a, b, c, r) {
            return false
        }
    }
    return true
}
```

$C$ yanlışsa $k$ bağımsız vektörün hepsi birden hatayı en çok $2^{-k}$ olasılıkla kaçırır. $k = 30$ için bu, $10^{-9}$'dan küçüktür. $n = 1000$ için bu $30$ test $90$ milyon çarpma yapar; bu yine $10^9$'dan çok daha azdır.

Bu testin “hayır” cevabı her zaman doğrudur, “evet” ise yanlış olabilir. Başka testler her iki yönde de yanılır. Sonraki kısım modeli ve sınıfları sabitler.

::: check chk:bppr-opening
1. $D = AB - C$'nin her yerdeki elemanı $1$ olsun ve $n = 3$ olsun. Sekiz vektörden kaçı bir hata bulmaz?
2. $r$ sabit bir vektörse ve $C$ daha sonra seçilirse Madde 2'nin ispatı neden geçersiz olur?
3. $r$'nin elemanları bağımsız olsun ve $\{0, 1, \dots, 9\}$ içinde düzgün dağılımla seçilsin. Madde 2'de hangi sınırı elde edersiniz?
:::
