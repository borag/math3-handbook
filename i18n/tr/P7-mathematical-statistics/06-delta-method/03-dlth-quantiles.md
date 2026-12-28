---
title: Kantiller
source: content/P7-mathematical-statistics/06-delta-method/03-dlth-quantiles.md
source_hash: "56b9a8c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir örneklem kantili sonlu sayıda ortalamanın bir fonksiyonu değildir, ama yine de neredeyse bir ortalamadır. $F_n(x) = P_n \mathbf{1}\{X \le x\}$ ampirik dağılım fonksiyonu olsun.

$0 < p < 1$ için örneklem kantili $\hat q = \inf \{ x : F_n(x) \ge p \}$, yani sıralanmış örneklemde rankı $\lceil np \rceil$ olan değerdir. Demek ki ancak ve ancak $F_n(x) \ge p$ ise $\hat q \le x$'tir. $F(q) = p$ olsun. $q$ yakınında $F_n$ fonksiyonunun eğimi neredeyse $f(q) = F'(q)$'dur. $F_n(q)$, $p - F_n(q)$ kadar fazla küçükse yaklaşık olarak bu miktarın $f(q)$'ya bölümü kadar sağa gitmeliyiz (@fig:dlth-quantile-expansion).

::: theorem thm:dlth-bahadur (Bahadur gösterimi) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$ bağımsız ve dağılım fonksiyonları $F$ olsun. $0 < p < 1$ olmak üzere $F(q) = p$ olsun ve $F$'nin $q$ noktasında $f(q) > 0$ türevi olsun. $p_n \in (0, 1)$ ve $\sqrt n \, (p_n - p) \to 0$ olsun ve $\hat q_n = \inf \{ x : F_n(x) \ge p_n \}$ olsun. O zaman şu sağlanır:
$$ \hat q_n = q + \frac{p - F_n(q)}{f(q)} + o_P \big( n^{-1/2} \big) . $$ {#eq:dlth-bahadur}
:::

::: proof
$A_n = \sqrt n \, (\hat q_n - q)$ ve $B_n = \sqrt n \, (p - F_n(q))/f(q)$ olsun. Gerçek bir $t$ için $q_t = q + t/\sqrt n$, $Z_n(t) = \sqrt n \, (F(q_t) - F_n(q_t))/f(q)$ ve $t_n = \sqrt n \, (F(q_t) - p_n)/f(q)$ olsun. O zaman ancak ve ancak $F_n(q_t) \ge p_n$ ise, yani ancak ve ancak $Z_n(t) \le t_n$ ise $A_n \le t$'dir. $q$'daki türev $t_n \to t$ verir.

*Tek bir $t$ değeri.* $f(q) \, (B_n - Z_n(t))/\sqrt n$ farkı, $J$, $q$ ile $q_t$ arasındaki aralık olmak üzere, $n$ bağımsız $\pm(\mathbf{1}\{X_i \in J\} - P(X_i \in J))$ teriminin ortalamasıdır. Demek ki $B_n - Z_n(t)$'nin ortalaması $0$, varyansı en çok $\lvert F(q_t) - F(q) \rvert/f(q)^2 \to 0$'dır. Dolayısıyla $B_n - Z_n(t) = o_P(1)$ olur. Bu, her $\varepsilon > 0$ için şunu verir:
$$ \begin{aligned} P(A_n \le t , \; B_n \ge t + \varepsilon) &\le P(B_n - Z_n(t) \ge t + \varepsilon - t_n) \to 0 , \\ P(A_n \ge t + \varepsilon , \; B_n \le t) &\to 0 . \end{aligned} $$ {#eq:dlth-ghosh}
İkinci satır için $s = t + \frac\varepsilon2$ olsun. Olay $\{ Z_n(s) > s_n , \; B_n \le t \}$'nin içindedir ve $s_n - t \to \frac\varepsilon2$ olur.

*Bütün değerler.* $B_n$ dağılımda yakınsar, dolayısıyla $B_n = O_P(1)$'dir. $\eta > 0$ olsun ve $M$, bütün $n$ için $P(\lvert B_n \rvert \ge M) \le \eta$ olan, $\varepsilon$'un bir katı olsun. $\lvert B_n \rvert < M$ ve $\lvert A_n - B_n \rvert > 2 \varepsilon$ olduğunu varsayın. Bir $j$ tam sayısı için $j \varepsilon \le B_n < (j + 1) \varepsilon$ olsun. O zaman $A_n \ge (j + 2) \varepsilon$ ya da $A_n \le (j - 1) \varepsilon$'dur. Bu, @eq:dlth-ghosh biçimindeki sonlu sayıda olaydan biridir. Demek ki her $\eta > 0$ için $\limsup P(\lvert A_n - B_n \rvert > 2 \varepsilon) \le \eta$'dır.
:::

Bu, örneklem kantilinin **Bahadur gösterimi**dir (Bahadur representation). Bir noktadaki türevden $o_P(n^{-1/2})$ hatasını elde etmek J. K. Ghosh'a aittir [@ghosh1971]. Bahadur'un koşulları daha güçlüdür: $F$'nin $q$ yakınında sınırlı bir ikinci türevi ve $f(q) > 0$. O zaman $1$ olasılıkla @eq:dlth-bahadur içindeki hatanın mertebesi en çok $n^{-3/4}$ çarpı $\ln n$'nin bir kuvvetidir [@bahadur1966]. Bu hızı ispatsız ifade ediyoruz.

$p_n$'deki serbestlik, bir örneklem kantilinin bütün olağan tanımlarını kapsar. Çift sayı olan bir $n$ için ortadaki iki değerin açılımı aynıdır, dolayısıyla ortalamaları olan olağan ortancanın da açılımı budur.

::: figure fig:dlth-quantile-expansion {fig=p7-dlth-quantile-expansion width=0.85}
$N(0, 1)$'den gelen $40$ değerin ampirik dağılım fonksiyonu (basamaklar), $q = 0.6745$ çeyreğinin yakınında, ve $\Phi$ dağılım fonksiyonu (ince eğri). Kesikli doğru $(q, F_n(q))$ noktasında başlar ve eğimi $f(q)$'dur. $p = 0.75$ yüksekliğine $\hat q$ örneklem kantilinin yakınında ulaşır.
:::

::: corollary cor:dlth-quantiles (Birkaç kantil) {lean="none: not in Mathlib"}
$0 < p_1 < \cdots < p_m < 1$ ve $F(q_i) = p_i$ olsun ve $F$'nin her $q_i$'de $f(q_i) > 0$ türevi olsun. O zaman elemanları $\sqrt n \, (\hat q_i - q_i)$ olan vektör dağılımda $N(0, C)$'ye yakınsar; burada
$$ C_{ij} = \frac{p_i (1 - p_j)}{f(q_i) f(q_j)} \qquad \text{şunlar için: } i \le j . $$ {#eq:dlth-quantile-covariance}
:::

::: proof
@eq:dlth-bahadur gereğince vektör, $g_i(x) = (p_i - \mathbf{1}\{x \le q_i\})/f(q_i)$ fonksiyonlarıyla asimptotik doğrusaldır. $i \le j$ için iki göstergenin kovaryansı $p_i - p_i p_j$'dir.
:::

$m = 1$ için bu, @prop:sdist-quantile-asymptotic önermesini, tek bir $q$ noktasında bir türevle ve yakınında yoğunluk gerektirmeden ispatlar.

::: example ex:dlth-quartiles (Sigmanın bir kestirimi olarak çeyrekler açıklığı)
$N(\mu, \sigma^2)$'nin çeyrekleri $\mu \pm 0.6745 \sigma$'dır, dolayısıyla $\hat q_{3/4} - \hat q_{1/4}$ çeyrekler açıklığının $1.349$'a bölümü $\sigma$'yı kestirir. Çeyreklerdeki yoğunluk $0.3178/\sigma$'dır. @eq:dlth-quantile-covariance gereğince, $\sigma^2/0.3178^2$ cinsinden, iki limitin her birinin varyansı $\frac{3}{16}$ ve kovaryansları $\frac{1}{16}$'dır. Demek ki farkın varyansı $\frac14$'tür. $1.349^2$'ye bölündükten sonra bu $1.360 \, \sigma^2$'dir.

$S$ örneklem standart sapması için limitin varyansı, @thm:dlth-delta ve $\operatorname{Var} (X - \mu)^2 = 2 \sigma^4$ gereğince $\frac12 \sigma^2$'dir. Oran $0.368$'dir. Demek ki $n$ normal değerin çeyrekler açıklığı, yaklaşık $0.37 n$ değerden elde edilen $S$ kadar iyidir. Buna karşılık, verinin dörtte birinden azındaki yanlış değerler onu sonsuza götüremez.
:::

::: check chk:dlth-quantiles
1. $(0, 1)$ üzerindeki düzgün dağılımın ortancası için $\sqrt n \, \hat q$'nun limit dağılımının varyansını bulun.
2. $[1, 2]$'deki bütün $x$ için $F(x) = \frac12$ olsun. O zaman örneklem ortancasının olasılıkta neden bir limiti yoktur?
3. İspatın hangi adımında $f(q) > 0$ gereklidir?
:::
