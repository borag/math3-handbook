---
title: "Bileşkeler"
source: content/A10-homological-algebra/13-total-derived-functors/03-tdrf-composites.md
source_hash: "43755ca8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir izomorfizma

$F\colon \mathcal{A} \to \mathcal{B}$ ve $G\colon \mathcal{B} \to \mathcal{C}$ toplamsal funktörler olsun. $R^iG(R^jF(A))$ grupları $R^n(GF)(A)$'yı belirlemez ve Bölüm 10'da bir spektral dizi gerekmişti. Türetilmiş kategoriler üzerindeki funktörler için bir izomorfizma vardır. Onu $\mathsf{K}^+$ için ifade ediyoruz. Aynı ispat $\mathsf{K}(R)$ için ve soldan da işler.

::: theorem thm:tdrf-composite (Bir bileşkenin türetilmiş funktörü) {lean="none: Mathlib has the comparison morphism for a composite of derived functors, but not the condition on adapted classes that makes it an isomorphism"}
$\mathcal{L}$, $\mathsf{K}^+(\mathcal{A})$ üzerinde $F$'ye uyarlanmış bir sınıf, $\mathcal{M}$ de $\mathsf{K}^+(\mathcal{B})$ üzerinde $G$'ye uyarlanmış bir sınıf olsun ve bütün $L \in \mathcal{L}$ için $F(L) \in \mathcal{M}$ olduğunu varsayalım. O zaman $\mathcal{L}$, $GF$'ye uyarlanmıştır ve şu kanonik izomorfizma vardır:
$$ \zeta\colon \mathbf{R}(GF) \to \mathbf{R}G \circ \mathbf{R}F . $$ {#eq:tdrf-composite}
:::

::: proof
$L \in \mathcal{L}$ asiklik olsun. O zaman $F(L)$, $\mathsf{D}(\mathcal{B})$'de $0$'dır, dolayısıyla asikliktir. $\mathcal{M}$'dedir, dolayısıyla $\mathsf{D}(\mathcal{C})$'de $G(F(L)) = 0$'dır. Bu, $GF$ için 2. koşuldur; 1. koşul ise funktöre bağlı değildir. Dolayısıyla $\mathbf{R}(GF)$ vardır.

İki $\eta$ dönüşümü doğal bir $GF(A) \to \mathbf{R}G(F(A)) \to \mathbf{R}G(\mathbf{R}F(A))$ bileşkesi verir. Evrensel özellik gereğince bu, yalnız bir $\zeta$ için $\zeta_A\eta_A$'dır. $L \in \mathcal{L}$ için birinci dönüşüm $F(L) \in \mathcal{M}$ olduğundan, ikincisi $L \in \mathcal{L}$ olduğundan bir izomorfizmadır. $\eta_L$, $GF$ için de bir izomorfizmadır. Dolayısıyla $\zeta_L$ bir izomorfizmadır ve $\mathsf{D}^+(\mathcal{A})$'nın her nesnesi böyle bir $L$'ye izomorftur.
:::

$F$ ve $G$ soldan tam olsun, $\mathcal{A}$ ve $\mathcal{B}$'nin de yeterince injektif nesnesi olsun. @prop:tdrf-classes gereğince, $F$ injektif nesneleri $G$-asiklik nesnelere gönderiyorsa varsayım sağlanır. Bu, @thm:grss-grothendieck teoreminin koşuludur. Bu koşul atılamaz (@fig:tdrf-composite).

::: example ex:tdrf-no-composite (Başarısız olan bir bileşke)
Değişmeli gruplar üzerinde $F = G = \operatorname{Hom}(\mathbb{Z}/2, -)$ olsun. $2V = 0$ olan bir $V$ grubu için $F(V) = V$'dir, dolayısıyla $GF = F$ ve $\mathbf{R}(GF) = \mathbf{R}F$'dir. $\mathbb{Q}/\mathbb{Z}$ grubu injektiftir, dolayısıyla $\mathbf{R}(GF)(\mathbb{Q}/\mathbb{Z}) = \mathbf{R}F(\mathbb{Q}/\mathbb{Z}) = \mathbb{Z}/2$'dir. Ama $\mathbf{R}G(\mathbb{Z}/2)$'nin kohomolojisi $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$ ve $\operatorname{Ext}^1(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$'dir. İnjektif $\mathbb{Q}/\mathbb{Z}$ grubu, $G$-asiklik olmayan $\mathbb{Z}/2$'ye gider.
:::

::: figure fig:tdrf-composite {fig=a10-tdrf-composite width=0.95}
Bir bileşke için varsayım. $\mathcal{L}$ sınıfı $\mathcal{M}$'nin içine düşmelidir; o zaman $A$'nın tek bir çözülümü iki funktöre de yeter. Aşağıda: $\mathbb{Q}/\mathbb{Z}$ dışarıya, $\mathbb{Z}/2$'ye düşer ve ikinci bir çözülüm gerekir.
:::

## Arkasındaki spektral dizi

$B = \mathbf{R}F(A)$'nın kesmeleri, $2$. sayfası ve limiti Grothendieck'inkiyle aynı olan bir spektral dizi verir (@fig:tdrf-truncation).

::: theorem thm:tdrf-spectral (Kesmelerin spektral dizisi) {lean="none: the statement uses the spectral sequence of the truncations of a complex, which Mathlib does not have"}
$G\colon \mathcal{B} \to \mathcal{C}$ soldan tam olsun, $\mathcal{B}$'nin yeterince injektif nesnesi olsun ve $B$, $\mathcal{B}$'de $i < 0$ için $H^i(B) = 0$ olan bir kompleks olsun. Şu doğal ve yakınsak birinci bölge spektral dizisi vardır:
$$ E_2^{a,b} = R^aG(H^b(B)) \Rightarrow H^{a+b}(\mathbf{R}G(B)) . $$ {#eq:tdrf-spectral}
$A$, $\mathcal{A}$'da olmak üzere $B = \mathbf{R}F(A)$ için, @thm:grss-grothendieck teoreminin varsayımı altında, bu dizi $R^aG(R^bF(A)) \Rightarrow R^{a+b}(GF)(A)$'dır.
:::

::: proof
$B \to \tau^{\geq 0}B$ dönüşümü bir kuazi izomorfizmadır. Dolayısıyla $B$ yerine, alttan sınırlı olan $\tau^{\geq 0}B$'yi koyabiliriz ve $\mathbf{R}G(B)$ tanımlıdır. $p \in \mathbb{Z}$ için $T = \mathbf{R}G$ ve $B_p = \tau^{\leq -p}B$ yazın. @prop:chcx-truncation gereğince $B_p/B_{p+1}$ bölüm kompleksi $H^{-p}(B)[p]$'ye kuazi izomorftur. Dolayısıyla
$$ B_{p+1} \to B_p \to H^{-p}(B)[p] \to B_{p+1}[1] , $$ {#eq:tdrf-truncation-triangle}
üçgeni vardır ve bu üçgen $B$'de doğaldır. Şunları koyun:
$$ D^{p,q} = H^{p+q}(T(B_p)), \qquad E^{p,q} = H^{p+q}\bigl(T(H^{-p}(B)[p])\bigr) = R^{2p+q}G(H^{-p}(B)) . $$
*Çift.* $T$'nin @eq:tdrf-truncation-triangle üçgenine uygulanmasının uzun tam kohomoloji dizileri, $i$'nin çift derecesi $(-1, 1)$, $j$'nin çift derecesi $(0, 0)$ ve $k$'nin çift derecesi $(1, 0)$ olmak üzere, bir tam çift oluşturur. @thm:spsq-derived-couple teoreminin ispatı, elemanların yerine Bölüm 1'in örtüleriyle, $\mathcal{C}$ Abel kategorisinde işler. Dolayısıyla çift, $r \geq 1$ için, $d_r$'nin çift derecesi $(r, 1-r)$ olan $E_r$ sayfalarını verir.

*İndisler.* $p = -b$ ve $q = a + 2b$ için $E_{r+1}^{a,b} = E_r^{p,q}$ koyun. O zaman $a = 2p + q$ ve $a + b = p + q$'dur, dolayısıyla çiftin $1$. sayfası $2$. sayfada $R^aG(H^b(B))$ olur. $d_r$ diferansiyeli $b = -p$'yi $-r$ kadar, $a = 2p + q$'yu $r + 1$ kadar değiştirir. Bu, $r + 1$. sayfa için @eq:spsq-bidegree kuralıdır.

*Yakınsama.* $n = p + q$ olsun. $p > 0$ için $\mathsf{D}(\mathcal{B})$'de $B_p = 0$'dır. $B_p \to B$'nin üçüncü nesnesi $\tau^{\geq 1-p}B$'dir ve bunun, $\geq 1 - p$ derecelerindeki injektif nesnelerle bir çözülümü vardır. Dolayısıyla $p \leq -n$ için $D^{p,n-p} \to H^n(T(B))$ bir izomorfizmadır. $\Phi^p$, $D^{p,n-p}$'nin $H^n(T(B))$'deki görüntüsü olsun. Bu, $\Phi^{-n} = H^n(T(B))$ ve $\Phi^1 = 0$ olan sonlu bir filtrasyondur. Büyük $r$ için @eq:spsq-explicit içindeki pay $\ker k = \operatorname{im} j$, payda ise $j(\ker(D^{p,q} \to H^n(T(B))))$'dir. $\ker j = iD^{p+1,q-1}$ olduğundan bölüm nesnesi $\Phi^p/\Phi^{p+1}$'dir.

$B = \mathbf{R}F(A)$ için limit, @thm:tdrf-composite gereğince $H^n(\mathbf{R}G(\mathbf{R}F(A))) \cong R^n(GF)(A)$'dır.
:::

::: figure fig:tdrf-truncation {fig=a10-tdrf-truncation width=0.9}
$B$ kompleksi, kohomoloji nesnelerinden $B_p$ kesmeleriyle kurulur. $\mathbf{R}G$ funktörü her $H^b(B)[-b]$ bloğunu $2$. sayfanın $b$ satırına çevirir ve bloklar arasındaki üçgenler diferansiyelleri verir.
:::

Spektral dizi blokları ve aralarındaki üçgenleri her seferinde yalnız bir sayfa görür. $\mathbf{R}G(B)$ kompleksinde bunun hepsi vardır.

::: check chk:tdrf-composites
1. $G$ iki yandan tam olsun. @thm:tdrf-composite ne söyler?
2. $b \neq 0, 1$ için $H^b(B) = 0$ olduğunu varsayın. @eq:tdrf-spectral dizisinin hangi diferansiyelleri $0$'dan farklı olabilir ve ortaya çıkan uzun tam dizi nedir?
3. $G = \operatorname{Hom}(\mathbb{Z}/2, -)$ ve $B = \mathbf{R}G(\mathbb{Q}/\mathbb{Z})$ için @eq:tdrf-spectral dizisinin iki tarafını yazın.
:::
