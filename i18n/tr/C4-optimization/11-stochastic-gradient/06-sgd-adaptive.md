---
title: "Uyarlamalı adımlar ve momentum"
source: content/C4-optimization/11-stochastic-gradient/06-sgd-adaptive.md
source_hash: "499017bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

SGD bütün koordinatlar için tek bir adım uzunluğu kullanır. Koordinatların ölçekleri farklı olduğunda, Bölüm 6'daki gradyan inişinde olduğu gibi, en dik koordinat için güvenli olan bir adım en düz koordinat için fazla kısadır. Bu kısmın yöntemleri her koordinata, o ana kadar görülen gradyanlardan hesaplanan kendi adımını verir.

## AdaGrad

::: definition def:sgd-adagrad (AdaGrad)
$g_0, g_1, \dots$, bir çalıştırmanın elemanları $g_{k,j}$ olan stokastik gradyanları olsun. $\eta > 0$ adımını ve küçük bir $\epsilon > 0$ sayısını kullanan **AdaGrad** yöntemi her $j$ koordinatını şöyle günceller:
$$ x_{k+1,j} = x_{k,j} - \frac{\eta}{\sqrt{G_{k,j}} + \epsilon}\, g_{k,j} , \qquad G_{k,j} = \sum_{s=0}^{k} g_{s,j}^2 . $$ {#eq:sgd-adagrad}
:::

::: lean def:sgd-adagrad
:::

::: algorithm alg:sgd-adagrad (AdaGrad) {lean="none: the routine uses random gradients and floating point numbers, so its output has no exact value to prove"}
Girdi: stokastik gradyanlar için bir kural, bir $x_0$ başlangıç noktası, $\eta$ adımı, $\epsilon$ sayısı ve bir $K$ adım sayısı.
1. $j = 1, \dots, d$ için $G_{-1,j} = 0$ olsun
2. $k = 0, \dots, K - 1$ için:
3. | $x_k$ noktasında bir $g_k$ stokastik gradyanı hesaplayın
4. | $j = 1, \dots, d$ için $G_{k,j} = G_{k-1,j} + g_{k,j}^2$ ve $x_{k+1,j} = x_{k,j} - \eta\, g_{k,j} / (\sqrt{G_{k,j}} + \epsilon)$ olsun
5. $x_K$ döndürün
:::

`examples/C4/stochastic/` içindeki `AdaGrad` fonksiyonu bu adımları izler.

$j$ koordinatının adımı yaklaşık $\eta / \sqrt{G_{k,j}}$'dir. Gradyanları büyük olan bir koordinat kısa bir adım, gradyanları küçük olan bir koordinat uzun bir adım alır. $g_{s,j}$ elemanlarının büyüklüğü bütün $s$ değerleri için yaklaşık aynıysa $G_{k,j}$, $k$ gibi büyür ve adım $1/\sqrt{k}$ gibi azalır; bu, @thm:sgd-convex-rate teoremindeki adımın $1/\sqrt{K}$ mertebesine yakındır. Bir metin modelindeki seyrek bir sözcük gibi, nadiren sıfırdan farklı olan bir koordinat uzun adımını korur.

[@duchi2011] çalışmasındaki sınır, fonksiyonun her adımda değişebildiği çevrimiçi öğrenme için geçerlidir. Biz onu sabit bir dışbükey fonksiyon için ifade ediyoruz. Sınır, yöntemin izdüşümlü biçimini kullanır. Bu biçim her adımdan sonra yinelemeyi bir $X$ kümesinin en yakın noktasına, Öklid normuna göre değil, karesi $\sum_j \sqrt{G_{k,j}}\, z_j^2$ olan ağırlıklı norma göre taşır. Bir kutu üzerinde bu, koordinat koordinat kırpmadır.

::: theorem thm:sgd-adagrad-rate (AdaGrad'ın hızı) {lean="none: Mathlib has no convergence rates for adaptive methods"}
$f$ dışbükey olsun, $X$ bir $x^*$ minimum noktasını içeren kapalı bir dışbükey küme olsun ve $D_\infty$, $x, y \in X$ için $\lVert x - y \rVert_\infty$ üzerinde bir üst sınır olsun. Bu ağırlıklı normda $X$ üzerine izdüşürülen AdaGrad'ı $\eta = D_\infty / \sqrt{2}$ ile, yansız stokastik gradyanlarla $T$ adım çalıştırın ve $\bar x_T$, $x_0, \dots, x_{T-1}$ noktalarının ortalaması olsun. O zaman
$$ \mathbb{E} f(\bar x_T) - f^* \le \frac{\sqrt{2}\, D_\infty}{T}\, \mathbb{E} \sum_{j=1}^d \Big( \sum_{k=0}^{T-1} g_{k,j}^2 \Big)^{1/2} . $$ {#eq:sgd-adagrad-rate}
:::

Bütün $\lVert g_k \rVert^2 \le G^2$ ise Cauchy-Schwarz eşitsizliği toplamı $\sqrt{d T}\, G$ ile sınırlar ve hız, SGD'de olduğu gibi $O(1/\sqrt{T})$ olur. Gradyanların elemanlarının çoğu sıfır olduğunda sınır bundan çok daha küçük olabilir. $\eta$ adımı $D_\infty$'u kullanır ama gradyanlar üzerinde bir sınır kullanmaz.

$G_{k,j}$ toplamı yalnızca büyür, bu yüzden AdaGrad'ın adımları yalnızca azalır. Bir sinir ağının kaybı gibi dışbükey olmayan bir fonksiyonda bu, yöntemi fazla erken durdurabilir. T. Tieleman ve G. Hinton'ın 2012'de bir derste önerdiği RMSProp, toplamın yerine üstel ağırlıklı bir ortalama, $v_{k,j} = \beta v_{k-1,j} + (1 - \beta) g_{k,j}^2$, koyar; böylece eski gradyanlar unutulur.

## Adam

::: definition def:sgd-adam (Adam)
$\alpha > 0$, $0 \le \beta_1 < 1$, $0 \le \beta_2 < 1$ ve $\epsilon > 0$ olsun. **Adam** yöntemi $m_0 = v_0 = 0$ ile başlar ve $k = 1, 2, \dots$ numaralı adımda, $x_{k-1}$ noktasındaki $g_k$ stokastik gradyanıyla, her $j$ koordinatı için şunları hesaplar:
$$ m_{k,j} = \beta_1 m_{k-1,j} + (1 - \beta_1) g_{k,j} , \qquad v_{k,j} = \beta_2 v_{k-1,j} + (1 - \beta_2) g_{k,j}^2 , $$ {#eq:sgd-adam-moments}
$$ x_{k,j} = x_{k-1,j} - \alpha\, \frac{m_{k,j} / (1 - \beta_1^k)}{\sqrt{v_{k,j} / (1 - \beta_2^k)} + \epsilon} . $$ {#eq:sgd-adam-step}
:::

::: lean def:sgd-adam
:::

Programların çoğu [@kingma2015] çalışmasındaki $\beta_1 = 0.9$, $\beta_2 = 0.999$ ve $\epsilon = 10^{-8}$ değerlerini kullanır. $m_k$ sayısı geçmiş gradyanların üstel ağırlıklı bir ortalamasıdır, dolayısıyla momentum verir. $v_k$ sayısı RMSProp'un kareler ortalamasıdır. $1 - \beta_1^k$ ve $1 - \beta_2^k$ bölenleri sıfırdan başlamayı düzeltir: bütün $g_k$'ler $g$'ye eşitse $m_k = (1 - \beta_1^k) g$ olur, yani düzeltilmiş ortalama $g$'dir.

::: algorithm alg:sgd-adam (Adam) {lean="none: the routine uses random gradients and floating point numbers, so its output has no exact value to prove"}
Girdi: stokastik gradyanlar için bir kural, bir $x_0$ başlangıç noktası, $\alpha$ adımı, $\beta_1$ ve $\beta_2$ ağırlıkları, $\epsilon$ sayısı ve bir $K$ adım sayısı.
1. $m = 0$ ve $v = 0$ olsun
2. $k = 1, \dots, K$ için:
3. | $x_{k-1}$ noktasında bir $g$ stokastik gradyanı hesaplayın
4. | eleman eleman $m = \beta_1 m + (1 - \beta_1) g$ ve $v = \beta_2 v + (1 - \beta_2) g^2$ olsun
5. | $\hat m = m / (1 - \beta_1^k)$ ve $\hat v = v / (1 - \beta_2^k)$ olsun
6. | eleman eleman $x_k = x_{k-1} - \alpha\, \hat m / (\sqrt{\hat v} + \epsilon)$ olsun
7. $x_K$ döndürün
:::

`examples/C4/stochastic/` içindeki `Adam` fonksiyonu adımları $0$'dan sayar, bu yüzden düzeltmeleri $k + 1$ kuvvetini kullanır.

@fig:sgd-adaptive içindeki resim üç yöntemi, verinin ikinci sütunu birincisinden yirmi kat küçük olan iki değişkenli bir en küçük kareler probleminde karşılaştırır. Hesse matrisinin özdeğerleri $0.000819$ ve $0.344$'tür, yani koşul sayısı yaklaşık $420$'dir. $0.5$ adımlı SGD, düz yönde ilerlemeye başlamadan önce yaklaşık $1000$ adım atar. AdaGrad düz koordinata daha uzun bir adım verir ve $1000$ adımdan sonra yaklaşık $600$ kat daha yakındır. Adam da başlangıçta hızlıdır. $\alpha$ adımı azalmaz, bu yüzden farkı sonra, sabit adımlı SGD'de olduğu gibi, bir tabana yükselir.

::: figure fig:sgd-adaptive {fig=c4-sgd-adaptive width=1}
$\mathbb{R}^2$ içinde $n = 1000$ satırı ve $1$ ile $0.05$ sütun ölçekleri olan, koşul sayısı $420$ olan bir en küçük kareler probleminde, $x_0 = 0$ noktasından $50$ çalıştırma üzerinden $f(x_k) - f^*$ ortalama farkı, logaritmik ölçeklerde. $0.5$ adımlı SGD, $1000$ adımdan sonra $2.0 \cdot 10^{-2}$'dedir ve $4.4 \cdot 10^{-5}$ tabanına $k = 10^4$ yakınında ulaşır. $\eta = 0.5$ ile AdaGrad $1000$ adımdan sonra $3.2 \cdot 10^{-5}$'tedir. $\alpha = 0.05$, $\beta_1 = 0.9$ ve $\beta_2 = 0.999$ ile Adam $1000$ adımdan sonra $6.7 \cdot 10^{-5}$'tedir ve sonra $k = 20\,000$'de $3.3 \cdot 10^{-4}$'e yükselir.
:::

## Ne biliniyor

Sabit ağırlıklı Adam için bütün dışbükey problemlerde geçerli böyle bir sınır yoktur. S. Reddi, S. Kale ve S. Kumar, onun başarısız olduğu tek değişkenli dışbükey bir problem verdi [@reddi2018]. Küme $X = [-1, 1]$'dir ve $t$ numaralı adımdaki kayıp, $t$ sayısı $3$'ün bir katından $1$ fazla olduğunda $Cx$, öteki durumlarda $-x$'tir; burada $C > 2$'dir. Üç adımda kayıpların toplamı $(C - 2)x$ olur, dolayısıyla en iyi nokta $x = -1$'dir. $\beta_1 = 0$ ve $\beta_2 = 1/(1 + C^2)$ ile ölçekleme, seyrek gelen büyük $C$ gradyanını aynı büyüklükte bir niceliğe böler. O zaman her adım $x$'i aynı mertebede bir miktar hareket ettirir ve her üç adımdan sağa doğru olan ikisi ağır basar. Adam, azalan $\alpha/\sqrt{t}$ adımlarıyla bile $X$'in en kötü noktası olan $x = 1$'e gider. Aynı yazarlar, adımlar yalnızca azalabilsin diye o ana kadarki en büyük $v$'ye bölen AMSGrad'ı önerdi.

Uygulamada yöntemler, bu bölümün teoremlerinin geçerli olmadığı dışbükey olmayan problemlerde kullanılır. Orada varsayılan ağırlıklarıyla Adam ve momentumlu SGD iki yaygın seçimdir. @def:nest-heavy-ball tanımındaki ağır top yönteminin stokastik biçimi şu adımı atar:
$$ x_{k+1} = x_k - \alpha g_k + \beta (x_k - x_{k-1}) , $$ {#eq:sgd-heavy-ball}
burada $g_k$, $x_k$ noktasındaki bir stokastik gradyandır. Gürültü varken momentum, @thm:nest-heavy-ball-quadratic teoremindeki hızlanmayı genelde korumaz. Gürültünün baskın olduğu evrede yöntem kabaca $\alpha / (1 - \beta)$ adımlı SGD gibi davranır, çünkü sabit bir gradyan $x$'i limitte her adımda $\alpha g / (1 - \beta)$ kadar hareket ettirir. Adımlar ve ağırlıklar denemeyle, çoğu zaman @sec:sgd-minibatch kısmındaki gibi birkaç dönemden sonra azalan bir adımla ayarlanır [@bottou2018].

::: check chk:sgd-adaptive
$\epsilon = 0$ alın. Gradyanın büyüklüğü ne olursa olsun, AdaGrad'ın ilk adımının $g_{0,j} \neq 0$ olan her koordinatı $-\eta\, \operatorname{sign}(g_{0,j})$ kadar, Adam'ın ilk adımının ise $-\alpha\, \operatorname{sign}(g_{1,j})$ kadar hareket ettirdiğini gösterin.
:::
