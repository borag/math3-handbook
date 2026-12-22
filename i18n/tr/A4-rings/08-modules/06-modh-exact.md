---
title: Tam diziler
source: content/A4-rings/08-modules/06-modh-exact.md
source_hash: "e565f5de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Modüllerin tam dizileri

A2, Bölüm 2, vektör uzaylarının [[exact-sequence|tam dizilerini]] tanımlar (@def:quo-exact-sequence). Tanım yalnızca çekirdekleri ve görüntüleri kullanır, bu yüzden modüller için de geçerlidir. Şu biçimde bir homomorfizma dizisi alalım:
$$ \cdots \to M_{i-1} \xrightarrow{\ f_{i-1}\ } M_i \xrightarrow{\ f_i\ } M_{i+1} \to \cdots $$
Bu dizi, $\operatorname{im} f_{i-1} = \ker f_i$ ise $M_i$ noktasında tamdır. Her iç modülde tam ise dizi tamdır. [[short-exact-sequence|Kısa tam dizi]], şu biçimde bir tam dizidir:
$$ 0 \to N \xrightarrow{\ f\ } M \xrightarrow{\ g\ } P \to 0 . $$
$N$ noktasındaki tamlık $f$'nin birebir olduğunu, $P$ noktasındaki tamlık $g$'nin örten olduğunu, $M$ noktasındaki tamlık da $\operatorname{im} f = \ker g$ olduğunu söyler. Demek ki $N$, $M$'nin bir alt modülünün kopyasıdır ve birinci izomorfizma teoremi gereğince $P \cong M/f(N)$ olur.

::: example ex:modh-exact (Kısa tam diziler)
1. $M$'nin bir $N$ alt modülü için, içerme dönüşümü ve bölüm dönüşümü $0 \to N \to M \to M/N \to 0$ dizisini verir.
2. Bir $\varphi: M \to N$ homomorfizması için $0 \to \ker\varphi \to M \to N \to \operatorname{coker}\varphi \to 0$ dizisi tamdır.
3. $n \geq 1$ için $0 \to \mathbb{Z} \xrightarrow{\ n\ } \mathbb{Z} \to \mathbb{Z}/n \to 0$ dizisi tamdır. Burada birinci dönüşüm $n$ ile çarpmadır, ikincisi $n$ modülünde indirgemedir. @fig:modh-exact içindeki resim bunu $n = 3$ için çiziyor.
4. $f(x) = 2x$ ve $2$ modülünde $g(x) = x$ olmak üzere $0 \to \mathbb{Z}/2 \xrightarrow{\ f\ } \mathbb{Z}/4 \xrightarrow{\ g\ } \mathbb{Z}/2 \to 0$ dizisi tamdır.
5. İki modül için $0 \to N \xrightarrow{\ \iota_1\ } N \oplus P \xrightarrow{\ p_2\ } P \to 0$ dizisi tamdır.
:::

::: figure fig:modh-exact {fig=a4-modh-exact width=0.85}
$0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/3 \to 0$ kısa tam dizisi. Üstte: tam sayılar. Ortada: $3$ ile çarpma altındaki görüntüleri, yani tam sayıların arasındaki $3$'ün katları. Altta: $3$ modülündeki üç sınıf. Birinci dönüşümün görüntüsü, ikinci dönüşümün çekirdeği olan $0$ sınıfıdır.
:::

## Parçalanan diziler

3\. ve 5. örnekler birbirine benzer: ikisinde de ortadaki modül iki uçtan kurulur. 5. örnekte bu modül iki ucun direkt toplamıdır. 3. örnekte değildir: $n \geq 2$ için $\mathbb{Z}$, $\mathbb{Z} \oplus \mathbb{Z}/n$ ile izomorf değildir, çünkü $\mathbb{Z}$'de $na = 0$ olan sıfırdan farklı bir $a$ elemanı yoktur.

::: definition def:modh-split (Parçalanan tam dizi)
$g s = \mathrm{id}_P$ olacak şekilde bir $s: P \to M$ homomorfizması varsa $0 \to N \xrightarrow{f} M \xrightarrow{g} P \to 0$ kısa tam dizisine **parçalanan tam dizi** (split exact sequence) denir ve dizinin *parçalandığı* söylenir.
:::

::: lean def:modh-split
:::

::: theorem thm:modh-split (Parçalanma lemması)
$R$-modüllerinin bir $0 \to N \xrightarrow{f} M \xrightarrow{g} P \to 0$ kısa tam dizisi için aşağıdakiler denktir.

1. $gs = \mathrm{id}_P$ olacak şekilde bir $s: P \to M$ homomorfizması vardır.
2. $rf = \mathrm{id}_N$ olacak şekilde bir $r: M \to N$ homomorfizması vardır.
3. Her $n \in N$, $p \in P$ için $h(n, 0) = f(n)$ ve $g(h(n, p)) = p$ olacak şekilde bir $h: N \oplus P \to M$ izomorfizması vardır.
:::

::: proof
3'ten 1 ve 2 çıkar. $s(p) = h(0, p)$ alın, böylece $gs(p) = p$ olur. $p_1(n, p) = n$ olmak üzere $r = p_1 h^{-1}$ alın. O zaman $rf(n) = p_1 h^{-1} h(n, 0) = n$ olur.

1'den 3 çıkar. $h(n, p) = f(n) + s(p)$ alın. Bu bir homomorfizmadır, $h(n, 0) = f(n)$ olur ve $gf = 0$ olduğundan $g h(n, p) = gf(n) + gs(p) = 0 + p = p$ olur. Birebirdir: $f(n) + s(p) = 0$ ise $g$ uygulayınca $p = 0$ bulunur, sonra $f(n) = 0$ olduğundan $n = 0$ olur. Örtendir: $m \in M$ için $p = g(m)$ alın. O zaman $g(m - s(p)) = p - p = 0$ olur. $M$ noktasındaki tamlık gereğince bir $n$ için $m - s(p) = f(n)$ olur ve $m = h(n, p)$ bulunur.

2'den 3'ün çıkması @exr:modh-splitting-lemma alıştırmasıdır. Bu alıştırma $h^{-1}(m) = (r(m), g(m))$ dönüşümünü kurar.
:::

::: lean thm:modh-split
:::

Demek ki bir kısa tam dizi ancak ve ancak ortadaki modül, dönüşümlerle uyumlu bir biçimde iki ucun direkt toplamı ise parçalanır. O zaman $f(N)$, $M$'nin bir direkt toplam terimidir ve tümleyeni $s(P)$'dir.

::: example ex:modh-split (Parçalanan ve parçalanmayan diziler)
1. Bir cisim üzerinde her kısa tam dizi parçalanır (A2, @prop:quo-split): $P$'nin bir tabanı $M$'ye yükselir ve bu yükseltme $s$'yi tanımlar.
2. $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ dizisi $n \geq 2$ için parçalanmaz. Bir $s: \mathbb{Z}/n \to \mathbb{Z}$ dönüşümü sıfırdır, çünkü $\mathbb{Z}$'de $n$ ile sıfırlanan sıfırdan farklı bir eleman yoktur. Böylece $gs = 0 \neq \mathrm{id}$ olur.
3. @ex:modh-exact örneğindeki $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ dizisi parçalanmaz. $gs = \mathrm{id}$ olan bir $s$ dönüşümü $1$'i, $g(y) = 1$ olan, mertebesi $2$ olan bir $y$ elemanına götürürdü. Ama $\mathbb{Z}/4$'te mertebesi $2$ olan tek eleman $2$'dir ve $g(2) = 0$'dır. Komşusu $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ ise parçalanır. @fig:modh-split içindeki resim ikisini yan yana çiziyor.
:::

::: figure fig:modh-split {fig=a4-modh-split width=0.85}
Uçları aynı olan, yani $\mathbb{Z}/2$ olan iki kısa tam dizi. Solda: $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ orta modülünde sağ uçtaki her elemanın üstünde mertebesi $2$ olan bir eleman vardır ve kesikli ok birini seçer, bu bir parçalanmadır. Sağda: $\mathbb{Z}/4$'te $1$'in üstündeki elemanlar $1$ ve $3$'tür, ikisinin de mertebesi $4$'tür, bu yüzden hiçbir homomorfizma bunlardan birini seçemez.
:::

Serbest modüllerin evrensel özelliği, parçalanan geniş bir dizi sınıfı verir.

::: proposition prop:modh-free-splits (Serbest modülde biten diziler parçalanır)
$P$ serbest ise $0 \to N \to M \xrightarrow{g} P \to 0$ biçimindeki her kısa tam dizi parçalanır ve $M \cong N \oplus P$ olur.
:::

::: proof
$(e_i)$, $P$'nin bir tabanı olsun. $g$ örten olduğundan $g(m_i) = e_i$ olacak şekilde $m_i \in M$ seçin. @thm:modh-free-universal gereğince $s(e_i) = m_i$ olan bir $s: P \to M$ homomorfizması vardır. O zaman $gs$ ve $\mathrm{id}_P$ tabanda çakışır, bu yüzden aynı teoremdeki teklik gereğince $gs = \mathrm{id}_P$ olur.
:::

::: lean prop:modh-free-splits
:::

Örneğin $\varphi: M \to \mathbb{Z}^k$ değişmeli gruplar arasında örten bir homomorfizma olsun. O zaman $M \cong \ker\varphi \oplus \mathbb{Z}^k$ olur. Bölüm 9, bir esas ideal bölgesi üzerindeki bir modülün serbest kısmını ayırmak için bunu kullanır.

::: check chk:modh-exact
1. $f(x) = 3x$ ve $3$ modülünde $g(x) = x$ olmak üzere $0 \to \mathbb{Z}/3 \xrightarrow{f} \mathbb{Z}/9 \xrightarrow{g} \mathbb{Z}/3 \to 0$ dizisi tam mıdır? Parçalanır mı?
2. $f(x) = 3x$ ve $3$ modülünde $g(x) = x$ olmak üzere $0 \to \mathbb{Z}/2 \xrightarrow{f} \mathbb{Z}/6 \xrightarrow{g} \mathbb{Z}/3 \to 0$ dizisi tam mıdır? Parçalanır mı?
3. $\varphi: \mathbb{Z}^3 \to \mathbb{Z}$, $\varphi(a, b, c) = a + b + c$ olsun. Bir $s$ parçalanması ve $\ker\varphi$'nin bir tabanını bulun.
:::
