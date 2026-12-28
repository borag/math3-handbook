---
title: Elemanter gömmeler
source: content/F9-forcing/10-measurable-cardinals/05-msbl-embedding.md
source_hash: "fa701b25"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önceki kısımda bir ultrafiltreden bir $M$ sınıfı ve bir $j : \mathbf{V} \to M$ dönüşümü elde ettik. Burada bu tür dönüşümleri kendi başlarına inceliyoruz. $j$ ile ultrafiltrenin $\kappa$ hakkında aynı bilgiyi taşıdığını ve $j$'yi kullanmanın çoğu zaman daha kolay olduğunu göreceğiz.

## Gömmeler ve yerinden oynayan ilk ordinal

::: definition def:msbl-embedding (Evrenin elemanter gömmesi)
$M$ geçişken bir sınıf ve $j : \mathbf{V} \to M$ bir sınıf fonksiyonu olsun; her ikisi de parametreli formüllerle verilmiş olsun. Her $\varphi$ formülü ve bütün $x_1, \dots, x_n$ kümeleri için şu denklik geçerli olsun:
$$ \varphi(x_1, \dots, x_n) \iff \varphi^M(j(x_1), \dots, j(x_n)) . $$ {#eq:msbl-elementary-general}
O zaman $j$'ye $M$ içine bir **evrenin elemanter gömmesi** (elementary embedding of the universe) deriz. Birim fonksiyon değilse $j$ *aşikâr olmayan* bir gömmedir. $j(\alpha) \ne \alpha$ olan en küçük $\alpha$ ordinaline, $j$ için **elemanter gömmenin kritik noktası** (critical point of an elementary embedding) denir. Bunu $\operatorname{crit}(j)$ ile gösteririz.
:::

“Her formül için” sözü bunu bir şema yapar. Böyle bir $j$ vardır dediğimizde her zaman belirli bir $j$'yi kastederiz ya da yalnızca sonlu sayıda $\varphi$ formülü kullanır ve bunu söyleriz. $x = y$ ve $x \in y$ formülleri, $j$'nin birebir olduğunu ve ancak ve ancak $j(x) \in j(y)$ ise $x \in y$ olduğunu gösterir. Ama $j(x)$ görüntüsünün genellikle, $y \in x$ için $j(y)$ kümelerinden başka elemanları da vardır.

::: lemma lem:msbl-critical (Yerinden oynayan bir ilk ordinal vardır)
$j : \mathbf{V} \to M$ evrenin bir elemanter gömmesi olsun.

1. Her $\alpha$ ordinali için $j(\alpha)$ bir ordinaldir ve $j(\alpha) \ge \alpha$ olur. Dolayısıyla $M$ bütün ordinalleri içerir.
2. $j$ aşikâr değilse, en az bir $\alpha$ ordinali için $j(\alpha) > \alpha$ olur.
3. $\operatorname{crit}(j) = \kappa$ ise her $x \in V_\kappa$ için $j(x) = x$ olur.
:::

::: proof
“$\alpha$ bir ordinaldir” bir $\Delta_0$ formülüdür, bu yüzden @thm:absm-delta-zero gereğince $j(\alpha)$ bir ordinaldir. Bir ordinal için $j(\alpha) < \alpha$ olduğunu varsayalım ve $\alpha$ böyle ordinallerin en küçüğü olsun. $j$'yi $j(\alpha) < \alpha$ ifadesine uygularız ve $j(j(\alpha)) < j(\alpha)$ elde ederiz. Demek ki $j(\alpha)$ aynı türden daha küçük bir ordinaldir ve bu bir çelişkidir. Şimdi $\alpha \le j(\alpha) \in M$ olması $\alpha \in M$ verir.

Madde 2 ve 3 için $\theta$, her $\alpha < \theta$ için $j(\alpha) = \alpha$ olan bir ordinal olsun. Rankı $\theta$'dan küçük olan bütün $x$ kümeleri için $j(x) = x$ olduğunu gösterelim. Bu yanlışsa, $x$ en küçük $\rho$ ranklı bir karşı örnek olsun. Elemanterlik gereğince $j(x)$'in $M$ içindeki rankı $j(\rho) = \rho$ olur ve rank, $M$ iç modeli için mutlaktır (@thm:absm-recursion). Dolayısıyla $x$'in ve $j(x)$'in bütün elemanlarının rankı $\rho$'nun altındadır ve $j$ onları yerinden oynatmaz. $y \in x$ için $y = j(y) \in j(x)$ elde ederiz. $z \in j(x)$ için $j(z) = z \in j(x)$ elde ederiz, dolayısıyla $z \in x$ olur. Buradan $j(x) = x$ çıkar ve bu bir çelişkidir. $j$ hiçbir ordinali yerinden oynatmıyorsa bu, bütün $\theta$'lar için geçerlidir ve $j$ birim fonksiyondur.
:::

## Bir ultrafiltreden bir gömmeye ve geriye

$\kappa$ ölçülebilir olsun ve $U$, $\kappa$ üzerinde temel olmayan $\kappa$-tam bir ultrafiltre olsun. $M$ ve $j$, Kısım 10.4'ün $S = \kappa$ için verdiği sınıf ve dönüşüm olsun. Dolayısıyla $M$'nin her elemanı, tanım kümesi $\kappa$ olan bir $f$ fonksiyonu için $[f]$ biçimindedir. $\kappa$ üzerindeki birim fonksiyonu $\mathrm{id}$ ile gösteririz.

::: proposition prop:msbl-identity (Yerinden oynayan ilk ordinal κ'dır)
1. Her $\alpha < \kappa$ için $j(\alpha) = \alpha$ olur ve $\kappa \le [\mathrm{id}] < j(\kappa)$ sağlanır. Dolayısıyla $\operatorname{crit}(j) = \kappa$ olur.
2. $U$ ancak ve ancak $[\mathrm{id}] = \kappa$ ise normaldir.
3. Her $X \subseteq \kappa$ için, ancak ve ancak $[\mathrm{id}] \in j(X)$ ise $X \in U$ olur.
:::

::: proof
*Madde 1.* $j(\alpha) = \alpha$ olduğunu $\alpha < \kappa$ üzerinde tümevarımla gösterelim. Elemanterlik gereğince $\beta < \alpha$ için $j(\beta) \in j(\alpha)$ olur. Tersine $[f] \in j(\alpha)$ olsun. O zaman büyük bir kümedeki bütün $\xi$'ler için $f(\xi) < \alpha$ olur. Bu küme, $f$'nin sabit bir $\beta < \alpha$ değeri aldığı $|\alpha| < \kappa$ tane kümenin birleşimidir. Dolayısıyla bunlardan biri büyüktür ve $[f] = j(\beta)$ olur. Buradan $j(\alpha) = \{j(\beta) : \beta < \alpha\} = \{\beta : \beta < \alpha\} = \alpha$ çıkar.

Her $\alpha < \kappa$ için $\{\xi < \kappa : \alpha < \xi\}$ kümesi büyüktür, dolayısıyla $\alpha = j(\alpha) < [\mathrm{id}]$ olur. Buradan $\kappa \le [\mathrm{id}]$ çıkar. Bütün $\xi$'ler için $\xi < \kappa$ olması da $[\mathrm{id}] < j(\kappa)$ verir.

*Madde 2.* $[\mathrm{id}]$'nin altındaki ordinaller, büyük bir küme üzerinde $f(\xi) < \xi$ olan $f : \kappa \to \kappa$ fonksiyonları için $[f]$'lerdir. Böyle bir $f$, ancak ve ancak en az bir $\gamma < \kappa$ için $[f] = j(\gamma) = \gamma$ ise, yani $[f] < \kappa$ ise, büyük bir küme üzerinde sabittir. Dolayısıyla $U$, ancak ve ancak $[\mathrm{id}]$'nin altındaki her ordinal $\kappa$'nın altındaysa normaldir. $\kappa \le [\mathrm{id}]$ olduğundan bu, $[\mathrm{id}] = \kappa$ demektir.

*Madde 3.* @eq:msbl-brackets gereğince, ancak ve ancak $\{\xi : \xi \in X\} \in U$ ise $[\mathrm{id}] \in [c_X]$ olur.
:::

Demek ki normal bir ultrafiltre için birim fonksiyon $\kappa$'yı temsil eder. Genel olarak bir $h : \kappa \to \kappa$ için $\kappa = [h]$ olur ve bu $h$, bütün sabitlerin üstündeki en küçük fonksiyondur, yani @thm:msbl-normal ispatındaki fonksiyondur.

::: theorem thm:msbl-embedding (Ölçülebilir kardinaller ve gömmeler)
1. $U$, sayılamaz bir $\kappa$ kardinali üzerinde temel olmayan $\kappa$-tam bir ultrafiltre olsun. O zaman Kısım 10.4'te $U$'dan tanımlanan $j : \mathbf{V} \to M$, evrenin bir iç modele elemanter gömmesidir ve $\operatorname{crit}(j) = \kappa$ olur.
2. Tersine $j : \mathbf{V} \to M$, geçişken bir sınıfa giden ve @eq:msbl-elementary-general ifadesinin bütün $\Delta_0$ formülleri için doğru olduğu bir sınıf fonksiyonu olsun. Her $\alpha < \kappa$ için $j(\alpha) = \alpha$ ve $j(\kappa) > \kappa$ olduğunu varsayalım; burada $\kappa$ bir ordinaldir ve $\kappa > \omega$ olur. O zaman $\kappa$ ölçülebilir bir kardinaldir ve
$$ U_j = \{X \subseteq \kappa : \kappa \in j(X)\} $$ {#eq:msbl-ultrafilter-from-j}
$\kappa$ üzerinde normal bir ultrafiltredir.
:::

::: proof
Madde 1, @eq:msbl-elementary, @thm:msbl-ultrapower-wf ve @prop:msbl-identity içindeki madde 1'dir.

*Madde 2.* Fikir şudur. $\kappa$ ordinali $j(\kappa)$'nın bir elemanıdır ve $\alpha < \kappa$ olmak üzere $j(\alpha)$ biçiminde değildir. Dolayısıyla yeni bir noktadır ve bir $X$ kümesini, $j(X)$'in bu noktayı içerip içermediğini sorarak ölçeriz.

Yalnızca $\Delta_0$ formülleri kullanırız ve @thm:absm-delta-zero gereğince bunlar $M$'de ve $\mathbf{V}$'de aynı anlama gelir. Dolayısıyla $j$, bir $\Delta_0$ tanımı olan her kavramı korur: $j(X \cap Y) = j(X) \cap j(Y)$, $j(X \setminus Y) = j(X) \setminus j(Y)$ olur ve $X \subseteq Y$ olması $j(X) \subseteq j(Y)$ olmasını gerektirir. $f$, tanım kümesi $A$ olan bir fonksiyonsa, $j(f)$ tanım kümesi $j(A)$ olan bir fonksiyondur ve $a \in A$ için $j(f)(j(a)) = j(f(a))$ olur.

*$U_j$ bir ultrafiltredir.* $\kappa \in j(\kappa)$ olduğundan $\kappa \in U_j$ olur. $j(\emptyset) = \emptyset$ kümesi $\kappa$'yı içermez. Yukarıdaki kurallar $U_j$'nin üst kümeler ve kesişimler altında kapalı olduğunu gösterir. $X \subseteq \kappa$ için $\kappa$ ordinali, $j(X)$ ve $j(\kappa \setminus X) = j(\kappa) \setminus j(X)$ kümelerinden yalnız birindedir. Dolayısıyla $U_j$ bir ultrafiltredir. $\alpha < \kappa$ için $j(\{\alpha\}) = \{j(\alpha)\} = \{\alpha\}$ olur, dolayısıyla $\{\alpha\} \notin U_j$ olur.

*$U_j$, $\kappa$'dan az sayıda kümenin kesişimi altında kapalıdır.* $\gamma < \kappa$ olsun ve $s$, tanım kümesi $\gamma$ ve değerleri $X_\alpha = s(\alpha) \in U_j$ olan bir fonksiyon olsun. $X = \bigcap_{\alpha < \gamma} X_\alpha$ olsun. O zaman $j(s)$, tanım kümesi $j(\gamma) = \gamma$ olan bir fonksiyondur. $\alpha < \gamma$ için $j(s)(\alpha) = j(s)(j(\alpha)) = j(X_\alpha)$ olur. “$X$, $s$'nin değerlerinin kesişimidir” önermesi $\Delta_0$'dır. Dolayısıyla $j(X) = \bigcap_{\alpha < \gamma} j(X_\alpha)$ olur. Bu kümelerin her biri $\kappa$'yı içerir, dolayısıyla $X \in U_j$ olur.

*$\kappa$ sayılamaz bir kardinaldir.* Değilse $|\kappa| = \gamma < \kappa$ olur ve $\kappa$, bir elemanlı $\gamma$ tane kümenin birleşimidir. Bunların tümleyenleri $U_j$'dedir ve kesişimleri boştur; bu, bir önceki adımla çelişir. Dolayısıyla $\kappa$ bir kardinaldir ve $\kappa > \omega$ olduğundan sayılamazdır.

*$U_j$ normaldir.* $f : \kappa \to \kappa$ ve $A = \{\alpha < \kappa : f(\alpha) < \alpha\} \in U_j$ olsun. O zaman $j(A) = \{\alpha < j(\kappa) : j(f)(\alpha) < \alpha\}$ kümesi $\kappa$'yı içerir. Dolayısıyla $\gamma = j(f)(\kappa) < \kappa$ olur. $B = \{\alpha < \kappa : f(\alpha) = \gamma\}$ olsun. O zaman $j(B) = \{\alpha < j(\kappa) : j(f)(\alpha) = j(\gamma)\}$ ve $j(\gamma) = \gamma$ olur. Dolayısıyla $\kappa \in j(B)$ ve $B \in U_j$ olur.
:::

Madde 2'nin ispatı $\Delta_0$ formüllerinin küçük ve belirli bir listesini gerektirir. Dolayısıyla verilen bir tanımlayıcı formül çifti için bu türden bir $j$ sınıfının varlığı, kümeler teorisinin bir önermesidir. Teorem, dönüşüm nereden gelirse gelsin, böyle *herhangi* bir dönüşümün yerinden oynattığı ilk ordinalin ölçülebilir olduğunu söyler. Akılda tutulacak resim @fig:msbl-embedding ile gösterilen resimdir.

::: figure fig:msbl-embedding {fig=f9-msbl-embedding width=0.75}
$\mathbf{V}$ evreni, $M$ iç modeli ve $j$ gömmesi. $\kappa$'nın altında hiçbir şey yerinden oynamaz. Yerinden oynayan ilk ordinal $\kappa$'dır ve $j(\kappa)$ onun üstündedir. Her iki sınıfın $\kappa$'ya kadarki ranklarda kümeleri aynıdır ve $\mathbf{V}$'nin yukarıda daha fazla kümesi vardır.
:::

## M, V'ye ne kadar yakındır?

$\kappa$ üzerinde temel olmayan $\kappa$-tam bir $U$ ultrafiltresi için $M$ ve $j$'ye dönüyoruz.

::: proposition prop:msbl-closure (κ uzunluğunda diziler)
1. $(a_\alpha)_{\alpha < \kappa}$, $M$'nin elemanlarının bir dizisiyse, bu dizi $M$'nin bir elemanıdır. Özel olarak $\kappa$'nın her alt kümesi $M$'dedir.
2. $2^\kappa \le (2^\kappa)^M < j(\kappa) < (2^\kappa)^+$.
3. $U \notin M$. Dolayısıyla $M \ne \mathbf{V}$ olur.
:::

::: proof
Bu, kısmın en zor ispatıdır. İlk okumada atlayabilirsiniz.

*Madde 1.* $a_\alpha = [f_\alpha]$ ve $h : \kappa \to \kappa$ olmak üzere $\kappa = [h]$ olsun. $\xi < \kappa$ için $F(\xi)$, tanım kümesi $h(\xi)$ ve $\alpha < h(\xi)$ için değerleri $F(\xi)(\alpha) = f_\alpha(\xi)$ olan fonksiyon olsun. @thm:msbl-los gereğince $[F]$, $M$'de tanım kümesi $[h] = \kappa$ olan bir fonksiyondur. $\alpha < \kappa$ olsun. Büyük $\{\xi : h(\xi) > \alpha\}$ kümesindeki bütün $\xi$'ler için $F(\xi)(\alpha) = f_\alpha(\xi)$ olur. Dolayısıyla $[F]$'nin $j(\alpha) = \alpha$ noktasındaki değeri $[f_\alpha] = a_\alpha$ olur. Buradan $[F]$'nin bu dizi olduğu çıkar. $X \subseteq \kappa$ için $X$'i betimleyen sıfırlar ve birler dizisini alın.

*Madde 2.* Madde 1 gereğince $M$ ve $\mathbf{V}$'de $\kappa$'nın alt kümeleri aynıdır. $M$'de $\mathcal{P}(\kappa)$ ile $(2^\kappa)^M$ ordinali arasında birebir örten bir fonksiyon vardır. Dolayısıyla $\mathbf{V}$'de $2^\kappa \le (2^\kappa)^M$ olur. $\kappa$, $\mathbf{V}$'de erişilemez olduğundan $j(\kappa)$ ordinali $M$'de erişilemezdir. Özel olarak orada güçlü limittir ve $\kappa < j(\kappa)$ olur. Dolayısıyla $(2^\kappa)^M < j(\kappa)$ olur. $j(\kappa)$'nın altındaki her ordinal, bir $f : \kappa \to \kappa$ fonksiyonu için $[f]$'dir ve böyle $\kappa^\kappa = 2^\kappa$ tane fonksiyon vardır. Dolayısıyla $|j(\kappa)| \le 2^\kappa$, yani $j(\kappa) < (2^\kappa)^+$ olur.

*Madde 3.* $U \in M$ olduğunu varsayalım. Madde 1 gereğince $\kappa$'dan $\kappa$'ya bütün fonksiyonlar $M$'dedir, dolayısıyla bir $W \in M$ kümesi oluştururlar. $W$ üzerindeki $f <_U g$ bağıntısı $U$'dan tanımlanır, dolayısıyla $M$'dedir. $W$ üzerindeki $f \mapsto [f]$ dönüşümü, bu bağıntının $j(\kappa)$ ordinali üzerine çöküşüdür. @thm:absm-recursion gereğince bu dönüşüm $M$'dedir. Dolayısıyla $M$'de $W$'den $j(\kappa)$'ya örten bir dönüşüm vardır ve $W$'nin orada $(2^\kappa)^M$ elemanı vardır. Madde 2 gereğince bu ordinal $j(\kappa)$'dan küçüktür ve $j(\kappa)$, $M$'de bir kardinaldir. Bu bir çelişkidir.
:::

Madde 2 bize $j(\kappa)$'nın nerede olduğunu, kardinalitesi farkıyla, tam olarak söyler. $M$'de o büyük bir kardinaldir: erişilemezdir ve elemanterlik gereğince ölçülebilirdir. $\mathbf{V}$'de ise bir kardinal bile değildir, çünkü $2^\kappa$ ile bir sonraki kardinal arasındadır. Dolayısıyla $\mathbf{V}$, $2^\kappa$'dan $j(\kappa)$'ya örten bir dönüşüm bilir, $M$ ise bilmez.

## Yansıma

Gömme, $\kappa$ hakkındaki olguları $M$'den aşağıya, $\kappa$'nın altındaki ordinallere gönderir. Sıradaki ispat bunun standart örneğidir.

::: proposition prop:msbl-many-inaccessibles (κ'nın altındaki erişilemez kardinaller)
$\kappa$ ölçülebilir olsun. O zaman $\kappa$'nın altında $\kappa$ tane erişilemez kardinal vardır. $U$, $\kappa$ üzerinde normal bir ultrafiltreyse $\{\alpha < \kappa : \alpha \text{ erişilemezdir}\} \in U$ olur.
:::

::: proof
$U$ normal olsun, $M$ ve $j$ de önceki gibi olsun. $\kappa$ kardinali $\mathbf{V}$'de erişilemezdir. $M$'de de erişilemezdir: $M$'deki kısa bir kofinal dönüşüm $\mathbf{V}$'de de böyle bir dönüşüm olurdu; en az bir $\mu < \kappa$ için $\mathcal{P}(\mu)^M$'den $\kappa$'ya örten bir dönüşüm için de aynısı geçerlidir. @prop:msbl-identity gereğince $\kappa = [\mathrm{id}]$ olur. Dolayısıyla “$[\mathrm{id}]$ erişilemezdir” önermesi $M$'de doğrudur. @thm:msbl-los gereğince bu, $\{\alpha < \kappa : \alpha \text{ erişilemezdir}\} \in U$ demektir. Bu büyük kümenin $\kappa$ tane elemanı vardır.
:::

Demek ki en küçük erişilemez kardinal ölçülebilir değildir; ikincisi de, $\aleph_1$'incisi de ölçülebilir değildir. Aynı yöntem daha fazlasını verir: $\kappa$'nın $M$'de hâlâ doğru olan her özelliği, $\alpha < \kappa$'ların büyük bir kümesi için geçerlidir (@exr:msbl-limits).

İspatı ultrafiltre olmadan da okuyabiliriz. $\alpha < \kappa$ için “$\alpha$ ile $j(\kappa)$ arasında erişilemez bir kardinal vardır” cümlesi $M$'de doğrudur, çünkü $\kappa$ böyle bir kardinaldir. $j(\alpha) = \alpha$ olduğundan elemanterlik, $\mathbf{V}$'de “$\alpha$ ile $\kappa$ arasında erişilemez bir kardinal vardır” cümlesini verir.

::: pitfall
Aynı akıl yürütme neden $\kappa$'nın altında ölçülebilir bir kardinal olduğunu ispatlamaz? $\mathbf{V}$'de $\kappa$ kardinali ölçülebilirdir. Ama $U \notin M$ olur ve belki $\kappa$ üzerindeki temel olmayan $\kappa$-tam başka hiçbir ultrafiltre de $M$'de değildir. O zaman $\kappa$, $M$'de ölçülebilir değildir ve yansıtılacak bir şey yoktur. En küçük ölçülebilir kardinal için olan budur.
:::

::: check chk:msbl-embedding
1. $\operatorname{crit}(j) = \kappa$ ve $X \subseteq \kappa$ olsun. $j(X) \cap \kappa = X$ olduğunu gösterin. Sınırlı bir $X$ için $j(X)$ nedir?
2. Normal bir ultrafiltreyle kurulan ultrakuvvette $\kappa + 1$ ordinalini hangi fonksiyon temsil eder? $M$'nin $2^\kappa$'sını hangisi temsil eder?
3. $j$, $\kappa$'da sürekli midir, yani $j(\kappa)$, $\alpha < \kappa$ için $j(\alpha)$'ların supremumu mudur?
4. $j : \mathbf{V} \to M$, evrenin kritik noktası $\kappa$ olan bir elemanter gömmesi olsun. $\kappa$, $\omega$ ya da $\omega_1$ olabilir mi?
:::
