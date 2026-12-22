---
title: Yörüngeler
source: content/N10-dynamical-systems/01-orbits/02-orb-orbits.md
source_hash: "48131393"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir noktanın yörüngesi, her adım için bir tane olmak üzere, onun durumlarının listesidir. Bu kısım yörüngeleri ve yörüngelerin dışına çıkmadığı kümeleri adlandırır, N4'teki $\omega$-limit kümelerini dönüşümlere taşır. Kısım, bir yörüngenin sonundaki çevrimi bulan bir programla biter.

## İleri ve geri yörüngeler

::: definition def:orb-forward-orbit (Yörüngeler)
$f \colon X \to X$ bir dönüşüm ve $x \in X$ olsun. $O^+(x) = \{ f^n(x) : n \ge 0 \}$ kümesine $x$'in **ileri yörünge**si (forward orbit) denir. $f$ bir homeomorfizma ise $O^-(x) = \{ f^{-n}(x) : n \ge 0 \}$ kümesine $x$'in **geri yörünge**si (backward orbit) denir ve $x$'in yörüngesi $O(x) = O^+(x) \cup O^-(x)$ olur.
:::

$x_n = f^n(x)$ dizisine de $x$'in $f$ altındaki yörüngesi deriz ve onu, @fig:orb-opening içindeki gibi, $(n, x_n)$ noktalarından oluşan bir zaman serisi olarak çizeriz. Küme sırayı unutur, dizi sırayı korur. $f$ birebir değilse bir noktanın birçok ters görüntüsü olabilir ya da hiç olmayabilir ve geri yörünge yoktur. O zaman iki ileri yörünge birleşebilir: çadır dönüşümü için $T(\frac14) = T(\frac34) = \frac12$.

Bir homeomorfizmanın yörüngeleri bir akışın yörüngeleri gibi davranır (@def:exu-orbit). İkisi kesişirse eşittirler, çünkü $f^m(x) = f^n(y)$ eşitliği $y = f^{m - n}(x)$ verir. Böylece yörüngeler $X$'i ayrık parçalara böler.

::: example ex:orb-squaring
$\mathbb{R}$ üzerinde $f(x) = x^2$ olsun. O zaman $f^n(x) = x^{2^n}$ olur. $|x| < 1$ için yörünge $0$'a yakınsar, $|x| > 1$ için sonsuza ıraksar; $1$ noktası sabittir ve $-1$ tek adımda $1$'e gider. $x \in (0, 1)$ noktasının yörüngesi azalır ve $0$'ın doğru basamaklarının sayısı her adımda iki katına çıkar: $0.5, 0.25, 0.0625, 0.0039, 1.5 \cdot 10^{-5}$.
:::

## Değişmez kümeler

$A \subseteq X$ kümesi, $f(A) \subseteq A$ ise $f$ altında *ileri değişmez*, $f(A) = A$ ise *değişmez*dir. Bunlar N4'ün akışlar için kullandığı sözcüklerdir (@def:exu-invariant); yalnızca zaman-$t$ dönüşümlerinin yerini zaman-$n$ dönüşümleri alır. Bir ileri yörünge ileri değişmezdir ve bir homeomorfizmanın yörüngesi değişmezdir. $0 < \mu \le 4$ için lojistik dönüşümde $[0, 1]$ aralığı ileri değişmezdir, çünkü orada $\mu x (1 - x) \le \mu/4 \le 1$ olur. $\mu = 4$ için değişmezdir, çünkü $f_4(\frac12) = 1$ ve $[0, 1]$'in görüntüsü bağlantılıdır.

$X$ kompakt ise değişmez bir kümenin kapanışı değişmezdir: süreklilikten $f(\overline{A}) \subseteq \overline{f(A)} = \overline{A}$ olur ve $f(\overline{A})$, $f(A) = A$ kümesini içeren kompakt bir kümedir, bu yüzden $\overline{A}$'yı içerir.

## Limit kümeleri

N4'teki @def:pbt-omega-limit tanımında verilen, bir noktanın $\omega$-limit kümesinin dönüşümler için bir sürümü vardır.

::: definition def:orb-omega-limit (Bir dönüşümün limit kümesi)
$f \colon X \to X$ sürekli ve $x \in X$ olsun. $\omega(x)$ $\omega$-limit kümesi, $n_k \to \infty$ ve $f^{n_k}(x) \to q$ olacak biçimde $n_k$ tam sayılarının bulunduğu $q \in X$ noktalarının kümesidir.
:::

Bir homeomorfizma için $\alpha$-limit kümesi $\alpha(x)$, $x$'in $f^{-1}$ için $\omega$-limit kümesidir. $x$'in yörüngesi, istenildiği kadar geç zamanlarda, $q$ yakınına tekrar tekrar dönüyorsa $q$ noktası $\omega(x)$ içindedir. @fig:orb-opening içinde $\omega(0.2)$, $\mu = 2.8$ için sabit nokta, $\mu = 3.3$ için $2$-çevrimin iki noktasıdır. @ex:orb-squaring örneğindeki kare alma dönüşümü için $|x| < 1$ iken $\omega(x) = \{ 0 \}$ olur ve $|x| > 1$ iken $\omega(x)$ boştur.

::: remark
@thm:pbt-limit-set teoreminin ispatları, tam sayı zamanlarla dönüşümlere taşınır. Şunu verirler:
$$ \omega(x) = \bigcap_{N \ge 0} \overline{ \{ f^n(x) : n \ge N \} } , $$ {#eq:orb-omega-intersection}
yani $\omega(x)$ kapalıdır. $x$'in ileri yörüngesi bir $K$ kompakt kümesinde yer alıyorsa $\omega(x)$, $K$'nin boş olmayan kompakt bir alt kümesidir, değişmezdir ve $f^n(x)$'ten $\omega(x)$'e olan uzaklık $0$'a yakınsar. Değişmezlik için: $f^{n_k}(x) \to q$ ise $f^{n_k + 1}(x) \to f(q)$ olur ve $f^{n_k - 1}(x)$ dizisinin bir alt dizisi, $f(r) = q$ olan bir $r$ noktasına yakınsar. Bir özellik kaybolur: $\omega(x)$ bağlantılı olmak zorunda değildir. N4'ün akışı limit kümesinin bir noktasından sonrakine sürekli olarak geçer, bir dönüşüm ise sıçrar; $\mu = 3.3$ için $2$-çevrim bunu gösterir.
:::

## Bir yörüngenin sonundaki çevrimi bulmak

İleri yörüngesi sonlu olan bir nokta, birkaç adım sonra bir çevrime girer: $f^{\mu + \lambda}(x) = f^\mu(x)$ olacak şekilde bir ilk $\mu \ge 0$ ve bir en küçük $\lambda \ge 1$ vardır. $\mu$ sayısı ön periyot, $\lambda$ periyottur. İkiye katlama dönüşümü ve çadır dönüşümü, $[0, 1]$ içindeki paydası $q$ olan rasyonel sayıları, paydası $q$'yu bölen rasyonel sayılara gönderir. Bunlar sonlu sayıdadır, bu yüzden her rasyonel noktanın yörüngesi sonludur. $\mu$ ve $\lambda$'yı bulmak için yörüngeyi saklayıp ilk tekrarı arayabiliriz. Floyd yöntemi bellek gerektirmez. Yavaş bir işaretçi her seferinde bir adım, hızlı bir işaretçi iki adım ilerler ve ikisi çevrimin içinde karşılaşana kadar böyle devam eder.

::: algorithm alg:orb-orbit (Floyd yöntemiyle bir yörüngenin çevrimi)
1. girdi: noktaları tam olarak karşılaştırılabilen bir küme üzerinde bir $f$ dönüşümü, bir $x_0$ noktası ve bir $M$ sınırı
2. $s \leftarrow f(x_0)$, $r \leftarrow f(f(x_0))$, $k \leftarrow 1$
3. $s \ne r$ iken: $k > M$ ise bir hatayla durun; değilse $s \leftarrow f(s)$, $r \leftarrow f(f(r))$, $k \leftarrow k + 1$
4. $s \leftarrow x_0$, $\mu \leftarrow 0$; $s \ne r$ iken: $s \leftarrow f(s)$, $r \leftarrow f(r)$, $\mu \leftarrow \mu + 1$
5. $\lambda \leftarrow 1$, $r \leftarrow f(s)$; $r \ne s$ iken: $r \leftarrow f(r)$, $\lambda \leftarrow \lambda + 1$
6. $\mu$ ve $\lambda$ değerlerini döndürün
:::

Adım 3'ten sonra $f^k(x_0) = f^{2k}(x_0)$ olur, bu yüzden $k \ge \mu$ olur ve $\lambda$, $k$'yi böler. Adım 4'te $r$ işaretçisi $f^k(x_0)$ noktasından başlar ve $\mu$ adım sonra $f^{k + \mu}(x_0) = f^\mu(x_0)$ noktasındadır, çünkü $\lambda$, $k$'yi böler. Böylece iki işaretçi ilk kez $f^\mu(x_0)$ noktasında karşılaşır. Adım 5 çevrimi sayar. Go `iterate` paketinin `Floyd` fonksiyonu, değerleri tam olarak karşılaştırılabilen bir tür üzerindeki her dönüşüm için bu algoritmayı izler.

```go file=examples/N10/iterate/iterate.go region=floyd
slow, fast := f(x0), f(f(x0))
for k := 1; slow != fast; k++ {
    if k > maxSteps {
        return 0, 0, ErrNoCycle
    }
    slow, fast = f(slow), f(f(fast))
}
// Now f^k(x0) = f^{2k}(x0), so lambda divides k. Restart one pointer
// at x0 and move both by one step: they meet at f^mu(x0).
slow = x0
for slow != fast {
    slow, fast = f(slow), f(fast)
    mu++
}
lambda = 1
for fast = f(slow); slow != fast; fast = f(fast) {
    lambda++
}
return mu, lambda, nil
```

Paketin testleri `Floyd` fonksiyonunu, en sade biçimde yazılmış ve $q \le 200$ olan her $p/q$ rasyonel sayısı için ikiye katlama dönüşümü üzerinde çalıştırır. $q = 2^e q'$ yazın, burada $q'$ tek sayıdır. Ön periyot $e$'dir ve periyot, $2$'nin $q'$ modülündeki mertebesidir, yani $2^\lambda \equiv 1 \pmod{q'}$ olan en küçük $\lambda \ge 1$ sayısıdır. Örneğin $\frac{1}{12}$ sayısının ön periyodu $2$, periyodu $2$'dir: yörüngesi $\frac1{12}, \frac16, \frac13, \frac23, \frac13, \ldots$ olur. Çadır dönüşümü için testler, yörüngesi $\frac17, \frac27, \frac47, \frac67, \frac27, \ldots$ olan $\frac17$ sayısı için ön periyot $1$ ve periyot $3$ bulur.

::: check chk:orb-orbits
1. $\frac15$ sayısının $D$ altındaki ve $T$ altındaki yörüngesini bulun. Her durumda ön periyot ve periyot kaçtır?
2. $f(x) = x/2$ ve $f(x) = -x$ altında her $x \in \mathbb{R}$ için $\omega(x)$ kümesini bulun.
3. $[0, \frac12]$ çadır dönüşümü altında ileri değişmez midir? $\{ 0, \frac23 \}$ değişmez midir?
:::
