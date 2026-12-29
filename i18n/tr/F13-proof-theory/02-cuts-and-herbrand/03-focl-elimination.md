---
title: Kesmeler gidebilir
source: content/F13-proof-theory/02-cuts-and-herbrand/03-focl-elimination.md
source_hash: "bfe513f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesme, bir ispattaki lemmadır. Bir öncül $C$'yi ispatlar, öbürü onu kullanır ve sonuç $C$'yi göstermez. Bu yüzden ispatın kullandığı terimler lemmanın arkasında gizli kalabilir. Bu kısımda kesmeleri, en büyük ranklılardan başlayarak kaldırır ve bunun bedelini sayarız.

## Elle bir kesme

::: example ex:focl-one-cut (İki kullanım için bir lemma)
$\forall x \, (P(x) \wedge Q(x))$'ten $P(c) \wedge P(d)$'yi $C = \forall x \, P(x)$ lemmasıyla ispatlarız. Tek yanlı biçimde $H, G$ sekuentini türetiriz. Burada
$$ H = \exists x \, (\neg P(x) \vee \neg Q(x)), \qquad G = P(c) \wedge P(d). $$
Kesmenin sol öncülü lemmayı ispatlar, sağ öncülü onu kullanır:

| Satır | Sekuent | Kural | Yükseklik |
| --- | --- | --- | --- |
| 1 | $P(y), \ \neg P(y) \vee \neg Q(y)$ | veya, $P(y), \neg P(y)$ aksiyomundan | 1 |
| 2 | $H, \ P(y)$ | vardır, $y$ terimiyle | 2 |
| 3 | $H, \ \forall x \, P(x)$ | her, $y$ özdeğişkeniyle | 3 |
| 4 | $P(c), \ \exists x \, \neg P(x)$ | vardır, $P(c), \neg P(c)$ aksiyomundan | 1 |
| 5 | $P(d), \ \exists x \, \neg P(x)$ | vardır, $P(d), \neg P(d)$ aksiyomundan | 1 |
| 6 | $G, \ \exists x \, \neg P(x)$ | ve, 4. ve 5. satırlardan | 2 |
| 7 | $H, \ G$ | $\forall x \, P(x)$ üzerinde kesme, 3. ve 6. satırlardan | 4 |

Üçüncü ve altıncı satırlar eksik $G$ ya da $H$ formülünü zayıflatmayla alır. Kesme formülünün rankı 1'dir.

Kesmeyi kaldırmak için sağ yanda yukarı çıkın. Oradaki adımlar $\exists x \, \neg P(x)$'i $\neg P(c)$'den ve $\neg P(d)$'den yapar. Demek ki lemma yalnızca $c$ ve $d$ için kullanılır. Terslenme gereğince 3. satır, $y$'nin yerine $c$ ya da $d$ konarak, $H, P(c)$ ve $H, P(d)$'yi 2 yükseklikle verir. Şimdi iki $\exists$ adımının yerini, $P(c), \neg P(c)$ aksiyomuyla $P(c)$ üzerinde bir kesme ve $P(d), \neg P(d)$ ile $P(d)$ üzerinde bir kesme alır. Ardından $\wedge$ adımı gelir. Bu türetimin, @fig:focl-reduction içinde alttakinin, yüksekliği yine 4'tür, ama kesme formülleri literaldir.

Literaller üzerindeki iki kesme hiçbir şey yapmaz: $H, P(c)$ sonucu zaten birinci öncüldür, öbürü de öyle. Onlar olmadan yükseklik 3'tür. Sonuç, $H, P(c)$ ve $H, P(d)$'yi her biri kendi $\exists$ adımıyla türetir ve $\wedge$ kuralıyla birleştirir. Lemmanın gizlediği $c$ ve $d$ terimleri artık $\exists$ adımlarının terimleridir.
:::

::: figure fig:focl-reduction {fig=f13-focl-reduction width=1.0}
@ex:focl-one-cut içindeki türetimin birinci adımdan önceki ve sonraki hâli. Önce, sonda $\forall x \, P(x)$ üzerinde tek bir kesme vardır. Sonra, $P(c)$ ve $P(d)$ üzerinde iki kesme vardır ve bunlar $\wedge$ adımının üstünde durur. Noktalar, terslenmenin verdiği, yüksekliği 2 olan türetimlerin yerini tutar.
:::

## İndirgeme lemması

Genelde de kesme formülünün bir tikel evetleme olduğu ya da $\exists$ ile başladığı yanda yukarı çıkarız. Bu yanda türetim, hangi parçayı ya da hangi örneği kullandığını söyler. Öbür yan böyle her kullanıma terslenmeyle cevap verebilir.

::: lemma lem:focl-reduction (İndirgeme) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$C$, $\operatorname{rk}(C) = \rho$ olan bir formül olsun. $\vdash^{a}_{\rho} \Gamma, C$ ve $\vdash^{b}_{\rho} \Gamma, \neg C$ ise $\vdash^{a+b}_{\rho} \Gamma$.
:::

::: proof
*Durum $\rho = 0$.* O zaman $C$ bir literaldir ve türetimlerin hiçbirinde kesme yoktur. Bütün $\Gamma$'lar için birden, $a + b$ üzerinde tümevarım kullanırız. İki sekuent de aksiyomsa $\Gamma$'nın literalleri $C$ ile birlikte geçerlidir, $\neg C$ ile birlikte de geçerlidir. @lem:focl-axioms lemmasının (b) sonucu gereğince $\Gamma$ bir aksiyomdur. Değilse ikisinden birini bir kural çıkarır. Bu $\Gamma, C$ olsun, öbür durum aynıdır. Kuralın esas formülü bir literal değildir, dolayısıyla $C$ değildir ve $\Gamma$'dadır. Her öncül, $M$ yardımcı formülü olmak üzere $\Gamma, M, C$'nin içindedir. Zayıflatma gereğince
$$ \vdash^{a-1}_{0} \Gamma, M, C \quad \text{ve} \quad \vdash^{b}_{0} \Gamma, M, \neg C. $$
Tümevarım hipotezi $\vdash^{a+b-1}_{0} \Gamma, M$ verir. Bunu her öncül için yaparız ve sonra aynı kural $\Gamma$'yı en çok $a + b$ yükseklikle çıkarır. Kural $\forall$ kuralıysa özdeğişkeni $\Gamma, C$'de serbest değildir, dolayısıyla koşul $\Gamma$ için de sağlanır.

*Durum $\rho > 0$.* $C$ ile $\neg C$'nin ve $a$ ile $b$'nin yerlerini değiştirirsek önerme değişmez. Bu yüzden $C$'nin bir tümel evetleme olduğunu ya da $\forall$ ile başladığını varsayabiliriz. O zaman $\neg C$ bir tikel evetlemedir ya da $\exists$ ile başlar. Bütün $\Gamma$'lar için birden, $b$ üzerinde tümevarım kullanır ve $\Gamma, \neg C$'nin türetimindeki son kurala bakarız.

1. $\Gamma, \neg C$ bir aksiyomsa literalleri $\Gamma$'dadır. Dolayısıyla $\Gamma$ bir aksiyomdur.
2. Kural bir kesme ya da esas formülü $\neg C$ olmayan bir kural olsun. Her öncül $\Gamma, M, \neg C$'nin içindedir. Burada $M$ onun yardımcı formülü ya da iki kesme formülünden biridir. $\vdash^{b-1}_{\rho} \Gamma, M, \neg C$ ve zayıflatma gereğince $\vdash^{a}_{\rho} \Gamma, M, C$ elimizdedir. Tümevarım hipotezi $\vdash^{a+b-1}_{\rho} \Gamma, M$ verir. Aynı kural $\Gamma$'yı en çok $a + b$ yükseklikle çıkarır. Bir kesme, rankı $\rho$'dan küçük olan kesme formülünü korur.
3. $\neg C$ esas formül olsun. Yardımcı formülü $\neg B$ biçimindedir. Burada $B$, $C$ bir tümel evetlemeyse $C$'nin iki parçasından biridir, $C = \forall x \, A$ ise bir $t$ terimi için $B = A[t/x]$'tir. Her durumda $\operatorname{rk}(B) < \rho$. Öncül $\Gamma, \neg B, \neg C$'nin içindedir. 2. durumdaki gibi, $\Gamma, \neg B$ bağlamı için tümevarım hipotezi şunu verir:
$$ \vdash^{a+b-1}_{\rho} \Gamma, \neg B. $$
Öbür türetimin terslenmesi (@lem:focl-inversion, madde 3 ya da 4) $\vdash^{a}_{\rho} \Gamma, B$ verir. $B$ üzerinde bir kesme $\Gamma$'yı çıkarır. $b \geq 1$ olduğundan yüksekliği en çok $\max(a, a + b - 1) + 1 = a + b$'dir.
:::

Üçüncü durumda eski kesme yukarıya, öncülün içine çıkar ve daha küçük $B$ formülü üzerinde yeni bir kesme onun altında durur. Eski kesme aksiyomlara ulaşınca yok olur. Tek parçalı $\vee$ kuralı burada işe yarar. Tek $\Gamma, A, B$ öncülüyle, 3. durum her parça için bir tane olmak üzere iki kesme isterdi ve sınır $a + b$'den büyük olurdu.

## Bütün kesmeler

::: theorem thm:focl-cut-elimination (Kesme elemesi) {lean="none: cut elimination for first-order logic is not in Mathlib"}
$d$ ve $\rho$ doğal sayılar olsun.

1. $\vdash^{d}_{\rho+1} \Gamma$ ise $\vdash^{2^d}_{\rho} \Gamma$.
2. $\vdash^{d}_{\rho} \Gamma$ ise $\vdash^{2_\rho(d)}_{0} \Gamma$. Burada $2_0(d) = d$ ve $2_{k+1}(d) = 2^{2_k(d)}$.
:::

::: proof
*Madde 1.* $d$ üzerinde tümevarım kullanırız. $\Gamma$ bir aksiyomsa yapılacak bir şey yoktur. Değilse $d \geq 1$'dir ve son kuralın öncüllerinin yüksekliği en çok $d - 1$ olan türetimleri vardır. Tümevarım hipotezi gereğince, yüksekliği en çok $2^{d-1}$ olan ve kesme formüllerinin rankı $\rho$'dan küçük olan türetimleri vardır.

Son kural, rankı $\rho$ olan bir formül üzerinde bir kesme değilse aynı kuralı kullanırız. Yükseklik en çok $2^{d-1} + 1 \leq 2^{d}$'dir.

Son kural, $\operatorname{rk}(C) = \rho$ olan bir $C$ üzerinde bir kesmeyse @lem:focl-reduction, $\Gamma$'yı en çok $2^{d-1} + 2^{d-1} = 2^d$ yükseklikle ve rankı $\rho$'dan küçük kesme formülleriyle verir.

*Madde 2.* $\rho$ üzerinde tümevarım kullanırız. $\rho = 0$ için ispatlanacak bir şey yoktur. $\vdash^{d}_{\rho+1} \Gamma$ ise madde 1 gereğince $\vdash^{2^d}_{\rho} \Gamma$ olur ve tümevarım hipotezi, kesmesiz ve yüksekliği en çok $2_\rho(2^d) = 2_{\rho+1}(d)$ olan bir türetim verir.
:::

$2_k(1)$ yerine $2_k$ yazarız. İlk değerler şunlardır:
$$ 2_0 = 1, \quad 2_1 = 2, \quad 2_2 = 4, \quad 2_3 = 16, \quad 2_4 = 65536, $$
$2_5 = 2^{65536}$ sayısının ise 19 729 ondalık basamağı vardır. Demek ki $2_\rho(d)$, tepesinde $d$ bulunan, $\rho$ tane ikiden oluşan bir kuledir. Kulenin yüksekliği için yalnızca en büyük rank önemlidir, kesmelerin sayısı değil. @fig:focl-growth bir örnek gösterir.

::: figure fig:focl-growth {fig=f13-focl-growth width=1.0}
@thm:focl-cut-elimination teoreminin, yüksekliği 4 ve kesme rankı 3 olan bir türetim için verdiği sınır. Her adım en büyük ranklı kesmeleri kaldırır ve eski sınırı üsse koyar. Resmin ölçeği, kaç kez logaritma almak gerektiğini sayar, çünkü sıradan hiçbir ölçekte dört sayıya birden yer yoktur.
:::

::: pitfall pit:focl-height-size (Yükseklik boyut değildir)
Teorem yüksekliği sınırlar. Her adımın en çok iki öncülü vardır, dolayısıyla yüksekliği $h$ olan bir türetimde en çok $2^{h+1} - 1$ sekuent bulunur. Çok daha azı da bulunabilir ve kesmeler kaldırılırken sekuentlerin sayısı azalabilir bile. @sec:focl-lower-bound kısmında örnek içeren bir tablo vardır.
:::

@cor:focl-complete ile birlikte teorem, geçerli her sekuentin kesmesiz bir türetimi olduğunu söyler.

## Kesmesiz bir türetim neye benzer

Gentzen'in anlamında, bir formülün *alt formülleri*, formülün kendisi ve parçalarının alt formülleridir. $A \wedge B$ ve $A \vee B$'nin parçaları $A$ ve $B$'dir. $\forall x \, A$ ve $\exists x \, A$'nın parçaları bütün $A[t/x]$ örnekleridir, dolayısıyla sonsuz sayıda olabilirler.

::: corollary cor:focl-subformula (Alt formül özelliği) {lean="none: the calculus is not in Mathlib"}
$\Gamma$'nın kesmesiz bir türetiminde her formül, $\Gamma$'nın bir formülünün alt formülüdür. Özellikle:

1. $\Gamma$'da geçmeyen bir bağıntı sembolü ya da $=$ sembolü türetimde de geçmez;
2. $\Gamma$'da niceleyici yoksa türetimde de yoktur;
3. boş sekuent türetilebilir değildir.
:::

::: proof
2-5 arasındaki kurallarda her yardımcı formül esas formülün bir alt formülüdür ve bir öncülün öbür formülleri sonuçtadır. Demek ki bir öncülün her formülü, sonucun bir formülünün alt formülüdür. Bir alt formülün alt formülü yine bir alt formül olduğundan, kökten yukarı doğru bir tümevarım ilk iddiayı verir. 1. ve 2. maddeler hemen çıkar. Madde 3 için, boş sekuentin bir türetimi @thm:focl-cut-elimination gereğince kesmesiz bir türetime dönüşürdü. Ama boş küme bir aksiyom değildir ve kesme dışındaki her kuralın sonucunda bir esas formül vardır.
:::

Fonksiyon sembolleri 1. maddenin listesinde yoktur. Bir $\exists$ adımı, son sekuentte bulunmayan bir sembol içeren bir terim kullanabilir, örneğin $\exists x \, (P(x) \vee \neg P(x))$'te $g(c)$ terimiyle. Bunun zararı yoktur: Yeni bir sembolle başlayan en büyük terimlerin her birinin yerine aynı değişkeni koyabiliriz ve türetim doğru kalır. (Önce özdeğişkenleri yeniden adlandırın ki hiçbiri bu değişken olmasın.)

::: remark rem:focl-primitive-recursive (Sonlu araçlar)
Madde 3, birinci mertebeden mantığın tutarlı olduğunun bir ispatıdır ve yalnızca sonlu ağaçlardan söz eder. Hiçbir model kullanılmaz. Aksiyomlar bile bir hesapla bulunur ve @lem:focl-axioms lemmasının (b) sonucu yalnızca onun ispatındaki sonlu yapılara ihtiyaç duyar. İspatın tamamı bir programdır: Türetimleri ilkel özyinelemeli fonksiyonlarla değiştirir ve @sec:focl-computing bu programı yazar. $2_\rho(d)$ sınırı $\rho$ ve $d$'nin bir fonksiyonu olarak ilkel özyinelemelidir. Dolayısıyla teorem, Bölüm 1'in sonlu araçlar teorisi olan ilkel özyinelemeli aritmetikte ispatlanabilir. Üstellerin sayısı $\rho$ ile artar ve Bölüm 8 bu konuya döner.
:::

::: check chk:focl-elimination
1. Bir türetimin yüksekliği 3'tür ve kesme formüllerinin rankları 0 ve 2'dir. @thm:focl-cut-elimination kesmesiz yükseklik için hangi sınırı verir?
2. @lem:focl-reduction ispatının 2. durumunda son kural bir kesme olabilir. Bu kesmenin neden kaldırılması gerekmez?
3. @lem:focl-reduction ispatı neden tikel evetlemenin ya da $\exists$'in yanında yukarı çıkar da öbür yanda çıkmaz?
4. $P(c) \vee \neg P(c)$'nin bir türetimi $\forall x \, Q(x)$ formülünü içeriyor. Bu türetim hakkında ne söyleyebilirsiniz?
:::
