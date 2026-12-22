---
title: ∈-tümevarımı ve ∈-özyinelemesi
source: content/F3-set-theory/10-cumulative-hierarchy/03-cum-epsilon-induction.md
source_hash: "4ab0dc9a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\omega$ üzerinde tümevarım, her doğal sayı için bir önermeyi daha küçük sayıların durumundan ispatlar. Temel aksiyomu aynı ilkeyi bütün kümeler için verir, yalnızca $<$ yerine $\in$ kullanılır.

::: theorem thm:cum-epsilon-induction (∈-tümevarımı)
$\varphi(x)$ bir formül olsun, parametreleri olabilir. Her $x$ kümesi için, $x$'in her $y \in x$ elemanı için $\varphi(y)$ doğruysa $\varphi(x)$ de doğru olsun. O zaman her $x$ kümesi için $\varphi(x)$ doğrudur.
:::

::: proof
Bir $x$ için $\varphi(x)$'in yanlış olduğunu varsayın. @thm:cum-foundation-hierarchy ve ordinallerin iyi sıralaması gereğince, $\varphi$'nin yanlış olduğu kümeler arasından rankı en küçük olanı seçin ve ona $x$ deyin. @prop:cum-rank-properties gereğince her $y \in x$ elemanının rankı daha küçüktür, bu yüzden $\varphi(y)$ doğrudur. Hipotez gereğince $\varphi(x)$ doğrudur. Bu bir çelişkidir.
:::

::: lean thm:cum-epsilon-induction
:::

Bu ilkeye **∈-tümevarımı** (∈-induction) denir. İlkeyi rank yerine geçişken kapanış ile de ispatlayabilirsiniz: temel aksiyomunu, $\operatorname{TC}(\{x\})$ kümesinin $\varphi$'nin yanlış olduğu elemanlarından oluşan kümeye uygulayın. İşte ilk bir kullanım.

::: example ex:cum-no-cycles (Eleman olma döngüsü yoktur)
Hiçbir $x$ kümesi için $x \in x$ değildir. $\varphi(x)$, $x \notin x$ önermesi olsun. $x$'in her $y$ elemanı için $\varphi(y)$ doğru olsun. $x \in x$ ise $y = x$, $x$'in bir elemanıdır ve $y \in y$ olur. Bu, $\varphi(y)$ ile çelişir. Demek ki $\varphi(x)$ doğrudur ve @thm:cum-epsilon-induction gereğince $\varphi$ bütün kümeler için doğrudur. $\varphi(x)$ için “$x \in y \in x$ olacak şekilde bir $y$ yoktur” önermesini alan aynı ispat, uzunluğu 2 olan döngüleri dışarıda bırakır. @thm:zfc-no-self-member ilk olguyu doğrudan temel aksiyomundan ispatlamıştı.
:::

Özyineleme, Bölüm 4'te olduğu gibi tümevarımı izler. $V$ sınıfı üzerindeki $\in$ bağıntısı iyi temellidir (@prop:tfr-epsilon-well-founded) ve bir kümenin elemanları bir küme oluşturur. Bu yüzden @thm:tfr-recursion-wf bu bağıntıya uygulanır.

*∈-özyinelemesi.* $G$, $V$ üzerinde bir sınıf fonksiyonu olsun. O zaman $V$ üzerinde şu eşitliği sağlayan tek bir $F$ sınıf fonksiyonu vardır:
$$
F(x) = G(F \restriction x) \quad \text{şu kümelerin her biri için: } x ,
$$ {#eq:cum-epsilon-recursion}
burada $F \restriction x = \{(y, F(y)) : y \in x\}$ olur. Varlık ve teklik, $\in$ bağıntısı için @thm:tfr-recursion-wf ile elde edilir. Teklik ayrıca $\in$-tümevarımından da çıkar.

Rank böyle bir özyinelemedir. @prop:cum-rank-properties önermesinin madde 3'ü gereğince rank, $G(f) = \sup\{f(y) + 1 : y \in \operatorname{dom} f\}$ için @eq:cum-epsilon-recursion eşitliğini sağlar. Başka kitaplar bunu rankın tanımı olarak alır ve o zaman @prop:cum-rank-properties önermesinin madde 1'i bir teorem olur. Geçişken kapanış da bir özyinelemedir:
$$
\operatorname{TC}(x) = x \cup \bigcup \{\operatorname{TC}(y) : y \in x\} .
$$ {#eq:cum-tc-recursion}
İki taraf da $x$'i kapsayan geçişken kümelerdir ve her biri, $x$'i kapsayan her geçişken kümenin alt kümesidir. Bu yüzden eşittirler. Kısım 10.2 içindeki testler, @eq:cum-tc-recursion eşitliğini $16384$'ün altındaki kodlar üzerinde kontrol eder. @thm:tfr-mostowski içindeki Mostowski çöküşü, yani $\pi(x) = \{\pi(y) : y \mathrel{R} x\}$, iyi temelli bir $R$ bağıntısı üzerinde aynı türden bir özyinelemedir.

::: check chk:cum-epsilon-induction
1. $\varphi(x)$, $x$'in bir $V_\alpha$ aşamasında olduğunu söylesin. $\varphi$'nin, temel aksiyomunu kullanmadan @thm:cum-epsilon-induction hipotezini sağladığını gösterin. Adım hangi aksiyomu kullanıyor?
2. $\in$-özyinelemesiyle, $x = \emptyset$ için $F(x) = 0$ ve diğer durumlarda $F(x) = \sup\{F(y) : y \in x\} + 1$ olan bir $F$ fonksiyonu tanımlayın. $F$ rank mıdır?
:::
