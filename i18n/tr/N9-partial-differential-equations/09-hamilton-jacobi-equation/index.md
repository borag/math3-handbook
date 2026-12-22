---
title: "Birinci mertebeden doğrusal olmayan denklemler ve Hamilton-Jacobi denklemi"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/index.md
source_hash: "654f241c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kuru otla kaplı bir tarlanın biçimi, yarı eksenleri $2$ ve $1$ olan bir elipstir. Bütün kenar boyunca aynı anda bir yangın başlıyor. Rüzgâr yok ve cephe, normali yönünde $1$ hızıyla içeri doğru ilerliyor. Yangın $x$ noktasına ne zaman ulaşır? $u(x)$ bu zaman olsun. $u$ pürüzsüz olduğu yerde, cephenin normali boyunca $1$ hızıyla büyür, dolayısıyla $|\nabla u| = 1$'dir. @fig:phj-opening içindeki resim cepheleri gösteriyor.

::: figure fig:phj-opening {fig=n9-phj-opening width=0.85}
$\frac{x^2}{4} + y^2 = 1$ elipsinden başlayan ve $1$ hızıyla ilerleyen cepheler. İçeride $\frac14, \frac12, \frac34$ zamanlarındaki, dışarıda $\frac12$ zamanındaki cepheler ince çizgilerdir. Dışarıda cepheler pürüzsüz kalır. İçeride bir cephenin, $\frac12$ zamanından sonra iki köşesi vardır. Köşeler, $(-\frac32, 0)$'dan $(\frac32, 0)$'a uzanan kalın doğru parçası boyunca ilerler ve son yanan nokta, $1$ zamanında, merkezdir.
:::

$|\nabla u| = 1$ denklemi birinci mertebedendir, ama türevlere göre doğrusal değildir. Bölüm 2, kuazi doğrusal denklemleri $u$'nun değerini taşıyan eğrilerle çözdü. Burada eğriler $\nabla u$ eğimini de taşımalıdır, çünkü nereye gideceklerini onlara eğim söyler.

Aynı köşeler $u_t + H(\nabla u) = 0$ denkleminde de ortaya çıkar; bu denklem ilerleyen cepheleri, ışık ışınlarını ve mekanik sistemlerin hareketini betimler. Köşelere izin verilirse birçok fonksiyon denklemi hemen her noktada sağlar ve bunlardan yalnızca biri yangının varış zamanıdır. Hangisi? Dışbükey $H$ için onu, içinde bir minimum olan bir formül verir: yangın en kısa yolu izler. Merkezdeki teoremler, bu formülün denklemi hemen her noktada çözdüğünü ve ikinci farkları üzerindeki tek yanlı bir sınırın onu biricik kıldığını ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $F(\nabla u, u, x) = 0$'ın karakteristik sistemini yazmak ve bir yüzey üzerindeki verilerin bir noktanın yakınında pürüzsüz bir çözüm belirleyip belirlemediğine karar vermek;
- bilinen çözümlerin zarfları olarak yeni çözümler kurmak;
- pürüzsüz bir eğriye uzaklığı ve eğrinin normallerinin ilk buluştuğu noktaları hesaplamak;
- $u_t + H(\nabla u) = 0$'ın pürüzsüz çözümünün sona erdiği zamanı bulmak;
- $H$'den $L$'yi hesaplamak ve Cauchy problemini bütün zamanlar için çözmekte Hopf-Lax formülünü kullanmak;
- teklik için “hemen her nokta”nın neden yetmediğini açıklamak ve yarı içbükey çözümler için tekliği ispatlamak;
- çözümü bir ızgara üzerinde doğrusal zamanda, bir uzaklık fonksiyonunu ise taramalarla hesaplamak.

## Ön koşullar

Bölüm 2'den karakteristik sistemi ve yerel varlık teoremini (@def:pfo-characteristic-system, @thm:pfo-local) ve kırılma zamanını (@thm:pfo-breaking) bilmeniz gerekir. N4'ten çözümlerin başlangıç değerine pürüzsüz bağımlılığını (@cor:dep-ck) bilmeniz gerekir. N2'den kapalı ve ters fonksiyon teoremlerini (@thm:implicit-function, @thm:inverse-function) ve çok değişkenli dışbükey fonksiyonları (@def:convex-function-rn, @prop:ext-convex-tangent) bilmeniz gerekir.

@sec:phj-hopf-lax ve @sec:phj-uniqueness Lebesgue integralini kullanır: Fubini teoremi, baskın yakınsaklık ve bir aralık üzerindeki bir Lipschitz fonksiyonunun hemen her yerde türevlenebilir ve türevinin integrali olduğu olgusu (@thm:ldiff-ftc). [[mollifier|Yumuşatıcıları]] da kullanırlar.

Önceki gibi, fonksiyonlar gerçektir ve $\nabla u$ yalnızca uzay değişkenlerine göre gradyandır. $D_pF$, $F$'nin $p$ değişkenine göre gradyanı, $DH$ ise $H$'nin gradyanıdır. $\mathbb{R}^n \times [0, T)$ üzerindeki bir fonksiyonun $C^1$ ya da $C^2$ sınıfından olması, o mertebeye kadar türevlerinin var ve sürekli olmasıdır; $t = 0$'da $t$'ye göre türevler tek yanlıdır. Bütün $x, y$'ler için $|f(x) - f(y)| \le K|x - y|$ ise $f$ fonksiyonu $K$ sabitiyle Lipschitz'dir (@def:mcont-lipschitz).
