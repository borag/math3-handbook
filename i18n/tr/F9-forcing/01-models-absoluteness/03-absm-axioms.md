---
title: Geçişken bir sınıfta aksiyomlar
source: content/F9-forcing/01-models-absoluteness/03-absm-axioms.md
source_hash: "593b9f63"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Geçişken bir sınıf için her aksiyom, hangi kümelerin sınıfta olduğuna dair bir soruya dönüşür. Bu kısım bu soruların listesini verir ve onları $H(\kappa)$ kümeleri için cevaplar.

## Geçişkenliğin verdiği

Bir $M$ sınıfı, $x \in M$ ve $y \in x$ olması $y \in M$ olmasını gerektiriyorsa geçişkendir (kümeler için @def:zrel-transitive). Bu yüzden $x \in M$ olduğunda “her $z \in x$ için” sözü $M$'de ve $\mathbf{V}$'de aynı anlama gelir. Bu gözleme göre aşağıdaki önermeler, $M$'nin $x, y, z$ elemanları için, geçişken bir $M$ sınıfında $\mathbf{V}$'dekiyle aynı anlama gelir:

- $x \subseteq y$, yani $\forall z \in x\, (z \in y)$;
- $x = \emptyset$, yani $\forall z \in x\, (z \ne z)$;
- $z = \{x, y\}$ ile $y = \bigcup x$ ve $y = x \cup \{x\}$.

Kısım 1.4 bunu, bütün niceleyicileri $\exists z \in x$ ya da $\forall z \in x$ biçiminde olan her formül için ispatlar. O ispat bu kısmı kullanmaz.

::: proposition prop:absm-axiom-tests (Aksiyomlar için testler)
$M$ boş olmayan geçişken bir sınıf olsun.

1. Genişleme ve temel aksiyomları $M$'de doğrudur.
2. Ayırma aksiyomu $M$'de ancak ve ancak her $\varphi(x, \bar{p})$ formülü ve bütün $A, \bar{p} \in M$ için $\{x \in A : \varphi^M(x, \bar{p})\}$ kümesi $M$'de ise doğrudur. $M$'nin her elemanının her alt kümesinin $M$'de olması yeterlidir.
3. Çiftleme aksiyomu $M$'de ancak ve ancak bütün $a, b \in M$ için $a \in c$ ve $b \in c$ olan bir $c \in M$ varsa doğrudur.
4. Birleşim aksiyomu $M$'de ancak ve ancak her $A \in M$ için $\bigcup A \subseteq u$ olan bir $u \in M$ varsa doğrudur.
5. Kuvvet kümesi aksiyomu $M$'de ancak ve ancak her $A \in M$ için $\mathcal{P}(A) \cap M \subseteq p$ olan bir $p \in M$ varsa doğrudur.
6. Yerine koyma aksiyomu $M$'de ancak ve ancak her $\psi(x, y, \bar{p})$ formülü ve bütün $A, \bar{p} \in M$ için şu koşul sağlanıyorsa doğrudur. Her $x \in A$ için $\psi^M(x, y, \bar{p})$ olan tek bir $y \in M$ varsa, bir $B \in M$ bütün bu $y$'leri içerir.
7. $\omega \in M$ ise sonsuzluk aksiyomu $M$'de doğrudur. Sonsuzluk ve ayırma aksiyomları $M$'de doğruysa $\omega \in M$ olur.
8. Seçim aksiyomu $M$'de ancak ve ancak boş olmayan kümelerden oluşan her $A \in M$ kümesinin bir $f \in M$ seçim fonksiyonu varsa doğrudur.

Ayırma aksiyomu da $M$'de doğruysa, madde 3-5'teki kümeler kesin biçimleriyle alınabilir: koşullar $\{a, b\} \in M$, $\bigcup A \in M$ ve $\mathcal{P}(A) \cap M \in M$ olur.
:::

::: proof
*Madde 1.* $x, y \in M$ kümelerinin $M$'deki elemanları aynı olsun. $x$ ve $y$'nin bütün elemanları $M$'dedir, bu yüzden $x$ ve $y$ aynı elemanlara sahiptir ve $x = y$ olur. Temel aksiyomu için $x \in M$ boş olmayan bir küme olsun. $\mathbf{V}$'deki temel aksiyomu, $y \cap x = \emptyset$ olan bir $y \in x$ verir. O zaman $y \in M$ olur ve hem $y$'de hem $x$'te olan bir $z \in M$ yoktur.

*Madde 2-6.* Her aksiyomu görelileştirir ve sadeleştiririz. Madde 2 için görelileştirilmiş aksiyom, bütün $x \in M$ için şunu sağlayan bir $b \in M$ ister: $x \in b$ ancak ve ancak $x \in A$ ve $\varphi^M(x, \bar{p})$ ise doğrudur. $b \subseteq M$ ve $A \subseteq M$ olduğundan $b$ kümesi $\{x \in A : \varphi^M(x, \bar{p})\}$ kümesidir. Madde 3'te, $M$ üzerinde değişenler dışında niceleyici yoktur. Madde 4 için görelileştirilmiş aksiyom, şunu sağlayan bir $u \in M$ ister: bütün $y, x \in M$ için, $x \in y \in A$ ise $x \in u$ olur. $M$ geçişken olduğundan “$x, y \in M$”, $x \in y \in A$ olmasından çıkar. Madde 5 için aksiyom, $x \subseteq A$ olan her $x \in M$ kümesini içeren bir $p \in M$ ister. Madde 6, görelileştirilmiş aksiyomun kendisidir.

*Madde 7.* $\omega \in M$ ise her $n \in \omega$ da $M$'dedir. “$I$ tümevarımsaldır” önermesi, bir $e \in I$ elemanının boş olduğunu ve her $x \in I$ için bir $y \in I$ elemanının $x \cup \{x\}$ kümesine eşit olduğunu söyler. Bu yüzden $M$'de ve $\mathbf{V}$'de aynı anlama gelir ve $\omega$, $M$'de tümevarımsaldır. Tersine, $I \in M$ kümesi $M$'de tümevarımsal olsun. O zaman $I$ tümevarımsaldır ve $\omega \subseteq I$ olur. Doğal sayılar, $\in$ ile tam sıralanan ve boş olmayan her elemanı, boş değilse kendisi de, bir ardıl olan geçişken kümelerdir. Bu önermedeki bütün niceleyiciler kümenin elemanları üzerinde ya da bunların elemanları üzerinde değişir. Bu yüzden $M$'deki ayırma aksiyomu, $I$ kümesi için, $\omega \in M$ verir.

*Madde 8.* “$f$, $A$ için bir seçim fonksiyonudur” önermesi, $f$'deki ikililer, bunların koordinatları ve $A$'nın elemanları hakkında bir önermedir. $f$ ve $A$ kümeleri $M$'de olduğunda bunların hepsi $M$'dedir, bu yüzden önerme $M$'de aynı anlama gelir.

Önermenin son cümlesi madde 2'den çıkar: $\{a, b\}$ kümesi $c$'den, $\bigcup A$ kümesi $u$'dan, $\mathcal{P}(A) \cap M$ kümesi de $p$'den ayrılır.
:::

İspat, $\mathbf{V}$'deki temel aksiyomunu iki kez kullanır: madde 1'de aksiyomun kendisi için ve madde 7'de. Madde 7'de bu aksiyom, $\in$ ile verilen bir tam sıralamayı iyi sıralama yapar. Kuvvet kümesi aksiyomu için $M$'ye, $A$'nın yalnızca *$M$'de bulunan* alt kümeleri gerekir.

::: example ex:absm-v4-tests ($V_4$ içinde aksiyomlar)
$V_4$ kümesinin 16 elemanı vardır, bunlar $V_3$'ün alt kümeleridir ve $V_4$ geçişkendir.

- Ayırma aksiyomu doğrudur: $V_3$'ün bir alt kümesinin alt kümesi, $V_3$'ün bir alt kümesidir.
- Çiftleme aksiyomu yanlıştır. $a \in c \in V_4$ ise $a \in V_3$ olur. Bu yüzden $a = V_3$ için hiçbir $c \in V_4$, $a$'yı içermez.
- Birleşim aksiyomu doğrudur: $A \in V_4$ için $\bigcup A \subseteq V_2$ olur ve $u = V_2$ kümesi $V_4$'tedir.
- Kuvvet kümesi aksiyomu yanlıştır: $A = V_3$ kümesinin 16 alt kümesinin hepsi $V_4$'tedir ve $V_4$'ün hiçbir elemanının 16 elemanı yoktur.
- Yerine koyma aksiyomu yanlıştır. $A = 1 = \{0\}$ olsun ve $\psi(x, y)$, $p = V_3$ parametresiyle $y = p$ formülü olsun. $B$ kümesi $V_3$'ü içermelidir ve $V_4$'ün hiçbir elemanı onu içermez.
- Sonsuzluk aksiyomu yanlıştır.
- Seçim aksiyomu yanlıştır. $A = \{\{1\}\}$ kümesi $V_4$'tedir ve seçim fonksiyonu $\{(\{1\}, 1)\}$ kümesidir. $(\{1\}, 1)$ ikilisinin rankı 4'tür, bu yüzden ikilinin kendisi bile $V_4$'te değildir.

Seçim aksiyomunun başka bir biçimi, ayrık ve boş olmayan kümelerden oluşan bir ailenin her üyesiyle tek bir ortak elemanı olan bir küme ister. Bu biçim $V_4$'te doğrudur, çünkü böyle bir küme $\bigcup A$'nın içinde bulunabilir. İki biçimin denk olduğunun ispatı sıralı ikililer gerektirir ve $V_4$'te bunlardan çok az vardır.
:::

@fig:absm-axiom-table beş küme için cevapları bir araya getirir. $V_\omega$, $V_{\omega + \omega}$ ve $V_\kappa$ sütunları F3'tedir: @thm:zfc-hf-model, @prop:cum-zermelo-model ve @thm:cum-inaccessible-model. $H(\omega_1)$ sütunu bir sonraki konudur.

::: figure fig:absm-axiom-table {fig=f9-absm-axiom-table width=0.95}
Beş geçişken kümede ZFC aksiyomları. Dolu bir disk aksiyomun kümede doğru olduğunu, boş bir kare ise yanlış olduğunu gösterir. Son sütunda $\kappa$ erişilemez bir kardinaldir.
:::

## $\kappa$'dan az kümeyle kurulan kümeler

$V_\alpha$ aşamaları bir kümenin rankını sınırlar. Bir kümeyi kurmak için kaç kümeye ihtiyacımız olduğunu da sınırlayabiliriz: $\operatorname{TC}(x)$ geçişken kapanışı, $x$'in elemanlarının, onların elemanlarının ve böyle devam ederek elde edilenlerin kümesidir (@def:cum-transitive-closure).

::: definition def:absm-h-kappa (Kalıtsal kardinalite)
Bir $x$ kümesinin **kalıtsal kardinalite**si (hereditary cardinality) $|{\operatorname{TC}(x)}|$ kardinalidir. Sonsuz bir $\kappa$ kardinali için şöyle tanımlayalım:
$$ H(\kappa) = \{x : |{\operatorname{TC}(x)}| < \kappa\} . $$ {#eq:absm-h-kappa}
$H(\omega_1)$'in elemanlarına *kalıtsal sayılabilir* kümeler denir.
:::

Örneğin $\operatorname{TC}(\{\omega_1\}) = \{\omega_1\} \cup \omega_1$ olur. Yani $\{\omega_1\}$ kümesinin tek bir elemanı vardır ve kalıtsal kardinalitesi $\aleph_1$'dir. Bu küme $H(\omega_1)$'de değildir. $\omega$'nın her alt kümesi $H(\omega_1)$'dedir, her sayılabilir ordinal de öyledir. $\kappa = \omega$ için yeni bir şey elde etmeyiz: $H(\omega) = V_\omega$ (@exr:absm-h-omega).

::: lemma lem:absm-h-kappa ($H(\kappa)$'nın özellikleri)
$\kappa$ sonsuz bir kardinal olsun.

1. $H(\kappa) \subseteq V_\kappa$ olur. Özel olarak $H(\kappa)$ bir kümedir.
2. $H(\kappa)$ geçişkendir, elemanlarının her birinin her alt kümesini içerir ve $H(\kappa) \cap \mathbf{Ord} = \kappa$ olur.
3. $\kappa$ düzenli ise, $x \in H(\kappa)$ ancak ve ancak $x \subseteq H(\kappa)$ ve $|x| < \kappa$ ise doğrudur.
:::

::: proof
*Madde 1.* Önce her $x$ kümesi ve her $\beta < \operatorname{rank}(x)$ için bir $y \in \operatorname{TC}(x)$ kümesinin rankının $\beta$ olduğunu gösterelim. $\in$-tümevarımını kullanırız (@thm:cum-epsilon-induction). $\beta < \operatorname{rank}(x) = \sup\{\operatorname{rank}(y) + 1 : y \in x\}$ olsun. Bir $y \in x$ için $\beta \le \operatorname{rank}(y)$ olur. $\beta = \operatorname{rank}(y)$ ise $y$, istediğimiz kümedir. $\beta < \operatorname{rank}(y)$ ise tümevarım hipotezi istediğimiz kümeyi $\operatorname{TC}(y) \subseteq \operatorname{TC}(x)$ içinde verir. Demek ki rank, $\operatorname{TC}(x)$'in bir alt kümesini $\operatorname{rank}(x)$ ordinali üzerine örten olarak gönderir ve $|\operatorname{rank}(x)| \le |{\operatorname{TC}(x)}|$ olur. $x \in H(\kappa)$ ise $|\operatorname{rank}(x)| < \kappa$ olur, bu yüzden $\operatorname{rank}(x) < \kappa$ ve $x \in V_\kappa$ olur.

*Madde 2.* $y \in x$ ya da $y \subseteq x$ ise $\operatorname{TC}(y) \subseteq \operatorname{TC}(x)$ olur. Bu, ilk iki iddiayı verir. Bir ordinal için $\operatorname{TC}(\alpha) = \alpha$ olur ve $|\alpha| < \kappa$ ancak ve ancak $\alpha < \kappa$ ise doğrudur.

*Madde 3.* $x \in H(\kappa)$ ise madde 2 gereğince $x \subseteq H(\kappa)$ olur ve $|x| \le |{\operatorname{TC}(x)}| < \kappa$ olur. Tersine, $x \subseteq H(\kappa)$ ve $|x| < \kappa$ olsun. $\operatorname{TC}(x) = x \cup \bigcup_{y \in x} \operatorname{TC}(y)$ eşitliği vardır. $y \in x$ için $|{\operatorname{TC}(y)}|$ kardinalleri, $\kappa$'nın altında olan ve sayısı $\kappa$'dan az olan ordinallerdir. $\kappa$ düzenli olduğundan bunlar bir $\mu < \kappa$ kardinaliyle sınırlıdır (@lem:cof-bounded); $\kappa = \omega$ için bir doğal sayı alın. O zaman @thm:crd-union-bound gereğince $|{\operatorname{TC}(x)}| \le |x| + |x| \cdot \mu < \kappa$ olur.
:::

::: theorem thm:absm-h-kappa ($H(\kappa)$ modeli)
$\kappa$ düzenli ve sayılamaz bir kardinal olsun. O zaman kuvvet kümesi aksiyomu dışında ZFC'nin her aksiyomu $H(\kappa)$'da doğrudur.
:::

::: proof
$H(\kappa)$ yerine $H$ yazalım. $H$ boş olmayan geçişken bir kümedir, bu yüzden @prop:absm-axiom-tests önermesini @lem:absm-h-kappa ile birlikte kullanabiliriz.

*Genişleme ve temel aksiyomları* önermenin 1. maddesidir. *Ayırma aksiyomu* doğrudur, çünkü $H$, elemanlarının her birinin her alt kümesini içerir. *Çiftleme:* $a, b \in H$ için $\{a, b\}$ kümesi $H$'nin en çok iki elemanlı bir alt kümesidir, bu yüzden $H$'dedir. *Birleşim:* $A \in H$ ise $\operatorname{TC}(\bigcup A) \subseteq \operatorname{TC}(A)$ olur, bu yüzden $\bigcup A \in H$ olur. *Sonsuzluk:* $\operatorname{TC}(\omega) = \omega$ sayılabilirdir ve $\kappa$ sayılamazdır, bu yüzden $\omega \in H$ olur.

*Yerine koyma.* $A \in H$ olsun ve $\psi^H$, her $x \in A$ elemanını bir $F(x) \in H$ kümesine gönderen bir fonksiyon tanımlasın. $\mathbf{V}$'deki yerine koyma aksiyomu gereğince $B = \{F(x) : x \in A\}$ kümesi vardır. Bu küme $H$'nin bir alt kümesidir ve $|B| \le |A| < \kappa$ olur. Lemmanın 3. maddesi gereğince $B \in H$ olur.

*Seçim.* $A \in H$, boş olmayan kümelerden oluşan bir küme olsun. $\mathbf{V}$'deki seçim aksiyomu gereğince $A$ için bir $f$ seçim fonksiyonu vardır. Bu, $X \in A$ ve $f(X) \in X$ olmak üzere $(X, f(X))$ ikililerinden oluşan bir kümedir. Her iki koordinat da $H$'dedir, bu yüzden iki kez kullanılan çiftleme adımı gereğince her ikili $H$'dedir. Ayrıca $|f| = |A| < \kappa$ olur. Demek ki $f \in H$ olur.
:::

İspat; çiftleme, yerine koyma ve seçim için lemmanın 3. maddesini, dolayısıyla $\kappa$'nın düzenli olduğunu kullanır. Bir sonraki örneğin gösterdiği gibi, buna yalnızca yerine koyma aksiyomunun ihtiyacı vardır. $H(\kappa)$ bir küme olduğundan ZFC, “$(H(\kappa), \in)$, kuvvet kümesi aksiyomu olmadan ZFC'nin bir modelidir” cümlesini tek bir cümle olarak ispatlar.

::: example ex:absm-h-singular (Tekil bir kardinal)
$\kappa = \aleph_\omega$ olsun; bunun kofinalitesi $\omega$'dır. Lemmanın 1. ve 2. maddeleri yine geçerlidir. $\{\omega_n : n \in \omega\}$ kümesi $H(\aleph_\omega)$'nın sayılabilir bir alt kümesidir. Geçişken kapanışı her $\omega_n$'yi alt küme olarak içerir, bu yüzden büyüklüğü $\aleph_\omega$'dır ve küme $H(\aleph_\omega)$'da değildir. Ama $n \mapsto \omega_n$ fonksiyonu $H(\aleph_\omega)$'da tanımlanabilir, çünkü bu küme $\aleph_\omega$'nın altındaki ordinaller arasındaki her birebir örten fonksiyonu içerir ve bu yüzden doğru kardinallere sahiptir. Demek ki yerine koyma aksiyomu $H(\aleph_\omega)$'da yanlıştır. Belki kuvvet kümesi aksiyomu dışında, öbür aksiyomlar doğrudur. Çiftleme ve seçim için $\operatorname{TC}(\{a, b\})$ ve $\operatorname{TC}(f)$ kümelerinin elemanlarını sayın.
:::

## Kuvvet kümesi aksiyomu ne zaman doğrudur

$H(\omega_1)$'de kuvvet kümesi aksiyomu yanlıştır. $\omega$'nın her alt kümesi kalıtsal sayılabilirdir, bu yüzden $\mathcal{P}(\omega) \subseteq H(\omega_1)$ olur. $\mathcal{P}(\omega) \subseteq p$ olan bir $p \in H(\omega_1)$ kümesi sayılabilir olurdu, oysa $\mathcal{P}(\omega)$ sayılabilir değildir.

::: proposition prop:absm-h-kappa-power ($H(\kappa)$ içinde kuvvet kümesi)
$\kappa$ düzenli ve sayılamaz bir kardinal olsun. Kuvvet kümesi aksiyomu $H(\kappa)$'da ancak ve ancak $\kappa$ erişilemez ise doğrudur. Bu durumda $H(\kappa) = V_\kappa$ olur. Demek ki $H(\kappa)$ ancak ve ancak $\kappa$ erişilemez ise ZFC'nin bir modelidir.
:::

::: proof
Aksiyom $H(\kappa)$'da doğru olsun ve $\mu < \kappa$ bir kardinal olsun. O zaman $\mu \in H(\kappa)$ olur ve $\mu$'nün bütün alt kümeleri $H(\kappa)$'dadır. Bu yüzden $\mathcal{P}(\mu) \subseteq p$ olan bir $p \in H(\kappa)$ vardır ve $2^\mu \le |p| < \kappa$ olur. Demek ki $\kappa$ güçlü limittir ve erişilemezdir (@def:cum-inaccessible).

Tersine, $\kappa$ erişilemez olsun ve $A \in H(\kappa)$ olsun. $A$'nın her alt kümesi $H(\kappa)$'dadır ve bunların sayısı $2^{|A|} < \kappa$'dır. Bu yüzden @lem:absm-h-kappa içindeki madde 3 gereğince $\mathcal{P}(A) \in H(\kappa)$ olur.

Geriye, erişilemez bir $\kappa$ için $V_\kappa \subseteq H(\kappa)$ olduğunu göstermek kalır. $x \in V_\kappa$ ise en az bir $\alpha < \kappa$ için $x \in V_\alpha$ olur ve $V_\alpha$ geçişken olduğundan $\operatorname{TC}(x) \subseteq V_\alpha$ olur. F3'te @thm:cum-inaccessible-model teoreminden önceki metin $|V_\alpha| < \kappa$ olduğunu gösterir. Demek ki $x \in H(\kappa)$ olur.
:::

Tekil $\kappa$ için son cümle yanlış olabilir. Bir $V_\alpha$ aşaması ZFC'nin bir modeliyse, böyle $\alpha$'ların en küçüğü kofinalitesi $\omega$ olan bir $\kappa$ kardinalidir (@exr:absm-least-model) ve her $\beta < \kappa$ için $|V_\beta| < \kappa$ olduğundan $H(\kappa) = V_\kappa$ olur.

::: check chk:absm-axioms
1. $M = \{0, 1, 2, \dots\} = \omega$ olsun. Çiftleme, birleşim ve ayırma aksiyomlarından hangileri $M$'de doğrudur?
2. $\mathbb{R}$, $H(\omega_1)$'de midir? Rasyonel sayıların bir kesimi olarak her gerçek sayı $H(\omega_1)$'de midir?
3. Hangi aksiyom $H(\omega_1)$'de doğru, $V_{\omega + \omega}$'da yanlıştır? Bunu gösteren bir küme verin.
:::
