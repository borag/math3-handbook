---
title: Simülasyon
source: content/P1-probability/13-simulation/index.md
source_hash: "7d3c73cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim kareye rastgele 1000 nokta atın ve $x^2 + y^2 < 1$ çeyrek dairesinin içine düşen noktaları sayın. Elde edilen oran, $\frac\pi4$ alanını kestirir. @fig:darts içindeki resimde 1000 noktanın 799'u içeri düşüyor ve $\pi$ için kestirim $3.196$ oluyor. Bölüm 10'daki güçlü yasa, kestirimin $\pi$'ye yakınsadığını söyler. Bölüm 11'deki merkezî limit teoremi ise $n$ noktadan sonra kestirimin $\pi$'den ne kadar uzak olduğunu söyler. Buna Monte Carlo yöntemi denir. Bu yöntem, teoremlerin hazır kabul ettiği bir şeye ihtiyaç duyar: bağımsız düzgün sayılardan oluşan uzun bir dizi ve bu sayılardan elde edilen, başka dağılımlara ait örnekler.

::: figure fig:darts {fig=p1-darts width=1}
(a) Birim karede 1000 rastgele nokta; 799'u çeyrek dairenin içinde. (b) $n$ noktadan sonra $\pi$ için $4 k_n / n$ kestirimi; burada $k_n$, içeride kalan noktaların sayısıdır. Merkezî limit teoreminin $\pi \pm 1.96 \sqrt{\pi (4 - \pi) / n}$ bandı $1 / \sqrt n$ gibi daralır ve kesikli çizgi $\pi$'dir.
:::

Bu bölümde bir bilgisayarda rastgele sayılar üretecek ve bunları örneklere dönüştüreceksiniz. Bir bilgisayar rastgele sayı üretemez. Sabit bir program çalıştırır. Bu program bir sözde rastgele üreteçtir ve çıktısı yalnızca rastgele görünür. İlk kısım “rastgele görünmek” ifadesinin ne demek olduğunu ve Go'nun üreteçlerinin bunu nasıl karşıladığını sorar. Ters dönüşüm, düzgün bir sayıyı doğru üzerindeki herhangi bir dağılımdan bir örneğe çevirir. Kesikli bir dağılım için takma ad yöntemi bunu sabit zamanda yapar. Reddetme örneklemesi, kullanılabilir bir tersi olmayan bir yoğunluğu ele alır ve Box-Muller dönüşümü normal sayılar üretir.

Örnekler elinizde olunca bölüm Monte Carlo kestirimlerine döner. Kestirimlere hata çubukları koyar ve onları antitetik çiftlerle ve kontrol değişkenleriyle daha doğru hâle getirir. Bir dağılım herhangi bir doğrudan örnekleyici için fazla karmaşık olduğunda Metropolis algoritması, durağan dağılımı bu dağılım olan bir Markov zinciri kurar ve ispatı Bölüm 12 sağlar. Son kısım örnekleyicileri ve üreteçleri test eder. Her yöntemin `examples/P1/sampling` içinde bir testi olan bir Go gerçeklemesi vardır ve testler, metnin andığı sayıları bildirir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sözde rastgele üretecin ne olduğunu açıklamak, küçük bir doğrusal kongrüans üretecinin periyodunu bulmak ve Go'nun üreteçlerini sabit tohumlarla kullanmak;
- doğru üzerindeki bir dağılımdan ters dönüşümle örnek almak ve yöntemin doğru olduğunu ispatlamak;
- sonlu bir dağılımdan tablo araması ya da takma ad yöntemiyle örnek almak ve bir takma ad tablosu kurmak;
- bir reddetme örnekleyicisi tasarlamak, en iyi sabitini bulmak ve çıktısının doğru dağılıma sahip olduğunu ispatlamak;
- Box-Muller dönüşümü ve kutupsal yöntemle normal örnekler, bunlardan da korelasyonlu normal ikililer üretmek;
- güven aralığıyla bir Monte Carlo kestirimi hesaplamak, örnek büyüklüğünü seçmek ve varyansı antitetik çiftlerle ve kontrol değişkenleriyle azaltmak;
- Metropolis algoritmasını çalıştırmak, hedefin durağan olduğunu ispatlamak ve grup ortalamalarıyla dürüst hata çubukları vermek;
- bir örnekleyiciyi ki-kare istatistiği ve Kolmogorov-Smirnov uzaklığıyla test etmek, bir kantil-kantil grafiğini okumak ve kötü bir üreteci tanımak.

## Ön koşullar

Bölüm 3'ten dağılım fonksiyonlarını, yoğunlukları ve kantil fonksiyonunu bilmeniz gerekir (@def:distribution-function, @def:density, @def:quantile-function, @thm:quantile-transform). Bölüm 4'ten beklenen değeri ve varyansı bilmeniz gerekir (@thm:linearity-expectation, @def:variance). Bölüm 5'ten binom ve geometrik dağılımları bilmeniz gerekir (@thm:binomial-mean-variance, @def:geometric). Bölüm 6'dan düzgün, üstel, normal ve beta dağılımlarını ve ki-kare dağılımını bilmeniz gerekir (@def:uniform-law, @def:exponential-law, @def:normal-law, @def:beta-law, @def:cl-chi-squared). Bölüm 7'den bağımsızlığı, değişken değiştirmeyi ve iki değişkenli normal dağılımı bilmeniz gerekir (@def:independent-random-variables, @thm:jd-change-of-variables, @def:bivariate-normal).

Bölüm 10'dan güçlü yasayı (@thm:strong-law), Bölüm 11'den merkezî limit teoremini ve güven aralıklarını bilmeniz gerekir (@thm:clt, @def:confidence-interval). @sec:sim-metropolis kısmı, Bölüm 12'den Markov zincirleri için yakınsama teoremini, ergodik teoremi ve ayrıntılı dengeyi kullanır (@thm:markov-convergence, @thm:markov-ergodic, @prop:detailed-balance-stationary). N2'den bölüm, Bölüm 7 aracılığıyla bir düzlem dönüşümünün Jacobi determinantını kullanır.
