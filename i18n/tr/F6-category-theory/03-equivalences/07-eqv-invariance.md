---
title: Bir denkliğin neyi koruduğu
source: content/F6-category-theory/03-equivalences/07-eqv-invariance.md
source_hash: "0e8f5c00"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Denklik, “aynı kategori” fikrinin doğru karşılığıdır. Bir kategorinin sahip olduğu, ama ona denk olan kategorinin sahip olmadığı bir özellik, yapıya değil, nesnelerin nasıl sunulduğuna ilişkindir. Bu kısım, hangi özelliklerin bir denklik boyunca geçtiğini ve hangilerinin geçmediğini gösterir.

## Karşıya geçen özellikler

Bölüm 1, monomorfizmaları ve epimorfizmaları kategorinin morfizmalarıyla tanımladı (@def:cat-mono-epi). Bir $I$ nesnesinin her nesneye tek bir morfizması varsa ona *başlangıç nesnesi*, her nesneden ona tek bir morfizma varsa *son nesne* denir. $\mathsf{Set}$ içinde boş küme başlangıç nesnesi, tek elemanlı her küme son nesnedir. Bölüm 5 bu nesneleri limitler olarak inceler.

::: proposition prop:eqv-preserves (Denklikler kategorik özellikleri korur)
$F \colon \mathcal{C} \to \mathcal{D}$ bir denkliğin parçası olsun ve $f \colon X \to Y$, $\mathcal{C}$ kategorisinin bir morfizması olsun.

1. $f$, ancak ve ancak $F(f)$ bir izomorfizma ise bir izomorfizmadır.
2. $f$, ancak ve ancak $F(f)$ bir monomorfizma ise bir monomorfizmadır. Aynısı epimorfizmalar için de geçerlidir.
3. $X$, ancak ve ancak $F(X)$, $\mathcal{D}$ içinde başlangıç nesnesi ise $\mathcal{C}$ içinde başlangıç nesnesidir. Aynısı son nesneler için de geçerlidir.
:::

::: proof
@thm:eqv-criterion gereğince $F$ tam sadıktır ve $\mathcal{D}$ içindeki her nesne bir $F(W)$ nesnesine izomorftur.

1. Her funktör izomorfizmaları korur (@prop:fnt-preserves-iso) ve $F$ onları @lem:eqv-reflect gereğince yansıtır.
2. $F(f)$ bir monomorfizma olsun ve $f \circ g = f \circ h$ olsun. O zaman $F(f) \circ F(g) = F(f) \circ F(h)$ olur, dolayısıyla $F(g) = F(h)$ olur. $F$ sadık olduğu için $g = h$ bulunur. Şimdi $f$ bir monomorfizma olsun ve $u, v \colon Z \to F(X)$ için $F(f) \circ u = F(f) \circ v$ sağlansın. Bir $\varphi \colon F(W) \to Z$ izomorfizması alın. $F$ tam olduğu için bazı $g, h \colon W \to X$ morfizmaları için $u \circ \varphi = F(g)$ ve $v \circ \varphi = F(h)$ olur. O zaman $F(f \circ g) = F(f \circ h)$ olur, dolayısıyla $f \circ g = f \circ h$ ve $g = h$ bulunur. Yani $u \circ \varphi = v \circ \varphi$ olur ve $\varphi$ bir izomorfizma olduğu için $u = v$ bulunur. Epimorfizmalar, dualite ilkesinden (@thm:cat-duality) çıkar, çünkü $F$ aynı zamanda bir $\mathcal{C}^{\mathrm{op}} \to \mathcal{D}^{\mathrm{op}}$ denkliğidir (@exr:eqv-opposite-equivalence).
3. Her $W$ için $\mathcal{C}(X, W) \to \mathcal{D}(F(X), F(W))$ dönüşümü birebir örtendir. $\mathcal{D}$ içindeki her $Z$ nesnesi ve her $\varphi \colon F(W) \to Z$ izomorfizması için, $\varphi$ ile bileşke almak birebir örten bir $\mathcal{D}(F(X), F(W)) \to \mathcal{D}(F(X), Z)$ dönüşümüdür. Dolayısıyla bütün $\mathcal{C}(X, W)$ kümelerinin tek bir elemanı olduğunda bütün bu hom-kümelerinin de tek bir elemanı olur ve karşıtı da geçerlidir. Son nesneler dualiteden çıkar.
:::

::: lean prop:eqv-preserves
:::

Madde 2'nin ispatı ölçütün iki yarısını da kullandı: bir yön için sadıklığı, öbür yön için tamlığı ve $\varphi$ izomorfizmalarını, sadıklıkla birlikte.

Aynı ispat, morfizmalarla ve bileşkeyle tanımlanan ve nesnelerin eşitliğinden söz etmeyen her özellik için işe yarar. Aşağıdaki değişmezlik ilkesi bunu kesinleştirir. Sonraki bölümlerdeki çarpımlar, limitler ve eşlenik funktörler bu türdendir ve bir denklik hepsini korur.

## Karşıya geçmeyen özellikler

Nesne sayısı korunmaz. $\mathrm{Mat}_K$ kategorisinin nesneleri sayılabilir bir kümedir, $\mathsf{FinVect}_K$ kategorisinin nesneleri ise bir öz sınıftır. $-2, \dots, 2$ tam sayılarının, $|x| \le |y|$ olduğunda $x \le y$ ile verilen ön sıralaması $5$ nesneye sahiptir ve $3$ nesneli $0 < 1 < 2$ zincirine denktir. Yani iskeletsel olmak korunmaz, küçük olmak da korunmaz.

Nesnelerin eşitliği korunmaz. $\mathrm{Mat}_K$ içinde iki izomorf nesne eşittir. $\mathsf{FinVect}_K$ içinde $K^2$ düzlemi ile derecesi $2$'den küçük polinomların uzayı izomorftur ve farklıdır. Dolayısıyla “izomorf nesneler eşittir” önermesi birinci kategoride doğru, ikincisinde yanlıştır. Karşıya geçen şey, nesnelere izomorfizma farkıyla ilişkin bir önermedir.

Bu, çoğu zaman değişmezlik ilkesi denen işe yarar bir kural verir. Bir nesne kendisine izomorf bir nesneyle değiştirildiğinde değişmeyen, bir kategoriye ilişkin bir önerme, bir kategoride ancak ve ancak ona denk olan her kategoride doğruysa doğrudur. Kategori teorisindeki iyi tanımlar bu türden önermelerdir.

::: check chk:eqv-invariance
1. Boş küme $\mathsf{FinSet}$ içinde başlangıç nesnesi midir? $\mathsf{FinSet}$ kategorisinin iskeletinde ona ne karşılık gelir? @thm:eqv-boolean altında $\mathsf{FinBool}$ içinde ne karşılık gelir?
2. $\mathsf{FinSet}$ kategorisinin nesneleri bir öz sınıftır. Bu kategori küçük bir kategoriye denk midir?
3. Kategorilerin izomorfizması tarafından korunan ama bir denklik tarafından korunmayan bir kategori özelliği verin.
:::

## Galois eşlemesi {#sec:eqv-link-a5 link=A5}

Bu kısım bölümü A5'e bağlar ve kitabın geri kalanı ona bağlı değildir. Bir kısmi sıralı küme bir kategoridir ve kısmi sıralı kümelerin bir $P^{\mathrm{op}} \cong Q$ izomorfizması, ancak ve ancak $f(y) \le f(x)$ ise $x \le y$ olan birebir örten bir $f$ fonksiyonudur. Yani böyle bir birebir örten fonksiyon, kısmi sıralı kümelerin bir dual denkliğidir.

Galois teorisi böyle bir birebir örten dönüşüm verir. $L/K$ sonlu bir genişleme olsun ve $G = \operatorname{Aut}(L/K)$ onun [[extension-automorphism|otomorfizmaları]] grubu olsun (A5, @def:splf-automorphism). Bir [[intermediate-field|ara cisim]] $E$, $E$'yi sabit bırakan elemanlardan oluşan $\operatorname{Aut}(L/E)$ alt grubunu verir. Bir $H$ alt grubu da sabit cismi $L^H$'yi verir. İki dönüşüm de içerme sırasını tersine çevirir. Galois teorisinin temel teoremi, bir Galois genişlemesi için bunların birbirinin tersi olan birebir örten dönüşümler olduğunu söyler. Dolayısıyla bir Galois genişlemesi için [[intermediate-field-lattice|ara cisimler kafesi]], $G$'nin alt gruplarının kısmi sıralı kümesine dual denktir. @fig:eqv-galois, $\mathbb{Q}$ üzerinde $L = \mathbb{Q}(\sqrt{2}, \sqrt{3})$ durumunu gösterir.

::: figure fig:eqv-galois {fig=f6-eqv-galois width=0.85}
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ ve $G = V_4 = \{1, \sigma, \tau, \sigma\tau\}$ için Galois eşlemesi. Burada $\sigma$, $\sqrt 2$'nin işaretini, $\tau$ ise $\sqrt 3$'ün işaretini değiştirir. Solda: içermelerin yukarı doğru gittiği beş ara cisim. Sağda: baş aşağı çizilmiş, içermelerin aşağı doğru gittiği beş alt grup. Böylece her alt grup, sabit bıraktığı cismin yerini alır. Burada $\langle \sigma \rangle = \{1, \sigma\}$. Program her alt grubun sabit cismini $1, \sqrt 2, \sqrt 3, \sqrt 6$ tabanında hesaplar ve dönüşümün sırayı tersine çevirdiğini ve $[L : L^H]$ derecesinin $H$'nin mertebesi olduğunu kontrol eder.
:::

$\mathbb{Q}(\sqrt 2, \sqrt 3)$ için otomorfizmalar, A5'teki dört işaret değişimidir (@ex:splf-v4). $1, \sqrt 2, \sqrt 3, \sqrt 6$ tabanında $\{1, \sigma\}$ alt grubu $1$ ile $\sqrt 3$'ün koordinatlarını sabit bırakır, bu yüzden sabit cismi $\mathbb{Q}(\sqrt 3)$'tür. Aynı biçimde $\{1, \tau\}$ alt grubu $\mathbb{Q}(\sqrt 2)$'yi, $\{1, \sigma\tau\}$ alt grubu $\mathbb{Q}(\sqrt 6)$'yı sabit bırakır. Bütün grup $\mathbb{Q}$'yu, aşikâr grup $L$'yi sabit bırakır. Grup büyüdükçe cisim küçülür.

## Sonlu Boole cebirleri {#sec:eqv-link-f2 link=F2}

Bu kısım bölümü F2'ye bağlar ve kitabın geri kalanı ona bağlı değildir. F2, [[boolean-algebra|Boole cebirlerini]] aksiyomlarıyla inceledi. Orada her sonlu $B$ Boole cebiri, atomlarının kuvvet kümesine izomorftur (F2, @thm:bool-finite-representation). @thm:eqv-boolean bu önermeye morfizmaları ekler: kuvvet kümeleri arasındaki homomorfizmalar tam olarak ters görüntülerdir, dolayısıyla sonlu Boole cebirleri, $\mathsf{FinSet}$ kategorisine dual denk bir kategori oluşturur.

Sonsuz bir Boole cebiri için atomlar yetmez ve [[stone-representation|Stone temsili]] bunun yerine ultrafiltreleri kullanır (F2, @thm:bool-stone). Sonlu kümelerin yerini, hem kapalı hem açık kümelerden oluşan bir tabana sahip kompakt Hausdorff uzayları alır ve sürekli bir dönüşümün ters görüntüsü yine bir homomorfizmadır. Bu, @sec:eqv-duality kısmındaki Stone dualitesidir ve sonlu bir cebir için ultrafiltreler atomlara karşılık gelir.
