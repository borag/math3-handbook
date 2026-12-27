---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/10-large-sieve/exercises.md
source_hash: "3bd36795"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:anls-fractions {level=1}
$Q \ge 3$ olsun. Paydaları en çok $Q$ olan ve çember üzerindeki uzaklığı en küçük uzaklık olan $\frac1{Q(Q - 1)}$'e eşit bütün kesir çiftlerini bulun. 0'ın komşularına uzaklığı nedir?
:::

::: exercise exr:anls-lower {level=1}
1. @eq:anls-ls içindeki en iyi $\Delta$ sabitinin $\Delta \ge N$ ve $\Delta \ge R$'yi sağladığını gösterin.
2. $0 < \delta \le \frac12$ olsun. Uzaklıkları en az $\delta$ olan öyle noktalar bulun ki her $N$ için $\Delta > \frac1\delta - 1$ olsun.
:::

::: exercise exr:anls-two-rows {level=1}
Bütün $a_1, a_2, a_3$ karmaşık sayıları için $|a_1 + a_2|^2 + |a_2 + a_3|^2 \le \Delta (|a_1|^2 + |a_2|^2 + |a_3|^2)$ olan en küçük $\Delta$'yı bulun. @lem:anls-duality lemmasını kullanın. Eşitlik ne zaman vardır?
:::

::: exercise exr:anls-hilbert-classical {level=1}
$u_1, \dots, u_R$ karmaşık ve $U(x) = \sum_r u_r e(rx)$ olsun. $\int_0^1 (x - \frac12) \, |U(x)|^2 \, dx$'i hesaplayın ve $\big| \sum_{r \ne s} \frac{u_r \overline{u_s}}{r - s} \big| \le \pi \sum_r |u_r|^2$ olduğunu gösterin.
:::

::: exercise exr:anls-gallagher-best {level=2}
1. @lem:anls-gallagher içindeki ne $\frac1\delta$'nın ne de $\frac12$'nin yerine daha küçük bir sabit konabileceğini gösterin.
2. $u$, $\delta$ uzunluğundaki bir $I$ aralığının bir uç noktasıysa ispat hangi sabitleri verir?
:::

::: exercise exr:anls-minus-one {level=2}
$K$ pozitif bir tam sayı olsun. @thm:anls-additive teoremini, $1 \le k \le K$ olan $RK$ tane $\frac{\alpha_r + k}K$ noktasına ve frekansları $Kn$ olan bir toplama uygulayın. @eq:anls-additive eşitsizliğini $N + \frac1\delta - 1$ sabitiyle çıkarın.
:::

::: exercise exr:anls-square-plus-one {level=2}
$N \ge 2$ için, $n^2 + 1$ değeri asal olan $n \le N$ pozitif tam sayılarının $O\big(\frac N{\log N}\big)$ tane olduğunu gösterin. $L$'yi $\frac{r_2(n)}n$'nin toplamıyla karşılaştırın.
:::

::: exercise exr:anls-two-p-plus-one {level=2}
$x \ge 2$ için, $2p + 1$ değeri asal olan $p \le x$ asallarının $O\big(\frac x{\log^2 x}\big)$ tane olduğunu gösterin. $p + 6$ için ne değişir?
:::

::: exercise exr:anls-k-classes {level=2}
$k \ge 1$ olsun; $N \ge 2$ uzunluğundaki bir aralıkta bir küme, $k < p \le \sqrt N$ olan her $p$ asalı modülünde $k$ sınıfa hiç uğramasın. Kümenin $O_k\big(\frac N{\log^k N}\big)$ elemanı olduğunu gösterin.
:::

::: exercise exr:anls-zeta-derivative {level=2}
$T \to \infty$ iken $\int_0^T |\zeta'(\frac12 + it)|^2 \, dt \sim \frac T3 \log^3 T$ olduğunu gösterin. Hatanın türevi için @thm:cif-estimates teoremini kullanın.
:::

::: exercise exr:anls-l-half {level=2}
$p$ tek sayı olan bir asal olsun. $\chi$, $p$ modülündeki karakterleri dolaşmak üzere, $\sum_{\chi \ne \chi_0} |L(\frac12, \chi)|^2 = p \log p + O(p)$ olduğunu gösterin.
:::

::: exercise exr:anls-one-modulus {level=2}
Her $q \ge 1$ için, $q$ modülündeki bütün karakterler üzerinden bir toplamla, şunu gösterin:
$$ \sum_{\chi \bmod q} \Big| \sum_{n = M + 1}^{M + N} a_n \chi(n) \Big|^2 \le \varphi(q) \Big( \frac Nq + 1 \Big) \sum_{n = M + 1}^{M + N} |a_n|^2 . $$
Parantezdeki 1 bir yana, bir eşitlik durumu bulun.
:::

::: exercise exr:anls-mean-nonresidue {level=3}
Bölüm 5'in ispatladığı gibi, $q$ ile aralarında asal olan her sınıfın asallar içindeki payının $\frac1{\varphi(q)}$ olduğunu varsayın. $n_p$'nin, tek sayı olan $p \le x$ asalları üzerinden ortalamasının $\sum_{k \ge 1} \frac{p_k}{2^k} = 3.6746\dots$'ya yakınsadığını gösterin. $n_p \le c \log x$ için @thm:anls-brun-titchmarsh teoremini, ötesi için @lem:anls-exceptions lemmasını kullanın.
:::

::: exercise exr:anls-large-values {level=3}
$n \le N$ için $|a_n| \le 1$ ve $V > 0$ olsun. $\mathcal R$, $q \le Q$ olan, $\chi$'si $q$ modülünde ilkel olan ve $\big| \sum_{n \le N} a_n \chi(n) \big| \ge V$'yi sağlayan $(q, \chi)$ ikililerinin sayısı olsun.

1. Her $k \ge 1$ tam sayısı için $\mathcal R \le \frac{(N^k + Q^2) N^k}{V^{2k}} (1 + k \log N)^{k^2 - 1}$ olduğunu gösterin.
2. $N^k = Q^2$ ve $V = N^\sigma$ olsun. $\mathcal R$'yi $Q$'nun hangi kuvveti sınırlar?
:::

::: exercise exr:anls-twin-constant {level=3}
$C_2 = \prod_{p > 2} \big(1 - \frac1{(p - 1)^2}\big) = 0.6601\dots$ olsun.

1. İkiz asallar için elekte $Q \to \infty$ iken $L \sim \frac{\log^2 Q}{4C_2}$ olduğunu gösterin.
2. $x$'e kadar ikiz asalların sayısının, Hardy ve Littlewood'un sanısındaki sayı olan $\frac{2C_2 x}{\log^2 x}$'in en çok $8 + o(1)$ katı olduğunu çıkarın.
:::

::: exercise exr:anls-linnik-note {level=4 source=linnik1941}
$\mathcal Z$, $X$'e kadar $Z$ pozitif tam sayıdan oluşan bir küme olsun. $Y$ tane $p \le \sqrt X$ asalı için, $0 < \tau \le \frac{f(p)}p < 1$ olmak üzere, $p$ modülünde en az $f(p)$ sınıfa hiç uğramasın. Notun zbMATH'teki tanıtımı (Zbl 0024.29302) Linnik'in sınırını $YZ \le 20\pi X \tau^{-2}$ olarak verir.

1. @thm:anls-sieve teoreminden $YZ \le 2X\tau^{-1}$'i çıkarın.
2. Notu okuyun ve ispatını Kısım 10.2-10.4 ile karşılaştırın. İkinci $\tau^{-1}$ çarpanı nereden gelir?
:::

::: exercise exr:anls-random-points {level=2 compute=true}
1. Eşit aralıklı $R$ noktanın en iyi sabitinin $\Delta = R \lceil \frac NR \rceil$ olduğunu gösterin.
2. $R = 10, 20, 40$ rastgele nokta ve $N = 20$ için $\Delta$'nın ortalamasını hesaplayın. Karşılaştırın.
:::

::: exercise exr:anls-lean {level=2 lean=true}
@lem:anls-duality lemmasının 1. ifadesinin 2. ifadesini gerektirdiğini Lean'de ifade edin ve ispatlayın.
:::

## Konuşalım

- 32 tane $S(\frac aq)$ sayısının hepsi birden neden büyük olamaz? Bunu çemberin bir resmiyle açıklayın.
- “Büyük elek asallar hakkında hiçbir şey bilmez.” O hâlde neden onlar hakkında yine de bir şey söyler?
- Proje: bir aralığı, 50'ye kadar asallar modülündeki sınıflarla eleyin. Hangi sınıflar için kalan sayıların sayısı @alg:anls-sieve-bound sınırına yakındır?
