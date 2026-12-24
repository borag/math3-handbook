---
title: "Hamilton ilkesi"
source: content/C8-classical-mechanics/03-variational-principles/04-varp-hamilton.md
source_hash: "d65566ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(Q, L)$, Bölüm 2'deki gibi bir Lagranjiyen sistem olsun; $L$, $TQ$ üzerinde, zamana bağlı olduğunda ise $TQ \times J$ üzerinde pürüzsüz olsun. Hareketleri, her haritada Lagrange denklemlerini sağlayan eğrilerdir. Şimdi onları hiçbir harita kullanmadan betimliyoruz [@arnold1989, §13], [@marsdenratiu1999, Bölüm 8].

## Etki

::: definition def:varp-action (Etki fonksiyoneli)
$(Q, L)$'nin **etki fonksiyoneli** (action functional), her pürüzsüz $\gamma \colon [a, b] \to Q$ eğrisine şu sayıyı verir:
$$ S(\gamma) = \int_a^b L(\gamma(t), \gamma'(t), t) \, dt , $$ {#eq:varp-action}
Bu sayıya eğrinin etkisi denir. $\gamma$'nın uçları sabit bir varyasyonu, $\gamma_0 = \gamma$, $\gamma_s(a) = \gamma(a)$ ve $\gamma_s(b) = \gamma(b)$ olan pürüzsüz bir $(-\varepsilon, \varepsilon) \times [a, b] \to Q$, $(s, t) \mapsto \gamma_s(t)$ dönüşümüdür. Bunların her biri için $S(\gamma_s)$'nin $s = 0$'daki türevi $0$ ise $\gamma$ eğrisi $S$ için durağandır.
:::

::: lean def:varp-action
:::

Doğal bir sistem için $L = T - U$'dur. Etki, toplam enerjinin değil, kinetik enerji eksi potansiyel enerjinin integralidir. Uçlar ile $a$, $b$ anları sabit kalır ve oynatılan eğrilerin enerjisi $\gamma$'nınki olmak zorunda değildir.

::: theorem thm:varp-hamilton-principle (Hamilton ilkesi) {lean="none: the proof joins variations in several charts along one curve on a manifold, which is not done in Lean"}
Pürüzsüz bir $\gamma \colon [a, b] \to Q$ eğrisi, ancak ve ancak etki için durağansa $(Q, L)$'nin bir hareketidir.
:::

Bu, **Hamilton ilkesi**dir (Hamilton's principle). Bir harita eğrinin tamamını içerdiğinde bu, @thm:varp-euler-lagrange teoremidir. Genel ispat $[a, b]$'yi parçalara böler ve onu @exr:varp-hamilton-principle alıştırmasında yapacaksınız. İfadede hiçbir haritanın adı geçmez. Demek ki Lagrange denklemlerini bir harita ailesinde sağlayan bir eğri, onları her haritada sağlar. Bu, @thm:lagm-coordinate-free teoreminin ikinci bir ispatıdır.

## Durağan, en küçük demek değildir

$x'' = -x$ osilatörü için Lagranjiyen $L = \frac12 v^2 - \frac12 x^2$'dir. $x$, $[0, T]$ üzerinde bir hareket olsun ve $h$, $h(0) = h(T) = 0$ olmak üzere $C^1$ sınıfından olsun. Kareyi açın ve $x'h'$'nün integralini kısmi integrasyonla alın:
$$ S(x + h) = S(x) + \int_0^T (x'h' - xh) \, dt + \tfrac12 I(h) = S(x) + \tfrac12 I(h) , \qquad I(h) = \int_0^T (h'^2 - h^2) \, dt . $$ {#eq:varp-second-variation}
Demek ki $x$'in etkisinin en küçük olup olmadığına $I$'nın işareti karar verir.

::: proposition prop:varp-short-minimum (Kısa ve uzun süreler için osilatör)
$h$, $[0, T]$ üzerinde $h(0) = h(T) = 0$ olan $C^1$ fonksiyonlarını dolaşsın.

1. $T < \pi$ ise $I(h) \ge (1 - T^2/\pi^2)\int_0^T h'^2 \, dt$'dir ve $h \ne 0$ için $I(h) > 0$'dır. Etkisi en küçük olan biricik eğri harekettir.
2. $T = \pi$ ise $I(h) \ge 0$'dır; eşitlik tam olarak $h = c\sin t$ için sağlanır.
3. $T > \pi$ ise $I$ negatif değerler de pozitif değerler de alır. Hareket, etkiyi ne en küçük ne de en büyük yapar.
:::

::: lean prop:varp-short-minimum
:::

İspat @exr:varp-short-minimum alıştırmasıdır. $T = \pi$ durumu başka bir bakımdan da özeldir. $x(0) = 0$ olan bütün hareketler için $x(\pi) = 0$'dır. Demek ki $\pi$ süresinde $0$'ı $0$'a sonsuz sayıda hareket bağlar, $0$'ı $1$'e ise hiçbir hareket bağlamaz.

::: example ex:varp-oscillator (1 ve 4 süreleri)
$\pi$'nin katı olmayan $T$ için, $x(0) = 0$'dan $x(T) = 1$'e giden hareket $x = \sin t/\sin T$'dir. Etkisi $\frac12\int_0^T \cos 2t \, dt/\sin^2 T = \frac12\cot T$'dir, yani $T = 1$ için $0.321046$ ve $T = 4$ için $0.431846$'dır. $h = \sin(\pi t/T)$ alın. O zaman
$$ I(h) = \frac{T}{2} \Big( \frac{\pi^2}{T^2} - 1 \Big) . $$ {#eq:varp-second-variation-sine}
Bu, $T = 1$ için $4.434802$ ve $T = 4$ için $-0.766299$'dur. Demek ki $T = 4$ için $x + h$ eğrisinin etkisi daha küçüktür: $0.431846 - 0.383150 = 0.048696$; bunu @fig:varp-action-oscillator gösterir.
:::

::: figure fig:varp-action-oscillator {fig=c8-varp-action-oscillator width=0.7}
Osilatör için, $x = \sin t/\sin T$ ve $h = \sin(\pi t/T)$ olmak üzere, $x + sh$'nin etkisi. Her iki grafiğin de $s = 0$'daki eğimi $0$'dır. Hareketin etkisi, ailede $T = 1$ için en küçük, $T = 4$ için en büyük olandır.
:::

::: pitfall pit:varp-least-action (“En küçük etki” adı)
Hamilton ilkesine sık sık en küçük etki ilkesi denir. Bir hareketin etkisi durağandır. Osilatör için, süre $\pi$'den kısa olduğunda en küçüktür, süre daha uzun olduğunda değildir. Hiçbir teorem doğanın etkiden tasarruf ettiğini söylemez.
:::

## Ayrık etki

Hamilton ilkesi sayısal bir yöntem de verir. $\mathbb{R}$ üzerinde $L = \frac12 v^2 - U(q)$ olsun ve $q(0) = q_a$ ve $q(T) = q_b$ uçlarını sabitleyelim. $h = T/n$ ve $q_0 = q_a, q_1, \dots, q_n = q_b$ değerleriyle ayrık etki şudur:
$$ S_h(q_1, \dots, q_{n-1}) = \sum_{j=0}^{n-1} \Big( \frac{(q_{j+1} - q_j)^2}{2h} - h\,\frac{U(q_j) + U(q_{j+1})}{2} \Big) . $$ {#eq:varp-discrete-action}
Bu, $n - 1$ sayının bir fonksiyonudur ve
$$ \frac{\partial S_h}{\partial q_j} = -\frac{q_{j+1} - 2q_j + q_{j-1}}{h} - h\,U'(q_j) . $$ {#eq:varp-discrete-gradient}
Gradyanın bir sıfırı $(q_{j+1} - 2q_j + q_{j-1})/h^2 = -U'(q_j)$ denklemini çözer. Bu, ikinci türevin yerine bir fark bölümü konmuş Newton denklemidir. $S_h$'nin Hesse matrisi üç köşegenlidir; köşegeninde $2/h - hU''(q_j)$, onun yanında $-1/h$ bulunur. Newton yöntemi her turda üç köşegenli bir sistemi, @alg:bvp-tridiagonal algoritmasındaki gibi yok etmeyle, çözer.

::: algorithm alg:varp-discrete-action (Ayrık etkinin bir durağan noktası)
1. girdi: $U'$, $U''$, $q_a$, $q_b$ uçları, $T > 0$ süresi, $n \ge 2$ adım sayısı, bir $\varepsilon > 0$ toleransı
2. $h = T/n$ ve $0 \le j \le n$ için $q_j = q_a + (q_b - q_a)j/n$ olsun
3. en çok $50$ kez yineleyin:
4. $\quad$ $j = 1, \dots, n - 1$ için: $p_j = 2/h - hU''(q_j)$ ve $r_j = (q_{j+1} - 2q_j + q_{j-1})/h + hU'(q_j)$ olsun; $j > 1$ ise $p_j$'den $1/(h^2 p_{j-1})$ çıkarın ve $r_j$'ye $r_{j-1}/(h\,p_{j-1})$ ekleyin; $p_j = 0$ ise durun ve başarısızlık bildirin
5. $\quad$ $d_n = 0$ olsun; $j = n - 1, \dots, 1$ için: $d_j = (r_j + d_{j+1}/h)/p_j$ olsun ve $q_j$'ye $d_j$ ekleyin
6. $\quad$ $\max_j \lvert d_j \rvert \le \varepsilon$ ise $q_0, \dots, q_n$ döndürün
7. başarısızlık bildirin
:::

$p_j$ sayıları Hesse matrisinin pivotlarıdır. Son turda hepsi pozitifse Hesse matrisi pozitif tanımlıdır (@thm:positive-definite-tests) ve nokta $S_h$'nin bir yerel minimumuna yakındır. `DiscretePath` fonksiyonu, değerlerle birlikte negatif pivotların sayısını da döndürür. 4. adım, `p` ve `r` dizileriyle, şu döngüdür.

```go file=examples/C8/variational/variational.go region=newton
neg := 0
for j := 1; j < n; j++ {
    p[j] = 2/h - h*d2U(q[j])
    r[j] = (q[j+1]-2*q[j]+q[j-1])/h + h*dU(q[j])
    if j > 1 {
        p[j] -= 1 / (h * h * p[j-1])
        r[j] += r[j-1] / (h * p[j-1])
    }
    if p[j] == 0 {
        return nil, 0, ErrPivot
    }
    if p[j] < 0 {
        neg++
    }
}
```

::: example ex:varp-discrete (0'dan 1'e osilatör)
$U = \frac12 q^2$, $q_a = 0$ ve $q_b = 1$ için $\sin t/\sin T$'ye göre en büyük hata şöyledir.

| $T$ | $n$ | En büyük hata | Negatif pivotlar |
| --- | --- | --- | --- |
| $1$ | $10$ | $6.58 \cdot 10^{-5}$ | $0$ |
| $1$ | $200$ | $1.65 \cdot 10^{-7}$ | $0$ |
| $4$ | $10$ | $3.58 \cdot 10^{-2}$ | $1$ |
| $4$ | $200$ | $9.05 \cdot 10^{-5}$ | $1$ |

Adım sayısı $20$ katına çıkınca hata yaklaşık $400$'de birine iner. $T = 4$ için yöntem, etkinin bir minimumu olmayan hareketi bulur. Yalnızca $S_h$'nin daha küçük değerlerini arayan bir yöntem onu bulamazdı. @fig:varp-discrete sarkacın ayrık bir yolunu gösterir.
:::

::: figure fig:varp-discrete {fig=c8-varp-discrete width=0.7}
$q(0) = 0$ ve $q(2) = 1$ ile $q'' = -\sin q$ sarkacı. Noktalar, $n = 10$ için ayrık etkinin durağan noktasıdır; eğri ise kesin harekettir. Kesikli doğru parçası 2. adımdaki ilk tahmindir.
:::

::: check chk:varp-hamilton
1. Doğru üzerinde, kütlesi $m$ olan serbest bir nokta $T$ süresinde $0$'dan $d$'ye gider. Hareketinin etkisini bulun ve bunun en küçük etki olduğunu gösterin.
2. Osilatör, $T = 4$ süresi boyunca $x = 0$'da durgun kalabilir. Uçları aynı olan ve etkisi daha küçük olan bir eğri ile etkisi daha büyük olan bir eğri verin.
3. $U$'ya bir $c$ sabiti eklendiğinde etki nasıl değişir? Şimdi hangi eğriler durağandır?
:::
