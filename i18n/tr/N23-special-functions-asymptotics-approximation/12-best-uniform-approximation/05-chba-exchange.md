---
title: Değişim yöntemi
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/05-chba-exchange.md
source_hash: "f94bd9ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## $n + 1$ nokta üzerinde en iyi yaklaşım

$V$, $K = [a, b]$ üzerinde boyutu $n$ olan bir Haar uzayı ve $f \notin V$ olmak üzere $f \in C[a, b]$ olsun. En iyi yaklaşımın bir $x_0 < \dots < x_n$ alternasyonu olduğunu biliyoruz, ama noktaları bilmiyoruz. Bu nedenle herhangi noktalarla başlar ve onları iyileştiririz.

::: lemma lem:chba-leveled (Seviyelenmiş hata) {lean="none: Mathlib has no exchange method; the lemma comes with the Lean file of the volume"}
$x_0 < \dots < x_n$, $[a, b]$'nin noktaları olsun; @lem:chba-weights içindeki $c_i$ ağırlıklarını $c_0 > 0$ olacak biçimde alın. Şunu sağlayan tam olarak bir $p \in V$ ve tam olarak bir $h \in \mathbb{R}$ vardır:
$$ f(x_i) - p(x_i) = (-1)^i \, h \qquad (0 \le i \le n) , \qquad \text{ve} \quad h = \frac{\sum_i c_i f(x_i)}{\sum_i |c_i|} . $$ {#eq:chba-leveled}
Ayrıca $|h| \le \operatorname{dist}(f, V)$'dir.
:::

::: proof
Bunlar, $p$'nin $n$ katsayısı ve $h$ için $n + 1$ doğrusal denklemdir. $i$ numaralı denklemi $c_i$ ile çarpar ve toplarız. $(-1)^i c_i = |c_i|$ olduğundan toplam $\sum c_i f(x_i) = h \sum |c_i|$'dir. Demek ki $h$ belirlidir ve o zaman $p$, $f(x_i) - (-1)^i h$ değerlerinin $x_1, \dots, x_n$ noktalarındaki interpolasyonudur. Denklemlerin her sağ taraf için en çok bir çözümü vardır, dolayısıyla tam olarak bir çözümü vardır. Sınır, @prop:chba-lower-bound önermesidir.
:::

$|h|$'ye noktaların *seviyesi* deriz. $p$ fonksiyonu, $\{x_0, \dots, x_n\}$ sonlu kümesi üzerinde $f$'ye en iyi yaklaşımdır. $e = f - p$ hatası hiçbir yerde $|h|$'den büyük değilse, @thm:chba-alternation gereğince $p$, $[a, b]$ üzerinde en iyi yaklaşımdır. Değilse, kümeye alınması gereken nokta, hatası en büyük olan noktadır. Bu adımı yineleyen yönteme **değişim yöntemi** (exchange method) denir.

::: algorithm alg:chba-exchange (Bir noktayla değişim yöntemi)
Girdi: $f \notin V$ olmak üzere $f \in C[a, b]$, $x_0 < \dots < x_n$ noktaları ve bir $\tau \ge 0$ toleransı. Çıktı: $|h| \le \operatorname{dist}(f, V) \le M$ sınırlarıyla birlikte $p \in V$.

1. $p$ ve $h$'yi @eq:chba-leveled denklemlerinden bulun ve $e = f - p$ alın.
2. $|e(t)| = M = \lVert e \rVert$ olan bir $t \in [a, b]$ noktası bulun. $M \le (1 + \tau) |h|$ ise durun.
3. $t$'yi noktalar kümesine alın ve bir noktayı çıkarın:
   - $x_j < t < x_{j+1}$ ise $x_j$, $x_{j+1}$ noktalarından, $e$'nin $e(t)$ ile aynı işaretli olduğu noktayı çıkarın;
   - $t < x_0$ ise, $e(x_0)$, $e(t)$ ile aynı işaretliyse $x_0$'ı, değilse $x_n$'yi çıkarın;
   - $t > x_n$ ise, $e(x_n)$, $e(t)$ ile aynı işaretliyse $x_n$'yi, değilse $x_0$'ı çıkarın.
4. Yeni noktaları sırayla numaralayın ve 1. adıma gidin.

$h = 0$ ise 3. adımda $e$'nin $x_i$'deki işareti olarak $(-1)^i$'yi kullanın.
:::

Algoritmanın 3. adımından sonra, $h \ne 0$ ise eski $p$'nin $e$ hatasının yeni noktalardaki işaretleri dönüşümlüdür. $h = 0$ için hata $n$ eski noktada 0'dır. Mutlak değeri, yeni noktaların $n$ tanesinde $|h|$, $t$'de ise $M > |h|$'dir. @fig:chba-exchange iki adım gösteriyor.

::: figure fig:chba-exchange {fig=n23-chba-exchange width=1}
$e^x$ ve 2. dereceden polinomlar için değişim yönteminin iki adımı; başlangıç $-1$, $-\frac13$, $\frac13$, $1$'dir. Noktalar o anki noktaları, kesikli doğrular o anki seviyeleri gösterir. (a) Birinci hatanın seviyesi $0.0391$'dir ve en büyük mutlak değeri $0.5585$'te (kare) $0.0525$'tir. $\frac13$ noktası çıkar. (b) İkinci hatanın seviyesi $0.0443$'tür ve en büyük mutlak değeri $-0.4355$'te (kare) $0.0466$'dır. $-\frac13$ noktası çıkar.
:::

Aşağıdaki program parçası, 3. adımın Go dilindeki hâlidir. `x` diliminde noktalar vardır ve `positive`, hatanın `t`'deki işaretidir.

```go file=examples/N23/bestapprox/exchange.go region=exchange
n := len(x) - 1
same := func(i int) bool { // does the error have the same sign at x[i] and at t?
    return (i%2 == 0) == (positive == (level >= 0))
}
j := sort.SearchFloat64s(x, t) // x[j-1] < t <= x[j]
switch {
case j == 0 && !same(0):
    copy(x[1:], x[:n]) // the last point goes
    x[0] = t
case j == n+1 && !same(n):
    copy(x[:n], x[1:]) // the first point goes
    x[n] = t
case j <= n && same(j):
    x[j] = t
default:
    x[j-1] = t
}
```

## Neden yakınsar

Yeni seviye, $|h|$ ve $M$ sayılarının bir ortalamasıdır. Demek ki eskisinden büyüktür. Ne kadar büyük olduğunu görmek için yeni noktanın ağırlığına bir alt sınır gerekir.

::: theorem thm:chba-exchange (Değişim yönteminin yakınsaması) {lean="none: Mathlib has no exchange method; the proof comes with the Lean file of the volume"}
$V$, $[a, b]$ üzerinde boyutu $n$ olan bir Haar uzayı, $f \notin V$ olmak üzere $f \in C[a, b]$, $d = \operatorname{dist}(f, V)$ ve $p^* = Pf$ olsun. @alg:chba-exchange algoritmasını $\tau = 0$ ile herhangi noktalardan başlatın. $p_k$ ve $|h_k|$, $k = 0, 1, 2, \dots$ adımındaki yaklaşım ve seviye olsun ve $M_k = \lVert f - p_k \rVert$ olsun. O zaman $|h_k| \le d \le M_k$'dir. Yöntem ya $p_k = p^*$ ile durur ya da seviyeler kesin artar ve $f$'ye, $V$'ye ve ilk noktalara bağlı olan, şunu sağlayan $C$ ve $q < 1$ sayıları vardır:
$$ d - |h_k| \le C q^k , \qquad M_k - d \le C q^k , \qquad \lVert p_k - p^* \rVert \le C q^k \qquad (k \ge 0) . $$
:::

::: proof
$|h_k| \le d \le M_k$ sınırları @lem:chba-leveled ve $d$'nin tanımıdır. Yöntem durursa $|h_k| = d = M_k$'dir ve @thm:chba-haar gereğince $p_k = p^*$'dır. Durmadığını varsayalım.

*Adım 1: yeni seviye bir ortalamadır.* $c_i$, $k + 1$ numaralı adımın noktalarının ağırlıkları olsun ve yeni $t$ noktasının $j$ indisi için $\theta_k = |c_j| / \sum |c_i|$ olsun. $e = f - p_k$ için yeni noktalarda $\sum c_i f(x_i) = \sum c_i e(x_i)$'dir. Bütün $c_i e(x_i)$ terimleri aynı işaretlidir ya da 0'dır, çünkü iki çarpanın da işaretleri dönüşümlüdür ya da $h_k = 0$ ise $e(x_i) = 0$'dır. Demek ki @eq:chba-leveled şunu verir:
$$ |h_{k+1}| = \frac{\sum_i |c_i| \, |e(x_i)|}{\sum_i |c_i|} = (1 - \theta_k) \, |h_k| + \theta_k \, M_k . $$ {#eq:chba-new-level}
$M_k > |h_k|$ ve $\theta_k > 0$ olduğundan seviyeler kesin artar. Özel olarak, $\eta = |h_1| > 0$ ile her $k \ge 1$ için $|h_k| \ge \eta$'dır.

*Adım 2: noktalar birbirinden ayrı kalır.* Öyle bir $\delta > 0$ vardır ki, seviyesi en az $\eta$ olan noktalar her $i$ için $x_{i+1} - x_i \ge \delta$'yı sağlar. Böyle olmasaydı, $m = 1, 2, \dots$ için, farklarından biri 0'a yakınsayan böyle $x_0^{(m)} < \dots < x_n^{(m)}$ noktaları olurdu. $[a, b]^{n+1}$'in kompaktlığı gereğince her $i$ için $x_i^{(m)} \to y_i$ olduğunu varsayabiliriz. $y_0, \dots, y_n$ arasında en çok $n$ farklı nokta vardır. Demek ki her $i$ için $v(y_i) = f(y_i)$ olan bir $v \in V$ vardır (@lem:chba-interpolation). @eq:chba-weights gereğince $h$'nin formülünde $f$ yerine $f - v$ koyabiliriz, dolayısıyla noktaların seviyesi en çok $\max_i |(f - v)(x_i^{(m)})|$'dir. Bu, $\max_i |(f - v)(y_i)| = 0$'a yakınsar; bu, $\eta > 0$ ile çelişir.

*Adım 3: ağırlıklar 0'dan uzak kalır.* $v_1, \dots, v_n$, $V$'nin bir tabanı olsun ve $D_i$, $l \ne i$ olan $n$ tane $(v_1(x_l), \dots, v_n(x_l))$ satırının determinantı olsun. $c_i = (-1)^i D_i$ sayıları @eq:chba-weights koşulunu sağlar: $v = v_j$ için toplam, iki sütunu eşit olan $n + 1$. mertebeden bir determinantın açılımıdır. @lem:chba-interpolation gereğince $D_i \ne 0$'dır. Demek ki $|c_i| / \sum_l |c_l| = |D_i| / \sum_l |D_l|$, noktaların sürekli ve pozitif bir fonksiyonudur. $x_{i+1} - x_i \ge \delta$ olan bütün $a \le x_0 \le \dots \le x_n \le b$'lerin kümesi kompakttır. Demek ki bu fonksiyonların onun üzerinde bir $\theta > 0$ en küçük değeri vardır. 2. adım gereğince her $k \ge 0$ için $\theta_k \ge \theta$'dır, çünkü $k + 1$ numaralı adımın noktalarının seviyesi en az $\eta$'dır.

*Adım 4: hız.* $M_k \ge d$ olduğundan @eq:chba-new-level $|h_{k+1}| - |h_k| \ge \theta (d - |h_k|)$ verir, yani
$$ d - |h_{k+1}| \le (1 - \theta) \, (d - |h_k|) . $$
$q = 1 - \theta$ olsun. O zaman $d - |h_k| \le d \, q^k$'dir. Yine @eq:chba-new-level gereğince
$$ M_k - d \le M_k - |h_k| = \frac{|h_{k+1}| - |h_k|}{\theta_k} \le \frac{d - |h_k|}{\theta} \le \frac{d}{\theta} \, q^k . $$
Son olarak, $f$'nin $\gamma$ sayısıyla (@thm:chba-strong) $\gamma \lVert p_k - p^* \rVert \le M_k - d$'dir. Demek ki üç sınır ortak bir $C$ ile geçerlidir. Burada $q < 1$'dir ve öteki ağırlıklar da pozitif olduğundan $q > 0$'dır.
:::

İspat yakınsamadan fazlasını gösterir. Her adım $|h_k| \le d \le M_k$ sınırlarının ikisini de verir, dolayısıyla yöntem en iyiden ne kadar uzakta olduğunu kendisi söyler. Aynı yöntem ve aynı ispat, bir çember üzerindeki bir Haar uzayı için de geçerlidir. Orada yeni bir nokta her zaman iki komşu nokta arasındadır, dolayısıyla 3. adımın öteki iki durumu ortaya çıkmaz.

::: example ex:chba-exchange-steps ($e^x$ için beş adım)
$V = \mathcal{P}_2$ olsun ve başlangıç $-1$, $-\frac13$, $\frac13$, $1$ olsun. Her satırda $t$, hatası en büyük olan noktadır.

| $k$ | noktalar | $\lvert h_k \rvert$ | $M_k$ | $t$ |
| --- | --- | --- | --- | --- |
| 0 | $-1$, $-0.333333$, $0.333333$, $1$ | $0.0391449$ | $0.0525322$ | $0.558493$ |
| 1 | $-1$, $-0.333333$, $0.558493$, $1$ | $0.0443125$ | $0.0466167$ | $-0.435475$ |
| 2 | $-1$, $-0.435475$, $0.558493$, $1$ | $0.0450170$ | $0.0450177$ | $0.560058$ |
| 3 | $-1$, $-0.435475$, $0.560058$, $1$ | $0.0450172$ | $0.0450177$ | $-0.436958$ |
| 4 | $-1$, $-0.436958$, $0.560058$, $1$ | $0.0450174$ | $0.0450174$ | |

Tablonun 4. adımında iki sınır arasındaki fark $10^{-13}$'ten küçüktür. İki iç nokta da bir kez yer değiştirdikten sonra yöntemin kazancı sabit bir çarpandan çok daha fazladır. Pürüzsüz $f$ için bu olağandır. Teorem ise bütün sürekli $f$'ler için bir garanti verir.
:::

::: pitfall pit:chba-exchange-signs (Doğru noktayı çıkarın)
Yeni $t$ noktası, hatanın *aynı* işareti taşıdığı bir noktanın yerine geçmelidir. İşaretlere bakmadan en yakın nokta çıkarılırsa, eski $p$'nin hatasının yeni noktalarda dönüşümlü işaretli olması gerekmez. O zaman @eq:chba-new-level geçerli değildir ve seviye düşebilir. @ex:chba-exchange-steps örneğinin 1. adımında doğru seçim $-\frac13$'ü çıkarmaktır. Onun yerine $-1$ çıkarılırsa sonraki seviye yalnızca $0.0112$'dir.
:::

Programlar çoğu zaman bütün noktaları birden değiştirir: hatanın işaretinin değişmediği her parçadan bir ekstrem nokta alırlar. $n + 1$'den fazla parça varsa, art arda gelen $n + 1$ tanesini, en büyük hata bunların arasında olacak biçimde tutarlar. @alg:sw-remez algoritmasındaki adım budur. O zaman @eq:chba-new-level içinde, hepsi en az $|h_k|$ olan ve biri $M_k$ olan $n + 1$ sayının bir ortalaması bulunur. Demek ki teorem, birinci seviye 0 değilse, bu biçim için de aynı ispatla geçerlidir. $e^x$ ve $\mathcal{P}_2$ için $-1$, $-\frac12$, $\frac12$, $1$ başlangıcıyla seviyeler $0.0443369$, $0.0450171$ ve $0.0450174$'tür.

::: check chk:chba-exchange
1. O anki noktalar $x_0 < x_1 < x_2$'dir ve hatalar, bir $h > 0$ için, $h$, $-h$, $h$'dir. En büyük hata $t < x_0$'dadır ve orada negatiftir. Hangi nokta çıkar?
2. Bir adımda seviye $0.10$, en büyük hata $0.16$'dır. $d$ uzaklığı hakkında ne biliyorsunuz?
3. Birinci seviye 0 olabilir mi? Sonraki adımda ne olur?
:::
