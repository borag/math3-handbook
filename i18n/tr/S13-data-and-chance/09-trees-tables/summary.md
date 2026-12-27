---
title: Özet
source: content/S13-data-and-chance/09-trees-tables/summary.md
source_hash: "1a72f33b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bölümün başında Leo, tura ve sonra kırmızı için $\tfrac{1}{2}$ ile $\tfrac{1}{3}$'i topladı. Madenî para ile çarkın çıktı tablosunda eş olasılıklı 6 çıktı vardır ve yalnızca biri kazandırır, bu yüzden olasılık $\tfrac{1}{6} = \tfrac{1}{2} \times \tfrac{1}{3}$'dir.
- İki aşamalı bir deneyin çıktıları ikililerdir. Bir çıktı tablosunda birinci aşama solda aşağı doğru, ikinci aşama üstte yatay olarak yazılır ve her hücrede bir ikili bulunur.
- $(a, b)$ ve $(b, a)$ ikilileri iki farklı çıktıdır.
- İki zar için $s$ ve $14 - s$ toplamlarının olasılığı aynıdır (@prop:tre-mirror).
- Bir ağaç şemasında her aşamanın her sonucu için bir dal vardır; her yol bir çıktıdır. Ağaçlar üç aşama için de, ikinci aşama birinciye bağlı olduğunda da işe yarar.
- Geri koyarak çekimde birinci nesne, ikinci çekimden önce geri konur. Geri koymadan çekimde nesne dışarıda kalır ve ikinci aşamanın bir sonucu eksilir.
- Çarpma kuralı: $m$ sonuç ve her birinden sonra $n$ sonuç, $m \times n$ çıktı verir (@thm:tre-product). Üç aşama için $m \times n \times k$ çıktı vardır (@prop:tre-three).
- Bütün ikililer eş olasılıklı olduğunda $P(\text{A, sonra B}) = P(\text{A}) \times P(\text{B})$ olur (@prop:tre-multiply). Geri koymadan çekimde bu kural olduğu gibi uygulanmaz.
- Üç madenî para, 0, 1, 2 ve 3 turayı sırasıyla $\tfrac{1}{8}$, $\tfrac{3}{8}$, $\tfrac{3}{8}$ ve $\tfrac{1}{8}$ olasılıklarıyla verir.
- Bir olasılığı deneyle kontrol etmek için sayıları öngörün, çok sayıda deneme yapın ve göreli sıklıkları olasılıklarla karşılaştırın.

## Semboller

- $P(\text{A, sonra B})$: birinci aşamada A'nın, sonra ikinci aşamada B'nin olma olasılığı.
- $\text{K}_1$, $\text{K}_2$: aynı renkten iki pul; birbirinden ayırmak için adlandırılmıştır.
