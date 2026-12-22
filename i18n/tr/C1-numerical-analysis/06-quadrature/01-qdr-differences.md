---
title: Sonlu farklar
source: content/C1-numerical-analysis/06-quadrature/01-qdr-differences.md
source_hash: "972b6ac4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fonksiyonu minimize eden ya da $f(x) = 0$ denklemini Newton yöntemiyle çözen bir programın, elinde yalnızca $f$ için bir altprogram varken çoğu zaman $f'(x)$ değerine ihtiyacı olur. $f'(x) = \lim_{h \to 0} (f(x + h) - f(x))/h$ tanımı, küçük bir $h$ almayı önerir. $f = \exp$ için $x = 1$ ve $h = 10^{-4}$ alındığında bölüm $2.7184177$ çıkar, oysa $e = 2.7182818$: dört doğru basamak.

## Taylor teoreminden formüller

::: definition def:qdr-finite-difference (Sonlu fark formülü)
$k \ge 1$ olsun, $j_0 < j_1 < \dots < j_r$ tam sayılar ve $c_0, \dots, c_r$ gerçek sayılar olsun. $j_0, \dots, j_r$ şablonuyla ve $c_i$ katsayılarıyla verilen **sonlu fark formülü** (finite difference formula), $f^{(k)}(x)$ türevine şu ifadeyle yaklaşır:
$$ D_h f(x) = \frac{1}{h^{k}} \sum_{i = 0}^{r} c_i \, f(x + j_i h) . $$
Yeterince sürekli türevi olan her $f$ için $h \to 0$ iken $D_h f(x) - f^{(k)}(x) = O(h^{p})$ ise formülün mertebesi $p$'dir.
:::

::: lean def:qdr-finite-difference
:::

Birinci ve ikinci türev için üç temel örnek şunlardır:
$$ \frac{f(x + h) - f(x)}{h} , \qquad \frac{f(x + h) - f(x - h)}{2h} , \qquad \frac{f(x + h) - 2 f(x) + f(x - h)}{h^{2}} , $$ {#eq:qdr-basic-differences}
yani ileri fark, merkezi fark ve ikinci merkezi fark. Her formülün katsayıları Taylor teoreminden gelir. $f(x + jh) = \sum_{m} f^{(m)}(x) (jh)^{m}/m!$ açılımını yazın ve $\sum_i c_i f(x + j_i h)$ birleşiminde $f^{(k)}(x)$'in önündeki katsayının $h^{k}$, diğer düşük mertebeden türevlerin önündeki katsayıların 0 olmasını isteyin:
$$ \sum_{i = 0}^{r} c_i \, j_i^{m} = k! \, \delta_{mk} , \qquad m = 0, 1, \dots, r . $$ {#eq:qdr-difference-moments}
Bu, $j_i$ düğümleri farklı olan bir Vandermonde sistemidir (@def:itp-vandermonde), dolayısıyla tek bir çözümü vardır. $-1, 0, 1$ şablonu ve $k = 1$ için denklemler $c_0 + c_1 + c_2 = 0$, $-c_0 + c_2 = 1$ ve $c_0 + c_2 = 0$ olur, bu yüzden $c = (-\frac{1}{2}, 0, \frac{1}{2})$ bulunur: merkezi fark.

::: proposition prop:qdr-central-error (Farkların kesme hatası)
$f$, $[x - h, x + h]$ aralığını içeren bir aralıkta gerçek değerli olsun.

1. $f \in C^{2}$ ise bir $\xi \in (x, x + h)$ için $\dfrac{f(x + h) - f(x)}{h} - f'(x) = \dfrac{h}{2} f''(\xi)$ olur.
2. $f \in C^{3}$ ise bir $\xi \in (x - h, x + h)$ için $\dfrac{f(x + h) - f(x - h)}{2h} - f'(x) = \dfrac{h^{2}}{6} f'''(\xi)$ olur.
3. $f \in C^{4}$ ise bir $\xi \in (x - h, x + h)$ için $\dfrac{f(x + h) - 2f(x) + f(x - h)}{h^{2}} - f''(x) = \dfrac{h^{2}}{12} f^{(4)}(\xi)$ olur.
:::

::: proof
1. @thm:taylor-lagrange gereğince $f(x + h) = f(x) + h f'(x) + \frac{h^{2}}{2} f''(\xi)$ olur. $f(x)$'i çıkarın ve $h$'ye bölün.
2. @thm:taylor-lagrange gereğince $f(x \pm h) = f(x) \pm h f'(x) + \frac{h^{2}}{2} f''(x) \pm \frac{h^{3}}{6} f'''(\xi_\pm)$ olur; burada $\xi_+ \in (x, x + h)$ ve $\xi_- \in (x - h, x)$'tir. İki satırın farkı $2h$'ye bölününce $f'(x) + \frac{h^{2}}{6} \cdot \frac{1}{2} (f'''(\xi_+) + f'''(\xi_-))$ elde edilir. Sürekli $f'''$ fonksiyonunun iki değerinin ortalaması, ara değer teoremi gereğince, bu iki değer arasında bir $f'''(\xi)$ değeridir.
3. Aynı akıl yürütme bir terim daha ekleyerek uygulanır: iki açılımın 4. mertebeye kadar toplamı tek mertebeli terimleri götürür ve geriye $2 f(x) + h^{2} f''(x) + \frac{h^{4}}{24} (f^{(4)}(\xi_+) + f^{(4)}(\xi_-))$ kalır.
:::

::: lean prop:qdr-central-error
:::

Demek ki ileri farkın mertebesi 1, iki merkezi farkın mertebesi 2'dir. Merkezi fark, ileri farkla aynı sayıda, yani $f$'nin iki değerine mal olur ve simetri sayesinde bir mertebe kazanır.

```go file=examples/C1/quad/quad.go region=central
return (f(x+h) - f(x-h)) / (2 * h)
```

Richardson ekstrapolasyonu (@eq:num-richardson), N1'de yamuk kuralına uygulandığı gibi burada da uygulanır. Merkezi farkın hatası yalnızca çift kuvvetleri içeren $c_2 h^{2} + c_4 h^{4} + \dots$ biçimindedir, bu yüzden $(4 D_{h/2} - D_h)/3$ ifadesinin mertebesi 4'tür. Şablon biçiminde bu ifade $(f(x - 2h) - 8 f(x - h) + 8 f(x + h) - f(x + 2h))/(12 h)$ olur ve bu da @eq:qdr-difference-moments denkleminden çıkar.

## Yuvarlama hatası ve en iyi adım

$x = 1$ noktasında $e^{x}$ için hata tablosu, @fig:qdr-opening içindeki sorunu gösterir:

| $h$ | $10^{-2}$ | $10^{-4}$ | $10^{-6}$ | $10^{-8}$ | $10^{-10}$ | $10^{-12}$ |
| --- | --- | --- | --- | --- | --- | --- |
| ileri | $1.4 \cdot 10^{-2}$ | $1.4 \cdot 10^{-4}$ | $1.4 \cdot 10^{-6}$ | $6.6 \cdot 10^{-9}$ | $1.5 \cdot 10^{-6}$ | $4.3 \cdot 10^{-4}$ |
| merkezi | $4.5 \cdot 10^{-5}$ | $4.5 \cdot 10^{-9}$ | $1.6 \cdot 10^{-10}$ | $6.6 \cdot 10^{-9}$ | $6.7 \cdot 10^{-7}$ | $2.1 \cdot 10^{-4}$ |

Hesaplanan $\hat{f}(x \pm h)$ değerleri $u$ büyüklüğünde bağıl hatalar taşır ve pay, birbirine çok yakın iki sayının farkını alır. Bu, @def:flp-cancellation içindeki sadeleşmedir: payın mutlak hatası $u \lvert f \rvert$ civarında kalırken payın kendisi $h$ gibi küçülür.

::: proposition prop:qdr-best-step (En iyi adım)
$x$ yakınında $\lvert f \rvert \le M_0$ ve $\lvert f''' \rvert \le M_3$ olsun, $x \pm h$ kayan noktalı sayılar olsun ve hesaplanan değerler $\lvert \delta_\pm \rvert \le \varepsilon$ olmak üzere $\hat{f}(x \pm h) = f(x \pm h)(1 + \delta_\pm)$ eşitliğini sağlasın. Çıkarma ve bölme kesin olarak yapılırsa, hesaplanan merkezi fark $\hat{D}$ şunu sağlar:
$$ \lvert \hat{D} - f'(x) \rvert \le \frac{M_3 h^{2}}{6} + \frac{\varepsilon M_0}{h} . $$ {#eq:qdr-best-step}
Sınır, $h_* = (3 \varepsilon M_0/M_3)^{1/3}$ için en küçüktür ve orada $\frac{3}{2} \varepsilon M_0/h_*$ değerine eşittir; bu da $\varepsilon^{2/3}$ mertebesindedir.
:::

::: proof
$\hat{D} - D_h = (f(x + h) \delta_+ - f(x - h) \delta_-)/(2h)$ olur ve bunun büyüklüğü en çok $2 \varepsilon M_0/(2h)$'dir. @prop:qdr-central-error içindeki kesme hatasını ekleyin. $g(h) = M_3 h^{2}/6 + \varepsilon M_0/h$ fonksiyonunun türevi $M_3 h/3 - \varepsilon M_0/h^{2}$'dir ve $h_*$'da sıfır olur. Orada $M_3 h_*^{2}/6 = \frac{1}{2} \varepsilon M_0/h_*$ olur, dolayısıyla $g(h_*) = \frac{3}{2} \varepsilon M_0/h_*$ bulunur.
:::

::: lean prop:qdr-best-step
:::

$e^{x}$ için $1$ noktasında, $\varepsilon = u = 1.1 \cdot 10^{-16}$ ve $M_0 = M_3 = e$ alındığında en iyi adım $h_* = (3u)^{1/3} = 6.9 \cdot 10^{-6}$ ve sınır $6.6 \cdot 10^{-11}$ olur. $h = 10^{-5}$ ve $10^{-6}$ için ölçülen hatalar $5.9 \cdot 10^{-11}$ ve $1.6 \cdot 10^{-10}$'dur. Aynı akıl yürütme ileri fark için $M_2 h/2 + 2\varepsilon M_0/h$ sınırını, $2 (\varepsilon M_0/M_2)^{1/2}$ en iyi adımını ve $\sqrt{\varepsilon}$ mertebesinde bir hatayı verir. Çift duyarlıkta kurallar şöyledir: ileri farkla ve $h \approx \sqrt{u}$ ile yaklaşık 8 basamak, merkezi farkla ve $h \approx u^{1/3}$ ile yaklaşık 10 basamak. Mertebesi $p$ olan bir formül, $h \approx u^{1/(p + 1)}$ ile yaklaşık $u^{p/(p + 1)}$ doğruluk verir. Yani yüksek mertebe yardımcı olur ama tam doğruluğa ulaşılamaz.

Bir karşı örnek: $f$ bağıl gürültüsü $\varepsilon = 10^{-3}$ olan ölçülmüş veri ise, merkezi fark için en iyi adım yalnızca yaklaşık $\varepsilon^{2/3} = 10^{-2}$ doğruluk, yani iki basamak verir. Türev almak gürültüyü büyütür ve hiçbir formül seçimi bunu düzeltmez.

## Karmaşık adım

$f$ için olan altprogram karmaşık argümanları da kabul ediyorsa, çıkarma işleminden kaçınılabilir.

::: definition def:qdr-complex-step (Karmaşık adım türevi)
$f$, gerçek bir $x$ noktası çevresindeki bir diskte analitik olsun ve gerçek eksende gerçek değerli olsun. Gerçek bir $h > 0$ için **karmaşık adım türevi** (complex step derivative) şudur:
$$ D^{\mathrm{cs}}_h f(x) = \frac{\operatorname{Im} f(x + ih)}{h} . $$
:::

::: lean def:qdr-complex-step
:::

$x$ noktasındaki Taylor serisinin katsayıları gerçektir, bu yüzden
$$ f(x + ih) = f(x) - \frac{h^{2}}{2} f''(x) + \dots + i \Bigl( h f'(x) - \frac{h^{3}}{6} f'''(x) + \dots \Bigr) , $$
ve $D^{\mathrm{cs}}_h f(x) = f'(x) - \frac{h^{2}}{6} f'''(x) + O(h^{4})$ olur. Kesme hatası merkezi farkınkiyle aynıdır, ama iki değer birbirinden çıkarılmaz: sanal kısım doğrudan, küçük bir bağıl hatayla hesaplanır. Bu yüzden $h$ istediğimiz kadar küçük alınabilir. $e^{x}$ için karmaşık adım $e \sin h/h$ olur ve @fig:qdr-opening içinde hatası $h^{2}$ gibi azalarak $h = 10^{-7}$ için $4.4 \cdot 10^{-15}$ değerine iner, daha küçük bütün $h$ değerleri için ise 0'dır ya da bir yuvarlama birimidir. @exr:qdr-complex-step-error bu akıl yürütmeyi kesin hâle getirir.

```go file=examples/C1/quad/quad.go region=complex-step
return imag(f(complex(x, h))) / h
```

$f(z) = z^{2}$ için $x = 3$ noktasında, her $h$ için $\operatorname{Im}(3 + ih)^{2}/h = 6h/h = 6$ olur: formül ikinci dereceden polinomlar için kesindir.

::: pitfall pit:qdr-complex-step-code
Karmaşık adım, $f$ için yazılan programın $z$'nin analitik bir fonksiyonunu hesaplamasını gerektirir. Karmaşık argüman üzerinde $\lvert z \rvert$, $\bar{z}$ ya da `if x > 0` gibi bir karşılaştırma kullanan bir program bunu bozar. Örneğin $f(z) = z \bar{z}$ gerçek eksende $x^{2}$'ye eşittir, ama karmaşık adım $2x$ yerine $0$ verir. Onun yerine $z^{2}$ kullanın.
:::

::: check chk:qdr-differences
1. $h = 10^{-3}$ için $1$ noktasında $e^{x}$ fonksiyonunun ileri farkının hatasını tahmin etmek için @prop:qdr-central-error sonucunu kullanın.
2. $1$ noktasında $e^{x}$ için merkezi fark neden $h = 10^{-12}$ ile $h = 10^{-4}$ ile olduğundan daha kötüdür?
3. $f(z) = z^{3}$ için $x = 1$ noktasında $h = 0.1$ ile karmaşık adımı hesaplayın ve $f'(1) = 3$ ile karşılaştırın.
:::
