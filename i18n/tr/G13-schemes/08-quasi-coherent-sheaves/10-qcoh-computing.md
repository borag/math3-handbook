---
title: "Programla ranklar"
source: content/G13-schemes/08-quasi-coherent-sheaves/10-qcoh-computing.md
source_hash: "5d723f2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir matristen rank

$A$ bir halka ve $M$, $n$ satırlı ve $m$ sütunlu bir $\Phi$ matrisinin koçekirdeği olan, sonlu sunumlu bir $A$-modülü olsun. Demek ki $A^m \to A^n \to M \to 0$ tamdır. $\kappa(x)$ ile tensör çarpımı sağdan tamdır. $\Phi(x)$, elemanların $x$'teki değerlerinin matrisi olsun. O zaman
$$ \operatorname{rk}_x \widetilde{M} = n - \operatorname{rank}\Phi(x) . $$ {#eq:qcoh-rank-matrix}
Bir cisim üzerindeki bir matrisin rankı, ancak ve ancak $s$ boyutlu bütün minörleri $0$ ise $s$'den küçüktür. Demek ki $\operatorname{rk}_x\widetilde{M} \ge r$ olan küme, $\Phi$'nin $n - r + 1$ boyutlu bütün minörlerinin sıfır olduğu kapalı kümedir. Bu, şimdi denklemlerle, yine @thm:qcoh-semicontinuous teoremidir. Bu minörlerin ideali A7'nin Fitting idealidir (@prop:lclz-fitting-generators) ve matrise bağlı değildir. *Katmanlar*, yani $\operatorname{rk}_x\widetilde{M} = r$ olan kümeler, yerel kapalıdır.

::: algorithm alg:qcoh-rank (Rasyonel noktalardaki ranklar)
*Girdi:* bir $p$ asalı ve $\mathbb{F}_p[x, y]$ üzerinde $n$ satırlı bir $\Phi$ matrisi. *Çıktı:* her $r$ için, $\mathbb{F}_p^2$'nin, $\Phi$'nin koçekirdeğinin rankının $r$ olduğu noktaları.

1. $p^2$ tane $v$ noktasının her biri için $\mathbb{F}_p$ üzerindeki $\Phi(v)$ matrisini hesaplayın.
2. Rankını satır indirgemesiyle bulun ve $v$'yi, numarası $n - \operatorname{rank}\Phi(v)$ olan listeye koyun.
:::

*Neden doğrudur.* Bu @eq:qcoh-rank-matrix denklemidir, çünkü bir rasyonel noktanın kalan sınıfı cismi $\mathbb{F}_p$'dir.

```go file=examples/G13/modules/modules.go region=rank
// Strata returns for each r the points (x, y) of the plane over F_p where the cokernel of phi has the rank r.
func Strata(phi [][]Poly, p int) [][][2]int {
    n := len(phi)
    out := make([][][2]int, n+1)
    for x := range p {
        for y := range p {
            var a [][]int
            for _, row := range phi {
                var v []int
                for _, f := range row {
                    v = append(v, f.value([3]int{x, y}, p))
                }
                a = append(a, v)
            }
            r := n - Rank(a, p)
            out[r] = append(out[r], [2]int{x, y})
        }
    }
    return out
}
```

@eq:qcoh-opening-presentation içindeki matris için program tek bir noktada $2$ rankını, öteki $p^2 - 1$ noktada ise $1$ rankını bulur.

::: example ex:qcoh-strata (Bir dolaşımlı matris)
$M$, şunun koçekirdeği olsun:
$$ \Phi = \begin{pmatrix} x & y & 1 \\ y & 1 & x \\ 1 & x & y \end{pmatrix}, \qquad \det\Phi = -(x + y + 1)(x^2 + y^2 + 1 - xy - x - y) . $$
$M$'nin desteği $\det\Phi = 0$ eğrisidir. $2$ boyutlu minörler rankın nerede en az $2$ olduğunu gösterir: aralarında, işaret farkıyla, $x - y^2$ ve $y - x^2$ vardır. Demek ki böyle bir nokta için $x = y^2$ ve $y = x^2$'dir ve $xy - 1$ de bir minördür. Bu, $x^3 = 1$ ve $y = x^2$ verir. Tersine, böyle bir noktada üç satır $(1, x, x^2)$'nin katlarıdır, dolayısıyla $M$'nin oradaki rankı $2$'dir.

$\mathbb{F}_5$ üzerinde $x^3 = 1$'in biricik çözümü $1$'dir. @fig:qcoh-strata programın sonucunu gösterir: rank $19$ noktada $0$, $5$ noktada $1$ ve $(1, 1)$'de $2$'dir. $\mathbb{F}_7$ üzerinde çözümler $1$, $2$ ve $4$'tür ve rankı $2$ olan üç nokta vardır.
:::

::: figure fig:qcoh-strata {fig=g13-qcoh-strata width=0.8}
@ex:qcoh-strata örneğinin $\Phi$ matrisinin koçekirdeğinin, $\mathbb{F}_5$ üzerindeki düzlemin $25$ noktasındaki rankı. Rankı $1$ olan beş nokta $x + y + 1 = 0$ doğrusunun üzerindedir. $(1, 1)$ noktasının rankı $2$'dir.
:::

Resim desteğin bir parçasını gizler. $\det\Phi$'nin ikinci çarpanı, $\omega^2 + \omega + 1 = 0$'ın $\omega \in \mathbb{F}_{25}$ kökleri için iki $x + \omega y + \omega^2 = 0$ doğrusunun çarpımıdır. Bunlar $(1, 1)$'de kesişir ve bu, onların $\mathbb{F}_5$ üzerindeki biricik noktasıdır. Demek ki $(1, 1)$ noktası destekte yalıtılmış değildir.

## Bir dereceli modülün boyutları

$S = k[x_0, \dots, x_n]$ üzerinde sonlu üreteçli bir dereceli modül için her $M_d$ parçası sonlu boyutlu bir vektör uzayıdır. $M$, @cor:qcoh-graded-presentation içindeki gibi, $\Phi : \bigoplus_j S(-b_j) \to \bigoplus_i S(-a_i)$'nin koçekirdeği olsun.

::: algorithm alg:qcoh-degree (Tek bir derecedeki boyut)
*Girdi:* bir $k$ cismi, $a_i$ ve $b_j$ dereceleri, elemanları $\Phi_{ij} \in S_{b_j - a_i}$ olan $\Phi$ matrisi ve $d \in \mathbb{Z}$. *Çıktı:* $\dim_k M_d$.

1. Bir $i$ sayısı ile $d - a_i$ dereceli bir $e$ tek terimlisinin $(i, e)$ ikililerini listeleyin. Bunlar $\bigoplus_i S(-a_i)_d$'nin bir tabanıdır.
2. Her $j$ ve $d - b_j$ dereceli her $e$ tek terimlisi için $(e\,\Phi_{ij})_i$ vektörünü bu tabanda yazın.
3. 1\. adımdaki ikililerin sayısından 2. adımdaki vektörlerin rankını çıkarıp sonucu verin.
:::

*Neden doğrudur.* Dereceli modüllerin bir tam dizisinin $d$ dereceli parçası tamdır. Demek ki $M_d$, $\Phi_d$ doğrusal dönüşümünün koçekirdeğidir ve 2. adımın vektörleri bir tabanın görüntüleridir. `examples/G13/modules/` içindeki `Dim` fonksiyonu, $n \le 2$ için $\mathbb{F}_p$ üzerinde bu algoritmadır.

Düzlemde bir noktanın $I = (x_1, x_2)$ ideali için, $S/I = k[x_0]$ olduğundan, $d \ge 1$ için $\dim I_d = \binom{d + 2}{2} - 1$'dir. @eq:qcoh-koszul içindeki gibi $S(-2) \to S(-1)^2 \to I \to 0$ sunumunda birinci dönüşüm birebirdir, çünkü $S$ bir tamlık bölgesidir. Demek ki $2\binom{d + 1}{2} - \binom{d}{2}$'yi, aynı sayıyı elde ederiz. Program $d = 0, \dots, 6$ için $0, 2, 5, 9, 14, 20, 27$ bulur.

::: check chk:qcoh-computing
1. $k[x, y]$ üzerinde $\begin{pmatrix} x & 0 \\ 0 & y \end{pmatrix}$ matrisinin koçekirdeğinin katmanlarını ve bunların $\mathbb{F}_p$ üzerindeki noktalarının sayısını bulun.
2. $\Phi$'nin $n$ satırı ve $m < n$ sütunu olsun. Koçekirdeğin bir noktada mümkün olan en küçük rankı nedir?
3. $\mathbb{P}^1$ üzerinde $M = S/(x_0^2, x_1)$ olsun. Bütün $d$'ler için $\dim M_d$'yi @alg:qcoh-degree ile ya da elle bulun. $\widetilde{M}$ hangi demettir?
4. $\Phi$'nin koçekirdeğinin rankı $\mathbb{F}_p^2$'nin bütün noktalarında $1$'dir. Bundan demetinin düzlem üzerinde yerel serbest olduğu çıkar mı?
:::
