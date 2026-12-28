---
title: Gerçek sayıların iki inşası
source: content/N1-calculus/01-real-numbers/08-constructions-of-r.md
source_hash: "6d763585"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:reals-real-numbers, tam ve sıralı bir cismin var olduğunu güvene dayanarak kabul eder. Bu kısım, bu güvene gerek olmadığını gösterir: tam ve sıralı bir cisim $\mathbb{Q}$'dan inşa edilebilir ve bu cisim tektir. İki klasik inşayı özet olarak veriyoruz. Her birini eksiksiz kontrol etmek birkaç sayfa tutar ve alıştırmalar sizi inşalardan biri boyunca yönlendirir. Ciltte bundan sonraki hiçbir şey bu kısma dayanmaz.

## Dedekind kesimleri

Richard Dedekind inşasını 1858'de, Zürih'te analiz dersi verirken ve doğrunun tamlığını öğrencilerine gerekçelendiremezken buldu. İnşayı 1872'de yayımladı [@dedekind1872]. Fikir şudur: bir gerçek sayı, hangi rasyonel sayıların onun altında kaldığını bildiğinizde bilinir. O hâlde gerçek sayıyı, bu rasyonel sayılar kümesi olarak tanımlayın.

::: definition def:reals-dedekind-cut (Dedekind kesimi)
Aşağıdaki koşulları sağlayan bir $\alpha \subseteq \mathbb{Q}$ kümesine **Dedekind kesimi** (Dedekind cut) denir:

1. $\alpha$ boş değildir ve $\alpha \neq \mathbb{Q}$;
2. $p \in \alpha$ ve $q < p$ rasyonel ise $q \in \alpha$;
3. $\alpha$'nın en büyük elemanı yoktur.
:::

::: lean def:reals-dedekind-cut
:::

Bir kesim, $-\infty$'a doğru inen ve üstten açık olan bir rasyonel sayı ışınıdır. Her $r$ rasyonel sayısı $r^* = \{ q \in \mathbb{Q} : q < r \}$ kesimini verir.
$$ \sqrt{2}^{\,*} = \{ q \in \mathbb{Q} : q \le 0 \text{ ya da } q^2 < 2 \} $$
kümesi de @prop:reals-rationals-gap gereğince bir kesimdir ve hiçbir $r^*$ biçiminde değildir: onun üstündeki rasyonel sayıların en küçük elemanı yoktur. @fig:reals-dedekind-cut her iki türü de çiziyor.

::: figure fig:reals-dedekind-cut {fig=n1-dedekind-cut width=1}
İki Dedekind kesimi. (a) $r = 3/2$ rasyonel sayısının $r^*$ kesimi: $3/2$'nin altındaki rasyonel sayılar ve onların üstünde geri kalanlar; geri kalanların en küçük elemanı $3/2$'dir. (b) $\sqrt{2}$'nin kesimi: $q \le 0$ olan ya da $q^2 < 2$ olan rasyonel sayılar. Burada iki parçanın da $\mathbb{Q}$ içinde bir uç noktası yoktur; kesimin kendisi boşluğu doldurur.
:::

$\mathbb{R}$, bütün kesimlerin kümesi olsun. Sıralama kapsama bağıntısıdır: $\alpha$, $\beta$'nın öz alt kümesi olduğunda $\alpha < \beta$ yazarız. Tamlık artık neredeyse bedavadır. $A$, bir $\beta$ kesimi tarafından üstten sınırlı, boş olmayan bir kesimler kümesi olsun. O zaman $A$'daki bütün kesimlerin birleşimi olan $\gamma$ bir kesimdir, her $\alpha \in A$ kesimini kapsar ve her üst sınırın içinde kalır. Yani $\gamma = \sup A$ olur. Toplam $\alpha + \beta = \{ p + q : p \in \alpha, q \in \beta \}$ kümesidir. Çarpım için işaretlere dikkat etmek gerekir. Pozitif kesimler için çarpım, $p \in \alpha$, $q \in \beta$ ve $p, q > 0$ olmak üzere $pq$ çarpımlarının ve $\le 0$ olan bütün rasyonel sayıların kümesidir. İş, @def:reals-ordered-field içindeki on bir aksiyomun kontrol edilmesindedir; en çok da negatiflerin ve terslerin varlığında. Rudin her adımı verir [@rudin1976, Bölüm 1, ek] ve @exr:reals-dedekind onu izler.

## Cauchy dizileri

Georg Cantor ve Charles Méray, sırasıyla 1872 ve 1869'da, öteki doğal görüşü benimsedi: bir gerçek sayı, bir rasyonel sayı dizisinin yaklaştığı şeydir. $1, 1.4, 1.41, 1.414, \dots$ gibi bir dizinin terimleri, rasyonel bir limit olmamasına rağmen birbirine yaklaşır. Bölüm 3 bu tür dizilere Cauchy dizisi der. Bu durumda gerçek sayı, rasyonel sayıların Cauchy dizilerinin bir sınıfı olarak tanımlanır; farkı 0'a yakınsayan iki dizi aynı sınıftadır. İşlemler terim terim yapılır ve tamlık, bu yeni sayıların her Cauchy dizisinin bir limiti olduğu teoremine dönüşür.

Bu inşayı kurmak Dedekind'inkinden daha uzundur, ama başka ortamlara genişler: sayı teorisindeki $p$-adik sayılar ve sonraki ciltlerdeki bir metrik uzayın tamlaması gibi. Bu kitabın biçimsel yanının kullandığı Lean kütüphanesi Mathlib, gerçek sayılarını bu yolla kurar.

## Adlandırma farkıyla tek bir cisim

İki inşa farklı nesneler verir: bir kesim rasyonel sayıların bir kümesidir, bir dizi sınıfı ise dizilerin bir kümesidir. Ama önem taşıyan her bakımdan aynı sıralı cismi verirler.

::: proposition prop:reals-unique-field (Tam ve sıralı cismin tekliği)
$F$ ve $G$ tam ve sıralı cisimler olsun. $\phi(x + y) = \phi(x) + \phi(y)$ ve $\phi(xy) = \phi(x)\phi(y)$ olan ve $x < y$ iken $\phi(x) < \phi(y)$ sağlayan tek bir $\phi : F \to G$ birebir örten fonksiyonu vardır.
:::

::: proof
Özetini veriyoruz; @exr:reals-unique-outline bir kısmını doldurur. Her sıralı cisim $\mathbb{Q}$'nun bir kopyasını içerir (@ex:reals-no-order). Önermedeki gibi bir $\phi$, $1$'i $1$'e göndermelidir, dolayısıyla $1 + 1$'i $1 + 1$'e gönderir. Sonuçta $F$'deki her $p/q$ rasyonel sayısını $G$'deki $p/q$ rasyonel sayısına gönderir. İki cisim de Arşimet özelliğine sahiptir (@thm:reals-archimedean ispatına göre), bu yüzden her $x \in F$ için $\{ q \in \mathbb{Q} : q < x \}$ kümesinin $F$ içindeki supremumu, @thm:reals-rationals-dense gereğince $x$'tir. Sırayı koruyan bir $\phi$, $x$'i aynı rasyonel sayıların $G$ içindeki supremumuna göndermelidir. Yani $\phi$ tektir. Varlık için $\phi(x)$'i bu biçimde tanımlayın ve bunun toplamı, çarpımı ve sırayı koruyan birebir örten bir fonksiyon olduğunu kontrol edin.
:::

::: lean prop:reals-unique-field
:::

Demek ki hangi inşayı seçtiğimizin ya da hiçbirini seçip seçmediğimizin önemi yoktur. Herhangi iki tam ve sıralı cisim birbirinin kopyasıdır ve bütün teoremleri örtüşür. Bu cildin geri kalanının aksiyomlardan yola çıkmasının nedeni budur.

::: check chk:constructions-of-r
1. $\{ q \in \mathbb{Q} : q \le 1 \}$ bir Dedekind kesimi midir? Varsa hangi kural sağlanmıyor?
2. İki rasyonel kesimin $r^* + s^*$ toplamı hangi kesimdir?
3. @prop:reals-unique-field ispatında rasyonel sayıların yoğunluğu nerede devreye giriyor?
:::
