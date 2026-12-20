---
title: Notlar
source: content/F5-computability/06-halting-problem/notes.md
source_hash: "21b5944e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Turing evrensel makineyi 1936'da kurdu. Aynı makalede, bir makinenin sonsuz sayıda basamak yazdırıp yazdırmadığına hiçbir makinenin karar veremediğini ispatladı ve bundan Entscheidungsproblem'in çözümü olmadığı sonucunu çıkardı [@turing1937]. Church aynı sonuca birkaç ay önce ulaşmıştı [@church1936]. Kleene, kısmi özyinelemeli fonksiyonların indislerini ve s-m-n teoremini 1938'de, ordinaller için gösterimler üzerine bir makalede ortaya koydu [@kleene1938]. Radó meşgul kunduz fonksiyonlarını 1962'de tanımladı ve bunların her hesaplanabilir fonksiyondan daha hızlı büyüdüğünü ispatladı [@rado1962]. Collatz problemi 1930'lara uzanır ve Lagarias bu problem hakkında bilinenleri derledi [@lagarias1985].

## Buradan nereye

Bölüm 7, s-m-n teoremini kullanarak $K$'yı başka problemlere indirger ve Rice teoremini ispatlar: programların hesapladığı fonksiyonların aşikâr olmayan her özelliği karar verilemezdir. Bölüm 8, dönüşümlü yürütmenin listelediği kümeleri, yani hesaplanabilir sayılabilir kümeleri inceler ve özyineleme teoremini dolgu lemmasıyla ispatlar. Bölüm 9, Gödel'in eksiklik teoremini $K$'nın karar verilemezliğinden çıkarır. Bölüm 10, $K$'yı ve tam programlar kümesini aritmetik hiyerarşiye yerleştirir. Bölüm 14, bir programın durup durmadığı sorusundan kaç adım sürdüğü sorusuna geçer. Bu, @prop:halt-time-bound ifadesinin açık bıraktığı sorudur.

## Başka kitaplar

[@cutland1980], sınırsız yazmaç makineleri için evrensel programı, s-m-n teoremini ve durma probleminin karar verilemezliğini burada verilene yakın bir biçimde ispatlar. [@kleene1952] bunları genel özyinelemeli fonksiyonlar ve Turing makineleri için verir, [@mathlib2026] ise Mathlib'in kodları için verir.
