---
title: Matroidlerle hesaplama
source: content/C7-combinatorial-optimization/08-matroids/09-mati-computing.md
source_hash: "0790c848"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

30 elemanlı bir matroidin bir milyardan çok bağımsız kümesi olabilir. Demek ki hiçbir program bir matroidi liste olarak almaz. Bir algoritmaya onun yerine ne gerekir? Bu bölümde yalnızca bir sorunun cevapları gerekti.

## Bir soru yeter

```go file=examples/C7/matroid/matroid.go region=interface
// Matroid is a matroid on the elements 0, ..., Size()-1.
type Matroid interface {
    Size() int
    Independent(S []int) bool
}
```

Bu iki metodu olan bir tür, programımız için bir matroiddir. Cevaplar bir çizgeden, renklerden, bir matristen ya da başka bir algoritmadan gelebilir. `Intersect` fonksiyonu hiçbir zaman içeri bakmaz. Bisiklet yolları, iki parçalı bir çizge ve matroidlerin birleşimi için aynı koddur. Cevapların bir matroide ait olduğundan emin olmalıyız. Ait değillerse sonuç yanlış olabilir ve program bunu fark etmez.

Süre soru sayısıyla ölçülür. @thm:mati-algorithm gereğince bu sayı $O(r^2 \lvert E \rvert)$'dir ve işin geri kalanı buna göre küçüktür. Rastgele çizgeler için ne olduğunu sayıyoruz. Her çizgenin $n$ köşesi vardır ve her ayrıt $n - 1$ renkten rastgele birini alır. Tablodaki sayılar 20 çizge üzerinden ortalamalardır, ama en uzun yol maksimumdur. Boş kümeyle başlıyoruz.

| $n$ | $\lvert E \rvert$ | $I$'nın büyüklüğü | En uzun yol | Sorular |
| ---: | ---: | ---: | ---: | ---: |
| 10 | 20 | 8.25 | 5 | 307 |
| 20 | 40 | 17.20 | 9 | 1651 |
| 40 | 80 | 34.95 | 7 | 9755 |
| 20 | 80 | 18.65 | 5 | 2781 |
| 20 | 160 | 19.00 | 3 | 4531 |

Son satır için teorem $20 \cdot 21 \cdot 160 = 67\,200$ soruya izin verir. Program yaklaşık 4500 soru sordu, çünkü aramaların çoğu birkaç adımdan sonra biter: birçok başlangıç aynı zamanda bitiştir. Ayrıt sayısı arttıkça yollar kısalır. Zor aramalar, geriye az sayıda serbest elemanın kaldığı son aramalardır.

Daha hızlı algoritmalar bunu kullanır. Cunningham bütün en kısa yolların toplam uzunluğuna bir sınır verdi ve aynı uzunluktaki yolları birlikte işledi [@cunningham1986]. Daha sonraki çalışmalar $O(\lvert E \rvert \, r \log r)$ sorunun yettiğini gösterdi [@chakrabarty2019]. $r$, $\lvert E \rvert$'ye yakınsa bu hâlâ $\lvert E \rvert^2$'den çoktur ve 2021'de bir algoritma bu sınırın da altına indi [@blikstad2021].

## Kesişimle birleşim

Matroid birleşimi için program, @thm:mati-union teoreminin ispatını izler. `Copies` türünde $e$'nin $i$ numaralı kopyası $in + e$ elemanıdır; burada $n$ eleman sayısıdır. Her matroide kendi kısmını sorar. $e$'nin bütün kopyaları aynı rengi alır, dolayısıyla bunların en çok biri alınabilir.

```go file=examples/C7/matroid/union.go region=union
n := m[0].Size()
class := make([]int, len(m)*n) // all copies of an element have the same class
for e := range class {
    class[e] = e % n
}
common, S, _ := Intersect(Copies{m}, Colors(class))
I = make([][]int, len(m))
for _, e := range common {
    I[e/n] = append(I[e/n], e%n)
}
for e := range n { // T has the elements with all copies in S
    all := true
    for i := range m {
        all = all && slices.Contains(S, i*n+e)
    }
    if all {
        T = append(T, e)
    }
}
```

$K_4$ ve iki kopya için sonuç iki kapsayan ağaçtır. Petersen çizgesi için program, @ex:mati-petersen içindeki gibi $9 + 6$ ayrıtlı iki orman bulur. $k = 2$ ile iki kapsayan ağacın olanaksız olduğunu da gösterir. O zaman $T$ kümesi boştur ve sınıfları tek köşeli on kümedir.

## Üç matroid fazladır

::: proposition prop:mati-three (Üç matroid) {lean="none: NP-completeness of concrete problems is not in Mathlib"}
Şu problem NP-tamdır. Aynı $E$ kümesi üzerinde bir çizgenin matroidi ve iki bölüntü matroidi ile bir $k$ sayısı verilmiştir. Üç matroidin hepsinde bağımsız olan $k$ elemanlı bir küme var mıdır?
:::

::: proof
Problem NP'dedir, çünkü verilen bir kümeyi hızla kontrol edebiliriz. Yönsüz bir $G$ çizgesinde bir Hamilton yolu probleminden indirgiyoruz; bu problem NP-tamdır (@exr:ckl-ham-path). $G$'nin $n$ köşesi olsun. $E$, $G$'nin her $uv$ ayrıtı için iki yay içersin: $u$'dan $v$'ye ve $v$'den $u$'ya. Birinci matroidde bir yaylar kümesi, yönleri unuttuğumuzda döngüsü yoksa bağımsızdır. Bir ayrıtın iki yayı orada paralel elemanlardır. İkinci matroidde her köşeden en çok bir yay çıkabilir. Üçüncü matroidde her köşeye en çok bir yay girebilir. $k = n - 1$ olsun.

$G$'nin bir Hamilton yolu, iki yönünden biriyle, üç matroidin hepsinde bağımsız olan $n - 1$ yay verir. Tersine, $F$, $n - 1$ yaylı bir ortak bağımsız küme olsun. Birinci matroid gereğince $F$ bir kapsayan ağaçtır. Öbür ikisi gereğince her köşe için $F$'de ondan çıkan en çok bir yay ve ona giren en çok bir yay vardır. Demek ki her köşenin ağaçta en çok iki komşusu vardır. Her derecenin en çok 2 olduğu bir ağaç bir yoldur. Demek ki $F$, $G$'nin bir Hamilton yoludur.
:::

Yeni problem hâlâ @def:gopt-problem sınıfındadır ve üç matroidin herhangi ikisinin sınırını kullanabiliriz. Bütün köşelerden geçen bir tur, bir yayı olmadan, ispattaki üç matroidin bir ortak bağımsız kümesidir. Bunların herhangi ikisini alın. Hiçbir maliyet negatif değilse $n - 1$ yaylı en ucuz bir ortak bağımsız kümenin maliyeti, gezgin satıcı problemi için bir alt sınırdır. Ama üçünün hepsi için polinom zamanda kesin bir cevap P = NP verirdi.

Sınır sayılarda da görünür. Hiçbir ağırlık negatif olmasın. Her zaman olanaklı en ağır bir elemanı eklersek iki matroid için optimumun en az yarısını (@exr:mati-greedy-half), aynı biçimde üç matroid için en az üçte birini elde ederiz.

## Matroid paritesi

Sınırda bir problem daha vardır. İlmeksiz bir çizgede bir eşleme bir ayrıtlar kümesidir ve her ayrıt iki ucunu getirir. Bir kesişim probleminde her eleman iki kez iyi olmalıdır. [Matroid paritesi problemi]{.idx} ikisini de içerir. Bir matroid ve elemanlarının ikililere bir bölüntüsü verilmiştir. İkililerin birleşimi bağımsız olacak biçimde olabildiğince çok ikili bulun.

$E$ üzerindeki iki $M_1$ ve $M_2$ matroidi için her elemanın $e'$ ve $e''$ iki kopyasını alın. Bir kümeye, $e'$ elemanları $M_1$'de ve $e''$ elemanları $M_2$'de bağımsızsa bağımsız deyin. $\{e', e''\}$ ikilileriyle bu, matroid kesişimidir. Bir çizgede bir eşleme için, her $e = uv$ ayrıtına karşılık $\{(e, u), (e, v)\}$ ikililerini ve her köşenin bir kez geçebildiği bir bölüntü matroidini alın.

Lovász bu problemi 1980'de inceledi [@lovasz1980]. Genel olarak hiçbir algoritma onu bağımsızlık hakkında polinom sayıda soruyla çözmez. Ama matroid vektörlerle verilmişse Lovász maksimum için bir formül ve polinom zamanlı bir algoritma buldu. Ağırlıklı biçim için, yine vektörler için, Iwata ve Kobayashi çok daha sonra polinom zamanlı bir algoritma verdi [@iwatakobayashi2021]. Bu tek soru başka birçok iş için fazla zayıftır. Jensen ve Korte, matroidlerin birçok özelliği için hiçbir algoritmanın onlara polinom sayıda soruyla karar vermediğini gösterdi [@jensenkorte1982].

::: check chk:mati-computing
1. $U_{k,n}$ düzgün matroidi için `Independent` metodunu sözcüklerle yazın. Bir soru kaç adım gerektirir?
2. Tabloda $I$'nın büyüklüğü neden hiçbir zaman $n - 1$'den büyük olamaz?
3. @prop:mati-three önermesinin üç matroidi için @alg:mati-intersection algoritmasını, ikisini alıp üçüncüsünü sonda kontrol ederek neden kullanamayız?
4. Bir üçgendeki en büyük eşlemeyi hangi matroid ve hangi ikililer betimler? Cevap nedir?
:::
