---
title: "Bağlantı: sıfır bilgi"
source: content/D14-computational-complexity/10-interactive-proofs/10-ipsp-link-zero-knowledge.md
source_hash: "0a3fd6b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım C9 Kriptografi'nin okurları içindir. Sonraki bölümler bu kısma dayanmaz.

## Doğrulayıcının öğrendiği {#sec:ipsp-link-simulator link=C9}

Şimdiye kadar bir doğrulayıcının kandırılıp kandırılamayacağını sorduk. Kriptografi, onun ne öğrendiğini de sorar. @thm:ipsp-gni protokolünde dürüst bir doğrulayıcı, izomorf olmayan çizgeler için yeni hiçbir şey öğrenmez: cevap kendi parasıdır ve parayı zaten biliyordu.

C9 bunu kesinleştirir. @def:zkpf-interactive-proof içindeki gibi bir ispatlayıcı ve doğrulayıcı ikilisi, polinom zamandaki her doğrulayıcı konuşmayı ispatlayıcı olmadan da üretebiliyorsa *sıfır bilgilidir* (@def:zkpf-zero-knowledge). Orada tamlığın olasılığı $1$'dir ve sağlamlık hatası $n$'nin bir fonksiyonudur. Koşul, kuralları çiğneyen doğrulayıcılar için de sağlanmalıdır. Bizim protokolümüzde böyle bir doğrulayıcı, nereden geldiğini bilmediği üçüncü bir $H$ çizgesi gönderebilir. O zaman cevap ona bir şey söyler. O bölümün bir alıştırması bu durumu, protokolün @prop:zkpf-non-isomorphism içindeki biçimi için ele alır.

İzomorf *olan* iki çizge için birebir örten eşleme bir sertifikadır, ama sırrı ele verir. @thm:zkpf-graph-isomorphism içinde bu kusuru olmayan bir protokol vardır. İspatlayıcı birinci çizgenin rastgele bir $H$ kopyasını gönderir. Doğrulayıcı açık bir para atar ve ispatlayıcı, $H$'den paranın seçtiği çizgeye birebir örten bir eşleme gösterir. Bir eleman için böyle bir konuşma ispatlayıcı olmadan da üretilebilir: önce para, sonra kopya.

::: check chk:ipsp-link-zero-knowledge
1. @thm:ipsp-gni protokolündeki dürüst bir doğrulayıcı, bir eleman için bütün konuşmayı ispatlayıcıyla konuşmadan önce yazabilir. Nasıl?
2. İki çizge izomorftur. Doğrulayıcı, açık parasını ispatlayıcı $H$'yi göndermeden önce seçiyor ve söylüyor. Ne ters gider?
:::
