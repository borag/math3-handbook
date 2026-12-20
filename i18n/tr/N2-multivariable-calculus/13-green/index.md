---
title: Green teoremi
source: content/N2-multivariable-calculus/13-green/index.md
source_hash: "263f91a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Analizin temel teoremi $\int_a^b f'(x) \, dx = f(b) - f(a)$ eşitliğini söyler. Bir türevin bir aralık üzerindeki integrali, yalnızca fonksiyonun aralığın sınırını oluşturan iki uç noktadaki değerlerine bağlıdır. Green teoremi aynı önermenin bir boyut yukarıdaki hâlidir. Kısmi türevlerden oluşan bir birleşimin düzlemdeki bir bölge üzerindeki çift katlı integrali, yalnızca vektör alanının bölgenin sınır eğrisi üzerindeki değerlerine bağlıdır:
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$

@fig:green-circulation-cells içindeki resim fikri gösteriyor. Bölgeyi küçük karelere bölün ve her karenin çevresini saat yönünün tersinde dolaşın. Her iç kenar iki kez, her yönde bir kez kullanılır, bu yüzden katkıları birbirini götürür. Yalnızca bölgenin sınırındaki kenarlar kalır. Her küçük kare için çevresindeki eğrisel integral, alanı ile merkezindeki $\partial Q / \partial x - \partial P / \partial y$ sayısının çarpımına yakındır ve bu terimlerin toplamı çift katlı integralin bir Riemann toplamıdır.

::: figure fig:green-circulation-cells {fig=n2-circulation-cells width=0.8}
Kenarı $1/2$ olan bir ızgaranın karelerine bölünmüş bir bölge. Her kare, saat yönünün tersinde dönen küçük bir ok çemberi taşır. İki karenin paylaştığı bir kenarda iki ok zıt yönleri gösterir ve eğrisel integralleri birbirini götürür. Kalın eğri, karelerin birleşiminin sınırıdır ve geriye kalan oklarla birlikte çizilmiştir.
:::

Teoremi önce bir dikdörtgen için ispatlarız. Bu durumda teorem Fubini teoreminden ve analizin temel teoreminden çıkar. Sonra Bölüm 10'daki, her iki yönde de iki grafikle sınırlanan bölgeler için ve sonlu sayıda böyle parçaya kesebildiğimiz bölgeler için ispatlarız. Buna dairesel halka gibi delikli bölgeler de dahildir. Parçalı $C^1$ basit kapalı bir eğriyle sınırlanan bir bölge için genel teorem Jordan eğri teoremine ihtiyaç duyar ve biz onu ispatsız ifade ederiz. Sonra teoremi, eğrisel integrallerle alan hesaplamak için kullanırız. Planimetre ve çokgenler için ayakkabı bağı formülü böyle çalışır. En sonda teoremi ikinci kez, bir vektör alanının bir eğriden geçen akısı hakkında bir önerme olarak okuruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Green teoremini ifade etmek ve bir bölgenin sınırını yönlendirmek, bölge delikli olduğunda da;
- teoremi bir dikdörtgen için ve bir temel bölge için ispatlamak ve iç kenarların neden birbirini götürdüğünü açıklamak;
- teoremi iki yönde de kullanmak: eğrisel integralleri çift katlı integrallerle, çift katlı integralleri de eğrisel integrallerle hesaplamak;
- bir bölgenin alanını bir eğrisel integralle, bir çokgenin alanını ayakkabı bağı formülüyle hesaplamak;
- bir vektör alanının bir eğri çevresindeki dolaşımını ve eğriden geçen akısını hesaplamak ve bunları skaler rotasyonel ve diverjansla ilişkilendirmek.

## Ön koşullar

N1'den analizin temel teoremini ve değişken değiştirme kuralını (@thm:ftc-second, @thm:substitution) bilmeniz gerekir. Bölüm 4'ten kısmi türevleri (@def:partial-derivative) bilmeniz gerekir.

Bölüm 10'dan bir kutu ve bir bölge üzerindeki çift katlı integrali, her ikisi için Fubini teoremini ve integralin toplamsallığını (@def:riemann-integral-box, @def:integral-over-region, @thm:fubini-box, @thm:fubini-region, @prop:volume-additive) bilmeniz gerekir. Bölüm 12'den vektör alanlarını ve bunların parçalı $C^1$ eğriler boyunca eğrisel integrallerini (@def:vector-field, @def:line-integral-vector), yeniden parametrizasyonun ve yön değiştirmenin etkisini (@thm:line-integral-reparametrization) ve dolanım sayısını (@def:winding-number) bilmeniz gerekir.
