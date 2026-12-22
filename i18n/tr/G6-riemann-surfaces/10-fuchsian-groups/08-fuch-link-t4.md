---
title: "Bağlantı: modüler formlar"
source: content/G6-riemann-surfaces/10-fuchsian-groups/08-fuch-link-t4.md
source_hash: "bc3fec23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım T4'ün okurları içindir. Cildin geri kalanı onu kullanmaz.

## Diferansiyel olarak ağırlığı 2 olan sivri formlar {#sec:fuch-link-t4-modular-forms link=T4}

T4, $\Gamma_0(N)$ için ağırlığı $2$ olan modüler formları ve sivri formları tanımlar (@def:bsdm-modular-form, @def:bsdm-cusp-form) ve $\dim S_2(\Gamma_0(N))$'nin $X_0(N)$'nin cinsi olduğunu söyler. Şimdi nedenini görebiliriz.

Alt satırı $(c, d)$ olan $\gamma \in \Gamma_0(N)$ için $d(\gamma \tau) = (c \tau + d)^{-2} \, d\tau$'dur. Demek ki $f(\gamma \tau) = (c \tau + d)^2 f(\tau)$ bütün $\gamma$'lar için ancak ve ancak $H$ üzerindeki $f(\tau) \, d\tau$ diferansiyeli $\Gamma_0(N)$ altında değişmez ise geçerlidir. Bunun @thm:fuch-quotient teoreminin haritalarında ne olduğunu kontrol ediyoruz.

*Eliptik noktalar.* $w$, mertebesi $m$ olan bir noktadaki bir disk koordinatı olsun ve $f(\tau) \, d\tau = \varphi(w) \, dw$ yazın. $\zeta^m = 1$ için $w \mapsto \zeta w$ altında değişmezlik $\varphi(\zeta w) \zeta = \varphi(w)$ der. Demek ki $\varphi$'de yalnızca $k \geq 1$ olan $w^{mk - 1}$ kuvvetleri ortaya çıkar. $u = w^m$ haritasında $w^{mk - 1} \, dw = \frac{1}{m} u^{k - 1} \, du$'dur ve diferansiyel holomorftur.

*Sivri uçlar.* $\sigma \infty$, genişliği $h$ olan bir sivri uç olsun. $\sigma$'nın alt satırı $(c, d)$ ile $f_\sigma(\tau) = (c \tau + d)^{-2} f(\sigma \tau)$ fonksiyonunun periyodu $h$'dir. Demek ki $q = e^{2 \pi i \tau/h}$'nin bir $\tilde{f}(q)$ fonksiyonudur. $f(\tau) \, d\tau$'nun $\sigma$ ile geri çekilmesi şudur:
$$ f_\sigma(\tau) \, d\tau = \frac{h}{2 \pi i} \, \tilde{f}(q) \, \frac{dq}{q} . $$ {#eq:fuch-cusp-differential}
Bir modüler form için $\tilde{f}$ sınırlıdır, dolayısıyla $q = 0$'da holomorftur. O zaman diferansiyel sivri uçta holomorftur ya da basit bir kutbu vardır. Ancak ve ancak $\tilde{f}(0) = 0$ ise holomorftur; bu da sivri form olma koşuludur.

Tersine, $X_0(N)$ üzerindeki holomorf bir diferansiyel, $H$ üzerinde bu özellikleri olan bir $f(\tau) \, d\tau$'ya geri çekilir. Demek ki $f \mapsto f(\tau) \, d\tau$, $S_2(\Gamma_0(N))$'den $\Omega(X_0(N))$ üzerine bir izomorfizmadır ve
$$ \dim S_2(\Gamma_0(N)) = g(X_0(N)) . $$ {#eq:fuch-cusp-forms-genus}
Sivri form olmayan bir modüler form, bazı sivri uçlarda basit kutupları olan ve rezidülerinin toplamı $0$ olan bir diferansiyel verir.

@prop:fuch-x011 gereğince $N = 11$ için uzayın boyutu $1$'dir ve programa göre $N \leq 10$ için $0$'dır. Bu, T4'ün kaynak göstererek aldığı @eq:bsdm-small-levels sonucunu ispatlar. @prop:bsdm-level-11 önermesinin $f_{11}$ formu uzayı gerer. $f_{11}(\tau) \, d\tau$'nun böleninin derecesi $2g - 2 = 0$'dır, dolayısıyla $f_{11}$'in $H$'de sıfırı yoktur. @eq:bsdm-f11 çarpımı da bunu gösterir.
