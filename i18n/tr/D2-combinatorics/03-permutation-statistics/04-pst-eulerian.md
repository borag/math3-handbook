---
title: Euleryen sayılar
source: content/D2-combinatorics/03-permutation-statistics/04-pst-eulerian.md
source_hash: "a5ecc2f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İniş sayısının dağılımı inversiyonlarınkiyle aynı değildir. Bu dağılımın sayıları yeni bir üçgen oluşturur; Euler bu üçgenle 1755'te $\sum_k k^n x^k$ serisini toplarken karşılaştı. Bu kısım permütasyonları iniş sayılarına göre sayar, üçgenin indirgeme bağıntısını ispatlar ve Worpitzky ile Euler'in iki özdeşliğini kelimelerin tek bir sayımıyla ispatlar.

## Üçgen

::: definition def:pst-eulerian-number (Euleryen sayı)
$1 \le k \le n$ için $\operatorname{des}(w) = k - 1$ olan $w \in S_n$ permütasyonlarının sayısına $A(n, k)$ **Euleryen sayı**sı (Eulerian number) denir. [Euleryen polinom]{.idx}, $A_n(x) = \sum_{k=1}^{n} A(n, k) \, x^k$ polinomudur.
:::

::: lean def:pst-eulerian-number
:::

Yani $A_n(x) = \sum_{w \in S_n} x^{\operatorname{des}(w) + 1}$ olur; bu, $\operatorname{des} + 1$ istatistiğinin üreteç polinomudur. Bir birimlik kaydırma aşağıdaki özdeşlikleri daha sade yapar. Knuth'u izliyoruz [@knuth1998, Kısım 5.1.3]; başka kitaplar $\operatorname{des}(w) = k$ ile sayar ve indisi kaydırır. $n = 3$ için $123$ permütasyonunun hiç inişi yoktur, $132$, $213$, $231$ ve $312$ permütasyonlarının birer inişi, $321$ permütasyonunun iki inişi vardır. Böylece $A(3, 1) = 1$, $A(3, 2) = 4$, $A(3, 3) = 1$ olur.

::: proposition prop:pst-eulerian-recurrence (Euleryen sayılar için indirgeme bağıntısı) {lean="none: insertion bijection on descents, long"}
$A(1, 1) = 1$ olur ve $n \ge 2$ ile $1 \le k \le n$ için şu bağıntı geçerlidir:
$$ A(n, k) = k \, A(n - 1, k) + (n - k + 1) \, A(n - 1, k - 1) , $$ {#eq:pst-eulerian-rec}
burada $A(n - 1, 0) = A(n - 1, n) = 0$ alınır. Ayrıca $A(n, k) = A(n, n + 1 - k)$ olur.
:::

::: proof
@thm:pst-macmahon ispatındaki gibi $n$'yi bir $v \in S_{n-1}$ permütasyonuna ekleyin. Dört tür boşluk $\operatorname{des}$ değerini şöyle değiştirir. Sondaki boşluk ve bir inişten sonraki $\operatorname{des}(v)$ boşluk iniş sayısını korur: bir $v_i > v_{i+1}$ inişinde $v_i < n > v_{i+1}$ sonucu bir inişin yerine başka bir iniş koyar. Baştaki boşluk ve bir çıkıştan sonraki boşluklar bir iniş ekler. Böylece $k - 1$ inişli bir $v$, $k - 1$ inişli $k$ permütasyon verir. $k - 2$ inişli bir $v$'nin $n - 2 - (k - 2) = n - k$ çıkışı vardır, bu yüzden bu $v$, $k - 1$ inişli $n - k + 1$ permütasyon verir. Bu, @eq:pst-eulerian-rec bağıntısıdır.

Simetri için: $w \mapsto (n + 1 - w_1) \cdots (n + 1 - w_n)$ [tümleyen]{.idx} dönüşümü her inişi bir çıkışa, her çıkışı bir inişe çevirir. Dolayısıyla bu dönüşüm, $k - 1$ inişli permütasyonlardan $n - k$ inişli permütasyonlara bir eşlemedir.
:::

@fig:pst-eulerian-triangle içindeki resim, üçgeni $n = 7$'ye kadar, aynı biçimdeki Pascal üçgeninin yanında gösterir. İkisinin de satırları simetriktir. Pascal üçgeninin satır toplamları $2^{n-1}$, Euler'inkiler $n!$'dir. Pascal'ın kuralı üstteki iki sayıyı toplar. Euler'in kuralı ise bu sayıları her türden boşlukların sayıları olan $k$ ve $n - k + 1$ ile ağırlıklandırır.

::: figure fig:pst-eulerian-triangle {fig=d2-pst-eulerian-triangle width=1.0}
Solda Pascal üçgeni, $n$ satırında $\binom{n-1}{k-1}$. Sağda Euleryen üçgen, $n$ satırında $A(n, k)$. Renkli elemanlar $n = 5$, $k = 3$ için @eq:pst-eulerian-rec bağıntısını gösterir: $66 = 3 \cdot 11 + 3 \cdot 11$.
:::

## Worpitzky özdeşliği

::: theorem thm:pst-worpitzky (Worpitzky özdeşliği) {lean="none: rests on the Eulerian recurrence or barred permutations"}
Her $n \ge 1$ için $x$ değişkenli polinomlar olarak şu eşitlik vardır:
$$ x^n = \sum_{k=1}^{n} A(n, k) \binom{x + k - 1}{n} . $$ {#eq:pst-worpitzky}
:::

::: proof
İki taraf da $x$ değişkenli, derecesi en çok $n$ olan polinomlardır, bu yüzden özdeşliği pozitif tam sayı $x$ değerleri için ispatlamak yeter. O zaman $x^n$, harfleri $[x]$ kümesinde olan $f = f(1) f(2) \cdots f(n)$ kelimelerini sayar. Bu kelimeleri bir permütasyona göre sınıflara ayırırız.

Bir $f$ kelimesi için $w(f)$, $1, \dots, n$ yerlerini harflerinin sırasıyla, eşit harfleri olan yerleri artan sırada dizen permütasyon olsun. Böylece $f(w_1) \le f(w_2) \le \dots \le f(w_n)$ olur. $w_i > w_{i+1}$ bir iniş ise $f(w_i)$ ve $f(w_{i+1})$ harfleri eşit olamaz, çünkü eşit harflerin yerleri sırasını korur. Böylece şu koşullar sağlanır:
$$ f(w_1) \le f(w_2) \le \dots \le f(w_n), \quad \text{ve } f(w_i) < f(w_{i+1}) \text{, şu permütasyonun her } i \text{ inişi için: } w . $$ {#eq:pst-compatible}
Tersine, her $w$ permütasyonu için, $[x]$ içinde $w$'nin inişlerinde $a_i < a_{i+1}$ olan her $a_1 \le \dots \le a_n$ dizisi tek bir kelime verir: $f(w_i) = a_i$; bu kelime için $w(f) = w$ olur.

$d$ inişli bir $w$ sabitleyin. $a_i$'den $w$'nin $i$ yerinden önceki inişlerinin sayısını çıkarın. Bu, @eq:pst-compatible dizilerini $1 \le b_1 \le \dots \le b_n \le x - d$ dizilerine çevirir ve tersi de geçerlidir. @thm:stars-and-bars gereğince bunlar, $[x - d]$ kümesinin $n$ büyüklüğündeki çoklu kümeleri olarak $\binom{x - d + n - 1}{n}$ tanedir ve $x \le d$ olduğunda bu binom katsayısı 0'dır. Böylece şu eşitlik vardır:
$$ x^n = \sum_{w \in S_n} \binom{x - \operatorname{des}(w) + n - 1}{n} = \sum_{k=1}^{n} A(n, k) \binom{x + n - k}{n} . $$
$k$ yerine $n + 1 - k$ yazın ve @prop:pst-eulerian-recurrence önermesindeki $A(n, n + 1 - k) = A(n, k)$ eşitliğini kullanın.
:::

@fig:pst-worpitzky içindeki resim bu sayımı gösterir. $n = 2$ ve $x = 4$ için 16 kelime, $f(1) \le f(2)$ olan 10 kelimeye ve $f(1) > f(2)$ olan 6 kelimeye ayrılır ve $16 = \binom{5}{2} + \binom{4}{2}$ olur. $n = 3$ ve $x = 3$ için $27 = 1 \cdot \binom{5}{3} + 4 \cdot \binom{4}{3} + 1 \cdot \binom{3}{3}$ olur. Geometrik olarak $[0, 1]^n$ küpü, koordinatların her sıralanışı için bir tane olmak üzere $t_{w_1} \le \dots \le t_{w_n}$ biçimindeki $n!$ simplekse ayrılır. Worpitzky özdeşliği, $[x]^n$ küpünün kafes noktalarını simpleks simpleks, inişlerdeki yüzler çıkarılmış olarak sayar.

::: figure fig:pst-worpitzky {fig=d2-pst-worpitzky width=1.0}
Nokta olarak çizilmiş $f \colon [n] \to [x]$ kelimeleri, $w(f)$ permütasyonlarının iniş sayısına göre renklendirilmiştir: 0 için dolu, 1 için içi boş, 2 için büyük nokta. Solda $n = 2$, $x = 4$: $10 + 6 = 16$. Sağda $n = 3$, $x = 3$: $10 + 16 + 1 = 27$.
:::

## Euler'in serisi

::: theorem thm:pst-eulerian-gf (Kuvvetler serisi) {lean="none: rests on Worpitzky"}
Her $n \ge 1$ için formal kuvvet serileri olarak şu eşitlik vardır:
$$ \sum_{m \ge 0} m^n x^m = \frac{A_n(x)}{(1 - x)^{n+1}} . $$ {#eq:pst-eulerian-gf}
:::

::: proof
@eq:pst-worpitzky özdeşliğinde $x = m$ alınırsa şu elde edilir:
$$ \sum_{m \ge 0} m^n x^m = \sum_{k=1}^{n} A(n, k) \sum_{m \ge 0} \binom{m + k - 1}{n} x^m . $$
$j = m + k - 1$ koyun. $j < n$ için $\binom{j}{n} = 0$ ve $k - 1 < n$ olduğundan iç toplam $x^{1-k} \sum_{j \ge n} \binom{j}{n} x^j$ olur. @prop:gf-negative-powers gereğince $\sum_{j \ge n} \binom{j}{n} x^j = x^n / (1 - x)^{n+1}$ olur. Böylece iç toplam $x^{n+1-k} / (1 - x)^{n+1}$ olur ve şu eşitlik vardır:
$$ \sum_{m \ge 0} m^n x^m = \frac{1}{(1 - x)^{n+1}} \sum_{k=1}^{n} A(n, k) \, x^{n+1-k} . $$
$A(n, k) = A(n, n + 1 - k)$ simetrisi gereğince son toplam $A_n(x)$ olur.
:::

$n = 1$ için bu, $\sum_m m x^m = x/(1 - x)^2$, $n = 2$ için $\sum_m m^2 x^m = (x + x^2)/(1 - x)^3$ eşitliğidir. Euler payları bu biçimde buldu [@euler1755]. `TestEulerian` testi, @eq:pst-eulerian-rec bağıntısını $n \le 9$ için iniş sayımıyla, @eq:pst-worpitzky ve @eq:pst-eulerian-gf bağıntılarını ise $n \le 12$ için `examples/D2/poly` içindeki polinomlarla kontrol eder.

::: check chk:pst-eulerian
1. Euleryen üçgenin 5 numaralı satırını, $1, 11, 11, 1$ olan 4 numaralı satırdan @eq:pst-eulerian-rec bağıntısıyla hesaplayın.
2. @eq:pst-worpitzky özdeşliğini $n = 3$ ve $x = 2$ için kontrol edin.
:::
