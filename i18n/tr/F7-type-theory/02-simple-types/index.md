---
title: "Basit tipler ve Tait'in normalleşme ispatı"
source: content/F7-type-theory/02-simple-types/index.md
source_hash: "d63be450"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 bir problemle bitti. Tipsiz hesapta her terim her terime, hatta kendisine bile uygulanabilir. Bu yüzden $\Omega = (\lambda x.x x)(\lambda x.x x)$ gibi bazı terimler sonsuza kadar indirgenir. Bu bölüm tipleri ekler. Bir tip, bir terimin neye uygulanabileceğini söyler: $o \to o$ tipindeki bir terim $o$ tipinde bir argüman alır ve $o$ tipinde bir değer verir. $x$'i kendisine uygulayan bir terimin tipi yoktur, çünkü $x$'in tipi $A$, aynı zamanda $A$ üzerindeki bir fonksiyonun tipi olan $A \to B$ olmak zorunda kalırdı. @fig:stlc-opening tipli bir terimi ve ona tipini veren türetimi gösteriyor.

::: figure fig:stlc-opening {fig=f7-stlc-opening width=1.0}
$\lambda f{:}o \to o.\lambda x{:}o.f(f x)$ terimi ve tipi. Solda tipleme türetimi: her satır bir tipleme yargısıdır ve her çizgi bir kuraldır, kuralın adı sağındadır. Sağda terimin ağacı ve her düğümün tipi var. İki resim aynı biçimdedir: ağacın her düğümü bir kuralın sonucudur.
:::

Bölüm, tiplerin temel tiplerden ok ile kurulduğu basit tipli λ-hesabını ve $\Gamma \vdash M : A$ tipleme yargısını tanımlar. Bu yargı, serbest değişkenleri $\Gamma$'nın listelediği tiplere sahip olduğunda $M$ teriminin $A$ tipinde olduğunu söyler. Tipler β-indirgeme ile korunur. Tipi olan kapalı bir tipsiz terimin esas tipi vardır ve terimin bütün tipleri bu tipin örnekleridir. Robinson'un birleştirme yöntemi bu tipi hesaplar. Ana teoremler normalleşme hakkındadır. Her tipli terimin bir normal biçimi vardır. Bunun Turing'in yazdığı ispatı, redeksleri tiplerinin boyutuna göre seçer. Tipli bir terimin her indirgemesi durur. Bunun Tait yöntemiyle ispatı, her tip için terimler üzerinde bir yüklem kullanır. Son kısım tipli terimlerin ne hesapladığını sorar: Church sayıları üzerinde yalnızca genişletilmiş polinomları, yani küçük bir fonksiyon sınıfını. `examples/F7/stlc` Go paketi terimleri denetler ve türetimlerini yazdırır, birleştirmenin kaydını tutarak esas tipleri çıkarır, her redeksin derecesini göstererek terimleri normalleştirir. Böylece metindeki her tip ve her indirgeme bir bilgisayarda kontrol edilebilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- basit tipli bir terimin tipleme türetimini Church biçiminde ve Curry biçiminde yazmak;
- tiplemenin temel özelliklerini, örneğin üretim lemmasını ve özne indirgemesini, terimler ve türetimler üzerinde tümevarımla ispatlamak;
- tipsiz bir terimin esas tipini tip denklemleri ve birleştirmeyle bulmak ya da tipi olmadığını göstermek;
- zayıf normalleşmeyi redekslerin dereceleriyle, güçlü normalleşmeyi Tait'in indirgenebilir terimler yöntemiyle ispatlamak;
- basit bir tipte Church sayılarıyla hesap yapmak ve tipli hesabın o tipte öncel fonksiyonunu neden hesaplayamadığını ve kendisini neden yorumlayamadığını söylemek.

## Ön koşullar

Bölüm 1'e ihtiyacınız var: saf λ-terimleri, yerine koyma (@def:ulc-substitution), β-indirgeme (@def:ulc-beta-eta) ve zayıf ve güçlü normalleşen terimler (@def:ulc-normalizing). F2'den [[induction-on-formulas|formüller üzerinde tümevarım]] gerekir, çünkü tipler formüller gibi kurulur ve ispatlar tipler üzerinde tümevarımla ilerler. F4'ten Lean'in fonksiyon tiplerine (@def:typ-function-type) ve @alg:typ-type-check tip denetleyicisine ihtiyacınız var. Bu bölüm onu bir kural kümesi olarak okur.
