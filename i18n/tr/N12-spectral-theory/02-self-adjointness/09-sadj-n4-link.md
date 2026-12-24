---
title: "Sturm-Liouville problemleri"
source: content/N12-spectral-theory/02-self-adjointness/09-sadj-n4-link.md
source_hash: "e47b607d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Öz-eşlenik operatörler olarak düzgün problemler {#sec:sadj-link-n4 link=N4}

İsteğe bağlı bu kısım, bölümü, Sturm-Liouville problemlerinin Green fonksiyonlarıyla çözüldüğü N4 Bölüm 8'e bağlar. Kitabın geri kalanı buna dayanmaz.

Bir [[regular-sturm-liouville-problem|düzgün Sturm-Liouville problemi]] (@def:strm-regular), $[a, b]$ üzerinde $-(p y')' + q y = \lambda w y$ olan ve @def:strm-problem tanımındaki ayrık @eq:strm-conditions koşullarını sağlayan $\lambda$ ve $y \ne 0$'ı sorar. $p = w = 1$ alıyoruz; genel olarak uzay $L^2([a, b], w \, dx)$'tir. İki uç da düzgündür, dolayısıyla limit çember durumundadır. @sec:sadj-extensions kısmındaki gibi, $C_c^\infty(a, b)$ üzerindeki minimal $\tau$ operatörünün indeksleri $(2, 2)$, eşleniği ise $H^2(a, b)$ üzerindeki $\tau$'dur. N4'ün Lagrange özdeşliği (@prop:strm-lagrange), bir potansiyelle @eq:sadj-boundary-form-interval sınır formudur.

$b$'deki koşul, $(y(b), y'(b))$'nin gerçek $(\sin\beta, \cos\beta)$ vektörünün bir katı olduğunu söyler, dolayısıyla sınır formu $b$'de ve aynı biçimde $a$'da sıfırdır. Demek ki N4 Bölüm 8'in her problemi öz-eşlenik bir genişlemedir ve @thm:strm-real-orthogonal, @prop:sadj-resolvent-bound önermesinden çıkar. $[0, 1]$ üzerinde açılar @sec:sadj-extensions kısmının koşullarını verir:

1. Dirichlet: $\alpha = 0$ ve $\beta = \pi$.
2. Neumann: $\alpha = \beta = \frac{\pi}{2}$.
3. Robin, $u'(0) = h u(0)$ ve $u'(1) = -h u(1)$: $\cot\alpha = h$ ve $\cot\beta = -h$.

Periyodik koşul gibi bağlaşık koşullar da öz-eşleniktir, ama N4 bunları ele almaz. N4'ün Green fonksiyonu (@prop:strm-green-compact) $R(z)$ rezolventinin çekirdeğidir ve Bölüm 4, @thm:strm-expansion açılımını $R(z)$'nin kompaktlığından yeniden ispatlar. Weyl alternatifi, [[sturm-liouville-problem|tekil problemlere]] giden adımdır.

::: check chk:sadj-link-n4
1. $[0, 1]$ üzerinde hangi $\alpha$ ve $\beta$ açıları $u(0) = 0$ ve $u'(1) = 0$ koşullarını verir?
2. Düzgün bir problemin $b$ ucu neden limit çember durumundadır?
:::
