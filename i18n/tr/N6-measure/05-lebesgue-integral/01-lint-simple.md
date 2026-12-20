---
title: Bir basit fonksiyonun integrali
source: content/N6-measure/05-lebesgue-integral/01-lint-simple.md
source_hash: "d4940eba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:lint-opening içindeki $\varphi$ basit fonksiyonu, ölçüsü yaklaşık $0.56$ olan bir küme üzerinde $2$ değerini alır. Bu küme üzerinde $\varphi$ altındaki bölge, yüksekliği $2$ ve toplam genişliği $0.56$ olan dikdörtgenlerin birleşimidir, bu yüzden alanı $2 \cdot 0.56$ olur. Öbür düzeyler kendi dikdörtgenlerini ekler. Böylece bir basit fonksiyonun altındaki alan, değerlerle ölçülerin çarpımlarının toplamıdır ve bu toplam için limite gerek yoktur.

## Tanım

Bir $(X, \mathcal{A}, \mu)$ ölçü uzayında bir kümenin ölçüsü $\infty$ olabilir. Bu yüzden $[0, \infty]$ aritmetiğini kullanırız: $a + \infty = \infty$, $a > 0$ için $a \cdot \infty = \infty$ ve $0 \cdot \infty = 0$. Son kural, sonsuz ölçülü bir küme üzerinde $0$ değerinin alan eklemediğini söyler. $\mathbb{R}$ üzerindeki $0$ fonksiyonu buna bir örnektir.

::: definition def:lint-simple-integral (Basit fonksiyonun integrali)
$\varphi \ge 0$, bir $(X, \mathcal{A}, \mu)$ ölçü uzayında, @def:mfn-simple içindeki $\varphi = \sum_{i=1}^k a_i \mathbf{1}_{A_i}$ standart biçimiyle verilen bir basit fonksiyon olsun. $\varphi$ için **basit fonksiyonun integrali** (integral of a simple function) şu sayıdır:
$$ \int \varphi \, d\mu = \sum_{i=1}^k a_i \, \mu(A_i) \in [0, \infty] . $$
:::

Örneğin, $\mathbb{R}$ üzerinde Lebesgue ölçüsü $m$ ile $\mathbf{1}_{\mathbb{Q}}$ fonksiyonunun integrali $1 \cdot m(\mathbb{Q}) + 0 \cdot m(\mathbb{R} \setminus \mathbb{Q}) = 0 + 0 \cdot \infty = 0$ olur. N1'deki Riemann integrali bu fonksiyonu hiç göremez (@prop:ri-dirichlet).

## Aynı fonksiyonun başka biçimleri

Bölüm 4'te $\varphi = \mathbf{1}_{[0, 2]} + 2 \cdot \mathbf{1}_{[1, 3]}$ fonksiyonunun standart biçimi, $[0, 1)$ üzerinde $1$, $[1, 2]$ üzerinde $3$ ve $(2, 3]$ üzerinde $2$ değerlerini alıyordu. Tanım $1 \cdot 1 + 3 \cdot 1 + 2 \cdot 1 = 6$ verir. İlk biçim aynı sayıyı hemen verir: $1 \cdot m([0, 2]) + 2 \cdot m([1, 3]) = 2 + 4 = 6$. @fig:lint-refinement bunun nedenini gösterir. Ortak inceltmenin parçaları aynı dikdörtgenlerdir ve yalnızca iki farklı biçimde üst üste konmuştur.

::: figure fig:lint-refinement {fig=n6-lint-refinement width=0.9}
$\varphi = \mathbf{1}_{[0, 2]} + 2 \cdot \mathbf{1}_{[1, 3]}$ fonksiyonunun iki biçimi. Solda: iki terim, $[0, 2]$ üzerinde yüksekliği $1$ olan bir blok ve $[1, 3]$ üzerinde yüksekliği $2$ olan bir blok, üst üste. Sağda: standart biçim; $[0, 1)$, $[1, 2]$ ve $(2, 3]$ parçalarında $1$, $3$ ve $2$ değerleri. İki resmin de alanı $6$'dır.
:::

::: proposition prop:lint-well-defined (Basit fonksiyonun integrali)
$\varphi, \psi \ge 0$, $(X, \mathcal{A}, \mu)$ üzerinde basit fonksiyonlar olsun.

1. $c_j \ge 0$ ve $E_j$ ölçülebilir kümeler (birbiriyle çakışabilirler) olmak üzere $\varphi = \sum_{j=1}^m c_j \mathbf{1}_{E_j}$ ise $\int \varphi \, d\mu = \sum_{j=1}^m c_j \, \mu(E_j)$ olur.
2. $a, b \ge 0$ için $\int (a\varphi + b\psi) \, d\mu = a \int \varphi \, d\mu + b \int \psi \, d\mu$ olur.
3. $\varphi \le \psi$ ise $\int \varphi \, d\mu \le \int \psi \, d\mu$ olur.
:::

::: proof
1. Her $J \subseteq \{1, \dots, m\}$ kümesi için $B_J$, her $j$ için “nokta $E_j$ içindedir ancak ve ancak $j \in J$ ise” koşulunu sağlayan noktaların kümesi olsun. $B_J$ kümeleri ölçülebilir ve ayrıktır, ayrıca $B_J$ üzerinde $\varphi = \sum_{j \in J} c_j$ olur. Her $E_j$, $j \in J$ olan $B_J$ kümelerinin ayrık birleşimidir. Standart biçimdeki her $A_i$ kümesi, $\sum_{j \in J} c_j = a_i$ olan $B_J$ kümelerinin ayrık birleşimidir. $\mu$ ölçüsünün toplamsallığıyla,
$$ \sum_i a_i \, \mu(A_i) = \sum_J \Big( \sum_{j \in J} c_j \Big) \mu(B_J) = \sum_j c_j \sum_{J \ni j} \mu(B_J) = \sum_j c_j \, \mu(E_j) . $$
Bütün terimler $[0, \infty]$ içindedir, bu yüzden toplamların sırası önemli değildir.

2. $\varphi = \sum a_i \mathbf{1}_{A_i}$ ve $\psi = \sum b_l \mathbf{1}_{B_l}$ fonksiyonlarını standart biçimde yazın. O zaman $a\varphi + b\psi = \sum_i a a_i \mathbf{1}_{A_i} + \sum_l b b_l \mathbf{1}_{B_l}$ çakışan kümeli bir biçimdir ve madde 1 iddiayı verir.

3. $\psi - \varphi \ge 0$ fonksiyonu basittir ve $\psi = \varphi + (\psi - \varphi)$ olur. Madde 2, $\int \psi = \int \varphi + \int (\psi - \varphi) \ge \int \varphi$ sonucunu verir.
:::

Sonraki kısımda bir olgu daha kullanılır. Basit bir $\varphi = \sum a_i \mathbf{1}_{A_i} \ge 0$ fonksiyonunu sabitleyin ve ölçülebilir $E$ için $\nu(E) = \int \varphi \mathbf{1}_E \, d\mu = \sum_i a_i \, \mu(A_i \cap E)$ alın. Her $E \mapsto \mu(A_i \cap E)$ bir ölçüdür ve $a_i \ge 0$ ağırlıklı sonlu sayıda ölçünün toplamı da bir ölçüdür. Yani $\nu$ bir ölçüdür ve @thm:salg-continuity içindeki süreklilik ona uygulanır.

## Kesin kesirlerle hesaplamak

`examples/N6/integral` paketi, doğru üzerinde bir basit fonksiyonu bir biçim olarak saklar: $c \, \mathbf{1}_E$ terimlerinin bir listesi; burada $E$, uçları rasyonel olan $[a, b)$ aralıklarının birleşimidir. İntegrali iki yolla, biçimden ve standart biçimden, kesin kesirlerle hesaplar ve testler iki sonucun aynı olduğunu kontrol eder.

::: algorithm alg:lint-simple (Bir basit fonksiyonun integralinin iki biçimden hesaplanması)
1. girdi: $c_j \mathbf{1}_{E_j}$ terimleri; her $E_j$, ayrık $[a, b)$ aralıklarının birleşimidir
2. biçimden: $\sum_j c_j \, m(E_j)$ değerini döndürün; $m([a, b)) = b - a$
3. inceltmeden: bütün $a$ ve $b$ uçlarını $p_0 < p_1 < \dots < p_r$ olacak biçimde sıralayın
4. her $[p_{s-1}, p_s)$ parçası için:
5. | $v = \sum \{ c_j : [p_{s-1}, p_s) \subseteq E_j \}$ değerini bulun
6. | $v$ düzeyinin ölçüsüne $p_s - p_{s-1}$ ekleyin
7. $\sum_v v \cdot m(\{\varphi = v\})$ değerini döndürün
:::

Adım 2 şudur:

```go file=examples/N6/integral/integral.go region=form
s := new(big.Rat)
for _, t := range form {
    s.Add(s, new(big.Rat).Mul(t.C, Measure(t.Set)))
}
return s
```

@fig:lint-refinement içindeki fonksiyon için, kapalı aralıkların yerine yarı açık aralıklar alınırsa, iki yol da $6$ verir. Aralıkların uçlarının ölçüsü $0$'dır, bu yüzden integrali değiştirmezler. $\frac12 \mathbf{1}_{[0, 1/3) \cup [1/2, 1)} - \frac34 \mathbf{1}_{[1/4, 3/4)} + \frac13 \mathbf{1}_{[0, 1)}$ için iki yol da $\frac38$ verir. Bu biçimin bir negatif katsayısı vardır. Böyle fonksiyonlar @sec:lint-integrable anlamında integrallenebilirdir ve algoritma onlar için de çalışır.

::: check chk:lint-simple
1. $\varphi = 3 \cdot \mathbf{1}_{[0, 1]} + \mathbf{1}_{[0, 4]}$ için $\int \varphi \, dm$ değerini iki yolla hesaplayın.
2. $\mu$, $\mathbb{N}$ üzerinde sayma ölçüsü olsun. $\int \mathbf{1}_{\{1, 2, 3\}} \, d\mu$ ve $\int \mathbf{1}_{\mathbb{N}} \, d\mu$ değerlerini hesaplayın.
3. $\mathbb{R}$ üzerinde $\mathbf{1}_{[0, 1]}$ fonksiyonunun integrali için $0 \cdot \infty = 0$ kuralı neden gereklidir?
:::
