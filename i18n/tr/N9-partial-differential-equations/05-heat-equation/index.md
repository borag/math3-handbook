---
title: "Isı denklemi ve ısı çekirdeği"
source: content/N9-partial-differential-equations/05-heat-equation/index.md
source_hash: "6a20ae2f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İçinde durgun su bulunan uzun ve ince bir boruya küçük bir mürekkep damlası düşüyor ve mürekkep iki yana yayılıyor. Bir $t$ süresi sonra ne kadar uzağa varmıştır? İlk santimetre için bir saate ihtiyacı varsa ikincisi için ne kadar zamana ihtiyacı vardır? @fig:pht-opening bu bölümün cevabını gösteriyor: bulutun genişliği $\sqrt t$ gibi büyür. Demek ki iki kat uzaklık dört kat zaman alır.

::: figure fig:pht-opening {fig=n9-pht-opening width=0.8}
Bir uzay boyutunda $K_t(x) = (4\pi t)^{-1/2} e^{-x^2/(4t)}$ ısı çekirdeği, $t = \frac{1}{16}, \frac14, 1, 4$ anlarında. Her eğrinin altındaki alan $1$'dir. Bir eğriden sonrakine geçerken zaman $4$ katına, genişlik iki katına çıkar, yükseklik ise yarıya iner.
:::

Mürekkebin yoğunluğu ve bir cismin sıcaklığı aynı denkleme, ısı denklemine uyar. Bu denklemin bir çözümü olan ısı çekirdeği damlayı betimler, damlaların toplamları da başka her başlangıcı betimler. Sonra başka çözümlerin olup olmadığını sorarız. Sınırlı bir küme üzerinde bir maksimum ilkesi buna hayır der. Bütün uzayda cevap, çözümün ne kadar hızlı büyüyebileceğine bağlıdır. Tychonoff'un bir örneğinde bir çubuk hiçbir neden yokken ısınır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ısı çekirdeğini denklemin ölçeklemesinden bulmak;
- ısı denklemini $\mathbb{R}^n$ üzerinde, sınırlı veriler için ve $e^{a|x|^2}$ gibi büyüyen veriler için çözmek;
- onu bir kaynakla ve, yansıma yoluyla, bir yarı doğru üzerinde çözmek;
- sınırlı bir küme üzerinde maksimum ilkesini ispatlamak ve onu çözümleri karşılaştırmak için kullanmak;
- $\mathbb{R}^n$ üzerindeki çözümün hangi sınıfta biricik olduğunu söylemek ve bu sınıfın dışında bir örnek vermek;
- çözümlerin pürüzsüz olduğunu ispatlamak ve zamanın neden geriye işleyemeyeceğini açıklamak;
- çözümleri bir açık ve bir kapalı şemayla hesaplamak ve hatalarını sınırlamak.

## Ön koşullar

Bölüm 1'den bir denge yasası olarak ısı denklemi ve iyi konulmuş problemin anlamı (@eq:pcl-heat, @def:pcl-well-posed), Bölüm 3'ten radyal bir fonksiyonun Laplasyeni (@eq:plp-radial-laplacian) gerekir. N6'dan baskın yakınsaklık, parametreli integraller, Fubini teoremi ve Gauss integrali (@thm:mct-dominated, @thm:mct-parameter-derivative, @thm:fub-fubini, @prop:cvar-gaussian) gerekir. N5'ten Cauchy kestirimleri (@thm:cif-estimates), N8'den bir Gauss fonksiyonunun Fourier dönüşümü (@thm:ftr-gaussian) gerekir.

$x$, $n \ge 1$ olmak üzere $\mathbb{R}^n$'nin bir noktası, $t$ zaman ve $\Delta$ yalnızca $x$'e göre Laplace operatörüdür. Birimleri difüzyon katsayısı $1$ olacak biçimde seçeriz. $k > 0$ difüzyon katsayısı için her formülde $t$ yerine $kt$ koyun: $u(x, t)$, $u_t = \Delta u$ denklemini çözüyorsa $v(x, t) = u(x, kt)$, $v_t = k \Delta v$ denklemini çözer. Metin aksini söylemedikçe fonksiyonlar gerçek değerlidir.
