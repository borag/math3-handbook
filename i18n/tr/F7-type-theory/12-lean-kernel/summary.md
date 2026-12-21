---
title: Özet
source: content/F7-type-theory/12-lean-kernel/summary.md
source_hash: "f0a3de96"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Lean 4'ün çekirdeği, Lean kodunun yaklaşık yüzde biri kadardır ve her bildirim çekirdekten geçmek zorundadır (@fig:lkern-opening).
- Çekirdek ifadelerinin on iki kurucusu vardır ve bir bildirim hiçbir metadeğişken ve hiçbir serbest değişken içeremez (@def:lkern-expression, @fig:lkern-expr). Ortam sekiz çeşit sabit tutar ve bir tanım, yüksekliğiyle birlikte bir ipucu taşır (@def:lkern-environment).
- Zayıf baş normal biçim β-, ζ-, ι-, izdüşüm ve δ-adımlarını ve literaller üzerinde aritmetiği içerir (@def:lkern-whnf). Tanımsal eşitlik denetimi on bir adımdan oluşur (@def:lkern-defeq, @fig:lkern-defeq). Bu adımlar arasında yapılar için η ve ispat ilgisizliği vardır (@prop:lkern-eta-structure, @prop:lkern-proof-irrelevance) ve denetim, tanımları yüksekliğe göre açar (@fig:lkern-lazy).
- `Nat` ve `String` literalleri kurucu terimlerinin yerine geçer ve çekirdek bunlar üzerinde ikili tabanda hesap yapar (@prop:lkern-nat-literals).
- Bölüm tipleri, bir hesaplama kuralıyla birlikte dört sabittir. `Quot.sound` ise kuralı olmayan bir aksiyomdur ve küme modelinde sağlamdır (@def:lkern-quot, @fig:lkern-quot, @thm:lkern-quot-sound). Fonksiyon genişlemesi bundan çıkar (@thm:lkern-funext).
- Seçim, `propext` ve fonksiyon genişlemesi üçüncü hâlin olmazlığını verir (@thm:lkern-diaconescu, @fig:lkern-diaconescu) ve `Classical.em` bu ispattır (@prop:lkern-em-classical).
- `#print axioms`, kullanım zincirleriyle erişilen aksiyomları yazdırır (@def:lkern-axiom-dependency, @prop:lkern-print-axioms) ve bu aksiyomlar bildirim için yeterlidir (@thm:lkern-axiom-closure, @fig:lkern-axioms). Go programları dışa aktarımı okur (@alg:lkern-export, @fig:lkern-export), aynı listeleri hesaplar (@alg:lkern-axioms) ve bir parçayı denetler (@alg:lkern-check).
- Hâlâ güvenilenler şunlardır: çekirdeğin kodu, aksiyomuyla birlikte `native_decide` (@prop:lkern-native-decide), `sorryAx`, çekirdeği dolaşan yollar, derleyici ve donanım (@fig:lkern-trust) ve tip teorisi (@thm:lkern-carneiro).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{bvar}\,i$ | de Bruijn indisi $i$ olan bağlı değişken | @sec:lkern-expressions |
| $\mathrm{Sort}\,u$ | $u$ düzeyindeki sıra | @sec:lkern-expressions |
| $\mathrm{proj}\,S\,i\,t$ | $S$ yapısının bir terimi olan $t$'nin $i$ numaralı alanı | @sec:lkern-expressions |
| $\mathrm{regular}\,h$ | $h$ yüksekliğindeki bir tanımın ipucu | @sec:lkern-expressions |
| $t \equiv s$ | $t$ ve $s$ tanımsal olarak eşittir | @sec:lkern-checking |
| $\mathrm{Quot}\,r$ | bir tipin $r$ bağıntısına göre bölüm tipi | @sec:lkern-quotients |
| $\mathrm{Quot.mk}\,r\,a$ | $a$'nın $\mathrm{Quot}\,r$ içindeki sınıfı | @sec:lkern-quotients |
| $\mathrm{choose}\,h$ | $h : \exists x,\ P\,x$ için seçimin verdiği eleman | @sec:lkern-axioms |
| $D(d)$ | $d$ bildiriminin aksiyomları | @sec:lkern-print-axioms |
