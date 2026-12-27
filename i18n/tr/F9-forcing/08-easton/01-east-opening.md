---
title: Kuvvetler neler olabilir?
source: content/F9-forcing/08-easton/01-east-opening.md
source_hash: "579d95ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her sonsuz $\kappa$ kardinali için bir $2^\kappa$ kardinali vardır: $\mathcal{P}(\kappa)$ kümesinin büyüklüğü. Her sonsuz $\kappa$ kardinalini $2^\kappa$'ya gönderen sınıf fonksiyonuna **süreklilik fonksiyonu** (continuum function) denir. GCH (@def:cof-gch), bu fonksiyonun her kardinali ardılına gönderdiğini söyler. GCH olmadan ne biliyoruz?

## Dört değerli bir oyun

Şu oyunu oynayın. Dört sonsuz kardinal seçin. Sonra ZFC'nin, bu kardinallerin şu değerler olduğu bir modelini bulmaya çalışın:
$$ 2^{\aleph_0}, \quad 2^{\aleph_1}, \quad 2^{\aleph_2}, \quad 2^{\aleph_3} . $$
Bir seçimi dört indisten oluşan bir liste olarak yazarız. $(1, 2, 3, 4)$ listesi $2^{\aleph_0} = \aleph_1$, $2^{\aleph_1} = \aleph_2$ ve böyle devam eder demektir. Yani bu, GCH'nin listesidir. $(3, 5, 5, 7)$ listesi $2^{\aleph_0} = \aleph_3$, $2^{\aleph_1} = 2^{\aleph_2} = \aleph_5$ ve $2^{\aleph_3} = \aleph_7$ demektir.

Bazı listeler hemen kaybeder. $(4, 3, 4, 5)$ için $2^{\aleph_1} < 2^{\aleph_0}$ olması gerekirdi, ama $\omega$'nın her alt kümesi $\omega_1$'in bir alt kümesidir. $(2, 2, 2, 4)$ için Cantor'a aykırı olarak $2^{\aleph_2} = \aleph_2$ olması gerekirdi. Bu türden bütün nedenler iki yasada toplanır.

::: proposition prop:east-laws (İki yasa)
$\kappa$ ve $\lambda$ sonsuz kardinaller olsun.

1. $\kappa \le \lambda$ ise $2^\kappa \le 2^\lambda$ olur.
2. $\operatorname{cf}(2^\kappa) > \kappa$.
:::

::: proof
*Madde 1.* $\kappa \le \lambda$ ise $\mathcal{P}(\kappa) \subseteq \mathcal{P}(\lambda)$ olur. *Madde 2*, @cor:cof-cof-power sonucudur.
:::

Bunlara sıra yasası ve kofinalite yasası deriz. Düzenli ve tekil bütün sonsuz kardinaller için geçerlidirler. Kofinalite yasası Cantor teoremini içerir: $\mu$ sonsuz bir kardinal ise $\operatorname{cf}(\mu) \le \mu$ olur, dolayısıyla $\operatorname{cf}(\mu) > \kappa$ eşitsizliği $\mu > \kappa$ verir.

İkinci yasa bir indis hakkında ne söyler? @prop:cof-aleph-omega gereğince, bir $\alpha$ limit ordinali için $\operatorname{cf}(\aleph_\alpha) = \operatorname{cf}(\alpha)$ olur. $\alpha = 0$ için ve ardıl bir $\alpha$ için $\aleph_\alpha$ kardinali düzenlidir (@thm:cof-successor-regular). Böylece yasanın $\aleph_n$'de hangi değerlere izin verdiğini okuyabiliriz (@fig:east-laws).

| Değer | Kofinalitesi | $2^{\aleph_n}$ için izin verilme koşulu |
|---|---|---|
| $\aleph_m$ | $\aleph_m$ | $m > n$ |
| $\aleph_\omega$ | $\aleph_0$ | hiçbir zaman |
| $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | her zaman |
| $\aleph_{\omega_1}$ | $\aleph_1$ | $n = 0$ |
| $\aleph_{\omega_2}$ | $\aleph_2$ | $n \le 1$ |
| $\aleph_{\omega_1 + \omega}$ | $\aleph_0$ | hiçbir zaman |

::: figure fig:east-laws {fig=f9-east-laws width=0.9}
$2^{\aleph_n}$ hangi değerleri alabilir? Her sütun bir $n$'ye aittir. Çarpı işaretli bir hücre kofinalite yasasınca yasaktır. Noktalar $(3, 5, 5, 7)$ listesini gösterir. Boyalı hücreler, bir önceki sütundaki noktayı bildiğimiz anda sıra yasasınca yasaktır.
:::

::: example ex:east-lists (Dört liste)
Dört listeyi iki yasayla test ediyoruz. @fig:east-laws bunların ilkini gösterir.

- $(3, 5, 5, 7)$. İndisler azalmaz. Kofinalite yasası $n$ yerinde $n$'den büyük bir indis ister ve $3 > 0$, $5 > 1$, $5 > 2$, $7 > 3$ olur. Her iki yasa da sağlanır.
- $(\omega + 1, \omega + 1, \omega + 1, \omega + 1)$. Dört değer eşittir, dolayısıyla sıra yasası geçerlidir. $\aleph_{\omega + 1}$ kardinali düzenlidir ve $\aleph_3$'ten büyüktür, dolayısıyla kofinalite yasası geçerlidir.
- $(\omega, 5, 5, 7)$. Bu liste her iki yasayı da bozar. $\operatorname{cf}(\aleph_\omega) = \aleph_0$ olduğundan $\aleph_\omega$, $2^{\aleph_0}$ olamaz. Ayrıca $\aleph_\omega > \aleph_5$ olduğundan değerler azalır.
- $(\omega_1, \omega_1, \omega_1 + 1, \omega_1 + 1)$. İlk değere izin vardır, çünkü $\operatorname{cf}(\aleph_{\omega_1}) = \aleph_1 > \aleph_0$ olur. İkincisine izin yoktur, çünkü yasa $\aleph_1$'den büyük bir kofinalite ister. $(\omega_1, \omega_1 + 1, \omega_1 + 1, \omega_1 + 1)$ listesi her iki yasayı da sağlar.
:::

Dört indisin hepsi sonlu ise test kofinalite gerektirmez. Liste azalmamalı ve $n$ yerindeki indis $n$'den büyük olmalıdır. @exr:east-count-lists alıştırmasında, indisleri 1 ile 6 arasında olan iyi listeleri sayarsınız.

## Ne soruyoruz

Bir yasayı bozan bir liste, ZFC'nin her modelinde olanaksızdır. Bir liste her iki yasayı da sağlıyorsa onun için bir model var mıdır? Yasalar bunu söylemez. Henüz kimsenin bulmadığı üçüncü bir yasa olabilirdi, örneğin “$2^{\aleph_0} = 2^{\aleph_1}$ ise $2^{\aleph_1} = 2^{\aleph_2}$ olur”.

ZFC tutarlı ise böyle bir yasa yoktur; ne dört kardinal için ne de bütün düzenli kardinaller için birlikte. Bu, bölümün ana teoremidir. Düzenli kardinaller için bir plan bir $E$ fonksiyonudur ve model, $E$'ye bağlı olan bir kısmi sıralı kümeden gelir. Bir değerle başlarız, sonra iki değer alırız.

Tekil kardinaller için iki yasa her şey değildir. Kofinalitesi sayılamaz olanlar için ZFC üçüncü bir yasayı ispatlar: Kısım 8.8'deki Silver teoremi.

## Uzlaşımlar

Bu bölümde $M$, ZFC'nin sayılabilir geçişken bir modelidir. Daha önce olduğu gibi, daha küçük bir koşul daha güçlü bir koşuldur ve $\mathbb{1}$ en büyük koşuldur. Çoğu kez $M$ içinde GCH ile çalışırız. ZFC'nin herhangi bir sayılabilir geçişken modeli varsa böyle bir $M$ vardır, çünkü $M$'nin $\mathbf{L}$ sınıfı böyle bir modeldir (@thm:gchl-gch). “Kardinal”, “düzenli” gibi sözcükler ve $2^\kappa$ modele bağlıdır, bu yüzden modelin adını belirtiriz. $M$ ve $M[G]$ aynı kardinallere ve kofinalitelere sahip olduğunda ilk iki sözcük her ikisinde aynı anlama gelir ve modelin adını yazmayabiliriz.

GCH'nin bir sonucu her kısımda kullanılır. $\kappa$ düzenli ise $2^{<\kappa} = \kappa$ olur; burada $2^{<\kappa}$, @eq:pcar-weak-power eşitliğindeki gibi, $\mu < \kappa$ kardinalleri için $2^\mu$ değerlerinin en küçük üst sınırıdır. $\kappa = \omega$ için bu, GCH olmadan da doğrudur. $\kappa > \omega$ ise her sonsuz $\mu < \kappa$ için $2^\mu = \mu^+$ en çok $\kappa$'dır ve $\mu^+$ kardinallerinin en küçük üst sınırı $\kappa$'dır.

::: check chk:east-opening
1. $(2, 2, 3, 4)$, $(1, 3, 2, 5)$, $(1, 2, \omega, \omega + 1)$ ve $(1, \omega_2, \omega_2 + 1, \omega_2 + 1)$ listelerinden hangileri her iki yasayı da sağlar?
2. $2^{\aleph_0} = \aleph_{\omega_1 \cdot 2}$ iki yasayla dışlanabilir mi? $2^{\aleph_1} = \aleph_{\omega_1 \cdot 2}$ dışlanabilir mi?
3. $2^{\aleph_4} = \aleph_5$ olsun. $2^{\aleph_0}$ ne olabilir?
4. Öyle $\kappa < \lambda$ sonsuz kardinalleri bulun ki $\lambda$'daki kofinalite yasası, $2^\kappa = 2^\lambda$ değeri hakkında $\kappa$'daki yasadan daha fazla bilgi versin.
:::
