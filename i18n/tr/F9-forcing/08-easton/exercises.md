---
title: Alıştırmalar
source: content/F9-forcing/08-easton/exercises.md
source_hash: "14aea214"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu alıştırmalarda $M$, ZFC'nin sayılabilir geçişken bir modelidir.

::: exercise exr:east-second-value {level=1}
$2^{\aleph_0} = \aleph_4$ olsun. İki yasa $\aleph_3$, $\aleph_4$, $\aleph_5$, $\aleph_\omega$, $\aleph_{\omega + 1}$, $\aleph_{\omega_1}$ ve $\aleph_{\omega_2}$ kardinallerinden hangilerine $2^{\aleph_1}$ için izin verir? İzin verilen bütün değerleri betimleyin.
:::

::: exercise exr:east-omega-one {level=1}
$2^{\aleph_0} = \aleph_{\omega_1}$ eşitliğinin iki yasadan hiçbirini bozmadığını gösterin. $2^{\aleph_0}$'ın olabileceği daha küçük bir tekil kardinal var mıdır? İki yasanın $2^{\aleph_1}$ için izin verdiği en küçük değer nedir?
:::

::: exercise exr:east-cube {level=1}
$2^{\aleph_0} = \aleph_2$ olsun. $\aleph_2^{\aleph_0}$ ve $\aleph_3^{\aleph_0}$ değerlerini ZFC'de hesaplayın. Bütün $n \ge 2$ için $\aleph_n^{\aleph_0}$ nedir?
:::

::: exercise exr:east-bad-tables {level=1}
Şu dört plandan üçü Easton fonksiyonu değildir. Bunları bulun ve kofinalite yasasının hangi kardinal için sağlanmadığını söyleyin.

1. $E(\aleph_0) = \aleph_2$ ve $E(\aleph_1) = \aleph_{\omega_1}$.
2. Bütün $n \in \omega$ için $E(\aleph_n) = \aleph_{\omega_n}$.
3. Bütün $n \in \omega$ için $E(\aleph_n) = \aleph_{\omega_{n + 1}}$.
4. $E(\aleph_{\omega + 1}) = \aleph_{\omega_5 + \omega}$.
:::

::: exercise exr:east-upper-values {level=2}
$M$, $\kappa$, $\lambda$ ve $G$, @thm:east-one içindeki gibi olsun.

1. $\kappa = \aleph_2$ ve $\lambda = \aleph_{\omega_4}$ olsun. Bütün sonsuz $\mu$ kardinalleri için $M[G]$'deki $2^\mu$ değerini bulun.
2. $M[G]$'de $2^\mu \ne \mu^+$ koşulunu sağlayan $\mu$ kardinallerinin tam olarak $\kappa \le \mu < \lambda$ ve $\mu^+ \ne \lambda$ koşullarını sağlayan $\mu$'ler olduğunu gösterin.
:::

::: exercise exr:east-equal-powers {level=2}
$M$'de GCH doğru olsun. Genişlemede $2^{\aleph_0} = 2^{\aleph_1} = \aleph_2$ doğru olacak şekilde bir kısmi sıralı küme bulun. Bu modelde $\mathcal{P}(\omega)$'dan $\mathcal{P}(\omega_1)$'e birebir örten bir fonksiyon var mıdır?
:::

::: exercise exr:east-strict {level=2}
$2^{\aleph_0} < 2^{\aleph_1}$ olan ve CH'nin yanlış olduğu bir model arıyoruz.

1. Tanım kümesi iki elemanlı olan bir Easton fonksiyonuyla böyle bir model bulun.
2. Uygun bir $\lambda$ için, GCH'nin bir modeli üzerinde $\operatorname{Fn}(\lambda \times \omega, 2)$ ile böyle bir model bulun. Hangi $\lambda$'ları kullanabilirsiniz?
:::

::: exercise exr:east-size {level=2}
GCH doğru olsun ve $E$ bir Easton fonksiyonu olsun.

1. $\lambda \in \operatorname{dom}(E)$ olsun. $|\mathbb{P}_E^{\le \lambda}| = E(\lambda)$ olduğunu gösterin.
2. Bütün $n \in \omega$ için $E(\aleph_n) = \aleph_{n + 2}$ olsun. $|\mathbb{P}_E| = \aleph_{\omega + 1}$ olduğunu gösterin.
:::

::: exercise exr:east-constant {level=2}
1. $M$'de GCH doğru olsun. Aynı kardinallere sahip olan ve bütün $n \in \omega$ için $2^{\aleph_n} = \aleph_{\omega + 1}$ eşitliğinin sağlandığı bir genişleme bulun. Bu genişlemede $2^{\aleph_{\omega + 1}}$ değerini bulun.
2. ZFC'de şunu gösterin: bütün $n \in \omega$ için $2^{\aleph_n} = \aleph_{\omega + 1}$ ise $2^{\aleph_\omega} = \aleph_{\omega + 1}$ olur.
:::

::: exercise exr:east-strong-limit {level=2}
$\kappa$, kofinalitesi $\omega_1$ olan bir güçlü limit kardinal olsun ve bütün sonsuz $\mu < \kappa$ için $2^\mu = \mu^+$ olsun. $\kappa^{\aleph_1} = 2^\kappa = \kappa^+$ ve $\kappa^{\aleph_0} = \kappa$ olduğunu gösterin.
:::

::: exercise exr:east-konig-check {level=2}
@thm:cof-power-cof gereğince $\kappa^{\operatorname{cf}(\kappa)} > \kappa$ olur. @alg:east-calculator adımlarından doğrudan yararlanarak, adım 1'i geçen her tablo için algoritmanın cevabının bunu sağladığını gösterin. $\kappa = \aleph_\alpha$ için $\aleph_\beta = \operatorname{cf}(\aleph_\alpha)$ olsun ve cevabın $\alpha$'dan büyük olduğunu gösterin.
:::

::: exercise exr:east-gimel {level=2}
*Gimel fonksiyonu*, sonsuz bir $\kappa$ kardinalini $\kappa^{\operatorname{cf}(\kappa)}$ kardinaline gönderir. Bu fonksiyonun süreklilik fonksiyonunu belirlediğini ZFC'de gösterin:

1. $\kappa$ düzenli ise $2^\kappa = \kappa^{\operatorname{cf}(\kappa)}$ olur.
2. $\kappa$ tekil ve $\rho = 2^{<\kappa}$ olsun. En az bir $\mu < \kappa$ için $2^\mu = \rho$ ise $2^\kappa = \rho$ olur. Değilse $2^\kappa = \rho^{\operatorname{cf}(\rho)}$ olur.
:::

::: exercise exr:east-count-lists {level=2 compute=true}
1 ile 6 arasındaki dört indisten oluşan ve $\aleph_0, \aleph_1, \aleph_2, \aleph_3$ kardinallerinde iki yasayı sağlayan listeleri sayın.

1. $6^4$ listenin hepsini test eden bir program yazın.
2. Sayıyı elle bulun. $a_n(v)$, $\aleph_0, \dots, \aleph_n$ için son indisi $v$ olan iyi listelerin sayısı olsun. $a_{n + 1}(v)$ sayısını $a_n(u)$ sayılarından nasıl elde edersiniz?
:::

::: exercise exr:east-inaccessible {level=3}
$M$'de GCH doğru olsun ve $\theta$, $M$'nin ilk erişilemez kardinali olsun.

1. Aynı kardinallere sahip olan ve $\theta$'nın hem ilk erişilemez kardinal hem de GCH'nin sağlanmadığı en küçük sonsuz kardinal olduğu bir genişleme bulun.
2. Bütün düzenli $\kappa < \theta$ için $E(\kappa) = \kappa^{++}$ olsun ve $G$, $M$ üzerinde $\mathbb{P}_E^M$ için jenerik olsun. $\theta$, $M[G]$'de hâlâ erişilemez midir? $2^\theta$ değerini bulun.
:::

::: exercise exr:east-class-countable {level=3}
$\mathbb{P}$, $M$'deki, $\operatorname{dom}(p) \subseteq \mathrm{Ord}^M \times \omega$ olan ve bütün $(\alpha, n) \in \operatorname{dom}(p)$ için $p(\alpha, n) < \alpha$ koşulunu sağlayan bütün sonlu $p$ fonksiyonlarının sınıfı olsun. Sıralama $\supseteq$ bağıntısıdır. $G$, $\mathbb{P}$ üzerinde, $\mathbb{P}$'nin $M$'de parametrelerle tanımlanabilir olan her yoğun alt sınıfıyla kesişen bir filtre olsun ve $M[G]$ bütün adların değerlerinin kümesi olsun.

1. $M[G]$'nin her ordinalinin $M[G]$'de sayılabilir olduğunu gösterin.
2. $M$'nin bir $\beta$ ordinali için $G_\beta$, $\operatorname{dom}(p) \subseteq \beta \times \omega$ olan bütün $p \in G$ koşullarının kümesi olsun. $M[G_\beta]$'nın ZFC'nin bir modeli olduğunu ve $M[G]$'nin bu modellerin birleşimi olduğunu gösterin.
3. $\mathcal{P}(\omega)$'nın $M[G]$'de var olmadığını gösterin. Demek ki kuvvet kümesi aksiyomu sağlanmaz.
:::

::: exercise exr:east-silver-two {level=3}
Bütün $\alpha < \omega_1$ için $2^{\aleph_\alpha} = \aleph_{\alpha + 2}$ olsun. $2^{\aleph_{\omega_1}} \le \aleph_{\omega_1 + 2}$ olduğunu gösterin. Önce, büyüklüğü en çok $\kappa_\alpha^{++}$ olan $A_\alpha$ kümeleri için @lem:east-next-values benzeri bir lemma ispatlayın.
:::

::: exercise exr:east-increasing {level=4 source=shelah1994}
$\Pi$, $\omega$ üzerinde tanımlı ve bütün $n$ için $f(n) < \omega_n$ koşulunu sağlayan bütün $f$ fonksiyonlarının kümesi olsun. $f, g \in \Pi$ için, sonlu sayıda $n$ dışında bütün $n$ için $f(n) < g(n)$ ise $f <^* g$ yazın.

1. $B \subseteq \Pi$ ve $|B| \le \aleph_\omega$ olsun. Bütün $f \in B$ için $f <^* g$ olan bir $g \in \Pi$ bulun.
2. $\Pi$'de, bütün $\eta < \xi$ için $f_\eta <^* f_\xi$ olan bir $(f_\xi)_{\xi < \omega_{\omega + 1}}$ dizisi kurun.
3. $2^{\aleph_\omega} = \aleph_{\omega + 1}$ olduğunu varsayın. Diziyi, her $h \in \Pi$ en az bir $\xi$ için $h <^* f_\xi$ koşulunu sağlayacak şekilde seçebileceğimizi gösterin.
4. Madde 3 için verdiğimiz ispat, $2^{\aleph_\omega}$ üzerindeki varsayımı kullanır. Shelah, ZFC'de şunu ispatladı: öyle bir sonsuz $A \subseteq \omega$ kümesi vardır ki $n \in A$ olan $\omega_n$'lerin çarpımında, her iki özelliği de taşıyan $\omega_{\omega + 1}$ uzunluğunda bir dizi bulunur. Bunu kaynaktan okuyun. $C$, bu çarpımdaki fonksiyonların öyle bir kümesi olsun ki çarpımın her fonksiyonu, $C$'nin en az bir elemanına göre $<^*$ anlamında küçük olsun. Shelah'ın teoremini kullanarak $|C| \ge \aleph_{\omega + 1}$ olduğunu gösterin.
:::

::: exercise exr:east-lean {level=2 lean=true}
@prop:east-laws içindeki iki yasayı Mathlib yardımıyla Lean'de ispatlayın. Sonra ikinci yasadan $2^{\aleph_0} \ne \aleph_\omega$ olduğunu ispatlayın.
:::

## Konuşalım

- $2^{\aleph_0}$'ın neden $\aleph_{\omega + 1}$ olabileceğini ve neden $\aleph_\omega$ olamayacağını bir arkadaşınıza açıklayın.
- İki inşaatçı aynı evde çalışıyor ve biri ötekinin yaptığı işi bozuyor. Easton lemması iki kısmi sıralı küme hakkında ne söyler?
- *Öğretin.* @ex:east-table içindeki tabloyla, $\aleph_1$'deki bir değerin daha büyük kardinallerdeki değerleri nasıl değiştirdiğini gösterin.
- GCH doğal bir kural mıdır? Bu bölümdeki modellerden hangisi size doğal görünüyor ve neden?
- Proje: program için, tekil bir değer ve bir sıçrama içeren daha uzun bir tablo yazın ve programı çalıştırmadan önce on kuvvet için vereceği cevapları tahmin edin.
