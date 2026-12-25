---
title: "Alıştırmalar"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/exercises.md
source_hash: "1f702bd7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:grss-four {level=1}
$N = Q = C_2$ ile $G = N \times Q$ ve $A = \mathbb{Z}$ olsun.

1. $p + q \leq 4$ için @eq:grss-lhs içindeki $E_2^{p,q}$ gruplarını yazın.
2. Bütün diferansiyeller $0$ ise $1 \leq n \leq 4$ için bunların mertebelerinin $p + q = n$ üzerinden çarpımı $\lvert H^n(G, \mathbb{Z}) \rvert$'dir. $n = 2$ ve $n = 3$ için bunun böyle olduğunu Künneth teoremiyle kontrol edin.
:::

::: exercise exr:grss-inflation {level=1}
$\operatorname{inf}\colon H^1(Q, A^N) \to H^1(G, A)$'nın birebir olduğunu ve görüntüsünün $H^1(N, A)$'ya kısıtlamanın çekirdeği olduğunu, spektral dizi olmadan, çaprazlanmış homomorfizmalarla ispatlayın.
:::

::: exercise exr:grss-hopf-cyclic {level=1}
$H_2(C_n, \mathbb{Z})$'yi, rankı $1$ olan bir serbest grupla @thm:grss-hopf teoreminden hesaplayın. Sonra bunu $\mathbb{Z}$ için, $x$ ve $y$ üzerinde serbest bir $F$ grubuyla ve $y$'nin normal alt grup olarak ürettiği $R$ ile yapın.
:::

::: exercise exr:grss-two-sets {level=1}
$\mathcal{U}$, $U$ ve $V$ açık kümelerinden oluşsun ve $\mathcal{F}$, $X = U \cup V$ üzerinde bir demet olsun. Čech kompleksini, @eq:grss-cech-spectral dizisinin ikinci sayfasını ve ondan çıkan kısa tam dizileri yazın. @eq:drvf-mayer-vietoris ile karşılaştırın.
:::

::: exercise exr:grss-twenty {level=2}
$G$, $a \in \mathbb{F}_5^\times$ ve $b \in \mathbb{F}_5$ olmak üzere $\mathbb{F}_5$'in $x \mapsto ax + b$ dönüşümlerinin grubu olsun. $1 \leq n \leq 8$ için $H^n(G, \mathbb{Z})$'yi bulun. Periyot nedir?
:::

::: exercise exr:grss-coprime {level=2}
@prop:grss-coprime önermesini ispatlayın.
:::

::: exercise exr:grss-free-factor {level=2}
$G = H \times \mathbb{Z}$ olsun ve $A$, $\mathbb{Z}$ çarpanının üzerinde birim dönüşüm olarak etki ettiği bir $G$-modülü olsun.

1. $0 \to H^n(H, A) \to H^n(G, A) \to H^{n-1}(H, A) \to 0$'ın parçalanan bir tam dizi olduğunu gösterin.
2. Her $n$ ve $r$ için $H^n(\mathbb{Z}^r, \mathbb{Z})$'yi bulun.
:::

::: exercise exr:grss-leray-cover {level=2}
1. @cor:grss-leray-cover sonucunu ispatlayın.
2. Yalnızca $0 < q < m$ için $H^q(U_{i_0 \dots i_p}, \mathcal{F}) = 0$ olduğunu varsayın. Čech kohomolojisi ile demet kohomolojisi hangi derecelerde hâlâ uyuşur?
:::

::: exercise exr:grss-rank-three {level=2}
@thm:grss-hopf ile $H_2(\mathbb{Z}^3, \mathbb{Z}) \cong \mathbb{Z}^3$ olduğunu gösterin. İspat neden $H_2(\mathbb{Z}^r, \mathbb{Z}) \cong \mathbb{Z}^{r(r-1)/2}$ verir?
:::

::: exercise exr:grss-finite-fibers {level=2}
$X$ bir Hausdorff uzayı olsun ve $f\colon X \to Y$, kapalı kümeleri kapalı kümelere gönderen, lifleri sonlu olan sürekli bir dönüşüm olsun. $q > 0$ ve her $\mathcal{F}$ değişmeli grup demeti için $R^qf_\ast\mathcal{F} = 0$ olduğunu, dolayısıyla $H^n(Y, f_\ast\mathcal{F}) \cong H^n(X, \mathcal{F})$ olduğunu gösterin. @prop:drvf-locally-zero kullanın.
:::

::: exercise exr:grss-transgression {level=3}
@prop:grss-transgression önermesini şu adımlarla ispatlayın. $A \to I$, injektif bir $G$-modülüne bir mono olsun. $u(1) = 1$ olan bir $u\colon Q \to G$ kesiti seçin ve $f(x, y) = u(x)u(y)u(xy)^{-1} \in N$ olsun. $\varphi \in \operatorname{Hom}_Q(N, A)$ olsun.

1. $ni - i = \varphi(n)$ eşitliğini her $n \in N$ için sağlayan bir $i \in I$ bulunduğunu ve her $x \in Q$ için $u(x)i - i \in I^N$ olduğunu gösterin.
2. @prop:grss-edges içindeki birinci bağlantı morfizmasının $\varphi$'yi, $H^1(Q, I^N/A)$'da, değerleri $A$'ya göre alınan $x \mapsto u(x)i - i$'nin sınıfının eksi işaretlisine gönderdiğini gösterin. İşaret, $H^1(N, A)$'nın $(I/A)^N$'nin bir bölüm grubuyla özdeşleştirilmesinden gelir.
3. İkincisini hesaplayın ve $-\varphi(f(x, y))$'yi bulun.
:::

::: exercise exr:grss-dihedral-eight {level=3}
$r$'nin mertebesi $4$ ve $s$ bir yansıma olmak üzere $G = D_4$ ve $N = \{1, r^2, s, sr^2\}$ olsun. $\mathbb{F}_2$'deki katsayıları ve spektral dizinin çarpımlarını kullanın. $a$ ve $b$'nin derecesi $1$ olmak üzere $H^\ast(N, \mathbb{F}_2) = \mathbb{F}_2[a, b]$ olduğunu anımsayın. Bunları $a(s) = b(sr^2) = 1$ ve $a(sr^2) = b(s) = 0$ olacak biçimde seçin.

1. $Q = C_2$'nin $a$ ile $b$'nin yerini değiştirdiğini gösterin. Bütün $E_2^{p,q}$'ların boyutlarını bulun ve $p + q = n$ üzerinden toplamlarının $n + 1$ olduğunu gösterin.
2. $D_8$, mertebesi $16$ olan dihedral grup olsun. O zaman $D_8$'in merkezine göre bölüm grubu $D_4$'tür. Bu genişlemenin $e \in H^2(D_4, \mathbb{F}_2)$ sınıfının $N$'ye kısıtlamasının $ab$ olduğunu gösterin.
3. $a^ib^j + a^jb^i$'nin $H^\ast(D_4, \mathbb{F}_2)$'den bir kısıtlama olduğunu gösterin. Bütün diferansiyellerin $0$ olduğu ve $\dim H^n(D_4, \mathbb{F}_2) = n + 1$ olduğu sonucuna varın.
:::

::: exercise exr:grss-brauer-maps {level=3}
$k \subseteq L \subseteq M$, $G$, $N$ ve $Q$, @prop:grss-brauer içindeki gibi olsun. $f$, $G$'nin $M^\times$'de değerli normalleştirilmiş bir koçevrimi olsun ve $A_f = \bigoplus_{\sigma \in G} Mu_\sigma$ onun çaprazlanmış çarpımı olsun.

1. $L$'nin $A_f$'deki $C$ merkezleyeninin $\bigoplus_{\sigma \in N} Mu_\sigma$ olduğunu gösterin. Bu, $f$'nin $N$'ye kısıtlamasının çaprazlanmış çarpımıdır.
2. $L$ alt cebiri için @thm:csa-double-centralizer teoreminin ispatına bakın ve $m = [L : k]$ ile, $L$ üzerindeki cebirler olarak $A_f \otimes_k L \cong M_m(C)$ olduğu sonucuna varın. Bu, $H^2(G, M^\times) \to H^2(N, M^\times)$ kısıtlaması hakkında ne söyler?
3. $H^3(G, M^\times) = 0$ olsun. $H^3(Q, L^\times)$'i Brauer gruplarıyla betimleyin.
:::

::: exercise exr:grss-cech-h1 {level=3}
@prop:grss-cech-h1 önermesini ispatlayın. Önce $\mathcal{U}$'nun bir $\mathcal{V}$ inceltmesi için bir $\check{H}^1(\mathcal{U}, \mathcal{F}) \to \check{H}^1(\mathcal{V}, \mathcal{F})$ dönüşümü tanımlayın ve bunun birebir olduğunu ve seçimlere bağlı olmadığını gösterin.
:::

::: exercise exr:grss-evens {level=4 source=evens1961}
Evens, her sonlu $G$ grubu ve her $\ell$ asal sayısı için $H^\ast(G, \mathbb{F}_\ell)$'nin sonlu üretilmiş bir halka olduğunu ispatladı.

1. $P$, $G$'nin $\ell$ için bir Sylow alt grubu olsun. $H^\ast(P, \mathbb{F}_\ell)$'nin, derecesi çift sayı olan elemanlardan oluşan, sonlu üretilmiş dereceli bir $R \subseteq H^\ast(G, \mathbb{F}_\ell)$ halkası üzerinde sonlu üretilmiş bir modül olduğunu varsayın. @thm:grco-cor-res ile $H^\ast(G, \mathbb{F}_\ell)$'nin sonlu üretilmiş olduğunu gösterin.
2. $P$'nin merkezî bir $N = C_\ell$ alt grubu olsun ve $H^\ast(P/N, \mathbb{F}_\ell)$ sonlu üretilmiş olsun. $t$, $H^2(N, \mathbb{F}_\ell)$'yi üretmek üzere, $m > 0$ olan bir $\zeta \in H^{2m}(P, \mathbb{F}_\ell)$ sınıfının $N$'ye kısıtlamasının $t^m$ olduğunu varsayın. Her $E_r$ sayfasının $H^\ast(P/N, \mathbb{F}_\ell)[\zeta]$ üzerinde sonlu üretilmiş bir modül olduğunu, bir $r$ için $E_r = E_\infty$ olduğunu ve $H^\ast(P, \mathbb{F}_\ell)$'nin sonlu üretilmiş olduğunu gösterin.
3. Proje. Evens'in makalesinde $\zeta$ sınıfının nasıl bulunduğunu ve 1\. maddenin nasıl uygulandığını okuyun.
:::

::: exercise exr:grss-totaro {level=4 source=totaro1996}
$G$, değişmeli bir $N$ normal alt grubu ile bir $Q$ grubunun yarı direkt çarpımı olsun ve $A$ bir $Q$-modülü olsun.

1. @eq:grss-lhs dizisinin sıfırdan farklı hiçbir diferansiyelinin $q = 0$ satırına varmadığını gösterin.
2. $q \geq 3$ için $H^q(N, A) = 0$ olsun. Hangi diferansiyeller sıfırdan farklı olabilir?
3. Proje. Totaro, $N$ değişmeli iken parçalanan genişlemelerin diferansiyellerinin $\mathbb{F}_\ell$'deki katsayılar için sıfırdan farklı olabildiğini gösterir. Makalesini okuyun. Bir çelenk çarpımın kohomolojisinin neden diferansiyeli olmadığını ve Steenrod işlemlerinin öteki durumlarda neden bir engel olduğunu açıklayın.
:::

::: exercise exr:grss-compute-six {level=2 compute=true}
$n \leq 3$ için $H^n(S_3, \mathbb{Z})$'yi ve $n \leq 4$ ve $\ell = 2, 3$ için $\dim H^n(S_3, \mathbb{F}_\ell)$'yi bar kompleksiyle, örneğin `examples/A10/grco` ile hesaplayın. Son diferansiyelin matrisi ne kadar büyüktür? @ex:grss-opening ile karşılaştırın ve $H^4(S_3, \mathbb{Z})$'yi boyutlardan bulun.
:::

::: exercise exr:grss-lean-restriction {level=2 lean=true}
Mathlib'de şişirme-kısıtlama dizisinin ilk üç terimi `H1InfRes` kısa kompleksi olarak vardır. Birinci grup $0$ ise bir normal alt gruba kısıtlamanın $H^1$ üzerinde birebir olduğunu ispatlayın.

```lean
import Mathlib

open CategoryTheory Limits groupCohomology

universe u

example {k G : Type u} [CommRing k] [Group G] (A : Rep k G)
    (S : Subgroup G) [S.Normal]
    (h : IsZero (H1InfRes A S).X₁) : Mono (H1InfRes A S).g := by
  sorry
```
:::

::: lean exr:grss-lean-restriction
:::
