---
title: "Bağlantı: diferansiyel denklemler ve rastgele zamanlar"
source: content/N24-integral-equations/01-volterra-equations/10-volt-link-ode-renewal.md
source_hash: "893999f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Burada, bir rezolvent çekirdeğinin başka bir adla bilindiği iki yer vardır. Sonraki hiçbir şey bunlara bağlı değildir.

## Sabitlerin değişimi {#sec:volt-link-ode link=N4}

$A$ gerçek bir $n \times n$ matris olsun ve $\mathbf{x}(0) = \mathbf{x}_0$ ile $\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$ olsun. Bir integral almak, $\mathbf{g}(t) = \mathbf{x}_0 + \int_0^t \mathbf{b}(s) \, ds$ ile $\mathbf{x}(t) = \mathbf{g}(t) + \int_0^t A \, \mathbf{x}(s) \, ds$ verir. Bu, bir vektör için, çekirdeği sabit $A$ olan bir Volterra denklemidir. @ex:volt-resolvents örneğindeki hesap, $\lambda$'nın yerine $A$ konunca, $k_n(t, s) = A^n \frac{(t - s)^{n-1}}{(n-1)!}$'i ve $r(t, s) = A e^{(t - s)A}$ rezolvent çekirdeğini verir. Demek ki
$$ \mathbf{x}(t) = \mathbf{g}(t) + \int_0^t A e^{(t - s)A} \, \mathbf{g}(s) \, ds = e^{tA} \mathbf{x}_0 + \int_0^t e^{(t - s)A} \, \mathbf{b}(s) \, ds . $$
İkinci biçim birinciden kısmi integrasyonla çıkar, çünkü $A e^{(t - s)A}$, $-\frac{\partial}{\partial s} e^{(t - s)A}$'dır. Bu, @thm:lsys-variation-constants teoreminin formülüdür. Demek ki sabitlerin değişimi, birinci mertebeden bir denklemin rezolventidir.

## Yenileme fonksiyonu {#sec:volt-link-renewal link=P4}

P4'te ampullerin $X_1, X_2, \dots$ ömürleri, aynı dağılımlı bağımsız rastgele değişkenlerdir. $n$ numaralı değiştirmenin zamanı $S_n = X_1 + \dots + X_n$'dir. $U(t)$ yenileme fonksiyonu, $t$ anına kadarki değiştirmelerin ortalama sayısıdır (@def:renw-function) ve $U(t) = \sum_{n \ge 1} \mathbb{P}(S_n \le t)$'dir.

Dağılımın yoğunluğu $f$ olsun. O zaman $S_n$'nin yoğunluğu $f^{*n}$'dir ve $\mathbb{P}(S_n \le t) = \int_0^t f^{*n}(s) \, ds$'dir. $n$ üzerinden toplam şudur:
$$ U(t) = \int_0^t h(s) \, ds , $$ {#eq:volt-renewal-function}
burada $h$, @sec:volt-renewal kısmının yenileme yoğunluğudur. Bu, @sec:volt-opening kısmındaki akıl yürütmeye bir ispat verir. $U$ için denklemi bulmak üzere @eq:volt-lamps denkleminin integralini alın; bu, $z(t) = \mathbb{P}(X_1 \le t)$ ile P4'ün yenileme denklemidir (@prop:renw-equation). İlk ampul 0 anında bir değiştirme sayılırsa yenileme fonksiyonu $1 + U$'dur.

Lambalar için $U(t) = \int_0^t \frac12 (1 - e^{-2s}) \, ds = \frac t2 - \frac14 + \frac14 e^{-2t}$'dir. P4 aynı formülü bir Poisson sürecinin noktalarını sayarak bulur (@eq:renw-gamma). @thm:volt-renewal teoreminin 2. maddesi $U(t + \ell) - U(t) \to \frac\ell\mu$'dür; bu, Blackwell teoreminin ifadesidir. P4 onu bir kafes üzerindeki dağılımlar için bir Markov zinciriyle ispatlar, @exr:renw-blackwell-coupling ise yoğunluğu olan dağılımları bağlaşımla ele alır. Burada ispat, bir holomorf fonksiyonun sıfırlarıyla ilgilidir.
