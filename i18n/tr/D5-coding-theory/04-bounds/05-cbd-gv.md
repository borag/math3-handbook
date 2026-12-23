---
title: "Gilbert-Varshamov sınırı"
source: content/D5-coding-theory/04-bounds/05-cbd-gv.md
source_hash: "4120ca17"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadar kodların ne yapamayacağını öğrendik. Şimdi büyük kodların var olduğunu gösteriyoruz. İlk ispat en basit aramadır: kod kelimelerini birbiri ardına seçin ve hiç geri dönmeyin.

::: theorem thm:cbd-gv (Gilbert-Varshamov sınırı)
$1 \le d \le n$ ve $q \ge 2$ için
$$ A_q(n, d) \ge \frac{q^n}{V_q(n, d - 1)} . $$ {#eq:cbd-gv}
Buna **Gilbert-Varshamov sınırı** (Gilbert-Varshamov bound) denir.
:::

::: proof
$c_1, c_2, \dots$ kelimelerini, her yeni kelimenin bütün öncekilere uzaklığı en az $d$ olacak biçimde, böyle bir kelime var olduğu sürece seçin. Uzay sonludur, dolayısıyla seçim $M$ kelimelik bir kümeyle durur. O zaman uzayın her kelimesinin bir $c_i$'ye uzaklığı en çok $d - 1$'dir. Demek ki $d - 1$ yarıçaplı $M$ yuvar uzayı örter (@fig:cbd-greedy). Her yuvarda $V_q(n, d - 1)$ kelime vardır, dolayısıyla $M \, V_q(n, d - 1) \ge q^n$.
:::

::: lean thm:cbd-gv
:::

::: figure fig:cbd-greedy {fig=d5-cbd-greedy width=1}
Düzlemde çizilmiş açgözlü seçim. Her kod kelimesi, etrafındaki $d - 1$ yarıçaplı yuvarı kapatır. Yuvarlar örtüşebilir ve seçim ancak yuvarlar bütün kelimeleri örttüğünde durur.
:::

İspat, kelimelere hangi sırayla baktığımıza bağlı değildir. İkili kelimeleri, ikilik tabanda sayılar olarak, artan sırayla alırsak, her $n$ ve $d$ için belirli, tek bir kod elde ederiz.

::: algorithm alg:cbd-lexicode (Açgözlü kod)
Girdi: $n \ge 1$ ve $1 \le d \le n$. Çıktı: uzunluğu $n$ olan ve bütün uzaklıkları en az $d$ olan bir ikili kod.

1. $C$ boş liste olsun.
2. İkilik tabanda, uzunluğu $n$ olan kelimeler olarak okunan $x = 0, 1, \dots, 2^n - 1$ için:
   | $C$'deki her $c$ için $d(x, c) \ge d$ ise $x$'i $C$'ye ekleyin.
3. $C$'yi döndürün.
:::

::: lean alg:cbd-lexicode
:::

```go file=examples/D5/bounds/bounds.go region=lexicode
var code []uint64
for x := uint64(0); x < 1<<n; x++ {
    keep := true
    for _, c := range code {
        if bits.OnesCount64(x^c) < d {
            keep = false
            break
        }
    }
    if keep {
        code = append(code, x)
    }
}
return code
```

Program, $2^n$ kelimenin her birini en çok $|C|$ kod kelimesiyle karşılaştırır. $n = 7$ ve $d = 3$ için 16 kelime döndürür. Bunlar doğrusal bir kod oluşturur ve kodun parametreleri A1'in Hamming kodununkilerdir. $n = 8$ ve $d = 4$ için de 16 kelime döndürür; bu, olası en büyük sayıdır. Ama açgözlü bir kod fazla küçük olabilir. $n = 9$ ve $d = 5$ için program 4 kelime bulur, oysa $A_2(9, 5) = 6$'dır.

::: example ex:cbd-gap (Aradaki boşluk)
$n = 10$ ve $d = 5$ için $V_2(10, 4) = 386$'dır, dolayısıyla alt sınır $1024/386 \approx 2.7$'dir; bu, 3 kelime demektir. Açgözlü program 8 kelime bulur ve en büyük kodun 12 kelimesi vardır. $n = 100$ ve $d = 11$ için alt sınır yaklaşık $2^{55.9}$, Hamming sınırı yaklaşık $2^{73.8}$'dir.
:::

## Doğrusal kodlar, her seferinde bir sütun

İspattaki açgözlü kod genel olarak doğrusal değildir. Varshamov'un yöntemi doğrusal bir kod verir. Bu yöntem bir denetim matrisinin sütunlarını seçer ve @thm:lcod-columns hangi seçimlere izin verildiğini söyler.

::: theorem thm:cbd-varshamov (Varshamov sınırı) {lean="none: a construction column by column with a count of the sums of few columns; the proof is long"}
$q$ bir asal kuvveti, $1 \le k \le n - 1$ ve $2 \le d \le n$ olsun.
$$ V_q(n - 1, d - 2) < q^{n - k} , $$ {#eq:cbd-varshamov}
ise en küçük uzaklığı en az $d$ olan bir $[n, k]_q$ kodu vardır.
:::

::: proof
$r = n - k$ yazın; böylece $1 \le r \le n - 1$ olur. $\mathbb{F}_q^r$'de $h_1, \dots, h_n$ sütunlarını, hiçbir $h_i$ kendinden önceki $d - 2$ ya da daha az sütunun doğrusal bileşimi olmayacak biçimde seçeriz.

Önce $r$ birim vektörü alın. Bunlar bağımsızdır, dolayısıyla koşulu sağlarlar. Şimdi $r < i \le n$ olsun ve $h_1, \dots, h_{i-1}$'in seçildiğini varsayın. Bunların en çok $d - 2$ tanesinin bir bileşimi $i - 1$ katsayısıyla, yani uzunluğu $i - 1$ ve ağırlığı en çok $d - 2$ olan bir kelimeyle verilir. Böyle $V_q(i - 1, d - 2) \le V_q(n - 1, d - 2) < q^r$ kelime vardır. Demek ki bileşimler $\mathbb{F}_q^r$'yi doldurmaz ve $h_i$'yi bunların dışında seçebiliriz (@fig:cbd-varshamov).

Sütunlar arasında, sayıları $d - 1$ ya da daha az olan bağımlı sütunlar bulunduğunu varsayın. O zaman aralarındaki bir bağıntıda, katsayısı sıfırdan farklı olan son sütun, kendinden önceki en çok $d - 2$ sütunun bir bileşimidir, bu ise olanaksızdır. Demek ki herhangi $d - 1$ sütun bağımsızdır. Bu sütunlarla kurulan $H$ matrisinin rankı, birim vektörler sayesinde, $r$'dir. Demek ki bu matris bir $[n, k]_q$ kodunun denetim matrisidir ve @thm:lcod-columns gereğince bu kodun en küçük uzaklığı en az $d$'dir.
:::

Teorem “en az $d$” der, çünkü seçim istediğimizden iyisini yapabilir. Teoremin dışarıda bıraktığı iki durum kolaydır. $d = 1$ için her kod iş görür; $k = n$ için yalnızca bir kod vardır: $d = 1$ olan $\mathbb{F}_q^n$.

::: figure fig:cbd-varshamov {fig=d5-cbd-varshamov width=1}
$q = 2$, $r = 4$ ve $d = 4$ için sütunların seçimi, beş $h_1, \dots, h_5$ sütunundan sonra. Gri sütunlar 0 ve seçilmiş iki sütunun toplamlarıdır, dolayısıyla kapalıdırlar. Üç sütun boştur.
:::

::: algorithm alg:cbd-varshamov (Bir denetim matrisinin sütunları)
Girdi: bir $p$ asalı, $r \ge 1$, $d \ge 2$ ve bir $n$ uzunluğu. Çıktı: $\mathbb{F}_p^r$'nin, herhangi $d - 1$ tanesi bağımsız olan en çok $n$ sütunu.

1. Her $x \in \mathbb{F}_p^r$ için $w(x)$'i saklayın: bileşimi $x$ olan seçilmiş sütunların en küçük sayısı ya da bu sayı $d - 2$'den büyükse $d - 1$.
2. Birim vektörleri seçin ve her $h$ seçiminden sonra $w$'yi güncelleyin: $x \in \mathbb{F}_p^r$ ve $a \ne 0$ için, daha küçükse $w(x + ah)$ yerine $w(x) + 1$ koyun.
3. $n$'den az sütun olduğu ve $w(x) = d - 1$ olan bir $x$ bulunduğu sürece:
   | böyle ilk $x$'i sonraki sütun olarak seçin ve $w$'yi güncelleyin.
:::

Tablonun $p^r$ elemanı vardır ve her yeni sütun yaklaşık $p^{r+1}$ adım tutar. $p = 2$, $r = 4$ ve $d = 4$ için @thm:cbd-varshamov 5 sütunu güvence altına alır, çünkü $V_2(4, 2) = 11 < 16$ ve $V_2(5, 2) = 16$'dır. Program 8 sütun bulur; bu, bir $[8, 4, 4]$ kodunun denetim matrisidir. İspat kötümserdir, çünkü birçok bileşim çakışır.

## Rastgele bir doğrusal kod

Üçüncü bir ispat rastgele bir kod alır. Varshamov sınırından biraz azını verir, ama doğrusal kodların büyük bölümünün bu kadar iyi olduğunu gösterir.

::: proposition prop:cbd-random-linear (Rastgele doğrusal kodlar) {lean="none: rests on prop:lcod-random-contains"}
$q$ bir asal kuvveti, $1 \le k \le n$ ve $1 \le d_0 \le n$ olsun ve $C$ düzgün dağılımlı rastgele bir $[n, k]_q$ kodu olsun. O zaman
$$ \mathbb{P}(C \text{ kodunun en küçük uzaklığı şundan küçük: } d_0) \le \frac{(q^k - 1)(V_q(n, d_0 - 1) - 1)}{q^n - 1} . $$ {#eq:cbd-random-linear}
Demek ki $(q^k - 1)(V_q(n, d_0 - 1) - 1) < q^n - 1$ ise en küçük uzaklığı en az $d_0$ olan bir $[n, k]_q$ kodu vardır.
:::

::: proof
$C$'nin en küçük uzaklığı, sıfırdan farklı kelimelerinin en küçük ağırlığıdır (@thm:lcod-min-weight). Demek ki bu uzaklık, ancak ve ancak $C$, ağırlığı en çok $d_0 - 1$ olan sıfırdan farklı $V_q(n, d_0 - 1) - 1$ kelimeden birini içeriyorsa $d_0$'dan küçüktür. Bunların her biri, @prop:lcod-random-contains gereğince, $(q^k - 1)/(q^n - 1)$ olasılıkla $C$'dedir. Beklenen değerin doğrusallığı (@thm:linearity-expectation-finite) gereğince @eq:cbd-random-linear eşitsizliğinin sağ tarafı, $C$'deki böyle kelimelerin ortalama sayısıdır. Markov eşitsizliği (@prop:dp-markov) gereğince bu sayı, en az bir tane bulunması olasılığını sınırlar. Sağ taraf 1'den küçükse, böyle hiçbir kelime içermeyen bir kod vardır.
:::

0 kelimesi her doğrusal koddadır, dolayısıyla sayılmamalıdır. Burada $C$'nin boyutu her zaman $k$'dir. Bölüm 2'nin öteki modelinde, yani düzgün dağılımlı rastgele bir $k \times n$ boyutlu $G$ matrisinde, rank $k$'den küçük olabilir. Akıl yürütme orada da işler. Her $m \ne 0$ için $mG$'nin ağırlığı en az $d_0 \ge 1$ ise, sıfırdan farklı hiçbir $m$ için $mG = 0$ olmaz, dolayısıyla $G$'nin rankı $k$'dir (@exr:cbd-random-linear).

$q = 2$, $n = 100$ ve $d = 11$ için rastgele kod akıl yürütmesi $k = 55$, Varshamov koşulu $k = 59$ verir. Hamming sınırı $k \ge 74$'ü dışlar.

::: check chk:cbd-gv
1. $A_2(7, 3)$ için Gilbert-Varshamov sınırını hesaplayın ve gerçek değerle karşılaştırın.
2. @thm:cbd-varshamov, $d = 3$ ve $q = 2$ için ne söyler? Hamming kodlarıyla karşılaştırın.
3. @thm:cbd-gv teoreminin ispatında neden $\lfloor (d - 1)/2 \rfloor$ değil de $d - 1$ yarıçaplı yuvarlar kullanırız?
:::
