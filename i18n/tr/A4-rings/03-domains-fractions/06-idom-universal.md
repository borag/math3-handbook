---
title: Evrensel özellik
source: content/A4-rings/03-domains-fractions/06-idom-universal.md
source_hash: "3f272273"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\operatorname{Frac} \mathbb{Z}[i]$ cismi, ikili sınıflarından oluşan bir kümedir. $\mathbb{Q}(i)$ ise karmaşık sayılardan oluşan bir kümedir. Bunlar aynı küme değildir ama aynı cisim olmalıdırlar. Bu kısım, böyle soruları çözen bir özelliği $\operatorname{Frac} R$ için ispatlar. $R$'den bir cisme giden bir dönüşüm, $\operatorname{Frac} R$'ye tek bir yolla genişler.

## Bir homomorfizmayı genişletmek

::: theorem thm:idom-universal (Kesirler cisminin evrensel özelliği)
$R$ bir tamlık bölgesi, $K$ bir cisim ve $\varphi : R \to K$ birebir bir halka homomorfizması olsun. O zaman $R$ içindeki her $a$ için $\Phi(a/1) = \varphi(a)$ olacak biçimde tek bir $\Phi : \operatorname{Frac} R \to K$ halka homomorfizması vardır. Bu homomorfizma
$$ \Phi\Big(\frac{a}{b}\Big) = \varphi(a)\varphi(b)^{-1} , $$
biçimindedir ve birebirdir.
:::

::: proof
$b \neq 0$ için $\varphi(b) \neq 0$ olur, çünkü $\varphi$ birebirdir. Yani $\varphi(b)$'nin $K$ içinde bir tersi vardır.

Teklik. $\Phi$ böyle bir homomorfizma olsun. $(a/b)(b/1) = a/1$ olduğundan $\Phi(a/b)\Phi(b/1) = \Phi(a/1)$ olur. Yani $\Phi(a/b)\varphi(b) = \varphi(a)$ ve $\Phi(a/b) = \varphi(a)\varphi(b)^{-1}$ bulunur.

Varlık. Formülün iyi tanımlı bir dönüşüm verdiğini gösterelim. $a/b = c/d$ olsun, yani $ad = bc$. O zaman $\varphi(a)\varphi(d) = \varphi(b)\varphi(c)$ olur ve $\varphi(b)^{-1}\varphi(d)^{-1}$ ile çarpmak $\varphi(a)\varphi(b)^{-1} = \varphi(c)\varphi(d)^{-1}$ verir. $\Phi$ dönüşümü çarpımları korur:
$$ \Phi\Big(\frac{a}{b} \cdot \frac{c}{d}\Big) = \varphi(ac)\varphi(bd)^{-1} = \varphi(a)\varphi(b)^{-1} \cdot \varphi(c)\varphi(d)^{-1} . $$
Toplamları da korur, çünkü
$$ \varphi(ad + bc)\varphi(bd)^{-1} = \varphi(a)\varphi(d)\varphi(b)^{-1}\varphi(d)^{-1} + \varphi(b)\varphi(c)\varphi(b)^{-1}\varphi(d)^{-1} = \varphi(a)\varphi(b)^{-1} + \varphi(c)\varphi(d)^{-1} . $$
Ayrıca $\Phi(1/1) = 1$ ve $\Phi(a/1) = \varphi(a)$ olur. Son olarak $\Phi$, bir cisimden bir cisme giden homomorfizmadır, bu yüzden @prop:rng-hom-from-field gereğince birebirdir.
:::

::: lean thm:idom-universal
:::

@fig:idom-universal içindeki resim teoremi bir üçgen olarak çizer. $R$'den $K$'ye giden iki yol aynı sonucu verir ve kesikli ok, bunları aynı yapan tek oktur. İspat, ilk adımda $\varphi$'nin birebir olmasını kullanır. Bir $b$ paydası, tersi olan bir $\varphi(b)$ elemanına gitmelidir.

::: figure fig:idom-universal {fig=a4-idom-universal width=0.9}
Solda: bir $R$ tamlık bölgesi, $a \mapsto a/1$ dönüşümüyle kesirler cismi ve birebir $\varphi$ homomorfizmasıyla bir $K$ cismi. Kesikli ok $\Phi$, üçgeni kapatan tek homomorfizmadır. Sağda: $\mathbb{C}$ içindeki $\mathbb{Z}[i]$ için aynı üçgen. Burada $\Phi$, $(1 + 2i, 3 - i)$ ikilisinin sınıfını $\tfrac{1}{10} + \tfrac{7}{10}i$ karmaşık sayısına gönderir.
:::

::: pitfall pit:idom-needs-injective (Dönüşüm birebir olmalıdır)
Mod $p$ indirgeme, $\mathbb{Z}$'den bir cisim olan $\mathbb{F}_p$'ye giden bir homomorfizmadır ama $\mathbb{Q}$'ya genişlemez. Böyle bir $\Phi$ genişlemesi $\Phi(1/p) \cdot \Phi(p/1) = 1$ sağlardı, oysa $\Phi(p/1) = p \cdot 1 = 0$'dır. Aslında $\mathbb{Q} \to \mathbb{F}_p$ biçiminde hiçbir homomorfizma yoktur: @prop:rng-hom-from-field gereğince birebir olurdu, oysa $\mathbb{Q}$ sonsuzdur.
:::

## R'yi içeren en küçük cisim

$R$, bir $K$ cisminin alt halkası olsun. $R \to K$ kapsama dönüşümü birebirdir, bu yüzden @thm:idom-universal, $\Phi(a/b) = ab^{-1}$ olacak biçimde birebir bir $\Phi : \operatorname{Frac} R \to K$ homomorfizması verir.

::: corollary cor:idom-smallest-field (R'yi içeren en küçük cisim)
$R$, bir $K$ cisminin alt halkası olsun. $L$ de $K$ içinde $a, b \in R$ ve $b \neq 0$ olmak üzere $ab^{-1}$ oranlarının kümesi olsun.

1. $L$, $K$'nin bir alt cismidir ve $\Phi$, $\operatorname{Frac} R$'den $L$'ye bir izomorfizmadır.
2. $R$'yi içeren $K$'nin her alt cismi $L$'yi de içerir.
:::

::: proof
1. $L$, $\Phi$ homomorfizmasının görüntüsüdür. Bir cismin birebir bir homomorfizma altındaki görüntüsü bir cisimdir: görüntü bir alt halkadır ve $\Phi(x)^{-1} = \Phi(x^{-1})$ görüntünün içindedir. Yani $L$ bir alt cisimdir ve $\Phi$, $L$ üzerine bir izomorfizmadır.
2. $R \subseteq E$ olan bir $E$ alt cismi, $R$ içindeki her $b \neq 0$ için $b^{-1}$'i ve dolayısıyla bütün $ab^{-1}$ çarpımlarını içerir.
:::

::: lean cor:idom-smallest-field
:::

Yani $\operatorname{Frac} R$, izomorfizma farkıyla, $R$'yi içeren en küçük cisimdir. Bu, kısmın başındaki soruyu yanıtlar.

::: example ex:idom-smallest-fields (En küçük cisimler)
1. $\mathbb{Z}$'yi içeren $\mathbb{R}$'nin en küçük alt cismi $\mathbb{Q}$'dur.
2. $\mathbb{Z}[i]$'yi içeren $\mathbb{C}$'nin en küçük alt cismi, @ex:idom-gaussian-fractions gereğince $\mathbb{Q}(i)$'dir. Yani $\operatorname{Frac} \mathbb{Z}[i] \cong \mathbb{Q}(i)$ olur ve @fig:idom-universal içindeki sağ panel izomorfizmanın bir değerini gösterir.
3. $\mathbb{Z}[\sqrt 2]$'yi içeren $\mathbb{R}$'nin en küçük alt cismi $\mathbb{Q}(\sqrt 2)$'dir ve $\operatorname{Frac} \mathbb{Z}[\sqrt 2] \cong \mathbb{Q}(\sqrt 2)$ olur.
4. $\mathbb{Z}[\sqrt 2]$ halkasının ve $r + s\sqrt 2$ sayılarından oluşan $\mathbb{Q}[\sqrt 2]$ halkasının kesirler cismi aynıdır. Bir tamlık bölgesi ile kendi kesirler cismi içindeki daha büyük bir tamlık bölgesi için bu her zaman böyledir.
:::

Sonuç ayrıca A2'deki asal cismi de açıklar. $F$, karakteristiği $0$ olan bir cisim olsun. @sec:idom-characteristic içindeki $\chi : \mathbb{Z} \to F$ homomorfizması birebirdir. Bu yüzden $m/k \mapsto (m \cdot 1)(k \cdot 1)^{-1}$ olacak biçimde birebir bir $\mathbb{Q} \to F$ homomorfizmasına genişler. Görüntüsü, @def:fld-prime-field içindeki asal cisimdir, yani $\mathbb{Q}$'nun bir kopyasıdır. Aynı biçimde, karakteristiği $0$ olan bir $R$ tamlık bölgesi için $\operatorname{Frac} R$ cismi $\mathbb{Q}$'nun bir kopyasını içerir.

## Tamlık bölgeleri arasındaki dönüşümler

Tamlık bölgeleri arasındaki birebir bir $\psi : R \to S$ homomorfizması, bu halkaların kesirler cisimleri arasında bir homomorfizmaya genişler. @thm:idom-universal teoremini birebir olan $R \to S \to \operatorname{Frac} S$ bileşkesine uygulayın. Genişleme $a/b$'yi $\psi(a)/\psi(b)$'ye gönderir.

::: example ex:idom-extend-maps (İki genişleme)
1. Karmaşık eşlenik alma, $\mathbb{Z}[i] \to \mathbb{Z}[i]$ biçiminde birebir bir homomorfizmadır. $\mathbb{Q}(i)$'ye genişler ve orada $r + si$'yi $r - si$'ye gönderir.
2. $\mathbb{F}_p[x]$'in Frobenius dönüşümü, @prop:idom-frobenius-hom gereğince birebirdir. $\mathbb{F}_p(x)$'e $f/g \mapsto f^p/g^p$ olarak genişler ve bu, $\mathbb{F}_p(x)$'in Frobenius dönüşümüdür, çünkü $(f/g)^p = f^p/g^p$.
:::

::: check chk:idom-universal
1. $\varphi : \mathbb{Z}[x] \to \mathbb{R}$, $\pi$ noktasındaki değerlendirme olsun. $\varphi$ birebir midir? $\pi$'nin, tam sayı katsayılı sıfırdan farklı hiçbir polinomun kökü olmadığını kabul edin. $\Phi$, $(x^2 + 1)/(x - 3)$'e ne yapar?
2. $\mathbb{Z}[x]$'ten $\mathbb{Q}$'ya $2$ noktasındaki değerlendirme neden $\mathbb{Q}(x)$'e genişlemez?
3. $\mathbb{Z}[\sqrt{-5}]$'i içeren $\mathbb{C}$'nin en küçük alt cismi nedir?
:::
