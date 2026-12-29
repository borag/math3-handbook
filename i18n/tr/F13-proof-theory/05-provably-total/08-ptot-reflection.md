---
title: Bir ispat bir garanti midir?
source: content/F13-proof-theory/05-provably-total/08-ptot-reflection.md
source_hash: "5889e38c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{PA}$'nın belirli bir programın durduğunu ispatladığını varsayalım. Program durur mu? Buna önceki kısmın sonunda cevap verdik: evet, çünkü $\mathsf{PA}$'nın aksiyomları doğrudur. Ama bu cevap dışarıdan, elimizde $\mathbb{N}$ kümesiyle verildi. Bir aritmetik teorisi bunu kendisi söyleyebilir mi? Söylemesine izin verilirse ne kazanır?

## İlke

“$e$ programı $x$ girdisinde durur” cümlesi $\exists s \, \mathrm{Run}(e, x, s)$'dir. Bütün $\Sigma_1$ cümleleri bu biçimde yazılabilir, çünkü bir program bir tanık arayabilir (@lem:ptot-search). Demek ki programlardan söz etmek yeter.

::: definition def:ptot-reflection (Yansıma ilkesi) {lean="none: Mathlib has no arithmetization of proofs"}
$T$, $\mathsf{PRA}$'yı içeren, aksiyomlarının ilkel özyinelemeli bir listesi olan bir teori olsun. Bir **teori için yansıma ilkesi** (reflection principle for a theory), burada $T$ için ve $\Sigma_1$ cümleleriyle, şu cümledir:
$$ \mathrm{Rfn}_T \; = \; \forall e \, \forall x \, \forall p \; \Bigl( \mathrm{Prf}_T \bigl( p, \ulcorner \exists s \, \mathrm{Run}^\circ(\dot{e}, \dot{x}, s) \urcorner \bigr) \rightarrow \exists s \, \mathrm{Run}(e, x, s) \Bigr) . $$ {#eq:ptot-reflection}
Sözle söylersek, $T$ bir programın bir girdide durduğunu ispatlıyorsa program bu girdide durur.
:::

Noktalar, Bölüm 1'deki gibi, cümlede $e$ ve $x$'in sayı terimlerinin durduğunu belirtir. Çember, $T$'nin diline çeviridir.

$e$, $x$'te duruyorsa koşullu önerme yeni bir şey söylemez, çünkü $\mathsf{PRA}$, $e$'nin durduğunu bir hesaplamayla ispatlar. $e$ durmuyorsa bir şey söyler: o zaman $T$'nin, durduğuna ilişkin bir ispatı yoktur. Göreceğimiz gibi, tek bir girdi ve basit bir döngüde sonsuza kadar çalışan tek bir program bile $T$'nin tutarlılığını verir. $\mathrm{Rfn}_T$ bunu bütün programlar, girdiler ve ispatlar için birden söyler. @exr:ptot-one-program alıştırmasında şunu göstereceksiniz: $\mathsf{PA}$, verilen bir program ve girdi için koşullu önermeyi yalnızca program bu girdide duruyorsa ispatlar.

::: example ex:ptot-bad-reflection (Kendine güvenmemesi gereken bir teori)
$T$, @ex:ptot-unsound içindeki gibi, $\mathsf{PA}$ ile $\neg \mathrm{Con}_{\mathsf{PA}}$ aksiyomundan oluşsun. $T$ tutarlıdır, demek ki $\mathrm{Con}_T$ doğrudur. Ama $T$, $\mathsf{PA}$'da bir çelişki aramanın durduğunu ispatlar, oysa bu arama durmaz. Demek ki $\mathrm{Rfn}_T$ yanlıştır. Bir teori tutarlı olduğu hâlde programlar için yanlış garantiler verebilir.
:::

$\mathsf{PA}$ için ilke doğrudur. Ama tutarlılıktan fazlasıdır ve örnek bunun nedenini gösterir. İşte bir ispat.

::: proposition prop:ptot-beyond-consistency (Tutarlılıktan fazlası) {lean="none: Mathlib has no arithmetization of proofs"}

1. $\mathsf{PRA}$, $\mathrm{Rfn}_{\mathsf{PA}}$ aksiyomuyla birlikte $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar. $S$, $\mathsf{PA}$ ile $\mathrm{Con}_{\mathsf{PA}}$ aksiyomundan oluşmak üzere, $\mathrm{Con}_S$'yi de ispatlar.
2. $\mathsf{PRA}$, $\mathrm{Con}_{\mathsf{PA}}$ aksiyomuyla birlikte $\mathrm{Rfn}_{\mathsf{PA}}$'yı ispatlamaz.
3. $\mathsf{PA}$, $\mathrm{Rfn}_{\mathsf{PA}}$'yı ispatlamaz.
:::

::: proof

1. İlkeyle birlikte $\mathsf{PRA}$ içinde çalışırız. $e$, her girdide sonsuza kadar bir döngüde çalışan bir program olsun. $\mathsf{PRA}$, çalışmadaki yer üzerinde tümevarımla, $e$'nin duran bir çalışması olmadığını ispatlar. $\mathsf{PA}$'nın $0 = 1$'i ispatladığını varsayalım. O zaman her cümleyi, bu arada $e$'nin 0 girdisinde durduğunu da ispatlar. Yansıma gereğince $e$ durur ve bu yanlıştır. Demek ki $\mathrm{Con}_{\mathsf{PA}}$ geçerlidir. Şimdi $S$'nin $0 = 1$'i ispatladığını varsayalım. O zaman $\mathsf{PA}$, $\neg \mathrm{Con}_{\mathsf{PA}}$'yı ispatlar ve bu cümle, $\mathsf{PA}$ içinde $0 = 1$'in bir ispatını aramanın durduğunu söyler. Yansıma gereğince bu arama durur. Demek ki $\mathsf{PA}$, $0 = 1$'i ispatlar ve bunu zaten dışlamıştık.
2. $S$'nin aksiyomları doğrudur, demek ki $S$ tutarlıdır. $\mathsf{PRA}$'nın $\mathrm{Con}_{\mathsf{PA}}$ ile birlikte $\mathrm{Rfn}_{\mathsf{PA}}$'yı ispatladığını varsayalım. 1. madde gereğince $\mathrm{Con}_S$'yi ispatlar. İspatladığı her şey $S$ içinde ispatlanabilirdir, demek ki $S$, $\mathrm{Con}_S$'yi ispatlar. Bu, @thm:hilp-second ile çelişir.
3. $\mathsf{PA}$ ilkeyi ispatlasaydı 1. madde gereğince $\mathrm{Con}_{\mathsf{PA}}$'yı da ispatlardı. Bu, yine @thm:hilp-second ile çelişir.
:::

## İlkenin verdikleri

@thm:ptot-fast-total her $\alpha$ için bir ispat verir ve $\mathsf{PA}$ içindeki hiçbir ispat bunların hepsini kapsamaz. Ama bu ispatların neye benzediğini *biz* biliriz. Bir program onları, her $\alpha$ için bir tane olmak üzere, yazabilir. Bunu bilen ve $\mathsf{PA}$'nın ispatlarına güvenen bir teori, $\mathsf{PA}$'nın çıkaramadığı sonucu çıkarabilir. Yansıma böyle işler.

::: proposition prop:ptot-reflection (Yansıma ve iniş) {lean="none: Mathlib has no theory PRA"}

1. $\mathsf{PRA}$, $\mathrm{Rfn}_{\mathsf{PA}}$ aksiyomuyla birlikte $F_{\varepsilon_0}$'ın tam olduğunu, $\forall n \, \exists i \; \operatorname{cd}(\hat{\omega}^{e_n}, n, i) = 0$ biçiminde ispatlar.
2. $\mathsf{PRA}$, $\mathrm{Rfn}_{\mathsf{PA}}$ aksiyomuyla birlikte her $f$ fonksiyon sembolü için iniş ilkesini ispatlar (@def:onot-descent).
3. Öyle bir $f$ fonksiyon sembolü vardır ki $\mathsf{PRA}$, $f$ için iniş ilkesiyle birlikte $\mathrm{Rfn}_{\mathsf{PA}}$'yı ispatlar.
:::

::: proof

1. *Bir fonksiyonun değerleri olarak ispatlar.* $e$, @lem:ptot-search lemmasının, $(\hat{\omega}^{e_n}, n)$'den kod 0 olana kadar yürüyen programı olsun. $\mathsf{PRA}$'nın şunu ispatladığı bir $\pi$ fonksiyon sembolü arıyoruz:
$$ \mathrm{Prf}_{\mathsf{PA}} \bigl( \pi(n), \ulcorner \exists s \, \mathrm{Run}^\circ(\bar{e}, \dot{n}, s) \urcorner \bigr) . $$ {#eq:ptot-proof-writer}
O zaman ilke, bütün $n$ için $\exists s \, \mathrm{Run}(\bar{e}, n, s)$'yi, @lem:ptot-search de iddiayı verir.

   $A_0 = D$, @eq:ptot-ends formülü, $A_{j + 1}$ de @eq:gent-jump eşitliğindeki $A_j'$ sıçraması olsun. $A_j$'nin kodu, $j$'nin ilkel özyinelemeli bir fonksiyonudur. @lem:gent-jump lemmasının ispatı, $A$ formülü için bir yeri olan bir metindir. Demek ki $A$'nın kodunu alıp şunun $\mathsf{PA}$ içinde bir ispatını veren ilkel özyinelemeli bir fonksiyon vardır:
$$ \forall a \; \bigl( \mathrm{TI}(a, A') \rightarrow \mathrm{TI}(\hat{\omega}^a, A) \bigr) . $$
   Başka bir fonksiyon $\mathrm{TI}(\omega, A)$'nın bir ispatını verir. $\mathsf{PRA}$, bu fonksiyonların değerlerinin ispat olduğunu ispatlar, çünkü yalnızca sonlu bir kalıp doldurulur.

   Şimdi $n$'yi sabitleyin ve $A_{n + 2}$'den $A_0$'a inin. $\mathrm{TI}(e_0, A_{n + 2})$'nin ispatıyla başlarız. $\mathrm{TI}(e_j, A_{n + 2 - j})$'nin bir ispatından ve sıçramadan $\mathrm{TI}(e_{j + 1}, A_{n + 1 - j})$'nin bir ispatını elde ederiz. Burada $e_j$ ve $e_{j + 1}$, sayı terimlerinin yerine geçer ve $\hat{\omega}^{e_j} = e_{j + 1}$'in ispatı @thm:hilp-provable-completeness teoreminden gelir. $n + 2$ tur sonra $\mathrm{TI}(e_{n + 2}, D)$'nin bir ispatı elimizdedir. Bu bir ilkel özyinelemedir ve $\mathsf{PRA}$ onu, niceleyicisiz bir formül için, $j$ üzerinde tümevarımla kontrol eder. Buna @thm:ptot-fast-total içindeki $\mathrm{Prog}(D)$ ispatını ve $e_{n + 1} \prec e_{n + 2}$ hesaplamasını ekleriz. Bu, $e_{n + 1} = \hat{\omega}^{e_n}$ olmak üzere $D(e_{n + 1})$'in bir ispatını verir. $n$'nin sayı terimi ve @lem:ptot-search ile @eq:ptot-proof-writer içindeki $\pi(n)$ ispatını elde ederiz.

2. Verilen $\vec{z}$ sayıları için $b = f(\vec{z}, 0)$ olsun. $b$ bir kod değilse $i = 0$ bir tanıktır. $b$ bir kod olsun. En az bir $e_j$'den küçüktür ve $j$, $b$'den hesaplanabilir. 1. maddedeki gibi, ilkel özyinelemeli bir fonksiyon, bu kez @lem:onot-ti-descent lemmasının formülü için, $e_j$'ye kadar sonlu ötesi tümevarımın $\mathsf{PA}$ içindeki bir ispatını yazar. O lemma (ispatı yalnızca $f(\vec{z}, 0) \prec e_j$ koşulunu gerektirir) bunu, $f$ ve $\vec{z}$'nin sayı terimleri için iniş ilkesinin $\mathsf{PA}$ içindeki bir ispatına çevirir. Bu ilke belirli bir aramanın durduğunu söyler, demek ki yansıma ilkesi ona uygulanır.

3. Yanlışlar yolunu $\mathsf{PRA}$ içinde kullanırız. $\mathrm{Run}$ formülü sabittir. Demek ki @thm:ptot-classification teoreminin ispatındaki gibi, bütün programlar için ortak bir sınırlı $\theta(e, x, y)$ formülü vardır ve $\exists y \, \theta(e, x, y)$, $\mathsf{PA}$ içinde denklik farkıyla, $\exists s \, \mathrm{Run}^\circ(e, x, s)$'dir. $p$, $e$'nin $x$'te durduğunun $\mathsf{PA}$ içinde bir ispatı olsun. @thm:gent-consistency teoremindeki gibi, ilkel özyinelemeli bir fonksiyon $p, e, x$'ten, $c(h_0) = 0$ olan ve son sekuenti $\exists y \, \theta(e, x, y)$ olan bir $h_0$ adı bulur. Yanlışlar yolu devam ettiği sürece $h_{i + 1} = \operatorname{next}(h_i)$, bittikten sonra $h_{i + 1} = h_i$ olsun. $f(p, e, x, i) = o(h_i)$ olsun; $p$ böyle bir ispat değilse de $f = 0$ olsun.

   @thm:gent-names gereğince $\mathsf{PRA}$, @lem:ptot-false-path lemmasının 1. maddesinin ispatını, yolun sonlu olduğu iddiası dışında yürütebilir. Tümevarım $i$ üzerindedir ve $h_i$'nin iyi olduğunu, yol devam ettiği sürece de ordinalin düştüğünü gösterir. $f$ için iniş ilkesi, ordinalin düşmediği bir $i$ verir. Demek ki yol, doğru bir $\theta(e, x, k)$ ile bitmiştir. O zaman $e$'nin $x$ üzerinde bir çalışması vardır.
:::

Demek ki $\mathsf{PRA}$ üzerinde, $\mathsf{PA}$'nın ispatlarına güvenmek, azalan bir kod dizisine güvenmekle aynıdır. Bunu Bölüm 4 ile karşılaştırın. Orada $\mathsf{PRA}$, bir $d$ fonksiyonu için iniş ilkesiyle birlikte $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlamıştı ve orada son sekuentte yalnızca yanlış bir literal vardı. Burada son sekuentte $\exists$ içeren bir formül vardır ve adın içindeki yürüyüş doğru bir örnek bulabilir. Aynı yöntemle biraz daha fazla iş, daha güçlü bir sonuç verir.

$F_{\varepsilon_0}$'ın tam olması ilke kadar güçlü müdür? Evet. İlk yön 1. maddedir. Öbürü için ordinallerin düştüğünü söylemek yetmez. Düşen bir dizinin, uygun bir $m$ için $F_{\varepsilon_0}(m)$ değeri var olduğu *için* bir sonu olduğunu göstermek gerekir. @thm:ptot-controlled teoreminin ispatı bunu yapar: her adımın bedelini bir Hardy fonksiyonunun değeri öder. Ama şimdi ispat zayıf bir teoride yapılmalıdır.

::: theorem thm:ptot-reflection-equivalent (Yansıma ve tamlık) {lean="none: Mathlib has no theory PRA"}
$T$, $\Sigma_1$ formülleri için tümevarımla birlikte $\mathsf{PRA}$ olsun. $T$, aşağıdaki üçünün denk olduğunu ispatlar:

1. $\mathrm{Rfn}_{\mathsf{PA}}$;
2. $F_{\varepsilon_0}$ tamdır;
3. @prop:ptot-reflection önermesinin 3. maddesindeki $f$ fonksiyonu için iniş ilkesi.
:::

2'nin 1'i gerektirdiğini $T$ içinde ispatlamıyoruz. Geri kalanı @prop:ptot-reflection önermesidir. A. Freund, eksik yönün bir ispatını, $\Sigma_n$ formülleri için tümevarımı olan teoriler için, bütün $n \ge 2$ değerleri için aynı anda ayrıntılı olarak yazdı [@freund2021]. Tek tek $n$'ler için daha önce J. Paris'in modellerle verdiği ispatı ve R. Sommer'in ispatını anar. $\mathsf{PA}$ içindeki her ispat, en az bir $n$ için $\Sigma_n$ formülleri için tümevarım kullandığından, $T$ içinde bütün $F_{e_k}$'lerin tam olduğunu bilmek yeter. Bu, @exr:ptot-totality-consistency alıştırmasının 2. maddesindeki yürüyüş karşılaştırmasıyla, $F_{\varepsilon_0}$'ın tam olmasından çıkar. Böylece sonucu $\mathsf{PA}$ için elde ederiz. Bu makaleler hızlı büyüyen fonksiyonları, indisleri değiştiren ama teoremi değiştirmeyen küçük farklarla tanımlar. @exr:ptot-totality-consistency alıştırmasında 2'den 1'e giden yönü, $T$ yerine $\mathsf{PA}$ ile kendiniz ispatlarsınız. @fig:ptot-reflection sonuçları bir araya getirir.

::: figure fig:ptot-reflection {fig=f13-ptot-reflection width=0.95}
$\mathsf{PA}$'nın ispatlamadığı dört cümle. Soldaki üç kutu, @thm:ptot-reflection-equivalent teoremindeki $T$ teorisi üzerinde denktir. İçlerinde yansıma ilkesi, bir kod dizisi için iniş ilkesi ve indisi epsilon sıfır olan fonksiyonun tam olması vardır. Onlardan sağdaki kutuya, $\mathsf{PA}$'nın tutarlılığına, bir ok gider. Geri dönen okun üstü çizilidir.
:::

Tutarlılığın kutusu öbürlerinden farklıdır. İçinde bir $\Pi_1$ cümlesi vardır: bir şeyin asla olmadığını söyler. Öbür üçü $\Pi_2$ cümleleridir ve bir şeyin her zaman sonunda olduğunu söylerler. Doğru $\Pi_1$ cümleleri olan yeni aksiyomlar, ispatlanabilir biçimde tam yeni bir fonksiyon vermez (@exr:ptot-pi-one). Büyüme için, programların durduğuna ilişkin bir söz gerekir.

::: check chk:ptot-reflection

1. Kümeler teorisi $\mathrm{Rfn}_{\mathsf{PA}}$'yı neden ispatlar?
2. $\mathrm{Rfn}_T$ yanlış olsun. $T$'nin yanlış bir cümle ispatladığını gösterin. $T$ tutarsız mıdır?
3. @prop:ptot-reflection önermesinin 1. maddesinin ispatında, kodu $\pi(3)$ olan ispat kaç sıçrama kullanır?
4. @prop:ptot-reflection önermesinin 3. maddesinde $\theta(e, x, y)$ formülünün neden bütün programlar için aynı olması gerekir?
:::
