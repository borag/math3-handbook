---
title: Özet
source: content/F3-set-theory/03-well-orders-ordinals/summary.md
source_hash: "39ae7053"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İyi sıralama, boş olmayan her alt kümesinin bir en küçük elemanı olan kesin bir doğrusal sıralamadır (@def:wo-well-order). Sonlu doğrusal sıralamalar, $\mathbb{N}$, ardından bir nokta eklenmiş $\mathbb{N}$ ve iyi sıralamaların sözlük sıralı çarpımları (@prop:wo-lex-product) iyi sıralamadır. $\mathbb{Z}$ ve $[0, 1]$ içindeki rasyonel sayılar iyi sıralama değildir (@ex:wo-not-well). Bir iyi sıralamada sonsuz azalan dizi yoktur (@prop:wo-basic-facts).
- @alg:wo-check, her turda bir en küçük eleman alarak sonlu bir bağıntının iyi sıralama olup olmadığına karar verir.
- Sıra izomorfizması, artan bir birebir örten fonksiyondur (@def:wo-isomorphism). Bir $W$ iyi sıralamasının öz başlangıç dilimi, bir noktanın altında kalan $W_a$ dilimidir (@def:wo-initial-segment, @prop:wo-segments-are-wa).
- Bir iyi sıralamanın kendi içine giden artan bir dönüşümü için $f(x) \ge x$ olur (@lem:wo-increasing). Bu yüzden hiçbir iyi sıralama, kendi dilimlerinden birinin alt kümesine izomorf değildir (@prop:wo-no-segment-iso) ve iki iyi sıralama arasındaki izomorfizma tektir (@prop:wo-iso-unique).
- İki iyi sıralamadan biri, ötekine ya da ötekinin bir dilimine izomorftur ve bu durumlardan yalnızca biri geçerlidir (@thm:wo-comparison). İspat, eşleştirmeyi $A_a \cong B_b$ olan $(a, b)$ ikililerinin kümesi olarak yazar. @alg:wo-compare bunu sonlu sıralamalar için yapar.
- Ordinal, $\in$ ile iyi sıralanmış geçişken bir kümedir (@def:wo-ordinal). Bir ordinalin her elemanı bir ordinaldir; bu, elemanın belirlediği dilimdir (@prop:wo-ordinal-elements). Ordinaller $\in$ ile doğrusal sıralanır ve bu sıralama öz kapsama bağıntısıdır (@prop:wo-ordinal-trichotomy). Ordinallerin boş olmayan her kümesinin bir en küçük elemanı, ordinallerin her kümesinin de birleşimi olan bir supremumu vardır (@prop:wo-sup).
- Değiştirme gereğince her iyi sıralama tek bir ordinale izomorftur. Bu ordinal onun sıra tipidir (@thm:wo-ordinal-type, @def:wo-order-type).
- $\alpha$'nın ardılı $\alpha \cup \{\alpha\}$ kümesidir (@def:wo-successor). Her ordinal $0$, bir ardıl ordinal ya da bir limit ordinaldir (@def:wo-limit, @prop:wo-three-kinds). En küçük limit ordinal $\omega$'dır.
- Bütün ordinallerin kümesi yoktur (@thm:wo-burali-forti) ve bir ordinaller sınıfı ancak ve ancak sınırlı olduğunda bir kümedir (@prop:wo-bounded).
- Her sayılabilir doğrusal sıralama $\mathbb{Q}$ içine gömülür (@thm:wo-countable-in-q). $\omega^2$, $\omega^n$ ve $\omega^\omega$ ordinalleri, basit bir kuralla verilen rasyonel sayı kümeleridir. Sayılabilir ordinaller, sayılabilir olmayan en küçük ordinal olan $\omega_1$ ordinalini oluşturur.
- Mathlib'de `IsWellOrder` bir iyi sıralamadır, `Ordinal.type` ve `Ordinal.typein` sıra tiplerini verir, `ZFSet.IsOrdinal` von Neumann tanımıdır ve `not_small_ordinal` Burali-Forti paradoksudur.
