---
title: "En küçük karelerle tasarım"
source: content/C6-signal-processing/04-filters/05-fltr-least-squares.md
source_hash: "0d8cb3e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Katsayı sayısını sabit tutuyor ve ortalama karesel hatası en küçük olan filtreyi arıyoruz.

$M = 2K$ olsun. @eq:fltr-type-one gereğince I. tipten bir filtrenin genliği, serbest $a_0, \dots, a_K$ gerçek sayılarıyla, $A(\omega) = \sum_{k=0}^{K} a_k \cos k\omega$'dır. $D(\omega)$ istediğimiz genlik, $W(\omega) \ge 0$ da $\omega$'daki bir hatanın ne kadar hesaba katıldığını söyleyen bir ağırlık olsun.

::: proposition prop:fltr-least-squares (Ağırlıklı en küçük kareler) {lean="none: the normal equations need integrals of products of cosines with a weight and the positive definiteness of the Gram matrix, which have no short proof from Mathlib"}
$D$ ve $W \ge 0$, $[0, \pi]$ üzerinde sınırlı ölçülebilir fonksiyonlar olsun ve ölçüsü pozitif olan bir küme üzerinde $W > 0$ olsun. Şunları alın:
$$ Q_{jk} = \int_0^\pi W(\omega) \cos j\omega \cos k\omega \, d\omega , \qquad b_j = \int_0^\pi W(\omega)\, D(\omega) \cos j\omega \, d\omega \qquad (0 \le j, k \le K). $$ {#eq:fltr-normal}
$Q$ matrisi simetrik ve pozitif tanımlıdır. $J(a) = \int_0^\pi W (A - D)^2\, d\omega$ hatasının tam olarak bir minimum noktası vardır: $Qa = b$'nin çözümü. En küçük değeri $\int_0^\pi W D^2\, d\omega - b^{\mathsf T} a$'dır.
:::

Bunu @exr:fltr-least-squares alıştırmasında ispatlarsınız. Düşünce, $a \ne 0$ için $a^{\mathsf T} Q a = \int W A^2 > 0$ olmasıdır. $Qa = b$ denklemleri, her frekans için bir tane olmak üzere sonsuz sayıda satırı olan bir en küçük kareler probleminin [[normal-equations|normal denklemleri]]dir.

## Her yerde aynı ağırlık

$W = 1$ ve $D$, kesim frekansı $\omega_c$ olan kutu olsun. Kosinüsler $[0, \pi]$ üzerinde ortogonaldir, dolayısıyla $Q$, elemanları $\pi, \frac{\pi}{2}, \frac{\pi}{2}, \dots$ olan köşegen bir matristir. Çözüm $a_0 = \frac{\omega_c}{\pi}$ ve $a_k = \frac{2 \sin \omega_c k}{\pi k}$'dir. Bu, @eq:fltr-cut, yani kesilmiş ideal filtredir. Demek ki aşması olan filtre, ortalama karesel hata için en iyisidir. Aşma yüksektir, ama dardır.

## Geçiş bandında ağırlık yok

İki bantta $W = 1$, geçiş bandında $W = 0$ alın. Şimdi @eq:fltr-normal içindeki integraller yalnızca $[0, \omega_p]$ ve $[\omega_s, \pi]$ üzerindendir ve $Q$ köşegen değildir.

::: example ex:fltr-least-squares (Boşluğun değeri)
@ex:fltr-kaiser örneğindeki bantları ve 75 katsayıyı alıyoruz. $\omega_c = \frac{\pi}{2}$ olan kesilmiş ideal filtrenin bu bantlardaki zayıflaması $26.2$ dB'dir. Boşlukta ağırlık olmadan $Qa = b$'nin çözümününki $55.3$ dB'dir.

60 dB'lik bir zayıflama için en küçük kareler tasarımı 83 katsayı, yani pencereden 8 fazlasını gerektirir. Hataları boşluğun yanında en büyüktür.
:::

Çok sayıda katsayı için $Q$ matrisi kötü koşulludur. Bazı genlikler boşlukta büyük, iki bantta da çok küçüktür. $Q$'nun koşul sayısı 33 katsayı için $43$, 83 katsayı için $4.5 \cdot 10^4$'tür. $Q$'yu oluşturmamak daha iyidir. Bantlarda çok sayıda $\omega_i$ frekansı seçin ve satırları $\sqrt{W(\omega_i)}\, (1, \cos \omega_i, \dots, \cos K\omega_i)$ olan en küçük kareler problemini @alg:qrl-lsq ile çözün. Bu matrisin koşul sayısı, yaklaşık olarak $Q$'nunkinin kareköküdür.

::: pitfall pit:fltr-gap (Sessiz bir boşluk küçük bir boşluk değildir)
Geçiş bandında ağırlığı olmayan bir tasarım, oradaki kazanç hakkında hiçbir şey söylemez. Tek boşluğu olan bir alçak geçiren filtre için kazanç pürüzsüz biçimde azalır. Genişlikleri farklı iki boşlukla genlik, daha geniş olanda $1$'in çok üstüne çıkabilir. Bir filtreyi kullanmadan önce yanıtın bütününü çizin.
:::

@eq:fltr-specification belirtimi ortalama kareyi değil, en büyük hatayı sınırlar. Sonraki kısım en büyük hatayı küçük yapar.

::: check chk:fltr-least-squares
1. $W = 1$ ve kesim frekansı $\omega_c$ olan kutu için en iyi sabit $A = a_0$ genliğini hesaplayın.
2. $K = 1$, $\omega_p = \frac{\pi}{3}$, $\omega_s = \frac{2\pi}{3}$ ve bantlarda $W = 1$, boşlukta $0$ alın. $a_0$ ve $a_1$'i bulun. Simetri gereğince $Q_{01} = 0$'dır.
3. Durdurma bandındaki hatalar, geçirme bandındaki hataların 100 katı kadar hesaba katılsın. Hangi ağırlığı kullanırsınız?
:::
