---
title: Afin dönüşümler
source: content/G2-classical-geometry/05-affine-geometry/03-afg-maps.md
source_hash: "c32be2f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir [[linear-map]] vektörlerin toplamlarını korur, bir afin dönüşüm ise noktaların afin bileşimlerini korur. Bu kısımda $\mathcal{A}$ ve $\mathcal{B}$, aynı $F$ cismi üzerindeki $V$ ve $V'$ vektör uzayları üzerinde birer afin uzaydır.

::: definition def:afg-affine-map (Afin dönüşüm)
Bir $f \colon \mathcal{A} \to \mathcal{B}$ dönüşümü için, her $P$ noktası ve her $v \in V$ için
$$ f(P + v) = f(P) + L(v) $$
olacak biçimde bir $L \colon V \to V'$ doğrusal dönüşümü varsa $f$'ye **afin dönüşüm** (affine map) denir. $L$ dönüşümüne $f$'nin [doğrusal kısım]{.idx} dönüşümü denir.
:::

::: lean def:afg-affine-map
:::

Koşul, $f(Q) - f(P) = L(Q - P)$ demektir. $F^n \to F^m$ afin dönüşümleri, $m \times n$ türünde bir $M$ matrisi ve $t = f(0)$ ile $x \mapsto Mx + t$ biçimindeki dönüşümlerdir. Bunlar, homojen koordinatlarda @prop:affine-matrix ile verilen matrislerdir. $\tau_v(P) = P + v$ ötelemesi, doğrusal kısmı $I$ olan bir afin dönüşümdür.

::: proposition prop:afg-map-combinations (Afin dönüşümler afin bileşimleri korur)
Bir $f \colon \mathcal{A} \to \mathcal{B}$ dönüşümü ancak ve ancak bütün $P_i$ noktaları ve $\lambda_1 + \dots + \lambda_k = 1$ olan bütün ağırlıklar için
$$ f(\lambda_1 P_1 + \dots + \lambda_k P_k) = \lambda_1 f(P_1) + \dots + \lambda_k f(P_k) $$
eşitliği sağlanıyorsa afindir.
:::

::: proof
$f$ afin olsun. Orijin olarak $P_1$ alınırsa $\sum_i \lambda_i P_i$ noktası $P_1 + \sum_i \lambda_i (P_i - P_1)$ olur ve $f$ onu $f(P_1) + \sum_i \lambda_i L(P_i - P_1) = f(P_1) + \sum_i \lambda_i \bigl(f(P_i) - f(P_1)\bigr)$ noktasına gönderir. Bu nokta $\sum_i \lambda_i f(P_i)$'dir.

Tersine, $f$ afin bileşimleri korusun. Bir $O$ noktası seçin ve $L(v) = f(O + v) - f(O)$ olsun. $O + tv$ noktası $(1 - t) O + t (O + v)$ olduğundan $f(O + tv) = (1 - t) f(O) + t f(O + v)$ ve $L(tv) = t L(v)$ bulunur. $O + u + v$ noktası, $1$, $1$, $-1$ ağırlıklarıyla $(O + u) + (O + v) - O$ olduğundan $L(u + v) = L(u) + L(v)$ olur. Demek ki $L$ doğrusaldır. Son olarak $f(P + v) = f(O + (P - O) + v) = f(O) + L(P - O) + L(v) = f(P) + L(v)$.
:::

::: lean prop:afg-map-combinations
:::

Demek ki bir afin dönüşüm bir doğruyu bir doğruya ya da bir noktaya gönderir, orta noktaları ve barisentrik koordinatları korur, $P + W$ kümesini $f(P) + L(W)$ kümesine gönderir. Bu da paralel alt uzayları paralel tutar.

::: theorem thm:afg-maps-basis (Afin dönüşümler ve tabanlar) {lean="none: this library has not stated it yet"}
$P_0, \dots, P_n$, $\mathcal{A}$'nın bir afin tabanı olsun ve $Q_0, \dots, Q_n$, $\mathcal{B}$'nin noktaları olsun. Öyle tek bir $f$ afin dönüşümü vardır ki her $i$ için $f(P_i) = Q_i$ olur. Bu dönüşüm, barisentrik koordinatları $(\lambda_0, \dots, \lambda_n)$ olan noktayı $\lambda_0 Q_0 + \dots + \lambda_n Q_n$ noktasına gönderir. $\mathcal{B}$'nin boyutu $n$ ise $f$, ancak ve ancak $Q_0, \dots, Q_n$ listesi $\mathcal{B}$'nin bir afin tabanı ise birebir örtendir.
:::

::: proof
$i \ge 1$ için $P_i - P_0$ vektörleri $V$'nin bir tabanıdır. Bu yüzden A1 gereğince $L(P_i - P_0) = Q_i - Q_0$ olan tek bir $L$ doğrusal dönüşümü vardır. $f(P_0 + v) = Q_0 + L(v)$ dönüşümü afindir ve $P_i$'yi $Q_i$'ye gönderir. $g$ de böyle ikinci bir dönüşüm olsun. @prop:afg-map-combinations gereğince $g(\sum_i \lambda_i P_i) = \sum_i \lambda_i Q_i$ olur ve @thm:afg-barycentric-unique gereğince her nokta bu biçimdedir, dolayısıyla $g = f$. Son olarak, $f$ ancak ve ancak $L$ birebir örten ise birebir örtendir; $L$ de ancak ve ancak $Q_i - Q_0$ vektörleri bir taban oluşturuyorsa birebir örtendir.
:::

::: example ex:afg-map-triangle (Bir üçgenin bir üçgene gönderilmesi)
$P_0 = (0, 0)$, $P_1 = (1, 0)$, $P_2 = (0, 1)$ ve $Q_0 = (1, 1)$, $Q_1 = (3, 2)$, $Q_2 = (2, 4)$ olsun. Doğrusal kısmın sütunları $Q_1 - Q_0 = (2, 1)$ ve $Q_2 - Q_0 = (1, 3)$ olduğundan
$$ f(x, y) = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} + \begin{bmatrix} 1 \\ 1 \end{bmatrix} . $$
$(1, 1) = -P_0 + P_1 + P_2$ noktası $-Q_0 + Q_1 + Q_2 = (4, 5)$ noktasına gider. @fig:afg-map içindeki resim $f$'yi gösterir.
:::

::: figure fig:afg-map {fig=g2-afg-map}
@ex:afg-map-triangle örneğindeki afin dönüşüm, bir kare ızgarasını eş paralelkenarlardan oluşan bir ızgaraya gönderir. Doğrular, paraleller ve orta noktalar korunur, ama uzunluklar ve açılar korunmaz.
:::

## Afin grup

Bir afin birebir örten dönüşümün tersi afin bileşimleri korur, dolayısıyla afindir.

::: definition def:afg-affine-group (Afin grup)
$\mathcal{A} \to \mathcal{A}$ afin birebir örten dönüşümlerinin grubuna $\mathcal{A}$ için **afin grup** (affine group) denir. $\mathcal{A} = F^n$ için bu grup $\mathrm{AGL}_n(F)$'dir. Bu grubun $x \mapsto Mx + t$ elemanını, $M \in \mathrm{GL}_n(F)$ ve $t \in F^n$ olmak üzere $(M, t)$ diye yazarız.
:::

::: lean def:afg-affine-group
:::

$M(Nx + s) + t = MNx + (Ms + t)$ kuralı şu çarpımı verir:
$$ (M, t)(N, s) = (MN, \ Ms + t) . $$ {#eq:afg-agl-product}
Bu, @prop:affine-matrix içindeki blok matrislerin çarpımıdır.

::: proposition prop:afg-semidirect (Afin grup bir yarı direkt çarpımdır) {lean="none: this library has not stated it yet"}
$T = \{ (I, t) \}$ ötelemeleri, $\mathrm{AGL}_n(F)$'nin $F^n$ toplamsal grubuna izomorf bir normal alt grubunu oluşturur. $0$'ı sabit tutan $H = \{ (M, 0) \}$ dönüşümleri $\mathrm{GL}_n(F)$'ye izomorf bir alt grup oluşturur. Böylece şu izomorfizma vardır:
$$ \mathrm{AGL}_n(F) \cong F^n \rtimes \mathrm{GL}_n(F) , $$
burada $M \in \mathrm{GL}_n(F)$, $F^n$ üzerinde $t \mapsto Mt$ ile etki eder.
:::

::: proof
@eq:afg-agl-product eşitliğinden, $(M, t) \mapsto M$ dönüşümü $\mathrm{GL}_n(F)$ üzerine bir homomorfizmadır ve çekirdeği $T$'dir, dolayısıyla $T$ normaldir. $T \cap H = \{ (I, 0) \}$ ve $(M, t) = (I, t)(M, 0)$ olduğundan $H$, $T$'nin bir tümleyenidir. $(M, 0)(I, t)(M, 0)^{-1} = (I, Mt)$ eşleniği, $Mt$ kadar ötelemedir. Şimdi @thm:sdp-internal-semidirect izomorfizmayı verir.
:::

$n = 1$ ve $F = \mathbb{F}_p$ için bu, A3'ün @sec:sdp-semidirect kısmındaki $x \mapsto ax + b$ dönüşümlerinin grubudur.

## Paralel doğru parçalarının oranı

$(x, y) \mapsto (x + y, y)$ kayması uzunlukları ve dik açıları değiştirir. Değişmeden kalan, aynı yöndeki iki doğru parçasının oranıdır.

::: definition def:afg-ratio (Paralel doğru parçalarının oranı)
$A \ne B$ olsun ve $C$, $D$ noktaları bir $\lambda \in F$ için $D - C = \lambda (B - A)$ olacak biçimde seçilsin. $\lambda$ sayısı $CD$'nin $AB$'ye oranıdır; buna **paralel doğru parçalarının oranı** (ratio of parallel segments) denir ve $\lambda = \overline{CD} / \overline{AB}$ yazılır.
:::

::: lean def:afg-ratio
:::

::: proposition prop:afg-ratio-kept (Afin dönüşümler oranları korur)
$f$, $f(A) \ne f(B)$ olan bir afin dönüşüm olsun. $\overline{CD} / \overline{AB} = \lambda$ ise $\overline{f(C) f(D)} / \overline{f(A) f(B)} = \lambda$ olur.
:::

::: proof
$L$ doğrusal kısım olmak üzere $f(D) - f(C) = L(D - C) = \lambda L(B - A) = \lambda \bigl( f(B) - f(A) \bigr)$.
:::

::: lean prop:afg-ratio-kept
:::

::: check chk:afg-maps
1. $(0, 0)$ ve $(1, 0)$ noktalarını sabit tutan ve $(0, 1)$'i $(2, 1)$'e gönderen $\mathbb{R}^2$ afin dönüşümünü bulun. Bu dönüşüm birebir örten midir?
2. $M = 2I$, $t = (1, 0)$, $N = I$, $s = (0, 1)$ için $(M, t)(N, s)$ ve $(N, s)(M, t)$ çarpımlarını hesaplayın. Bu iki eleman değişmeli midir?
3. $A$, $B$, $C$ noktaları bir doğru üzerindedir ve $\overline{AC} / \overline{AB} = 3$'tür. $\overline{BC} / \overline{AB}$ kaçtır?
:::
