---
title: Grup, halka, uzay ve sıralamalardan kategoriler
source: content/F6-category-theory/01-categories/index.md
source_hash: "af910c91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Daha önceki dört kitaptan dört teoremin aynı resmi vardır (@fig:cat-opening). Bir $S$ kümesinden bir gruba giden bir fonksiyon, $F(S)$ serbest grubundan çıkan tek bir homomorfizmaya genişler. $R$'den çıkan bir halka homomorfizması ve bir elemanın seçimi, $R[x]$'ten çıkan tek bir halka homomorfizmasına genişler. $X$ ve $Y$ içine giden iki sürekli dönüşüm, $X \times Y$ içine giden tek bir sürekli dönüşümde birleşir. $a \le c$ ve $b \le c$ olan iki bağıntı $a \vee b \le c$ verir. Her resimde bazı oklar verilmiştir ve kesikli bir ok vardır ve bu ok tektir.

::: figure fig:cat-opening {fig=f6-cat-opening width=1}
Ok olarak çizilmiş dört evrensel özellik. (a) A3'teki serbest grup. (b) A4'teki polinom halkası. (c) G1'deki uzayların çarpımı. (d) F1'deki, kısmi sıralı bir kümede en küçük üst sınır. Her panelde düz oklar verilmiştir, kesikli ok ise var olan ve tek olan oktur. Program her özelliği küçük bir durumda kontrol eder, örneğin $\mathbb{Z}[x]$'ten $\mathbb{Z}/7$'ye $3$'te değer alma.
:::

Daha önceki kitaplardaki dört ispat birbirinden ayrıydı ve her biri nesnelerinin elemanlarını kullanıyordu: üreteçlerdeki kelimeler, katsayılar, noktalar, sayılar. Resimler ise hiçbir eleman kullanmaz. Yalnızca okları ve okların bileşkesini kullanırlar. Bu bölüm, böyle bir resmin bir önerme olduğu dili kurar: kategori, birleşme özelliği olan bir bileşkesi ve birim morfizmaları bulunan nesneler ve oklar topluluğudur. Gruplar ve homomorfizmalar bir kategori oluşturur, halkalar, vektör uzayları, topolojik uzaylar ve kısmi sıralı kümeler de öyle. Tek bir grup, tek bir kısmi sıralı küme ve bir cisim üzerindeki matrisler de kategorilerdir. Bu küçük kategoriler, elle kontrol edebileceğiniz ilk örneklerdir.

Sonra bölüm, bir kategorinin yalnızca oklarla tanımladığı ilk kavramları ele alır. İzomorfizma, tersi olan bir oktur. Birebir örten fonksiyonları, grup izomorfizmalarını, doğrusal izomorfizmaları ve homeomorfizmaları geri verir. Monomorfizma ve epimorfizma, soldan ya da sağdan sadeleşen oklardır. Birçok kategoride bunlar sırasıyla birebir dönüşümler ve örten dönüşümlerdir ama hepsinde değil: $\mathbb{Z}$'den $\mathbb{Q}$'ya içerme dönüşümü, halkalar kategorisinde sağdan sadeleşir, oysa örten değildir. Karşıt, çarpım ve dilim kategorileri eski kategorilerden yenilerini yapar ve karşıt kategori sonraki her bölümün işini yarıya indirir. Bölüm büyüklük sorusuyla biter: kümeler bir küme oluşturmaz, bu yüzden bir kategori, sınıflar konusunda biraz dikkat ister.

`fincat` adlı bir Go paketi, sonlu bir kategoriyi bir bileşke tablosu olarak saklar. Aksiyomları kontrol eder, bir kısmi sıralamanın ve bir monoidin kategorisini kurar ve hangi okların monomorfizma, epimorfizma ya da izomorfizma olduğuna karar verir. Sonraki bölümler onu içe aktarır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir nesne, ok ve bileşke topluluğu için bir kategorinin aksiyomlarını kontrol etmek ve aksiyomlarını değişmeli diyagramlar olarak çizmek;
- bir monoidi, bir grubu, bir ön sıralamayı ve bir cisim üzerindeki matrisleri kategori olarak anlatmak ve küçük bir kategorinin bileşke tablosunu yazmak;
- bir kategorinin izomorfizmalarını bulmak ve bir kategorinin grupoit olup olmadığına karar vermek;
- kümeler, gruplar, halkalar ve uzaylar kategorilerinde bir morfizmanın monomorfizma, epimorfizma, parçalanan ya da izomorfizma olup olmadığına karar vermek;
- karşıt, çarpım ve dilim kategorilerini kurmak ve bir teoremi dualine çevirmek için dualite ilkesini kullanmak;
- küçük, yerel olarak küçük ve büyük kategorileri birbirinden ayırmak.

## Ön koşullar

F1'den [[function|fonksiyonları]], onların [[composition|bileşkesini]] ve [[identity-function|birim fonksiyonu]], [[injective|birebir]], [[surjective|örten]] ve [[bijective|birebir örten]] dönüşümleri, [[hasse-diagram|Hasse diyagramları]] ile [[partial-order|kısmi sıralamaları]] (Bölüm 6) ve [[least-upper-bound|en küçük üst sınırı]] bilmeniz gerekir. A3'ten [[group|grupları]] ve onların [[group-homomorphism|homomorfizmalarını]] (A3, Bölüm 1 ve 3) ve [[free-group|serbest grubu]] (A3, Bölüm 11) bilmeniz gerekir. A4'ten [[ring|halkaları]] ve [[ring-homomorphism|halka homomorfizmalarını]] (A4, Bölüm 1), [[polynomial-ring|polinom halkasını]] (A4, Bölüm 5), [[ring-of-fractions|kesirler halkalarını]] (A4, Bölüm 3) ve [[module|modülleri]] (A4, Bölüm 8) bilmeniz gerekir. A1'den [[vector-space|vektör uzaylarını]], [[linear-map|doğrusal dönüşümleri]] ve [[matrix|matrisleri]] (A1, Bölüm 3, 4 ve 6) bilmeniz gerekir. G1'den [[topological-space|topolojik uzayları]], [[continuous-map|sürekli dönüşümleri]] ve [[homeomorphism|homeomorfizmaları]] (G1, Bölüm 1 ve 2), [[product-topology|çarpım topolojisini]] (G1, Bölüm 3) ve [[hausdorff-space|Hausdorff uzaylarını]] (G1, Bölüm 5) bilmeniz gerekir. F3'ten [[class-of-sets|sınıfları]], [[axiom-of-choice|seçim aksiyomunu]], [[inaccessible-cardinal|erişilemez kardinalleri]] ve [[universe-level|evren düzeylerini]] bilmeniz gerekir.
