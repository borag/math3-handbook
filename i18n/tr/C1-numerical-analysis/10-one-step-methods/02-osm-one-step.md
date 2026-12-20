---
title: Tek adımlı yöntemler
source: content/C1-numerical-analysis/10-one-step-methods/02-osm-one-step.md
source_hash: "334bb1fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

[[euler-method|Euler yöntemi]] (@def:euler-method) o anki noktadaki eğimi izler: $y_{n + 1} = y_n + h f(t_n, y_n)$. Heun yöntemi (@alg:heun-method) önce bir Euler adımı atar, sonra iki eğimin ortalamasıyla adım atar. İkisi de $y_{n + 1}$ değerini yalnızca $t_n$, $y_n$ ve $h$ ile hesaplar. Bu bölümdeki bütün yöntemlerin ortak biçimi budur.

## Genel biçim

::: definition def:osm-one-step (Tek adımlı yöntem)
$h > 0$ olsun ve $t_n = t_0 + nh$ alalım. @eq:osm-ivp için bir **tek adımlı yöntem** (one-step method), $y_1, y_2, \dots$ değerlerini $y_0$'dan şu bağıntıyla hesaplar:
$$ y_{n + 1} = y_n + h \, \Phi(t_n, y_n; h) , $$ {#eq:osm-one-step}
burada [artım fonksiyonu]{.idx} $\Phi : [t_0, T] \times \mathbb{R}^{n} \times (0, h_0] \to \mathbb{R}^{n}$, $f$'den kurulur. $y_n$ değeri, $y(t_n)$ için bir yaklaşımdır.
:::

Euler yönteminde $\Phi(t, y; h) = f(t, y)$ olur. Heun yönteminde
$$ \Phi(t, y; h) = \tfrac{1}{2} \big( f(t, y) + f(t + h, y + h f(t, y)) \big) . $$
Program böyle herhangi bir yöntemle adım atar. $t$ içindeki yuvarlama hataları birikmesin diye $t_n$ değerini birikimli bir toplam olarak değil, $t_0 + nh$ olarak hesaplar.

```go file=examples/C1/ode/ode.go region=solve
t := t0 + float64(k)*h // t_k = t_0 + k h, not a running sum
ys = append(ys, step(f, t, ys[k], h))
```

```go file=examples/C1/ode/ode.go region=euler
return axpy(y, h, f(t, y)) // y_{n+1} = y_n + h f(t_n, y_n)
```

Aynı kod $\mathbb{R}^{n}$ içindeki bir sistemi de çözer: $y$ bir dilimdir ve $f$ yeni bir dilim döndürür.

## Yerel ve global hata

N1'de Euler yöntemi için gördüğümüz gibi, bir yöntemin hatası iki parçadan oluşur. Her adım yeni bir hata üretir, çünkü adım çözümü tam olarak izlemez. Her adım ayrıca önceki hataları ileri taşır, çünkü $y(t_n)$'den değil $y_n$'den başlar. Birinci parça, çözümün yöntemde yerine konmasıyla ölçülür.

::: definition def:osm-local-error (Yerel kesme hatası)
$y$, @eq:osm-ivp probleminin çözümü olsun. @eq:osm-one-step yönteminin $n + 1$. adımdaki **yerel kesme hatası** (local truncation error) şudur:
$$ \tau_{n + 1} = y(t_{n + 1}) - y(t_n) - h \, \Phi(t_n, y(t_n); h) . $$ {#eq:osm-local-error}
$n$. adımdaki **global hata** (global error) $e_n = y(t_n) - y_n$ olarak tanımlanır.
:::

Yani $\tau_{n + 1}$, çözüm üzerinden başlayan tek bir adımın hatasıdır. Bazı kitaplar onu $h$'ye böler, biz bölmeyiz. Euler yönteminde Taylor teoremi, @prop:euler-method-error ispatındaki gibi, skaler durumda $\tau_{n + 1} = \frac{1}{2} h^{2} y''(\xi)$ verir. Bir sistemde aynı sonuç her bileşen için, kendi $\xi$ noktasıyla geçerlidir. Bu yüzden maksimum normda $\lvert \tau_{n + 1} \rvert \le \frac{1}{2} h^{2} \max \lvert y'' \rvert$ olur.

@fig:osm-local-global içindeki resim, $y' = y$ denkleminde $h = 0.25$ ile dört adım atan Euler yönteminde iki parçanın nasıl birleştiğini gösterir. Her $(t_n, y_n)$ noktasından denklemin bir çözümü geçer: $y_n e^{t - t_n}$. $y_n$'den atılan adım bu çözümü $y_n (e^{h} - 1 - h)$ yerel hatasıyla ıskalar. Yeni noktadan geçen çözüm bu sıçramayı $t = 1$'e taşır ve sıçrama yolda $e^{1 - t_{n + 1}}$ kadar büyür. Taşınan dört sıçrama $0.072$, $0.070$, $0.068$ ve $0.066$'dır ve toplamları $e - 1.25^{4} = 0.277$ global hatasıdır.

::: figure fig:osm-local-global {fig=c1-osm-local-global width=0.8}
$h = 0.25$ ile $y' = y$, $y(0) = 1$ için Euler yöntemi. Her Euler noktasından, o noktadan başlayan denklem çözümü geçer (gri). $t_{n + 1}$ anında Euler noktası bu çözümün yerel hata kadar altındadır ve gri eğri bu sıçramayı $t = 1$'e taşır. $e - y_4 = 0.277$ global hatası, taşınan dört sıçramanın toplamıdır.
:::

::: definition def:osm-consistent (Tutarlı yöntem)
Her $t$ ve $y$ için $\Phi(t, y; 0) = f(t, y)$ ise @eq:osm-one-step yöntemine @eq:osm-ivp için bir **tutarlı yöntem** (consistent method) denir; burada $\Phi(t, y; 0)$, $h \to 0$ iken $\Phi(t, y; h)$ değerinin limitidir.
:::

::: definition def:osm-order (Yöntemin mertebesi)
Yeterince sürekli türevi olan her $f$ için şu koşulu sağlayan $C$ ve $h_0 > 0$ sayıları varsa @eq:osm-one-step yönteminin mertebesi $p \ge 1$'dir:
$$ \lvert \tau_{n + 1} \rvert \le C h^{p + 1} \quad \text{şu değerlerin her biri için: } 0 < h \le h_0 \text{ ve şu koşulu sağlayan her } n \text{: } t_{n + 1} \le T . $$ {#eq:osm-order}
:::

Böyle $p$ sayılarının en büyüğüne **yöntemin mertebesi** (order of a method) denir. Yerel hatadaki kuvvet $p + 1$'dir, yani mertebeden bir fazladır. Bunun nedeni, yaklaşık $(T - t_0)/h$ yerel hatanın toplanıp global hatayı oluşturmasıdır; global hatanın $h^{p}$ büyüklüğünde olacağını göreceğiz. Euler yönteminin mertebesi 1, Heun yönteminin mertebesi 2'dir.

::: proposition prop:osm-consistent-order-one (Tutarlılık ve birinci mertebe)
@eq:osm-ivp probleminin $y$ çözümünün $[t_0, T]$ üzerinde sınırlı bir ikinci türevi olsun ve her $t$, $z$ ve $h$ için $\lvert \Phi(t, z; h) - \Phi(t, z; 0) \rvert \le M h$ olsun. Yöntem tutarlıysa mertebesi en az 1'dir. Tersine, her başlangıç değerinden çıkan her çözüm için $h \to 0$ iken $\tau_{n + 1} / h \to 0$ ise ve bu yakınsama $n$'ye göre düzgünse yöntem tutarlıdır.
:::

::: proof
Her bileşen için Taylor teoremine göre $y(t + h) = y(t) + h f(t, y(t)) + r$ ve $\lvert r \rvert \le \frac{1}{2} K h^{2}$ olur. Burada $K$, $\lvert y'' \rvert$ için bir sınırdır. Dolayısıyla
$$ \tau_{n + 1} = h \big( f(t_n, y(t_n)) - \Phi(t_n, y(t_n); 0) \big) + h \big( \Phi(t_n, y(t_n); 0) - \Phi(t_n, y(t_n); h) \big) + r . $$
Yöntem tutarlıysa ilk terim sıfırdır ve $\lvert \tau_{n + 1} \rvert \le (M + \frac{1}{2} K) h^{2}$ olur. Tersine, son iki terimin $h$'ye bölümü 0'a yakınsar. $\tau_{n + 1} / h \to 0$ ise ilk terimin $h$'ye bölümü de 0'a yakınsar. Herhangi bir $(t, z)$ noktasını ve $t$ anında başlayan, $y(t) = z$ olan çözümü alalım. O zaman $n = 0$ için ilk terim $h (f(t, z) - \Phi(t, z; 0))$ olur, yani $f(t, z) = \Phi(t, z; 0)$ bulunur.
:::

## Yakınsama

Global hata bir indirgeme bağıntısına uyar. @eq:osm-local-error eşitliğinden @eq:osm-one-step eşitliğini çıkaralım:
$$ e_{n + 1} = e_n + h \big( \Phi(t_n, y(t_n); h) - \Phi(t_n, y_n; h) \big) + \tau_{n + 1} . $$ {#eq:osm-error-recursion}
$\Phi$, $y$'ye göre $\Lambda$ sabitiyle Lipschitz ise $\lvert e_{n + 1} \rvert \le (1 + h \Lambda) \lvert e_n \rvert + \lvert \tau_{n + 1} \rvert$ olur. Sonraki lemma bu eşitsizliği çözer.

::: lemma lem:osm-discrete-gronwall (Ayrık Gronwall lemması)
$a_0, a_1, \dots$ sayıları $\ge 0$ olsun; $h, \Lambda > 0$ ve $\delta \ge 0$ olmak üzere her $n$ için $a_{n + 1} \le (1 + h \Lambda) a_n + \delta$ olsun. O zaman
$$ a_n \le e^{n h \Lambda} a_0 + \frac{\delta}{h \Lambda} \big( e^{n h \Lambda} - 1 \big) . $$ {#eq:osm-gronwall}
:::

::: proof
$n$ üzerinden tümevarımla $a_n \le (1 + h \Lambda)^{n} a_0 + \delta \sum_{j = 0}^{n - 1} (1 + h \Lambda)^{j}$ bulunur. Geometrik toplam $((1 + h \Lambda)^{n} - 1) / (h \Lambda)$ değerine eşittir ve $1 + h \Lambda \le e^{h \Lambda}$ olur.
:::

Bu lemmaya **ayrık Gronwall lemması** (discrete Gronwall lemma) denir; Grönwall eşitsizliğinin (@thm:gronwall) diziler için karşılığıdır. $e^{n h \Lambda} = e^{\Lambda (t_n - t_0)}$ çarpanı, @eq:osm-growth eşitsizliğindekiyle aynıdır.

::: theorem thm:osm-convergence (Tek adımlı yöntemlerin yakınsaması)
@eq:osm-one-step yönteminin mertebesi $p$ olsun ve $0 < h \le h_0$ için $\lvert \tau_{n + 1} \rvert \le C h^{p + 1}$ sağlansın. $\Phi$, $y$'ye göre Lipschitz olsun: her $t \in [t_0, T]$, $y, z \in \mathbb{R}^{n}$ ve $0 < h \le h_0$ için $\lvert \Phi(t, y; h) - \Phi(t, z; h) \rvert \le \Lambda \lvert y - z \rvert$. O zaman $t_n \le T$ için
$$ \lvert y(t_n) - y_n \rvert \le e^{\Lambda (t_n - t_0)} \lvert y(t_0) - y_0 \rvert + \frac{C h^{p}}{\Lambda} \big( e^{\Lambda (t_n - t_0)} - 1 \big) . $$ {#eq:osm-convergence}
:::

::: proof
@eq:osm-error-recursion eşitliğinde normları alıp Lipschitz koşulunu kullanalım: $\lvert e_{n + 1} \rvert \le (1 + h \Lambda) \lvert e_n \rvert + C h^{p + 1}$. @lem:osm-discrete-gronwall, $\delta = C h^{p + 1}$ ile @eq:osm-convergence sonucunu verir, çünkü $\delta / (h \Lambda) = C h^{p} / \Lambda$ ve $n h = t_n - t_0$'dır.
:::

Yeterince sürekli türevi olan her $f$ için $h \to 0$ ve $y_0 \to y(t_0)$ iken $\max_{t_n \le T} \lvert y(t_n) - y_n \rvert \to 0$ ise yönteme **yakınsak yöntem** (convergent method) denir. @thm:osm-convergence gereğince artım fonksiyonu Lipschitz olan tutarlı bir yöntem yakınsar ve mertebesi $p$ olan bir yöntemin global hatası $O(h^{p})$'dir. Euler yönteminde $\Phi = f$ olduğundan $\Lambda = L$ olur ve $C = \frac{1}{2} K$ ile teorem, N1'deki @eq:ode-euler-bound sınırını verir. Heun yönteminde $\Phi$, $\Lambda = L (1 + \frac{1}{2} h L)$ ile Lipschitz'tir (@exr:osm-heun-tableau).

Sınır çoğu zaman gereğinden çok büyüktür. @fig:osm-gronwall içindeki resim, bu sınırı çözümü $e^{\sin t}$ olan $y' = y \cos t$, $y(0) = 1$ problemi için Euler yönteminin gerçek hatasıyla karşılaştırır. Burada $L = 1$ ve $\lvert y'' \rvert \le e$ olur. Hata $0.05$'in altında kalır ve $t = 10$ anında $0.01$'dir. Sınır ise $e^{t}$ gibi büyüyerek $300$'e ulaşır. Sınır, her farkın $e^{L t}$ gibi büyüdüğünü varsayar. Burada çözümler arasındaki farklar sırayla büyür ve küçülür, çünkü $\cos t$ işaret değiştirir.

::: figure fig:osm-gronwall {fig=c1-osm-gronwall width=0.8}
$y' = y \cos t$, $y(0) = 1$ için $h = 0.01$ ile Euler yöntemi. Gerçek hata $\lvert y(t_n) - y_n \rvert$ (vurgu rengi) ve @thm:osm-convergence teoreminin $(K h / 2L)(e^{L t_n} - 1)$ sınırı ($K = e$ ve $L = 1$ ile, siyah), logaritmik ölçekte. Hata $0.05$'in altında kalır, sınır ise $t = 10$ anında $300$'e ulaşır.
:::

Yine de teorem doğru araçtır. Yerel hatanın mertebesinin global hatanın mertebesini belirlediğini gösterir ve $f$ için özel bir özellik gerektirmez. $y' = -50 y$ gibi, çözümleri birbirine yaklaşan bir problemde $e^{L t}$ çarpanı gerçeği çok aşan bir üst kestirimdir; daha iyi sınırları Bölüm 12 verir.

## Yuvarlama hataları

Kayan nokta aritmetiğinde her adım, [[unit-roundoff|birim yuvarlama]] $u$ ile $\lvert y_n \rvert$ çarpımının birkaç katı kadar bir yuvarlama hatası ekler. Bu hatalar da yerel kesme hataları gibi ileri taşınır. Bu yüzden @eq:osm-convergence sınırı, $C h^{p + 1}$ yerine $C h^{p + 1} + c u$ konarak geçerli olur ve $T$ anındaki hata şu büyüklüktedir:
$$ \frac{e^{\Lambda (T - t_0)} - 1}{\Lambda} \Big( C h^{p} + \frac{c u}{h} \Big) . $$ {#eq:osm-rounding}
İlk terim $h$ ile azalır, ikinci terim büyür. Toplamları en küçük değerine $h = (c u / (p C))^{1/(p + 1)}$ civarında ulaşır. Yüksek mertebeli bir yöntem ve çift duyarlık için bu adım küçüktür: pürüzsüz bir problemde klasik Runge-Kutta yöntemi için yaklaşık $10^{-3}$'tür ve bu adımda hata zaten $10^{-14}$ civarındadır. Dolayısıyla adım başka bir nedenle çok küçük olmadıkça, çift duyarlıkta yuvarlama pek önem taşımaz.

@fig:osm-rounding içindeki resim bunu doğrular. Çift duyarlıkta, $y' = y \cos t$ için klasik Runge-Kutta yönteminin hatası 4 eğimiyle azalarak $h = 10^{-3}$'te $10^{-14}$'e iner, sonra $h = 10^{-6}$'ya kadar $5 \cdot 10^{-14}$'ün altında kalır. Bir milyon adımın yuvarlama hataları kısmen birbirini götürür ve toplamları $10^{6} u = 10^{-10}$ değerinden çok küçüktür. Tek duyarlıkta, $u = 6 \cdot 10^{-8}$ ile, hata $h \approx 10^{-2}$ civarında $10^{-7}$'de azalmayı bırakır ve $h = 10^{-6}$'da yaklaşık $10^{-3}$'e çıkar. Orada her adım, büyüklüğü 1 olan bir değere büyüklüğü $10^{-6}$ olan bir artım ekler ve artım kendi basamaklarından yalnızca yaklaşık birini korur.

::: figure fig:osm-rounding {fig=c1-osm-rounding width=0.8}
$y' = y \cos t$, $y(0) = 1$ için klasik Runge-Kutta yönteminin $t = 1$'deki hatası, $h$ adımına karşı, $10^{-1}$'den $10^{-6}$'ya kadar; çift duyarlık (vurgu rengi) ve tek duyarlık (siyah). Çift duyarlık hatası 4 eğimiyle yaklaşık $10^{-14}$'e kadar azalır ve orada kalır. Tek duyarlık hatası $h = 10^{-2}$ civarında en küçüktür, yaklaşık $5 \cdot 10^{-8}$, ve daha küçük adımlarda büyür.
:::

::: pitfall pit:osm-tiny-steps
Daha küçük bir adım her zaman daha küçük bir hata vermez. @eq:osm-rounding içindeki iki terimin buluştuğu adımın altında, daha fazla adım yalnızca yuvarlama hatası ve maliyet ekler. Tek duyarlıkta ya da düşük mertebeli bir yöntemle uzun bir zaman aralığında bu adım küçük değildir. Daha yüksek mertebeli bir yöntem aynı doğruluğa daha az adımla, dolayısıyla daha az yuvarlamayla ulaşır.
:::

::: check chk:osm-one-step
1. $y_{n + 1} = y_n + h f(t_n + \frac{1}{2} h, y_n + \frac{1}{2} h f(t_n, y_n))$ orta nokta yönteminin tutarlı olduğunu gösterin.
2. Mertebesi 3 olan bir yöntemin $h = 0.1$ ile $T$ anındaki hatası $10^{-4}$'tür. $h = 0.05$ ile hatayı kestirin.
3. $a_n \ge 0$ sayıları $a_{n + 1} \le 1.01 a_n + 10^{-6}$ ve $a_0 = 0$ koşullarını sağlıyor. $a_{100}$ için bir sınır bulun.
:::
