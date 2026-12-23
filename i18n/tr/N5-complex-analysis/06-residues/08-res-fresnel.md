---
title: Fresnel integralleri
source: content/N5-complex-analysis/06-residues/08-res-fresnel.md
source_hash: "5bdfb706"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\int_0^\infty \cos(x^2) \, dx$ ve $\int_0^\infty \sin(x^2) \, dx$ Fresnel integralleri, kırınım optiğinden gelir. İntegrandlar $x \to \infty$ iken $0$'a yakınsamaz, ama gitgide daha hızlı salınır ve integraller yakınsar. $\frac{\pi}{4}$ açılı bir daire dilimi bu integralleri Gauss integraline dönüştürür. @exr:cint-fresnel bu hesabın taslağını verdi, burada hesabı tam olarak yapıyoruz.

## Daire dilimi

$R > 0$ olsun. Dilim konturu önce $[0, R]$ boyunca, sonra $0 \le \theta \le \frac{\pi}{4}$ için $A_R(\theta) = R e^{i\theta}$ yayı boyunca gider ve @fig:res-sector içinde görüldüğü gibi $e^{i\pi/4}$ noktasından geçen ışın boyunca $0$'a döner. $z = t e^{i\pi/4}$ ışını üzerinde $z^2 = i t^2$ olur, dolayısıyla $e^{-z^2} = e^{-it^2} = \cos(t^2) - i \sin(t^2)$.

::: figure fig:res-sector {fig=n5-res-sector width=0.5}
$R = 2$ için dilim konturu: $[0, R]$ doğru parçası, $R$'den $R e^{i\pi/4}$'e giden yay ve $0$'a dönen ışın. Yay üzerinde $|e^{-z^2}| = e^{-R^2 \cos 2\theta}$ olur. Bu değer $\theta = 0$ için $e^{-4} \approx 0.018$'dir ve $\theta = \frac{\pi}{4}$ için $1$'e çıkar. Işın üzerinde $e^{-z^2}$ ifadesinin modülü $1$'dir.
:::

::: proposition prop:res-fresnel (Fresnel integralleri) {lean="none: the Fresnel integrals are not in Mathlib; the proof is long"}
$$ \int_0^\infty \cos(x^2) \, dx = \int_0^\infty \sin(x^2) \, dx = \frac12 \sqrt{\frac{\pi}{2}} = \sqrt{\frac{\pi}{8}} \approx 0.6267 . $$
:::

::: proof
$e^{-z^2}$ tam fonksiyondur, bu yüzden dilimin çevresindeki integrali Cauchy teoremi (@thm:cint-cauchy-disc) gereğince $0$'dır:
$$ \int_0^R e^{-x^2} \, dx + \int_{A_R} e^{-z^2} \, dz - e^{i\pi/4} \int_0^R e^{-it^2} \, dt = 0 . $$
Yay üzerinde $|e^{-z^2}| = e^{-R^2 \cos 2\theta}$ olur. $\cos 2\theta$ fonksiyonu $[0, \frac{\pi}{4}]$ üzerinde içbükeydir, bu yüzden kirişinin üstündedir: $\cos 2\theta \ge 1 - \frac{4\theta}{\pi}$. Buradan
$$ \Big| \int_{A_R} e^{-z^2} \, dz \Big| \le \int_0^{\pi/4} e^{-R^2 (1 - 4\theta/\pi)} R \, d\theta = \frac{\pi}{4R} \big( 1 - e^{-R^2} \big) < \frac{\pi}{4R} . $$
$R \to \infty$ iken birinci integral $\frac{\sqrt\pi}{2}$'ye (@thm:gaussian-integral) yakınsar ve ikinci integral $0$'a yakınsar. Böylece üçüncü terimin bir limiti vardır ve
$$ \int_0^\infty e^{-it^2} \, dt = \frac{\sqrt\pi}{2} e^{-i\pi/4} = \frac{\sqrt\pi}{2\sqrt2} (1 - i) . $$
Gerçek kısım $\int_0^\infty \cos(t^2) \, dt$ değerini, sanal kısım ise $-\int_0^\infty \sin(t^2) \, dt$ değerini verir.
:::

İspat, has olmayan integrallerin yakınsadığını da gösterir. Dilimi, bir kenarı bilinen integrali, öteki kenarı bilinmeyen integrali taşıyacak biçimde seçtik. Uzunluk kestirimi tek başına yayı ortadan kaldırmaz, çünkü $\frac{\pi R}{4}$ sınırı büyür. İntegrand yayın büyük kısmında küçüktür, tıpkı Jordan lemmasında olduğu gibi.

## Yöntemin işe yaramadığı durumlar

Bu bölümdeki her yöntemin üç parçası vardır. Bunlar, doğru üzerinde integranda eşit olan bir $z$ fonksiyonu, doğruyu içeren kapalı bir eğri ve eğrinin geri kalanını ortadan kaldıran kestirimlerdir. Bu parçaların her biri başarısız olabilir.

- İntegrandın işe yarar bir holomorf uzantısı olmayabilir. $\frac{1}{1 + |x|^3}$ fonksiyonu, bir holomorf fonksiyonun doğruya kısıtlaması değildir, çünkü $|x|$ holomorf değildir. Bu fonksiyonun $\mathbb{R}$ üzerindeki integrali $\int_0^\infty \frac{dx}{1 + x^3}$ integralinin iki katıdır ve bu integrali $\frac{2\pi}{3}$ açılı bir dilim hesaplar (@exr:res-sector-cubic).
- Uzantı doğrunun dışında büyüyebilir. $\frac{\sin z}{z}$ tam fonksiyondur, ama $|\sin z|$ yaklaşık $\frac12 e^{|y|}$ gibi büyür ve yay integralleri $0$'a yakınsamaz. @prop:res-dirichlet-integral içindeki $\frac{e^{iz}}{z}$ fonksiyonu bunu düzeltir.
- Eğri yeni bir denklem vermeyebilir. $e^{-z^2}$ tam fonksiyondur, bu yüzden her kapalı eğri $0$ verir. Yarım çemberde yay integrali $0$'a yakınsamaz, çünkü $|e^{-z^2}| = e^{-R^2 \cos 2\theta}$ ifadesi $\theta = \frac{\pi}{2}$ yakınında büyüktür. Bir dikdörtgende üst kenar, @prop:res-gaussian-fourier içindeki gibi, bilinmeyen integrali yeniden taşır. Böylece Gauss integralinin kendisi N1'deki kutupsal koordinatlardan gelir ve kontur yöntemleri onu girdi olarak kullanır.

Mitrinović ve Kečkić'in kitabı [@mitrinovic1984], yöntemin gerçekten ulaştığı birçok integrali ve toplamı, bunlar için işe yarayan eğrilerle birlikte derler.

::: check chk:res-fresnel
1. @prop:res-fresnel içindeki dilimin açısı neden $\frac{\pi}{4}$'tür?
2. $[0, \frac{\pi}{4}]$ üzerinde $\cos 2\theta \ge 1 - \frac{4\theta}{\pi}$ olduğunu ispatlayın.
3. $\frac{\pi}{2}$ açılı bir dilimde ne ters gider?
:::
