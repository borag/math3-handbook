---
title: Martin aksiyomu
source: content/F9-forcing/09-martins-axiom/02-itma-axiom.md
source_hash: "47b4d131"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rasiowa-Sikorski lemması her kısmi sıralı küme ve sayılabilir çoklukta yoğun küme hakkındadır. Daha fazla yoğun küme istersek bunun bedelini kısmi sıralı kümeler üzerine bir koşulla ödememiz gerekir. İki küçük örnek bunu gösterir.

- $\mathbb{P} = \operatorname{Fn}(\omega, \omega_1)$ olsun. $\alpha < \omega_1$ için $D_\alpha$, $\alpha$'yı değer olarak alan koşulların kümesi olsun. $n \in \omega$ için $E_n$, $n$'de tanımlı olan koşulların kümesi olsun. Bu $\aleph_1$ yoğun kümenin hepsiyle kesişen bir filtre, $\omega$'dan $\omega_1$ üzerine örten bir fonksiyon verir. Böyle bir fonksiyon yoktur.
- $\mathbb{P} = \operatorname{Fn}(\omega, 2)$ olsun; bu, sayılabilir bir kısmi sıralı kümedir. $\mathbb{P}$'nin *bütün* yoğun kümeleriyle kesişen bir filtre, her $f: \omega \to 2$ fonksiyonundan, dolayısıyla $g$'den de farklı olan bir $g: \omega \to 2$ fonksiyonu verir. Böyle bir filtre yoktur.

Birinci örnekte kısmi sıralı kümenin sayılamaz bir antizinciri vardır. İkincisinde yoğun kümeler fazla çoktur. Aksiyom her ikisinden de kaçınır.

## Aksiyomun ifadesi

Kısım 9.2-9.4'te ne bir $M$ modeli ne de bir model üzerinde jenerik bir filtre vardır. ZFC içinde çalışırız ve gerektiğinde bir varsayım ekleriz.

::: definition def:itma-ma (Martin aksiyomu)
$\kappa$ sonsuz bir kardinal olsun. $\mathrm{MA}(\kappa)$ şu önermedir:

> $\mathbb{P}$, sayılabilir zincir koşulunu sağlayan bir zorlama kısmi sıralı kümesi ve $\mathcal{D}$, $\mathbb{P}$'nin en çok $\kappa$ yoğun alt kümesinden oluşan bir küme olsun. O zaman $\mathbb{P}$ üzerinde öyle bir $G$ filtresi vardır ki her $D \in \mathcal{D}$ için $G \cap D \ne \emptyset$ olur.

Her sonsuz $\kappa < 2^{\aleph_0}$ kardinali için $\mathrm{MA}(\kappa)$'nın doğru olduğunu söyleyen önermeye **Martin aksiyomu** (Martin's axiom) denir ve bu önerme $\mathrm{MA}$ ile gösterilir.
:::

Böyle bir filtreye $\mathcal{D}$-jenerik dendiğini hatırlayın (@def:fpos-generic). Analizde birçok yoğun açık kümenin içinde olan bir nokta istenir. Bu iki soru birbiriyle ilişkilidir ve Bölüm 4 bunları sayılabilir çoklukta küme için karşılaştırır.

::: proposition prop:itma-bounds (Aksiyomun kapsamı)
1. $\mathrm{MA}(\aleph_0)$, ccc'yi sağlamayan kısmi sıralı kümeler için bile doğrudur.
2. $\kappa < \lambda$ sonsuz kardinaller ise $\mathrm{MA}(\lambda)$, $\mathrm{MA}(\kappa)$'yı gerektirir.
3. $\mathrm{MA}(2^{\aleph_0})$ yanlıştır. Dolayısıyla $\mathrm{MA}(\kappa)$, $\kappa < 2^{\aleph_0}$ olmasını gerektirir.
4. CH, $\mathrm{MA}$'yı gerektirir.
:::

::: proof
*Madde 1*, @lem:fpos-rasiowa-sikorski ile aynıdır.

*Madde 2.* En çok $\kappa$ yoğun kümeden oluşan bir kümenin en çok $\lambda$ elemanı vardır.

*Madde 3.* $\mathbb{P} = \operatorname{Fn}(\omega, 2)$ olsun. Bu küme sayılabilirdir, dolayısıyla içindeki her antizincir sayılabilirdir. $n \in \omega$ için $E_n = \{p : n \in \operatorname{dom}(p)\}$ olsun. $f: \omega \to 2$ için $D_f$ şu küme olsun:
$$ D_f = \{p : p(n) \ne f(n) \text{ en az bir eleman için: } n \in \operatorname{dom}(p)\} . $$
Bu kümeler yoğundur: sonlu bir fonksiyon, tanımlı olmadığı bir yerde istediğimiz herhangi bir değerle genişletilebilir. Bunlardan $\aleph_0 + 2^{\aleph_0} = 2^{\aleph_0}$ tane vardır. Bir $G$ filtresinin hepsiyle kesiştiğini varsayalım. $G$'nin herhangi iki elemanının ortak bir genişlemesi vardır, dolayısıyla $g = \bigcup G$ bir fonksiyondur. $G$ her $E_n$ ile kesiştiği için $g$, $\omega$'nın tamamında tanımlıdır. $G$, $D_f$ ile kesiştiği için $g \ne f$ olur. Bu, her $f: \omega \to 2$ için, $f = g$ için de geçerlidir. Bu bir çelişkidir. $\kappa \ge 2^{\aleph_0}$ ise madde 2 gereğince $\mathrm{MA}(\kappa)$ yanlıştır.

*Madde 4.* $2^{\aleph_0} = \aleph_1$ ise $2^{\aleph_0}$'dan küçük olan yalnız bir sonsuz kardinal vardır, o da $\aleph_0$'dır. Dolayısıyla MA, madde 1'in kendisidir.
:::

Demek ki MA tek başına zayıftır: $\mathbf{L}$'de doğrudur. Yeni bir şey söyleyen aksiyom, “MA ile birlikte CH'nin değillemesi” ikilisidir. Bu ikili $\mathrm{MA}(\aleph_1)$'i gerektirir ve aşağıdaki sonuçların büyük bölümü yalnızca $\mathrm{MA}(\aleph_1)$'i kullanır. Tersine, $\mathrm{MA}(\aleph_1)$ madde 3 gereğince $2^{\aleph_0} > \aleph_1$ verir.

::: example ex:itma-atoms (Hiçbir şeyin olmadığı bir kısmi sıralı küme)
$\mathbb{P}$'nin bir *atomu*, yani genişlemeleri ikişer ikişer bağdaşan bir $a$ koşulu olsun. O zaman $G = \{p : p \text{ şununla bağdaşır: } a\}$ her yoğun kümeyle kesişir, çünkü her yoğun küme $a$'nın bir genişlemesini içerir. $G$ bir filtredir. $p, q \in G$ olsun, $p' \le p, a$ ve $q' \le q, a$ olsun. O zaman $p'$ ile $q'$ bağdaşır ve ortak bir $r$ genişlemesi $p$ ile $q$'nun altındadır ve $G$'nin içindedir. Böyle kısmi sıralı kümeler için MA'nın tamamı bir aksiyom olmadan doğrudur. Dolayısıyla aksiyom yalnızca atomu olmayan kısmi sıralı kümeler hakkında yeni bir şey söyler.
:::

## Küçük kısmi sıralı kümeler yeterlidir

ccc'yi sağlayan bir kısmi sıralı küme herhangi bir büyüklükte olabilir. Ama yalnızca $\kappa$ yoğun küme önemlidir ve bir yoğun küme her koşulun yalnızca bir genişlemesini ister. Dolayısıyla kısmi sıralı kümenin $\kappa$ büyüklüğündeki bir parçası, ihtiyacımız olan her şeyi içerir. Bu, Kısım 9.7'de önemli olacaktır: hepsini ele almak için fazla çok kısmi sıralı küme vardır, ama büyüklüğü $2^{\aleph_0}$'dan küçük olanlar fazla çok değildir.

::: lemma lem:itma-small (Küçük kısmi sıralı kümeler yeterlidir)
$\kappa$ sonsuz bir kardinal olsun. @def:itma-ma içindeki önermenin, ccc'yi ve $|\mathbb{P}| \le \kappa$ koşulunu sağlayan bütün $\mathbb{P}$ kısmi sıralı kümeleri için doğru olduğunu varsayalım. O zaman $\mathrm{MA}(\kappa)$ doğrudur.
:::

::: proof
$\mathbb{P}$ ccc'yi sağlasın ve $\mathcal{D}$, $\mathbb{P}$'nin en çok $\kappa$ yoğun alt kümesinden oluşan bir küme olsun. Her $D \in \mathcal{D}$ için $e_D(p) \le p$ koşulunu sağlayan bir $e_D: \mathbb{P} \to D$ fonksiyonu seçelim. Ayrıca öyle bir $c: \mathbb{P} \times \mathbb{P} \to \mathbb{P}$ fonksiyonu seçelim ki $p$ ile $q$ bağdaşıyorsa $c(p, q)$ bunların ortak bir genişlemesi olsun, bağdaşmıyorsa $c(p, q) = \mathbb{1}$ olsun.

*Adım 1: küçük bir kapalı parça.* $Q_0 = \{\mathbb{1}\}$ olsun. $Q_n$ verilmişse $Q_{n + 1}$; $Q_n$'den, $D \in \mathcal{D}$ ve $p, q \in Q_n$ olmak üzere bütün $e_D(p)$ ve bütün $c(p, q)$ koşullarından oluşsun. $\kappa \cdot \kappa = \kappa$ olduğu için tümevarımla $|Q_n| \le \kappa$ olur. $\mathbb{Q} = \bigcup_n Q_n$ olsun ve $\mathbb{P}$'nin sıralamasını taşısın. O zaman $|\mathbb{Q}| \le \kappa$ olur ve $\mathbb{Q}$, $c$ ve bütün $e_D$ fonksiyonları altında kapalıdır.

*Adım 2: $\mathbb{Q}$ ccc'yi sağlar.* $p, q \in \mathbb{Q}$, $\mathbb{P}$ içinde bağdaşsın. O zaman $c(p, q) \in \mathbb{Q}$ ortak bir genişlemedir, dolayısıyla $p$ ile $q$, $\mathbb{Q}$ içinde bağdaşır. Bu yüzden $\mathbb{Q}$ içindeki bir antizincir $\mathbb{P}$ içinde de bir antizincirdir ve sayılabilirdir.

*Adım 3: filtre.* $D \in \mathcal{D}$ için $D \cap \mathbb{Q}$ kümesi $\mathbb{Q}$ içinde yoğundur, çünkü her $p \in \mathbb{Q}$ için $e_D(p) \in D \cap \mathbb{Q}$ olur. Varsayım gereğince $\mathbb{Q}$ üzerinde her $D \cap \mathbb{Q}$ ile kesişen bir $H$ filtresi vardır. $G$ şu küme olsun:
$$ G = \{p \in \mathbb{P} : q \le p \text{ en az bir eleman için: } q \in H\} . $$
Bu küme yukarı doğru kapalıdır. $p, p' \in G$ ise ve $H$ içindeki $q$ ve $q'$ için $q \le p$ ve $q' \le p'$ ise $H$, $q$ ile $q'$'nün ortak bir genişlemesini içerir ve bu genişleme $p$ ile $p'$'nün altındadır. Dolayısıyla $G$, $\mathbb{P}$ üzerinde bir filtredir ve $H \subseteq G$ olması her $D \in \mathcal{D}$ için $G \cap D \ne \emptyset$ verir.
:::

Adım 2 için $c$ fonksiyonu gerekir. O olmadan, $\mathbb{Q}$'nun iki koşulunun bütün ortak genişlemeleri $\mathbb{Q}$'nun dışında kalabilir. O zaman $\mathbb{Q}$'nun, $\mathbb{P}$ içinde antizincir olmayan büyük bir antizinciri olabilirdi.

::: remark rem:itma-form (Aksiyom nasıl kullanılır)
MA ile yapılan her ispat aynı biçimdedir.

1. Bir nesne isteriz: bir açık küme, doğal sayılardan oluşan bir küme, bir ağacın bir dalı.
2. Bir koşul, nesnenin sonlu ya da küçük bir parçasını verir ve geri kalanı hakkında bir söz de içerebilir.
3. Kısmi sıralı kümenin ccc'yi sağladığını ispatlarız. Asıl iş buradadır.
4. Nesneden istenen her şey için bir yoğun küme buluruz. İsteklerin sayısı $2^{\aleph_0}$'dan küçüktür.
5. Filtre nesneyi verir.
:::

Üçüncü adımın da bir kalıbı vardır. Sonlu parçalar sayılabilir bir kümeden geliyorsa ve aynı sonlu parçaya sahip iki koşul bağdaşıyorsa, kısmi sıralı küme ccc'yi sağlar. Çünkü sayılamaz çoklukta koşul arasında ikisinin sonlu parçası aynıdır. O zaman sözler istediğimiz kadar büyük olabilir. Sonraki iki kısımdaki kısmi sıralı kümelerden ikisi bu türdendir.

::: pitfall
MA, bir model üzerindeki jenerik filtreler hakkında bir önerme değildir. $G$ filtresi, içinde çalıştığımız evrendeki bir kümedir. Verilen $\kappa$ yoğun kümeyle kesişir ve @prop:itma-bounds içindeki madde 3 gereğince, $\mathbb{P} = \operatorname{Fn}(\omega, 2)$ ise bütün yoğun kümelerle kesişemez.
:::

::: check chk:itma-axiom
1. $\neg \mathrm{MA}(2^{\aleph_0})$ ispatı, $G$'nin bir filtre olduğunu nerede kullanır?
2. $\mathrm{MA}(\aleph_5)$'i varsayın. $2^{\aleph_0}$ hakkında ne söyleyebilirsiniz?
3. @lem:itma-small ispatında $\mathbb{P}$ sayılabilir olsun. $\mathbb{Q}$ hakkında ne söyleyebilirsiniz?
4. Bir kısmi sıralı küme, $\mathbb{1}$'den ve onun altındaki, ikişer ikişer bağdaşmayan sayılamaz çoklukta koşuldan oluşuyor. Bütün yoğun kümelerle kesişen bir filtre var mıdır?
:::
