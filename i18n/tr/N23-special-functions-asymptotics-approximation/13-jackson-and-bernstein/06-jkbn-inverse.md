---
title: Ters teoremler
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/06-jkbn-inverse.md
source_hash: "3342ab50"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bloklar

Şimdi $E_n^*(f)$'yi biliyoruz ve $f$'yi soruyoruz. Fikir, $f$'yi en iyi yaklaşımların farklarının bir toplamı olarak yazmaktır. $2^k$ dereceleri doğru seçimdir. O zaman bir bloğun derecesi en çok $2^k$'dir ve Bernstein eşitsizliği, türevi için yalnızca $2^k$'lik bir çarpana mal olur.

::: lemma lem:jkbn-blocks (Blokların toplamları) {lean="none: Mathlib has no such lemma; it comes with the Lean file of the volume"}
$0 < \alpha \le 1$ ve $A \ge 0$ olsun. Her $k \ge 0$ için $P_k$, derecesi en çok $2^k$ olan ve $\lVert P_k \rVert \le A \, 2^{-k\alpha}$'yı sağlayan bir trigonometrik polinom olsun. O zaman $g = \sum_{k \ge 0} P_k$ süreklidir. $\alpha < 1$ ise, yalnızca $\alpha$'ya bağlı olan ve $0 < h \le 1$ için $\omega(g, h) \le C A h^\alpha$'yı sağlayan bir $C$ vardır. $\alpha = 1$ ise $h > 0$ için $\omega_2(g, h) \le 10 A h$'dir.
:::

::: proof
Seri düzgün yakınsar, dolayısıyla $g$ süreklidir. $0 < h \le 1$ olsun ve $m \ge 0$, $2^m \le \frac1h < 2^{m+1}$ olan tam sayı olsun. $k \le m$ için türevi, $k > m$ için büyüklüğü kullanırız.

*$\alpha < 1$ durumu.* @thm:jkbn-bernstein gereğince $\lVert P_k' \rVert \le A \, 2^{k(1 - \alpha)}$'dır. Demek ki $|x - y| \le h$ için
$$ |g(x) - g(y)| \le h \sum_{k=0}^m A \, 2^{k(1-\alpha)} + 2 \sum_{k > m} A \, 2^{-k\alpha} \le \frac{A h \, 2^{(m+1)(1-\alpha)}}{2^{1-\alpha} - 1} + \frac{2 A \, 2^{-(m+1)\alpha}}{1 - 2^{-\alpha}} . $$
Burada birinci terimde $2^{m+1} \le \frac2h$, ikincisinde $2^{-(m+1)} < h$'dir. Demek ki ikisi de en çok bir sabit ile $A h^\alpha$'nın çarpımıdır.

*$\alpha = 1$ durumu.* $P_k$'nin ikinci farkı en çok $h^2 \lVert P_k'' \rVert \le h^2 \, 4^k \cdot A \, 2^{-k}$'dir, ayrıca en çok $4 A \, 2^{-k}$'dir. $2^m \le \frac1h$ ve $2^{-m} < 2h$ ile şunu elde ederiz:
$$ \omega_2(g, h) \le A h^2 \sum_{k=0}^m 2^k + 4A \sum_{k > m} 2^{-k} \le 2^{m+1} A h^2 + 4A \, 2^{-m} \le 2Ah + 8Ah . $$
$h > 1$ için $\omega_2(g, h) \le 4 \lVert g \rVert \le 8A$'dır.
:::

## İki teorem birlikte

::: theorem thm:jkbn-inverse (Bernstein, Zygmund) {lean="none: Mathlib has no inverse theorem of approximation; the proof comes with the Lean file of the volume"}
$f$, periyodu $2\pi$ olan sürekli bir fonksiyon olsun.

1. $0 < \alpha < 1$ olsun. $n \to \infty$ iken $E_n^*(f) = O(n^{-\alpha})$, ancak ve ancak $f$, $\alpha$ üssüyle Hölder sürekli ise geçerlidir.
2. $n \to \infty$ iken $E_n^*(f) = O(n^{-1})$, ancak ve ancak $f$ Zygmund sınıfında ise geçerlidir.
:::

Hızdan fonksiyona giden parçaya **ters yaklaşım teoremi** (inverse theorem of approximation) denir.

::: proof
*$f$'den hıza, $\alpha < 1$.* $\omega(f, \delta) \le C \delta^\alpha$ ise @thm:jkbn-jackson gereğince $E_n^*(f) \le 2C (\frac{\pi}{2(n+1)})^\alpha$'dır.

*$f$'den hıza, $\alpha = 1$.* $q = \frac{\pi}{2(n+1)}$ olsun ve $h = q$ ile $f_{hh}$'yi @lem:jkbn-steklov lemmasından alın. Birinci türevi süreklidir. Demek ki @thm:jkbn-favard, $E_n^*(f_{hh}) \le q \, E_n^*(f_{hh}') \le q^2 \lVert f_{hh}'' \rVert$ verir ve
$$ E_n^*(f) \le \lVert f - f_{hh} \rVert + q^2 \lVert f_{hh}'' \rVert \le \frac32 \, \omega_2 \Big( f, \frac{\pi}{2(n+1)} \Big) . $$ {#eq:jkbn-second-jackson}
$\omega_2(f, h) \le Ch$ ise bu $O(\frac1n)$'dir.

*Hızdan $f$'ye.* $0 < \alpha \le 1$ olsun ve her $n \ge 1$ için $E_n^*(f) \le C n^{-\alpha}$ olsun. $S_k$, $f$'ye $\mathcal{T}_{2^k}$ içinde en iyi yaklaşım olsun; $P_0 = S_0$ ve $k \ge 1$ için $P_k = S_k - S_{k-1}$ olsun. O zaman $P_k$'nin derecesi en çok $2^k$'dir ve $k \ge 1$ için
$$ \lVert P_k \rVert \le \lVert S_k - f \rVert + \lVert f - S_{k-1} \rVert \le C \, 2^{-k\alpha} + C \, 2^{-(k-1)\alpha} \le 3C \, 2^{-k\alpha} . $$
Ayrıca $\lVert P_0 \rVert \le \lVert f \rVert + E_1^*(f) \le 2 \lVert f \rVert$'dir. Blokların toplamı $\lim S_k = f$'dir. Demek ki $A = \max(3C, 2 \lVert f \rVert)$ ile @lem:jkbn-blocks iddiayı verir.
:::

$\alpha = 1$ için Lipschitz fonksiyonları beklenirdi. Onların hızı $\frac1n$'dir, ama hızı bu olanlar yalnızca onlar değildir.

::: example ex:jkbn-not-lipschitz (Türev olmadan $\frac1n$ hızı)
@ex:jkbn-lacunary örneğindeki gibi $f(t) = \sum 2^{-k} \cos 2^k t$ olsun ve $2^m$, 2'nin $n$'den büyük olan ilk kuvveti olsun: $2^m > n$. $k < m$ olan terimler $\mathcal{T}_n$ içindedir. Demek ki $E_n^*(f) \le \sum_{k \ge m} 2^{-k} = 2^{1-m} < \frac2n$'dir. Ama $f$ hiçbir yerde türevlenemez, dolayısıyla bir Lipschitz fonksiyonu değildir. $\alpha = 1$ için @lem:jkbn-blocks lemmasının ispatındaki birinci hesapta $m + 1$ eşit terim vardır. Bu hesap, $h \to 0$ iken yalnızca $\omega(f, h) = O(h \ln \frac1h)$ verir.
:::

## Yüksek mertebeli türevler

::: corollary cor:jkbn-inverse-smooth (Türevlerle hızlar) {lean="none: Mathlib has no inverse theorem of approximation; the proof comes with the Lean file of the volume"}
$f$, periyodu $2\pi$ olan sürekli bir fonksiyon, $r \ge 1$ bir tam sayı ve $0 < \alpha \le 1$ olsun. $n \to \infty$ iken $E_n^*(f) = O(n^{-r-\alpha})$, ancak ve ancak $f$'nin, ($\alpha < 1$ için) $\alpha$ üssüyle Hölder sürekli ya da ($\alpha = 1$ için) Zygmund sınıfında olan sürekli bir $f^{(r)}$ türevi varsa geçerlidir.
:::

::: proof
*$f$'den hıza.* $f^{(r)}$ sürekliyse @eq:jkbn-favard-step ile $r$ adım $E_n^*(f) \le (\frac{\pi}{2(n+1)})^r E_n^*(f^{(r)})$ verir. Son çarpan @thm:jkbn-inverse gereğince $O(n^{-\alpha})$'dır.

*Hızdan $f$'ye.* Son ispatın bloklarını alırız. Şimdi bir $A$ için $\lVert P_k \rVert \le A \, 2^{-k(r + \alpha)}$'dır. Bernstein eşitsizliği gereğince $0 \le j \le r$ için $\lVert P_k^{(j)} \rVert \le 2^{kj} \lVert P_k \rVert \le A \, 2^{-k(r - j + \alpha)}$'dır. Demek ki $\sum_k P_k^{(j)}$ serileri bütün $j \le r$ için düzgün yakınsar. $r$ kez kullanılan @thm:uniform-limit-derivative gereğince $f^{(r)}$ vardır ve $\sum_k P_k^{(r)}$'dir. $P_k^{(r)}$ blokları @lem:jkbn-blocks lemmasının koşulunu $\alpha$ ile sağlar.
:::

Demek ki periyodik fonksiyonlar için hız ile pürüzsüzlük aynı bilgidir. Özel olarak $f$'nin ancak ve ancak her $s$ için $n^s E_n^*(f) \to 0$ ise bütün mertebelerden türevleri vardır.

::: pitfall pit:jkbn-constants (Sabitler ne anlama gelir)
Teorem $n$'nin kuvvetlerini karşılaştırır ve tek başına alınan bir $n$ hakkında hiçbir şey söylemez. $O(n^{-\alpha})$'daki sabit, $f$'nin Hölder sabiti değildir. Onun @lem:jkbn-blocks içindeki sınırı $\alpha \to 1$ iken de $\alpha \to 0$ iken de sonsuza gider.
:::

::: check chk:jkbn-inverse
1. Bir $f$ fonksiyonu için $E_n^*(f)$ sayılarının büyüklüğü $n^{-1/2}$'dir. $\omega(f, \delta)$ hakkında ne biliyorsunuz?
2. $E_n^*(f)$ sayılarının büyüklüğü $n^{-5/2}$'dir. $f$'nin kaç sürekli türevi vardır?
3. Birinci farklar kullanılırsa $\alpha = 1$ için @lem:jkbn-blocks lemmasının ispatı nerede bozulur?
:::
