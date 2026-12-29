---
title: Bir formül neyi görebilir
source: content/F8-model-theory/01-structures-theories/01-mstr-opening.md
source_hash: "d8ec2eed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir formül, bir yapının elemanları hakkında bir şey söyler. Elemanları başka bir yapıya taşırsak formülün doğruluğu değişebilir. Bu kısım, bunun ne zaman olduğunu sayı sıralamalarıyla gösterir.

## Harfler

F2'yi birkaç değişiklikle izliyoruz. Bir *yapı* $\mathfrak{M}$ ya da $\mathfrak{N}$, evreni de $M$ ya da $N$'dir. Bir evren hiçbir zaman boş değildir. $\mathcal{L}$, eşitliği olan birinci mertebeden bir dil, $T$ ise $\mathcal{L}$'nin bir cümle kümesidir. $T$'ye, bütün sonuçlarını içermediğinde de, teori deriz. $a$, $b$, $c$ harfleri elemanları ya da elemanların sonlu sıralı $n$-lilerini (kısaca sıralılarını) gösterir ve üzerlerine çizgi konmaz; $x$, $y$, $z$ ise değişkenleri ya da değişkenlerin sonlu sıralılarını gösterir. $M$ içindeki bir $a$ sıralısı için, $x$'in değeri $a$ olduğunda $\varphi(x)$ $\mathfrak{M}$ içinde doğruysa $\mathfrak{M} \models \varphi(a)$ yazarız. F2 bunun için $\varphi[a]$ yazar. $M$ içindeki, $\mathfrak{M} \models \varphi(a)$ olan bütün $a$ sıralılarının kümesi $\varphi(\mathfrak{M})$'dir.

$\mathfrak{M} \equiv \mathfrak{N}$ yazımının, iki yapıda aynı cümlelerin doğru olduğu anlamına geldiğini hatırlayın (@def:lsk-elementary-equivalence). Bir alt yapı için $\mathfrak{M} \preccurlyeq \mathfrak{N}$ daha fazlasını söyler: her $\varphi(x)$ formülü ve $M$ içindeki her $a$ sıralısı için
$$ \mathfrak{M} \models \varphi(a) \iff \mathfrak{N} \models \varphi(a) . $$
Bu durumda $\mathfrak{M}$, $\mathfrak{N}$'nin bir elemanter alt yapısıdır, $\mathfrak{N}$ de $\mathfrak{M}$'nin bir elemanter genişlemesidir (@def:lsk-elementary-substructure). Bir elemanter gömme, bütün $\varphi$ ve $a$ için ancak ve ancak $\mathfrak{N} \models \varphi(f(a))$ ise $\mathfrak{M} \models \varphi(a)$ olan bir $f \colon M \to N$ dönüşümüdür (@def:lsk-elementary-embedding). Bir sıralının görüntüsü eleman eleman alınır.

## Tam sayıların iki sıralaması

::: example ex:mstr-even-integers (Tam sayılar içinde çift tam sayılar)
$2\mathbb{Z}$ çift tam sayıların kümesi olsun. $x \mapsto x / 2$ dönüşümü $(2\mathbb{Z}, <)$'den $(\mathbb{Z}, <)$'ye bir izomorfizmadır. Bir izomorfizma her formülün doğruluğunu korur (@thm:fol-isomorphism-invariance), bu yüzden $(2\mathbb{Z}, <) \equiv (\mathbb{Z}, <)$. Şu formülü alalım:
$$ \nu(x, y) = \bigl( x < y \wedge \neg \exists z \, (x < z \wedge z < y) \bigr) , $$
bu formül, $y$'nin $x$'ten sonraki ilk nokta olduğunu söyler. O zaman
$$ (2\mathbb{Z}, <) \models \nu(0, 2) \qquad \text{ve} \qquad (\mathbb{Z}, <) \models \neg \nu(0, 2) , $$
çünkü $\mathbb{Z}$'de $0$ ile $2$ arasında $1$ vardır. Demek ki $(2\mathbb{Z}, <)$, $(\mathbb{Z}, <)$'nin bir alt yapısıdır ve ona izomorftur, ama onun bir elemanter alt yapısı değildir.
:::

Burada bir çelişki yoktur. İzomorfizma $(0, 2)$ ikilisini $(0, 1)$ ikilisine gönderir ve bu iki ikili aynı formülleri sağlar. “Elemanter” ise küçük yapıdaki $(0, 2)$ ikilisini büyük yapıdaki *aynı* $(0, 2)$ ikilisiyle karşılaştırır.

::: pitfall pit:mstr-same-theory (Denk olmak elemanter olmak değildir)
$\mathfrak{M} \subseteq \mathfrak{N}$ ve $\mathfrak{M} \equiv \mathfrak{N}$ olmasından $\mathfrak{M} \preccurlyeq \mathfrak{N}$ çıkmaz; $\mathfrak{M}$ ile $\mathfrak{N}$ arasında bir izomorfizma bulunması da yardımcı olmaz. $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olmadığını göstermek için, parametreleri $M$ içinde olan ve bir niceleyicisi tanığını yalnızca $M$'nin dışında bulan bir formül arayın.
:::

## Rasyonel ve gerçek sayılar

Uç noktasız yoğun doğrusal sıralamaların $\operatorname{DLO}$ teorisi tamdır (@prop:dfn-dlo-complete), $(\mathbb{Q}, <)$ ve $(\mathbb{R}, <)$ de onun modelleridir. Demek ki bunlar aynı cümleleri sağlar. Daha fazlası da doğrudur: @ex:lsk-q-in-r gereğince $(\mathbb{Q}, <) \preccurlyeq (\mathbb{R}, <)$.

Ama $\mathbb{Q}$ sayılabilirdir, $\mathbb{R}$ ise sayılabilir değildir. $\mathbb{R}$'de üst sınırı olan boş olmayan her kümenin bir en küçük üst sınırı vardır, $\mathbb{Q}$'da ise bu yanlıştır. İki sıralama denk olduğundan hiçbir cümle evrenin sayılabilir olduğunu söyleyemez ve hiçbir cümle en küçük üst sınırların var olduğunu söyleyemez.

Vektör uzayları aynı olguyu gösterir. $K$ bir cisim olsun. $\mathcal{L}_K$; $+$, $0$ ve her $\lambda \in K$ skaleri için $v \mapsto \lambda v$ dönüşümünü gösteren bir tekli fonksiyon sembolü içeren dil olsun. $K$ üzerinde bir vektör uzayı, $\mathcal{L}_K$ için bir yapıdır. Kısım 1.7'nin ispatladığı gibi, $K = \mathbb{Q}$ için $0$'dan farklı bütün vektör uzaylarının teorisi aynıdır. Demek ki bir cümle boyutu göremez.

## Üç soru

Bu örnekler cildin sorularına götürür. $T$ tam bir teori olsun; örneğin bir $\mathfrak{M}$ yapısında doğru olan bütün cümlelerin kümesi. Bu küme için $\operatorname{Th}(\mathfrak{M})$ yazarız.

1. İzomorf modeller bir sayılırsa, $T$'nin her büyüklükte kaç modeli vardır? Kısım 1.6 ve 1.7 bu soruyla başlar, asıl teorem ise Bölüm 11'dedir.
2. Bir formül, $T$'nin bir modelinde hangi kümeleri tanımlayabilir? Kısım 1.8 ve 1.9 bununla başlar, Bölüm 4-6 da soruyu cebirin teorileri için cevaplar.
3. Doğruluk değişmeden bir modele hangi elemanlar eklenebilir? Kısım 1.4 bunların nasıl ekleneceğini gösterir, Bölüm 7 de onları betimler.

Üç sorunun hepsinde dilin büyüklüğü önemlidir. $\mathcal{L}$'nin formüllerinin sayısı için $\lvert \mathcal{L} \rvert$ yazarız. Bu sayı, $\aleph_0$ ile $\mathcal{L}$'nin mantıksal olmayan sembollerinin sayısından büyük olanıdır, dolayısıyla her zaman sonsuzdur. “Sayılabilir”, sonlu ya da $\aleph_0$ büyüklüğünde demektir. $\kappa$, $\lambda$, $\mu$ harfleri, $\lambda$'nın bir skaler olduğu yerler dışında, sonsuz kardinalleri gösterir. Kardinal aritmetiğinde seçim aksiyomu, F3'teki gibi, ayrıca belirtilmeden kullanılır.

::: check chk:mstr-opening
1. $(3\mathbb{Z}, <)$'nin $(\mathbb{Z}, <)$'nin bir elemanter alt yapısı olmadığını hangi formül gösterir?
2. $(\mathbb{Q} \setminus \{0\}, <)$, $(\mathbb{Q}, <)$'nun bir elemanter alt yapısı mıdır? $\operatorname{DLO}$'da niceleyici eleme olduğunu kullanın (@thm:dfn-dlo-qe).
3. $\{<\}$ dilinin bir cümlesi $(\mathbb{Q}, <)$'da doğru, $(\mathbb{R}, <)$'de yanlış olabilir mi?
:::
