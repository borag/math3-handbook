---
title: "Riemann hipotezinin verdiği"
source: content/T3-analytic-number-theory/07-explicit-formula/08-anxf-riemann.md
source_hash: "45662fa8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün sıfırlar için $\beta_\rho = \frac12$ ise her dalganın büyüklüğü $\frac{\sqrt x}{|\rho|}$'dur. [[riemann-hypothesis|Riemann hipotezinin]] Aralık 2026 itibarıyla hakem değerlendirmesinden geçmiş bir ispatı yoktur. OpenAI'ın 11 Aralık 2026 tarihli bir ön baskısı, bir ispat öne sürüyor [@openai2026da]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. Ama hipotezin değerinin ne olduğunu ispatlayabiliriz: asallar üzerine bir ifadeye denktir.

::: theorem thm:anxf-rh-error (Riemann hipotezi ve hata terimi)
Aşağıdaki ifadeler birbirine denktir.

1. Riemann hipotezi.
2. $x \ge 2$ için $\psi(x) = x + O(\sqrt x \log^2 x)$.
3. Her $\varepsilon > 0$ ve $x \ge 2$ için $\psi(x) = x + O_\varepsilon(x^{1/2 + \varepsilon})$.

Bunlar geçerliyse $x \ge 2$ için $\pi(x) = \operatorname{li}(x) + O(\sqrt x \log x)$'tir.
:::

::: proof
*1'den 2'ye.* @prop:anxf-region-to-error önermesinin 1. maddesinde $T = x$ ve $\eta = \frac12$ alın. $\pi(x)$ üzerine ifade, $E(x) = \sqrt x \log^2 x$ ile @prop:anpt-transfer önermesinden çıkar, çünkü $\int_2^x \frac{dt}{\sqrt t} \le 2 \sqrt x$'tir. İfade 2, 3'ü verir, çünkü $\log^2 x = O_\varepsilon(x^\varepsilon)$'dur.

*3'ten 1'e.* $\sigma > 1$ için, $\psi(x)$'e uygulanan @eq:ands-integral-formula integral formülü ve $\int_1^\infty x^{-s} dx = \frac{1}{s - 1}$ şunu verir:
$$ - \frac{\zeta'(s)}{s \, \zeta(s)} - \frac{1}{s - 1} = \int_1^\infty \big( \psi(x) - x \big) x^{-s - 1} \, dx . $$ {#eq:anxf-difference-integral}
İfade 3 gereğince integral, her $\varepsilon > 0$ için $\sigma \ge \frac12 + 2\varepsilon$ üzerinde mutlak ve düzgün yakınsar. Demek ki sağ taraf $\sigma > \frac12$ için holomorftur (@prop:cif-integral-holomorphic, @thm:cif-weierstrass). @thm:cif-identity gereğince sol tarafın orada kutbu yoktur. Ama $\zeta(s)$'nin her sıfırında bir kutbu vardır. Demek ki $\zeta(s)$'nin $\sigma > \frac12$ olan sıfırı yoktur, simetri gereğince $0 < \sigma < \frac12$ olan sıfırı da yoktur.
:::

Hipotez altında sabitler de verilebilir. Schoenfeld, hipotezin $x \ge 73.2$ için $|\psi(x) - x| \le \frac{1}{8\pi} \sqrt x \log^2 x$ olmasını gerektirdiğini ispatladı [@schoenfeld1976]. $x = 10^6$'da bu sınır $7594$, gerçek hata ise $413$'tür.

## Hata daha küçük değildir

Hata $\sqrt x$'ten küçük olabilir mi? Hayır ve bunun için hiçbir hipotez gerekmez.

::: theorem thm:anxf-oscillation (Fark karekökten daha küçük değildir)
$\rho_1 = \frac12 + i \gamma_1$, $\gamma_1 = 14.1347\ldots$ ile, ilk sıfır ve $m \ge 1$ onun mertebesi olsun. O zaman şunlar geçerlidir:
$$ \limsup_{x \to \infty} \frac{\psi(x) - x}{\sqrt x} \ge \frac{m}{|\rho_1|} , \qquad \liminf_{x \to \infty} \frac{\psi(x) - x}{\sqrt x} \le - \frac{m}{|\rho_1|} , \qquad \frac{1}{|\rho_1|} = 0.0707\ldots $$ {#eq:anxf-oscillation}
:::

::: proof
İlk ifadeyi ispatlıyoruz. Yanlışsa, öyle $c < \frac{m}{|\rho_1|}$ ve $x_0$ sayıları vardır ki bütün $x \ge x_0$ için $A(x) = c \sqrt x - (\psi(x) - x) \ge 0$'dır. Plan, $A$ için Landau lemmasını kullanmak ve $\rho_1$ noktasına bakmaktır. @eq:anxf-difference-integral gereğince $\sigma > 1$ için şu geçerlidir:
$$ I(s) = \int_1^\infty A(x) \, x^{-s - 1} \, dx = \frac{c}{s - \frac12} + \frac{\zeta'(s)}{s \, \zeta(s)} + \frac{1}{s - 1} . $$ {#eq:anxf-landau-integral}

*Adım 1: integral $\sigma > \frac12$ için yakınsar.* Sağ taraf her gerçek $s > \frac12$'de holomorftur. $s = 1$'de iki kutup birbirini götürür ve @eq:anzf-negative gereğince $\zeta(s)$'nin $(\frac12, 1)$ üzerinde sıfırı yoktur. @cor:ands-landau-integral gereğince $I$'nın yakınsaklık apsisi bir tekillik olurdu. Demek ki apsis en çok $\frac12$'dir. O zaman $I$, $\sigma > \frac12$ için holomorftur ve @eq:anxf-landau-integral orada geçerlidir.

*Adım 2: $\rho_1$ noktası.* $x \ge x_0$ için $A(x) \ge 0$ olduğundan, $\frac12 < \sigma \le 1$ için $|I(\sigma + i\gamma_1)| \le I(\sigma) + K$'dir; burada $K = 2 \int_1^{x_0} |A(x)| \, x^{-3/2} dx$'tir. $\sigma - \frac12$ ile çarpın ve $\sigma \to \frac12$ alın. Sağ tarafta yalnızca $\frac12$'deki kutup bir şey verir, çünkü $\zeta(\frac12) \neq 0$'dır, ve limit $c$'dir. Sol tarafta $\frac{\zeta'}{\zeta}$ fonksiyonunun $\rho_1$'deki rezidüsü $m$'dir ve limit $\frac{m}{|\rho_1|}$'dir. Demek ki $\frac{m}{|\rho_1|} \le c$ olur, bu ise bir çelişkidir.

İkinci ifade için $A(x) = c \sqrt x + (\psi(x) - x)$ kullanın. @eq:anxf-landau-integral formülünün son iki teriminin işaretleri değişir, gerisi aynıdır.
:::

Riemann hipotezi yanlışsa adım 1 zaten bir çelişkidir, çünkü $I$'nın $\sigma > \frac12$ olan bir kutbu olurdu. Adım 2, hipotez doğruysa gerekir.

$10 \le x \le 10^6$ için @fig:anxf-oscillation içindeki oran $-0.956$ ile $0.711$ arasında kalır. $[10, 1100]$'deki tam sayılar için en büyük büyüklüğü, $x = 222$'de, $0.7049$'dur. Bu, bütün $x$'ler için bir sınır değildir. 1914'te Littlewood, bir $c > 0$ sabiti için, $\psi(x) - x > c \sqrt x \log\log\log x$ olan istenildiği kadar büyük $x$'ler ve $\psi(x) - x < -c \sqrt x \log\log\log x$ olan böyle $x$'ler de olduğunu ispatladı [@littlewood1914], [@ingham1932, Bölüm 5]. Bunu ispatlamıyoruz.

::: figure fig:anxf-oscillation {fig=t3-anxf-oscillation width=0.95}
Logaritmik bir eksende $10 \le x \le 10^6$ için $\frac{\psi(x) - x}{\sqrt x}$ oranı. Kesikli doğrular $\pm \frac{1}{|\rho_1|} = \pm 0.0707$'dedir. Teorem gereğince eğri, iki yanda da, sonsuza kadar bu doğruların her komşuluğuna geri döner ya da onları aşar.
:::

Asalların sayısı için ikinci bir etki vardır. $\psi(x)$ toplamı asalların karelerini de sayar, $\pi(x)$ saymaz. Bu, $\pi(x)$'i $\operatorname{li}(x)$'e göre yaklaşık $\frac{\sqrt x}{\log x}$ kadar düşürür. $\log x$'e bölünen dalgalar aynı mertebededir, ama küçük $x$ için daha küçüktür. Bu yüzden bütün tablolarda $x = 8$'den itibaren $\pi(x) < \operatorname{li}(x)$'tir. Littlewood teoremi, $\pi(x) - \operatorname{li}(x)$'in de, istenildiği kadar büyük $x$'ler için $c \frac{\sqrt x}{\log x} \log\log\log x$'ten büyük, istenildiği kadar büyük başka $x$'ler için ise bunun eksi işaretlisinden küçük olduğunu söyler. Demek ki işaret sonsuz kez değişir.

## Aritmetik diziler

[[generalized-riemann-hypothesis|Genelleştirilmiş Riemann hipotezi]] altında asallar aritmetik dizilerde de, bütün $q$'lar için aynı anda, iyi dağılmıştır.

::: corollary cor:anxf-grh-progressions (Genelleştirilmiş hipotez altında aritmetik dizilerdeki asallar)
Genelleştirilmiş Riemann hipotezinin (@def:anzr-grh) geçerli olduğunu varsayın. O zaman, mutlak bir sabitle, $x \ge 2$, $1 \le q \le x$ ve $\gcd(a, q) = 1$ için şu geçerlidir:
$$ \psi(x; q, a) = \frac{x}{\varphi(q)} + O(\sqrt x \log^2 x) . $$ {#eq:anxf-grh-progressions}
:::

::: proof
Karakterlerin dikliği $\psi(x; q, a) = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \, \psi(x, \chi)$ verir. @thm:anxf-explicit-l teoreminin 3. maddesi ve @thm:anxf-rh-error gereğince $\chi_0$ karakteri $\frac{1}{\varphi(q)} \big( x + O(\sqrt x \log^2 x) \big)$ verir. $\chi \neq \chi_0$ için @thm:anxf-explicit-l teoreminin 2. maddesinde $T = x$ alın. Bütün sıfırlar için $\beta_\rho = \frac12$'dir, dolayısıyla @eq:anxf-unit-interval-l gereğince şu geçerlidir:
$$ |\psi(x, \chi)| \le \sqrt x \sum_{|\gamma_\rho| \le x} \frac{1}{|\rho|} + O(\log^2 qx + \sqrt x \log q) = O(\sqrt x \log^2 qx) . $$
Burada $\log qx \le 2 \log x$'tir. $\varphi(q)$ karakter üzerinden ortalamanın sınırı aynıdır.
:::

Ana terim hatadan ancak $q$ yaklaşık $\frac{\sqrt x}{\log^2 x}$'ten küçükse büyüktür. Bölüm 11, bir $B$ sabitiyle, $\frac{\sqrt x}{\log^B x}$'e kadar olan $q$'ların çoğu için ana terimin daha büyük olduğunu hipotezsiz ispatlar.

::: check chk:anxf-riemann
1. $\psi(x) = x + O(x^{0.6})$ olduğunu varsayın. Sıfırlar için bundan ne çıkar?
2. @thm:anxf-oscillation ispatı, $\frac12 \le s < 1$ için $\zeta(s) \neq 0$ olduğunu nerede kullanır?
3. @cor:anxf-grh-progressions, $q = x$ için ne söyler?
:::
