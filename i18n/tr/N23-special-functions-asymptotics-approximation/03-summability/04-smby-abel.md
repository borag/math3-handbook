---
title: "Abel yöntemi ve zeta fonksiyonu"
source: content/N23-special-functions-asymptotics-approximation/03-summability/04-smby-abel.md
source_hash: "e0ca9acf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yöntem

*Abel yöntemi*, $\sum a_n x^n$ serisi $|x| < 1$ için yakınsıyorsa ve $x \to 1-$ iken $\sum a_n x^n \to s$ oluyorsa $\sum a_n$ serisine $s$ toplamını verir. O zaman $s$, serinin Abel toplamıdır. Yöntem kısmi toplamlar üzerinde de etki eder. $\sum x^n = \frac{1}{1 - x}$ ile Cauchy çarpımı şunu verir:
$$ \sum_{n=0}^{\infty} a_n x^n = (1 - x) \sum_{n=0}^{\infty} s_n x^n , \qquad |x| < 1 , $$ {#eq:smby-abel-partial}
ve sağdaki $(1 - x) x^n$ ağırlıkları $0 < x < 1$ için pozitiftir ve toplamları 1'dir.

Abel yöntemi düzenlidir. Bu, Abel teoremidir (@thm:abel). N1 onu gerçek seriler için ispatlar; biz $\sum \operatorname{Re} a_n$ ve $\sum \operatorname{Im} a_n$'ye uygularız. Bu ayrıca @eq:smby-abel-partial eşitliğinden, @thm:smby-silverman-toeplitz teoreminin birinci yarısıyla da çıkar.

Abel yönteminin sık sık doğal bir sayı vermesinin basit bir nedeni vardır. $f(x) = \sum a_n x^n$, $|x| < 1$ için yakınsıyorsa ve $x = 1$'in bir komşuluğuna holomorf bir devamı varsa Abel toplamı vardır ve devamın 1'deki değeridir. $\sum (-1)^n x^n$ için devam $\frac{1}{1 + x}$'tir. $-1$'de kutbu vardır, dolayısıyla seri $x = 1$'de ıraksar. Ama fonksiyon 1'de bozulmaz. Sonraki teorem bunu geniş bir aile için kullanır.

## Alterne zeta serisi

$\operatorname{Re} s > 1$ için $\sum_{n \ge 1} n^{-s}$ serisi $\zeta(s)$'dir. İndisi çift sayı olan terimleri iki kez çıkarırız:
$$ \sum_{n=1}^{\infty} (-1)^{n-1} n^{-s} = \zeta(s) - 2 \sum_{n=1}^{\infty} (2n)^{-s} = (1 - 2^{1-s}) \, \zeta(s) , \qquad \operatorname{Re} s > 1 . $$ {#eq:smby-eta}
Sağ tarafın bütün düzlemde anlamı vardır. $s = 1$'de $1 - 2^{1-s}$ çarpanının bir sıfırı, $\zeta$'nın da basit bir kutbu vardır, dolayısıyla çarpımın orada kaldırılabilir bir tekilliği vardır. Sol taraf yalnızca $\operatorname{Re} s > 0$ için yakınsar. Abel toplamı ise her $s$ için vardır.

::: theorem thm:smby-abel-eta (Abel toplamları ve zeta fonksiyonu) {lean="none: Mathlib has Abel's limit theorem and the zeta function, but no Abel sums of divergent series"}
Her $s \in \mathbb{C}$ için $\sum_{n \ge 1} (-1)^{n-1} n^{-s}$ serisinin Abel toplamı $(1 - 2^{1-s}) \, \zeta(s)$'dir. $s = 1$'de bu, $\ln 2$ olan limit değeri anlamına gelir.
:::

::: proof
*Adım 1: yardımcı fonksiyonlar.* $h_0(w) = \frac{w}{1 + w}$ ve $h_{m+1}(w) = w \, h_m'(w)$ olsun. Her $h_m$, $h_m(0) = 0$ olan ve $-1$ dışında kutbu olmayan bir rasyonel fonksiyondur. $|w| < 1$ için şu geçerlidir:
$$ h_m(w) = \sum_{n=1}^{\infty} (-1)^{n-1} n^m w^n . $$

*Adım 2: bir integral.* $U = \{ x \in \mathbb{C} : \operatorname{Re} x > -\frac12 \}$ olsun. $x \in U$ ve $\operatorname{Re} s + m > 1$ için şu olsun:
$$ G_m(s, x) = \frac{1}{\Gamma(s + m)} \int_0^\infty t^{s + m - 1} \, h_m(x e^{-t}) \, dt . $$ {#eq:smby-abel-integral}
$G_m$'nin sabit $s$ için $x \in U$'ya göre, sabit $x$ için $s$'ye göre holomorf olduğunu gösteriyoruz. $|x| \le R$, $x \in U$ ve $1 < \operatorname{Re} s + m \le B$ olsun. $w = x e^{-t}$ noktası, $\{ |w| \le R, \ \operatorname{Re} w \ge -\frac12 \}$ kompakt kümesindedir. $h_m(0) = 0$ olduğundan ve $-1$ kutbu dışarıda kaldığından $h_m(w)/w$ orada süreklidir. Demek ki bir $C$ sabitiyle $|h_m(w)| \le C |w|$'dir ve
$$ | t^{s + m - 1} h_m(x e^{-t}) | \le C R \, (1 + t^B) \, e^{-t} . $$
$[k, k + 1]$ üzerindeki integral, @prop:cif-integral-holomorphic gereğince $x$'e ve $s$'ye göre holomorftur. Sınır, $k = 0, 1, 2, \dots$ üzerinden toplamı düzgün yakınsak yapar (@prop:nsp-m-test), dolayısıyla limiti @thm:cif-weierstrass gereğince holomorftur. $1/\Gamma(s + m)$ çarpanı da holomorftur.

*Adım 3: kuvvet serisi.* $0 < x < 1$ olsun. $h_m$'nin serisini @eq:smby-abel-integral eşitliğinde yerine koyar ve $\operatorname{Re} z > 0$ için $\int_0^\infty t^{z-1} e^{-nt} \, dt = \Gamma(z) \, n^{-z}$ eşitliğini kullanırız. $\sigma = \operatorname{Re} s$ ile mutlak değerlerin toplamı şudur:
$$ \sum_{n=1}^{\infty} n^m x^n \int_0^\infty t^{\sigma + m - 1} e^{-nt} \, dt = \Gamma(\sigma + m) \sum_{n=1}^{\infty} n^{-\sigma} x^n < \infty . $$
Demek ki toplam ile integralin sırasını değiştirebiliriz (@thm:fub-tonelli, @thm:fub-fubini) ve şunu buluruz:
$$ G_m(s, x) = \sum_{n=1}^{\infty} (-1)^{n-1} n^m x^n \, n^{-s-m} = \sum_{n=1}^{\infty} (-1)^{n-1} n^{-s} x^n , \qquad 0 < x < 1 . $$

*Adım 4: limit.* Adım 2 gereğince $x \mapsto G_m(s, x)$ fonksiyonu $x = 1$'de süreklidir. Demek ki Abel toplamı vardır ve $L(s) = G_m(s, 1)$'dir. Sol taraf $m$'ye bağlı değildir ve her $s$ için uygun bir $m$ vardır. Adım 2 gereğince $L$ bir tam fonksiyondur.

*Adım 5: değer.* $\operatorname{Re} s > 1$ için seri yakınsar ve Abel teoremi ile @eq:smby-eta gereğince $L(s) = (1 - 2^{1-s}) \zeta(s)$'dir. @thm:gz-functional-equation gereğince iki taraf da $\mathbb{C} \setminus \{1\}$ üzerinde holomorftur. Bu küme bağlantılıdır, dolayısıyla özdeşlik teoremi (@thm:cif-identity) gereğince iki taraf bu küme üzerinde eşittir. $s = 1$'de seri $1 - \frac12 + \frac13 - \cdots = \ln 2$'dir ve Abel teoremi gereğince $L(1) = \ln 2$'dir. $L$ sürekli olduğundan bu, $s \to 1$ iken $(1 - 2^{1-s}) \zeta(s)$'nin de limitidir.
:::

$\operatorname{Re} s > 1$ için @eq:smby-abel-integral eşitliğinde $m = 0$ ve $x = 1$ alabiliriz ve $h_0(e^{-t}) = \frac{1}{e^t + 1}$ şunu verir:
$$ (1 - 2^{1-s}) \, \zeta(s) = \frac{1}{\Gamma(s)} \int_0^\infty \frac{t^{s-1}}{e^t + 1} \, dt . $$
İntegral $\operatorname{Re} s > 0$ için yakınsar ve özdeşlik teoremi gereğince eşitlik orada doğrudur.

::: example ex:smby-abel-values (Tam sayıların alterne işaretli kuvvetleri)
Bir $n \ge 1$ tam sayısı için, $s = 1 - n$'de @thm:smby-abel-eta ve @prop:gz-zeta-bernoulli şu Abel toplamını verir:
$$ 1^{n-1} - 2^{n-1} + 3^{n-1} - \cdots = (1 - 2^n) \, \zeta(1 - n) = (2^n - 1) \, \frac{B_n}{n} \qquad (n \ge 2) . $$ {#eq:smby-abel-powers}
$n = 1$ için toplam $-\zeta(0) = \frac12$'dir. $n = 2$ ve $n = 4$ için $\frac14$ ve $-\frac18$'dir, $n \ge 3$ tek sayıları için 0'dır. Demek ki $1 - 8 + 27 - 64 + \cdots$ serisinin Abel toplamı $-\frac18$'dir. Kısmi toplamların hepsi tam sayıdır ve hiçbiri ona yakın değildir.
:::

::: example ex:smby-abel-half (Sayılarla limit)
Tablo $\sum_{n \ge 1} (-1)^{n-1} n^{-s} x^n$'nin değerlerini ve Abel toplamlarını verir.

| $s$ | $x = 0.9$ | $x = 0.99$ | $x = 0.999$ | Abel toplamı |
| --- | --- | --- | --- | --- |
| $\frac12$ | $0.5655259$ | $0.6010845$ | $0.6045184$ | $0.6048986$ |
| $0$ | $0.4736842$ | $0.4974874$ | $0.4997499$ | $0.5$ |
| $-1$ | $0.2493075$ | $0.2499937$ | $0.2499999$ | $0.25$ |
| $-3$ | $-0.1236178$ | $-0.1249874$ | $-0.1249999$ | $-0.125$ |
| $\frac12 + 2i$ | $0.7061532 + 0.3258998 \, i$ | $0.7543641 + 0.3760207 \, i$ | $0.7589897 + 0.3810964 \, i$ | $0.7595015 + 0.3816610 \, i$ |

$s = \frac12$ için seri yakınsar ve toplamı $(1 - \sqrt2) \, \zeta(\frac12) = 0.6048986434$'tür, ama $10^6$ terimden sonra kısmi toplamın hatası hâlâ $5 \cdot 10^{-4}$'tür. @fig:smby-abel, $s$'nin dört gerçek değeri için fonksiyonları gösterir.
:::

::: figure fig:smby-abel {fig=n23-smby-abel width=0.85}
$[0, 1)$ üzerinde $\sum_{n \ge 1} (-1)^{n-1} n^{-s} x^n$ fonksiyonları; sağ uçta yukarıdan aşağıya $s = \frac12$, $0$, $-1$ ve $-3$. $x = 1$'deki noktalar Abel toplamlarıdır: $0.605$, $\frac12$, $\frac14$ ve $-\frac18$. $s \le 0$ için seri $x = 1$'de ıraksar, ama fonksiyonlar bu noktanın ötesinde pürüzsüz biçimde sürer.
:::

::: pitfall pit:smby-abel-positive (1 + 2 + 3 + ... serisinin Abel toplamı yoktur)
Teorem alterne işaretler hakkındadır. Bunlar olmadan fonksiyonun tekilliği $x = 1$'in kendisindedir: $\sum_{n \ge 1} n x^n = \frac{x}{(1 - x)^2} \to \infty$. Bütün $n$'ler için $a_n \ge 0$ ise ve $\sum a_n$ ıraksıyorsa $x \to 1-$ iken $\sum a_n x^n \to \infty$ olur. Demek ki Abel yöntemi, terimleri $\ge 0$ olan ıraksak bir seriyi hiçbir zaman toplamaz.
:::

::: check chk:smby-abel
1. $1 - 4 + 7 - 10 + \cdots$ serisinin Abel toplamını $s = 0$ ve $s = -1$ için bulunan değerlerden bulun.
2. $1 - 4 + 9 - 16 + \cdots$ serisinin Abel toplamı nedir? $h_2(w) = \frac{w (1 - w)}{(1 + w)^3}$ ile kontrol edin.
3. İspat, $\operatorname{Re} s \le 1$ için neden yalnızca $h_0$'ı değil, büyük bir $m$ ile $h_m$'yi kullanır?
:::
