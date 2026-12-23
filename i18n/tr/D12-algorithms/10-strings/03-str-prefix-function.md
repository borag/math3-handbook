---
title: Kenarlıklar ve önek fonksiyonu
source: content/D12-algorithms/10-strings/03-str-prefix-function.md
source_hash: "b9dd393e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kenarlıklar

Saf eşleyici bir kaydırmada başarısız olduğunda, eşleşen harfler $p$'nin bir önekidir. Daha sonraki bir kaydırmanın başarılı olup olmayacağı yalnızca bu öneke bağlıdır. $d$ kadar bir kaydırma ancak eşleşen önekin son harfleri $p$'nin ilk harfleriyle uyuşuyorsa başarılı olabilir. Bu, bir kelimenin hem öneki hem soneki olan kelimelere götürür.

::: definition def:str-border (Kenarlık)
Bir $w$ kelimesinin öz öneki olan ve aynı zamanda $w$'nin soneki olan bir kelimeye $w$'nin bir **kenarlık** (border) kelimesi denir.
:::

::: lean def:str-border
:::

Boş kelime, boş olmayan her kelimenin bir kenarlığıdır ve boş kelimenin kendisinin kenarlığı yoktur. abacaba kelimesinin kenarlıkları aba, a ve $\varepsilon$'dur. abcd kelimesinin yalnızca $\varepsilon$ kenarlığı vardır. Uzunluğu $n$ olan ve $k$ uzunluğunda bir kenarlığı bulunan bir kelime, $n - k$ yer kaydırıldığında kendi üzerine biner. @fig:str-borders içindeki resim daha uzun bir kelimenin kenarlıklarını gösterir.

::: figure fig:str-borders {fig=d12-str-borders width=0.85}
$x = \text{abacabadabacaba}$ kelimesinin boş olmayan kenarlıkları, uzunlukları 7, 3 ve 1. Her kenarlık hem $x$'in ilk harflerinin hem son harflerinin altına çizilmiştir. Her biri, üstündeki kenarlığın en uzun kenarlığıdır.
:::

$w$'nin kenarlıklarının hepsi $w$'nin önekidir, bu yüzden herhangi ikisi karşılaştırılabilir: kısa olan, uzun olanın önekidir. Kısa olan aynı zamanda uzun olanın sonekidir, çünkü ikisi de $w$'nin sonekidir. Yani $w$'nin daha kısa bir kenarlığı, daha uzun her kenarlığının da kenarlığıdır. Resimdeki yapı buradan gelir.

::: proposition prop:str-border-chain (Kenarlıklar zinciri)
Boş olmayan bir $w$ kelimesi için $\beta(w)$, onun en uzun kenarlığı olsun. $w$'nin kenarlıkları, $\varepsilon$'a kadar inen $\beta(w)$, $\beta(\beta(w))$, $\dots$ kelimeleridir ve yalnızca bunlardır.
:::

::: proof
Zincirdeki her kelime, kendinden öncekinin kenarlığıdır ve bu bağıntı geçişkendir: önekin öneki bir önektir, sonekin soneki bir sonektir. Böylece zincirdeki her kelime $w$'nin bir kenarlığıdır. Tersine, $u$, $w$'nin bir kenarlığı olsun. $u$'nun zincirde olduğunu $|w|$ üzerinden tümevarımla gösteririz. $u = \beta(w)$ ise bu doğrudur. Değilse $|u| < |\beta(w)|$ olur ve yukarıdaki gözleme göre $u$, $\beta(w)$'nin bir kenarlığıdır. $\beta(w)$'nin zinciri, $w$'nin zincirinin ilk terimi çıkarılmış hâlidir. Tümevarımla $u$ bu zincirdedir.
:::

::: lean prop:str-border-chain
:::

## Önek fonksiyonu

Eşleyicinin, örüntünün bütün öneklerinin kenarlıklarına ihtiyacı vardır. Önerme gereğince en uzun olanın uzunluğunu saklamak yeterlidir.

::: definition def:str-prefix-function (Önek fonksiyonu)
Uzunluğu $m$ olan bir $p$ örüntüsünün **önek fonksiyonu** (prefix function), $\{1, \dots, m\}$ üzerinde tanımlı ve $\pi(q)$ değeri $p[0:q]$ önekinin en uzun kenarlığının uzunluğu olan $\pi$ fonksiyonudur.
:::

::: lean def:str-prefix-function
:::

Böylece $0 \le \pi(q) < q$ ve $\pi(1) = 0$ olur. $p = \text{ababaca}$ için $\pi(1), \dots, \pi(7)$ değerleri $0, 0, 1, 2, 3, 0, 1$'dir. Örneğin $\pi(5) = 3$'tür, çünkü ababa kelimesinin kenarlıkları aba, a ve $\varepsilon$'dur. @prop:str-border-chain gereğince $p[0:q]$'nun kenarlıklarının uzunlukları $\pi(q)$, $\pi(\pi(q))$ ve 0'a kadar böyle devam eden sayılardır. Bu uzunlukların kümesini $\pi^*(q)$ ile gösteririz.

Fonksiyon bir indirgeme bağıntısı sağlar. $p[0:q+1]$'in boş olmayan bir kenarlığı $u\,p_q$ biçimindedir. Burada $u$, $p[0:q]$'nun bir kenarlığıdır ve $p$ içinde ondan sonra $p_q$ harfi gelir. Böylece $p_k = p_q$ olan en büyük $k \in \pi^*(q)$ için $\pi(q + 1) = k + 1$ olur ve böyle bir $k$ yoksa $\pi(q + 1) = 0$ olur. Algoritma, böyle bir $k$ bulana ya da 0'a varana kadar $\pi(q)$'dan başlayarak zincirde aşağı iner.

::: algorithm alg:str-prefix-function (Önek fonksiyonu)
Girdi: uzunluğu $m \ge 1$ olan bir $p$ örüntüsü.

1. $\pi(1) = 0$ ve $k = 0$ olsun
2. $q = 2, \dots, m$ için:
3. $\quad$ $k > 0$ ve $p_k \ne p_{q-1}$ olduğu sürece: $k = \pi(k)$ olsun
4. $\quad$ eğer $p_k = p_{q-1}$ ise: $k = k + 1$ olsun
5. $\quad$ $\pi(q) = k$ olsun
:::

```go file=examples/D12/strings/kmp.go region=prefix-function
k := 0 // k = pi[q-1]
for q := 2; q <= m; q++ {
    for k > 0 && p[k] != p[q-1] {
        k = pi[k] // the next border in the chain
    }
    if p[k] == p[q-1] {
        k++
    }
    pi[q] = k
}
```

$q$ için döngünün başında $k$ değişkeni $\pi(q - 1)$ değerini, yani $p[0:q-1]$'in en uzun kenarlığının uzunluğunu tutar. 3. satır $\pi^*(q - 1)$ kümesinde en uzundan başlayarak aşağı iner. 4. satır ise ardından doğru harfin geldiği ilk kenarlığı uzatır. İndirgeme bağıntısı gereğince sonuç $\pi(q)$ olur. Go fonksiyonu $\pi$'yi uzunluğu $m + 1$ olan bir dilimde saklar ve `pi[0]` öğesini kullanmaz.

## Doğrusal zaman

İç döngü tek bir $q$ için çok kez çalışabilir. $p = a^{m-1}b$ için, a harflerinden oluşan uzun bir bloktan sonra b harfi eklendiğinde, $q = m$ için $m - 2$ kez çalışır. Yine de bütün $q$ değerleri üzerindeki toplam küçüktür.

::: proposition prop:str-prefix-function-linear (Doğrusal zamanda önek fonksiyonu) {lean="none: this library has the prefix function, but not the program that computes it with a count of its steps"}
@alg:str-prefix-function algoritması, 3. satırın döngüsünü toplamda en çok $m - 1$ kez çalıştırır. Bu yüzden $\pi$'yi $O(m)$ adımda hesaplar.
:::

::: proof
$\Phi = k$ potansiyeliyle potansiyel yöntemini (@thm:amz-potential-method) kullanın. Potansiyel 0'dan başlar ve hiçbir zaman negatif olmaz. 3. satırın her turu bir adıma mal olur ve $\pi(k) < k$ olduğundan $k$'yi en az 1 azaltır. Bu yüzden amortize maliyeti en çok 0'dır. 4. satır her $q$ için bir kez olmak üzere $k$'yi en çok 1 artırır, bu yüzden dış döngünün her turunun, 3. satır hariç, amortize maliyeti $O(1)$'dir. $k$'nin toplam artışı en çok $m - 1$'dir ve toplam azalışı da öyledir. Bu da 3. satırın turlarını sınırlar.
:::

Aynı sayım fonksiyonun kendisi hakkında bir olgu verir. Değer $q$'dan $q + 1$'e geçerken en çok 1 artabilir ve toplam azalışı toplam artışından fazla olamaz. Bunun sonuçlarını @exr:str-pi-changes alıştırması soruyor.

::: check chk:str-prefix-function
1. aabaaab ve abcabcab kelimelerinin bütün kenarlıklarını bulun.
2. $p = \text{aabaabaaa}$ için $\pi(1), \dots, \pi(9)$ değerlerini @alg:str-prefix-function algoritmasıyla hesaplayın.
3. $p = a^m$ için $\pi(q)$ nedir ve 3. satır kaç kez çalışır?
:::
