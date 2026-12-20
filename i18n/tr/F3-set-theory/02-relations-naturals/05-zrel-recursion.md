---
title: Omega üzerinde tümevarım ve özyineleme
source: content/F3-set-theory/02-relations-naturals/05-zrel-recursion.md
source_hash: "bff2fd31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de tümevarım, $\mathbb{N}$ hakkında bir aksiyom olarak alındı. ZF'de ise $\omega$ hakkında bir teoremdir ve ispatı tek satırdır: $\omega$ en küçük tümevarımsal kümedir. Tümevarımdan, $\emptyset$ ve $S$ ile birlikte $\omega$'nın bir Peano sistemi olduğunu elde ederiz. Sonra F1'deki özyineleme teoremi $\omega$ için geçerli olur.

## Tümevarım

::: theorem thm:zrel-omega-induction (omega üzerinde tümevarım)
$A \subseteq \omega$ olsun. $0 \in A$ ise ve her $n \in A$ için $S(n) \in A$ ise $A = \omega$ olur.
:::

::: proof
Hipotezler $A$'nın tümevarımsal olduğunu söyler. Her tümevarımsal küme $\omega$'yı içerir, bu yüzden $\omega \subseteq A$ olur. $A \subseteq \omega$ ile birlikte bu, $A = \omega$ verir.
:::

::: lean thm:zrel-omega-induction
:::

Uygulamada, her $n \in \omega$ için bir $\varphi(n)$ özelliğini ispatlarız. Ayırma, $A = \{n \in \omega : \varphi(n)\}$ kümesini verir ve teorem $A$'ya uygulanır. Böylece F1'deki tümevarım, küme teorisinin bir formülünün ifade edebildiği her özellik için geçerlidir. Bu biçimi @prop:zrel-nat-transitive ispatında iki kez kullandık.

::: example ex:zrel-zero-or-successor (0 dışındaki her doğal sayı bir ardıldır)
$A$, $n = 0$ olan ya da bir $m \in \omega$ için $n = S(m)$ olan $n \in \omega$ elemanlarının kümesi olsun. O zaman $0 \in A$ olur ve her $n \in \omega$ için, yani özellikle her $n \in A$ için, $S(n) \in A$ olur. @thm:zrel-omega-induction gereğince $A = \omega$ bulunur.
:::

## Bir Peano sistemi

::: theorem thm:zrel-omega-peano (omega bir Peano sistemidir)
$s = \{(n, S(n)) : n \in \omega\}$ olsun. O zaman $s$, $\omega$'dan $\omega$'ya bir fonksiyondur ve $(\omega, 0, s)$ bir Peano sistemidir.
:::

::: proof
Her $n \in \omega$ için $S(n) \in \omega$ olduğundan, $s$ kümesi $\omega \times \omega$ içinden ayırma ile kesilir. Her $n$'nin tek bir ardılı vardır, bu yüzden $s$, $\omega$'dan $\omega$'ya bir fonksiyondur. @def:peano-system içindeki üç aksiyomu kontrol edelim.

1. $s$ bire birdir. $m, n \in \omega$ için $S(m) = S(n)$ olsun. $m \in S(m) = n \cup \{n\}$ olduğundan $m \in n$ ya da $m = n$ olur. Aynı şekilde $n \in m$ ya da $n = m$ olur. $m \ne n$ ise $m \in n$ ve $n \in m$ olur. $m$ geçişken olduğundan (@prop:zrel-nat-transitive), $m \in n \in m$ ifadesi $m \in m$ verir, ama @thm:zfc-no-self-member buna izin vermez. Demek ki $m = n$.
2. $0$, $s$'nin bir değeri değildir: $n \in S(n)$ olduğundan $S(n) \ne \emptyset$ olur.
3. Tümevarım aksiyomu, @thm:zrel-omega-induction sonucudur.
:::

::: lean thm:zrel-omega-peano
:::

Bire birlik ispatı, @thm:zfc-no-self-member aracılığıyla temel aksiyomunu kullandı. Temel aksiyomu olmadan da her $n \in \omega$ için $n \notin n$ olduğunu tümevarımla ispatlayabiliriz (@exr:zrel-no-self-member-nat). Bu yüzden temel aksiyomu olmayan ZF de teoremi ispatlar.

## Özyineleme

F1'deki özyineleme teoremi, bir fonksiyonun 0'daki değeri ve bir sonraki değer için bir kuralla belirlendiğini söyler. ZF'de teorem şöyle okunur.

::: theorem thm:zrel-recursion (ZF'de özyineleme teoremi)
$X$ bir küme, $a \in X$ ve $g \colon X \to X$ olsun. O zaman şu koşulları sağlayan tek bir $f \colon \omega \to X$ fonksiyonu vardır:
$$ f(0) = a \quad \text{ve} \quad f(S(n)) = g(f(n)) \text{ şu değerlerin her biri için: } n \in \omega . $$
:::

::: proof
@thm:zrel-omega-peano gereğince $(\omega, 0, s)$ bir Peano sistemidir, bu yüzden F1'deki @thm:recursion-theorem böyle tek bir $f$ verir. Onun ispatı ZF'de bir ispattır. O ispattaki kapalı kümeler $\omega \times X$ kümesinin alt kümeleridir, yani $\mathcal{P}(\omega \times X)$ kümesinin elemanlarıdır. Kapalı kümelerin kümesi $\mathcal{P}(\omega \times X)$ içinden ayırma ile kesilir ve kesişimleri @prop:zfc-intersection-set gereğince bir kümedir. Diğer her adım bir mantık adımı ya da Peano aksiyomlarının bir kullanımıdır.
:::

::: lean thm:zrel-recursion
:::

F1'in ispatı $f$'yi yukarıdan, iki kuralı sağlayan en küçük ikililer kümesi olarak kurar. İkinci bir ispat $f$'yi aşağıdan, sonlu parçalarının birleşimi olarak kurar. Tanım kümesi bir $k \in \omega$ için $S(k)$ olan, $h(0) = a$ koşulunu sağlayan ve her $i \in k$ için $h(S(i)) = g(h(i))$ olan bir $h$ fonksiyonuna *yaklaşım* diyelim. Yani bir yaklaşım, $f$'nin $\{0, 1, \dots, k\}$ üzerindeki bir parçasıdır. @fig:zrel-recursion-approx içindeki resim, $a = 1$ ve $g(x) = 2x$ için yaklaşımları gösterir.

::: figure fig:zrel-recursion-approx {fig=f3-zrel-recursion-approx width=0.85}
$f(0) = 1$ ve $f(S(n)) = 2 f(n)$ olan $f$ fonksiyonuna yaklaşımlar. $f_k$ yaklaşımı, $i \le k$ olan $(i, 2^i)$ ikililerinin kümesidir. Her satır bir sonraki satırın alt kümesidir ve hepsinin birleşimi olan son satır $f$'dir.
:::

İkinci ispat üç adımdan oluşur ve @exr:zrel-recursion-proof bunları yazmanızı ister.

1. Her $k \in \omega$ için tanım kümesi $S(k)$ olan tek bir $f_k$ yaklaşımı vardır. Bunu $k$ üzerinde tümevarımla ispatlayın: $f_0 = \{(0, a)\}$ ve $f_{S(k)} = f_k \cup \{(S(k), g(f_k(k)))\}$.
2. İki yaklaşım, ikisinin de tanımlı olduğu yerde aynı değeri alır, bu yüzden $j \in k$ için $f_j \subseteq f_k$ olur.
3. Yaklaşımlar $\mathcal{P}(\omega \times X)$ kümesinin elemanlarıdır, bu yüzden ayırma ile bir $H$ kümesi oluştururlar. $f = \bigcup H$ birleşimi, tanım kümesi $\omega$ olan bir fonksiyondur ve iki kuralı sağlar.

Genellenen ispat ikincisidir. Bölüm 4'te tanım kümesi $\omega$ yerine bir ordinaldir. Orada bir limitteki adımın tek bir önceki değeri yoktur ve parçaların birleşimi tek ilerleme yoludur.

## Sınıf fonksiyonuyla özyineleme

Bazen hiçbir $X$ kümesi bütün değerleri önceden içermez. Kısım 1.5'teki kule için $F(0) = \omega$ ve $F(S(n)) = \mathcal{P}(F(n))$ olur ve $x \mapsto \mathcal{P}(x)$ kuralı bütün kümeler üzerinde bir sınıf fonksiyonudur. İkinci ispat tek bir değişiklikle yine işler. Tanım kümesi sonlu olduğundan her yaklaşım bir kümedir ve “$h$, tanım kümesi $S(k)$ olan bir yaklaşımdır” formülü her $k$ için tek bir $h$ tanımlar. Değiştirme aksiyomu bu yaklaşımların $H$ kümesini verir ve $\bigcup H$, $F$ fonksiyonudur. Böylece @thm:zrel-recursion, $X$ kümesi yerine değiştirme kullanılarak, $g$ sınıf fonksiyonları için de geçerlidir. Kısım 1.5'in söz verdiği formül budur.

::: check chk:zrel-recursion
1. $0$ dışındaki her $n \in \omega$ için $0 \in n$ olduğunu tümevarımla ispatlayın.
2. $f(0) = 0$ ve $f(S(n)) = S(S(f(n)))$ olsun. $f_0$, $f_1$, $f_2$ yaklaşımlarını ikililer kümesi olarak yazın.
3. @thm:zrel-omega-peano ispatı, $m$'nin geçişken olduğunu nerede kullanır?
:::
