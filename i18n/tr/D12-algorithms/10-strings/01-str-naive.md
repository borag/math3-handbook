---
title: Dizgiler ve saf eşleyici
source: content/D12-algorithms/10-strings/01-str-naive.md
source_hash: "c13ffd5a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kelimeler, önekler ve sonekler

Bir $\Sigma$ alfabesi harflerden oluşan sonlu bir kümedir ve $\Sigma$ üzerinde bir kelime, harflerin sonlu bir dizisidir (@def:word). Programlarda kelime bir dizgidir ve burada iki ad aynı anlama gelir. $w$'nin uzunluğunu $|w|$ ile gösteririz ve harfleri 0'dan başlayarak numaralandırırız. Böylece $n = |w|$ olmak üzere $w = w_0 w_1 \cdots w_{n-1}$ olur. Go paketindeki sıra da budur: orada `w[i]`, $w_i$ harfidir. $0 \le i \le j \le n$ için, Go'daki gibi, uzunluğu $j - i$ olan $w_i \cdots w_{j-1}$ faktörünü $w[i:j]$ ile gösteririz. Boş kelime $\varepsilon$'un uzunluğu 0'dır.

Bir $v$ kelimesi için $w = uv$ ise $u$ kelimesi $w$'nin bir önekidir; $w = vu$ ise $w$'nin bir sonekidir. $w = vuv'$ ise $u$, $w$'nin bir faktörü ya da alt dizgisidir. Böylece $w$'nin önekleri $0 \le q \le n$ için $w[0:q]$ kelimeleridir, sonekleri de $w[i:n]$ kelimeleridir. $w[i:n]$ soneki için $w[i:]$ da yazarız. $w$'nin bir öneki ya da soneki $w$'nin kendisi değilse öz önek ya da öz sonektir. Bu bağıntılar kelimeler üzerinde kısmi sıralamalardır ve $\varepsilon$ her kelimenin hem öneki hem sonekidir.

## Eşleme problemi

$n$ uzunluğunda bir $t$ metni ve $m \le n$ uzunluğunda bir $p$ örüntüsü $\Sigma$ üzerinde kelimeler olsun. $0 \le s \le n - m$ koşulunu sağlayan bir $s$ kaydırması için $t[s:s+m] = p$ ise $s$, $p$'nin $t$ içindeki bir geçişidir. $p$'nin $t$ içindeki bütün geçişlerini bulma problemine **dizgi eşleme** (string matching) denir. Bu problemi çözen programlara eşleyici denir. Bir metin düzenleyici her aramada bir eşleyici çalıştırır, bir genomdaki arama da milyarlarca harf üzerinde bir eşleyici çalıştırır.

$p$'nin bir harfinin $t$'nin bir harfiyle karşılaştırmalarını sayarız. Bu bölümdeki her eşleyici karşılaştırma başına $O(1)$ başka iş yapar. Bu yüzden kelime RAM'inde (@def:amz-word-ram) bu sayı, süreyi bir sabit çarpan farkıyla sınırlar.

## Saf eşleyici

Doğrudan yöntem her kaydırmayı dener. Bir $s$ kaydırmasında $p_0$'ı $t_s$ ile, sonra $p_1$'i $t_{s+1}$ ile karşılaştırır ve bir çift farklı çıkana ya da $m$ harfin hepsi eşleşene kadar böyle sürdürür.

::: algorithm alg:str-naive (Saf dizgi eşleme)
Girdi: $n$ uzunluğunda bir $t$ metni ve $m \le n$ uzunluğunda bir $p$ örüntüsü.

1. $s = 0, 1, \dots, n - m$ için:
2. $\quad$ $j = 0$ olsun; $j < m$ ve $t_{s+j} = p_j$ olduğu sürece: $j = j + 1$ olsun
3. $\quad$ eğer $j = m$ ise: $s$ geçişini bildirin
:::

```go file=examples/D12/strings/naive.go region=naive
for s := 0; s+m <= n; s++ { // try each shift
    j := 0
    for j < m {
        cmp++
        if t[s+j] != p[j] {
            break // the first mismatch ends this shift
        }
        j++
    }
    if j == m {
        occ = append(occ, s)
    }
}
```

Her kaydırma en çok $m$ karşılaştırma yapar ve $n - m + 1$ kaydırma vardır. Bu yüzden saf eşleyici en çok $(n - m + 1)m$ karşılaştırma yapar ve bu sınıra ulaşılır. $t = a^{n-1}b$ ve $p = a^{m-1}b$ için $s < n - m$ olan her kaydırma $m - 1$ tane a harfini eşler ve son harfte başarısız olur; son kaydırma ise bir geçiştir. Bütün kaydırmalar $m$ karşılaştırma yapar. $m = n/2$ için bu yaklaşık $n^2/4$ eder ve @fig:str-opening içindeki resim $n = 64$ için parabolü gösterir.

Bu örnekte israf açıktır. 0 kaydırması son harfinde başarısız olduktan sonra program $t_0 \cdots t_{m-2}$ harflerinin hepsinin a olduğunu bilir. 1 kaydırması ise $t_1, \dots, t_{m-2}$ harflerini yeniden okur. Sonraki kısımlardaki eşleyiciler bundan iki yolla kaçınır: biri bütün pencere için kısa bir sayıyı karşılaştırır, öbürü metinde hiç geri gitmez.

## Rastgele metinler

Çoğu metinde saf eşleyici hızlıdır. Uyuşmazlık çoğunlukla ilk ya da ikinci harfte gelir ve o zaman bir kaydırma bir ya da iki karşılaştırmaya mal olur.

::: proposition prop:str-naive-expected (Rastgele bir metinde saf eşleyici) {lean="none: the statement uses a random text with independent uniform letters, which this library has not stated yet"}
$|\Sigma| = \sigma \ge 2$ olsun, $p$ uzunluğu $m$ olan herhangi bir örüntü olsun ve $t$'nin $n$ harfi bağımsız ve $\Sigma$ üzerinde düzgün dağılımlı olsun. O zaman @alg:str-naive algoritmasının beklenen karşılaştırma sayısı en çok $\frac{\sigma}{\sigma - 1}(n - m + 1) \le 2(n - m + 1)$ olur.
:::

::: proof
Bir $s$ kaydırması sabitleyin. Kaydırma $j + 1$ numaralı karşılaştırmasını ancak ilk $j$ karşılaştırma eşleşmişse, yani $i < j$ için $t_{s+i} = p_i$ ise yapar. Bunlar her biri $1/\sigma$ olasılıklı $j$ bağımsız olaydır. Bu yüzden $j + 1$ numaralı karşılaştırma en çok $\sigma^{-j}$ olasılıkla yapılır. $s$ kaydırmasındaki karşılaştırma sayısı bu olayların gösterge fonksiyonlarının toplamıdır. Beklenen değerin doğrusallığı (@thm:linearity-expectation) gereğince bu sayının ortalaması en çok $\sum_{j \ge 0} \sigma^{-j} = \sigma/(\sigma - 1)$ olur. Bunu yine doğrusallıkla $n - m + 1$ kaydırma üzerinden toplayın.
:::

İspat, kaydırmalar arasında bağımsızlık gerektirmez. Üst üste binen iki kaydırmadaki sayılar bağımlıdır, ama beklenen değerin doğrusallığı her rastgele değişken için geçerlidir. Önerme, rastgele olmaktan çok uzak metinlerde işe yaramaz. Doğal dillerdeki metinlerde, programlarda ve DNA'da uzun tekrarlar vardır ve orada en kötü durum önemlidir. Bölümün geri kalanı, maliyeti şansa bağlı olmayan eşleyiciler verir.

::: check chk:str-naive
1. $w = \text{abab}$ kelimesinin bütün öneklerini, soneklerini ve faktörlerini yazın. Kaç farklı faktörü vardır?
2. $t = \text{aaaaab}$ içinde $p = \text{aab}$ için @alg:str-naive algoritmasının karşılaştırmalarını sayın.
3. DNA'daki gibi $\sigma = 4$ için, $n = 10^6$ ve $m = 20$ olduğunda @prop:str-naive-expected hangi sınırı verir?
:::
