---
title: "Bağlantı: uzun süreli integrasyon"
source: content/C8-classical-mechanics/08-canonical-transformations/07-cano-link-c1.md
source_hash: "05d6302c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

C1 tek adımlı yöntemleri mertebelerine göre inceler. Bu kısım mertebeyi kanonik olma özelliğinin yanına koyar ve simplektik bir yöntemin enerji hatasının neden uzun süre küçük kaldığını ifade eder. Sonraki bölümler buna bağlı değildir.

## Mertebe ve yapı {#sec:cano-link-c1-drift link=C1}

@sec:cano-integrators kısmının yöntemleri tek adımlı yöntemlerdir (@def:osm-one-step). @def:osm-order anlamında açık Euler ve simplektik Euler'in mertebesi $1$, Störmer-Verlet'in mertebesi $2$, klasik Runge-Kutta yönteminin mertebesi $4$'tür (@thm:osm-rk4-order).

@thm:osm-convergence, mertebesi $r$ olan bir yöntem için, sabit bir $T$ anındaki hatayı $h^r$'nin bir katıyla sınırlar. Sınır $e^{\Lambda T}$ çarpanını içerir. $T = 10^4$ için bu çarpan o kadar büyüktür ki sınır sarkaç hakkında hiçbir şey söylemez. Düşük mertebeli bir yöntemin bir başkasından neden daha iyi sonuç vermesi gerektiğini açıklamaz.

Mertebesi $r$ olan bir yöntem için enerji, durumlar kompakt bir kümede kaldığı sürece, bir adımda en çok $Ch^{r + 1}$ kadar değişir. Demek ki $t$ anındaki hata en çok $th^r$ büyüklüğündedir. $t$ ile orantılı bir büyüme, @ex:cano-pendulum-energy içinde RK4 için gördüğümüzdür. Simplektik yöntemler için değişimler birbirini götürür.

## Değiştirilmiş Hamilton fonksiyonu

Geri hata analizinin fikri, yöntemin hangi denklemi verilenden daha iyi çözdüğünü sormaktır. Bir simplektik integratör için bu denklem, en azından her noktanın yakınında, yine bir Hamilton denklemidir. Bu bölümün iki yöntemi için $H_j$ fonksiyonları $H$'nin tanımlı olduğu her yerde tanımlıdır. Şöyle bir biçimsel kuvvet serisi vardır:
$$ \tilde{H} = H + hH_1 + h^2H_2 + \cdots $$ {#eq:cano-modified}
Bunun $h$ anındaki akışı, $h$'nin her kuvvetinde adımla uyuşur [@hairer2006, Bölüm IX]. Seri genel olarak yakınsamaz. Ama onu kesersek, yöntemin $H$'den çok daha iyi koruduğu bir fonksiyon elde ederiz. $T = \frac12p^2$ ve $n = 1$ ile simplektik Euler için
$$ \tilde{H} = H - \frac{h}{2}\,p\,U'(q) + O(h^2) . $$ {#eq:cano-modified-euler}
Osilatör için ilk iki terim $\frac12(p^2 - hqp + q^2)$'dir ve @chk:cano-integrators yöntemin bu fonksiyonu kesin olarak koruduğunu gösterir. Störmer-Verlet için $h$'nin tek kuvvetlerini içeren terimler $0$'dır. @exr:cano-modified-hamiltonian alıştırmasında sarkaç için $H_2$'yi bulursunuz:
$$ \tilde{H}_h = H + h^2\Bigl( \frac1{12}p^2\cos q - \frac1{24}\sin^2q \Bigr) . $$ {#eq:cano-modified-verlet}
Bir adım $\tilde{H}_h$'yi, kompakt kümeler üzerinde düzgün olarak, yalnızca $O(h^5)$ kadar değiştirir. Demek ki sınırlı bir süre boyunca değişim $O(h^4)$'tür. @fig:cano-backward-error birinci durumu gösteriyor.

::: figure fig:cano-backward-error {fig=c8-cano-backward-error width=0.9}
Büyük $h = 0.5$ adımıyla sarkaç için simplektik Euler: $q = 1$, $p = 0$'dan başlayarak ilk $400$ nokta. Kesikli eğri $H$'nin başlangıçtan geçen düzeyidir. Düz eğri $H - \frac{h}{2}p\sin q$'nun düzeyidir. Hesaplanan noktalar kısa yaylarda (vurgu renginde) toplanır ve bunlar düz eğriye yakındır.
:::

Enerji hatası için bunun anlamı şudur: noktalar $\tilde{H}$'nin bir düzeyinin yakınında kalır ve orada $H$'nin bir sabitten farkı $O(h^r)$'dir. Uzun süreler için serinin geri kalanı hakkında bir sınır gerekir. Böyle bir teorem güçlü varsayımlar altında geçerlidir. $H$ ve mertebesi $r$ olan simplektik bir yöntemin adımı analitik olsun. $H_1, H_2, \dots$ fonksiyonları, bu bölümün iki yönteminde olduğu gibi, $H$'nin tanım kümesinin tümünde tanımlı olsun. Hesaplanan noktalar kompakt bir kümede kalsın. O zaman $h_0 > 0$ ve $C$ vardır ki yeterince küçük bütün $h$'ler için
$$ \lvert H(z_k) - H(z_0) \rvert \le Ch^r \qquad \text{şu koşulla: } kh \le e^{h_0/(2h)} . $$ {#eq:cano-long-time}
Bunu ispatsız ifade ediyoruz. İspat [@hairer2006, Bölüm IX] içindedir. Süre üstel olarak uzundur, ama sonsuz değildir. Adım sabit olmalıdır ve "yeterince küçük" dikkatle okunmalıdır: $0.2$ gibi sabit bir $h$ için teorem, varsayımların geçerli olup olmadığını söylemez.

::: check chk:cano-link-c1
1. @ex:cano-pendulum-energy içinde RK4'ün $t = 10^4$'teki enerji hatası $h = 0.2$'den $h = 0.1$'e nasıl değişir? Bu, $h$'nin hangi kuvvetini düşündürür?
2. $(1, 0)$'dan geçen düzey üzerinde, @eq:cano-modified-euler kullanarak simplektik Euler'in enerji hatasını $h$'ye göre birinci mertebede, noktanın koordinatlarıyla ifade edin. Yörüngenin neresinde $0$'dır?
:::
