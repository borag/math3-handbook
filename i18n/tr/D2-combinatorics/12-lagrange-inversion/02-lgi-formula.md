---
title: Lagrange ters çevirme formülü
source: content/D2-combinatorics/12-lagrange-inversion/02-lgi-formula.md
source_hash: "c1bf2c53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, $T$ ve kuvvetlerinin katsayıları için Lagrange formülünü verir ve formülü formal Laurent serileriyle ispatlar. İspat kısadır ama $1/n$ çarpanının neden ortaya çıktığına dair bir ipucu vermez. @sec:lgi-plane-trees kısmındaki, ağaçlarla yapılan ispat bunu açıklar.

::: theorem thm:lgi-lagrange-inversion (Lagrange ters çevirme formülü) {lean="none: needs residues of formal Laurent series, not in Mathlib"}
$\phi$ bir formal kuvvet serisi olsun ve $T$, $T(0) = 0$ koşuluyla $T = x \, \phi(T)$ denkleminin çözümü olsun. O zaman $n \ge 1$ için,
$$ [x^n] \, T = \frac{1}{n} [w^{n-1}] \, \phi(w)^n . $$ {#eq:lgi-lagrange}
:::

Bu denklem, $T$'nin her katsayısını bilinen $\phi$ serisinin bir kuvvetinin katsayılarından verir. Bu formüle **Lagrange ters çevirme formülü** (Lagrange inversion formula) denir. $T$'nin kuvvetleri için de aynı türden bir formül vardır.

::: theorem thm:lgi-lagrange-powers (Kuvvetler için Lagrange ters çevirmesi) {lean="none: rests on Lagrange inversion"}
$\phi$ ve $T$, @thm:lgi-lagrange-inversion teoremindeki gibi olsun. O zaman $k \ge 1$ ve $n \ge 1$ için,
$$ [x^n] \, T^k = \frac{k}{n} [w^{n-k}] \, \phi(w)^n . $$ {#eq:lgi-powers}
$n < k$ için iki taraf da 0'dır.
:::

$k = 1$ durumu @thm:lgi-lagrange-inversion teoremidir. İspattan önce iki örnek verelim.

::: example ex:lgi-catalan-motzkin (Catalan ve Motzkin sayıları)
Düzlem ağaçları için $\phi(w) = 1/(1 - w)$ olur. D1'deki @eq:gf-negative-powers gereğince $(1 - w)^{-n}$ içinde $w^m$'nin katsayısı $\binom{m + n - 1}{n - 1}$'dir. Bu yüzden şunlar bulunur:
$$ [x^n] \, P = \frac{1}{n} \binom{2n - 2}{n - 1} = C_{n-1} , \qquad [x^n] \, P^k = \frac{k}{n} \binom{2n - k - 1}{n - 1} . $$
Bölüm 1'in ağacın konturuyla bulduğu gibi, $n$ düğümlü düzlem ağaçları $C_{n-1}$ ile sayılır. İkinci formül, toplamda $n$ düğümü olan $k$ düzlem ağacından oluşan dizileri sayar.

Her düğümün en çok iki çocuğu olan düzlem ağaçlarında $\phi(w) = 1 + w + w^2$ olur. Bölüm 7'ye göre bu ağaçlar Motzkin sayılarıyla sayılır: $n$ düğümlü bu tür ağaçlardan $M_{n-1}$ tane vardır. Böylece şu eşitlik bulunur:
$$ M_{n-1} = \frac{1}{n} [w^{n-1}] \, (1 + w + w^2)^n . $$
$n = 4$ için $(1 + w + w^2)^4$ ifadesinin katsayıları $1, 4, 10, 16, 19, \dots$ olur ve $16/4 = 4 = M_3$ elde edilir.
:::

## Formal Laurent serileri

$w$ cinsinden bir [formal Laurent serisi]{.idx}, negatif dereceli yalnızca sonlu sayıda terimi olan $F = \sum_{n \ge -m} a_n w^n$ serisidir. Toplam ve çarpım kuvvet serilerindeki gibi tanımlanır ve bir çarpımın her katsayısı yine sonlu bir toplamdır. $F \ne 0$ olan bir Laurent serisinin, $a_m \ne 0$ olmasını sağlayan en küçük bir $m$ derecesi vardır. O zaman $F = w^m U(w)$ olur. Burada $U$, $U(0) \ne 0$ olan bir kuvvet serisidir ve $F$'nin tersi $w^{-m} U(w)^{-1}$'dir. $F' = \sum n a_n w^{n-1}$ türevi, kuvvet serilerinde olduğu gibi toplam ve çarpım kurallarına uyar.

$[w^{-1}] F$ katsayısı, $F$'nin [formal rezidü]{.idx}südür. Rezidüyle ilgili iki olgu ispatı taşır.

::: proposition prop:lgi-residue (İki rezidü) {lean="none: needs the derivative of formal Laurent series, not in Mathlib"}
1. Her formal Laurent serisi $F$ için $[w^{-1}] \, F' = 0$.
2. $m$ bir tam sayı ve $U$, $U(0) \ne 0$ olan bir kuvvet serisi olmak üzere $F = w^m U(w)$ ise $[w^{-1}] \, F'/F = m$ olur.
:::

::: proof
1. $F'$ içindeki $w^{-1}$ terimi, $F$ içindeki $a_0 w^0$ teriminden gelir ve katsayısı $0 \cdot a_0 = 0$'dır.
2. Çarpım kuralına göre $F' = m w^{m-1} U + w^m U'$ olur, yani $F'/F = m/w + U'/U$. $U(0) \ne 0$ olduğu için $U'/U$ oranı bir kuvvet serisidir ve $w^{-1}$ terimi yoktur.
:::

## Rezidülerle ispat

::: proof
@thm:lgi-lagrange-powers teoremini ispatlayalım. Önce $\phi_0 \ne 0$ olsun. O zaman $\psi(w) = w/\phi(w)$, $\psi(0) = 0$ olan ve $w$'nin katsayısı $1/\phi_0 \ne 0$ olan bir kuvvet serisidir. $T = x \, \phi(T)$ denklemi $\psi(T) = x$ demek olduğundan $T$ serisi, $\psi$'nin bileşke tersidir. @thm:lgi-unique-solution gereğince bu aynı zamanda öbür taraftan da bir terstir: $T(\psi(w)) = w$.

$T^k = \sum_m a_m x^m$ yazın ve $x = \psi(w)$ koyun. O zaman şu olur:
$$ w^k = \sum_{m \ge k} a_m \, \psi(w)^m . $$
Çarpım kuralıyla türev alın ve $\psi^n$'ye bölün:
$$ \frac{k \, w^{k-1}}{\psi(w)^n} = \sum_{m \ge k} m \, a_m \, \psi^{m-n-1} \psi' . $$
$m \ne n$ için $\psi^{m-n-1} \psi'$ terimi $\psi^{m-n}/(m - n)$'nin türevidir, bu yüzden @prop:lgi-residue gereğince rezidüsü 0'dır. $m = n$ için terim $\psi'/\psi$ olur ve $\psi = w \cdot (1/\phi)$ olduğundan rezidüsü 1'dir. $m$ indisli terimde $w^{m-n-1}$'den küçük dereceli terim yoktur, bu yüzden toplamın her katsayısı sonlu bir toplamdır ve rezidüyü terim terim alabiliriz. Böylece şu bulunur:
$$ n \, a_n = [w^{-1}] \, k \, w^{k-1} \psi(w)^{-n} = k \, [w^{-1}] \, w^{k-1-n} \phi(w)^n = k \, [w^{n-k}] \, \phi(w)^n . $$

$\phi_0 = 0$ ise $T = 0$ olur ve @eq:lgi-powers eşitliğinin sol tarafı 0'dır. $\phi^n$ serisinde $w^n$'den küçük dereceli terim yoktur, bu yüzden sağ taraf da 0'dır.
:::

İspat, katsayıyı bir rezidü olarak buldu:
$$ [x^n] \, T^k = \frac{k}{n} [w^{-1}] \, \frac{w^{k-1}}{\psi(w)^n} . $$ {#eq:lgi-residue-form}
Bu biçim yalnızca $\psi$ serisini gerektirir ve $\psi$ verilmişken tersi istendiğinde doğal olan biçimdir. N5 Karmaşık Analiz, $[w^{-1}]$ ifadesini 0 çevresindeki bir kontur integrali olarak okur ve aynı hesap o zaman integralde $x = \psi(w)$ değişken değiştirmesidir.

::: example ex:lgi-inverse-series (Bir serinin tersi)
$\psi(w) = w - w^3$ olsun ve $G$ onun bileşke tersi olsun. $k = 1$ ile @eq:lgi-residue-form gereğince şu bulunur:
$$ [x^n] \, G = \frac{1}{n} [w^{-1}] \, w^{-n} (1 - w^2)^{-n} = \frac{1}{n} [w^{n-1}] \, (1 - w^2)^{-n} . $$
Bu, çift $n$ için 0'dır. $n = 2j + 1$ için $\frac{1}{2j + 1}\binom{3j}{j}$ olur, yani $G = x + x^3 + 3x^5 + 12x^7 + \dots$. Bunlar bir sonraki kısmın üçlü ağaçlarıdır.
:::

## Algoritma

İlk $N$ katsayıyı bulmak için @eq:lgi-powers denklemi $m < N$ için $\phi^m$ kuvvetlerini gerektirir. Her kuvvet, bir öncekinden tek bir seri çarpımıyla elde edilir.

::: algorithm alg:lgi-lagrange (Lagrange ters çevirmesi)
1. girdi: $\phi_0, \dots, \phi_{N-1}$ ve bir $k \ge 1$ tam sayısı
2. $p \leftarrow 1$, yani $\phi^0$ serisi
3. $m = 1, 2, \dots, N - 1$ için:
4. | $p \leftarrow p \, \phi$, $w^{N-1}$'den sonrasını atın
5. | $m \ge k$ ise: $t_m \leftarrow \frac{k}{m} \, p_{m-k}$
6. $T^k$'nin katsayıları olan $t_k, \dots, t_{N-1}$ değerlerini döndürün
:::

Döngü, $N$ uzunluğundaki serilerin $N - 1$ çarpımını yapar, bu yüzden sayılar üzerinde $O(N^3)$ işlem tutar. Yineleme $N$ bileşke yapar ve her bileşke $N$ çarpım ister, bu yüzden $O(N^4)$ işlem tutar. Go fonksiyonu `Powers` algoritmayı tam rasyonel sayılarla izler ve `Coeffs`, $k = 1$ durumudur. `examples/D2/lagrange` paketinin testi, sonucu altı $\phi$ serisi için @prop:lgi-iteration yinelemesiyle karşılaştırır ve $T = x \, \phi(T)$ eşitliğini $x^{15}$'e kadar kontrol eder.

```go file=examples/D2/lagrange/lagrange.go region=formula
p := series.One(n) // p = phi^m, known modulo w^n
for m := 1; m < n; m++ {
    p = series.Mul(p, ph)
    if m >= k {
        t[m].Mul(p[m-k], big.NewRat(int64(k), int64(m)))
    }
}
```

::: check chk:lgi-formula
1. $T = x \, (1 + T)^2$ için $[x^n] \, T$ değerini @eq:lgi-lagrange ile bulun ve @chk:lgi-equations ile karşılaştırın.
2. Düzlem ağaçları için $[x^5] \, P^2$ değerini @eq:lgi-powers ile bulun ve $x + x^2 + 2x^3 + 5x^4$ ifadesinin karesini alarak kontrol edin.
3. $[w^{-1}] \, (1 + w)^5/w^3$ ve $[w^{-1}] \, \bigl((1 + w)^5\bigr)'$ değerlerini bulun.
:::
