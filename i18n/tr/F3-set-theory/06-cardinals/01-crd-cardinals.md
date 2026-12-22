---
title: Başlangıç ordinalleri ve kardinaller
source: content/F3-set-theory/06-cardinals/01-crd-cardinals.md
source_hash: "afaa2d80"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, Bölüm 10, kümelerin büyüklüklerini adlandırmadan karşılaştırır. Aralarında bir birebir örten fonksiyon bulunan iki küme eşgüçlüdür (@def:equinumerous) ve $A$ kümesi $B$ içine birebir gönderilebiliyorsa $A \preceq B$ yazılır (@def:card-at-most). Bu kısım, eşgüçlü ve iyi sıralanabilir kümelerin her sınıfından bir küme seçer. Bu küme bir ordinaldir ve sınıfın kardinali olarak adlandırılır.

## F1'de ispatlananlar

F1'in üç olgusu, ispatları verilen fonksiyonlardan fonksiyon kurduğu için ZF'ye değişmeden geçer.

1. Eşgüçlülük yansıyan, simetrik ve geçişkendir.
2. $A \preceq B$ ve $B \preceq A$ ise $A$ ile $B$ eşgüçlüdür. Bu, Schröder-Bernstein teoremidir, @thm:schroeder-bernstein.
3. Hiçbir küme kuvvet kümesiyle eşgüçlü değildir ve $A \preceq \mathcal{P}(A)$ olur. Dolayısıyla $A \prec \mathcal{P}(A)$. Bu, Cantor teoremidir, @thm:cantor-power-set.

$A \approx B$ bağıntısı bir küme üzerinde bir bağıntı değildir, çünkü boş olmayan eşgüçlü kümelerin her sınıfı bir öz sınıftır. Bir büyüklüğe ad vermek için her sınıftan bir küme isteriz. Bölüm 3'teki ordinaller, iyi sıralaması olan her küme için bunu sağlar.

## Başlangıç ordinalleri

Her sonsuz ordinal, kendinden büyük birçok ordinalle eşgüçlüdür. $\omega$'yı $0$'a ve her $n < \omega$ için $n$'yi $n + 1$'e gönderen fonksiyon, $\omega + 1$'den $\omega$'ya birebir örten bir fonksiyondur. Aynı biçimde $\omega \cdot 2$ ve $\omega^2$ sayılabilirdir. İstediğimiz ordinaller, kendilerinden küçük hiçbir ordinalle eşgüçlü olmayanlardır.

::: definition def:crd-initial-ordinal (Başlangıç ordinali)
Hiçbir $\alpha < \kappa$ ordinali $\kappa$ ile eşgüçlü değilse $\kappa$ ordinaline **başlangıç ordinali** (initial ordinal) denir.
:::

::: lean def:crd-initial-ordinal
:::

Her $n$ doğal sayısı bir başlangıç ordinalidir, çünkü F1'deki güvercin yuvası ilkesine göre sonlu bir küme, hiçbir öz alt kümesiyle eşgüçlü değildir. $\omega$ ordinali bir başlangıç ordinalidir, çünkü her $n < \omega$ sonludur ve $\omega$ sonlu değildir. $\omega + 1$ ordinali, yukarıdaki birebir örten fonksiyon nedeniyle başlangıç ordinali değildir.

::: proposition prop:crd-initial-limit (Sonsuz başlangıç ordinalleri limittir)
Her sonsuz başlangıç ordinali bir limit ordinaldir.
:::

::: proof
$\alpha$ sonsuz bir ordinal olsun. O zaman $\omega \subseteq \alpha$ olur. $\alpha + 1$ üzerinde $f(\alpha) = 0$, her $n < \omega$ için $f(n) = n + 1$ ve $\omega \le \beta < \alpha$ için $f(\beta) = \beta$ ile tanımlanan $f$ fonksiyonu, $\alpha + 1$'den $\alpha$'ya birebir örtendir. Demek ki ardıl $\alpha + 1$, kendinden küçük $\alpha$ ordinaliyle eşgüçlüdür ve başlangıç ordinali değildir. Sonsuz bir ordinal $0$ değildir, bu yüzden @prop:wo-three-kinds gereğince sonsuz bir başlangıç ordinali limittir.
:::

::: lean prop:crd-initial-limit
:::

Karşıtı doğru değildir: $\omega \cdot 2$ bir limit ordinaldir ve sayılabilirdir.

## Bir kümenin kardinali

::: proposition prop:crd-unique-initial (Her büyüklük için bir başlangıç ordinali)
$A$, iyi sıralaması olan bir küme olsun. O zaman $A$ ile eşgüçlü olan tek bir başlangıç ordinali vardır. Bu ordinal, $A$ ile eşgüçlü olan en küçük ordinaldir.
:::

::: proof
$A$ üzerindeki bir iyi sıralamanın, @thm:wo-ordinal-type gereğince bir sıra tipi $\alpha$ vardır ve izomorfizma $A$'dan $\alpha$'ya birebir örten bir fonksiyondur. Yani $A$ ile eşgüçlü ordinallerin sınıfı boş değildir ve ordinaller iyi sıralı olduğu için bir en küçük elemanı $\kappa$ vardır. $\beta < \kappa$ ordinali $\kappa$ ile eşgüçlü olsaydı $A$ ile de eşgüçlü olurdu ve bu, $\kappa$'nın seçimine aykırı olurdu. Dolayısıyla $\kappa$ bir başlangıç ordinalidir.

$A$ ile eşgüçlü iki başlangıç ordinali $\kappa < \kappa'$ olsun. O zaman $\kappa$ ile $\kappa'$ eşgüçlüdür ve $\kappa'$ başlangıç ordinali değildir. Bu yüzden yalnızca bir tane vardır.
:::

::: lean prop:crd-unique-initial
:::

::: definition def:crd-cardinal (Kardinal)
**Kardinal sayı** (cardinal number) ya da kısaca kardinal, bir başlangıç ordinalidir. İyi sıralaması olan bir $A$ kümesi için $A$'nın kardinali, $|A|$ ile gösterilir ve $A$ ile eşgüçlü olan en küçük ordinaldir.
:::

::: lean def:crd-cardinal
:::

Seçimsiz ZF'de bazı kümelerin iyi sıralaması olmayabilir ve o zaman $|A|$ bizim anlamımızda bir anlam taşımaz. Bölüm 7, seçim aksiyomunun her kümeye bir iyi sıralama verdiğini ispatlar. @sec:crd-exponentiation kısmından itibaren seçim aksiyomunu kullanırız, böylece her kümenin bir kardinali olur. O zamana kadar kardinali olan her küme, adlandırabildiğimiz bir iyi sıralaması olan kümedir.

Sonlu kümeler için $|A|$, F1'deki eleman sayısıdır; çünkü ancak ve ancak $A$, $n = \{0, 1, \dots, n - 1\}$ ile eşgüçlüyse $|A| = n$ olur. Bir kardinal olarak $\omega$, $\aleph_0$ diye yazılır ve her sayılabilir sonsuz kümenin büyüklüğüdür. Bu bölümde $\kappa$, $\lambda$ ve $\mu$ kardinalleri gösterir. Bir kardinal sonsuz olduğunda $\kappa$ ve $\aleph_\alpha$, $\omega_\alpha$ ile aynı kümeyi adlandırır ve harf seçimi ona nasıl baktığımızı söyler.

::: proposition prop:crd-compare (Kardinaller büyüklükleri karşılaştırır)
$A$ ve $B$ iyi sıralaması olan kümeler olsun.

1. Ancak ve ancak $A$ ile $B$ eşgüçlüyse $|A| = |B|$ olur.
2. Ancak ve ancak $A \preceq B$ ise $|A| \le |B|$ olur.
3. Böyle herhangi iki küme için $A \preceq B$ ya da $B \preceq A$ olur.
:::

::: proof
1. $A \approx B$ ise $|A|$ ve $|B|$, $A$ ile eşgüçlü başlangıç ordinalleridir ve @prop:crd-unique-initial gereğince eşittirler. $|A| = |B|$ ise $A \approx |A| = |B| \approx B$ olur.

2. $|A| \le |B|$ ise $|A| \subseteq |B|$ olur ve $A \approx |A| \subseteq |B| \approx B$ bağıntısı $A$'dan $B$'ye birebir bir fonksiyon verir. $A \preceq B$ olsun ve $|B| < |A|$ olduğunu varsayalım. O zaman $|B| \subseteq |A|$, yani $|B| \preceq |A|$ olur. Ayrıca $A \preceq B$ olduğundan $|A| \preceq |B|$ olur. @thm:schroeder-bernstein gereğince $|A|$, kendinden küçük $|B|$ ordinaliyle eşgüçlüdür ve başlangıç ordinali değildir. Bu yanlıştır, dolayısıyla $|A| \le |B|$ olur.

3. @thm:wo-comparison gereğince herhangi iki ordinal karşılaştırılabilir, yani $|A| \le |B|$ ya da $|B| \le |A|$ olur. İspatı madde 2 tamamlar.
:::

::: lean prop:crd-compare
:::

Madde 3 iyi sıralamalara ihtiyaç duyar. İyi sıralamalar olmadan, herhangi iki kümenin karşılaştırılabilmesi seçim aksiyomuna denktir. Hartogs bunu 1915'te, sonraki kısmın teoremiyle ispatladı. F1 bunu @rem:card-axiom-of-choice notunda belirtmişti.

::: pitfall
$\omega + 1$ ordinali ile $|\omega + 1|$ kardinali farklı kümelerdir. $\omega + 1$ ordinali $\omega \cup \{\omega\}$ kümesidir, $|\omega + 1| = \omega = \aleph_0$ ise başka bir kümedir. Bir ordinal ancak başlangıç ordinali olduğunda bir kardinaldir ve sonsuz ordinallerin çoğu başlangıç ordinali değildir.
:::

::: check chk:crd-cardinals
1. Şu ordinallerden hangileri kardinaldir: $7$, $\omega$, $\omega + 7$, $\omega \cdot 2$, $\omega^\omega$?
2. $|\omega^2 + 3|$ ve $|\{0, 2, 4, 6\}|$ değerlerini verin.
3. $\omega \cdot 2$'den $\omega$'ya birebir örten bir fonksiyon yazın.
:::
