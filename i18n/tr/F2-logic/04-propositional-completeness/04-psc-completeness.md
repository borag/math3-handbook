---
title: Tamlık teoremi
source: content/F2-logic/04-propositional-completeness/04-psc-completeness.md
source_hash: "27c74112"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi maksimal tutarlı bir kümeden bir atama okuyoruz ve bu atamanın doğru yaptığı formüllerin tam da kümedeki formüller olduğunu ispatlıyoruz. Lindenbaum lemmasıyla birlikte bu, her tutarlı kümenin sağlanabilir olduğunu ispatlar. Tamlık da @prop:psc-completeness-form ile çıkar.

## Doğruluk lemması

$\Gamma^*$ maksimal tutarlı bir küme olsun. Atamayı $v$ ile, bütün değişkenler üzerinde şöyle tanımlayın:
$$ v(p) = \begin{cases} 1 & \text{eğer } p \in \Gamma^*, \\ 0 & \text{eğer } p \notin \Gamma^*. \end{cases} $$
Tanım yalnızca değişkenlere bakar. Sıradaki lemma, formüllerin bunu izlediğini söyler.

::: lemma lem:psc-truth-lemma (Doğruluk lemması)
$\Gamma^*$ maksimal tutarlı bir küme ve $v$ yukarıdaki atama olsun. Her $\varphi$ formülü için: ancak ve ancak $\varphi \in \Gamma^*$ ise $\overline{v}(\varphi) = 1$ olur.
:::

::: proof
Formüller üzerinde tümevarımla (@thm:plf-induction-formulas). @sec:psc-soundness kısmındaki gibi, $\neg \psi$ ifadesi $\psi \to \bot$ yerine, $\psi \leftrightarrow \chi$ ifadesi de iki koşullu önermenin tümel evetlemesi yerine geçer. Bu yüzden değişkenleri, $\bot$, $\wedge$, $\vee$ ve $\to$ durumlarını ele alırız. @prop:psc-maximal-properties önermesinin maddelerini kullanırız.

1. Bir $p$ değişkeni için iddia, $v$'nin tanımıdır.
2. $\overline{v}(\bot) = 0$ ve 2. madde gereğince $\bot \notin \Gamma^*$.
3. Ancak ve ancak $\overline{v}(\psi) = 1$ ve $\overline{v}(\chi) = 1$ ise $\overline{v}(\psi \wedge \chi) = 1$ olur. Tümevarım hipotezi gereğince bu, $\psi \in \Gamma^*$ ve $\chi \in \Gamma^*$ olmasına denktir. 4. madde gereğince bu da $\psi \wedge \chi \in \Gamma^*$ olmasına denktir.
4. Ancak ve ancak $\overline{v}(\psi) = 1$ ya da $\overline{v}(\chi) = 1$ ise $\overline{v}(\psi \vee \chi) = 1$ olur. Bu, $\psi \in \Gamma^*$ ya da $\chi \in \Gamma^*$ olmasına denktir. 5. madde gereğince bu da $\psi \vee \chi \in \Gamma^*$ olmasına denktir.
5. Ancak ve ancak $\overline{v}(\psi) = 0$ ya da $\overline{v}(\chi) = 1$ ise $\overline{v}(\psi \to \chi) = 1$ olur. Bu, $\psi \notin \Gamma^*$ ya da $\chi \in \Gamma^*$ olmasına denktir. 6. madde gereğince bu da $\psi \to \chi \in \Gamma^*$ olmasına denktir.
:::

::: lean lem:psc-truth-lemma
:::

Doğruluk lemması, türetimlerle doğruluğun buluştuğu yerdir. @prop:psc-maximal-properties önermesinin her maddesi tek bir bağlacın kurallarıyla ispatlandı ve tümevarımın her durumu aynı bağlacın doğruluk tablosunu kullanır. @fig:psc-truth-lemma tümevarımı tek bir formül üzerinde izler.

::: figure fig:psc-truth-lemma {fig=f2-psc-truth-lemma width=0.8}
$(p \wedge \neg q) \to (q \vee r)$ formülünün oluşum ağacı üzerinde doğruluk lemması. Maksimal tutarlı $\Gamma^*$ kümesi için $p \in \Gamma^*$, $q \notin \Gamma^*$ ve $r \notin \Gamma^*$ alınmıştır. Yaprakların değerleri $v$'den gelir. Yaprakların üstündeki her düğüm, @prop:psc-maximal-properties önermesinin kendi bağlacına ait maddesi gereğince, ancak ve ancak değeri $1$ olduğunda $\Gamma^*$ içindedir (işaretli). Kök $\Gamma^*$ içinde değildir ve değeri $0$'dır.
:::

## Tamlık

::: theorem thm:psc-completeness (Tamlık)
1. Her tutarlı formül kümesi sağlanabilirdir.
2. Her $\Gamma$ formül kümesi ve her $\varphi$ formülü için: $\Gamma \models \varphi$ ise $\Gamma \vdash \varphi$.
:::

::: proof
1. $\Gamma$ tutarlı olsun. Lindenbaum lemması (@thm:psc-lindenbaum) gereğince, maksimal tutarlı bir $\Gamma^*$ kümesi için $\Gamma \subseteq \Gamma^*$ olur. $v$, $\Gamma^*$'dan tanımlanan atama olsun. @lem:psc-truth-lemma gereğince her $\varphi \in \Gamma^*$ için, özellikle her $\varphi \in \Gamma$ için $\overline{v}(\varphi) = 1$ olur. Demek ki $v$, $\Gamma$'yı sağlar.
2. Bu, 1. maddeden @prop:psc-consistent-iff ve @prop:psc-completeness-form ile çıkar.
:::

::: lean thm:psc-completeness
:::

Sağlamlık teoremi ile **tamlık teoremi** (completeness theorem) birlikte, bu bölümün ispatlamaya giriştiği uyumu verir.

::: corollary cor:psc-strong-completeness (Sağlamlık ve tamlık)
Her $\Gamma$ formül kümesi ve her $\varphi$ formülü için, ancak ve ancak $\Gamma \models \varphi$ ise $\Gamma \vdash \varphi$ olur. Bir formül kümesi ancak ve ancak sağlanabilirse tutarlıdır. Özellikle, ancak ve ancak $\varphi$ bir totolojiyse $\vdash \varphi$ olur.
:::

::: proof
İlk iddia, @thm:psc-soundness ile @thm:psc-completeness teoreminin 2. maddesidir. İkincisi, @cor:psc-satisfiable-consistent ile @thm:psc-completeness teoreminin 1. maddesidir. Son iddia $\Gamma = \varnothing$ durumudur, çünkü $\models \varphi$ ifadesi $\varphi$'nin bir totoloji olduğunu söyler.
:::

::: lean cor:psc-strong-completeness
:::

$\Gamma = \varnothing$ durumuna *zayıf tamlık* denir. Her $\Gamma$ kümesi için, sonsuz olsa bile, geçerli olan biçim *güçlü tamlık*tır ve @sec:psc-compactness kısmında kompaktlığı veren biçim budur. E. Post 1921'de, önerme mantığı için bir aksiyom sisteminin ispatlanabilir formüllerinin tam da totolojiler olduğunu ispatladı [@post1921].

Tamlığın ispatı bir türetim üretmez. $\Gamma$'dan $\varphi$'nin hiçbir türetimi yoksa bir karşı model olduğunu gösterir. Böylece bir türetimin var olduğunu, onu bulmadan gösterir. $n$ değişkenli bir $\varphi$ totolojisi için, tablonun $2^n$ satırını izleyen doğrudan bir kurguyla bir türetim bulunabilir (@exr:psc-rows). Sonlu bir $\Gamma$ için her zaman işe yarayan kaba bir yöntem de vardır. Bütün türetimleri büyüklük sırasına göre sıralayın ve her birini @alg:pnd-check ile kontrol edin; biri $\Gamma$'dan $\varphi$'yi türetene kadar sürdürün. Tamlık sayesinde, $\Gamma \models \varphi$ olduğunda arama biter.

## Türetilebilirliğe karar vermek

::: corollary cor:psc-decidable (Türetilebilirlik karar verilebilirdir)
Sonlu bir $\Gamma$ formül kümesi ve bir $\varphi$ formülü için $\Gamma \vdash \varphi$ olup olmadığına karar veren bir algoritma vardır.
:::

::: proof
@cor:psc-strong-completeness gereğince, ancak ve ancak $\Gamma \models \varphi$ ise $\Gamma \vdash \varphi$ olur. $\Gamma$ ve $\varphi$ formüllerinin doğruluk tablosu $\Gamma \models \varphi$ olup olmadığına karar verir (@alg:plf-truth-table): $\Gamma$ ve $\varphi$ içindeki değişkenler üzerinde sonlu sayıdaki satırı kontrol edin.
:::

::: lean cor:psc-decidable
:::

Bu, Bölüm 3'ün kurallardan yanıtlayamadığı bir soruyu yanıtlar. Türetim yoksa türetim araması sonsuza kadar sürebilir. Bir karşı model araması $2^n$ satırdan sonra durur. İki arama birlikte soruya karar verir, tablo da tek başına karar verir. @sec:psc-soundness kısmındaki `Countermodel` programı, birçok girdide aynı yanıtı daha hızlı verir. Aynı biçimde, sonlu bir kümenin tutarlılığına da karar verilebilir: ancak ve ancak formüllerinin tümel evetlemesi sağlanabilirse $\Gamma$ tutarlıdır.

Tablonun süresi değişken sayısına göre üsteldir. Türetilebilirliğe polinom zamanda karar veren hiçbir algoritma bilinmiyor. $\vdash \varphi$ sorusu, $\varphi$'nin bir totoloji olup olmadığını, yani $\neg \varphi$'nin sağlanamaz olup olmadığını sorar. Bu, yanıtı tersine çevrilmiş hâliyle Bölüm 2'deki SAT problemidir.

::: check chk:psc-completeness
1. $\Gamma^*$ kümesi $p$, $\neg q$ ve $r$ formüllerini içersin. $(p \to q) \vee r$ formülünü de içerir mi? Türetim kullanmadan, doğruluk lemmasıyla yanıtlayın.
2. Doğruluk lemmasının $\to$ durumu, @prop:psc-maximal-properties önermesinin hangi maddesini kullanır? Bu madde doğal çıkarımın hangi kurallarını kullandı?
3. @cor:psc-strong-completeness gereğince $p \to (q \to p)$ türetilebilir mi? $(p \to q) \to p$ türetilebilir mi?
:::
