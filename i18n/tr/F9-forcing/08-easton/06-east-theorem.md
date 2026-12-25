---
title: Easton teoremi
source: content/F9-forcing/08-easton/06-east-theorem.md
source_hash: "31b06242"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

GCH'nin bir modeli üzerinde Easton çarpımıyla zorlama yaparız. Çarpımı her düzenli $\lambda$'da iki parçaya keser ve Easton lemmasını uygularız. Önce son iki kısmın birlikte ne verdiğini yazalım.

::: corollary cor:east-low (λ üzerindeki fonksiyonlar alt parçadan gelir)
GCH $M$'de doğru olsun, $E \in M$, $M$'de bir Easton fonksiyonu olsun ve $G$, $\mathbb{P} = \mathbb{P}_E^M$ üzerinde $M$'ye göre jenerik olsun. $\lambda$, $M$'nin sonsuz bir düzenli kardinali ve $G^{\le \lambda} = G \cap \mathbb{P}^{\le \lambda}$ olsun. O zaman $\lambda$'dan ordinallere giden ve $M[G]$'de olan her fonksiyon $M[G^{\le \lambda}]$'dedir.
:::

::: proof
@lem:east-split, madde 1 gereğince $G$'yi $G^{\le \lambda} \times G^{> \lambda}$ olarak yazabiliriz. Bu filtre $\mathbb{P}^{\le \lambda} \times \mathbb{P}^{> \lambda}$ üzerinde $M$'ye göre jeneriktir. Madde 2 ve 3 gereğince iki çarpan @lem:east-easton için gereken varsayımları sağlar. O lemmanın 2. maddesi iddianın kendisidir.
:::

Teorem, Kısım 8.1'deki soruyu yanıtlar. Ayrıca $E$'nin hakkında hiçbir şey söylemediği düzenli kardinallerdeki değeri de verir.

::: theorem thm:east-easton (Easton)
GCH $M$'de doğru olsun, $E \in M$, $M$'de bir Easton fonksiyonu olsun ve $G$, $\mathbb{P} = \mathbb{P}_E^M$ üzerinde $M$'ye göre jenerik olsun.

1. $M$ ve $M[G]$ aynı kardinallere ve aynı kofinalitelere sahiptir.
2. Her $\kappa \in \operatorname{dom}(E)$ için $M[G]$'de $2^\kappa = E(\kappa)$ olur.
3. $\kappa$, $\operatorname{dom}(E)$'de olmayan sonsuz bir düzenli kardinal olsun. O zaman $M[G]$'deki $2^\kappa$, $\operatorname{cf}(\nu) > \kappa$ koşulunu ve $\mu < \kappa$ olan bütün $\mu \in \operatorname{dom}(E)$ için $\nu \ge E(\mu)$ koşulunu sağlayan en küçük $\nu > \kappa$ kardinalidir.
:::

Bu teorem için ve ayrıca onun bir sonraki kısımda verilen, kardinallerin bir sınıfıyla kurulan biçimi için **Easton teoremi** (Easton's theorem) adı kullanılır.

::: proof
*Madde 1.* $M$'nin sayılamaz her düzenli kardinali $\delta$'nın $M[G]$'de düzenli olduğunu göstermek yeter. O zaman $M$'nin bütün ardıl kardinalleri korunur ve kardinallerin limitleri de kardinaldir. $\operatorname{cf}^M(\gamma) = \delta$ ise $\gamma$'nın $M[G]$'deki kofinalitesi $\delta$'nınkiyle aynıdır ve bu $\delta$'dır.

$\delta$'nın $M[G]$'de düzenli olmadığını varsayalım ve $\lambda = \operatorname{cf}^{M[G]}(\delta) < \delta$ olsun. O zaman $\lambda$, $M[G]$'de, dolayısıyla daha küçük olan $M$ modelinde de sonsuz bir düzenli kardinaldir. $f : \lambda \to \delta$, $M[G]$'de görüntü kümesi sınırsız olan bir fonksiyon olsun. @cor:east-low gereğince $f \in M[G^{\le \lambda}]$ olur. @lem:east-split gereğince $\mathbb{P}^{\le \lambda}$ kısmi sıralı kümesi $M$'de $\lambda^+$-zincir koşulunu sağlar. $\delta$ kardinali $M$'de düzenlidir ve $\delta \ge \lambda^+$ olur. Öyleyse @thm:pcar-cc gereğince $\delta$, $M[G^{\le \lambda}]$'de düzenlidir. Bu, $f$ ile çelişir.

*Madde 2 ve 3.* $\kappa$ sonsuz bir düzenli kardinal olsun. $M$'de $\nu$, şu koşulları sağlayan en küçük kardinal olsun:
$$ \nu > \kappa, \qquad \operatorname{cf}(\nu) > \kappa, \qquad \nu \ge E(\mu) \text{ şu elemanların hepsi için: } \mu \in \operatorname{dom}(E) \text{ ve } \mu \le \kappa . $$ {#eq:east-next}
Böyle kardinaller vardır, çünkü yeterince büyük bir kardinalin ardılı bunlardan biridir. $\kappa \in \operatorname{dom}(E)$ ise $\nu = E(\kappa)$ olur: $E(\kappa)$ kardinali üç özelliği de taşır ve üçüncü özellik $\nu \ge E(\kappa)$ verir. $\kappa \notin \operatorname{dom}(E)$ ise $\nu$, madde 3'teki kardinaldir. Öyleyse $M[G]$'de $2^\kappa = \nu$ olduğunu göstermemiz gerekir. Madde 1 gereğince $\nu$'nün özellikleri $M$'de ve $M[G]$'de aynı anlama gelir.

*Üst sınır.* @cor:east-low gereğince $\kappa$'nın $M[G]$'deki bütün alt kümeleri $M[G^{\le \kappa}]$'dedir. Onları orada sayarız. $\operatorname{dom}(E)$'nin hiçbir $\mu \le \kappa$ elemanı yoksa alt parça aşikârdır ve $M[G^{\le \kappa}] = M$ olur. Bu durumda $\nu = \kappa^+$ olur ve bu, $M$'deki $2^\kappa$'dır.

Diğer durumda $M$'de çalışır ve $\mathbb{P}^{\le \kappa}$'nın koşullarını sayarız. @lem:east-split ispatındaki gibi, bir $p$ koşulu büyüklüğü $\kappa$'dan küçük olan bir $\hat p$ fonksiyonu verir. Bu fonksiyonun tanım kümesi, $\mu \in \operatorname{dom}(E)$, $\mu \le \kappa$, $\alpha < E(\mu)$ ve $\xi < \mu$ olan $(\mu, \alpha, \xi)$ üçlülerinin $I$ kümesinin bir parçasıdır. Bütün $E(\mu)$'ler en çok $\nu$ olduğundan $|I| \le \nu$ olur. @prop:cof-gch-powers ve $\operatorname{cf}(\nu) > \kappa$ gereğince $\nu^\kappa = \nu$ olur. Öyleyse en çok $\nu$ tane $\hat p$ fonksiyonu vardır. $p$ koşulu, $\hat p$ ve $\operatorname{dom}(p)$ ile belirlenir ve en çok $2^\kappa = \kappa^+ \le \nu$ tane tanım kümesi vardır. Dolayısıyla $|\mathbb{P}^{\le \kappa}| \le \nu$ olur. Bu kısmi sıralı küme $\kappa^+$-zincir koşulunu sağlar. @prop:pcar-power-bound gereğince $M[G^{\le \kappa}]$ modelinde $2^\kappa \le |\nu^\kappa| = \nu$ doğrudur. Öyleyse aynısı $M[G]$'de de doğrudur.

*Alt sınır.* $\mu \in \operatorname{dom}(E)$ ve $\mu \le \kappa$ olsun. $g_\mu$, $p \in G$ ve $\mu \in \operatorname{dom}(p)$ olan bütün $p(\mu)$'lerin birleşimi olsun. $\alpha < \beta < E(\mu)$ olsun. Bir $p(\mu)$ parçasının $\mu$'den az elemanı vardır, bu yüzden onu yeni bir $\xi < \mu$ yerinde, $(\alpha, \xi)$'de 0 ve $(\beta, \xi)$'de 1 değeriyle genişletebiliriz. Öyleyse $\alpha$ ve $\beta$ satırlarını farklı yapan koşullar yoğundur ve $g_\mu$'nün $E(\mu)$ tane farklı satırı vardır. Aynı yolla $g_\mu$, $E(\mu) \times \mu$'nün tamamında tanımlıdır. Madde 1 gereğince $E(\mu)$ ordinali $M[G]$'de bir kardinaldir. Öyleyse $M[G]$'de $2^\kappa \ge 2^\mu \ge E(\mu)$ olur. Cantor teoremi ve kofinalite yasası gereğince $2^\kappa$, @eq:east-next içindeki üç özelliğin hepsini taşır. Dolayısıyla $2^\kappa \ge \nu$ olur.
:::

Madde 1'in tekil kardinallerin ardıllarını da içerdiğine dikkat edin. Örneğin $\aleph_\omega$'da bir alt parça olmadığı hâlde $\aleph_{\omega + 1}$ korunur. Kofinalitesi $\aleph_n$ olsaydı, $\aleph_n$'deki kesim çelişkiyi verirdi.

::: example ex:east-lists-true (Kısım 8.1'deki listeler)
$M$, GCH'nin bir modeli olsun.

- $(3, 5, 5, 7)$ listesi. Teorem $2^{\aleph_0} = \aleph_3$, $2^{\aleph_1} = 2^{\aleph_2} = \aleph_5$ ve $2^{\aleph_3} = \aleph_7$ verir. Madde 3 gereğince ayrıca $n = 4, 5, 6$ için $2^{\aleph_n} = \aleph_7$ ve $n \ge 7$ için $2^{\aleph_n} = \aleph_{n + 1}$ elde ederiz.
- Kısım 8.3'teki iki değer. $E(\aleph_0) = \aleph_3$ ve $E(\aleph_1) = \aleph_5$ için $\aleph_0, \dots, \aleph_5$ kardinallerinin kuvvetleri $\aleph_3, \aleph_5, \aleph_5, \aleph_5, \aleph_5, \aleph_6$ olur. Bu, @prop:east-order ile uyumludur.
- $(\omega_1, \omega_1 + 1, \omega_1 + 1, \omega_1 + 1)$ listesi. Daha azıyla da başlayabiliriz. $E$'nin tanım kümesi $\{\aleph_0\}$ ve değeri $E(\aleph_0) = \aleph_{\omega_1}$ olsun. Madde 3 gereğince $2^{\aleph_1}$ değeri, $\operatorname{cf}(\nu) > \aleph_1$ olan en küçük $\nu \ge \aleph_{\omega_1}$'dir. Bu, $\aleph_{\omega_1 + 1}$'dir.
:::

## GCH ilk nerede bozulur?

::: example ex:east-first-failure (Dört modelde GCH'nin ilk bozulduğu yer)
Bu modellerin her birinde $2^\kappa \ne \kappa^+$ olan en küçük sonsuz $\kappa$ kardinalini arıyoruz. GCH'nin bir modeli üzerinde zorlama yaparız.

| Easton fonksiyonu | GCH'nin ilk bozulduğu yer |
|---|---|
| $E(\aleph_0) = \aleph_3$, $E(\aleph_1) = \aleph_5$ | $\aleph_0$ |
| $E(\aleph_3) = \aleph_5$ | $\aleph_3$ |
| $E(\aleph_{\omega + 1}) = \aleph_{\omega + 3}$ | $\aleph_{\omega + 1}$ |
| $E(\aleph_1) = \aleph_2$, $E(\aleph_2) = \aleph_{\omega_1 + 1}$ | $\aleph_2$ |

Üçüncü satırda $2^{\aleph_n} = \aleph_{n + 1}$ kuvvetleri ve ayrıca $2^{\aleph_\omega} = \aleph_{\omega + 1}$, GCH'deki gibidir. Kısmi sıralı kümenin tek bir koordinatı vardır ve küme $\aleph_{\omega + 1}$-kapalıdır. Öyleyse @thm:pcar-closed gereğince $\aleph_\omega$'ya kadar, $\aleph_\omega$ dahil, hiçbir kardinal yeni bir alt küme kazanmaz.
:::

İlk bozulma tekil bir kardinalde olabilir mi? Easton'ın modellerinde olamaz, çünkü @prop:east-singular, GCH $\kappa$'nın altında geçerliyse tekil bir $\kappa$'da $2^\kappa = \kappa^+$ verecektir. Başka modeller için soru çok daha zordur. Kısım 8.8 bu soruya geri döner.

## Bir tutarlılık sonucu olarak teorem

@thm:east-easton sayılabilir geçişken bir modelden başlar. Bölüm 6'daki gibi, yalnızca ZFC'nin tutarlı olduğunu varsayan bir önerme istiyoruz. O zaman $E$ bir formülle verilmelidir. Bir formül farklı modellerde farklı kümeler tanımlayabilir. Formülü $\mathbf{L}$'de okuruz, çünkü zorlama yaptığımızda $\mathbf{L}$ değişmez.

::: corollary cor:east-consistency (Tutarlılık biçimi)
$\varepsilon(x, y)$ öyle bir formül olsun ki ZFC ve $\mathbf{V} = \mathbf{L}$ şunu ispatlasın: “$\varepsilon(x, y)$ olan $(x, y)$ ikilileri bir küme oluşturur ve bu küme bir Easton fonksiyonudur”. ZFC tutarlıysa, ZFC aşağıdaki iki cümleyle birlikte de tutarlıdır.

- $\mathbf{L}$ ve $\mathbf{V}$ aynı kardinallere sahiptir.
- $\varepsilon(\kappa, \nu)$ $\mathbf{L}$'de doğruysa $2^\kappa = \nu$ olur.
:::

::: proof
@thm:fnam-consistency teoreminin, ispatından sonraki metindeki gibi, $\mathbf{V} = \mathbf{L}$ ile birlikte ZFC temel teorisi için olan biçimini kullanırız. @thm:gchl-consistency gereğince, ZFC tutarlıysa bu teori de tutarlıdır ve GCH'yi ispatlar. $M$, bu teorinin yeterince uzun sonlu bir parçasının sayılabilir geçişken bir modeli olsun. $\varepsilon$ formülü $M$'de bir $E \in M$ Easton fonksiyonu tanımlar. $G$, $\mathbb{P}_E^M$ üzerinde $M$'ye göre jenerik olsun.

$M$ ve $M[G]$ modelleri aynı ordinallere sahiptir. Öyleyse aynı inşa edilebilir kümelere sahiptirler (@prop:cstr-l-absolute) ve $M[G]$ anlamındaki $\mathbf{L}$, $M$'dir. @thm:east-easton gereğince $M[G]$ modeli $M$ ile aynı kardinallere sahiptir ve $\kappa \in \operatorname{dom}(E)$ için bu modelde $2^\kappa = E(\kappa)$ doğrudur. Öyleyse her iki cümle de $M[G]$'de doğrudur.
:::

$\varepsilon$, $(3, 5, 5, 7)$ gibi bir indis listesinden söz ediyorsa, sonuçta $\mathbf{L}$'yi unutabiliriz. İki model aynı kardinallere sahiptir, bu yüzden $\aleph_n$ her ikisinde de aynı kardinaldir. Öyleyse ZFC tutarlıysa $2^{\aleph_0} = \aleph_3$, $2^{\aleph_1} = 2^{\aleph_2} = \aleph_5$ ve $2^{\aleph_3} = \aleph_7$ olması tutarlıdır. Aynısı, iki yasayı sağlayan dört doğal sayılık her liste için ve ayrıca bütün $n \in \omega$ için $2^{\aleph_n} = \aleph_{n + 2}$ gibi bir kural için de doğrudur.

Öyleyse ZFC tutarlıysa, iki yasa, ZFC'nin $\aleph_0$ ile $\aleph_3$ arası için ispatladığı, sonlu indisler üzerindeki yegâne kısıtlamadır. Bu, Cilt F3'teki @rem:cof-easton açıklamasının söz verdiği ispattır; düzenli kardinallerin bir kümesi için geçerlidir. O açıklama aynı anda bütün düzenli kardinallerden de söz eder, bir sonraki kısım da öyle.

::: check chk:east-theorem
1. $E(\aleph_0) = \aleph_2$ ve $E(\aleph_2) = \aleph_{\omega_3}$ olsun. $M[G]$'de $2^{\aleph_1}$, $2^{\aleph_3}$ ve $2^{\aleph_4}$ değerlerini bulun.
2. İspatın hangi parçası $E$'nin değerlerinin azalmadığını kullanır?
3. $\mathbb{P}_E$, bir $\theta$ kardinali için $\theta$-zincir koşulunu sağlayan bir kısmi sıralı küme midir? Kısmi sıralı kümenin büyüklüğünden böyle bir kardinal bulun.
4. $E(\aleph_{\omega + 1}) = \aleph_{\omega + 3}$ yegâne değer olsun. Bütün $2^{\aleph_n}$'ler neden $M$'deki gibidir?
:::
