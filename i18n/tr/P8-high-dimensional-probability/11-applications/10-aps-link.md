---
title: C6'da sıkıştırılmış algılama
source: content/P8-high-dimensional-probability/11-applications/10-aps-link.md
source_hash: "e0c2e527"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Verilen matrisler ve rastgele matrisler {#sec:aps-c6-link link=C6}

C6 aynı geri kazanım problemini matris tarafından ele alır. Orada $k$, sıfırdan farklı elemanların sayısıdır; $N$ ise boyuttur. Verilen bir matris bütün $k$-seyrek vektörleri ancak ve ancak çekirdeğinin sıfırdan farklı hiçbir vektörü $\ell^1$ normunun yarısını ya da daha fazlasını $k$ elemanda bulundurmuyorsa geri kazanır (@def:cpsr-null-space-property, @thm:cpsr-null-space). Bu, @prop:aps-kernel önermesinin $k$ büyüklüğündeki bütün destekler için aynı anda ifade edilmiş hâlidir. @eq:aps-null-space ise çekirdeğin bir vektörü için ters yöndeki eşitsizliktir.

C6'nın izometri sabitleri $\lVert Ax \rVert^2$ karelerini kullanır ve $1/\sqrt m$ çarpanını matrisin içinde bulundurur (@def:cpsr-isometry). Bu sabitlerle geri kazanım, daha ince bir ispat sayesinde $3k$ değil, yalnızca $2k$ koordinat gerektirir (@thm:cpsr-exact-recovery). @thm:aps-isometry içindeki $m$'nin mertebesi bu amaç için iyileştirilemez. Bir matris bütün $2k$-seyrek vektörleri geri kazanıyorsa $m \ge k \log(N/(4k))/\log 9$ olur (@thm:cpsr-lower-bound). C6'da mühendislerin kullandığı algoritmalar da vardır.
