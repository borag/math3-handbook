---
title: Kesin değer
source: content/F9-forcing/06-independence-of-ch/05-cnch-value.md
source_hash: "47bbee2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M$'de CH doğru olsun ve $\aleph_2$ satır ekleyelim. Önceki kısma göre $M[G]$'nin kontinuumu en az $\aleph_2$'dir. $\aleph_5$ olabilir mi? Yeni gerçek sayılar yalnızca satırlar değildir: iki satırdan onların toplamını yapabiliriz, bütün satırlardan da daha birçok gerçek sayı yapabiliriz. Bu yüzden $M[G]$'nin bütün gerçek sayılarını üstten sayarız. Onları $M$'de sayamayız ama onların *adlarını* sayabiliriz.

## Adları saymak

Kısım 5.7'den hatırlayın: $\omega$'nın bir alt kümesi için bir güzel ad, her $n \in \omega$ için bir $C_n$ antizinciri ile verilir. $\omega$'nın $M[G]$'deki her alt kümesi, $M$'deki bir güzel adın değeridir (@prop:fnam-nice-names). Şimdi ccc ikinci kez işe yarar. Bir antizincir *sayılabilir* bir koşullar kümesidir, bu yüzden antizincirlerin sayısı çok değildir.

::: theorem thm:cnch-continuum (Kontinuumun değeri)
$\kappa$, $M$'nin sonsuz bir kardinali olsun ve $\kappa^{\aleph_0} = \kappa$ eşitliği $M$'de doğru olsun. $G$, $\operatorname{Fn}(\kappa \times \omega, 2)$ üzerinde, $M$ üzerine jenerik olsun. O zaman $M[G]$'nin kardinalleri $M$'ninkilerle aynıdır ve
$$ 2^{\aleph_0} = \kappa \quad \text{şu modelde doğrudur: } M[G] . $$
:::

::: proof
@thm:cnch-not-ch gereğince kardinaller aynıdır ve $M[G]$'de $2^{\aleph_0} \ge \kappa$ olur. $M[G]$'de $2^{\aleph_0} \le \kappa$ olduğunu ispatlayalım.

$M$'de sayarız. Bir koşul, büyüklüğü $\kappa$ olan $\kappa \times \omega \times 2$ kümesinin sonlu bir alt kümesidir. @thm:crd-hessenberg ve birleşim sınırı gereğince, büyüklüğü $\kappa$ olan sonsuz bir kümenin $\kappa$ tane sonlu alt kümesi vardır. Demek ki $|\mathbb{P}| = \kappa$. @prop:cnch-ccc gereğince her antizincir $\mathbb{P}$'nin sayılabilir bir alt kümesidir. Boş olmayan sayılabilir bir alt küme, bir $\omega \to \mathbb{P}$ fonksiyonunun görüntü kümesidir, bu yüzden en çok $\kappa^{\aleph_0} = \kappa$ antizincir vardır. $\omega$'nın bir alt kümesi için bir güzel ad, antizincirlerin bir $(C_n)_{n \in \omega}$ dizisidir. Demek ki en çok $\kappa^{\aleph_0} = \kappa$ güzel ad vardır. $(\nu_\xi : \xi < \kappa)$, bunların hepsinin $M$'deki bir listesi olsun.

Bu liste ve $G$, $M[G]$'dedir, bu yüzden $\xi \mapsto (\nu_\xi)_G$ fonksiyonu $M[G]$'dedir. @prop:fnam-nice-names gereğince $\omega$'nın $M[G]$'deki her alt kümesi bu fonksiyonun değerlerinden biridir. Demek ki $M[G]$'de $\kappa$'dan $\mathcal{P}(\omega)$'ya örten bir fonksiyon vardır ve $2^{\aleph_0} \le \kappa$ olur.
:::

İspatın iki yanı vardır. Satırlar $\kappa$ gerçek sayı verir, adlar ise $\kappa^{\aleph_0}$'dan fazlasına izin vermez. $\kappa^{\aleph_0} = \kappa$ varsayımı iki yanı eşit yapar. Bu varsayım atılamaz: $(2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$ eşitliği ZFC'nin bir teoremidir. Demek ki $M[G]$'de $2^{\aleph_0} = \kappa$ ise orada $\kappa^{\aleph_0} = \kappa$ olur. $M$'deki $\omega$'dan $\kappa$'ya fonksiyonlar $M[G]$'dekilerin arasındadır ve kardinaller aynıdır. Demek ki $\kappa^{\aleph_0} = \kappa$ eşitliği $M$'de de doğrudur.

## $\aleph_{17}$'ye tırmanmak

$M$'de hangi kardinaller $\kappa^{\aleph_0} = \kappa$ eşitliğini sağlar? $M$'de CH doğruysa ilk kardinaller sağlar.

::: example ex:cnch-seventeen ($\aleph_{17}$ üzeri $\aleph_0$)
$M$'de çalışalım ve CH'yi varsayalım. O zaman
$$ \aleph_1^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0} = \aleph_1 . $$
$\beta = 0$ ile Hausdorff formülü (@thm:cof-hausdorff) $\aleph_{n + 1}^{\aleph_0} = \aleph_{n + 1} \cdot \aleph_n^{\aleph_0}$ olduğunu söyler. Böylece tırmanabiliriz:
$$ \aleph_2^{\aleph_0} = \aleph_2 \cdot \aleph_1^{\aleph_0} = \aleph_2 \cdot \aleph_1 = \aleph_2, \qquad \aleph_3^{\aleph_0} = \aleph_3 \cdot \aleph_2^{\aleph_0} = \aleph_3 \cdot \aleph_2 = \aleph_3 . $$
$\aleph_1$'den başlayarak $16$ adım sonra $\aleph_{17}^{\aleph_0} = \aleph_{17}$ elde ederiz. Demek ki $\operatorname{Fn}(\omega_{17}^M \times \omega, 2)$, $2^{\aleph_0} = \aleph_{17}$ eşitliğini $M[G]$'de doğru yapar.

Bu sayılarla bir kez daha sayalım. $\aleph_{17}$ koşul vardır ve her antizincir sayılabilirdir. Demek ki en çok $\aleph_{17}^{\aleph_0} = \aleph_{17}$ antizincir ve en çok $\aleph_{17}^{\aleph_0} = \aleph_{17}$ antizincir dizisi vardır.
:::

$M$'de GCH doğruysa soruyu @prop:cof-gch-powers önermesinin 3. maddesi yanıtlar: kofinalitesi sayılamaz olan her sonsuz $\kappa$ kardinali için $\kappa^{\aleph_0} = \kappa$ olur.

::: corollary cor:cnch-values (Birçok değer)
ZF'nin tutarlı olduğunu varsayalım.

1. Her $n \ge 1$ doğal sayısı için, ZFC ile $2^{\aleph_0} = \aleph_n$ teorisi tutarlıdır.
2. ZFC ile $2^{\aleph_0} = \aleph_{\omega + 1}$ tutarlıdır.
:::

::: proof
@thm:gchl-consistency gereğince ZFC ile GCH tutarlıdır. @thm:fnam-consistency teoreminin, ispatından sonraki metinde olduğu gibi, temel teorisi ZFC ile GCH olan biçimini kullanırız. Buna göre $M$, ZFC ile GCH'nin aksiyomlarından oluşan yeterince uzun sonlu bir listenin sayılabilir geçişken bir modeli olsun. $\kappa$, $\omega_n^M$ ya da $\omega_{\omega + 1}^M$ olsun. $\kappa$, $M$'nin bir ardıl kardinali olduğu için $M$'de düzenlidir, dolayısıyla $\operatorname{cf} \kappa > \omega$ olur. $n = 1$ için bu, $\kappa = \omega_1^M$ durumudur. Demek ki $M$'de $\kappa^{\aleph_0} = \kappa$ ve $M[G]$'de $2^{\aleph_0} = \kappa$ olur. @thm:cnch-ccc-cardinals gereğince $\kappa$'nın kardinaller listesindeki yeri $M[G]$'de aynıdır.
:::

## Hiçbir zaman ortaya çıkmayan bir değer

@fig:cnch-values içindeki resme bakın. $\aleph_n$ ile $\aleph_{\omega + 1}$ arasında $\aleph_\omega$ vardır ve o listede değildir. Hiçbir zorlama onu veremez: ZFC, $2^{\aleph_0} \ne \aleph_\omega$ olduğunu ispatlar (@cor:cof-continuum-not-aleph-omega). Bunun nedeni König teoremiydi: $2^{\aleph_0}$'ın kofinalitesi sayılamazdır (@cor:cof-cof-power) ve $\aleph_\omega$, $\aleph_n$'lerin sayılabilir kümesinin supremumudur.

::: figure fig:cnch-values {fig=f9-cnch-values width=0.95}
$\aleph_{\omega + 1}$'e kadar sonsuz kardinaller. Dolu bir disk, kontinuumun en az bir genişlemede aldığı bir değeri işaretler. $\aleph_0$ ve $\aleph_\omega$ değerleri olanaksızdır; birincisi Cantor teoremi, ikincisi König teoremi gereğince.
:::

$\aleph_\omega$ satır kullanırsak ne olur? Bizi kimse durdurmaz ve kısmi sıralı küme ccc'yi sağlar.

::: example ex:cnch-aleph-omega ($\aleph_\omega$ satır)
$M$'de GCH doğru olsun ve $\kappa = \omega_\omega^M$ olsun. @thm:cnch-not-ch gereğince $M[G]$'de $2^{\aleph_0} \ge \aleph_\omega$ olur. $2^{\aleph_0} \ne \aleph_\omega$ olduğu için $2^{\aleph_0} \ge \aleph_{\omega + 1}$ bile doğrudur. Öbür yön için adları önceki gibi sayarız. $M$'de $\aleph_\omega$ koşul ve en çok $\aleph_\omega^{\aleph_0}$ güzel ad vardır. @prop:cof-gch-powers önermesinin 2. maddesi gereğince bu sayı $M$'de $\aleph_{\omega + 1}$'dir, çünkü $\operatorname{cf} \aleph_\omega = \omega$ olur. Demek ki $2^{\aleph_0} = \aleph_{\omega + 1}$ eşitliği $M[G]$'de doğrudur.

İçeri $\aleph_\omega$ gerçek sayı koyarız ve dışarı $\aleph_{\omega + 1}$ gerçek sayı alırız. Fazladan gerçek sayıları adlar yapar: bir güzel ad sayılabilir sayıda koşul seçer ve koşullardan oluşan sayılabilir kümelerin sayısı $\aleph_\omega$'dan fazladır.
:::

$\aleph_{\omega + 1}$ satırla da değer $\aleph_{\omega + 1}$ olur. Demek ki farklı kısmi sıralı kümeler aynı kontinuumu verebilir.

Cohen'in teoremi artık şu biçimde tamamdır: GCH'den başlar ve yeterince satır eklersek *kontinuum, König teoreminin izin verdiği her kardinal olabilir*. Daha kesin söylersek, $M$'de GCH doğruysa ve $\kappa$, $M$'nin $\operatorname{cf} \kappa > \omega$ olan bir kardinaliyse, $2^{\aleph_0} = \kappa$ eşitliği $M[G]$'de doğrudur. Solovay genel sonucu kısa bir notun başlığında dile getirdi: kontinuum “olması gereken her şey olabilir” [@solovay1965]. Bölüm 8 aynı soruyu $2^{\aleph_1}$, $2^{\aleph_2}$ ve bütün öbür düzenli kardinaller için aynı anda sorar.

::: pitfall
Teorem $M$'de sayar ve $M[G]$ hakkında konuşur. $\kappa$ satır eklemek her zaman $2^{\aleph_0} = \kappa$ vermez. $M$'de $2^{\aleph_0} = \aleph_5$ ise ve $\aleph_2$ satır eklersek, $M[G]$'nin kontinuumu en az $\aleph_5$ olur: $M$'nin gerçek sayıları hâlâ oradadır ve kardinaller aynıdır.
:::

::: check chk:cnch-value
1. $M$'de $2^{\aleph_0} = \aleph_5$ olsun. Hangi satır sayısı $2^{\aleph_0} = \aleph_9$ verir ve bu sayı için $M$'de neden $\kappa^{\aleph_0} = \kappa$ olur?
2. $M$'de CH doğru olsun. Tek bir satır için, yani $\operatorname{Fn}(1 \times \omega, 2)$ için, $\omega$'nın alt kümelerinin kaç güzel adı vardır? Genişlemede $2^{\aleph_0}$ kaçtır?
3. $\aleph_{\omega + \omega}$, $\aleph_{\omega_1}$, $\aleph_{\omega_1 + \omega}$, $\aleph_{\omega_1 + 1}$ kardinallerinden hangileri kontinuumun değeri olabilir?
4. @thm:cnch-continuum teoreminin ispatı, antizincirlerin sayılabilir olduğunu nerede kullanır? Bu olmadan sayım ne verirdi?
:::
