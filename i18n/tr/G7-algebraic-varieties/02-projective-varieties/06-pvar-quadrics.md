---
title: "Koordinat değişiklikleri ve kuadrikler"
source: content/G7-algebraic-varieties/02-projective-varieties/06-pvar-quadrics.md
source_hash: "89befd87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Projektif doğrusal grup

Boyutu $n + 1$ olan tersinir bir $A$ matrisi $0$'dan geçen doğruları $0$'dan geçen doğrulara taşır. Demek ki $\mathbb{P}^n$'nin bir $[a] \mapsto [Aa]$ birebir eşlemesini verir ve buna bir *projektif dönüşüm* ya da bir *koordinat değişikliği* deriz.

::: lemma lem:pvar-pgl (Eşit projektif dönüşümler) {lean="none: Mathlib has the projective linear group as a quotient of GL by the scalars, but not the action of a matrix on Projectivization with this criterion"}
İki tersinir $A$ ve $B$ matrisi, ancak ve ancak $k$'deki bir $\lambda \ne 0$ için $B = \lambda A$ ise $\mathbb{P}^n$'nin aynı projektif dönüşümünü verir.
:::

::: proof
$B = \lambda A$ ise her $a$ için $[Ba] = [Aa]$'dır. Tersine dönüşümler eşit olsun. O zaman $M = A^{-1}B$ her noktayı sabit bırakır, dolayısıyla sıfırdan farklı her vektör $M$'nin bir özvektörüdür. Bağımsız $u$ ve $v$ için $Mu = \lambda u$, $Mv = \mu v$ ve $M(u + v) = \nu(u + v)$ olsun. Katsayıları karşılaştırmak $\lambda = \nu = \mu$ verir. Demek ki bütün özdeğerler eşittir, $M = \lambda I$ ve $B = \lambda A$'dır.
:::

Demek ki projektif dönüşümlerin grubu $\mathrm{PGL}_{n + 1}(k)$'dir; bu, birim matrisin sıfırdan farklı katları modülünde $\mathrm{GL}_{n + 1}(k)$ grubudur. Bir $T : [a] \mapsto [Aa]$ projektif dönüşümü, bir $F(x)$ formunun sıfır kümesini $F(A^{-1}x)$'in sıfır kümesine taşır ve bu, derecesi aynı olan bir formdur. Demek ki $T$ bir homeomorfizmadır ve doğrusal alt uzayları aynı boyutta doğrusal alt uzaylara taşır. Bir projektif dönüşüm, iki varyeteden birini ötekine taşıyorsa bu varyeteler *projektif denktir*. Bir projektif dönüşüm herhangi bir hiperdüzlemi herhangi bir başkasına taşıyabilir, dolayısıyla sonsuzdaki hiperdüzlemin burada özel bir rolü yoktur.

::: example ex:pvar-swap (Parabolden hiperbole)
$[x : y : z] \mapsto [y : z : x]$ projektif dönüşümü $x^2 = yz$ eğrisini $z^2 = xy$ eğrisine taşır. $z = 1$ parçasında birinci eğri $y = x^2$ parabolü, ikincisi $xy = 1$ hiperbolüdür. Afin koordinatlarda dönüşüm $(x, y) \mapsto (y/x, \, 1/x)$'tir. $x = 0$ doğrusu sonsuza gider.
:::

## Ranklarına göre kuadrikler

$\operatorname{char} k \ne 2$ olsun. $x_0, \dots, x_n$'nin derecesi $2$ olan bir $Q$ formu, yalnız bir $M$ simetrik matrisi için $Q(x) = x^{\mathsf T}Mx$'tir: $m_{ii}$ elemanı $x_i^2$'nin katsayısı, $m_{ij}$ ise $x_ix_j$'nin katsayısının yarısıdır (A2, @thm:form-polarization). $Q$'nun *rankı*, $M$'nin rankıdır. Bir koordinat değişikliği $M$'nin yerine [[congruent-matrices|kongrüent bir matris]] olan $P^{\mathsf T}MP$'yi koyar, dolayısıyla rankı değiştirmez.

::: theorem thm:pvar-quadrics (Ranklarına göre kuadrikler) {lean="none: Mathlib has the diagonalization of quadratic forms, but not the normal form x_0^2 + ... + x_(r-1)^2 over an algebraically closed field with the classes of quadrics in P^n"}
$k$, $\operatorname{char} k \ne 2$ olan cebirsel kapalı bir cisim olsun. $n \ge 1$ olsun ve $Q$, $\mathbb{P}^n$ üzerinde derecesi $2$, rankı $r$ olan sıfırdan farklı bir form olsun.

1. $Q(Px) = x_0^2 + x_1^2 + \dots + x_{r - 1}^2$ olan tersinir bir $P$ matrisi vardır.
2. İki $V(Q)$ ve $V(Q')$ kuadriği ancak ve ancak $Q$ ile $Q'$'nün rankları aynıysa projektif denktir. Demek ki $\mathbb{P}^n$'de, $r = 1, \dots, n + 1$ için, $n + 1$ kuadrik sınıfı vardır.
3. $Q$ ancak ve ancak $r \le 2$ ise iki doğrusal formun çarpımıdır.
:::

::: proof
1. $M$ matrisi bir $\operatorname{diag}(d_0, \dots, d_n)$ köşegen matrisine kongrüenttir (A2, @thm:form-orthogonal-basis). Kongrüans rankı korur, dolayısıyla $d_i$'lerin tam $r$ tanesi $0$ değildir ve koordinatların bir permütasyonundan sonra bunlar $d_0, \dots, d_{r - 1}$'dir. Cisim, $c_i^2 = d_i$ olan $c_i$'leri içerir. $i < r$ için $x_i$'nin yerine $x_i/c_i$ koyun.
2. Ranklar aynıysa 1. madde her kuadrikten $x_0^2 + \dots + x_{r - 1}^2 = 0$ kuadriğine bir projektif dönüşüm verir, dolayısıyla bunlar denktir. Tersine bir projektif dönüşüm $V(Q)$'yu $V(Q')$'ne taşısın. $Q'$'de, rankını koruyan bir koordinat değişikliği yapın ve $V(Q) = V(Q')$ olduğunu varsayın. @prop:pvar-line-hypersurface gereğince $V(Q) \ne \emptyset$ olduğundan, @thm:pvar-nullstellensatz gereğince $\operatorname{rad}(Q) = \operatorname{rad}(Q')$'dür. $Q$'nun yinelenen çarpanı yoksa $\operatorname{rad}(Q) = (Q)$'dur, dolayısıyla $Q$, $Q'$'nü böler. İkisinin de derecesi $2$'dir, dolayısıyla $Q' = cQ$'dur ve ranklar aynıdır. $Q'$'nün yinelenen çarpanı yoksa aynısı geçerlidir. İkisinin de varsa her biri, bir doğrusal formun karesinin sabit bir katıdır ve ikisinin de rankı $1$'dir.
3. $r \le 2$ ise 1. madde gereğince $Q = x_0^2$ ya da $i^2 = -1$ olmak üzere $Q = x_0^2 + x_1^2 = (x_0 + ix_1)(x_0 - ix_1)$ alabiliriz. Tersine $\ell$ ve $m$ doğrusal formlarıyla $Q = \ell m$ olsun. $\ell$'nin $y_0$, $m$'nin ise $cy_0$ ya da $y_1$ olduğu koordinatlar seçin. $Q$'nun bu koordinatlardaki matrisi, boyutu $2$ olan sol üst bloğun dışında $0$'dır, dolayısıyla $r \le 2$'dir.
:::

$M$'nin çekirdeğinin geometrik bir anlamı vardır. 1\. maddenin koordinatlarında bu, $x_0 = \dots = x_{r - 1} = 0$ uzayıdır ve boyutu $n - r$ olan $\mathbb{P}(\ker M)$ doğrusal alt uzayı kuadriğin *tepesidir*. $n \ge 2$ için, rankı $r \le n$ olan bir kuadrik bir konidir: noktalarını tepenin bir $v$ noktasıyla birleştiren doğruların birleşimidir. Gerçekten de $Mv = 0$ olduğunda $Q(sa + tv) = s^2Q(a)$'dır. @fig:pvar-ranks, $\mathbb{P}^3$'teki dört durumu gösterir.

::: figure fig:pvar-ranks {fig=g7-pvar-ranks width=0.98}
Tek bir afin parçada, ranklarına göre $\mathbb{P}^3$'teki kuadrikler. (a) Rank $4$: iki doğru ailesi olan $x^2 + y^2 - z^2 = 1$ yüzeyi. (b) Rank $3$: tepe noktası olan bir koni. (c) Rank $2$: iki düzlem. (d) Rank $1$: iki kez sayılan tek bir düzlem. Resimler yalnızca gerçek noktaları gösterir.
:::

$\mathbb{R}$ üzerinde daha çok sınıf vardır: $x_0^2 + x_1^2 - x_2^2$ ile $x_0^2 + x_1^2 + x_2^2$'nin rankı aynıdır ve yalnızca birincinin gerçek bir sıfırı vardır. $k$ üzerindeki konikler için üç sınıf vardır: rankı $3$ olan bir konik, bir doğru çifti ve bir çift katlı doğru.

::: example ex:pvar-rank-example (Rankı bulmak)
$Q = x^2 + 2xy + 4yz - 4z^2$ olsun. Tam kareye tamamlayın: $Q = (x + y)^2 - y^2 + 4yz - 4z^2 = (x + y)^2 - (y - 2z)^2$. Demek ki rank $2$'dir ve $Q = (x + 2y - 2z)(x + 2z)$'dir. Konik, $[-2 : 2 : 1]$ tepe noktasında kesişen bir doğru çiftidir.
:::

## Rankı 3 olan konik

@thm:pvar-quadrics gereğince $\operatorname{char} k \ne 2$ olduğunda rankı $3$ olan bütün konikler projektif denktir. Bu, Kısım 1'in sorusunu cevaplar. Bir elipsin, bir parabolün ve bir hiperbolün $\mathbb{C}$ üzerindeki kapanışları, üç parçada görülen tek bir eğridir. Onun için iyi bir denklem $xz = y^2$'dir, çünkü bu denklem bütün noktalarının bir listesiyle birlikte gelir.

::: proposition prop:pvar-conic-line (Bir doğru olarak konik) {lean="none: the bijection from P^1 to the conic xz = y^2 is a computation with representatives in Projectivization that Mathlib does not give as a short proof"}
$[s : t] \mapsto [s^2 : st : t^2]$ dönüşümü, $\mathbb{P}^1$'den $\mathbb{P}^2$'deki $V(xz - y^2)$ koniğine bir birebir eşlemedir. Bu, her cisim üzerinde geçerlidir.
:::

::: proof
Dönüşüm iyi tanımlıdır: $s$ ile $t$'yi $\lambda$ ile çarparsak üç koordinat $\lambda^2$ çarpanını alır ve hepsi birden $0$ değildir. Görüntü koniğin üzerindedir. $[a : b : c]$, $ac = b^2$ eşitliğini sağlasın. $a \ne 0$ ise $a = 1$ alabiliriz, dolayısıyla $c = b^2$'dir ve nokta $[1 : b]$'nin görüntüsüdür. Başka hiçbir noktanın görüntüsü değildir, çünkü $s \ne 0$ ve $t/s = b$ belirlenmiştir. $a = 0$ ise $b = 0$'dır ve nokta $[0 : 0 : 1]$'dir; bu, yalnızca $[0 : 1]$'in görüntüsüdür.
:::

$s = 1$ ile bu, $\mathbb{A}^1$'den koniğe giden $t \mapsto [1 : t : t^2]$ dönüşümüdür. Koniğin bir noktasını, $t = \infty$'un görüntüsünü kaçırır. Bölüm 3, konik ile $\mathbb{P}^1$'in izomorf varyeteler olduğunu gösterir.

::: pitfall pit:pvar-char-two (Karakteristik 2)
Karakteristik $2$'de derecesi $2$ olan bir form genel olarak bir simetrik matrisle verilmez, çünkü bir katsayının yarısını alamayız. Bir $\sum_i d_ix_i^2$ köşegen formu orada, $c_i^2 = d_i$ olmak üzere $\sum_i c_ix_i$ doğrusal formunun karesidir. Demek ki bir kare olmayan $x^2 + yz$'nin köşegen biçimi yoktur. @exr:pvar-char-two, bu koniğin, başka karakteristikte rankı $3$ olan hiçbir koniğin taşımadığı bir özelliğini gösterir.
:::

::: check chk:pvar-quadrics
1. $x_0x_1 + x_2x_3$'ün rankı nedir ve $x_0x_1$'in rankı nedir?
2. Hangi matrisler $\mathbb{P}^n$'nin birim dönüşümünü verir?
3. $\mathbb{P}^3$'te rankı $3$ olan bir kuadrik: tepesi nedir?
:::
