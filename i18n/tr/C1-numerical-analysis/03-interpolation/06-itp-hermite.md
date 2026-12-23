---
title: Hermite interpolasyonu
source: content/C1-numerical-analysis/03-interpolation/06-itp-hermite.md
source_hash: "f1b1879c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir araba iki direğin yanından geçiyor. Her direkte konumunu ve hızını biliyoruz. Konumlara uyan ama hızlara uymayan bir yol, arabanın hızını direklerde sıçratırdı. İki değer ve iki eğimle dört koşulumuz var ve bir kübik polinomun dört katsayısı vardır. Değerlerin ve türevlerin birlikte interpolasyonu Hermite interpolasyonudur.

## Problem

::: definition def:itp-hermite (Hermite interpolasyonu)
$x_0, \dots, x_n$ birbirinden farklı olsun ve $f_j$ ile $f'_j$ verilmiş sayılar olsun. Bu durumda **Hermite interpolasyonu** (Hermite interpolation), şu koşulları sağlayan bir $p \in \mathcal{P}_{2n + 1}$ polinomunu arar:
$$ p(x_j) = f_j \quad \text{ve} \quad p'(x_j) = f'_j , \qquad j = 0, \dots, n . $$ {#eq:itp-hermite}
:::

::: lean def:itp-hermite
:::

$2n + 2$ koşul var ve $\dim \mathcal{P}_{2n + 1} = 2n + 2$. Sonraki teorem varlığı, tekliği ve hatayı birlikte verir.

::: theorem thm:itp-hermite (Hermite interpolasyonu) {lean="none: Mathlib has no Hermite interpolation, and the error formula needs Rolle's theorem 2n + 2 times"}
@eq:itp-hermite probleminin tek bir çözümü vardır. $f \in C^{2n + 2}[a, b]$ olmak üzere $f_j = f(x_j)$ ve $f'_j = f'(x_j)$ ise, her $x \in [a, b]$ için, $x$'i ve düğümleri içeren en küçük aralıkta şu eşitliği sağlayan bir $\xi$ vardır:
$$ f(x) - p(x) = \frac{f^{(2n + 2)}(\xi)}{(2n + 2)!} \, \ell(x)^2 . $$ {#eq:itp-hermite-error}
:::

::: proof
$p \mapsto (p(x_0), p'(x_0), \dots, p(x_n), p'(x_n))$ dönüşümü, $\mathcal{P}_{2n + 1}$ uzayından $\mathbb{R}^{2n + 2}$ uzayına doğrusaldır. $p$ bu dönüşümün çekirdeğindeyse her $x_j$, $p$'nin çift katlı sıfırıdır, dolayısıyla $\ell^2$, $p$'yi böler. $\ell^2$'nin derecesi $2n + 2$ olduğundan $p = 0$ olur. Aynı sonlu boyutlu iki uzay arasındaki birebir bir doğrusal dönüşüm örtendir, bu yüzden problemin tek bir çözümü vardır.

Hata için $x$ düğümlerden farklı olsun ve $g(t) = f(t) - p(t) - K \ell(t)^2$ fonksiyonu $t = x$'te sıfır olacak biçimde $K$'yi seçin. O zaman $g$'nin birbirinden farklı $n + 2$ sıfırı vardır: $x_0, \dots, x_n, x$. Rolle teoremine (@thm:rolle) göre $g'$'nün, bu sıfırların ardışık ikilileri arasında kalan $n + 1$ sıfırı vardır ve $g'$ ayrıca $n + 1$ düğümde de sıfır olur. $g'$'nün bu $2n + 2$ sıfırı birbirinden farklıdır. Rolle teoremini $2n + 1$ kez daha uygulamak, $g^{(2n + 2)}(\xi) = 0$ olacak biçimde bir $\xi$ verir, yani $f^{(2n + 2)}(\xi) = K (2n + 2)!$ olur.
:::

## Çakışan düğümlü tablolar

Newton biçimi Hermite verisi için de çalışır. Her düğümü iki kez yazın: $z_0 = z_1 = x_0$, $z_2 = z_3 = x_1$ ve böyle devam eder. Bölünmüş fark tablosunu, @eq:itp-confluent içindeki $f[x_j, x_j] = f'_j$ ile kurun. Şu polinom
$$ p(x) = \sum_{k = 0}^{2n + 1} f[z_0, \dots, z_k] \prod_{i = 0}^{k - 1} (x - z_i) $$
@eq:itp-hermite problemini çözer: ikişer ikişer birleşen farklı $z_i$ düğümlerindeki interpolasyon polinomlarının limitidir ve bu polinomlar $f$ ile onun bölünmüş farklarına uyar.

::: example ex:itp-hermite-cubic (Kübik bir Hermite interpolasyon polinomu)
$p(0) = 0.2$, $p'(0) = 1.5$, $p(1) = 0.8$ ve $p'(1) = -1$ alın. $z = 0, 0, 1, 1$ üzerindeki tablonun ilk sütunu $f[0, 0] = 1.5$, $f[0, 1] = 0.6$, $f[1, 1] = -1$ değerlerinden oluşur. Sonraki sütun $f[0, 0, 1] = 0.6 - 1.5 = -0.9$ ve $f[0, 1, 1] = -1 - 0.6 = -1.6$ olur, son değer ise $f[0, 0, 1, 1] = -1.6 + 0.9 = -0.7$ olur. Böylece
$$ p(x) = 0.2 + 1.5 x - 0.9 x^2 - 0.7 x^2 (x - 1) , $$
ve $p(1) = 0.8$, $p'(1) = 1.5 - 1.8 - 0.7 = -1$ bulunur. @fig:itp-hermite içindeki resim bu kübik polinomu gösterir.
:::

::: figure fig:itp-hermite {fig=c1-itp-hermite width=0.7}
@ex:itp-hermite-cubic örneğindeki kübik Hermite interpolasyon polinomu, $[0, 1]$ aralığında. $0.2$'de $1.5$ eğimle başlar ve $0.8$'de $-1$ eğimle biter (kesikli teğetler). En yüksek noktası $0.92$ civarındadır.
:::

Uzunluğu $h$ olan bir aralıkta, $n = 1$ için @eq:itp-hermite-error şu hata sınırını verir: $\lVert f^{(4)} \rVert_\infty h^4/384$. Bunun nedeni $\lvert (x - x_0)(x - x_1) \rvert \le h^2/4$ olmasıdır. Bir ızgara üzerindeki kübik Hermite parçaları, sürekli birinci türevi olan bir fonksiyon verir ve $f$'nin eğimlerini gerektirir.

## Başka veriler

Bir karşı örnek: değerler ve türevler üzerindeki her koşul kümesinin bir çözümü olduğu doğru değildir. $p(-1) = f_0$, $p'(0) = d$ ve $p(1) = f_1$ olacak biçimde bir $p \in \mathcal{P}_2$ isteyin. $p(x) = c_0 + c_1 x + c_2 x^2$ için koşullar $c_0 - c_1 + c_2 = f_0$, $c_1 = d$, $c_0 + c_1 + c_2 = f_1$ olarak yazılır. Birinci ve sonuncu koşul $c_1 = (f_1 - f_0)/2$ verir. Bu yüzden $d = (f_1 - f_0)/2$ olmadıkça çözüm yoktur, olduğunda ise sonsuz çözüm vardır. Değerin verilmediği bir noktada türev içeren bu tür problemlere Birkhoff interpolasyonu denir. Her türevin aynı noktadaki bütün daha düşük mertebeli türevlerle birlikte verildiği Hermite verisi ise her zaman çözülebilir; @thm:itp-hermite teoreminin ispatı, $i < m_j$ için $p^{(i)}(x_j)$ koşullarına genişler.

::: pitfall pit:itp-hermite-slopes
@eq:itp-hermite-error hatası, eğimlerin kesin olduğunu varsayar. Eğimler verinin sonlu farklarından geliyorsa, mertebesi $h$ ya da $h^2$ olan hataları $h$ ile çarpılarak interpolasyon polinomuna girer ve $h^4$ mertebesi kaybolur. @sec:itp-splines eğimlerden kaçınır.
:::

::: check chk:itp-hermite
1. $f(x) = x^4$ fonksiyonunun $0$ ve $1$ düğümlerindeki Hermite interpolasyon polinomunu yazın.
2. 1\. soruda bulduğunuz interpolasyon polinomunun $x = \frac{1}{2}$'deki hatasını bulun ve @eq:itp-hermite-error ile karşılaştırın.
3. $n + 1$ düğümde değerleri, birinci ve ikinci türevleri içeren Hermite probleminin kaç koşulu vardır ve $p$ hangi uzayda yer alır?
:::
