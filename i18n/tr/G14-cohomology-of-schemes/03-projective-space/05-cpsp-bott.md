---
title: "Bott formülü"
source: content/G14-cohomology-of-schemes/03-projective-space/05-cpsp-bott.md
source_hash: "aa8408f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Katsayılı formlar

$\mathbb{P}^2$ üzerinde şu üç ifadeye bakın:
$$ x_0\,dx_1 - x_1\,dx_0 , \qquad x_0\,dx_2 - x_2\,dx_0 , \qquad x_1\,dx_2 - x_2\,dx_1 . $$ {#eq:cpsp-three-forms}
Bunların her biri $\delta(dx_j) = x_j$ altında $0$'a gider. Demek ki @eq:cpsp-euler-sequence Euler dizisi gereğince $\Omega^1(2)$'nin global kesitleridir: $dx_j$'lerin katsayıları $\mathcal{O}(1) = \mathcal{O}(-1) \otimes \mathcal{O}(2)$'nin kesitleridir. Başkaları var mıdır? Peki $\Omega^p(m)$'nin yüksek grupları nedir? Cevap, üç durumlu bir tablodur.

$A$ bir halka, $n \geq 1$ ve $V = S_1$, Kısım 3.3'teki gibi, tabanı $dx_0, \dots, dx_n$ olan modül olsun. $\mathcal{K}_p = \Lambda^pV \otimes_A \mathcal{O}(-p)$ koyun. @eq:cpsp-contraction daralması $\delta : \mathcal{K}_p \to \mathcal{K}_{p-1}$ dönüşümlerini verir. Dereceli parçalar üzerinde bu, A10'daki, $x_0, \dots, x_n$'nin [[koszul-complex|Koszul kompleksidir]] (@eq:exto-koszul-d). $\Omega^0 = \mathcal{O}$, $\Omega^{n+1} = 0$ ve $\Omega^p \subseteq \mathcal{K}_p$'dir.

::: lemma lem:cpsp-koszul (Koszul kompleksindeki diferansiyel formlar) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
$A$ bir halka ve $n \geq 1$ olsun. $1 \leq p \leq n + 1$ için şu dizi
$$ 0 \to \Omega^p \to \Lambda^pV \otimes_A \mathcal{O}(-p) \xrightarrow{\ \delta\ } \Omega^{p-1} \to 0 $$ {#eq:cpsp-koszul}
$\mathbb{P}^n_A$ üzerinde tamdır. Demek ki $0 \to \mathcal{K}_{n+1} \to \dots \to \mathcal{K}_1 \to \mathcal{K}_0 \to 0$ kompleksi tamdır ve $\Omega^p$, $\mathcal{K}_p \to \mathcal{K}_{p-1}$'in çekirdeğidir.
:::

::: proof
$U_i$ üzerinde çalışırız. $\mathcal{K}_1$'in $\varepsilon = x_i^{-1}dx_i$ kesiti için $\delta(\varepsilon) = 1$'dir. Demek ki $\mathcal{K}_1 = \Omega^1 \oplus \mathcal{O}\varepsilon$'dur ve üç demet de serbesttir (@thm:smo-euler). $\Omega^1$'in bir tabanını alın ve ona $\varepsilon$'u ekleyin. @thm:talg-exterior-basis gereğince $p$ taban elemanının çarpımları $\mathcal{K}_p$'nin bir tabanıdır. $\varepsilon$ içermeyenler $\Omega^p$'yi gerer. Demek ki
$$ \mathcal{K}_p = \Omega^p \oplus (\varepsilon \wedge \Omega^{p-1}) . $$
@eq:cpsp-contraction eşitliğinden, $\Omega^1$ üzerinde $\delta = 0$ olduğundan, $u \in \Omega^p$ için $\delta(u) = 0$ ve $u \in \Omega^{p-1}$ için $\delta(\varepsilon \wedge u) = u$ elde ederiz. Bu yüzden $\delta$'nın çekirdeği $\Omega^p$, görüntüsü $\Omega^{p-1}$'dir.
:::

$p = 1$ için bu, Euler dizisidir. $p = n + 1$ için $\delta : \Lambda^{n+1}V \otimes \mathcal{O}(-n-1) \to \Omega^n$'nin bir izomorfizma olduğunu söyler ve bu, yine @lem:cpsp-sigma lemmasıdır. $m$. burgudan sonra ortadaki terimler $\mathcal{O}(m - p)$'nin kopyalarının toplamlarıdır ve bunların kohomolojisini biliyoruz.

## Üç durum

::: theorem thm:cpsp-bott (Bott formülü) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
$k$ bir cisim, $n \geq 1$, $0 \leq p \leq n$ ve $m \in \mathbb{Z}$ olsun. $h^q(\mathbb{P}^n_k, \Omega^p(m))$ boyutu şudur:

1. $q = 0$ ve $m > p$ ise $\displaystyle\binom{m + n - p}{m}\binom{m - 1}{p}$;
2. $q = p$ ve $m = 0$ ise $1$;
3. $q = n$ ve $m < p - n$ ise $\displaystyle\binom{p - m}{-m}\binom{-m - 1}{n - p}$;

öteki bütün durumlarda ise $0$'dır.
:::

Buna **Bott formülü** (Bott's formula) denir. $m$ birinci durumda pozitif, ikincide $0$ ve üçüncüde negatif olduğundan durumlar çakışmaz. $p = 0$ için ve $\Omega^n \cong \mathcal{O}(-n-1)$ olan $p = n$ için @cor:cpsp-numbers sonucunun sayılarını verir. @fig:cpsp-bott, $n = 3$ için üç durumu da gösterir.

::: figure fig:cpsp-bott {fig=g14-cpsp-bott width=0.95}
$-6 \leq m \leq 6$ için $h^q(\mathbb{P}^3, \Omega^p(m)) \neq 0$ olan yerler, her $p$ için bir panel. Her panelde $q = 0$ satırı $m > p$ için, $q = 3$ satırı $m < p - 3$ için sıfırdan farklıdır. Üçüncü renkteki yer $q = p$, $m = 0$'dır. $p$ için $q = 0$ satırındaki sayılar, $3 - p$ için $q = 3$ satırındaki sayıların öteki yandan okunmuş hâlidir.
:::

::: proof
Şu burgulanmış @eq:cpsp-koszul dizisini kullanırız:
$$ 0 \to \Omega^p(m) \to \Lambda^pV \otimes \mathcal{O}(m - p) \to \Omega^{p-1}(m) \to 0 \qquad (1 \leq p \leq n) . $$ {#eq:cpsp-koszul-twist}
Ortadaki terimin $H^i$ grupları $i \neq 0, n$ için $0$'dır.

*Bir özdeşlik.* $m \geq 1$ ve $1 \leq p \leq n$ tam sayıları için, ayrıca $p = 0$ için, $b_p(m) = \binom{m+n-p}{m}\binom{m-1}{p}$ koyun. O zaman şu geçerlidir:
$$ b_p(m) + b_{p-1}(m) = \binom{n+1}{p}\binom{m - p + n}{n} . $$ {#eq:cpsp-identity}
$m < p$ ise üç terim de $0$'dır. $m \geq p$ için $c = \frac{(m+n-p)!\,(m-1)!}{m!\,(n-p+1)!\,p!\,(m-p)!}$ olsun. Soldaki terimler $c\,(n-p+1)(m-p)$ ve $c\,(m+n-p+1)\,p$'dir. Toplamları $c\,m\,(n+1)$'dir ve bu, sağ taraftır.

*$q = 0$ durumu.* @eq:cpsp-koszul-twist gereğince $H^0(\Omega^p(m))$, $\delta : \Lambda^pV \otimes S_{m-p} \to \Lambda^{p-1}V \otimes S_{m-p+1}$'in çekirdeğidir; bu, $x_0, \dots, x_n$'nin $S$ üzerindeki Koszul kompleksinin $p$ derecesindeki, toplam derecesi $m$ olan çevrimlerinin grubudur. $m \leq 0$ için bu grup, $p \geq 1$ ise $0$, $p = 0$ ise $S_m$'dir. Bu, iddiayla uyuşur. $m \geq 1$ olsun. Değişkenler bir düzenli dizidir. Demek ki @thm:exto-koszul-regular gereğince kompleks $m$ toplam derecesinde tamdır, çünkü tek homolojisi, $0$ toplam derecesindeki $S/(x_0, \dots, x_n) = k$'dir. Çevrimlerin boyutu $z_p$ ise $p \geq 1$ için $z_p + z_{p-1} = \binom{n+1}{p}\dim S_{m-p}$ ve $z_0 = \binom{m+n}{n} = b_0(m)$'dir. @eq:cpsp-identity ve $p$ üzerinden tümevarımla $z_p = b_p(m)$ elde ederiz. Bu, $p \geq 1$ iken $m \leq p$ için $0$'dır.

*$0 < q < n$ durumu.* $p = 0$ için grup $0$'dır. $p \geq 1$ olsun. $q \geq 2$ ise @eq:cpsp-koszul-twist dizisinin ortadaki teriminin $H^{q-1}$ ve $H^q$ grupları $0$'dır. Demek ki
$$ H^q(\Omega^p(m)) \cong H^{q-1}(\Omega^{p-1}(m)) . $$
$q = 1$ ise $H^1(\Omega^p(m))$, $\Lambda^pV \otimes S_{m-p} \to H^0(\Omega^{p-1}(m))$'nin koçekirdeğidir. Bu, $p - 1$ derecesinde ve $m$ toplam derecesinde Koszul homolojisidir. $p = 1$, $m = 0$ için $k$, öteki durumlarda $0$'dır. Şimdi hem $p$ hem $q$ ile aşağı inin. $p < q$ için, $0 < q - p < n$ olan bir $H^{q-p}(\mathcal{O}(m))$ grubuna varırız ve bu $0$'dır. $p \geq q$ için $H^1(\Omega^{p-q+1}(m))$'ye varırız; bu, $p = q$, $m = 0$ için $k$, öteki durumlarda $0$'dır.

*$q = n$ durumu.* $n = 1$ için demetler $\mathcal{O}(m)$ ve $\mathcal{O}(m - 2)$'dir ve iddia @cor:cpsp-numbers sonucudur. $n \geq 2$ ve $y_p = h^n(\Omega^p(m))$ olsun. Ortadaki terimin $H^{n-1}$ grubu $0$'dır. Demek ki @eq:cpsp-koszul-twist, $1 \leq p \leq n$ için şu tam diziyi verir:
$$ 0 \to H^{n-1}(\Omega^{p-1}(m)) \to H^n(\Omega^p(m)) \to \Lambda^pV \otimes H^n(\mathcal{O}(m - p)) \to H^n(\Omega^{p-1}(m)) \to 0 . $$
Önceki durum gereğince birinci grup $p = n$, $m = 0$ için $k$, öteki durumlarda $0$'dır. $m \geq 0$ için, $m - p \geq -n$ olduğundan, üçüncü grup $0$'dır ve $y_0 = 0$'dır. Demek ki $m = 0$ için $y_n = 1$ dışında bütün $y_p$'ler $0$'dır. $m = -M < 0$ için $y_p + y_{p-1} = \binom{n+1}{p}\binom{M + p - 1}{n}$ ve $y_0 = \binom{M-1}{n} = b_n(M)$ elde ederiz. $M$ ve $n - p + 1$ için @eq:cpsp-identity özdeşliği, $b_{n-p}(M) + b_{n-p+1}(M)$'nin aynı sayı olduğunu söyler. Demek ki $p$ üzerinden tümevarımla $y_p = b_{n-p}(M)$'dir. Bu, üçüncü durumdur ve $p < n$ ise $M \leq n - p$ için $0$'dır. $p = n$ için bütün $M \geq 1$'ler $m < p - n$'yi sağlar.
:::

İspat, $k$ cisminde hiçbir tam sayıya bölme yapmaz. Demek ki sayılar her karakteristikte aynıdır. Program bu formülü içerir ve testleri onu $\mathbb{F}_2$, $\mathbb{F}_3$ ve $\mathbb{F}_5$ üzerindeki Koszul dönüşümlerinin ranklarıyla karşılaştırır:

```go file=examples/G14/projective/projective.go region=bott
// Bott returns the dimension of H^q(P^n, Omega^p(m)) by Bott's formula, for n at least 1 and p, q from 0 to n.
func Bott(n, p, q, m int) int {
    switch {
    case q == 0 && m > p:
        return Binomial(m+n-p, m) * Binomial(m-1, p)
    case q == p && m == 0:
        return 1
    case q == n && m < p-n:
        return Binomial(p-m, -m) * Binomial(-m-1, n-p)
    }
    return 0
}
```

::: example ex:cpsp-bott (Bazı değerler)

1. $h^0(\mathbb{P}^2, \Omega^1(2)) = \binom{3}{2}\binom{1}{1} = 3$'tür. Demek ki @eq:cpsp-three-forms formları bir tabandır. Bunlar $\delta(dx_i \wedge dx_j)$'lerdir.
2. Aynı yolla $h^0(\mathbb{P}^3, \Omega^1(2)) = \binom{4}{2} = 6$'dır ve $h^0(\mathbb{P}^3, \Omega^2(3)) = \binom{4}{3}\binom{2}{2} = 4$'tür; ikincisinin tabanı $\delta(dx_i \wedge dx_j \wedge dx_l)$'lerdir.
3. $h^2(\mathbb{P}^2, \Omega^1(-2)) = \binom{3}{2}\binom{1}{1} = 3$'tür. $\mathbb{P}^2$ üzerinde $\Omega^1(m)$'nin tablosu $m = 0$'a göre simetriktir:

| $m$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $h^0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $3$ | $8$ |
| $h^1$ | $0$ | $0$ | $0$ | $1$ | $0$ | $0$ | $0$ |
| $h^2$ | $8$ | $3$ | $0$ | $0$ | $0$ | $0$ | $0$ |
:::

$m = 0$ için teorem, $q = p$ için $h^q(\Omega^p) = 1$, $q \neq p$ için $0$ verir. Bunlar $\mathbb{P}^n$'nin $h^{p,q}$ *Hodge sayılarıdır*. Bölüm 10'da onun de Rham kohomolojisini verirler.

::: corollary cor:cpsp-tangent (Teğet vektör demeti parçalanmaz) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
$n \geq 2$ olsun. $\mathbb{P}^n_k$ üzerindeki $\Omega^1$ demeti, $\mathcal{O}(a_i)$ demetlerinin hiçbir direkt toplamına izomorf değildir. $\mathbb{P}^n_k$'nin $\mathcal{T} = (\Omega^1)^\vee$ teğet demeti de böyle bir toplam değildir. $n = 2$ için $\mathcal{T} \cong \Omega^1(3)$'tür.
:::

::: proof
$\mathcal{O}(a_i)$ demetlerinin bir toplamı için, $n \geq 2$ olduğundan, $H^1$ grubu $0$'dır. Ama $h^1(\Omega^1) = 1$'dir. $\mathcal{T}$, $\mathcal{O}(a_i)$ demetlerinin bir toplamı ise $\Omega^1$, $\mathcal{O}(-a_i)$'lerin toplamıdır. $n = 2$ için $\Omega^1 \times \Omega^1 \to \Omega^2$, $(u, v) \mapsto u \wedge v$ çarpımı, $\Omega^1$'in serbest olduğu her küme üzerinde mükemmeldir. Demek ki $(\Omega^1)^\vee \cong \Omega^1 \otimes (\Omega^2)^\vee \cong \Omega^1(3)$'tür.
:::

::: check chk:cpsp-bott

1. $-3 \leq m \leq 4$ için $h^q(\mathbb{P}^3, \Omega^2(m)) \neq 0$ olan bütün $(q, m)$'leri sayılarıyla birlikte sıralayın.
2. $\mathbb{P}^3$ üzerinde $\Omega^2(3)$'ün hangi kesiti $\delta(dx_0 \wedge dx_1 \wedge dx_2)$'dir? $\delta$ altındaki görüntüsünün $0$ olduğunu kontrol edin.
3. Bütün $i$'ler için $h^i(\mathbb{P}^2, \mathcal{T})$'yi hesaplayın.
4. $x_0, \dots, x_n$'nin $S$ üzerindeki Koszul kompleksi tam olmadığı hâlde, @eq:cpsp-koszul dizisi $\mathbb{P}^n_A$ üzerinde neden tamdır?
:::
