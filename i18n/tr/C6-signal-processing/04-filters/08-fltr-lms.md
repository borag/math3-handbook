---
title: "Öğrenen bir filtre"
source: content/C6-signal-processing/04-filters/08-fltr-lms.md
source_hash: "f4c92f43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Wiener filtresi kovaryansları gerektirir. Hoparlörlü bir telefonda bunlar bilinmez. Karşı uçtan gelen $x$ sesi hoparlörden çıkar, odanın içinden geçer ve mikrofona bir yankı olarak girer. $x$'i ve $d$ mikrofon sinyalini biliyoruz. Odanın filtre katsayılarıyla yankıyı hesaplayıp çıkarabilirdik. Bunları bir filtrenin öğrenmesini sağlıyoruz.

## Her örnek için tek bir adım

Burada bütün sayılar gerçektir. Son $L$ girdi örneğini $x_n = (x[n], x[n-1], \dots, x[n-L+1])^{\mathsf T}$ sütununda topluyoruz. Katsayıları $h \in \mathbb{R}^L$ olan bir filtre $h^{\mathsf T} x_n$ çıktısını verir. $f(h) = \frac12\, \mathbb{E}\, (d[n] - h^{\mathsf T} x_n)^2$'yi küçük yapmak istiyoruz. $f$'nin gradyanı $-\mathbb{E}\big[ (d[n] - h^{\mathsf T} x_n)\, x_n \big]$'dir ve bu beklenen değeri hesaplayamayız. Stokastik gradyan inişi, bir beklenen değerin yerine tek bir örnek, burada şimdikini, koyar (@def:sgd-method).

::: definition def:fltr-lms (En küçük ortalama kareler algoritması)
$\mu > 0$ adım ve $h_0 \in \mathbb{R}^L$ olsun. **En küçük ortalama kareler algoritması** (least mean squares algorithm) ya da LMS algoritması, $n = 0, 1, 2, \dots$ için şunları hesaplar:
$$ e[n] = d[n] - h_n^{\mathsf T} x_n , \qquad h_{n+1} = h_n + \mu\, e[n]\, x_n . $$ {#eq:fltr-lms}
:::

::: lean def:fltr-lms
:::

::: algorithm alg:fltr-lms (Öğrenen filtre)
**Girdi:** $x$ girdisi, istenen $d$ sinyali, katsayıların $L$ sayısı ve $\mu$ adımı.

1. $h \leftarrow 0$
2. her $n$ zamanı için: $n < k$ için $x[n - k] = 0$ olmak üzere $e[n] \leftarrow d[n] - \sum_{k=0}^{L-1} h[k]\, x[n-k]$
3. sonra $0 \le k < L$ için $h[k] \leftarrow h[k] + \mu\, e[n]\, x[n-k]$

**Çıktı:** $e$ hataları ve son $h$ katsayıları.
:::

Program `examples/C6/filters/lms.go`'dur. Bir örnek $2L + 1$ çarpmaya mal olur. Telefonda çıktı $e$'dir.

## Adım ne kadar büyük olabilir?

$(x_n, d[n])$ çiftleri farklı $n$'ler için bağımsızsa analiz temizdir. $x_n$ ve $x_{n+1}$, $L - 1$ örneği paylaştığından, bu, gerçek bir filtre için doğru değildir. Sonuç yine de küçük adımları iyi betimler.

::: proposition prop:fltr-lms-mean (Katsayıların ortalaması) {lean="none: the mean of the LMS taps needs the independence of the data from the past taps and the expectation of a recursion of random vectors, which has no short proof from Mathlib"}
$n \ge 0$ için $(x_n, d[n])$ çiftleri bağımsız, aynı dağılımlı ve ikinci momentleri sonlu olsun. $R = \mathbb{E}\, [x_n x_n^{\mathsf T}]$ pozitif tanımlı olsun ve $h^* = R^{-1}\, \mathbb{E}\, [d[n]\, x_n]$ koyun. Sabit tutulan bir $h_0$ başlangıcı için @eq:fltr-lms içindeki katsayılar şunu sağlar:
$$ \mathbb{E}\, h_n - h^* = (I - \mu R)^n\, (h_0 - h^*) . $$ {#eq:fltr-lms-mean}
Demek ki $\lambda_{\max}$, $R$'nin en büyük özdeğeri olmak üzere, ancak ve ancak $0 < \mu < \frac{2}{\lambda_{\max}}$ ise her $h_0$ başlangıcı için $\mathbb{E}\, h_n \to h^*$ olur.
:::

@eq:fltr-wiener gereğince $h^*$ vektörü, katsayı yerleri $0, \dots, L-1$ olan Wiener filtresidir.

::: proof
Adımı $h_{n+1} = h_n + \mu\, d[n]\, x_n - \mu\, x_n x_n^{\mathsf T} h_n$ olarak yazın. $h_n$ katsayıları yalnızca indisi $n$'den küçük olan çiftlere bağlıdır, dolayısıyla $(x_n, d[n])$'den bağımsızdır. $\mathbb{E}\, \lVert x_n x_n^{\mathsf T} h_n \rVert \le \mathbb{E}\, \lVert x_n \rVert^2\, \mathbb{E}\, \lVert h_n \rVert$ olduğundan, tümevarımla $\mathbb{E}\, \lVert h_n \rVert < \infty$'dur. Bağımsız değişkenlerin çarpımının beklenen değeri, beklenen değerlerin çarpımıdır (@thm:expectation-product-independent). Demek ki
$$ \mathbb{E}\, h_{n+1} = \mathbb{E}\, h_n + \mu R h^* - \mu R\, \mathbb{E}\, h_n , $$
olur ve bu, $\mathbb{E}\, h_{n+1} - h^* = (I - \mu R)(\mathbb{E}\, h_n - h^*)$'dir.

Simetrik $R$ matrisinin özvektörlerden oluşan bir ortonormal tabanı vardır (@thm:spectral-real). Özdeğeri $\lambda > 0$ olan bir özvektörün yönünde hata her adımda $1 - \mu\lambda$ ile çarpılır. Bu kuvvetlerin hepsi ancak ve ancak her özdeğer için $\lvert 1 - \mu\lambda \rvert < 1$, yani $0 < \mu\lambda < 2$ ise $0$'a yakınsar.
:::

Küçük bir adım için en yavaş yön, özdeğeri en küçük olandır. En büyük özdeğer izi aşmaz: $\lambda_{\max} \le L\, \mathbb{E}\, x[n]^2$. Demek ki $\mu < \frac{2}{L\, \mathbb{E}\, x[n]^2}$ ortalama için güvenli bir seçimdir ve yalnızca girdinin gücünü gerektirir.

## Ortalama yetmez

Değerlerin kendisi büyürken bir ortalama $0$'a yakınsayabilir. Ortalama kareyi, @prop:fltr-lms-mean önermesindeki bağımsızlıkla, beyaz normal girdi için hesaplıyoruz. $x_n$'nin bileşenleri bağımsız standart normal değişkenlerdir, dolayısıyla $R = I$'dır. $v[n]$, ortalaması $0$, varyansı $\sigma^2$ olan ve öteki her şeyden bağımsız gürültü olmak üzere $d[n] = h^{*\mathsf T} x_n + v[n]$ olsun. $u_n = h_n - h^*$ koyun. O zaman $u_{n+1} = (I - \mu\, x_n x_n^{\mathsf T}) u_n + \mu\, v[n]\, x_n$'dir. Sabit tutulan bir $u$ vektörü için $\mathbb{E}\, (x_n^{\mathsf T} u)^2 = \lVert u \rVert^2$ ve $\mathbb{E}\, \lVert x_n \rVert^2 (x_n^{\mathsf T} u)^2 = (L + 2) \lVert u \rVert^2$'dir. İkinci beklenen değer için eksenleri, $u$ birincisi boyunca duracak biçimde döndürün. Sonra standart normal bir $z$ için $\mathbb{E}\, z^4 = 3$'ü ve öteki $L - 1$ bileşen için $\mathbb{E}\, z^2 = 1$'i kullanın. Birlikte şunu verirler:
$$ \mathbb{E}\, \lVert u_{n+1} \rVert^2 = \big( 1 - 2\mu + (L + 2)\, \mu^2 \big)\, \mathbb{E}\, \lVert u_n \rVert^2 + \mu^2 \sigma^2 L . $$ {#eq:fltr-lms-square}
Çarpan yalnızca $0 < \mu < \frac{2}{L + 2}$ için $1$'den küçüktür. $L = 8$ için bu $0.2$'dir, oysa @prop:fltr-lms-mean $2$'nin altındaki her adıma izin verir.

$\frac{2}{L+2}$'nin altındaki bir adım için ortalama karesel uzaklık, @eq:fltr-lms-square bağıntısının sabit noktasına yakınsar:
$$ \frac{\mu\, \sigma^2 L}{2 - (L + 2)\, \mu} . $$ {#eq:fltr-lms-floor}
Demek ki gürültüyle katsayılar hiçbir zaman durulmaz. Küçük bir adım yavaş öğrenir ve $h^*$'ye yakın biter; büyük bir adım bunun tersini yapar.

::: pitfall pit:fltr-lms-mean (Ortalamanın yakınsaması)
$\frac{2}{\lambda_{\max}}$ sınırı $\mathbb{E}\, h_n$ hakkında bir ifadedir. Yukarıdaki girdi ve $\frac{2}{L+2}$ ile $2$ arasında bir adım için, tek bir çalıştırmanın katsayıları patlayabilir. $\frac{2}{L\, \mathbb{E}\, x[n]^2}$'nin birkaçta biri olan bir adım kullanın.
:::

::: example ex:fltr-echo (500 adımda giderilen bir yankı)
Odanın yankı yolu $h^* = (0, 0, 0.5, 0, 0, -0.25, 0, 0.125)$'tir: 2, 5 ve 7 örnek sonra üç yansıma. Girdi, varyansı $1$ olan beyaz normal gürültü, başlangıç, $h^*$'ye uzaklığı $0.573$ olan $h_0 = 0$'dır. Başka gürültü olmadan, tek bir çalıştırmada $\lVert h_n - h^* \rVert$ uzaklığı şöyledir:

| Adımlar | $\mu = 0.02$ | $\mu = 0.1$ | $\mu = 0.4$ |
| --- | --- | --- | --- |
| 50 | $0.223$ | $0.0120$ | $2.0 \cdot 10^4$ |
| 100 | $0.0642$ | $5.6 \cdot 10^{-4}$ | $1.1 \cdot 10^9$ |
| 200 | $0.00783$ | $7.8 \cdot 10^{-8}$ | |
| 500 | $1.6 \cdot 10^{-5}$ | $10^{-15}$'in altında | |

$\mu = 0.02$ için hatanın ortalaması $0.98^{500} = 4.1 \cdot 10^{-5}$ katına, $2.3 \cdot 10^{-5}$'lik bir uzaklığa küçülür. $0.4$ adımı ortalama için olan sınırın altında, ama $0.2$'nin üstündedir ve çalıştırma patlar.

Şimdi ikinci bir kişi mikrofona konuşuyor. Bu sesi, standart sapması $\sigma = 0.1$ olan gürültüyle modelliyoruz. @eq:fltr-lms-floor gereğince uzaklık $\mu = 0.02$ için $\sqrt{0.00089} = 0.030$ yakınında, $\mu = 0.1$ için $\sqrt{0.008} = 0.089$ yakınında durulur. @fig:fltr-lms içindeki çalıştırmalar bu sayılarla uyuşur.
:::

::: figure fig:fltr-lms {fig=c6-fltr-lms width=1}
Katsayıların yankı yoluna uzaklığı, logaritmik ölçekte. (a) Gürültüsüz, $0.02$, $0.1$ ve $0.4$ adımları için. (b) Mikrofonda standart sapması $0.1$ olan gürültüyle, $0.02$ ve $0.1$ adımları için.
:::

Öğrenen filtre bir tasarım gerektirmez. Değişen bir odada aynı adımlar, katsayıların değişimi izlemesini sağlar.

::: check chk:fltr-lms
1. $L = 1$ ve her $n$ için $x[n] = 1$ ve $d[n] = 3$ olsun. $h_0 = 0$ için $h_n$'yi yazın. Hangi $\mu$'ler için $3$'e yakınsar ve hangi $\mu$ en hızlıdır?
2. Girdinin gürlüğü iki katına çıkıyor. $\mu$'yü nasıl değiştirmelisiniz?
3. Öğrenen filtre $x = 0$ girdisi için neden başarısız olur? @prop:fltr-lms-mean önermesinin hangi varsayımı bozulur?
:::
