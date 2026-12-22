---
title: "Krull esas ideal teoremi"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/index.md
source_hash: "02385c18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzayda bir denklem bir yüzey, iki denklem bir eğri belirler. Burulmuş kübik bir eğridir, yine de ideali üç üretece ihtiyaç duyar. İki kuadrik yüzey onu içerir, ama ortak bir doğruları da vardır (@fig:kpit-opening). Bu bölüm, bir ideale bağlı iki sayıyı karşılaştırır: idealin kaç üretece ihtiyaç duyduğu ve boyutu ne kadar düşürdüğü. İkinci sayı yüksekliktir.

::: figure fig:kpit-opening {fig=a7-kpit-opening width=0.8}
$w = 1$ haritasında burulmuş kübik; orada bu, $(z^3, z^2, z)$ eğrisidir. $xz = y^2$ ve $y = z^2$ kuadrik yüzeylerinin ikisi de onu içerir. Kesikli çizilen $y = z = 0$ doğrusu da ikisinde ortaktır, dolayısıyla üç denklemden ikisi kübiği tek başlarına belirlemez.
:::

Krull esas ideal teoremi, bir Noether halkasında tek bir eleman üzerinde minimal olan bir asalın yüksekliğinin en çok $1$ olduğunu söyler. Krull'un yükseklik teoremi bunu $n$ elemana ve en çok $n$ yüksekliğe genişletir; bir karşıtı da sınıra ulaşıldığını gösterir. Bunlardan, her yerel Noether halkasının boyutunun sonlu olduğu ve bir $A[x]$ polinom halkasının boyutu çıkar. Bunlar, yüksekliği $1$ olan asallarla tek türlü çarpanlama için bir test ve bir lifin boyutu için bir sınır da verir. Nagata'nın örneği, bir Noether halkasının kendisinin boyutunun sonsuz olabileceğini gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- asaldan kaçınmayı kullanarak bir idealin, sonlu sayıda asalın dışında kalan bir elemanını bulmak;
- bir idealin yüksekliğini minimal asallarından hesaplamak ve bölüm halkasının boyutuyla karşılaştırmak;
- esas ideal teoremini sembolik kuvvetler ve uzunluklarla, yükseklik teoremini tümevarımla ispatlamak;
- bir yerel Noether halkasının boyutunu, maksimal idealinin üreteç sayısıyla sınırlamak;
- yüksekliği $n$ olan bir asal, $n$ eleman üzerinde minimal olacak biçimde üreteçleri birer birer seçmek;
- bir $A$ Noether halkası için $\dim A[x] = \dim A + 1$ olduğunu ispatlamak ve yüksekliği $1$ olan asallarla tek türlü çarpanlamayı test etmek;
- burulmuş kübiğin yüksekliğinin $2$ olduğunu ve üç üretece ihtiyaç duyduğunu göstermek ve bir yerel halka üzerindeki bir halkanın boyutunu lifiyle sınırlamak.

## Ön koşullar

A4'ten [[hilbert-basis-theorem|Hilbert taban teoremi]] ile birlikte [[noetherian-ring|Noether halkaları]] (Bölüm 11) ve [[unique-factorization-domain|tek türlü çarpanlama bölgeleri]] (Bölüm 4) gerekir. A6'dan [[nakayama-lemma|Nakayama lemması]] ve [[module-length|uzunluk]] (Bölüm 9 ve 12) gerekir. Bu kitaptan [[prime-height|bir asalın yüksekliği]], [[krull-dimension|Krull boyutu]] ve [[minimal-prime-ideal|minimal asallar]] (Bölüm 1) gerekir. [[ring-localization|Yerelleştirme]] ve [[ring-map-fibre|lifler]] (Bölüm 2) ile Artin halkaları (Bölüm 3) da gerekir. İspatlar ayrıca [[symbolic-power|sembolik kuvvetleri]] (Bölüm 4), [[integral-extension|tam genişlemeleri]] (Bölüm 5) ve afin cebirlerin boyutunu (Bölüm 6) kullanır.
