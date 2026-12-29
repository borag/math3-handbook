---
title: "Geri dönebilir miyiz?"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/01-taub-opening.md
source_hash: "72c7ad77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Toplam olmayan limitler

$a_0, a_1, a_2, \dots$, kısmi toplamları $s_n = a_0 + \dots + a_n$ olan karmaşık sayılar olsun. Kısmi toplamlar yakınsamadığında $\sum a_n$'ye bir değer vermenin iki klasik yolu vardır. Birincisi [[cesaro-mean|aritmetik ortalamaların]] limitidir:
$$ \sigma_n = \frac{s_0 + s_1 + \dots + s_n}{n + 1} . $$
$\sigma_n \to s$ ise seri $s$'ye *(C, 1) toplanabilirdir*. İkincisi, $x \to 1-$ iken $f(x) = \sum_{n \ge 0} a_n x^n$ [[abel-mean|Abel ortalamalarının]] limitidir. Bu kuvvet serisinin $0 \le x < 1$ için yakınsadığını her zaman varsayarız. $f(x) \to s$ ise seri $s$'ye *Abel toplanabilirdir*.

Bu zincirdeki her adım, aynı $s$ değeriyle, bir teoremdir:
$$ \sum_{n=0}^\infty a_n = s \quad \Longrightarrow \quad \text{(C, 1) toplanabilir, toplam } s \quad \Longrightarrow \quad \text{Abel toplanabilir, toplam } s . $$
İkinci adım @prop:fejr-cesaro-abel önermesidir. İki adım birlikte Abel teoremidir (@thm:abel). Adımların hiçbirinin karşıtı yoktur. $a_n = (-1)^n$ için kısmi toplamlar $1, 0, 1, 0, \dots$'dır, $\sigma_n$ ortalamaları $\frac12$'ye yakınsar ve $f(x) = \frac{1}{1 + x} \to \frac12$ olur. $a_n = (-1)^n n$ için Abel ortalamaları $-\frac14$'e yakınsar, $\sigma_n$ sayıları ise yakınsamaz (@exr:fejr-abel-not-cesaro).

Ama bu nedenle salınan bir serinin büyük terimleri vardır. @fig:taub-two-ways ispatlayacağımız şeyi gösterir. Terimler, bir $C$ sabitiyle $n a_n \ge -C$ anlamında fazla negatif değilse her ok tersine çevrilebilir. Demek ki aynı anda bütün terimlere bağlı olan Abel ortalamalarının bir limiti, büyük indisli her bir kısmi toplamın $s$'ye yakın olduğunu söyler.

::: figure fig:taub-two-ways {fig=n23-taub-two-ways width=0.85}
Yakınsaklık, aritmetik ortalamalarla toplanabilme ve Abel toplanabilmesi. Sağa giden oklar her seri için geçerlidir. Sola giden kesikli oklar bir koşul gerektirir. Burada $a_n$'ler gerçektir ve tek bir $C$ sabitiyle bütün $n \ge 1$'ler için $n a_n \ge -C$ olduğu varsayılır.
:::

## Asallar

İkinci problem @eq:taub-factorial-mean eşitliğindeki problemdir. $\psi(x) = \sum_{n \le x} \Lambda(n)$, hesaplanması zor bir basamak fonksiyonudur ve $\frac1x \sum_{n \le x} \psi(x/n)$ ortalaması küçük bir hatayla $\ln x - 1$'dir. $\psi(x)$'in büyüklüğünü istiyoruz.

$\psi(x)/x$'in bir $c$ limiti varsa @eq:taub-factorial-mean, $c = 1$ verir (@chk:taub-opening). Ama limit var mıdır? 1852'de Chebyshev faktöriyelleri kullandı ve büyük $x$ için $\psi(x)/x$'in 1'e yakın iki pozitif sayı arasında kaldığını buldu [@chebyshev1852]. Bu, soruyu cevaplamaz. Limitin var olduğunun ilk ispatları 1896'da Hadamard ve de la Vallée Poussin'den geldi [@hadamard1896; @vallee1896].

## İki ortalama da evrişimdir

Şimdi iki problemi aynı biçimde yazıyoruz. $y > 0$ için $s(y) = \sum_{0 \le n \le y} a_n$ olsun. $t > 0$ için $e^{-n/t} = \frac1t \int_n^\infty e^{-y/t} \, dy$'dir, dolayısıyla
$$ \sum_{n=0}^\infty a_n e^{-n/t} = \frac1t \int_0^\infty s(y) e^{-y/t} \, dy . $$ {#eq:taub-abel-integral}
Yer değiştirmeye @thm:fub-fubini gereğince izin vardır, çünkü yakınsaklık aralığının içinde $\sum |a_n| e^{-n/t} < \infty$'dur. Sol taraf $f(e^{-1/t})$ Abel ortalamasıdır. $\frac1t e^{-y/t}$ ağırlığı, $\frac1t$ çarpanı bir yana, yalnızca $y/t$ oranına bağlıdır. Logaritma alınca oranlar fark olur. $t = e^x$ ve $y = e^u$ koyar ve şunu elde ederiz:
$$ f(e^{-1/t}) = \int_{\mathbb{R}} k(x - u) h(u) \, du = (k * h)(x) , \qquad h(u) = s(e^u) , \quad k(v) = e^{-v} \exp(-e^{-v}) . $$ {#eq:taub-abel-convolution}

$\psi$'nin ortalaması, integralin yerinde bir toplamla, aynı biçimdedir. $h(u) = e^{-u} \psi(e^u)$ ve $x = e^u$ için
$$ \frac1x \sum_{n \le x} \psi \Big( \frac xn \Big) = \sum_{n \ge 1} \frac1n \, h(u - \ln n) . $$
@sec:taub-prime kısmında bunun bir kez daha integralini alırız ve o zaman bu, bir $k$ fonksiyonuyla $k * h$ evrişimi olur.

Demek ki iki problemde de $x \to \infty$ iken $(k * h)(x)$'in limitini biliyor ve $h$'nin limitini istiyoruz. İki engel vardır.

- Çekirdek bilgi yitirebilir. $k \in L^1(\mathbb{R})$ olsun ve $\hat k$ dönüşümü bir $\xi_0$ noktasında sıfır olsun. O zaman $h(x) = e^{2\pi i x \xi_0}$ fonksiyonu için $k * h = \hat k(\xi_0) h = 0$'dır. $\xi_0 \ne 0$ için bu $h$'nin limiti yoktur. $\xi_0 = 0$ için $h$ sabittir ve $k * h = 0$ bize hangi sabit olduğunu söylemez. Wiener teoremi, $L^1(\mathbb{R})$'deki bir çekirdeğin sınırlı fonksiyonlar hakkında bilgi yitirmesinin tek yolunun $\hat k$'nin sıfırları olduğunu söyler.
- Bir ortalama kısa bir tepeyi görmez. $h$'nin bütün ortalamaları $c$'ye yakınsasa bile $h$ fonksiyonunun giderek daralan tepeleri olabilir. Bu yüzden $h$ üzerine bir koşul gerekir ve doğru koşul, $h$'nin hızla düşemeyeceğini söyler.

Bölüm önce, @sec:taub-tauber ve @sec:taub-karamata kısımlarında, kuvvet serilerini polinomlarla ve Fourier dönüşümü kullanmadan ele alır. Sonuç, Hardy ve Littlewood'un teoremidir (@thm:taub-hardy-littlewood). Ardından @sec:taub-division kısmında $\hat k$'ye bölme, @sec:taub-wiener kısmında Wiener teoremi gelir. Son kısımlar onu kullanır: yeniden kuvvet serileri için, asal sayı teoremi için ve kutbu olan Dirichlet serileri için.

::: check chk:taub-opening
1. $x \to \infty$ iken $\psi(x)/x \to c$ olduğunu varsayın. @eq:taub-factorial-mean ile $c = 1$ olduğunu gösterin.
2. $h(u) = s(e^u)$ olsun. $\frac1t \int_0^t s(y) \, dy$ ortalamasını $(k * h)(\ln t)$ olarak yazın ve $k$'yi verin.
3. $n \ge 0$ için $a_n = (-1)^n$ olsun. Hangi $C$ sabitleri için bütün $n \ge 1$'lerde $n a_n \ge -C$ geçerlidir?
:::
