---
title: İki gerçek sayı, bir milyon gerçek sayı, $\omega_2$ tane gerçek sayı
source: content/F9-forcing/06-independence-of-ch/01-cnch-opening.md
source_hash: "8a035465"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2 \times \omega$'dan $2$'ye giden sonlu kısmi fonksiyonları alın. Böyle bir koşul, iki satırlı bir tablonun sonlu sayıda elemanını belirler. Örneğin $p$ şu olsun:
$$ p = \{((0, 0), 1),\ ((0, 1), 0),\ ((1, 0), 1)\} . $$
Satır $0$'da ilk iki elemanı biliyoruz: $1$ ve $0$. Satır $1$'de ilk elemanı biliyoruz: $1$. Buraya kadar satırlar uyuşuyor. Şimdi $((1, 1), 1)$ ikilisini ekleyin. Daha güçlü bir koşul elde ederiz ve bu koşul, satırların sütun $1$'de farklı olduğunu söyler. (Daha güçlü bir koşulun *daha büyük* bir fonksiyon olduğunu hatırlayın. Daha az şeyi açık bırakır ve kısmi sıralı kümenin sıralamasında *daha küçük* olandır.)

## Önce iki satır, sonra birçok satır

Başka bir şey söylenmedikçe, bütün bölümde $M$, ZFC'nin sayılabilir geçişken bir modelidir. $G$, bu kısmi sıralı küme üzerinde $M$ üzerine jenerik olsun. Kısmi sıralı küme $\operatorname{Fn}(2 \times \omega, 2)$'dir ve $M$'dedir. $g = \bigcup G$ fonksiyonu bütün tabloyu doldurur (@prop:fpos-generic-function). İki satıra $g_0$ ve $g_1$ diyelim. $p$ ile yaptığımızı her koşulla yapabiliriz. Koşul sonludur, bu yüzden bir $n$ sütunu her iki satırda da boştur. Oraya satır $0$'da $0$, satır $1$'de $1$ koyarız. Demek ki satırları farklı yapan koşulların kümesi yoğundur. Bu küme $M$'dedir ve $G$ onunla kesişir. Dolayısıyla $M[G]$'de $g_0 \ne g_1$ olur.

Bir milyon satırlı bir tablo için her satır ikilisine bir yoğun küme gerekir. Bunlar yaklaşık $5 \cdot 10^{11}$ kümedir ve $G$ hepsiyle kesişir, çünkü $M$'deki her yoğun kümeyle kesişir. Bu akıl yürütmede hiçbir şey kaç satır olduğunu sormaz.

::: lemma lem:cnch-rows (Satırlardaki yeni gerçek sayılar)
$\kappa \in M$, $M$'nin sonsuz bir kardinali olsun. $G$, $\operatorname{Fn}(\kappa \times \omega, 2)$ üzerinde $M$ üzerine jenerik olsun, $g = \bigcup G$ olsun ve $\alpha < \kappa$ ile $n \in \omega$ için $g_\alpha(n) = g(\alpha, n)$ olsun.

1. $\alpha < \kappa$ olmak üzere $g_\alpha$ gerçek sayıları ikişer ikişer farklıdır.
2. Hiçbir $g_\alpha$, $M$'de değildir.

Böylece $M[G]$'de $\alpha \mapsto g_\alpha$ dönüşümü, $\kappa$'dan $2^\omega$ içine birebir bir fonksiyondur.
:::

::: proof
*Madde 1.* $\alpha \ne \beta$ olsun. En az bir $n$ için $p(\alpha, n) \ne p(\beta, n)$ olan $p$ koşullarının kümesi $M$'dedir. Bu küme yoğundur, çünkü $p$'nin hiçbir şey belirlemediği bir sütunu kullanabiliriz. Demek ki $G$ onunla kesişir.

*Madde 2.* $x \in 2^\omega$, $M$'de olsun. En az bir $n$ için $p(\alpha, n) \ne x(n)$ olan $p$ koşullarının kümesi $M$'dedir, çünkü $M$, $x$'i içerir. Bu küme yoğundur: $p(\alpha, n)$'nin belirlenmemiş olduğu bir $n$ alın ve $1 - x(n)$ değerini ekleyin. Demek ki $G$ onunla kesişir ve $g_\alpha \ne x$ olur.

$g$ fonksiyonu $M[G]$'dedir ve $M[G]$, ZFC'nin bir modelidir. Demek ki $\alpha \mapsto g_\alpha$ dönüşümü $M[G]$'dedir.
:::

Bölümün başındaki @fig:cnch-opening tabloyu ve bir koşulu gösterir.

## CH için çok mu fazla gerçek sayı var?

[[continuum-hypothesis]] şunu söyler: $2^{\aleph_0} = \aleph_1$, yani gerçek sayıların her sonsuz kümesi ya $\omega$'nın büyüklüğündedir ya da bütün doğrunun büyüklüğündedir. Onu yanlış yapmak için $\aleph_2$ tane farklı gerçek sayı isteriz. Bu yüzden $\kappa = \omega_2^M$ alın; bu, $M$'nin $\omega_2$ dediği ordinaldir. Lemma gereğince $M[G]$'de $\omega_2^M$'den $M[G]$'nin gerçek sayıları içine birebir bir dönüşüm vardır. Eğer $\omega_2^M$, $M[G]$ *içinde* de ikinci sayılamaz kardinalse, şu elde edilir:
$$ 2^{\aleph_0} \ge \aleph_2 \quad \text{şurada doğrudur: } M[G], $$
ve CH orada yanlıştır.

Tehlike bu “eğer”dedir. $\omega_2^M$ kümesi bir ordinaldir. Kardinal olmak, belli bir türden *hiçbir* dönüşüm olmaması demektir ve $M[G]$'de $M$'dekinden daha fazla dönüşüm vardır. Yeni bir dönüşüm $\omega$'dan $\omega_1^M$ üzerine örten olabilir. O zaman $\omega_2^M$ en çok $\omega_1^{M[G]}$ olurdu ve CH hakkında hiçbir şey ispatlamamış olurduk.

Bu boş bir korku değildir. $\operatorname{Fn}(\omega, \omega_1^M)$ kısmi sıralı kümesi, $\omega$'dan $\omega_1^M$ üzerine örten bir $g$ dönüşümü verir ve onun genişlemesinde $\omega_1^M$ sayılabilir bir ordinaldir. Bu kısmi sıralı kümenin bizimkinden farkı nedir? $M$'deki bir kişinin sorabileceği sorulara bakın.

- $\operatorname{Fn}(\omega, \omega_1^M)$ için şunu sorun: “$g(0)$ nedir?” $\alpha < \omega_1^M$ olmak üzere $\{(0, \alpha)\}$ koşulları $\aleph_1$ tane farklı cevap verir ve bunların herhangi ikisi bağdaşmaz.
- $\operatorname{Fn}(\kappa \times \omega, 2)$ için şunu sorun: “$g(5, 0)$ nedir?” İki cevap vardır. Şunu sorun: “Satır $5$'teki ilk $1$ hangi sütundadır?” Sayılabilir sayıda cevap vardır.

Farklı cevaplar bağdaşmayan koşullardan gelir. Bu yüzden cevapların sayısı en çok bir antizincirin büyüklüğü kadardır. Bu, sonraki iki kısım için hedefimizi verir:

- Kısım 6.2'de, her $\kappa$ için, $\operatorname{Fn}(\kappa \times \omega, 2)$'nin $M$'deki bütün antizincirlerinin $M$'de sayılabilir olduğunu gösteririz;
- Kısım 6.3'te böyle bir kısmi sıralı kümenin her kardinali kardinal olarak bıraktığını gösteririz.

::: pitfall
“$\kappa$, $M$'de büyüktür, bu yüzden $M$'ye sayılamaz sayıda gerçek sayı ekleriz” demeyin. Dışarıdan bakıldığında $\kappa$ sayılabilir bir ordinaldir, çünkü $M$ sayılabilir bir kümedir ve bu yüzden $M[G]$'de yalnızca sayılabilir sayıda gerçek sayı vardır. “$2^{\aleph_0} \ge \aleph_2$” önermesi, $M[G]$ *içinde* bir önermedir. $M[G]$'nin, kendi $\omega_1$'inden kendi gerçek sayıları üzerine örten hiçbir dönüşüm içermediğini söyler.
:::

::: check chk:cnch-opening
1. $p$, bu kısmın başındaki koşul olsun. Dört elemanlı kaç koşul $p$'yi genişletir, yalnızca $0$, $1$ ve $2$ sütunlarını kullanır ve satırları farklı yapar?
2. $\kappa$ satır için, sıfırlardan ve birlerden oluşan her sonlu dizinin bir $g_\alpha$ satırının başlangıcı olduğunu gösterin.
3. $\operatorname{Fn}(\kappa \times \omega, 2)$'nin $g$ fonksiyonu hakkında tam olarak dört cevabı olan bir soru söyleyin ve dört koşulu verin.
4. Şunlardan hangileri doğrudur: her kısmi sıralı küme için $\omega_1^M \le \omega_1^{M[G]}$; her kısmi sıralı küme için $\omega_1^M = \omega_1^{M[G]}$; $\omega_2^M$, $\mathbf{V}$'de sayılabilir bir kümedir?
:::
