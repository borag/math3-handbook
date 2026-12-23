---
title: "Riemann-Roch teoremi"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/07-cdiv-riemann-roch.md
source_hash: "b32e6c33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

::: theorem thm:cdiv-riemann-roch (Riemann-Roch teoremi) {lean="none: Mathlib has no Riemann-Roch theorem for curves, which needs the duality of repartitions that is not there either"}
$C$, cinsi $g$ olan pürüzsüz bir projektif eğri ve $K$ bir kanonik bölen olsun. $C$ üzerindeki her $D$ böleni için
$$ l(D) - l(K - D) = \deg D + 1 - g . $$ {#eq:cdiv-riemann-roch}
:::

::: proof
İndeksin tanımı gereğince iddia $i(D) = l(K - D)$'dir. $K = \operatorname{div}\omega$ olsun. @prop:cdiv-dual gereğince $\Omega$'nın her elemanı, yalnız bir $f \in k(C)$ ile $f\omega$'dır. $f \ne 0$ için
$$ f\omega \in \Omega(D) \iff D \le \operatorname{div}(f\omega) = \operatorname{div} f + K \iff f \in L(K - D) . $$ {#eq:cdiv-serre-duality}
olur. Demek ki $f \mapsto f\omega$ bir $L(K - D) \to \Omega(D)$ izomorfizmasıdır ve @eq:cdiv-omega-dimension gereğince $l(K - D) = \dim_k\Omega(D) = i(D)$'dir.
:::

Bu, **eğriler için Riemann-Roch teoremi**dir (Riemann-Roch theorem for curves). $i(D)$ sayısı esas kısımlar üzerindeki koşulların bir boyutuydu. Şimdi aynı eğri üzerindeki fonksiyonların bir uzayının boyutudur. Denklem simetriktir: $D$'nin yerine $K - D$ koyarsak iki taraf da işaret değiştirir.

::: corollary cor:cdiv-canonical-degree ($K$'nin derecesi ve kesin sınır) {lean="none: Mathlib has no Riemann-Roch theorem for curves, so the degree of the canonical divisor has no statement there"}
1. $l(K) = g$ ve $\deg K = 2g - 2$'dir.
2. $\deg D \ge 2g - 1$ ise $l(D) = \deg D + 1 - g$'dir.
:::

::: proof
1. $D = 0$ için teorem $1 - l(K) = 1 - g$ verir. $D = K$ için $l(K) - 1 = \deg K + 1 - g$ verir, dolayısıyla $\deg K = 2g - 2$'dir.
2. Burada $\deg(K - D) < 0$'dır, dolayısıyla $l(K - D) = 0$'dır.
:::

$2g - 1$ sınırı iyileştirilemez, çünkü $l(K) = g$, $\deg K + 1 - g = g - 1$'den büyüktür. Derecenin üç aralığı vardır (@fig:cdiv-duality). Ortadaki $0 \le \deg D \le 2g - 2$ aralığında $l(D)$ sayısı yalnızca $D$'nin derecesine değil, $D$'ye de bağlı olabilir.

::: figure fig:cdiv-duality {fig=g7-cdiv-duality width=0.95}
$g = 4$ cinsi için derece ekseni. $D \mapsto K - D$ dönüşümü $g - 1$'e göre yansımadır. $l(D) = 0$ olan $\deg D < 0$ aralığı ile $l(K - D) = 0$ olan $\deg D > 2g - 2$ aralığının yerlerini değiştirir.
:::

::: lemma lem:cdiv-canonical-test (Kanonik bölenler için bir test) {lean="none: Mathlib has no Riemann-Roch theorem for curves, so this test for canonical divisors has no statement there"}
$\deg D = 2g - 2$ ve $l(D) \ge g$ olan bir $D$ böleni bir kanonik bölendir.
:::

::: proof
Teorem gereğince $l(K - D) = l(D) - (2g - 2) - 1 + g \ge 1$'dir. Demek ki $\operatorname{div} f + K - D \ge 0$ olan sıfırdan farklı bir $f$ vardır. Bu efektif bölenin derecesi $0$'dır, dolayısıyla bölen $0$'dır ve $D = K + \operatorname{div} f$'dir. $K = \operatorname{div}\omega$ ise $D = \operatorname{div}(f\omega)$'dır.
:::

::: example ex:cdiv-hyperelliptic-canonical ($y^2 = h(x)$'in kanonik sınıfı)
$\operatorname{char} k \ne 2$ olsun, $\deg h = 2m + 1$ ve $h$'nin bütün kökleri basit olsun ve $m \ge 1$ olsun. Cins $m$'dir. $L((2m - 2)O)$ uzayının tabanı $1, x, \dots, x^{m - 1}$'dir, çünkü $y$ fonksiyonunun kutup mertebesi daha büyük olan $2m + 1$'dir. Demek ki boyutu $m$'dir ve $K = (2m - 2)O$ bir kanonik bölendir. $m = 1$ için $K = 0$'dır. $m \ge 2$ için $\varphi_K = [1 : x : \dots : x^{m - 1}]$ dönüşümü $(x, y)$ ve $(x, -y)$'yi aynı noktaya gönderir. Bir gömme değildir.
:::

## Büyük dereceli bölenlerden dönüşümler

::: proposition prop:cdiv-large-degree (Taban noktaları ve gömmeler) {lean="none: Mathlib has no Riemann-Roch theorem and no maps phi_D of curves to projective space, so this statement is not there"}
$D$, cinsi $g$ olan bir eğri üzerinde bir bölen olsun.

1. $\deg D \ge 2g$ ise $|D|$'nin taban noktası yoktur.
2. $\deg D \ge 2g + 1$ ise $\varphi_D$, $C$'den, $r = \deg D - g$ olmak üzere $\mathbb{P}^r$ içindeki pürüzsüz bir projektif eğri üzerine bir izomorfizmadır ve bu eğrinin hiperdüzlem kesitlerinin derecesi $\deg D$'dir.
:::

::: proof
1. $D$ ve $D - p$'nin dereceleri en az $2g - 1$'dir. Demek ki @cor:cdiv-canonical-degree gereğince $l(D - p) = l(D) - 1$'dir.
2. $D - p - q$'nun derecesi en az $2g - 1$'dir. Demek ki bütün $p$ ve $q$'lar için $l(D - p - q) = l(D) - 2$'dir ve @prop:cdiv-embedding önermesini uygularız. Burada $r = l(D) - 1 = \deg D - g$'dir.
:::

Demek ki cinsi $g$ olan her pürüzsüz projektif eğri, $\mathbb{P}^{g + 1}$ içinde derecesi $2g + 1$ olan bir eğriye izomorftur. Cins $0$ için bu, $\mathbb{P}^1$ içindeki bir doğrudur. Cins $1$ için düzlemdeki bir kübiktir.

::: corollary cor:cdiv-affine (Tek bir noktası çıkarılmış bir eğri afindir) {lean="none: Mathlib has no Riemann-Roch theorem and no affine varieties among quasi-projective ones, so this corollary has no statement there"}
$p \in C$ olsun. O zaman $C \setminus \{ p \}$ bir afin varyetedir.
:::

::: proof
$n = 2g + 1$ olsun. $np \in |np|$ olduğundan $np$ böleni, $\varphi_{np}$ gömmesindeki $C \subseteq \mathbb{P}^r$'nin bir hiperdüzlem kesitidir. Demek ki $C \setminus \{ p \}$, bir hiperdüzlemin tümleyeninin, yani $\mathbb{A}^r$'nin kapalı bir alt kümesidir.
:::

## Cins sıfır ve cins bir

::: proposition prop:cdiv-low-genus (Küçük cinsli eğriler) {lean="none: Mathlib has no Riemann-Roch theorem for curves, so the curves of genus 0 and 1 have no statement there"}
$C$, cinsi $g$ olan pürüzsüz bir projektif eğri olsun.

1. Ancak ve ancak $C \cong \mathbb{P}^1$ ise $g = 0$'dır.
2. $g = 1$ ise $C$ pürüzsüz bir düzlem kübiğine izomorftur ve $K = 0$ bir kanonik bölendir.
:::

::: proof
1. Doğrunun cinsi $0$'dır (@ex:cdiv-genus). $g = 0$ ve $p \in C$ olsun. O zaman @cor:cdiv-canonical-degree gereğince $l(p) = 2$'dir, dolayısıyla sabit olmayan bir $f \in L(p)$ fonksiyonu vardır. Tek bir basit kutbu vardır ve @cor:cdiv-one-pole gereğince $C \cong \mathbb{P}^1$'dir.
2. $0$ böleninin derecesi $2g - 2 = 0$'dır ve $l(0) = 1 = g$'dir. Demek ki kanoniktir (@lem:cdiv-canonical-test). Bir $p$ noktası için $D = 3p$ olsun. $3 = 2g + 1$ olduğundan $\varphi_D$, $C$'yi, doğru kesitlerinin derecesi $3$ olan pürüzsüz bir $C' \subseteq \mathbb{P}^2$ eğrisi olarak gömer. $I(C')$ asal ideali $0$ değildir, dolayısıyla indirgenemez bir $F$ formu içerir. $V(F)$ kümesi indirgenemezdir, boyutu $1$'dir (@thm:vdim-hypersurface) ve $C'$'yi içerir. Demek ki $C' = V(F)$'dir. @prop:tspc-smooth-form gereğince $F$ pürüzsüz bir formdur. Doğru kesitlerinin derecesi $\deg F$'dir (@thm:bzt-bezout), dolayısıyla $\deg F = 3$'tür.
:::

Cins $1$ için pürüzsüz kübiklerin sonsuz sayıda sınıfı vardır. Tersine, her pürüzsüz düzlem kübiğinin cinsi $1$'dir (@thm:cdiv-plane-genus). Cinsi $1$ olan, üzerinde bir $O$ noktası seçilmiş bir eğride noktalar, $p \mapsto p - O$ ile, derecesi $0$ olan sınıflara karşılık gelir (@exr:cdiv-cubic-classes). Demek ki noktalar bir grup oluşturur.

| Cins | $\deg K$ | Bir model |
| --- | --- | --- |
| $0$ | $-2$ | doğru |
| $1$ | $0$ | $3p$ ile gömülen, pürüzsüz bir düzlem kübiği |
| $2$ | $2$ | $\mathbb{P}^3$ içinde, $5p$ ile gömülen, derecesi $5$ olan bir eğri |
| $3$ | $4$ | $\mathbb{P}^4$ içinde, $7p$ ile gömülen, derecesi $7$ olan bir eğri |

Tablodaki modeller her zaman en basit modeller değildir. Bir sonraki kısım, pürüzsüz bir düzlem kuartiğinin cinsinin $3$ olduğunu gösterir. Cinsi $2$ olan bir eğrinin pürüzsüz bir düzlem modeli yoktur, ama doğruya derecesi $2$ olan bir dönüşümü vardır (@exr:cdiv-genus-two).

::: check chk:cdiv-riemann-roch
1. $C$'nin cinsi $3$ olsun ve $\deg D = 4$ olsun. $l(D)$'nin hangi değerleri olabilir ve hangi $D$'ler için en büyüktür?
2. $C$'nin cinsi $2$ ve $p \in C$ olsun. Ancak ve ancak $2p$ bir kanonik bölen ise $l(2p) = 2$ olduğunu gösterin.
3. $C$'nin cinsi $1$ olsun. $C$ üzerindeki bütün $D$ bölenleri için $l(D)$'yi bulun.
:::
