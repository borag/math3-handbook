---
title: Notlar
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/notes.md
source_hash: "fbae6a64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Girard 1629'da, küresel bir üçgenin alanının yarım küreye oranının, açılar toplamının iki dik açıdan fazlasının dört dik açıya oranına eşit olduğunu belirtti [@girard1629]. G2 cildi onun teoremini, @thm:lgb-girard ispatında olduğu gibi, küresel ikigenlerle ispatlar. 1780'lerde Paris ve Greenwich gözlemevleri bir üçgenler zinciriyle birleştirildi. Bu ölçüm için Legendre, küçük bir küresel üçgenin, her açıdan fazlalığın üçte biri alınırsa, aynı kenarlara sahip bir düzlem üçgeni gibi çözülebileceğini buldu. Bu, @thm:lgb-legendre ile verilen teoremdir.

Gauss, yüzeyler için teoremi 1827 tarihli Disquisitiones adlı eserinin 20. maddesinde verdi [@gauss1827]. En kısa çizgilerle oluşan bir üçgende, açılar toplamının iki dik açıdan fazlası, üçgenin integral eğriliğine eşittir. Bu da üçgenin yardımcı küre üzerindeki görüntüsünün işaretli alanıdır. İspatında bir köşe etrafında jeodezik kutupsal koordinatlar ve bu koordinatlarda bir jeodezik boyunca açının değişimi için formül kullanılır. 26. ile 29. maddeler arasında küçük bir jeodezik üçgeni, aynı kenarlara sahip düzlem üçgeniyle karşılaştırır ve Legendre'ın kuralını her yüzeye genişletir. Bunu, Hannover ölçümünden Brocken, Hohehagen ve Inselsberg üçgenine uygular. Bu üçgenin fazlalığı yaklaşık 15 yay saniyesidir (@exr:lgb-gauss1827).

Bonnet, 1848 tarihli makalesinde teoremi herhangi eğrilerle sınırlanan bölgelere genişletti [@bonnet1848]. Bir eğrinin teğet düzleme izdüşümünün eğriliğine jeodezik eğrilik adını verdi. Daire geometrisine sahip ve sınırında köşe olmayan bir yüzey parçası için basit bir toplam buldu. Sınır boyunca jeodezik eğriliğin integrali ile integral eğriliğin toplamı $2\pi$'dir (@exr:lgb-bonnet1848). @thm:lgb-gauss-bonnet teoreminin dış açılı biçimi ve bir çatı ile Green teoremi kullanan ispat, modern kitaplardaki gibidir. Bir haritada teğetin dönmesi, Hopf'un 1935'te ispatladığı dönen teğetler teoremini kullanır [@hopf1935].

Foucault, 1851'de Paris'te Dünya'nın dönüşünü bir sarkaçla gösterdi [@foucault1851]. Önce mahzeninde $2$ m'lik bir tel, sonra Gözlemevi'nde $11$ m'lik bir tel, Mart 1851'de de Panthéon'un kubbesi altında $67$ m'lik bir tel kullandı. Akademi'ye sunduğu notta, $v_0$ enleminde dönme hızını, Dünya'nın dönme hızı çarpı $\sin v_0$ olarak verir (@exr:lgb-foucault1851). Burada hız, bir enlem boyunca paralel taşımadan çıkar (@prop:lgb-foucault). Dünya'ya bağlı çatıdaki Coriolis kuvvetiyle birlikte sarkacın fiziği bu ciltte yoktur.

## Buradan nereye

Bölüm 10 kompakt bir yüzeyi basit bölgelere keser ve yerel teoremi parçalar üzerinde toplar. Köşelerdeki açılar ve sınır integralleri birleşerek $2\pi$ çarpı Euler karakteristiği olur ve sonuç, global Gauss-Bonnet teoremi $\iint_S K\,dA = 2\pi\chi(S)$ olur. @exr:lgb-annulus ilk adımdır: bir kuşak için teoremde $2\pi$ yerine $0$ bulunur. Bölüm 12 @thm:lgb-angle-sum teoremini, alanın $\pi$ eksi açılar toplamı olduğu hiperbolik düzlemin üçgenleri için kullanır.

G8 cildinde @sec:lgb-angles kısmındaki çatı, bir Riemann yüzeyi üzerinde ortonormal çatı olur ve $a\,du + b\,dv$ onun bağlantı formu olur. Onun dış türevi, alan formunun $-K$ katıdır. İspatın Green teoremini kullanan adımı budur. @thm:lgb-holonomy ve @prop:lgb-small-loop, bir bağlantının eğriliğinin alan başına holonomisi olduğu olgusunun iki boyutlu hâlidir. Chern'in teoremi bütün çift boyutlarda veren içsel ispatı, yani Chern-Gauss-Bonnet teoremi, G11'dedir.

## Başka kitaplar

[@docarmo2016, Kısım 4-5], yerel teoremi ortogonal bir parametrizasyon ve Green teoremiyle ispatlar. Jeodezik üçgenlerin açılar toplamını, basit bir bölge etrafındaki holonomiyi ve global teoremi çıkarır. Kitabın 4-4 kısmında kovaryant türevin cebirsel değeri ve iki alan arasındaki açı vardır. [@pressley2010, Bölüm 13], teoremi basit kapalı eğriler ve eğrisel çokgenler için ispatlar ve holonomi ile Gauss eğriliği hakkında bir kısım içerir. Mathlib'de bir Öklid afin uzayının üç noktasının yönsüz açısı `EuclideanGeometry.angle` olarak, bir üçgenin açılar toplamı da `EuclideanGeometry.angle_add_angle_add_angle_eq_pi` olarak bulunur [@mathlib2026]. İspatın ihtiyaç duyduğu biçimde bir Green teoremi yoktur ve $\mathbb{R}^3$ içindeki bir yüzeyin jeodezik eğriliği ya da Gauss eğriliği de yoktur.
