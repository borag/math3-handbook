---
title: "Yeniden Littlewood teoremi"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/06-taub-littlewood.md
source_hash: "90741b72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Abel ortalamalarının çekirdeği

@sec:taub-opening kısmında bir serinin Abel ortalamalarını bir evrişim olarak yazdık. Şimdi onları Pitt teoremiyle ele alabiliriz. Yalnızca bir Fourier dönüşümüne bakmamız gerekir.

::: proposition prop:taub-abel-kernel (Abel yönteminin çekirdeği) {lean="none: Mathlib has the gamma integral, and no Tauberian theorem that uses this kernel"}
$v \in \mathbb{R}$ için $k(v) = e^{-v} \exp(-e^{-v})$ olsun. O zaman $k > 0$, $\int_{\mathbb{R}} k \, dv = 1$'dir ve şu geçerlidir:
$$ \hat k(\xi) = \Gamma(1 + 2\pi i \xi) \ne 0 \qquad (\xi \in \mathbb{R}) . $$
:::

::: proof
$y = e^{-v}$ koyarız. O zaman $dy = -y \, dv$ ve $e^{-2\pi i v \xi} = y^{2\pi i \xi}$'dir, dolayısıyla
$$ \int_{\mathbb{R}} k(v) \, e^{-2\pi i v \xi} \, dv = \int_0^\infty e^{-y} \, y^{2\pi i \xi} \, dy = \Gamma(1 + 2\pi i \xi) . $$
$|y^{2\pi i \xi}| = 1$ olduğundan integral mutlak yakınsar. $\xi = 0$ için 1'dir. Gama fonksiyonunun sıfırı yoktur (@cor:gz-gamma-no-zeros).
:::

@eq:gmfn-one-line gereğince mutlak değer şudur:
$$ |\hat k(\xi)| = \sqrt{\frac{2\pi^2 \xi}{\sinh 2 \pi^2 \xi}} \qquad (\xi \ne 0) . $$ {#eq:taub-abel-kernel-size}
Hiçbir zaman 0 değildir, ama hızla azalır: $\xi = \frac14, \frac12, 1$'deki değerler $0.266$, $0.0320$ ve $0.000325$'tir. @fig:taub-abel-kernel iki fonksiyonu da gösterir.

::: figure fig:taub-abel-kernel {fig=n23-taub-abel-kernel width=0.95}
Solda: $v = 0$'da $\frac1e$ maksimumuyla $k(v) = e^{-v} \exp(-e^{-v})$ çekirdeği. Sağda: $|\xi| \le 1$ için dönüşümünün mutlak değeri $|\Gamma(1 + 2\pi i \xi)|$.
:::

## İkinci bir ispat

::: proof (@cor:taub-littlewood için ikinci bir ispat)
Gerçek ve sanal kısımlara bakarak, $C > 0$ ile $n |a_n| \le C$ olan gerçek $a_n$'leri ele almak yeter. $x \to 1-$ iken $f(x) = \sum a_n x^n \to s$ olsun, $t > 0$ için $s(t) = \sum_{0 \le n \le t} a_n$ olsun ve $u \in \mathbb{R}$ için $h(u) = s(e^u)$ olsun. $u < 0$ için bu, $a_0$ sabitidir. @thm:taub-pitt teoreminin varsayımlarını kontrol ederiz.

- *Ortalamanın bir limiti vardır.* @eq:taub-abel-convolution gereğince $(k * h)(\ln t) = f(e^{-1/t})$'dir. Bu, $t \to \infty$ iken $s = s \, \hat k(0)$'a yakınsar.
- *$h$ fonksiyonu sınırlıdır.* $f$ fonksiyonu $[0, 1)$ üzerinde süreklidir ve 1'de bir limiti vardır, dolayısıyla bir $M$ için $|f| \le M$'dir. @eq:taub-bounded-sums gereğince bütün $N \ge 1$'ler için $|s_N| \le M + 2C$'dir ve $|s_0| = |f(0)| \le M$'dir.
- *$h$ fonksiyonu yavaş azalandır.* Bunu @eq:taub-slowly-sums ardından, $n a_n \ge -C$'den ispatladık.
- *$\hat k$ dönüşümünün sıfırı yoktur.* Bu, @prop:taub-abel-kernel önermesidir.

Demek ki $u \to \infty$ iken $h(u) \to s$ olur ve bu, $s_n \to s$ demektir.
:::

İspat iki taraflı $n |a_n| \le C$ sınırını yalnızca bir yerde, $h$'nin sınırlılığı için kullandı. Yalnızca $n a_n \ge -C$'yi biliyorsak @eq:taub-bounded-sums uygulanamaz ve $h$'nin sınırlı olduğunu başka bir akıl yürütme göstermelidir. @exr:taub-lambert başka bir yöntem için böyle bir akıl yürütme içerir. @thm:taub-hardy-littlewood teoreminin ispatı bu adımı gerektirmedi.

## Başka toplama yöntemleri

Teoremi zaten bildiğimize göre ne kazanırız? Karamata'nın ispatı $x^n$ kuvvetlerine bağlıdır. Yeni ispat, dönüşümünün sıfırı olmayan her $k \in L^1(\mathbb{R})$ çekirdeği için işler. Önceki gibi, $s(t)$'nin sınırlı ve $h$'nin yavaş azalan olması gerekir. İşte $s(t)$'nin bir ortalaması $s$'ye yakınsıyorsa bir seriye $s$ değerini veren üç yöntem.

| Yöntem | $t$'deki ortalama | $k(v)$ çekirdeği | $\hat k(\xi)$ |
| --- | --- | --- | --- |
| aritmetik ortalamalar | $\frac1t \int_0^t s(y) \, dy$ | $v \ge 0$ için $e^{-v}$, $v < 0$ için 0 | $\frac{1}{1 + 2\pi i \xi}$ |
| Abel | $\frac1t \int_0^\infty s(y) e^{-y/t} \, dy$ | $e^{-v} \exp(-e^{-v})$ | $\Gamma(1 + 2\pi i \xi)$ |
| Lambert | @exr:taub-lambert | oraya bakınız | $\xi \ne 0$ için $2\pi i \xi \, \Gamma(1 + 2\pi i \xi) \, \zeta(1 + 2\pi i \xi)$, $\xi = 0$ için 1 |

Son satır şaşırtıcıdır: zeta fonksiyonu, sıfırının olmadığı doğru üzerinde ortaya çıkar. [[lambert-summability|Lambert yöntemi]] için teorem bu yüzden asal sayı teoremi kadar güçlüdür (@exr:taub-mobius-sum). Çekirdekli genel yöntemler @sec:smby-kernel kısmının konusudur.

::: check chk:taub-littlewood
1. Tablonun birinci satırını doğrulayın: $\frac1t \int_0^t s(y) \, dy$'yi $(k * h)(\ln t)$ olarak yazın ve $\hat k$'yi hesaplayın.
2. Bir $h$ fonksiyonu sınırlı ve yavaş azalandır ve $x \to \infty$ iken $\int_{\mathbb{R}} e^{-v} \exp(-e^{-v}) h(x - v) \, dv \to 2$ olur. Bundan ne çıkar?
3. @prop:taub-abel-kernel gereğince $\xi = 1$'deki dönüşüm mutlak değerce yaklaşık $0.0003$'tür. Bu, $h(u) = \cos 2 \pi u$ fonksiyonunun Abel ortalamaları için ne anlama gelir?
:::
