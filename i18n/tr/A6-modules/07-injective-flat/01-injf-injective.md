---
title: İnjektif modüller
source: content/A6-modules/07-injective-flat/01-injf-injective.md
source_hash: "85ed227e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Dönüşümleri genişletmek

Bölüm 6'da $\operatorname{Hom}_{\mathbb{Z}}(-, N)$ funktörü, @ex:exsq-two örneğindeki $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ tam dizisine uygulandı. $N = \mathbb{Z}$ için son dönüşüm olan $2^*: \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}, \mathbb{Z})$, $\mathbb{Z}$ üzerinde 2 ile çarpmadır ve örten değildir. $N = \mathbb{Q}$ için $2^*$ dönüşümü, $\mathbb{Q}$ üzerinde 2 ile çarpmadır ve örtendir. Demek ki $\operatorname{Hom}(-, \mathbb{Q})$, $\operatorname{Hom}(-, \mathbb{Z})$'nin yitirdiği tamlığı korur.

Burada “örten” sözünün ne anlama geldiğine bakın. Birinci $\mathbb{Z}$'den çıkan bir $f$ dönüşümü, ikinci $\mathbb{Z}$'nin $2\mathbb{Z}$ alt grubu üzerinde bir dönüşümdür. $2^*$ dönüşümü, her böyle $f$ dönüşümü $\mathbb{Z}$'nin tamamı üzerindeki bir $g$ dönüşümünün kısıtlaması olduğunda örtendir. $\mathbb{Q}$'ya giderken $f(2) = q$ olan $f$ dönüşümü, $g(1) = q/2$ olan $g$ dönüşümünden gelir. $\mathbb{Z}$'ye giderken $f(2) = 1$ olan $f$ dönüşümü, @fig:injf-opening içinde görüldüğü gibi hiçbir $g$ dönüşümünden gelmez.

::: definition def:injf-injective (İnjektif modül)
$R$ bir halka olsun. Sol $R$-modüllerinin her birebir $R$-doğrusal $i: A \to B$ dönüşümü boyunca her $R$-doğrusal $f: A \to E$ dönüşümü genişletilebiliyorsa, yani $gi = f$ olacak şekilde bir $R$-doğrusal $g: B \to E$ dönüşümü varsa, bir sol $R$-modül $E$'ye **injektif modül** (injective module) denir.
:::

::: lean def:injf-injective
:::

$g$ dönüşümü, $f$'nin $A$'dan daha büyük olan $B$ modülüne genişlemesidir. Tek olması gerekmez. Bu, projektif modül tanımının (@def:proj-projective) okları ters çevrilmiş hâlidir: projektif modül dönüşümleri örten dönüşümler boyunca kaldırır, injektif modül ise dönüşümleri birebir dönüşümler boyunca genişletir. @sec:injf-table kısmındaki @fig:injf-dual-triangles ikisini yan yana gösterir.

::: proposition prop:injf-injective-forms (İnjektifliğin üç biçimi) {lean="none: this library has only one of the implications"}
Bir sol $R$-modül $E$ için aşağıdakiler denktir.

1. $E$ injektiftir.
2. Her $0 \to A \xrightarrow{i} B \xrightarrow{p} C \to 0$ kısa tam dizisi için $0 \to \operatorname{Hom}_R(C, E) \xrightarrow{p^*} \operatorname{Hom}_R(B, E) \xrightarrow{i^*} \operatorname{Hom}_R(A, E) \to 0$ dizisi tamdır.
3. Her birebir $R$-doğrusal $j: E \to B$ dönüşümü ayrışır: $rj = 1_E$ olacak şekilde bir $r: B \to E$ vardır. O zaman $B = j(E) \oplus \ker r$ olur.
:::

::: proof
1 ve 2. @thm:hadj-left-exact teoreminin 2. maddesi gereğince 2'deki dizi, belki $\operatorname{Hom}_R(A, E)$ dışında her yerde tamdır. Orada tamlık, $i^*$'ın örten olduğunu söyler, yani her $f: A \to E$ dönüşümü bir $g$ için $gi$ biçimindedir. Her birebir $i: A \to B$ dönüşümü, $0 \to A \to B \to B/i(A) \to 0$ kısa tam dizisinin ilk dönüşümüdür. Dolayısıyla 2, tanımla aynı şeyi söyler.

1'den 3 çıkar. Tanımı $j$ ve $f = 1_E$ için uygulayın. Bu, $rj = 1_E$ olan bir $r: B \to E$ verir. $jr: B \to j(E)$ dönüşümü $j(E)$ üzerinde birim dönüşümdür, bu yüzden @prop:modh-summand gereğince $B = j(E) \oplus \ker jr$ olur ve $j$ birebir olduğundan $\ker jr = \ker r$ olur.

3'ten 1 çıkar. $i: A \to B$ birebir ve $f: A \to E$ olsun. $P$, $E \oplus B$ modülünün $K = \{(f(a), -i(a)) : a \in A\}$ alt modülüne göre bölüm modülü olsun ve $(e, b)$'nin sınıfını $[e, b]$ ile yazalım. $j(e) = [e, 0]$ ve $k(b) = [0, b]$ olsun. O zaman $ki(a) = [0, i(a)] = [f(a), 0] = jf(a)$ olur, yani $ki = jf$. $j$ dönüşümü birebirdir: $(e, 0) \in K$ ise bir $a$ için $(e, 0) = (f(a), -i(a))$ olur, bu yüzden $i(a) = 0$, $a = 0$ ve $e = 0$ bulunur. 3 gereğince $rj = 1_E$ olan bir $r: P \to E$ vardır. $g = rk$ alın. O zaman $gi = rki = rjf = f$ olur.
:::

Son adımdaki $P$ modülü, $i$ ve $f$'nin ileri itmesidir (pushout). $B$'yi $A$ boyunca $E$'ye yapıştırır.

::: example ex:injf-first (İlk örnekler)
1. @fig:injf-opening gereğince $\mathbb{Z}$, injektif bir $\mathbb{Z}$-modülü değildir. 3. biçim de bunu gösterir. $h: \mathbb{Q} \to \mathbb{Z}$ toplamsal bir dönüşüm olsun. Her $n \geq 1$ için $h(1) = n\,h(1/n)$, $n$'ye bölünür, bu yüzden $h(1) = 0$ olur. O zaman $b\,h(a/b) = a\,h(1) = 0$ olur, yani $h = 0$. Böylece $\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$ ve $\mathbb{Z} \subset \mathbb{Q}$ içerme dönüşümü ayrışmaz.
2. $\mathbb{Z}/2$, injektif bir $\mathbb{Z}$-modülü değildir. $\mathbb{Z}/2 \to \mathbb{Z}/4$, $1 \mapsto 2$ dönüşümü birebirdir ve ayrışmaz, çünkü $\mathbb{Z}/4$ içinde mertebesi $4$ olan bir eleman vardır, $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ içinde yoktur.
3. Bir $k$ cismi üzerinde her $E$ vektör uzayı injektiftir. $j: E \to B$ birebir ise $j(E)$'nin bir tabanını seçin, onu $B$'nin bir tabanına genişletin (bu genişlemeyi @thm:fld-basis-exists verir) ve $r$ dönüşümünün yeni taban vektörlerini $0$'a, $j(e)$'yi $e$'ye göndermesini sağlayın.
4. $\mathbb{Q}$ ve $\mathbb{Q}/\mathbb{Z}$, injektif $\mathbb{Z}$-modülleridir. @sec:injf-baer kısmı bunu ispatlar.
:::

İnjektif modüllerin bir direkt çarpımı injektiftir, injektif bir modülün bir toplam terimi de öyledir (@exr:injf-products).

::: check chk:injf-injective
1. 3\. biçimi kullanarak $\mathbb{Z}/3$'ün injektif bir $\mathbb{Z}$-modülü olmadığını gösterin.
2. $f: 3\mathbb{Z} \to \mathbb{Q}$, $f(3) = 1$ olan dönüşüm olsun. $f$'nin $\mathbb{Z}$'ye bütün genişlemelerini bulun.
3. $E$ injektif olsun ve $E \subseteq B$ olsun. Her $E \to M$ homomorfizmasının bir $B \to M$ homomorfizmasına genişlediğini gösterin.
:::
