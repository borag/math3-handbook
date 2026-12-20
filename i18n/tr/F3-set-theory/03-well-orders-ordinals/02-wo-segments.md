---
title: Başlangıç dilimleri ve izomorfizmalar
source: content/F3-set-theory/03-well-orders-ordinals/02-wo-segments.md
source_hash: "93303614"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki iyi sıralama aynı biçime ve farklı elemanlara sahip olabilir. $\mathbb{N}$ sıralaması ile $0, 2, 4, \dots$ çift sayılarının sıralaması bu türdendir: $n \mapsto 2n$ dönüşümü birini ötekinin üzerine taşır ve sıralamayı korur. Bu kısım “aynı biçim” kavramını kesinleştirir ve bölümün geri kalanının dayandığı üç olguyu ispatlar. Bir iyi sıralamanın kendi içine giden, aşağı inen ve sıralamayı koruyan bir dönüşümü yoktur. Bir iyi sıralama, kendisinin erken duran bir parçasıyla aynı biçimde değildir. Aynı biçimdeki iki iyi sıralama yalnızca tek bir yolla eşleştirilir.

## Sıra izomorfizmaları

::: definition def:wo-isomorphism (Sıra izomorfizması)
$(A, <_A)$ ve $(B, <_B)$ kesin doğrusal sıralamalar olsun. $x <_A y$ iken $f(x) <_B f(y)$ oluyorsa $f : A \to B$ dönüşümüne *artan* denir. Artan ve bire bir örten bir $f : A \to B$ dönüşümüne **sıra izomorfizması** (order isomorphism) denir. Böyle bir dönüşüm varsa $A$ ve $B$ *izomorftur* ve $A \cong B$ yazarız.
:::

::: lean def:wo-isomorphism
:::

Doğrusal sıralamalar arasındaki artan bir dönüşüm bire birdir: $x \ne y$ ise $x < y$ ya da $y < x$ olur, dolayısıyla $f(x) \ne f(y)$ olur. Dönüşüm sıralamayı da yansıtır: $f(x) < f(y)$ ise $x < y$ olur, çünkü $x = y$ ve $y < x$ durumları sırasıyla $f(x) = f(y)$ ve $f(y) < f(x)$ sonuçlarını verirdi. Yani bir sıra izomorfizmasının tersi de bir sıra izomorfizmasıdır. Özdeşlik dönüşümü bir sıra izomorfizmasıdır ve iki sıra izomorfizmasının bileşkesi de öyledir. Bu yüzden $\cong$, doğrusal sıralamalar üzerinde bir denklik bağıntısı gibi davranır.

::: example ex:wo-isomorphisms (İzomorf olan ve olmayan sıralamalar)
1. $\mathbb{N}$ sıralaması ile $\mathbb{Q}$'nun bir alt kümesi olan $\{1 - 2^{-n} : n \in \mathbb{N}\}$ sıralaması, $n \mapsto 1 - 2^{-n}$ dönüşümüyle izomorftur. Resimlerde $\mathbb{N}$'yi bu biçimde çizeriz.
2. İki sonlu doğrusal sıralama, ancak ve ancak aynı sayıda elemanı varsa izomorftur. Her birini artan sırayla yazın. Dönüşüm, birinin $k$-inci elemanını ötekinin $k$-inci elemanına götürür.
3. @ex:wo-first-examples içindeki $\mathbb{N}$ ve $\mathbb{N} \cup \{\infty\}$ sıralamaları eşgüçlüdür ama izomorf değildir. İkincisinin bir en büyük elemanı vardır, birincisinin yoktur. Bir izomorfizma ise bir en büyük elemanı bir en büyük elemana götürür.
:::

Madde 3, bir sıra izomorfizmasının bire bir örten bir dönüşümden daha fazlasını istediğini gösterir. Eşgüçlü kümeler (@def:equinumerous) farklı biçimlerde iyi sıralamalar taşıyabilir. @sec:wo-countable, sayılabilir bir kümenin bunlardan çok sayıda taşıdığını gösterir.

## Başlangıç dilimleri

::: definition def:wo-initial-segment (Başlangıç dilimi)
$(W, <)$ bir doğrusal sıralama olsun. $I \subseteq W$ alt kümesi aşağıya doğru kapalıysa, yani $y \in I$ ve $x < y$ iken $x \in I$ oluyorsa, $I$ kümesine $W$'nin bir **başlangıç dilimi** (initial segment) denir. $a \in W$ için $a$'nın *altındaki dilim* şu kümedir:
$$ W_a = \{x \in W : x < a\} . $$
$I \ne W$ ise $I$ başlangıç dilimine *öz* denir.
:::

::: lean def:wo-initial-segment
:::

$W_a$ kümesi bir başlangıç dilimidir ve $a \notin W_a$ olduğundan özdür. Bir iyi sıralamada öz dilimler yalnızca bunlardır.

::: proposition prop:wo-segments-are-wa (İyi sıralamanın dilimleri)
$W$ iyi sıralı olsun. $W$'nin her öz başlangıç dilimi $I$, $W_a$ biçimindedir. Burada $a$, $W \setminus I$ kümesinin en küçük elemanıdır.
:::

::: proof
$W \setminus I$ kümesi boş değildir, dolayısıyla bir en küçük elemanı $a$ vardır. $x < a$ ise $a$'nın seçiminden $x \notin W \setminus I$ olur, yani $x \in I$ olur. $x \in I$ ve $x \not< a$ ise $a \le x$ olur ve $I$ aşağıya doğru kapalı olduğundan $a \in I$ olur. Bu yanlıştır. Demek ki $I = W_a$.
:::

::: lean prop:wo-segments-are-wa
:::

@fig:wo-segments içinde $a$ noktası, $\mathbb{N}$ kopyasından sonraki yalnızca ikinci nokta olduğu hâlde $W_a$ dilimi sonsuzdur. $\mathbb{N}$'nin kendisi için $\mathbb{N}_n = \{0, 1, \dots, n - 1\}$ olur. $\mathbb{Q}$ içinde $I = \{x \in \mathbb{Q} : x < \sqrt{2}\}$ kümesi, $\mathbb{Q}_a$ biçiminde olmayan bir öz başlangıç dilimidir, çünkü $\mathbb{Q} \setminus I$ kümesinin en küçük elemanı yoktur.

::: figure fig:wo-segments {fig=f3-wo-segments width=0.8}
Bir $\mathbb{N}$ kopyası ve üç noktası daha olan bir iyi sıralama. $a$ noktasının altındaki $W_a$ dilimi, $a$'nın solunda kalan her şeydir: $\mathbb{N}$ kopyasının tamamı ve üç noktanın ilki.
:::

Noktaların altındaki dilimler, noktaların sırasına göre iç içedir: $a < b$ ise $W_a \subseteq W_b$ ve $(W_b)_a = W_a$ olur. Bir dilimin dilimi de bir dilimdir.

## Artan dönüşümler yukarı gider

::: lemma lem:wo-increasing (Artan dönüşümler yukarı gider)
$W$ iyi sıralı olsun ve $f : W \to W$ artan olsun. O zaman her $x \in W$ için $f(x) \ge x$ olur.
:::

::: proof
$S = \{x \in W : f(x) < x\}$ kümesinin boş olmadığını varsayalım ve $x$ onun en küçük elemanı olsun. $y = f(x)$ alalım. O zaman $y < x$ olur ve $f$ artan olduğundan $f(y) < f(x) = y$ olur. Yani $y \in S$ ve $y < x$ olur. Bu, $x$'in seçimiyle çelişir.
:::

::: lean lem:wo-increasing
:::

İspat kısadır ve iyi sıralamayı tek bir yerde kullanır: $S$'nin en küçük elemanında. $\mathbb{Z}$ için lemma geçerli değildir, çünkü $x \mapsto x - 1$ artandır. $\mathbb{Q}$ için de pozitif rasyonel sayılar üzerindeki $x \mapsto x / 2$ ile geçerli değildir. @exr:wo-increasing, ispatı bir iniş olarak yazmanızı ister: $f(x) < x$ ise $x > f(x) > f(f(x)) > \dots$ dizisi sonsuza kadar aşağı iner.

::: proposition prop:wo-no-segment-iso (Hiçbir iyi sıralama kendi diliminin izomorfu değildir)
İyi sıralı bir $W$ kümesi, hiçbir $a \in W$ için $W_a$ ile izomorf değildir. Daha genel olarak, $W_a$'nın hiçbir alt kümesiyle izomorf değildir.
:::

::: proof
$f : W \to W$, $W_a$'nın bir alt kümesi üzerine bir izomorfizma olsun. O zaman $f$, $W$'den $W$'ye artandır, dolayısıyla @lem:wo-increasing gereğince $f(a) \ge a$ olur. Ama $f(a) \in W_a$ olduğundan $f(a) < a$ olur.
:::

::: lean prop:wo-no-segment-iso
:::

İyi sıralamaların F1'deki sonlu kümelerden ayrıldığı yer burasıdır. $\mathbb{N}$ kümesi, çift sayılardan oluşan öz alt kümesiyle eşgüçlüdür ve hiçbir $n$ için $\mathbb{N}_n$ ile eşgüçlü değildir. Bir sonsuz küme, kendi bir parçasıyla eşgüçlü olabilir. Bir iyi sıralama ise, sonlu olsun ya da olmasın, kendi bir diliminin hiçbir zaman izomorfu olamaz. Aynı lemma, izomorfizmaların tekliğini de verir.

::: proposition prop:wo-iso-unique (İzomorfizmalar tektir)
$A$ ve $B$ iyi sıralı ve $A \cong B$ ise yalnızca bir tane $f : A \to B$ izomorfizması vardır. Özellikle, $A$'nın kendi üzerine tek izomorfizması özdeşlik dönüşümüdür.
:::

::: proof
$f, g : A \to B$ izomorfizmalar olsun. $g^{-1} \circ f : A \to A$ dönüşümü artandır, dolayısıyla @lem:wo-increasing gereğince her $x$ için $g^{-1}(f(x)) \ge x$ olur. Artan olan $g$'yi uygulayalım: $f(x) \ge g(x)$. Aynı biçimde $f^{-1} \circ g$ dönüşümü $g(x) \ge f(x)$ verir. Demek ki $f = g$.
:::

::: lean prop:wo-iso-unique
:::

Önerme, öteki doğrusal sıralamalar için geçerli değildir. $x \mapsto x + 1$ dönüşümü $\mathbb{Z}$'nin kendi üzerine özdeşlik olmayan bir izomorfizmasıdır; $\mathbb{Q}$ üzerindeki $x \mapsto 2x$ dönüşümü de öyledir. Bir iyi sıralamanın simetrisi yoktur: her eleman, sıralamadaki yeri tarafından sabitlenir. Bir sonraki kısım, hiçbir seçim yapmadan, her seferinde bir noktayı eşleştirerek bir izomorfizma kurmayı bu özellik sayesinde başarır.

::: proposition prop:wo-segments-distinct (Farklı noktaların dilimleri farklıdır)
$W$ iyi sıralı olsun ve $a, b \in W$ olsun. $W_a \cong W_b$ ise $a = b$ olur.
:::

::: proof
$a < b$ ise $W_a$, $W_b$'nin bir dilimidir, yani $(W_b)_a$ dilimidir. @prop:wo-no-segment-iso gereğince $W_b$ onunla izomorf değildir. $b < a$ durumu aynıdır. Demek ki $a = b$.
:::

::: lean prop:wo-segments-distinct
:::

::: check chk:wo-segments
1. $0 < 1 < 2$ iyi sıralamasının başlangıç dilimlerini yazın. Kaç tane vardır ve bunlardan hangileri $W_a$ biçimindedir?
2. $n \mapsto n + 1$ dönüşümü, $\mathbb{N}$'nin kendi bir öz başlangıç dilimi üzerine bir izomorfizma mıdır? Bu, @prop:wo-no-segment-iso ile uyumlu mudur?
3. $\mathbb{N} \cup \{\infty\}$ içinde $\infty$'nin altındaki dilim nedir? Bütün sıralamayla izomorf müdür?
:::
