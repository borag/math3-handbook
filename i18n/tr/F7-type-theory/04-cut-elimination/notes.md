---
title: Notlar
source: content/F7-type-theory/04-cut-elimination/notes.md
source_hash: "29ae339f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gentzen, LJ ve LK sekuent hesaplarını, 1935'te iki parça hâlinde yayımlanan tezinde ortaya koydu [@gentzen1935; @gentzen1935b]. Birinci parça, hesapları ve yüklem mantığı için Hauptsatz'ı, @exr:cutel-gentzen1935 içindeki mix kuralıyla verir. İkinci parça sonuçları çıkarır: sezgici önerme mantığı için bir karar yöntemi, keskinleştirilmiş bir Hauptsatz, tümevarımsız aritmetiğin tutarlılığı ve sekuent hesaplarının doğal çıkarıma denkliği. Amacı aritmetiğin tutarlılığının ispatıydı ve bu ispatı 1936'da verdi.

Yapısal kuralsız hesaplar daha sonra gelir. Ketonen 1944'te klasik mantığın kurallarının tersinir yapılabileceğini buldu. Kleene 1952 tarihli kitabında, zayıflatma ve daraltmanın kuralların içine yerleştirildiği G3 hesaplarını verdi [@kleene1952]. Troelstra ve Schwichtenberg burada kullanılan biçimlere G3ip ve G3cp adını verdi ve bunlar için yüksekliği koruyan kabul edilebilirliği ispatladı [@troelstra2000]. Craig, interpolasyon teoremini yüklem mantığı için 1957'de ispatladı [@craig1957]. Maehara, ispatı kesmesiz türetimlerden, sol tarafın bölünmesiyle verdi ve Schütte onu sezgici mantığa taşıdı.

LJ içindeki arama döngüye girer ve @sec:cutel-g4ip kısmındaki çareyi üç kişi buldu. Vorob'ev 1950'lerde bu türden bir hesabı anlattı. Dyckhoff, makalesinde LJT diye adlandırılan G4ip'i, içindeki her aramanın durduğunun ispatıyla birlikte verdi [@dyckhoff1992]. Hudelmaier ise aynı türden bir hesabı $O(n \log n)$ uzayda çalışan bir karar yöntemi için kullandı [@hudelmaier1993]. Mathlib'in `itauto` taktiği bu türden bir ispatlayıcıdır.

## Buradan nereye

Bölüm 5, tipler üzerinde niceleyiciler ekler ve onun F sistemi ikinci mertebeden önerme mantığıdır. Bunun için bir sekuent hesabı artık alt formül özelliğine sahip değildir, çünkü $\forall X.A$ ifadesinin bir örneği herhangi bir formül olabilir. F13, İspat Teorisi, yüklem mantığı ve aritmetik için sekuent hesabını ele alır: kuleler hâlindeki üstellerden oluşan sınırlarıyla kesme elemesini ve Gentzen'in aritmetik için tutarlılık ispatını. Bölüm 12 yeniden Lean'e döner ve `itauto` gibi taktiklerin neler yapabileceğine, yalnızca çekirdeğin neler yaptığına bakar.

## Başka kitaplar

[@troelstra2000] sekuent hesapları için standart başvuru kaynağıdır: LJ, LK ve G4ip'i kuralların bütün çeşitleriyle, sınırlarıyla birlikte kesme elemesini ve interpolasyonu ele alır. [@negri2001] her şeyi bu bölümdeki G3 hesapları üzerine kurar, ana araç olarak yüksekliği koruyan kabul edilebilirliği kullanır ve hesapları kurallarla verilen teorilere genişletir. [@sorensen2006] sekuent hesabına ve onun doğal çıkarım ile ispat terimleriyle ilişkisine bir bölüm ayırır; bu bölüm @sec:cutel-translation kısmına yakındır.
