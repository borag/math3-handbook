---
title: Stokes ve Gauss teoremleri
source: content/N2-multivariable-calculus/15-stokes-gauss/index.md
source_hash: "bde3ce08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 13'teki Green teoreminin iki biçimi vardır. İlk biçimde, bir düzlem alanının bir bölgenin sınırı boyunca dolaşımı, skaler rotasyonelin bölge üzerindeki integraline eşittir. İkinci biçimde, vektör alanının sınırdan geçen akısı, diverjansın integraline eşittir. Bu bölüm her iki biçimi de uzaya taşır.

İlk biçim Stokes teoremi olur. Uzaydaki bir $S$ yüzeyinin bir kenarı vardır: $\partial S$ kapalı eğrisi. Teorem, bir $\mathbf{F}$ alanının $\partial S$ boyunca dolaşımının, yeni bir alanın, yani $\mathbf{F}$'nin rotasyonelinin, $S$ içinden geçen akısına eşit olduğunu söyler:
$$ \oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} = \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} . $$
Sol taraf yalnızca kenara bağlıdır. Bu yüzden @fig:sg-same-boundary içindeki yarım küre ve düz disk gibi, kenarı aynı olan bütün yüzeylerin $\operatorname{curl} \mathbf{F}$ akısı aynıdır.

::: figure fig:sg-same-boundary {fig=n2-stokes-same-boundary width=0.7}
Sınırı aynı çember olan iki yüzey: birim kürenin üst yarısı ve $xy$-düzlemindeki birim disk. İkisinin de birkaç noktada çizilmiş yukarı yönlü normali vardır ve çember yukarıdan bakıldığında saat yönünün tersine döner. Stokes teoremine göre, bir rotasyonelin yarım küreden akısı diskten akısına eşittir.
:::

İkinci biçim Gauss teoremi olur ve buna diverjans teoremi de denir. Bir $E$ cisminin sınırı, kapalı bir $\partial E$ yüzeyidir. Teorem, $\mathbf{F}$'nin $E$'den dışarı akısının, diverjansın $E$ üzerindeki üç katlı integraline eşit olduğunu söyler:
$$ \iint_{\partial E} \mathbf{F} \cdot d\mathbf{S} = \iiint_E \operatorname{div} \mathbf{F} \, dV . $$
Bu teorem Bölüm 14'teki sayıları açıklar: ters kare alanının (uzaklığın karesiyle ters orantılı alanın) $4\pi$ akısını ve birim küpten dışarı çıkan 3 akısını.

Stokes teoremini, bir dikdörtgen üzerinde tek bir dönüşümle verilen bir yüzey için, Green teoreminden ve zincir kuralından ispatlarız. Gauss teoremini bir kutu için ve iki grafik arasındaki bir cisim için, Fubini teoreminden ispatlarız. Çok sayıda parçadan oluşan yüzeyler ve cisimler için genel biçimleri, varsayımlarıyla birlikte ifade ederiz. Tam ispatları G4 cildindeki manifold dilini gerektirir. Sonra teoremleri fizikte kullanırız: elektrik alanı için Gauss yasasında ve kütlenin ve ısının korunduğunu söyleyen denklemlerde.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- uzaydaki bir alanın rotasyonelini ve diverjansını hesaplamak ve bunları bir dolaşım yoğunluğu ve bir kaynak yoğunluğu olarak açıklamak;
- bir dikdörtgen üzerindeki yüzey yaması için Stokes teoremini ifade etmek ve ispatlamak, bir yüzeyin sınırını yönlendirmek;
- bir eğrisel integrali bir akıyla, ya da bir yüzeyi aynı kenarlı daha kolay bir yüzeyle değiştirmek için Stokes teoremini kullanmak;
- Gauss teoremini bir kutu için ve bir temel cisim için ifade etmek ve ispatlamak, akıları hesaplamak için kullanmak;
- elektrik alanı için Gauss yasasını, süreklilik denklemini ve ısı denklemini türetmek;
- $\operatorname{curl} \nabla f = \mathbf{0}$ ve $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ olduğunu ispatlamak ve diverjansı olmayan bir alan için vektör potansiyeli bulmak.

## Ön koşullar

Bölüm 4'ten kısmi türevleri ve gradyanı (@def:partial-derivative, @def:gradient), Bölüm 5'ten zincir kuralını (@thm:chain-rule-rn) bilmeniz gerekir. Bölüm 6'dan karışık kısmi türevler için Schwarz teoremini ve Laplace operatörünü (@thm:schwarz, @def:harmonic) bilmeniz gerekir. Bölüm 10'dan kutular üzerinde ve grafikler arasındaki cisimler üzerinde Fubini teoremini (@thm:fubini-box, @thm:fubini-region) bilmeniz gerekir.

Bölüm 12'den eğrisel integralleri ve gradyan alanlarını (@def:line-integral-vector, @thm:gradient-theorem, @thm:poincare-lemma) bilmeniz gerekir. Bölüm 13'ten Green teoremini (@thm:green-rectangle, @thm:green-general, @prop:green-flux-form) bilmeniz gerekir. Bölüm 14'ten yüzey yamalarını, yönlendirmeleri ve akı integrallerini (@def:regular-surface-patch, @def:orientation-surface, @def:flux-integral) bilmeniz gerekir.
