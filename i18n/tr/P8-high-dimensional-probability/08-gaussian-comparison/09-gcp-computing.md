---
title: Bir genişliği hesaplamak
source: content/P8-high-dimensional-probability/08-gaussian-comparison/09-gcp-computing.md
source_hash: "3ad557a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kümelerin büyük bölümünde $w(T)$ için bir formül yoktur. Ama $T$ sonlu bir küme ise $g$'nin bir örneği, noktaların üzerinden tek bir geçişle $\sup_{t \in T} \langle g, t \rangle$ için bir değer verir. Böyle birçok değerin ortalaması $w(T)$'ye yakındır ve yoğunlaşma hatanın büyüklüğünü verir.

::: algorithm alg:gcp-width (Sonlu bir kümenin ya da bir politopun genişliği)
1. girdi: $t_1, \ldots, t_V \in \mathbb{R}^n$ noktaları, örnek sayısı $K$ ve $0 < \delta < 1$
2. $y$, kenarları eksenlere paralel olan ve bütün $t_i$ noktalarını içeren en küçük kutunun merkezi olsun
3. $r = \max_i \lvert t_i - y \rvert$ ve $s = 0$ olsun
4. $K$ kez yineleyin
5. | $\mathbb{R}^n$ içinde bir standart Gauss vektörü $g$ çekin
6. | $\max_i \langle g, t_i - y \rangle$ değerini $s$'ye ekleyin
7. $s/K$ kestirimini ve $r \sqrt{2 \log(2/\delta)/K}$ hata çubuğunu döndürün
:::

Noktalar bir politopun köşeleri olabilir, çünkü politopun genişliği köşeler kümesinin genişliğidir (@prop:gcp-width). Maliyet yaklaşık $K V n$ çarpmadır.

::: proposition prop:gcp-error-bar (Hata çubuğu) {lean="none: rests on thm:lsi-herbst"}
En az $1 - \delta$ olasılıkla @alg:gcp-width sonucu şunu sağlar: $\lvert s/K - w(T) \rvert \le r \sqrt{2 \log(2/\delta)/K}$.
:::

::: proof
$r = 0$ için bütün noktalar aynıdır ve her iki taraf $0$'dır. $r > 0$ olsun. $q(x) = \max_i \langle x, t_i - y \rangle$ fonksiyonu $r$-Lipschitz'dir ve @prop:gcp-width içindeki kural 2 gereğince $\mathbb{E} q(g) = w(T)$ olur. Kestirim, $(x_1, \ldots, x_K) \in \mathbb{R}^{nK}$ değişkeninin bir fonksiyonu olarak $\frac1K \sum_{k=1}^K q(x_k)$ ifadesidir. $x_k$'lerin $z_k$ kadar değişmesi onu en çok $\frac rK \sum_k \lvert z_k \rvert \le \frac r{\sqrt K} \big( \sum_k \lvert z_k \rvert^2 \big)^{1/2}$ kadar değiştirir. Demek ki kestirim $\frac r{\sqrt K}$-Lipschitz'dir. @thm:lsi-herbst gereğince $\eta$'dan büyük bir hatanın olasılığı en çok $2 e^{-K \eta^2/(2 r^2)}$ olur ve bu, hata çubuğu için $\delta$'dır.
:::

Hata çubuğu nokta sayısını da boyutu da içermez. Tablo, genişliği bilinen dört kümenin her biri için $K = 10\,000$ ve $\delta = 0.01$ ile yapılan bir çalıştırmayı gösteriyor. Alt sınır, $\varepsilon$ olarak en küçük uzaklık alınarak bütün noktalar için @eq:gcp-separated ile verilen sınırdır. Üst sınır, @prop:gcp-width-table içindeki $r \sqrt{2 \log V}$ sınırıdır.

| Küme | $V$ | Alt sınır | $w(T)$ | Kestirim | Hata çubuğu | Üst sınır |
|---|---|---|---|---|---|---|
| $\mathbb{R}^{10}$ uzayının ortonormal tabanı | $10$ | $1.539$ | $1.539$ | $1.561$ | $0.051$ | $3.393$ |
| $\ell^1$ yuvarının köşeleri, $\mathbb{R}^{100}$ içinde | $200$ | $2.746$ | $2.747$ | $2.745$ | $0.033$ | $3.255$ |
| $[-1, 1]^{10}$ kümesinin köşeleri | $1024$ | $4.594$ | $7.979$ | $7.980$ | $0.103$ | $11.774$ |
| Çemberin eşit açılı noktaları | $100$ | $0.111$ | $1.253$ | $1.262$ | $0.033$ | $3.035$ |

İlk iki alt sınır iyidir, çünkü orada iki nokta arasındaki uzaklıkların hepsi ya da neredeyse hepsi aynıdır. Çember üzerindeki noktaların küçük ve büyük uzaklıkları vardır. Bunlardan, aralarındaki uzaklıklar en az $1.72$ olan üçü daha iyi olan $1.030$ sınırını verir.

::: check chk:gcp-computing
1. $r = 1$ ve $\delta = 0.01$ için $0.01$ hata çubuğu kaç örnek gerektirir?
2. Bir program $\max_i \langle g, t_i \rangle$ değerini $y$ merkezi olmadan hesaplıyor. Beklenen değer yine $w(T)$ midir? $0$'dan uzak noktalar için hata çubuğuna ne olur?
:::
