---
title: Yuvarlama ve standart model
source: content/C1-numerical-analysis/01-floating-point/02-flp-rounding.md
source_hash: "6d2e63e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\operatorname{fl}(0.1)$ ile $\operatorname{fl}(0.2)$ sayılarının kesin toplamı şudur:
$$ 0.3000000000000000166533453693773481063544750213623046875 . $$
Bu toplam, çift duyarlıktaki iki komşusunun, $0.29999999999999998889\ldots$ ile $0.30000000000000004440\ldots$ sayılarının tam ortasındadır ve bilgisayar üsttekini saklar. Hangisini sakladığı ve gerçek değerden en fazla ne kadar uzak olabileceği bu kısmın konusudur.

## En yakına yuvarlama

En yakına yuvarlama, $F$ kümesinin aralığındaki bir $x$ gerçek sayısını, $x$'e en yakın $F$ elemanı olan $\operatorname{fl}(x)$'e götürür. İki komşuya eşit uzaklıkta olan bir sayı, son basamağı $d_{p - 1}$ çift olan komşuya gider. “Eşitlikte çifte” (ties to even) denen bu kural standardın [@ieee2019] varsayılanıdır ve eşitlik durumlarındaki hataların tek yöne kaymasına izin vermez. @fig:flp-opening içindeki resimde eşit uzaklıktaki $5.5$ sayısı $5 = (1.01)_2 \cdot 2^2$'ye değil, $6 = (1.10)_2 \cdot 2^2$'ye gider. Yukarıdaki toplam da aynı nedenle yukarı gider.

::: theorem thm:flp-rounding (Yuvarlama hatası bağıldır)
$x$, $\beta^{e_{\min}} \le \lvert x \rvert \le x_{\max}$ koşulunu sağlayan bir gerçek sayı olsun; $x_{\max}$, $F$'nin en büyük sayısıdır. O zaman
$$ \operatorname{fl}(x) = x (1 + \delta) , \qquad \lvert \delta \rvert \le u , $$ {#eq:flp-rounding}
olur ve ayrıca $\lvert \eta \rvert \le u$ olmak üzere $\operatorname{fl}(x) = x / (1 + \eta)$ olur.
:::

::: proof
Yuvarlama simetrik olduğu için $x > 0$ alalım ve $\beta^{e} \le x < \beta^{e + 1}$ olsun. O zaman $e \ge e_{\min}$ olur ve $x$, aralarındaki uzaklık $\operatorname{ulp}(x) = \beta^{e - p + 1}$ olan iki $F$ elemanının arasındadır; $e = e_{\max}$ için bu, $x \le x_{\max}$ koşulunu kullanır. Yakın olan en fazla bu uzaklığın yarısı kadar uzaktadır, bu yüzden
$$ \lvert \operatorname{fl}(x) - x \rvert \le \frac{1}{2} \beta^{e - p + 1} = \frac{1}{2} \beta^{1 - p} \beta^{e} \le u \lvert x \rvert . $$
$\delta = (\operatorname{fl}(x) - x)/x$ alın. İkinci biçim için, $\beta^{e}$ sayısı $F$ içinde olduğundan ve yuvarlama sırayı koruduğundan $\operatorname{fl}(x) \ge \beta^{e}$ olur; bu yüzden aynı sınır en fazla $u \operatorname{fl}(x)$'tir; $\eta = (x - \operatorname{fl}(x))/\operatorname{fl}(x)$ alın.
:::

::: lean thm:flp-rounding
:::

Bu, N1'deki @prop:num-rounding önermesinin her sistem için hâlidir. Eşit uzaklıktaki $x = 1 + u$ için $\lvert \delta \rvert = u/(1 + u)$ olur ve bu en kötü durumdur. @fig:flp-rounding içindeki resim birçok gerçek sayı için bağıl hatayı gösterir.

::: figure fig:flp-rounding {fig=c1-flp-rounding width=0.9}
$[1, 8]$ aralığında, her biri 80 ikili basamaklı 2000 rastgele gerçek $x$ sayısı için çift duyarlıkta bağıl yuvarlama hatası $\lvert \operatorname{fl}(x) - x \rvert / (u x)$. Her nokta 1'in altındadır; bu, @thm:flp-rounding teoreminin sınırıdır. $[2^{E}, 2^{E + 1})$ aralığında mutlak hata en fazla $2^{E} u$ olduğu için noktalar $2^{E}/x$ eğrisinin (vurgulu) altında kalır.
:::

$\beta^{e_{\min}}$'in altında boşluk sabittir ve bağıl hata 1 kadar büyük olabilir. Sistemin aralığındaki her $x$ için $\operatorname{fl}(x) = x(1 + \delta) + \eta$ olur; burada $\lvert \delta \rvert \le u$, $\lvert \eta \rvert \le \frac{1}{2} \beta^{e_{\min} - p + 1}$ ve $\delta \eta = 0$'dır. Bu kitap o bölgeye nadiren yaklaşır ve bundan sonra onu dışarıda bırakırız.

## Standart model

Standart, $+$, $-$, $\times$, $/$ ve $\sqrt{\phantom{x}}$ işlemlerinin kesin sonucu bir kez yuvarlayarak vermesini ister (@rem:num-ieee). Böylece @thm:flp-rounding her işlem için bir model verir ve bu bölümün çözümlemesi yalnızca bu modeli kullanır.

::: definition def:flp-standard-model (Standart model)
$x$ ve $y$, $F$'nin sayıları olsun ve $\operatorname{op}$, $+$, $-$, $\times$, $/$ işlemlerinden biri olsun. Bu durumda **kayan nokta aritmetiğinin standart modeli** (standard model of floating point arithmetic), hesaplanan sonucun
$$ \operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y)(1 + \delta) , \qquad \lvert \delta \rvert \le u , $$ {#eq:flp-model}
koşulunu sağladığını söyler ve hiçbir sonucun taşmaması ya da büyüklükçe $\beta^{e_{\min}}$'in altına düşmemesi koşuluyla $\lvert \delta \rvert \le u$ olmak üzere $\operatorname{fl}(\sqrt{x}) = \sqrt{x} (1 + \delta)$ olur. $\delta$ her işlem için farklı olabilir.
:::

::: lean def:flp-standard-model
:::

@thm:flp-rounding teoreminin ikinci biçimiyle, $\lvert \eta \rvert \le u$ olmak üzere $\operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y) / (1 + \eta)$ de kullanabiliriz. Model $u$ büyüklüğünde her hataya izin verir, bu yüzden sınırları standardı izleyen her bilgisayarda geçerlidir. Donanımın bazı kesin özellikleri modelden çıkmaz ve birkaç algoritma onları kullanır. En yararlı olan şudur.

::: lemma lem:flp-sterbenz (Sterbenz lemması)
$x$ ve $y$, $\beta = 2$ olan $F$'nin sayıları olsun ve $y/2 \le x \le 2y$ olsun. O zaman $x - y$, $F$ içindedir; yani $\operatorname{fl}(x - y) = x - y$ eşitliği kesin olarak sağlanır.
:::

::: proof
İki sayı da pozitiftir. $y \le x$ olsun; diğer durum, $x$ ile $y$'nin yeri değiştirilince aynıdır. $e$, $y$'nin üssü olmak üzere $y = M_y 2^{e - p + 1}$ yazalım; burada $M_y$, $0 < M_y < 2^{p}$ koşulunu sağlayan bir tam sayıdır. $x$'in üssü en az $e$'dir, bu yüzden bir $M_x$ tam sayısıyla $x = M_x 2^{e - p + 1}$ olur. O zaman
$$ x - y = (M_x - M_y) \, 2^{e - p + 1} , \qquad 0 \le x - y \le 2y - y = y , $$
olur; böylece $0 \le M_x - M_y \le M_y < 2^{p}$ elde edilir. $0 \le M < 2^{p}$ olan bir tam sayı $M$ ve $e \ge e_{\min}$ için her $M 2^{e - p + 1}$ sayısı $F$ içindedir, bu yüzden $x - y$ de $F$ içindedir.
:::

::: lean lem:flp-sterbenz
:::

Yani birbirine yakın iki sayının çıkarılması yeni bir hata yapmaz. Ama @sec:flp-cancellation işin karanlık yüzünü gösterir: $x$ ve $y$'nin eski hatalarını korur ve bu hatalar sonuca göre büyük olur.

::: example ex:flp-model-chain (İşlemlerden oluşan bir zincir)
$F$'nin $x$, $y$, $w$ sayıları için $z = (x + y) \cdot w$ değerini hesaplayın. @eq:flp-model iki kez uygulanırsa,
$$ \hat{z} = \bigl((x + y)(1 + \delta_1)\bigr) w (1 + \delta_2) = z (1 + \delta_1)(1 + \delta_2) , \qquad \lvert \delta_1 \rvert, \lvert \delta_2 \rvert \le u . $$
olur. Yani $\lvert \theta \rvert \le 2u + u^2$ olmak üzere $\hat{z} = z(1 + \theta)$ elde edilir. Genel olarak $1 + \delta_i$ biçimindeki $n$ çarpanın çarpımı, $nu < 1$ olduğunda @lem:nla-gamma gereğince $\lvert \theta \rvert \le \gamma_n = nu/(1 - nu)$ olmak üzere $1 + \theta$ olur.
:::

Birçok işlemcide, bir kez yuvarlayan $\operatorname{fma}(x, y, z) = \operatorname{fl}(xy + z)$ birleşik çarpma-toplama işlemi vardır. Daha hızlı ve daha doğrudur ama hesaplanan basamakları değiştirir. Go, bazı işlemcilerde `x*y + z` ifadesini birleştirebilir; `float64(x*y) + z` dönüşümü bunu yasaklar ve programlarımız basamakların önemli olduğu yerlerde bunu kullanır.

::: pitfall pit:flp-model-range
Standart model yalnızca normal aralıkta geçerlidir. $10^{200} \cdot 10^{200}$ çarpımı $+\infty$'a taşar, $10^{-200} \cdot 10^{-200}$ ise $0$'a düşer. Sayılar aralığın dışına çıkabiliyorsa veriyi ölçekleyin ya da logaritma kullanın.
:::

::: check chk:flp-rounding
1. $x = 2.6$ ve $x = 4.5$ sayılarını @fig:flp-opening içindeki $F(2, 3, -1, 2)$ sistemine yuvarlayın.
2. Çift duyarlıkta $\operatorname{fl}(1 + 3u)$ nedir? Bu bir eşitlik durumu mudur?
3. $x = 3$ ve $y = 7$, @lem:flp-sterbenz lemmasının koşulunu sağlıyor mu? $\operatorname{fl}(7 - 3)$ yine de kesin midir?
:::
