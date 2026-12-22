---
title: "Yalıtılmış ve gömülü bileşenler"
source: content/A7-commutative-algebra/04-primary-decomposition/05-pdec-embedded.md
source_hash: "09316586"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Minimal bir ayrışımın radikalleri belirlidir, ama parçalar belirli olmayabilir. @sec:pdec-opening kısmında $(x)$ parçası hiç değişmedi, orijindeki parça ise hareket etti. Fark, radikallerin sıralanışındadır: $(x)$ bunların arasında minimaldir, $(x, y)$ ise değildir.

## Yalıtılmış ve gömülü asallar

::: definition def:pdec-embedded-prime (Yalıtılmış ve gömülü asallar)
$I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$, $\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$ olan bir minimal primer ayrışım olsun. $\mathfrak{p}_i$ asalının içinde başka hiçbir $\mathfrak{p}_j$ yoksa $\mathfrak{p}_i$ *yalıtılmış*tır. Aksi hâlde $\mathfrak{p}_i$, $I$'nın bir **gömülü asal**ıdır (embedded prime) ve $\mathfrak{q}_i$ bir *gömülü bileşen*dir.
:::

::: lean def:pdec-embedded-prime
:::

::: definition def:pdec-isolated-component (Yalıtılmış primer bileşen)
@def:pdec-embedded-prime tanımındaki durumda, $\mathfrak{p}_i$ yalıtılmış olduğunda $\mathfrak{q}_i$ parçasına $I$'nın bir **yalıtılmış primer bileşen**i (isolated primary component) denir.
:::

::: lean def:pdec-isolated-component
:::

@thm:pdec-first-uniqueness gereğince hangi asalların yalıtılmış, hangilerinin gömülü olduğu yalnızca $I$'ya bağlıdır. @thm:pdec-second-uniqueness aynısını yalıtılmış bileşenler için gösterecektir. Yalıtılmış asalların, ayrışımdan hiç söz etmeyen bir betimlemesi vardır.

::: proposition prop:pdec-isolated-minimal (Yalıtılmış asallar minimal asallardır)
$I$'nın bir minimal primer ayrışımı varsa yalıtılmış asalları tam olarak $I$ üzerinde minimal olan asallardır. O zaman $\operatorname{rad}(I)$ yalıtılmış asalların kesişimidir ve $V(I)$'nın bileşenleri, yalıtılmış $\mathfrak{p}_i$'ler için $V(\mathfrak{p}_i)$ kümeleridir.
:::

::: proof
Her $\mathfrak{p}_i$, $I$'yı içerir. Bir $\mathfrak{p} \supseteq I$ asalı $\mathfrak{q}_1 \cdots \mathfrak{q}_r \subseteq I$ çarpımını içerir, dolayısıyla bir $\mathfrak{q}_i$'yi ve böylece $\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$'yi içerir. Demek ki $I$ üzerindeki her asal bir $\mathfrak{p}_i$ içerir. $\mathfrak{p}$, $I$ üzerinde minimal ise bu $\mathfrak{p}_i$'ye eşittir ve o zaman bu $\mathfrak{p}_i$ yalıtılmıştır. $\mathfrak{p}_i$ yalıtılmış ve $\mathfrak{p} \subseteq \mathfrak{p}_i$, $I$ üzerinde bir asal ise bir $j$ için $\mathfrak{p} \supseteq \mathfrak{p}_j$ olur. Demek ki $\mathfrak{p}_j \subseteq \mathfrak{p}_i$ ve $j = i$, dolayısıyla $\mathfrak{p} = \mathfrak{p}_i$ olur. Geri kalanı @cor:prsp-radical-primes ve @cor:prsp-minimal-components sonuçlarından çıkar.
:::

::: lean prop:pdec-isolated-minimal
:::

Bir Noether halkası üzerinde bu, @thm:pdec-ass-supp teoreminin $M = A/I$ durumudur, çünkü yalıtılmış asallar $\operatorname{Ass}(A/I)$'nın minimal elemanlarıdır. Bir Noether halkasının bir $I \neq A$ radikal idealinin gömülü asalı yoktur. @eq:prsp-radical-minimal gereğince minimal asallarının kesişimidir ve bu bir minimal primer ayrışımdır, dolayısıyla ilişkili asalları minimal asallardır.

## İkinci teklik teoremi

Yalıtılmış bir asalda yerelleştirme öteki her parçayı atar.

::: theorem thm:pdec-second-uniqueness (İkinci teklik teoremi)
$I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ bir minimal primer ayrışım ve $\mathfrak{p}_i$ yalıtılmış olsun. $\iota : A \to A_{\mathfrak{p}_i}$ yerelleştirme dönüşümü olsun. O zaman
$$ \mathfrak{q}_i = \iota^{-1}(I A_{\mathfrak{p}_i}) = \{ a \in A : sa \in I \text{, şu elemanlardan biri için: } s \notin \mathfrak{p}_i \} . $$ {#eq:pdec-isolated}
Demek ki yalıtılmış bileşenler yalnızca $I$'ya bağlıdır.
:::

::: proof
$S = A \setminus \mathfrak{p}_i$ koyun. $j \neq i$ için, $\mathfrak{p}_i$ yalıtılmış ve radikaller birbirinden farklı olduğundan $\mathfrak{p}_j$ asalı $\mathfrak{p}_i$'nin içinde değildir. Bir $s \in \mathfrak{p}_j \setminus \mathfrak{p}_i$ seçin. Bir $s^n$ kuvveti $\mathfrak{q}_j \cap S$ içindedir, dolayısıyla @lem:lclz-ideals gereğince $S^{-1}\mathfrak{q}_j = A_{\mathfrak{p}_i}$ olur. Yerelleştirme sonlu kesişimleri korur (@prop:lclz-operations), dolayısıyla
$$ I A_{\mathfrak{p}_i} = S^{-1}\mathfrak{q}_1 \cap \dots \cap S^{-1}\mathfrak{q}_r = S^{-1}\mathfrak{q}_i . $$
$a/1 \in S^{-1}\mathfrak{q}_i$ ise @def:pdec-symbolic-power için olduğu gibi bir $t \in S$ için $ta \in \mathfrak{q}_i$ olur. $t$'nin hiçbir kuvveti $\mathfrak{q}_i$ içinde değildir, dolayısıyla $a \in \mathfrak{q}_i$ olur. Demek ki $\iota^{-1}(S^{-1}\mathfrak{q}_i) = \mathfrak{q}_i$ olur. $\mathfrak{q}_i$ yerine $I$ ile aynı hesap, @eq:pdec-isolated eşitliğinin ikinci biçimini verir.
:::

::: lean thm:pdec-second-uniqueness
:::

İspat hiçbir zincir koşulu kullanmaz. @exr:pdec-second-uniqueness teoremi, yalıtılmış bir asaldan, radikallerin, her biriyle birlikte daha küçük olanları da içeren bir kümesine genişletir. $I = (x^2, xy)$ ve $\mathfrak{p} = (x)$ için $s = y$ elemanı $(x)$'in dışındadır ve $y \cdot x = xy \in I$ olur. Demek ki $x \in \iota^{-1}(I A_{(x)})$ olur ve @eq:pdec-isolated her ayrışımda $(x)$ bileşenini verir.

Bir Noether halkasında $\mathfrak{p}^n$ idealinin yalnız bir minimal asalı, $\mathfrak{p}$ vardır, dolayısıyla $\mathfrak{p}$-primer bileşeni yalıtılmıştır ve $\iota^{-1}(\mathfrak{p}^n A_{\mathfrak{p}}) = \mathfrak{p}^{(n)}$'ye eşittir. @prop:pdec-power-not-primary içindeki koni üzerinde, $\mathfrak{p}^{(2)} = (x)$ olmak üzere $\mathfrak{p}^2 = \mathfrak{p}^{(2)} \cap \mathfrak{m}^2$ olur.

## Gömülü bileşenler hareket eder

Gömülü bir $\mathfrak{p}_i$ asalında yerelleştirme, $\mathfrak{p}_i$'nin içindeki asallardaki parçaları da korur. $I = (x^2, xy)$ ve $\mathfrak{m} = (x, y)$ için, $(x) \subseteq \mathfrak{m}$ olduğundan hiçbir şey atılmaz: $I A_{\mathfrak{m}} = (x) A_{\mathfrak{m}} \cap (x^2, y) A_{\mathfrak{m}}$. O zaman orijindeki parça belirli değildir ve @eq:pdec-opening-a, $k$ sonsuz olduğunda sonsuz sayıda seçenek verir.

Seçenekler keyfî değildir. Herhangi bir $\mathfrak{p}_i$ için ispattaki argüman, $\iota^{-1}(I A_{\mathfrak{p}_i})$'nin, $\mathfrak{p}_j \subseteq \mathfrak{p}_i$ olan $\mathfrak{q}_j$'lerin kesişimi olduğunu, dolayısıyla yalnızca $I$'ya bağlı olduğunu gösterir. $(x, y)$'de $(x^2, xy)$ için bu $I$'nın kendisidir ve her $\mathfrak{q}_2$ seçimi $(x) \cap \mathfrak{q}_2 = I$ eşitliğini sağlamalıdır.

## Geometrik okuma

Bir Noether halkası üzerinde @prop:pdec-isolated-minimal bir ayrışımı bir resme dönüştürür.

1. Yalıtılmış asallar, $V(I)$'nın indirgenemez bileşenlerinin jenerik noktalarıdır. Bunların bileşenleri belirlidir.
2. Gömülü bir asal, bir bileşenin içinde bulunan kapalı ve indirgenemez bir $V(\mathfrak{p}_i)$ kümesi verir. $V(I)$'ya hiçbir nokta eklemez. $I$'nın $V(\mathfrak{p}_i)$ boyunca koyduğu, orijindeki bir türev gibi fazladan koşulları kaydeder.
3. Yalıtılmış ve gömülü radikaller $A/I$'nın ilişkili asallarıdır, dolayısıyla yalnızca $I$'ya bağlıdır. Gömülü bileşenler belirli değildir. Radikalleri belirlidir ve öteki parçalarla kesişimleri belirli bir idealdir.

@fig:pdec-dictionary sözlüğü özetler. @sec:pdec-opening kısmında $x = 0$ doğrusu, jenerik noktası $(x)$ olan bir bileşendir ve orijin gömülü bir noktadır. Koni üzerinde iki kat alınmış doğru bir bileşendir ve tepe noktası gömülü bir noktadır.

::: figure fig:pdec-dictionary {fig=a7-pdec-dictionary width=0.95}
$I = (x^2, xy)$ için cebir ile geometri arasındaki sözlük. Bir $\mathfrak{q}_i$ primer bileşeni, $V(I)$'nın fazladan yapısı olan bir parçası hâline gelir. Bir ilişkili asal, o parçanın jenerik noktasıdır. Yalıtılmış bir asal bir indirgenemez bileşen verir; burada bu, $x = 0$ doğrusudur. Gömülü bir asal gömülü bir nokta verir; burada bu, orijindir.
:::

::: check chk:pdec-embedded
1. $k[x, y]$ içinde $(x^2, xy)$'nin ve $(xy)$'nin yalıtılmış ve gömülü asallarını bulun.
2. $(x^3, x^2 y)$'nin $(x)$-primer bileşenini bulmak için @eq:pdec-isolated eşitliğini kullanın.
3. $\mathbb{Z}$ içinde $(12)$'nin neden gömülü asalı yoktur?
:::
