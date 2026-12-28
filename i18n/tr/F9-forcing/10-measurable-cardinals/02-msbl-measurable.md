---
title: Ölçülebilir kardinaller
source: content/F9-forcing/10-measurable-cardinals/02-msbl-measurable.md
source_hash: "30657b8a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayılabilir kesişimler altında kapalı olan bir ultrafiltre, çok daha büyük kesişimler altında da kapalı olabilir. Buna, içinde bir kardinal geçen bir ad veriyoruz.

::: definition def:msbl-measurable (Ölçülebilir kardinal)
$\kappa$ sonsuz bir kardinal ve $U$, bir $S$ kümesi üzerinde bir ultrafiltre olsun. $U$'daki kümelerden oluşan ve $|I| < \kappa$ koşulunu sağlayan her $(A_i)_{i \in I}$ ailesi için $\bigcap_{i \in I} A_i \in U$ ise $U$'ya **κ-tam ultrafiltre** (κ-complete ultrafilter) denir.

*Sayılamaz* bir $\kappa$ kardinali için, $\kappa$ üzerinde temel olmayan $\kappa$-tam bir ultrafiltre varsa $\kappa$'ya **ölçülebilir kardinal** (measurable cardinal) denir.
:::

$\kappa$-tam tanımında $\kappa$'dan az sayıda kümeye izin verilir, $\kappa$ tane kümeye izin verilmez. Her ultrafiltre $\aleph_0$-tamdır, çünkü sonlu kesişimler altında kapalıdır. “Sayılabilir kesişimler altında kapalı” ile “$\aleph_1$-tam” aynı şeydir. Bunun için *sayılabilir tam* da deriz. Bir $A \in U$ kümesi için $A$ *büyüktür* ya da $A$'nın ölçüsü $1$'dir deriz; $U$'da olmayan kümelerin ölçüsü ise $0$'dır.

De Morgan yasalarına göre bir $U$ ultrafiltresi ancak ve ancak ölçüsü $0$ olan $\kappa$'dan az sayıda kümenin birleşiminin ölçüsü $0$ ise $\kappa$-tamdır (@exr:msbl-small-unions). Çoğunlukla şu biçimi kullanırız:

*Büyük bir küme* $\kappa$ *sayısından az parçaya bölünürse, parçalardan yalnız biri büyüktür.*

Parçalardan biri büyüktür, çünkü hepsinin ölçüsü $0$ olsaydı birleşimlerinin ölçüsü de $0$ olurdu. İki parça birden büyük olamaz, çünkü parçalar ayrıktır.

ZFC'nin hiçbir teoremi ölçülebilir bir kardinalin var olduğunu söylemez. Bu kısmın geri kalanında nedenini görüyoruz: böyle bir kardinal erişilemezdir.

## Sayılabilir tam bir ultrafiltresi olan en küçük kardinal

Ulam'ın sorusu yalnızca sayılabilir kesişimleri ister. Olumlu cevap veren en küçük kardinal çok daha fazlasını verir.

::: proposition prop:msbl-least (En küçük kardinal ölçülebilirdir)
Bir kümenin temel olmayan sayılabilir tam bir ultrafiltresi olduğunu varsayalım. $\kappa$, böyle bir kümenin en küçük kardinali olsun. O zaman $\kappa$ üzerindeki temel olmayan her sayılabilir tam ultrafiltre $\kappa$-tamdır. Dolayısıyla $\kappa$ ölçülebilirdir.
:::

::: proof
Kısım 10.1 gereğince $\kappa$ sayılamazdır. $U$, $\kappa$ üzerinde temel olmayan sayılabilir tam bir ultrafiltre olsun. $U$'nun $\kappa$-tam olmadığını varsayalım. O zaman öyle bir $\gamma < \kappa$ ve $\alpha < \gamma$ için ölçüsü $0$ olan öyle $N_\alpha$ kümeleri vardır ki $N = \bigcup_{\alpha < \gamma} N_\alpha$ kümesinin ölçüsü $1$'dir. $f : \kappa \to \gamma$ fonksiyonunu şöyle tanımlayalım. $\xi \in N$ ise $f(\xi)$, $\xi \in N_\alpha$ olan en küçük $\alpha$'dır. $\xi \notin N$ ise $f(\xi) = 0$'dır. $f^{-1}(\{\alpha\})$ kümesi, $\alpha > 0$ için $N_\alpha$ içinde, $\alpha = 0$ için $N_0 \cup (\kappa \setminus N)$ içinde kalır. Dolayısıyla her iki durumda da ölçüsü $0$'dır.

$D = \{X \subseteq \gamma : f^{-1}(X) \in U\}$ olsun. Ters görüntüler tümleyenleri ve kesişimleri korur, bu yüzden $D$, $\gamma$ üzerinde sayılabilir tam bir ultrafiltredir. Tek elemanlı hiçbir küme içermez, bu yüzden temel değildir. Demek ki $\kappa$'dan az elemanı olan bir kümenin böyle bir ultrafiltresi vardır; bu, $\kappa$'nın seçimiyle çelişir.
:::

İspat, bir ultrafiltreyi $f$ dönüşümü boyunca $\kappa$'dan $\gamma$'ya taşıdı. $D$ ultrafiltresi, $U$'nun $f$ altındaki *görüntüsüdür*. Onunla bir sonraki kısımda yeniden karşılaşacağız.

Demek ki Ulam'ın iki değer için sorusunun cevabı evet ise ölçülebilir bir kardinal vardır ve bu türden en küçük kümenin büyüklüğü ölçülebilirdir. Ölçülebilir kardinal yoksa cevap bütün kümeler için hayırdır.

## Ölçülebilir bir kardinal erişilemezdir

$\kappa$ üzerinde temel olmayan $\kappa$-tam bir $U$ ultrafiltresini sabit tutalım. Her $\{\xi\}$ kümesinin ölçüsü $0$'dır. $|A| < \kappa$ olan bir $A \subseteq \kappa$ kümesi, böyle kümelerden $\kappa$'dan az sayıda kümenin birleşimidir. Dolayısıyla onun da ölçüsü $0$'dır ve her büyük kümenin tam olarak $\kappa$ elemanı vardır.

::: theorem thm:msbl-inaccessible (Ölçülebilir kardinaller erişilemezdir)
Her ölçülebilir kardinal erişilemezdir.
:::

::: proof
$\kappa$ ve $U$ yukarıdaki gibi olsun. Tanım gereği $\kappa$ sayılamazdır.

*$\kappa$ düzenlidir.* Değilse, $\gamma < \kappa$ ve her $\alpha$ için $|A_\alpha| < \kappa$ olmak üzere $\kappa = \bigcup_{\alpha < \gamma} A_\alpha$ olur. Her $A_\alpha$ kümesinin ölçüsü $0$'dır. $U$ ultrafiltresi $\kappa$-tam olduğundan, sayısı $\kappa$'dan az olan bu kümelerin birleşimi olan $\kappa$'nın ölçüsü $0$'dır. Bu yanlıştır.

*$\kappa$ güçlü limittir.* Bir $\lambda < \kappa$ kardinalinin $2^\lambda \ge \kappa$ koşulunu sağladığını varsayalım. O zaman $\xi < \kappa$ için $\kappa$ tane farklı $s_\xi : \lambda \to 2$ fonksiyonu seçebiliriz. Her $\alpha < \lambda$ için $\kappa$ kümesi şu iki kümenin ayrık birleşimidir:
$$ \{\xi < \kappa : s_\xi(\alpha) = 0\} \quad \text{ve} \quad \{\xi < \kappa : s_\xi(\alpha) = 1\} . $$ {#eq:msbl-decision}
Bunlardan yalnız biri büyüktür. Ona $A_\alpha$ diyelim ve $t(\alpha) \in \{0, 1\}$ onun değeri olsun. Bu, bir $t : \lambda \to 2$ fonksiyonu tanımlar. $A = \bigcap_{\alpha < \lambda} A_\alpha$ kümesi $\lambda < \kappa$ tane büyük kümenin kesişimidir, bu yüzden büyüktür. Ama $\xi \in A$ olması, bütün $\alpha < \lambda$ için $s_\xi(\alpha) = t(\alpha)$ demektir, yani $s_\xi = t$ olur. En çok bir $\xi$ bu özelliği taşır. Dolayısıyla $A$'nın en çok bir elemanı vardır ve ölçüsü $0$'dır. Bu bir çelişkidir.
:::

İspatın ikinci kısmı, uzunluğu en çok $\lambda$ olan bütün sıfır ve bir dizilerinin ağacında bir yürüyüştür. @fig:msbl-inaccessible bunu gösteriyor. Her düğümde sola mı sağa mı gideceğimize ultrafiltre karar verir. Yürüyüşün $\lambda$ adımı vardır ve bütün adımlardan sonra küme hâlâ büyüktür. Ama yalnızca bir daldan oluşur.

::: figure fig:msbl-inaccessible {fig=f9-msbl-inaccessible width=0.75}
Karar ağacının ilk düzeyleri. Her $\xi < \kappa$ bir $s_\xi$ dalıdır. Her adımda iki yarıdan biri büyüktür ve kalın $t$ yolu oraya gider. $\lambda < \kappa$ adımdan sonra hâlâ yolun üzerinde olan noktalar büyük bir küme oluşturur, ama hepsinin dalı aynıdır.
:::

Küçük kümeler hakkındaki açıklama bir yana, ispat tamlığı iki kez kullandı. Düzenlilik için $\gamma = \operatorname{cf} \kappa$ tane kümede, güçlü limit için $\lambda$ tane kümede kullanıldı. Her iki sayı da $\kappa$'dan küçüktür ve daha fazlası gerekmez.

@prop:gchl-inaccessible-strength gereğince, ZFC tutarlıysa erişilemez bir kardinalin var olduğunu ispatlamaz. Dolayısıyla ölçülebilir bir kardinalin var olduğunu da ispatlamaz. ZFC tutarlıysa ölçülebilir kardinallerin de tutarlı olduğunu ZFC'de ispatlamayı da umamayız. Ölçülebilir bir kardinalin her kullanımı bir varsayımdır. Bunu teoremin ifadesine yazarız.

::: pitfall
“Ölçülebilir”, gerçek sayılardan oluşan bir kümenin değil, bir kardinalin özelliğidir. Ölçülebilir bir $\kappa$ kardinali süreklilikten çok daha büyüktür, çünkü $2^{\aleph_0} < \kappa$. Dolayısıyla bu türden iki değerli bir ölçü hiçbir zaman $[0, 1]$ üzerinde yaşamaz. $[0, 1]$ içindeki bütün değerleri alabilen ölçüler için durum farklıdır; bunu @exr:msbl-real-valued gösterir.
:::

En küçük erişilemez kardinal ölçülebilir midir? Otuz yıl boyunca kimse bunu söyleyemedi. Cevap hayırdır. @prop:msbl-many-inaccessibles gereğince, ölçülebilir bir $\kappa$ kardinalinin altında $\kappa$ tane erişilemez kardinal vardır. İspat için daha iyi bir ultrafiltreye ya da bir gömmeye ihtiyacımız var.

::: check chk:msbl-measurable
1. $\omega_1$ üzerindeki $\langle \{0\} \rangle$ temel ultrafiltresi $\aleph_7$-tam mıdır? Ölçülebilir kardinal tanımı neden “temel olmayan” der?
2. $\kappa$, $U$ ultrafiltresiyle ölçülebilir olsun ve $\kappa = \bigcup_{n \in \omega} B_n$ olsun. $B_n$ kümeleri hakkında ne biliyorsunuz?
3. $U$, $\kappa$ üzerinde temel olmayan $\kappa$-tam bir ultrafiltre olsun. $U$'nun $\kappa^+$-tam olmadığını gösterin.
4. $U$ yalnızca $\aleph_1$-tam ise, $\kappa$'nın güçlü limit olduğunun ispatı $\kappa = \omega_1$ ve $\lambda = \omega$ için nerede bozulur? (Hiçbir yer bulamazsanız, bundan ne çıkar?)
:::
