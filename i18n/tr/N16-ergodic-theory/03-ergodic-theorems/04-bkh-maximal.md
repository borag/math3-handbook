---
title: "Maksimal ergodik teorem"
source: content/N16-ergodic-theory/03-ergodic-theorems/04-bkh-maximal.md
source_hash: "30ab7869"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L^2$ içinde yakınsaklık, $A_N f$'nin büyük bir küme üzerinde limitine yakın olduğunu söyler, ama bu küme $N$ ile değişebilir. Hemen hemen her noktada bir limit elde etmek için bütün $N$'leri aynı anda denetlemeliyiz. Bu yüzden, ortalamalardan birinin büyük olduğu noktaların kümesinin ne kadar büyük olduğunu sorarız.

::: theorem thm:bkh-maximal (Maksimal ergodik teorem)
$f \in L^1(\mu)$ gerçek değerli olsun ve $E = \{ x : \sup_{N \ge 1} A_N f(x) > 0 \}$ olsun. O zaman
$$ \int_E f \, d\mu \ge 0 . $$ {#eq:bkh-maximal}
:::

Bu, **maksimal ergodik teorem**dir (maximal ergodic theorem). İspat Garsia'nındır [@garsia1965]. Yalnızca $f \mapsto f \circ T$ işleminin sırayı ve integrali koruduğunu kullanır, dolayısıyla $T$'nin tersinir ya da ergodik olması gerekmez.

::: proof
$M_N = \max(S_0 f, S_1 f, \dots, S_N f)$ olsun. Bu fonksiyon integrallenebilirdir ve $M_N \ge S_0 f = 0$'dır. $E_N = \{ M_N > 0 \}$ olsun. $1 \le n \le N$ için
$$ S_n f = f + (S_{n-1} f) \circ T \le f + M_N \circ T . $$
$E_N$'nin bir noktasında $M_N$ maksimumu $S_1 f, \dots, S_N f$ sayılarından biridir. Demek ki $E_N$ üzerinde $M_N \le f + M_N \circ T$ olur ve
$$ \int_{E_N} f \, d\mu \ge \int_{E_N} M_N \, d\mu - \int_{E_N} M_N \circ T \, d\mu \ge \int_X M_N \, d\mu - \int_X M_N \circ T \, d\mu = 0 . $$
İkinci adım, $E_N$ dışında $M_N = 0$ ve her yerde $M_N \circ T \ge 0$ olduğunu kullanır. Son adım @prop:mps-integral önermesidir. $E_N$ kümeleri artarak $E$'ye gider ve $\lvert f \rvert$ integrallenebilir bir sınırdır. Baskın yakınsaklıktan $\int_{E_N} f \, d\mu \to \int_E f \, d\mu$ olur.
:::

Bu teoremin bir resmi vardır. Bir yörüngeyi izleyin ve $S_0 f(x), S_1 f(x), \dots$ toplamlarını çizin. @eq:bkh-cocycle gereğince $T^n x$ noktası ancak ve ancak bir $m > n$ için $S_m f(x) > S_n f(x)$ ise $E$'dedir: daha sonraki bir toplam daha büyüktür. @fig:bkh-maximal bu anları işaretler. Bunlar bloklar oluşturur. İşaretli anlardan oluşan bir blok $a$'da başlasın ve $b$, ondan sonraki ilk işaretsiz an olsun. $S_b f(x) > S_a f(x)$ olduğunu ileri sürüyoruz. $m$, $[a, b]$ içinde toplamın bu aralıktaki en büyük değerini aldığı son an olsun. $m < b$ ise $m$ işaretlidir, dolayısıyla daha sonraki bir toplam $S_m f(x)$'ten büyüktür. $m$'nin seçiminden bu toplam $b$'den sonra gelir ve $S_b f(x)$'ten büyüktür. Bu, $b$'yi işaretlerdi. Demek ki $m = b$'dir. $a$ işaretli olduğundan daha sonraki bir toplam $S_a f(x)$'ten büyüktür. Bu toplam, ister $b$'den önce ister $b$'den sonra gelsin, en çok $S_b f(x)$'tir.

Demek ki $f$'nin değerlerinin $E$'deki anlardan oluşan, bitmiş her blok üzerindeki toplamı pozitiftir. $E$ üzerindeki integralinin negatif olmaması bundandır.

::: figure fig:bkh-maximal {fig=n16-bkh-maximal width=0.95}
Bir yörünge boyunca $S_n f(x)$ toplamları. Daha sonraki bir toplam daha büyükse $n$ anı işaretlidir. İşaretli anlardan oluşan her blok boyunca toplam artar.
:::

::: corollary cor:bkh-weak-bound (En büyük ortalama için zayıf sınır)
$f \in L^1(\mu)$ ve $\lambda > 0$ olsun. O zaman
$$ \mu \Big\{ \sup_{N \ge 1} \lvert A_N f \rvert > \lambda \Big\} \le \frac{\lVert f \rVert_1}{\lambda} . $$ {#eq:bkh-weak-bound}
:::

::: proof
$\lvert A_N f \rvert \le A_N \lvert f \rvert$ olduğundan $f \ge 0$ alabiliriz. @thm:bkh-maximal teoremini $f - \lambda$'ya uygulayın. Burada $A_N(f - \lambda) = A_N f - \lambda$'dır, dolayısıyla $E = \{ \sup_N A_N f > \lambda \}$ ve $0 \le \int_E (f - \lambda) \, d\mu \le \lVert f \rVert_1 - \lambda \mu(E)$ olur.
:::

Sabit tutulan tek bir $N$ için bu, Markov eşitsizliğidir (@prop:lint-markov). Sonuç, aynı sınırı bütün $N$'ler için birlikte verir. Biçimi, Hardy ve Littlewood eşitsizliğinin (@thm:ldiff-maximal-inequality) biçimidir; orada ortalamalar yuvarlar üzerinden alınır ve sabit $1$ yerine $3^n$'dir.

::: example ex:bkh-weak-sharp (Sınıra ulaşılır)
$T$, her noktanın ölçüsünün $\frac1k$ olduğu $\mathbb{Z}/k$ üzerindeki $j \mapsto j + 1$ devirli adımı olsun ve $f = 1_{\{0\}}$ olsun. $0 \le i < k$ olmak üzere $-i$'nin yörüngesi $0$'a ilk kez $i$ anında uğrar. Demek ki en büyük ortalaması $\frac{1}{i + 1}$'dir. $\lambda < \frac1k$ için @eq:bkh-weak-bound içindeki küme bütün uzaydır ve $\lambda \to \frac1k$ için $\frac{1}{k \lambda}$ sınırı $1$'e yakınsar. $1$ sabiti küçültülemez.
:::

::: check chk:bkh-maximal
1. @thm:bkh-maximal içinde $\int_E f \, d\mu = 0$ ve $\mu(E) = 1$ olan bir sistem ve bir $f$ verin ya da bunun olanaksız olduğunu gösterin.
2. İspatta neden $\int_{E_N} M_N \circ T \, d\mu \le \int_X M_N \, d\mu$'dür?
3. @eq:bkh-weak-bound hangi $\lambda$ için hiçbir şey söylemez?
:::
