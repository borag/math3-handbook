---
title: "Bir noktada en büyük olan fonksiyon hangisidir?"
source: content/N15-several-complex-variables/11-bergman-kernel/01-berg-opening.md
source_hash: "a2b46d33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega \subseteq \mathbb{C}^n$ açık ve $a \in \Omega$ olsun. Şu sayıyı arıyoruz:
$$ m_\Omega(a) = \sup \Bigl\{ \lvert f(a) \rvert^2 : f \in \mathcal{O}(\Omega) , \ \int_\Omega \lvert f \rvert^2 \, d\lambda \le 1 \Bigr\} . $$ {#eq:berg-largest}
İntegrali küçük olan holomorf bir fonksiyonun değerleri küçüktür: $a$ çevresindeki, bütün yarıçapları $\delta$ olan polidisk $\Omega$'nın içindeyse @eq:hsev-l2-bound gereğince $\lvert f(a) \rvert^2 \le (\pi \delta^2)^{-n} \int_\Omega \lvert f \rvert^2 \, d\lambda$'dır. Demek ki $m_\Omega(a)$ sonludur.

## Disk

$f(z) = \sum_{k \ge 0} c_k z^k$, $\Delta$ birim diski üzerinde olsun. Kutupsal koordinatlarda kuvvetler ortogonaldir ve şu geçerlidir:
$$ \int_\Delta \lvert z^k \rvert^2 \, d\lambda = 2\pi \int_0^1 \varrho^{2k+1} \, d\varrho = \frac{\pi}{k+1} , \qquad \int_\Delta \lvert f \rvert^2 \, d\lambda = \pi \sum_{k=0}^\infty \frac{\lvert c_k \rvert^2}{k+1} . $$ {#eq:berg-disc-norm}
Kısım 11.3 ikinci formülü daha genel bölgeler için ispatlar. 0 noktasında $\lvert f(0) \rvert^2 = \lvert c_0 \rvert^2$'dir ve bu, en çok integralin $\frac1\pi$ katıdır. En iyisi sabit fonksiyondur ve $m_\Delta(0) = \frac1\pi = 0.3183$'tür.

Bir $a \in \Delta$ noktasında bütün katsayılar rol oynar. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \lvert f(a) \rvert^2 = \Bigl\lvert \sum_k \frac{c_k}{\sqrt{k+1}} \cdot \sqrt{k+1} \, a^k \Bigr\rvert^2 \le \frac1\pi \int_\Delta \lvert f \rvert^2 \, d\lambda \cdot \sum_k (k+1) \lvert a \rvert^{2k} = \frac{1}{\pi (1 - \lvert a \rvert^2)^2} \int_\Delta \lvert f \rvert^2 \, d\lambda . $$
Eşitlik, $c_k$, bütün $k$'ler için aynı sabitle $(k+1) \bar a^k$'nin katı ise, yani $f$, $(1 - \bar a z)^{-2}$'nin bir katı ise sağlanır. Demek ki şu elde edilir:
$$ m_\Delta(a) = \frac{1}{\pi (1 - \lvert a \rvert^2)^2} . $$ {#eq:berg-disc-largest}
$a = \frac12$ için bu, $0.5659$'dur. Sayı sınırda sonsuza gider. Orada fonksiyonun, toplam integrali küçük tutarken çok yeri vardır, çünkü büyük değerleri yalnızca küçük bir küme gerektirir.

## Dönüşümler sayıyı bir çarpanla değiştirir

$F \colon \Omega \to \Omega'$, $\mathbb{C}$'nin açık kümeleri arasında biholomorf olsun. $g$, $\Omega'$ üzerinde holomorf ise $f = (g \circ F) \cdot F'$, $\Omega$ üzerinde holomorftur. $w = F(z)$ değişken değiştirmesinin gerçek Jacobi determinantı $\lvert F' \rvert^2$'dir, dolayısıyla şu geçerlidir:
$$ \int_\Omega \lvert g(F(z)) \rvert^2 \lvert F'(z) \rvert^2 \, d\lambda(z) = \int_{\Omega'} \lvert g(w) \rvert^2 \, d\lambda(w) . $$
Her $f$ tam olarak bir $g$'den gelir. Buradan şu çıkar:
$$ m_\Omega(a) = \lvert F'(a) \rvert^2 \, m_{\Omega'}(F(a)) . $$ {#eq:berg-largest-map}
Örneğin $F(z) = z / R$, $R$ yarıçaplı diski $\Delta$ üzerine götürür ve merkezdeki sayı $\frac{1}{\pi R^2}$'dir. Daha büyük bir diskin sayısı daha küçüktür, çünkü bir fonksiyon integralinin bedelini daha büyük bir küme üzerinde öder.

Bu kural diski yeniden verir. $\Delta$'nın $F(z) = (a - z) / (1 - \bar a z)$ otomorfizması $a$'yı 0'a gönderir ve $\lvert F'(a) \rvert = (1 - \lvert a \rvert^2)^{-1}$'dir. Demek ki $m_\Delta(a) = \lvert F'(a) \rvert^2 \cdot \frac1\pi$'dir ve bu, @eq:berg-disc-largest eşitliğidir.

## İki değişken

$\mathbb{C}^2$'de $B_2$ yuvarını ve $\Delta^2$ bidiskini karşılaştırıyoruz. @eq:hsev-mean ortalama değer formülü gereğince 0 noktasında her iki durumda da en iyisi sabit fonksiyondur. Hacimler $\frac{\pi^2}{2}$ ve $\pi^2$'dir, dolayısıyla şu geçerlidir:
$$ m_{B_2}(0) = \frac{2}{\pi^2} = 0.2026 , \qquad m_{\Delta^2}(0) = \frac{1}{\pi^2} = 0.1013 . $$ {#eq:berg-two-centers}
İki farklı sayı, bölgelerin biholomorf olmadığını henüz göstermez, çünkü bir dönüşüm sayıyı Jacobi çarpanıyla değiştirir. Ama $m_\Omega$ ve türevlerinden, bu çarpanın sadeleştiği ifadeler kurabiliriz. Kısım 11.4'te böyle bir ifadenin değeri yuvarın her noktasında $\frac{9\pi^2}{2}$, bidiskin her noktasında $4 \pi^2$'dir. Bu, hiçbir biholomorf dönüşümün olmadığını yeniden ispatlar (@thm:hsev-poincare) ve ispat doğrusal dönüşümleri kullanmaz.

Bütün $a$'lar için $m_\Omega(a)$ sayıları, iki noktanın tek bir $K_\Omega(z, w)$ fonksiyonundan gelir. Onu sonraki kısımda kuruyoruz. Kısım 11.3-11.5 onu hesaplar, ondan bir metrik yapar ve sınırdaki büyümesini bulur. Levi formu Kısım 11.5'te devreye girer ve bizi, Kısım 11.6-11.9'da kendi başına bir nesne olarak sınıra götürür.

::: check chk:berg-opening
1. $F(z) = \frac{z - i}{z + i}$ dönüşümü $H = \{ \operatorname{Im} z > 0 \}$ üst yarı düzlemini $\Delta$ üzerine gönderir. $m_H(i)$'yi bulun.
2. $\Omega \subseteq \Omega'$ açık kümeler ve $a \in \Omega$ olsun. $m_\Omega(a)$ ve $m_{\Omega'}(a)$'dan hangisi daha büyüktür, yoksa eşit midirler? Nedenini söyleyin.
3. $\int_\Delta \lvert f \rvert^2 \, d\lambda \le 1$ olan hangi $f$'ler $a = 0$'da en iyidir? Hepsini söyleyin.
:::
