---
title: "Monoidal ve Kartezyen kapalı kategoriler"
source: content/F6-category-theory/10-monoidal-closed/index.md
source_hash: "a4fc2969"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kümelerin çarpımı sayıların çarpımı gibi davranır. $(A \times B) \times C$ ve $A \times (B \times C)$ kümeleri eşit değildir, ama $((a, b), c) \mapsto (a, (b, c))$ bunların arasında birebir örten bir fonksiyondur ve tek noktalı bir küme, birebir örten bir fonksiyon farkıyla bir birimdir. Monoidal bir kategoride nesnelerin bir çarpımı vardır. Bu çarpım, verilen izomorfizmalar farkıyla birleşmelidir ve bir birimi vardır; bu izomorfizmalar beşgeni ve üçgeni sağlar. Sayıların kuvvetlerinin de bir karşılığı vardır: bir $f \colon X \times Y \to Z$ fonksiyonu, değerleri fonksiyon olan bir $\hat{f} \colon X \to Z^Y$ fonksiyonuyla aynı şeydir (@fig:mcc-curry).

::: figure fig:mcc-curry {fig=f6-mcc-curry width=0.9}
İki değişkenli bir fonksiyon ve onun curry biçimi, iki tablo olarak; $X = \{0, 1\}$, $Y = \{0, 1\}$ ve $Z = \{0, 1, 2\}$. Solda: bir $f \colon X \times Y \to Z$ fonksiyonunun tablosu; dört $(x, y)$ ikilisinin her biri için bir satır vardır. Sağda: curry biçimi olan $\hat{f} \colon X \to Z^Y$ fonksiyonunun tablosu; her $x$ için bir satır vardır. Her eleman, $0$ ve $1$ noktalarındaki değerlerinin ikilisi olarak yazılmış bir $Y \to Z$ fonksiyonudur. Program, curry'lemenin $3^4 = 81$ tane $X \times Y \to Z$ fonksiyonundan $9^2 = 81$ tane $X \to Z^Y$ fonksiyonuna birebir örten olduğunu ve ters curry'lemenin onun tersi olduğunu kontrol eder.
:::

Sonlu çarpımları olan ve her $- \times A$ funktörünün bir sağ eşleniğinin bulunduğu bir kategori Kartezyen kapalıdır. Kümeler, küçük kategoriler ve ön demetler Kartezyen kapalıdır, topolojik uzaylar değildir. Kapalı bir monoidal kategori aynı şeyi $- \otimes A$ için ister ve tensör çarpımıyla vektör uzayları bunun ana örneğidir.

Bu bölüm monoidal kategorileri tanımlar ve Mac Lane'in tutarlılık teoremini ifade eder: birleştiricilerden ve birimleyicilerden kurulan her diyagram değişmelidir. Örgüler bir $A \otimes B \to B \otimes A$ doğal izomorfizması ekler. Bir monoid nesnesi, monoidal bir kategorinin içindeki bir monoiddir ve Bölüm 8'in monadları monoid nesneleridir. Bölüm, terimleri Kartezyen kapalı kategorilerin morfizmaları olan basit tipli $\lambda$-hesabıyla biter.

Bir Go paketi olan `monoidal`, Kronecker çarpımlarını hesaplar, beşgeni ve altıgenleri işaretli permütasyon matrisleriyle kontrol eder ve sonlu kümeler arasındaki fonksiyonları curry'ler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- monoidal kategorileri tanımlamak ve kümeler, vektör uzayları, endofunktörler ve monoidler için bu yapıyı vermek;
- tutarlılık teoremini ifade etmek ve gevşek ve güçlü monoidal funktörleri tanımlamak;
- örgülü ve simetrik monoidal kategorileri tanımlamak ve dereceli vektör uzayları üzerindeki işaret kuralını vermek;
- monoid nesnelerini tanımlamak ve beş monoidal kategoride bunları belirlemek;
- kapalı monoidal ve Kartezyen kapalı kategorileri tanımlamak ve vektör uzaylarının, kümelerin ve ön demetlerin kapalı olduğunu ispatlamak;
- topolojik uzayların Kartezyen kapalı olmadığını ispatlamak;
- tipli bir $\lambda$-terimini Kartezyen kapalı bir kategorinin bir morfizması olarak okumak.

## Ön koşullar

Bu bölüm [[functor-category|funktör kategorilerini]] ve yatay bileşkeyi (@def:fnt-functor-category, @def:fnt-horizontal), [[natural-isomorphism|doğal izomorfizmaları]] (@def:fnt-natural-iso), [[categorical-product|çarpımları]] (@def:lim-product) ve üstel örneğiyle birlikte (@prop:adj-exponential) [[adjunction|eşleniklikleri]] (@def:adj-adjunction) kullanır. [[yoneda-lemma|Yoneda lemmasını]] (@thm:yon-lemma) ve [[monad|monadları]] (@def:mnd-monad) da kullanır. Örnekler, A2'deki [[tensor-product|tensör çarpımından]] (@thm:tp-universal) ve G1'deki [[evaluation-map|değerlendirme dönüşümünden]] (@thm:fsp-exponential-law) gelir.
