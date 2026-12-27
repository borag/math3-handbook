---
title: "Doğrunun dışındaki sıfırları saymak"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/04-anrh-density.md
source_hash: "a7c2afb0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\frac12 \le \sigma \le 1$ ve $T > 0$ için $N(\sigma, T)$, $\beta_\rho \ge \sigma$ ve $0 < \gamma_\rho \le T$ olan ve mertebeleriyle sayılan sıfırların sayısı olsun. Riemann hipotezi, bu sayının bütün $\sigma > \frac12$ için 0 olduğunu söyler. Ne ispatlayabiliriz? $N(\sigma, T)$ için, $T$'den çok daha küçük bir sınıra [[zero-density-estimate|**sıfır yoğunluğu kestirimi**]] (zero density estimate) denir.

## Littlewood lemması

Sıradaki formülde her sıfır, bir dikdörtgenin sol kenarına uzaklığıyla sayılır.

$f$, $a \le \sigma \le b$, $T_1 \le t \le T_2$ dikdörtgenini içeren bir açık küme üzerinde holomorf olsun ve $f$'nin $\sigma = b$ kenarı ile iki yatay kenar üzerinde sıfırı olmasın. $\sigma = b$ kenarı üzerinde $\log f$'yi sürekli olarak seçin. Üzerinde sıfır bulunmayan her $t$ yüksekliği için onu $b + it$'den sola doğru yatay doğru parçası boyunca devam ettirin. Bu, sıfırların solundaki kesikler dışında, dikdörtgen üzerinde $\log f = \log |f| + i \arg f$'yi tanımlar (@fig:anrh-littlewood).

::: figure fig:anrh-littlewood {fig=t3-anrh-littlewood width=0.8}
Üç sıfırla Littlewood lemmasının dikdörtgeni. Logaritma sağdan sola doğru devam ettirilir. Her sıfırda, uzunluğu $\beta - a$ olan bir kesik (kesikli çizgi) vardır.
:::

::: lemma lem:anrh-littlewood (Littlewood lemması)
$\nu(\sigma)$, $f$'nin dikdörtgen içinde gerçek kısmı $\sigma$'dan büyük olan ve mertebeleriyle sayılan sıfırlarının sayısı olsun. O zaman şunlar geçerlidir:
$$ \begin{aligned} 2\pi \int_a^b \nu(\sigma) \, d\sigma = & \int_{T_1}^{T_2} \log |f(a + it)| \, dt - \int_{T_1}^{T_2} \log |f(b + it)| \, dt \\ & + \int_a^b \arg f(\sigma + iT_2) \, d\sigma - \int_a^b \arg f(\sigma + iT_1) \, d\sigma , \end{aligned} $$ {#eq:anrh-littlewood}
$$ \int_{T_1}^{T_2} \arg f(a + it) \, dt - \int_{T_1}^{T_2} \arg f(b + it) \, dt = \int_a^b \log |f(\sigma + iT_2)| \, d\sigma - \int_a^b \log |f(\sigma + iT_1)| \, d\sigma . $$ {#eq:anrh-littlewood-real}
Sol kenar üzerinde sıfır bulunabilir.
:::

::: proof
@eq:anrh-littlewood eşitliğinin sol tarafı, $\beta + i\gamma$ sıfırları üzerinden $2\pi \sum (\beta - a)$'dır. Şunu gösteriyoruz:
$$ \int_a^b \log f(\sigma + iT_2) \, d\sigma - \int_a^b \log f(\sigma + iT_1) \, d\sigma = i \int_{T_1}^{T_2} \big( \log f(b + it) - \log f(a + it) \big) \, dt + 2\pi i \sum (\beta - a) . $$ {#eq:anrh-littlewood-complex}
Lemmanın iki iddiası, bunun sanal ve gerçek kısmıdır.

$g$'nin dikdörtgende sıfırı olmamak üzere, dikdörtgendeki sıfırlar üzerinden $f(s) = g(s) \prod (s - \rho)$ yazın. Bir çarpımın logaritması, bir sabit farkıyla, logaritmaların toplamıdır ve bir sabit iki tarafta da götürülür. Demek ki formülü $g$ için ve tek bir $s - \rho$ çarpanı için ispatlamak yeter. $g$ için bu, dikdörtgen için Cauchy teoremidir.

$\rho = \beta + i\gamma$ olmak üzere $s - \rho$ için sağdan devam, $\sigma \le \beta$, $t = \gamma$ üzerinde kesiği olan esas logaritmayı verir. Dikdörtgenin $\gamma$ yüksekliğinin altındaki ve üstündeki parçaları için Cauchy teoremini toplarız. $\rho$'daki tekillik integrallenebilir ve zarar vermez. $\gamma$ yüksekliğindeki doğru parçası kalır. Orada kesiğin üstündeki logaritma eksi altındaki, $a \le \sigma < \beta$ için $2\pi i$ ve $\sigma > \beta$ için $0$'dır. Bu, $2\pi i (\beta - a)$ verir.
:::

## Carlson teoremi

İlk düşünce, lemmayı $\zeta$'ya uygulamaktır. Bu, $\sigma > \frac12$ için $O_\sigma(T)$ sıfır verir (@exr:anrh-few-zeros). $T$'nin bir kuvvetini kazanmak için $\zeta$'yı $\frac1\zeta$'nın bir kısmi toplamıyla çarpın:
$$ P(s) = \sum_{n \le X} \frac{\mu(n)}{n^s} , \qquad f(s) = \zeta(s) P(s) - 1 . $$ {#eq:anrh-mollifier}
$\zeta$'nın bir sıfırının olduğu yerde $f = -1$'dir. $f$'nin ortalama olarak küçük olduğunu gösteriyoruz.

::: theorem thm:anrh-density (Carlson)
Öyle bir mutlak $C$ sabiti vardır ki $\frac12 \le \sigma \le 1$ ve $T \ge 2$ için şu geçerlidir:
$$ N(\sigma, T) \le C \, T^{4\sigma(1 - \sigma)} (\log T)^6 . $$ {#eq:anrh-density}
:::

::: proof
$e(\sigma) = 4\sigma(1 - \sigma) = 1 - (2\sigma - 1)^2 \ge 0$ olsun. Bütün sabitler mutlaktır.

*Adım 1: bloklar.* Büyük $T$ için, $T < \gamma_\rho \le 2T$ olan yalnızca $O(T^{e(\sigma)} \log^5 T)$ sıfır bulunduğunu göstermek yeter, çünkü aşağıda $O(\log T)$ tane $\frac T2, \frac T4, \dots$ bloğu vardır. $\sigma < \frac12 + \frac{2}{\log T}$ ise $T^{e(\sigma)} \ge T e^{-16/\log T}$'dir ve bütün sıfırlar için olan $O(T \log T)$ sınırı yeter. Öyleyse $\sigma \ge \frac12 + \frac{2}{\log T}$ olsun ve $\sigma_0 = \sigma - \frac{1}{\log T}$ ile $X = T^{2\sigma_0 - 1}$ koyun. O zaman $e^2 \le X \le T$'dir ve $|e'| \le 4$ olduğundan $T^{e(\sigma_0)} \le e^4 \, T^{e(\sigma)}$'dır.

*Adım 2: lemma.* $h = 1 - f^2 = \zeta P \, (2 - \zeta P)$ olsun. $\zeta$'nın her sıfırı, $h$'nin de en az aynı mertebeden bir sıfırıdır. $h$ için, $a = \sigma_0$ ve $b = 3$ ile ve $h$'nin üzerinde sıfırı olmadığı $T_1 \in [T - 1, T]$ ve $T_2 \in [2T, 2T + 1]$ yükseklikleriyle @eq:anrh-littlewood eşitliğini alın. $\beta_\rho \ge \sigma$ olan bir sıfırın sol tarafa katkısı en az $\frac{2\pi}{\log T}$'dir. Demek ki bloktaki sıfırların sayısı en çok $\frac{\log T}{2\pi}$ çarpı sağ taraftır.

*Adım 3: dikdörtgenin sol kenarı.* $\log|h| \le \log(1 + |f|^2) \le |f|^2$'dir. @lem:anzf-approximation gereğince bu kenar üzerinde $\zeta(s) = \sum_{n \le 2T} n^{-s} + O(T^{-\sigma_0})$'dır. $P(s)$ ile çarpın. İki toplamın çarpımı, $n \le 2TX$ üzerinden $\sum c_n n^{-s}$'dir; burada $c_n = \sum \mu(d)$ toplamı, $n$'nin $\frac nd \le 2T$ olan $d \le X$ bölenleri üzerinden alınır. Demek ki $c_1 = 1$, $1 < n \le X$ için $c_n = 0$ ve $|c_n| \le \tau(n)$'dir. Dolayısıyla $f = \sum_{X < n \le 2TX} c_n n^{-s} + O(T^{-\sigma_0} |P|)$'dir. Şimdi @thm:anls-mean-value şunu verir:
$$ \int_{T_1}^{T_2} |f(\sigma_0 + it)|^2 \, dt = O\Big( \sum_{X < n \le 2TX} \frac{\tau(n)^2}{n^{2\sigma_0}} (T + n) + T^{-2\sigma_0} \sum_{n \le X} \frac{T + n}{n^{2\sigma_0}} \Big) . $$
Burada $2\sigma_0 > 1$'dir ve $\tau(n)^2$ en çok, $n$'yi dört çarpanın sıralı bir çarpımı olarak yazmanın yollarının $d_4(n)$ sayısı olduğundan, $\sum_{n \le y} \frac{\tau(n)^2}{n} \le \big( \sum_{n \le y} \frac1n \big)^4$'tür. Demek ki birinci toplam şudur:
$$ O\big( ( T X^{1 - 2\sigma_0} + (TX)^{2 - 2\sigma_0} ) \log^4 T \big) = O\big( T^{e(\sigma_0)} \log^4 T \big) . $$ {#eq:anrh-density-balance}
$X$'in seçimi iki terimi de $T^{e(\sigma_0)}$'a eşit yapar. İkinci toplamın katkısı $O(\log T)$'dir.

*Adım 4: sağ kenar.* $\sigma = 3$ üzerinde $|c'_n| \le \tau(n)$ olmak üzere $f = \sum_{n > X} c'_n n^{-s}$'dir. Demek ki $|f|^2 \le (\zeta(3)^2 - 1)^2 < 0.21$ ve $f = O(X^{-2} \log X)$'tir. Bu yüzden $-\log |h| \le 2 |f|^2$'dir ve bu kenarın katkısı $O(T X^{-4} \log^2 X) = O(T X^{1 - 2\sigma_0} \log^2 T)$'dir.

*Adım 5: yatay kenarlar.* $\sigma = 3$ üzerinde $h$'nin gerçek kısmı $0.7$'den büyüktür ve orada $|\arg h| < \frac\pi2$ ile başlarız. @prop:anxf-s-bound önermesindeki gibi $\arg h(\sigma + iT_j)$, $O(m + 1)$'dir; burada $m$, $\operatorname{Re} h(\sigma + iT_j)$'nin $[\frac12, 3]$ üzerindeki sıfırlarının sayısıdır. Bu gerçek kısım, $\frac12 ( h(z + iT_j) + \overline{h(\bar z + iT_j)} )$ holomorf fonksiyonuna genişler ve bu fonksiyon $|z - 3| \le \frac{11}{4}$ için $O(T^A)$'dır. Söz konusu sıfırların $3$'e uzaklığı en çok $\frac52$'dir. Demek ki Jensen formülü $m = O(\log T)$ verir.

Bu yüzden lemmanın sağ tarafı $O(T^{e(\sigma)} \log^4 T)$'dir ve Adım 2 gereğince blokta $O(T^{e(\sigma)} \log^5 T)$ sıfır vardır.
:::

Demek ki sabit tutulan bir $\sigma > \frac12$ için hemen hemen bütün sıfırlar $\sigma$'nın solundadır.

## Daha iyi üsler

Bir yoğunluk kestirimini $N(\sigma, T) = O_\varepsilon(T^{A(\sigma)(1 - \sigma) + \varepsilon})$ biçiminde yazarız. Carlson'da $A = 4\sigma$'dır. Ingham'ın, Huxley'nin ve Guth ile Maynard'ın sınırları ispatsız ifade edilmiştir. Ortadaki dört sütun $A(\sigma)(1 - \sigma)$ üssünü gösterir.

| Yıl | $A(\sigma)$ | $\sigma = 0.6$ | $0.7$ | $0.8$ | $0.9$ | Kaynak |
| --- | --- | --- | --- | --- | --- | --- |
| 1921 | $4\sigma$ | 0.960 | 0.840 | 0.640 | 0.360 | Carlson [@carlson1921] |
| 1940 | $\frac{3}{2 - \sigma}$ | 0.857 | 0.692 | 0.500 | 0.273 | Ingham [@ingham1940] |
| 1972 | $\frac{3}{3\sigma - 1}$ | 1.500 | 0.818 | 0.429 | 0.176 | Huxley [@huxley1972] |
| 2026 | $\frac{15}{3 + 5\sigma}$ | 1.000 | 0.692 | 0.429 | 0.200 | Guth ve Maynard [@guthmaynard2026] |
|  | $2$ | 0.800 | 0.600 | 0.400 | 0.200 | ispatı bütün $\sigma$'ları kapsamıyor |

Bunlardan, $\sigma \le \frac{7}{10}$ için Ingham'ın sınırı, $\frac{7}{10} \le \sigma \le \frac45$ için yeni sınır, oradan sonra ise Huxley'nin sınırı en iyisidir (@fig:anrh-density).

::: figure fig:anrh-density {fig=t3-anrh-density width=0.95}
$T$'nin üsleri. $\sigma = \frac34$'te yukarıdan aşağıya: Carlson (kısa kesikli), Ingham ve Huxley (uzun kesikli, orada buluşurlar), Guth ve Maynard (düz), yoğunluk hipotezi (noktalı).
:::

Asallar için $A(\sigma)$'nın en büyük değeri önemlidir. Ingham ve Huxley ile bu, $\sigma = \frac34$'te $\frac{12}{5}$'tir. Guth ve Maynard'ın sınırıyla $\sigma = \frac{7}{10}$'da $\frac{30}{13}$'tür.

::: definition def:anrh-density-hypothesis (Yoğunluk hipotezi)
[[density-hypothesis|**Yoğunluk hipotezi**]] (density hypothesis) şunu söyler: her $\varepsilon > 0$ için, $\frac12 \le \sigma \le 1$ ve $T \ge 2$ olduğunda
$$ N(\sigma, T) = O_\varepsilon\big( T^{2(1 - \sigma) + \varepsilon} \big) . $$ {#eq:anrh-density-hypothesis}
:::

Riemann hipotezi bunu gerektirir, çünkü o zaman $\sigma > \frac12$ için $N(\sigma, T) = 0$'dır. $\sigma \ge \frac56$ için bilinmektedir, çünkü orada Huxley'nin $A(\sigma)$'sı en çok 2'dir.

::: check chk:anrh-density
1. $\rho = 0.8 + 5i$, $a = \frac12$ ve $b = 2$ olmak üzere $f(s) = s - \rho$ için, 0'dan 10'a kadar yüksekliklerde @eq:anrh-littlewood eşitliğinin sol tarafını bulun.
2. İspatın Adım 3'ünde, $X = 1$ için sınıra ne olur?
3. $\frac{3}{2 - \sigma} = \frac{15}{3 + 5\sigma}$ olan $\sigma$'yı bulun.
:::
