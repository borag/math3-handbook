---
title: "Frobenius geçersiz olduğunda: araba park etmek"
source: content/G4-manifolds/11-frobenius/06-frb-holonomy.md
source_hash: "8d695e85"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düz bir otoparktaki bir arabanın bir $(x, y)$ konumu, yani arka aksının ortası, ve bir $\varphi$ yönü vardır. Arabanın konfigürasyonları $\mathbb{R}^2 \times S^1$ $3$-manifoldunu oluşturur. Gidebilen ve olduğu yerde dönebilen basit bir model kullanırız, tıpkı bir tekerlekli sandalye ya da iki tekerlekli bir robot gibi. Gitmek $V$ alanıdır, direksiyon çevirmek ise $S$ alanıdır:
$$ V = \cos\varphi \, \frac{\partial}{\partial x} + \sin\varphi \, \frac{\partial}{\partial y} , \qquad S = \frac{\partial}{\partial \varphi} . $$ {#eq:frb-car}
Tekerlekler yana kaymaz, bu yüzden arabanın hızı $V$ ve $S$ tarafından gerilen düzlemde yer alır. Bu düzlem alanı $\theta = \sin\varphi \, dx - \cos\varphi \, dy$ formunun çekirdeğidir. Gerçek bir araba, sınırlı bir dönme hızıyla $V$ ve $S$ birleşimleri boyunca, aynı düzlem alanı içinde hareket eder.

## Yan hareket

@eq:vff-bracket-coordinates gereğince, $S$ sabit olduğundan,
$$ [V, S] = -\frac{\partial V}{\partial \varphi} = \sin\varphi \, \frac{\partial}{\partial x} - \cos\varphi \, \frac{\partial}{\partial y} . $$ {#eq:frb-sideways}
Bu, yöne dik olan ve sağa yönelen birim vektördür. Tekerleklerin yasakladığı harekettir, çünkü $\theta([V, S]) = 1$. Yani düzlem alanı involütif değildir. Gerçekten de $d\theta = \cos\varphi \, d\varphi \wedge dx + \sin\varphi \, d\varphi \wedge dy$ ve $\theta \wedge d\theta = -dx \wedge dy \wedge d\varphi$ olur, dolayısıyla $\theta$ bir kontak formdur.

::: proposition prop:frb-parking (Paralel park) {lean="none: this library has not stated it yet"}
$p = (x, y, \varphi)$ noktasından başlayan dört hareket, yani $t$ kadar gitmek, $t$ kadar direksiyon çevirmek, $-t$ kadar gitmek, $-t$ kadar direksiyon çevirmek, $p + t^2 \, [V, S](p) + O(t^3)$ noktasında biter. $p = 0$ noktasından başlarlarsa tam da $\big( t(1 - \cos t), \, -t\sin t, \, 0 \big)$ noktasında biterler.
:::

::: proof
Akışlar kesin olarak bilinir: $t$ süre boyunca gitmek $(x, y, \varphi)$ noktasını $(x + t\cos\varphi, \, y + t\sin\varphi, \, \varphi)$ noktasına taşır, direksiyon çevirmek ise $\varphi$'ye $t$ ekler. $0$ noktasından başlayan dört hareket şunları verir:
$$ (t, 0, 0) , \quad (t, 0, t) , \quad (t - t\cos t, \, -t\sin t, \, t) , \quad (t - t\cos t, \, -t\sin t, \, 0) . $$
$t(1 - \cos t) = t^3/2 + O(t^5)$ ve $t \sin t = t^2 + O(t^4)$ olduğundan, boşluk $(0, -t^2, 0) + O(t^3) = t^2 [V, S](0) + O(t^3)$ olur. Genel bir noktada ilk ifade @prop:vff-bracket-gap önermesidir.
:::

Demek ki kısa bir hareket döngüsü arabayı $t$'de ikinci mertebeden bir miktar kadar yana kaydırır. Dar bir yerde park etmenin birkaç ileri geri hareket gerektirmesinin nedeni budur: her döngü yana doğru biraz kazanç sağlar. @fig:frb-parking içindeki resim bir döngüyü gösteriyor.

::: figure fig:frb-parking {fig=g4-frb-parking width=1.0}
@prop:frb-parking önermesindeki hareketlerle $t = 0.8$ için paralel park. (a) Arabanın düzlemdeki başlangıç konumu ve dört hareketin her birinden sonraki konumu, arka aksın yolu ile birlikte. Araba başlangıçtaki yönle biter, sağa doğru $t\sin t \approx 0.57$ ve ileriye doğru $t(1 - \cos t) \approx 0.24$ kaymış olarak. (b) Aynı yol, $(x, y, \varphi)$ koordinatlarıyla konfigürasyon uzayında, köşelerde $V$ ve $S$ tarafından gerilen düzlemlerle birlikte. Kesikli ok başlangıcı sona bağlar.
:::

::: algorithm alg:frb-parking (Park hareketlerinin boşluğu)
Girdi: bir $p = (x, y, \varphi)$ konfigürasyonu ve bir $t$ süresi.

1. $V$, $S$, $-V$, $-S$ alanlarının kesin akışlarını sırayla $t$ süre uygulayın.
2. Boşluğu bulmak için $p$'yi çıkarın ve boşluğun $t^2$'ye oranını @eq:frb-sideways eşitliğindeki $[V, S](p)$ ile karşılaştırın.

Çıktı: boşluk ve oranın hatası; bu hata $O(t)$'dir.
:::

```go file=examples/G4/frobenius/frobenius.go region=parking
// Drive and Steer are the two motions of the car on R^2 x S^1 with the coordinates (x, y, phi):
// drive is V = cos phi d/dx + sin phi d/dy and steer is S = d/dphi.
func Drive(p []float64) []float64 { return []float64{math.Cos(p[2]), math.Sin(p[2]), 0} }

// Steer turns the car in place.
func Steer(p []float64) []float64 { return []float64{0, 0, 1} }

// DriveFlow and SteerFlow are the exact flows of the two fields.
func DriveFlow(p []float64, t float64) []float64 {
    return []float64{p[0] + t*math.Cos(p[2]), p[1] + t*math.Sin(p[2]), p[2]}
}

// SteerFlow turns the car by the angle t.
func SteerFlow(p []float64, t float64) []float64 { return []float64{p[0], p[1], p[2] + t} }

// Park returns the gap of the four moves drive t, steer t, drive -t, steer -t from p. By @prop:vff-bracket-gap it
// is t^2 [V, S](p) + O(t^3), and [V, S] = sin phi d/dx - cos phi d/dy is the sideways motion.
func Park(p []float64, t float64) []float64 {
    q := SteerFlow(DriveFlow(SteerFlow(DriveFlow(p, t), t), -t), -t)
    return []float64{q[0] - p[0], q[1] - p[1], q[2] - p[2]}
}

// Sideways returns [V, S](p) = (sin phi, -cos phi, 0).
func Sideways(p []float64) []float64 { return []float64{math.Sin(p[2]), -math.Cos(p[2]), 0} }
```

$p = (0.3, -0.2, 0.7)$ noktasında testler, oranın hatasının $2t$'nin altında kaldığını ve $t = 0.1$'den $t = 0.025$'e $t$ yarıya indikçe azaldığını kontrol eder. Yön kesin olarak başlangıçtakine döner. $0$ noktasından başlayınca boşluk, @prop:frb-parking önermesindeki formülle $10^{-15}$ hassasiyetle örtüşür.

## Chow teoremi

Parantez, arabaya $V$ ve $S$'nin ötesinde üçüncü bir hareket yönü kazandırdı. Aşağıdaki teorem, yeterli mertebeden parantezlerin, bir distribüsyona teğet bir eğrinin her noktaya ulaşmasını her zaman sağladığını söyler.

::: theorem thm:frb-chow (Chow teoremi) {lean="none: the proof is long and is left to a later pass"}
$M$ bağlantılı olsun ve $\mathcal{D}$, $M$ üzerinde her $p$ noktasında $\mathcal{D}$ içindeki alanların ve onların yinelenmiş parantezlerinin $p$ noktasındaki değerleri $T_pM$'yi geren bir distribüsyon olsun. O zaman $M$'nin herhangi iki noktası, $\mathcal{D}$'ye teğet parçalı pürüzsüz bir eğriyle birleştirilebilir.
:::

Bu teoreme **Chow teoremi** (Chow's theorem) denir ve onu ispatsız veriyoruz [@chow1939]. Rashevsky bunu bir yıl önce bağımsız olarak ispatlamıştı [@rashevsky1938]. Koşul, involütifliğin tam karşıtıdır: involütiflikte parantezler hiçbir şey eklemez ve $\mathcal{D}$'ye teğet eğriler bir yaprakta kalır. Araba için $V$, $S$ ve $[V, S]$ her noktada teğet uzayı gerer, bu yüzden her konfigürasyona diğer her konfigürasyondan ulaşılabilir.

@sec:frb-plane-fields kısmındaki kontak düzlemleri için $X$, $Y$ çatısı ve $-\partial/\partial z$ parantezi teğet uzayı gerer, dolayısıyla Chow teoremi orada da geçerlidir. Burada eğrileri görebiliriz. $\ker(dz - y \, dx)$'e teğet bir eğride $dz = y \, dx$ olur. Yani eğri, $(x, y)$ düzlemindeki gölgesi ve başlangıç yüksekliği ile belirlenir. Gölge kapalı bir döngüyse yükseklik $\oint y \, dx$ kadar değişir, bu da Green teoremi gereğince saat yönünün tersine dönen bir döngünün çevrelediği alanın eksisidir. $(0, 0, 0)$ noktasından $h$ kadar yükselmek için, saat yönünde alanı $h$ olan herhangi bir kapalı döngüyü izleyin.

::: check chk:frb-holonomy
1. @eq:frb-contact-frame içindeki $X$ ve $Y$ alanlarının bir $(x, y, z)$ noktasından başlayan dört akışının oluşturduğu boşluğu hesaplayın.
2. $(1, 0)$ noktasından başlayıp saat yönünün tersine bir kez dolaşılan birim çemberi, $(1, 0, 0)$ noktasından başlayan ve $\ker(dz - y \, dx)$'e teğet bir eğriye kaldırın. Eğri nerede biter?
3. Araba için $[S, [V, S]]$ ve $[V, [V, S]]$ ifadelerini hesaplayın.
:::
