---
title: Aramanın sınırı
source: content/D14-computational-complexity/08-quantum/07-bqpc-search.md
source_hash: "3744147d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Nondeterministik bir makine $2^n$ kelime arasında bir sertifika bulur. Bir kuantum devresi $2^n$ kelimenin hepsini bir durumda tutar. O da sertifikayı bulur mu? $N$ yer üzerindeki bir $f$ fonksiyonu tek bir yerde $1$ olsun. $f$'ye soru sorabiliriz ve bu *işaretlenmiş* yeri isteriz.

## Dört yer, bir soru

Cevabın işarette olması kullanışlıdır. $f : \{0, 1\}^n \to \{0, 1\}$'e bir *işaret sorusu*, $\lvert x \rangle \mapsto (-1)^{f(x)} \lvert x \rangle$ kapısıdır. Onu, hedef kübiti $H \lvert 1 \rangle$ durumunda olan bir @def:bqpc-query sorusundan elde ederiz:
$$ \lvert x \rangle \tfrac{1}{\sqrt2} \bigl( \lvert 0 \rangle - \lvert 1 \rangle \bigr) \mapsto \lvert x \rangle \tfrac{1}{\sqrt2} \bigl( \lvert f(x) \rangle - \lvert 1 \oplus f(x) \rangle \bigr) = (-1)^{f(x)} \lvert x \rangle \tfrac{1}{\sqrt2} \bigl( \lvert 0 \rangle - \lvert 1 \rangle \bigr) . $$ {#eq:bqpc-sign}
Öbür yönde, bir $b$ kübitinin kontrol ettiği bir işaret sorusu, yani $\lvert x \rangle \lvert b \rangle \mapsto (-1)^{b f(x)} \lvert x \rangle \lvert b \rangle$ alın. Ondan önce ve sonra $b$ üzerinde bir Hadamard kapısıyla bu, @def:bqpc-query sorusudur, çünkü $HZH = X$'tir (@exr:bqpc-hadamard).

::: example ex:bqpc-four (Dört yer arasında işaretlenmiş yer)
İşaretlenmiş kelime $11$ olmak üzere $N = 4$ olsun. İki Hadamard kapısı $\frac12, \frac12, \frac12, \frac12$ genliklerini verir. Bir işaret sorusu bunları $\frac12, \frac12, \frac12, -\frac12$'ye değiştirir. Ortalamaları $\frac14$'tür. Şimdi her genliği ortalamaya göre yansıtırız: $a$, $2 \cdot \frac14 - a$'ya gider. Bu, $0, 0, 0, 1$ verir. Demek ki bir ölçüm, bir sorudan sonra, $1$ olasılıkla $11$'i gösterir. Klasik bir algoritmanın üç soruya ihtiyacı olabilir.
:::

Ortalamaya göre yansıma, kurabileceğimiz bir dönüşümdür. $\lvert u \rangle = 2^{-n/2} \sum_x \lvert x \rangle$ olsun. $a_x$ genliklerinin ortalaması $2^{-n/2} \, (\lvert u \rangle \cdot \lvert \psi \rangle)$'dir. Demek ki yansıma $\lvert \psi \rangle \mapsto 2 (\lvert u \rangle \cdot \lvert \psi \rangle) \lvert u \rangle - \lvert \psi \rangle$'dir. $\lvert u \rangle$'yu korur ve $\lvert u \rangle$'ya ortogonal olan bütün vektörleri $-1$ ile çarpar. Onu her kübit üzerinde $H$, sonra bütün $x \neq 0^n$ kelimeleri için $-1$ işareti ve yeniden her kübit üzerinde $H$ ile elde ederiz.

*Grover algoritması* [@grover1996] $\lvert u \rangle$ ile başlar ve iki kapılık bir adımı tekrarlar: işaret sorusu ve ortalamaya göre yansıma. İkisi de $\lvert u \rangle$'yu ve işaretlenmiş taban vektörünü içeren düzlemin yansımalarıdır ve birlikte bu düzlemi sabit bir açıyla döndürürler (@fig:bqpc-grover).

::: figure fig:bqpc-grover {fig=d14-bqpc-grover width=1}
Solda, işaretlenmiş $\lvert w \rangle$ vektörü düşey eksen olmak üzere, düzlemde $N = 16$ için bir adım. Soru $\lvert u \rangle$'yu yatay eksene göre yansıtır ve ikinci kapı $\lvert u \rangle$'nun doğrusuna göre yansıtır. Sonuç $2 \theta$ açılı bir dönmedir. Sağda, $N = 1024$ için $t$ adımdan sonra işaretlenmiş yerin olasılığı.
:::

`Sign` fonksiyonu, argümanının doğru olduğu kelimelerin genliklerini $-1$ ile çarpar.

```go file=examples/D14/quantum/grover.go region=grover
// Grover returns the probability of the marked word after t steps of Grover's algorithm for the
// 2^n words of n bits.
func Grover(n, t int, marked uint64) float64 {
    psi := Basis(n, 0)
    all := func() {
        for q := range n {
            psi.Hadamard(q)
        }
    }
    all()
    for range t {
        psi.Sign(func(x uint64) bool { return x == marked }) // the question
        all()
        psi.Sign(func(x uint64) bool { return x != 0 })
        all()
    }
    return psi[marked] * psi[marked]
}
```

$t$ adımdan sonra işaretlenmiş yerin olasılığı, $\sin \theta = \frac{1}{\sqrt N}$ olmak üzere, $\sin^2 ((2t + 1) \theta)$'dır (@exr:bqpc-grover). $N = 1024$ ve $t = 25$ için program ve formül $0.99946$ verir. Genel olarak yaklaşık $\frac{\pi}{4} \sqrt N$ soru yeterlidir. Rastgele bir sırada klasik bir arama ortalama olarak yaklaşık $\frac{N}{2}$ soru gerektirir.

## Hiçbir algoritma çok daha iyi değildir

::: theorem thm:bqpc-bbbv (Bennett, Bernstein, Brassard ve Vazirani) {lean="none: Mathlib has no quantum circuits"}
$S \subseteq \{0, 1\}^n$ kümesinin $N \geq 1$ elemanı olsun. Bir $\{0, 1\}^n \to \{0, 1\}$ fonksiyonuna en çok $T$ kez soran bir devre alın. Devre soruların arasında, fonksiyona bağlı olmayan bütün ortogonal kapıları, herhangi bir sayıda başka kübit üzerinde kullanabilir. Bir soru başka bir kübit tarafından kontrol edilebilir: o zaman yalnızca bu kübitteki harfi $1$ olan kelimeler üzerinde etki eder. $\lvert \varphi \rangle$, her yerde $0$ olan fonksiyon için son durum olsun ve $x \in S$ için $\lvert \varphi^x \rangle$, yalnızca $x$'te $1$ olan fonksiyon için son durum olsun.

1. $\displaystyle \sum_{x \in S} \bigl| \lvert \varphi^x \rangle - \lvert \varphi \rangle \bigr|^2 \leq 4 T^2$.
2. Devrenin, tek bir $x \in S$ yeri işaretlenmiş olan her fonksiyon için en az $\frac23$ olasılıkla, işaretlenmiş yeri olmayan fonksiyon için ise en çok $\frac13$ olasılıkla kabul ettiğini varsayalım. O zaman $T \geq \frac{1}{12} \sqrt N$ olur.
:::

Bu, **kuantum araması için hibrit alt sınır**dır (hybrid lower bound for quantum search) [@bennett1997a]. Fikir, işaretlenmiş yer olmayan çalışmaya bakmak ve her sorunun $x$ yerine ne kadar baktığını sormaktır. Bütün yerler her soruda uzunluğu $1$ olan bir vektörü paylaşır. Demek ki çalışmanın neredeyse hiç bakmadığı bir yer vardır ve bu yeri işaretlemek çok az fark yaratır.

::: proof
*Ağırlıklar.* $\lvert \varphi_i \rangle$, işaretlenmiş yer olmayan çalışmada $i$ numaralı sorudan önceki durum olsun. $w_i(x)$, onun, bu soruda kontrol harfi $1$ ile $f(x)$'i soran taban kelimelerindeki genliklerinin karelerinin toplamı olsun. Farklı $x$'lerin parçalarının ortak kelimesi yoktur, dolayısıyla
$$ \sum_{x \in S} w_i(x) \leq 1 \qquad (1 \leq i \leq T) . $$ {#eq:bqpc-weights}

*Bir soru.* İşaretlenmiş yer yokken soru hiçbir şeyi değiştirmez. $x$ işaretlenmişken yalnızca vektörün $f(x)$'i soran parçasını değiştirir. Bu parçanın uzunluğu sorudan önce ve sonra $\sqrt{w_i(x)}$'tir. Demek ki $\lvert \varphi_i \rangle$ için iki cevap, farkının uzunluğu en çok $2 \sqrt{w_i(x)}$ olan durumlar verir.

*Hibritler.* $0 \leq i \leq T$ için $\lvert h_i \rangle$, ilk $i$ soru işaretlenmiş yer olmadan, sonrakiler $x$ işaretlenmişken cevaplandığında son durum olsun. O zaman $\lvert h_0 \rangle = \lvert \varphi^x \rangle$ ve $\lvert h_T \rangle = \lvert \varphi \rangle$ olur. $h_{i-1}$ ve $h_i$ çalışmaları $i$ numaralı soruya kadar aynıdır ve ikisi de ona $\lvert \varphi_i \rangle$ durumunda ulaşır. Ondan sonra aynı ortogonal dönüşümleri kullanırlar ve bunlar farkın uzunluğunu korur. Demek ki $\lvert h_{i-1} \rangle$ ile $\lvert h_i \rangle$'nin farkının uzunluğu en çok $2 \sqrt{w_i(x)}$'tir. Üçgen eşitsizliği ve Cauchy-Schwarz eşitsizliği (@thm:orth-cauchy-schwarz) gereğince şu geçerlidir:
$$ \bigl| \lvert \varphi^x \rangle - \lvert \varphi \rangle \bigr|^2 \leq \Bigl( \sum_{i=1}^{T} 2 \sqrt{w_i(x)} \Bigr)^2 \leq 4 T \sum_{i=1}^{T} w_i(x) . $$
$x \in S$ üzerindeki toplam ve @eq:bqpc-weights Madde 1'i verir.

*Madde 2.* Madde 1 gereğince, iki son durumun farkının uzunluğunun en çok $\frac{2T}{\sqrt N}$ olduğu bir $x \in S$ vardır. @lem:bqpc-errors gereğince kabul olasılıkları en çok $\frac{4T}{\sqrt N}$ kadar farklıdır. En az $\frac13$ kadar farklı olduklarından $T \geq \frac{1}{12} \sqrt N$ olur.
:::

Sınır ve Grover algoritması sabit bir çarpan farkıyla uyuşur. $x$ yeri devreden sonra seçilir. Sabit bir $x$ için yalnızca $f(x)$'i soran bir devre vardır.

Şimdi uzunluğu $n$ olan $2^n$ kelimeyi yer olarak alın. Yalnızca soran ve işaretlenmiş bir kelime olup olmadığına en az $\frac23$ olasılıkla karar veren bir devre en az $\frac{1}{12} \, 2^{n/2}$ soru gerektirir. Bu anlamda bir kuantum bilgisayarı bütün sertifikaları bir kerede denemez.

## Bir kâhinle NP ve BQP

::: corollary cor:bqpc-np-oracle (Bir kâhinle NP ve BQP) {lean="none: Mathlib has no classes defined by time and no quantum circuits"}
$\mathrm{NP}^A \not\subseteq \mathrm{BQP}^A$ olan karar verilebilir bir $A$ kümesi vardır. Bu, devreleri yazan makine $A$'ya sorabildiğinde de geçerlidir.
:::

::: proof
@sec:phie-two-oracles kısmındaki $L_A = \{ 1^n : A \text{'da şu uzunlukta bir kelime vardır: } n \}$ kümesini kullanırız. Her $A$ için $\mathrm{NP}^A$ içindedir. $W_1, W_2, \dots$, zaman sınırları $p_i$ polinomları olan, devre yazan saatli deterministik kâhinli makinelerin bir listesi olsun. $n_0 = 0$ ve $A_0 = \emptyset$ olsun. Aşama $i \geq 1$'de şu koşulları sağlayan en küçük $n = n_i$'yi seçin; ikinci koşul bütün $j$ değerleri içindir:
$$ n > n_{i-1} , \qquad n > p_j(n_j) \ \text{ şu değerler için: } j < i , \qquad 144 \, p^2 < 2^n - p \ \text{ şu değer için: } p = p_i(n) . $$
$W_i$'yi $1^n$ üzerinde $A_{i-1}$ kâhiniyle çalıştırın. En çok $p$ kelime sorar. Sonuç @def:bqpc-query içindeki gibi bir devre değilse $A_i = A_{i-1}$ olsun. Böyle bir devreyse $\varrho$, devrenin $A_{i-1}$ kâhiniyle $1^n$'yi kabul etmesi olasılığı olsun. $A_{i-1}$ kümesinin $n$ uzunluğunda kelimesi yoktur.

*$\varrho > \frac13$ durumu.* $A_i = A_{i-1}$ olsun.

*$\varrho \leq \frac13$ durumu.* $S$, uzunluğu $n$ olan ve $W_i$'nin sormadığı kelimelerin kümesi olsun. En az $2^n - p$ elemanı vardır. Devrenin en çok $p$ sorusu vardır. Başka uzunluktaki kelimeler hakkındaki sorular şimdi yaptığımıza bağlı değildir, dolayısıyla uzunluğu $n$ olan kelimeler hakkındaki sorular arasındaki kapılar olarak sayılırlar. @thm:bqpc-bbbv, Madde 1 ve @lem:bqpc-errors gereğince öyle bir $x \in S$ vardır ki devre $A_{i-1} \cup \{x\}$ kâhiniyle $1^n$'yi en çok şu olasılıkla kabul eder:
$$ \varrho + \frac{4 p}{\sqrt{2^n - p}} < \tfrac13 + \tfrac13 = \tfrac23 . $$
Bu koşulu sağlayan ilk $x$ için $A_i = A_{i-1} \cup \{x\}$ olsun.

*Son.* $A$, bütün $A_i$'lerin birleşimi olsun. Sonraki aşamalar yalnızca uzunluğu $p_i(n_i)$'den büyük olan kelimeler ekler. Ne $1^{n_i}$ üzerinde $W_i$ ne de onun devresi böyle bir kelimeyi sorar, çünkü bir sorunun her kübiti en az bir yazma adımına mal olur. Demek ki $W_i$ makinesi $A$ kâhiniyle aynı devreyi yazar ve bu devre $1^{n_i}$'yi aşama $i$'dekiyle aynı olasılıkla kabul eder. $1^{n_i} \notin L_A$ ise bu $\frac13$'ten büyüktür, $1^{n_i} \in L_A$ ise $\frac23$'ten küçüktür. $W_i$'nin aşama $i$'deki sonucu bir devre değildiyse, $A$ kâhiniyle de aynıdır ve $W_i$, $L_A$'ya karar vermez. Demek ki hiçbir $W_i$, $L_A \in \mathrm{BQP}^A$ olduğunu göstermez. Olasılıklar, @eq:bqpc-pairs ile kesin olarak hesaplanabilen kesirlerdir, dolayısıyla her aşama sonludur ve $A$ karar verilebilirdir.
:::

::: check chk:bqpc-search
1. $N = 4$ olsun ve @ex:bqpc-four içinde Grover algoritmasının ikinci bir adımını yapın. İşaretlenmiş kelimenin olasılığı şimdi nedir?
2. @thm:bqpc-bbbv ispatı, $x$'in devreden sonra seçilmesini nerede kullanır?
3. Bir devre $2^{40}$ yer arasında işaretlenmiş bir yeri Madde 2'deki olasılıklarla buluyor. En az kaç soruya ihtiyacı vardır?
:::
