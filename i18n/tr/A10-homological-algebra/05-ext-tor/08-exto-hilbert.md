---
title: "Hilbert syzygy teoremi"
source: content/A10-homological-algebra/05-ext-tor/08-exto-hilbert.md
source_hash: "94f8e3c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Minimal dereceli çözülümler

$k$ bir cisim ve $S = k[x_1, \dots, x_n]$ olsun; her değişkenin derecesi $1$ olsun. Bir *dereceli* $S$-modülü, $x_iM_j \subseteq M_{j+1}$ olan bir $M = \bigoplus_{j \in \mathbb{Z}} M_j$ modülüdür. Dereceli modüllerin homomorfizmaları dereceyi korur. $S(-a)$ modülü, üreteci $a$ derecesinde olan $S$'dir, yani $S(-a)_j = S_{j-a}$'dır. $\mathfrak{m} = (x_1, \dots, x_n)$ koyun, dolayısıyla $k = S/\mathfrak{m}$'dir.

::: definition def:exto-graded-resolution (Dereceli serbest çözülüm) {lean="none: Mathlib has no graded free resolutions"}
Bir $M$ dereceli modülünün bir **dereceli serbest çözülüm**ü (graded free resolution), her $F_i$'nin $S(-a)$ modüllerinin bir direkt toplamı olduğu, dereceli modüllerin homomorfizmalarıyla bir $F \to M$ çözülümüdür. Bütün $i \geq 1$ için $d(F_i) \subseteq \mathfrak{m}F_{i-1}$ olduğunda *minimaldir*.
:::

$M$ sonlu üreteçli bir dereceli modül olsun. $M = \mathfrak{m}M$ ise $M = 0$'dır: $M$'deki en küçük dereceli bir eleman $\mathfrak{m}M$'de olamaz. Bu, Nakayama lemmasının dereceli biçimidir. Onu $M/M'$'ye uygulayın; burada $M'$'yi, sınıfları $M/\mathfrak{m}M$'nin bir tabanını oluşturan homojen elemanlar üretir. Bundan, bu elemanların $M$'yi ürettiği çıkar.

::: proposition prop:exto-minimal-graded (Minimal dereceli çözülümler ve Tor) {lean="none: the statement uses graded free resolutions, which Mathlib does not have"}
$M$ sonlu üreteçli bir dereceli $S$-modülü olsun.

1. $M$'nin, $F_i$'leri sonlu üreteçli olan bir $F$ minimal dereceli serbest çözülümü vardır.
2. Böyle her $F$ için, $F_i$'nin $S(-j)$ toplam terimlerinin $\beta_{ij}$ sayısı şudur:
$$ \beta_{ij} = \dim_k \operatorname{Tor}_i^S(k, M)_j = \dim_k H_i(x_1, \dots, x_n; M)_j . $$ {#eq:exto-betti}
:::

::: proof
$M$'de, sınıfları $M/\mathfrak{m}M$'nin bir tabanını oluşturan homojen $m_1, \dots, m_r$ seçin. Bunlar örten bir $F_0 = \bigoplus_l S(-\deg m_l) \to M$ dönüşümü verir ve bu, $\mathfrak{m}$ modülünde bir izomorfizmadır. Demek ki çekirdeği $\mathfrak{m}F_0$'ın içindedir. Çekirdek derecelidir ve $S$ Noether olduğundan sonlu üreteçlidir (@cor:noeth-polynomials). Bunu çekirdekle yineleyin.

$k \otimes_S F$'nin diferansiyelleri $0$'dır, dolayısıyla $\operatorname{Tor}_i^S(k, M) = k \otimes_S F_i$'dir. Bunun $j$ derecesinde $\beta_{ij}$ taban elemanı vardır. İkinci eşitlik @cor:exto-koszul-tor sonucudur; orada bütün izomorfizmalar dereceyi korusun diye $e_i$ elemanlarının derecesi $1$'dir.
:::

$\beta_{ij}$ sayıları $M$'nin *dereceli Betti sayılarıdır*. @eq:exto-betti eşitliğinin sağ tarafı, her derecede, çözülümsüz lineer cebirdir.

::: algorithm alg:exto-betti (Koszul homolojisinden dereceli Betti sayıları)
Girdi: bir $p$ asalı, $S = \mathbb{F}_p[x_1, \dots, x_n]$'nin bir $I$ idealinin homojen üreteçleri ve bir $D$ sınırı. Çıktı: $j \leq D$ için $S/I$'nın $\beta_{ij}$'leri.

1. Her $d \leq D$ için, tek terimlilerle üreteçlerin $d$ dereceli çarpımlarını Gauss yok etmesiyle indirgeyin. Pivot olmayan tek terimliler $(S/I)_d$'nin bir $B_d$ tabanıdır.
2. $1 \leq i \leq j$ için, $\Lambda^i(\mathbb{F}_p^n) \otimes (S/I)_{j-i}$'den $\Lambda^{i-1}(\mathbb{F}_p^n) \otimes (S/I)_{j-i+1}$'e giden @eq:exto-koszul-d dönüşümünü $e_S \otimes b$ tabanlarında yazın ve $r_{ij}$ onun rankı olsun.
3. $r_{0j} = 0$ ile $\beta_{ij} = \binom{n}{i}\,|B_{j-i}| - r_{ij} - r_{i+1,j}$ döndürün.
:::

```go file=examples/A10/exto/betti.go region=betti
// Betti returns the numbers beta(i, j) of the summands S(-j) in the terms
// i = 0, ..., n of the minimal graded resolution of S/I.
func (q Quotient) Betti(j int) []int {
    beta := make([]int, q.n+1)
    r := 0 // the rank of the map that starts at i
    for i := 0; i <= min(q.n, j); i++ {
        next := q.rank(i+1, j)
        beta[i] = binomial(q.n, i)*len(q.basis[j-i]) - r - next
        r = next
    }
    return beta
}
```

## Teorem

::: theorem thm:exto-hilbert-graded (Dereceli syzygy teoremi) {lean="none: the statement uses graded free resolutions, which Mathlib does not have"}
$M$, $S = k[x_1, \dots, x_n]$ üzerinde sonlu üreteçli bir dereceli modül olsun. $M$'nin her $F$ minimal dereceli serbest çözülümünde $i > n$ için $F_i = 0$'dır.
:::

::: proof
Koszul kompleksinin $i > n$ için $-i$ derecesinde terimi yoktur. Demek ki @eq:exto-betti bütün $j$ için $\beta_{ij} = 0$ verir.
:::

Derecelendirmesi olmayan bir modül için @thm:exto-polynomial-ring, uzunluğu en çok $n$ olan projektif çözülümler verir. Sonlu ranklı serbest modüller elde etmek için, modülü bir değişken daha ekleyerek dereceli yaparız.

::: theorem thm:exto-hilbert (Hilbert syzygy teoremi) {lean="none: the proof needs Hilbert's syzygy theorem, which Mathlib does not have"}
$N$, $S = k[x_1, \dots, x_n]$ üzerinde sonlu üreteçli bir modül olsun. O zaman, $F_i$'ler sonlu üreteçli serbest $S$-modülleri olmak üzere, şu tam dizi vardır:
$$ 0 \to F_n \to \cdots \to F_1 \to F_0 \to N \to 0 $$
Bu, **Hilbert syzygy teoremi**dir (Hilbert's syzygy theorem).
:::

::: proof
*$T = S[t]$ üzerinde bir dereceli modül.* $N = S^r/U$ yazın. $S^r$'de $v \neq 0$ için $\deg v$, elemanlarının derecelerinin en büyüğü olsun ve $v^h = t^{\deg v}v(x_1/t, \dots, x_n/t) \in T^r$ olsun. $v^h$'nin elemanları $\deg v$ dereceli homojendir ve $t = 1$, $v$'yi geri verir. $0^h = 0$ koyun. $U^h \subseteq T^r$'yi, $v \in U$ olan bütün $v^h$'ler üretsin ve $M = T^r/U^h$ koyun. Bu, sonlu üreteçli bir dereceli $T$-modülüdür. $t = 1$ yerine koyması $T^r$'yi $S^r$'nin üzerine ve $U^h$'yi $U$'nun içine gönderir.

*$t$ ile çarpma $M$ üzerinde birebirdir.* $tw \in U^h$ olsun. $w \neq 0$'ın, $e$ dereceli homojen olduğunu kabul edebiliriz. $tw$'de $t = 1$ koyun. Bundan $v = w(x_1, \dots, x_n, 1)$'in $U$'da olduğu çıkar. Burada $v \neq 0$ ve $\deg v \leq e$'dir ve $w = t^{e - \deg v}v^h$'dir. Demek ki $w \in U^h$'dir.

*$M/(t - 1)M \cong N$.* $w \in T^r$, $v \in U$'ya gitsin. $(t - 1)T^r$ modülünde $w \equiv v \equiv v^h$'dir, dolayısıyla $w \in U^h + (t - 1)T^r$'dir.

*$t - 1$ ile çarpma her dereceli $T$-modülü üzerinde birebirdir.* $m \neq 0$'ın en küçük dereceli bileşeni $m_j \neq 0$ ise $(t - 1)m$'nin $j$ dereceli bileşeni $-m_j$'dir.

*Çözülüm.* $F \to M$, $T$ üzerinde bir minimal dereceli serbest çözülüm olsun ve $s$, $t$ ya da $t - 1$ olsun. $s$ ile çarpma $F$ üzerinde ve $M$ üzerinde birebirdir. $0 \to F \xrightarrow{s} F \to F/sF \to 0$ dizisinin uzun tam dizisi, $i > 0$ için $H_i(F/sF) = 0$ ve $H_0(F/sF) = M/sM$ olduğunu gösterir. Demek ki $F/sF$, $M/sM$'nin $T/(s) \cong S$ üzerinde bir serbest çözülümüdür.

$s = t$ için bu çözülüm derecelidir ve minimaldir, çünkü $d$'nin matrislerinin elemanları $(x_1, \dots, x_n, t)$'dedir. @thm:exto-hilbert-graded gereğince $i > n$ için $F_i/tF_i = 0$'dır, dolayısıyla $F_i = 0$'dır. $s = t - 1$ için $N$'nin, uzunluğu en çok $n$ olan bir serbest çözülümünü elde ederiz.
:::

@fig:exto-homogenize içindeki resimde çözülüm, matrisi $(x - t)(x - 2t)$ olan $T(-2) \to T$'dir.

::: figure fig:exto-homogenize {fig=a10-exto-homogenize width=0.95}
$n = 1$ ve $N = k[x]/((x - 1)(x - 2))$ için ispat. İki noktanın üzerindeki koni, $k[x, t]/((x - t)(x - 2t))$ dereceli modülüdür. $t = 1$ doğrusu $N$'yi, $t = 0$ doğrusu $k[x]/(x^2)$'yi verir. Aynı çözülüm üçünün de işini görür.
:::

Quillen ve Suslin'in bir teoremi gereğince $S$ üzerindeki her sonlu üreteçli projektif modül serbesttir. Buna ihtiyacımız olmadı.

## Bir çözülümle saymak

$M$ sonlu üreteçli bir dereceli modül olsun. $M$'nin *Hilbert serisi* $\sum_j \dim_k(M_j)\,u^j$'dir. $S(-a)$ için bu, $u^a/(1 - u)^n$'dir. Tam diziler alterne toplamlar verir (her derecede @prop:chcx-euler), dolayısıyla
$$ \sum_j \dim_k(M_j)\,u^j = \frac{\sum_{i,j} (-1)^i\beta_{ij}u^j}{(1 - u)^n} . $$ {#eq:exto-hilbert-series}

::: example ex:exto-cubic (Burulmuş kübik)
$S = k[x, y, z, w]$ olsun ve $I$'yı şunlar üretsin:
$$ q_1 = xz - y^2, \qquad q_2 = xw - yz, \qquad q_3 = yw - z^2 . $$
İddiamız, $S/I$'nın minimal dereceli serbest çözülümünün şu olduğudur:
$$ 0 \to S(-3)^2 \xrightarrow{\begin{pmatrix} z & w \\ -y & -z \\ x & y \end{pmatrix}} S(-2)^3 \xrightarrow{(q_1\ q_2\ q_3)} S . $$ {#eq:exto-cubic}

*Bu bir komplekstir.* $zq_1 - yq_2 + xq_3 = 0$ ve $wq_1 - zq_2 + yq_3 = 0$ olduğunu hesaplarız. Birinci matrisin $2 \times 2$ minörleri $\pm q_1, \pm q_2, \pm q_3$'tür. Bunlar $0$ değildir, dolayısıyla bu dönüşüm birebirdir.

*$S/I$'nın büyüklüğü.* $I$ modülünde $y^2$ yerine $xz$, $yz$ yerine $xw$ ve $z^2$ yerine $yw$ koyabiliriz. Her adım $y$ ve $z$'ye göre dereceyi düşürür. Demek ki $x^aw^b$, $x^ayw^b$ ve $x^azw^b$ tek terimlileri $S/I$'yı gerer ve $j$ dereceli olanlar $(j + 1) + j + j = 3j + 1$ tanedir. $x, y, z, w \mapsto s^3, s^2t, st^2, t^3$ olan $S \to k[s, t]$ homomorfizması $I$ üzerinde $0$'dır. $j$ derecesinde görüntüsünün tabanı, $3j$ dereceli $3j + 1$ tek terimlinin hepsidir. Demek ki $\dim (S/I)_j = 3j + 1$'dir.

*Ortada tamlık.* $S/I$'nın Hilbert serisi $\sum_j (3j + 1)u^j = (1 + 2u)/(1 - u)^2$'dir. Üç serbest modülün alterne toplamı $(1 - 3u^2 + 2u^3)/(1 - u)^4$'tür ve bu aynıdır, çünkü $1 - 3u^2 + 2u^3 = (1 - u)^2(1 + 2u)$'dur. Demek ki ortadaki homolojinin boyutu her derecede $0$'dır. Matrislerin bütün elemanları $\mathfrak{m}$'dedir, dolayısıyla çözülüm minimaldir.
:::

Ranklar, @fig:exto-cubic içindeki resimdeki gibi, $1, 3, 2$'dir.

::: figure fig:exto-cubic {fig=a10-exto-cubic width=0.95}
Burulmuş kübiğin çözülümündeki dereceler. Solda: $S$, $S(-2)^3$ ve $S(-3)^2$'nin üreteçleri, kendi derecelerinde. Sağda: serbest modüllerin boyutlarının alterne toplamları olarak $S/I$'nın $3j + 1$ boyutları.
:::

::: check chk:exto-hilbert
1. $f \in S$, $a > 0$ dereceli homojen olsun. $S/(f)$'nin minimal dereceli serbest çözülümünü ve Hilbert serisini bulun.
2. $k$'nin $k[x, y, z]$ üzerindeki dereceli Betti sayılarını bulun.
3. @ex:exto-cubic örneğindeki $S/I$'nın hangi $\beta_{ij}$'leri $0$ değildir?
:::
