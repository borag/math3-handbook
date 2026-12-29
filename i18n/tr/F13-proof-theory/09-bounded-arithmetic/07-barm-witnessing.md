---
title: İspatlar hızlı programlar verir
source: content/F13-proof-theory/09-bounded-arithmetic/07-barm-witnessing.md
source_hash: "f2d91101"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her sayının bir tam sayı karekökü olduğunu, her basamak için bir adımı olan bir tümevarımla ispatladık. İspat bir programa benzer: Daha kısa bir sayının kökünü alın, iki katına çıkarın, test edin, belki bir ekleyin. Bu kısımda, “her $x$ için bir $y$ vardır” biçimindeki bir önermenin $\mathsf{S}^1_2$'deki her ispatının böyle bir program gizlediğini ve programın hızlı olduğunu gösteriyoruz.

::: theorem thm:barm-witnessing (Buss) {lean="none: Mathlib has no theories of bounded arithmetic and no free-cut elimination"}
$A(\vec{x}, y)$, başka serbest değişkeni olmayan bir $\Sigma^b_1$ formülü olsun. $\mathsf{S}^1_2 \vdash \forall \vec{x} \, \exists y \, A(\vec{x}, y)$ ise $\mathsf{FP}$'de öyle bir $f$ fonksiyonu vardır ki $A(\vec{x}, f(\vec{x}))$ bütün $\vec{x}$ sayıları için doğrudur.
:::

Teorem, $\mathsf{FP}$'deki her fonksiyon için bir sembolü olan bizim dilimizden söz eder. Bu, Buss'ın az sayıda sembolle tanımladığı teori için neyi değiştirir? Onun $\Sigma^b_1$ formüllerinde $|t|$ sınırlı niceleyiciler de bulunabilir. Onun $\mathsf{S}^1_2$ teorisi, bir sayı bütün $y$'leri kodlayacak biçimde, $\forall u \le |t|$'nin $\exists y \le s$'yi geçip içeri taşınabileceğini ispatlar [@buss1998fragments, Kısım 1.3.3 ve 1.3.8]. Orada açık bir formülün önünde durur ve onun yerini bir arama fonksiyonunun sembolü alır. Demek ki bizim $\mathsf{S}^1_2$'miz, onun $\Sigma^b_1$ formüllerinin her birinin bizimkilerden birine denk olduğunu ispatlar. Onun teoremlerinin her birini de ispatlar ve $f$ fonksiyonu onlar için de vardır.

Karşıtı da doğrudur ve burada kolaydır. $f$, $\mathsf{FP}$'deyse bir sembolü vardır ve $\mathsf{BFP}$, $\forall \vec{x} \, \exists y \; y = f(\vec{x})$'i ispatlar. Demek ki $\mathsf{FP}$, var olduklarını $\mathsf{S}^1_2$'nin bu yolla ispatladığı fonksiyonların kümesinin ta kendisidir.

## Bölüm 8'den ne alıyoruz

Plan, @sec:frag-parsons kısmının planıdır. İspatı bir sekuentler türetimi olarak yazın, gerekmeyen kesmeleri kaldırın ve tanık bulan fonksiyonları yanınızda taşıyın. $\mathsf{I}\Sigma_1$ için fonksiyonlar ilkel özyinelemeliydi. Şimdi onları $\mathsf{FP}$'de tutmalıyız.

*Hesap.* $\mathsf{BFP}$'nin aksiyomlarıyla ve, açık olan ya da $B$ açık olmak üzere $\exists v \le s \, B$ biçiminde olan her $A$ formülü için, şu kuralla sekuent hesabını alırız:
$$ \frac{\Gamma, \; \neg A(\lfloor y / 2 \rfloor), \; A(y)}{\Gamma, \; \neg A(0), \; A(t)} \qquad (y \text{ şunda serbest değil: } \Gamma) . $$ {#eq:barm-pind-rule}
Kural, @prop:frag-induction-rule önermesinin ispatındaki gibi, @eq:barm-pind aksiyomunu mantıktan türetir. Orada $\Gamma$'ya $\exists x \, (A(x) \wedge \neg A(S(x)))$ konur. Burada $\exists x \, (A(\lfloor x / 2 \rfloor) \wedge \neg A(x))$ alınır.

*Serbest kesmeler.* $\Phi$, @eq:frag-simple-class içindeki gibi, $B$ açık olmak üzere $B$, $\exists v \, B$ ve $\forall u \, B$ formüllerinin kümesi olsun. @def:frag-free-cut tanımının istediği gibi değilleme altında, parça alma altında ve yerine koyma altında kapalıdır. $\exists v \le s \, B$ formülü $\exists v \, (v \le s \wedge B)$'dir, dolayısıyla $\Phi$'dedir. @thm:frag-free-cut şunu söyler: Bir türetim, hiçbir kesme formülü $\Phi$'nin dışında kalmayacak biçimde değiştirilebilir. Teorem başka bir tümevarım kuralı için ifade edilmişti. Ama ispatı o kural hakkında bir olgu kullanır: Esas formüller $\Phi$'dedir, dolayısıyla $\Phi$'nin dışındaki bir $C$ kesme formülü yalnızca bir yan formül olabilir. O zaman $C$ için adım önce öncülde yapılabilir ve aynı kural ondan sonra gelir. Bu, @eq:barm-pind-rule kuralı için de doğrudur; $\mathsf{BFP}$'nin ve eşitliğin aksiyomları için de doğrudur, çünkü bunlar açıktır. Demek ki teorem, aynı ispatla, bizim hesabımız için de geçerlidir.

*Son.* $A(\vec{x}, y)$, $\exists z \le s(\vec{x}, y) \, B(\vec{x}, y, z)$ olsun. Bir $w$ sayısı $y$ ve $z$'yi birlikte tutabilir: $C(\vec{x}, w)$, $r(w) \le s(\vec{x}, \ell(w)) \wedge B(\vec{x}, \ell(w), r(w))$ açık formülü olsun. O zaman $\mathsf{S}^1_2$, $\exists w \, C(\vec{x}, w)$'yi ispatlar ve bu formül $\Phi$'dedir. Demek ki onun, bütün formülleri $\Phi$'de olan bir türetimi vardır. $f$, $w$'yi buluyorsa $\ell(f(\vec{x}))$ istediğimiz $y$'dir.

## Tümevarım adımı

@eq:frag-witness-sequent içindeki gibi, türetimin her sekuenti $\forall u \, A_i(u)$ formüllerinden, $\exists v \, B_j(v)$ formüllerinden ve açık formüllerden oluşan bir $D$ kümesinden oluşur. Serbest değişkenler için $\vec{z}$, $\forall$'li her formül için bir $u_i$ sayısı olmak üzere bu sayılar için $\vec{u}$ yazarız.

::: lemma lem:barm-witnessing (Polinom zamanda tanıklar) {lean="none: Mathlib has no theories of bounded arithmetic and no free-cut elimination"}
$\mathsf{S}^1_2$'nin hesabında, bütün formülleri $\Phi$'de olan her türetim için $\mathsf{FP}$'de, aşağıdaki özelliği taşıyan $f_1, \dots, f_q$ fonksiyonları vardır. Bütün $\vec{z}$ ve $\vec{u}$ sayıları için şunlardan biri doğrudur: bir $A_i(u_i)$, bir $B_j(f_j(\vec{z}, \vec{u}))$ ya da $D$'nin bir formülü.
:::

::: proof
Türetimin yüksekliği üzerinde tümevarım kullanırız. Tümevarım kuralı dışındaki bütün kurallar için @lem:frag-witnessing lemmasının ispatındaki fonksiyonları alırız: $\exists$ için bir terim, $\forall$, $\wedge$ ve $\vee$ için bir testle birlikte öncüllerin fonksiyonları. $\exists v \, B$ üzerinde bir kesmede ilk öncül bir sayı hesaplar, ikincisi onu içeri alır. Bu fonksiyonlar öncekilerden bileşkeyle ve açık formüllerin testleriyle yapılır. @cor:barm-tools gereğince $\mathsf{FP}$'dedirler.

*Tümevarım kuralı.* Esas formül, $E(y, v)$, $v \le s(y) \wedge B(y, v)$ olmak üzere, $\exists v \, E(y, v)$ olsun. Öncül şudur:
$$ \Gamma, \;\; \forall v \, \neg E(\lfloor y / 2 \rfloor, v), \;\; \exists v \, E(y, v) . $$
Son formül için bir $g(y, v)$ fonksiyonu, $\Gamma$'daki $\exists v \, B_j$ formülleri için $g_j(y, v)$ fonksiyonları vardır. Burada $v$, ikinci formülün içeri aldığı sayıdır ve öbür argümanları yazmıyoruz. Sonuç $\Gamma, \forall v \, \neg E(0, v), \exists v \, E(t, v)$'dir. Şöyle tanımlayın:
$$ h(0, v) = v , \qquad h(y, v) = \min \bigl( g(y, h(\lfloor y / 2 \rfloor, v)), \; s(y) \bigr) \quad \text{şunlar için: } y > 0 . $$ {#eq:barm-witness-recursion}
Bu, gösterim üzerinde sınırlı bir özyinelemedir. Sınır, tümevarım formülünün $s$ sınırıdır. Demek ki $h$, $\mathsf{FP}$'dedir ve $\exists v \, E(t, v)$ formülü için $h(t, v)$'yi alırız.

Yan formüller için $t_u = \mathrm{top}(t, u)$, $t$'nin ilk $u$ basamağının oluşturduğu sayı olsun. Tümevarım $t_0 = 0, t_1, \dots, t_{|t|} = t$ sayılarından geçer. $m$, en az bir $g_i(t_{u + 1}, h(t_u, v))$ kendi $\exists v \, B_i$ formülünün tanığı olacak biçimdeki en küçük $u < |t|$, böyle bir $u$ yoksa $m = 0$ olsun. $f_j = g_j(t_{m + 1}, h(t_m, v))$ alın. $m$ için aramanın en çok $|t|$ adımı vardır, dolayısıyla @cor:barm-tools sonucunun 3. maddesi gereğince $f_j$ fonksiyonları $\mathsf{FP}$'dedir.

Şimdi bazı sayılar için, sonucun hiçbir formülünün bu fonksiyonlarla doğru olmadığını varsayalım. O zaman $\neg E(0, v)$ yanlıştır, dolayısıyla $E(0, v)$ doğrudur. Hiçbir yan formülün de $m$'de tanığı yoktur, dolayısıyla $m$'nin seçimi gereğince hiçbir $u < |t|$'de tanık yoktur. Bütün $u \le |t|$'ler için $E(t_u, h(t_u, v))$'nin doğru olduğunu tümevarımla gösteriyoruz. $u = 0$ için bunu biliyoruz. $u < |t|$ için doğru olsun. $t_{u + 1}$ sayısı $0$ değildir ve yarısı $t_u$'dur. $y = t_{u + 1}$ ile ve $v$ sayısı yerine $h(t_u, v)$ ile alınan öncülde, sonuncu dışındaki bütün formüller yanlıştır. Demek ki $g = g(t_{u + 1}, h(t_u, v))$ için $E(t_{u + 1}, g)$ doğrudur. Özellikle $g \le s(t_{u + 1})$'dir. Dolayısıyla kırpma hiçbir şey yapmaz, $h(t_{u + 1}, v) = g$'dir ve iddia $u + 1$ için doğrudur. $u = |t|$ için $E(t, h(t, v))$ elde ederiz. Bu bir çelişkidir.

Esas formül açıksa $h$'yi ve $v$ sayılarını atlayın.
:::

::: proof {of=thm:barm-witnessing}
$\exists w \, C(\vec{x}, w)$'nin, bütün formülleri $\Phi$'de olan türetimini alın. Lemma $\mathsf{FP}$'de, $C(\vec{x}, f(\vec{x}))$ bütün $\vec{x}$'ler için doğru olacak biçimde bir $f$ verir. Demek ki $A(\vec{x}, \ell(f(\vec{x})))$ doğrudur.
:::

@fig:barm-witness kuralları, fonksiyonları ve süreyi yan yana koyar. Bunu $\mathsf{I}\Sigma_1$ için olan ispatla karşılaştırın. Süreyi iki şey küçük tutar. Tümevarım formülünün bir *sınırı* vardır ve özyinelemenin ihtiyaç duyduğu budur. Tümevarımın da yalnızca $|t|$ *adımı* vardır. $\mathsf{T}^1_2$'nin kuralıyla $h$ fonksiyonu $t$ adım gerektirirdi, $m$ için arama da öyle. İspatımız $\mathsf{T}^1_2$ için $\mathsf{FP}$'de hiçbir fonksiyon vermez. Lemmanın ispatı yalnızca standart sayılardan söz eder: Bir teorinin $f$'nin doğru olduğunu ispatladığını iddia etmiyoruz.

::: figure fig:barm-witness {fig=f13-barm-witness width=1.0}
Bir ispattan bir programa. Solda bir türetimin üç kuralı, ortada her kuralın fonksiyonlarla ne yaptığı vardır. Sağda süre için bir sınır vardır.
:::

## İspatlardan iki program

::: example ex:barm-root-program (Karekök)
@ex:barm-square-root içindeki tümevarım formülü, $x$ ve $\lfloor x / 2 \rfloor$'nin kökleri olduğunu söyler. Bir tanık, $a$, $x$'in kökü, $b$ de $\lfloor x / 2 \rfloor$'nin kökü olmak üzere bir $(a, b)$ ikilisidir. $\lfloor x / 2 \rfloor$'den $x$'e giden adım, $b$'nin $\lfloor x / 4 \rfloor$'ün kökü olduğu bir $(a, b)$ ikilisi alır ve şunu verir:
$$ g(x, (a, b)) = \begin{cases} (2b + 1, \; a) & \text{eğer } (2b + 1)^2 \le x , \\ (2b, \; a) & \text{değilse.} \end{cases} $$
$x = 99$ için son üç ikili $(4, 3)$, $(7, 4)$ ve $(9, 7)$'dir. Bunlar 24, 49 ve 99'a aittir. Son adımda $b = 4$ ve $9^2 \le 99$'dur. Bu, ikili tabanda karekök için alışılmış hızlı algoritmadır ve onu bulmak zorunda kalmadık. $x = 99\,999$ için 17 adım alır. 0'dan başlayan bir arama 317 sayıyı test ederdi.
:::

::: example ex:barm-gcd (En büyük ortak bölen)
$\mathsf{S}^1_2$'de, $a \ge b$ olan herhangi iki sayının bir en büyük ortak böleni olduğunun bir ispatını istiyoruz. “Her ortak bölen $g$'yi böler” önermesinde bir evrensel niceleyici vardır. Bu yüzden daha çok tanık isteriz. Eğer
$$ a = p g , \quad b = p' g , \quad \text{ve} \quad q' a = q b + g \;\text{ ya da }\; q b = q' a + g , $$ {#eq:barm-gcd}
ise $g$, $a$'yı ve $b$'yi böler, $a$ ile $b$'nin her ortak böleni de $g$'yi böler. Bu, $g, p, p', q, q'$ değişkenlerinde açık bir formüldür.

Öklid algoritması bir $(r, s)$ ikilisinden $(s, \mathrm{rem}(r, s))$ ikilisine gider. $H(w)$ şunu söylesin: Aşağıdakileri sağlayan $r, s, p, q, p', q' \le a + b + 1$ sayıları vardır:
$$ a = p r + q s , \quad b = p' r + q' s , \quad | p q' - q p' | = 1 , \quad r \ge s , \quad r \cdot s \cdot 2^{|w|} \le a \cdot b . $$ {#eq:barm-gcd-invariant}
Altı sayıyı bir sayıda birleştirince bu bir $\Sigma^b_1$ formülüdür. $H(0)$; $r = a$, $s = b$, $p = q' = 1$, $q = p' = 0$ ile sağlanır. Adım için $s > 0$ ve $r' = \mathrm{rem}(r, s) < s$ olmak üzere $r = k s + r'$ olsun. O zaman $a = (p k + q) s + p r'$'dür ve $b$ için de aynısı geçerlidir. Üçüncü koşuldaki farkın yalnızca işareti değişir. $r \ge s + r' > 2 r'$ de $s \cdot r' \cdot 2 \le r \cdot s$'yi verir. Demek ki $H(\lfloor w / 2 \rfloor)$, $H(w)$'yi gerektirir. $s = 0$ ise sayıları olduğu gibi bırakın. $a + b + 1$ sınırı da sağlanır: $r > 0$ için $p \le a$ ve $p' \le b$'dir, $q$ ve $q'$ de $p$ ve $p'$'nün önceki değerleridir ya da 0 ve 1'dir.

Şimdi $w = a \cdot b$ alın. $2^{|w|} > a \cdot b$ olduğundan $r \cdot s = 0$, dolayısıyla $s = 0$'dır. O zaman @eq:barm-gcd, $g = r$ ile sağlanır. Tanık fonksiyonu, katsayılarıyla birlikte Öklid algoritmasıdır ve en çok $|a \cdot b| \le |a| + |b|$ adımı vardır. $a = 252$ ve $b = 198$ için ikililer $(252, 198)$, $(198, 54)$, $(54, 36)$, $(36, 18)$, $(18, 0)$'dır. Sınır 16 adımdır ve 4 adım yeter. Sonuç, $4 \cdot 252 = 5 \cdot 198 + 18$ ile $g = 18$'dir.
:::

İkinci örnekte adım sayısının sınırı, program hakkında fazladan bir akıl yürütme değildir. Tümevarım formülünün içindedir, çünkü o olmadan ispat $s = 0$'a ulaşmazdı.

::: check chk:barm-witnessing

1. @lem:barm-witnessing lemmasının ispatı, tümevarım formülünün bir $s(y)$ sınırı olduğunu nerede kullanır?
2. $\mathsf{S}^1_2$'nin $\forall x \, \exists y \, (x < y \wedge y \text{ bir asal sayıdır})$ cümlesini ispatladığını varsayalım. Bundan ne çıkardı? Burada “asal sayı”, @sec:barm-formulas kısmının sözünü ettiği test gereğince açık bir formüldür.
3. $x = 37$ için @ex:barm-root-program içindeki ikilileri hesaplayın.
:::
