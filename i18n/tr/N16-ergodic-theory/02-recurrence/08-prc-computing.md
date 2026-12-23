---
title: "Dönüş zamanlarını ve aritmetik dizileri hesaplamak"
source: content/N16-ergodic-theory/02-recurrence/08-prc-computing.md
source_hash: "d12a8eca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir dönüş zamanının dağılımı

Bütün $\mu_A$ ölçüsünü izleriz. Durum, son $k$ atıştır, yani $k$ ikili basamaklı bir $s$ sayısıdır. Bir atış, $2^k$ modülünde $s$'den $2s$'ye ya da $2s + 1$'e, her birine $\frac12$ olasılıkla, götürür.

::: algorithm alg:prc-returns (Bir kelimeye dönüş zamanının dağılımı)
1. girdi: $k$ ikili basamaklı bir sayı olarak yazılmış $w$ kelimesi ve adımların $n$ sayısı
2. $1$ kütlesi $w$ durumunda, ötekilerde $0$ olsun
3. $t = 1, \dots, n$ için: $2^k$ modülünde, her $s$ durumunun kütlesinin yarısını $2s$'ye, yarısını $2s + 1$'e taşıyın. Şimdi $w$'de olan kütle $P(r = t)$'dir; onu alıp çıkarın
4. $P(r = 1), \dots, P(r = n)$ sayılarını döndürün
:::

```go file=examples/N16/recurrence/recurrence.go region=returns
law := make([]float64, n+1)
mass := make([]float64, 1<<k)
mass[w] = 1
for t := 1; t <= n; t++ {
    next := make([]float64, 1<<k)
    for s, p := range mass {
        next[2*s%(1<<k)] += p / 2
        next[(2*s+1)%(1<<k)] += p / 2
    }
    law[t] = next[w]
    next[w] = 0
    mass = next
}
return law
```

$w = 000$ için program @eq:prc-law içindeki sayıları verir. Üç harfli sekiz kelimenin her biri için $t P(r = t)$'nin $t = 600$'e kadar toplamı, Kac teoreminin söylediği gibi, $12$ basamakta $8$ ile uyuşur.

Altın dönme için Fibonacci sayılarının $\frac{514229}{832040}$ kesrini alır ve $\mathbb{Z}/832040$'ın noktalarını sayarız. $A = \{0, \dots, 83203\}$ için $5$, $8$ ve $13$ dönüş zamanları $8179$, $36836$ ve $38189$ kez ortaya çıkar. Bütün dönüş zamanlarının toplamı, @eq:prc-kac içindeki gibi, $832040$'tır.

## Van der Waerden sayıları

::: algorithm alg:prc-vdw (Geri izlemeyle en uzun boyamalar)
1. girdi: renklerin $r$ sayısı ve $k$ uzunluğu
2. boş boyamayla başlayın. $k$ terimli hiçbir aritmetik dizi tek renkli değilse $1, \dots, m$'nin bir boyaması iyidir
3. $1, \dots, m$'nin iyi bir boyaması ve her $q$ rengi için $m + 1$'e $q$ rengini verin. $m + 1$'de biten hiçbir aritmetik dizi tek renkli değilse yeni boyamayla adım 3'ü uygulayarak devam edin
4. bulunan bütün iyi boyamaların en büyük $m$'sini döndürün. $W(r, k)$ sayısı $m + 1$'dir
:::

Arama @cor:prc-vdw-finite gereğince biter ve her iyi boyamayı görür, çünkü iyi bir boyamanın ilk parçası iyidir.

Paketin `Longest` fonksiyonu bir saniyeden kısa sürede $W(2, 3) = 9$, $W(3, 3) = 27$ ve $W(2, 4) = 35$ bulur. Renklerin adları farkıyla $3$, $8$ ve $14$ en uzun boyama vardır.

::: check chk:prc-computing
1. $01$ kelimesi için @alg:prc-returns algoritmasını elle izleyin ve $P(r = 2)$ ile $P(r = 3)$'ü bulun.
2. $m + 1$'de biten aritmetik dizileri test etmek neden yeter?
:::
