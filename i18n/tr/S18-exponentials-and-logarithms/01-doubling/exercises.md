---
title: Alıştırmalar
source: content/S18-exponentials-and-logarithms/01-doubling/exercises.md
source_hash: "b988e648"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dbl-squares {level=1}
Bu bölümdeki satranç tahtasında 5. karede, 12. karede ve 20. karede kaç pirinç tanesi var? 1. kareden 20. kareye kadar olan karelerde toplam kaç tane var?
:::

::: exercise exr:dbl-tables {level=1}
Hangi diziler sabit bir çarpanla büyüyor ya da azalıyor? Bunların her biri için başlangıç değerini, çarpanı ve $Q_n = a \cdot b^n$ kuralını yazın.

(a) 2, 10, 50, 250 (b) 64, 48, 36, 27 (c) 1, 4, 9, 16 (d) 10, 7, 4, 1
:::

::: exercise exr:dbl-factors {level=1}
Her değişimin çarpanını yazın ve bunun bir büyüme mi yoksa bir azalma mı olduğunu söyleyin.

(a) $\%12$ artış (b) $\%12$ azalış (c) $\%200$ artış (d) $\%2.5$ azalış
:::

::: exercise exr:dbl-values {level=1}
$P_n = 3 \cdot 2^n$ ve $R_n = 50 \cdot 0.8^n$ olsun. $P_0$, $P_4$ ve $P_{10}$ değerlerini, ayrıca $R_0$, $R_1$ ve $R_3$ değerlerini hesaplayın.
:::

::: exercise exr:dbl-past {level=1}
Bir nicelik, yıl cinsinden $t$ zamanında $Q(t) = 48 \cdot 2^t$ olsun ve $t = 0$ şimdi olsun. $Q(-1)$, $Q(-3)$ ve $Q(-4)$ değerlerini hesaplayın. Bu sayılar ne anlama geliyor?
:::

::: exercise exr:dbl-fold-metre {level=1}
Bir kâğıt 0.1 mm kalınlığındadır. 7 katlamadan sonra yığın ne kadar kalın olur? Yığın kaç katlamadan sonra ilk kez 1 m'den kalın olur?
:::

::: exercise exr:dbl-half-sum {level=2}
Her $n \ge 1$ doğal sayısı için $\frac12 + \frac14 + \dots + \frac{1}{2^n} = 1 - \frac{1}{2^n}$ olduğunu ispatlayın. @prop:dbl-sum önermesinin ispatındaki yöntemi kullanın ya da doğrudan @prop:dbl-sum önermesini kullanın.
:::

::: exercise exr:dbl-triple-sum {level=2}
(a) $1 + 3 + 9 + \dots + 3^{n-1} = \frac{3^n - 1}{2}$ olduğunu ispatlayın.

(b) $b \ne 1$ olsun. $1 + b + b^2 + \dots + b^{n-1} = \frac{b^n - 1}{b - 1}$ olduğunu ispatlayın.
:::

::: exercise exr:dbl-two-values {level=2}
Bir nicelik sabit bir çarpanla büyüyor. 2 adım sonra 18, 5 adım sonra 486 oluyor. Çarpanı ve başlangıç değerini bulun.
:::

::: exercise exr:dbl-offers {level=2}
İki iş, ilk yıl ayda 40 000 lira ödüyor. A işi her yıl aylık ücrete 2000 lira ekliyor. B işi her yıl $\%4$ ekliyor. Her iş için $n + 1$. yıldaki aylık ücreti yazın. B işi hangi yılda ilk kez daha fazla ödüyor? Hesap makinesi kullanın.
:::

::: exercise exr:dbl-up-down {level=2}
Bir fiyat $\%10$ artıyor, sonra $\%10$ azalıyor. İkinci bir fiyat $\%10$ azalıyor, sonra $\%10$ artıyor. İki son fiyatı başlangıç fiyatlarıyla karşılaştırın. Sonra $0 < p < 100$ için $\%p$ artışı $\%p$ azalışın izlediği durumda sonucun her zaman başlangıcın altında kaldığını ispatlayın.
:::

::: exercise exr:dbl-bernoulli-two {level=2}
$r \ge 0$ olsun. Her $n \ge 0$ doğal sayısı için $(1 + r)^n \ge 1 + nr + \frac{n(n - 1)}{2} r^2$ olduğunu ispatlayın. @prop:dbl-bernoulli ispatındaki gibi $n$'den $n + 1$'e geçin.
:::

::: exercise exr:dbl-medicine-tenth {level=2}
Vücut, @ex:dbl-medicine örneğindeki gibi her saat bir ilacın $\%30$'unu atıyor. Kaç tam saat sonra dozun onda birinden azı kalır? Cevap dozun büyüklüğüne bağlı mı?
:::

::: exercise exr:dbl-century {level=2}
Bir ülkenin nüfusu her 25 yılda iki katına çıkıyor. 1900 yılında 1 milyon kişi vardı. Nüfus bir yüzyılda hangi çarpanla büyür? Kural geçerli olsaydı 2000 yılında ve 1850 yılında kaç kişi olurdu?
:::

::: exercise exr:dbl-rows {level=3}
(a) Satranç tahtasının $k$. satırının, yani $8k - 7$ ile $8k$ arasındaki karelerin, $255 \cdot 2^{8(k - 1)}$ tane içerdiğini gösterin.

(b) Son satırın tahtadaki bütün pirincin $\%99$'undan fazlasını içerdiğini gösterin.
:::

::: exercise exr:dbl-hanoi {level=3}
Hanoi kuleleri bulmacasında üç çubuk ve farklı büyüklükte $n$ disk vardır. Başlangıçta bütün diskler birinci çubuktadır ve en büyüğü en alttadır. Bir hamle, bir çubuğun en üstteki diskini başka bir çubuğa taşır ve bir disk hiçbir zaman daha küçük bir diskin üstüne konamaz. Amaç bütün diskleri üçüncü çubuğa taşımaktır. En az hamle sayısına $M_n$ deyin. $M_{n+1} = 2M_n + 1$ olduğunu gösterin ve $M_n = 2^n - 1$ sonucunu çıkarın.
:::

::: exercise exr:dbl-equality {level=3}
Hangi $r \ge -1$ sayıları ve $n \ge 0$ doğal sayıları için Bernoulli eşitsizliği bir eşitliktir, yani $(1 + r)^n = 1 + nr$ olur? ($n = 0$ ise $r \ne -1$ olsun.) Cevabınızı ispatlayın.
:::

::: exercise exr:dbl-slow-factor {level=3}
@prop:dbl-wins önermesini kullanarak $1.01^n > 1000n$ olacak biçimde pozitif bir $n$ doğal sayısı verin. Bir bilgisayar, $n \ge 1$ için böyle ilk $n$'nin 1424 olduğunu bulur. Sizin $n$ sayınız neden bundan çok daha büyük?
:::

::: exercise exr:dbl-squaring {level=3 source=biruni1879}
Yaklaşık 1000 yılında el-Biruni, satranç tahtasındaki pirinci kare alarak hesapladı. 2. karede $2$ tane vardır ve kare almak sırasıyla 3. karedeki, sonra 5. karedeki, sonra 9. karedeki sayıyı verir.

(a) $k$. karedeki sayının karesini almanın neden $2k - 1$. karedeki sayıyı verdiğini açıklayın.

(b) Kare alma zinciri hangi karelere ulaşır? Kaç kare alma $2^{64}$ sayısını ve böylece $2^{64} - 1$ toplamını verir?

(c) Tekrarlı ikiye katlama $2^{63}$ sayısına ulaşmak için 63 çarpma ister. $2^{63} = 2^{32} \cdot 2^{16} \cdot 2^{8} \cdot 2^{4} \cdot 2^{2} \cdot 2^{1}$ için kare alma yöntemi kaç çarpma ister?
:::

## Konuşalım

1. Haberlerde, bir şey hızlı büyüdüğünde sık sık onun “katlanarak arttığı” söylenir. Hızlı büyüme, üstel büyüme ile aynı şey midir? Hızlı büyüyen ama sabit bir çarpanla büyümeyen bir nicelik ve sabit bir çarpanla büyüyen ama başta yavaş kalan bir nicelik bulun.
2. Nilüferler bir gölü kaplıyor. Alanları her gün iki katına çıkıyor ve 30. günde gölün tamamını kaplıyorlar. Gölün yarısını hangi gün kaplamışlardı? Dörtte birini? Bu hikâye insanları neden şaşırtır?
3. Proje: bir kâğıdı elinizden geldiğince çok katlayın ve her katlamadan sonra kalınlığı cetvelle ölçün. Sayılarınızı $0.1 \cdot 2^n$ mm ile karşılaştırın. Katlama neden durur?
4. Hayatınızda yaklaşık olarak sabit bir çarpanla azalan bir nicelik bulun: bir fincan çayın sıcaklığı ile oda sıcaklığı arasındaki fark, zıplayan bir topun ulaştığı yükseklik, ikinci el bir arabanın fiyatı. Kuralı verilerle nasıl kontrol edersiniz?
