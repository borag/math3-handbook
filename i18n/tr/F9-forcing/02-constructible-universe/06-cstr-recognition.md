---
title: Bir küme aşama olduğunu nasıl bilir
source: content/F9-forcing/02-constructible-universe/06-cstr-recognition.md
source_hash: "ae3a2a4f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayılabilir geçişken bir $M$ kümesi verilmiş olsun ve bunun $L_\delta$ aşamalarından biri olup olmadığını bilmek isteyelim. Dışarıdan bakarak onu her aşamayla karşılaştırabilirdik. $M$'nin kendi elemanlarına bakarak kendi başına yapabileceği bir test var mıdır? Doğru kümelerde doğru, diğer bütün geçişken kümelerde yanlış olan bir cümle böyle bir test olurdu.

Bölüm 3'ün buna ihtiyacı vardır. Orada büyük bir aşamanın küçük bir alt modelini alır ve onu çökertiriz. Sonuç geçişken bir kümedir ve yalnızca onda hangi cümlelerin doğru olduğunu biliriz. Buradan, bunun yine bir $L_\delta$ aşaması olduğu, üstelik $\delta$'nın küçük olduğu sonucuna varmamız gerekir.

## σ cümlesi

@prop:cstr-l-absolute gereğince, $\alpha \mapsto L_\alpha$ fonksiyonunun geçişken bir sınıfta doğru hesaplanması için ZF'nin kuvvet kümesi aksiyomu dışındaki sonlu sayıda $\Lambda_L$ aksiyomu yeterlidir. Şu cümleyi bir kez ve kalıcı olarak sabitleyelim:
$$ \sigma = \text{(şu sonlu listenin tümel evetlemesi: } \Lambda_\sigma) \wedge (\mathbf{V} = \mathbf{L}) . $$ {#eq:cstr-sigma}
$\Lambda_\sigma$ listesi $\Lambda_L$'den, sonsuzluk aksiyomundan, $\omega$ kümesini veren ayırma aksiyomundan ve en büyük bir ordinal olmadığını ispatlayan sonlu sayıda aksiyomdan oluşur. Bunun için bu aksiyomlar her $\alpha$ için $\alpha \cup \{\alpha\}$ ordinalini vermelidir. Kısım 3.2'de $\mathbf{L}$'nin sıralaması için yapılan özyinelemenin gerektirdiği sonlu sayıda aksiyomu da $\Lambda_\sigma$'ya koyarız. Bunların hepsi ZF'nin aksiyomlarıdır ve hiçbiri kuvvet kümesi aksiyomu değildir. Listede bu türden daha fazla aksiyom olsa da bu kısmın ispatları aynı kalır.

Bu cildin geri kalanının tamamı aynı $\sigma$'yı kullanır. Onu açıkça yazmamız gerekmez. Yalnızca söylediği üç şeye ihtiyacımız vardır: aşamalar doğru hesaplanır, en büyük bir ordinal yoktur ve her küme bir aşamanın içindedir.

::: theorem thm:cstr-recognition (Aşamaların tanınması)
1. $\sigma$ cümlesi $\mathbf{L}$'de doğrudur. Bu cümle, ZF'nin kuvvet kümesi aksiyomu dışındaki sonlu sayıda aksiyomunun ve $\mathbf{V} = \mathbf{L}$'nin tümel evetlemesidir.
2. $M$ geçişken bir küme ise ve $\sigma$, $M$'de doğruysa, $\delta = M \cap \mathbf{Ord}$ ordinali için $M = L_\delta$ olur ve $\delta$, $\delta > \omega$ koşulunu sağlayan bir limit ordinaldir.
:::

::: proof
*Madde 1.* $\Lambda_\sigma$'daki aksiyomlar @thm:cstr-zf gereğince $\mathbf{L}$'de doğrudur, $\mathbf{V} = \mathbf{L}$ de @thm:cstr-minimal gereğince $\mathbf{L}$'de doğrudur.

*Madde 2.* $M$ geçişken olduğundan $M$'deki ordinaller, ordinallerin bir başlangıç dilimini oluşturur, dolayısıyla $\delta = M \cap \mathbf{Ord}$ bir ordinaldir. Sonsuzluk aksiyomu ve sözünü ettiğimiz ayırma aksiyomu $M$'de doğrudur, dolayısıyla @prop:absm-axiom-tests içindeki madde 7'de olduğu gibi $\omega \in M$ olur. Demek ki $\delta > \omega$. $\alpha \in M$ ise $M$, kendisinin $\alpha \cup \{\alpha\}$ dediği kümeyi içerir. Bu kavram mutlaktır, dolayısıyla $\alpha + 1 \in M$ olur. Demek ki $\delta$ bir limit ordinaldir.

*$L_\delta \subseteq M$.* $\alpha < \delta$ olsun. O zaman $\alpha \in M$ olur ve @prop:cstr-l-absolute gereğince $L_\alpha \in M$ olur. $M$ geçişken olduğundan $L_\alpha \subseteq M$ olur. Bütün $\alpha < \delta$ ordinalleri üzerinden birleşim $L_\delta$'dır.

*$M \subseteq L_\delta$.* $x \in M$ olsun. $\mathbf{V} = \mathbf{L}$ cümlesi $M$'de doğrudur. Demek ki öyle bir $\alpha \in M$ ordinali vardır ki “$x \in L_\alpha$” $M$'de doğrudur. $L_\alpha^M = L_\alpha$ olduğundan bu, $x \in L_\alpha$ verir ve $\alpha < \delta$ olur.
:::

@fig:cstr-recognition ispattaki iki kapsamayı gösterir.

::: figure fig:cstr-recognition {fig=f9-cstr-recognition width=0.95}
İçinde $\sigma$'nın doğru olduğu geçişken bir $M$ kümesi ve aynı ordinallere sahip $L_\delta$ aşaması. $\alpha < \delta$ için $L_\alpha$ kümesi $M$'nin elemanıdır, dolayısıyla $L_\delta \subseteq M$. Her $x \in M$, $\alpha \in M$ olan bir $L_\alpha$'nın elemanıdır, dolayısıyla $M \subseteq L_\delta$.
:::

Teorem geçişken kümeler hakkındadır. $L_\delta$ aşamasının, içinde $\sigma$'nın yine doğru olduğu birçok izomorf kopyası vardır ve diğerlerinin hiçbiri geçişken değildir. Bu bir kayıp değildir, çünkü çöküş, iyi temelli bir kopyayı geçişken yapar.

Madde 2, $\delta$'nın limit olduğu her $L_\delta$'da $\sigma$'nın doğru olduğunu söylemez. $\sigma$, sonsuzluğun yanlış olduğu $L_\omega$'da yanlıştır. Hangi $\delta$ için doğrudur?

::: proposition prop:cstr-l-kappa (σ'nın doğru olduğu aşamalar)
1. Her $\alpha$ ordinali için öyle bir $\delta > \alpha$ limit ordinali vardır ki $\sigma$, $L_\delta$'da doğrudur.
2. $\kappa$ düzenli ve sayılamaz bir kardinal olsun. O zaman ZF'nin kuvvet kümesi aksiyomu dışındaki her aksiyomu $L_\kappa$'da doğrudur, $\mathbf{V} = \mathbf{L}$ de öyledir. Demek ki $\sigma$, $L_\kappa$'da doğrudur.
:::

::: proof
*Madde 1.* @lem:cstr-reflection sonucunu $\theta = \mathbf{Ord}$ ve $\sigma$ formülü için kullanırız. Bu, öyle bir $\delta > \alpha$ limit ordinali verir ki $\sigma^{L_\delta}$, $\sigma^{\mathbf{L}}$'ye denktir ve $\sigma^{\mathbf{L}}$ doğrudur.

*Madde 2.* $L_\kappa$ geçişkendir ve $\kappa$, $\omega$'dan büyük bir limit ordinaldir. Genişleme, temel, çiftleme, birleşim ve sonsuzluk aksiyomları, $\kappa$'dan küçük ordinallerle, @thm:cstr-zf için olduğu gibi ispatlanır. Ayırma aksiyomunun ispatı öyle bir $\beta < \kappa$ gerektirir ki $L_\beta$, verilen bir formülü $L_\kappa$ içinde yansıtsın. Bu, $\theta = \kappa$ için @lem:cstr-reflection sonucudur.

Yerine koyma aksiyomu için $A, \bar{p} \in L_\kappa$ olsun ve her $x \in A$ için $\psi^{L_\kappa}(x, y, \bar{p})$ koşulunu sağlayan tek bir $y \in L_\kappa$ bulunduğunu varsayalım. $s(x) < \kappa$, $y \in L_\gamma$ koşulunu sağlayan en küçük $\gamma$ olsun. En az bir $\alpha < \kappa$ için $A \subseteq L_\alpha$ olur, dolayısıyla $|A| \le |L_\alpha| < \kappa$. $\kappa$ düzenli olduğundan $s(x)$ ordinallerinin bir $\gamma < \kappa$ üst sınırı vardır. Demek ki $L_\gamma \in L_\kappa$ kümesi bütün $y$ değerlerini içerir.

Artık ZF'nin kuvvet kümesi aksiyomu dışındaki aksiyomlarının $L_\kappa$'da doğru olduğunu biliyoruz. Demek ki @prop:cstr-l-absolute, $M = L_\kappa$ için kullanılabilir. Her $x \in L_\kappa$, $\alpha < \kappa$ olan bir $L_\alpha$'nın elemanıdır ve “$x \in L_\alpha$” $L_\kappa$'da doğrudur. Bu, $L_\kappa$'daki $\mathbf{V} = \mathbf{L}$ cümlesidir.
:::

Madde 2'nin ispatı ZF'de geçerlidir. Seçim aksiyomu olmadan düzenli ve sayılamaz kardinallerin var olduğunu bilemeyebiliriz ama madde 1, verilen her ordinalin üstünde her zaman aşamalar verir.

::: example ex:cstr-omega-one ($L_{\omega_1}$ aşaması)
ZFC'de $\omega_1$ kardinali düzenlidir. Demek ki $\sigma$, $L_{\omega_1}$'de doğrudur ve kuvvet kümesi aksiyomu orada yanlış olabilir. Eğer $\mathbf{V} = \mathbf{L}$ ise bu aksiyom orada yanlıştır: @exr:cstr-h-omega-one alıştırmasının gösterdiği gibi, $\omega$'nın her inşa edilebilir alt kümesi $\omega_1$'den önce ortaya çıkar ve bunlardan sayılamaz sayıda vardır. $L_{\omega_1}$'deki bir küme, sayılabilir bir $L_\alpha$'nın alt kümesidir, dolayısıyla $L_{\omega_1}$'in hiçbir elemanı bu alt kümelerin hepsini içermez.

Aşağı doğru Löwenheim-Skolem teoremi gereğince $L_{\omega_1}$'in sayılabilir bir $X \preccurlyeq L_{\omega_1}$ alt modeli vardır. Bunun çöküşü, içinde $\sigma$'nın doğru olduğu sayılabilir geçişken bir kümedir. Demek ki @thm:cstr-recognition gereğince çöküş, sayılabilir bir $\delta$ limit ordinali için $L_\delta$'dır. Bu yolla, içinde $\sigma$'nın doğru olduğu sayılabilir bir aşama buluruz ve onun içinde hiçbir şey hesaplamadık. Kısım 3.3 bu akıl yürütmeyi $\mathbf{L}$ için ana araca dönüştürür.
:::

::: check chk:cstr-recognition
1. $\sigma$, $L_{\omega + 1}$'de doğru mudur? $L_{\omega_1 + 1}$'de doğru mudur?
2. $M$, içinde $\Lambda_\sigma$'nın doğru, $\mathbf{V} = \mathbf{L}$'nin yanlış olduğu geçişken bir küme olsun. @thm:cstr-recognition için verilen ispat, $M$ ve $L_\delta$ hakkında yine de neyi gösterir?
3. @prop:cstr-l-kappa içindeki madde 2'nin ispatı, $\kappa$'nın sayılamaz olduğunu nerede kullanır?
4. $\kappa$ düzenli ve sayılamaz olsun. $L_\kappa$, ZF'nin bir modeli midir?
:::
