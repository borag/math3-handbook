---
title: "Kodlama için sonlu cisimler"
source: content/D5-coding-theory/05-finite-fields-coding/index.md
source_hash: "dfbad050"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir karekodu okuyan program baytları çarpar ve her çarpım yine bir bayttır. Program baytları tek bir XOR ile toplar. Onları nasıl çarpar ve nasıl bölebilir? Dört bitlik 16 blok için yanıtı bir çember gösterir (@fig:ffc-opening).

::: figure fig:ffc-opening {fig=d5-ffc-opening width=0.8}
@ex:ffld-f16 örneğindeki $\mathbb{F}_{16}$'nın sıfırdan farklı 15 elemanı, bir $\alpha$ üretecinin kuvvetleri olarak. $\alpha^k$ ile çarpmak çemberi $k$ adım döndürür. Yaylar $\alpha^2 \cdot \alpha^4 = \alpha^6$ ve $\alpha^{10} \cdot \alpha^9 = \alpha^{19} = \alpha^4$ çarpımlarını gösterir.
:::

Çember üzerinde bir çarpım, üslerin bir toplamıdır, dolayısıyla iki tablo çarpmanın yerini alır. Bu bölüm, sonraki bölümlerin sonlu cisimler hakkında gerek duyduğu bilgileri ve bu cisimlerde hesap yapan bir program paketini bir araya getirir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu bir cisimde logaritma ve Zech logaritması tablolarıyla çarpmak, bölmek ve toplamak;
- bir polinomun ilkel olup olmadığını test etmek ve ilkel polinomları saymak;
- $x^n - 1$'i $\mathbb{F}_q$ üzerinde, $q$'nun $n$ modülündeki siklotomik yan kümelerinden yola çıkarak çarpanlarına ayırmak;
- $\mathbb{F}_{q^m}$ üzerindeki her doğrusal fonksiyoneli iz ile yazmak;
- sonlu bir cisim üzerindeki bir kelimeyi dönüştürmek ve dönüşümü tersine çevirmek;
- sonlu bir cisim üzerinde Öklid algoritmasını çalıştırmak, interpolasyon yapmak ve kök bulmak.

## Ön koşullar

A5'ten @sec:ffc-opening kısmında sıralanan bilgiler, [[field-trace|cisim izi]] (@def:fext-norm-trace, @prop:kumm-norm-product) ve [[linear-feedback-shift-register|doğrusal geri beslemeli kaydırma yazmacı]] (@def:ffld-lfsr) gerekir. A4'ten $F[x]$'te bölme (@thm:pring-division), kökler ve doğrusal çarpanlar (@thm:pring-roots) ve Öklid algoritması (@prop:ufd-euclid-gcd) gerekir. A2'den dual taban (@thm:dual-basis) ve Lagrange interpolasyonu (@prop:dual-lagrange) gerekir.
