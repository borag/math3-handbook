---
title: "Bağlantı: doğrusal bir sistemin yanıtları"
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/10-lopc-link-transfer-function.md
source_hash: "d07a8b21"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N4, sabit katsayılı doğrusal bir denklemin çözümünü bir fonksiyonla evrişim olarak yazar ve bu bölüm o fonksiyonun dönüşümünden nasıl bulunacağını gösterir. Sinyal işlemede, integrallerin yerinde toplamlarla, diziler için aynı resim vardır. Bu kısım ikisini karşılaştırır.

## Bir darbeye yanıt {#sec:lopc-link-response link=C6}

$p$, derecesi $m \ge 1$, baş katsayısı 1 ve sıfırları basit $\alpha_1, \dots, \alpha_m$ olan bir polinom olsun. $D = \frac{d}{dt}$ ile $p(D) y = x$ denklemine, $t = 0$'da durgun olan bir sistem için bakarız; yani $y$ ve $m - 1$ mertebesine kadar türevleri orada 0'dır. $x$ sürekli olsun ve bir yerde mutlak yakınsayan bir dönüşümü olsun. Türev kuralı gereğince $p(s) Y(s) = X(s)$'dir.
$$ H(s) = \frac{1}{p(s)} , \qquad h(t) = \sum_{k=1}^m \frac{e^{\alpha_k t}}{p'(\alpha_k)} \quad (t \ge 0) $$ {#eq:lopc-response}
ile @prop:lopc-heaviside ve @thm:lopc-convolution $y = h * x$ verir. $x$ bir darbeyse, yani kısa bir $[0, \varepsilon]$ aralığının dışında 0 olan ve integrali 1 olan bir $\ge 0$ fonksiyonuysa, küçük $\varepsilon$ için $y$, $h$'ye yakındır. Demek ki $h$ bir darbeye yanıttır ve $H$ onun dönüşümüdür (@eq:lsys-transfer).

C6'da zaman ayrıktır. Doğrusal ve zamanla değişmeyen bir sistemin bir $h[n]$ [[impulse-response]] vardır ve çıktı $\sum_k x[k] \, h[n - k]$ toplamıdır (@thm:ltis-convolution). Sistem için [[transfer-function]], $\sum_n h[n] z^{-n}$ [[z-transform]] olarak tanımlanır (@def:ztrf-transfer-function). Demek ki $e^{-st}$'nin yerini $z^{-n}$ alır. Zaman adımı $\tau$ ise $z = e^{s\tau}$'dur.

| | sürekli zaman | ayrık zaman |
| --- | --- | --- |
| yanıt | $y(t) = \int_0^t h(t - u) \, x(u) \, du$ | $y[n] = \sum_{k=0}^n h[n - k] \, x[k]$ |
| $h$'nin dönüşümü | $H(s) = \int_0^\infty h(t) \, e^{-st} \, dt$ | $\sum_{n \ge 0} h[n] \, z^{-n}$ |
| şuradaki bir kutup | $s = \alpha$ | $z = q$ |
| şu terimi verir | $e^{\alpha t}$ | $q^n$ |
| sönme koşulu | $\operatorname{Re} \alpha < 0$ | $\lvert q \rvert < 1$ |

*Birinden ötekine.* Yanıttan örnekler alın: $n \ge 0$ için $h[n] = h(n\tau)$. @eq:lopc-response gereğince bu, $q_k = e^{\alpha_k \tau}$ ile $\sum_k \frac{1}{p'(\alpha_k)} q_k^n$'dir ve ayrık sistemin aktarım fonksiyonu şudur:
$$ \sum_{k=1}^m \frac{1}{p'(\alpha_k)} \cdot \frac{z}{z - q_k} \qquad \big( |z| > \max_k |q_k| \big) . $$ {#eq:lopc-sampled}
Bir $\alpha$ kutbu $e^{\alpha\tau}$ kutbu olur ve $|e^{\alpha\tau}| = e^{\tau \operatorname{Re} \alpha}$'dır. $\alpha - \alpha'$, $\frac{2\pi i}{\tau}$'nun bir katıysa iki $\alpha$ ve $\alpha'$ kutbu aynı $q$'yu verebilir. Bu, örneklemenin yol açtığı bilgi kaybıdır.

*Kararlılık.* Ayrık bir sistem, sınırlı bir girdi her zaman sınırlı bir çıktı veriyorsa kararlıdır (@def:ltis-stable) ve @thm:ztrf-stability gereğince bu, $q \ne 0$ kutuplarının $|q| < 1$'de bulunması demektir. Sürekli zamanda bütün $\operatorname{Re} \alpha_k < 0$ olsun. O zaman $\int_0^\infty |h| < \infty$ ve $|y(t)| \le \sup|x| \int_0^\infty |h|$'dir. Karşıt olarak $\operatorname{Re} \alpha_1 \ge 0$ olsun ve $\omega = \operatorname{Im} \alpha_1$ ile sınırlı $x(t) = e^{i\omega t}$ girdisini alalım. $\operatorname{Re} \alpha_1 = 0$ için $\frac{1}{p(s) (s - i\omega)}$ fonksiyonunun $\alpha_1$'de çift katlı bir kutbu vardır ve $y$'nin $t$ gibi büyüyen bir terimi vardır. $\operatorname{Re} \alpha_1 > 0$ için $e^{\alpha_1 t}$'li bir terimi vardır. Demek ki koşul, $H$'nin bütün kutuplarının sol yarı düzlemde bulunmasıdır ve $z = e^{s\tau}$ dönüşümü onu birim diske taşır.

$y'' + 3y' + 2y = x$ için $H(s) = \frac{1}{(s + 1)(s + 2)}$ ve $h(t) = e^{-t} - e^{-2t}$ elde ederiz. $q = e^{-\tau}$ ile örneklerin aktarım fonksiyonu şudur:
$$ \frac{z}{z - q} - \frac{z}{z - q^2} = \frac{(q - q^2) \, z}{(z - q)(z - q^2)} . $$

Sonraki hiçbir şey bu kısma bağlı değildir.

::: check chk:lopc-link-response
1. Bir devrenin yanıtı $h(t) = e^{-t} \sin 3t$'dir. $H$'nin kutuplarını ve $\tau = \frac\pi3$ olan ayrık sistemin kutuplarını bulun. Ne fark ediyorsunuz?
2. $y'' + y = x$ denkleminin sınırlı bir $h(t) = \sin t$ yanıtı vardır. Çıktısı sınırsız olan sınırlı bir girdi bulun.
:::
