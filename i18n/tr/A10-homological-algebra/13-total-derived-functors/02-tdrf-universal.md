---
title: "Evrensel özellik"
source: content/A10-homological-algebra/13-total-derived-functors/02-tdrf-universal.md
source_hash: "b959d401"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Türetilmiş kategori üzerindeki en iyi funktör

$\mathcal{A}$ bir Abel kategorisi, $\mathcal{K}$ de $\mathsf{K}(\mathcal{A})$, $\mathsf{K}^+(\mathcal{A})$ ya da $\mathsf{K}^-(\mathcal{A})$ olsun. $Q\colon \mathcal{K} \to \mathcal{D}$ asiklik komplekslere göre bölüm funktörü olsun, dolayısıyla $\mathcal{D}$; $\mathsf{D}(\mathcal{A})$, $\mathsf{D}^+(\mathcal{A})$ ya da $\mathsf{D}^-(\mathcal{A})$'dır. $F\colon \mathcal{K} \to \mathcal{T}$ üçgenlenmiş bir funktör olsun. $F$ asiklik kompleksleri $0$'a göndermiyorsa hiçbir $G$ funktörü $GQ = F$ eşitliğini sağlamaz. $F$'ye bir yandan en yakın olan funktörü arıyoruz (@fig:tdrf-universal).

::: definition def:tdrf-right (Toplam türetilmiş funktörler)
$F$'nin sağdan bir **toplam türetilmiş funktör**ü (total derived functor), şu türden bir $\eta\colon F \to \mathbf{R}F \circ Q$ doğal dönüşümü olan bir $\mathbf{R}F\colon \mathcal{D} \to \mathcal{T}$ funktörüdür. Her $G\colon \mathcal{D} \to \mathcal{T}$ funktörü ve her doğal $\theta\colon F \to G \circ Q$ için şunu sağlayan yalnız bir doğal $\bar\theta\colon \mathbf{R}F \to G$ vardır:
$$ \theta_A = \bar\theta_A \circ \eta_A \quad \text{şu nesnelerin her biri için: } A . $$ {#eq:tdrf-universal}
Soldan bir toplam türetilmiş funktör, $\varepsilon\colon \mathbf{L}F \circ Q \to F$ ile birlikte, her $G \circ Q \to F$'nin $\varepsilon$ üzerinden yalnız bir biçimde çarpanlara ayrıldığı bir $\mathbf{L}F$ funktörüdür.
:::

::: lean def:tdrf-right
:::

::: figure fig:tdrf-universal {fig=a10-tdrf-universal width=0.9}
Evrensel özellik. Üçgen değişmeli değildir, ama $\eta$, $F$'den $\mathcal{D}$ üzerinden geçen dolambaca gider. Bir $\theta$ dönüşümü olan her başka $G$ dolambacı onu $\mathbf{R}F$'den alır.
:::

Dolayısıyla $\mathbf{R}F$ biricik bir izomorfizma farkıyla biriciktir. F6'nın dilinde o, $F$'nin $Q$ boyunca sol Kan genişlemesidir (@def:kan-left), $\mathbf{L}F$ ise sağ Kan genişlemesidir. Toplamsal bir $F\colon \mathcal{A} \to \mathcal{B}$ funktörü için $\mathsf{K}^+(\mathcal{A}) \to \mathsf{K}(\mathcal{B}) \to \mathsf{D}(\mathcal{B})$'nin türetilmiş funktörünü $\mathbf{R}F\colon \mathsf{D}^+(\mathcal{A}) \to \mathsf{D}(\mathcal{B})$ diye yazarız. Aynı biçimde $\mathbf{L}F$, $\mathsf{D}^-(\mathcal{A})$'dan başlar.

## Varlık

::: definition def:tdrf-adapted (Uyarlanmış sınıf) {lean="none: Mathlib has no adapted classes for a triangulated functor"}
$\mathcal{L}$, $\mathcal{K}$'nin nesnelerinin izomorfizmalar, kaydırmalar ve üçgenlerin üçüncü nesneleri altında kapalı bir sınıfı olsun. Şu koşullar sağlanıyorsa ona sağdan, $F$ gibi bir **funktöre uyarlanmış sınıf** (adapted class for a functor) denir:

1. $\mathcal{K}$'nin her $A$ nesnesi için $L \in \mathcal{L}$ olan bir $A \to L$ kuazi izomorfizması vardır;
2. her asiklik $L \in \mathcal{L}$ için $F(L) = 0$'dır.

Soldan ise kuazi izomorfizmalar $L \to A$'dır.
:::

::: theorem thm:tdrf-existence (Türetilmiş funktörlerin varlığı) {lean="none: this library has the statement only for injective objects, not for an adapted class"}
$\mathcal{L}$, $F$'ye sağdan uyarlanmış bir sınıf olsun.

1. $\mathbf{R}F$ vardır, üçgenlenmiş bir funktördür ve $L \in \mathcal{L}$ için $\eta_L$ bir izomorfizmadır.
2. $s\colon A \to L$, $L \in \mathcal{L}$ olan bir kuazi izomorfizma ise $\mathbf{R}F(A) \cong F(L)$ olur ve $\eta_A$, $F(s)$ hâline gelir.

Aynısı soldan, $L \to A$ kuazi izomorfizmaları için geçerlidir.
:::

::: proof
İki gözlem kullanırız. (a) $g\colon A \to B$ için $Q(g) = 0$ ise $N \in \mathcal{L}$ olan ve $\mathcal{K}$'de $rg = 0$'ı sağlayan bir $r\colon B \to N$ kuazi izomorfizması vardır. @thm:tria-fractions gereğince bir $t$ kuazi izomorfizması için $gt = 0$'dır. Dolayısıyla $g$, $A \to C \xrightarrow{h} B$ olarak, $t$'nin üçüncü nesnesi $C$ üzerinden çarpanlara ayrılır. $C$ asiklik olduğundan $B$'den $h$'nin üçüncü nesnesine morfizma bir kuazi izomorfizmadır ve $g$ ile bileşkesi $0$'dır. Şimdi $\mathcal{L}$'nin bir nesnesine kadar devam edin. (b) $\mathcal{L}$'nin nesneleri arasındaki her $s$ kuazi izomorfizması için $F(s)$ bir izomorfizmadır, çünkü $s$'nin üçüncü nesnesi asikliktir ve $\mathcal{L}$'dedir.

*$\mathcal{L}$'nin bölüm kategorisi.* $\mathcal{L}_0$, $\mathcal{L}$'deki asiklik nesnelerin sınıfı olsun. @thm:tria-verdier-quotient gereğince $F$'nin $\mathcal{L}$'ye kısıtlaması, üçgenlenmiş bir $\bar{F}\colon \mathcal{L}/\mathcal{L}_0 \to \mathcal{T}$ funktörüyle $\bar{F}Q_{\mathcal{L}}$'dir. İçerme, üçgenlenmiş bir $J\colon \mathcal{L}/\mathcal{L}_0 \to \mathcal{D}$ funktörü verir.

*$J$ bir denkliktir.* 1\. koşul gereğince $\mathcal{D}$'nin her nesnesi bir $L$'ye izomorftur. $\mathcal{D}$'deki bir $L \to M$ morfizması, $t$'si bir kuazi izomorfizma olan bir $L \xrightarrow{g} Y \xleftarrow{t} M$ çatısıdır (@prop:dcat-roofs). $N \in \mathcal{L}$ olan bir $r\colon Y \to N$ kuazi izomorfizması alın. O zaman $L \xrightarrow{rg} N \xleftarrow{rt} M$ aynı morfizmadır ve $\mathcal{L}/\mathcal{L}_0$'dan gelir. Dolayısıyla $J$ tamdır. $\mathcal{L}/\mathcal{L}_0$'ın bir morfizması, $g$ ile bir kuazi izomorfizmanın tersinin çarpımıdır. $\mathcal{D}$'de $0$ ise $Q(g) = 0$'dır ve (a)'daki gibi $rg = 0$'dır. $r$, $\mathcal{L}/\mathcal{L}_0$'da tersinir olduğundan orada $g = 0$'dır ve $J$ sadıktır.

*Funktör.* Her $A$ için $L_A \in \mathcal{L}$ olan bir $s_A\colon A \to L_A$ kuazi izomorfizması seçin, $L \in \mathcal{L}$ için de $s_L = 1$ alın. $P(A) = L_A$ olan ve $Q(s_A)$'ların doğal bir $1 \to JP$ izomorfizması oluşturduğu yalnız bir $P\colon \mathcal{D} \to \mathcal{L}/\mathcal{L}_0$ funktörü vardır. $P$, $J$'nin bir eşleniğidir, dolayısıyla @thm:tria-adjoint gereğince üçgenlenmiştir. Şunu koyun:
$$ \mathbf{R}F = \bar{F}P, \qquad \eta_A = F(s_A)\colon F(A) \to F(L_A) . $$ {#eq:tdrf-formula}

*$\eta$ doğaldır.* $f\colon A \to B$, $\mathcal{K}$'nin bir morfizması olsun. $P(f)$'yi $\mathcal{L}$'deki bir $L_A \xrightarrow{g} M \xleftarrow{t} L_B$ çatısı olarak yazın. O zaman $gs_A$ ve $ts_Bf$, $\mathcal{D}$'de eşittir. (a) gereğince, $M$'yi büyüttükten sonra $\mathcal{K}$'de eşittirler. Dolayısıyla $F(g)F(s_A) = F(t)F(s_B)F(f)$ olur ve (b) gereğince $F(t)$ tersinirdir. Bu, $\mathbf{R}F(f)\eta_A = \eta_BF(f)$ olduğunu söyler.

*Evrensel özellik.* $\theta\colon F \to GQ$ doğal olsun. $\mathcal{L}$ üzerinde $\bar\theta_L = \theta_L$ almak zorundayız, çünkü $\eta_L = 1$'dir. O zaman $Q(s_A)$ izomorfizması $\bar\theta_A$'yı belirler, çünkü $P(s_A) = 1$'dir:
$$ \bar\theta_A = G(s_A)^{-1} \circ \theta_{L_A} . $$ {#eq:tdrf-theta}
Dolayısıyla en çok bir $\bar\theta$ vardır. $\mathcal{L}$ üzerinde $\theta$ dönüşümü, $\mathcal{L}$'nin morfizmaları ve kuazi izomorfizmaların tersleri için doğaldır, dolayısıyla bir $\bar{F} \to GJ$ doğal dönüşümüdür. Demek ki @eq:tdrf-theta, $\bar{F}P \to GJP \cong G$ doğal bileşkesidir. Son olarak $\bar\theta_A\eta_A = G(s_A)^{-1}\theta_{L_A}F(s_A) = \theta_A$'dır.

Madde 2 geçerlidir, çünkü $s_A = s$ seçebiliriz. Soldan olan durum, $\mathcal{A}^{\mathrm{op}}$ için aynı ifadedir.
:::

@fig:tdrf-recipe hesap kuralıdır.

::: figure fig:tdrf-recipe {fig=a10-tdrf-recipe width=0.95}
Reçete. $A$ yerine uyarlanmış sınıfın bir $L$ nesnesini koyun, sonra $F$'yi uygulayın. Başka bir $L'$ nesnesi seçilirse iki $L \to N \leftarrow L'$ kuazi izomorfizması onu sınıfın içinde $L$ ile birleştirir ve $F$ bunları izomorfizma yapar.
:::

Bize gereken örnekler şunlardır.

::: proposition prop:tdrf-classes (Dört uyarlanmış sınıf) {lean="none: the statement uses adapted classes for a triangulated functor, which Mathlib does not have"}
$F\colon \mathcal{A} \to \mathcal{B}$ toplamsal bir funktör olsun.

1. $\mathcal{A}$'nın yeterince injektif nesnesi varsa injektif nesnelerin alttan sınırlı kompleksleri, $\mathsf{K}^+(\mathcal{A})$ üzerinde $F$'ye uyarlanmış bir sınıftır.
2. Ayrıca $F$ soldan tam ise $F$-asiklik nesnelerin alttan sınırlı kompleksleri de böyle bir sınıftır.
3. K-injektif modül kompleksleri, $\mathsf{K}(R)$ üzerindeki her üçgenlenmiş funktöre uyarlanmış bir sınıftır.
4. Soldan, K-projektif modül kompleksleri uyarlanmış bir sınıftır. $\mathcal{A}$'nın yeterince projektif nesnesi varsa projektif nesnelerin üstten sınırlı kompleksleri de, $F$ sağdan tam ise $F$-asiklik nesnelerinkiler de öyledir.

Madde 1 ve 2'de, $\mathcal{A}$'nın bir $A$ nesnesinin $\mathbf{R}F(A)$ nesnesinin kohomolojisi $H^i(\mathbf{R}F(A)) = R^iF(A)$'dır. Bir kompleks için bunlar @def:grss-hyperderived tanımındaki hipertüretilmiş funktörlerdir.
:::

::: proof
Sınıflar ($\mathcal{K}$'deki izomorfizma farkıyla) kaydırmalar ve koniler altında kapalıdır. Çözülümler @thm:resl-complex-injective ve @thm:dcat-unbounded gereğince vardır. Madde 1 ya da madde 3'teki asiklik bir $L$ kompleksi için $\operatorname{Hom}_{\mathcal{K}}(L, L) = 0$'dır, dolayısıyla $L \cong 0$ ve $F(L) \cong 0$ olur. Madde 2'de @lem:drvf-acyclic-complex lemmasını kullanın. Madde 4 dualdir. Son ifade $\mathbf{R}F(A) = F(I)$ formülüdür.
:::

Bir $\mathbf{R}F$ funktörü $R^iF(A)$ gruplarından fazlasını korur. Kısa bir tam dizi bir üçgen verir, $\mathbf{R}F$ onu bir üçgene gönderir ve bunun kohomoloji dizisi @thm:drvf-long-exact teoremindekidir. $F$ iki yandan tam ise bütün kompleksler uyarlanmış bir sınıftır ve $\mathbf{R}F = F$'dir (@exr:tdrf-exact).

::: example ex:tdrf-hom-two (Asiklik olmayan bir nesne)
Değişmeli gruplar üzerinde $F = \operatorname{Hom}(\mathbb{Z}/2, -)$ olsun. O zaman $F(\mathbb{Z}) = 0$'dır. $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ injektif çözülümü $F(\mathbb{Q}) = 0$ ve $1$ derecesinde $F(\mathbb{Q}/\mathbb{Z}) = \mathbb{Z}/2$ verir. Dolayısıyla $\mathbf{R}F(\mathbb{Z}) = \mathbb{Z}/2[-1]$'dir ve $\eta_{\mathbb{Z}} = 0$ bir izomorfizma olmaktan uzaktır.
:::

::: check chk:tdrf-universal
1. $F\colon \mathcal{K} \to \mathcal{T}$ bütün asiklik kompleksleri $0$'a göndersin. $\mathbf{R}F$'yi ve $\eta$'yı tanımdan bulun.
2. $F = \operatorname{Hom}(\mathbb{Z}/2, -)$ için $\mathbf{R}F(\mathbb{Z}/4)$'ü bir injektif çözülümden hesaplayın.
3. Bütün değişmeli grup komplekslerinin sınıfı ve $F = \operatorname{Hom}(\mathbb{Z}/2, -)$ için @def:tdrf-adapted tanımının 2. koşulu neden sağlanmaz?
:::
