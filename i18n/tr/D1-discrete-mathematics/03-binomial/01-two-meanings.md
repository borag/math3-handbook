---
title: Binom katsayısının iki anlamı
source: content/D1-discrete-mathematics/03-binomial/01-two-meanings.md
source_hash: "c4985675"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\binom{n}{k}$ sembolüyle iki kez karşılaştık. F1 Bölüm 7 onu bir kuralla tanımladı: $\binom{n}{0} = 1$, $\binom{0}{k+1} = 0$ ve Pascal kuralı
$$ \binom{n+1}{k+1} = \binom{n}{k} + \binom{n}{k+1} . $$ {#eq:bin-pascal-rule}
Bölüm 2 onu bir sayım için kullandı, $n$ elemanlı bir kümenin $k$ elemanlı alt kümelerinin sayısı için, ve bu sayı için $n!/(k!\,(n-k)!)$ formülünü buldu. Bir sembolün iki tanımı ancak aynı sayıları veriyorlarsa güvenlidir. Bu kısım ikisinin aynı sayıları verdiğini ispatlar ve ispat, bölümün geri kalanı için bir örnektir.

## Kural ve sayım uyuşur

::: theorem thm:choose-counts-subsets (Binom katsayıları alt kümeleri sayar)
$A$, $n$ elemanlı bir sonlu küme olsun ve $k \ge 0$ bir tam sayı olsun. $A$'nın $k$ elemanlı alt kümelerinin sayısı, Pascal kuralındaki $\binom{n}{k}$ binom katsayısıdır.
:::

::: proof
$A$'nın $k$ elemanlı alt kümelerinin sayısını $s(A, k)$ ile gösterin. @prop:cnt-same-size gereğince, birebir örten bir $A \to B$ fonksiyonu $A$'nın $k$ elemanlı alt kümelerini $B$'nin $k$ elemanlı alt kümelerine birebir ve örten biçimde gönderir. Bu yüzden $s(A, k)$ yalnızca $n = \lvert A \rvert$ sayısına bağlıdır ve onu $s(n, k)$ diye yazabiliriz. $s$'nin kuralın üç denklemine uyduğunu göstereceğiz. O zaman $n$ üzerinden tümevarımla, bütün $n$ ve $k$ için $s(n, k) = \binom{n}{k}$ olur.

Her kümenin 0 elemanlı tek bir alt kümesi vardır, boş küme. Bu yüzden $s(n, 0) = 1$. Boş kümenin $k + 1$ elemanlı hiçbir alt kümesi yoktur, bu yüzden $s(0, k + 1) = 0$.

Pascal kuralı için $A$'nın $n + 1$ elemanı olsun ve bunlardan birini, $a$'yı sabitleyin. $A$'nın $(k+1)$ elemanlı $S$ alt kümelerini iki sınıfa ayırın. $a \notin S$ ise $S$, $n$ elemanlı $A \setminus \{a\}$ kümesinin $(k+1)$ elemanlı bir alt kümesidir. Böyle $s(n, k+1)$ tane $S$ vardır. $a \in S$ ise $S \setminus \{a\}$, $A \setminus \{a\}$ kümesinin $k$ elemanlı bir alt kümesidir. $S \mapsto S \setminus \{a\}$ fonksiyonu, $A \setminus \{a\}$ kümesinin $k$ elemanlı alt kümelerine giden birebir örten bir fonksiyondur ve tersi $T \mapsto T \cup \{a\}$ fonksiyonudur. Böyle $s(n, k)$ tane $S$ vardır. İki sınıf ayrıktır ve bütün $(k+1)$ elemanlı alt kümeleri kapsar. Bu yüzden toplama ilkesi $s(n+1, k+1) = s(n, k) + s(n, k+1)$ eşitliğini verir.
:::

::: lean thm:choose-counts-subsets
:::

F1 Bölüm 7 aynı olguyu $\{1, \dots, n\}$ kümesi için, sabit eleman olarak $n + 1$'i alarak ispatlamıştı. Yukarıdaki ispat her sonlu küme için işler ve bizim kullandığımız biçim budur. İspatın fikri, bir eleman sabitleyip bir alt kümenin onu içerip içermediğini sormaktır. Bu fikir binom özdeşlikleri için ilk araçtır. @fig:subset-layers bunu $n + 1 = 3$ ve $a = 3$ için gösterir. Üç tane 2 elemanlı alt kümeden biri gri yüzdedir ve 3'ü içermez. İkisi renkli yüzdedir ve 3'ü içerir. Böylece $\binom{3}{2} = \binom{2}{2} + \binom{2}{1}$ olur.

Şimdi üç olgu hemen çıkar. Birincisi, Bölüm 2'deki @thm:count-combinations şu eşitliği verir:
$$ \binom{n}{k} = \frac{n^{\underline{k}}}{k!} = \frac{n!}{k!\,(n-k)!} \qquad (0 \le k \le n) , $$ {#eq:bin-factorial-formula}
Bu, F1 Bölüm 7'deki faktöriyel formülünün tümevarım yerine sayımla yapılmış ikinci bir ispatıdır. İkincisi, $k > n$ için $n$ elemanlı bir kümenin $k$ elemanlı alt kümesi yoktur, bu yüzden $\binom{n}{k} = 0$ olur. Üçüncüsü, $n$ elemanlı bir kümenin alt kümeleri $0, 1, \dots, n$ büyüklüğündeki sınıflara ayrılır. Bu yüzden toplama ilkesi ve @thm:count-subsets, $n$. satırın toplamını verir.

::: corollary cor:bin-row-sum (Bir satırın toplamı)
Her $n \ge 0$ için,
$$ \sum_{k=0}^{n} \binom{n}{k} = 2^n . $$
:::

::: lean cor:bin-row-sum
:::

Böylece 4. satırın toplamı, girişte bulunduğu gibi 16'dır. Bu bölümdeki toplamlarda “bütün $k$” üzerinden değişen bir indis bütün tam sayılar üzerinden değişir ve $k < 0$ ile $k > n$ için $\binom{n}{k} = 0$ alırız. Bu anlaşmayla @eq:bin-pascal-rule Pascal kuralı bütün $k$ tam sayıları için geçerlidir ve birçok toplam sınır gerektirmez.

## Bir sayıyı okumanın üç yolu

$\binom{n}{k}$'nin her anlamı kendi ispat türünü önerir.

1. Bir sayım olarak $\binom{n}{k}$, $n$ elemanlı bir kümenin $k$ elemanlı alt kümelerinin sayısıdır. Ya da $k$ tane E adımı ve $n - k$ tane N adımı olan kafes yollarının sayısıdır (@prop:sel-lattice-paths). İki taraf aynı kümeyi sayıyorsa bir özdeşlik elde edilir.
2. Bir kural olarak $\binom{n}{k}$, Pascal üçgeninin bir elemanıdır. @eq:bin-pascal-rule ile $n$ üzerinden tümevarım yaparak bir özdeşlik elde edilir.
3. Bir katsayı olarak $\binom{n}{k}$, binom teoremine göre $(1 + x)^n$ ifadesinde $x^k$'nin katsayısıdır. Katsayıları karşılaştırınca ya da $x$ yerine bir değer koyunca bir özdeşlik elde edilir.

Üç okuma denktir, bu yüzden ispat seçimi bir zevk ve kavrayış meselesidir. Sayarak yapılan bir ispat çoğu zaman bir özdeşliğin neden doğru olduğunu söyler. Cebirle yapılan bir ispat çoğu zaman daha kısadır ve bir fikir gerektirmez. İyi bir alışkanlık ikisini de aramaktır.

::: example ex:bin-two-proofs (Bir özdeşlik, iki ispat)
$n \ge 1$ için $\binom{n}{2} + \binom{n+1}{2} = n^2$ olduğunu gösteriyoruz. Cebirle: $\frac{n(n-1)}{2} + \frac{(n+1)n}{2} = \frac{n(2n)}{2} = n^2$. Sayımla: $n^2$, $[n] \times [n]$ içindeki $(i, j)$ ikililerini sayar. $i < j$ olanlar $[n]$'nin 2 elemanlı alt kümeleridir ve bunlardan $\binom{n}{2}$ tane vardır. $i \ge j$ olanlar, $j < i + 1$ olduğu için $[n + 1]$'in $\{j, i + 1\}$ biçimindeki 2 elemanlı alt kümelerine karşılık gelir ve bu fonksiyon birebir örtendir. Bu yüzden onlardan $\binom{n+1}{2}$ tane vardır.
:::

Bir program, F1 Bölüm 7'deki gibi yalnızca toplamalarla, satırları kuralla kurar:

```go file=examples/D1/binomial/binomial.go region=pascal
rows := make([][]uint64, n+1)
for m := 0; m <= n; m++ {
    row := make([]uint64, m+1)
    row[0], row[m] = 1, 1
    for k := 1; k < m; k++ {
        row[k] = rows[m-1][k-1] + rows[m-1][k] // Pascal's rule
    }
    rows[m] = row
}
return rows
```

`examples/D1/binomial` içindeki testler, 60. satıra kadar her elemanı büyük tam sayılarla hesaplanan faktöriyel formülüyle karşılaştırır. Ayrıca her satırın simetrisini, $2^n$ satır toplamlarını ve sonraki iki kısmın özdeşliklerini kontrol ederler.

::: check chk:bin-meanings
1. $A = \{1, \dots, 5\}$ ve $a = 5$ alarak @thm:choose-counts-subsets ile $\binom{5}{2} = \binom{4}{1} + \binom{4}{2}$ eşitliğinin nedenini açıklayın.
2. $\{1, \dots, 10\}$ kümesinin kaç alt kümesi en çok 2 elemanlıdır?
3. $\binom{6}{2}$ sayısını üç yolla okuyun: alt küme sayısı olarak, yol sayısı olarak ve bir katsayı olarak.
:::
