---
title: Uyarlamalı kuadratür
source: content/C1-numerical-analysis/06-quadrature/07-qdr-adaptive.md
source_hash: "7484bd92"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f(x) = 1/((x - 0.3)^{2} + 10^{-4})$ fonksiyonunun $[0, 1]$ üzerinde $x = 0.3$ noktasında yüksekliği $10^{4}$, genişliği yaklaşık $0.01$ olan bir tepesi vardır. Başka her yerde pürüzsüz ve küçüktür. İntegrali $I \approx 309.4$'tür. $n = 256$ aralıklı bileşik Simpson'ın bağıl hatası $1.8 \cdot 10^{-4}$'tür ve $2.2 \cdot 10^{-8}$'e ulaşmak için $n = 512$ gerekir. Bu değerlerin çoğu $f$'nin neredeyse sabit olduğu yerlerde harcanır. İyi bir program tepeyi $f$'nin değerlerinden bulur ve küçük aralıkları yalnızca oraya koyar.

## İki kural bir hata kestirimi verir

$S_1$, genişliği $H$ olan bir $[a, b]$ aralığında Simpson kuralı olsun. $S_2$ de iki yarıdaki Simpson kurallarının toplamı olsun. @prop:qdr-interpolatory ve @sec:qdr-peano içindeki Simpson kuralının Peano çekirdeği gereğince şunu buluruz:
$$ I - S_1 = -\frac{H^{5}}{2880} f''''(\xi_1) , \qquad I - S_2 = -\frac{H^{5}}{2 \cdot 16 \cdot 2880} \bigl( f''''(\xi_2) + f''''(\xi_3) \bigr) . $$
$f''''$, $[a, b]$ üzerinde neredeyse sabitse ikinci hata birincinin yaklaşık $\frac{1}{16}$'sıdır. O zaman $S_2 - S_1 = (I - S_1) - (I - S_2) \approx 15 (I - S_2)$ olur, dolayısıyla şu kestirim elde edilir:
$$ I - S_2 \approx \frac{S_2 - S_1}{15} . $$ {#eq:qdr-adaptive-estimate}
Hesaplanmış iki sayının farkı, iyi olanın hatasını kestirir. Kestirimi $S_2$'ye eklemek bir Richardson ekstrapolasyonu adımıdır ve $S_2 + (S_2 - S_1)/15$ sonucu, beş nokta üzerinde Boole kuralıdır ve kesinlik derecesi 5'tir.

::: definition def:qdr-adaptive (Uyarlamalı kuadratür)
$\int_a^b f$ integralini, alt aralıklarda bir temel kural ve bir hata kestirimi uygulayarak ve yalnızca kestirimi çok büyük olan alt aralıkları bölerek verilen bir toleransa kadar hesaplayan yönteme **uyarlamalı kuadratür** (adaptive quadrature) denir. Alt aralıklar hesap sırasında $f$'nin değerlerinden seçilir.
:::

::: lean def:qdr-adaptive
:::

En basit biçim özyineleme ile böler. Her yarı toleransın yarısını alır.

::: algorithm alg:qdr-adaptive-simpson (Uyarlamalı Simpson)
1. $\mathrm{AS}(a, b, \mathit{tol})$ yordamı:
2. | $m \leftarrow (a + b)/2$, $S_1 \leftarrow$ $[a, b]$ üzerinde Simpson, $S_2 \leftarrow$ $[a, m]$ üzerinde Simpson artı $[m, b]$ üzerinde Simpson
3. | $\delta \leftarrow S_2 - S_1$
4. | $\lvert \delta \rvert \le 15 \, \mathit{tol}$ ise
5. | | $S_2 + \delta/15$ değerini döndürün
6. | değilse
7. | | $\mathrm{AS}(a, m, \mathit{tol}/2) + \mathrm{AS}(m, b, \mathit{tol}/2)$ değerini döndürün
:::

Go sürümü $f$'nin uçlardaki ve ortadaki değerlerini aşağıya aktarır. Böylece her çağrı yalnızca çeyrek noktalardaki iki yeni değeri hesaplar. 50'lik bir derinlik sınırı, integrallenemeyen fonksiyonlarda özyinelemeyi durdurur.

```go file=examples/C1/quad/quad.go region=adaptive-simpson
m := (a + b) / 2
lm, rm := f((a+m)/2), f((m+b)/2)
*calls += 2
left := (m - a) / 6 * (fa + 4*lm + fm)
right := (b - m) / 6 * (fm + 4*rm + fb)
diff := left + right - whole // about 15 times the error of left + right
if depth <= 0 || math.Abs(diff) <= 15*tol {
    return left + right + diff/15
}
return simpson(f, a, m, fa, lm, fm, left, tol/2, depth-1, calls) +
    simpson(f, m, b, fm, rm, fb, right, tol/2, depth-1, calls)
```

$k$ derinliğinde aralığın genişliği $(b - a)/2^{k}$, toleransı $\mathit{tol}/2^{k}$'dır. Bu yüzden kabul edilen her $J$ aralığının toleransı $\mathit{tol} \, \lvert J \rvert / (b - a)$'dır. @eq:qdr-adaptive-estimate kestirimlerinin her biri doğruysa, kabul edilen aralıkların hataları toplamda en çok $\mathit{tol}$ eder. Go testi bunu beş integral üzerinde kontrol eder.

Örnek: yukarıdaki tepe için $\mathit{tol} = 10^{-6} I$ ile program 84 aralıkta $f$'nin 337 değerini kullanır ve $6.5 \cdot 10^{-8}$ bağıl hata verir. @fig:qdr-adaptive aralıkları gösterir. En geniş aralık, en dar aralığın 512 katıdır.

::: figure fig:qdr-adaptive {fig=c1-qdr-adaptive width=0.9}
$[0, 1]$ üzerinde $f(x) = 1/((x - 0.3)^{2} + 10^{-4})$ için $10^{-6} I$ toleransıyla uyarlamalı Simpson. Eğri, logaritmik ölçekte $f$'dir ve altındaki çentikler kabul edilen 84 aralığın uçlarıdır. Çentikler $0.3$'teki tepenin yakınında sıkışır, uçlara yakın yerlerde birbirinden uzaktır.
:::

Örnek: $[0, 1]$ üzerinde $f(x) = \sqrt{x}$ için bileşik Simpson yalnızca $n^{-3/2}$ gibi yakınsar. $n = 16\,384$ için hata $3.9 \cdot 10^{-8}$'dir. $\mathit{tol} = 10^{-6}$ ile uyarlamalı Simpson 105 değerle $2.0 \cdot 10^{-8}$ hata verir. $\mathit{tol} = 10^{-10}$ ile 985 değerle $2.8 \cdot 10^{-14}$ hata verir. $[0, h]$ üzerinde @eq:qdr-adaptive-estimate kestirimi sabit bir çarpanla fazla küçüktür (@exr:qdr-adaptive-hand), ama oradaki aralıklar o kadar kısalır ki tolerans yine de sağlanır.

## Nerede başarısız olur

@eq:qdr-adaptive-estimate kestirimi, $f''''$'nin aralıkta neredeyse sabit olduğunu varsayar. Büyük bir aralıkta bu yanlış olabilir ve program çok erken durur.

Karşı örnek: $[0, 1]$ üzerinde $f(x) = e^{-10^{4}(x - 0.3)^{2}}$ alın. İntegrali $\sqrt{\pi}/100 \approx 0.0177$'dir. İlk çağrı, @fig:qdr-spike-miss içindeki gibi $0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$ beş noktasına bakar. Oradaki en büyük değer $f(\frac{1}{4}) = e^{-25} \approx 1.4 \cdot 10^{-11}$'dir. Bu yüzden $S_1$ ve $S_2$ ikisi de çok küçüktür ve birbirine uyar. Test hemen geçer ve program, $10^{-10}$'a kadar inen her tolerans için 5 değerden sonra $4.9 \cdot 10^{-12}$ döndürür. Cevap her basamakta yanlıştır.

::: figure fig:qdr-spike-miss {fig=c1-qdr-spike-miss width=0.8}
$[0, 1]$ üzerinde $e^{-10^{4}(x - 0.3)^{2}}$ fonksiyonu ve uyarlamalı Simpson'ın ilk baktığı beş nokta. Hiçbiri sivri tepenin yakınında değildir, bu yüzden program sıfır olan bir fonksiyon görür.
:::

$f$'nin yalnızca sonlu sayıda değerini kullanan hiçbir program bundan kaçınamaz. Bir kuralın herhangi bir $f$ üzerinde kullandığı noktalar verilmişse, $f$'ye bu noktalardan ikisinin arasına dar bir sivri tepe ekleyin. Kural aynı değerleri görür ve aynı sayıyı döndürür. Program, yanlış olabilecek bir kanıta dayanarak durmak zorundadır. İyi programlar daha çok başlangıç noktası ve global bir testle riski azaltır [@gander2000].

::: pitfall pit:qdr-adaptive-trust
Uyarlamalı bir programın hata kestirimi bir kestirimdir, bir sınır değildir. Toleransın altında döndürülen bir hata, kuralların yalnızca gördükleri noktalarda uyuştuğu anlamına gelir. Programı ihtiyaç duyduğunuz integrand sınıfında deneyin ve aralığı bilinen tepelerde, kırılma noktalarında ve tekil noktalarda bölün.
:::

## Gauss-Kronrod kuralları

Kütüphane programları Simpson yerine Gauss kurallarını kullanır, ama iki Gauss kuralı hiç düğüm paylaşmaz. Bu yüzden hata kestirimi iki kat değere mal olur. Kronrod'un fikri, $n$ Gauss düğümüne $n + 1$ düğüm eklemek ve bunları, $2n + 1$ ağırlığın hepsiyle birlikte, en yüksek derece için seçmektir. Yeni kuralın derecesi en az $3n + 1$'dir ve iki kuralın farkı Gauss kuralının hatasını kestirir. QUADPACK kütüphanesi 7 ve 15 düğümlü çifti kullanır ve bir aralık listesi tutar. Sıradaki adımda kestirimi en büyük olan aralığı böler ve kestirimlerin toplamı toleransın altına inince durur [@piessens1983].

## Tekil integrandlar

Bir uçtaki integrallenebilir tekillik, bu bölümdeki her kuralı yavaşlatır. Uyarlamalı programlar, yukarıdaki $\sqrt{x}$ örneğinde olduğu gibi, tekilliğin yakınında böler. Ama tekilliğin türü biliniyorsa, @fig:qdr-singular ile gösterildiği gibi bir değişken değiştirmesi daha ucuzdur. $x = t^{2}$ ile $\sqrt{x}$ integrali $\int_0^1 2t^{2} \, dt$ olur ve Simpson bunda kesindir.

## Çok boyut

Bir kare üzerindeki çift katlı integral bir çarpım kuralıyla hesaplanabilir: $\sum_i w_i g(x_i)$, $[0, 1]$ üzerinde $m$ düğümlü bir kural ise
$$ \int_0^1 \!\! \int_0^1 f(x, y) \, dx \, dy \approx \sum_{i = 1}^{m} \sum_{j = 1}^{m} w_i w_j f(x_i, y_j) $$
$m^{2}$ değer kullanır. $d$ boyutunda çarpım kuralı $m^{d}$ değer kullanır. Birim küp üzerinde $e^{x_1 + \dots + x_d}$ için $m = 5$ ile çarpım Gauss kuralının $d \le 10$ için bağıl hatası $10^{-11}$'in altındadır. Bunun için 10 boyutta yaklaşık $10^{7}$ değer gerekir (@fig:qdr-dimension).

::: figure fig:qdr-dimension {fig=c1-qdr-dimension width=0.85}
Her yönde $m = 3, 5, 10$ düğümlü bir çarpım kuralının $m^{d}$ düğüm sayısı, $d$ boyutuna karşı, logaritmik ölçekte. $10^{9}$'daki kesikli çizgi, yaklaşık olarak bir bilgisayarın birkaç saniyede verdiği değer sayısıdır.
:::

Buna boyutun laneti denir. Toplam $N$ değerle, bir boyutta hatası $O(m^{-p})$ olan bir kuralda $m = N^{1/d}$ olur ve hata $O(N^{-p/d})$ olur. Monte Carlo yöntemleri $f$'nin ortalamasını $N$ rastgele noktada alır ve hataları her boyutta $N^{-1/2}$ gibi azalır. Bunlar C13 cildinin, Monte Carlo Yöntemleri'nin konusudur.

::: check chk:qdr-adaptive
1. $[0, 1]$ üzerinde Simpson $S_1 = 0.75$ verir ve iki yarı $S_2 = 0.74$ verir. $S_2$'nin hatasını kestirin ve iyileştirilmiş değeri yazın.
2. @alg:qdr-adaptive-simpson neden her yarıya $\mathit{tol}/2$ aktarır?
3. $[0, 1]$ üzerinde, sıfır olmayan ve uyarlamalı Simpson'ın ilk çağrısının yalnızca sıfırlar gördüğü bir fonksiyon verin.
4. 12 boyutlu uzayda her yönde 5 düğümlü bir çarpım Gauss kuralı kullanılıyor. $f$'nin kaç değeri gerekir?
:::
