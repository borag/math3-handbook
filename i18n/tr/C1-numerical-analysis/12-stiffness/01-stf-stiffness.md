---
title: Katılığın ne olduğu
source: content/C1-numerical-analysis/12-stiffness/01-stf-stiffness.md
source_hash: "830d820e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 10 bir uyarıyla bitti. @eq:osm-stiff-example denkleminde, $y' = -50 (y - \cos t)$, adımı $2/50$'nin biraz üzerinde olan açık Euler, sınırsız büyüyen salınımlar üretti. Çok daha büyük adımlı kapalı Euler ise çözümü izledi (@fig:osm-implicit). Bu kısım uyarıyı açıklıyor ve bunun geniş bir problem sınıfı için olağan durum olduğunu gösteriyor.

## Yavaş bir çözüme doğru çekim

$y$ ve $\tilde{y}$, @eq:osm-stiff-example denkleminin iki çözümü olsun. Aralarındaki fark $e = \tilde{y} - y$ için $e' = -50 e$ olur, yani $e(t) = e(0) e^{-50 t}$ bulunur: her çözüm, yaklaşık $0.1$ kadar bir zaman içinde $\cos t$'ye yakın tek bir yavaş çözüme çekilir. Açık Euler'in değerleri de aynı türden bir indirgeme bağıntısını sağlar. Yöntemin iki çalıştırması için $e_n = \tilde{y}_n - y_n$ alınırsa,
$$ e_{n + 1} = e_n + h \, (-50 e_n) = (1 - 50 h) \, e_n . $$ {#eq:stf-euler-factor}
$1 - 50 h$ çarpanının büyüklüğü yalnızca $h \le 2/50 = 0.04$ olduğunda en çok 1'dir. Daha büyük bir adımda başlangıç değerinden, yuvarlamadan ya da bir adımın yerel hatasından gelen her hata, her adımda $-1$'in altında bir sayıyla çarpılır ve büyür. Kapalı Euler'in çarpanı $1/(1 + 50 h)$'dir ve bu çarpan her $h > 0$ için $(0, 1)$ aralığındadır. İki yöntemin de mertebesi 1'dir ve $h < 0.04$ için hataları aynı büyüklüktedir. Fark kararlılıktadır, doğrulukta değil.

Aynısı $y' = f(t, y)$ sistemi için de olur. Birbirine yakın iki çözüm, şu denklemi sağlayan bir $e$ kadar farklıdır:
$$ e' = f(t, y + e) - f(t, y) \approx J(t) \, e , \qquad J(t) = \frac{\partial f}{\partial y} (t, y(t)) , $$ {#eq:stf-linearized}
burada $J$, $f$'nin [[jacobian-matrix|Jacobi matrisi]]dir. $J$'nin gerçek kısımları büyük negatif olan özdeğerleri varsa, $y$'ye yakın çözümler ona hızla yaklaşır. Açık bir yöntem bu hızlı yaklaşmayı küçük adımlarla izlemek zorundadır, yaklaşma çoktan bittikten sonra bile.

## Robertson problemi

H. H. Robertson, $A$, $B$ ve $C$ olmak üzere üç kimyasal türün bir modelini ortaya koydu. Tepkimeler şunlardır: $A \to B$ hızı $0.04$, $B + B \to C + B$ hızı $3 \cdot 10^{7}$ ve $B + C \to A + C$ hızı $10^{4}$ [@robertson1966]. Derişimler şu sistemi sağlar:
$$ \begin{aligned} y_1' &= -0.04 \, y_1 + 10^{4} y_2 y_3 , \\ y_2' &= 0.04 \, y_1 - 10^{4} y_2 y_3 - 3 \cdot 10^{7} y_2^{2} , \\ y_3' &= 3 \cdot 10^{7} y_2^{2} , \end{aligned} \qquad y(0) = (1, 0, 0) . $$ {#eq:stf-robertson}
Üç sağ taraf toplanınca 0 eder, bu yüzden her $t$ için $y_1 + y_2 + y_3 = 1$ olur. Program sağ tarafı olduğu gibi yazar.

```go file=examples/C1/stiff/stiff.go region=robertson
return []float64{
    -0.04*y[0] + 1e4*y[1]*y[2],
    0.04*y[0] - 1e4*y[1]*y[2] - 3e7*y[1]*y[1],
    3e7 * y[1] * y[1],
}
```

Hız sabitleri dokuz büyüklük mertebesine yayılır. $B$ türü yavaş üretilir ve hızlı yok edilir, bu yüzden $y_2$ küçük bir değere, $3.65 \cdot 10^{-5}$'e yükselir. Bu değere $t = 10^{-2}$'ye kadar ulaşır ve $t = 0.1$'e kadar korur. Ondan sonra yavaş tepkime $A$'yı $C$'ye dönüştürür ve $y_1$ yaklaşık $10^{5}$ mertebesinde bir zamanda azalır. @fig:stf-robertson içindeki resmin (a) paneli, üç eğriyi logaritmik zaman ekseninde gösterir. $t = 40$ anında Jacobi matrisinin özdeğerleri $-3393$, $-0.0214$ ve $0$'dır. Sıfır, korunan toplamdan gelir. Çözüm $1/0.0214 \approx 47$ zaman ölçeğinde değişir, ama $-3393$ özdeğeri açık bir yöntemi yaklaşık $3.3/3393 \approx 10^{-3}$ uzunluğunda adımlarla sınırlar, bunu @sec:stf-regions kısmında göreceğiz. (b) paneli etkiyi gösterir: $[0, 40]$ üzerinde $10^{-6}$ toleransındaki Dormand-Prince çifti, hepsi bu sınıra yakın yaklaşık $36\,100$ adım gerektirir. @sec:stf-implicit-rk kısmındaki Radau IIA yöntemi ise 23 adım gerektirir.

::: figure fig:stf-robertson {fig=c1-stf-robertson width=0.95}
@eq:stf-robertson ile verilen Robertson problemi. (a) $10^{-5} \le t \le 10^{5}$ için $y_1$, $10^{4} y_2$ ve $y_3$ derişimleri, logaritmik zaman ekseni. (b) $[0, 40]$ üzerinde $10^{-6}$ bağıl toleransında kabul edilen adımlar: Radau IIA'nın 23 adımı (noktalar) ve adımı $10^{-3}$ ile $2 \cdot 10^{-3}$ arasında kalan Dormand-Prince'in yaklaşık $36\,100$ adımı.
:::

## Adımı kararlılık belirler

Katı bir problemin pürüzsüz bölümünde, @sec:osm-step-control kısmındaki adım uzunluğu kontrolü tipik bir biçimde davranır. Yerel hata kestirimi küçüktür, bu yüzden kontrolcü $h$'yi artırır. Sonra en hızlı $\lambda$ özdeğeri için $h \lambda$ kararlı kümeden çıkar, hızlı bileşendeki hatalar büyümeye başlar, kestirim büyür ve kontrolcü $h$'yi yeniden küçültür. Adım, @fig:stf-robertson içindeki resmin (b) panelinde olduğu gibi kararlılık sınırının yakınında salınır ve birçok adım reddedilir. Program yine de doğru bir cevap üretir, çünkü kontrolcü hatayı küçük tutar. Yanlış olan yalnızca maliyettir: @fig:stf-opening içindeki resimde maliyet $\lambda$ ile doğrusal büyür, oysa kullanıcının istediği doğruluk sabit sayıda adım gerektirir.

## Çalışma tanımları

Katılığın tek ve kesin bir tanımı yoktur. Ad, C. F. Curtiss ve J. O. Hirschfelder'e [@curtiss1952] dayanır. Onlar, kapalı yöntemlerin kimyasal kinetiğin bazı problemlerini açık yöntemlerden çok daha ucuza çözdüğünü gördü. Şu çalışma tanımları kullanılmaktadır.

1. Bir aralıkta açık yöntemler, daha büyük adımlar kararsız olduğu için çözümün doğruluğunun gerektirdiğinden çok daha küçük adımlara ihtiyaç duyuyorsa, probleme o aralıkta **katı** (stiff) denir [@hairer1996, Kısım IV.1].
2. Gerçek kısmı negatif $\lambda_i$ özdeğerlerine sahip $y' = J y + g(t)$ doğrusal sistemi, katılık oranı $\max_i \lvert \operatorname{Re} \lambda_i \rvert / \min_i \lvert \operatorname{Re} \lambda_i \rvert$ büyük olduğunda katıdır.
3. Çözüm boyunca Jacobi matrisinin özdeğerleri alınarak, $(t_1 - t_0) \max_i \lvert \operatorname{Re} \lambda_i \rvert$ büyük olduğunda problem katıdır.

İlk tanım yararlı olandır, ama bir belirtiyi anlatır. İkincisi, @eq:stf-opening gibi skaler bir denklem için başarısız olur: bu denklemin tek özdeğeri $-\lambda$'dır ve oranı 1'dir, yine de $\lambda = 10^{4}$ için $[0, 10]$ üzerinde katıdır. Üçüncüsü daha yakındır, ama $J$, $t$ ile değiştiğinde ya da normalden uzak olduğunda $J(t)$'nin özdeğerleri tek başına kararlılığı belirlemez. Katılık ayrıca aralığa ve istediğimiz doğruluğa da bağlıdır. $[0, 10^{-3}]$ üzerinde, $\lambda = 10^{4}$ ile @eq:stf-opening problemi katı değildir, çünkü $y(0) \ne 1$ ise çözümü orada hızlı değişir ve doğruluk için küçük adımlar gerekir. Uygulamada, kapalı bir yöntem bir problemi çok daha az işle çözüyorsa o probleme katı deriz.

::: check chk:stf-stiffness
1. $y' = -1000 \, (y - \sin t)$ üzerinde açık Euler hangi $h$ adımları için kararlıdır? Kapalı Euler için ne olur?
2. @eq:stf-robertson sisteminin üç sağ tarafının toplamının 0 olduğunu kontrol edin.
3. Bir problemin Jacobi matrisinin $[0, 100]$ üzerinde $-1$ ve $-10^{6}$ özdeğerleri var. Kararlılık aralığı $[-2.8, 0]$ olan açık bir yöntem için gereken adım nedir ve bu kaç adım eder?
:::
