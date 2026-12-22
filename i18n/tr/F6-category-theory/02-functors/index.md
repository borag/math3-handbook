---
title: Funktörler ve doğal dönüşümler
source: content/F6-category-theory/02-functors/index.md
source_hash: "c46f0c3f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kategorinin nesneleri arasında oklar vardır. Bu bölüm kategoriler arasına, sonra da bu oklar arasına oklar koyar. @fig:fnt-functor ilk türü küçük bir örnekte gösteriyor. $0 < 1 < 2$ sıralamasının $\mathsf{3}$ kategorisi, $0 < 1$ sıralamasının $\mathsf{2}$ kategorisine gönderilir: her nesne bir nesneye, her ok bir oka gider ve birim morfizmalar ile bileşkeler korunur.

::: figure fig:fnt-functor {fig=f6-fnt-functor width=0.8}
$\mathsf{3}$ kategorisinden $\mathsf{2}$ kategorisine bir funktör. $0, 1, 2$ nesneleri $0, 1, 1$ nesnelerine gider. Her $x \to y$ oku, $x$'in görüntüsünden $y$'nin görüntüsüne giden oka gider. Bu yüzden $1 \to 2$ oku, ilmek olarak çizilen $1$'in birim morfizmasına gider. Program, birim morfizmaların birim morfizmalara ve bileşkelerin bileşkelere gittiğini kontrol eder.
:::

Böyle bir dönüşüm bir funktördür. Funktörler önceki kitaplarda adı konmadan zaten her yerdeydi. Bir grubun altta yatan bir kümesi vardır ve bir homomorfizmanın altta yatan bir dönüşümü vardır: bu, $\mathsf{Grp}$'den $\mathsf{Set}$'e bir funktördür. Bir $S$ kümesi $F(S)$ serbest grubunu verir ve kümeler arasındaki bir dönüşüm serbest gruplar arasında bir homomorfizma verir: bu, öbür yönde bir funktördür. Bir $V$ vektör uzayı $V^{*}$ dual uzayını verir ve bir $T$ doğrusal dönüşümü, ters yöne giden $T'$ dual dönüşümünü verir. Bir uzay yol bileşenlerinin kümesini verir ve bir grup en büyük değişmeli bölüm grubunu verir. Bunların her biri, nesneler üzerindeki bir kuraldır; aynı zamanda dönüşümler üzerinde de işler ve birim morfizmaları ile bileşkeleri korur.

İkinci tür ok, A2'deki eski bir soruyu yanıtlar. Orada bir $V$ uzayından ikinci duali $V^{**}$'a giden dönüşüm bir taban kullanılmadan tanımlanmıştı, oysa $V$'den $V^{*}$'a giden her izomorfizma bir taban gerektiriyordu. İlk dönüşüm için kullanılan “doğal” sözcüğü tanımını burada kazanır: doğal dönüşüm, her nesne için bir dönüşümden oluşan ve her morfizmayla değişmeli olan bir ailedir. İkinci dual dönüşümü doğaldır; $\mathbb{Q}$ üzerinde $V$'den $V^{*}$'a giden hiçbir izomorfizma doğal değildir. Determinant, $G \to G/G'$ bölüm dönüşümü ve kuvvet kümesine giden $x \mapsto \{x\}$ dönüşümü de doğaldır.

$\mathcal{C}$ kategorisinden $\mathcal{D}$ kategorisine giden funktörler, aralarındaki doğal dönüşümlerle birlikte yeni bir kategori, yani funktör kategorisi oluşturur. Bir grup etkisi, grubun tek nesneli kategorisinden çıkan bir funktördür ve bir eşdeğişken dönüşüm bir doğal dönüşümdür; böylece bir grubun etkileri bir funktör kategorisi oluşturur. Bölüm, küçük kategorilerin $\mathsf{Cat}$ kategorisiyle ve $\operatorname{Hom}$ gibi iki değişkenli funktörlerle sona erer.

`functors` adlı bir Go paketi, Bölüm 1'deki `fincat` paketine funktörleri ekler. Bir funktörün yasalarını kontrol eder, bir funktörün sadık olup olmadığına ve tam olup olmadığına karar verir ve iki funktör arasındaki doğal dönüşümleri listeler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- nesneler ve morfizmalar üzerindeki bir kuralın funktör olduğunu kontrol etmek; unutkan, serbest, kuvvet kümesi, değişmelileştirme ve yol bileşeni funktörlerini vermek;
- dual uzay, ters görüntü ve $\operatorname{Hom}(-, X)$ gibi bir kontravaryant funktörü, karşıt kategoriden çıkan bir funktör olarak tanımak;
- bir funktörün sadık, tam ya da tam sadık olup olmadığına karar vermek ve $\mathsf{Set}$'e giden sadık bir funktörle bir kategoriye somut demek;
- bir grup etkisini, bir temsili ve kümelerin bir diyagramını funktör olarak okumak;
- bir dönüşüm ailesinin doğal dönüşüm olduğunu ispatlamak; ikinci dual dönüşümünün doğal olduğunu, $\mathbb{Q}$ üzerinde ise hiçbir $V \to V^{*}$ izomorfizmasının doğal olmadığını göstermek;
- doğal dönüşümlerin dikey ve yatay bileşkelerini almak ve değiş tokuş kuralını kullanmak;
- $[\mathcal{C}, \mathcal{D}]$ funktör kategorisinde ve $\mathsf{Cat}$ kategorisinde çalışmak ve iki değişkenli funktörleri ele almak.

## Ön koşullar

Bölüm 1'den [[category|kategorileri]], [[morphism|morfizmaları]], [[identity-morphism|birim morfizmaları]], [[commutative-diagram|değişmeli diyagramları]], [[category-isomorphism|kategoride izomorfizmayı]], bir [[monoid|monoidin]] $\mathsf{B}M$ kategorisini, bir [[preorder|ön sıralamanın]] kategorisini, [[matrix-category|matrisler kategorisini]], [[opposite-category|karşıt kategoriyi]] ve [[product-category|çarpım kategorisini]] bilmeniz gerekir. A2'den [[dual-space|dual uzayı]], [[dual-map|dual dönüşümü]] ve [[double-dual|ikinci duali]] (A2, Bölüm 3) bilmeniz gerekir. A4'ten bir halkanın [[ring-unit|tersinir elemanlarını]] (A4, Bölüm 1) bilmeniz gerekir. A3'ten [[general-linear-group|genel doğrusal grubu]] (A3, Bölüm 1), bir grubun [[center-of-group|merkezini]] ve [[abelianization|değişmelileştirmeyi]] (A3, Bölüm 3) ve [[group-action|grup etkilerini]] (A3, Bölüm 4) bilmeniz gerekir. A1'den [[determinant|determinantı]] (A1, Bölüm 7) bilmeniz gerekir. G1'den [[path-component|yol bileşenlerini]] (G1, Bölüm 4) bilmeniz gerekir. F1'den [[power-set|kuvvet kümesini]] ve [[preimage|ters görüntüyü]] bilmeniz gerekir.
