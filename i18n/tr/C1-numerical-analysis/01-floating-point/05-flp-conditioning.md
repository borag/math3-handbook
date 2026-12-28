---
title: Koşullanma
source: content/C1-numerical-analysis/01-floating-point/05-flp-conditioning.md
source_hash: "013a71ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f(x) = x - 1$ fonksiyonunu $x = 1.000001$ noktasında hesaplayın. Saklanan girdinin mutlak hatası $10^{-16}$ civarındadır, çıkarma @lem:flp-sterbenz gereğince kesindir ve $10^{-6}$ olan sonuç bu hatayı korur: bağıl hata $10^{-10}$ civarındadır. Hiçbir yöntem bundan daha iyisini yapamaz: saklanan girdinin kesin $f$ değeri zaten bu hataya sahiptir. Bu kısım, bir problemin verisindeki değişimleri ne kadar büyüttüğünü ölçer.

## Bağıl koşul sayısı

::: definition def:flp-condition-number (Bağıl koşul sayısı)
$f$, $x \ne 0$ noktasının yakınında tanımlı ve $f(x) \ne 0$ olan bir gerçek fonksiyon olsun. $f$'nin $x$ noktasındaki **bağıl koşul sayısı** (relative condition number) şu değerdir:
$$ \kappa_f(x) = \lim_{\varepsilon \to 0} \ \sup_{0 < \lvert \Delta x \rvert \le \varepsilon \lvert x \rvert} \frac{\lvert f(x + \Delta x) - f(x) \rvert / \lvert f(x) \rvert}{\lvert \Delta x \rvert / \lvert x \rvert} . $$ {#eq:flp-kappa}
Verisi $x \in \mathbb{R}^n$ ve sonucu $f(x) \in \mathbb{R}^m$ olan bir problem için, mutlak değerlerin yerine normlar konarak aynı formül $\kappa_f(x)$'i tanımlar.
:::

::: lean def:flp-condition-number
:::

Bu sayı, verideki küçük bir bağıl değişimin sonuçta en çok kaç katına çıkabileceğini gösterir. $\kappa_f(x)$ küçükse problem $x$ noktasında iyi koşulludur, büyükse kötü koşulludur. Büyük ya da küçük olması duyarlığa göre değerlendirilir: $\kappa = 10^{8}$ iken çift duyarlık yaklaşık 8 doğru basamak bırakır, tek duyarlık hiç bırakmaz.

::: proposition prop:flp-kappa-derivative (Türevlenebilir bir fonksiyonun koşul sayısı)
$f$, $x \ne 0$ noktasında türevlenebilir ve $f(x) \ne 0$ ise
$$ \kappa_f(x) = \Bigl\lvert \frac{x f'(x)}{f(x)} \Bigr\rvert . $$ {#eq:flp-kappa-derivative}
:::

::: proof
$f(x + \Delta x) - f(x) = f'(x) \Delta x + r(\Delta x) \Delta x$ yazalım. Burada $\Delta x \to 0$ iken $r(\Delta x) \to 0$ olur. O zaman @eq:flp-kappa içindeki oran şudur:
$$ \frac{\lvert f'(x) + r(\Delta x) \rvert \, \lvert \Delta x \rvert / \lvert f(x) \rvert}{\lvert \Delta x \rvert / \lvert x \rvert} = \Bigl\lvert \frac{x}{f(x)} \Bigr\rvert \, \lvert f'(x) + r(\Delta x) \rvert . $$
$\varepsilon \to 0$ iken $0 < \lvert \Delta x \rvert \le \varepsilon \lvert x \rvert$ üzerindeki supremum, $\lvert x f'(x)/f(x) \rvert$ değerine yakınsar.
:::

::: lean prop:flp-kappa-derivative
:::

::: example ex:flp-kappa-examples (Basit fonksiyonların koşul sayıları)
- $f(x) = x - 1$ için $\kappa_f(x) = \lvert x/(x - 1) \rvert$ olur. Bu değer $x = 1.000001$ noktasında, baştaki örnekte olduğu gibi $10^{6}$'dır.
- $f(x) = \sqrt{x}$ için her $x > 0$ değerinde $\kappa_f(x) = 1/2$ olur: karekök bağıl hataları yarıya indirir.
- $f(x) = e^{x}$ için $\kappa_f(x) = \lvert x \rvert$ olur, yani $e^{700}$ için $\kappa = 700$ bulunur.
- $b \mapsto A^{-1} b$ için A1'deki (@def:condition-number) [[condition-number|koşul sayısı]] $\kappa(A) = \lVert A \rVert \lVert A^{-1} \rVert$, her $b$ için @eq:flp-kappa içindeki çarpanı birden sınırlar (@thm:man-perturbation).
:::

Bir karşı örnek: @sec:flp-cancellation içindeki $f(x) = (1 - \cos x)/x^2$ için $f'(x) \approx -x/12$ olur, dolayısıyla $\kappa_f(x) \approx x^2/6$ çok küçüktür. @fig:flp-cancellation içindeki yanlış değerler problemden değil, kötü bir formülden gelmiştir.

## Bir polinomun kökleri

$r$, $p(x) = \sum_{k = 0}^{n} a_k x^k$ polinomunun basit bir kökü olsun. Küçük $\Delta a_k$ değerleri için $p(x) + \Delta a_k x^k$ polinomunun $r$ yakınında bir $r + \Delta r$ kökü vardır (@exr:flp-root-condition) ve $0 \approx p'(r) \Delta r + \Delta a_k r^k$ olduğundan
$$ \Delta r \approx - \frac{\Delta a_k \, r^{k}}{p'(r)} , \qquad \kappa = \Bigl\lvert \frac{a_k r^{k - 1}}{p'(r)} \Bigr\rvert , $$ {#eq:flp-root-shift}
bulunur. Burada $\kappa$, kökün $a_k$'nın fonksiyonu olarak bağıl koşul sayısıdır. Çift katlı bir kökün yakınında $p'(r) \approx 0$ olur ve $\Delta a_k$ değişimi kökü yaklaşık $\sqrt{\lvert \Delta a_k \rvert}$ kadar oynatır. Bu yüzden $b^2 \approx 4ac$ olduğunda hiçbir formül yardımcı olmaz.

J. Wilkinson, 1950'lerde birbirinden uzak köklerin de kötü koşullu olabileceğini buldu [@wilkinson1959]. Onun polinomu
$$ w(x) = (x - 1)(x - 2) \cdots (x - 20) = x^{20} - 210 x^{19} + 20615 x^{18} - \dots + 20! , $$ {#eq:flp-wilkinson}
biçimindedir ve $1, 2, \dots, 20$ gibi iyi ayrılmış köklere sahiptir. $-210$ katsayısını $-2^{-23}$ kadar değiştirin; bu, $5.7 \cdot 10^{-10}$ bağıl değişimdir. @eq:flp-root-shift gereğince $r$ kökü yaklaşık $2^{-23} r^{19}/w'(r)$ kadar kayar. $r = 5$ için bu değer $-7.2 \cdot 10^{-8}$'dir. $r = 16$ için $287$'dir ve $\kappa = 3.2 \cdot 10^{10}$ olur; bu, birinci mertebeden bir kestirimin çok dışındadır: @fig:flp-wilkinson içindeki resimde görüldüğü gibi kökler gerçek ekseni terk eder.

::: figure fig:flp-wilkinson {fig=c1-flp-wilkinson width=0.95}
Wilkinson'ın $w(x) = (x - 1) \cdots (x - 20)$ polinomunun, $x^{19}$'un $-210$ olan katsayısı $-2^{-23}$ kadar değiştirildikten sonraki kökleri, karmaşık düzlemde. İçi boş noktalar $w$'nin $1, \dots, 20$ kökleridir. On kök gerçek kalır: $1$'den $8.917$'ye kadar olanlar ve $20.847$. Diğer on kök beş karmaşık çift oluşturur; gerçek eksenden en çok uzaklaşan çift $16.73 \pm 2.81 i$'dir. Kökler 80 ondalık basamakla bulunmuştur.
:::

$w$'nin beş katsayısı çift duyarlıkta tam gösterilemez ve bunları yuvarlamak 14 kökünü $14.00055$'e kaydırır. Bu yüzden bu katsayıları saklayan hiçbir program tüm kökleri dört basamaktan fazla doğrulukla bulamaz: katsayılar, kökleri anlatmak için kötü bir yoldur. Bölüm 2 bir kökün koşullanmasına yeniden döner.

::: pitfall pit:flp-blame-algorithm
Kötü koşullu bir problem için algoritmayı suçlamayın. $\kappa_f(x) = 10^{12}$ ise, veriyi yuvarlamak yöntem ne olursa olsun $10^{-4}$ civarında bir hata verir. Önce koşul sayısını hesaplayın, sonra yöntemi değerlendirin.
:::

::: check chk:flp-conditioning
1. $f(x) = 1/x$ için ve çift duyarlıkta $\operatorname{fl}(\pi) \ne \pi$ olan $x = \pi$ noktasında $f(x) = \sin x$ için $\kappa_f(x)$ değerini bulun.
2. $f(x) = x - 1$ hangi $x$ değerleri için kötü koşulludur?
3. Yukarıdaki $a_{19}$ değişimi altında $w$'nin $20$ kökünün değişimini kestirmek için @eq:flp-root-shift kullanın.
:::
