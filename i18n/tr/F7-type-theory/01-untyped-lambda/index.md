---
title: "Tipsiz λ-hesabı"
source: content/F7-type-theory/01-untyped-lambda/index.md
source_hash: "bc2edb81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F4'te her fonksiyon `fun` ile yazılıyordu ve Lean bunlarla hesap yapıyordu: `(fun x => x ^ 2 + 1) 3` ifadesi `10` veriyordu. Sayılar, tipler ve bütün öteki özellikler çıkarıldığında bu hesabın kuralları nelerdir? Bu bölüm soruyu Church'ün tipsiz λ-hesabıyla yanıtlar. Hesabın terimleri değişkenler, $M N$ biçimindeki uygulamalar ve $\lambda x.M$ biçimindeki fonksiyonlardır. Tek hesap kuralı şudur: $(\lambda x.M) N$ terimi, $M$ içinde $x$ yerine $N$ konmuş hâline dönüşür. @fig:ulc-opening bu kuralın $(\lambda x.xx)((\lambda y.y)z)$ terimi üzerindeki işleyişini gösteriyor. Terimde kuralın uygulanabildiği iki yer vardır, bu yüzden terim iki yolla hesaplanabilir. Ama bütün yollar aynı $zz$ terimine varır.

::: figure fig:ulc-opening {fig=f7-ulc-opening width=1.0}
$(\lambda x.xx)((\lambda y.y)z)$ teriminin indirgeme çizgesi. Her kutu, en üstteki terimin eriştiği bir terimdir ve her ok kuralın bir adımıdır. Bazı yollar iki adım, bazı yollar üç adım sürer, ama her yol, çıkışında hiç adım kalmayan tek terim olan $zz$ ile biter.
:::

Bölüm önce terimleri, onların serbest ve bağlı değişkenlerini ve bağlı değişkenleri yeniden adlandırarak iki terimi aynı yapan işlemi tanımlar. Sonra serbest bir değişkenin yakalanmasını önleyen yeniden adlandırmayla yerine koymayı tanımlar. Ardından aynı terimleri de Bruijn indisleriyle, yani bağlı değişkenlerin yerine geçen sayılarla yazar. Lean ve bu cildin bütün programları terimleri bu biçimde saklar. Bölüm β-indirgeme ile η-indirgemeyi ve normal biçimi olan ve olmayan terimleri tanımlar. Ana teorem Church-Rosser teoremidir: bir terimin iki indirgemesi her zaman birleştirilebilir, dolayısıyla bir terimin en çok bir normal biçimi vardır. İspat, bir terimin bütün redekslerini aynı anda indirgeyen $M^*$ tam açılımını kullanır. Son kısımlar redekslerin indirgenme sırasını karşılaştırır ve her terimin kendine uygulanabildiği bir hesabın neden mantık olarak kullanılamayacağını anlatır. `examples/F7/ulc` Go paketi terimleri ayrıştırır, indislere çevirir, yerine koyar, yazdırılan bir iz ile indirger ve $M^*$'ı hesaplar. Böylece metindeki her indirgeme bir bilgisayarda kontrol edilebilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- saf λ-terimlerini okumak ve yazmak, onları ağaç olarak çizmek ve serbest değişkenlerini bulmak;
- iki terimin α-denk olup olmadığına karar vermek ve yakalanmayı önleyen yeniden adlandırmayla bir değişkenin yerine bir terim koymak;
- bir terimi de Bruijn indislerine ve geri çevirmek, indisler üzerinde kaydırma ve yerine koyma yapmak;
- bir terimi β ve η ile indirgemek, varsa normal biçimini bulmak ve zayıf normalleşen ama güçlü normalleşmeyen terimler vermek;
- Church-Rosser teoremini paralel indirgeme ve tam açılımlarla ispatlamak ve normal biçimlerin tek olduğu sonucuna varmak;
- bir terim üzerinde normal sırayı ve uygulamalı sırayı çalıştırmak ve uygulamalı sıra başarısız olduğunda normal sıranın neden bir normal biçim bulduğunu söylemek.

## Ön koşullar

F1'den bağlı değişkenleri (@sec:for-all-there-exists), fonksiyonları (@def:function), bağıntıları ve tümevarımla ispatı bilmeniz gerekir. F2'den bir değişkenin serbest bulunuşlarını ve bir formülde bir değişkenin yerine terim koymayı, terimin yerine konabilir olması koşuluyla birlikte bilmeniz gerekir (@def:fol-term-substitution, @def:fol-substitutable, @fig:fol-capture). F4'ten `fun` ile yazılan Lean fonksiyonlarını ve tiplerini (@sec:typ-functions), tanımsal eşitliği (@def:typ-definitional-equality) ve Lean çekirdeğini (@def:tac-proof-kernel) bilmeniz gerekir. F5'i bilmeniz gerekmez: onun λ-hesabı bölümü hesabı bir hesaplama modeli olarak kullanır ve bu bölümün sonundaki Bağlantı kısmı iki bölümün nasıl buluştuğunu anlatır.
