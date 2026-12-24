---
title: Bir yüzey üzerindeki eğriler
source: content/G17-geometric-group-theory/10-mapping-class-groups/02-mcgs-curves.md
source_hash: "1ed2d560"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $S$, sınırı olabilen kompakt, bağlantılı ve yönlendirilmiş bir yüzeydir ve içindeki işaretli noktalardan oluşan sonlu bir $P$ kümesiyle birlikte verilir. $S_g$, işaretli noktası olmayan $g$ cinsinden kapalı yüzeydir; $S_{g,n}$ ise aynı yüzeyin $n$ işaretli noktalı hâlidir.

Eğri, birebir ve sürekli bir $S^1 \to S'$ dönüşümünün görüntüsüdür; burada $S'$, $S$'den $\partial S$ ve $P$ çıkarılınca kalan yüzeydir. Yönlendirilmiş olduğunu söylemedikçe eğrinin bir yönü yoktur. Bir eğri $S$ içinde en çok bir işaretli nokta içeren bir diski sınırlıyorsa *aşikâr*dır. $\partial S$'nin bir çemberiyle birlikte, işaretli noktası olmayan bir dairesel halkayı sınırlıyorsa *çevresel*dir. Diğer bütün eğriler *asli*dir. Bir eğri $S$'yi iki parçaya ayırıyorsa ayırandır (@fig:mcgs-curves).

::: figure fig:mcgs-curves {fig=g17-mcgs-curves width=0.95}
Cinsi $2$ olan yüzey üzerinde eğriler. $s$ eğrisi ayırandır ve her iki yanında bir delikli bir simit vardır. Diğer eğriler ayıran değildir ve ayrık $b_1, b_2, c_1$ eğrileri yüzeyi üç delikli iki küreye ayırır.
:::

::: definition def:mcgs-isotopy (Eğrilerin izotopisi)
$a$'dan $a'$'ya bir **eğrilerin izotopisi** (isotopy of curves), $S'$ içindeki $a_s$, $0 \leq s \leq 1$, eğrilerinin $a_0 = a$ ve $a_1 = a'$ olan sürekli bir ailesidir. Böyle bir izotopi varsa $a$ ile $a'$ izotoptur. Yüzeyin bir izotopisi, $\partial S$'nin ve $P$'nin her noktasını sabit bırakan $f_s \colon S \to S$ homeomorfizmalarının sürekli bir ailesidir.
:::

Bir homotopi, eğrinin yol boyunca kendini kesmesine izin verebilir. Yüzeylerde bu bir fark yaratmaz, ama uzun ispatları vermiyoruz.

::: theorem thm:mcgs-homotopy-isotopy (Homotopi ve izotopi, ispatsız) {lean="none: not in Mathlib"}
1. $S'$ içinde homotop olan, aşikâr olmayan iki eğri izotoptur. Aynısı, uçları $\partial S$ içinde aynı olan ve içi $S'$ içinde kalan iki gömülü yay için de, uçlar sabit kalırsa geçerlidir.
2. $S'$ içinde bir noktaya homotop olan bir eğri, işaretli noktası olmayan bir diski sınırlar. İzotop olan, aşikâr olmayan ayrık iki eğri, işaretli noktası olmayan bir dairesel halkayı sınırlar.
3. Eğrilerin ya da uçları sabit yayların bir $a_s$ izotopisi için, yüzeyin $f_0 = \mathrm{id}$ ve $f_s(a_0) = a_s$ olan bir $f_s$ izotopisi vardır.
:::

İlk iki olgu Baer'e aittir [@baer1928]; Epstein bunları pürüzsüzlük üzerine varsayımlar olmadan ispatlamıştır [@epstein1966; @farbmargalit2012].

## Kesişme sayısı

İki eğri sonlu sayıda noktada buluşuyor ve bu noktalarda birbirini kesip geçiyorsa transversaldir. Küçük bir izotopi, herhangi iki eğriyi transversal yapar.

::: definition def:mcgs-intersection (Geometrik kesişim sayısı)
İki eğrinin $i(a, b)$ **geometrik kesişim sayısı** (geometric intersection number), $a$ ve $b$'ye izotop olan transversal $a'$ ve $b'$ eğrilerinin kesişme sayılarının en küçüğüdür.
:::

Teoremin 3. maddesi gereğince $a$'yı hareket ettirmek yeter. $a$'nın paralel bir kopyası $i(a, a) = 0$ olduğunu gösterir. $a$ ile $b$'nin bir *ikigen*i, $S$ içinde işaretli noktası olmayan, $a$'nın bir yayı ile $b$'nin bir yayının sınırladığı ve bu iki yayın yalnızca uçlarında buluştuğu kapalı bir disktir (@fig:mcgs-bigon). $a$ ile $b$ transversalse ve ikigenleri yoksa bu eğrilere *sıkı* deriz.

::: figure fig:mcgs-bigon {fig=g17-mcgs-bigon width=0.95}
(a) $a$ ve $b$ eğrileri dört noktada kesişir ve boyalı disk bir ikigendir. (b) Burada $a$ bu diskin öbür tarafına itilmiştir ve iki kesişme kalır. (c) İki yayın arasındaki disk bir işaretli nokta içerir, bu yüzden ikigen değildir.
:::

::: theorem thm:mcgs-bigon (İkigen ölçütü) {lean="none: not in Mathlib"}
Transversal $a$ ve $b$ eğrilerinin kesişme sayısı ancak ve ancak bu eğriler sıkıysa $i(a, b)$'dir. Bu durumda $S'$ içinde $a$'ya homotop olan her kapalı eğri, kendini kesse bile, $b$ ile en az $i(a, b)$ kez buluşur.
:::

Bu **ikigen ölçütü**nün (bigon criterion) ispatı $S'$'nün evrensel örtüsünü kullanır; $S'$ bir küre değilse bu örtü bir düzlemdir. Aşikâr olmayan bir eğrinin $\pi_1(S')$ içindeki mertebesi sonsuzdur. Bu yüzden yükseltmeleri ayrık doğrulardır ve her biri düzlemi iki yana ayırır.

::: proof
*Plan.* Bir ikigen yok edilebilir. Karşıtı için, sıkı eğrilerin yükseltmelerinin en çok bir kez buluştuğunu gösteririz ve bir dairesel halkada sayarız.

*Bir ikigen varsa*, daha küçük bir ikigen içermeyen bir $D$ ikigeni seçelim. $a$'nın ya da $b$'nin $D$'nin içindeki bir yayı daha küçük bir ikigeni kesip ayırırdı. Bu yüzden $D$'nin $a$ üzerindeki kenarını $D$'nin öbür tarafına itebiliriz. Bu, iki kesişmeyi yok eder ve yeni bir kesişme oluşturmaz.

*$a$ ya da $b$, diyelim ki $a$, aşikârsa ve eğriler sıkıysa*, eğriler ayrıktır. Aksi hâlde $b$'nin yayları $a$'nın diskini parçalara ayırır ve en az iki parça, her eğrinin bir yayıyla sınırlanır. Bunlardan birinde işaretli nokta yoktur, dolayısıyla o parça bir ikigendir.

*Aşikâr olmayan sıkı eğrilerin yükseltmeleri en çok bir kez buluşur.* $a$'nın bir yükseltmesi ile $b$'nin bir yükseltmesinin iki kez buluştuğunu varsayalım. O zaman düzlemde, $a$'nın bir yükseltmesinin bir $\alpha$ yayı ile $b$'nin bir yükseltmesinin bir $\beta$ yayının sınırladığı bir $D$ diski vardır. $D$'yi, içindeki yükseltme kesişmelerinin sayısı olabildiğince az olacak şekilde seçelim. Önceki gibi, hiçbir yükseltme $D$'nin içiyle buluşmaz ve hiçbiri bir kenarı köşelerin arasında kesmez. $p$ örtü dönüşümünün $D$ üzerinde birebir olduğunu gösterelim. O zaman $p(D)$ bir ikigendir ve bu bir çelişkidir.

$g \neq 1$ bir güverte dönüşümü olsun. $D$'nin ve $gD$'nin içleri, düzlemin bütün yükseltmeler boyunca kesilmesiyle oluşan parçalardır, bu yüzden eşit ya da ayrıktırlar. Eşitlerse @thm:fgrp-brouwer gereğince $g$'nin $D$ içinde bir sabit noktası vardır, ama $g$'nin sabit noktası yoktur. Demek ki ayrıktırlar. Şimdi $x$ ve $gx$ noktaları $\alpha$ üzerinde olsun. O zaman $g$, $\alpha$'yı içeren doğruyu korur ve noktalarının hepsini aynı yönde hareket ettirir. Bu yüzden ya $D$'nin ya da $gD$'nin bir köşesi $g\alpha$'nın ya da $\alpha$'nın içinde kalır, ya da $g$, $D$'nin bir köşesini öbür köşesine gönderir. Birincisi olanaksızdır, çünkü orada hiçbir yükseltme kesişmez. İkincisi de olanaksızdır: $a$'ya ve $b$'ye yön verirsek iki köşedeki kesişmelerin işaretleri terstir ve $g$ işaretleri korur. Aynısı $\beta$ için de geçerlidir. $x \in \alpha$ ve $gx \in \beta$ ise ikisi de köşedir ve bu durum yukarıda dışlanmıştır. O hâlde $p$, $D$ üzerinde birebirdir.

*Sayma.* $A_a \to S'$, $\pi_1(S')$'nün $a$ tarafından üretilen alt grubuna karşılık gelen örtü olsun. Bu, açık bir dairesel halkadır ve $a$, onun $\hat a$ orta eğrisine yükselir. Düzlemde $\hat a$'nın ters görüntüsü tek bir $\tilde a$ doğrusudur. $b$'nin ters görüntüsünün bir $\hat b$ bileşeni, $\tilde a$ ile en çok bir kez buluşan bir doğruya yükselir. $\hat b$ kapalıysa bir öteleme bu doğruyu ve $\tilde a$'yı korur; bu yüzden bir kesişme sonsuz sayıda kesişme verirdi, demek ki hiç kesişme yoktur. $\hat b$, $\hat a$'yı kesen bir doğruysa onu bir kez keser, bu yüzden $A_a$'nın iki ucunu birleştirir. $a$ ile $b$'nin kesişmeleri $\hat a$ üzerindeki kesişmelere karşılık gelir. Böylece $|a \cap b|$ bileşen iki ucu birleştirir. $a'$, $a$'ya homotopsa homotopi yükselir ve $a'$'nın $\hat a$'ya homotop olan kapalı bir yükseltmesi vardır. Bu yükseltme, bu bileşenlerin her biriyle buluşur. O hâlde $|a' \cap b| \geq |a \cap b|$ olur.
:::

::: lemma lem:mcgs-tight-family (Sıkı aileler) {lean="none: not in Mathlib"}
Sonlu sayıda eğri, herhangi ikisi sıkı olacak şekilde izotopilerle hareket ettirilebilir. Bazıları başlangıçta ikişer ikişer sıkıysa bunların hareket etmesi gerekmez.
:::

::: proof
Eğrileri, hiçbir nokta üçünün üzerinde olmayacak şekilde transversal yapalım. İkigenler varsa $D$, başka ikigen içermeyen bir ikigen olsun. Üçüncü bir eğri $D$'den, bir kenardan öbürüne giden yaylar hâlinde geçer, çünkü başka yaylar daha küçük ikigenleri kesip ayırırdı. $D$'nin hareket edebilen bir kenarını $D$'nin öbür tarafına itelim. O zaman $D$'nin iki eğrisi iki kesişme kaybeder ve diğer eğrilerle kesişme sayıları değişmez. Dolayısıyla süreç sona erer.
:::

$X$, $S$'nin aşikâr olmayan bir $c$ eğrisi boyunca kesilmesiyle oluşan bir parça olsun. $X$ içinde sıkı olan iki eğri $S$ içinde de sıkıdır, çünkü bir ikigen aşikâr olmayan $c$ eğrisini içermez.

## Simit üzerindeki eğriler

$\mathbb{T} = \mathbb{R}^2/\mathbb{Z}^2$ olsun. Noktaları $\binom uv$ sütunları olarak yazarız ve $u$'yu yukarı, $v$'yi sağa doğru çizeriz. $a$ yukarı giden, $b$ de sağa giden yönlendirilmiş eğri olsun. $H_1(\mathbb{T}) = \mathbb{Z}^2$ içinde $a = \binom10$ ve $b = \binom01$ olur. $\gcd(p, q) = 1$ için yönü $\binom pq$ olan bir doğru, $\mathbb{T}$ içinde eğimi $\frac pq$ olan bir eğri verir: bu eğri $p$ kadar yükselirken sağa doğru $q$ kadar ilerler. Böylece $a$'nın eğimi $\frac10$, $b$'nin eğimi $\frac01$ olur.

Yönlendirilmiş iki transversal eğrinin $x \cdot y$ cebirsel kesişim sayısı, her kesişmeyi, $y$ eğrisi $x$'i sağdan sola kesiyorsa $+1$ ile, aksi hâlde $-1$ ile sayar. Bu sayı yalnızca homoloji sınıflarına bağlıdır ve çift doğrusaldır; ayrıca $y \cdot x = -x \cdot y$ olur. Böylece $b \cdot a = 1$ olur ve şu eşitlik geçerlidir:
$$ \binom pq \cdot \binom rs = qr - ps . $$ {#eq:mcgs-algebraic}
Bir ikigenin köşelerinin işaretleri terstir. Bu yüzden kesişmelerinin hepsi aynı işaretli olan transversal eğriler sıkıdır.

::: proposition prop:mcgs-torus-curves (Simit üzerindeki eğriler) {lean="none: not in Mathlib"}
$S$, işaretli noktası olmayan ya da işaretli noktası $0$ olan $\mathbb{T}$ olsun. Aşikâr olmayan her eğri, $\gcd(p, q) = 1$ olan tek bir $\pm\binom pq$ çifti için, eğimi $\frac pq$ olan bir eğriye izotoptur. $\frac pq$ ve $\frac rs$ eğimleri için $i = |ps - qr|$ olur.
:::

::: proof
*İşaretli nokta yokken.* $c$ aşikâr olmasın. $c$, $\mathbb{T}$'yi ayırsaydı parçalardan birinin cinsi $0$ olurdu ve bir sınır çemberi bulunurdu, yani bu parça bir disk olurdu. O hâlde bir eğri $c$'yi bir kez keser ve $c$'nin $\binom pq$ sınıfı için $\gcd(p, q) = 1$ olur. $c'$, eğimi $\frac pq$ olan ve $c$ ile sıkı olan eğri olsun. Bunların buluştuğunu varsayalım. $c \cdot c' = 0$ olduğundan $c$ boyunca ardışık iki kesişmenin işaretleri terstir. $c$'nin bu ikisi arasındaki yayı $c'$'den ayrılır ve aynı yandan geri gelir. Ama $\mathbb{T}$, $c'$ boyunca kesilince bir dairesel halka olur ve orada böyle bir yay bir diski kesip ayırır. Bu bir ikigendir ve bu bir çelişkidir. Demek ki $c$ bu dairesel halkanın içindedir ve aşikâr değildir; $c$ ile $c'$ izotoptur.

*İşaretli nokta varken.* Aşikâr olmayan bir $c$ eğrisi $\mathbb{T}$ içinde de aşikâr değildir. $f_t$, $\mathbb{T}$'nin $c$'yi bir doğru eğrisine taşıyan bir izotopisi olsun. O zaman $f_t(x) - f_t(0)$, $0$'ı sabit bırakan bir izotopi tanımlar ve $c$'yi paralel bir doğru eğrisine taşır. $0$'dan geçmeyen iki paralel doğru eğrisi, $0$'ın bulunmadığı yanda izotoptur.

*Kesişmeler.* İki doğru eğrisinin bütün kesişmeleri aynı işaretlidir. Bu yüzden bu eğriler sıkıdır ve kesişme sayıları, @eq:mcgs-algebraic ile verilen sayının mutlak değeridir.
:::

::: example ex:mcgs-slopes (Üç eğim)
$\frac10$ ve $\frac21$ eğimleri $i = 1$ verir. $\frac10$ ve $\frac35$ için $5$ buluruz, $\frac21$ ve $\frac35$ için ise $|2 \cdot 5 - 1 \cdot 3| = 7$ buluruz (@fig:mcgs-torus).
:::

::: figure fig:mcgs-torus {fig=g17-mcgs-torus width=0.9}
Karşılıklı kenarları yapıştırılmış bir kare olarak simit. (a) $a$ ve $b$ eğrileri. (b) Eğimleri $\frac21$ ve $\frac35$ olan eğriler ve hepsi aynı işaretli olan $7$ kesişmeleri.
:::

::: check chk:mcgs-curves
1. Eğimi $\frac{3}{2}$ olan bir eğrinin $a$ ile ve $b$ ile en az kaç kesişmesi vardır?
2. Üç işaretli noktalı küre üzerinde hangi eğriler aslidir?
:::
