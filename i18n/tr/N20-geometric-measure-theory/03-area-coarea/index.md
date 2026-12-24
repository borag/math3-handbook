---
title: Alan ve koalan formülleri
source: content/N20-geometric-measure-theory/03-area-coarea/index.md
source_hash: "d18b513a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eğri bir yüzeyin alanı ne kadar büyüktür? Bir uzunluk, içe çizilmiş çokgenlerin uzunluklarının limitidir. Alanlar için bu başarısız olur. @fig:arco-lantern, bütün köşeleri bir silindirin üzerinde olan iki çokyüzlüyü gösteriyor. Küçük üçgenlerden oluşan çok sayıda kuşak olduğunda, çokyüzlü silindire yakın olduğu hâlde alan fazlasıyla büyüktür.

::: figure fig:arco-lantern {fig=n20-arco-lantern width=0.95}
Yarıçapı $1$ ve yüksekliği $1$ olan silindirde, her birinin her çember üzerinde $10$ köşesi olan iki Schwarz feneri. (a) $10$ kuşakla alan $6.88$'dir. (b) $30$ kuşakla alan $10.98$'dir. Silindirin alanı $2\pi = 6.28$'dir (hepsi yuvarlanmıştır).
:::

Çıkış yolu türevi kullanmaktır. Hemen her noktada bir Lipschitz dönüşümü bir doğrusal dönüşüme yakındır ve bir doğrusal dönüşüm bütün alanları aynı çarpanla, yani Jacobi determinantıyla çarpar. Görüntünün her noktasını kaç kez vurulduysa o kadar sayarsanız, Jacobi determinantının integrali görüntünün alanıdır. Bu, *alan formülü*dür.

Hedefin boyutu tanım kümesininkinden küçükse aynı çarpanın başka bir anlamı vardır. Tanım kümesindeki hacmi seviye kümelerinin alanlarıyla karşılaştırır. Bu, *koalan formülü*dür. Fubini teoremini, kutupsal koordinatları ve bir tüpün hacminin, yüzeyinin alanına eşit bir hızla büyüdüğü olgusunu içerir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir doğrusal dönüşümün Jacobi determinantını Gram determinantından ve minörlerinden hesaplamak;
- eğrilerin, grafiklerin ve yüzeylerin alanlarını, noktaları birden fazla kez vuran dönüşümler için de, alan formülüyle bulmak;
- önceki ciltlerdeki yüzey ölçülerinin Hausdorff ölçüleri olduğunu göstermek;
- herhangi bir boyuttaki bir kümenin dilimlerini Eilenberg eşitsizliğiyle sınırlamak;
- koalan formülüyle seviye kümeleri üzerinden integral almak;
- bir tüpün hacminin türevinin hangi $r$ değerleri için bir seviye kümesinin alanı olduğunu söylemek;
- dışbükey bir cismin alanını gölgelerinden bulmak;
- bir seviye kümesinin alanını, bir fonksiyonun bir ızgara üzerindeki değerlerinden tahmin etmek.

## Ön koşullar

N2'den: bir eğrinin uzunluğu (@def:arc-length) ve Schwarz feneri (@prop:schwarz-lantern). N6'dan: doğrusal dönüşümler ve Lebesgue ölçüsü (@thm:cvar-linear), değişken değiştirme (@thm:cvar-change-of-variables), kutupsal koordinatlar (@thm:cvar-polar, @prop:cvar-sphere-area) ve görüntülerin Hausdorff ölçüleri (@prop:haus-lipschitz, @prop:haus-scaling, @thm:haus-jump). Yine N6'dan: Tonelli teoremi (@thm:fub-tonelli, @thm:fub-complete), Fatou lemması (@thm:mct-fatou), baskın yakınsaklık (@thm:mct-dominated), integrallerin türevlenmesi (@thm:ldiff-lebesgue-differentiation, @thm:ldiff-ftc) ve dışbükey bir kümenin en yakın noktası (@thm:lsp-projection). A2'den: Cauchy ve Binet formülü (@cor:wedge-cauchy-binet) ve karekökler (@thm:spec-square-root). G4'ten: hacim formu (@eq:stk-volume-chart), birimin ayrışımları (@thm:pou-partition-exists) ve tüpler (@thm:vbd-tubular). N11'den: Lipschitz bölgeleri (@ex:esb-domains, @eq:esb-surface).

Bölüm 1'den: $\mathcal{H}^n$ Lebesgue ölçüsüdür (@thm:hcov-lebesgue) ve izodiyametrik eşitsizlik (@thm:hcov-isodiametric). Bölüm 2'den: türev bir Borel fonksiyonudur (@lem:lipf-borel), Rademacher teoremi (@thm:lipf-rademacher), genişleme (@thm:lipf-kirszbraun) ve bir dönüşümün neredeyse doğrusal olduğu parçalara ayırma (@lem:lipf-linearization). Yine Bölüm 2'den: uzaklık fonksiyonu (@ex:lipf-distance), bir seviye kümesi üzerinde türev (@exr:lipf-level) ve bir alıştırma için Whitney teoremi (@thm:lipf-whitney).

Başka bir şey söylenmedikçe $f$ harfi bir Lipschitz dönüşümüdür; $L$ ise, metinde söylendiği gibi, bir doğrusal dönüşüm ya da bir Lipschitz sabitidir. Norm Öklid normudur ve $|M|$ bir matrisin operatör normudur. $A \subset \mathbb{R}^n$ için Lebesgue ölçüsünü, $A$ ölçülebilir değilse dış ölçüyü $|A|$ ile gösteririz. $\mathcal{H}^s$ ölçüsü @def:hcov-hausdorff içindeki sabiti taşır, bu yüzden $\mathbb{R}^n$ içinde $\mathcal{H}^n(A) = |A|$ olur ve $\mathcal{H}^0(A)$, $A$'nın noktalarının sayısıdır. Bir küme $\mathcal{H}^s$ dış ölçüsü için ölçülebilirse bu kümeye $\mathcal{H}^s$-ölçülebilir denir. Borel kümeleri ve ölçüsü $0$ olan kümeler bu özelliği taşır. $0 \cdot \infty = 0$ kabulünü kullanırız.
