---
title: Formal bir seri ne zaman bir fonksiyondur
source: content/D1-discrete-mathematics/07-generating-functions/07-gf-convergence.md
source_hash: "9ebbed5d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar $x$ bir semboldü ve bu bölümün hiçbir teoremi onun için bir değer gerektirmedi. Birçok üreteç fonksiyon aynı zamanda gerçek değişkenli bir fonksiyondur ve analiz bu durumda daha fazlasını verir: bilinen fonksiyonlar için N1 formülleri ve katsayıların büyüklüğüne ilişkin tahminler. Bu kısım N1 Bölüm 15'e bir bağlantıdır. Kitabın başka hiçbir yeri ona dayanmaz.

## Yakınsaklık yarıçaplı formal seriler {#sec:gf-convergence-link link=N1}

$A(x) = \sum a_n x^n$, [[radius-of-convergence|yakınsaklık yarıçapı]] $R$ pozitif olan bir formal kuvvet serisi olsun (@def:radius-of-convergence). O zaman [[power-series|kuvvet serisi]], $\lvert x \rvert < R$ için $f_A(x) = \sum a_n x^n$ fonksiyonunu tanımlar. N1 Bölüm 15'in üç sonucu, bu bölümdeki formal işlemlerin bu fonksiyonlar üzerindeki işlemlerle uyuştuğunu söyler:

- $A$ ve $B$ pozitif yarıçaplıysa, kuvvet serilerinin çarpımı (@prop:ps-product) gereğince formal çarpım $AB$ de pozitif yarıçaplıdır ve 0'ın yakınında $f_{AB} = f_A f_B$ olur; toplamlar için de aynısı geçerlidir;
- formal türev $A'$ aynı yarıçapa sahiptir ve $f_{A'} = (f_A)'$ olur (@thm:power-series-differentiable);
- 0'ın yakınında aynı fonksiyonu tanımlayan iki serinin katsayıları aynıdır (@cor:ps-uniqueness).

Dolayısıyla 0'ın yakınında fonksiyonlar arasındaki bir özdeşlik, formal seriler arasında da bir özdeşlik verir. Özdeşlikteki bütün serilerin yarıçapları pozitifse karşıtı da geçerlidir. Örneğin [[exponential-function|üstel fonksiyon]] serisine göre (@ex:ps-exp-sin-cos) her $x$ için $f_E(x) = e^x$ olur ve @prop:gf-exp-add, $e^{ax} e^{bx} = e^{(a+b)x}$ kuralına dönüşür. $\frac{1}{1 - cx}$ formal serisi, $\lvert x \rvert < 1/\lvert c \rvert$ için bir [[geometric-series|geometrik seri]]nin toplamıdır.

## Yarıçap büyümeyi söyler {#sec:gf-radius-growth link=N1}

Oran formülüne göre (@prop:ps-ratio-radius), $\lvert a_{n+1}/a_n \rvert$ bir $L > 0$ limitine yakınsıyorsa $R = 1/L$ olur. Yani yarıçap, katsayıların ne kadar hızlı büyüdüğünü ölçer.

- Fibonacci sayıları için $F_{n+1}/F_n$ oranı $\phi$'ye yakınsar, bu yüzden @eq:gf-fibonacci serisinin yarıçapı $1/\phi = \phi - 1 \approx 0.618$ olur. Bu, $1 - x - x^2$ polinomunun 0'a en yakın köküdür ve $\frac{x}{1 - x - x^2}$ fonksiyonu orada tanımlı değildir. N1 bu seriyi @ex:ps-fibonacci içinde ele alır.
- Catalan sayıları için, @eq:gf-catalan-ratio gereğince $C_{n+1}/C_n = \frac{4n + 2}{n + 2}$ oranı 4'e yakınsar, bu yüzden $R = \frac14$ olur.
- Bölüntü sayıları için $p(n) \ge 1$ olduğundan @eq:gf-euler-product serisinin yarıçapı en çok 1'dir. @exr:gf-partition-radius bunun tam olarak 1 olduğunu gösterir: $p(n)$, her $c > 1$ için $c^n$'den daha yavaş büyür.
- Faktöriyeller için $\sum n! \, x^n$ sıradan serisinin yarıçapı 0'dır. Hiçbir fonksiyon tanımlamaz, yine de Kısım 6'daki formal yöntem onunla çalıştı. Düzensiz sıralamaların üstel serisi $\frac{E(-x)}{1 - x}$ ise 1 yarıçaplıdır ve $\frac{e^{-x}}{1 - x}$ fonksiyonudur. $D_n/n!$ katsayıları, Bölüm 5'in gösterdiği gibi $e^{-1}$'e yakınsar (@prop:ie-derangement-limit).

## Fonksiyon olarak Catalan serisi {#sec:gf-catalan-function link=N1}

@thm:catalan-formula ispatında $D(x) = 1 - 2x C(x)$ serisi kullanıldı: $D(x)^2 = 1 - 4x$ ve sabit terim 1. Bu iki özelliği olan tek bir formal seri vardır. Gerçekten, $G^2 = H^2$ ise ve hem $G$ hem $H$ sabit terimi 1 olan serilerse, $(G - H)(G + H) = 0$ olur. $G + H$ serisinin sabit terimi 2'dir, bu yüzden bir tersi vardır (@prop:gf-inverse) ve $G = H$ çıkar. $\alpha = \frac12$ ile binom serisi (@thm:binomial-series) gereğince, $\sqrt{1 - 4x}$ fonksiyonu $\lvert x \rvert < \frac14$ için sabit terimi 1 olan ve karesi $1 - 4x$ olan bir kuvvet serisidir. Teklikten dolayı katsayıları $D$'nin katsayılarıdır:
$$ D(x) = \sum_{n \ge 0} \binom{1/2}{n} (-4)^n x^n , \qquad C_n = -\frac12 \, d_{n+1} = -\frac12 \binom{1/2}{n+1} (-4)^{n+1} . $$
N1'in $\binom{1/2}{n+1}$ katsayısı (@def:ps-binomial-series), @exr:gf-catalan-binomial alıştırmasında kontrol etmeniz istendiği gibi, $\frac{1}{n+1}\binom{2n}{n}$ değerini geri getirir. Fonksiyonlar olarak şu eşitlik geçerlidir:
$$ C(x) = \frac{1 - \sqrt{1 - 4x}}{2x} \qquad \text{şu değerler için: } 0 < \lvert x \rvert < \tfrac14 , $$
Bu, @eq:gf-catalan-equation denkleminin ikinci dereceden denklem formülüyle verilen ve işareti $C(0) = 1$ olacak biçimde seçilmiş çözümüdür.

::: check chk:gf-convergence
1. Permütasyonların $\sum n! \, x^n/n!$ üstel üreteç fonksiyonunun yakınsaklık yarıçapı kaçtır?
2. $\frac{1}{(1 - 2x)(1 - 3x)}$ ifadesinin yarıçapı kaçtır?
3. $\binom{1/2}{2}$ değerini hesaplayın ve $-\frac12 \binom{1/2}{2} (-4)^2 = C_1$ olduğunu kontrol edin.
:::
