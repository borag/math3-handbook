---
title: "Hesaplama modeli olarak lambda hesabı"
source: content/F5-computability/05-lambda-calculus/index.md
source_hash: "919dc2a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'den 4'e kadar üç hesaplama modeli kurduk: yazmaç makineleri, Turing makineleri ve kısmi özyinelemeli fonksiyonlar. Bu bölüm hiç bellek içermeyen bir model ekler. Bir λ-terimi, bir kural olarak yazılmış fonksiyondur ve hesaplamanın tek adımı bir kuralı bir argümana uygulamaktır: $(\lambda x.\, M) N$ terimi, $M$ içinde $x$ yerine $N$ konularak elde edilen terime dönüşür. Church bu hesabı 1932 civarında mantığa temel olarak kurdu ve bu hesap, bir problemin karar verilemezliğinin ispatlandığı ilk model oldu.

Sayılar, bir fonksiyonu yineleyen terimlerle kodlanır, öyle ki $2$ “$f$'yi iki kez uygulayın” demektir. Özyineleme, $\mathsf{Y} F = F (\mathsf{Y} F)$ eşitliğini sağlayan bir $\mathsf{Y}$ teriminden gelir. Bu iki kodla hesabın tanımladığı fonksiyonlar, tam da kısmi özyinelemeli fonksiyonlardır. Bu, Bölüm 4'ün çemberini kapatır. Çember @fig:lcalc-opening içinde yeniden çizilmiştir ve @fig:murec-opening içindeki kesik oklar artık düz çizgilidir.

::: figure fig:lcalc-opening {fig=f5-lcalc-opening width=1.0}
Cildin dört modeli. Bir modelden diğerine giden ok, birincide hesaplanan her kısmi fonksiyonun ikincide de hesaplandığı anlamına gelir. Okun etiketi bunun nasıl olduğunu söyler. Kısmi özyinelemeli fonksiyonlar ile λ-hesabı arasındaki iki ok, bu bölümün @prop:lcalc-recursive-definable önermesi ve @thm:lcalc-equivalence teoreminin ikinci yarısıdır.
:::

Adımlar herhangi bir sırayla atılabilir. Church-Rosser teoremi sonucun sıraya bağlı olmadığını söyler. Standartlaştırma teoremi ise bir sonuç varsa, belirli bir sabit sıranın onu bulduğunu söyler.

`examples/F5/lambda` Go paketi terimleri ayrıştırır ve indirger, adımları sayar ve terimleri kombinatörlere çevirir. Böylece bölümdeki sayıları kendiniz kontrol edebilirsiniz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- λ-terimlerinde yakalanma olmadan yerine koymak ve onları normal ve uygulamalı sırayla indirgemek;
- Church-Rosser teoremini paralel indirgemeyle ispatlamak ve normal biçimlerin tek olduğu sonucuna varmak;
- Church sayıları, doğruluk değerleri ve ikililerle hesap yapmak ve özyinelemeyi sabit noktalarla tanımlamak;
- λ-tanımlanabilir fonksiyonlar ile kısmi özyinelemeli fonksiyonların aynı olduğunu ispatlamak;
- λ-terimlerini $\mathsf{S}$ ve $\mathsf{K}$ kombinatörlerine çevirmek.

## Ön koşullar

F1'den bağlı değişkenleri (@sec:for-all-there-exists), F2'den yerine koymayı ve yakalanmayı (@def:fol-term-substitution, @def:fol-substitutable) bilmeniz gerekir. Bu ciltten kısmi fonksiyonlara (@def:rgm-partial-function), ilkel özyinelemeye ve dizilerin kodlanmasına (@def:prec-primitive-recursive, @prop:prec-coding) ve Kleene'nin normal biçimine (@thm:murec-normal-form) ihtiyacınız vardır.
