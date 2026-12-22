---
title: "İndüksiyon ve Frobenius karşılıklılığı"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/index.md
source_hash: "71bbf236"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_3$ grubu bir üçgenin üç köşesini, $1, 2, 3$'ü permüte eder. $C_2$'nin bir kopyası olan $H = \{1, (1\ 2)\}$ alt grubu $3$ köşesini sabit bırakır. İki eleman $g$ ve $g'$, $3$'ü ancak ve ancak $gH = g'H$ ise aynı köşeye gönderir. Demek ki köşeler üç sol yan kümeye, $H$, $(1\ 3)H$ ve $(2\ 3)H$'ye, birebir karşılık gelir ve $S_3$ yan kümeleri, köşeleri permüte ettiği gibi permüte eder (@fig:indr-opening). $\mathbb{C}^3$ üzerindeki permütasyon temsili, her yan küme için bir kopya alınarak $H$'nin aşikâr temsilinden kurulur. Mertebesi $2$ olan bir grubun derecesi $1$ olan bir temsili, mertebesi $6$ olan bir grubun derecesi $3$ olan bir temsilini verir. Bir alt grubun her temsili bu yolla büyütülebilir mi ve sonucun karakteri nedir?

::: figure fig:indr-opening {fig=a8-indr-opening width=0.95}
Solda: köşeleri $1, 2, 3$ olan üçgen ve her köşe için, $H = \{1, (1\ 2)\}$'nin $3$'ü o köşeye gönderen yan kümesi. Sağda: $(1\ 3)$'ün ve $(1\ 2\ 3)$'ün üç yan küme üzerindeki etkisi; bu, köşeler üzerindeki etkileridir. Her elemanın altında, sabit bıraktığı yan kümelerin sayısı vardır.
:::

Bu bölüm, A6'nın indüklenmiş temsilini koordinatlarla kurar ve karakterini matrissiz hesaplar. Sonra Frobenius karşılıklılığı, indükleme ile kısıtlamanın karakterlerin iç çarpımına göre birbirinin eşlenik operatörü olduğunu söyler. Bununla, küçük bir alt gruptan indüklenmiş bir karakter birkaç iç çarpımla ayrıştırılır. Permütasyon karakterleri aşikâr karakterden indüklenir ve bunlardan birinin normu, nokta ikilileri üzerindeki yörüngeleri sayar. İndüksiyon $A_4$'ün, $S_4$'ün, dihedral grupların ve mertebesi $20$ olan $F_{20}$ grubunun tablolarını verir. Artin ve Brauer teoremleri, her karakterin küçük alt grupların karakterlerinden geldiğini gösterir. Bir Go paketi indüklenmiş karakterleri, permütasyon karakterlerini ve rankları hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir temsili ve karakterini bir alt gruba kısıtlamak;
- indüklenmiş bir temsilin blok matrislerini yazmak ve indüklenmiş bir karakteri Frobenius'un formülüyle hesaplamak;
- Frobenius karşılıklılığını, indüklenmiş bir karakteri ayrıştırmak ve indirgenemez karakterlerin derecelerini sınırlamak için kullanmak;
- bir etkinin permütasyon karakterini ve rankını hesaplamak ve iki kat geçişliliği karakterlerle test etmek;
- değişmeli alt gruplardan indükleyerek karakter tabloları kurmak;
- Artin'in ve Brauer'in indüksiyon teoremlerini ifade etmek ve Artin teoremini ispatlamak.

## Ön koşullar

Bölüm 1'den temsiller (@def:rgal-representation), permütasyon temsilleri ve düzenli temsil (@def:rgal-permutation, @def:rgal-regular) ile doğrusal karakterler (@def:rgal-linear-character) gerekir. Bölüm 3'ten karakterler (@def:chor-character), sınıf fonksiyonlarının iç çarpımı (@def:chor-inner-product), ortogonallik bağıntıları (@thm:chor-orthogonality), $\langle \chi, \chi \rangle = 1$ testi (@thm:chor-irreducibility), $\dim \operatorname{Hom}_G(V, W) = \langle \chi_V, \chi_W \rangle$ özdeşliği (@prop:chor-hom-dim) ve sanal karakterler (@def:chor-virtual) gerekir. A6'dan [[induced-module|indüklenmiş modül]] ve modüller için Frobenius karşılıklılığı (Bölüm 6) gerekir. A3'ten [[coset|yan kümeler]] (Bölüm 2), [[group-action|grup etkileri]], yörünge-sabitleyen teoremi ve [[burnside-lemma|Burnside lemması]] (Bölüm 4) ile Sylow teoremleri (Bölüm 5) gerekir.
