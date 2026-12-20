---
title: Notlar
source: content/G1-topology/09-tychonoff/notes.md
source_hash: "c67aee7d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Andrey Tychonoff 1930'da $[0, 1]$ aralığının herhangi sayıda kopyasının çarpımının kompakt olduğunu ispatladı ve bunu tam regüler uzayları kompakt uzaylara gömmek için kullandı [@tychonoff1930]. 1935'te bir fonksiyon uzayı üzerine yazdığı kısa bir makalede teoremi keyfî kompakt uzayların çarpımları için ifade etti ve 1930'daki ispatın hiçbir değişiklik olmadan işlediğini belirtti [@tychonoff1935]. Eduard Čech, genel teoremin ilk ayrıntılı ispatını 1937'de verdi. Aynı makalede $\beta X$ kompaktlaştırmasını bir küp içindeki kapanış olarak kurdu [@cech1937]. Marshall Stone aynı yıl aynı uzayı Boole cebirleri yoluyla buldu ve ayrık bir uzay için bu uzay, @thm:tych-beta-n ile verilen ultrafiltreler uzayıdır [@stone1937].

Kısım 2'deki ultrafiltrelerle yapılan ispat, Henri Cartan'ın 1937 tarihli filtre notlarına dayanır [@cartan1937] ve Bourbaki onu standart ispat hâline getirdi. James Alexander alt taban lemmasını 1939'da yayımladı [@alexander1939]. John Kelley 1950'de Tychonoff teoreminin seçim aksiyomunu gerektirdiğini ispatladı [@kelley1950]. Bu, ağlar üzerine yazdığı makaleyle aynı yıla denk gelir [@kelley1950conv]. N. G. de Bruijn ve Paul Erdős boyamalar üzerine teoremlerini 1951'de ispatladılar. Çarpımların kompaktlığı, bu teoremi ispatlamanın yollarından biridir [@debruijn1951].

## Buradan nereye

Bölüm 10, Urysohn metriklenebilirlik teoremini ispatlamak için kompakt $[0, 1]^{\mathbb{N}}$ Hilbert küpünü kullanır. Bölüm 12, bir fonksiyon uzayı üzerindeki noktasal yakınsama topolojisinin bir çarpım topolojisi olduğunu gösterir, bu yüzden Tychonoff teoremi orada uygulanır. N7'de Banach-Alaoglu teoremi, bir dual uzayın birim yuvarını aralıkların bir çarpımına yerleştirir ve zayıf-$*$ kompaktlığını @thm:tych-tychonoff ile elde eder. $\beta \mathbb{N}$ uzayı ultrafiltreler boyunca limitler taşır. Bu limitler her sınırlı diziye bir limit verir ve kombinatorikteki Hindman teoreminin kısa bir ispatını sağlar. $\{ 0, 1 \}^J$ Cantor küpleri serbest Boole cebirlerinin Stone uzaylarıdır, bu yüzden F2'deki Stone dualitesi bu bölümle orada buluşur.

## Başka kitaplar

[@munkres2000, Bölüm 5], Tychonoff teoremini sonlu kesişim özelliğine sahip maksimal bir aileyle ispatlar ve Stone-Čech kompaktlaştırmasını kurar. [@engelking1989, Kısım 3.2 ve 3.6] teoremi ispatlar, $\beta X$ ve $\beta \mathbb{N}$ uzaylarını ayrıntılı olarak işler ve $\beta \mathbb{N}$ uzayının $2^{\mathfrak{c}}$ noktası olduğunu ispatlar. Mathlib'de Tychonoff teoremi, kompakt kümelerin çarpımları için `isCompact_univ_pi`, kompakt uzayların çarpımları için `Pi.compactSpace` örneğidir [@mathlib2026]. Oradaki ispat, Kısım 2'deki gibi ultrafiltreler kullanır. Bir çarpımdaki yakınsama `tendsto_pi_nhds` ile, Stone-Čech kompaktlaştırması `stoneCechUnit` dönüşümü ve `stoneCechExtend` genişlemesiyle birlikte `StoneCech` ile, Alexander alt taban lemması ise `isCompact_generateFrom` ile verilir.
