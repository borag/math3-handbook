---
title: Notlar
source: content/F8-model-theory/07-types-saturation/notes.md
source_hash: "4dde2109"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hausdorff 1908 tarihli uzun bir makalede sıralı kümeleri ve kofinalitelerini inceledi [@hausdorff1908]. Vaught 1961'de homojen, evrensel ve doygun sayılabilir modelleri tanımladı [@vaught1961]. Her tip uzayı sayılabilir olduğunda tam bir teorinin sayılabilir doygun bir modeli olduğunu ve hiçbir tam teorinin tam olarak iki sayılabilir modeli olmadığını ispatladı.

Morley ve Vaught 1962'de her büyüklükteki modelleri ele aldı [@morleyvaught1962]. Genelleştirilmiş süreklilik hipotezi altında, sonsuz modelleri olan tam bir teorinin, dilinin büyüklüğünün üstündeki her ardıl büyüklükte tam olarak bir homojen evrensel modeli vardır. Keisler'in bir teoremini verirler: bir model ancak ve ancak doygunsa homojen ve evrenseldir; bu, @thm:mtyp-homogeneous-universal teoremidir. Svenonius 1959'da sayılabilir kategorik teoriler üzerine yazdı [@svenonius1959]. Alıştırma 17'nin teoremi onun adını taşır. Bunu onun, yalnızca künyesini açtığımız makalesinin [@svenonius1959b] teoremi olarak alıyoruz.

## Buradan nereye

Bölüm 8 tipleri atlar ve sayılabilir modelleri sayar. Bölüm 11, kategoriklik üzerine Morley teoremini [@morley1965] bu bölümün doygun modelleriyle ispatlar. Bölüm 10 ve 12 büyük modelin içinde çalışır.

## Başka kitaplar

- “Realizing and omitting types” bölümü [@marker2002, Bölüm 4].
- “Countable models” bölümü [@tentziegler2012, Bölüm 4].
- “Saturation” bölümü [@hodges1993, Bölüm 10].
- `Mathlib/ModelTheory/Types.lean` içindeki `CompleteType` tipi ve `exists_modelType_is_realized_in` teoremi ile `Mathlib/ModelTheory/Topology/Types.lean` içindeki kompakt ve tümüyle ayrılmış topoloji [@mathlib2026].
