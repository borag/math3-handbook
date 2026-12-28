---
title: En iyi testlerden güven kümeleri
source: content/P7-mathematical-statistics/04-optimal-tests/08-umpt-confidence.md
source_hash: "93afcdc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir güven aralığı gerçek değeri kapsamalı, birçok yanlış değeri ise kapsamamalıdır. @thm:hyt-duality içindeki ikilik gereğince ikinci dilek, güç için bir dilektir.

## Doğru güven kümeleri

$\gamma = \gamma(\theta)$, değerleri bir $\Gamma \subseteq \mathbb{R}$ Borel kümesinde olan ve bilmek istediğimiz sayı olsun. Her $x$ verisi için $C(x) \subseteq \Gamma$, $\{(x, \gamma') : \gamma' \in C(x)\}$ ölçülebilir olacak biçimde bir küme olsun. Bütün $\theta$'lar için $P_\theta(\gamma(\theta) \in C(X)) \ge 1 - \alpha$ ise bu, $1 - \alpha$ düzeyinde bir güven kümesidir.

::: definition def:umpt-accurate (Doğru güven kümeleri)
$1 - \alpha$ düzeyindeki bir $C$ güven kümesi, bu düzeydeki başka her $C'$ kümesi için, bütün $\theta$'lar ve $\gamma' \ne \gamma(\theta)$ olan bütün $\gamma' \in \Gamma$ için şu koşulu sağlıyorsa bir **düzgün en doğru güven kümesi**dir (uniformly most accurate confidence set):
$$ P_\theta \big( \gamma' \in C(X) \big) \le P_\theta \big( \gamma' \in C'(X) \big) . $$ {#eq:umpt-accurate}
Bu $\theta$ ve $\gamma'$ için $P_\theta(\gamma' \in C(X)) \le 1 - \alpha$ ise küme *yansızdır*. Yansız ise ve her yansız $C'$ için @eq:umpt-accurate geçerliyse *yansız kümeler arasında en doğrudur*.
:::

Tek yönlü sınırlar için @eq:umpt-accurate yalnızca $\gamma(\theta)$'nın bir yanındaki $\gamma'$ için istenir.

::: theorem thm:umpt-accurate (En iyi testler en doğru kümeleri verir) {lean="none: Mathlib has no optimal tests"}
$0 < \alpha < 1$ olsun. Her $\gamma' \in \Gamma$ için $\phi_{\gamma'}$, $\gamma(\theta) = \gamma'$ hipotezinin $\gamma(\theta) \ne \gamma'$ karşısında $0$ ve $1$ değerli bir testi ve $C(x) = \{\gamma' : \phi_{\gamma'}(x) = 0\}$ yukarıdaki gibi ölçülebilir olsun. Her $\phi_{\gamma'}$ $\alpha$ düzeyinde UMPU ise $C$, $1 - \alpha$ düzeyindeki yansız kümeler arasında en doğrudur. Her $\phi_{\gamma'}$ UMP ise $C$ düzgün en doğrudur.
:::

::: proof
$\gamma' \in C(X)$ olayı, $\phi_{\gamma'}$'nün reddetmediğini söyler. Demek ki olasılığı $1 - E_\theta \phi_{\gamma'}$'dür. Testlerin düzeyi $C$'nin düzeyini verir ve testler yansız olduğu için $C$ yansızdır. $C'$, $1 - \alpha$ düzeyinde yansız bir küme olsun. Her $\gamma'$ için, $\gamma' \notin C'(x)$ iken reddeden testin düzeyi $\alpha$'dır ve test yansızdır. Demek ki $\gamma(\theta) \ne \gamma'$ olan her $\theta$ noktasında gücü en çok $\phi_{\gamma'}$'nün gücü kadardır. Bu, @eq:umpt-accurate eşitsizliğidir. UMP testler için “yansız” sözcüğünü çıkarın.
:::

Varyansı bilinmeyen normal veriler ve $\gamma(m, \sigma) = m$ için @prop:umpt-t önermesindeki testler $\bar X \pm t_{n - 1, \alpha/2} \, s/\sqrt n$ aralığını verir. Bu aralık yansız kümeler arasında en doğrudur.

## Ortalama uzunluk

::: proposition prop:umpt-pratt (Pratt özdeşliği) {lean="none: a use of Tonelli's theorem, MeasureTheory.lintegral_lintegral_swap"}
$\lvert C(x) \rvert$, $C(x)$'in uzunluğu, yani Lebesgue ölçüsü olsun. O zaman her $\theta$ için
$$ E_\theta \lvert C(X) \rvert = \int_{\Gamma \setminus \{\gamma(\theta)\}} P_\theta \big( \gamma' \in C(X) \big) \, d\gamma' , $$ {#eq:umpt-pratt}
burada iki taraf da $\infty$ olabilir.
:::

::: proof
Uzunluk $\int_\Gamma \mathbf{1}\{\gamma' \in C(x)\} \, d\gamma'$'dür. İntegrali alınan fonksiyon $(x, \gamma')$'ye göre ölçülebilirdir ve en az $0$'dır. Demek ki Tonelli teoremi (@thm:fub-tonelli), değer $\infty$ olduğunda da, integral ile ortalamanın yerini değiştirmemize izin verir. Tek bir nokta olan $\gamma(\theta)$'nın ölçüsü $0$'dır.
:::

Demek ki yanlış değerleri seyrek kapsayan bir küme ortalamada kısadır [@pratt1961]. Daha doğru bir kümenin ortalama uzunluğu *her* $\theta$ noktasında en çok ötekininki kadardır, çünkü integrali alınan fonksiyon her $\gamma'$ için ondan büyük değildir. t aralığı için bu şunu söyler: her $(m, \sigma)$ çiftinde, $m$ için aynı düzeydeki bütün yansız güven kümeleri arasında ortalama uzunluğu en küçük olan odur. “Yansız” sözcüğü olmadan bu yanlıştır. Bunu görmek için bir $m_0$ sabitleyin. Her $m' \ne m_0$ için, $m'$'nün $\alpha$ büyüklüğündeki, $m_0$ yönünde reddeden tek yönlü t testini kullanın. Bu, aynı düzeyde bir küme verir. Gerçek ortalama $m_0$ ise bu küme her yanlış değeri t aralığından daha seyrek kapsar, bu yüzden oradaki ortalama uzunluğu daha küçüktür.

::: example ex:umpt-empty (En doğru bir küme boş olabilir)
$X$'in dağılımı $N(\theta, 1)$ olsun ve, bir parçacığın kütlesinde olduğu gibi, $\theta \ge 0$ olduğunu bildiğimizi varsayın. Her $\theta_0 \ge 0$ için, $X < \theta_0 - 1.645$ iken reddeden test $\theta \ge \theta_0$'ın $\theta < \theta_0$ karşısında $0.05$ düzeyinde UMP testidir. Kabul edilen değerler $C(x) = \{\theta_0 \ge 0 : \theta_0 \le x + 1.645\}$ kümesini oluşturur. $0.95$ düzeyindeki başka hiçbir küme, gerçek değerin üstündeki herhangi bir değeri daha küçük bir olasılıkla kapsamaz. @thm:umpt-accurate teoreminin ispatı bu tek yönlü testler için de geçerlidir. Ama $x = -2$ için küme boştur. $\theta = 0$ için bunun olasılığı $0.05$'tir. $0$ değerini her zaman eklersek küme hiçbir zaman boş olmaz ve gerçek değerin üstündeki her değeri önceki kadar sık kapsar, çünkü $0$ hiçbir zaman gerçek değerin üstünde değildir.
:::

::: check chk:umpt-confidence
1. $\sigma = 1$ ve $\bar X \pm 1.96/\sqrt n$ aralığı için, @eq:umpt-pratt içinde integrali alınan fonksiyon $m$ yakınında ve $m$'den uzakta nedir? İntegral nedir?
2. Normal veriler için $C$, veriye bakmadan, $1 - \alpha$ olasılıkla $[m_0 - 1, m_0 + 1]$ aralığı, değilse boş küme olsun. $C$ neden bir güven kümesi değildir?
3. $0$ değeri eklendikten sonra @ex:umpt-empty içindeki $C$ kümesine hangi testler karşılık gelir?
:::
