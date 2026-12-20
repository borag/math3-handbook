---
title: Kardinalite
source: content/F1-proofs/10-cardinality/index.md
source_hash: "b7aab12e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir otelde her doğal sayı $1, 2, 3, \dots$ için bir oda var ve her odada bir misafir kalıyor. Yeni bir misafir geliyor. Otelde boş oda yok, ama müdür $n$ numaralı odadaki misafirden $n + 1$ numaralı odaya geçmesini istiyor, bunu her $n$ için aynı anda yapıyor. Taşınmadan sonra 1 numaralı oda boştur, her eski misafirin bir odası vardır ve iki misafir aynı odayı paylaşmaz. Sonra bir otobüs geliyor. Otobüste her doğal sayı için bir yeni misafir var. Müdür $n$ numaralı odadaki misafiri $2n$ numaralı odaya taşıyor ve tek numaralı odaları otobüsteki yolculara veriyor. @fig:hilbert-hotel her iki taşınmayı gösteriyor. Oda sayısı sonlu bir otelde bu taşınmaların ikisi de imkânsızdır.

::: figure fig:hilbert-hotel {fig=f1-hilbert-hotel width=1.0}
Hilbert'in oteli. (a) Bir yeni misafir: $n$ numaralı odadaki misafir $n + 1$ numaralı odaya geçer ve 1 numaralı oda boşalır. (b) Sonsuz sayıda yeni misafir: $n$ numaralı odadaki misafir $2n$ numaralı odaya geçer ve tek numaralı odalar otobüsteki yolcular için boşalır.
:::

Bu hikâye David Hilbert'e aittir ve sonsuz kümelerin sonlu kümeler gibi davranmadığını gösterir. Sonsuz bir kümenin bir parçası, bütün kümeyle aynı büyüklükte olabilir. “Aynı büyüklükte” ifadesini kesinleştirmek için bu bölüm Bölüm 5'teki bire bir örten fonksiyonları kullanır: iki küme arasında bire bir örten bir fonksiyon varsa, bu kümeler aynı büyüklüktedir. Yalnızca bu tek tanımla sonsuz kümeleri karşılaştırabiliriz. Rasyonel sayılar doğru üzerinde yoğun olsa da rasyonel sayılar kümesi, doğal sayılar kümesiyle aynı büyüklüktedir. 0 ve 1'lerden oluşan dizilerin kümesi daha büyüktür, gerçek sayılar kümesi de öyle. Üstelik her küme için daha büyük bir küme vardır: kuvvet kümesi. Yani en büyük sonsuzluk yoktur. İspatlar kısadır ve bunlardan ikisi, köşegen yöntemi ile Cantor teoreminin ispatı, matematiğin en ünlü ispatları arasındadır. Son kısım, Lean'in bu sonuçları nasıl ifade ettiğini ve Cantor teoremini nasıl ispatladığını gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bire bir örten bir fonksiyon bularak iki kümenin aynı büyüklükte olduğunu ispatlamak ve “aynı büyüklükte olmak” bağıntısının bir denklik bağıntısı olduğunu ispatlamak;
- sonlu bir kümenin eleman sayısının neden iyi tanımlı olduğunu açıklamak ve güvercin yuvası ilkesini kullanmak;
- elemanlarını listeleyerek, $\mathbb{N}$ içine bir bire bir fonksiyonla veya $\mathbb{N}$'den bir örten fonksiyonla bir kümenin sayılabilir olduğunu ispatlamak;
- $\mathbb{N} \times \mathbb{N}$, $\mathbb{Z}$ ve $\mathbb{Q}$ kümelerinin sayılabilir olduğunu ispatlamak, Cantor eşlemesini ve tersini hesaplamak;
- sayılabilir kümelerin birleşimlerinin ve çarpımlarının sayılabilir olduğunu ispatlamak ve seçim aksiyomunun nerede devreye girdiğini söylemek;
- köşegen yöntemiyle bir kümenin sayılamaz olduğunu ispatlamak;
- kuvvet kümesi için Cantor teoremini ve Schröder-Bernstein teoremini ispatlamak ve kümeleri karşılaştırmak için kullanmak;
- süreklilik hipotezini ifade etmek ve onun hakkında neyin bilindiğini söylemek;
- bire bir örten fonksiyonlar, sayılabilir kümeler ve Cantor teoremi hakkındaki kısa Lean ispatlarını okumak.

## Ön koşullar

Bölüm 5'teki fonksiyonlara ihtiyacınız var: bire bir, örten ve bire bir örten fonksiyonlar (@def:injective, @def:surjective, @def:bijective), bileşkeler (@prop:comp-injective, @prop:comp-surjective) ve ters fonksiyonlar (@thm:bijective-iff-inverse). Bölüm 4'ten alt kümeleri, Kartezyen çarpımları, kuvvet kümelerini, indisli birleşimleri ve Russell paradoksunu (@thm:russell) bilmeniz gerekir. Bölüm 6'dan denklik bağıntıları (@def:equivalence-relation) gerekir. Bölüm 7'den tümevarımla ispatlar (@thm:induction), özyinelemeli tanımlar ve iyi sıralama ilkesi (@thm:well-ordering) gerekir; @sec:unions-products ise Bölüm 9'daki asal çarpanlara ayırmayı (@thm:fundamental-theorem-arithmetic) kullanır. Gerçek sayılar ve aralıklarla ilgili örnekler yalnızca okul cebirini kullanır.
