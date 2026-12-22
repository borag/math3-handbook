---
title: Homomorfizmalar, normal alt gruplar ve bölüm grupları
source: content/A3-groups/03-homomorphisms-quotients/index.md
source_hash: "06f673b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$D_4$ tablosunun satırlarını ve sütunlarını $\{e, r^2\}$, $\{r, r^3\}$, $\{s, r^2 s\}$ ve $\{rs, r^3 s\}$ ikililerine göre sıralayın ve her elemanı kendi ikilisinin rengiyle boyayın. Tablo, $2 \times 2$ boyutunda on altı bloğa ayrılır ve her bloğun tek bir rengi vardır (@fig:hom-opening). Demek ki bloklar kendi aralarında çarpılır ve dört ikili, kendi tablosu olan mertebesi 4 olan bir grup oluşturur. Bu bir bölüm grubudur: $D_4$'ün merkezine bölünmüş hâli.

::: figure fig:hom-opening {fig=a3-hom-opening width=0.95}
Solda: $D_4$ tablosu; satırlar ve sütunlar $Z = \{e, r^2\}$ merkezinin yan kümelerine göre sıralanmış ve her eleman kendi yan kümesinin rengiyle boyanmış. Her $2 \times 2$ bloğun tek bir rengi var. Sağda: $Z$, $rZ$, $sZ$ ve $rsZ$ dört yan kümesinin aynı renklerle tablosu, yani Klein dörtlü grubunun tablosu.
:::

Bazı alt gruplara bu biçimde bölmek mümkün değildir. $S_3$'ün $\langle (1\ 2) \rangle$ alt grubunda bloklar karışıktır ve iki yan kümenin çarpımı bir yan küme olmaz. İşe yarayan alt gruplar normal alt gruplardır ve bunlar tam olarak homomorfizmaların çekirdekleridir. Homomorfizmalar, gruplar arasında çarpımları koruyan dönüşümlerdir. Birinci izomorfizma teoremi, bir homomorfizmanın bir bölüm dönüşümü ve ardından gelen bir izomorfizmadan oluştuğunu söyler. Bu teorem $\mathbb{R}/\mathbb{Z}$ grubunu çemberle, $\mathrm{GL}_n(\mathbb{R})/\mathrm{SL}_n(\mathbb{R})$ grubunu sıfırdan farklı gerçek sayılarla, $S_n/A_n$ grubunu da $\{1, -1\}$ ile özdeşleştirir.

Bu bölüm önce homomorfizmaları çekirdekleri ve görüntüleriyle tanımlar, sonra otomorfizmaları, eşlemeyi ve merkezi ele alır. Normal alt grupları ve bölüm gruplarını tanımlar, üç izomorfizma teoremini ve karşılık teoremini ispatlar. Sonunda komütatör alt grubuyla biter: bölümü değişmeli olan en küçük normal alt grup. İki kısa program normalliği test eder ve bir bölümün tablosunu kurar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- gruplar arasındaki bir dönüşümün homomorfizma olup olmadığına karar vermek, çekirdeğini ve görüntüsünü bulmak;
- küçük grupların otomorfizma gruplarını, eşleniklerini ve merkezini hesaplamak;
- bir alt grubun normalliğini elle ya da üreteçlerle test etmek;
- $G/N$ bölümünü ve tablosunu kurmak, birinci izomorfizma teoremiyle onu bilinen bir grupla özdeşleştirmek;
- bölümleri ve alt gruplarını bulmak için ikinci ve üçüncü izomorfizma teoremlerini ve karşılık teoremini kullanmak;
- küçük grupların komütatör alt gruplarını ve değişmelileştirmelerini hesaplamak.

## Ön koşullar

İspatlar üzerine olan eş ciltten [[equivalence-relation|denklik bağıntıları]], [[quotient-set|bölüm kümeleri]] ve bunlar üzerindeki fonksiyonları (Bölüm 6) ve [[residue-class|kalan sınıflarını]] (Bölüm 9) bilmeniz gerekir. A1'den doğrusal dönüşümlerin [[kernel|çekirdeklerini]] ve [[image|görüntülerini]] (Bölüm 6), [[determinant|determinantı]] ve [[permutation-sign|permütasyonun işaretini]] (Bölüm 7) bilmeniz gerekir. Bölüm 1 ve 2'den [[group|grupları]], [[group-isomorphism|izomorfizmaları]], [[subgroup|alt grupları]], [[subgroup-coset|sol yan kümeleri]] ve Lagrange teoremini bilmeniz gerekir.
