---
title: "Levi probleminin çözümü"
source: content/N15-several-complex-variables/06-levi-problem/03-lvpb-theorem.md
source_hash: "573ec587"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bütün parçalar elimizde ve teorem birkaç satırda çıkıyor. Üç koşul farklı şeylerden söz eder. Birincisi fonksiyonların genişlemesi, ikincisi kompakt kümeler ve örtüleri, üçüncüsü ise gerçek fonksiyonlar üzerinedir.

::: theorem thm:lvpb-levi (Levi probleminin çözümü) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun. Şu ifadeler denktir.

1. $\Omega$ bir holomorfluk bölgesidir.
2. $\Omega$ holomorf dışbükeydir.
3. $\Omega$ sözde dışbükeydir.

Şimdi $\Omega \subsetneq \mathbb{C}^n$, sınırlı olsun ya da olmasın, sınırı $C^2$ sınıfından olan bir açık küme olsun. O zaman bu ifadeler Levi koşuluna da denktir: her $p \in \partial\Omega$ için ve sınırın $p$ yakınındaki bir (dolayısıyla her) $\rho$ tanımlayıcı fonksiyonu için @eq:plsh-levi-condition eşitsizliği geçerlidir.
:::

::: proof
*(1) ve (2)*, @thm:dhol-cartan-thullen gereğince denktir.

*(1), (3)'ü gerektirir;* bu, @thm:plsh-holomorphy teoremidir.

*(3), (2)'yi gerektirir.* $\Omega$ sözde dışbükey ve $K \subset \Omega$ kompakt olsun. @cor:lvpb-hulls gereğince $\hat K_\Omega = \hat K_\Omega^{\mathrm{psh}}$'dir ve bu örtü @cor:plsh-hull gereğince kompakttır. Demek ki @def:dhol-hull gereğince $\Omega$ holomorf dışbükeydir.

*Levi koşulu*, @thm:plsh-levi gereğince (3)'e denktir.
:::

Üç ifade $\mathbb{C}^n$ için ve boş küme için doğrudur. $\Omega$ kümesinin bağlantılı olması gerekmez. @prop:plsh-operations önermesinin 1. maddesi gereğince $\Omega$'nın üç özelliği taşıması, ancak ve ancak bileşenlerinin her biri onları taşıyorsa sağlanır.

Bu bölümün başındaki @fig:lvpb-implications içinde artık her adımı izleyebiliriz. Üstteki oklar Bölüm 3'tendir ve kuvvet serilerine dayanır. Aşağıya, sözde dışbükeyliğe inen ok maksimum ilkesini kullanır. Yukarı çıkan kalın ok zor olandır ve gerçek verilerden holomorf fonksiyonlar üretmemizi gerektiren tek ok odur.

## Teorem ne verir?

(3) ifadesini test etmek kolaydır, (1) ifadesi ise çok bilgi içerir. @thm:dhol-cartan-thullen teoreminin (5) ifadesi gereğince varlık bölgesi $\Omega$ olan bir $f \in \mathcal{O}(\Omega)$ fonksiyonu vardır. Demek ki bir fonksiyon sınırın tamamında durur. (4) ifadesi gereğince, sınıra giden her dizi için, o dizi üzerinde sınırlı olmayan bir fonksiyon vardır. Bütün bunlar ikinci türevler için eşitsizliklerden çıkar.

::: example ex:lvpb-hartogs (Formülü olmayan bir bölge)
$v(z) = \lvert z \rvert + \lvert z - 1 \rvert$ ve
$$ \Omega = \bigl\{ (z, w) \in \mathbb{C}^2 : \lvert w \rvert < e^{-\lvert z \rvert - \lvert z - 1 \rvert} \bigr\} . $$ {#eq:lvpb-hartogs}
$v$ fonksiyonu $\mathbb{C}$ üzerinde alt harmoniktir, dolayısıyla @prop:plsh-hartogs-domain gereğince $\Omega$ sözde dışbükeydir. Teorem gereğince bir holomorfluk bölgesidir. Bölüm 3'ün ölçütleri bunu hemen vermez. $\Omega$ kümesi bir Reinhardt bölgesi değildir, çünkü $v(1) = 1$ ve $v(-1) = 3$'tür. Dışbükey değildir: $(0, e^{-1})$ yakınında ve $(3, e^{-5})$ yakınında noktalar içerir, ama $z = \frac32$'de orta noktanın $\lvert w \rvert$ değeri yaklaşık $0.187$'dir, $e^{-2} \approx 0.135$ ise daha küçüktür.

Şimdi $v$ yerine $-v$ koyalım. Bu fonksiyon alt harmonik değildir, çünkü birim çember üzerindeki ortalaması, 0'daki $-1$ değerinden küçüktür. Demek ki $\lvert w \rvert < e^{v(z)}$ bölgesi sözde dışbükey değildir. Teorem gereğince, @def:dhol-domain tanımındaki gibi, bütün holomorf fonksiyonların genişlediği $V$ ve $W$ vardır.
:::

::: example ex:lvpb-weak (Zayıf sınır noktaları)
@ex:plsh-ellipsoid içindeki $E = \{ \lvert z \rvert^2 + \lvert w \rvert^4 < 1 \}$ elipsoidi sözde dışbükeydir ve zayıf noktaları $(e^{i\theta}, 0)$'dır. Demek ki $\mathcal{O}(E)$'deki bir fonksiyon orada durur. Burada böyle bir fonksiyonu yazabiliriz. $E$ üzerinde $\lvert z \rvert < 1$'dir, dolayısıyla $f(z, w) = 1/(1 - z e^{-i\theta})$ holomorftur ve $(e^{i\theta}, 0)$ yakınında sınırlı değildir. $z = e^{i\theta}$ doğrusu $\overline E$'ye yalnızca bu noktada değer.

@eq:plsh-kohn-nirenberg içindeki $D$ bölgesi için bu yol kapalıdır. 0 zayıf noktasının yakınında, sıfır kümesi $\overline D$'ye yalnızca 0'da değen holomorf bir $h$ fonksiyonu yoktur. Yine de $D$ sözde dışbükeydir, dolayısıyla teorem gereğince bir holomorfluk bölgesidir ve bir $f \in \mathcal{O}(D)$, 0'da durur. Bu fonksiyon, böyle bir $h$ ile $1/h$ biçiminde değildir.
:::

Demek ki sınırdan ayrılmakta haklıydık. Kısım 6.1'in yerel yöntemi $D$ için 0'da başarısız olur, @lem:lvpb-separate ise sınır noktalarından söz bile etmez.

::: check chk:lvpb-theorem
1. $n = 1$ için üç ifade her açık $\Omega \subseteq \mathbb{C}$ için doğrudur. Hangi fonksiyon (1) ifadesini doğrudan gösterir?
2. $\{ (z, w) : \lvert w \rvert < 1 + \lvert z \rvert^2 \}$ bir holomorfluk bölgesi midir? @prop:plsh-hartogs-domain önermesini kullanın.
3. $\Omega \subset \mathbb{C}^2$, Levi koşulunu sağlasın ve bir $p$ sınır noktasında eşitsizlik kesin olsun. Kısım 4.7'den $p$'nin bir komşuluğu hakkında hangi ifade, bu kısımdan bütün $\Omega$ hakkında hangi ifade çıkar?
:::
