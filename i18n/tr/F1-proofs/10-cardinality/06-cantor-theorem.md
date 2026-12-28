---
title: Cantor teoremi
source: content/F1-proofs/10-cardinality/06-cantor-theorem.md
source_hash: "930ea2f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Köşegen yöntemi $\mathbb{N}$ hakkında özel hiçbir şey kullanmadı. Kümelerle verilen biçimde, $\mathbb{N}$'nin alt kümelerinden oluşan bir $S_0, S_1, \dots$ listesi alındı ve $k \notin S_k$ olan $k$ sayılarından oluşan $D$ kümesi kuruldu. Listenin yerine herhangi bir $A$ kümesinden onun kuvvet kümesine giden bir fonksiyon koyun, aynı $D$ kümesi yine ortaya çıkar. Sonuç şudur: her küme, kendi kuvvet kümesinden daha küçüktür.

## Teorem

::: theorem thm:cantor-power-set (Cantor teoremi)
$A$ bir küme olsun. Hiçbir $f \colon A \to \mathcal{P}(A)$ fonksiyonu örten değildir.
:::

::: proof
$f \colon A \to \mathcal{P}(A)$ herhangi bir fonksiyon olsun ve şu kümeyi alalım:
$$ D = \{x \in A \mid x \notin f(x)\} . $$
O zaman $D$, $A$'nın bir alt kümesidir, yani $D \in \mathcal{P}(A)$. Bir $a \in A$ için $D = f(a)$ olduğunu varsayalım. $a \in D$ ise $D$'nin tanımına göre $a \notin f(a) = D$ olur. $a \notin D$ ise $a \notin f(a)$ olur, yani $D$'nin tanımına göre $a \in D$ olur. İki durum da çelişki verir. Demek ki $D$, $f$'nin bir değeri değildir ve $f$ örten değildir.
:::

::: lean thm:cantor-power-set
:::

@fig:cantor-set-d, ispatı dört elemanlı bir küme için gösteriyor. Her $x$ elemanı bir $f(x)$ alt kümesine gönderilir ve $x$, kendi alt kümesinde değilse $D$'ye ait olur. $D$ kümesi her $x$ için $x$ elemanında $f(x)$'ten farklıdır.

::: figure fig:cantor-set-d {fig=f1-cantor-set-d width=0.8}
$A = \{a, b, c, d\}$ kümesinden $\mathcal{P}(A)$'ya giden bir $f$ fonksiyonu. Renkli elemanlar kendi görüntülerinde olmayanlardır: $b \notin \{c\}$ ve $c \notin \varnothing$. Bunlar $D = \{b, c\}$ kümesini oluşturur ve hiçbir ok $D$'de bitmez.
:::

::: example ex:card-cantor-small (Küçük bir fonksiyon için D kümesi)
$A = \{1, 2, 3\}$ ve $f(1) = \{1, 2\}$, $f(2) = \{1, 3\}$, $f(3) = \{2\}$ olsun. O zaman $1 \in f(1)$, $2 \notin f(2)$ ve $3 \notin f(3)$ olduğundan $D = \{2, 3\}$ olur. Gerçekten de $D$, üç değerin hiçbiri değildir. Sonlu bir küme için teorem şaşırtıcı değildir, çünkü $A$'nın $n$ elemanı, $\mathcal{P}(A)$'nın $2^n > n$ elemanı vardır (@prop:sets-power-set-size). Önemli olan, ispatın saymaya dayanmamasıdır, bu yüzden her küme için işler.
:::

İspatı Russell paradoksuyla (@thm:russell) karşılaştırın. Russell'ın $R$ kümesi, $x \notin x$ olan $x$ kümelerinden oluşur ve “$R \in R$ mi?” sorusunun tutarlı bir cevabı yoktur. Cantor'un $D$ kümesi, $x \notin f(x)$ olan $x$ elemanlarından oluşur ve “$D = f(a)$ mı?” sorusunun tutarlı bir cevabı yoktur. Russell paradoksunu 1901'de Cantor'un ispatını okuyup tüm kümelerin kümesine uygulayınca buldu. Aynı akıl yürütme, tüm kümelerin kümesi diye bir şeyin olmadığını da ispatlar (@exr:card-no-universal-set).

## Büyüklükleri karşılaştırmak

Eşgüçlü kümelerin büyüklüğü aynıdır. Bir kümenin en çok öteki kadar büyük olduğunu söylemek için birebir fonksiyonlar kullanılır.

::: definition def:card-at-most (En çok o kadar büyük)
Birebir bir $A \to B$ fonksiyonu varsa $A \preceq B$ yazarız ve $A$ kümesinin en çok $B$ kümesi kadar büyük olduğunu söyleriz. $A \preceq B$ ve $A \not\approx B$ ise $A \prec B$ yazarız ve $A$'nın $B$'den daha küçük olduğunu söyleriz.
:::

::: lean def:card-at-most
:::

$\preceq$ bağıntısı birim fonksiyon sayesinde yansıyandır, @prop:comp-injective sayesinde de geçişkendir. $A \subseteq B$ ise $a \mapsto a$ içerme fonksiyonu sayesinde $A \preceq B$ olur. $A \approx B$ ise $A \preceq B$ olur. Bir $A$ kümesi, @prop:countable-iff-injection gereğince, ancak ve ancak $A \preceq \mathbb{N}$ ise sayılabilirdir. Sonlu kümelerde $A \preceq B$, @cor:card-pigeonhole gereğince $\lvert A \rvert \leq \lvert B \rvert$ demektir.

::: corollary cor:card-power-larger (Her küme kuvvet kümesinden daha küçüktür)
Her $A$ kümesi için $A \prec \mathcal{P}(A)$.
:::

::: proof
$A$'dan $\mathcal{P}(A)$'ya giden $a \mapsto \{a\}$ fonksiyonu birebirdir, çünkü $\{a\} = \{a'\}$ ise $a = a'$ olur. Yani $A \preceq \mathcal{P}(A)$. $A$'dan $\mathcal{P}(A)$'ya bir birebir örten fonksiyon örten olurdu, oysa @thm:cantor-power-set bunu dışlar. Yani $A \not\approx \mathcal{P}(A)$.
:::

::: lean cor:card-power-larger
:::

Sonucu tekrar tekrar uygulayın:
$$ \mathbb{N} \prec \mathcal{P}(\mathbb{N}) \prec \mathcal{P}(\mathcal{P}(\mathbb{N})) \prec \mathcal{P}(\mathcal{P}(\mathcal{P}(\mathbb{N}))) \prec \cdots $$
$\preceq$ geçişken olduğundan, bu zincirdeki her küme en çok kendisinden sonraki her küme kadar büyüktür. Daha küçük de müdür? $A \prec B$ ve $B \prec C$ olsun. O zaman $A \preceq C$ olur. Ama $A \approx C$ olsaydı $C \approx A \preceq B$ yoluyla $C \preceq B$ çıkardı. Sonraki kısmın Schröder-Bernstein teoremi o zaman $B \approx C$ verirdi, bu da yanlıştır. Demek ki zincirdeki her küme sonrakilerin her birinden daha küçüktür ve sonsuz kümelerin sonsuz sayıda farklı büyüklüğü vardır. @fig:cardinal-ladder ilk basamakları çiziyor.

::: figure fig:cardinal-ladder {fig=f1-cardinal-ladder width=0.62}
Büyüklükler merdiveni. Aşağıda $0, 1, 2, \dots$ sonlu büyüklükleri var. Onların üstünde $\mathbb{N}$, $\mathbb{Z}$ ve $\mathbb{Q}$ sayılabilir kümeleri tek bir büyüklüğü paylaşır, $\mathcal{P}(\mathbb{N})$ ve $\mathbb{R}$ ise daha büyük bir büyüklüğü paylaşır (@ex:card-reals-power-set). Her kuvvet kümesi bir basamak yukarıdır ve merdivenin tepesi yoktur.
:::

::: pitfall pit:card-power-set-map
Cantor teoremi, $A$'dan $\mathcal{P}(A)$'ya giden hiçbir fonksiyonun örten olmadığını söyler. $\mathcal{P}(A)$'dan $A$'ya giden hiçbir fonksiyonun örten olmadığını söylemez. Boş olmayan bir $A$ için $\mathcal{P}(A)$'dan $A$'ya birçok örten fonksiyon vardır: bir $a_0 \in A$ seçin, her $\{a\}$ kümesini $a$'ya, diğer her alt kümeyi $a_0$'a gönderin.
:::

::: pitfall pit:card-prec-strict
$A \prec B$, “$A$'dan $B$'ye örten olmayan birebir bir fonksiyon vardır” demekten fazlasını söyler. $\mathbb{N}$'den $\mathbb{N}$'ye giden $n \mapsto n + 1$ birebir fonksiyonu örten değildir, ama $\mathbb{N} \not\prec \mathbb{N}$. $A \prec B$ olduğunu ispatlamak için hiçbir birebir örten fonksiyonun olmadığını göstermeniz gerekir.
:::

::: check chk:card-cantor
1. $A = \{1, 2\}$ ve $f(1) = \varnothing$, $f(2) = \{1, 2\}$ için $D$'yi bulun.
2. $f \colon \mathbb{N} \to \mathcal{P}(\mathbb{N})$, $f(n) = \{0, 1, \dots, n\}$ olsun. $D$'yi bulun ve onun $f$'nin bir değeri olmadığını kontrol edin.
3. $\mathbb{N} \preceq \mathbb{Q}$ neden doğrudur?
:::
