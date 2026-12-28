---
title: Standart limitler
source: content/N1-calculus/02-sequences/06-seq-standard-limits.md
source_hash: "f2962ae6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birkaç limit sonraki her bölümde karşımıza çıkar. Aşağıdaki her ispat, hatayı 0'a yakınsayan basit bir dizi ile sınırlar. Araçlarımız, $h \ge -1$ için Bernoulli eşitsizliği $(1 + h)^n \ge 1 + nh$ ve binom teoremidir. İkisi de F1, Bölüm 7'de yer alır.

## $n$'nin kuvvetleri

$1/n \to 0$ ve $1/\sqrt{n} \to 0$ olduğunu biliyoruz (@ex:seq-limit-proofs). Aynı yöntem, her $k \ge 1$ tam sayısı için $1/\sqrt[k]{n} \to 0$ sonucunu verir: $\varepsilon$ verildiğinde $N > 1/\varepsilon^k$ alın. $0 < 1/n^k \le 1/n$ olduğundan $1/n^k \to 0$ da olur.

## Geometrik diziler

::: proposition prop:geometric-sequence-limit (Geometrik diziler)
$r \in \mathbb{R}$ olsun.

1. $\lvert r \rvert < 1$ ise $r^n \to 0$.
2. $r = 1$ ise $r^n \to 1$.
3. $r = -1$ ya da $\lvert r \rvert > 1$ ise $(r^n)$ ıraksar.
:::

::: proof
1. $r = 0$ ise ispatlanacak bir şey yoktur. Aksi hâlde $1/\lvert r \rvert > 1$ olduğundan $h > 0$ olmak üzere $1/\lvert r \rvert = 1 + h$ yazılabilir. Bernoulli eşitsizliği $(1 + h)^n \ge 1 + nh > nh$ verir, dolayısıyla şu sağlanır:
$$ \lvert r^n - 0 \rvert = \frac{1}{(1 + h)^n} < \frac{1}{nh} . $$
Sağ taraf @thm:limit-algebra gereğince 0'a yakınsar ve sıkıştırma teoremi $\lvert r^n \rvert \to 0$ verir, yani $r^n \to 0$ olur.

2. Dizi sabittir.

3. $r = -1$ için bu, @ex:seq-alternating-diverges ile aynıdır. $\lvert r \rvert > 1$ ise $h > 0$ olmak üzere $\lvert r \rvert = 1 + h$ yazın. O zaman $\lvert r^n \rvert \ge 1 + nh$ olur ve bu sayı, verilen herhangi bir $M$ için $n > M/h$ olduğunda $M$'den büyüktür. Yani $(r^n)$ sınırsızdır ve @prop:convergent-bounded gereğince ıraksar.
:::

::: lean prop:geometric-sequence-limit
:::

İspattaki $1/(nh)$ sınırı keskin olmaktan çok uzaktır. $r = 0.5$ için $h = 1$ olur ve $n = 10$ iken sınır $0.1$'dir, oysa $0.5^{10} \approx 0.00098$. Zayıf bir sınır yeterlidir, çünkü 0'a yakınsar. @fig:seq-geometric-sequences içindeki resim üç davranış türünü gösteriyor.

::: figure fig:seq-geometric-sequences {fig=n1-geometric-sequences width=1}
$n = 0$ ile 30 arasında $r^n$ geometrik dizileri. (a) $r = 0.5$ için terimler her adımda yarıya iner ve 0'a yakınsar. (b) $r = -0.8$ için işaret her adımda değişir ve terimler 0'a iki yandan, daha yavaş yakınsar. (c) $r = 1.1$ için terimler sınırsız büyür; $1.1^{30} \approx 17.4$.
:::

## Kökler

::: proposition prop:seq-root-of-constant (Bir sabitin kökleri)
$c > 0$ ise $\sqrt[n]{c} \to 1$.
:::

::: proof
$c = 1$ ise dizi sabittir. $c > 1$ olsun. O zaman $\sqrt[n]{c} > 1$ olduğundan $h_n > 0$ olmak üzere $\sqrt[n]{c} = 1 + h_n$ yazılabilir. Bernoulli eşitsizliği şunu verir:
$$ c = (1 + h_n)^n \ge 1 + n h_n , \qquad \text{yani} \qquad 0 < h_n \le \frac{c - 1}{n} . $$
Sıkıştırma teoremiyle $h_n \to 0$ olur, dolayısıyla $\sqrt[n]{c} = 1 + h_n \to 1$. $0 < c < 1$ ise $1/c > 1$ olur ve @thm:limit-algebra, madde 4 gereğince $\sqrt[n]{c} = 1/\sqrt[n]{1/c} \to 1/1 = 1$ bulunur.
:::

::: lean prop:seq-root-of-constant
:::

$c = 1000$ için sınır $\sqrt[n]{1000} \le 1 + 999/n$ der ve bu zayıf bir sınırdır; gerçekte $\sqrt[10]{1000} \approx 1.995$ ve $\sqrt[100]{1000} \approx 1.072$.

::: proposition prop:seq-nth-root-n ($n$'nin $n$. dereceden kökü)
$\sqrt[n]{n} \to 1$.
:::

::: proof
$n \ge 2$ için $\sqrt[n]{n} > 1$ olduğundan $h_n > 0$ olmak üzere $\sqrt[n]{n} = 1 + h_n$ yazılabilir. Bernoulli eşitsizliği yalnızca $h_n \le (n - 1)/n$ verir ve bu 0'a yakınsamaz. Binom teoreminden bir terim daha kullanırız. Açılımın bütün terimleri pozitiftir, bu yüzden şu sağlanır:
$$ n = (1 + h_n)^n \ge 1 + n h_n + \binom{n}{2} h_n^2 > \frac{n (n - 1)}{2} h_n^2 . $$
$n(n - 1)/2$'ye bölün: $h_n^2 < 2/(n - 1)$, yani $0 < h_n < \sqrt{2/(n - 1)}$. Sağ taraf, $1/\sqrt{n}$ gibi 0'a yakınsar, dolayısıyla sıkıştırma teoremiyle $h_n \to 0$ olur.
:::

::: lean prop:seq-nth-root-n
:::

@fig:seq-nth-root-n içindeki dizi yavaş azalır: $\sqrt[50]{50} \approx 1.081$ ve $\sqrt[1000]{1000} \approx 1.0069$. @exr:seq-nth-root-amgm, aritmetik ve geometrik ortalamalar eşitsizliğiyle ikinci bir ispat verir.

::: figure fig:seq-nth-root-n {fig=n1-nth-root-n width=1}
$n = 1$ ile 50 arasında $\sqrt[n]{n}$ dizisi. Dizi 1'den başlayıp $n = 3$ iken en büyük değeri $\sqrt[3]{3} \approx 1.442$'ye çıkar, sonra 1'e doğru azalır. Kesikli eğri, ispattaki $1 + \sqrt{2/(n - 1)}$ sınırıdır.
:::

## Kuvvetler ve üstel ifadeler

$n$'nin bir kuvveti büyür, $r > 1$ için $r^n$ de büyür, ama üstel ifade daha hızlı büyür.

::: proposition prop:seq-power-over-exp (Kuvvetler ve üstel ifadeler)
$k$ bir doğal sayı ve $r > 1$ olsun. O zaman $n^k / r^n \to 0$.
:::

::: proof
$h > 0$ olmak üzere $r = 1 + h$ yazın. $n > k + 1$ için binom teoreminde yalnızca bir terim tutulursa şu bulunur:
$$ r^n = (1 + h)^n \ge \binom{n}{k + 1} h^{k+1} = \frac{n (n - 1) \cdots (n - k)}{(k + 1)!} h^{k+1} . $$
$n \ge 2k$ için $j \le k$ olan $k + 1$ tane $n - j$ çarpanının her biri en az $n/2$'dir, dolayısıyla $r^n \ge (n/2)^{k+1} h^{k+1} / (k + 1)!$ olur. Buradan şu elde edilir:
$$ 0 < \frac{n^k}{r^n} \le \frac{2^{k+1} (k + 1)!}{h^{k+1}} \cdot \frac{1}{n} , $$
yani sağ taraf bir sabit ile $1/n$'nin çarpımıdır. Sıkıştırma teoremi $n^k / r^n \to 0$ sonucunu verir.
:::

::: lean prop:seq-power-over-exp
:::

İlk terimler yanıltabilir. $n^2 / 2^n$ için terimler $0.5, 1, 1.125, 1, 0.78, \dots$ olur; $n = 10$ iken terim yaklaşık $0.098$, $n = 20$ iken yaklaşık $0.00038$'dir. $n^{10}/1.1^n$ için terimler uzun süre büyür: üstel ifade kazanmadan önce en büyük terim $n = 105$ civarındadır ve yaklaşık $7.3 \times 10^{15}$'tir.

::: check chk:seq-standard-limits
1. $\lim (2^n + 3^n)/(4^n)$ ve $\lim (5^n + n)/(5^n - n)$ değerlerini bulun.
2. Bernoulli eşitsizliğini kullanarak, her $n \ge N$ için $0.9^n < 0.01$ olmasını sağlayan bir $N$ bulun.
3. $n = 10$ için hangisi daha büyüktür: $n^3$ mü, $1.5^n$ mi? $n = 30$ için hangisi?
:::
