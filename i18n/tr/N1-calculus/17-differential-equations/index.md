---
title: Diferansiyel denklemlere ilk bakış
source: content/N1-calculus/17-differential-equations/index.md
source_hash: "034b742b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fincan çay sıcakken, ılıkken olduğundan daha hızlı soğur. Bir bakteri topluluğu büyükken daha hızlı büyür. Her iki durumda da doğa yasası büyüklüğün kendisini vermez. Büyüklüğün değişim hızını, büyüklüğün cinsinden verir. Bilinmeyen bir fonksiyon ile onun türevi arasındaki bu türden bir denklem, bir diferansiyel denklemdir. @fig:ode-direction-field böyle bir denklemin bir resim olarak nasıl göründüğünü gösteriyor: her noktada bir eğim belirler ve çözüm, bu eğimleri izleyen bir eğridir.

::: figure fig:ode-direction-field {fig=n1-direction-field width=0.8}
$y' = y - x$ denkleminin yön alanı: ızgaranın her $(x, y)$ noktasında eğimi $y - x$ olan kısa bir doğru parçası. Eğriler, $C = -1, -\tfrac12, -0.1, 0, 0.1, \tfrac12$ için $y = x + 1 + Ce^x$ çözümleridir. $y = x + 1$ doğrusu ($C = 0$ olan çözüm), sınırsız yükselen çözümleri sınırsız alçalan çözümlerden ayırır.
:::

Bu bölüm, cildin araçlarını yeni bir tür probleme uygular. $y' = ky$ denkleminin çözümleri $Ce^{kx}$ fonksiyonlarıdır ve yalnızca bunlardır; bu tek olgu büyümeyi, azalmayı ve faizi kapsar. Birinci mertebeden denklemlerin iki sınıfının çözüm formülleri vardır: nüfus için lojistik denklemi de içeren değişkenlerine ayrılabilir denklemler ve bir integrasyon çarpanı kullanılan doğrusal denklemler. Bir yayın $y'' + y = 0$ denkleminin çözümleri $a \cos x + b \sin x$ fonksiyonlarıdır ve yalnızca bunlardır. Bu, sinüs ve kosinüsün yeni bir betimlemesini verir. Sonra ana teorem gelir. Sağ taraf bir Lipschitz koşulunu sağlıyorsa, başlangıç değer probleminin kısa bir aralıkta tek bir çözümü vardır. İspat, çözümü Picard yinelemelerinin limiti olarak kurar ve Bölüm 14'teki düzgün yakınsaklığı kullanır. Bölüm, eğimleri küçük adımlarla izleyen Euler yöntemiyle biter. Hatasının adım uzunluğunun bir sabitle çarpımını aşmadığını ispatlıyoruz ve hem bu yöntem hem de Heun yöntemi için bir Go programı çalıştırıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $y' = f(x, y)$ denkleminin yön alanını çizmek ve çözümlerinin biçimini ondan okumak;
- $y' = ky$ denklemini, değişkenlerine ayrılabilir denklemleri ve birinci mertebeden doğrusal denklemleri çözmek, bunları büyüme, azalma, soğuma ve lojistik model için kullanmak;
- $a \cos x + b \sin x$ fonksiyonlarının $y'' + y = 0$ denkleminin bütün çözümleri olduğunu ispatlamak;
- Picard ve Lindelöf teoremini ve Grönwall eşitsizliğini ifade edip ispatlamak ve birden fazla çözümü olan bir denklem vermek;
- Euler ve Heun yöntemleriyle çözümleri hesaplamak ve Euler yönteminin hatasını sınırlamak.

## Ön koşullar

Bölüm 7'deki türevi ve kurallarını, zincir kuralıyla (@thm:chain-rule) ve ters fonksiyonun türeviyle (@thm:inverse-derivative) birlikte bilmeniz gerekir. Bölüm 8'den bir aralıkta türevi sıfır olan bir fonksiyonun sabit olduğunu (@prop:zero-derivative-constant), türevin işaretini (@prop:derivative-sign-monotone) ve Lipschitz sınırını (@prop:mvt-lipschitz) bilmeniz gerekir. Sürekli bir fonksiyonun integralini (@thm:continuous-integrable, @thm:integral-properties) ve analizin temel teoremini (@thm:ftc-first, @thm:ftc-second) bilmeniz gerekir. Ana teorem için Bölüm 14'teki düzgün yakınsaklık gerekir (@thm:uniform-limit-continuous, @thm:uniform-limit-integral, @thm:weierstrass-m-test). Taylor teoremi (@thm:taylor-lagrange), Euler yönteminin hatasını verir. Bölüm 16'dan türevleriyle birlikte $\exp$, $\ln$, $\sin$ ve $\cos$ fonksiyonlarını bilmeniz gerekir (@thm:exp-derivative, @def:log, @thm:sin-cos-derivatives).
