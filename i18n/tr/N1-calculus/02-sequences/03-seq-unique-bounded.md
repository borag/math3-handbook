---
title: Teklik ve sınırlılık
source: content/N1-calculus/02-sequences/03-seq-unique-bounded.md
source_hash: "7ade1809"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\lim a_n = L$ gösterimi limiti tek bir sayı olarak ele alır. Bu gösterimi kullanmadan önce bir dizinin iki farklı sayıya yakınsayamayacağını bilmemiz gerekir.

::: theorem thm:limit-unique (Limit tektir)
$a_n \to L$ ve $a_n \to M$ ise $L = M$ olur.
:::

::: proof
$L \neq M$ olduğunu varsayalım ve $\varepsilon = \lvert L - M \rvert / 2 > 0$ alalım. $a_n \to L$ olduğundan, $n \ge N_1$ için $\lvert a_n - L \rvert < \varepsilon$ olmasını sağlayan bir $N_1$ vardır. $a_n \to M$ olduğundan, $n \ge N_2$ için $\lvert a_n - M \rvert < \varepsilon$ olmasını sağlayan bir $N_2$ vardır. $n = \max(N_1, N_2)$ alalım. Üçgen eşitsizliğinden şu çıkar:
$$ \lvert L - M \rvert \le \lvert L - a_n \rvert + \lvert a_n - M \rvert < 2 \varepsilon = \lvert L - M \rvert , $$
bu ise imkânsızdır. Demek ki $L = M$.
:::

::: lean thm:limit-unique
:::

@fig:seq-limit-unique içindeki resim fikri gösteriyor. Yarı genişliği $\lvert L - M \rvert / 2$ olan iki bant birbirine değmez ve dizinin bir kuyruğu aynı anda ikisinin de içinde olamaz.

::: figure fig:seq-limit-unique {fig=n1-limit-unique width=1}
$L = 1$ ve $M = 2$ olan iki aday limit ve çevrelerinde yarı genişliği $\tfrac12$ olan açık bantlar. Bantlar yalnızca $1.5$ doğrusunda buluşur ve bu doğru hiçbirine ait değildir. $a_n = 1 + 1/n$ dizisi $n = 3$'ten itibaren $L$ çevresindeki bandın içindedir, bu yüzden hiçbir kuyruğu $M$ çevresindeki bandın içinde olamaz.
:::

## Sınırlı diziler

::: definition def:bounded-sequence (Sınırlı dizi)
$\lvert a_n \rvert \le M$ eşitsizliğini her $n$ için sağlayan bir $M$ sayısı varsa $(a_n)$ dizisine **sınırlı dizi** (bounded sequence) denir. $a_n \le B$ eşitsizliğini her $n$ için sağlayan bir $B$ varsa dizi üstten sınırlıdır. $a_n \ge b$ eşitsizliğini her $n$ için sağlayan bir $b$ varsa dizi alttan sınırlıdır.
:::

::: lean def:bounded-sequence
:::

Yani $(a_n)$ dizisi ancak ve ancak değer kümesi @def:reals-bounded anlamında sınırlı bir küme ise sınırlıdır. $1/n$ ve $(-1)^n$ dizileri sınırlıdır; $M = 1$ alınabilir. $n^2$ dizisi 0 ile alttan sınırlıdır ama üstten sınırlı değildir.

::: proposition prop:convergent-bounded (Yakınsak diziler sınırlıdır)
Her yakınsak dizi sınırlıdır.
:::

::: proof
$a_n \to L$ olsun. Tanımda $\varepsilon = 1$ alalım: $n \ge N$ için $\lvert a_n - L \rvert < 1$ olmasını sağlayan bir $N$ vardır. Bu $n$ değerleri için şu sağlanır:
$$ \lvert a_n \rvert = \lvert (a_n - L) + L \rvert \le \lvert a_n - L \rvert + \lvert L \rvert < 1 + \lvert L \rvert . $$
Geriye yalnızca sonlu sayıda terim kalır: $a_1, \dots, a_{N-1}$. Şunu tanımlayalım:
$$ M = \max \bigl( \lvert a_1 \rvert, \dots, \lvert a_{N-1} \rvert, \; 1 + \lvert L \rvert \bigr) . $$
O zaman her $n$ için $\lvert a_n \rvert \le M$ olur.
:::

::: lean prop:convergent-bounded
:::

::: example ex:seq-bound-numbers (Sınır, sayılarla)
$a_n = 1 + 6(-1)^n/n$ olsun. Terimleri $-5, 4, -1, 2.5, -0.2, 2, \dots$ olur ve $\lvert a_n - 1 \rvert = 6/n$ olduğundan $a_n \to 1$ olur. $\varepsilon = 1$ için $6/n < 1$ gerekir, bu yüzden $N = 7$ olur ve oradan itibaren $\lvert a_n \rvert < 2$ sağlanır. Önceki altı terimin mutlak değerleri $5, 4, 1, 2.5, 0.2, 2$ olduğundan ispat $M = 5$ verir. @fig:seq-bounded-sequence içindeki resim bandı ve sınırı çiziyor.
:::

::: figure fig:seq-bounded-sequence {fig=n1-bounded-sequence width=1}
$a_n = 1 + 6(-1)^n/n$ için @prop:convergent-bounded ile verilen sınır. $N = 7$ değerinden itibaren her terim $L - 1 = 0$ ile $L + 1 = 2$ arasındaki bandın içindedir. Önceki altı terim tek tek ele alınır ve aralarındaki en büyük mutlak değer olan 5, $M = 5$ sınırını verir.
:::

Karşıtı doğru değildir: $(-1)^n$ sınırlıdır ama ıraksar (@ex:seq-alternating-diverges). Karşıt tersi ise bir test olarak işe yarar. Sınırsız bir dizi ıraksar, dolayısıyla $n^2$, $2^n$ ve $(-1)^n n$ dizilerinin hepsi ıraksar.

::: check chk:seq-unique-bounded
1. @thm:limit-unique için verilen ispat $\varepsilon > 0$ olduğunu nerede kullanıyor?
2. $L = \tfrac12$ alarak, ispattaki yöntemle $a_n = (n + 10)/(2n - 1)$ için bir $M$ sınırı bulun.
3. Üç değer alan, sınırlı ama yakınsak olmayan bir dizi verin.
:::
