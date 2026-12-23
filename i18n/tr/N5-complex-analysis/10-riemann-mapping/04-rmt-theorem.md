---
title: Riemann dönüşüm teoremi
source: content/N5-complex-analysis/10-riemann-mapping/04-rmt-theorem.md
source_hash: "35b00841"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Riemann teoremi 1851 tarihli doktora tezinde ifade etti ve sonradan bir boşluğu olduğu anlaşılan bir akıl yürütmeyle ispatladı. Bu kısım teoremi ifade eder, teklik kısmını ispatlar ve sonuçlarını çıkarır. Varlık ispatı bir sonraki kısımdadır.

## İfade

::: theorem thm:rmt-riemann-mapping (Riemann dönüşüm teoremi) {lean="none: rests on prop:rmt-extremal and prop:rmt-onto"}
$U \ne \mathbb{C}$ basit bağlantılı bir bölge olsun ve $a \in U$ olsun. O zaman $f(a) = 0$ ve $f'(a) > 0$ koşullarını sağlayan, $U$'yu $\mathbb{D}$ üzerine gönderen tek bir konform $f$ dönüşümü vardır.
:::

@thm:rmt-riemann-mapping ile verilen teoreme **Riemann dönüşüm teoremi** (Riemann mapping theorem), $f$ dönüşümüne de $U$'nun taban noktası $a$ olan *Riemann dönüşümü* (Riemann map) denir. $f(a) = 0$ ve $f'(a) > 0$ koşulları dönüşümü normalleştirir. Bu koşullar olmazsa başka dönüşümler de vardır: $f$ böyle bir dönüşümse, diskin her $T$ otomorfizması için $T \circ f$ de bir dönüşümdür. $f'(a)$ sayısı, $U$'nun $a$ noktasından ne kadar büyük görüldüğünü ölçer. Bu sayının tersi $1/f'(a)$, $U$'nun $a$ noktasındaki *konform yarıçapı*dır (conformal radius): $D(a, R)$ diski için dönüşüm $(z - a)/R$'dir ve konform yarıçap $R$'dir.

$U \ne \mathbb{C}$ varsayımı gereklidir. Bir $f \colon \mathbb{C} \to \mathbb{D}$ konform dönüşümü sınırlı bir tam fonksiyon olurdu. Liouville teoremi (@thm:cif-liouville) gereğince bu bir sabit olurdu ve sabit fonksiyon birebir değildir.

## Teklik

::: theorem thm:rmt-uniqueness (Normalleştirilmiş dönüşümün tekliği)
$f_1$ ve $f_2$, bir $U$ bölgesini $\mathbb{D}$ üzerine gönderen konform dönüşümler olsun ve $f_1(a) = f_2(a) = 0$, $f_1'(a) > 0$, $f_2'(a) > 0$ olsun. O zaman $f_1 = f_2$.
:::

::: proof
$T = f_2 \circ f_1^{-1}$ dönüşümü, $\mathbb{D}$'yi $\mathbb{D}$ üzerine gönderen ve $T(0) = 0$ olan bir konform dönüşümdür. @thm:conf-disc-automorphisms gereğince bu bir dönmedir, $T(w) = e^{i\theta} w$. Zincir kuralından ve @prop:conf-inverse önermesinden,
$$ e^{i\theta} = T'(0) = \frac{f_2'(a)}{f_1'(a)} > 0 , $$
olur. Bu yüzden $e^{i\theta} = 1$ ve $f_2 = T \circ f_1 = f_1$ bulunur.
:::

::: lean thm:rmt-uniqueness
:::

## Sonuçlar

Teorem, basit bağlantılı bölgeleri sınıflara ayırır. Konform denklik bir denklik bağıntısıdır (@def:conf-equivalent, @prop:conf-inverse). Teorem, $\mathbb{C}$ dışındaki her basit bağlantılı bölgeyi $\mathbb{D}$'nin sınıfına koyar.

::: corollary cor:rmt-two-classes (İki sınıf) {lean="none: rests on thm:rmt-riemann-mapping"}
$\mathbb{C}$ dışındaki herhangi iki basit bağlantılı bölge konform denktir. Konform denklik farkıyla tam iki basit bağlantılı bölge vardır: $\mathbb{C}$ ve $\mathbb{D}$.
:::

::: proof
$U$ ve $V$ basit bağlantılı ve $\mathbb{C}$'den farklı olsun. $f$ ve $g$, bunları $\mathbb{D}$ üzerine gönderen konform dönüşümler olsun. O zaman $g^{-1} \circ f$, $U$'yu $V$ üzerine gönderen bir konform dönüşümdür. $\mathbb{C}$ bölgesi, yukarıdaki gibi Liouville teoremi gereğince $\mathbb{D}$'ye denk değildir.
:::

Topoloji iki sınıf arasındaki farkı görmez: $z \mapsto \frac{z}{1 + |z|}$ dönüşümü $\mathbb{C}$'yi $\mathbb{D}$ üzerine gönderen bir homeomorfizmadır. Fark analitiktir. $U \ne \mathbb{C}$ basit bağlantılı bir bölge olmak üzere, $U$'nun otomorfizmaları, $T$ diskin bir otomorfizması olmak üzere $f^{-1} \circ T \circ f$ dönüşümleridir. Bu yüzden bütün bu bölgeler için aynı yapıda bir grup oluştururlar (@exr:rmt-automorphisms).

Birçok bölge için dönüşüm açıkça yazılabilir. Bölüm 9'da üst yarı düzlem için Cayley dönüşümü, şeritler için üstel fonksiyon ve sektörler için kuvvetler vardır. Bunlar, $\varphi_a(z) = \frac{z - a}{1 - \bar a z}$ dönüşümleriyle (@prop:conf-phi) birleşerek normalleştirilmiş dönüşümleri verir.

::: example ex:rmt-slit-disc (Yarıklı disk)
@fig:rmt-opening içindeki gibi $U = \mathbb{D} \setminus (-1, 0]$ olsun. Esas karekök $U$'yu sağ yarım disk üzerine gönderir ve $u = i \sqrt z$ onu $\{ |u| < 1 , \ \operatorname{Im} u > 0 \}$ üst yarım diskine çevirir. $u \mapsto \frac{1 + u}{1 - u}$ Möbius dönüşümü $(-1, 1)$ doğru parçasını pozitif eksene, üst yarım çemberi pozitif sanal eksene gönderir. Böylece üst yarım diski birinci çeyrek düzlem üzerine gönderir. Kare alma bu çeyrek düzlemi üst yarı düzlem $\mathbb{H}$ üzerine gönderir ve Cayley dönüşümü $\mathbb{H}$'yi $\mathbb{D}$ üzerine gönderir. Bileşke
$$ g(z) = \frac{v - i}{v + i} , \qquad v = \Big( \frac{1 + i\sqrt z}{1 - i\sqrt z} \Big)^2 , $$ {#eq:rmt-slit-disc}
$U$'yu $\mathbb{D}$ üzerine gönderen bir konform dönüşümdür. $a = 1/2$ noktasında normalleştirmek için $f = e^{i\theta} \varphi_{g(a)} \circ g$ alın ve $\theta$'yı $f'(a) > 0$ olacak şekilde seçin.
:::

Teorem, hiçbir formülün bilinmediği bölgeleri de kapsar; örneğin çok kenarlı bir çokgenin içini ya da köşeleri yoğun bir küme oluşturan bir eğrinin içini. Bunlar için dönüşüm hesaplanmalıdır; @sec:rmt-computing kısmında bunun bir yolu gösteriliyor.

::: check chk:rmt-theorem
Üst yarı düzlem $\mathbb{H}$'nin taban noktası $i$ olan Riemann dönüşümünü ve $i$ noktasındaki konform yarıçapını bulun.
:::
