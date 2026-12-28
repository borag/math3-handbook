---
title: Düzlemde izotopi
source: content/F14-monoidal-categories/03-string-diagrams/05-strd-isotopy.md
source_hash: "be2b8fc0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eğriler ve herhangi bir yükseklikte kutular çiziyoruz. Kimse onu şeritlere bölmeden önce böyle bir çizimin anlamı nedir? Joyal ve Street bu soruyu 1991'de cevapladı. Bu cilt onların teoremine dayanmaz, çünkü buradaki resimlerin her biri bir katman listesini gösterir.

::: definition def:strd-progressive (İlerleyen düzlem çizgesi)
$y_0 < y_1$ gerçek sayılar olsun. $\mathbb{R} \times [y_0, y_1]$ şeridinde bir **ilerleyen düzlem çizgesi** (progressive plane graph), şeridin içindeki, *düğüm* denen sonlu sayıda noktadan ve *ayrıt* denen sonlu sayıda eğriden oluşur; öyle ki

1. her ayrıt, uzunluğu pozitif olan kapalı bir $J \subseteq [y_0, y_1]$ aralığında sürekli bir $x$ fonksiyonu için $\{ (x(y), y) : y \in J \}$ biçimindedir;
2. bir ayrıtın her ucu ya bir düğümdür ya da $y = y_0$ ve $y = y_1$ doğrularından birinin üzerindedir;
3. iki ayrıt yalnızca her ikisinin de ucu olan düğümlerde kesişir ve hiçbir ayrıtın içinde bir düğüm yoktur.
:::

Koşul 1 gereğince her ip hep aşağı iner. Bir düğümde, yukarıdan gelen ayrıtların soldan sağa bir sırası vardır; aşağı inen ayrıtların da öyle.

Çizgenin bir $\Sigma$ imzasıyla bir *etiketlemesi*, her ayrıta bir harf ve her düğüme bir kutu koyar. Bir düğüme yukarıdan gelen ayrıtların harfleri, o düğümün kutusunun kaynağını, aşağı inenlerin harfleri ise hedefini oluşturmalıdır. Üst doğrudaki harfler çizgenin $p$ kaynağını, alt doğrudakiler ise $q$ hedefini oluşturur. Bir *deformasyon*, şeritteki etiketli ilerleyen çizgelerden oluşan, her $t \in [0, 1]$ için bir çizge içeren bir ailedir; bu ailede düğümler ve ayrıtlar sürekli olarak hareket eder, etiketler ise kalır. @fig:strd-isotopy bunlardan birini gösteriyor.

::: figure fig:strd-isotopy {fig=f14-strd-isotopy width=0.95}
Solda ve ortada: bir ilerleyen düzlem çizgesinin bir deformasyondan önceki ve sonraki hâli. $g$ kutusu $f$ kutusunun yukarısına çıkar ve bütün ipler hep aşağı iner. Sağda: bu ip aşağı iner, yukarı döner ve yine aşağı iner. Bu çizge ilerleyen değildir.
:::

::: theorem thm:strd-joyal-street (Joyal ve Street 1991)
$\mathcal{C}$, $\Sigma$'nın bir $X$ atamasıyla birlikte katı bir monoidal kategori olsun. $\Sigma$ ile etiketlenmiş her ilerleyen düzlem çizgesinin $\mathcal{C}$ içinde bir $p(X) \to q(X)$ değeri vardır. Çizgeyi yatay doğrularla, her şerit yan yana duran kutuların ve iplerin bir sırası olacak şekilde şeritlere bölün. O zaman böyle her bölme için değer, şeritlerin değerlerinin bileşkesidir. Değer bir deformasyon altında değişmez.
:::

Bunu ispatlamıyoruz [@joyalstreet1991]. Fikrin üç adımı vardır.

- *Bölmek.* Düğüm bulunmayan bir yükseklikteki yatay doğru, koşul 1 gereğince, her ayrıtı en çok bir kez keser ve üzerinde bir sözcük okuruz. Her şerit yan yana duran kutuların ve iplerin bir sırası olacak şekilde sonlu sayıda böyle doğru alın. Bir şeridin değeri, parçalarının tensör çarpımıdır.
- *İki bölmeyi karşılaştırmak.* Her iki bölmenin doğrularını birlikte alın. Bir doğru daha eklemenin değeri değiştirmediğini görmek yeterlidir ve bu, bir şerit için yer değiştirme yasasıdır.
- *Deforme etmek.* Küçük bir deformasyondan sonra da bölmenin doğruları hiçbir düğüme değmez ve aynı ayrıtları aynı sırayla keser. Dolayısıyla değer kalır. $[0, 1]$ aralığı kompakttır, bu yüzden sonlu sayıda küçük deformasyon yeterlidir.

@thm:strd-value içinde bir diyagramın baştan beri katmanları vardır. Burada ise değer yalnızca eğrilere bağlıdır. Bir deformasyon iki kutunun yüksekliklerini değiştirebilir, ama bir kutuyu bir ipin içinden geçiremez. Bir kutu bir ipin öbür yanına ancak ipin bir ucunun çevresinden dolaşarak geçebilir; @ex:strd-cup örneğinde $g$'nin yaptığı budur.

@fig:strd-isotopy içindeki sağdaki çizgenin burada bir değeri yoktur. Geri dönen bir ip için, @sec:strd-functors kısmında ve Bölüm 6'da olduğu gibi, iki yeni kutu ve bunlar için eşitlikler gerekir.
