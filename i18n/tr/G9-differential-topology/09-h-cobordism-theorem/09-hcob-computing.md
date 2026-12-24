---
title: Hesaplama
source: content/G9-differential-topology/09-h-cobordism-theorem/09-hcob-computing.md
source_hash: "37c68f57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:hcob-basis için verilen ispat, kaydırmalarla her tabana ulaşıldığını söyler. Bir program bu kaydırmaları bulabilir. Programın girdisi, yalnızca iki indeksten kulpları olan bir kobordizmin $D_{\lambda+1}$ matrisidir. Çıktısı, birim matrisle biten bir kaydırma listesidir. İkinci bir fonksiyon listeyi kontrol eder, bu yüzden birincisine güvenmeniz gerekmez.

## Matristen listeye

$W$'nin $\lambda$ indeksli $c$ tane kulbu $g_1, \dots, g_c$ ve $\lambda + 1$ indeksli $c$ tane kulbu $h_1, \dots, h_c$ olsun, başka kulbu olmasın. $W$ bir h-kobordizm ise $\det D_{\lambda+1} = \pm 1$ olur. $i$'inci sütun $h_i$ kulbuna aittir. $h_i$ kulbu $|m|$ kez $h_j$ üzerinden $m$'nin işaretiyle kaydırılırsa, $i$ sütununun yerine $i$ sütunu artı $m$ çarpı $j$ sütunu gelir.

::: algorithm alg:hcob-reduce (Birim matrise götüren kaydırmalar)
Girdi: $\det D \neq 0$ olan, tam sayı elemanlı bir $c \times c$ matris $D$. Her $k = 1, \dots, c$ satırı için Adım 1-4'ü uygulayın.

1. $d_{kk}, \dots, d_{kc}$ elemanları arasından mutlak değeri en küçük olan, sıfırdan farklı bir $d_{ks}$ elemanı alın.
2. $d_{ks}$ bu elemanların hepsini bölmüyorsa, $j \geq k$ ve $j \neq s$ olan her $j$ sütunundan $s$ sütununu $q$ kez çıkarın. Burada $q$, $d_{kj}/d_{ks}$ oranının $0$'a doğru yuvarlanmış hâlidir. Adım 1'e dönün.
3. $g = |d_{ks}|$ olsun. $k < c$ ise, $k, \dots, c$ sütunları arasında bir ya da iki kaydırma kullanarak $d_{kk}$ elemanını $g$ değerine getirin.
4. Diğer bütün sütunlardan $k$ sütununun katlarını, $k$ satırının diğer elemanları $0$ ile $g - 1$ arasında olacak şekilde çıkarın.

Sonunda $d_{cc} < 0$ ise son kulbun yönlendirmesini değiştirin.

Çıktı: yeni matris, kaydırmaların listesi ve yönlendirmenin değiştirilip değiştirilmediği.
:::

*Neden doğrudur.* Her kaydırma $D$'yi $D(I + mE_{ji})$ yapar ve determinantı korur. Adım 2'de her kalan mutlak değerce $|d_{ks}|$'den küçüktür ve kalanlardan biri $0$ değildir. Bu yüzden Adım 1'deki en küçük değer düşer ve döngü sona erer. Adım 2'den sonra $g$ sayısı $d_{kk}, \dots, d_{kc}$ elemanlarının en büyük ortak bölenidir. Adım 3'te bu elemanların hepsi $d_{ks}$'nin katıdır. $s \neq k$ ise $h_k$ kulbunun $h_s$ üzerinden bir kaydırılması $g$ değerini verir. $s = k$ ve $d_{kk} = -g$ ise, $h_{k+1}$ kulbunun $h_k$ üzerinden bir kaydırılması önce $g$ değerini $k + 1$ sütununa getirir. $g$ sayısı $d_{kk}, \dots, d_{kc}$ elemanlarını böldüğü için, Adım 4 $k$ satırının köşegenden sonraki elemanlarını $0$ yapar. Daha sonraki kaydırmalar yalnızca $k$ sütunundan sonraki sütunların katlarını kullanır, bu yüzden $k$ satırını değiştirmez.

Sonunda matris üçgenseldir. Determinantı $c$ tane $g$ değerinin çarpımıdır ve işaret farkıyla girdinin determinantıdır. Bu $\pm 1$ ise her $g$ değeri $1$'dir ve Adım 4 köşegenin yanında yalnızca sıfırlar bırakır. Sonuç birim matristir.

```go file=examples/G9/hcobordism/reduce.go region=slides
// Slide says that the handle H slides over the handle Over, M times with the
// sign of M. Column H becomes column H plus M times column Over.
type Slide struct {
    H, Over int
    M       *big.Int
}

func (d Matrix) do(s Slide) {
    t := new(big.Int)
    for i := range d {
        d[i][s.H].Add(d[i][s.H], t.Mul(s.M, d[i][s.Over]))
    }
}

// flip changes the orientation of the core of the last handle.
func (d Matrix) flip() {
    for i := range d {
        d[i][len(d)-1].Neg(d[i][len(d)-1])
    }
}

// Reduction is the result of Reduce.
type Reduction struct {
    D       Matrix
    Slides  []Slide
    Flip    bool // one change of orientation at the end
    Largest *big.Int
}
```

Programda listenin bir satırı, bir yöndeki kaydırmaların $m$ sayısını taşır. Sayılar, herhangi bir büyüklükte tam sayılardır. Dosyada `Reduce` fonksiyonundan sonra gelen üç fonksiyon en küçük elemanı bulur, bölünmeyi test eder ve $-q$'yu hesaplar.

```go file=examples/G9/hcobordism/reduce.go region=reduce
// Reduce brings d to the unit matrix if the determinant is 1 or -1. For
// another determinant that is not 0 it ends with a triangular matrix whose
// diagonal is positive. It returns false if the determinant is 0.
func Reduce(d Matrix) (Reduction, bool) {
    r := Reduction{D: d.Copy(), Largest: d.Largest()}
    d = r.D
    slide := func(h, over int, m *big.Int) {
        if m.Sign() == 0 {
            return
        }
        r.Slides = append(r.Slides, Slide{h, over, m})
        d.do(r.Slides[len(r.Slides)-1])
        if l := d.Largest(); l.Cmp(r.Largest) > 0 {
            r.Largest = l
        }
    }
    last := len(d) - 1
    for k, row := range d {
        s := pivot(row, k)
        for s >= 0 && !divides(row, k, s) {
            for j := k; j <= last; j++ {
                if j != s {
                    slide(j, s, minusQuo(row[j], row[s]))
                }
            }
            s = pivot(row, k)
        }
        if s < 0 {
            return r, false
        }
        g := new(big.Int).Abs(row[s])
        if s == k && row[k].Sign() < 0 && k < last {
            s = k + 1
            slide(s, k, minusQuo(new(big.Int).Sub(row[s], g), row[k]))
        }
        if s != k {
            slide(k, s, minusQuo(new(big.Int).Sub(row[k], g), row[s]))
        }
        for j := 0; j <= last; j++ {
            if j != k {
                q := new(big.Int).Div(row[j], row[k])
                slide(j, k, q.Neg(q))
            }
        }
    }
    if d[last][last].Sign() < 0 {
        r.Flip = true
        d.flip()
    }
    return r, true
}
```

## Bağımsız bir kontrol

::: algorithm alg:hcob-check (Bir kaydırma listesinin kontrolü)
Girdi: $D$ matrisi, son matris $D'$ ve liste.

1. $D'$ ile başlayın. Yönlendirme değiştirildiyse onu geri değiştirin. Sonra listeyi sondan başlayarak, $-m$'yi $m$'nin yerine koyarak izleyin. Sonucu $D$ ile karşılaştırın.
2. Birim matrisle başlayın ve listenin bütün adımlarını sırayla yapın. Yönlendirme değiştirildiyse son sütunun işaretini de değiştirin. Bu, bir $P$ matrisi verir. $DP$'yi $D'$ ile karşılaştırın.

Çıktı: her iki karşılaştırma da başarılı olursa evet.
:::

*Neden doğrudur.* $-m$ ile yapılan kaydırma, $m$ ile yapılan kaydırmanın tersidir. Bu yüzden Adım 1, ancak ve ancak liste $D$'den $D'$'ne götürüyorsa $D$'yi bulur. Adımlar ve işaret değişikliği sağdan çarpar, bu yüzden matrislerinin çarpımı $P$'dir ve $DP = D'$ olur. Bu, @thm:hcob-basis içindeki taban değişimidir.

```go file=examples/G9/hcobordism/reduce.go region=check
// Undo starts from the reduced matrix and makes all steps backwards.
func Undo(r Reduction) Matrix {
    d := r.D.Copy()
    if r.Flip {
        d.flip()
    }
    for i := len(r.Slides) - 1; i >= 0; i-- {
        s := r.Slides[i]
        d.do(Slide{s.H, s.Over, new(big.Int).Neg(s.M)})
    }
    return d
}

// Basis returns the matrix P of the new basis. Its columns are the classes
// of the handles after the slides, written in the old basis.
func Basis(r Reduction) Matrix {
    p := Identity(len(r.D))
    for _, s := range r.Slides {
        p.do(s)
    }
    if r.Flip {
        p.flip()
    }
    return p
}

// Check says whether the steps lead from d to the reduced matrix.
func Check(d Matrix, r Reduction) bool {
    return Undo(r).Equal(d) && d.Times(Basis(r)).Equal(r.D)
}
```

İkinci karşılaştırma birincisinden çıkar. İkisini de yaparız, çünkü $P$ kendi başına da yararlıdır: sütunları, yeni kulpların eski kulpların hangi bileşimleri olduğunu söyler.

::: example ex:hcob-list (Boyut 3 için bir liste)
Soldaki matris için program yedi satırdan sonra birim matrisi döndürür:
$$ \begin{pmatrix} 7 & 5 & 3 \\ 4 & 3 & 2 \\ 5 & 3 & 2 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 2 \\ 1 & 1 & 2 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 2 \\ 1 & -1 & -1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & -1 & 1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} . $$ {#eq:hcob-list}
Önce $h_1$ kulbu $h_3$ üzerinden iki kez, $h_2$ kulbu $h_3$ üzerinden bir kez, her seferinde $-1$ işaretiyle kayar. Sonra $h_2$ kulbu $h_1$ üzerinden iki kez, $h_3$ kulbu $h_1$ üzerinden üç kez ve $h_3$ kulbu $h_2$ üzerinden iki kez kayar, hepsi $-1$ işaretiyle. Sonunda $h_1$ kulbu $h_3$ üzerinden $-1$ işaretiyle bir kez, $h_2$ kulbu $h_3$ üzerinden $+1$ işaretiyle bir kez kayar. Demek ki boyutu en az $6$ olan, matrisi bu olan ve temel grupları aşikâr olan bir kobordizm bir silindirdir.
:::

$(2)$ matrisi için liste boştur ve sonuç, @ex:hcob-matrix-two gereğince olması gerektiği gibi, $(2)$'dir. Determinant $2$ olduğunda program, köşegeninde bir tane $2$ elemanı bulunan üçgensel bir matrisle biter.

## Liste ne kadar uzundur?

Determinantı $1$ olan 500 rastgele matris ürettik. Boyutu $c$ olan bir matris, $6c$ tane rastgele $I \pm E_{ji}$ matrisinin çarpımıdır. Program hepsini birim matrise indirgedi ve her liste kontrolden geçti.

| boyut | matris sayısı | satır, ortalama | satır, en çok | baştaki basamak | yoldaki basamak |
| --- | --- | --- | --- | --- | --- |
| 2 | 72 | 3.5 | 9 | 3 | 3 |
| 3 | 72 | 9.2 | 14 | 2 | 2 |
| 4 | 72 | 16.2 | 22 | 2 | 4 |
| 5 | 71 | 24.2 | 36 | 2 | 5 |
| 6 | 71 | 35.6 | 56 | 2 | 5 |
| 7 | 71 | 51.2 | 71 | 2 | 9 |
| 8 | 71 | 67.1 | 88 | 2 | 10 |

Son iki sütun, en büyük elemanın basamak sayısını baştaki matrislerde ve yol üzerindeki bütün matrislerde verir. Satır sayısı yaklaşık $c^2$'dir. Ama elemanlar büyür: boyutu $8$ olan matrisler en çok iki basamakla başlar ve on basamağa ulaşır. $m$'nin büyük olduğu bir satır $|m|$ kaydırmanın yerine geçer. Bu yüzden listeyi yazmak kısa, kulplarla uygulamak uzun sürer.

Program, ispatın cebiri için çalışır. Kaydırmaların yaylarını ya da Whitney disklerini bulmaz. Bunlar için teorem yalnızca varlığı verir.

::: check chk:hcob-computing
1. $\begin{pmatrix} 5 & 2 \\ 7 & 3 \end{pmatrix}$ matrisini @alg:hcob-reduce ile elle birim matrise getirin. Listede kaç satır, kaç kaydırma vardır?
2. Determinantı $2$ olan bir matris, yönlendirme değiştirilse bile neden birim matrise ulaşmaz?
3. Bir liste kontrolden geçti. Liste, kulpların $W$'yi bir silindire dönüştüren hareketini kendi başına verir mi?
:::
