---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/exercises.md
source_hash: "69aba3ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cdiv-line-function {level=1}
$\mathbb{P}^1$ üzerinde $f = (t^2 - 1)/t^3$ olsun.

1. $\operatorname{char} k \ne 2$ ise ve $\operatorname{char} k = 2$ ise $\operatorname{div} f$'yi bulun.
2. Hangi $g \in k(t)$ fonksiyonlarının böleni $2\operatorname{div} f + [0] - [\infty]$'dur?
:::

::: exercise exr:cdiv-line-spaces {level=1}
$D$, $\mathbb{P}^1$ üzerinde bir bölen olsun. $L(D)$'nin bir tabanını bulun ve $l(D) = \max(0, \deg D + 1)$ olduğunu gösterin. Cins üzerine bir teorem kullanmayın.
:::

::: exercise exr:cdiv-quintic {level=1}
$C$, derecesi $5$ olan pürüzsüz bir düzlem eğrisi ve $H$ bir doğru kesiti olsun. @thm:cdiv-plane-genus gereğince cins $6$'dır ve $2H$ bir kanonik bölendir.

1. Bütün $m \in \mathbb{Z}$'ler için $l(mH)$'yi, formları sayarak ve Riemann-Roch teoremiyle bulun.
2. Her $p \in C$ için, $p$'den geçen iki doğrudan, $C$ üzerinde derecesi $4$ olan bir fonksiyon bulun.
:::

::: exercise exr:cdiv-line-differentials {level=1}
$t$, herhangi bir karakteristikte, $\mathbb{P}^1$'in koordinatı olsun.

1. $dt$'nin bölenini bulun. $\mathbb{P}^1$ üzerinde sıfırdan farklı her rasyonel diferansiyelin bir kutbu olduğunu gösterin.
2. $0$, $1$ ve $\infty$'da en çok basit kutupları olan ve başka kutbu olmayan bütün rasyonel diferansiyelleri bulun.
:::

::: exercise exr:cdiv-inequivalent {level=2}
$C$, cinsi $g \ge 1$ olan pürüzsüz bir projektif eğri olsun. @cor:cdiv-one-pole gereğince $C$'nin iki farklı noktası hiçbir zaman doğrusal denk değildir. Ama noktaların toplamları ve katları denk olabilir.

1. $p, q, r$, $C$'nin $p + q \sim 2r$ olan üç farklı noktası olsun. $k(C)$'nin, bir $k(f)$ cisminin derecesi $2$ olan bir genişlemesi olduğunu ve $r$'nin $f$'nin bir dallanma noktası olduğunu gösterin.
2. $\operatorname{char} k = 0$ olsun ve $p \ne q$, $C$'nin, bir $n \ge 1$ için $np \sim nq$ olan noktaları olsun. $\operatorname{div} f = np - nq$ olan bir $f$ seçin. $n \ge 2$ olduğunu ve $f$ morfizması için $e_s - 1$'in bütün $s \ne p, q$ noktaları üzerinden toplamının $2g$ olduğunu gösterin.
:::

::: exercise exr:cdiv-two-projections {level=2}
$C$, $\operatorname{char} k \ne 2$ ile $y^2 = x^3 - x$ projektif eğrisi olsun. $x$ fonksiyonu, @ex:cdiv-double-covering örneğindeki gibi, derecesi $2$ olan ve dört dal noktası $0, 1, -1, \infty$ olan bir $C \to \mathbb{P}^1$ morfizmasıdır.

1. $y$ fonksiyonu da bir $C \to \mathbb{P}^1$ morfizmasıdır. Derecesini, dal noktalarını ve bütün dallanma indekslerini bulun. Sonuç $\operatorname{char} k = 3$ olup olmamasına bağlıdır.
2. $y$ için @eq:cdiv-hurwitz formülünü karakteristik $0$'da kontrol edin. Formül $y$ için karakteristik $3$'te geçerli midir?
:::

::: exercise exr:cdiv-bound {level=2}
@prop:cdiv-bound önermesini ispatlayın: $\deg D \ge -1$ ise $l(D) \le \deg D + 1$'dir ve $l(D)$ her $D$ için sonludur. Sonra şunu gösterin: $\deg D \ge 1$ olan bir $D$ böleni için $l(D) = \deg D + 1$ geçerliyse $C \cong \mathbb{P}^1$'dir.
:::

::: exercise exr:cdiv-third-point {level=2}
1. $C$, $\operatorname{char} k \ne 2$ ile $y^2 = x^3 - x$ eğrisi olsun ve $q = (a, b)$, $C$'nin $a \ne 0$ olan bir noktası olsun. $p = (0, 0)$ ve $q$'dan geçen doğru üzerindeki üçüncü $r$ noktasını bulun. Hangi $q$'lar için $r = q$'dur?
2. $C$ herhangi bir pürüzsüz düzlem kübiği olsun. $p, q \in C$ olsun ve $r$, bunların doğrusu üzerindeki üçüncü nokta olsun; $p = q$ ise teğet doğru alınır. $|p + q|$'nun, $p' + q' + r$'nin bir doğru kesiti olduğu $p' + q'$ bölenlerinden oluştuğunu gösterin.
:::

::: exercise exr:cdiv-genus-two {level=2}
$C$, cinsi $2$ olan bir eğri olsun.

1. $C$'nin $\mathbb{P}^1$'e derecesi $2$ olan bir morfizması olduğunu gösterin.
2. Bunun biricik olduğunu gösterin: $f_1$ ve $f_2$, $C$ üzerinde derecesi $2$ olan fonksiyonlarsa $a, b, c, d \in k$ ile $f_2 = (a + bf_1)/(c + df_1)$'dir.
3. Karakteristik $0$'da kaç dal noktası vardır?
:::

::: exercise exr:cdiv-embedding {level=3}
@prop:cdiv-embedding önermesini ispatlayın. *İpucu:* $L(D - p)$'de olup $L(D - p - q)$'da olmayan fonksiyonları ve @lem:cdiv-closed-embedding lemmasını kullanın.
:::

::: exercise exr:cdiv-genus-one-cubic {level=3}
$C$, cinsi $1$ olan bir eğri ve $O \in C$ olsun. Yalnızca $l(nO)$ sayılarını ve Kısım 8.7'ye kadar olan sonuçları kullanın.

1. Kutupları yalnızca $O$'da olan, kutup mertebeleri $2$ ve $3$ olan ve şu denklemi sağlayan $x$ ve $y$ fonksiyonlarının bulunduğunu gösterin:
$$ y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6 , \qquad a_i \in k . $$ {#eq:cdiv-weierstrass}
2. $[1 : x : y]$'nin, $C$'den bu denklemi olan düzlem kübiğine bir izomorfizma olduğunu gösterin.
3. $\operatorname{char} k \ne 2$ olsun. $C$'nin, $h$'nin derecesi $3$ ve bütün kökleri basit olmak üzere, bir $y^2 = h(x)$ eğrisinin projektif kapanışına izomorf olduğunu gösterin.
:::

::: exercise exr:cdiv-cubic-classes {level=3}
$C$, cinsi $1$ olan bir eğri ve $O \in C$ olsun.

1. $p \mapsto [p - O]$'nun $C$'den $\operatorname{Cl}^0(C)$'ye birebir örten bir eşleme olduğunu gösterin. Demek ki $C$, sıfır elemanı $O$ olan bir değişmeli grup yapısı kazanır.
2. $C$ pürüzsüz bir düzlem kübiği ve $3O$ bir doğru kesiti olsun. Bu grupta ancak ve ancak $p + q + r$ böleni bir doğru kesiti ise $p + q + r = 0$ olduğunu gösterin.
3. $C$, $\operatorname{char} k \ne 2$ ve $O = [0 : 1 : 0]$ ile $y^2 = x^3 - x$ olsun. $p = (a, b)$ için $-p$'yi ve $p + p = 0$ olan bütün $p$'leri bulun.
:::

::: exercise exr:cdiv-lueroth {level=3}
$C$ ve $C'$, cinsleri $g$ ve $g'$ olan pürüzsüz projektif eğriler olsun.

1. $g \ge 1$ olsun. Her karakteristikte, hiçbir $C \to \mathbb{P}^1$ morfizmasının derecesinin $1$ olmadığını gösterin.
2. $\operatorname{char} k = 0$ olsun ve $C \to C'$ sabit olmayan bir morfizma olsun. $g \ge g'$ olduğunu gösterin. Demek ki $\mathbb{P}^1$'den, cinsi pozitif olan bir eğriye giden sabit olmayan hiçbir morfizma yoktur.
3. $\operatorname{char} k = 0$ olsun ve $M$, $k \subsetneq M \subseteq k(t)$ olan bir cisim olsun. Bir $s \in k(t)$ için $M = k(s)$ olduğunu gösterin.
:::

::: exercise exr:cdiv-gaps {level=3}
$C$'nin cinsi $g$ ve $p \in C$ olsun. $C$ üzerinde, $p$'de mertebesi $n$ olan bir kutbu olan ve başka kutbu olmayan hiçbir fonksiyon yoksa $n \ge 1$ sayısına $p$'de bir *boşluk* denir.

1. $p$'de tam olarak $g$ boşluk olduğunu ve bunların hepsinin en çok $2g - 1$ olduğunu gösterin.
2. $C$ pürüzsüz bir düzlem kuartiği olsun ve $p$'deki teğet doğru $C$'yi $p$'de $m \in \{ 2, 3, 4 \}$ katlılığıyla kessin. Her $m$ için $p$'deki boşlukları bulun.
:::

::: exercise exr:cdiv-clifford {level=4 source=hartshorne1977}
$K$, cinsi $g$ olan bir eğri üzerinde bir kanonik bölen olsun. $D$, $l(D) \ge 1$ ve $l(K - D) \ge 1$ olan bir bölen olsun. Clifford'un $l(D) \le \frac{1}{2}\deg D + 1$ sınırını ispatlayın.

1. $r = l(D) - 1$ ve $s = l(K - D) - 1$ olmak üzere, $([f], [f']) \mapsto [ff']$'nün $\mathbb{P}^r \times \mathbb{P}^s$'den $\mathbb{P}^{g - 1}$'e bir morfizma olduğunu gösterin. Liflerinin sonlu olduğunu gösterin.
2. $l(D) + l(K - D) \le g + 1$ sonucunu çıkarın ve sınırı ispatlayın.
3. $\operatorname{char} k \ne 2$ olsun ve $C$, $h$'nin derecesi $2m + 1 \ge 3$ ve bütün kökleri basit olmak üzere, $y^2 = h(x)$'in pürüzsüz modeli olsun. $0 \le j \le m - 1$ olan $D = 2jO$ için sınırın bir eşitlik olduğunu gösterin.
:::

::: exercise exr:cdiv-tate {level=4 source=tate1968}
Bu alıştırmada rezidü teoremini her karakteristikte ispatlıyorsunuz. $V$, $k(C)$ üzerinde bir vektör uzayı ve $A \subseteq V$, $k$ üzerinde bir alt uzay olsun. Bütün $f \in k(C)$'ler için $(fA + A)/A$'nın $k$ üzerindeki boyutu sonluysa $A$'ya *kararlı* deriz. $k$-doğrusal bir $\pi : V \to A$ izdüşümü seçin ve $a \in A$ için $T_f(a) = \pi(fa)$ koyun. Görüntüsünün boyutu sonlu olan doğrusal bir $X : A \to A$ dönüşümünün bir izi vardır: bu, $X$'in, görüntüyü içeren sonlu boyutlu herhangi bir alt uzay üzerindeki izidir.

1. $[T_f, T_g] = T_fT_g - T_gT_f$'nin görüntüsünün boyutunun sonlu olduğunu gösterin. $R_A(f, g) = \operatorname{Tr}[T_f, T_g]$ koyun ve bunun $\pi$'ye bağlı olmadığını gösterin. $\dim_k A'/A < \infty$ olan kararlı $A \subseteq A'$ için $R_A = R_{A'}$ olduğunu gösterin.
2. $A$ ve $B$ kararlı olsun. $A \cap B$ ve $A + B$'nin kararlı olduğunu ve $R_A + R_B = R_{A \cap B} + R_{A + B}$ olduğunu gösterin.
3. $V = k(C)$, $A = \mathcal{O}_{C,p}$ olsun ve $t$, $p$'de bir yerel üreteç olsun. $R_A(f, g)$'nin, $f \, dg/dt$'nin Laurent serisindeki $t^{-1}$'in katsayısı olduğunu gösterin. *İpucu:* önce $f = t^i$ ve $g = t^j$'yi ele alın.
4. @def:cdiv-residue içindeki rezidünün her karakteristikte $t$'ye bağlı olmadığı sonucunu çıkarın.
5. $V = \mathcal{R}$, $A = \mathcal{R}(0)$ ve $B = k(C)$ olsun. Her $\omega$ rasyonel diferansiyeli için $\sum_p\operatorname{Res}_p\omega = 0$ olduğunu ispatlayın.
:::

::: exercise exr:cdiv-count-points {level=2 compute=true}
$p > 3$ bir asal sayı olsun. $a, b \in \mathbb{F}_p$ için $n(a, b)$, $y^2 = x^3 + ax + b$'nin koordinatları $\mathbb{F}_p$'de olan noktalarının, $O$ noktasıyla birlikte, sayısı olsun.

1. $\mathbb{F}_{13}$ üzerinde bu biçimdeki bütün pürüzsüz kübikler için $n(a, b)$'yi bulan bir program yazın. Her sayı kaç kez ortaya çıkar? Sayılar $p + 1 = 14$'ten ne kadar uzaktır?
2. Kübiğin pürüzsüz olduğu $p^2 - p$ tane $(a, b)$ ikilisi olduğunu gösterin.
3. $c \in \mathbb{F}_p$ bir kare olmasın. $n(a, b) + n(c^2a, c^3b) = 2p + 2$ olduğunu gösterin. Bu, tablo ve ortalama değer hakkında ne söyler?
:::

::: exercise exr:cdiv-lean {level=2 lean=true}
$R$, kesirler cismi $M$ olan bir ayrık değerleme halkası ve $t$ bir yerel üreteç olsun. Sıfırdan farklı her $f \in M$'nin, $R$'nin bir tersinir elemanı ile $n \in \mathbb{Z}$ olan bir $t^n$ kuvvetinin çarpımı olduğunu ispatlayın. Sonra bunu Lean'de ispatlayın. Mathlib'de bir yerel üreteç indirgenemez bir elemandır ve `IsDiscreteValuationRing.eq_unit_mul_pow_irreducible`, `R`'nin elemanlarını ele alır.

```lean
import Mathlib.RingTheory.DiscreteValuationRing.Basic

example {R M : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    [Field M] [Algebra R M] [IsFractionRing R M] {t : R} (ht : Irreducible t)
    {f : M} (hf : f ≠ 0) :
    ∃ (n : ℤ) (u : Rˣ), f = algebraMap R M u * algebraMap R M t ^ n := by
  sorry
```
:::

## Konuşalım

- Bir arkadaşınıza, doğru üzerindeki bir fonksiyonun tek bir basit kutbu olup başka kutbu olmayabildiği hâlde, $y^2 = x^3 - x$ üzerindeki bir fonksiyon için bunun neden olamayacağını açıklayın.
- Grubunuzla tartışın: cins burada bir eksiklik olarak, esas kısımlar üzerindeki koşulların bir sayımı olarak ve bir diferansiyeller uzayının boyutu olarak tanımlandı. Verilen bir eğrinin cinsini hesaplamak için üçünden hangisini alırdınız?
- Ana fikri kendi sözlerinizle anlatın: $L(D)$'nin boyutu için bir formülde neden ikinci bir fonksiyon uzayı, $L(K - D)$, ortaya çıkar?
- Proje: bazı küçük asallar için $\mathbb{F}_p$ üzerinde $y^2 = x^5 + ax + b$ eğrilerini alın ve noktalarını @exr:cdiv-count-points alıştırmasındaki gibi, $O$ noktasıyla birlikte, sayın. $p + 1$'e uzaklık kübiklerle karşılaştırıldığında nasıldır?
