---
title: Özet
source: content/F6-category-theory/01-categories/summary.md
source_hash: "811615d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Serbest grubun, polinom halkasının, uzayların çarpımının ve en küçük üst sınırın evrensel özellikleri tek bir biçime sahiptir: verilen oklar ve var olan, tek olan bir ok daha (@sec:cat-opening).
- Bir kategorinin nesneleri, morfizmaların hom-kümeleri $\mathcal{C}(X, Y)$, birleşmeli bir bileşkesi ve $1_X$ birim morfizmaları vardır (@def:cat-category). Bileşkeler arasındaki bir eşitlik değişmeli diyagram olarak çizilir (@def:cat-commutative-diagram). Bir nesnenin birimi tektir (@prop:cat-identity-unique).
- Kümeler, gruplar, değişmeli gruplar, halkalar, vektör uzayları, modüller, uzaylar, kısmi sıralı kümeler ve monoidler, dönüşümleriyle birlikte $\mathsf{Set}$, $\mathsf{Grp}$, $\mathsf{Ab}$, $\mathsf{Ring}$, $\mathsf{Vect}_K$, $\mathsf{Mod}_R$, $\mathsf{Top}$, $\mathsf{Pos}$ ve $\mathsf{Mon}$ kategorilerini oluşturur. Bir morfizma kaynağını ve hedefini taşır.
- Bir monoid tek nesneli bir $\mathsf{B}M$ kategorisidir. Bir ön sıralama ise iki nesne arasında en çok bir morfizma bulunan bir kategoridir (@prop:cat-thin). $12$'nin bölenleri $6$ nesne ve $18$ morfizma verir. $K$ üzerindeki matrisler, nesneleri $n$ sayıları olan $\mathrm{Mat}_K$ kategorisini oluşturur. $\mathsf{1}$, $\mathsf{2}$, $\mathsf{3}$ kategorilerinin ve paralel çiftin sırasıyla $1$, $3$, $6$ ve $4$ morfizması vardır.
- İzomorfizma, tersi olan bir morfizmadır ve ters tektir (@def:cat-isomorphism, @prop:cat-inverse-unique). $\mathsf{Top}$ ve $\mathsf{Pos}$ içinde bire bir örten bir morfizma izomorfizma olmak zorunda değildir. Bir kısmi sıralamada tek izomorfizmalar birim morfizmalardır (@prop:cat-poset-iso). Grupoit, her morfizmasının izomorfizma olduğu bir kategoridir.
- Monomorfizma soldan, epimorfizma sağdan sadeleşir (@def:cat-mono-epi). Yapılı kümelerin kategorilerinde monomorfizmalar bire bir morfizmalardır (@thm:cat-mono-concrete). $\mathsf{Set}$ ve $\mathsf{Grp}$ içinde epimorfizmalar örten olanlardır (@thm:cat-epi-grp). Ancak $\mathbb{Z} \to \mathbb{Q}$, $\mathsf{Ring}$ içinde hem mono hem epidir ve izomorfizma değildir (@thm:cat-epi-ring). Görüntüsü yoğun olan bir dönüşüm de $\mathsf{Haus}$ içinde epidir.
- Parçalanan bir monomorfizmanın bir retraksiyonu, parçalanan bir epimorfizmanın bir kesiti vardır (@def:cat-split). $\mathsf{Set}$ içinde ancak ve ancak seçim aksiyomu geçerli ise her örten dönüşüm parçalanır (@prop:cat-split-choice). Parçalanan epimorfizma olan bir monomorfizma izomorfizmadır (@thm:cat-split-iso).
- $\mathcal{C}^{\mathrm{op}}$ karşıt kategorisi her oku ters çevirir. Bütün kategorilerde doğru olan bir önermenin, bütün kategorilerde doğru olan bir düali vardır (@thm:cat-duality). Bu yüzden mono ile epi, retraksiyon ile kesit birlikte ispatlanır.
- $\mathcal{C} \times \mathcal{D}$ çarpım kategorisi, $X$ üzerindeki nesnelerin $\mathcal{C}/X$ dilim kategorisi ve $\mathsf{Grp}$ içindeki $\mathsf{Ab}$ ile $\mathsf{Top}$ içindeki $\mathsf{Haus}$ gibi alt kategoriler, eski kategorilerden yeni kategoriler yapar. Bir morfizmanın mono, epi ya da izo olması kategoriye bağlıdır.
- $\mathsf{Set}$'in nesneleri bir öz sınıf oluşturur (@prop:cat-no-set-of-sets). Küçük bir kategorinin nesneleri bir kümedir ve kitaptaki her kategori yerel olarak küçüktür (@def:cat-small). Erişilemez kardinallerden gelen evrenler ve Lean'in evren düzeyleri büyüklükleri kesinleştirir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{ob} \mathcal{C}$ | bir C kategorisinin nesnelerinin sınıfı | @sec:cat-definition |
| $\mathcal{C}(X, Y)$ | bir C kategorisinin hom-kümesi, yani X'ten Y'ye morfizmalarının kümesi, C(X, Y) olarak | @sec:cat-definition |
| $\operatorname{Hom}(X, Y)$ | bir kategorinin iki nesnesinin hom-kümesi, X'ten Y'ye morfizmaların kümesi | @sec:cat-definition |
| $g \circ f$ | bir kategorinin iki morfizmasının bileşkesi, önce sağdaki, sonra soldaki | @sec:cat-definition |
| $1_X$ | bir X nesnesinin birim morfizması, 1_X olarak | @sec:cat-definition |
| $\mathsf{Set}$ | kümelerin ve fonksiyonların kategorisi | @sec:cat-definition |
| $\mathsf{Grp}$ | grupların ve grup homomorfizmalarının kategorisi | @sec:cat-definition |
| $\mathsf{Ab}$ | değişmeli grupların ve grup homomorfizmalarının kategorisi | @sec:cat-definition |
| $\mathsf{Ring}$ | halkaların ve halka homomorfizmalarının kategorisi | @sec:cat-definition |
| $\mathsf{CRing}$ | değişmeli halkaların ve halka homomorfizmalarının kategorisi | @sec:cat-definition |
| $\mathsf{Vect}_K$ | bir K cismi üzerindeki vektör uzaylarının ve doğrusal dönüşümlerin kategorisi, Vect_K olarak | @sec:cat-definition |
| $\mathsf{Mod}_R$ | bir R halkası üzerindeki modüllerin ve modül homomorfizmalarının kategorisi, Mod_R olarak | @sec:cat-definition |
| $\mathsf{Top}$ | topolojik uzayların ve sürekli dönüşümlerin kategorisi | @sec:cat-definition |
| $\mathsf{Pos}$ | kısmi sıralı kümelerin ve monoton dönüşümlerin kategorisi | @sec:cat-definition |
| $\mathsf{Mon}$ | monoidlerin ve monoid homomorfizmalarının kategorisi | @sec:cat-definition |
| $\mathsf{B}M$ | bir M monoidinin tek nesneli kategorisi, B M olarak | @sec:cat-small |
| $\mathrm{Mat}_K$ | bir K cismi üzerindeki matrislerin kategorisi, Mat_K olarak | @sec:cat-small |
| $\mathsf{1}$ | tek nesneli ve tek morfizmalı kategori | @sec:cat-small |
| $\mathsf{2}$ | 0 ve 1 nesneleri olan, birimlerin dışında 0'dan 1'e bir morfizması bulunan kategori | @sec:cat-small |
| $\mathsf{3}$ | 0 < 1 < 2 sıralamasının altı morfizmalı kategorisi | @sec:cat-small |
| $X \cong Y$ | bir kategorinin iki nesnesi izomorftur | @sec:cat-isomorphisms |
| $\mathsf{Haus}$ | Hausdorff uzaylarının ve sürekli dönüşümlerin kategorisi | @sec:cat-mono-epi |
| $\mathcal{C}^{\mathrm{op}}$ | bir C kategorisinin karşıt kategorisi, C^op olarak | @sec:cat-constructions |
| $\mathcal{C}/X$ | bir C kategorisinin bir X nesnesi üzerindeki dilim kategorisi, C/X olarak | @sec:cat-constructions |
| $\mathsf{FinSet}$ | sonlu kümelerin ve fonksiyonların kategorisi | @sec:cat-constructions |
