---
title: "Teorem"
source: content/F8-model-theory/11-morley-theorem/08-mcat-theorem.md
source_hash: "f115af73"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün parçalar hazır. Bu kısım onları birleştirir. Önce, Vaught çifti olmayan ω-kararlı bir teoride bütün modeli tek bir tanımlanabilir kümenin boyutunun belirlediğini gösteririz.

## Bir modelin boyutu

Bu alt kısım boyunca $T$, sayılabilir bir dilde Vaught çifti olmayan ω-kararlı bir teori olsun. @prop:mcat-minimal-formula gereğince bir $\mathfrak{M}_0$ asal modeli ve $a$ $M_0$ içinde olmak üzere güçlü minimal bir $\varphi(x, a)$ formülü vardır. İkisini de sabit tutarız.

*$a$'nın kopyaları.* $\mathfrak{M}$, $T$'nin bir modeli olsun. $\mathfrak{M}_0$'ın $\mathfrak{M}$ içine bir elemanter gömmesi vardır. $a$'nın $a'$ görüntüsünün $\emptyset$ üzerindeki tipi $a$'nınkiyle aynıdır. $M$ içinde tipi bu olan her $a'$ sıralısına $a$'nın bir *kopyası* deriz ve $\varphi(\mathfrak{M}, a')$ kümesi için $D(\mathfrak{M}, a')$ yazarız. @prop:morr-sm-tests önermesinin 3. maddesi gereğince “$\varphi(x, a)$ güçlü minimaldir” ifadesini, $a$ hakkında, her $\psi$ için bir tane olmak üzere, bir formüller kümesi ifade eder. Demek ki $\varphi(x, a')$ de güçlü minimaldir. @cor:morr-acl-pregeometry ve @thm:morr-bases gereğince $D(\mathfrak{M}, a')$ kümesinin $a'$ üzerinde bir tabanı vardır ve bütün tabanların eleman sayısı aynıdır. Bu sayı için $\dim(\mathfrak{M}, a')$ yazarız.

::: lemma lem:mcat-dimension-decides (Modeli boyut belirler)
$T$, $\mathfrak{M}_0$ ve $\varphi(x, a)$ yukarıdaki gibi olsun. $\mathfrak{M}$ ve $\mathfrak{N}$, $T$'nin modelleri, $M$ içindeki $a'$ ile $N$ içindeki $a''$ de $a$'nın kopyaları olsun.

1. $\mathfrak{M}$'nin hiçbir has elemanter alt yapısı $D(\mathfrak{M}, a')$'nün ve $a'$'nün ikisini birden içermez.
2. $\dim(\mathfrak{M}, a') = \dim(\mathfrak{N}, a'')$ ise $\mathfrak{M}$'den $\mathfrak{N}$'ye, $a'$'nü $a''$'ne götüren bir izomorfizma vardır.
3. $\mathfrak{M}$ sayılamaz ise $\dim(\mathfrak{M}, a') = \lvert M \rvert$ olur.
:::

::: proof
1. $\mathfrak{M}_1 \preccurlyeq \mathfrak{M}$ ikisini de içersin ve $M_1 \neq M$ olduğunu varsayalım. O zaman $\varphi(\mathfrak{M}_1, a') = D(\mathfrak{M}, a') \cap M_1 = D(\mathfrak{M}, a')$ olur ve bu küme sonsuzdur. Demek ki $\mathfrak{M}_1 \preccurlyeq \mathfrak{M}$ bir Vaught çiftidir; bu, varsayıma aykırıdır.
2. İspatın üç adımı vardır.

   *Tabanlardan güçlü minimal kümelere.* İki sıralının da tipi $a$'nın tipi olduğundan $a' \mapsto a''$ dönüşümü kısmi elemanterdir. Boyutlar eşittir. Demek ki @thm:morr-dimension-model teoreminin 1. maddesi, $a'$'nü $a''$'ne götüren ve $D(\mathfrak{M}, a')$'nden $D(\mathfrak{N}, a'')$'ne birebir örten bir dönüşüme kısıtlanan bir $F$ kısmi elemanter dönüşümü verir. $A$, $D(\mathfrak{M}, a')$'nün elemanlarının ve $a'$'nün bileşenlerinin kümesi olsun ve $F$'yi $A$'ya kısıtlayın.

   *Güçlü minimal kümeden modele.* @thm:mcat-prime-over teoreminin 1. maddesi gereğince $\mathfrak{M}$'nin bir elemanter alt yapısı $A$'yı içerir ve $A$ üzerinde kurulmuştur. Yukarıdaki 1. madde gereğince bu, $\mathfrak{M}$'nin kendisidir. Demek ki $\mathfrak{M}$, $A$ üzerinde bir asal modeldir (@thm:mcat-prime-over, 2. madde). Dolayısıyla $F \colon A \to N$, bir $G \colon \mathfrak{M} \to \mathfrak{N}$ elemanter gömmesine genişler.

   *$G$ dönüşümü örtendir.* $G(M)$ görüntüsü $\mathfrak{N}$'nin bir elemanter alt yapısının evrenidir. $F(A)$'yı, yani $D(\mathfrak{N}, a'')$'nü ve $a''$'nü içerir. $\mathfrak{N}$ için 1. madde gereğince $N$'nin tamamıdır.
3. Önce $D(\mathfrak{M}, a')$'nün $\lvert M \rvert$'den az elemanı olduğunu varsayalım. @thm:mstr-downward gereğince $\mathfrak{M}$'nin, $D(\mathfrak{M}, a')$'nü ve $a'$'nü içeren ve en çok $\lvert D(\mathfrak{M}, a') \rvert + \aleph_0 < \lvert M \rvert$ elemanı olan bir elemanter alt yapısı vardır. Bu, 1. maddeyle çelişir. Demek ki $\lvert D(\mathfrak{M}, a') \rvert = \lvert M \rvert$ olur. $B$, $D(\mathfrak{M}, a')$'nün $a'$ üzerinde bir tabanı olsun. O zaman $D(\mathfrak{M}, a')$, $B$ ile $a'$'nün cebirsel kapanışının içindedir ve @prop:mstr-closure-rules önermesinin 5. maddesi gereğince bu kapanışın en çok $\lvert B \rvert + \aleph_0$ elemanı vardır. $\lvert M \rvert > \aleph_0$ olduğundan $\lvert B \rvert = \lvert M \rvert$ elde ederiz.
:::

@fig:mcat-isomorphism 2. maddeyi gösterir. Her satır, altındaki satırın dönüşümünü genişletir. Birinci genişletme güçlü minimal kümedeki cebirsel kapanışı, ikincisi bir küme üzerindeki asal modeli kullanır.

::: figure fig:mcat-isomorphism {fig=f8-mcat-isomorphism width=0.9}
Boyutları eşit olan iki modelin izomorfizması. Tabanların birebir örten $g$ dönüşümü güçlü minimal kümelerin $F$ dönüşümüne, $F$ de modellerin $G$ dönüşümüne genişler. Üç satıra da ait olan $a'$ ve $a''$ parametreleri gösterilmemiştir.
:::

## Morley teoremi

::: theorem thm:mcat-baldwin-lachlan (Baldwin ve Lachlan)
$T$, sayılabilir bir dilde sonsuz modelleri olan tam bir teori olsun. Şunlar denktir.

1. $T$ en az bir sayılamaz $\kappa$ kardinali için $\kappa$-kategoriktir.
2. $T$ ω-kararlıdır ve Vaught çifti yoktur.
3. $T$ her sayılamaz $\lambda$ kardinali için $\lambda$-kategoriktir.
:::

::: proof
*1'den 2'ye.* @thm:mcat-omega-stable gereğince teori ω-kararlıdır. @cor:mcat-no-pair gereğince Vaught çifti yoktur.

*2'den 3'e.* $\mathfrak{M}$ ve $\mathfrak{N}$, $T$'nin sayılamaz $\lambda$ büyüklüğündeki modelleri olsun. $a$'nın, $M$ içinde bir $a'$ ve $N$ içinde bir $a''$ kopyasını seçin. @lem:mcat-dimension-decides lemmasının 3. maddesi gereğince iki boyut da $\lambda$'dır. 2. madde gereğince modeller izomorftur. @cor:mstr-each-size gereğince $\lambda$ büyüklüğünde bir model vardır.

*3'ten 1'e.* $\kappa = \aleph_1$ alın.
:::

1 ile 3'ün denkliğine **Morley kategoriklik teoremi** (Morley's categoricity theorem) denir.

::: theorem thm:mcat-morley (Morley kategoriklik teoremi)
$T$, sayılabilir bir dilde sonsuz modelleri olan tam bir teori olsun. $T$ bir sayılamaz $\kappa$ kardinali için $\kappa$-kategorik ise her sayılamaz $\lambda$ kardinali için $\lambda$-kategoriktir.
:::

::: proof
Bu, @thm:mcat-baldwin-lachlan teoreminin “1'den 3'e” kısmıdır.
:::

*Varsayımların kullanıldığı yerler.* Dil sayılabilirdir; bunu @thm:mcat-few-types içindeki tiplerin sayısı için ve $\aleph_0$ içeren her sayımda kullandık. Kısım 11.9'da daha büyük diller için bir biçim ifade ederiz. “Sayılamaz” sözcüğü iki tarafta da gereklidir. Uç noktasız yoğun sıralamaların teorisi $\aleph_0$-kategoriktir ve $\aleph_1$ büyüklüğünde birçok modeli vardır. Karakteristiği $0$ olan cebirsel kapalı cisimlerin teorisi bütün sayılamaz büyüklüklerde kategoriktir, $\aleph_0$'da değildir. $\kappa$'dan $\lambda$'ya geçiş, teoremin hiçbir kardinalin geçmediği 2. maddesi üzerinden oldu.

::: example ex:mcat-table-again (Yine tablo)
Şimdi @fig:mcat-opening tablosunun her satırının bir nedeni var.

1. Sonsuz kümeler, $\mathbb{Q}$ üzerinde vektör uzayları ve $\operatorname{ACF}_0$ için $x = x$ formülü $\emptyset$ üzerinde güçlü minimaldir ve $D(\mathfrak{M}) = M$ olur. Boyut, sırasıyla kümenin büyüklüğü, uzayın boyutu ve aşkınlık derecesidir.
2. İki sonsuz sınıfın teorisi ω-kararlıdır ve bir Vaught çifti vardır (@ex:mcat-pair-classes). Demek ki, $2, 3, 4$ ve $\aleph_0$ değerlerinin gösterdiği gibi, hiçbir sayılamaz büyüklükte kategorik değildir.
3. Uç noktasız yoğun sıralamaların teorisi ω-kararlı değildir (@ex:mcat-not-stable). Demek ki hiçbir sayılamaz büyüklükte kategorik değildir.

@ex:mcat-group-four örneğinde $D$ kümesi, $\mathbb{F}_2$ üzerinde bir vektör uzayı olan $\{x : 2x = 0\}$ alt grubudur ve boyutu, grubun bütününün bir tabanının büyüklüğüdür. Bir modelin büyüklüğü tabanınınkiyle aynıdır, dolayısıyla burada teori $\aleph_0$'da da kategoriktir.
:::

Teorem öbür yönde de bir test verir. Sayılabilir bir dilde tam bir teorinin sayılamaz kardinallerde kategorik olmadığını göstermek için bir Vaught çifti ya da bir sayılabilir küme üzerinde sayılamaz sayıda tip bulmak yeter. Hiçbir sayılamaz modeli saymak gerekmez.

::: check chk:mcat-theorem

1. @lem:mcat-dimension-decides ispatı Vaught çifti olmadığını nerede kullanır? Bütün yerleri bulun.
2. “2'den 3'e” ispatında $\mathfrak{M}$'nin $\mathfrak{N}$ içine ve $\mathfrak{N}$'nin $\mathfrak{M}$ içine elemanter olarak gömülmesi neden yetmez?
3. $T$ sayılamaz kardinallerde kategorik olsun ve $\mathfrak{M} \prec \mathfrak{N}$, $\aleph_1$ büyüklüğünde, $M \neq N$ olan iki model olsun. İzomorf mudurlar? $D(\mathfrak{M}, a')$, $D(\mathfrak{N}, a')$'ne eşit olabilir mi?
:::
