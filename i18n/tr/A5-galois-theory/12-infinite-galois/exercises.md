---
title: Alıştırmalar
source: content/A5-galois-theory/12-infinite-galois/exercises.md
source_hash: "48b8f065"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:igal-family-values {level=1}
@ex:igal-not-power içindeki $e$ ailesi için $e_{14}$, $e_{18}$ ve $e_{36}$ değerlerini bulun. $e_{36}$'nın 18 modülünde $e_{18}$'e, 12 modülünde $e_{12}$'ye ve 9 modülünde $e_9$'a indirgendiğini kontrol edin.
:::

::: exercise exr:igal-three-adic {level=1}
$-1$ ve $1/2$ 3-adik tam sayılarını $3, 9, 27, 81$ modülündeki kalanların dizileri olarak yazın. $\mathbb{Z}_3$ içinde 3'ün neden tersi olmadığını açıklayın.
:::

::: exercise exr:igal-fixed-fields {level=1}
$\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \cong \widehat{\mathbb{Z}}$ grubunda $\operatorname{Fr}^6$'nın sabit cismini ve $\operatorname{Fr}^4$ ile $\operatorname{Fr}^6$ tarafından üretilen alt grubun sabit cismini bulun. İki alt grubun kapanışlarını bulun.
:::

::: exercise exr:igal-count-3 {level=1}
$\mathbb{F}_3$ üzerinde derecesi 1'den 4'e kadar olan monik indirgenemez polinomların $N_1, N_2, N_3, N_4$ sayılarını bulun. $\sum_{d \mid n} d\,N_d = 3^n$ formülünü $n = 4$ için kontrol edin.
:::

::: exercise exr:igal-sign-vector {level=1}
$\varepsilon$, $\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5, \dots)/\mathbb{Q})$ grubunun, $\sqrt 2$ ile $\sqrt 5$'in işaretlerini değiştiren ve diğer her $\sqrt p$'yi sabit bırakan elemanı olsun. $\sqrt 6$, $\sqrt{10}$, $\sqrt{15}$ ve $\sqrt{30}$'dan hangilerini sabit bırakır? @prop:igal-square-roots içindeki $H_d$ alt gruplarından hangileri, $d$ bu dört sayıdan biri olmak üzere, onu içerir?
:::

::: exercise exr:igal-compute {level=2 compute=true}
`examples/A5/profinite` paketini kullanın. `Compatible` ile `Odd` ailesinin 1000. düzeye kadar uyumlu olduğunu kontrol edin. $n = 1, \dots, 15$ için $1, \dots, n$ düzeylerinde `Match` çalıştırın ve en küçük $k$ kuvvetinin nerede büyüdüğünü not edin. $n \leq 12$ için `CountIrreducible(2, n)` değerlerini tablolayın, $n \leq 8$ için `BruteIrreducible` ile karşılaştırın ve $\sum_{d \mid 12} d\,N_d = 2^{12}$ eşitliğini kontrol edin. $\mathbb{F}_2$ üzerinde $x^4 + x + 1$ ve $x^5 + x^4 + 1 = (x^2 + x + 1)(x^3 + x + 1)$ için `FrobOrder` değerini bulun ve ikinci cevabı açıklayın.
:::

::: exercise exr:igal-lean {level=2 lean=true}
Lean'de, bir Galois genişlemesinin bir ara cisminin kendi grubu tarafından belirlendiğini ispatlayın: sabitleyen alt grupları aynı olan iki ara cisim eşittir. Bu, her Galois genişlemesi için @thm:igal-fundamental teoreminin birebirlik yarısıdır. Mathlib, $L^{\operatorname{Gal}(L/F)} = F$ eşitliğini `InfiniteGalois.fixedField_fixingSubgroup` olarak ifade eder.

```lean
import Mathlib.FieldTheory.Galois.Infinite

example {k K : Type*} [Field k] [Field K] [Algebra k K] [IsGalois k K]
    (L M : IntermediateField k K) (h : L.fixingSubgroup = M.fixingSubgroup) : L = M := by
  sorry
```
:::

::: lean exr:igal-lean
:::

::: exercise exr:igal-finite-closed {level=2}
$L/K$ bir Galois genişlemesi olsun. $\operatorname{Gal}(L/K)$ grubunun her sonlu $H$ alt grubunun Krull topolojisinde kapalı olduğunu gösterin. ($\sigma \notin H$ için, $h \in H$ olan her $h^{-1}\sigma$, $L$'nin bir elemanını hareket ettirir.) $\{1\}$'in kapalı olduğunu ve $\{\sigma\}$'nın kapanışının $\{\sigma\}$ olduğunu çıkarın.
:::

::: exercise exr:igal-orders-two {level=2}
2'nin 3, 9, 27 ve 81 modülündeki mertebesini bulun. Mertebesi 3'ün bir kuvveti olan her $\zeta$ birim kökü için $\sigma_2(\zeta) = \zeta^2$ olan $\sigma_2$'nin kuvvetlerinin $\operatorname{Gal}(\mathbb{Q}(\zeta_{3^\infty})/\mathbb{Q})$ içinde neden yoğun olduğunu açıklayın. $\langle\sigma_2\rangle$ bütün grup mudur?
:::

::: exercise exr:igal-sign-subgroup {level=2}
@prop:igal-square-roots içindeki işaret dizileri grubunda $H$, $\varepsilon_1 = \varepsilon_2 = \varepsilon_3$ olan $\varepsilon$ kümesi olsun, yani $\sqrt 2$, $\sqrt 3$ ve $\sqrt 5$'in işaretleri aynıdır. $H$'nin açık olduğunu gösterin, indeksini bulun ve sabit cismini bulun.
:::

::: exercise exr:igal-three-part {level=2}
@prop:igal-zhat-product altında $f \in \widehat{\mathbb{Z}}$, $\mathbb{Z}_3$ içinde 1 ve her diğer $\mathbb{Z}_\ell$ içinde 0 olan eleman olsun. $n = 1, \dots, 9$ için $f_n$ değerlerini verin. $\sigma_f$'nin $\overline{\mathbb{F}}_p$ içindeki sabit cismini ve $\langle\sigma_f\rangle$'nin kapanışını bulun.
:::

::: exercise exr:igal-factorial-limit {level=2}
$k \geq n$ olunca $\operatorname{Fr}^{k!}$'nın $\mathbb{F}_{p^n}$ üzerinde birim dönüşümle örtüştüğünü gösterin. Birim dönüşümü içeren her açık kümenin, yeterince büyük her $k$ için $\operatorname{Fr}^{k!}$'yı içerdiğini çıkarın. $k!$ tam sayıları $\widehat{\mathbb{Z}}$ içinde hangi anlamda 0'a, $k! - 1$ tam sayıları da $-1$'e yakınsar?
:::

::: exercise exr:igal-chain {level=3}
$L/K$, $L$ sayılabilir olan bir Galois genişlemesi olsun. $L$'nin, $K$'nin sonlu Galois genişlemelerinden oluşan bir $E_1 \subseteq E_2 \subseteq \cdots$ zincirinin birleşimi olduğunu gösterin. Ters limit olağan sıralı tam sayılar üzerinden alınmak üzere $\operatorname{Gal}(L/K) \cong \varprojlim \operatorname{Gal}(E_n/K)$ olduğunu çıkarın. $\overline{\mathbb{F}}_p$ ve $\mathbb{Q}^{\mathrm{ab}}$ için zinciri yazın.
:::

::: exercise exr:igal-finite-index {level=3}
$\widehat{\mathbb{Z}} \to \mathbb{Z}/n$ izdüşümünün çekirdeğinin $n\widehat{\mathbb{Z}}$ olduğunu gösterin. ($a_n = 0$ olan $a$ için $m$ modülünde $b_m = a_{mn}/n$ alın.) $\widehat{\mathbb{Z}}$ içindeki sonlu indeksli her alt grubun bir $n\widehat{\mathbb{Z}}$ içerdiğini ve dolayısıyla açık olduğunu gösterin. @prop:igal-index-two içindeki $(\mathbb{Z}/2)^{\mathbb{N}}$ ile karşılaştırın.
:::

::: exercise exr:igal-units-2 {level=3}
$k \geq 3$ için 5'in $2^k$ modülünde mertebesinin $2^{k-2}$ olduğunu ve $-1$'in 8 modülünde 5'in bir kuvveti olmadığını gösterin. $(\mathbb{Z}/2^k)^\times = \{\pm 1\} \times \langle 5\rangle$ olduğunu ve $a \mapsto 5^a$ dönüşümünün bir $\mathbb{Z}_2 \to 1 + 4\mathbb{Z}_2$ izomorfizmasına genişlediğini çıkarın. $\mathbb{Z}_2^\times \cong \{\pm 1\} \times \mathbb{Z}_2$ olduğu sonucuna varın.
:::

::: exercise exr:igal-units-3 {level=3}
4'ün $3^k$ modülünde mertebesinin $3^{k-1}$ olduğunu ve $a \mapsto 4^a$ dönüşümünün bir $\mathbb{Z}_3 \to 1 + 3\mathbb{Z}_3$ grup izomorfizmasına genişlediğini gösterin. $\mathbb{Z}_3$'e, temel açık kümeleri $a + 3^k\mathbb{Z}_3$ yan kümeleri olan topolojiyi verin. Sonra $\mathbb{Z}_3$'ün kapalı alt gruplarının $\{0\}$ ve $k \geq 0$ için $3^k\mathbb{Z}_3$ olduğunu gösterin. ($H \neq \{0\}$ için, 3'ün en küçük kuvvetine bölünen bir $x \in H$ alın ve $\mathbb{Z}$'nin $\mathbb{Z}_3$ içinde yoğun olduğunu kullanın.)
:::

::: exercise exr:igal-two-power-field {level=3}
$F = \mathbb{F}_{p^{2^\infty}}$, $\mathbb{F}_{p^{2^j}}$ cisimlerinin birleşimi olsun. $F$'nin, $F$'den farklı her alt cisminin $\mathbb{F}_{p^{2^j}}$ sonlu cisimlerinden biri olduğunu gösterin. $F$'nin hiçbir elemanının $\mathbb{F}_p$ üzerinde derecesinin 3 olmadığını gösterin; böylece $p \equiv 1 \pmod 3$ iken bazı $a \in \mathbb{F}_p$ için $x^3 - a$ polinomunun $F$ içinde kökü yoktur.
:::

::: exercise exr:igal-krull1928 {level=4 source=krull1928}
Krull'un makalesini [@krull1928] okuyun. Krull, Galois grubu üzerindeki topolojiyi birim elemanın komşuluklarıyla, yani sonlu bir genişlemeyi sabit bırakan alt gruplarla tanımlar. Onun tanımlarını @def:igal-krull ile eşleştirin ve kapalı alt gruplarla ara cisimler arasındaki Galois eşlemesine ilişkin ifadesini bulun. Sonra ispatını @thm:igal-fundamental ispatıyla karşılaştırın. Bizim ispatımız $L$'nin sayılabilir olduğunu varsayar. $L$ sayılamaz olduğunda hangi adım daha fazlasını gerektirir ve neyi gerektirir?
:::

::: exercise exr:igal-steinitz {level=4 source=steinitz1910}
Steinitz [@steinitz1910], $\mathbb{F}_p$'nin cebirsel genişlemelerini, $0 \leq k_\ell \leq \infty$ olan $\prod_\ell \ell^{k_\ell}$ biçimindeki formal çarpımlarla, bugün Steinitz sayıları denen nesnelerle anlatır. $\overline{\mathbb{F}}_p$'nin alt cisimlerinin Steinitz sayılarıyla birebir karşılık geldiğini ve $F \subseteq F'$ bağıntısının ancak ve ancak $F$'nin her üssü en çok $F'$'nin karşılık gelen üssü kadarsa sağlandığını gösterin. $2^\infty \cdot 3$ Steinitz sayısına karşılık gelen, $\widehat{\mathbb{Z}} = \prod_\ell \mathbb{Z}_\ell$ içindeki kapalı alt grubu bulun. $\overline{\mathbb{F}}_p$'nin sayılamaz çoklukta alt cismi olduğunu çıkarın.
:::
