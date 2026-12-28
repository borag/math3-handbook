---
title: Çarpımlardan ve eşitleyicilerden limitler
source: content/F6-category-theory/05-limits/05-lim-construction.md
source_hash: "b3efcbef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Diyagramların biçimleri, küçük kategoriler kadar çoktur. Ama bütün limitleri kurmak için iki biçim yeter. Bir çarpım, bir diyagramın bütün nesnelerini toplar. Bir eşitleyici ise bütün morfizmalarını dayatır. Bu kısım bunu ispatlar ve bilinen kategorilerden hangilerinin bütün limitlere sahip olduğuna karar vermek için kullanır.

## Tam kategoriler

::: definition def:lim-complete (Tam ve kotam kategori)
$J$ küçük olmak üzere her $D \colon J \to \mathcal{C}$ diyagramının bir limiti varsa $\mathcal{C}$ kategorisine **tam kategori** (complete category) denir. Böyle her diyagramın bir kolimiti varsa $\mathcal{C}$'ye **kotam kategori** (cocomplete category) denir. Her sonlu diyagramın bir limiti varsa kategorinin sonlu limitleri vardır.
:::

::: lean def:lim-complete
:::

Biçim küçük olmalıdır ve ilgi çeken tam kategoriler büyüktür. Bölüm 7, bütün küçük limitlere sahip küçük bir kategorinin bir ön sıralama olduğunu gösterir.

## Kurulum

$D \colon J \to \mathcal{C}$ bir diyagram olsun. $\mathsf{Set}$ içinde uyumlu bir aile, her $u \colon i \to j$ morfizması için $D(u)(x_i) = x_j$ eşitliğini sağlayan, $\prod_i D(i)$ çarpımının bir elemanıdır. Bu eşitlikleri, ikinci bir çarpımın iki elemanı arasında tek bir eşitlikte toplayabiliriz. Bu çarpımda her $u \colon i \to j$ morfizması için bir $D(j)$ çarpanı vardır. O zaman uyumlu ailelerin kümesi bir eşitleyicidir. Aynı kurulum, çarpımları ve eşitleyicileri olan her kategoride işler.

::: theorem thm:lim-products-equalizers (Çarpımlardan ve eşitleyicilerden limitler)
$\mathcal{C}$, kümelerle indekslenmiş ailelerin bütün çarpımlarına ve bütün eşitleyicilere sahip bir kategori olsun. O zaman $\mathcal{C}$ tamdır. Daha açık söylersek, $D \colon J \to \mathcal{C}$, $J$ küçük olan bir diyagram olsun ve
$$ s, t \colon \prod_{i} D(i) \to \prod_{u \colon i \to j} D(j) $$
morfizmaları, $J$'nin her $u \colon i \to j$ morfizması için $\pi_u \circ s = \pi_j$ ve $\pi_u \circ t = D(u) \circ \pi_i$ olacak biçimde seçilsin. Burada $\pi$ iki çarpımın izdüşümlerini gösterir. $e \colon L \to \prod_i D(i)$, $s$ ile $t$'nin bir eşitleyicisi ise $p_i = \pi_i \circ e$ morfizmalarıyla birlikte $L$, $D$'nin bir limitidir. $\mathcal{C}$'nin sonlu çarpımları ve eşitleyicileri varsa sonlu limitleri vardır.
:::

::: proof
$s$ ve $t$ morfizmaları, ikinci çarpımın özelliğinden, her seferinde bir bileşen alınarak elde edilir. Birinci çarpım $J$'nin nesneler kümesiyle, ikincisi morfizmalar kümesiyle indekslenir. $J$ küçük olduğundan bunlar kümedir.

$p_i$ morfizmaları bir koni oluşturur. $u \colon i \to j$ için
$$ D(u) \circ p_i = D(u) \circ \pi_i \circ e = \pi_u \circ t \circ e = \pi_u \circ s \circ e = \pi_j \circ e = p_j . $$

$(T, q)$, $D$ üzerinde bir koni olsun. Birinci çarpımın özelliğinden, öyle tek bir $h \colon T \to \prod_i D(i)$ vardır ki bütün $i$ için $\pi_i \circ h = q_i$ olur. Her $u \colon i \to j$ için
$$ \pi_u \circ s \circ h = q_j = D(u) \circ q_i = \pi_u \circ t \circ h . $$
Bir çarpıma giden aynı bileşenli iki morfizma eşittir, dolayısıyla $s \circ h = t \circ h$. O hâlde $e \circ m = h$ olan tek bir $m \colon T \to L$ vardır ve $p_i \circ m = \pi_i \circ h = q_i$ olur.

Teklik için $m' \colon T \to L$ morfizması bütün $i$ için $p_i \circ m' = q_i$ sağlasın. O zaman $e \circ m'$ morfizmasının bileşenleri $q_i$'dir, yani $e \circ m' = h$. $e$ bir monomorfizma olduğundan $m' = m$. Sonlu bir diyagramda iki çarpım da sonludur ve bu, son iddiayı ispatlar.
:::

::: lean thm:lim-products-equalizers
:::

@fig:lim-construction içindeki resim iki paralel morfizmayı çizer.

::: figure fig:lim-construction {fig=f6-lim-construction width=0.8}
Çarpımlar arasındaki iki morfizmanın eşitleyicisi olarak bir limit. Bir $D \colon J \to \mathcal{C}$ diyagramı için $L$ limiti, $s, t \colon \prod_i D(i) \to \prod_{u \colon i \to j} D(j)$ morfizmalarının $e$ eşitleyicisidir. $s$'nin $u \colon i \to j$ üzerindeki bileşeni $D(j)$'ye izdüşümdür. $t$'nin $u$ üzerindeki bileşeni ise $D(i)$'ye izdüşümden sonra $D(u)$'dur. Program, kospan ve paralel çift biçimlerinin her biri üzerinde sonlu kümelerden oluşan $300$ rastgele diyagram alır. Limiti hem uyumlu ailelerin kümesi olarak hem de bu eşitleyici olarak hesaplar ve iki kümenin eşit olduğunu kontrol eder.
:::

Dual önerme kolimitleri kurar. Bütün koçarpımlara ve bütün koeşitleyicilere sahip bir kategori kotamdır ve $\operatorname{colim} D$, $\coprod_{u \colon i \to j} D(i) \to \coprod_i D(i)$ biçimindeki iki morfizmanın koeşitleyicisidir. $u \colon i \to j$ toplanan terimi üzerinde birincisi $D(i)$'nin içermesidir, ikincisi $\iota_j \circ D(u)$'dur. $\mathsf{Set}$ içinde bu, @prop:lim-set önermesindeki bölüm kümesidir.

`finlim` paketinin `ByEqualizer` fonksiyonu ispatı izler. $D(i)$ kümelerinin çarpımı üzerinde dolaşır, $s(x)$ ve $t(x)$ dizilerini hesaplar ve eşit olduklarında $x$'i tutar.

```go file=examples/F6/finlim/finlim.go region=byequalizer
for _, x := range Tuples(d.Size) { // the product over the objects
    s := make([]int, C.Morphisms())
    t := make([]int, C.Morphisms())
    for f := range C.Src { // one entry for each morphism f: i → j
        s[f] = x[C.Tgt[f]]
        t[f] = d.Map[f][x[C.Src[f]]]
    }
    if equal(s, t) {
        out = append(out, x)
    }
}
```

`TestByEqualizer` testi, paralel çift, kospan ve $X_2 \to X_1 \to X_0$ kulesi biçimlerinin her biri üzerinde $200$ rastgele diyagram alır. `ByEqualizer` ile `Limit` fonksiyonlarının aynı aileleri döndürdüğünü kontrol eder. $J$'nin birim morfizmaları da ikinci çarpımda çarpanlar verir ama onların $x_i = x_i$ denklemleri her zaman sağlanır.

## Hangi kategoriler tamdır

::: theorem thm:lim-top (Uzayların limitleri ve kolimitleri)
$\mathsf{Top}$ kategorisi tam ve kotamdır. $D \colon J \to \mathsf{Top}$, $J$ küçük olan bir diyagram olsun. $(L, p)$ ve $(S, s)$, altta yatan kümelerin $\mathsf{Set}$ içindeki limiti ve kolimiti olsun (@prop:lim-set). $L$'ye $p_i$ fonksiyonlarının başlangıç topolojisini, $S$'ye $s_i$ fonksiyonlarının varış topolojisini verin. O zaman $(L, p)$, $D$'nin $\mathsf{Top}$ içinde bir limiti ve $(S, s)$ bir kolimitidir.
:::

::: proof
[[initial-topology|Başlangıç topolojisi]] ile her $p_i$ süreklidir, dolayısıyla $(L, p)$, $\mathsf{Top}$ içinde bir konidir. $(T, t)$ sürekli dönüşümlerden oluşan bir koni olsun. Altta yatan küme konisi, $p_i \circ m = t_i$ olan tek bir $m$ fonksiyonuyla $L$ üzerinden çarpanlara ayrılır. Her $p_i \circ m$ süreklidir, dolayısıyla başlangıç topolojisinin özelliğinden $m$ süreklidir (G1, @thm:tmap-initial-universal). O hâlde $m$, koniyi çarpanlara ayıran $\mathsf{Top}$ içindeki tek morfizmadır.

Kolimitler durumu, [[final-topology|varış topolojisi]] ile aynıdır. $S$'den çıkan bir fonksiyon, ancak ve ancak her $s_i$ ile bileşkesi sürekli ise süreklidir (G1, @thm:tmap-final-universal).
:::

::: lean thm:lim-top
:::

Bir çarpım için izdüşümlerin başlangıç topolojisi çarpım topolojisidir. Bir eşitleyici için alt uzay topolojisidir. Bir koeşitleyici için tek bir fonksiyonun varış topolojisi bölüm topolojisidir. Böylece @thm:lim-top teoremi, önceki kısımların kullandığı G1'deki üç evrensel özelliği içerir.

Cebirsel kategoriler @thm:lim-products-equalizers teoreminden ve onun dualinden çıkar.

1. *Kümeler.* $\mathsf{Set}$, @prop:lim-set gereğince tam ve kotamdır.
2. *Gruplar.* $\mathsf{Grp}$ kategorisinin ailelerin çarpımları (işlemleri koordinatlarla tanımlı direkt çarpımlar) ve eşitleyicileri vardır (@ex:lim-equalizers), dolayısıyla tamdır. @ex:lim-coproducts örneğindeki serbest çarpım, $\coprod_i G_i$'nin elemanları üreteç alınarak bir $(G_i)$ ailesi için de işler. @ex:lim-coequalizers örneğindeki koeşitleyicilerle birlikte $\mathsf{Grp}$ kotamdır.
3. *Değişmeli gruplar ve modüller.* $\mathsf{Ab}$ ve $\mathsf{Mod}_R$ kategorilerinin çarpımları ve çekirdekleri vardır, dolayısıyla tamdırlar. Koçarpımları direkt toplamlardır, yani sonlu sayıda sıfırdan farklı terimi olan ailelerdir. Koeşitleyicileri $B / \operatorname{im}(f - g)$ bölüm gruplarıdır. Dolayısıyla kotamdırlar.
4. *Halkalar.* $\mathsf{Ring}$ ve $\mathsf{CRing}$ kategorilerinin çarpımları ve eşitleyicileri vardır, dolayısıyla tamdırlar. Kotamdırlar da. $\mathsf{CRing}$ içinde $A$ ile $B$'nin koçarpımı $A \otimes_{\mathbb{Z}} B$ tensör çarpımıdır (@exr:lim-cring-coproduct). Değişmeli olmayan halkaların koçarpımlarını kurmuyoruz.

## Kısmi sıralı kümeler

Bir kısmi sıralı kümenin kategorisinde iki nesne arasında en çok bir morfizma vardır, dolayısıyla her diyagram değişmelidir. Böylece limitler ve kolimitler sınırlardır. Her alt kümenin bir en küçük üst sınırı ve bir en büyük alt sınırı varsa kısmi sıralı kümenin bir tam kafes olduğunu hatırlayın.

::: proposition prop:lim-complete-lattice (Tam kısmi sıralı kümeler tam kafeslerdir) {lean="none: this library has only some of the implications, not the equivalence of the four statements"}
$P$, bir kategori olarak görülen bir kısmi sıralı küme olsun. Aşağıdakiler denktir.

1. $P$ tamdır.
2. $P$'nin her alt kümesinin bir en büyük alt sınırı vardır.
3. $P$ bir tam kafestir.
4. $P$ kotamdır.
:::

::: proof
Bir $D \colon J \to P$ diyagramı üzerinde tepe nesnesi $t$ olan bir koni, ancak ve ancak $t$, $\{D(i)\}$ değerler kümesinin bir alt sınırı ise vardır ve o zaman tektir. $t$'den $t'$'ye bir koni morfizması, ancak ve ancak $t \le t'$ ise vardır. Dolayısıyla $D$'nin bir limiti, değerler kümesinin en büyük alt sınırıdır. Her $A \subseteq P$ alt kümesi, $A$ üzerindeki ayrık diyagramın değerler kümesidir. Böylece madde 1 ile madde 2 denktir.

Madde 2'yi varsayın. $A \subseteq P$ olsun ve $U$ onun üst sınırlarının kümesi olsun. $b$, $U$'nun en büyük alt sınırı olsun. Her $a \in A$, $U$'nun bir alt sınırıdır, dolayısıyla $a \le b$ ve $b$, $A$'nın bir üst sınırıdır. $A$'nın her $c$ üst sınırı $U$'dadır, dolayısıyla $b \le c$. Böylece $b$, $A$'nın en küçük üst sınırıdır ve madde 3 sağlanır. Madde 3, tanım gereğince madde 2'yi gerektirir. Kolimitler en küçük üst sınırlar olduğundan, dual argüman madde 3 ile madde 4'ün denk olduğunu gösterir.
:::

Bir kümenin alt kümeleri, içerme ile sıralandığında, sınırları kesişimler ve birleşimler olan bir tam kafes oluşturur. Bir uzayın açık kümeleri de bir tam kafes oluşturur ama onun en büyük alt sınırı kesişimin içidir, kesişimin kendisi değil. $\mathbb{R}$ kısmi sıralı kümesi tam değildir, çünkü $\mathbb{R}$'nin kendisinin en büyük alt sınırı yoktur. Genişletilmiş doğru $[-\infty, \infty]$ ise $\mathbb{R}$'nin [[least-upper-bound|en küçük üst sınır]] özelliği gereğince tamdır.

## Cisimler

Cebirdeki her kategorinin limitleri olduğu doğru değildir. Morfizmaları halka homomorfizmaları olan cisimler kategorisini düşünün. Cisimlerin bir $f \colon K \to K'$ halka homomorfizması birebirdir, çünkü çekirdeği $K$'nin $1$'i içermeyen bir idealidir, yani $\{0\}$'dır. Dolayısıyla $f$, $K$'nin [[prime-field|asal cismini]] $K'$'nin asal cisminin üzerine örten olarak gönderir ve $K$ ile $K'$ aynı karakteristiğe sahiptir.

::: proposition prop:lim-fields (Cisimlerin az limiti vardır)
Cisimler kategorisinde $\mathbb{F}_2$ ile $\mathbb{F}_3$'ün çarpımı yoktur, $\mathbb{F}_2$ ile $\mathbb{F}_3$'ün koçarpımı yoktur, başlangıç nesnesi yoktur ve son nesne yoktur.
:::

::: proof
$\mathbb{F}_2$ ile $\mathbb{F}_3$'ün bir $P$ çarpımının $P \to \mathbb{F}_2$ ve $P \to \mathbb{F}_3$ morfizmaları vardır. Dolayısıyla $P$'nin karakteristiği hem $2$ hem $3$ olur ve bu imkânsızdır. Bir koçarpım için $\mathbb{F}_2$ ve $\mathbb{F}_3$'ten ona giden morfizmalar gerekir ve aynı nedenle var olamaz. Bir başlangıç nesnesinden $\mathbb{F}_2$'ye ve $\mathbb{F}_3$'e birer morfizma, bir son nesneye ise her birinden birer morfizma gider; bunlar da yine aynı nedenle var olamaz.
:::

::: lean prop:lim-fields
:::

Tek bir $p$ karakteristiğindeki cisimler kategorisinin bir başlangıç nesnesi vardır: asal cisim $\mathbb{F}_p$ ($p = 0$ için $\mathbb{Q}$). Yine de çarpımları azdır: @exr:lim-fields-square alıştırması, $\mathbb{F}_4$ ile $\mathbb{F}_4$'ün çarpımı olmadığını gösterir. Sorun şudur: bir cismin öz bölüm halkası yoktur ve iki cismin çarpımı bir cisim değildir. Cisimleri tam alt kategori olarak içeren $\mathsf{CRing}$ kategorisinin bütün limitleri vardır ve oradaki $\mathbb{F}_2 \times \mathbb{F}_3$ çarpımı, bir cisim olmayan $\mathbb{Z}/6$ halkasıdır.

::: check chk:lim-construction
1. @thm:lim-products-equalizers teoremini $\mathsf{Set}$ içindeki $f, g \colon X \to Y$ paralel çiftine uygulayın. İki çarpım nedir ve $s$ ile $t$'nin eşitleyicisi nedir?
2. $\{(0, 1), (2, 3)\}$ kümesinin, $\mathbb{R}$'nin açık alt kümelerinin kafesindeki en büyük alt sınırını ve en küçük üst sınırını bulun.
3. Bir $\mathbb{Q} \to K$ cisim homomorfizmasının, ancak ve ancak $K$'nin karakteristiği $0$ ise var olduğunu gösterin.
:::
