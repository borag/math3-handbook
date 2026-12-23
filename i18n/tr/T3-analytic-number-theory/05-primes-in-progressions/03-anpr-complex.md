---
title: "Karmaşık karakterler"
source: content/T3-analytic-number-theory/05-primes-in-progressions/03-anpr-complex.md
source_hash: "429d108c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

5 modülündeki dört $L(s, \chi)$ fonksiyonunun hepsini çarpın. Gerçek $s > 1$ için $\chi$ ve $\bar\chi$'nin çarpanları eşleniktir, dolayısıyla $P(s)$ çarpımı gerçektir.

| $s$ | $L(s, \chi_0)$ | $\lvert L(s, \chi) \rvert^2$ | $L(s, \chi_5)$ | $P(s)$ |
| --- | --- | --- | --- | --- |
| $1.1$ | $8.782$ | $0.813$ | $0.465$ | $3.32$ |
| $1.01$ | $80.784$ | $0.792$ | $0.434$ | $27.77$ |
| $1.001$ | $800.784$ | $0.790$ | $0.431$ | $272.44$ |

Çarpım, bir sabit çarpı $\frac{1}{s - 1}$ gibi büyür. Bir $L(1, \chi)$ sayısı 0 olsaydı, çarpım sınırlı kalırdı veya 0'a yakınsardı. Sonraki önerme, 0'a yakınsayamayacağını gösterir.

::: proposition prop:anpr-complex (1 noktasında en çok bir sıfır)
$q \ge 1$ olsun ve $P(s) = \prod_\chi L(s, \chi)$, $q$ modülündeki bütün karakterler üzerinden çarpım olsun.

1. Gerçek $s > 1$ için $P(s)$ sayısı gerçektir ve $P(s) \ge 1$'dir.
2. $q$ modülündeki $\chi \ne \chi_0$ karakterlerinden en çok biri için $L(1, \chi) = 0$'dır. O zaman bu sıfır basittir ve $\chi$ gerçektir.

Demek ki her karmaşık $\chi$ karakteri için $L(1, \chi) \ne 0$'dır.
:::

::: proof
Madde 1 için @eq:anpr-log-l serisini bütün karakterler üzerinden toplayın. $a = 1$ ile @eq:anch-orthogonality-chi gereğince $\sum_\chi \chi(p^k)$ toplamı, $p^k \equiv 1 \pmod q$ ise $\varphi(q)$, değilse 0'dır. Demek ki
$$ \sum_\chi \log L(s, \chi) = \varphi(q) \sum_{p^k \equiv 1 \, (q)} \frac{1}{k \, p^{ks}} \ge 0 . $$ {#eq:anpr-product}
@lem:anpr-log-l gereğince sol tarafın üsteli $P(s)$'dir.

Madde 2 için $s = 1$ yakınındaki çarpanlara bakın. @prop:anch-continuation gereğince $L(s, \chi_0)$'ın orada basit bir kutbu vardır, dolayısıyla $(s - 1) L(s, \chi_0)$, $1 < s \le 2$ için sınırlıdır. Öbür çarpanlar 1'de holomorftur. $m$, onların $s = 1$'deki sıfırlarının mertebelerinin toplamı olsun. O zaman $q$'ya bağlı bir $C$ sabitiyle, $1 < s \le 2$ için $P(s) \le C (s - 1)^{m - 1}$ olur. $m \ge 2$ ise $s \to 1$ için $P(s) \to 0$ olur ve bu, 1. maddeyle çelişir. Demek ki $m \le 1$'dir: en çok bir sıfır vardır ve bu sıfır basittir.

Şimdi $\chi$ karmaşık, yani $\chi \ne \bar\chi$ olsun. $L(1, \bar\chi) = \sum \frac{\overline{\chi(n)}}{n}$ sayısı $L(1, \chi)$'nin eşleniğidir. Bunlardan biri 0 olsaydı öbürü de 0 olurdu. Bunlar iki farklı çarpanın iki sıfırıdır ve bu imkânsızdır.
:::

İspat mertebeleri sayar: bir kutup bir sıfırın bedelini ödeyebilir, ama iki sıfırın bedelini ödeyemez. Gerçek bir karakterin eşi karakterin kendisidir, dolayısıyla akıl yürütme hiçbir şey söylemez.

## Bir sıfır asallara ne yapardı

$q$ modülündeki gerçek bir $\chi_1$ karakteri için $L(1, \chi_1) = 0$ olduğunu varsayalım. Sıfır basittir, dolayısıyla $\log L(s, \chi_1) = -\log \frac{1}{s - 1} + O_q(1)$ olur. Öbür karakterler sınırlı terimler verir. $\gcd(a, q) = 1$ için şunu elde ederdik:
$$ \sum_{p \equiv a \, (q)} \frac{1}{p^s} = \frac{1 - \chi_1(a)}{\varphi(q)} \log \frac{1}{s - 1} + O_q(1) . $$ {#eq:anpr-ghost}
Sınıfların yarısında $\chi_1(a) = 1$'dir ve bunların asalları öyle seyrek olurdu ki, onlar üzerinden $\sum \frac1p$ yakınsardı. Öbür sınıfların payı iki katına çıkardı. Gerçek bir karakter için, hemen hemen bütün asallarda $\chi_1(p) = -1$ olamayacağını göstermeliyiz.

::: check chk:anpr-complex
1. $L(1, \chi) = 0.8648 + 0.2042 i$ ve $L(1, \chi_5) = 0.4304$ değerlerinden, $q = 5$ ve $s \to 1$ için $(s - 1) P(s)$'nin limitini hesaplayın. Tablonun son satırıyla karşılaştırın.
2. Bütün karakterlerin gerçek olduğu üç $q > 2$ modülü bulun. @prop:anpr-complex bunlar için yine de ne söyler?
3. Bütün $\chi \ne \chi_0$ için $L(1, \chi) \ne 0$ olduğunu varsayın. @eq:anpr-product eşitliğinden, sonsuz sayıda asal kuvvetinin $\equiv 1 \pmod q$ olduğunu gösterin. Bu neden aşikârdır?
:::
