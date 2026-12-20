---
title: Alıştırmalar
source: content/F3-set-theory/09-filters-clubs/exercises.md
source_hash: "061189c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:club-which-filters {level=1}
$\omega$ kümesinin alt kümelerinden oluşan aşağıdaki ailelerden hangileri filtre, hangileri ideal, hangileri ikisi de değildir? Her filtre için esas olup olmadığını söyleyin.

1. $3$'ü içeren kümeler.
2. Sonlu kümeler.
3. $10$'un her katını içeren kümeler.
4. En az iki elemanı olan kümeler.
5. Tümleyeni en çok üç elemanlı olan kümeler.
:::

::: exercise exr:club-three-point {level=1}
$S = \{a, b, c\}$ olsun.

1. $S$ üzerindeki ultrafiltreleri sıralayın. Her birinin kaç elemanı var ve hangileri $\{a, b\}$'yi içerir?
2. $\{\{a, b\}, \{a, c\}, \{b, c\}, \{a, b, c\}\}$ ailesinin bir filtre olmadığını gösterin. @def:club-filter içindeki özelliklerden hangisi sağlanmaz?
3. $S$ üzerinde $\{a, b\}$'yi içeren kaç filtre vardır?
:::

::: exercise exr:club-clubs-omega1 {level=1}
Aşağıdaki kümelerden hangileri $\omega_1$ içinde club'dır? Her cevap için bir gerekçe verin.

1. $\{\alpha : \omega^\omega \le \alpha < \omega_1\}$.
2. $\{\omega \cdot \alpha + 1 : \alpha < \omega_1\}$.
3. Limit ordinallerin limiti olmayan sayılabilir limit ordinaller.
4. $\omega_1$'in altındaki epsilon sayıları.
5. $\{\omega \cdot n : n \in \omega\} \cup \{\omega^2\}$.
:::

::: exercise exr:club-ultrafilter-char {level=2}
$U$, $S$ üzerinde bir filtre olsun.

1. $U$'nun ancak ve ancak şu koşul sağlanırsa bir ultrafiltre olduğunu ispatlayın: $S$'nin sonlu sayıda ayrık $A_1, \dots, A_k$ kümesine her bölüntüsünde tek bir $A_i$, $U$ içindedir.
2. @prop:club-ultrafilter-char önermesinin madde 3'ünü madde 1'den çıkarın.
3. $U$ bir ultrafiltre ve $A \in U$ ise $\{B \cap A : B \in U\}$ kümesinin $A$ üzerinde bir ultrafiltre olduğunu ispatlayın.
:::

::: exercise exr:club-finite-principal {level=2}
1. Bir $F$ filtresinin ancak ve ancak bütün elemanlarının kesişimi $F$ içindeyse esas olduğunu ispatlayın.
2. $\omega$ üzerinde ultrafiltre olmayan ve Fréchet filtresi de olmayan, esas olmayan bir filtre bulun.
3. $S$ üzerinde esas olmayan bir ultrafiltrenin, $S$'nin her sonlu tümleyenli alt kümesini içerdiğini ispatlayın.
:::

::: exercise exr:club-two-clubs {level=2}
1. $\omega_1$ içindeki iki club olan $C$ ve $D$'nin kesişiminin bir club olduğunu @thm:club-club-filter teoremini kullanmadan ispatlayın. $c_0 < d_0 < c_1 < d_1 < \dots$ noktalarını sırayla $C$'den ve $D$'den seçin.
2. $C$, $\omega_1$ içinde bir club olsun. $\sup(C \cap \alpha) = \alpha$ olan $\alpha < \omega_1$ limit ordinallerinin oluşturduğu $C'$ kümesinin bir club olduğunu ve $C' \subseteq C$ olduğunu ispatlayın.
:::

::: exercise exr:club-stationary-unbounded {level=2}
$\kappa$ düzenli, sayılamaz bir kardinal olsun.

1. $\kappa$'nın her durağan alt kümesinin sınırsız olduğunu ispatlayın.
2. Kofinalitesi $\omega_1$ olan ordinallerin $\omega_2$ içinde durağan bir küme oluşturduğunu ispatlayın.
3. $\omega_2$ üzerindeki club filtresinin bir ultrafiltre olmadığını çıkarın.
:::

::: exercise exr:club-ultralimit {level=2}
$U$, $\omega$ üzerinde bir ultrafiltre ve $(x_n)$ ile $(y_n)$ sınırlı gerçek sayı dizileri olsun.

1. $\lim_U (x_n + y_n) = \lim_U x_n + \lim_U y_n$ ve $\lim_U (x_n y_n) = \lim_U x_n \cdot \lim_U y_n$ olduğunu ispatlayın.
2. Her $n$ için $x_n \le y_n$ ise $\lim_U x_n \le \lim_U y_n$ olduğunu ispatlayın.
3. $U$ esas olmasın. $x_n \to L$ olağan anlamda geçerliyse $\lim_U x_n = L$ olduğunu ispatlayın ve $U$ boyunca limiti $U$'ya bağlı olan sınırlı bir dizi bulun.
:::

::: exercise exr:club-count-filters {level=2 compute=true}
`examples/F3/filter` paketini kullanın.

1. @alg:club-filters ve @alg:club-ultrafilters algoritmalarını $n \le 4$ için çalıştırın ve $2^n - 1$ ile $n$ sayılarını kontrol edin.
2. @alg:club-filters algoritmasından kesişim testini çıkarın. Program şimdi $n = 0, 1, 2, 3, 4$ için kaç aile buluyor?
3. Madde 2'de $n = 2$ için bulunan sayıyı ailelerin bir listesiyle açıklayın.
:::

::: exercise exr:club-ultrafilter-exists {level=3}
@thm:club-ultrafilter-exists teoremini, Zorn lemması yerine Tukey lemmasıyla (@prop:cho-tukey) yeniden ispatlayın. $\mathcal{T}$, $F \cup \mathcal{B}$ kümesinin sonlu kesişim özelliğine sahip olduğu $\mathcal{B} \subseteq \mathcal{P}(S)$ ailelerinin kümesi olsun. $\mathcal{T}$'nin sonlu karakterli olduğunu ve $\mathcal{T}$'nin maksimal bir elemanı olan $\mathcal{B}$'nin, $F$'yi içeren bir ultrafiltre olduğunu gösterin.
:::

::: exercise exr:club-ramsey {level=3}
1. @thm:club-ramsey teoremini seçim aksiyomu olmadan ispatlayın. $X_0 \supseteq X_1 \supseteq \dots$ sonsuz kümelerini ve $h_k = \min X_k$ noktalarını kurun. Burada $X_{k+1}$, $X_k$ içindeki $m > h_k$ elemanlarından, $c(h_k, m)$ değerinin sabit olduğu sonsuz bir kümedir. Sonra $h_k$ noktalarının renklerini kullanın.
2. Teoremi her $r \ge 2$ için $r$ renkli renklendirmeler için ispatlayın.
3. Birbirinden farklı gerçek sayılardan oluşan her dizinin monoton bir alt dizisi olduğunu çıkarın.
:::

::: exercise exr:club-fodor {level=3}
$\kappa$ düzenli, sayılamaz bir kardinal ve $S \subseteq \kappa$ durağan olmayan bir küme olsun. $S$ üzerinde, her $\gamma$ için $\{\alpha \in S : f(\alpha) = \gamma\}$ kümesi sınırlı olan regresif bir $f$ fonksiyonu olduğunu ispatlayın. Yani @thm:club-fodor teoreminin karşıtı geçerlidir. $S$ ile ayrık bir $C$ club'ı kullanın ve $f(\alpha) = \sup(C \cap \alpha)$ alın.
:::

::: exercise exr:club-ulam {level=3}
$\lambda$ sonsuz bir kardinal olsun. $\lambda^+$ üzerinde, elemanlarının en çok $\lambda$ elemanlı her ailesinin kesişimini içeren esas olmayan bir ultrafiltre bulunmadığını ispatlayın. @thm:club-ulam teoreminin ispatını izleyin ve $\beta < \lambda^+$ için $f_\beta : \beta \to \lambda$ bire bir fonksiyonlarını kullanın.
:::

::: exercise exr:club-tarski {level=4 source=tarski1930}
Tarski'nin 1930 tarihli makalesinin başlığı şudur: “A contribution to the theory of measure” (Ölçü teorisine bir katkı) [@tarski1930]. Makale, ultrafiltre lemmasının ilk ispatını içerir. @thm:club-ultrafilter-exists teoremine karşılık gelen ifadeyi bulun ve bu bölümün sözcükleriyle yazın. İspat seçim aksiyomunun hangi biçimini kullanıyor ve bu ispat, Zorn lemmasıyla yapılan ispatla nasıl karşılaştırılır?
:::

::: exercise exr:club-fodor-paper {level=4 source=fodor1956}
Fodor'un regresif fonksiyonlar üzerine 1956 tarihli notunu okuyun [@fodor1956]. Ana teoremini bu bölümün sözcükleriyle yazın. Kümeye koyduğu hipotez “durağan” ile nasıl karşılaştırılır ve ispatı, @thm:club-fodor teoreminin köşegen kesişimle yapılan ispatıyla nasıl karşılaştırılır?
:::

::: exercise exr:club-ulam-paper {level=4 source=ulam1930}
Ulam'ın genel küme teorisinde ölçü üzerine 1930 tarihli makalesini okuyun [@ulam1930]. @thm:club-ulam teoremindeki matrisi ve büyüklüğü $\aleph_1$ olan kümeler için çıkardığı sonucu bulun. Ölçüye hangi hipotezleri koyuyor ve $0$ ile $1$ dışında değerler alan ölçüleri ele alıyor mu?
:::

::: exercise exr:club-ramsey-paper {level=4 source=ramsey1930}
Ramsey'nin “On a problem of formal logic” (Biçimsel mantığın bir problemi üzerine) makalesindeki renklendirmeler üzerine lemmayı okuyun [@ramsey1930]. Lemmanın sonsuz biçimini ve sonlu biçimini ifade edin. Sonsuz biçim @thm:club-ramsey teoreminden nasıl ayrılır ve Ramsey bu teoreme mantıkla ilgili bir soru için neden ihtiyaç duydu?
:::
