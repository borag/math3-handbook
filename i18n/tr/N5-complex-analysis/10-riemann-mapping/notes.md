---
title: Notlar
source: content/N5-complex-analysis/10-riemann-mapping/notes.md
source_hash: "731e9731"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann, dönüşüm teoremini 1851 tarihli doktora tezinde ifade etti [@riemann1851]. İspatında dönüşümü bir sınır değer probleminin çözümünden buldu. Bu çözümün varlığını ise Dirichlet integrali için bir minimum ilkesinden aldı. Weierstrass, bir minimuma ulaşılmayabileceğini söyleyerek itiraz etti. Elli yıl boyunca teorem yalnızca özel bölgeler için ispatlandı, örneğin sınırı pürüzsüz ya da çokgen olan bölgeler için.

William Fogg Osgood, 1900'de keyfî bir basit bağlantılı bölge için ilk ispatı verdi [@osgood1900]. Bölgenin Green fonksiyonunu, bölgeyi çokgensel bölgelerle tüketerek kurdu. Paul Koebe ve Henri Poincaré 1907'de, dönüşüm teoremini özel bir durum olarak içeren uniformizasyon teoremini ispatladı [@koebe1907]. Koebe 1912'de, dönüşümü art arda karekökler ve disk dönüşümleriyle kuran bir yöntemi anlattı [@koebe1912]. Bu, @alg:rmt-koebe içindeki yinelemedir.

Paul Montel, 1907 tarihli tezinde, holomorf fonksiyonların yerel sınırlı bir dizisinin yerel düzgün yakınsayan bir alt dizisi olduğunu ispatladı [@montel1907]. Lipót Fejér ve Frigyes Riesz, bu kompaktlığın dönüşümü doğrudan bir ekstremal problemin çözümü olarak verdiğini gördü. Tibor Radó onların ispatını 1923'te yayımladı [@rado1923]; @sec:rmt-proof kısmında bu ispat izleniyor ve son adım için Koebe'nin karekök dönüşümü kullanılıyor. Constantin Carathéodory 1913'te, bir Jordan bölgesinin dönüşümünün kapanışlar arasında bir homeomorfizmaya genişletilebildiğini ispatladı [@caratheodory1913].

Koebe, diskin normalleştirilmiş yalınkat bir dönüşümünün görüntüsünün, $0$ merkezli ve yarıçapı sabit bir disk içerdiğini ispatladı. Ludwig Bieberbach 1916'da, @exr:rmt-quarter içindeki $|a_2| \le 2$ sınırından en iyi yarıçapı $\frac14$ olarak buldu [@bieberbach1916]. Aynı makalede, uç durum Koebe fonksiyonu olmak üzere, her $n$ için $|a_n| \le n$ olup olmadığını sordu. Louis de Branges bunu 1985'te ispatladı [@debranges1985].

William Thurston 1985'te, Riemann dönüşümünü çember paketlemeleri arasındaki dönüşümlerle yaklaşık olarak bulmayı önerdi. Burt Rodin ve Dennis Sullivan bu yöntemin yakınsadığını ispatladı [@rodinsullivan1987]. Jeremy Gray, teoremin Riemann'dan Fejér ve Riesz'in ispatına kadar olan tarihini anlatır [@gray1994].

## Buradan nereye

Bölüm 9, birçok bölge çifti arasında açık dönüşümler verdi. Bu bölüm ise $\mathbb{C}$ dışındaki bütün basit bağlantılı bölgeler için bir dönüşümün var olduğunu gösterir. Bölüm 11, tam fonksiyon dizileri için Montel teoremini ve @exr:rmt-vitali alıştırmasını kullanır. Uniformizasyon teoremi dönüşüm teoremini Riemann yüzeylerine genişletir: her basit bağlantılı Riemann yüzeyi küreye, düzleme ya da diske konform denktir.

## Başka kitaplar

[@ahlfors1979, Bölüm 5 ve 6], Bölüm 5'te normal aileleri ele alır ve Bölüm 6'da dönüşüm teoremini ekstremal yöntemle ispatlar ve çokgenleri dönüştürür. [@steinshakarchi2003, Bölüm 8], Montel teoremini ve dönüşüm teoremini ispatlar, çokgenleri de Schwarz-Christoffel integraliyle dönüştürür.

Mathlib'de [@mathlib2026], yerel düzgün yakınsaklık `TendstoLocallyUniformlyOn` ile gösterilir ve `TendstoLocallyUniformlyOn.differentiableOn`, holomorf fonksiyonların limitinin holomorf olduğunu söyler. Arzelà-Ascoli teoremi `BoundedContinuousFunction.arzela_ascoli` olarak geçer, @exr:rmt-lean alıştırmasındaki gibi. Schwarz lemması `Complex.dist_le_div_mul_dist_of_mapsTo_ball` olarak geçer. `Mathlib/Analysis/Complex/RiemannMapping.lean` dosyası, dönüşüm teoreminin ispatının ilk adımlarını dosya dışından kullanılamayan (private) lemmalar olarak içerir. Montel teoremi, dönüşüm teoremi, Carathéodory teoremi ve çeyrek teoremi henüz Mathlib'de yoktur.

## Bağlantılar

N3, Bölüm 10, Montel teoreminde kullanılan Arzelà-Ascoli teoremini ispatlar. N2, Bölüm 13, @thm:rmt-caratheodory içinde kullanılan Jordan eğri teoremini ifade eder; G5, Kısım 7.6 onu ispatlar. G1, topolojide basit bağlantılı uzayları ele alır. G6, Riemann yüzeylerini ve uniformizasyon teoremini ele alır. N7, $H(U)$ uzayını bir Fréchet uzayı olarak, yani @eq:rmt-metric gibi bir metriğe sahip tam bir metrik uzay olarak ele alır.
