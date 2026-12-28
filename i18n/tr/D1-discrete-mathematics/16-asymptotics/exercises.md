---
title: Alıştırmalar
source: content/D1-discrete-mathematics/16-asymptotics/exercises.md
source_hash: "9c7768b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:asy-order {level=1}
Aşağıdaki fonksiyonları büyüme hızına göre en yavaştan en hızlıya doğru sıralayın. Her adımı @prop:growth-hierarchy ve @thm:big-o-rules ile gerekçelendirin.
$$ n \log_2 n, \quad 10^6 n, \quad 2^{n/2}, \quad (\log_2 n)^{10}, \quad n^{3/2}, \quad 3^n, \quad \frac{n^2}{\log_2 n}, \quad n! $$
:::

::: exercise exr:asy-constants {level=1}
Her ifadeyi açık $C$ (ya da $c$) ve $n_0$ sabitleriyle ispatlayın.

1. $5n^3 - 2n^2 + 100 = O(n^3)$.
2. $n^2 - 10 n = \Omega(n^2)$.
3. $\sqrt{n} + \log_2 n = O(\sqrt{n})$. (Önce $n \ge 64$ için $\log_2 n \le \sqrt{n}$ olduğunu gösterin.)
4. $(n + 1)^5 = \Theta(n^5)$.
5. $2^{n+10} = O(2^n)$ ama $4^n$, $O(2^n)$ değildir.
:::

::: exercise exr:asy-count-loops {level=1}
Her programın en içteki satırından kaç kez geçildiğini $n$'nin bir fonksiyonu olarak tam olarak sayın ve sonucu $\Theta$ ile verin.

```text
(a) for i = 1, ..., n:
        for j = 1, ..., i:
            for k = 1, ..., j:
                count
(b) m = n
    while m > 1:
        m = floor(m / 2)
        count
(c) for i = 1, ..., n:
        j = 1
        while j < i:
            j = 2 * j
            count
```

\(c) için $O(n \log n)$ sınırı yeterlidir; sonra bunun aynı zamanda $\Omega(n \log n)$ olduğunu gösterin.
:::

::: exercise exr:asy-dijkstra-run {level=1}
Köşeleri $s, a, b, c, d$ olan ve ağırlıkları $w(sa) = 7$, $w(sb) = 2$, $w(sc) = 6$, $w(ab) = 3$, $w(bc) = 4$, $w(ad) = 2$, $w(cd) = 5$ olan çizgede Dijkstra algoritmasını $s$ köşesinden çalıştırın. Köşeleri bitirildikleri sırayla, her biri için $D$ ve $P$ değerleriyle birlikte yazın ve en kısa yolların ağacını çizin.
:::

::: exercise exr:asy-big-o-rules {level=1}
@thm:big-o-rules teoremini @def:big-o tanımından ispatlayın. $f_1$ için $C_1, n_1$ sabitlerinden, $f_2$ için $C_2, n_2$ sabitlerinden başlayın ve $N = \max(n_1, n_2)$ alın. Kural 1'de $|a|$ sabiti neden her zaman yeterli değildir?
:::

::: exercise exr:asy-binary-cost {level=2}
$R(n)$, uzunluğu $n$ olan sıralı bir listede ikili aramanın yaptığı en büyük tur sayısı olsun.

1. $x < a_0$ olan bir $x$ sayısı için yapılan aramanın tam olarak $\lfloor \log_2 n \rfloor + 1$ tur sürdüğünü gösterin. Yani $R(n) = \lfloor \log_2 n \rfloor + 1$ olur ve @prop:asy-binary-search önermesindeki sınır kesindir.
2. $n = 2^k - 1$ olsun. Listede olmayan bir sayı için yapılan her aramanın tam olarak $k$ tur sürdüğünü gösterin.
3. $n = 16$ için, bütün elemanlardan büyük bir $x$ sayısının aranması kaç tur sürer? İki tarafın neden farklı davrandığını açıklayın.
:::

::: exercise exr:asy-insertion-invariant {level=2}
Sabit bir $i$ için eklemeli sıralamanın geçişini düşünün ve $b_0 \le b_1 \le \dots \le b_{i-1}$, geçişten önceki $a_0, \dots, a_{i-1}$ değerleri olsun. Satır 3 ve 4'teki iç döngünün şu değişmezi olduğunu ispatlayın: satır 3'teki her testten önce,

- $a_0, \dots, a_{j-1}$ değerleri $b_0, \dots, b_{j-1}$'dir,
- $a_{j+1}, \dots, a_i$ değerleri $b_j, \dots, b_{i-1}$'dir ve bunların her biri $x$'ten büyüktür.

Döngü durduğunda $a_0, \dots, a_{j-1}$ değerlerinin hepsinin en çok $x$ olduğu ve satır 5'in $a_0, \dots, a_i$ değerlerini sıralı yaptığı sonucunu çıkarın. İç döngü neden durur?
:::

::: exercise exr:asy-merge-proof {level=2}
@lem:asy-merge lemmasını ispatlayın. Döngünün şu değişmezi koruduğunu gösterin: çıktı sıralıdır ve son elemanı en çok $x_i$ ($i < p$ ise) ve en çok $y_j$'dir ($j < q$ ise). Sonra karşılaştırmaları sayın.
:::

::: exercise exr:asy-merge-count {level=2}
1. Uzunlukları $p$ ve $q$ olan sıralı listeleri birleştirmenin en az $\min(p, q)$ karşılaştırma gerektirdiğini gösterin ve tam olarak $\min(p, q)$ karşılaştırma gerektiren listeler bulun.
2. Birleştirmeli sıralamanın, uzunluğu $n = 2^k$ olan her listede en az $\frac{n}{2} \log_2 n$ karşılaştırma yaptığı sonucunu çıkarın. Yani karşılaştırma sayısı yalnızca en kötü durumda değil, her girdi için $\Theta(n \log n)$'dir.
3. Birleştirmeli sıralamanın 5 karşılaştırma yaptığı uzunluğu 4 olan bir liste ve 4 karşılaştırma yaptığı bir liste bulun.
:::

::: exercise exr:asy-harmonic {level=2}
1. Her terimi $1/(2n)$ ve $1/n$ ile karşılaştırarak $n \ge 1$ için $\frac{1}{2} \le H_{2n} - H_n \le 1$ olduğunu gösterin.
2. @prop:harmonic-log önermesini kullanarak $n \ge 22\,026$ için $H_n \ge 10$ olduğunu ve $n \le 8103$ için $H_n < 10$ olduğunu gösterin. $e^9 \approx 8103.1$ ve $e^{10} \approx 22\,026.5$ değerlerini kullanın.
3. Bir program `for k = 1, ..., n: for j = k, 2k, 3k, ... up to n: count` çalıştırıyor. Sayımın $\sum_{k=1}^{n} \lfloor n/k \rfloor$ olduğunu ve bunun $\Theta(n \log n)$ olduğunu gösterin.
:::

::: exercise exr:asy-master-apply {level=2}
Her indirgeme bağıntısını, $n$, $b$'nin bir kuvveti olmak üzere @thm:master-theorem ile çözün ya da teoremin neden uygulanamadığını açıklayın.

1. $T(n) = 3 T(n/3) + n$.
2. $T(n) = 2 T(n/4) + 1$.
3. $T(n) = 2 T(n/4) + \sqrt{n}$.
4. $T(n) = 16 T(n/4) + n$.
5. $T(n) = 2 T(n/2) + n^3$.
6. $T(n) = T(n - 1) + n$.

Madde 3 için $d = 1/2$ üssü bir tam sayı değildir; teoremin ispatının yine de işlediğini kontrol edin.
:::

::: exercise exr:asy-dijkstra-negative {level=2}
1. @pit:asy-negative-weights içindeki çizgede her ağırlığa 2 ekleyin, böylece hiçbir ağırlık negatif olmaz. Yeni çizgede $s$ köşesinden en kısa yolları bulun. Bunlar eski çizgede de en kısa yollar mıdır?
2. Bütün ağırlıklara aynı sabiti eklemenin, bütün ağırlıklar pozitif olsa bile $s$ köşesinden $t$ köşesine giden en kısa yolun hangisi olduğunu değiştirebileceğini bir örnekle gösterin.
3. Dijkstra algoritmasının köşeleri uzaklıklarının sırasıyla bitirdiğini gösterin: $u$, $v$'den önce bitirilirse $d_w(s, u) \le d_w(s, v)$ olur.
:::

::: exercise exr:asy-growth-proof {level=2}
@prop:growth-hierarchy önermesini ispatlayın.

1. $c = 1 + h$ yazın ($h > 0$) ve $c^n$'i binom açılımının $\binom{n}{k+1} h^{k+1}$ terimiyle alttan sınırlayın.
2. $m \ge 2c$ olan bir tam sayı için $c^n / n!$ ile $(1/2)^{n-m}$'yi karşılaştırın.
3. $m = \lfloor \log_2 n \rfloor$ alın ve madde 1'i $c = 2$ ile kullanın.

Sonra listedeki her fonksiyonun kendinden öncekinden daha hızlı büyüdüğünü gösterin.
:::

::: exercise exr:asy-master-all-n {level=2}
@cor:asy-master-all-n sonucunu ispatlayın. $g$, sonucun fonksiyonu olsun ve $g(bn) \le M g(n)$ eşitsizliğini bütün $n \ge b$ için sağlayan bir $M$ sabiti bulun. Sonra $b^k \le n < b^{k+1}$ olmak üzere $T(n)$'i $T(b^k)$ ve $T(b^{k+1})$ ile karşılaştırın.
:::

::: exercise exr:asy-dijkstra-invariant {level=2}
@thm:dijkstra-correct teoreminin ispatını tamamlayın.

1. $u$ köşesinin $F$ kümesine eklendiği turdan sonra (I3) değişmezinin doğru olduğunu gösterin. $s$ köşesinden $v$ köşesine giden en kısa bir $(F \cup \{u\})$-yürüyüşü $W$ alın ve $W$ üzerinde $v$'den önceki köşeye bakın.
2. Döngü durduğunda her $v$ köşesi için $D(v) = d_w(s, v)$ olduğunu ve $v$'den $P$ boyunca geriye giden yürüyüşün $s$'ye ulaştığını ve en kısa bir yol verdiğini gösterin.
:::

::: exercise exr:asy-timing {level=2 compute=true}
`examples/D1/sorting` içindeki `TestTiming` testi, iki sıralamanın süresini rastgele listelerde ölçer. Bilgisayarınızda `go test -run TestTiming -v ./D1/sorting` ile çalıştırın.

1. Süreleri kaydedin ve üsleri `FitExponent` ile uydurun. Bunları @fig:timing-plot içindeki 2.09 ve 0.98 eğimleriyle karşılaştırın.
2. Eklemeli sıralamanın $n = 128\,000$ için bulduğunuz süresinden, $n^2$ büyümesiyle $n = 10^6$ için süresini tahmin edin. Sonra ölçün. Bizim sunucumuzda bu 6 dakika 54 saniye sürdü. Tahmin ile ölçüm arasında bir farka ne yol açabilir?
3. Girdiyi artan sıralı bir listeyle ve azalan sıralı bir listeyle değiştirin ve iki sıralamanın süresini yeniden ölçün. Sonuçları @prop:asy-insertion-cost ile açıklayın.
:::

::: exercise exr:asy-lean {level=2 lean=true}
Lean kütüphanesi, listelerde birleştirmeli sıralamayı `List.mergeSort` olarak tanımlar; bu fonksiyon bir liste ve bir karşılaştırma fonksiyonu `le : α → α → Bool` alır. Doğal sayılar üzerinde birleştirmeli sıralamanın bir listeyi sıraladığını ve elemanlarını koruduğunu ispatlayın:

```lean
example (l : List ℕ) :
    (l.mergeSort fun x y => decide (x ≤ y)).SortedLE ∧
    (l.mergeSort fun x y => decide (x ≤ y)).Perm l := by
  sorry
```

`List.sortedLE_mergeSort` ve `List.mergeSort_perm` kullanın. Sonra `#eval [5, 2, 4, 6, 1, 3].mergeSort (fun x y => decide (x ≤ y))` ifadesini değerlendirin. Kütüphanenin iki olgusundan her biri @thm:merge-sort-correct teoreminin hangi kısmını ifade eder?
:::

::: lean exr:asy-lean
:::

::: exercise exr:asy-master-general {level=3}
$a \ge 1$ ve $b \ge 2$ tam sayı, $d \ge 0$ gerçek sayı olsun. $T(1) \ge 0$ olsun ve $b$'nin kuvveti olan $n$ değerleri için $T(n) = a \, T(n/b) + f(n)$ olsun; burada her $n \ge 1$ için $c_1 n^d \le f(n) \le c_2 n^d$ ve $0 < c_1 \le c_2$ sabitlerdir. @thm:master-theorem teoreminin üç sonucunun yine geçerli olduğunu ispatlayın. ($T$'yi, $f$ yerine $c_1 n^d$ ve $c_2 n^d$ konan indirgeme bağıntılarının $T_1$ ve $T_2$ çözümleriyle karşılaştırın.)
:::

::: exercise exr:asy-sorting-average {level=3}
1. Bir ikili ağacın $N \ge 1$ yaprağı olsun ve $S$, yapraklarının derinliklerinin toplamı olsun. $S \ge N \log_2 N$ olduğunu ispatlayın. (Ağacın köşe sayısı üzerinde tümevarım kullanın. Kökün altındaki alt ağaçların $N_1$ ve $N_2$ yaprağı varsa $S = S_1 + S_2 + N$ olur. $0 < x < N$ için $x \log_2 x + (N - x) \log_2 (N - x) \ge N \log_2 (N/2)$ olduğunu kullanın; bu, $x \log_2 x$ fonksiyonunun dışbükeyliğinden gelir.)
2. Her karşılaştırmalı sıralamanın, $n$ farklı sayının $n!$ sıralaması üzerinden ortalama olarak en az $\log_2 n!$ karşılaştırma, yani ortalama olarak $\Omega(n \log n)$ karşılaştırma yaptığı sonucunu çıkarın.
3. $n = 3$ için sınır $\log_2 6 \approx 2.58$'dir. @fig:decision-tree kullanarak eklemeli sıralamanın 6 sıralama üzerindeki ortalama karşılaştırma sayısını bulun.
:::

::: exercise exr:asy-akra-bazzi {level=4}
Akra ve Bazzi teoremi [@akra1998], farklı büyüklükte parçalar içeren indirgeme bağıntılarını çözer. Basit bir biçimde: $a_i > 0$, $0 < b_i < 1$ ve $g(n) = \Theta(n^d)$, $d \ge 0$ olmak üzere, uygun yuvarlama ve başlangıç değerleriyle $T(n) = \sum_{i=1}^{k} a_i \, T(b_i n) + g(n)$ olsun. $p$, $\sum_i a_i b_i^p = 1$ koşulunu sağlayan gerçek sayı olsun. O zaman şu doğrudur:
$$ T(n) = \Theta\Bigl( n^p \Bigl( 1 + \int_1^n \frac{g(u)}{u^{p+1}} \, du \Bigr) \Bigr) . $$

1. $k = 1$, $a_1 = a$ ve $b_1 = 1/b$ için ana teoremin bunun özel bir durumu olduğunu gösterin: üç durumda $p$'yi ve integrali hesaplayın.
2. Teoremi $T(n) = T(n/3) + T(2n/3) + n$ bağıntısına uygulayın. $p = 1$ olduğunu gösterin ve $T(n) = \Theta(n \log n)$ sonucunu çıkarın.
3. Teoremi kullanmadan, bu indirgeme bağıntısının $T(1) = T(2) = 1$ olmak üzere $T(n) = T(\lfloor n/3 \rfloor) + T(n - \lfloor n/3 \rfloor) + n$ sürümü için $T(n) = O(n \log n)$ olduğunu güçlü tümevarımla ispatlayın. $n \ge 2$ için $T(n) \le C n \log_2 n$ sınırını deneyin. Bunu $n \le 7$ için doğrudan kontrol edin, $n \ge 8$ için $\lfloor n/3 \rfloor \ge 2$ ve $n - \lfloor n/3 \rfloor \le 3n/4$ eşitsizliklerini kullanın. $C$'nin hangi değerleri işe yarar?
4. $T(n)$ çağrılarının ağacını 3 derinliğine kadar, her düzeyin işiyle birlikte çizin. Her düzey neden en çok $n$ iş yapar ve neden yaklaşık $\log_{3/2} n$ düzey vardır?
:::

## Konuşalım

- @sec:comparing-growth içindeki tablo, $n = 100$ için $2^n$ adımın hiçbir makinede işe yaramadığını gösteriyor. Daha hızlı bir bilgisayarın mı yoksa daha iyi bir algoritmanın mı daha çok yardımcı olduğunu, eklemeli sıralama ve birleştirmeli sıralama örnekleriyle tartışın.
- En kötü durum bir güvencedir ama çoğu girdi en kötü durum değildir. Ortalama durumun ne zaman daha iyi bir ölçü olduğunu ve neden girdiler üzerinde bir olasılık gerektirdiğini tartışın.
- Çoğu araştırmacı P'nin NP'ye eşit olmadığına inanır ama bunu kimse ispatlayamamıştır. Bir matematik alanının bir sanıyı çalışma varsayımı olarak kabul etmesinin ne anlama geldiğini ve sanı yanlış çıkarsa nelerin değişebileceğini tartışın.
