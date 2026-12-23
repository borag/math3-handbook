---
title: "Killing alanları"
source: content/G8-riemannian-geometry/12-bochner-method/05-boch-killing.md
source_hash: "0f9963c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Harmonik formlar için eğrilik $+$ işaretiyle girer. Killing alanları için $-$ işaretiyle girer ve yöntem $\operatorname{Ric} \le 0$ için işler.

## Formül

::: lemma lem:boch-killing (Bir Killing alanının kaba Laplasyeni)
Bir $X$ [[killing-field|Killing alanı]] $\operatorname{div} X = 0$'ı ve şunları sağlar:
$$ \nabla^*\nabla X = \operatorname{Ric}(X) , \qquad \tfrac12 \Delta|X|^2 = |\nabla X|^2 - \operatorname{Ric}(X, X) . $$ {#eq:boch-killing}
:::

::: proof
@prop:lcc-killing gereğince $v \mapsto \nabla_v X$ dönüşümü her noktada çarpık simetriktir, dolayısıyla izi $0$'dır. $p$'de paralel olan bir çatı alın. $\langle \nabla_{e_i} X, e_j \rangle = -\langle \nabla_{e_j} X, e_i \rangle$ eşitliğinin $e_i$ yönünde türevini alın ve @eq:boch-commute eşitliğini kullanın:
$$ \langle \nabla^2_{ii} X, e_j \rangle = -\langle \nabla^2_{ij} X, e_i \rangle = -\langle \nabla^2_{ji} X, e_i \rangle - \langle R(e_i, e_j) X, e_i \rangle . $$
$i$ üzerinden toplayın. Sol taraf $-\langle \nabla^*\nabla X, e_j \rangle$ verir. Sağdaki birinci toplam $-e_j(\operatorname{div} X) = 0$, ikincisi ise $-\operatorname{Ric}(e_j, X)$'tir. Son formül @eq:boch-rough eşitliğidir.
:::

$S^2$ üzerinde $X = \partial_\theta$ dönme alanı için $|X|^2 = \sin^2\varphi = 1 - z^2$'dir. $\nabla X$ kutupta $90°$ dönme olduğundan orada $X = 0$ ve $|\nabla X|^2 = 2$'dir. Ayrıca $\frac12 \Delta(1 - z^2) = -|\nabla z|^2 - z \Delta z = 3z^2 - 1$'dir ve bu, kutupta $2$'dir. Demek ki işaretler doğrudur.

::: proposition prop:boch-killing-number (Killing alanlarının sayısı)
$M$ bağlantılı olsun. Bir $X$ Killing alanını, tek bir $p$ noktasındaki $X_p$ ve $(\nabla X)_p$ belirler. Demek ki $M$'nin Killing alanları, boyutu en çok $n + \frac12 n(n-1) = \frac12 n(n+1)$ olan bir uzay oluşturur.
:::

::: proof
$X_p = 0$ ve $(\nabla X)_p = 0$ olsun. $p$'den çıkan bir $\gamma$ jeodeziği boyunca $X$ alanı, $J(0) = 0$ ve $J'(0) = \nabla_{\gamma'(0)} X = 0$ olan bir Jacobi alanıdır (@prop:jac-killing). Demek ki $\gamma$ boyunca $X = 0$ ve $p$'nin yakınında $X = 0$'dır. Dolayısıyla $X$ ve $\nabla X$'in $0$ olduğu noktaların kümesi açıktır. Kapalıdır da ve $M$ bağlantılıdır. Demek ki $X = 0$'dır. $(X_p, (\nabla X)_p)$ çifti, $T_pM$ ile $T_pM$'nin çarpık simetrik dönüşümlerinin uzayının çarpımındadır.
:::

$S^n$'nin dönmeleri $\frac12 n(n+1)$ tane bağımsız Killing alanı verir. Demek ki sınıra ulaşılır.

## Pozitif olmayan Ricci eğriliği

::: theorem thm:boch-killing (Killing alanları için Bochner teoremi)
$M$, $\operatorname{Ric} \le 0$ olan kompakt ve bağlantılı bir Riemann manifoldu olsun.

1. Her Killing alanı paraleldir. Demek ki Killing alanları, boyutu en çok $n$ olan bir uzay oluşturur.
2. Bir noktada bütün $v \ne 0$'lar için $\operatorname{Ric}(v, v) < 0$ ise biricik Killing alanı $0$'dır.
3. Madde 2'deki durumda $\operatorname{Iso}(M)$ izometri grubu sonludur.
:::

::: proof
1. @eq:boch-killing eşitliğinin integrali şudur:
$$ \int_M |\nabla X|^2 \, dV_g = \int_M \operatorname{Ric}(X, X) \, dV_g \le 0 . $$ {#eq:boch-killing-integral}
Demek ki $\nabla X = 0$'dır. Paralel bir alan, tek bir noktadaki değerinden bilinir.

2. Madde 1 gereğince $|X|$ uzunluğu sabittir ve @eq:boch-killing-integral eşitliğinin iki tarafı da $0$'dır. Demek ki her yerde $\operatorname{Ric}(X, X) = 0$ ve verilen noktada $X_p = 0$'dır.

3. Kısım 6.8'in ispatsız ifade ettiği olguyu kullanıyoruz: $\operatorname{Iso}(M)$, $M$ üzerinde pürüzsüz olarak etki eden bir Lie grubudur. Onun tek parametreli bir alt grubu, $M$ üzerindeki bir $X$ alanının akışıdır. Bu akış izometrilerden oluşur, dolayısıyla $X$ bir Killing alanıdır ve madde 2 gereğince $X = 0$'dır. Demek ki $\operatorname{Iso}(M)$'nin, aşikâr olanın dışında tek parametreli alt grubu yoktur ve boyutu $0$'dır. @prop:hori-isometry-compact gereğince kompakttır. Kompakt ve ayrık bir uzay sonludur.
:::

@fig:boch-killing içindeki resme bakın.

::: figure fig:boch-killing {fig=g8-boch-killing width=1.0}
Killing alanlarının akış çizgileri. (a) Kürenin Killing alanları $3$ boyutlu bir uzay oluşturur. Burada bir dönme görülüyor. İki sıfırı vardır ve uzunluğu değişir. (b) Bir dönel simit için boyut $1$'dir. Uzunluk yine değişir. (c) Düz simit için boyut $2$'dir. Bütün Killing alanları paraleldir ve uzunlukları sabittir.
:::

::: example ex:boch-killing (Dört yüzey)
- $S^2$ üzerinde Killing alanları dönme alanlarıdır (@thm:tlie-killing-sphere). Her birinin bir sıfırı vardır, dolayısıyla $0$ dışında hiçbiri paralel değildir. Burada $\operatorname{Ric} > 0$'dır.
- Bir dönel simidin Killing alanları $c \, \partial_u$ alanlarıdır (@ex:tlie-killing-tori). Bunlar paralel değildir. Bu bir çelişki değildir, çünkü dış yarı üzerinde $K$ pozitiftir.
- Düz simit üzerinde, teoremin söylediği gibi, paraleldirler.
- $K < 0$ olan kompakt ve bağlantılı bir $\Sigma$ yüzeyinin $0$ dışında Killing alanı yoktur ve $\operatorname{Iso}(\Sigma)$ sonludur. Bu, hiperbolik bir metrikle, $\ge 2$ olan her cins için (@cor:scc-genus) ve $K < 0$ olan başka her metrik için geçerlidir.
:::

Sonlu grup büyük olabilir ve metriğe bağlıdır. $\operatorname{Ric} < 0$ olan bir manifoldun yine de birçok yerel izometrisi olabilir: $\mathbb{H}^n$'nin Killing alanları $S^n$'ninkiler kadar çoktur. Bunlar kompakt bir bölüm uzayına inmez.

::: check chk:boch-killing
1. $\operatorname{Ric} \le 0$ olan ve bir $X \ne 0$ Killing alanı bulunan kompakt ve bağlantılı bir $M$ için $\chi(M) = 0$ olduğunu gösterin. Sıfırı olmayan bir alanın $\chi(M) = 0$ verdiğini kullanabilirsiniz.
2. $M = \mathbb{H}^n$ için ispatın hangi adımı geçersizdir?
3. Çember, $\Sigma_2$ üzerinde bir metriğin izometrileriyle, elemanlarının en az biri birim dönüşümden farklı etki edecek biçimde etki edebilir mi?
:::
