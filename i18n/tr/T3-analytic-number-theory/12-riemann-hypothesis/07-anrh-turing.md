---
title: "Sıfırları bir yüksekliğe kadar kontrol etmek"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/07-anrh-turing.md
source_hash: "1de1742b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir program, 1000 yüksekliğine kadar $Z(t)$'nin 649 işaret değişimini buluyor. Başka sıfır olmadığını nasıl ispatlarız? @thm:anxf-riemann-von-mangoldt gereğince $N(T) = 1 + \frac{\vartheta(T)}{\pi} + S(T)$ tam sayısını bilmeliyiz. Kısım 7.9'da $\zeta$'nın argümanını bir yol boyunca izledik. Turing, $S(t)$'nin ortalaması küçük olduğu için yalnızca $Z(t)$'nin işaretlerini gerektiren bir yöntem buldu [@turing1953].

## Gram noktaları

$\vartheta$ fonksiyonu $t \ge 7$ için artandır. $n \ge -1$ için, $\vartheta(t) = \pi n$ olan $t \ge 7$ sayısına $g_n$ [[gram-point|**Gram noktası**]] (Gram point) denir. O zaman $\zeta(\tfrac12 + i g_n) = (-1)^n Z(g_n)$'dir. Gram 1903'te bu sayının genellikle pozitif olduğunu gözlemledi [@gram1903]. Sayı $g_n$ ve $g_{n+1}$'de pozitifse aralarında bir sıfır vardır. $(-1)^n Z(g_n) > 0$ kuralına *Gram yasası* denir, ama kural ilk kez $n = 126$'da bozulur.

| $n$ | 0 | 1 | 125 | 126 | 127 | 128 |
| --- | --- | --- | --- | --- | --- | --- |
| $g_n$ | 17.8456 | 23.1703 | 280.8024 | 282.4547 | 284.1045 | 285.7517 |
| $Z(g_n)$ | 2.3402 | $-1.4574$ | $-7.0032$ | $-0.0276$ | $-1.4283$ | 1.9804 |

$g_{126}$'da işaret pozitif olmalıdır, ama sıfır Gram noktasının biraz ötesine kaymıştır (@fig:anrh-gram).

::: figure fig:anrh-gram {fig=t3-anrh-gram width=0.95}
Sıfırları (çemberler) ve Gram noktalarıyla (düşey kesikli doğrular) $Z(t)$ fonksiyonu. $g_{125}$ ile $g_{126}$ arasında hiç sıfır yoktur, $g_{126}$ ile $g_{127}$ arasında ise iki sıfır vardır.
:::

## S(t)'nin integrali

::: theorem thm:anrh-turing (Argümanın integrali için sınır)
$14 \le T_1 < T_2$ için şu geçerlidir:
$$ \Big| \int_{T_1}^{T_2} S(t) \, dt \Big| \le 2 + \tfrac15 \log T_2 . $$ {#eq:anrh-turing}
:::

::: proof
*Adım 1: Littlewood lemması.* $T \ge 14$ için $J(T) = \int_{1/2}^\infty \log|\zeta(\sigma + iT)| \, d\sigma$ olsun. @eq:anrh-littlewood-real içinde $f = \zeta$, $a = \frac12$ alın ve $b \to \infty$ olsun. O zaman şu bulunur:
$$ \pi \int_{T_1}^{T_2} S(t) \, dt = J(T_2) - J(T_1) , $$ {#eq:anrh-turing-j}
önce hiçbir sıfırın yüksekliği $T_1$ ya da $T_2$ değilken, sonra da genel olarak, çünkü iki taraf da süreklidir. Demek ki sıfırların yüksekliği olmayan bütün $T \ge 14$'ler için şunu göstermek yeter:
$$ - \tfrac12 \log T - 3.37 \le J(T) \le \tfrac18 \log T + 2.70 . $$ {#eq:anrh-turing-bounds}
$\frac{3.37 + 2.70}{\pi} < 2$ ve $\frac58 \cdot \frac1\pi < \frac15$ olduğundan bu, teoremi ispatlar.

*Adım 2: üst sınır.* $\sigma \ge 1$ üzerinde integral en çok $\int_1^\infty \log \zeta(\sigma) \, d\sigma < 1.798$'dir. $0 < u \le \frac12$ olmak üzere $\sigma = 1 - u$ için @thm:anzf-zeta-em teoremini $K = 0$ ve $T \le N < T + 1$ olan $N$ tam sayısı ile kullanın. Toplam en çok $\frac{N^u}{u}$'dur. Öbür üç terim en çok $0.072 N^u$, $0.036 N^u$ ve $0.057 N^u$'dur. Demek ki $|\zeta(s)| \le 1.085 \, \frac{N^u}{u}$'dur ve şu bulunur:
$$ \int_{1/2}^1 \log|\zeta(\sigma + iT)| \, d\sigma \le \tfrac18 \log(T + 1) + \tfrac12 \log 1.085 + \tfrac12 (1 + \log 2) < \tfrac18 \log T + 0.897 . $$

*Adım 3: 1 kadar kaydırma.* $s = \sigma + iT$ koyun. Şu geçerlidir:
$$ -J(T) = \int_{1/2}^{3/2} \log \Big| \frac{\zeta(s + 1)}{\zeta(s)} \Big| \, d\sigma - \int_{3/2}^{5/2} \log|\zeta(s)| \, d\sigma - \int_{3/2}^\infty \log|\zeta(s)| \, d\sigma . $$
Euler çarpımı $\sigma > 1$ için $-\log|\zeta(s)| \le \log \frac{\zeta(\sigma)}{\zeta(2\sigma)}$ verir. Demek ki son iki terim birlikte $1.218$'den küçüktür. Birincisinde, @eq:anzf-xi ile verilen $\xi$ fonksiyonunu yerine koyun:
$$ \log \Big| \frac{\zeta(s + 1)}{\zeta(s)} \Big| = \log \Big| \frac{\xi(s + 1)}{\xi(s)} \Big| - \log \Big| \frac{s + 1}{s - 1} \Big| + \tfrac12 \log \pi - \log \Big| \frac{\Gamma(\frac{s + 1}{2})}{\Gamma(\frac s2)} \Big| . $$
İkinci terim negatiftir. @thm:anzf-product ve @eq:anzf-b-sum gereğince birincisi $\sum_\rho \log \big| \frac{s + 1 - \rho}{s - \rho} \big|$'dur.

*Adım 4: tek bir sıfır.* Her $\rho$ için şunu ileri sürüyoruz:
$$ \int_{1/2}^{3/2} \log \Big| \frac{s + 1 - \rho}{s - \rho} \Big| \, d\sigma \le 2 \operatorname{Re} \frac{1}{\frac32 + iT - \rho} . $$ {#eq:anrh-turing-zero}
$a = \beta_\rho - \frac12$, $c = 1 - a$, $q = (T - \gamma_\rho)^2$ ve $f(v) = \frac{v}{v^2 + q}$ olsun. Logaritma $\int_0^1 f(\sigma + w - \beta_\rho) \, dw$'dir. Demek ki $k(w) = \min(w, 2 - w)$ ile sol taraf $\int_{-a}^{2 - a} k(v + a) f(v) \, dv$, sağ taraf ise $2 f(c)$'dir. $v > 0$ için $f(v) \le f(c) \max(\frac vc, \frac cv)$'dir.

$v \ge c$ parçasının katkısı en çok $f(c) \int_0^1 (1 - y)(1 + \frac yc) \, dy = f(c) \big( \frac12 + \frac{1}{6c} \big)$'dir. $f$, tek olan bir fonksiyondur. Bu yüzden $a \ge 0$ ise $|v| \le a$ parçası $\int_0^a 2v f(v) \, dv \le 2ac \, f(c)$'dir. $a$'dan $c$'ye kadar olan parça en çok $f(c) \int_a^c (v + a) \frac cv \, dv$'dir. Bu iki sınırın toplamı $f(c) \big( c + ac \log \frac ca \big)$'dır. $c = 1 - a \le 1$ olduğundan bu en çok $f(c) (1 - a - a \log a) \le f(c)(1 + e^{-2})$'dir. $c \ge \frac12$ ile hepsinin toplamı $1.97 f(c)$'nin altındadır. $a = -b < 0$ ise, $c = 1 + b$'ye kadar olan parça en çok $f(c) \int_b^c (v - b) \frac cv \, dv = f(c) \big( c - bc \log \frac cb \big) \le f(c)$'dir, çünkü $\log \frac cb \ge \log 3 > 1$'dir. Toplam en çok $\frac53 f(c)$'dir.

*Adım 5: sıfırlar üzerinden toplam.* @eq:anzf-log-derivative eşitliğinin $s_1 = \frac32 + iT$'deki gerçek kısmı, @eq:anzf-b-sum ile birlikte şudur:
$$ \sum_\rho \operatorname{Re} \frac{1}{s_1 - \rho} = \operatorname{Re} \frac{\zeta'}{\zeta}(s_1) + \operatorname{Re} \frac{1}{s_1 - 1} - \tfrac12 \log \pi + \tfrac12 \operatorname{Re} \frac{\Gamma'}{\Gamma} \Big( \frac74 + \frac{iT}{2} \Big) . $$
Burada $\operatorname{Re} \frac{\zeta'}{\zeta}(s_1) \le -\frac{\zeta'}{\zeta}(\frac32) < 1.506$'dır. @eq:anzf-stirling formülünün türevi, $\operatorname{Re} z > 0$ ise $\frac{\Gamma'}{\Gamma}(z)$'nin $\log z - \frac{1}{2z}$'den en çok $\frac14 \int_0^\infty \frac{dr}{|r + z|^3} \le \frac{1}{4|z|^2}$ kadar farklı olduğunu gösterir. $x > 0$ olmak üzere $z = x + \frac{iT}{2}$ için bu şunu verir:
$$ \log \frac T2 - \frac{2x + 1}{T^2} \le \operatorname{Re} \frac{\Gamma'}{\Gamma}(z) \le \log \frac T2 + \frac{2x^2 + 1}{T^2} . $$ {#eq:anrh-turing-digamma}
$x = \frac74$ ile üst sınır toplamı sınırlar. $x \le \frac54$ ile alınan alt sınır, uzunluğu $\frac12$ olan bir doğru parçası üzerinde integrallenince, Adım 3'teki son terimin en çok $-\frac12 \log \frac T2 + \frac{2}{T^2}$ olduğunu gösterir. Hepsi birlikte şunu verir:
$$ -J(T) \le 2 \cdot 1.506 + 1.218 + \tfrac12 \log \frac{T}{2\pi} + \frac{11}{T^2} < \tfrac12 \log T + 3.37 . $$
:::

@eq:anrh-turing-digamma içindeki alt sınır, $x = \frac14$ ile, $t \ge 7$ için $\vartheta'(t) > 0$ olduğunu da gösterir. Turing'in kendi sabitleri, $T_1 > 168\pi$ için, $2.07$ ve $0.128$ idi. Lehman ispatı düzeltti ve $1.7$ ile $0.114$'ü elde etti [@lehman1970]; Trudgian'da bunlar $2.067$ ve $0.059$'dur [@trudgian2011].

## Turing yöntemi

::: corollary cor:anrh-turing-method (Sıfırların sayısı için üst sınır)
$14 \le x_0 < x_1 < \dots < x_m$ olsun ve $Z$'nin, komşu olan herhangi iki $x_{j-1}, x_j$ noktasındaki işaretleri zıt olsun. O zaman şu geçerlidir:
$$ N(x_0) \le \frac{1}{x_m - x_0} \Big( 2 + \tfrac15 \log x_m + \int_{x_0}^{x_m} \Big( 1 + \frac{\vartheta(t)}{\pi} \Big) \, dt - \sum_{j=1}^m (x_m - x_j) \Big) . $$ {#eq:anrh-turing-method}
:::

::: proof
Her $(x_{j-1}, x_j)$ aralığı bir sıfır içerir. Demek ki $[x_0, x_m]$ üzerinde $N(t) \ge N(x_0) + \#\{ j \ge 1 : x_j \le t \}$ ve $\int_{x_0}^{x_m} N(t) \, dt \ge (x_m - x_0) N(x_0) + \sum_j (x_m - x_j)$'dir. Öte yandan $N(t) = 1 + \frac{\vartheta(t)}{\pi} + S(t)$'dir. Şimdi @thm:anrh-turing teoremini kullanın.
:::

Liste $x_0$'ın altında sıfırlar atlamış olsaydı, $S(t)$ uzun bir aralıkta bir tam sayı kadar daha büyük ve integrali fazla büyük olurdu.

::: algorithm alg:anrh-turing (Bir sıfır listesinin tam olduğunun ispatı)
**Girdi:** bir $T \ge 14$ yüksekliği ve $(0, T)$ içinde, $Z$'nin ispatlanmış işaret değişimlerini içeren, ayrık $K$ aralık.

1. Hata sınırları $Z(x_j)$'lerin işaretlerinin almaşık olduğunu ispatlayacak biçimde $x_0 = T < x_1 < \dots < x_m$ seçin.
2. @eq:anrh-turing-method eşitsizliğinin $U$ sağ tarafını hesaplayın.
3. $U < K + 1$ ise “tam” döndürün. Değilse, $x_m$'nin üstüne başka $x_j$ noktaları ekleyin ve 2. adıma gidin. Liste bir sıfırı atlamışsa bu hiçbir zaman bitmez.

**Çıktı:** “tam”, $N(T) = K$ olduğunu, $0 < \gamma_\rho \le T$ olan bütün sıfırların kritik doğru üzerinde olduğunu ve bunların basit olduğunu ispatlar.
:::

Çıktı doğrudur, çünkü $K \le N(T) \le U < K + 1$'dir ve $K = N(T)$, her aralığa yalnızca bir sıfır bırakır. Platt ve Trudgian bu tür bir akıl yürütmeyi aralık aritmetiğiyle kullandı [@platttrudgian2021]. 2021'deki sonuçları şudur: *$3\,000\,175\,332\,800$ yüksekliğine kadar olan, en alçaktaki $12\,363\,153\,437\,138$ sıfırın gerçek kısmı $\frac12$'dir.*

::: check chk:anrh-turing
1. $S(g_n) = 0$ ise $N(g_n)$'yi bulun.
2. Bir program 1000'e kadar 648 işaret değişimi buluyor ve @eq:anrh-turing-method, $U = 649.65$ veriyor. Ne biliyoruz?
3. Daha uzun bir $[x_0, x_m]$ aralığı neden daha iyi bir sınır verir?
:::
