---
title: Önerme mantığının ötesi
source: content/F2-logic/05-first-order-languages/01-fol-why.md
source_hash: "8e0d122a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 ile 4 önerme mantığını eksiksiz kurdu: formüller, doğruluk atamaları, bir ispat sistemi ve bu ispat sisteminin totolojik sonuçları, yalnızca onları, türettiğini söyleyen teorem. Bu kısım, önerme mantığının neyi ifade edemediğini gösterir ve matematik için bir mantığın gereksinim duyduğu yeni parçaları sıralar.

## Önerme mantığının kaçırdığı bir çıkarım

Eski bir çıkarımı ele alın: “Bütün insanlar ölümlüdür. Sokrates bir insandır. O hâlde Sokrates ölümlüdür.” Üç önermenin hiçbirinde bağlaç yoktur, bu yüzden önerme mantığında her biri bir değişkendir: $p$, $q$ ve $r$. $\{p, q\} \models r$ sonucu yanlıştır, çünkü $v(p) = v(q) = 1$ ve $v(r) = 0$ olan atama bir karşı modeldir. Oysa çıkarım doğrudur ve doğruluğu önermelerin iç yapısına bağlıdır. İlk önerme bütün nesneler hakkında bir şey söyler. Öbür ikisi bir nesneden, Sokrates'ten, ve nesnelerin iki özelliğinden söz eder.

“$x$ bir insandır” için $H(x)$ yüklemini, “$x$ ölümlüdür” için $M(x)$ yüklemini ve Sokrates için bir $s$ adını kullanırsak çıkarım şöyle olur:

$$
\forall x \, (H(x) \to M(x)), \quad H(s) \quad \text{o hâlde} \quad M(s).
$$

Sonuç çıkar, çünkü ilk önerme her nesne için, özellikle $s$ için doğrudur. Bunu görmek için mantığın bir önermenin içine bakması gerekir. Mantıkta $s$ gibi nesne adları, nesneler üzerinde değişen $x$ gibi değişkenler, $H$ ve $M$ gibi özellik sembolleri ve $\forall$ ile $\exists$ niceleyicileri olmalıdır.

## Matematiğin gereksinimleri

Cebirin ya da analizin bir önermesi özelliklerden fazlasını kullanır. Var olan nesnelerden yeni nesneler kuran işlemleri ve iki ya da daha fazla nesne arasındaki bağıntıları kullanır. Niceleyicilerle yazılmış üç önerme şunlardır.

1. Her $x$ tam sayısının toplamsal bir tersi vardır: $\forall x \, \exists y \, (x + y = 0)$.
2. Rasyonel sayıların sıralaması yoğundur: $\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y))$.
3. $\mathbb{Z}_5$ içindeki sıfırdan farklı her elemanın çarpımsal bir tersi vardır: $\forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1))$.

Her önerme bir nesne adı ($0$ ya da $1$), işlem sembolleri ($+$ ve $\cdot$), bir bağıntı sembolü ($<$), eşitlik sembolü, bağlaçlar, niceleyiciler ve değişkenler kullanır. İlk önerme tam sayılar için doğru, doğal sayılar için yanlıştır. İkincisi rasyonel sayılar için doğru, tam sayılar için yanlıştır. Üçüncüsü $\mathbb{Z}_5$ içinde doğru, $2 \cdot y$ değerinin hiçbir zaman $1$ olmadığı $\mathbb{Z}_6$ içinde yanlıştır. Yani bir önermenin kendine ait bir doğruluk değeri yoktur. Nesneler kümesini ve $0$, $1$, $+$, $\cdot$ ve $<$ sembollerinin o kümedeki anlamını belirlediğimizde bir doğruluk değeri kazanır.

Bu yüzden bu bölüm, Bölüm 1'de olduğu gibi önce dizgileri, sonra anlamlarını tanımlar. Doğruluğun tanımı formüller üzerinde bir özyinelemedir; bir doğruluk atamasının $\overline{v}$ genişlemesi de @thm:plf-valuation-extension teoreminde böyleydi. Yeni durum niceleyicidir ve yeni bir araç ister: değişkenlere nesnelerin atanması.

## “Birinci mertebeden” sözü

Bu mantıkta değişkenler yapının nesneleri üzerinde değişir, yalnızca onlar üzerinde. Bir formül “her $x$ elemanı için” diyebilir ama “evrenin her $X$ alt kümesi için” ya da “evren üzerindeki her fonksiyon için” diyemez. “Birinci mertebeden” sözünün anlamı budur. Eleman kümeleri için değişkenleri olan bir mantık ikinci mertebedendir. Doğal sayıların tümevarım ilkesi bütün sayı kümelerinden söz eder: $0$'ı içeren ve $n$'yi içerdiğinde $n + 1$'i de içeren her küme bütün sayıları içerir. Bu yüzden birinci mertebeden bir cümle değildir. Bölüm 10 onu her formül için bir tane olmak üzere sonsuz bir birinci mertebeden cümle listesiyle değiştirir.

Bu sınırlamanın bir bedeli ve bir kazancı vardır. Bedel anlatım gücüdür. Bölüm 8, hiçbir birinci mertebeden cümle kümesinin “evren sonludur” demediğini ve böyle hiçbir kümenin, izomorfizma farkıyla, tek modelinin doğal sayılar olmadığını gösterir. Kazanç tam bir ispat sistemidir. Bölüm 6 niceleyiciler için ispat kuralları verir, Bölüm 7 de bu kuralların her sonucu türettiğini ispatlar. Evrenin bütün alt kümeleriyle okunan ikinci mertebeden mantığın bu özellikte bir ispat sistemi yoktur.

## Aynı cümle birçok yapıda

@fig:fol-opening içindeki resimde $<$ sembolü her kümenin olağan sıralamasını anlatır, ama başka anlamlara da izin vardır. $<$, $\{1, 2, 3, 4, 5, 6\}$ kümesinde “böler” anlamına gelirse cümle doğrudur, çünkü her $x$ kendini böler. $<$, $\mathbb{N}$ üzerinde $x = y + 1$ bağıntısı anlamına gelirse cümle $x = 0$'da yanlıştır. Bir formül yalnızca önermenin biçimini belirler. Anlamı yapı belirler.

Bu bakış açısı sorduğumuz soruları değiştirir. Bir $\sigma$ cümlesi için şunu sorarız: $\sigma$ hangi yapılarda doğrudur? $\sigma$ her yapıda doğru mudur? $\sigma$ bir aksiyomlar kümesinden çıkar mı, yani aksiyomların doğru olduğu her yapıda doğru mudur? @sec:fol-models kısmı bu soruları, sıralamaların, denklik bağıntılarının ve grupların aksiyomlarını örnek alarak kesinleştirir.
