---
title: "Fonksiyon genişlemesi"
source: content/F7-type-theory/11-identity-types/05-idty-funext.md
source_hash: "38568754"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Özdeşlik tipi için fonksiyon genişlemesi şu önermedir:
$$ \Pi f\,g{:}(\Pi x{:}A.\,B\,x).\,(\Pi x{:}A.\,\mathrm{Id}(f\,x, g\,x)) \to \mathrm{Id}(f, g). $$
Karşıtı bir teoremdir: $p : \mathrm{Id}(f, g)$ verildiğinde @prop:idty-ap içindeki $\mathrm{ap}_{\lambda h.\,h\,x}(p)$ terimi, her $x$ için $f\,x$'ten $g\,x$'e giden bir yoldur.

Bu önermenin kendisinin, Kısım 11.2'deki kurallarla bir ispatı yoktur. Hofmann bu boşluğu ve eşitlik üzerine genişleme ilkelerini içlemsel (intensional) tip teorisine eklemenin yollarını tezinde incelemiştir [@hofmann1997]. Bir argüman kanoniklikten yararlanır: aksiyomsuz teoride, bir özdeşlik tipinin her kapalı terimi bir $\mathrm{refl}$'e indirgenir. $\mathbb{N}$ üzerinde $f = \lambda n.\,n + 0$ ve $g = \lambda n.\,0 + n$ alın; toplama, ikinci argümanı üzerinden özyineleme yapsın. $n$ üzerinde tümevarım, $\Pi n.\,\mathrm{Id}(f\,n, g\,n)$ için kapalı bir ispat verir. Fonksiyon genişlemesi kapalı bir terim olsaydı, $\mathrm{Id}(f, g)$ için kapalı bir terim verirdi. O zaman $\mathrm{refl}_f : \mathrm{Id}(f, g)$ ve $f \equiv g$ olurdu. Ama $f$, $\lambda n.\,n$'ye indirgenir ve $\lambda n.\,0 + n$ başka bir normal biçimdir.

Lean, fonksiyon genişlemesini aksiyom olarak almaz. `funext` teoremini F4'teki bölüm tiplerinden ispatlar; bunu @prop:sfq-funext-from-quot göstermişti. Lean 4.36.0 şunu bildirir:

```text
#print axioms funext
'funext' depends on axioms: [Quot.sound]
```

İspat `Eq` kurallarından gelmez: fonksiyonları bir bölüm tipine taşır ve orada `Quot.sound`, noktasal olarak eşit fonksiyonları eşit yapar. Böylece `Quot.sound` aksiyomu, eşitliğin, kuralların dışarıda bıraktığı genişleme yönünü Lean'e ekler.

Bölüm 8 bu ilkeye bir yerde ihtiyaç duydu. @def:indt-w-type içindeki W-tiplerinin her düğümde bir dal fonksiyonu vardır ve dalları noktasal olarak eşit iki ağaç, yalnızca fonksiyon genişlemesiyle eşittir. Bu yüzden ℕ'nin bir W-tipi olarak kodlanması yalnızca onunla bir denkliktir (@prop:indt-nat-w); @thm:indt-w-initial teoreminin teklik yarısı da öyledir. Kısım 11.6, univalence aksiyomunun fonksiyon genişlemesini gerektirdiğini belirtir (@thm:idty-ua-funext).
