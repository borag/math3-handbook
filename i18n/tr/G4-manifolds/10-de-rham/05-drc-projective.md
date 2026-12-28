---
title: Projektif uzaylar ve en yüksek derece
source: content/G4-manifolds/10-de-rham/05-drc-projective.md
source_hash: "d671868c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S^2$ küresinin alan formu $\sigma$, $H^2(S^2)$ uzayını gerer. $\mathbb{R}P^2$ projektif düzlemi, her noktası kendi antipoduna yapıştırılmış $S^2$'dir ve $\mathbb{R}P^2$ üzerindeki bir form, $S^2$ üzerinde antipodal dönüşümün değiştirmediği bir formdur. Antipodal dönüşüm $a$, $\sigma$'yı $-\sigma$'ya götürür. Bu yüzden $\sigma$, $\mathbb{R}P^2$'den gelmez ve $H^2(\mathbb{R}P^2) = 0$ olduğunu göreceğiz. En yüksek derece, yönlendirilebilirliği saptar.

## Antipodal dönüşüme göre bölüm uzayında formlar

$\pi \colon S^n \to \mathbb{R}P^n$ bölüm dönüşümü olsun. Bu, her noktanın iki ters görüntüsü olan (ikiye bir) bir yerel difeomorfizmadır ve $a(p) = -p$ için $\pi \circ a = \pi$ sağlanır. $S^n$ üzerindeki bir $\eta$ $k$-formu, $a^*\eta = \eta$ ise değişmezdir. $\pi \circ a = \pi$ olduğundan her $\pi^*\omega$ geri çekmesi değişmezdir. Tersine, her değişmez $\eta$ formu, $\mathbb{R}P^n$ üzerindeki tek bir $\omega$ formu için $\pi^*\omega$ biçimindedir. $[p]$ yakınında $\pi$'nin $p$ üzerinden bir yerel tersi ve $-p$ üzerinden bir yerel tersi vardır. $a^*\eta = \eta$ olduğundan $\eta$ ikisinden de aynı formu verir.

::: lemma lem:drc-invariant (Değişmez sınıflar) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$\pi^* \colon H^k(\mathbb{R}P^n) \to H^k(S^n)$ dönüşümü birebirdir ve görüntüsü, $a^*c = c$ olan $c$ sınıflarının uzayıdır.
:::

::: proof
$S^n$ üzerinde bir $\eta$ formu için $\pi^*\omega = d\eta$ olsun. O zaman $\pi^*\omega = a^*\pi^*\omega = d(a^*\eta)$ de olur, yani $\bar{\eta} = \frac{1}{2}(\eta + a^*\eta)$ ile $\pi^*\omega = d\bar{\eta}$ bulunur. $\bar{\eta}$ formu değişmezdir, bu yüzden $\bar{\eta} = \pi^*\lambda$ olur. O zaman $\pi^*(\omega - d\lambda) = 0$ ve $\pi$ bir yerel difeomorfizma olduğundan $\omega = d\lambda$ çıkar. Demek ki $\pi^*$ birebirdir. Her $\pi^*[\omega]$ sınıfı değişmezdir. $a^*[\eta] = [\eta]$ ise $\bar{\eta} = \frac{1}{2}(\eta + a^*\eta)$ kapalı ve değişmezdir ve $[\bar{\eta}] = [\eta]$ olur. Böylece $\pi^*\omega = \bar{\eta}$ olan $\omega$ formu için $[\eta] = \pi^*[\omega]$ bulunur.
:::

::: proposition prop:drc-projective (Projektif uzaylar) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$n \ge 1$ olsun. O zaman $H^0(\mathbb{R}P^n) \cong \mathbb{R}$ ve $0 < k < n$ için $H^k(\mathbb{R}P^n) = 0$ olur. En yüksek grup $H^n(\mathbb{R}P^n)$, $n$ tek sayı ise $\mathbb{R}$, $n$ çift sayı ise $0$'dır.
:::

::: proof
@lem:drc-invariant ve @thm:drc-spheres gereğince yalnızca $0$ ve $n$ derecelerindeki gruplar sıfırdan farklı olabilir. $0$ derecesinde sabitler değişmezdir. $n$ derecesinde $\mu$, $S^n$ üzerindeki hacim formu olsun. Antipodal dönüşüm, $n$ tek sayı ise $S^n$'nin yönlendirmesini korur, $n$ çift sayı ise ters çevirir (@prop:stk-projective). Bu yüzden $\int_{S^n} a^*\mu = (-1)^{n+1} \int_{S^n} \mu$ olur. İntegral $H^n(S^n)$ üzerinde bir izomorfizma olduğundan $a^*[\mu] = (-1)^{n+1}[\mu]$ bulunur. Sınıf ancak ve ancak $n$ tek sayı ise değişmezdir.
:::

Böylece $\mathbb{R}P^2$ için $b_0 = 1$ ve $b_1 = b_2 = 0$ olur, $\chi(\mathbb{R}P^2) = 1$ çıkar; bu, $\chi(S^2) = 2$ değerinin yarısıdır. $SO(3)$ dönme grubu $\mathbb{R}P^3$'e homeomorftur (@prop:smf-so3-ball), bu yüzden @thm:drc-de-rham gereğince Betti sayıları $1, 0, 0, 1$'dir. @exr:drc-klein alıştırması Klein şişesini simidin bir bölüm uzayı olarak aynı yolla ele alır.

## En yüksek derece

Projektif uzaylar bir örüntü gösterir. $\mathbb{R}P^n$ ancak ve ancak $n$ tek sayı ise yönlendirilebilirdir ve bu, $H^n(\mathbb{R}P^n) \ne 0$ olduğu durumdur. İntegral, bir yönde bunun nedenini verir.

::: theorem thm:drc-top-cohomology (En yüksek derece kohomolojisi) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$M$, boyutu $n \ge 1$ olan, sınırı olmayan, kompakt ve bağlantılı bir manifold olsun.

1. $M$ yönlendirilmişse integral, $[\omega] \mapsto \int_M \omega$ ile bir $H^n(M) \to \mathbb{R}$ izomorfizması verir.
2. $M$ yönlendirilebilir değilse $H^n(M) = 0$ olur.
:::

::: proof
1. Tam bir $n$-formun integrali $0$'dır (@prop:stk-exact-zero), bu yüzden dönüşüm iyi tanımlıdır. Doğrusaldır. Pozitif bir hacim formunun (@thm:stk-volume-form-orientable) integrali pozitiftir, bu yüzden dönüşüm örtendir. Birebir olduğunu, yani integrali $0$ olan bir $n$-formun tam olduğunu ispatlamıyoruz. İspat, $M$'yi sonlu sayıda haritayla örter ve formun integralini tek bir haritaya taşır; bunun için $\mathbb{R}^n$ içinde kompakt destekli formlar için Poincaré lemması kullanılır [@lee2013, Bölüm 17].
2. $\pi \colon \widetilde{M} \to M$ yönlendirme çift örtüsü (@def:stk-orientation-cover) ve $\tau$ her lifin iki noktasının yerini değiştiren dönüşüm olsun. O zaman $\widetilde{M}$ kompakt ve yönlendirilmiştir ve $\tau$ yönlendirmesini ters çevirir. $\widetilde{M}$ bağlantılıdır: bir $C$ bileşeni $M$ üzerine gider, çünkü $\pi(C)$ hem açık hem kompakttır. $C \ne \widetilde{M}$ ise $C$ her lifle bir kez kesişir ve $M$'nin yönlendirmesinin sürekli bir seçimi olur; böyle bir seçim yoktur. $\omega$, $M$ üzerinde bir $n$-form olsun. $\pi \circ \tau = \pi$ olduğundan $\int_{\widetilde{M}} \pi^*\omega = \int_{\widetilde{M}} \tau^*\pi^*\omega = -\int_{\widetilde{M}} \pi^*\omega$ olur. Böylece integral $0$'dır ve madde 1 gereğince $\pi^*\omega$ tamdır. @lem:drc-invariant içindeki gibi $\tau$ üzerinden ortalama almak, $\omega$'nın tam olduğunu gösterir.
:::

Madde 2'de madde 1'i $\widetilde{M}$ için kullandık, yani madde 2 ispatlamadığımız adıma dayanır. $\mathbb{R}P^n$ için bu adıma gerek yoktu, çünkü $H^n(S^n)$ grubunu biliyoruz. Simit için @prop:drc-torus önermesi madde 1'i doğrudan ispatladı.

## Düzlemin ve uzayın açık kümelerinde formlar

Bir açık kümenin grupları onun deliklerini sayar. N2'deki @exr:df-annulus alıştırması, kapalı bir $1$-formun bir halkayı sınırlayan iki çember etrafındaki integralinin aynı olduğunu gösterdi. Bu bölümün diliyle, @eq:drc-punctured gereğince halka için $H^1 \cong \mathbb{R}$ olur ve bir çember etrafındaki integral bu izomorfizmadır. $m$ nokta çıkarılmış düzlem için Mayer-Vietoris $H^1 \cong \mathbb{R}^m$ verir; her nokta etrafında bir integral vardır (@exr:drc-points-removed). N2'deki @exr:df-sphere-not-exact alıştırması, $\mathbb{R}^3 \setminus \{0\}$ üzerindeki $\omega = (x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy)/|x|^3$ akı formunun tam olmadığını gösterdi. Şimdi $H^2(\mathbb{R}^3 \setminus \{0\}) \cong H^2(S^2) \cong \mathbb{R}$ olur ve birim küreden geçen akı bu izomorfizmadır. Birim küreden geçen akısı $0$ olan, $\mathbb{R}^3 \setminus \{0\}$ üzerindeki kapalı bir $2$-form tamdır.

::: check chk:drc-projective
1. $S^2$ üzerindeki $x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$ formu antipodal dönüşüm altında değişmez midir?
2. $\mathbb{R}P^4$ ve $\mathbb{R}P^5$ için Betti sayılarını ve Euler karakteristiğini bulun.
3. $H^3(S^1 \times \mathbb{R}P^2)$ grubunu @thm:drc-top-cohomology ile bulun.
:::
