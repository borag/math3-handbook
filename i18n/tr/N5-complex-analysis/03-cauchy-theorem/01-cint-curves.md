---
title: Düzlemde eğriler
source: content/N5-complex-analysis/03-cauchy-theorem/01-cint-curves.md
source_hash: "419598f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2, Bölüm 12, $\mathbb{R}^n$ içindeki her [[piecewise-smooth-curve]] boyunca vektör alanlarının integralini alır. Bu bölümde düzlem $\mathbb{C}$'dir ve eğri, gerçek değişkenli ve karmaşık değerli bir fonksiyondur. Bu kısım, sonraki kısımların kullandığı gösterimi ve eğriler üzerindeki işlemleri belirler.

## Karmaşık fonksiyonlar olarak eğriler

$\mathbb{C}$ içinde bir eğri, sürekli bir $\gamma \colon [a, b] \to \mathbb{C}$ dönüşümüdür. $\gamma(t) = x(t) + i y(t)$ yazarız; burada $x$ ve $y$ gerçek fonksiyonlardır. Böylece $\gamma$, $\mathbb{R}^2$ içindeki $t \mapsto (x(t), y(t))$ eğrisi olur. $x$ ve $y$, $C^1$ sınıfından ise eğri de $C^1$ sınıfındandır ve türevi şöyledir:
$$ \gamma'(t) = x'(t) + i y'(t) = \lim_{h \to 0} \frac{\gamma(t + h) - \gamma(t)}{h} , $$ {#eq:cint-curve-derivative}
burada $h$ gerçektir. Bu, N2'deki hız vektörünün karmaşık sayı olarak yazılmış hâlidir. $a = t_0 < t_1 < \dots < t_k = b$ biçiminde bir bölüntü varsa ve $\gamma$ her $[t_{j-1}, t_j]$ üzerinde, uçlarda tek yönlü türevleriyle birlikte, $C^1$ sınıfından ise eğri parçalı pürüzsüzdür (@def:piecewise-smooth-curve). $\gamma(a) = \gamma(b)$ olduğunda eğri bir [[closed-curve|kapalı eğridir]]. $\gamma([a, b])$ görüntüsüne $\gamma$'nın izi denir ve onu $\gamma^*$ ile gösteririz. @thm:mcont-compact-image gereğince iz, kompakt bir kümedir.

Bundan sonra, aksini söylemedikçe eğri parçalı pürüzsüzdür. Gerçek değişkenli, karmaşık değerli fonksiyonların türev kuralları, gerçek ve sanal kısımlara uygulanan gerçek fonksiyon kurallarıdır. Çarpım kuralı geçerlidir. $\gamma(t)$ noktasında karmaşık türevi olan bir $F$ fonksiyonu için $\frac{d}{dt} F(\gamma(t)) = F'(\gamma(t)) \gamma'(t)$ zincir kuralı da N1'deki ispatla geçerlidir.

Dört eğri defalarca karşımıza çıkacak.

- $[z_0, z_1]$ doğru parçası, $0 \le t \le 1$ için $\gamma(t) = z_0 + t(z_1 - z_0)$ eğrisidir ve $\gamma'(t) = z_1 - z_0$'dır.
- Merkezi $c$, yarıçapı $r > 0$ olan $C(c, r)$ çemberi, $0 \le t \le 2\pi$ için $\gamma(t) = c + r e^{it}$ eğrisidir ve saat yönünün tersine bir kez dolaşılır. Burada $e^{it} = \cos t + i \sin t$'dir ve Bölüm 2'ye göre $\gamma'(t) = i r e^{it}$'dir.
- $[z_0, z_1, \dots, z_m]$ çokgeni, $[z_{j-1}, z_j]$ doğru parçaları boyunca birbiri ardına ilerler. $z_m = z_0$ olduğunda kapalıdır.
- Köşeleri $z_0, z_1, z_2$ olan bir $T$ üçgeninin $\partial T$ sınırı, $[z_0, z_1, z_2, z_0]$ kapalı çokgenidir.

Burada üçgen kapalı bir kümedir: üç köşesinin dışbükey örtüsüdür, dolayısıyla iç bölgesini ve sınırını içerir. $\partial T$'nin yönlendirmesi köşelerin sırasına bağlıdır ve sırayı değiştirmek yönlendirmeyi tersine çevirebilir.

## Ters ve birleştirilmiş eğriler

$\gamma \colon [a, b] \to \mathbb{C}$ eğrisinin ters eğrisi $-\gamma$'dır ve $(-\gamma)(t) = \gamma(a + b - t)$ ile tanımlanır. Aynı ize sahiptir ve ters yönde ilerler. $\gamma_1$ eğrisi $\gamma_2$'nin başladığı yerde bitiyorsa, $\gamma_1 + \gamma_2$ birleştirilmiş eğrisi, N2'deki gibi önce $\gamma_1$ boyunca, sonra $\gamma_2$ boyunca ilerler. @fig:cint-curves iki işlemi de gösteriyor.

::: figure fig:cint-curves {fig=n5-cint-curves width=1}
(a) $\gamma_1 = [0, 2]$ doğru parçası ve $C(1, 1)$ çemberinin $2$'den $0$'a giden, $\gamma_2$ adlı üst yarısı. Birleştirilince uzunluğu $2 + \pi \approx 5.142$ olan $\gamma_1 + \gamma_2$ kapalı eğrisini oluştururlar. (b) Aynı çember yayı ve onun, aynı iz üzerinde $0$'dan $2$'ye giden $-\gamma_2$ tersi. Her ikisi de görülebilsin diye ters eğri yayın biraz içinde çizilmiştir.
:::

Kapalı eğriler için, $\gamma_1$ ve $\gamma_2$ kesişmiyorsa $\gamma_1 + \gamma_2$ gibi biçimsel toplamlara da izin veririz. @sec:cint-general içindeki çevrimler bu toplamlara bir anlam verir. O zamana kadar eğrilerin toplamı, birleştirilmiş bir eğridir.

## Yeniden parametrizasyon

$\varphi \colon [c, d] \to [a, b]$, $C^1$ sınıfından olan ve $\varphi' > 0$ koşulunu sağlayan birebir örten bir dönüşüm olsun. O zaman $\gamma \circ \varphi$, $\gamma$'nın bir yeniden parametrizasyonudur. Aynı noktalardan aynı sırayla, ama başka bir hızla geçer. Örneğin $C(0, 1)$, $[0, 2\pi]$ üzerinde $e^{it}$'dir ve $[0, 1]$ üzerinde $e^{2\pi i s}$, $\varphi(s) = 2\pi s$ ile onun bir yeniden parametrizasyonudur. $\varphi' < 0$ olduğunda bileşke eğri ters yönde ilerler ve $-\gamma$'nın bir yeniden parametrizasyonu olur.

$[0, 2\pi]$ üzerinde $e^{2it}$ eğrisi, $C(0, 1)$'in bir yeniden parametrizasyonu değildir. Çemberin çevresinde iki kez döner ve @sec:cint-index içindeki indis iki eğriyi birbirinden ayırır.

## Uzunluk

Parçalı pürüzsüz bir eğrinin uzunluğu şudur:
$$ L(\gamma) = \int_a^b |\gamma'(t)| \, dt = \sum_{j=1}^{k} \int_{t_{j-1}}^{t_j} \sqrt{x'(t)^2 + y'(t)^2} \, dt , $$ {#eq:cint-length}
bu, N2'deki [[arc-length|yay uzunluğudur]]. $[z_0, z_1]$ doğru parçasının uzunluğu $|z_1 - z_0|$'dır ve $C(c, r)$ çemberinin uzunluğu $\int_0^{2\pi} |i r e^{it}| \, dt = 2\pi r$'dir. Bir çokgenin uzunluğu, doğru parçalarının uzunluklarının toplamıdır.

$t = \varphi(s)$ değişken değiştirmesi sayesinde yeniden parametrizasyon uzunluğu değiştirmez. Ters eğrinin uzunluğu aynıdır ve $L(\gamma_1 + \gamma_2) = L(\gamma_1) + L(\gamma_2)$'dir.

::: check chk:cint-curves
1. $1$'den $i$'ye giden doğru parçasını ve $-1$ merkezli, yarıçapı $2$ olan çemberi $t$'nin fonksiyonları olarak yazın ve türevlerini hesaplayın.
2. $[0, 2\pi]$ üzerinde $\gamma(t) = e^{-it}$ eğrisi, $C(0, 1)$'in mi yoksa $-C(0, 1)$'in mi yeniden parametrizasyonudur?
3. Köşeleri $0$, $3$ ve $4i$ olan üçgenin sınırının uzunluğunu bulun.
:::
