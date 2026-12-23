---
title: "Bölenler ve derece"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/03-cdiv-degree.md
source_hash: "17b1faaa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bölenler

Bir fonksiyonun bütün sıfırlarını ve kutuplarını tek bir biçimsel toplamda yazarız.

::: definition def:cdiv-divisor (Bölen, derece, bir fonksiyonun böleni)
$C$'nin noktalarının, $n_p$ tam sayılarıyla sonlu bir $D = \sum_p n_p \, p$ biçimsel toplamına $C$ için **eğri üzerinde bölen** (divisor on a curve) denir. $D$'nin *derecesi* $\deg D = \sum_p n_p$'dir. Bütün $n_p \ge 0$ ise $D$ böleni *efektiftir*. $D - E$ efektif ise $D \ge E$ yazarız. $f \ne 0$ olan bir $f \in k(C)$ *fonksiyonunun böleni* şudur:
$$ \operatorname{div} f = \sum_{p \in C} (\operatorname{ord}_p f) \, p . $$ {#eq:cdiv-div}
Bu biçimdeki bir bölen *esastır*.
:::

::: lean def:cdiv-divisor
:::

@eq:cdiv-div içindeki toplam @lem:cdiv-finite gereğince sonludur. Bölenler, tabanı noktalar olan serbest bir değişmeli grup oluşturur ve derece $\mathbb{Z}$'ye bir homomorfizmadır. $p$'nin $D$'deki katsayısı için $n_p(D)$ yazarız. $\mathbb{P}^1$'in sayılarla verilen noktaları için köşeli parantez kullanırız: $2[0] - [\infty]$ bir sayı değil, doğru üzerinde bir bölendir. @eq:cdiv-order-rules gereğince
$$ \operatorname{div}(fg) = \operatorname{div} f + \operatorname{div} g , \qquad \operatorname{div}(1/f) = -\operatorname{div} f . $$ {#eq:cdiv-div-product}
$\operatorname{div} f \ge 0$ ise $f$ her yerde regülerdir, dolayısıyla $f$ sabittir (@cor:mrat-constant). Demek ki bölenleri aynı olan iki fonksiyon birbirinden sabit bir çarpanla ayrılır.

::: example ex:cdiv-cubic-divisors (Kübik üzerinde bölenler)
$\operatorname{char} k \ne 2$ ile $y^2 = x^3 - x$ üzerinde @ex:cdiv-cubic-orders şunu verir:
$$ \operatorname{div} x = 2 \, (0, 0) - 2 \, O , \qquad \operatorname{div} y = (0, 0) + (1, 0) + (-1, 0) - 3 \, O . $$ {#eq:cdiv-cubic-divisors}
Başka sıfır yoktur, çünkü yalnızca $(0, 0)$'da $x = 0$'dır ve yalnızca üç noktada $y = 0$'dır.
:::

## Bir morfizmanın derecesi

$\varphi : C \to C'$, eğrilerin sabit olmayan bir morfizması olsun. Örtendir ve $\varphi^*$, $k(C)$'yi $k(C')$'nin bir genişlemesi yapar (@cor:cdiv-fields). İki cisim de $k$ üzerinde sonlu üreteçlidir ve aşkınlık dereceleri $1$'dir, dolayısıyla bu genişleme sonludur.

::: definition def:cdiv-morphism-degree (Derece ve dallanma indeksi) {lean="none: Mathlib has no morphisms of smooth projective curves with pullbacks of functions, so their degree and ramification indices have no statement there"}
Sabit olmayan bir $\varphi : C \to C'$ için **eğrilerin morfizmasının derecesi** (degree of a morphism of curves) $\deg \varphi = [k(C) : \varphi^*k(C')]$ sayısıdır. $\varphi$'nin $p \in C$'deki *dallanma indeksi*, $u$, $\varphi(p)$'de bir yerel üreteç olmak üzere, $e_p = \operatorname{ord}_p(\varphi^*u)$'dur. $e_p > 1$ ise $\varphi$, $p$'de *dallanmıştır* ve $\varphi(p)$ bir *dal noktasıdır*.
:::

$\varphi^*$, $\mathcal{O}_{C',\varphi(p)}$'nin tersinir elemanlarını $\mathcal{O}_{C,p}$'nin tersinir elemanlarına gönderdiğinden $e_p$ sayısı $u$'ya bağlı değildir. $e_p \ge 1$'dir ve
$$ \operatorname{ord}_p(\varphi^*f) = e_p \cdot \operatorname{ord}_{\varphi(p)} f \qquad \text{şu fonksiyonlar için: } f \in k(C') . $$ {#eq:cdiv-order-pullback}

@fig:cdiv-fibres içindeki $t^3 - 3t$ polinomuna bir $\mathbb{P}^1 \to \mathbb{P}^1$ morfizması olarak bakın. Bir lifin genel olarak üç noktası vardır. $2$'nin ve $\infty$'un üzerinde daha az nokta vardır, ama dallanma indekslerinin toplamı yine $3$'tür.

::: figure fig:cdiv-fibres {fig=g7-cdiv-fibres width=0.85}
$\operatorname{char} k \ne 2, 3$ ile $\varphi(t) = t^3 - 3t$'nin dört lifi. Büyük sayılar dallanma indeksleri, küçük sayılar $t$'nin değerleridir. Örneğin $t^3 - 3t - 2 = (t + 1)^2(t - 2)$'dir. Her lifin toplamı $3$'tür.
:::

::: theorem thm:cdiv-degree (Liflerdeki noktalar) {lean="none: Mathlib has the fundamental identity for Dedekind domains, but not for morphisms of smooth projective curves with the points of a fibre"}
$\varphi : C \to C'$, pürüzsüz projektif eğrilerin sabit olmayan bir morfizması olsun. Her $q \in C'$ için
$$ \sum_{p \in \varphi^{-1}(q)} e_p = \deg \varphi . $$ {#eq:cdiv-fibre-sum}
:::

::: proof
$n = \deg\varphi$ olsun ve $k(C')$'yi $k(C)$ içindeki görüntüsüyle özdeşleştirelim. Her lif, $C$'nin tamamı olmayan kapalı bir kümedir, dolayısıyla sonludur. @prop:vdim-finite-fibres gereğince $\varphi$ morfizması sonludur. Demek ki $q$'nun öyle bir afin açık $V$ komşuluğu vardır ki $\varphi^{-1}(V)$ afindir ve $B = k[\varphi^{-1}(V)]$, $A = k[V]$ üzerinde sonlu üreteçli bir modüldür.

*Yerelleştirme.* $S \subseteq A$, $s(q) \ne 0$ olan fonksiyonların kümesi olsun. O zaman $S^{-1}A = \mathcal{O}_{C',q}$, yerel üreteci $u$ olan bir ayrık değerleme halkasıdır. $B_q = S^{-1}B$ halkası onun üzerinde sonlu üreteçli bir modüldür ve $k(C)$ cisminin içinde bulunduğundan burulması yoktur. Demek ki serbesttir (A4, @cor:snf-torsion-free). $r$ rankı olsun. $u$'yu tersinir yaparsak $k(C')$ cismi üzerinde, boyutu $r$ olan bir tamlık bölgesi elde ederiz. Bu tamlık bölgesi bir cisimdir ve kesirler cismi $k(C)$'dir. Demek ki $k(C)$'dir ve $r = n$'dir. $\mathcal{O}_{C',q}/(u) = k$ olduğundan
$$ \dim_k B_q/uB_q = n . $$ {#eq:cdiv-fibre-dimension}

*Maksimal idealler.* $B$'nin maksimal idealleri $\varphi^{-1}(V)$'nin $p$ noktalarına aittir. $p$'nin ideali $\varphi^*(S)$ ile ancak ve ancak $\varphi(p) \ne q$ ise kesişir. Demek ki $B_q$'nun maksimal idealleri $\varphi^{-1}(q)$ lifinin $p_1, \dots, p_s$ noktalarına aittir ve $p_i$'nin $\mathfrak{m}_i$ idealindeki yerelleştirme $\mathcal{O}_{C,p_i}$'dir. Bunlar ayrık değerleme halkalarıdır. Demek ki $B_q$ bir Dedekind bölgesidir (A7, @prop:dede-local) ve
$$ uB_q = \mathfrak{m}_1^{e_1} \cdots \mathfrak{m}_s^{e_s} \quad \text{burada } e_i = \operatorname{ord}_{p_i}(u) = e_{p_i} $$ {#eq:cdiv-fibre-ideal}
olur (A7, @thm:dede-factorization). Çin kalan teoremi gereğince (A4, @thm:rcrt-crt) $B_q/uB_q$, $B_q/\mathfrak{m}_i^{e_i}$ halkalarının çarpımıdır. Bunların her biri, $p_i$'de bir $t_i$ yerel üreteciyle $\mathcal{O}_{C,p_i}/(t_i^{e_i})$'dir. $k$ üzerindeki tabanı $1, t_i, \dots, t_i^{e_i - 1}$'dir. Demek ki $\dim_k B_q/uB_q = e_1 + \dots + e_s$'dir ve @eq:cdiv-fibre-dimension iddiayı verir.
:::

Teoremde $k(C)$'nin $k(C')$ üzerinde ayrılabilir olması gerekmez.

::: example ex:cdiv-frobenius (Frobenius dönüşümü)
$\operatorname{char} k = p > 0$ ve $\varphi : \mathbb{P}^1 \to \mathbb{P}^1$, $t \mapsto t^p$ olsun. O zaman $\varphi^*k(t) = k(t^p)$ ve $\deg\varphi = p$'dir. $k$'nin bir elemanının tek bir $p$. kökü vardır, dolayısıyla $\varphi$ birebir örtendir. $t^p - a^p = (t - a)^p$ olduğundan her dallanma indeksi $p$'dir. Demek ki her lif, $p$ kez sayılan tek bir noktadır. $\varphi$ dönüşümü, izomorfizma olmayan birebir örten bir morfizmadır.
:::

::: corollary cor:cdiv-degree-zero (Kutuplar kadar sıfır) {lean="none: Mathlib has no morphism to P^1 from a function on a curve, so the count of zeros and poles by [k(C) : k(f)] has no statement there"}
$f \in k(C)$ sabit olmasın. Mertebeleriyle sayıldığında $f$'nin sıfırlarının sayısı ve $f$'nin kutuplarının sayısı, ikisi de, $[k(C) : k(f)]$'ye eşittir. Sıfırdan farklı her $f \in k(C)$ için $\deg \operatorname{div} f = 0$'dır.
:::

::: proof
$f$'yi bir $C \to \mathbb{P}^1$ morfizması olarak ele alın (@prop:cdiv-extend). Derecesi $[k(C) : k(f)]$'dir. Doğrunun $t$ koordinatı $0$'da bir yerel üreteçtir ve geri çekmesi $f$'dir. Demek ki $f$'nin bir $p$ sıfırında $e_p = \operatorname{ord}_p f$'dir. Bir kutupta $e_p = \operatorname{ord}_p(1/f) = -\operatorname{ord}_p f$'dir. @thm:cdiv-degree teoremini $0$'ın ve $\infty$'un liflerine uygularız.
:::

::: corollary cor:cdiv-one-pole (Tek bir basit kutup) {lean="none: Mathlib has no morphism to P^1 from a function on a curve and no degree of morphisms of curves, so this corollary has no statement there"}
Bir $f \in k(C)$'nin tek bir kutbu varsa ve bu kutbun mertebesi $1$ ise $f : C \to \mathbb{P}^1$ bir izomorfizmadır.
:::

::: proof
@cor:cdiv-degree-zero gereğince $f$'nin derecesi $1$'dir. Demek ki $k(C) = k(f)$'dir ve @cor:cdiv-fields gereğince $f$ bir izomorfizmadır.
:::

Bu, açılıştaki soruyu kübiğin her noktasında yanıtlar. $\operatorname{char} k \ne 2$ için $y^2 = x^3 - x$ eğrisi rasyonel değildir (@prop:mrat-cubic-not-rational). Demek ki üzerinde, bir basit kutbu olan ve başka kutbu olmayan hiçbir fonksiyon yoktur.

## Doğruların ve formların bölenleri

$C \subseteq \mathbb{P}^n$ olsun ve $G$, $C$ üzerinde özdeş olarak $0$ olmayan, derecesi $e$ olan bir form olsun. $p \in C$'de $L(p) \ne 0$ olan bir $L$ doğrusal formu seçer ve $\operatorname{ord}_p G = \operatorname{ord}_p(G/L^e)$ koyarız. Bu, $L$'ye bağlı değildir. Pürüzsüz bir düzlem eğrisi için hem bir fonksiyonun mertebesi hem de bir formun mertebesi Bölüm 6'dakilerdir (@def:pcrv-order). *Bir formun böleni* $\operatorname{div} G = \sum_p (\operatorname{ord}_p G) \, p$'dir. Bu bölen efektiftir. $G$ ve $G'$'nin dereceleri aynı ise
$$ \operatorname{div} G - \operatorname{div} G' = \operatorname{div}(G/G') . $$ {#eq:cdiv-form-quotient}
olur. Demek ki $\operatorname{div} G$'nin derecesi yalnızca $e$'ye bağlıdır. Bir doğrusal formun böleni için $H$ yazar ve ona *hiperdüzlem kesiti*, $n = 2$ ise doğru kesiti deriz. O zaman $\deg \operatorname{div} G = e \cdot \deg H$'dir. Derecesi $d$ olan pürüzsüz bir $C = V(F)$ düzlem eğrisi için $G$'nin $p$'deki mertebesi $i_p(F, G)$ kesişim sayısıdır (@prop:bzt-order). Bézout teoremi (@thm:bzt-bezout) $\deg \operatorname{div} G = de$ verir. Özel olarak pürüzsüz bir düzlem eğrisinin bir doğru kesitinin derecesi $d$'dir. @fig:cdiv-divisor-line içinde bu, iki fonksiyonun bölenlerini verir.

::: figure fig:cdiv-divisor-line {fig=g7-cdiv-divisor-line width=0.95}
$y^2 = x^3 - x$ kübiği üzerinde üç doğru. $L$ doğrusu onu $p$, $q$ ve $r$'de keser. $T$ doğrusu $p$'deki teğettir ve eğriyi bir kez daha $s$'de keser. Düşey $M$ doğrusu $r$'den, $r'$'den ve sonsuzdaki $O$ noktasından geçer. Demek ki $\operatorname{div}(L/M) = p + q - r' - O$ ve $\operatorname{div}(T/L) = p + s - q - r$'dir.
:::

Bu kübik üzerinde sonsuzdaki doğru $3O$'yu verir. Demek ki $p$, $q$ ve $r$'den geçen bir doğrunun $\lambda(x, y) = 0$ afin denklemindeki $\lambda$, şunu sağlayan bir fonksiyondur:
$$ \operatorname{div} \lambda = p + q + r - 3 \, O . $$ {#eq:cdiv-three-points}

## Bölen sınıfları

::: definition def:cdiv-class-group (Doğrusal denklik, sınıf grubu)
$C$ üzerindeki $D$ ve $E$ bölenleri, $D - E$ esas ise *doğrusal denktir* ve $D \sim E$ yazılır. Bütün bölenlerin, esas bölenlere göre $\operatorname{Cl}(C)$ bölüm grubuna $C$ **eğrinin bölen sınıfları grubu** (divisor class group of a curve) denir. Derecesi $0$ olan sınıflar $\operatorname{Cl}^0(C)$ alt grubunu oluşturur.
:::

::: lean def:cdiv-class-group
:::

@cor:cdiv-degree-zero gereğince denk bölenlerin derecesi aynıdır. Demek ki derece, çekirdeği $\operatorname{Cl}^0(C)$ olan örten bir $\operatorname{Cl}(C) \to \mathbb{Z}$ homomorfizmasıdır. @eq:cdiv-form-quotient gereğince $C \subseteq \mathbb{P}^n$'nin bütün hiperdüzlem kesitleri aynı sınıftadır ve derecesi $e$ olan bir form için $\operatorname{div} G \sim eH$'dir.

::: proposition prop:cdiv-line-classes (Doğru üzerindeki sınıflar) {lean="none: Mathlib has no isomorphisms of smooth projective curves with P^1 and no degree map on the class group of P^1 as a curve"}
Pürüzsüz bir projektif $C$ eğrisi için ancak ve ancak $C \cong \mathbb{P}^1$ ise $\operatorname{Cl}^0(C) = 0$'dır. Demek ki $\deg : \operatorname{Cl}(\mathbb{P}^1) \to \mathbb{Z}$ bir izomorfizmadır.
:::

::: proof
Kısım 8.1 gereğince $\mathbb{P}^1$ üzerinde derecesi $0$ olan her bölen esastır. Tersine, $\operatorname{Cl}^0(C) = 0$ olsun ve $p \ne q$, $C$'nin noktaları olsun. O zaman bir $f$ için $q - p = \operatorname{div} f$'dir. Bu fonksiyonun, mertebesi $1$ olan tek bir kutbu vardır ve @cor:cdiv-one-pole sonucunu uygularız.
:::

Pürüzsüz bir kübik üzerinde $\operatorname{Cl}^0(C)$'nin elemanları noktalara karşılık gelir (@exr:cdiv-cubic-classes).

Sabit olmayan bir $\varphi : C \to C'$ morfizması bölenleri de taşır. Bir $q \in C'$ noktası için $\varphi^*q = \sum_{p \in \varphi^{-1}(q)} e_p \, p$ olsun ve bunu doğrusallıkla bütün bölenlere genişletin. @thm:cdiv-degree ve @eq:cdiv-order-pullback gereğince
$$ \deg \varphi^*D = \deg\varphi \cdot \deg D , \qquad \varphi^*\operatorname{div} f = \operatorname{div} \varphi^*f . $$ {#eq:cdiv-pullback}
Demek ki $\varphi^*$ bir $\operatorname{Cl}(C') \to \operatorname{Cl}(C)$ homomorfizmasıdır.

## Bir böleni hesaplamak

$C$, $k = \overline{\mathbb{F}}_p$ üzerinde $y^2 = h(x)$'in pürüzsüz modeli olsun; burada $p$, $2$'den farklıdır, $h$'nin katsayıları $\mathbb{F}_p$'dedir, $e$ derecesi tek sayıdır ve bütün kökleri basittir. Afin kısımda kutbu olmayan bir fonksiyon $f = A(x) + B(x)y$'dir. *Normu* şu polinomdur:
$$ N = (A + By)(A - By) = A^2 - B^2h . $$ {#eq:cdiv-norm}
$(x, y) \mapsto (x, -y)$ dönüşümü $f$'yi $A - By$'ye çevirir. Demek ki her $a \in k$ için $N$'nin $x = a$'daki mertebesi, $f$'nin $x = a$ olan noktalardaki mertebelerinin toplamıdır. Burada $A$ ve $B$ polinomlarının katsayıları $\mathbb{F}_p$'dedir. Algoritma, koordinatları $\mathbb{F}_p$'de olan noktalardaki mertebeleri bulur ve öteki bütün noktalardaki mertebeleri toplar.

::: algorithm alg:cdiv-divisor ($y^2 = h(x)$ üzerinde bir fonksiyonun böleni)
Girdi: $h$ ve katsayıları $\mathbb{F}_p$'de olan, sıfırdan farklı bir $f = A(x) + B(x)y$ fonksiyonu. Çıktı: $f$'nin $O$'daki ve koordinatları $\mathbb{F}_p$'de olan her noktadaki mertebesi ve öteki noktalardaki mertebelerinin toplamı.

1. $\operatorname{ord}_O f = -\max(2\deg A, \ 2\deg B + e)$ koyun; sıfır polinomunun terimini dışarıda bırakın.
2. Bir $(a, 0)$ noktası için $m$ ve $n$, $A$'nın ve $B$'nin $a$'daki mertebeleri olsun. $f$'nin mertebesi $\min(2m, 2n + 1)$'dir.
3. $b \ne 0$ olan bir $(a, b)$ noktası için en büyük ortak kuvveti ayırın: $A = (x - a)^rA_1$ ve $B = (x - a)^rB_1$. $A_1(a) + B_1(a)b \ne 0$ ise mertebe $r$'dir. Değilse $r$ artı $A_1^2 - B_1^2h$'nin $a$'daki mertebesidir.
4. Öteki mertebelerin toplamı, $\deg N$ eksi $N$'nin, $h(a)$'nın $\mathbb{F}_p$'de bir kare olduğu $a \in \mathbb{F}_p$'lerdeki mertebeleridir.
:::

```go file=examples/G7/divisors/divisors.go region=divisor
// Div returns the divisor of f, not 0.
func (c Curve) Div(f Func) Divisor {
    d := Divisor{Orders: map[Point]int{}, AtO: 2 - 2*len(f.A)} // the degree of A is len(f.A)-1
    if len(f.B) > 0 {
        d.AtO = min(d.AtO, 3-2*len(f.B)-len(c.H))
    }
    norm := c.Norm(f)
    for x := 0; x < c.P; x++ {
        var n int
        n, norm = c.split(norm, x)
        if points := c.Over(x); len(points) == 0 {
            d.Rest += n
        } else {
            for _, q := range points {
                if o := c.Order(f, q); o != 0 {
                    d.Orders[q] = o
                }
            }
        }
    }
    d.Rest += len(norm) - 1 // zeros over x outside F_p
    return d
}
```

Adım 1, @eq:cdiv-hyperelliptic-orders eşitlikleridir: iki kutup mertebesi, biri çift sayı, öteki tek sayı olduğundan farklıdır. Adım 2'de $y$ fonksiyonu bir yerel üreteçtir ve $x - a$'nın mertebesi $2$'dir. Demek ki iki terimin mertebelerinin paritesi yine farklıdır. Adım 3'te $x - a$ fonksiyonu bir yerel üreteçtir. $f_1 = A_1 + B_1y$, $(a, b)$'de $0$ ise $A_1 - B_1y$ orada $0$ değildir. Aksi hâlde $A_1(a) = 0$ ve $2bB_1(a) = 0$ olurdu ve $A_1$ ile $B_1$'in ortak bir kökü olurdu. Demek ki $f_1$'in mertebesi normunun mertebesiyle aynıdır. Testler her bölenin derecesinin $0$ olduğunu, çarpımların toplamları verdiğini ve doğruların @eq:cdiv-three-points eşitliğini verdiğini kontrol eder.

$\mathbb{F}_7$ üzerinde $y^2 = x^3 - x$ üzerindeki $y - x$ için program $(0, 0)$'da $1$ mertebesini, $O$'da $-3$ mertebesini ve öteki noktalarda $2$ toplamını bulur. Elle: $N = x^2 - (x^3 - x) = -x(x^2 - x - 1)$'dir ve $x^2 - x - 1$'in $\mathbb{F}_7$'de kökü yoktur, çünkü diskriminantı olan $5$ bir kare değildir. $\overline{\mathbb{F}}_7$'deki iki kökü, $y = x$ doğrusu üzerindeki öteki iki noktayı verir.

::: check chk:cdiv-degree
1. $y^2 = x^3 - x$ üzerindeki $x^2$ fonksiyonu $\mathbb{P}^1$'e bir morfizma verir. Derecesi nedir ve $0$'ın üzerindeki dallanma indeksleri nedir?
2. $p = (a, b)$ ve $q = (a, -b)$, $y^2 = x^3 - x$ üzerinde noktalar olsun. $p + q \sim 2O$ olduğunu gösterin.
3. $\operatorname{Cl}^0(C) \ne 0$ olan bir $C$ eğrisi üzerinde, biricik kutbu mertebesi $2$ olan bir nokta olan bir fonksiyon bulunabilir mi?
:::
