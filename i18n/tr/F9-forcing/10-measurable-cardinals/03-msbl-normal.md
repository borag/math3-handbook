---
title: Normal ultrafiltreler
source: content/F9-forcing/10-measurable-cardinals/03-msbl-normal.md
source_hash: "305de627"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fodor lemması (@thm:club-fodor), regresif bir fonksiyonun durağan bir küme üzerinde sabit olduğunu söyler. Ölçülebilir bir kardinal üzerindeki iyi bir ultrafiltre için daha fazlası doğrudur: böyle bir fonksiyon *büyük* bir küme üzerinde sabittir. Bu kısımda böyle bir ultrafiltre bulunur ve ardından bir bölüntü teoremi için kullanılır.

## Birim fonksiyonun altındaki fonksiyonlar

::: definition def:msbl-normal (Normal ultrafiltre)
$\kappa$ sayılamaz bir kardinal olsun. $\kappa$ üzerinde, temel olmayan ve $\kappa$-tam olan, ayrıca şu özelliği taşıyan bir $U$ ultrafiltresine $\kappa$ üzerinde bir **normal ultrafiltre** (normal ultrafilter) denir: $f : \kappa \to \kappa$ ve $\{\alpha < \kappa : f(\alpha) < \alpha\} \in U$ ise $\{\alpha < \kappa : f(\alpha) = \gamma\} \in U$ olacak şekilde bir $\gamma < \kappa$ vardır.
:::

Yani “temel olmayan” ve “$\kappa$-tam” tanımın parçalarıdır. $f$, @def:club-regressive tanımındaki anlamda regresif ise bütün $\alpha > 0$ için $f(\alpha) < \alpha$ olur ve bu büyük bir kümedir. @fig:msbl-normal tanımın ne istediğini gösteriyor. $f$'nin grafiği köşegenin altındadır ve büyük bir küme üzerinde yatay bir doğrudur.

::: figure fig:msbl-normal {fig=f9-msbl-normal width=0.6}
Birim fonksiyonun altında bir $f$ fonksiyonu. Normal bir ultrafiltre için bu fonksiyon büyük bir küme üzerinde bir $\gamma$ değerini alır. Eksendeki kalın işaretler bu kümenin noktalarıdır.
:::

Fonksiyonların yerine kümelerin geçtiği eşdeğer bir biçim vardır. $X_\alpha \subseteq \kappa$ kümelerinin [[diagonal-intersection]] kavramını hatırlayın: bu, her $\alpha < \xi$ için $\xi \in X_\alpha$ olacak şekildeki bütün $\xi < \kappa$ ordinallerinin kümesidir.

::: proposition prop:msbl-diagonal (Normallik ve köşegen kesişimler)
$U$, sayılamaz bir $\kappa$ kardinali üzerinde temel olmayan $\kappa$-tam bir ultrafiltre olsun. $U$ ancak ve ancak $U$'daki kümelerin her $(X_\alpha)_{\alpha < \kappa}$ dizisinin köşegen kesişimi $U$'da ise normaldir.
:::

::: proof
$U$ normal olsun, her $\alpha < \kappa$ için $X_\alpha \in U$ olsun ve $X$ köşegen kesişim olsun. $X \notin U$ olduğunu varsayalım. $\xi \notin X$ için $f(\xi)$, $\xi \notin X_\alpha$ koşulunu sağlayan en küçük $\alpha < \xi$ olsun. $\xi \in X$ için $f(\xi) = 0$ olsun. O zaman büyük $\kappa \setminus X$ kümesindeki bütün $\xi$ için $f(\xi) < \xi$ olur. Öyleyse $\{\xi : f(\xi) = \gamma\}$ büyük olacak şekilde bir $\gamma$ vardır. Bu küme ile $\kappa \setminus X$ kümesinin kesişimi büyüktür ve bu kesişim $X_\gamma$'dan ayrıktır. Demek ki $X_\gamma \notin U$, bu da bir çelişkidir.

Tersine, $U$ köşegen kesişimler altında kapalı olsun ve $A = \{\alpha : f(\alpha) < \alpha\} \in U$ olsun. Hiçbir $\{\alpha : f(\alpha) = \gamma\}$ kümesinin büyük olmadığını varsayalım. O zaman her $\gamma < \kappa$ için $X_\gamma = \{\alpha : f(\alpha) \ne \gamma\} \in U$ olur. Bu kümelerin $X$ köşegen kesişimi büyüktür, dolayısıyla bir $\alpha \in A \cap X$ vardır. Her $\gamma < \alpha$ için $\alpha \in X_\gamma$, yani $f(\alpha) \ne \gamma$ olur. Buradan $f(\alpha) \ge \alpha$ çıkar, bu da $\alpha \in A$ ile çelişir.
:::

@def:msbl-measurable tanımından gelen bir ultrafiltre normal olmak zorunda değildir (kontrol sorusu 1). Ama onu her zaman onarabiliriz.

## Her ölçülebilir kardinalin bir normal ultrafiltresi vardır

$f : \kappa \to \kappa$ fonksiyonlarına bakın. Sabit fonksiyonlar küçüktür. Birim fonksiyon küçük değildir: her sabit fonksiyonun, büyük bir küme üzerinde, üstündedir. Fikir, bütün sabitlerin üstünde olan *en küçük* bir fonksiyon almak ve onu birim fonksiyonmuş gibi düşünmektir.

::: theorem thm:msbl-normal (Normal ultrafiltreler vardır)
Her ölçülebilir kardinalin bir normal ultrafiltresi vardır.
:::

::: proof
$U$, $\kappa$ üzerinde temel olmayan $\kappa$-tam bir ultrafiltre olsun. $f, g : \kappa \to \kappa$ için $\{\xi : f(\xi) < g(\xi)\} \in U$ ise $f <_U g$ yazarız. $U$ sayılabilir tam olduğundan, Kısım 10.1 gereğince sonsuz bir $f_0 >_U f_1 >_U f_2 >_U \dots$ dizisi yoktur.

*$h$ fonksiyonu.* $\mathcal{F}$, her $\gamma < \kappa$ için $\{\xi : f(\xi) > \gamma\} \in U$ olacak şekildeki bütün $f : \kappa \to \kappa$ fonksiyonlarının kümesi olsun. Birim fonksiyon $\mathcal{F}$'dedir, çünkü $\{\xi : \xi \le \gamma\}$ kümesinin $\kappa$'dan az elemanı vardır. Öyleyse öyle bir $h \in \mathcal{F}$ vardır ki hiçbir $g \in \mathcal{F}$ için $g <_U h$ sağlanmaz. Aksi hâlde $\mathcal{F}$ içinde adım adım sonsuz bir azalan dizi seçebilirdik.

*$D$ ultrafiltresi.* $D$, $U$'nun $h$ altındaki görüntüsü olsun:
$$ D = \{X \subseteq \kappa : h^{-1}(X) \in U\} . $$ {#eq:msbl-image}
Ters görüntüler kesişimleri ve tümleyenleri korur, dolayısıyla $D$, $\kappa$ üzerinde $\kappa$-tam bir ultrafiltredir. $\gamma < \kappa$ için $h^{-1}(\{\gamma\})$ kümesi büyük $\{\xi : h(\xi) > \gamma\}$ kümesinden ayrıktır. Demek ki $\{\gamma\} \notin D$ olur ve $D$ temel değildir.

*$D$ normaldir.* $f : \kappa \to \kappa$ ve $\{\alpha : f(\alpha) < \alpha\} \in D$ olsun. $D$'nin tanımına göre bu, $\{\xi : f(h(\xi)) < h(\xi)\} \in U$ demektir, yani $f \circ h <_U h$ olur. $h$'nin seçimi gereğince $f \circ h$ fonksiyonu $\mathcal{F}$'de değildir. Öyleyse $\{\xi : f(h(\xi)) \le \gamma\} \in U$ olacak şekilde bir $\gamma < \kappa$ vardır ve bu, $\{\alpha : f(\alpha) \le \gamma\} \in D$ demektir. Bu küme, $\delta \le \gamma$ için $\{\alpha : f(\alpha) = \delta\}$ kümelerinin birleşimidir. Bunlar $\kappa$'dan az sayıda kümedir, dolayısıyla içlerinden biri $D$'dedir.
:::

İspat, $\kappa$-tamlığı son adımda, sayılabilir tamlığı ise $h$'yi bulmak için kullandı. $h$ fonksiyonunu yeniden göreceğiz. Kısım 10.5'te $U$ ultrafiltresi evrenin bir ultrakuvvetini verir ve orada $h$, $\kappa$ ordinalini temsil eder.

Normal bir ultrafiltredeki kümeler nasıl görünür? $C$, $\kappa$ içinde bir [[club-set|club]] olsun. O zaman $C$ her normal ultrafiltrededir (@exr:msbl-club). Demek ki normal bir ultrafiltredeki her küme her club ile kesişir ve durağandır.

## Homojen kümeler

Bir $A$ kümesi ve bir $n$ sayısı için $[A]^n$, $A$'nın tam $n$ elemanlı bütün alt kümelerinin kümesi olsun ve $[A]^{<\omega}$, $A$'nın bütün sonlu alt kümelerinin kümesi olsun. $[A]^n$ ya da $[A]^{<\omega}$ üzerindeki bir fonksiyona *boyama*, değerlerine de renk denir. $[H]^n$ kümesinin bütün elemanları aynı renkteyse $H \subseteq A$ kümesine $[A]^n$'nin bir boyaması için *homojen* denir. Ramsey teoremi (@thm:club-ramsey), doğal sayı ikilileri ve sonlu sayıda renk için sonsuz bir homojen küme verir.

Sayılamaz bir kümenin sayılamaz olan homojen kümeleri var mıdır? Genel olarak, iki renk için bile yoktur.

::: example ex:msbl-sierpinski (Sayılabilir ordinal ikililerinin bir boyaması)
$\alpha < \omega_1$ için $\aleph_1$ tane farklı $r_\alpha$ gerçek sayısı seçin. $\alpha < \beta < \omega_1$ için $\{\alpha, \beta\}$ ikilisini $r_\alpha < r_\beta$ ise *beyaza*, $r_\alpha > r_\beta$ ise *siyaha* boyayın. Yani beyaz bir ikili iki sıralamanın uyuştuğunu, siyah bir ikili ise uyuşmadığını söyler. Hiçbir sayılamaz $H \subseteq \omega_1$ kümesinin homojen olmadığını iddia ediyoruz.

$H$'nin sayılamaz ve bütün ikililerinin beyaz olduğunu varsayalım. O zaman $\alpha \mapsto r_\alpha$, $H$ üzerinde artandır. $\alpha \in H$ için $\alpha'$, $H$'nin bir sonraki elemanı olsun. $\alpha \in H$ için $(r_\alpha, r_{\alpha'})$ açık aralıkları boş değildir ve ikişer ikişer ayrıktır. Her biri bir rasyonel sayı içerir ve bu sayılar farklıdır. Demek ki $H$ sayılabilirdir, bu da bir çelişkidir. Bütün ikililer siyahsa aynı yolla $-r_\alpha$ sayılarını kullanın.
:::

Bu boyama Wacław Sierpiński'nindir [@sierpinski1933]. En çok $2^{\aleph_0}$ ordinalden oluşan her kümenin ikilileri için işe yarar. Demek ki iyi bir bölüntü özelliği olan bir kardinal büyük olmalıdır. Ölçülebilir bir kardinal için umabileceğimiz en iyi özellik doğrudur ve homojen küme üstelik ultrafiltrenin içindedir.

::: theorem thm:msbl-rowbottom (Rowbottom)
$U$, $\kappa$ üzerinde bir normal ultrafiltre ve $\gamma < \kappa$ olsun.

1. $n \ge 1$ ve $F : [\kappa]^n \to \gamma$ olsun. O zaman $F$ için homojen olan bir $H \in U$ kümesi vardır.
2. $F : [\kappa]^{<\omega} \to \gamma$ olsun. O zaman öyle bir $H \in U$ kümesi vardır ki her $n$ için $[H]^n$ kümesinin bütün elemanları aynı renktedir. $H$'nin sonlu bir alt kümesinin rengi yalnızca eleman sayısına bağlıdır.
:::

::: proof
Bu, kısmın en zor ispatıdır. İlk okumada atlayabilirsiniz.

*Madde 1.* $U$ sabit tutulurken ve bütün $F$ fonksiyonları için, $n$ üzerinde tümevarım kullanırız. $n = 1$ için $F$ fonksiyonu $\kappa$'yı en çok $|\gamma|$ parçaya ayırır. Bu sayı $\kappa$'dan küçüktür, dolayısıyla parçalardan biri büyüktür.

İddia $n$ için doğru olsun ve $F : [\kappa]^{n + 1} \to \gamma$ olsun. Her $\alpha < \kappa$ için $x \in [\kappa]^n$ kümelerinin bir $F_\alpha$ boyamasını şöyle tanımlayın:
$$ F_\alpha(x) = F(\{\alpha\} \cup x) \quad \text{eğer } x \text{ kümesinin bütün elemanları şundan büyükse: } \alpha, $$ {#eq:msbl-slice}
ve diğer $x$ için $F_\alpha(x) = 0$ olsun. Tümevarım hipotezi gereğince $F_\alpha$ için homojen olan bir $H'_\alpha \in U$ kümesi vardır. $H_\alpha = \{\xi \in H'_\alpha : \xi > \alpha\}$ olsun. Bu küme de $U$'dadır. $c(\alpha)$, $F_\alpha$'nın $[H_\alpha]^n$ üzerinde aldığı renk olsun.

$c : \kappa \to \gamma$ fonksiyonu $\kappa$'yı $\kappa$'dan az sayıda parçaya ayırır. Öyleyse bir $c_0$ rengi ve bir $A \in U$ kümesi vardır ki bütün $\alpha \in A$ için $c(\alpha) = c_0$ olur. $X$, $H_\alpha$ kümelerinin köşegen kesişimi olsun ve $H = A \cap X$ olsun. @prop:msbl-diagonal gereğince $H$ kümesi $U$'dadır.

$H$'nin $F$ için homojen olduğunu gösterelim. $\alpha < \alpha_1 < \dots < \alpha_n$, $H$'nin elemanları olsun. Her $i$ için $\alpha_i \in X$ ve $\alpha < \alpha_i$, dolayısıyla $\alpha_i \in H_\alpha$ olur. Buradan şu çıkar:
$$ F(\{\alpha, \alpha_1, \dots, \alpha_n\}) = F_\alpha(\{\alpha_1, \dots, \alpha_n\}) = c(\alpha) = c_0 , $$
çünkü $\alpha \in A$.

*Madde 2.* Her $n \ge 1$ için madde 1, $F$'nin $[\kappa]^n$ kümesine kısıtlaması için homojen olan bir $H_n \in U$ kümesi verir. $H = \bigcap_{n \ge 1} H_n$ olsun. $U$ sayılabilir tam olduğundan $H \in U$ olur. $n = 0$ durumu yalnızca boş kümeyle ilgilidir.
:::

@fig:msbl-rowbottom noktalardan ikililere geçiş adımını gösteriyor. Her $\alpha$ için ultrafiltre, $\alpha$'nın sağında büyük bir $H_\alpha$ kümesi seçer ve $\alpha$ bu küme üzerinde yalnızca bir renk görür. Köşegen kesişim bütün bu seçimleri birleştirir.

::: figure fig:msbl-rowbottom {fig=f9-msbl-rowbottom width=0.9}
İkililerin adım adım sabit hâle getirilen bir boyaması. $\alpha$'nın satırı $H_\alpha$'nın noktalarını işaretler; $\alpha$'nın bu noktalarla oluşturduğu ikililer aynı renktedir. Köşegen kesişimin bir $\beta$ noktası, $\alpha < \beta$ olan bütün $\alpha$ satırlarında işaretlidir. Son adımda yalnızca satırları aynı renkte olan noktaları tutarız.
:::

Kısım 10.6'da göreceğimiz gibi, $\mathbf{L}$ içinde böyle kardinaller yoktur. Hatta orada daha zayıf bir bölüntü özelliği yeterlidir: madde 2'deki gibi her boyama için sayılamaz bir homojen küme. Frederick Rowbottom, Scott'ın teoremini böyle iyileştirdi [@rowbottom1971].

::: check chk:msbl-normal
1. $U$, $\kappa$ üzerinde bir normal ultrafiltre olsun. $f(\alpha) = \alpha + 1$ olsun ve $D$, $U$'nun $f$ altındaki görüntüsü olsun. $D$'nin temel olmadığını, $\kappa$-tam olduğunu ve normal olmadığını gösterin. (Hangi fonksiyon $D$'deki bir küme üzerinde regresiftir?)
2. $U$ zaten normalse @thm:msbl-normal ispatındaki $h$ nedir?
3. @thm:msbl-rowbottom ispatı, @ex:msbl-sierpinski içindeki boyama için nerede başarısız olur?
4. @thm:msbl-rowbottom içinde sonsuz sayıda renk olabilir mi? $\kappa$ tane renk olabilir mi?
:::
