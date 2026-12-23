---
title: "Notlar"
source: content/T5-local-fields/02-completions/notes.md
source_hash: "7145d7b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hensel 1897'de sayıları bir asalın kuvvetlerine göre seriler olarak yazdı ve örnek aldığı şey, bir fonksiyonun bir noktadaki açılımıydı [@hensel1897]. 1908 tarihli kitabı baştan sona böyle serilerle çalışır [@hensel1908]. Orada önce seriler gelir ve bir büyüklük onlardan okunur. Kürschák bunu tersine çevirdi [@kurschak1913]. Keyfî bir cisim üzerinde bir mutlak değer tanımladı ve Cantor'un gerçek sayılar için yaptığı gibi cismi onunla tamladı. @lem:padl-completion lemmasının ispatı bu yolu izler.

1907'de Hahn, Arşimet aksiyomunun geçersiz olduğu sıralı grupları inceledi ve onların elemanlarını iyi sıralı kümeler üzerinde toplamlar olarak yazdı [@hahn1907]. @exr:lcmp-rational-exponents alıştırmasındaki cisimler bu fikirden doğdu.

Sayı cisimleri ile $\mathbb{F}_q(t)$'nin sonlu genişlemeleri neden ortak bir ad taşır? Artin ve Whaples, çarpım formülünün, bir yer üzerindeki tek bir koşulla birlikte, onları başka sabitler cisimleri üzerindeki fonksiyon cisimleriyle birlikte karakterize ettiğini gösterdi [@artinwhaples1945]. Bu cisimler arasında global cisimler, Arşimetçi olmayan tamlamalarının kalan sınıfı cisimleri sonlu olanlardır.

## Buradan nereye

Bölüm 3, bu bölümü açan $n$ basamaktan $n + 1$ basamağa adımla, çarpanlara ayırmaları kalan sınıfı cisminden $\mathcal{O}_K$'ye yükseltir. Bölüm 4, $U_K^{(n)}$ gruplarını inceler ve her yerel cismin $\mathbb{Q}_p$'nin sonlu bir genişlemesi ya da bir $\mathbb{F}_q((t))$ cismi olduğunu ispatlar. T6, bir global cismin bütün $F_v$ tamlamalarını bir arada ele alır.

Mathlib'de [@mathlib2026] bir cismin tamlaması `UniformSpace.Completion`, formal Laurent serileri ise `LaurentSeries`'dir. @thm:lcmp-locally-compact, tam sayılar halkasından söz eden `Valued.integer.properSpace_iff_completeSpace_and_isDiscreteValuationRing_integer_and_finite_residueField` lemmasına yakındır. `IsNonarchimedeanLocalField` sınıfı bir yerel cismin tanımıdır.

## Başka kitaplar

[@cassels1986, Bölüm 2 ve 4] tamlamaları ve serileri benzer bir sırayla, birçok alıştırmayla işler. [@serre1979, Bölüm I ve II] ayrık değerleme halkalarından başlar, kısa ve eksiksizdir. [@neukirch1999, Bölüm II] kitabında tamlamalar Kısım 4'te, yerel cisimler Kısım 5'tedir.
