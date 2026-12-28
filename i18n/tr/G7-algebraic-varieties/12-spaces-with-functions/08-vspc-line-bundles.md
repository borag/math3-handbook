---
title: "Doğru demetleri"
source: content/G7-algebraic-varieties/12-spaces-with-functions/08-vspc-line-bundles.md
source_hash: "711af3d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$d$ dereceli bir form $\mathbb{P}^n$ üzerinde bir fonksiyon değildir, çünkü $F(cx) = c^dF(x)$'tir. Ama her $x_i \ne 0$ sayfasında $F/x_i^d$ oranı bir fonksiyondur. İki sayfanın ortak kısmında iki fonksiyon $(x_j/x_i)^d$ çarpanı kadar farklıdır. Demek ki bir form, sayfayı çevirdiğimizde değeri bilinen bir kurala göre değişen bir fonksiyondur.

## Geçiş fonksiyonları

::: definition def:vspc-line-bundle (Doğru demeti) {lean="none: Mathlib has no varieties as spaces with functions with morphisms between them, so algebraic line bundles have no statement there"}
$X$ bir varyete olsun. $X$ üzerinde bir **cebirsel doğru demeti** (algebraic line bundle), her $\mathcal{L}_p = \pi^{-1}(p)$ lifi $k$ üzerinde boyutu $1$ olan bir vektör uzayı olan bir $\pi : \mathcal{L} \to X$ morfizmasıyla birlikte bir $\mathcal{L}$ varyetesidir. Bunun yanında $X$'in boş olmayan $U_i$ açık kümelerinden oluşan sonlu bir örtüsü ve her $\mathcal{L}_p$'yi doğrusal olarak $\{ p \} \times k$ üzerine gönderen $\Phi_i : \pi^{-1}(U_i) \to U_i \times \mathbb{A}^1$ izomorfizmaları bulunmalıdır.

$\mathcal{L}$'nin bir *kesiti*, $\pi \circ s = \mathrm{id}_X$ olan bir $s : X \to \mathcal{L}$ morfizmasıdır. $X$ üzerindeki doğru demetlerinin bir izomorfizması, her $p$ için $\mathcal{L}_p$'yi doğrusal olarak $\mathcal{L}'_p$ üzerine gönderen bir varyete izomorfizmasıdır.
:::

$U_i \cap U_j$ üzerinde, sıfırı olmayan bir $g_{ij}$ fonksiyonuyla şu vardır:
$$ \Phi_i \circ \Phi_j^{-1}(p, v) = (p, g_{ij}(p) \, v) $$ {#eq:vspc-transition}
Bu fonksiyon regülerdir, çünkü $g_{ij}(p)$, $(p, 1)$'in görüntüsünün ikinci koordinatıdır. $g_{ij}$'ler *geçiş fonksiyonlarıdır* ve şunları sağlarlar:
$$ g_{ii} = 1 , \qquad g_{ij} \, g_{jl} = g_{il} \quad \text{, şunun üzerinde: } U_i \cap U_j \cap U_l . $$ {#eq:vspc-cocycle}
Bir $s$ kesiti $U_i$ üzerinde, $\Phi_i(s(p)) = (p, s_i(p))$ olan bir $s_i$ regüler fonksiyonuyla verilir. Demek ki $\mathcal{L}$'nin kesitleri, şu özellikteki $s_i \in \mathcal{O}_X(U_i)$ aileleridir:
$$ s_i = g_{ij} \, s_j \quad \text{, şunun üzerinde: } U_i \cap U_j . $$ {#eq:vspc-section}
Bunlar $k$ üzerinde bir vektör uzayı oluşturur. *Aşikâr* $X \times \mathbb{A}^1$ demetinde bütün $g_{ij} = 1$'dir ve kesitleri $X$ üzerindeki regüler fonksiyonlardır.

::: proposition prop:vspc-transition (Geçiş fonksiyonlarından demetler) {lean="none: Mathlib has no algebraic line bundles on varieties, so bundles from transition functions have no statement there"}
$U_1, \dots, U_r$, $X$ varyetesinin boş olmayan açık kümelerle bir örtüsü olsun.

1. $U_i \cap U_j$ üzerinde sıfırı olmayan ve @eq:vspc-cocycle koşulunu sağlayan $g_{ij}$ regüler fonksiyonları bir doğru demetinin geçiş fonksiyonlarıdır.
2. Geçiş fonksiyonları $g_{ij}$ ve $g_{ij}'$ olan doğru demetleri ancak ve ancak $U_i$ üzerinde sıfırı olmayan ve bütün $i, j$ için $g_{ij}' = h_i \, g_{ij} \, h_j^{-1}$ olan $h_i$ regüler fonksiyonları varsa izomorftur.
:::

::: proof
1. $U_j \times \mathbb{A}^1$ varyetelerini, $j$ sayfasından $i$ sayfasına $\varphi_{ji}(p, v) = (p, g_{ij}(p)v)$ ile yapıştıralım. @eq:vspc-triple koşulu @eq:vspc-cocycle koşuludur. @thm:vspc-gluing teoreminin 2. maddesi gereğince $U_j$'ye izdüşümler bir $\pi : \mathcal{L} \to X$ morfizması verir. Bir lif üzerindeki doğrusal yapı sayfaya bağlı değildir. $\mathcal{L}$, @thm:vspc-normalization içinde $\tilde{X}$ için kullandığımız akıl yürütme gereğince ayrılmıştır: her $U_i$ üzerinde $U_i \times \mathbb{A}^1$ uzayı ayrılmıştır ve $X$ ayrılmıştır.
2. Bir $\theta$ izomorfizması $U_i$ üzerinde, sıfırı olmayan bir $h_i$ regüler fonksiyonuyla $\Phi_i' \circ \theta \circ \Phi_i^{-1}(p, v) = (p, h_i(p)v)$ ile verilir. $\Phi_i' \circ \Phi_j'^{-1} = (\Phi_i' \theta \Phi_i^{-1})(\Phi_i \Phi_j^{-1})(\Phi_j' \theta \Phi_j^{-1})^{-1}$ eşitliğinden formülü okuruz. Tersine, bu formülü sağlayan $h_i$ fonksiyonları sayfalar üzerinde, ortak kısımlarda çakışan dönüşümler tanımlar.
:::

$X$ üzerindeki herhangi iki doğru demetinin ortak bir örtüsü vardır: iki örtünün kümelerini kesiştirin. Ortak bir örtü üzerinde $g_{ij}g_{ij}'$ çarpımları yine @eq:vspc-cocycle koşulunu sağlar ve $\mathcal{L} \otimes \mathcal{L}'$ *tensör çarpımını* tanımlar. 2. madde gereğince sınıfı seçimlere bağlı değildir. Sınıflar bir grup oluşturur: aşikâr demet birim elemandır ve $g_{ij}^{-1}$ tersi verir. Bu, bir $X$ varyetesi için **varyetenin Picard grubu**dur (Picard group of a variety) ve $\operatorname{Pic}(X)$ ile yazılır.

## Projektif uzay üzerindeki demetler

::: definition def:vspc-twist ($\mathcal{O}(d)$ demeti)
$n \ge 1$ ve $d \in \mathbb{Z}$ olsun. $\mathbb{P}^n$ üzerindeki $\mathcal{O}(d)$ doğru demetinin örtüsü $U_i = \{ x_i \ne 0 \}$ kümelerinden oluşur ve geçiş fonksiyonları $g_{ij} = (x_j/x_i)^d$'dir.
:::

::: lean def:vspc-twist
:::

$t = x_1/x_0$ ve $s = 1/t$ ile $\mathbb{P}^1$ üzerinde gereksinim duyduğumuz biricik geçiş fonksiyonu $g_{01} = t^d$'dir. $\mathcal{O}(1)$'in bir kesiti, $s_0(t) = t \, s_1(1/t)$ olan bir polinom çiftidir. Demek ki $s_0(t) = a + bt$ ve $s_1(s) = as + b$'dir ve bağımsız iki kesit vardır. $(a, b) \ne (0, 0)$ ise kesitin tam olarak bir sıfırı vardır: $[b : -a]$ noktası.

::: proposition prop:vspc-sections (Kesitler formlardır) {lean="none: this library has only the gluing rule for the sections from forms, not the isomorphism"}
$n \ge 1$ ve $d \in \mathbb{Z}$ olsun. $F \in S_d$ için $s_i = F/x_i^d$ fonksiyonları $\mathbb{P}^n$ üzerinde $\mathcal{O}(d)$'nin bir kesitidir ve bu, $S_d$'den kesitlerin uzayına bir izomorfizma verir. Özel olarak $d < 0$ ise $\mathcal{O}(d)$'nin $0$ dışında kesiti yoktur.
:::

::: proof
$F/x_i^d$ fonksiyonları $U_i$ üzerinde regülerdir ve @eq:vspc-section koşulunu sağlar. Hepsi $0$ ise $F = 0$'dır. Tersine, $(s_i)$ bir kesit olsun. $k(x_0, \dots, x_n)$ cisminde $x_i^ds_i = x_i^d(x_j/x_i)^ds_j = x_j^ds_j$'dir. Demek ki $F = x_i^ds_i$, $i$'ye bağlı değildir. $U_i$ üzerindeki regüler fonksiyonlar, bir formun $x_i$'nin aynı dereceli bir kuvvetine oranlarıdır. Demek ki $F$, bir polinomun $x_0$'ın bir kuvvetine ve ayrıca bir polinomun $x_1$'in bir kuvvetine oranıdır. $x_0$ ve $x_1$, $S$ tek türlü çarpanlama bölgesinin farklı asalları olduğundan $F$ bir polinomdur. $d$ dereceli homojendir, dolayısıyla $F \in S_d$'dir ve $d < 0$ ise $F = 0$'dır.
:::

$n = 1$ için uzayın boyutu, $d \ge 0$ olmak üzere, $d + 1$'dir. $\mathcal{O}(d)$'nin $0$ olmayan bir kesitinin, katlılıklarıyla sayıldığında, $d$ sıfırı vardır (@fig:vspc-bundles).

::: figure fig:vspc-bundles {fig=g7-vspc-bundles width=0.95}
$\mathbb{P}^1$ üzerinde $\mathcal{O}(1)$ ve $\mathcal{O}(2)$'nin kesitleri, iki sayfada da, gerçek noktalarla. Yukarıda $s_0 = 1 - t$ ve $s_1 = s - 1$'in ortak sıfırı $t = s = 1$'dir. Aşağıda $s_0 = t - t^2$ ve $s_1 = s - 1$'dir.
:::

Kesitleri, önerme olmadan, ikinci bir kez sayabiliriz. $U_0$ sayfası bir $\sum p_et^e$ polinomunu ve $U_1$ sayfası bir $\sum q_es^e$ polinomunu taşısın; ikisinin de derecesi en çok $M$ olsun. $s_0(t) = t^ds_1(1/t)$ kuralı, katsayılar için bir doğrusal denklem sistemidir: $t^e$ kuvveti $p_e = q_{d - e}$ verir; burada indisi $0, \dots, M$ dışında olan bir katsayı $0$'dır.

::: algorithm alg:vspc-sections (Geçiş fonksiyonundan kesitler)
Girdi: $d$, $M \ge 0$ olan bir $M \ge d$ sınırı ve bir $p$ asalı. $t$'nin ortaya çıkan her kuvveti için $\mathbb{F}_p$ üzerinde tek bir denklem yazın. $r$, sistemin rankı olmak üzere, çözümlerin uzayının $2(M + 1) - r$ boyutunu döndürün.
:::

```go file=examples/G7/gluing/gluing.go region=sections
var rows [][]int
for e := min(0, d-M); e <= max(M, d); e++ { // the power t^e
    row := make([]int, 2*(M+1))
    if 0 <= e && e <= M {
        row[e] = 1 // the coefficient p_e
    }
    if i := d - e; 0 <= i && i <= M {
        row[M+1+i] = p - 1 // minus the coefficient q_i
    }
    rows = append(rows, row)
}
return 2*(M+1) - rank(rows, p)
```

$M = 10$ ve $p = 7$ ile program, $0 \le d \le 6$ için $d + 1 = \dim S_d$ ve $-6 \le d < 0$ için $0$ döndürür.

## Bir eğri üzerinde doğru demetleri

$C$ pürüzsüz bir projektif eğri ve $D$, $C$ üzerinde bir bölen olsun. $u$, $p \in C$'de bir yerel üreteç olsun. O zaman $D$, $p$'nin yakınında $u^{n_p(D)}$'nin bölenidir; burada $n_p(D)$, $p$'nin $D$'deki katsayısıdır: $u$'nun sonlu sayıdaki öteki sıfırlarını ve kutuplarını ve $D$'nin öteki noktalarını çıkarın. Demek ki sonlu bir $U_i$ açık örtüsü ve $U_i$ üzerinde $\operatorname{div} f_i = D$ olan sıfırdan farklı $f_i \in k(C)$ vardır. $f_i$'ler $D$'nin *yerel denklemleridir*. $f_i/f_j$ fonksiyonunun $U_i \cap U_j$'nin her noktasındaki mertebesi $0$'dır, dolayısıyla orada regülerdir ve sıfırı yoktur. $\mathcal{O}(D)$ doğru demetinin geçiş fonksiyonları şunlardır:
$$ g_{ij} = \frac{f_i}{f_j} . $$ {#eq:vspc-divisor-bundle}
Kesitleri Bölüm 8'deki $L(D)$ uzayıdır. Gerçekten $s_i = g_{ij}s_j$, $f = s_i/f_i$'nin bütün $i$'ler için $k(C)$'nin aynı elemanı olduğu anlamına gelir ve $s_i = ff_i$ ancak ve ancak $U_i$ üzerinde $\operatorname{div} f + D \ge 0$ ise $U_i$ üzerinde regülerdir.

::: theorem thm:vspc-picard (Doğru demetleri bölen sınıflarıdır) {lean="none: Mathlib has no algebraic line bundles on smooth projective curves and no map from divisors to them, so this isomorphism has no statement there"}
$C$ pürüzsüz bir projektif eğri olsun. $D \mapsto \mathcal{O}(D)$ dönüşümü grupların bir $\operatorname{Cl}(C) \to \operatorname{Pic}(C)$ izomorfizmasını verir.
:::

::: proof
*İyi tanımlı ve bir homomorfizma.* $D$'nin iki yerel denklem sistemi ortak bir örtü üzerinde karşılaştırılabilir. Orada, $h_i$ regüler ve sıfırsız olmak üzere $f_i' = h_if_i$'dir, dolayısıyla $g_{ij}' = h_ig_{ij}h_j^{-1}$'dir ve demetler izomorftur. $f_i$ ve $e_i$, $D$ ve $E$'nin yerel denklemleri ise $f_ie_i$, $D + E$'nin yerel denklemleridir. Demek ki $\mathcal{O}(D + E) \cong \mathcal{O}(D) \otimes \mathcal{O}(E)$'dir.

*Çekirdek.* $D = \operatorname{div} f$ ise bütün $i$'ler için $f_i = f$ alabiliriz ve $\mathcal{O}(D)$ aşikârdır. Tersine, $\mathcal{O}(D)$ aşikâr olsun. O zaman $U_i$ üzerinde sıfırı olmayan $h_i$ regüler fonksiyonlarıyla $1 = h_i(f_i/f_j)h_j^{-1}$'dir. Demek ki $h_if_i = h_jf_j$, bütün $i$'ler için aynı $f \in k(C)$ elemanıdır ve $U_i$ üzerinde $\operatorname{div} f = \operatorname{div} f_i = D$'dir. Demek ki $D$ esastır. Bu, dönüşümün $\operatorname{Cl}(C)$ üzerinde tanımlı ve birebir olduğunu gösterir.

*Örten.* $\mathcal{L}$'nin $U_1, \dots, U_r$ örtüsü için geçiş fonksiyonları $g_{ij}$ olsun. $C$ indirgenemez olduğundan bütün kesişimler boş değildir ve $g_{ij}$'ler $k(C)$'nin sıfırdan farklı elemanlarıdır. $f_i = g_{i1}$ koyalım. @eq:vspc-cocycle gereğince boş olmayan bir açık küme üzerinde, dolayısıyla $k(C)$ içinde $g_{ij}f_j = g_{ij}g_{j1} = g_{i1} = f_i$'dir. Bu nedenle $f_i/f_j = g_{ij}$'nin $U_i \cap U_j$ üzerinde sıfırı ve kutbu yoktur ve orada $\operatorname{div} f_i = \operatorname{div} f_j$'dir. Demek ki öyle tek bir $D$ böleni vardır ki bütün $i$'ler için $U_i$ üzerinde $D = \operatorname{div} f_i$ olur. $\mathcal{O}(D)$ demetinin geçiş fonksiyonları $f_i/f_j = g_{ij}$'dir ve $\mathcal{O}(D) \cong \mathcal{L}$'dir.
:::

$\mathbb{P}^1$ üzerinde, $q = [0 : 1]$, yani $x_0 = 0$ noktası olmak üzere $D = d \, q$ olsun. Yerel denklemler $U_0$ üzerinde $f_0 = 1$ ve $U_1$ üzerinde $f_1 = (x_0/x_1)^d$'dir. Demek ki $f_0/f_1 = (x_1/x_0)^d$ ve $\mathcal{O}(D) = \mathcal{O}(d)$'dir. @prop:cdiv-line-classes gereğince $\mathbb{P}^1$ üzerindeki her bölen böyle bir $D$'ye denktir. Demek ki $\mathbb{P}^1$ üzerindeki her doğru demeti tam olarak bir $\mathcal{O}(d)$'ye izomorftur ve $\operatorname{Pic}(\mathbb{P}^1) \cong \mathbb{Z}$'dir. Aynısı $n \ge 1$ olan $\mathbb{P}^n$ için de geçerlidir (@exr:vspc-picard-pn).

::: check chk:vspc-line-bundles
1. $\mathbb{P}^1$ üzerinde $\mathcal{O}(3)$'ün bir kesiti birinci sayfada $s_0 = t^2 - t$'dir. $s_1$'i bulun. Kesitin sıfırları nelerdir?
2. $\mathcal{O}(d) \otimes \mathcal{O}(e) \cong \mathcal{O}(d + e)$ olduğunu gösterin.
3. Bir doğru demetinin sıfırı olmayan bir kesiti vardır. Aşikâr olduğunu gösterin.
:::
