---
title: Sırada ne var
source: content/F6-category-theory/99-back/02-f6-where-next.md
source_hash: "2f391f59"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık cebirde, topolojide ve sıralamada bir kategoriyi, bir funktörü ve bir doğal dönüşümü görebilirsiniz ve aksiyomları küçük bir örnekte kontrol edebilirsiniz. Bir funktörün bir denklik olduğunu ispatlayabilir, Yoneda lemmasını kullanarak bir evrensel özelliğin bir nesneyi tek bir izomorfizma farkıyla belirlediğini gösterebilirsiniz. Limitleri, kolimitleri ve eşlenikleri hesaplayabilirsiniz. Serbest grupları ve Stone-Čech kompaktlaştırmasını bir inşa olmadan veren Freyd'in eşlenik funktör teoremlerini biliyorsunuz. Monadlarla ve onların cebirleriyle, beş lemması ve yılan lemmasıyla birlikte Abel kategorileriyle, monoidal ve kartezyen kapalı kategorilerle, Kan genişlemeleriyle ve bir topolojik uzay üzerindeki demetlerle tanıştınız. Kategori teorisinin tanımlarını Mathlib içinde okuyabilirsiniz. Bu beceriler birkaç yol açar.

## A10 Homolojik Cebir

Bölüm 9, bir Abel kategorisinde beş lemmasını ve yılan lemmasını ispatladı ve funktörlerin soldan ve sağdan tamlığını test etti. A10, bir funktör uygulandığında tam bir dizinin ne kadar tam olmaktan çıktığını ölçer. Projektif ve injektif çözümlemeleri, Ext ve Tor türetilmiş funktörlerini, grupların kohomolojisini, spektral dizileri ve türetilmiş kategoriyi inşa eder. Kilometre taşı, türetilmiş funktörlerin bir bileşkesi için Grothendieck spektral dizisidir. Bu kitabın yanında A6 Modüller de gerekir.

## G13 Şemalar

Bölüm 12, bir topolojik uzay üzerindeki demetleri, onların saplarını ve bir ön demetin demetleştirilmesini tanımladı. G13, halkaların demetlerinden başlar. Bir halkanın spektrumunu yerel olarak halkalı bir uzay olarak inşa eder ve spektrumları yapıştırarak şemalar elde eder. Değişmeli halkalar ile afin şemalar arasındaki düalite, Bölüm 3 anlamında bir kategoriler denkliğidir. Şemaların lif çarpımları Bölüm 5'teki limitlerdir ve bir şemanın noktalar funktörü, Bölüm 4'teki Yoneda lemmasının bir uygulamasıdır. Bu kitabın yanında G7 de gerekir.

## F10 Topos Teorisi

Küçük bir kategori üzerindeki ön demetler ve bir uzay üzerindeki demetler kartezyen kapalıdır; Bölüm 10 bunu ön demetler için göstermişti. F10, bir site üzerindeki demetlerin kategorilerini, yani toposları inceler. Toposlar, değişen kümelerden oluşan bir evren gibi davranır. Her toposun bir iç mantığı vardır ve geometrideki demet teorisi ile küme teorisindeki zorlamanın aynı inşa olduğu ortaya çıkar. Kilometre taşı, geometrik bir teorinin sınıflandıran toposudur. Bu kitabın yanında F2 Mantık da gerekir.

## F14 Monoidal Kategoriler

Bölüm 10, monoidal kategorilerin tanımlarını ve tutarlılık teoremini verdi. F14 bunları geliştirir: örgülü ve simetrik monoidal kategoriler, düaller ve rijit kategoriler ve bunlarla çizerek hesap yapan dizgi diyagramları. Kilometre taşı Tannaka yeniden inşasıdır: sonlu bir grup, temsillerinin kategorisinden ve unutkan funktörden geri kazanılır. Bu kitabın yanında A8 Sonlu Grupların Temsilleri de gerekir.

## F15 Modern Matematik Tarihi

Her bölümün notları, o bölümün fikirlerinin tarihini anlattı: 1945'te Eilenberg ve Mac Lane'den başlayıp Kan, Grothendieck ve Freyd üzerinden Lean kütüphanelerine kadar. F15, yirminci yüzyılda yapıların, kategorilerin ve bilgisayarların matematiğin merkezine nasıl geldiğini tarih araştırmasının yöntemleriyle inceler: arşivler, mektuplar, görüşmeler ve yayın verileri. Bu kitabın yanında F12 Matematik Tarihi ve F5 Hesaplanabilirlik de gerekir.

## Bu kitabın yanında

A6 Modüller, üçüncü yılın başka bir kitabıdır. Oradaki modüllerin tensör çarpımı Hom'un sol eşleniğidir; bu, Bölüm 6'nın A6'ya bağlanan kısmındaki eşlenikliktir. Oradaki projektif ve injektif modüller de Bölüm 9'daki projektif ve injektif nesnelerdir. F7 Tip Teorisi de üçüncü yılın bir kitabıdır. Bölüm 10'daki kartezyen kapalı kategoriler, onun tipli lambda hesabının modelleridir ve Bölüm 13, mantığını F7'nin açıkladığı Lean'in bu kitabın tanımlarını nasıl yazdığını gösterir. Bu kitabın düzeyinde daha fazla kategori teorisi için her bölümün notları başka kitapların adını verir; bunların arasında Mac Lane, Riehl ve Leinster'inkiler vardır.
