---
title: CH'yi zorlamak
source: content/F9-forcing/06-independence-of-ch/06-cnch-force-ch.md
source_hash: "4a662273"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi öbür taraftan geliyoruz. $M$, CH'nin yanlış olduğu bir model olsun, örneğin $2^{\aleph_0} = \aleph_7$ olsun. $M$'nin bir genişlemesi CH'yi sağlayabilir mi? Bütün gerçek sayıların $\omega_1$ elemanlı bir listesine ihtiyacımız olurdu. $M$'de böyle bir liste için fazla sayıda gerçek sayı vardır, ama bir jenerik filtre böyle bir liste yazabilir. Tehlike yine filtrenin istediğimizden fazlasını yapmasıdır. Filtre eski gerçek sayıları listelerken yeni gerçek sayılar eklerse liste tam olmaz.

## Sayılabilir koşullar

$\omega_1$ satırı ve $\omega$ sütunu olan bir tablo alalım. Onu sıfırlarla ve birlerle dolduruyoruz, ama şimdi bir koşul *sayılabilir sayıda* elemana karar verebilir. Bir koşul bütün bir satırı doldurabilir. $x$, $M$'nin herhangi bir gerçek sayısı, $p$ de bir koşul olsun. $p$ sayılabilirdir, bu yüzden $p$'de bir satır boştur ve bu satıra $x$'i yazabiliriz. Demek ki $x$'in bir satır olarak ortaya çıkması yoğundur. Liste bu olacaktır. Sonraki lemma, neden yeni bir gerçek sayının ortaya çıkmadığını söyler.

Daha az indis kullanmak için satırları art arda koyup $\omega_1$ uzunluğunda uzun bir satır yaparız. $\omega_1$'den küçük her ordinal, yalnız bir $\alpha < \omega_1$ ve yalnız bir $n \in \omega$ için $\omega \cdot \alpha + n$ biçimindedir. Kısmi sıralı küme şudur:
$$ \mathbb{P} = \operatorname{Fn}(\omega_1, 2, \omega_1)^M , $$
yani $\omega_1^M$'den küçük ordinallerin sayılabilir bir kümesinden $2$'ye fonksiyon olan bütün $p \in M$ elemanlarının kümesi. Burada “sayılabilir” $M$'de okunur.

::: lemma lem:cnch-union-condition (Sayılabilir sayıda adım)
$(p_n)_{n \in \omega}$, $M$'de bulunan ve $\mathbb{P}$'nin koşullarından oluşan bir dizi olsun ve $p_0 \ge p_1 \ge p_2 \ge \dots$ sağlansın. O zaman $q = \bigcup_n p_n$ bir koşuldur ve her $n$ için $q \le p_n$ olur.
:::

::: proof
Her $p_{n + 1}$, $p_n$'yi genişleten bir fonksiyondur. Bu yüzden $q$ bir fonksiyondur. Dizi $M$'de olduğu için $q$ da $M$'dedir. $M$'de $q$'nun tanım kümesi, sayılabilir kümelerin sayılabilir bir birleşimidir, bu yüzden sayılabilirdir.
:::

Sonlu koşullar için bu yanlıştır. $\operatorname{Fn}(\omega, 2)$ kümesinin $\{(0, 0)\}$, $\{(0, 0), (1, 0)\}, \dots$ koşullarının ortak bir genişlemesi yoktur. Lemmayı @fig:cnch-countable-conditions içindeki gibi kullanırız: bir $q$ koşulu sonsuz sayıda değere karar verir.

::: figure fig:cnch-countable-conditions {fig=f9-cnch-countable-conditions width=0.92}
Sayılabilir koşulların azalan bir dizisi, bir tablo satırının gittikçe uzayan parçaları olarak çizilmiştir. Her $p_{n + 1}$, $f$ fonksiyonunun bir değerine daha karar verir. $q$ birleşimi yine bir koşuldur ve bütün değerlere karar verir. Bu yüzden $f$ fonksiyonunun bütünü zaten $M$'dedir.
:::

## Genişlemede CH

::: theorem thm:cnch-force-ch (CH'yi zorlamak)
$M$, ZFC'nin sayılabilir geçişken bir modeli olsun, $\mathbb{P} = \operatorname{Fn}(\omega_1, 2, \omega_1)^M$ olsun ve $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun.

1. $A \in M$ ise ve $f \in M[G]$, $\omega$'dan $A$'ya bir fonksiyonsa $f \in M$ olur. Özel olarak $M$ ve $M[G]$ aynı gerçek sayılara sahiptir ve $\omega_1^{M[G]} = \omega_1^M$ olur.
2. CH, $M[G]$'de doğrudur.
:::

::: proof
*Madde 1.* $\dot{f}$, değeri $f$ olan bir ad olsun. @thm:fnam-truth gereğince bir $p \in G$, “$\dot{f}$, $\check{\omega}$'dan $\check{A}$'ya bir fonksiyondur” önermesini zorlar. $D$, $q \Vdash \dot{f} = \check{h}$ olacak şekilde $M$'de bir $h: \omega \to A$ fonksiyonunun bulunduğu $q \le p$ koşullarının kümesi olsun. @thm:fnam-definability gereğince bu küme $M$'dedir. Bu kümenin $p$'nin altında yoğun olduğunu gösterelim.

$r \le p$ olsun. $M$'de çalışıyoruz. $p_0 = r$ olsun. $p_n \le p$ seçilmişse $p_n$, $\dot{f}(\check{n})$'nin $\check{A}$'nın bir elemanı olduğunu zorlar. Maksimum ilkesi (@lem:fnam-maximum) bu eleman için bir ad verir. @lem:fnam-decide gereğince öyle bir $p_{n + 1} \le p_n$ koşulu ve öyle bir $a_n \in A$ vardır ki $p_{n + 1} \Vdash \dot{f}(\check{n}) = \check{a}_n$ olur. $M$'deki seçim aksiyomuyla, @fig:cnch-countable-conditions içindeki gibi, $(p_n)$ ve $(a_n)$ dizilerinin ikisini de $M$'de elde ederiz. $q = \bigcup_n p_n$ olsun. @lem:cnch-union-condition gereğince $q$, bütün $p_n$'lerin altında olan bir koşuldur. $h(n) = a_n$ olsun. O zaman $h \in M$ olur ve $q$, her $n \in \omega$ için $\dot{f}(\check{n}) = \check{h}(\check{n})$ eşitliğini zorlar. Bu yüzden $q \Vdash \dot{f} = \check{h}$ olur: $q$'nun filtrede olduğu her genişlemede iki fonksiyonun tanım kümesi $\omega$'dır ve iki fonksiyon her $n$'de aynı değeri alır. Dolayısıyla $q \in D$ ve $q \le r$ olur.

@prop:fpos-dense-below gereğince $G$ filtresi $D$ ile kesişir. Bu yüzden $f = h \in M$ olur.

$A = 2$ alınca $M[G]$'nin her gerçek sayısının $M$'de olduğunu görürüz. $A = \omega_1^M$ alınca $M[G]$'de bulunan, $\omega$'dan $\omega_1^M$'ye bir dönüşümün $M$'de olduğunu, bu yüzden örten olmadığını görürüz. Dolayısıyla $\omega_1^M$, $M[G]$'de sayılamazdır. Daha küçük bütün ordinaller $M$'de sayılabilirdir, bu yüzden $M[G]$'de de sayılabilirdir. Demek ki $\omega_1^{M[G]} = \omega_1^M$ olur. Bunun için $\omega_1$ yazarız.

*Madde 2.* $g = \bigcup G$ olsun. @prop:fpos-generic-function gereğince $g$, $\omega_1$'den $2$'ye bir fonksiyondur ve $M[G]$'dedir. $\alpha < \omega_1$ için $g_\alpha(n) = g(\omega \cdot \alpha + n)$ olsun. $\alpha \mapsto g_\alpha$ dönüşümünün, $M[G]$'nin bütün gerçek sayılarının kümesi üzerine örten olduğunu gösterelim.

$x \in 2^\omega$, $M[G]$'de olsun. Madde 1 gereğince $x \in M$ olur. $D_x$, bütün $n \in \omega$ için $p(\omega \cdot \alpha + n) = x(n)$ olacak şekilde bir $\alpha < \omega_1$ bulunan $p$ koşullarının kümesi olsun. Bu küme $M$'dedir. Yoğundur: bir $r$ koşulunun tanım kümesi $M$'de sayılabilirdir, bu yüzden en az bir $\alpha < \omega_1$ için bütün elemanları $\omega \cdot \alpha$'dan küçüktür. O zaman $r$, $\omega \cdot \alpha + n$ yerlerinde hiçbir şeye karar vermez ve $r \cup \{(\omega \cdot \alpha + n, x(n)) : n \in \omega\}$ fonksiyonu $D_x$ kümesinde bir koşuldur. Bu yüzden $G$, $D_x$ ile kesişir ve en az bir $\alpha$ için $x = g_\alpha$ olur.

Demek ki $M[G]$'de $\omega_1$'den $2^\omega$ üzerine örten bir dönüşüm vardır. Dolayısıyla $M[G]$'de $2^{\aleph_0} \le \aleph_1$ olur ve CH orada doğrudur.
:::

$M$'de CH hakkında hiçbir varsayım yoktur. CH, $M$'de doğruysa doğru kalır. Yanlışsa başka bir şeyin bozulması gerekir.

::: example ex:cnch-collapse-continuum (Bedel)
$M$'de $2^{\aleph_0} = \aleph_7$ olsun. $M$'de $\omega_7^M$ ile $2^\omega \cap M$ arasında birebir örten bir fonksiyon vardır ve bu fonksiyon $M[G]$'de de birebir örtendir. Ama $M[G]$'de $\omega_1$'den $2^\omega \cap M$ üzerine örten bir dönüşüm vardır, bu yüzden $\omega_1$'den $\omega_7^M$ üzerine örten bir dönüşüm de vardır. $\omega_2^M, \dots, \omega_7^M$ ordinallerinin hepsinin büyüklüğü $M[G]$'de $\aleph_1$'dir. Bunlar $M$'nin kardinalleridir, ama $M[G]$'nin kardinalleri değildir.

Demek ki $\mathbb{P}$, $M$'de sayılabilir zincir koşulunu (ccc) sağlamaz. Bunu doğrudan görebiliriz. Her $x \in 2^\omega \cap M$ için $p_x$, tanım kümesi $\omega$ olan ve $p_x(n) = x(n)$ eşitliğini sağlayan koşul olsun. Bu koşulların herhangi ikisi bağdaşmaz ve bunlardan $2^{\aleph_0}$ tane vardır.
:::

Tablo, bu bölümün iki kısmi sıralı kümesini karşılaştırır.

| | $\operatorname{Fn}(\omega_2 \times \omega, 2)$ | $\operatorname{Fn}(\omega_1, 2, \omega_1)$ |
|---|---|---|
| bir koşulun büyüklüğü | sonlu | sayılabilir |
| antizincirler | sayılabilir | bazılarının büyüklüğü $2^{\aleph_0}$ |
| azalan bir $(p_n)$ dizisinin birleşimi | her zaman bir koşul değil | her zaman bir koşul |
| yeni gerçek sayılar | $\aleph_2$ ya da daha fazla | hiç yok |
| $\omega_1$ kardinal kalır, çünkü | antizincirler küçüktür | dizilerin alt sınırları vardır |
| $M[G]$'de CH | yanlış | doğru |

Bunlar $\omega_1$'i korumanın iki ana yoludur. Birincisi bir sorunun kaç cevabı olduğunu denetler. İkincisi bir koşulun sayılabilir sayıda soruyu cevaplamasını sağlar. Kısım 7.4 ikinci yolu bütün kardinaller için inceler.

## CH'nin tutarlı olduğunun iki ispatı

@thm:fnam-consistency ile birlikte teorem şunu verir: *ZFC tutarlıysa CH ile birlikte ZFC de tutarlıdır.* Bu ispat $\mathbf{L}$'yi kullanmaz. Bölüm 3'ün ispatı bir noktada daha güçlüdür: ZF'den başlar ve seçim aksiyomunu da verir. Bu kısmın ispatı başka bir şey gösterir. ZFC'nin *her* sayılabilir geçişken modelinin, süreklinin değeri ne olursa olsun, aynı gerçek sayılara sahip olan ve CH'nin doğru olduğu bir genişlemesi vardır. Demek ki $M$'nin gerçek sayıları CH'ye karar vermez. Buna karar veren, onların bir listesinin olup olmadığıdır.

Artık ileri geri gidebiliriz. CH'nin yanlış olduğu bir $M$ ile başlayın, sayılabilir koşullarla CH'yi zorlayın, sonra sonlu koşullarla $\aleph_2$ satır ekleyin, sonra CH'yi yeniden zorlayın ve böyle devam edin. Her adım ZFC'nin sayılabilir geçişken bir modelidir ve CH'nin doğruluk değeri her adımda değişir.

::: pitfall
“Yeni gerçek sayı yok” demek “yeni küme yok” demek değildir. $g: \omega_1 \to 2$ fonksiyonu $M$'de değildir, bu yüzden $M[G]$'de $\omega_1$'in yeni alt kümeleri vardır. $g \restriction \beta$ parçası her $\beta < \omega_1$ için $M$'dedir. Yenilik yalnızca bütündedir.
:::

::: check chk:cnch-force-ch
1. Madde 2'nin ispatında neden her $\alpha$ için $g_\alpha \in M$ olur? Madde 1'i kullanın ya da yoğun bir küme verin.
2. $\operatorname{Fn}(\omega_1, 2, \omega_1)^M$ kümesinin koşullarından oluşan, $\omega_1$ uzunluğunda ve ortak bir genişlemesi olmayan azalan bir dizi bulun.
3. CH, $M$'de doğru olsun. $M$'de $\mathbb{P}$'nin kaç koşulu vardır?
4. Madde 1'in ispatında $\operatorname{Fn}(\omega, 2)$ için ne ters gider?
:::
