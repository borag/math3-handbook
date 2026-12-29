---
title: Üç küçük problem
source: content/N24-integral-equations/08-riemann-hilbert/01-rhpr-opening.md
source_hash: "d3f5edd5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Gamma$ birim çember olsun. $|z| < 1$ için ve $|z| > 1$ için holomorf olan, her iki tarafta çembere kadar sürekli olan ve $\infty$'da sınırlı olan bir $\Phi$ fonksiyonu arıyoruz. Çember üzerinde $\Phi^+$ içeriden, $\Phi^-$ dışarıdan limittir. İçeride $\Phi$'nin bir kuvvet serisi vardır. Dışarıda ise $\frac1z$'ye göre bir serisi vardır:
$$ \Phi(z) = \sum_{n \ge 0} a_n z^n \quad (|z| < 1) , \qquad \Phi(z) = \sum_{n \le 0} b_n z^n \quad (|z| > 1) . $$ {#eq:rhpr-two-series}
Demek ki $\Phi^+$'nın Fourier katsayıları $n \ge 0$ için $a_n$, $n < 0$ için 0'dır. $\Phi^-$'nin Fourier katsayıları $n \le 0$ için $b_n$, $n > 0$ için 0'dır.

::: example ex:rhpr-three (Çember üzerinde üç problem)
*Birinci problem: $\Phi^+(t) = t \, \Phi^-(t)$.* $t^n$'nin katsayılarını karşılaştırırız. $n \ge 2$ için $a_n = 0$ elde ederiz. $n = 1$ ve $n = 0$ için $a_1 = b_0$ ve $a_0 = b_{-1}$ elde ederiz. $n < 0$ için $0 = b_{n-1}$ elde ederiz. $c_0 = a_0$ ve $c_1 = a_1$ ile çözümler şunlardır:
$$ \Phi(z) = c_0 + c_1 z \quad \text{içeride} , \qquad \Phi(z) = c_1 + \frac{c_0}{z} \quad \text{dışarıda} . $$ {#eq:rhpr-first}
İki serbest sabit vardır.

*İkinci problem: $\Phi^+(t) = t^{-1} \, \Phi^-(t)$.* $n \ge 0$ için $a_n = b_{n+1} = 0$ elde ederiz, dolayısıyla içeride $\Phi = 0$'dır. O zaman $\Phi^- = t\Phi^+ = 0$'dır ve dışarıda da $\Phi = 0$'dır. Yalnızca 0 bir çözümdür.

*Üçüncü problem: $\Phi^+(t) = t^{-2} \, \Phi^-(t) + g(t)$*; burada $g$, Fourier katsayıları $g_n$ olan, verilmiş bir Hölder sürekli fonksiyondur. $n \ge 0$ için $a_n = b_{n+2} + g_n = g_n$ elde ederiz. $n = -1$ için $0 = b_1 + g_{-1}$ elde ederiz ve $b_1 = 0$ olduğundan bu şu koşuldur:
$$ g_{-1} = 0 , \qquad \text{yani} \quad \int_\Gamma g(\tau) \, d\tau = 0 . $$ {#eq:rhpr-one-condition}
$n \le -2$ için $b_{n+2} = -g_n$ elde ederiz. Demek ki $g$ koşulu sağlıyorsa tam olarak bir çözüm vardır. Örneğin $g(t) = 2t + \frac{5}{t^2}$, içeride $\Phi(z) = 2z$ ve dışarıda $\Phi(z) = -5$ verir. $g(t) = \frac1t$ için çözüm yoktur.
:::

$t$ çemberi bir kez dolaşınca $t$, 0'ın çevresini pozitif yönde bir kez, $t^{-1}$ öteki yönde bir kez, $t^{-2}$ öteki yönde iki kez dolaşır. Serbest sabitlerin sayısı eksi koşulların sayısı birinci problemde 2, ikincide 0, üçüncüde $-1$'dir.

| Katsayı | 0'ın çevresinde dönüş | Serbest sabitler | $g$ üzerindeki koşullar | Fark |
| --- | --- | --- | --- | --- |
| $t$ | 1 | 2 | 0 | 2 |
| $t^{-1}$ | $-1$ | 0 | 0 | 0 |
| $t^{-2}$ | $-2$ | 0 | 1 | $-1$ |

Her satırda fark, dönüşlerin sayısı artı 1'dir. Bu bir rastlantı değildir ve çembere bağlı değildir.

## Problem

$\Gamma$, Bölüm 6'daki gibi, $D$ iç bölgesi solunda olan, $C^2$ sınıfından bir kapalı eğridir.

::: definition def:rhpr-problem (Riemann-Hilbert problemi) {lean="none: Mathlib has no boundary values on a closed curve"}
$G$ ve $g$, $\Gamma$ üzerinde sürekli fonksiyonlar olsun ve her $t$ için $G(t) \ne 0$ olsun. *Katsayısı* $G$ ve *sağ tarafı* $g$ olan **Riemann-Hilbert problemi** (Riemann-Hilbert problem) şu özellikleri olan bir $\Phi$ fonksiyonunu sorar.

1. $\Phi$, $\mathbb{C} \setminus \Gamma$ üzerinde holomorftur.
2. $\Phi$'nin $D$ üzerindeki kısmının $D \cup \Gamma$'ya sürekli bir genişlemesi vardır ve bunun $\Gamma$ üzerindeki değerleri $\Phi^+$'dır. Dışarıda da $\Phi$'nin $\Gamma$'ya sürekli bir genişlemesi vardır ve değerleri $\Phi^-$'dir.
3. Her $t \in \Gamma$ için
$$ \Phi^+(t) = G(t) \, \Phi^-(t) + g(t) . $$ {#eq:rhpr-problem}
4. $\Phi$, *$\infty$'da sonlu derecelidir*: yeterince büyük her $|z|$ için $|\Phi(z)| \le M |z|^n$ olan $M$ ve $n \ge 0$ sayıları vardır.

$g = 0$ için problem *homojendir*.
:::

Bu bölümde bir *çözümün* her zaman bu dört özelliği vardır. Birçok problemde $\infty$'da daha fazlası istenir. Özellik 4, $n = 0$ ile geçerliyse $\Phi$ fonksiyonu *$\infty$'da sınırlıdır*. O zaman $\Phi(\frac1w)$'nin $w = 0$'da kaldırılabilir bir tekil noktası vardır (@thm:laur-riemann-removable), dolayısıyla $\Phi(\infty)$ limiti vardır. Üçüncü sınıf, $\Phi(\infty) = 0$ olan çözümlerden oluşur. Üç sınıftaki çözümlerin sayıları farklıdır. Bu yüzden aşağıdaki her sayım hangi sınıfı saydığını söyler.

$G = 1$ için problem, Bölüm 6'daki $\Phi^+ - \Phi^- = g$ problemidir. $0 < \alpha < 1$ ile $g \in C^\alpha(\Gamma)$ ise $Cg$ Cauchy integrali, $\infty$'daki limiti 0 olan bir çözümdür (@thm:plem-sokhotski-plemelj). @thm:plem-boundary-values içindeki madde 4 gereğince, limiti bu olan tek çözüm odur.

$G$'nin sıfırı olmadığı varsayımı gereklidir. Bir sıfırda neyin bozulduğunu @exr:rhpr-zero gösterir. Literatürde adlar farklıdır: @eq:rhpr-problem için bazı kitaplar Riemann problemi ya da Hilbert problemi der. Bu kitapta *Hilbert problemi*, @sec:rhpr-hilbert kısmındaki problemdir.

::: check chk:rhpr-opening
1. $\Phi^+ = t\Phi^-$'nin hangi çözümleri $\Phi(\infty) = 0$'ı sağlar?
2. $\Phi^+ = t^{-1}\Phi^-$'nin, büyük $|z|$ için $|\Phi(z)| \le M|z|$ olan bütün çözümlerini bulun.
3. $g(t) = t^3 - \frac{1}{t^3}$ için $\Phi^+ = t^{-2}\Phi^- + g$'yi, $\Phi$ $\infty$'da sınırlı olacak biçimde çözün.
:::
