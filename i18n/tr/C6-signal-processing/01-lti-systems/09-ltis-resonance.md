---
title: "Diferansiyel denklemler ve rezonans"
source: content/C6-signal-processing/01-lti-systems/09-ltis-resonance.md
source_hash: "94e8b07b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonraki hiçbir bölüm, diferansiyel denklemler cildi olan N4'e giden bu bağlantıya ihtiyaç duymaz.

## Kazanç olarak görülen rezonans {#sec:ltis-link-n4 link=N4}

N4, @eq:ltis-rc gibi bir denklemi $V(s) = \int_0^\infty v(t)\, e^{-st}\, dt$ Laplace dönüşümüyle (@def:lsys-laplace) çözer. Dönüşüm bir türevi bir çarpmaya çevirir: $\mathcal{L}[v'](s) = sV(s) - v(0)$ (@thm:lsys-laplace-derivative). Demek ki devrenin $0$ zamanından başlayan denklemi $V(s) = \frac{U(s) + RC\, v(0)}{1 + RC\, s}$ olur. $H(s) = \frac{1}{1 + RC\, s}$ çarpanı, @eq:lsys-transfer eşitliğindeki aktarım fonksiyonudur. Sanal eksen üzerinde, $s = 2\pi i \xi$'de, @eq:ltis-rc-frequency frekans yanıtıdır.

Seri bağlı bir bobinle denkleme ikinci bir türev gelir ve denklem $y'' + c\, y' + \omega_0^2\, y = \omega_0^2\, u$ biçimini alır; bu, sürtünmesi $c$ olan bir yayın ucundaki kütlenin denklemidir. $u = \cos \omega t$ için kazanç, @prop:lsys-resonance önermesindeki genliğin $\omega_0^2$ katıdır. $\omega_0 = 1$ ve $c = 0.25$ için $\omega = \omega_0$ yakınında $4.03$'lük bir tepesi vardır: oradaki bir ton, girdiğinin dört katı büyüklükte çıkar. Demek ki N4'ün rezonansı, bir frekans yanıtının sivri bir tepesidir.

Tek kondansatörlü devrenin tepesi yoktur. İki eski çıktı kullanan bir özyinelemenin tepesi olabilir ve Bölüm 5 onu seçilmiş bir frekansa yerleştirir.
