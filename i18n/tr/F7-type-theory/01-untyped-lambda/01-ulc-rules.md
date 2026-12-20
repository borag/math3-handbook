---
title: Kurallar olarak fonksiyonlar
source: content/F7-type-theory/01-untyped-lambda/01-ulc-rules.md
source_hash: "a7857521"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, bir fonksiyonu bir çift kümesi, yani grafiği olarak tanımladı (@def:function). Günlük çalışmada bir fonksiyon çoğu zaman bir kuraldır: “karesini alın ve bir ekleyin”. Bu kısım, bir kuralla verilen fonksiyon için Church'ün gösterimini ve birden çok argümanlı bir fonksiyonun, değerleri fonksiyon olan tek argümanlı bir fonksiyon olduğu fikrini tanıtır.

## Fonksiyon ve değeri

Matematik $x^2 + 1$ ifadesini hem fonksiyon için hem de onun $x$'teki değeri için yazar. “$x^2 + 1$ artandır” cümlesi fonksiyon hakkındadır, “$x^2 + 1$ pozitiftir” cümlesi ise her bir değer hakkındadır. $x \mapsto x^2 + 1$ gösterimi ikisini birbirinden ayırır ve Church bunu

$$ \lambda x.\, x^2 + 1 $$ {#eq:ulc-lambda}

biçiminde yazdı. Bunu 1932 tarihli, mantığın temelleri üzerine bir makalesinde yaptı [@church1932]. $\lambda x.M$ terimi, $x$'teki değeri $M$ olan fonksiyondur. $x$ değişkeni $\lambda$ tarafından bağlanır, tıpkı $\forall x$ ifadesindeki $x$'in niceleyici tarafından bağlanması gibi (@sec:for-all-there-exists). Bir $F$ fonksiyonunun bir $A$ argümanına uygulanması $F A$ diye yazılır ve $A$'nın çevresine parantez konmaz. @eq:ulc-lambda ile verilen fonksiyonu $3$'e uygulamak $(\lambda x.\, x^2 + 1)\, 3$ terimini verir. Hesaplama kuralı gövdede $x$ yerine $3$ koyar:

$$ (\lambda x.\, x^2 + 1)\, 3 \;\to\; 3^2 + 1. $$

β denen bu tek kural, λ-hesabının bütün hesaplamasıdır. F4 bunu her bölümde kullandı: `fun x => x ^ 2 + 1`, Lean'in @eq:ulc-lambda için gösterimidir ve `(fun x => x ^ 2 + 1) 3` ifadesi `10` olarak hesaplanır (@sec:typ-functions).

## Birden çok argümanlı fonksiyonlar

$(x, y) \mapsto x - y$ gibi iki argümanlı bir fonksiyon için yeni bir gösterime gerek yoktur. İlk argümanı alın ve ikinci argümanın bir fonksiyonunu geri verin:

$$ \lambda x.\, \lambda y.\, x - y. $$

Bu fonksiyon $5$'e uygulanınca $\lambda y.\, 5 - y$ elde edilir, yani $5$'ten çıkaran fonksiyon. Önce $5$'e, sonra $2$'ye uygulanınca $5 - 2$ elde edilir. $F\,5\,2$ uygulaması $(F\,5)\,2$ diye okunur. Bu yönteme, bütün kombinatör çalışmalarında onu kullanan Curry'nin adıyla körileme (currying) denir [@curry1958]. Demek ki tek argümanlı fonksiyonlar yeter ve λ-hesabında yalnızca onlar vardır. Lean de aynısını yapar. `Nat → Nat → Nat` tipi `Nat → (Nat → Nat)` demektir ve iki argümanlı bir fonksiyon, fonksiyon döndüren bir fonksiyondur. `fun x y => x - y` fonksiyonu `5`'e uygulanınca `Nat → Nat` tipinde bir fonksiyon verir, `5`'e ve sonra `2`'ye uygulanınca `3` verir.

```lean
#check fun (x y : Nat) => x - y
#check (fun (x y : Nat) => x - y) 5
#reduce (fun (x y : Nat) => x - y) 5 2
```

```text
fun x y => x - y : Nat → Nat → Nat
(fun x y => x - y) 5 : Nat → Nat
3
```

## Yalnızca kurallar

Church'ün hesabı yukarıdaki örneklerden bir adım daha ileri gider: sayıları, $+$ ve $-$ işaretlerini bırakır ve yalnızca değişkenleri, uygulamayı ve $\lambda$'yı tutar. Saf hesapta başka terim yoktur. Bu durumda her terim bir fonksiyondur ve her terim her terime uygulanabilir, kendisine de: $\lambda x.\, x x$ argümanını kendisine uygular. Neyin neye uygulanabileceğini söyleyen tipler olmadığında bir terim sonsuza kadar hesaplayabilir ve en kısa örneği @sec:ulc-beta-eta verir. Bölüm 2 tipleri ekler, tipler $x x$ terimini yasaklar ve bu cildin geri kalanı Lean'in tip teorisine kadar onların üzerine kurulur. Tipsiz hesap önce gelir, çünkü cildin her tipli hesabı onun terimlerini ve β kuralını içerir. Ayrıca yerine koyma ve indirgeme hakkındaki teoremleri, aynı ispatlarla hepsinde geçerlidir.

::: check chk:ulc-rules
1. $x \mapsto 2x + 1$ fonksiyonunu λ-gösterimiyle yazın, $4$'e uygulayın ve β adımını yapın.
2. $(x, y, z) \mapsto x + y z$ fonksiyonunu, her seferinde tek argümanlı bir fonksiyon olarak yazın.
3. $(\lambda x.\, \lambda y.\, x - y)\, 5$ terimi bir β adımından sonra nedir ve hangi fonksiyonu gösterir?
:::
