---
title: O, Ω ve Θ gösterimi
source: content/D1-discrete-mathematics/16-asymptotics/02-big-o.md
source_hash: "1013fbb7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir algoritmanın $T(n) = 3n^2 + 5n + 7$ adım attığını düşünün. Daha hızlı bir makinede her adım daha kısadır ve başka bir derleyici 3'ü 2'ye çevirebilir. Büyük $n$ için önemli olan terim $3n^2$'dir: $n = 1000$ için bu terim 3 000 000 eder, $5n + 7$ ise 5007 eder. Her makinede aynı kalan şey, $T(n)$'nin $n^2$ gibi büyümesidir. Bu kısmın gösterimi tam olarak bu bilgiyi korur.

## Büyük O

Bu kısımda $f$ ve $g$ gerçek sayı dizileridir: $n$ doğal sayıları için $f(n)$ ve $g(n)$. Yalnızca büyük $n$ önemli olduğundan, bu diziler birkaç küçük $n$ için tanımsız ya da negatif olabilir; örneğin $n = 0$ için $\log_2 n$ gibi.

::: definition def:big-o (Büyük O)
Şu koşulu sağlayan bir $C > 0$ gerçek sayısı ve bir $n_0$ doğal sayısı varsa $f(n) = O(g(n))$ yazarız ve $f$, $g$'nin **büyük O**'sudur (big O) deriz:
$$ |f(n)| \le C \, |g(n)| \qquad \text{şu değerlerin her biri için: } n \ge n_0 . $$ {#eq:asy-big-o}
:::

Yani sabit bir çarpan farkıyla, belli bir noktadan itibaren $|f|$ en çok $|g|$ kadardır. @fig:big-o-definition resmi gösteriyor. $C$ sabiti makineler arasındaki farkları içine alır, $n_0$ ise küçük girdileri yok saymamızı sağlar.

::: figure fig:big-o-definition {fig=d1-big-o-definition width=0.9}
$f(n) = O(g(n))$ ifadesinin anlamı. $f$ dizisi (noktalar) küçük $n$ için $g$'nin, hatta $C g$'nin üstünde olabilir. $n_0$'dan itibaren $C g$'nin (kesikli eğri) altında kalır.
:::

$f(n) = O(g(n))$ olduğunu ispatlamak için işe yarayan bir $C$, $n_0$ ikilisi bulursunuz. Herhangi bir ikili yeter; en iyisi olması gerekmez.

::: example ex:asy-quadratic (İkinci dereceden bir polinom)
$T(n) = 3n^2 + 5n + 7$ olsun. $n \ge 1$ için $n \le n^2$ ve $1 \le n^2$ olduğundan
$$ T(n) \le 3n^2 + 5n^2 + 7n^2 = 15 n^2 . $$
Böylece $C = 15$ ve $n_0 = 1$ ile $T(n) = O(n^2)$ olur. Daha küçük bir sabit için daha büyük bir $n_0$ gerekir. Örneğin $T(n) \le 4n^2$ eşitsizliği $n^2 \ge 5n + 7$ iken sağlanır; bu, $n \ge 7$ için doğrudur ($49 \ge 42$) ve $n = 6$ için yanlıştır ($36 < 37$). Yani $C = 4$ ve $n_0 = 7$ de işe yarar.
:::

$f(n) = O(g(n))$ ifadesinin yanlış olduğunu ispatlamak için hiçbir ikilinin işe yaramadığını gösterirsiniz.

::: example ex:asy-not-big-o (Kare, O(n) değildir)
Her $n \ge n_0$ için $n^2 \le C n$ olduğunu varsayalım. $n$'ye bölün: her $n \ge n_0$ için $n \le C$ olur. Bu, $n = \max(n_0, \lceil C \rceil + 1)$ için yanlıştır. Demek ki $n^2$, $O(n)$ değildir.
:::

$f(n) = O(g(n))$ içindeki $=$ işareti bir gelenektir ve bir denklem değildir. $n = O(n^2)$ ve $n^2 = O(n^2)$ doğrudur ama $n = n^2$ değildir. $O(g(n))$ ifadesini “büyük $n$ için en çok $|g(n)|$'nin bir sabit katı olan bir fonksiyon” diye, $=$ işaretini de “-dir” eki gibi okuyun. İfade yalnızca soldan sağa anlamlıdır: $O(n) = n$ yazılmaz. Bu kitapta diziler için $O$ her zaman $n \to \infty$ durumuyla ilgilidir. N1, aynı fikirle, bir noktanın yakınındaki fonksiyonlar için aynı harfi kullanır.

## Büyük Omega ve büyük Teta

Büyük O bir üst sınır verir. İki sembol daha, bir alt sınırı ve iki sınırı birlikte verir.

::: definition def:big-omega (Büyük Omega)
Her $n \ge n_0$ için $|f(n)| \ge c \, |g(n)|$ koşulunu sağlayan bir $c > 0$ gerçek sayısı ve bir $n_0$ doğal sayısı varsa $f(n) = \Omega(g(n))$ yazarız ve $f$, $g$'nin **büyük Omega**'sıdır (big Omega) deriz.
:::

::: definition def:big-theta (Büyük Teta)
$f(n) = O(g(n))$ ve $f(n) = \Omega(g(n))$ ise $f(n) = \Theta(g(n))$ yazarız ve $f$, $g$'nin **büyük Teta**'sıdır (big Theta) deriz. Yani şu koşulu sağlayan $c > 0$, $C > 0$ ve $n_0$ vardır:
$$ c \, |g(n)| \le |f(n)| \le C \, |g(n)| \qquad \text{şu değerlerin her biri için: } n \ge n_0 . $$
:::

Böylece $f(n) = \Omega(g(n))$ ancak ve ancak $g(n) = O(f(n))$ ise doğrudur: $C = 1/c$ alın. $f(n) = \Theta(g(n))$ ise, $f$ ile $g$'nin sabit çarpanlar farkıyla aynı biçimde büyüdüğünü söyler. @ex:asy-quadratic örneğinde her $n$ için $T(n) \ge 3n^2$ olduğundan $T(n) = \Theta(n^2)$ olur.

::: pitfall pit:asy-big-o-is-not-theta (O yalnızca bir üst sınırdır)
“Eklemeli sıralama $O(n^2)$ adım atar” önermesi doğrudur, “ikili arama $O(n^2)$ adım atar” önermesi de doğrudur. İkincisi zayıf bir önermedir, çünkü ikili arama $O(\log n)$ adım atar. Bir maliyetin tam olarak $g$ gibi büyüdüğünü söylemek istediğinizde $\Theta(g)$ yazın. Birçok metin $\Theta$ demek istediği yerde $O$ yazar; onları dikkatle okuyun.
:::

## Kurallar

Birkaç kural, hiçbir sabit kullanmadan sonuçların çoğunu verir.

::: theorem thm:big-o-rules (O için kurallar)
$f_1(n) = O(g_1(n))$ ve $f_2(n) = O(g_2(n))$ olsun ve $a$ bir gerçek sayı olsun.

1. $a f_1(n) = O(g_1(n))$.
2. $f_1(n) + f_2(n) = O(|g_1(n)| + |g_2(n)|)$. Yeterince büyük her $n$ için $|g_1(n)| \le |g_2(n)|$ ise $f_1(n) + f_2(n) = O(g_2(n))$.
3. $f_1(n) f_2(n) = O(g_1(n) g_2(n))$.
4. $g_1(n) = O(h(n))$ ise $f_1(n) = O(h(n))$.
5. Bir $C$ sabiti ile her $k \ge 1$ için $|u(k)| \le C v(k)$ ise $\sum_{k=1}^{n} u(k) = O\bigl( \sum_{k=1}^{n} v(k) \bigr)$.
:::

::: proof
İspatı @exr:asy-big-o-rules alıştırmasına bırakıyoruz.
:::

::: lean thm:big-o-rules
:::

Kural 2, bir toplamda en büyük terimin kazandığını söyler. Kural 3, $O$'nun çarpımlarla uyumlu olduğunu söyler. Kural 4, sınırların zincir gibi art arda uygulanabileceğini söyler. Kural 5, bir döngüyü terim terim sınırlamanızı sağlar; ancak $C$ sabitinin bütün $k$ değerleri için aynı olması gerektiğine dikkat edin.

::: corollary cor:asy-polynomial (Polinomlar)
$a_d > 0$ olmak üzere, $p(n) = a_d n^d + a_{d-1} n^{d-1} + \dots + a_0$ gerçek katsayılı bir polinom olsun. O zaman $p(n) = \Theta(n^d)$ olur.
:::

::: proof
Kural 1 gereğince ve $n \ge 1$ için $n^k \le n^d$ olduğundan her terim $a_k n^k = O(n^d)$ koşulunu sağlar. Kural 2 gereğince $p(n) = O(n^d)$ olur. Alt sınır için $A = |a_0| + \dots + |a_{d-1}|$ olsun. $n \ge 1$ için, $k < d$ iken $|a_k n^k| \le |a_k| n^{d-1}$ olduğundan, $n \ge 2A / a_d$ olur olmaz şu doğrudur:
$$ p(n) \ge a_d n^d - A n^{d-1} = n^{d-1} (a_d n - A) \ge \tfrac{a_d}{2} n^d $$
:::

## Toplamlar

Döngüler maliyetleri toplar; bu yüzden çoğu zaman bir toplamın büyümesine ihtiyaç duyarız.

::: proposition prop:asy-power-sum (Kuvvetlerin toplamları)
Her $d$ doğal sayısı için
$$ \sum_{k=1}^{n} k^d = \Theta(n^{d+1}) . $$
:::

::: proof
$n$ terimin her biri en çok $n^d$ olduğundan toplam en çok $n^{d+1}$ olur. Alt sınır için yalnızca $k \ge n/2$ olan terimleri tutun. Bunlardan en az $n/2$ tane vardır ve her biri en az $(n/2)^d$ kadardır. Böylece toplam en az $(n/2)^{d+1} = 2^{-d-1} n^{d+1}$ olur.
:::

Alt sınırdaki hile, yani terimlerin üst yarısını tutmak, birçok toplamda işe yarar. $\sum k = n(n+1)/2$ ve $\sum k^2 = n(n+1)(2n+1)/6$ tam değerleri önermeyle uyuşur.

::: example ex:asy-all-pairs (Çift döngü)
Bir program, $n$ öğenin her $i < j$ çiftini karşılaştırır:

```text
for i = 0, ..., n-1:
    for j = i+1, ..., n-1:
        compare item i with item j
```

İç döngü $n - 1 - i$ kez çalışır, bu yüzden karşılaştırma sayısı $\sum_{i=0}^{n-1} (n - 1 - i) = \binom{n}{2} = \Theta(n^2)$ olur. Kural 5 üst sınırı hesap yapmadan verir: $i$'nin $n$ değerinin her biri için iç döngüden en çok $n$ geçiş vardır.
:::

::: check chk:asy-big-o
1. $n \ge n_0$ için $2n^3 + 10 n^2 \le C n^3$ olacak şekilde $C$ ve $n_0$ sabitlerini bulun. $C < 3$ olan ikinci bir ikili bulun.
2. $2^{n+1} = O(2^n)$ mi? $2^{2n} = O(2^n)$ mi?
3. $f(n) = \Theta(g(n))$ ile $g(n) = \Theta(f(n))$ ifadelerinin aynı olduğunu gösterin.
:::
