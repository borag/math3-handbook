---
title: "Bağlantı: cinsi bir olan eğriler"
source: content/G6-riemann-surfaces/06-riemann-roch/07-rroc-link-t4.md
source_hash: "7467d2d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım T4 okurları içindir. Sonraki bölümler ona bağlı değildir.

## Tekil olmayan kübikler rasyonel değildir {#sec:rroc-link-t4-cubics link=T4}

$\mathbb{K}$, $\mathbb{C}$'nin bir alt cismi olsun. T4'te $\mathbb{K}$ üzerinde cinsi bir olan bir eğri, $\mathbb{K}$ üzerinde tanımlı, tekil olmayan bir $C$ düzlem kübiğidir (@def:ctor-genus-one). Karmaşık noktaları, derecesi $3$ olan bir $C(\mathbb{C})$ pürüzsüz projektif düzlem eğrisi oluşturur. @prop:rroc-cubic-genus gereğince bu, cinsi $1$ olan kompakt bir Riemann yüzeyidir, dolayısıyla ad topolojiyle uyuşur. Öteki yönde, @prop:rroc-genus-one-cubic, cinsi $1$ olan her kompakt Riemann yüzeyinin $\mathbb{C}$ üzerinde böyle bir eğri olduğunu gösterir.

T4, $y^2 = x^3 - x$'in $\mathbb{Q}$ üzerinde rasyonel fonksiyonlarla bir parametrelendirmesi olmadığını (@thm:cubc-not-rational), eğrinin rasyonel noktaları hakkında bir akıl yürütmeyle ispatlar. Oradaki Kısım 1.6, genel durumun cinsi gerektirdiğini söyler. $\mathbb{C}$'nin alt cisimleri için akıl yürütme şudur.

*Bir parametrelendirme küreden çıkan bir dönüşüm olurdu.* $f(x, y) = 0$, $C$'nin afin denklemi olsun. En az biri sabit olmayan $\varphi, \psi \in \mathbb{K}(t)$ için $f(\varphi, \psi) = 0$ olduğunu varsayın. Bunlar $\mathbb{P}^1$ üzerinde meromorf fonksiyonlardır. @thm:divl-linear-system-map teoreminin 1. maddesindeki gibi, $t \mapsto (\varphi(t) : \psi(t) : 1)$, sabit olmayan bir $\mathbb{P}^1 \to C(\mathbb{C})$ holomorf dönüşümüne genişler. Bu, @prop:rroc-cubic-genus ile çelişir.

*Fonksiyon cismi.* Bu yüzden $C$'nin $\mathbb{K}(x, y)$ fonksiyon cismi, @cor:cubc-function-field içindeki gibi, hiçbir $t$ için $\mathbb{K}(t)$ değildir. Çünkü aksi hâlde $x = \varphi(t)$ ve $y = \psi(t)$ böyle bir parametrelendirme olurdu. $\mathbb{C}$ üzerinde bile eğrinin rasyonel bir parametrelendirmesi yoktur, dolayısıyla neden, nokta eksikliği değildir. Karakteristiği $p > 0$ olan bir cisim üzerinde iddia yine doğrudur, ama o zaman cins topoloji kullanılmadan tanımlanmalıdır ve ispatımız geçerli olmaz.
