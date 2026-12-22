---
title: Çözümler
source: content/N10-dynamical-systems/07-logistic-family/solutions.md
source_hash: "7363f3ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:logi-family
1. $p_\mu$ sabit noktası $1 < \mu \le 3$ için çeker. $\mu < 3$ için çarpan $(-1, 1)$ aralığındadır, $\mu = 3$ için ise @thm:logi-global bunu verir. $\mu = 1 + hr$ alınca bu, $0 < h \le 2/r$ demektir.
2. $\mu = 2.5$ için $p_\mu = 0.6$ ve çarpan $2 - \mu = -0.5$'tir. $\mu = 4$ için $p_\mu = \frac34$ ve çarpan $-2$'dir.
3. $I$ üzerinde $f$ azalır, bu yüzden yörüngeleri $p_\mu$'nün bir yanından öbür yanına sıçrar ve @lem:logi-monotone ona uygulanamaz. $f^2$ dönüşümü $I$ üzerinde artar ve lemma uygulanır.
:::

::: answer chk:logi-period-doubling
1. Çevrim $\{ \frac12, \frac{1 + \sqrt5}{4} \} = \{ 0.5, 0.809 \}$ kümesidir ve çarpanı $5 - (\sqrt5)^2 = 0$'dır.
2. Çarpan $5 - 6 = -1$'dir. Çevrim çekmeyi bırakır ve yakınında çeken bir $4$-çevrimi doğar.
3. Evet. Her $\mu > 3$ bir $2$-çevrimi verir, burada $\{ \frac37, \frac67 \}$. Ama çarpanı $-\frac54$ onun ittiğini gösterir.
:::

::: answer chk:logi-sharkovskii
1. $7 \triangleright 10 \triangleright 12 \triangleright 24 \triangleright 96 \triangleright 64 \triangleright 1$, çünkü $10 = 2 \cdot 5$, $12 = 4 \cdot 3$, $24 = 8 \cdot 3$ ve $96 = 32 \cdot 3$.
2. Burada $20 = 4 \cdot 5$. Bu periyot $40 = 8 \cdot 5$, $28 = 4 \cdot 7$ ve $16$'yı gerektirir. Kendinden önce gelen $3$ ve $5$'i gerektirmez.
3. Hayır. $6 = 2 \cdot 3$, $10 = 2 \cdot 5$'ten önce gelir, bu yüzden asal periyodu $6$ olan bir nokta asal periyodu $10$ olan bir noktayı gerektirir.
:::

::: answer chk:logi-li-yorke
1. $3.835 > 1 + \sqrt8$ olduğundan dönüşümün bir $3$-çevrimi vardır, dolayısıyla her periyot vardır. @cor:logi-one-cycle gereğince yalnızca $3$-çevrimi çeker.
2. Hayır. $|f^n(x) - f^n(y)|$ uzaklığı her $n$ için $q_2 - q_1$'e eşittir, bu yüzden alt limiti pozitiftir.
3. Zorunlu değil. Varsayım periyodu $3$ olan bir nokta ister ve asal periyodu $5$ olan bir nokta onu gerektirmez (@exr:logi-period-five).
:::

::: answer chk:logi-schwarzian
1. $e^x$ için bütün türevler $e^x$'tir ve $S f = 1 - \frac32 = -\frac12$. $x^3$ için $S f = 6/(3x^2) - \frac32 (6x/(3x^2))^2 = 2/x^2 - 6/x^2 = -4/x^2$.
2. Negatif. @prop:logi-schwarzian-composition iki kez uygulanır.
3. $\frac12$ kritik noktası ve onunla birlikte çevrimin noktaları.
:::

::: answer chk:logi-feigenbaum
1. $\mu_5 \approx \mu_4 + (\mu_4 - \mu_3)/\delta = 3.564407 + 0.020317/4.669 = 3.568758$. Tablo $3.568759$ verir.
2. $\mu_\infty \approx s_3 + (s_3 - s_2)/(\delta - 1) = 3.5546409 + 0.0560792/3.6692 = 3.569925$. Bu, gerçek değerin $2 \cdot 10^{-5}$ altındadır.
3. Çarpan @prop:logi-superstable gereğince $0$'dır. Hayır: aynı önerme, $4$-çevriminin tek çeken çevrim olduğunu gösterir.
:::

::: answer chk:logi-kneading
1. $RRR\ldots$ daha büyüktür: ortak kısım $RR$'de iki $R$ harfi vardır ve $L < R$. $RLLL\ldots$ daha büyüktür: ortak kısım $RLL$'de tek bir $R$ harfi vardır, bu yüzden dördüncü harflerin sırası ters döner.
2. @thm:logi-global ispatı, $f_\mu$ dönüşümünün $I = [\frac12, \frac{\mu}{4}]$ aralığını kendi içine gönderdiğini gösterir, yani her $k$ için $f_\mu^k(\frac12) \ge \frac12$. Bir $k \ge 1$ için eşitlik, $\frac12$ noktasını sabit nokta olmayan bir çevrime koyardı, çünkü $f_\mu(\frac12) = \frac{\mu}{4} > \frac12$. $\mu \le 3$ için bütün yörüngeler sabit noktalara yakınsar, bu yüzden böyle bir çevrim yoktur. Dolayısıyla her harf $R$'dir.
3. $W_3 = RLRRRLR$ içinde beş $R$ harfi vardır, bu yüzden $x = L$ ve $W_4 = RLRRRLR\,L\,RLRRRLR$.
:::

## Alıştırmalar

::: solution exr:logi-fixed-multipliers
1. $2 - \mu$ çarpanı $\mu = 2$ için sıfırdır, orada $p_2 = \frac12$. $\mu = \frac52$ için $-\frac12$'ye eşittir.
2. $f_\mu$ dönüşümünün sabit noktaları $f_\mu^2$ dönüşümünün de sabit noktalarıdır, bu yüzden $f_\mu(x) - x = -x (\mu x - \mu + 1)$ ifadesi $f_\mu^2(x) - x$ ifadesini böler. Açınca şu bulunur:
$$ f_\mu^2(x) - x = -x (\mu x - \mu + 1) \bigl( \mu^2 x^2 - \mu (\mu + 1) x + \mu + 1 \bigr) . $$
$\mu = 3$ için ikinci dereceden çarpan $9x^2 - 12x + 4 = (3x - 2)^2$ olur ve $\mu x - \mu + 1 = 3x - 2$.
3. Ortalama değer teoremi gereğince $f_\mu(x) - p_\mu = f_\mu'(\xi)(x - p_\mu)$, burada $\xi$, $x$ ile $p_\mu$ arasındadır. $p_\mu$ yakınında $f_\mu'(\xi)$, $2 - \mu$'ye yakındır, bu yüzden $\mu < 2$ için pozitif, $\mu > 2$ için negatiftir. İlk durumda $f_\mu(x) - p_\mu$ ile $x - p_\mu$ aynı işaretlidir, ikincisinde ters işaretlidir. $p_\mu$ çektiği için yörünge $p_\mu$ yakınında kalır.
:::

::: solution exr:logi-seven-halves
1. $f(\frac37) = \frac72 \cdot \frac37 \cdot \frac47 = \frac67$ ve $f(\frac67) = \frac72 \cdot \frac67 \cdot \frac17 = \frac37$. Formülde $(\mu + 1)(\mu - 3) = \frac92 \cdot \frac12 = \frac94$ ve $q_{1,2} = (\frac92 \mp \frac32)/7 = \frac37, \frac67$.
2. $f'(x) = \frac72 (1 - 2x)$ ifadesinden $f'(\frac37) = \frac12$ ve $f'(\frac67) = -\frac52$ bulunur, çarpımları $-\frac54 = 5 - (\frac52)^2$. $p_\mu = \frac57$ sabit noktasının çarpanı $2 - \frac72 = -\frac32$'dir. İkisi de çekmez.
3. $\mu_2 = 3.449 < 3.5 < \mu_3 = 3.544$, bu yüzden çeken çevrimin periyodu $4$'tür. Sayısal olarak $0.38282$, $0.50088$, $0.82694$, $0.87500$.
:::

::: solution exr:logi-order
1. Sıra $3, 5, 7, 9, 11, 13, 15, 17$ ile başlar ve $16, 8, 4, 2, 1$ ile biter.
2. $6 = 2 \cdot 3$ periyodu, $m \ge 3$ tek sayıları dışında her sayıyı gerektirir. $9$ periyodu; $3$, $5$ ve $7$ dışında her sayıyı gerektirir. $16$ periyodu; $8$, $4$, $2$ ve $1$ sayılarını gerektirir.
3. Bir periyot $n = 2^a m$ olsun, $m \ge 3$ tek sayı. O zaman $n \triangleright 2^a (m + 2) \triangleright 2^a (m + 4) \triangleright \cdots$, bu yüzden @thm:logi-sharkovskii gereğince bunların hepsi periyottur. Bütün periyotlar $2$'nin kuvvetiyse ve $2^a$ bir periyotsa, $2$'nin daha küçük bütün kuvvetleri de periyottur. Yani küme, en büyük periyot $2^a$ için $\{ 1, 2, \ldots, 2^a \}$, en büyük periyot yoksa $2$'nin bütün kuvvetleridir.
:::

::: solution exr:logi-euler
1. $y_{n+1} = (1 + hr) y_n - hr \, y_n^2/K = \mu y_n \bigl( 1 - hr \, y_n/(\mu K) \bigr)$. $hr/(\mu K)$ ile çarpınca $x_{n+1} = \mu x_n (1 - x_n)$ bulunur.
2. $f_\mu$ dönüşümü $[0, 1]$ aralığını ancak ve ancak $\mu/4 \le 1$, yani $h \le 3/r$ ise kendi içine gönderir. $h > 3/r$ için $x_0 = \frac12$ noktası $x_1 = \mu/4 > 1$ ve $x_2 < 0$ verir. $x < 0$ için $f_\mu(x) = \mu x (1 - x) < \mu x < x$, bu yüzden $x_n$ azalır ve $0$'ın altında sabit nokta olmadığından $-\infty$'a ıraksar. $y_n$ nüfusu negatif olur.
3. Burada $\mu = 3.2$ ve şema $q_1 = 0.51304$, $q_2 = 0.79946$ olan $2$-çevrimine yakınsar (@exr:logi-two-cycle-global). $y = \mu K x/(hr) = 1.4545 x$ ile değerler $0.7462$ ve $1.1628$ olur, kapasite $1$'in iki yanındadır.
:::

::: solution exr:logi-superstable-two
1. $f_\mu(\frac12) = \frac{\mu}{4}$ ve $f_\mu(\frac{\mu}{4}) = \mu^2 (4 - \mu)/16$. Bu, $\mu^2 (4 - \mu) = 8$, yani $\mu^3 - 4\mu^2 + 8 = 0$ iken $\frac12$'ye eşittir ve $(\mu - 2)(\mu^2 - 2\mu - 4) = \mu^3 - 4\mu^2 + 8$.
2. Kökler $2$ ve $1 \pm \sqrt5$'tir. Yalnızca $1 + \sqrt5 = 3.236$ değeri $(2, 4]$ içindedir ve orada $f_\mu(\frac12) = \frac{1 + \sqrt5}{4} \ne \frac12$, bu yüzden asal periyot $2$'dir. Ayrıca $3 < 3.236 < 3.449$.
3. $\mu = 1 + \sqrt5$ için $(\mu + 1)(\mu - 3) = (2 + \sqrt5)(\sqrt5 - 2) = 1$, bu yüzden $q_{1,2} = (2 + \sqrt5 \mp 1)/(2 + 2\sqrt5)$. Buradan $q_1 = \frac12$ ve $q_2 = (3 + \sqrt5)/(2 + 2\sqrt5) = \frac{1 + \sqrt5}{4}$ bulunur. Çarpan $5 - (\sqrt5)^2 = 0$'dır.
:::

::: solution exr:logi-schwarzian-examples
1. $f' = \mu (1 - 2x)$, $f'' = -2\mu$ ve $f''' = 0$, bu yüzden $S f = -\frac32 \bigl( 2/(1 - 2x) \bigr)^2 = -6/(1 - 2x)^2$.
2. $f' = 3(x^2 - 1)$, $f'' = 6x$, $f''' = 6$, dolayısıyla şu bulunur:
$$ S f = \frac{2}{x^2 - 1} - \frac32 \cdot \frac{4x^2}{(x^2 - 1)^2} = -\frac{2(2x^2 + 1)}{(x^2 - 1)^2} < 0 . $$
3. $\Delta = ad - bc$ ile $f' = \Delta/(cx + d)^2$, $f''/f' = -2c/(cx + d)$ ve $f'''/f' = 6c^2/(cx + d)^2$. Böylece $S f = 6c^2/(cx + d)^2 - \frac32 \cdot 4c^2/(cx + d)^2 = 0$.
4. $f'(x) = a \prod_i (x - a_i)$ yazın; burada $a_i$ sayıları gerçektir ve en az bir tane vardır. O zaman $N = f''/f' = \sum_i 1/(x - a_i)$ ve $N' = -\sum_i 1/(x - a_i)^2 < 0$, bu yüzden $S f = N' - \frac12 N^2 < 0$.
5. $f' = 3x^2 + 1$, $f'' = 6x$, $f''' = 6$, bu yüzden $S f(0) = 6 > 0$. $f'$'nin kökleri $\pm i/\sqrt3$'tür ve gerçek değildir.
:::

::: solution exr:logi-period-three-hand
1. Değerler $0 \mapsto \frac12 \mapsto 1 \mapsto 0$ çevrimini verir. $[0, \frac12]$ üzerinde $f(x) = \frac12 + x > x$, $[\frac12, 1]$ üzerinde $f(x) = 2 - 2x$ ve sabit nokta $\frac23$.
2. $f(\frac13) = \frac56$ ve $f(\frac56) = 2 - \frac53 = \frac13$.
3. $f(I) = J$ ve $f(J) = [0, 1]$, bu yüzden $I \to J$, $J \to I$ ve $J \to J$. $x \in I$ noktası döngüyü izlesin. O zaman $x_1 = \frac12 + x$, $x_2 = 2 - 2x_1 = 1 - 2x$, $x_3 = 2 - 2x_2 = 4x$ ve $x_4 = 2 - 8x$. $x_4 = x$ koyunca $x = \frac29$ bulunur ve $\frac29, \frac{13}{18}, \frac59, \frac89$ yörüngesi döngüyü izler. Dört nokta farklıdır, bu yüzden asal periyot $4$'tür.
4. Her $n \ge 1$, @thm:logi-period-three gereğince.
:::

::: solution exr:logi-newton-superstable
1. $G$, @exr:logi-superstable-two alıştırmasının 1. maddesinden gelir. @eq:logi-parameter-derivative eşitliklerinde $x_1 = \frac{\mu}{4}$ ve $x_1' = \frac14$, ayrıca $x_2' = \frac{\mu}{4}(1 - \frac{\mu}{4}) + \mu (1 - \frac{\mu}{2}) \frac14 = \frac{\mu}{2} - \frac{3\mu^2}{16}$ ve bu $G'(\mu)$'dür.
2. $G(3.2) = 0.012$ ve $G'(3.2) = -0.32$, bu yüzden adım $3.2375$ verir, hata $1.4 \cdot 10^{-3}$. Sonraki iki adım $3.2360701$ ve $3.2360679775$ verir, hatalar $2 \cdot 10^{-6}$ ve $5 \cdot 10^{-12}$.
3. $G'$, $\mu = \frac83$ için sıfırdır ve orada $G$'nin maksimumu $\frac{16}{27} - \frac12 > 0$'dır. Bu noktanın yakınında $G/G'$ adımı çok büyüktür: $2.7$'den başlayınca $8.17$'ye, yani $[0, 4]$ dışına götürür.
:::

::: solution exr:logi-doubling-operator
1. $D(\mathrm{id})(x) = \frac23 + x$ ($[0, \frac13]$ üzerinde), $2 - 3x$ ($[\frac13, \frac23]$ üzerinde) ve $x - \frac23$ ($[\frac23, 1]$ üzerinde). Sabit nokta $\frac12$'dir. $x \in [0, \frac13]$ noktası $\frac23 + x$'e ve geri $x$'e gider, bu yüzden asal periyodu $2$'dir. Asal periyotlar $\{ 1, 2 \} = \{ 1 \} \cup 2 \{ 1 \}$ kümesidir.
2. Burada $S$, $3$ dışındaki her sayıyı içerir ve $D g$ dönüşümünün periyotları $1$ ile $k \ne 3$ için $2k$ sayılarıdır. Yani $10$, $12$ ve $20$ periyottur, $3$ ve $6$ değildir.
3. İspat, $z$ dışındaki her periyodik noktanın dış üçte birlik kısımlarda olduğunu ve çift asal periyodu olduğunu gösterir. $F$ bu kısımları birbiriyle değiştirdiği için dış üçte birlik kısımlarda sabit nokta yoktur. Yani $z$ tek sabit noktadır ve tek sayı olan başka periyot yoktur.
:::

::: solution exr:logi-kneading-word
1. Yörünge $0.87464$, $0.38360$, $0.82724$, $0.5$ olduğundan $K = RLRC$.
2. $s_1$'in altında $RRR\ldots$, üstünde $RLRL\ldots$ olur. İkinci nokta $f_\mu^2(\frac12)$, $s_1$'de $\frac12$'yi keser ve yörünge $2$-çevrimini izler. Bu çevrimin $q_1$ noktası $s_1$'den önce $\frac12$'nin üstünde, sonra altındadır.
3. $\ell_n$ uzunluğu $\ell_1 = 1$ ve $\ell_{n+1} = 2 \ell_n + 1$ sağlar, bu yüzden $\ell_n = 2^n - 1$. $W_n$ içindeki $R$ harflerinin sayısı $r_n$ olsun, $r_1 = 1$. $r_n$ tek sayıysa $x = L$ ve $r_{n+1} = 2 r_n$ çifttir. $r_n$ çiftse $x = R$ ve $r_{n+1} = 2 r_n + 1$ tek sayıdır. Yani $r_n$ ancak ve ancak $n$ tek sayıysa tek sayıdır ve $x$, $n$ tek sayıyken $L$, çift sayıyken $R$'dir.
:::

::: solution exr:logi-tent-periods
1. $n = 1$ için bu tanımdır. $T$ dönüşümü her $[k 2^{-n}, (k + 1) 2^{-n}]$ aralığını $\pm 2$ eğimle doğrusal olarak bir $[k' 2^{-(n-1)}, (k' + 1) 2^{-(n-1)}]$ aralığının üzerine gönderir ve $T^{n-1}$ bunu tümevarımla $\pm 2^{n-1}$ eğimle $[0, 1]$ üzerine gönderir. $2^n$ aralığın her birinde $T^n(x) - x$ kesin monotondur ve işaret değiştirir, bu yüzden bir kez sıfır olur. $0 < j < 2^n$ için ortak uç nokta $j 2^{-n}$ sabit değildir, çünkü $T^n$ onu $0$ ya da $1$'e gönderir. Yani $2^n$ sabit nokta vardır ve $h$ eşlenikliği bunları $f_4^n$'nin sabit noktalarına taşır.
2. $T^3$'ün $8$ sabit noktası vardır: $T$'nin $0$ ve $\frac23$ sabit noktaları ve iki $3$-çevrimi, $\frac27 \mapsto \frac47 \mapsto \frac67$ ile $\frac29 \mapsto \frac49 \mapsto \frac89$. $h(x) = \sin^2(\pi x/2)$ ile bunlar $\sin^2(\pi/7), \sin^2(2\pi/7), \sin^2(3\pi/7) = 0.1883, 0.6113, 0.9505$ ve $\sin^2(\pi/9), \sin^2(2\pi/9), \sin^2(4\pi/9) = 0.1170, 0.4132, 0.9698$ olur.
3. $0$ sabit noktasının çarpanı $4$'tür. $f_4$ dönüşümünün $(0, 1)$ içindeki bir çevrimi, $T$ dönüşümünün $(0, 1)$ içindeki ve $\frac12$'den kaçınan bir çevriminden gelir, çünkü $\frac12 \mapsto 1 \mapsto 0$. Orada $h$ türevlenebilirdir ve $h' \ne 0$ olur; $f_4^n \circ h = h \circ T^n$ eşitliğine uygulanan zincir kuralı çarpanın $(T^n)' = \pm 2^n$ olduğunu gösterir. Yani her çevrim iter.
:::

::: solution exr:logi-feigenbaum-compute
1. `Superstable(15)`, $s_0, \ldots, s_{11}$ değerlerini ve $n = 12$ için `Newton` hatasını döndürür. $s_{12} - s_{11}$ farkı yaklaşık $5 \cdot 10^{-8}$'dir ve $G$, $4096$ adımlık bir yörünge boyunca hesaplanır. Kökün yakınında yuvarlama hatası, $10^{-15} \mu$ büyüklüğünde bir adımın çözebileceğinden büyüktür, bu yüzden adımlar toleransın altına hiç inmez. Oranlar $\delta_9 = 4.669201157$ ve $\delta_{10} = 4.669201190$'dır, yani $\delta$ yaklaşık yedi basamağa kadar bulunur.
2. Oranlar $-2.6547$, $-2.5318$, $-2.5087$, $-2.5041$, $-2.5032$, $-2.50296$, $-2.50292$, $-2.502910$, $-2.5029084$, $-2.5029079$'dur. Sonuncusu $-\alpha = -2.5029078750$ ile yedi basamağa kadar uyuşur.
3. Sinüs ailesi $s_1 = 0.7777338$, $s_2 = 0.8463822$, $s_3 = 0.8614504$, $s_4 = 0.8646942$ ve $4.0457$, $4.5559$, $4.6452$, $4.6641$, $4.6681$, $4.66897$, $4.66915$, $4.66919$, $4.669199$ oranlarını verir. İlk oranlar lojistik ailenin oranlarından farklı olsa da, @thm:logi-feigenbaum gereğince aynı $\delta$'ya yakınsarlar.
:::

::: solution exr:logi-lean
```lean
import Mathlib.Dynamics.PeriodicPts.Lemmas
import Mathlib.Algebra.Order.Field.Rat
import Mathlib.Tactic.NormNum

/-- The logistic map with `μ = 7/2`, on the rationals. -/
def logi (x : ℚ) : ℚ := 7 / 2 * x * (1 - x)

theorem logi_three : logi (3 / 7) = 6 / 7 := by
  norm_num [logi]

theorem logi_six : logi (6 / 7) = 3 / 7 := by
  norm_num [logi]

theorem logi_isPeriodicPt : Function.IsPeriodicPt logi 2 (3 / 7) := by
  show logi^[2] (3 / 7) = 3 / 7
  rw [Function.iterate_succ_apply', Function.iterate_one, logi_three, logi_six]

theorem logi_not_fixed : ¬ Function.IsFixedPt logi (3 / 7) := by
  intro h
  have h' : logi (3 / 7) = 3 / 7 := h
  rw [logi_three] at h'
  norm_num at h'

theorem logi_minimalPeriod : Function.minimalPeriod logi (3 / 7) = 2 :=
  Function.minimalPeriod_eq_prime logi_isPeriodicPt logi_not_fixed
```

Dosya Mathlib ile kontrol edildi.
:::

::: solution exr:logi-two-cycle-global
1. $f_\mu$ dönüşümü $I$ üzerinde azalır, $f_\mu(\frac12) = \frac{\mu}{4}$ ve $f_\mu(\frac{\mu}{4}) = \mu^2 (4 - \mu)/16$. @exr:logi-superstable-two gereğince bu değer ancak ve ancak $(\mu - 2)(\mu^2 - 2\mu - 4) \le 0$ ise en az $\frac12$'dir ve bu koşul $2 \le \mu \le 1 + \sqrt5$ için sağlanır. Yani $f_\mu(I) \subseteq I$ ve $I$'nın iki azalan dönüşümünün bileşkesi olan $f_\mu^2$, $I$ üzerinde artar.
2. $q_1 \ge \frac12$ ifadesi $1 \ge \sqrt{(\mu + 1)(\mu - 3)}$, yani $\mu^2 - 2\mu - 4 \le 0$ demektir. Ayrıca $q_2 = f_\mu(q_1) \le \frac{\mu}{4}$ ve @prop:logi-two-cycle gereğince $q_1 < p_\mu < q_2$. $f_\mu^2$ dönüşümünün sabit noktaları $0$, $p_\mu$, $q_1$ ve $q_2$'dir ve $0 \notin I$.
3. $f_\mu^2(x) - x$ ifadesinin dört kökü farklıdır, bu yüzden her biri basittir ve her birinde işaret değişir. $p_\mu$ noktasında $f_\mu^2$ dönüşümünün eğimi $(2 - \mu)^2 > 1$'dir, bu yüzden $f_\mu^2(x) - x$ orada negatiften pozitife geçer. Yani $[\frac12, q_1)$ üzerinde pozitif, $(q_1, p_\mu)$ üzerinde negatif, $(p_\mu, q_2)$ üzerinde pozitif ve $(q_2, \frac{\mu}{4}]$ üzerinde negatiftir. $f_\mu^2$, $I$ üzerinde arttığı ve $q_1$, $p_\mu$, $q_2$ noktalarını sabitlediği için $[\frac12, q_1]$, $[q_1, p_\mu]$, $[p_\mu, q_2]$ ve $[q_2, \frac{\mu}{4}]$ aralıklarının her birini kendi içine gönderir. Bunların her birine uygulanan @lem:logi-monotone ve yukarıdaki işaretler gereğince $[\frac12, p_\mu)$ noktalarının yörüngeleri $q_1$'e, $(p_\mu, \frac{\mu}{4}]$ noktalarının yörüngeleri $q_2$'ye yakınsar.
4. $x \in (0, 1)$ için $f_\mu(x) \in (0, \frac{\mu}{4}]$. Bu değer $\frac12$'nin altındaysa yörünge $\frac12$'nin altında kaldıkça artar, çünkü $(0, p_\mu)$ üzerinde $f_\mu(t) > t$. Orada sabit nokta olmadığından $\frac12$'nin altında yakınsayamaz. Yani bir $f_\mu^k(x)$ değeri $I$ içindedir. 3. madde gereğince bu nokta $p_\mu$ değilse, $f_\mu^2$ altındaki yörüngesi $q_1$'e ya da $q_2$'ye yakınsar ve o zaman bu noktanın $f_\mu^{2n+1}$ değerleri çevrimin öbür noktasına yakınsar.
:::

::: solution exr:logi-period-five
1. $1 \mapsto 3 \mapsto 4 \mapsto 2 \mapsto 5 \mapsto 1$.
2. $f(I_1) = [3, 5] = I_3 \cup I_4$, $f(I_2) = [4, 5] = I_4$, $f(I_3) = [2, 4] = I_2 \cup I_3$ ve $f(I_4) = [1, 2] = I_1$. Yani ayrıtlar $I_1 \to I_3$, $I_1 \to I_4$, $I_2 \to I_4$, $I_3 \to I_2$, $I_3 \to I_3$ ve $I_4 \to I_1$.
3. $I_1$'i yalnızca $I_4$ örter, $I_4$'ü yalnızca $I_1$ ve $I_2$ örter. Yani $I_1 \to A \to B \to I_1$ döngüsü $B = I_4$ ve $A \in \{ I_1, I_2 \}$ ister, ama $I_1$ bunların hiçbirini örtmez. $I_2$ üzerinden geçen döngü $I_2 \to I_4 \to I_1 \to I_2$'dir ve $I_1$, $I_2$'yi örtmez. $I_4$ üzerinden geçen döngü $I_1$'den geçer. Yani $3$ uzunluğunda bir döngü $I_3$ içinde kalır. $I_3$ üzerinde $f(x) = 10 - 2x$, sabit nokta $\frac{10}{3}$ ve $|f(x) - \frac{10}{3}| = 2 |x - \frac{10}{3}|$. Yani $I_3$'ün diğer her noktası onu terk eder.
4. $1, \ldots, 5$ tam sayılarının periyodu $5$'tir, bu yüzden asal periyodu $3$ olan bir nokta ve görüntüleri $I_i$ aralıklarının içinde kalır. Her $f(I_i)$ tam aralıkların birleşimidir, bu yüzden $x \in I_i$ ve $f(x)$, $I_j$ içindeyse $I_i \to I_j$. Yörünge bu yüzden $3$ uzunluğunda bir döngüyü izler ve 3. madde gereğince bu, onun $\frac{10}{3}$ sabit noktası olmasını gerektirir. Yani asal periyodu $3$ olan bir nokta yoktur, ama asal periyodu $5$ olan bir nokta vardır.
:::

::: solution exr:logi-convex
1. $N = f''/f'$ olsun, böylece $(\log |f'|)' = N$. O zaman $u' = -\frac12 u N$ ve $u'' = -\frac12 (u' N + u N') = u \bigl( \frac14 N^2 - \frac12 N' \bigr)$. Yani $-2u''/u = N' - \frac12 N^2 = S f$, @eq:logi-schwarzian-n gereğince.
2. $|f'|$ için $x$ noktasındaki pozitif bir yerel minimum, $u$ için bir yerel maksimumdur ve bu $u''(x) \le 0$ ister. Ama $S f < 0$ olduğundan $u'' > 0$.
3. $x < \frac12$ üzerinde $f_\mu$ için $u = (\mu (1 - 2x))^{-1/2}$ ve $u'' = 3\mu^2 (\mu (1 - 2x))^{-5/2}$, bu yüzden $-2u''/u = -6/(1 - 2x)^2$. $x > \frac12$ durumu aynıdır. Bir Möbius dönüşümü için $u = |cx + d|/\sqrt{|ad - bc|}$ ve bu, $-d/c$ noktasının her iki yanında doğrusaldır, bu yüzden $S f = 0$.
:::

::: solution exr:logi-sharkovskii-full
1. $x_1 < \cdots < x_n$ çevrim olsun ve $j$, $f(x_j) > x_j$ olan en büyük indis olsun, böylece $I = [x_j, x_{j+1}]$ kendini örter. Sharkovskii'nin argümanı, çevrimin noktaları arasında $I \to K \to I$ olacak şekilde ikinci bir $K$ aralığı bulur. Döngü, $f(y) \in K$ ve $f^2(y) = y$ olan bir $y \in I$ verir. $y$ sabit olsaydı, boş ya da çevrimin bir noktası olan $I \cap K$ içinde olurdu ve çevrimin noktalarının asal periyodu $n \ge 2$'dir. Yani $y$'nin asal periyodu $2$'dir.
2. $m$, $1$'den büyük periyotlar arasında tek sayı olanların en küçüğü olsun. $I_1$'den $k$ adımda örtülen aralıkların her adımda bir artarak büyüdüğü tümevarımla gösterilir ve bu, $I_1 \to \cdots \to I_{m-1}$ döngüsünü verir. Ayrıca $I_{m-1}$'in, $j$ tek sayı olmak üzere her $I_j$'yi örttüğü gösterilir. Daha kısa bir döngünün tekrarı olmayan ve $I_1 \to I_1 \to \cdots$ olmayan $k$ uzunluğunda bir döngü düşünün. @thm:logi-period-three ispatındaki gibi, verdiği nokta çevrimin üzerinde değildir ve bu yüzden asal periyodu $k$'dir.
3. $b = a$ ve $m' > m$ için $g = f^{2^a}$ alın. $g$ altında noktanın asal periyodu $m$'dir ve tek sayı durumu, $g$ altında asal periyodu $m'$ olan bir nokta verir. @lem:logi-iterate-period gereğince bunun $f$ altındaki asal periyodu $c \le a$ için $2^c m'$'dür. $c < a$ ise $2^c m'$, $f$ dönüşümünün bir asal periyodudur ve $2^c m'$ ile $2^a m'$ için uygulanan $b > a$ durumu asal periyot $2^a m'$'yi verir.
:::

::: solution exr:logi-li-yorke-chaos
1. $x < y < z$ bir $3$-çevrimi için ya $f(x) = y$, $f(y) = z$, $f(z) = x$ ve $a = x$ için $f^3(a) = a$ olur, ya da çevrim ters yönde işler ve $a = z$ ters eşitsizlikleri verir. $f^3(a) < a$ olan bir nokta varsayımı sağlar ve periyodu $3$ olan bir periyodik nokta değildir, hatta hiç periyodik olmayabilir.
2. Onların lemmaları şunu söyler: kompakt aralıklar için $f(I) \supseteq J$ ise bir kompakt $Q \subseteq I$ aralığı için $J = f(Q)$ olur ve $f(I_n) \supseteq I_{n+1}$ olan bir $I_n$ aralıklar dizisi için her $n$'de $f^n(x) \in I_n$ olan bir $x$ noktası vardır. Birincisi @prop:logi-covering önermesinin 2. maddesidir, ikincisi 3. maddenin sonsuz diziler için olan biçimidir.
3. Bir parametre aralığındaki her $r$ için $K = [b, c]$ ve $L = [a, b]$ aralıklarından bir dizi seçerler. Bu dizide $L$ yalnızca $n = k^2$ kare zamanlarında ve sıklığı $r$ ile belirlenen biçimde görünür. Lemma, her diziyi izleyen bir nokta verir. İki farklı parametre, sonsuz çoklukta kare zamanında ayrışan diziler verir ve bunun üst limiti pozitif tuttuğunu gösterirler. Kareler arasında iki nokta, giderek uzayan dilimler boyunca birlikte $K$ içinde dolaşır ve bunun iki yörüngeyi yaklaştırdığını, yani alt limiti $0$ yaptığını gösterirler.
4. $x \in S$ bir çevrime yakınsasaydı, çevrimin öyle bir $p$ noktası olurdu ki $f^n(x) - f^n(p) \to 0$. O zaman $\limsup |f^n(x) - f^n(p)| = 0$ olurdu ve teorem bunu dışlar.
:::
