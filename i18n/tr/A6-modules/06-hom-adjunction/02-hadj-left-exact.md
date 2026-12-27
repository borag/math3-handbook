---
title: Sol tam olma
source: content/A6-modules/06-hom-adjunction/02-hadj-left-exact.md
source_hash: "66ca509d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir örnek, iki yolla

$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/2, -)$ funktörünü @ex:exsq-two içindeki $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{\pi} \mathbb{Z}/2 \to 0$ tam dizisine uygulayın. @prop:hadj-cyclic-hom gereğince $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$ ve $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$. Yeni dizi şudur:
$$ 0 \to 0 \to 0 \to \mathbb{Z}/2 \to 0 , $$
Bu dizi $\mathbb{Z}/2$ terimi dışında her yerde tamdır: $\mathbb{Z}/2$'nin birim dönüşümü $\pi$ üzerinden çarpanlara ayrılmaz.

Şimdi $\operatorname{Hom}_{\mathbb{Z}}(-, \mathbb{Z})$ funktörünü uygulayın. Oklar tersine döner ve $h \mapsto h(1)$ ile $\operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \cong \mathbb{Z}$ olur. $2^*$ dönüşümü $h$'yi $h \circ 2 = 2h$'ye gönderir, bu yüzden yeni dizi şudur:
$$ 0 \to \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0 , $$
Bu dizi son $\mathbb{Z}$ terimi dışında her yerde tamdır. @fig:hadj-left-exact iki sonucu da gösteriyor. Her iki durumda da tamlık ilk iki yerde korunur ve üçüncü yerde bozulur.

::: figure fig:hadj-left-exact {fig=a6-hadj-left-exact width=0.95}
$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dizisi iki işlemden sonra. Üstte: $\operatorname{Hom}(\mathbb{Z}/2, -)$ sonrasında gruplar $0$, $0$ ve $\mathbb{Z}/2$ olur ve $\mathbb{Z}/2$'ye giden son dönüşüm örten değildir. Altta: $\operatorname{Hom}(-, \mathbb{Z})$ sonrasında oklar tersine döner, gruplar $0$, $\mathbb{Z}$ ve $\mathbb{Z}$ olur ve $2$ ile çarpma tek sayılara ulaşmaz. Tamlığın bozulduğu yerler işaretlenmiştir.
:::

::: theorem thm:hadj-left-exact (Hom soldan tamdır)
$M$ ve $N$ sol $R$-modülleri olsun.

1. $0 \to A \xrightarrow{f} B \xrightarrow{g} C$ tam ise $0 \to \operatorname{Hom}_R(M, A) \xrightarrow{f_*} \operatorname{Hom}_R(M, B) \xrightarrow{g_*} \operatorname{Hom}_R(M, C)$ de tamdır.
2. $A \xrightarrow{f} B \xrightarrow{g} C \to 0$ tam ise $0 \to \operatorname{Hom}_R(C, N) \xrightarrow{g^*} \operatorname{Hom}_R(B, N) \xrightarrow{f^*} \operatorname{Hom}_R(A, N)$ de tamdır.
:::

::: proof
1. $fh = 0$ ise $h = 0$ olur, çünkü $f$ birebirdir. Sonra $g_* f_* = (gf)_* = 0$. $gh = 0$ olacak biçimde $h: M \to B$ alalım. O zaman $h(M) \subseteq \ker g = f(A)$. $f$, $A$'dan $f(A)$'ya birebir ve örten bir dönüşüm olduğundan $h' = f^{-1}h$, $fh' = h$ olacak biçimde $R$-doğrusal bir $M \to A$ dönüşümüdür.

2. $hg = 0$ ise $h = 0$ olur, çünkü $g$ örtendir. Sonra $f^* g^* = (gf)^* = 0$. $hf = 0$ olacak biçimde $h: B \to N$ alalım. O zaman $h$, $f(A) = \ker g$ üzerinde $0$'dır. @thm:modh-isomorphism-theorems gereğince $g$ bir $\bar g: B/\ker g \to C$ izomorfizması, $h$ ise bir $\bar h: B/\ker g \to N$ dönüşümü indükler. Böylece $h' = \bar h \bar g^{-1}$ için $h = h'g$ olur.
:::

::: lean thm:hadj-left-exact
:::

Kısacası $\operatorname{Hom}(M, -)$ çekirdekleri korur, $\operatorname{Hom}(-, N)$ ise koçekirdekleri çekirdeklere çevirir. Örnek, $\operatorname{Hom}(M, -)$ funktörünün örten dönüşümleri korumak zorunda olmadığını ve $\operatorname{Hom}(-, N)$ funktörünün birebir dönüşümleri örten dönüşümlere çevirmek zorunda olmadığını gösterir.

## Projektif modüller

Projektif modül tanımı (@def:proj-projective) şunu söyler: her örten $p: B \to C$ dönüşümü için $p_*: \operatorname{Hom}(P, B) \to \operatorname{Hom}(P, C)$ örtendir. @thm:hadj-left-exact ile birlikte bu, tam dizilerle ilgili bir ifade olur.

::: theorem thm:hadj-projective (Hom ile projektiflik)
Bir sol $R$-modülü $P$ için aşağıdakiler denktir.

1. $P$ projektiftir.
2. Her örten $p: B \to C$ homomorfizması için $p_*: \operatorname{Hom}_R(P, B) \to \operatorname{Hom}_R(P, C)$ dönüşümü örtendir.
3. Her kısa tam $0 \to A \to B \to C \to 0$ dizisi için $0 \to \operatorname{Hom}_R(P, A) \to \operatorname{Hom}_R(P, B) \to \operatorname{Hom}_R(P, C) \to 0$ dizisi tamdır.
:::

::: proof
$f \in \operatorname{Hom}(P, C)$ için $pg = f$ olacak biçimde bir $g$ dönüşümü, $p_*(g) = f$ olan bir $g \in \operatorname{Hom}(P, B)$ elemanıdır. Yani 2, @def:proj-projective tanımıdır. @thm:hadj-left-exact gereğince 2, 3'ü verir. Tersine, örten bir $p: B \to C$ dönüşümü için $0 \to \ker p \to B \to C \to 0$ dizisi tamdır ve 3, $p_*$'yi örten yapar.
:::

::: lean thm:hadj-projective
:::

@thm:hadj-projective teoreminde 2. madde @def:proj-projective tanımındaki kaldırma özelliğidir, 3. madde ise yenidir. Böylece @thm:proj-equivalent içindeki dört biçimle birlikte projektifliğin artık beş biçimi vardır. Yukarıdaki örnek, $\mathbb{Z}/2$'nin $\mathbb{Z}$ üzerinde projektif olmadığını bir kez daha gösterir. $\mathbb{Z}/6$ üzerinde $\mathbb{Z}/2$ projektiftir (@prop:proj-crt-summands). Örten $\mathbb{Z}/6 \to \mathbb{Z}/2$ dönüşümü için @prop:hadj-cyclic-hom, $\operatorname{Hom}_{\mathbb{Z}/6}(\mathbb{Z}/2, \mathbb{Z}/6) \cong \{0, 3\}$ ve $\operatorname{Hom}_{\mathbb{Z}/6}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$ sonucunu verir ve dönüşüm $3$'ü $1$'e gönderir, yani örtendir. Bölüm 7, $\operatorname{Hom}(-, N)$ funktörünün tam dizileri tam bıraktığı $N$ modüllerini, yani injektif modülleri inceler.

::: check chk:hadj-left-exact
1. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/3, -)$ funktörünü $0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$ dizisine uygulayın. Tamlık nerede bozuluyor?
2. $\operatorname{Hom}_{\mathbb{Z}}(-, \mathbb{Q})$ funktörünü $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dizisine uygulayın. Sonuç tam mı?
3. $p: \mathbb{Z} \to \mathbb{Z}/4$ indirgeme dönüşümü olsun. $p_*: \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/4)$ dönüşümünün örten olmadığını gösterin.
:::
