---
title: Alanlar için bir formül
source: content/N20-geometric-measure-theory/03-area-coarea/01-arco-opening.md
source_hash: "bebca393"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir eğrinin uzunluğu, içine çizilmiş çokgenlerin uzunluklarının en küçük üst sınırıdır (@def:arc-length). Bir yüzey için de içine çizilmiş çokyüzlüleri aynı biçimde kullanmak isteriz. Schwarz bunun bir silindir için başarısız olduğunu buldu.

::: example ex:arco-lantern (Fenerlerin alanları)
Yarıçapı $1$ ve yüksekliği $1$ olan silindiri alın. $m$ kenarlı ve $n$ bantlı [[schwarz-lantern|fenerin]], eşit uzaklıklarla duran $n + 1$ çemberin her birinde $m$ köşesi vardır. Her çember, altındakine göre yarım adım, yani $\frac{\pi}{m}$ açısı kadar döndürülmüştür. İki çember arasında $2m$ eşit üçgen bulunur. Her birinin tabanı $2 \sin \frac\pi m$, yüksekliği $\sqrt{ n^{-2} + (1 - \cos \frac\pi m)^2 }$ olur. Buna göre alan şudur:
$$ A(m, n) = 2m \sin \tfrac\pi m \, \sqrt{ 1 + n^2 \big( 1 - \cos \tfrac\pi m \big)^2 } , $$ {#eq:arco-lantern}
tıpkı @prop:schwarz-lantern içindeki gibi. $m = 10$ kenarla $A(10, 10) = 6.88$ ve $A(10, 100) = 30.87$ elde ederiz. Silindirin alanı $2\pi = 6.28$'dir (hepsi yuvarlanmıştır).

$m$'yi sabit tutalım: alan $n$ ile birlikte $\infty$'a ıraksar. Fenerin hiçbir noktasının silindire uzaklığı $1 - \cos \frac\pi m$ değerinden büyük değildir. Demek ki bir çokyüzlü silindire istediğimiz kadar yakın olabilir ve alanı da istediğimiz kadar büyük olabilir.
:::

Yanlış giden nedir? Çok sayıda bant olduğunda üçgenler neredeyse yataydır, silindir ise dikeydir. Çokyüzlünün noktaları silindirin noktalarına yakındır ama teğet düzlemleri silindirinkilere yakın değildir. Bir alan tanımı teğet düzlemleri görmelidir, bu yüzden bir türev kullanmalıdır.

Hausdorff ölçüsü alanın ikinci bir tanımını verir. Bu tanım yalnızca uzaklıkları kullanır, hiçbir dönüşüm kullanmaz. Bu bölümün ana teoremi, iki tanımın uyuştuğunu söyler. $\mathbb{R}^m$'den boyutu en az $m$ olan bir uzaya giden bir $f$ Lipschitz dönüşümü için, görüntünün $\mathcal{H}^m$ ölçüsü, $Df$'den gelen bir $Jf$ çarpanının integralidir. Bir koşul vardır: $f$ birebir olmalıdır.

## İki kez vurulan noktalar

$\mathbb{C} = \mathbb{R}^2$ düzleminin $D$ birim diski üzerinde $f(z) = z^2$ olsun. Görüntü yine $D$'dir ve alanı $\pi$'dir. Ama $D$ içindeki her $y \ne 0$ noktasının $D$ içinde iki karekökü vardır. $D$'yi küçük parçalara keser ve bu parçaların görüntülerinin alanlarını toplarsak, görüntünün her noktasını iki kez sayarız ve toplam $2\pi$ olur.

Demek ki yerel çarpanın integrali görüntünün alanı olamaz. Bu integral, *katlılıkla birlikte* alandır:
$$ \int \big( \text{şu kümedeki noktaların sayısı: } A \text{, şu noktanın üzerinde: } y \big) \, d\mathcal{H}^m(y) . $$ {#eq:arco-multiplicity}
Alan formülünün her ölçülebilir $A$ kümesi ve her Lipschitz dönüşümü için söylediği budur. $f$'nin birebir olmasını, pürüzsüz olmasını ya da $Df$'nin birebir olmasını şart koşmuyoruz.

@eq:arco-multiplicity içinde, içteki sayı $\mathcal{H}^0(A \cap f^{-1}(y))$ olur. Hedefin boyutu $k$, tanım kümesinin boyutu olan $n$'den küçükse, $A \cap f^{-1}(y)$ genel olarak $n - k$ boyutlu bir kümedir. Koalan formülü aynı biçimdedir; yalnızca $\mathcal{H}^{n-k}$, $\mathcal{H}^0$'ın yerini alır.

::: check chk:arco-opening
1. @eq:arco-lantern içinde $m = n$ olsun. $n \to \infty$ için $A(n, n)$'nin limiti nedir?
2. Bir eğrinin içine çizilmiş hiçbir çokgen neden eğriden daha uzun olamaz?
3. Birim disk üzerinde $f(z) = z^3$ için, $A = D$ alındığında @eq:arco-multiplicity ifadesinin değeri nedir?
:::
