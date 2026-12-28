---
title: Etkileşimli ispatlar ve IP = PSPACE
source: content/D14-computational-complexity/10-interactive-proofs/index.md
source_hash: "895c836e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yabancı size $1000$ düğümlü iki ağın şekillerinin farklı olduğunu söylüyor: hiçbir ad değişikliği birini öbürüne dönüştürmez. Bunu her ad değişikliği için gösteren bir listenin $1000!$ satırı olurdu. Siz bunun yerine sorular sormak ve yabancı yalan söyleyebilse bile ikna olmak istiyorsunuz. @fig:ipsp-graphs iki küçük ağı ve bir soru için kullanabileceğiniz üçüncü bir ağı gösterir.

::: figure fig:ipsp-graphs {fig=d14-ipsp-graphs width=1}
Dört köşeli iki çizge ve bunlardan birinin yeni adlarla bir kopyası.
:::

$\mathrm{NP}$ içindeki bir küme için bir sertifika, bir kez yazılan bir ispattır. Bu bölüm, bir ispatın okurunun para atmasına ve karşılık olarak soru sormasına izin verir. Paralar gizli kalırsa iki kısa mesaj iki çizgenin farklı olduğunu gösterir. Paralar açıksa sabit sayıda mesaj bizi $\mathrm{NP}$'nin pek fazla üzerine çıkarmaz. Ama polinom sayıda mesajla, paralar ve sorular $\mathrm{PSPACE}$ içindeki her kümeye ulaşır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir protokolü tamlığı ve sağlamlığıyla tanımlamak ve en iyi ispatlayıcının değerini hesaplamak;
- bir doğrulayıcıya iki çizgenin izomorf olmadığını ispatlamak;
- açık paralı protokollerde mesajların sırasını değiştirmek;
- rastgele bir doğrusal dönüşümle bir kümenin büyük olduğunu göstermek;
- bir formülü bir polinoma dönüştürmek ve $2^n$ değerin bir toplamını $n$ kısa mesajla denetlemek;
- $\mathrm{IP} = \mathrm{PSPACE}$ eşitliğini ispatlamak ve ispatın bir kâhinle nasıl davrandığını söylemek.

## Ön koşullar

Niceleyicili formülleri ve $\mathrm{PSPACE}$ sınıfını (@sec:spcx-tqbf), polinom hiyerarşisini ve kâhinlerini (@sec:phie-levels), rastgele seçimli sınıfları (@sec:bppr-classes), küçük devreleri (@sec:ckts-classes), Bölüm 7'den de $\mathrm{\#P}$ sınıfını (@sec:shrp-class) ve rastgele denklemleri (@sec:shrp-unique) bilmeniz gerekir. P1 ve P3'ten bağımsız olayları, beklenen değeri ve Hoeffding eşitsizliğini bilmeniz gerekir.
